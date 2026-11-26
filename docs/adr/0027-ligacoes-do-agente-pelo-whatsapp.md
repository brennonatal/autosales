# 0027. Ligações do agente pelo WhatsApp e serviço `voice`

- **Status:** Proposta (ACE-27; handoff em DEC-59; fases em DEC-55)
- **Data:** 11/11/2026
- **Relacionadas:** [0006](0006-cloud-run-como-compute.md), [0008](0008-filas-outbox-cloud-tasks.md), [0010](0010-realtime-sse-listen-notify.md), [0011](0011-segredos-kms-e-secret-manager.md), [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md), [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md), PRD seção 3.13, NFR-17

## Contexto

- Uma ligação precisa de resposta em 1 a 2 s. O turno de texto é uma task com debounce e meta p95 < 15 s (NFR-03).
- A mídia de ligação (WebRTC ou SRTP, sobre UDP) não termina no Cloud Run, que aceita HTTP, HTTP/2, WebSocket e gRPC. A falta de UDP de entrada está confirmada só em fonte antiga, não na doc atual.
- **WhatsApp Business Calling na Cloud API.** Doc da Meta lida em 11/11/2026; último changelog na página em 23/03/2026.
  - Ligação iniciada pelo usuário: vale em todo país com Cloud API e é grátis.
  - Ligação iniciada pela empresa: permitida para número brasileiro, cobrada por minuto em pulsos de 6 s; tarifa para +55 não confirmada.
  - Para a empresa ligar, precisa de permissão do usuário: temporária por 7 dias ou permanente; pedido no máximo 1 a cada 24 h e 2 a cada 7 dias; revogada depois de 4 ligações não atendidas seguidas.
  - Requisitos: número na Cloud API, limite de pelo menos 2.000 destinatários por dia e calling ligado no número.
  - Sinalização por Graph API com webhook `calls` (WebRTC) ou por SIP: um servidor SIP por número, TLS e digest, SRTP por DTLS ou SDES, Opus e, desde 23/03/2026, G.711. Com SIP ligado, os endpoints e webhooks de chamada da Graph deixam de funcionar.
  - Os termos proíbem PSTN em qualquer trecho da chamada.
- **ElevenLabs Agents:**
  - Faz ASR, TTS, turn-taking e interrupção.
  - SIP trunk em `sip.rtc.elevenlabs.io` (TLS 1.2+, SRTP, G.711 e G.722; ICE, DTLS e Opus não documentados).
  - Custom LLM: endpoint nosso compatível com OpenAI, `/v1/chat/completions` com SSE.
  - Recursos usados: soft timeout com frase de espera, `end_call`, webhook pós-chamada, Zero Retention Mode por agente (Enterprise).
  - Preço: US$ 0,08 por minuto; concorrência por plano (Pro: 20, com burst até 3× a US$ 0,16 por minuto).
  - A integração WhatsApp nativa importa a WABA e exige que o número não esteja registrado em outro provider. Conflita com a [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md).
  - O FAQ diz que o WhatsApp Business Calling suporta SIP e que uma configuração só de voz pode ser possível. A combinação SIP da Meta ↔ SIP da ElevenLabs não está confirmada.
- Regras do desenho: efeito externo só pelo `worker` (única exceção hoje: callback OAuth na `api`); tools tipadas autorizadas pelo `PolicyDecisionService`; disponibilidade só oferecida depois de leitura bem-sucedida do provider de agenda (lição L8); sem Redis, Pub/Sub ou media server.

## Decisão

