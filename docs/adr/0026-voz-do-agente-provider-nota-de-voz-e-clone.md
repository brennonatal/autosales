# 0026. Voz do agente: provider, nota de voz, vozes prontas e clone

- **Status:** Proposta (provider por fase decidido no DEC-56 e controles de LGPD nos JUR-26 e JUR-27, 11/11/2026; fases em DEC-55)
- **Data:** 11/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0011](0011-segredos-kms-e-secret-manager.md), [0012](0012-provider-de-llm.md), [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md), [0019](0019-retencao-e-dados-sensiveis.md), [0027](0027-ligacoes-do-agente-pelo-whatsapp.md), PRD seção 3.13

## Contexto

- Até 10/11/2026 o plano cobria só a entrada de áudio (transcrição por `LLMProvider.transcribe`, SYS-AI-09, F-IAG-02) e o áudio gravado pela equipe (F-ATD-06). O agente não fala: não responde em nota de voz, não tem voz própria e não atende ligação. A v0 também não tem nada disso.
- Pedido do dono (11/11/2026): o agente usa mensagens de voz e ligações, com opção de clone de voz ou de vozes prontas (presets) na plataforma. ElevenLabs foi sugerida; outra opção vale se for melhor.
- Restrições do desenho: efeito externo só pelo `worker`; todo texto do agente passa pelo validador de saída (invariante 1); configuração só por release publicado; dados em `southamerica-east1`, com exceções registradas ([0002](0002-regiao-e-residencia-de-dados.md)); sem PII em log.
- Levantamento de 11/11/2026 (fontes no fim):
  - **Nenhum provider de voz processa no Brasil.** ElevenLabs: EUA por padrão; UE, Índia e Singapura só no Enterprise. Google Cloud TTS: endpoints global, us, eu e algumas regiões da Ásia e da Europa. Cartesia: não informa.
  - **O clone fica preso ao provider.** Um `voice_id` de um provider não funciona em outro.
  - **ElevenLabs, TTS:** `eleven_v4_turbo` e `eleven_flash_v2_5` a US$ 0,04 por mil caracteres; `eleven_v4` e `eleven_multilingual_v2` a US$ 0,08. Saída `opus_48000_*`. `language_code` força o idioma e a normalização. Só o Multilingual v2 nomeia "Portuguese (Brazil, Portugal)"; os demais listam `pt`, sem avaliação independente de sotaque pt-BR (não confirmado).
  - **ElevenLabs, clone:**
    - IVC: 1 a 2 min de áudio, a partir do plano Starter, com declaração de direito e consentimento; a API devolve `requires_verification`.
    - PVC: só a própria voz do dono da conta, verificada por captcha falado.
    - Slots de voz: Pro 160, Scale 660, Business 2.200.
    - Voice Library: o dono da voz pode retirá-la; sem aviso prévio, a remoção é imediata.
    - Voice Design: cria uma voz própria do workspace a partir de uma descrição.
  - **ElevenLabs, termos:**
    - A Use Policy (09/10/2026) exige consentimento explícito e informado para clonar pessoa viva, proíbe gravação de menores de 18 anos, exige revelar que é IA quando a omissão enganaria e exige acordo prévio por escrito para dado de saúde (PHI).
    - A política de privacidade (09/10/2026) permite usar entradas, saídas e voz para treino, com opt-out que só vale dali para frente. Guarda dado de voz até 3 anos após a última interação.
    - O Zero Retention Mode (ZRM) é só do Enterprise. Cobre TTS, STT e agentes, ligado por agente ou imposto no workspace inteiro. Não cobre IVC nem PVC, porque o clone precisa ficar guardado. Com ZRM, o provider não guarda transcrito nem gravação da ligação; o transcrito só sai pelo webhook pós-chamada. A doc não cita SIP (VER-61).
  - **Cartesia Sonic-3.6 (27/08/2026):** venceu o Eleven v3 em pt-BR por 67% a 27% no teste cego do próprio Cartesia (dado de concorrente). Clone instantâneo a partir do plano de US$ 5/mês.
  - **Google Chirp 3 HD:** pt-BR GA, vozes prontas, cerca de US$ 30 por milhão de caracteres. Instant Custom Voice só por allowlist e em v1beta1.
  - **Outros:** OpenAI custom voices e Azure Personal Voice exigem aprovação de acesso. Deepgram Aura-2 não tem pt-BR no TTS. PlayHT encerrou em 31/12/2025.
  - **WhatsApp:** nota de voz exige `.ogg` com Opus e `voice: true`. A doc da ElevenLabs não diz se a saída `opus_*` vem em container Ogg.
