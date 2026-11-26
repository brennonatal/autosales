# Automação

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  scheduled_jobs }o--o| conversations : "sobre"
  scheduled_jobs }o--o| appointments : "sobre"
  scheduled_jobs }o--o| contacts : "sobre"
  scheduled_jobs }o--o| messages : "gerou"
  notification_recipients ||--o{ notification_deliveries : "recebe"
  users ||--o{ notification_deliveries : "recebe"
```

## `scheduled_jobs`

Ação futura: lembrete, reengajamento, inatividade, aniversário, expiração. Um cron por minuto move os vencidos para a `outbox`. O handler lê o release ativo na hora de executar e confere as condições de novo ([Configurações](../configuracoes/ciclo-de-vida.md)).

Módulo `messaging_automation` · Dados — · Retenção OPERACIONAL (90 dias após terminal)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `kind` | text | N | | [`job_kind`](estados-e-enums.md#automação-e-entrega) |
| `status` | text | N | `'pending'` | [`job_status`](estados-e-enums.md#automação-e-entrega) |
| `due_at` | timestamptz | N | | |
| `dedup_key` | text | N | | Formato por `kind` na tabela abaixo |
| `step_id` | text | S | | ID estável do passo no release |
| `conversation_id` | uuid | S | | → `conversations` |
| `appointment_id` | uuid | S | | → `appointments` |
| `contact_id` | uuid | S | | → `contacts` |
| `payload` | jsonb | N | `'{}'` | Só IDs e parâmetros. Sem conteúdo |
| `attempt_count` | smallint | N | 0 | |
| `executed_release_id` | uuid | S | | → `config_releases` |
| `result_message_id` | uuid | S | | → `messages`. Mensagem gerada |
| `cancel_reason` | text | S | | `appointment_cancelled`, `contact_replied`, `opted_out`, `step_removed`, `feature_disabled`, `kill_switch`... O handoff suspende o job, não o cancela ([handoff](../agent-runtime.md#handoff); decidido em 25/11/2026) |
| `last_error_code` | text | S | | |
| `finished_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, dedup_key) WHERE status IN ('pending','enqueued')`. Job terminal não bloqueia o próximo ciclo; a chave também leva o discriminador do ciclo.
Índices: `(due_at) WHERE status = 'pending'` (sweeper cross-tenant, via `claim_due_jobs`); `(tenant_id, due_at) WHERE status = 'pending' AND kind IN ('birthday','reactivation','satisfaction_survey','reengagement_after_window')` (teto por tenant dos jobs de lote, proposta, [backend](../backend-e-modulos.md#outbox-e-filas)); `(tenant_id, conversation_id) WHERE status = 'pending'` e `(tenant_id, appointment_id) WHERE status = 'pending'` (cancelar em lote).

| `kind` | `dedup_key` (proposta) |
|---|---|
| `appointment_reminder`, `attendance_confirmation_due` | `{kind}:{appointment_id}:{starts_at em epoch}:{step_id}`. Remarcação muda `starts_at`; o job antigo é cancelado e, se escapar, o handler o descarta porque o horário não confere |
| `reengagement_in_window`, `reengagement_after_window` | `{kind}:{conversation_id}:{id da última outbound}:{step_id}` |
| `inactivity_close` | `{kind}:{conversation_id}:{id da última mensagem}` |
| `handoff_auto_return` | `{kind}:{handoff_id}` |
| `satisfaction_survey` | `{kind}:{appointment_id}` |
| `birthday` | `{kind}:{contact_id}:{ano}` |
| `reactivation` | `{kind}:{contact_id}:{id do último agendamento}:{step_id}` |
| `kpi_alert_evaluation` | `{kind}:{kpi_alert_rule_id}:{data local}` |
| `post_care_document` (PROJ-4) | `{kind}:{patient_document_id}` |
| `consent_term_check` (PROJ-4, proposta, ACE-26) | `{kind}:{appointment_id}`. Vence na véspera do agendamento; remarcação cancela o job e cria outro. Termo ainda não `signed` abre item `consent_term_pending` com `dedup_key` `consent_term_pending:{appointment_id}` |
| `call_session_timeout` (PROJ-5, proposta) | `{kind}:{call_session_id}`. Fecha a sessão se o webhook pós-chamada não chegar |
| `outbound_call` (PROJ-6, proposta) | `{kind}:{contact_id}:{purpose}:{appointment_id ou conversation_id}` |

## `notification_deliveries`

Aviso enviado à equipe (navegador, WhatsApp de plantão, e-mail). Aviso por WhatsApp à equipe não é mensagem de conversa: não cria contato.

Módulo `messaging_automation` · Dados — · Retenção OPERACIONAL (90 dias)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `event` | text | N | | Mesmo enum de `notification_rules.event` + `kpi_alert` |
| `channel` | text | N | | `browser`, `whatsapp_template`, `email` |
| `recipient_user_id` | uuid | S | | → `users` |
| `recipient_id` | uuid | S | | → `notification_recipients` |
| `subject_type`, `subject_id` | text, uuid | N | | O que gerou (handoff, work item, regra de KPI) |
| `dedup_key` | text | N | | |
| `status` | text | N | `'pending'` | `pending`, `sent`, `delivered`, `failed`, `skipped` |
| `provider_message_id` | text | S | | WhatsApp |
| `message_template_id` | uuid | S | | → `message_templates` |
| `error_code` | text | S | | |

Constraints: `UNIQUE (tenant_id, dedup_key)`; `CHECK (num_nonnulls(recipient_user_id, recipient_id) = 1)`.