1. **Canal: WhatsApp Calling no número da clínica que já está no nosso app** (modelos A e B da [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md)). As mensagens seguem na nossa Cloud API. Só as chamadas vão por SIP da Meta para o SIP trunk da ElevenLabs, em SRTP-SDES com G.711, configurado pelo `worker` em `POST /<PHONE_NUMBER_ID>/settings`. A integração WhatsApp nativa da ElevenLabs não é usada. Telefone comum (PSTN) fica fora até haver cliente pedindo (P2, VER-62).
2. **Mídia gerenciada.** A ElevenLabs é o ouvido e a boca. O GCP não recebe UDP, VM nem media server.
3. **Cérebro nosso, por Custom LLM.** Habilitar ligações num número é controle operacional (`owner` com step-up, ou operação). A task `voice-agent-sync`, no `worker`, cria um agente ElevenLabs por número com:
   - a voz do release publicado;
   - a primeira fala composta por código (declaração de IA e aviso de transcrição, `agent.voice.calls.greeting`);
   - a duração máxima;
   - uma frase de espera fixa no soft timeout de 1,5 s;
   - ZRM ligado (imposto no workspace, [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) e análise do provider desligada;
   - o Custom LLM apontando para o serviço `voice`.

   A mesma task configura calling e SIP na Meta, e roda de novo quando um release muda `agent.voice`. A ElevenLabs não executa tool, não usa LLM próprio nem base de conhecimento.
4. **Serviço `voice`, o quinto Cloud Run.** Mesma imagem (`autosales.entrypoints.voice:app`), público via LB (`voice.<dominio>`), autenticado por token por agente no header `Authorization`, comparado por hash em tempo constante; o token não vai para o banco nem para a URL. Em cada fala:
   - resolve token → tenant e número por função estreita (`resolve_voice_agent_token`). O contato vem do caller id resolvido no servidor (campo exato em VER-61); sem caller id resolvido, a ligação é recusada como inelegível (frase fixa `call_unavailable` e `end_call`), sem `call_sessions` e sem resposta por texto, porque não há conversa. O modelo nunca escolhe contato nem número;
   - checa no instante: kill switch `calls` e `agent`, `ai_mode`, entitlement `module.voice_calls`, `agent.voice.calls.enabled`, teto diário de voz e `limit.concurrent_calls`. Se negar: frase fixa `call_unavailable`, `end_call`, e o `worker` responde por texto;
   - na primeira fala, abre `call_sessions`, a mensagem `call` e o turno `kind = call`, toma a lease da conversa e fixa o `config_release_id`. Texto que chega durante a ligação espera o `call-ended`;
   - usa o nosso histórico. O array enviado pelo provider e o transcrito são dado não confiável;
   - roda o mesmo pipeline do turno, com policy de canal `call`: até 2 frases por resposta;
   - **toda tool executa no `worker`.** O `voice` grava a proposta em `tool_calls` e enfileira `call-tool` na fila própria `call-tools` (antes `agent-turns`; mudança proposta na revisão de infraestrutura de 12/11/2026, ACE-33, [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks)). O `worker` roda o mesmo tool executor, o mesmo `PolicyDecisionService` e as mesmas chaves de idempotência. O `voice` espera o resultado no Postgres por até 8 s (NOTIFY e poll de 500 ms);
   - o validador de saída roda sobre a resposta completa antes do SSE. "Agendado" só sai com `AppointmentActionResult` `confirmed`. Sem resultado em 8 s, uma frase fixa diz que a confirmação vai por mensagem.
5. **Segunda exceção ao "efeito externo só pelo worker".** O `voice` chama o LLM de forma síncrona durante a ligação e grava o estado da chamada. Não chama Google, Meta nem ElevenLabs, não decifra credencial de tenant e não envia mensagem. A outra exceção continua sendo o callback OAuth na `api`.
6. **Fim da ligação.** O webhook pós-chamada, assinado com HMAC, chega em `webhooks` `/webhooks/voice/elevenlabs`, é verificado antes do parse e deduplicado, e gera a task `call-ended` no `worker`. Essa task:
   - fecha `call_sessions` e libera a lease;
   - grava o resumo, gerado pelo nosso LLM, na mensagem `call`;
   - registra o uso;
   - manda em texto a confirmação de cada reserva `confirmed` (mensagem livre na janela ou template utility);
   - abre handoff, quando houver;
   - apaga a conversa no provider (redundante com o ZRM; fica como defesa).

   Rede de segurança: o job `call_session_timeout`, em `max_duration_s` mais 10 min. Webhook sem `call_sessions` (ligação recusada antes da primeira fala): descarta o transcrito, registra o uso pelo número do agente e apaga a conversa no provider.
7. **Handoff sem transferência ao vivo** (proposta, DEC-59). O agente avisa, encerra com `end_call` e abre handoff `call_handoff` com resumo. A equipe responde por mensagem.
8. **Gravação e LGPD (JUR-28, decidido em 11/11/2026):**
   - a primeira fala, composta por código, avisa que a ligação é transcrita (transparência, LGPD art. 9). A declaração de IA na mesma fala é o DEC-57;
   - só transcrito, recebido pelo webhook pós-chamada e guardado na mensagem `call` (classe CONTEÚDO), com a retenção e o RLS da conversa. Base legal: a do atendimento por mensagem (JUR-01);
   - o áudio não é guardado nem por nós nem pelo provider (ZRM). Gravar áudio exige ADR nova;
   - o agente só fala de agendamento quando o caller id bate com a identidade do contato;
   - demais controles em [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10.
9. **Ligação feita pelo agente** (PROJ-6):
   - só para confirmar, remarcar ou retornar ligação pedida;
   - só com permissão de ligação vigente (`call_permissions`), checada no instante pelo job `outbound_call` do `worker`;
   - suspende novas tentativas depois de 2 ligações não atendidas seguidas;
   - não deixa recado em caixa postal;
   - confirma a identidade antes de falar de agendamento.

   SIP de saída da ElevenLabs para `wa.meta.vc` em VAL-47.
10. **Planos B e C.** Se o VAL-46 reprovar o SIP direto: LiveKit Cloud com connector de WhatsApp, ainda gerenciado. Plano C: Pipecat próprio no GCE `southamerica-east1`, com UDP, por ADR nova. Gatilho de revisão de custo: acima de cerca de 4.000 a 5.000 min/mês na plataforma, um media plane próprio pode custar cerca de metade do variável (estimativa, sem contar operação).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| ElevenLabs Agents com a integração WhatsApp nativa | Importa a WABA; número registrado em outro provider não entra ([0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md)); sem handoff humano nem lote |
| Agente da ElevenLabs com LLM e server tools deles | Cérebro e tools fora de `conversations`: viola os invariantes 1 e 2 |
| `voice` executando as tools em processo | Teria de decifrar credencial do Google e escrever na agenda fora do `worker`; exceção bem mais larga |
| `voice` lendo disponibilidade da projeção `calendar_busy_blocks` | Contraria a lição L8: só oferece horário lido no provider |
| Speech Engine (WebSocket nosso durante a ligação inteira) | Conexão longa por ligação; combinação com SIP não documentada. Fica como opção no adapter |
| Pipecat ou LiveKit self-hosted no GCE | UDP aberto, MIG, drain e capacidade por vCPU para 1 dev; transporte WhatsApp do Pipecat só documenta ligação recebida. Plano C |
| Speech-to-speech (Gemini Live, gpt-realtime, Realtime da ElevenLabs) | Áudio sem validador; sem clone ou com clone fechado; incompatível com Custom LLM |
| Vapi, Retell | Runtime de agente externo, mesma objeção dos invariantes |
| Transferir a ligação para o fixo ou celular da recepção | Termos da Meta: nenhuma perna em PSTN |
| Validador por frase com streaming de tokens | Latência menor, mas mais complexo. Entra se o VAL-46 mostrar que a resposta completa estoura o NFR-17 |

## Consequências

**Positivas**
- Ligação sem infra de mídia própria. Os invariantes 1, 2, 5 e 8 valem como no texto.
- As tools e a credencial de tenant continuam só no `worker`.
- Mensagens e número continuam no nosso app (Tech Provider).

**Negativas**
- Quinto serviço e segunda exceção à regra do `worker`.
- `worker` com mínimo de 1 instância em prod quando houver ligações.
- O salto pelo Cloud Tasks soma latência à tool.
- Dependência do SIP direto Meta ↔ ElevenLabs, não confirmado.
- Sem transferência ao vivo.
- Custo por minuto e concorrência do plano do provider compartilhada pela plataforma.
- Dados de ligação processados nos EUA, sob ZRM e DPA com as cláusulas da ANPD ([0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10).

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] SIP da Meta direto no SIP trunk da ElevenLabs, Custom LLM no Cloud Run e NFR-17 (VAL-46).
- [ ] WhatsApp Calling no Brasil: tarifa em BRL, permissões no Embedded Signup, janela de 24 h, correio de voz (VER-60).
- [ ] Autenticação do Custom LLM, caller id e WACID, webhook de início, ZRM com SIP e Custom LLM e delete de conversa na ElevenLabs (VER-61). Sem caller id não há ligação (item 4).
- [x] Transcrição e aviso na ligação (JUR-28, decidido em 11/11/2026, item 8).
- [ ] Ligação feita pelo agente e Decreto do SAC (JUR-29, VAL-47).
- [ ] Handoff sem transferência (DEC-59); declaração de IA (DEC-57, aval jurídico no JUR-34).

Fontes, lidas em 11/11/2026: developers.facebook.com/docs/whatsapp/cloud-api/calling; developers.facebook.com/documentation/business-messaging/whatsapp/calling/sip; developers.facebook.com/documentation/business-messaging/whatsapp/calling/user-call-permissions/; developers.facebook.com/documentation/business-messaging/whatsapp/calling/pricing/; developers.facebook.com/documentation/business-messaging/whatsapp/calling/integration-patterns; elevenlabs.io/docs/agents-platform/overview; elevenlabs.io/docs/agents-platform/customization/llm/custom-llm; elevenlabs.io/docs/agents-platform/phone-numbers/sip-trunking; elevenlabs.io/docs/eleven-agents/whatsapp; elevenlabs.io/docs/eleven-agents/whatsapp/troubleshooting.md; elevenlabs.io/docs/eleven-agents/customization/conversation-flow.md; elevenlabs.io/pricing/agents; docs.livekit.io/telephony/connectors/whatsapp/; docs.pipecat.ai/pipecat/features/whatsapp; docs.cloud.google.com/run/docs/triggering/websockets.