- A voz de pessoa identificada usada para clone é dado biométrico, portanto sensível (LGPD art. 5º II e art. 11). A CF (art. 5º XXVIII) protege a reprodução da voz.

## Decisão

1. **Requisito do dono, não pendência.** O agente fala com uma voz escolhida pela clínica entre **vozes prontas da plataforma** e **clone da voz de alguém da equipe**, com consentimento. Os dois modos fazem parte do plano. A fase de cada um está no DEC-55.
2. **Provider por fase (DEC-56, 11/11/2026).** A regra que decide é de LGPD: conteúdo de paciente só vai para provider de voz que não guarda o que recebe e não treina com isso (item 10).
   - **PROJ-4, nota de voz com voz pronta: Google Cloud Text-to-Speech, vozes Chirp 3 HD pt-BR.** O Google já é subprocessador pelo Cloud Data Processing Addendum (JUR-03), então não entra transferência nova. Chamado pela identidade do `worker`, sem chave. Saída `OGG_OPUS`, o formato da nota de voz no WhatsApp (VAL-45, VER-63).
   - **PROJ-5, clone e ligações: ElevenLabs Enterprise**, com ZRM imposto no workspace inteiro. A clínica que usa clone ou ligações passa a usar a ElevenLabs em toda a voz, para a nota e a ligação saírem com a mesma voz. As demais seguem no Google.
   - Vozes e modelos são confirmados pelo eval VAL-44.
3. **Interface `SpeechProvider` em `integrations`**, com implementações Google Cloud TTS (PROJ-4, só `synthesize`) e ElevenLabs (PROJ-5), e um fake para testes e Simulador. Métodos `synthesize`, `create_clone` e `delete_voice`; os métodos de ligação estão na [0027](0027-ligacoes-do-agente-pelo-whatsapp.md). O cliente do provider só é importado em `integrations` (regra no import-linter). A transcrição de entrada continua no `LLMProvider.transcribe` ([0012](0012-provider-de-llm.md)).
4. **A nota de voz sai do texto validado.** O áudio só renderiza o texto que já passou pelo validador de saída. Horários ofertados, valores, endereço, links e confirmação de agendamento vão sempre também em texto, compostos por código. Números, valores, datas e horas são normalizados em pt-BR por código antes do TTS. Erro, 8 s sem áudio, kill switch `voice` ou teto diário de voz: o mesmo texto sai como texto, nunca silêncio. O render roda no `worker`, dentro da task `message-send`.
5. **Vozes prontas da plataforma:** 4 a 6 vozes pt-BR. No PROJ-4, do catálogo Chirp 3 HD do Google. No PROJ-5, cada uma ganha uma equivalente na ElevenLabs, criada por Voice Design no workspace da plataforma, para não depender de terceiro que pode retirá-la. Voz da Voice Library só entra com aviso prévio de remoção de pelo menos 1 ano e com o webhook de remoção monitorado. Ficam no `platform_bundle` com o ID por provider (só o do provider ativo é obrigatório), para fallback ou troca sem ação da clínica.
6. **Clone só por Instant Voice Clone (IVC):**
   - só a própria voz;
   - de usuário da clínica maior de 18 anos;
   - com termo de consentimento separado do contrato de trabalho, gravação da frase de consentimento e step-up de MFA;
   - amostras apagadas do bucket de voz quando o clone fica pronto (teto de 7 dias, garantido pelo lifecycle do bucket; item 10);
   - revogação pelo locutor, pelo `owner` ou automática na desativação do usuário: vale na hora, a voz cai para a voz pronta padrão e o `worker` apaga a voz no provider.

   PVC fica fora, porque só aceita a voz do dono da conta. `requires_verification = true` deixa o clone em `needs_verification`, sem contorno.
7. **Contas:**
   - Google (PROJ-4): a API do Cloud TTS ligada no projeto de cada ambiente, num endpoint regional (`us` ou `eu`, o de menor latência no VAL-44; nunca `global`).
   - ElevenLabs (PROJ-5): um workspace Enterprise da plataforma, com ZRM imposto e opt-out de treino ligados antes do primeiro uso. Chave no Secret Manager, usada só pelo `worker`. Slots de voz e concorrência de ligações vêm do contrato (VER-61).
   - `voice_id` de cada provider no nosso Postgres sob RLS.
8. **Modelos:**
   - PROJ-4: Chirp 3 HD, `pt-BR`, saída `OGG_OPUS`;
   - PROJ-5, na ElevenLabs: `eleven_v4_turbo` (ou `eleven_flash_v2_5`), com `language_code=pt` e saída `opus_48000_64`;
   - `eleven_v4` se o eval pedir;
   - a escolha do modelo vive no `platform_bundle`.
