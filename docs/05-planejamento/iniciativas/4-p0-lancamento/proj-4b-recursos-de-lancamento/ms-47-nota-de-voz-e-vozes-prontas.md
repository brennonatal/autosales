---
id: MS-47
kind: milestone
title: Nota de voz e vozes prontas
status: proposed  # DEC-55
project: PROJ-4b
initiative: INI-4
depends_on:
  - MS-13  # runtime do agente e validador de saída
  - MS-11  # message-send e envio de mídia pelo WhatsApp
  - MS-10  # kill_switches (alvo voice) e seção agent.voice do release
  - MS-15  # Simulador: prévia de voz e gate da primeira publicação com voz
  - MS-16  # suíte de evals que recebe o grader de ida e volta
  - MS-31  # conversa do inbox que recebe o player e barra superior que recebe o estado Voz indisponível
  - MS-32  # tela do agente, que recebe o controle do kill switch voice, e área do agente, que recebe /agent/voice
soft_depends_on:
  - MS-42  # só usage_records (medidor tts_characters) e seed dos planos com module.voice; a leitura de entitlements é do MS-10
blocked_by:
  - DEC-55  # iniciativa e escopo da voz
  - DEC-58  # plano dos entitlements de voz
  - DEC-60  # provider da nota de voz
  - ACE-28  # dados e configuração de voz
  - ACE-33  # item 9: remux com ffmpeg no pool de processos, fora do event loop (só se a VAL-45 pedir remux)
  - VER-63  # termos e saída do Google Cloud TTS
resolves:
  - VAL-44  # etapa do PROJ-4b: vozes Chirp 3 HD contra as vozes prontas da ElevenLabs
  - VAL-45  # etapa do PROJ-4b: OGG_OPUS do Google como nota de voz (PTT)
---

# MS-47 Nota de voz e vozes prontas

