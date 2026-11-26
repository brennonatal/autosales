# Agenda

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  calendar_connections ||--o{ calendar_mappings : "agendas"
  professionals ||--o| calendar_mappings : "agenda do profissional"
  calendar_mappings ||--o{ calendar_busy_blocks : "ocupação externa"
  professionals ||--o{ verified_slots : "oferta"
  verified_slots ||--o{ appointment_intents : "escolhido"
  appointment_intents }o--o| appointments : "cria ou altera"
  contacts ||--o{ appointments : "paciente"
  professionals ||--o{ appointments : "atende"
  services ||--o{ appointments : "o quê"
  locations ||--o{ appointments : "onde"
```

## `calendar_mappings`

Liga um profissional a uma agenda do provider (registro). Guarda o estado de sync e de watch.

Módulo `scheduling` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `calendar_connection_id` | uuid | N | | → `calendar_connections` |
| `professional_id` | uuid | N | | → `professionals` |
| `provider_calendar_id` | text | N | | |
| `status` | text | N | `'active'` | `active`, `paused`, `archived` |
| `sync_token` | text | S | | `syncToken` do Google. Não é credencial |
| `last_synced_at` | timestamptz | S | | `data_freshness_at` da ocupação |
| `last_full_sync_at` | timestamptz | S | | |
| `watch_channel_id` | text | S | | `UNIQUE`. Resolve o webhook |
| `watch_resource_id` | text | S | | |
| `watch_token_hash` | bytea | S | | Valida `X-Goog-Channel-Token` |
| `watch_expires_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, professional_id, provider_calendar_id)` (PRD 5.2); `UNIQUE (tenant_id, professional_id) WHERE status = 'active'`; `UNIQUE (tenant_id, id, professional_id)` (alvo das FKs compostas de `calendar_busy_blocks` e `appointments`).

## `calendar_busy_blocks`

Intervalos ocupados nas agendas mapeadas, mantidos pelo sync e pela reconciliação. A agenda do console lê daqui sem chamar o Google. Sem título nem participantes.

Módulo `scheduling` · Dados — · Retenção TRANSACIONAL (janela móvel: passado de 30 dias, futuro até o horizonte de oferta)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `calendar_mapping_id` | uuid | N | | → `calendar_mappings` |
| `professional_id` | uuid | N | | Cópia de `calendar_mappings.professional_id`, na FK composta `(tenant_id, calendar_mapping_id, professional_id)` |
| `provider_event_id` | text | N | | ID da instância (eventos recorrentes) |
| `starts_at`, `ends_at` | timestamptz | N | | |
| `is_all_day` | boolean | N | false | Regra de dia inteiro no [ADR 0014](../../adr/0014-calendar-provider-google.md) |
| `transparency` | text | N | `'opaque'` | `opaque`, `transparent` |
| `appointment_id` | uuid | S | | → `appointments`, se o evento é da plataforma |

Constraints: `UNIQUE (tenant_id, calendar_mapping_id, provider_event_id)`. Índice `(tenant_id, professional_id, starts_at)`.

## `verified_slots`

`VerifiedSlot` do PRD 8.1: horário verificado e ofertado, com ID opaco. O agente e o console só reservam por `slot_id`; data escrita pelo modelo nunca é autoritativa.

Módulo `scheduling` · Dados — · Retenção HORAS

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `professional_id` | uuid | N | | → `professionals` |
| `service_id` | uuid | N | | → `services` |
| `location_id` | uuid | S | | → `locations` |
| `mode` | text | N | | `in_person`, `online` |
| `starts_at`, `ends_at` | timestamptz | N | | |
| `fetched_at`, `expires_at` | timestamptz | N | | TTL de `scheduling.slot_ttl_s` |
| `config_release_id` | uuid | N | | → `config_releases` |
| `conversation_id` | uuid | S | | → `conversations` (oferta do agente) |

Índice `(expires_at)` para limpeza.

## `appointment_intents`

Comando idempotente de reservar, remarcar ou cancelar (PRD 8.2). Registra a tentativa antes da chamada ao provider.

Módulo `scheduling` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `action` | text | N | | `book`, `reschedule`, `cancel` |
| `status` | text | N | `'pending'` | [`intent_status`](estados-e-enums.md#agenda) |
| `contact_id` | uuid | N | | → `contacts` |
| `appointment_id` | uuid | S | | → `appointments`, na FK composta `(tenant_id, appointment_id, contact_id)`. Em `book`, a linha em `pending_provider` criada na mesma transação do intent |
| `verified_slot_id` | uuid | S | | Sem FK: `verified_slots` tem retenção HORAS. O horário fica em `requested_*` |
| `professional_id`, `service_id` | uuid | S | | → registro |
| `requested_starts_at`, `requested_ends_at` | timestamptz | S | | |
| `previous_starts_at`, `previous_ends_at` | timestamptz | S | | Remarcação: horário antigo, para restaurar |
| `previous_provider_event_id` | text | S | | |
| `idempotency_key` | text | N | | Determinística por ação: `book:{contact_id}:{verified_slot_id}`, `reschedule:{appointment_id}:{version}:{verified_slot_id}`, `cancel:{appointment_id}:{version}` |
| `input_hash` | bytea | N | | Mesma chave com entrada diferente: 409 |
| `provider_correlation_key` | text | N | | Gravada no evento externo para busca após timeout |
| `source` | text | N | | [`actor_type`](estados-e-enums.md#atores): `agent`, `staff` |
| `requested_by_user_id` | uuid | S | | → `users` |
| `tool_call_id` | uuid | S | | → `tool_calls` |
| `config_release_id` | uuid | N | | → `config_releases` |
| `cancel_reason` | text | S | | Código; texto livre vai para `notes` |
| `error_code` | text | S | | |
| `resolved_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, idempotency_key)`; `UNIQUE (tenant_id, contact_id, service_id) WHERE action = 'book' AND status IN ('pending','needs_reconciliation')` (um `book` não resolvido por contato e serviço). Índice `(tenant_id, status) WHERE status IN ('pending','needs_reconciliation')`.

## `appointments`

Reserva na agenda. A state machine é a do PRD 4.3. Confirmação de presença e comparecimento são colunas separadas do estado da reserva (ACE-04).

Módulo `scheduling` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `opportunity_id` | uuid | S | | → `opportunities`, na FK composta `(tenant_id, opportunity_id, contact_id)`: a oportunidade é do mesmo contato |
| `professional_id` | uuid | N | | → `professionals` |
| `service_id` | uuid | N | | → `services` |
| `location_id` | uuid | S | | → `locations`. Obrigatório se `mode = 'in_person'` |
| `mode` | text | N | | `in_person`, `online` |
| `status` | text | N | `'requested'` | [`appointment_status`](estados-e-enums.md#agenda) |
| `status_changed_at` | timestamptz | N | now() | |
| `starts_at`, `ends_at` | timestamptz | N | | `CHECK (ends_at > starts_at)` |
| `blocked_from`, `blocked_until` | timestamptz | N | | Com buffers do serviço |
| `timezone` | text | N | | Fuso da unidade no momento da reserva |
| `created_via` | text | N | | [`actor_type`](estados-e-enums.md#atores): `agent`, `staff`. A pessoa da equipe é o `requested_by_user_id` do intent `book` |
| `meeting_url` | text | S | | Link de vídeo (online) |
| `calendar_mapping_id` | uuid | S | | → `calendar_mappings`, na FK composta `(tenant_id, calendar_mapping_id, professional_id)`: a agenda é do profissional da reserva |
| `provider_event_id` | text | S | | |
| `provider_etag` | text | S | | |
| `external_status` | text | S | | Status cru do provider |
| `last_verified_at` | timestamptz | S | | Exibido como "Verificado às" |
| `idempotency_key` | text | N | | Do intent que criou |
| `attendance_confirmed_at` | timestamptz | S | | Paciente confirmou que vem (F-AGN-05) |
| `attendance_confirmation_source` | text | S | | `staff`, `contact_reply`. No P0 técnico só `staff` é gravado; `contact_reply` entra no P0 lançamento, gravado pelo botão "Confirmo presença" do lembrete de consulta, só com o agendamento em `confirmed` (DEC-76, decidido em 25/11/2026) |
| `attendance_source` | text | S | | `manual_verified`, `check_in`, `trusted_provider` (PRD 5.4). Exigido em `attended`, `no_show`. No P0 técnico só `manual_verified` é gravado ([escopo](../../00-visao/escopo-e-fases.md#p0-técnico-núcleo--capacidades-da-v0)); `check_in` e `trusted_provider` estão reservados, sem feature no catálogo |
| `attendance_recorded_by_user_id` | uuid | S | | → `users`. Na correção de comparecimento (DEC-77), quem corrigiu; o valor anterior e o motivo ficam em `audit_logs` |
| `attendance_recorded_at` | timestamptz | S | | Na correção, quando corrigiu. A correção só é aceita até 7 dias depois de `starts_at` |
| `cancel_reason` | text | S | | Código |
| `cancelled_by_type` | text | S | | [`actor_type`](estados-e-enums.md#atores): `contact`, `staff`, `agent`, `system`, mais `external_calendar`. A pessoa da equipe é o `requested_by_user_id` do intent `cancel` |
| `config_release_id` | uuid | S | | Release do slot |
| `version` | int | N | 1 | |

Constraints:

- `UNIQUE (tenant_id, idempotency_key)`.
- `UNIQUE (tenant_id, id, contact_id)`: alvo das FKs compostas de quem copia o contato do agendamento (`appointment_intents`, `patient_documents`, `procedure_consents`, `clinical_notes`).
- `UNIQUE (tenant_id, calendar_mapping_id, provider_event_id) WHERE provider_event_id IS NOT NULL`.
- `CHECK (status NOT IN ('attended','no_show') OR attendance_source IS NOT NULL)`.
- Sem sobreposição no mesmo profissional entre reservas vivas: `EXCLUDE USING gist (tenant_id WITH =, professional_id WITH =, tstzrange(blocked_from, blocked_until) WITH &&) WHERE (status IN ('requested','pending_provider','confirmed','reschedule_pending','cancel_pending','needs_reconciliation'))`. Aceito em ACE-03 (10/11/2026): barreira de exclusividade no banco, junto da intent idempotente e da revalidação no provider; não há advisory lock de agenda ([ADR 0014](../../adr/0014-calendar-provider-google.md)). Encaixe intencional, se a clínica precisar, vira flag do serviço e entra por ADR. A pergunta é a VER-13, respondida no MS-90; o ADR, se houver, é escrito no MS-94.

Índices: `(tenant_id, professional_id, starts_at)`; `(tenant_id, starts_at)` (agenda do dia); `(tenant_id, contact_id, starts_at DESC)`; `(tenant_id, status) WHERE status = 'needs_reconciliation'`.

Não há exclusão: "excluir" da v0 vira `cancelled` auditado (F-AGN-03).
