# Agente

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  conversations ||--o| agent_memory : "memória curta"
  conversations ||--o{ agent_turns : "turnos"
  sandbox_sessions ||--o{ agent_turns : "turnos simulados"
  agent_turns ||--o{ tool_calls : "chama"
  agent_turns }o--|| config_releases : "release usado"
  conversations ||--o{ reply_suggestions : "copilot"
  sandbox_sessions ||--o{ sandbox_messages : "contém"
  config_releases ||--o{ eval_runs : "avaliado por"
```

## `agent_memory`

Memória curta estruturada do agente ([Agent runtime](../agent-runtime.md#memória-curta-estruturada)). JSON validado por Pydantic.

Módulo `conversations` · Dados PII e SAÚDE (resumo rolante, nome informado) · Retenção CONTEÚDO · PK `(tenant_id, conversation_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `schema_version` | int | N | | |
| `memory` | jsonb | N | | Etapa, nome informado, interesse, slots ofertados (IDs), intent pendente, resumo. Cada campo com `source` e `expires_at` |
| `version` | int | N | 1 | |
| `updated_at` | timestamptz | N | now() | |

## `agent_turns`

Um turno do agente: auditoria de versões, modelo, custo e resultado. Sem conteúdo.

Módulo `conversations` · Dados — · Retenção LEGAL (prazo de auditoria do [ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md))

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `kind` | text | N | | `reply`, `copilot`, `sandbox`, `eval`, `call` (proposta, ADR 0027: um turno por ligação, `trigger_key = call:{call_session_id}`) |
| `conversation_id` | uuid | S | | → `conversations` |
| `sandbox_session_id` | uuid | S | | Sem FK: `sandbox_sessions` tem retenção SANDBOX, mais curta |
| `trigger_key` | text | N | | Derivado da task. Dedup permanente do turno |
| `phase` | text | N | `'planning'` | [`turn_phase`](estados-e-enums.md#agente) |
| `outcome` | text | S | | [`turn_outcome`](estados-e-enums.md#agente) |
| `config_release_id` | uuid | S | | → `config_releases`. Nulo só em sandbox sobre rascunho |
| `platform_bundle_version` | text | N | | |
| `effective_hash` | bytea | N | | Hash da configuração efetiva. Identifica também o rascunho usado no sandbox |
| `canary` | boolean | N | false | |
| `model_profile`, `provider`, `model` | text | N | | |
| `input_tokens`, `output_tokens`, `cached_tokens` | int | N | 0 | |
| `llm_calls`, `tool_call_count` | smallint | N | 0 | |
| `cost_micros` | bigint | N | 0 | |
| `cost_currency` | char(3) | N | `'USD'` | |
| `started_at` | timestamptz | N | now() | |
| `finished_at` | timestamptz | S | | |
| `latency_ms` | int | S | | Do fechamento do buffer até a primeira mensagem (NFR-03). Nulo em `call`: a latência por fala vai em métrica (`call_response_latency_ms`) |

Constraints: `UNIQUE (tenant_id, trigger_key)`; `CHECK (num_nonnulls(conversation_id, sandbox_session_id) <= 1)`; `CHECK (kind = 'sandbox' OR config_release_id IS NOT NULL)`; `kind = 'reply'` exige `conversation_id`. Índices `(tenant_id, conversation_id, started_at)`; `(tenant_id, started_at)`.

## `tool_calls`

Cada chamada de ferramenta de um turno, com a decisão de policy.

Módulo `conversations` · Dados PII (argumentos e resultado) · Retenção LEGAL para metadado, CONTEÚDO para `arguments` e `result`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `turn_id` | uuid | N | | → `agent_turns` |
| `seq` | smallint | N | | Ordem no turno |
| `tool_name` | text | N | | |
| `status` | text | N | | [`tool_call_status`](estados-e-enums.md#agente) |
| `policy_rule` | text | S | | Regra que autorizou ou negou |
| `config_release_id` | uuid | S | | → `config_releases`. Mesmo valor do turno; nulo só em turno de sandbox sobre rascunho (checado no caso de uso) |
| `idempotency_key` | text | S | | Para tools com efeito |
| `arguments`, `result` | jsonb | S | | Nulos após o expurgo |
| `error_code` | text | S | | |
| `started_at`, `finished_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, turn_id, seq)`.

## `reply_suggestions`

Rascunho de resposta pedido pela equipe (F-ATD-12). Nada é enviado sem a pessoa.

Módulo `conversations` · Dados SAÚDE · Retenção CONTEÚDO

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `turn_id` | uuid | N | | → `agent_turns` (`kind = 'copilot'`) |
| `requested_by_user_id` | uuid | N | | → `users` |
| `text` | text | S | | Nulo após expurgo |
| `status` | text | N | `'generated'` | `generated`, `used`, `edited_and_used`, `discarded` |
| `sent_message_id` | uuid | S | | Mensagem que resultou |

## `sandbox_sessions` e `sandbox_messages`

Conversa simulada (F-IAG-09). Nunca usa credencial de produção e nunca vira `conversations`, para não entrar em métrica.

Módulo `conversations` · Dados SAÚDE (texto digitado pela equipe) · Retenção SANDBOX

| Tabela | Colunas | Constraints |
|---|---|---|
| `sandbox_sessions` | `created_by_user_id` → `users`; `config_source text` (`draft`, `candidate`, `active`); `config_release_id` → `config_releases` (nulo para `draft`); `status` (`active`, `closed`); `expires_at` | Índice `(tenant_id, created_by_user_id, created_at)` |
| `sandbox_messages` | `session_id` → `sandbox_sessions`; `role` (`tester`, `agent`); `body text`; `tool_trace jsonb` (tools que seriam chamadas); `turn_id` → `agent_turns` | Índice `(tenant_id, session_id, created_at)` |

## `eval_runs`

Execução de suíte de avaliação contra um candidato (gate de publicação). Datasets ficam no Git, anonimizados ([Agent runtime](../agent-runtime.md#evals-e-promotion-gates)).

Módulo `conversations` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `config_release_id` | uuid | N | | → `config_releases` |
| `baseline_release_id` | uuid | S | | → `config_releases` |
| `platform_bundle_version` | text | N | | |
| `suites` | text[] | N | | |
| `trigger` | text | N | | `publish_gate`, `rollback_check`, `bundle_change`, `manual` |
| `status` | text | N | `'queued'` | `queued`, `running`, `passed`, `failed`, `error` |
| `metrics` | jsonb | S | | Métricas do PRD 7.4 |
| `started_at`, `finished_at` | timestamptz | S | | |