9. **Plano B, atrás da mesma interface:**
   - Cartesia (Sonic-3.6 e clone instantâneo), se a ElevenLabs perder no VAL-44 ou no custo, e só se cumprir o item 10;
   - TTS open source em GPU própria em `southamerica-east1`, se nenhum provider cumprir o item 10;
   - trocar de provider exige regravar o clone, e o termo avisa isso.
10. **Controles de LGPD** (JUR-26 e JUR-27, e JUR-28 na [0027](0027-ligacoes-do-agente-pelo-whatsapp.md), decididos em 11/11/2026). São de infra e de produto. O texto jurídico que sobra está no fim deste item.
    - **Provider e transferência (JUR-27):**
      - Conteúdo de paciente (texto da nota, fala e transcrito da ligação) só vai a provider que não guarda e não treina: o Google Cloud TTS ou a ElevenLabs Enterprise com ZRM imposto no workspace. Sem o contrato Enterprise assinado, `module.voice_clone` e `module.voice_calls` ficam desligados em prod. Staging usa só dado sintético.
      - Contrato com a ElevenLabs: DPA com as cláusulas-padrão da ANPD (Res. CD/ANPD 19/2024), proibição de treino com dado do cliente, acordo escrito para dado de saúde (exigido pela Use Policy), exclusão de voz e de dado a pedido, aviso de incidente e lista de suboperadores.
      - Minimização: o provider recebe só o texto a falar e o ID da voz. Nome, telefone e ID de contato não vão em metadado nem em nome de agente ou de voz; agente e voz levam ID opaco.
      - Processamento fora do Brasil (Google em endpoint regional; ElevenLabs nos EUA) fica como exceção de residência com essas salvaguardas ([0002](0002-regiao-e-residencia-de-dados.md#pontos-a-validar)). A residência na UE do Enterprise não é pedida: sem decisão de adequação da ANPD, ela não muda a base da transferência.
    - **Clone, dado biométrico (JUR-26):**
      - Base legal: consentimento específico e destacado do locutor (art. 11, I), separado do contrato de trabalho e revogável sem prejuízo. Recusar ou revogar não muda nada no acesso da pessoa.
      - Amostras e gravação do consentimento ficam num bucket só de voz (`autosales-{env}-voice`), fora do bucket de mídia. O lifecycle do GCS apaga `samples/` em 7 dias mesmo se o app falhar. Soft delete desligado, para o delete ser definitivo. Data Access audit logs ligados. Upload do navegador por URL assinada de escrita; leitura e delete só pelo `sa-worker`.
      - A gravação da frase de consentimento é apagada junto com a voz. A prova que fica é o registro em `voice_clone_consents` (quem, quando, versão e hash do termo, SHA-256 da gravação) e o `audit_logs`, classe LEGAL.
      - A voz no provider é apagada pela task `voice-clone-delete` na revogação, na desativação do locutor e no fim do contrato, com a resposta do provider guardada como evidência. O cron diário `voice-orphan-sweep` lista as vozes do workspace e apaga a que não tem clone ativo no nosso banco.
    - **Fica com o jurídico, como texto:** o termo do locutor (JUR-18), a base legal do atendimento por ligação (JUR-01), o prazo de guarda da prova de consentimento (JUR-12) e a voz na lista de subprocessadores (JUR-15).

Chaves em [Configurações › Voz do agente](../03-arquitetura/configuracoes/catalogo-agente.md#voz-do-agente-agentvoice), tabelas em [Modelo de dados](../03-arquitetura/modelo-de-dados/configuracao-da-clinica.md#voice_clones), fluxo em [Agent runtime › Voz](../03-arquitetura/agent-runtime.md#voz), requisitos em PRD 3.13.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| ElevenLabs só para TTS e outro provider para ligação | O clone fica preso a um provider: voz diferente na ligação e gravação dupla |
| Cartesia como principal | Qualidade pt-BR só no benchmark do próprio Cartesia; maturidade e biblioteca menores. Fica no eval e como plano B |
| Google Chirp 3 HD para toda a voz | Escolhido para a nota com voz pronta do PROJ-4. Não serve para o PROJ-5: sem clone em GA (Instant Custom Voice em allowlist e beta) e sem agente de ligação |
| ElevenLabs Pro ou Scale, sem Enterprise | Sem ZRM, o provider pode guardar dado de voz por até 3 anos e treinar até o opt-out. Reprova no item 10 |
| ElevenLabs Enterprise já no PROJ-4 | Custo fixo de contrato antes de haver receita de voz. O Google cobre a nota com voz pronta sem transferência nova |
| OpenAI custom voices, Azure Personal Voice | Acesso só por aprovação |
| Deepgram, Fish Audio, MiniMax, Hume, PlayHT | Sem pt-BR no TTS (Deepgram); compliance incerto (Fish, MiniMax); pt-BR pouco testado (Hume); encerrado (PlayHT) |
| TTS open source em GPU própria em São Paulo (ex.: Chatterbox) | Única opção com residência total, mas exige GPU e operação de ML. Fica como saída se nenhum provider cumprir o item 10 |
| PVC da ElevenLabs | Só a voz do dono da conta, com captcha; não serve para a voz da funcionária na conta da plataforma |
| Vozes da Voice Library sem voz própria | O dono pode retirar a voz na hora e o release perde a voz |
| Áudio gerado direto pelo modelo (speech-to-speech) | O áudio não passa pelo validador de saída (invariante 1) |

## Consequências

**Positivas**
- A nota de voz entra no PROJ-4 sem infra nova e sem subprocessador novo: um passo no `message-send` e a API do Cloud TTS ligada.
- Nenhum provider de voz guarda conteúdo de paciente.
- O invariante 1 continua valendo: o áudio nunca diz nada fora do texto validado.
- As vozes prontas são da plataforma, e trocar de provider custa um adapter.

**Negativas**
- A voz é processada fora do Brasil (Google em endpoint regional; ElevenLabs nos EUA), com as salvaguardas do item 10.
- Clone e ligações dependem do contrato Enterprise com a ElevenLabs: custo fixo e negociação antes do PROJ-5.
- O ZRM não cobre o clone: o modelo da voz fica no provider até ser apagado.
- Dois providers de voz a partir do PROJ-5, com as vozes prontas mapeadas nos dois.
- O clone fica preso ao provider, e o plano do provider tem teto de slots.
- Custo variável novo, fora do orçamento GCP da ACE-24 ([custos](../04-infra/custos.md#6-voz)).

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Eval cego de TTS pt-BR: Chirp 3 HD no PROJ-4; ElevenLabs e Cartesia no PROJ-5 (VAL-44).
- [ ] `OGG_OPUS` do Google e `opus_48000_*` da ElevenLabs aceitos como nota de voz (VAL-45).
- [ ] Google Cloud TTS: texto não guardado nem usado para treino, endpoint regional com Chirp 3 HD pt-BR (VER-63).
- [ ] Itens não confirmados da ElevenLabs: ZRM com SIP e Custom LLM, preço do Enterprise, Ogg, efeito do delete, termos do IVC em conta de plataforma, PVC no Enterprise, Voice Design em pt-BR (VER-61).
- [x] Voz como dado biométrico (JUR-26) e transferência internacional, treino, retenção e PHI no provider de voz (JUR-27): decididos em 11/11/2026 por controles técnicos (item 10).
- [ ] Fase (DEC-55), planos e franquias (DEC-58), declaração de IA na voz (DEC-57, aval jurídico no JUR-34).
- [ ] Rever o provider da nota e o clone depois do eval: Chirp no PROJ-4 ou só vozes prontas da ElevenLabs com a fala checada por código; tirar o clone (DEC-60).

Fontes, lidas em 11/11/2026: elevenlabs.io/docs/models; elevenlabs.io/docs/api-reference/text-to-speech/convert; elevenlabs.io/docs/product-guides/voices/voice-library; elevenlabs.io/docs/product-guides/voices/voice-cloning/instant-voice-cloning; elevenlabs.io/docs/product-guides/voices/voice-cloning/professional-voice-cloning; elevenlabs.io/pricing; elevenlabs.io/pricing/api; elevenlabs.io/use-policy; elevenlabs.io/privacy-policy; elevenlabs.io/docs/overview/administration/data-residency; elevenlabs.io/docs/developers/resources/zero-retention-mode; cartesia.ai/blog/sonic-3.6; cartesia.ai/pricing; docs.cloud.google.com/text-to-speech/docs/chirp3-hd; docs.cloud.google.com/text-to-speech/docs/chirp3-instant-custom-voice; docs.cloud.google.com/text-to-speech/docs/endpoints; elevenlabs.io/docs/eleven-agents/customization/privacy/zrm; developers.openai.com/api/docs/guides/custom-voices; learn.microsoft.com/en-us/legal/cognitive-services/speech-service/text-to-speech/limited-access; developers.deepgram.com/docs/tts-models; developers.facebook.com/documentation/business-messaging/whatsapp/messages/audio-messages; gov.br/participamaisbrasil/ts-dados-biometricos.
