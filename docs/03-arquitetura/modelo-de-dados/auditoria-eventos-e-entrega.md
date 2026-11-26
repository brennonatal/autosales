# Auditoria, eventos e entrega

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

Infraestrutura de consistência ([ADR 0008](../../adr/0008-filas-outbox-cloud-tasks.md), [Backend](../backend-e-modulos.md#outbox-e-filas)).

```mermaid
erDiagram
  outbox }o--o| domain_events : "publica"
  domain_events ||--o{ consumer_dedup : "consumido uma vez"
  tenants ||--o{ idempotency_keys : "mutações"
  tenants ||--o{ audit_logs : "trilha"
  provider_event_dedup ||--|| inbound_events : "aceito uma vez"
```

## `outbox`

Task a enfileirar no Cloud Tasks, gravada na mesma transação da mudança.

Módulo `core` · Dados — · Retenção OPERACIONAL (7 dias após `done`; `dead` até tratado) · `tenant_id` nulo só em task de plataforma · PK `id`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | |
| `tenant_id` | uuid | S | | → `tenants` |
| `kind` | text | N | | Tipo da task e fila |
| `dedup_key` | text | N | | Chave de dedup do efeito |
| `enqueue_generation` | smallint | N | 0 | Nome da task = hash(`dedup_key`:`enqueue_generation`). Incrementa só no replay de `dead` e no reenvio de `enqueued` perdida ([ADR 0008](../../adr/0008-filas-outbox-cloud-tasks.md)) |
| `payload` | jsonb | N | | IDs e dados mínimos. Sem conteúdo |
| `schema_version` | smallint | N | 1 | Versão do formato do `payload` (proposta da revisão de infraestrutura de 12/11/2026, ACE-38). Coluna, não campo do JSON, para saber quando um leitor antigo pode sair ([formato em duas fases](../../04-infra/ambientes-e-deploy.md#formato-novo-em-duas-fases)) |
| `domain_event_id` | uuid | S | | Evento que originou, se houver |
| `trace_context` | text | S | | `traceparent` W3C do span que gravou a linha (proposta da revisão de infraestrutura de 12/11/2026, ACE-42; [observabilidade](../../04-infra/observabilidade.md#traces)) |
| `schedule_at` | timestamptz | N | now() | |
| `status` | text | N | `'pending'` | [`outbox_status`](estados-e-enums.md#automação-e-entrega) |
| `attempts` | smallint | N | 0 | |
| `last_error_code` | text | S | | |
| `enqueued_at`, `done_at` | timestamptz | S | | |
| `created_at` | timestamptz | N | now() | |

Constraints: `UNIQUE (dedup_key)`. Índices: `(schedule_at) WHERE status = 'pending'` (claim por `schedule_at <= now()`); `(enqueued_at) WHERE status = 'enqueued'`; `(tenant_id, status) WHERE status = 'dead'`.

## `consumer_dedup`

Efeito de consumidor aplicado uma vez, na mesma transação do efeito. É o `inbox_dedup` do PRD 5.2.

PK `(consumer, event_id)`. Colunas: `tenant_id`, `processed_at`. Módulo `core` · Dados — · Retenção OPERACIONAL (30 dias, maior que a janela de retry).

## `idempotency_keys`

Mutação HTTP crítica com `Idempotency-Key` (PRD 6.3).

Módulo `core` · Dados — · Retenção OPERACIONAL (24 h)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `operation_type` | text | N | | `operation_id` da rota |
| `idempotency_key` | text | N | | |
| `request_hash` | bytea | N | | Corpo diferente com a mesma chave: 409 `IDEMPOTENCY_CONFLICT` |
| `user_id` | uuid | S | | → `users` |
| `status` | text | N | `'in_progress'` | `in_progress`, `completed`. Repetição com a original em `in_progress`: 409 `IDEMPOTENCY_IN_PROGRESS`; `in_progress` com `updated_at` de mais de 60 s é órfã e pode ser retomada ([backend](../backend-e-modulos.md#idempotência); decidido em 25/11/2026) |
| `response_status` | smallint | S | | |
| `response_body` | jsonb | S | | Só IDs e estados; nada de conteúdo |
| `expires_at` | timestamptz | N | | |

Constraints: `UNIQUE (tenant_id, operation_type, idempotency_key)`. Índice `(expires_at)`.

## `cron_runs` (global)

Execução de cada cron do Cloud Scheduler (proposta da revisão de infraestrutura de 12/11/2026, ACE-42). Base do alerta de cron parado: o `outbox-sweep` calcula `cron_last_success_age_s` daqui ([gcp-topologia](../../04-infra/gcp-topologia.md#cloud-scheduler), [observabilidade](../../04-infra/observabilidade.md#alertas)).

Módulo `core` · Dados — · Retenção OPERACIONAL (30 dias) · PK `id`

Colunas: `name text` (nome do cron), `status` (`running`, `succeeded`, `failed`), `started_at`, `finished_at`, `tasks_enqueued integer` (crons em fan-out), `error_code`. Índice `(name, finished_at DESC) WHERE status = 'succeeded'`.

## `domain_events`

Journal de eventos selecionados (PRD 5.4, 6.5). Não é event sourcing. Fonte de timeline, de consumidores e do rebuild de projeções.

Módulo `core` (cada módulo grava os próprios eventos via `core`) · Dados — (payload mínimo, sem PII) · Retenção JOURNAL · Append-only · PK `(tenant_id, id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `event_type` | text | N | | `appointment.booked`... Validado contra o registro de schemas (`events.py` de cada módulo), sem `CHECK` |
| `schema_version` | smallint | N | | |
| `aggregate_type` | text | N | | |
| `aggregate_id` | uuid | N | | |
| `payload` | jsonb | N | | IDs e estados |
| `actor_type` | text | N | | [`actor_type`](estados-e-enums.md#atores): `staff`, `platform_user`, `agent`, `system`, `contact` |
| `actor_id` | uuid | S | | |
| `correlation_id`, `causation_id` | text | S | | |
| `occurred_at` | timestamptz | N | | |
| `recorded_at` | timestamptz | N | now() | |

Índices: `(tenant_id, occurred_at, event_type)` (PRD 5.3); `(tenant_id, aggregate_type, aggregate_id, occurred_at)`.

## `audit_logs`

Quem fez o quê (NFR-07, F-PRV-04). Append-only: o papel de runtime só tem `INSERT` e `SELECT`. A policy version do NFR-07 fica no registro mutado ([`policy_version` em cada decisão](../configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão)), não nesta tabela (decidido em 25/11/2026).

Módulo `policy` · Dados — (`metadata_redacted` sem PII) · Retenção LEGAL · `tenant_id` nulo só em ação de plataforma sem tenant · PK `id`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | |
| `tenant_id` | uuid | S | | |
| `actor_type` | text | N | | [`actor_type`](estados-e-enums.md#atores): `staff`, `platform_user`, `agent`, `system`, `contact` |
| `actor_id` | uuid | S | | |
| `support_grant_id` | uuid | S | | → `support_grants` |
| `action` | text | N | | `appointment.cancel`, `config.publish`, `membership.role_change`, `support.content_read`... |
| `resource_type` | text | N | | |
| `resource_id` | uuid | S | | |
| `decision` | text | S | | `allowed`, `denied` (decisões de policy) |
| `decision_rule` | text | S | | |
| `reason` | text | S | | Motivo informado |
| `step_up` | boolean | N | false | MFA exigido e cumprido |
| `metadata_redacted` | jsonb | N | `'{}'` | Antes e depois sem PII; JSON Patch de configuração |
| `correlation_id` | text | S | | |
| `occurred_at` | timestamptz | N | now() | |

Índices: `(tenant_id, occurred_at DESC)`; `(tenant_id, resource_type, resource_id, occurred_at)`; `(actor_id, occurred_at)`.
