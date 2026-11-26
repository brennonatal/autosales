# Catálogo: agente

Parte do [Catálogo de configurações](../configuracoes.md#catálogo-de-configurações), que traz a legenda de escopo e os tipos compartilhados (`WeeklySchedule`, `Money`, `Ref<X>`).

## Persona do agente (`agent.persona`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `agent.persona.name` | string 1..40 | obrigatório | T | Sim | Nome do agente |
| `agent.persona.tone` | enum `formal`, `neutral`, `warm` | `neutral` | T | Sim | Registro da linguagem |
| `agent.persona.style_notes` | texto ≤ 600 | null | T | Sim | Orientação livre de estilo, tratada como estilo e nunca como regra |
| `agent.persona.greeting` | texto ≤ 300 | null (texto do template de sistema) | T, C (`override`) | Sim | Primeira mensagem |
| `agent.persona.time_of_day_salutation` | bool | true | T | Sim | Abre a primeira mensagem com "Bom dia", "Boa tarde" ou "Boa noite" no fuso da unidade. Também disponível como placeholder `{salutation_by_time}` |
| `agent.persona.reply_language` | `{mode: fixed\|match_contact, default: pt-BR\|en\|es, allowed[]: pt-BR\|en\|es}` | `{fixed, pt-BR, [pt-BR]}` | T | Sim | Idioma das respostas do agente. `match_contact` responde no idioma do contato se estiver em `allowed`, senão em `default`. Independe de `clinic.locale` |
| `agent.persona.message_style` | `{max_chars_per_message: 80..1000, split_into_blocks: bool, emoji: none\|light\|moderate}` | `{300, true, light}` | T | Sim | Divisão em blocos (F-IAG-04) |
| `agent.persona.ai_disclosure` | enum `when_asked`, `first_message` | `when_asked`; piso G `when_asked` (DEC-15, decisão do Dono sujeita a aval jurídico, JUR-35) | G, T (`restrict`) | Sim | Como o agente responde se perguntarem se é IA |
| `agent.persona.examples[]` | até 10 de `{situation, good, avoid}`, com placeholders | [] | T | Sim | Exemplos de tom; lint de dado pessoal |
| `agent.persona.fallback_replies` | `{video, unsupported_media, safe_failure, call_unavailable, provider_delay}` | textos do template de sistema | T | Sim | Respostas padrão (F-IAG-02, F-IAG-08). `call_unavailable`: ligação que o agente não atende (proposta, ADR 0027). `provider_delay`: aviso de espera com o LLM indisponível (proposta, [ADR 0033](../../adr/0033-fallback-de-llm-e-modo-degradado.md)). |

## Policy do agente (`agent.policy`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `agent.policy.enabled_actions` | subconjunto de `answer_faq`, `offer_slots`, `book`, `reschedule`, `cancel`, `save_contact_name`, `update_opportunity`, `classify_outcome`, `handoff`, `send_consent_term` (PROJ-4, proposta, ACE-25; exige `module.consent_terms`), `request_payment` (P1, MS-56; exige `services[].payment`) | todas as ações da fase vigente | G, T (`restrict`) | Sim | Tools liberadas ([Tools tipadas](../agent-runtime.md#tools-tipadas)). `handoff` não pode ser desligada |
| (fixo) ações proibidas | `diagnose`, `prescribe`, `recommend_treatment`, `modify_price`, `offer_discount` | — | G | Bundle | Negadas pelo `PolicyDecisionService` em qualquer tenant (PRD 7.2) |
| `agent.policy.collect_fields` | subconjunto de `name`, `service_interest`, `preferred_period`, `how_found_us`, mais os campos ligados em `privacy.contact_optional_fields` (`birth_date`, `city`) | [`name`, `service_interest`] | T | Sim | Coleta mínima. Campo opcional só é coletável se estiver ligado em `privacy`, que exige base legal |
| `agent.policy.non_patient_handling` | enum `classify_and_stop`, `classify_and_reply` | `classify_and_stop` | T | Sim | Fornecedor, vaga e similares: classifica e encerra ou responde uma vez |
| `agent.policy.inbound_debounce_s` | int 2..30 | 10 (proposta; v0: 15 e 5 por clínica; final pelo eval) | T | Sim | Espera por mensagens em sequência |
| `agent.policy.debounce_max_wait_s` | int 5..60 | 30 | G, T (`clamp`) | Sim | Teto desde a primeira mensagem do lote (F-IAG-03) |
| `agent.policy.context_messages` | int 10..60 | 30 | G, T (`clamp`) | Sim | Histórico no contexto |
| `agent.policy.max_tool_calls_per_turn` | int 1..8 | 8 (teto G, PRD 7.2) | G, T (`clamp`) | Sim | Limite do loop |
| `agent.policy.max_turns_per_conversation_hour` | int 1..60 | 20 | G, T (`clamp`) | Sim | Acima disso, handoff (anti-loop) |
| `agent.policy.max_llm_calls_per_turn` | int ≥ 1 | provisório do bundle (MS-13); valor final pelo eval (VAL-66, parte b) | G, T (`clamp`) | Sim | Teto de chamadas de LLM no turno. Acima dele, resposta segura e handoff ([budgets](../agent-runtime.md#budgets-e-limites)) (decidido em 25/11/2026) |
| `agent.policy.max_output_tokens_per_turn` | int ≥ 1 | provisório do bundle (MS-13); valor final pelo eval (VAL-66, parte b) | G, T (`clamp`) | Sim | Teto de tokens de saída somados no turno. Acima dele, resposta segura e handoff (decidido em 25/11/2026) |
| `agent.policy.max_conversation_cost_micros` | int, micros de USD | provisório do bundle (MS-13); valor final pelo eval (VAL-66, parte b) | G, T (`clamp`) | Sim | Teto do custo de LLM acumulado da conversa (soma de `agent_turns.cost_micros`). Acima dele, handoff e evento (decidido em 25/11/2026) |
| `agent.policy.daily_llm_cost_cap_micros` | int, micros de USD | do plano | P, T (`clamp`) | Sim | Mesma unidade de `agent_turns.cost_micros` (moeda dos providers), sem câmbio no corte. Acima disso, agente só faz handoff. O que soma (tipos de turno, mídia; Simulador fora): [budgets](../agent-runtime.md#budgets-e-limites) |
| `agent.policy.daily_voice_cost_cap_micros` | int, micros de USD | do plano | P, T (`clamp`) | Sim | Teto diário de voz (TTS e minutos), separado do teto de LLM (proposta, ADR 0026). Acima dele, a nota sai em texto e a ligação recebe `call_unavailable` |
| `agent.policy.model_profile` | `Ref<model_profiles>` do bundle | default do bundle | G, P; T só pela operação | Sim | Provider, modelo e parâmetros ([ADR 0012](../../adr/0012-provider-de-llm.md)). Primário e secundário de provider independente, os dois aprovados no eval (proposta, [ADR 0033](../../adr/0033-fallback-de-llm-e-modo-degradado.md)) |

## Voz do agente (`agent.voice`)

Proposta ([ADR 0026](../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-28). Fases em DEC-55. Segue o gate de `agent.*`.

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `agent.voice.voice_ref` | `preset:<key>` do bundle ou `clone:<Ref<voice_clones>>` | preset padrão do bundle | T, C (`override`) | Sim | Voz da nota de voz e da ligação. Clone revogado cai no preset padrão na hora, sem release |
| `agent.voice.speed` | float 0,8..1,2 | 1,0 | T | Sim | Velocidade da fala |
| `agent.voice.reply_mode` | enum `never`, `mirror` | `never` | T (gate `module.voice`) | Sim | `mirror`: responde em nota de voz quando a última mensagem do paciente no lote do debounce foi áudio |
| `agent.voice.max_chars` | int 100..600 | 400 (teto G 600) | G, T (`clamp`) | Sim | Resposta maior sai só em texto |
| (fixo) texto acompanhante | horários ofertados, valores, endereço, links, confirmação | — | G | Bundle | Vão também em texto, compostos por código |
| `agent.voice.calls.enabled` | bool | false | T (gate `module.voice_calls`) | Sim | O agente atende ligações. Só tem efeito no número com ligações habilitadas (controle operacional) |
| `agent.voice.calls.greeting` | texto ≤ 300, com `{ai_disclosure}` e `{transcription_notice}` | texto do template de sistema | G, T (`restrict`) | Sim | Primeira fala, composta por código (DEC-57) |
| `agent.voice.calls.max_duration_s` | int 60..600 | 300 (teto G 600) | G, T (`clamp`) | Sim | Ao atingir: despedida fixa e handoff |
| `agent.voice.calls.outbound_purposes` | subconjunto de `confirm`, `reschedule`, `callback_requested` | [] | T (gate `module.voice_calls`, PROJ-6) | Sim | Finalidades da ligação feita pelo agente |
| (fixo) gravação | só transcrito | — | G | Bundle | O áudio da ligação não é guardado (JUR-28) |

Fallback em `agent.persona.fallback_replies.call_unavailable`. Teto de custo em `agent.policy.daily_voice_cost_cap_micros`. Habilitar ligações num número e os kill switches `voice` e `calls` são controle operacional, não release (lição L13).

## Base de respostas aprovadas (`knowledge`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `knowledge.entries[].id` | UUID | gerado | T | Sim | Referência estável |
| `knowledge.entries[].kind` | enum `faq`, `fact`, `notice` | `faq` | T | Sim | `notice` é aviso temporário (campanha, recesso) |
| `knowledge.entries[].question` | texto ≤ 300 | obrigatório em `faq` | T | Sim | Pergunta típica |
| `knowledge.entries[].answer` | texto ≤ 1500 | obrigatório | T | Sim | Fato que o agente pode afirmar |
| `knowledge.entries[].service_ids` | `Ref<services>[]` | [] | T, S | Sim | Escopo do fato |
| `knowledge.entries[].valid_from`, `valid_until` | timestamp | null | T | Sim | Fora da vigência, sai do contexto sozinho (F-CFG-08) |

Limites (ACE-05, 10/11/2026): 300 entradas e 60 mil caracteres no total por release.

## Handoff (`handoff`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| (fixo) pedido explícito, conteúdo clínico ou urgente | — | sempre | G | Bundle | Transfere sempre (PRD 1.3) |
| `handoff.on_complaint` | bool | true | T | Sim | Reclamação vai para humano |
| `handoff.on_price_negotiation` | bool | true | T | Sim | Pedido de desconto vai para humano |
| `handoff.after_failed_attempts` | int 1..5 | 2 | T | Sim | Agente sem progresso transfere |
| `handoff.custom_topics` | até 20 strings ≤ 120 | [] | T | Sim | Assuntos que a clínica sempre quer atender (entram no router) |
| `handoff.contact_message` | texto ≤ 300 | texto do template de sistema | T | Sim | O que o paciente ouve na transferência |
| `handoff.team_hours` | `WeeklySchedule` | igual a `opening_hours` da unidade | T, U (`override`) | Sim | Define "fora do horário da equipe" |
| `handoff.outside_team_hours_message` | texto ≤ 300 | null | T | Sim | Aviso quando ninguém da equipe está disponível |
| `handoff.auto_return_after_h` | int 1..168 ou null | null (nunca) | T | Sim | Conversa assumida volta ao agente sozinha |
| `handoff.unanswered_after_min` | int 15..1440 | 60 | T | Sim | Conversa pausada ou em handoff, sem item de handoff aberto na fila, com mensagem do paciente sem resposta há mais que isso, contado dentro de `handoff.team_hours`, vira item `unanswered_conversation` na fila de trabalho (F-ATD-16; DEC-74, decidido em 25/11/2026) |