Milestone do projeto [PROJ-4b Recursos de lançamento](README.md), iniciativa [P0 lançamento](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-IAG-15, F-CFG-14 (parte P0 lançamento), F-ATD-17 (parte P0 lançamento) |
| Requisitos | SYS-VOZ-01 a SYS-VOZ-04, SYS-CH-09 (voz em ogg/opus), NFR-18, AT-26, AT-30, NFR-15 (contract tests) |

## Objetivo

Quando o MS-47 termina, o agente responde em nota de voz ao paciente que manda áudio, com uma voz pronta da plataforma escolhida pela clínica, e a equipe ouve a nota e lê o texto falado na conversa. É a primeira fase da voz do agente, desligada por padrão, e é proposta ([ADR 0026](../../../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md); fase na DEC-55, dados e configuração no ACE-28, provider em revisão na DEC-60, a decidir depois da VAL-44; [pendências](../../../../pendencias/README.md)). Vem no P0 lançamento porque usa o Google Cloud TTS, sem infra nem subprocessador novo, e depois do envio pelo WhatsApp ([MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md)) e do runtime do agente ([MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md)). A medição de uso e o seed dos planos com `module.voice` vêm do [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md), que não trava o início.

## Entregas

Todas as features da linha Features são novas: a v0 não tem voz do agente ([ADR 0026](../../../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), Contexto).

Provider e infra (escritos para a opção (a) da DEC-60, que mantém o Google Cloud TTS da DEC-56 no PROJ-4; se a decisão for a (b), este bloco e as condições que citam o Google Cloud TTS são revistos):

- Interface `SpeechProvider` no módulo `integrations`, com a implementação Google Cloud TTS (só `synthesize`) e um fake para testes e Simulador ([agent-runtime, interface de provider](../../../../03-arquitetura/agent-runtime.md#interface-de-llm-provider); [módulos](../../../../03-arquitetura/backend-e-modulos.md#módulos); ADR 0026, item 3). O cliente do provider só é importado em `integrations`, por regra do import-linter. O erro do provider é mapeado no adapter para o código estável `VOICE_PROVIDER_UNAVAILABLE` ([convenção de erros](../../../../03-arquitetura/backend-e-modulos.md#convenção-de-erros)).
- Conta e chamada ([integrações, nota de voz no PROJ-4](../../../../03-arquitetura/integracoes.md#nota-de-voz-no-proj-4-google-cloud-tts-proposta); ADR 0026, itens 2, 7 e 8): API do Cloud TTS ligada no projeto de cada ambiente, chamada pela identidade do `worker`, sem segredo ([segurança](../../../../03-arquitetura/seguranca-e-lgpd.md#segredos-e-credenciais)); endpoint regional (`us` ou `eu`, o de menor latência no VAL-44; nunca `global`; [região](../../../../04-infra/gcp-topologia.md#região)); vozes Chirp 3 HD `pt-BR`, saída `OGG_OPUS`. O provider recebe só o texto a falar e o ID da voz, sem nome, telefone nem ID de contato (ADR 0026, item 10; JUR-27, decidido em 11/11/2026).
- Fixtures versionadas e teste de contrato do adapter Google Cloud TTS, rodando no check de `pytest` do [MS-03](../../1-fundacao/proj-0-foundation/ms-03-ci-cd.md) (NFR-15; [cobertura do PRD](../../../README.md#cobertura-do-prd); [integrações, regras comuns](../../../../03-arquitetura/integracoes.md#regras-comuns); [PRD 13.2](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#132-qualidade-de-integrações)).
- Vozes prontas da plataforma no `platform_bundle`: 4 a 6 vozes pt-BR do catálogo Chirp 3 HD, escolhidas pelo eval VAL-44, cada uma com o ID por provider (só o do provider ativo é obrigatório) e uma delas marcada como preset padrão (ADR 0026, item 5; [glossário](../../../../00-visao/glossario.md)). O bundle viaja na imagem e é promovido pelo canary do deploy ([MS-03](../../1-fundacao/proj-0-foundation/ms-03-ci-cd.md)).

Configuração e controles:

- Seção `agent.voice` do release, na parte da nota de voz: `voice_ref` (`preset:<key>`), `speed`, `reply_mode` (`never` por padrão, `mirror` com gate `module.voice`) e `max_chars` (SYS-VOZ-01, SYS-VOZ-04; [catálogo do agente, voz](../../../../03-arquitetura/configuracoes/catalogo-agente.md#voz-do-agente-agentvoice); ACE-28). Segue o gate de `agent.*`: `owner` e `staff` editam o rascunho, o `owner` publica, e o teste no Simulador é obrigatório na primeira publicação com voz ([ciclo de vida](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md)).
- Gate `module.voice`: sem o entitlement, `reply_mode` diferente de `never` não é aceito na publicação ([validação](../../../../03-arquitetura/configuracoes/validacao-segredos-e-auditoria.md)) e o runtime não responde em voz. `limit.voice_cost_daily_micros` é o teto do valor de `agent.policy.daily_voice_cost_cap_micros` ([entitlements por plano](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)). Em que plano entram é a DEC-58; o seed dos planos e o gating por plano são do [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md).
- Teto diário de voz: chave `agent.policy.daily_voice_cost_cap_micros`, separada do teto de LLM. Acima dele, a nota sai em texto ([budgets e limites](../../../../03-arquitetura/agent-runtime.md#budgets-e-limites); [catálogo do agente](../../../../03-arquitetura/configuracoes/catalogo-agente.md)).
- Kill switch `voice`: alvo novo em [`kill_switches`](../../../../03-arquitetura/modelo-de-dados/configuracao-da-clinica.md#kill_switches), nos escopos `tenant` e `channel_account`. Com ele ligado, a nota sai como texto ([controles de ativação](../../../../03-arquitetura/agent-runtime.md#controles-de-ativação)). É controle operacional, vale na hora e fora do release: liga e desliga o `owner`, com step-up, e a operação ([RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac); [quem edita](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md#quem-edita)). O [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md) deixa este alvo para cá.

Runtime e envio ([agent-runtime, voz](../../../../03-arquitetura/agent-runtime.md#voz); [composição do `message-send` com voz](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)):

- Decisão de responder em voz (SYS-VOZ-04, F-IAG-15): só com `reply_mode = mirror`, última mensagem do paciente no lote do debounce em áudio, `module.voice` ativo, kill switch `voice` desligado, resposta até `agent.voice.max_chars` e turno que não é fallback, handoff nem erro. Se o paciente volta a escrever, recebe texto.
- Gravação da mensagem com `content_type = audio` e o texto validado em `message_contents.body`: o texto é a fonte, o áudio é renderização (SYS-VOZ-02; [PRD 7](../../../../02-requisitos/system-prd/07-agent-runtime.md), passo `Render voice (TTS)` depois do validador).
- Render dentro da task `message-send`, na fila `outbound` ([Cloud Tasks](../../../../04-infra/gcp-topologia.md#cloud-tasks)): normalização pt-BR por código de números, valores, datas e horas, resolução da voz do release, `SpeechProvider.synthesize`, remux para Ogg sem re-encode se o VAL-45 mostrar que precisa, gravação de `media_objects` com `origin = outbound_tts` no bucket de mídia ([`media_objects`](../../../../03-arquitetura/modelo-de-dados/canais-e-conversas.md#media_objects); [Cloud Storage](../../../../04-infra/gcp-topologia.md#cloud-storage)) e envio com `voice: true` (SYS-CH-09; [integrações, mídia e voz](../../../../03-arquitetura/integracoes.md#mídia-e-voz)). Se houver remux com ffmpeg, ele roda no pool de processos do `core`, o mesmo do renderizador de PDF do [MS-46](ms-46-documentos-do-paciente.md) (o primeiro dos dois a precisar dele o cria), fora do event loop ([Cloud Run, serviços](../../../../04-infra/gcp-topologia.md#cloud-run-serviços); proposta, ACE-33 item 9).
- Fallback para texto: erro do provider, 8 s sem áudio, kill switch `voice` ou teto diário de voz trocam o `content_type` para `text` e enviam o `body` com a mesma `outbound_key`. Nunca silêncio, nunca envio duplo (SYS-VOZ-02, AT-26, NFR-18).
- Idempotência: render idempotente por `message_id`, reaproveitando o `media_objects` no retry, e corte do render antes do `dispatch_deadline` da fila ([idempotência](../../../../03-arquitetura/backend-e-modulos.md#idempotência)).
- Texto acompanhante (SYS-VOZ-03): horários ofertados, valores, endereço, links e confirmação de agendamento vão também em texto, numa mensagem composta por código logo depois do áudio. A regra é por tipo de bloco, em código, não em prompt.
- Medição: medidor `tts_characters` em `usage_records`, registrado por `billing.public`, e custo em micros de USD contra o teto diário de voz ([`usage_meter`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma); [billing](../../../../03-arquitetura/modelo-de-dados/billing.md); [custos, voz](../../../../04-infra/custos.md#6-voz)). A tabela `usage_records` e a medição de uso são do [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md). O custo da nota é `tts_characters` vezes o preço por caractere do Chirp 3 HD ([custos, voz](../../../../04-infra/custos.md#6-voz); valor confirmado na VER-63), em micros de USD, somado no teto `agent.policy.daily_voice_cost_cap_micros` e na métrica `voice_cost_micros_total`; o medidor `voice_cost_micros` já existe em `usage_meter`.

Console:

- Tela Voz do agente, rota `/agent/voice` (F-CFG-14, parte P0 lançamento; [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#gerir); [mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica)): vozes prontas com player, velocidade e modo de resposta (Nunca, Quando o paciente mandar áudio); ouvir a prévia com frase fixa, sem dado pessoal; editar o rascunho, que entra na próxima publicação. Sem `module.voice`, o modo de resposta por voz aparece com o cadeado do plano ([arquitetura de informação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação)); para isso, `GET /api/v1/me` passa a expor `module.voice` ([frontend, plano e bloqueio](../../../../03-arquitetura/frontend.md#plano-e-bloqueio)).
- Prévia de voz no Simulador (AT-30; [sandbox](../../../../03-arquitetura/agent-runtime.md#sandbox)): a resposta simulada é renderizada em áudio, até 20 prévias por dia por tenant, sem envio. Endpoint `POST /v1/voice-previews` ([PRD 6.2](../../../../02-requisitos/system-prd/06-apis-e-tools.md)). O [MS-15](../../2-p0-tecnico/proj-1-core-e-agente/ms-15-sandbox.md) deixa a prévia para cá. A prévia roda no `worker`, como todo efeito externo ([princípios de construção](../../../../03-arquitetura/visao-geral.md#princípios-de-construção)), e chega ao console pelo SSE; a da tela Voz do agente, com frase fixa e sem dado pessoal, pode ser áudio pré-renderizado por voz do bundle. Teste da equipe não soma no teto diário de voz de produção ([budgets e limites](../../../../03-arquitetura/agent-runtime.md#budgets-e-limites); ACE-45), e se a prévia conta como consumo faturável fica na DEC-58.
- Nota de voz na conversa, rota `/inbox/[conversationId]` (F-ATD-17, parte das notas; [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar)): player com selo de IA e o texto falado ao lado, pelo mesmo `GET /api/v1/media/{id}` das outras mídias ([frontend, mídia no console](../../../../03-arquitetura/frontend.md#mídia-no-console); [acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md)). O [MS-31](../../2-p0-tecnico/proj-3a-console-novo/ms-31-inbox-com-realtime.md) deixa a nota de voz para cá.
- Controle do kill switch `voice` na tela "Agente: visão", com efeito imediato, para o `owner` (com step-up) e a operação ([onde cada configuração é editada](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#onde-cada-configuração-é-editada)).
- Estado "Voz indisponível" na barra superior, com o kill switch `voice` ligado ou o provider fora; clicar leva à causa ([arquitetura de informação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação)). O estado chega pelo evento SSE `agent_status.updated`, que passa a cobrir a voz pausada ([frontend, inbox em tempo real](../../../../03-arquitetura/frontend.md#inbox-em-tempo-real-sse)).

Qualidade e operação:

- Grader determinístico de ida e volta TTS → transcrição, que compara números, valores, datas e horas, na suíte de evals ([PRD 7.4](../../../../02-requisitos/system-prd/07-agent-runtime.md#74-eval-framework-e-promotion-gates); [evals e promotion gates](../../../../03-arquitetura/agent-runtime.md#evals-e-promotion-gates)). O [MS-16](../../2-p0-tecnico/proj-1-core-e-agente/ms-16-evals-do-agente.md) deixa os evals de voz para as fases de voz; a suíte de ligação é do MS-59.
- Observabilidade, parte do MS-47 na [cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade) (propostas; atribuído na revisão de 24/11/2026): métricas `tts_render_latency_ms`, `tts_fallback_total{reason}`, `tts_characters_total` e `voice_cost_micros_total` ([métricas](../../../../04-infra/observabilidade.md#métricas)); alert policies "Provider de voz com erro", na parte de TTS, e "Custo de voz fora do normal", criadas em `modules/monitoring` e conferidas em staging ([alertas](../../../../04-infra/observabilidade.md#alertas), onde ficam condições, severidades e runbook). Sem dashboard nem SLO próprios.
- Runbook R9, parte de nota de voz, em `docs/runbooks/` (proposta, extra ao PRD 12.3; [runbooks](../../../../04-infra/observabilidade.md#runbooks); [escopo](../../../../00-visao/escopo-e-fases.md#p0-lançamento-novas-clínicas-roadmap-proj-4--prd-m3-ajustado); atribuído na revisão de 24/11/2026): provider de voz com erro, custo de voz e kill switch `voice`.

## Pronto quando

Parte do MS-47 no critério de pronto do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público), no item "Se o DEC-55 confirmar". Em divergência, vale o roadmap. Os testes de aceite estão no [PRD 13.1](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#131-matriz-mínima), os requisitos no [PRD 3.13](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#313-voz-e-ligações) e o NFR-18 no [PRD 11](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md).

- AT-26 passa: o agente responde por nota de voz e o áudio corresponde ao texto validado; com a falha do TTS em seguida, o mesmo texto sai como texto, sem silêncio nem envio duplo.
- AT-30 passa: a prévia de voz no Simulador não gera envio, ligação nem reserva real.
- O Simulador não renderiza mais de 20 prévias de voz por dia no mesmo tenant.
- A nota de voz está desligada por padrão: um tenant novo tem `agent.voice.reply_mode = never` e o agente só responde em texto.
- Com `reply_mode = mirror` publicado e `module.voice` ativo, o paciente que manda áudio recebe a resposta como nota de voz no WhatsApp (ogg/opus com `voice: true`, não como arquivo), na voz e na velocidade do release publicado; mudança no rascunho não tem efeito antes da publicação (SYS-VOZ-01, SYS-VOZ-04, SYS-CH-09).
- Sem `module.voice`, a publicação com `reply_mode = mirror` é recusada e a tela Voz do agente mostra o modo de resposta por voz com o cadeado do plano.
- Se a última mensagem do paciente no lote foi texto, se a resposta passa de `agent.voice.max_chars`, ou se o turno é fallback, handoff ou erro, a resposta sai em texto (SYS-VOZ-04).
- Resposta em voz com horário ofertado, valor, endereço, link ou confirmação de agendamento é seguida de uma mensagem de texto com esses dados (SYS-VOZ-03).
- Números, valores, datas e horas do texto são falados por extenso em pt-BR, e o grader de ida e volta TTS → transcrição confere esses dados na suíte de evals (SYS-VOZ-02).
- Com o kill switch `voice` ligado no tenant ou no canal, a resposta sai em texto e o console mostra "Voz indisponível"; o mesmo estado aparece com o provider fora. Acima do teto diário de voz, a resposta também sai em texto (SYS-VOZ-02).
- O kill switch `voice` é ligado e desligado só pelo `owner`, com step-up, e pela operação.
- Um retry do `message-send` não renderiza de novo nem envia duas vezes: reaproveita o `media_objects` e a `outbound_key`.
- NFR-18 medido pela métrica `tts_render_latency_ms`: o render acrescenta no máximo 5 s ao p95 do NFR-03, e acima de 8 s o texto sai sem áudio.
- Cada nota enviada grava `tts_characters` em `usage_records` (SYS-VOZ-04).
- Na conversa do console, a nota de voz do agente toca no player e mostra o texto falado (F-ATD-17).
- Na tela Voz do agente, a clínica ouve a prévia de cada voz pronta, escolhe voz, velocidade e modo de resposta no rascunho; `staff` edita o rascunho e só o `owner` publica; a primeira publicação com voz exige o teste no Simulador, como no gate de `agent.*` (F-CFG-14; [ciclo de vida](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md)).
- O teste de contrato do adapter Google Cloud TTS passa no CI (NFR-15). Nas fixtures, a chamada ao provider leva só o texto a falar e o ID da voz, sem nome, telefone nem ID de contato (ADR 0026, item 10).
- As alert policies "Provider de voz com erro" (parte de TTS) e "Custo de voz fora do normal" recebem as métricas em staging, e a parte de nota de voz do runbook R9 está em `docs/runbooks/`.
- As pendências do campo `blocked_by` estão resolvidas (DEC-55, DEC-58, DEC-60, ACE-28, VER-63; ACE-33 item 9 se houver remux), a VAL-44 e a VAL-45 estão respondidas na etapa do PROJ-4b (campo `resolves`), e o que foi decidido está entregue como descrito nos docs de arquitetura. A VER-63 fechada é condição do critério do roadmap. Status em [pendências](../../../../pendencias/README.md).

## Fora do escopo

- Clone de voz da equipe, escolha do clone em `agent.voice.voice_ref`, adapter ElevenLabs e vozes equivalentes na ElevenLabs, ligações recebidas, serviço `voice`, seção `agent.voice.calls`, kill switch `calls`, cartão de ligação na conversa, métricas `call_*`, alertas de ligação e de clone, parte de ligações do alerta "Provider de voz com erro" e parte de ligações e clone do runbook R9 (atribuído na revisão de 24/11/2026): [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md), no P1 (DEC-55, DEC-56). O MS-59 depende deste milestone.
- Ligação feita pelo agente e telefone comum: [MS-65](../../6-p2/proj-6-otimizacao-e-integracoes/ms-65-ligacao-feita-pelo-agente-e-telefone-comum.md), no P2.
- Piso mais forte da declaração de IA na ligação e com voz clonada (DEC-57, JUR-34): [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md).
- Transcrição do áudio que o paciente manda (SYS-AI-09, `LLMProvider.transcribe`): [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md). Áudio gravado pela equipe e envio de mídia (F-ATD-06, SYS-CH-09 nos demais tipos): [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) e [MS-31](../../2-p0-tecnico/proj-3a-console-novo/ms-31-inbox-com-realtime.md).
- Validador de saída e pipeline do turno: [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md). Simulador: [MS-15](../../2-p0-tecnico/proj-1-core-e-agente/ms-15-sandbox.md). Aqui entra só o passo de render no envio e a prévia.
- Tabela `kill_switches` e os alvos `agent` e `all_outbound`: [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md). Aqui entra só o alvo `voice`.
- Planos, gating por plano no backend, tabela `usage_records` e medição de uso: [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md). Em que plano a voz entra: DEC-58.
- Registro de operações de tratamento e lista de subprocessadores com o Google Cloud TTS (JUR-15, [jurídico](../../../../pendencias/juridico.md)): [MS-43](../proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md), na parte do registro.
- Plano B de provider (Cartesia, TTS próprio em GPU) atrás da mesma interface: sem milestone (ADR 0026, item 9; [R-29](../../../riscos.md#registro)).
