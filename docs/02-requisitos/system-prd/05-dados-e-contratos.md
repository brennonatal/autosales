# 5. Modelo de dados e contratos internos

Seção 5 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 4. State machines e fluxos de execução](04-estados-e-fluxos.md) · [6. APIs públicas e contratos das tools →](06-apis-e-tools.md)

## 5.1 Normas gerais de persistência

- IDs internos: UUIDv7 ou ULID; timestamps UTC; cada tenant guarda `timezone` IANA para exibição/regras.
- Toda tabela de negócio inclui `tenant_id`, `created_at`, `updated_at`; entidades mutáveis críticas usam `version` para optimistic concurrency.
- FKs compostas ou verificações equivalentes impedem referências acidentais entre tenants.
- Nunca usar número de WhatsApp, email ou nome como ID primário.
- PII criptografada ou protegida por mecanismos adequados; índices de busca por identificadores normalizados com escopo do tenant quando necessário.
- Mensagens brutas e anexos têm retenção configurável; campos estruturados mínimos são preferidos para CRM e analytics.
- CPF, RG e endereço do contato ficam fora do schema. Entram só por ADR próprio, com finalidade e campo cifrado (JUR-05, 10/11/2026; [ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md)).
- Outbox é escrita na **mesma transação** que a mudança de negócio; publicação downstream é assíncrona.

## 5.2 Entidades centrais e campos mínimos

Fonte do schema: [Modelo de dados](../../03-arquitetura/modelo-de-dados.md) (ACE-03, 10/11/2026). A tabela abaixo é resumo; em divergência, vale o Modelo de dados.

| Entidade | Campos relevantes / constraints |
|---|---|
| `tenants` | `id`, `name`, `timezone`, `status`. Sem `plan_id` (plano em `subscriptions`) e sem `settings_version` (configuração ativa em `config_deployments`) |
| `users` / `memberships` | `user_id`, `tenant_id`, `role`, `status`; unique `(tenant_id, user_id)` |
| `config_releases` | Release imutável da configuração: perfil da clínica, persona, vínculos serviço-profissional e grade. Substitui `clinics`, `service_professionals` e `availability_policies` |
| `locations` | Unidades da clínica (P0 lançamento, salvo VER-55) |
| `professionals` | `tenant_id`, `display_name`, `headline`, `user_id?`, `status`. Sem fuso próprio: o fuso é da clínica e da unidade |
| `services` | `tenant_id`, `label`, `default_duration_min`, `status`. Duração, buffers e preço informativo ficam no release (`services[]`) |
| `calendar_connections` | `tenant_id`, `provider`, `external_account_id`, `credential_ref`, `status` (`connection_status`) |
| `calendar_mappings` | unique `(tenant_id, professional_id, provider_calendar_id)`; `sync_token` por agenda (o watch é por agenda) |
| `contacts` | `tenant_id`, `display_name`, `name_source`, `contact_type`, `non_patient_reason`. Identificadores de canal em `contact_channel_identities`; opt-out não é coluna, é `contact_consents`. Campos opcionais só por tenant em `privacy.contact_optional_fields`, com base legal; observações viram `notes` (classe SAÚDE) (DEC-10, 10/11/2026). Sem CPF, RG e endereço (JUR-05) |
| `contact_channel_identities` | `tenant_id`, `contact_id`, `provider`, `external_id_hash`, `external_id_ciphertext`, `status` |
| `conversations` | `tenant_id`, `contact_id`, `contact_identity_id`, `channel_account_id`, `state`, `ai_mode`, `last_message_at`. Sem `agent_policy_version`: `config_release_id` vai em cada mensagem e turno |
| `messages` / `message_contents` | `tenant_id`, `conversation_id`, `direction`, `provider_message_id`, `delivery_state`, `config_release_id`; conteúdo em `message_contents` |
| `conversation_read_cursors` | Não lidas por usuário |
| `message_templates` | Templates por conta de canal, status na Meta e categoria |
| `media_objects` | Mídia inbound e outbound em storage privado |
| `funnels` / `funnel_stages` | Etapas de exibição mapeadas para o estado canônico (DEC-06) |
| `opportunities` | `tenant_id`, `contact_id`, `state`, `origin_touch_id?`, `current_appointment_id?`, `version`; unique parcial: uma aberta por contato (DEC-06) |
| `appointments` | `tenant_id`, `contact_id`, `professional_id`, `service_id`, `starts_at`, `ends_at`, `status`, `attendance_confirmed_at`, `provider_event_id`, `provider_etag`, `last_verified_at`, `idempotency_key` |
| `appointment_intents` | `tenant_id`, `contact_id`, `action`, `appointment_id?`, `status`, `input_hash`, `idempotency_key` |
| `work_items` | Fila de trabalho da equipe (SYS-SCH-12) |
| `scheduled_jobs` | `tenant_id`, `kind`, `due_at`, `status`, `dedup_key`, `payload` (só IDs), `attempt_count` |
| `consent_records` / `contact_consents` | `tenant_id`, `contact_id`, `purpose`, `action` (`grant`, `revoke`), `channel`, `basis`, `source`, `occurred_at`; append-only. Estado atual por finalidade em `contact_consents` |
| `handoffs` | `tenant_id`, `conversation_id`, `reason_code`, `status`, `assigned_user_id?`; ciclos append-only (SYS-INB-05) |
| `attribution_touches` | `tenant_id`, `contact_id`, `source` (enum; `lead_sources` sai), `external_campaign_id?`, `occurred_at`, `confidence`, `capture_method` |
| `survey_responses` | Respostas da pesquisa NPS (DEC-23) |
| `tenant_referrals` / `referral_codes` | Indicação entre clínicas |
| `product_feedback` | Sugestões das clínicas para a plataforma |
| `audit_logs` | `tenant_id`, `actor_type`, `actor_id`, `action`, `resource_type`, `resource_id`, `decision`, `occurred_at`, `metadata_redacted` |
| `domain_events` | `id`, `tenant_id`, `aggregate_type`, `aggregate_id`, `event_type`, `schema_version`, `payload` (mínimo, sem PII), `occurred_at` |
| `outbox` / `consumer_dedup` | delivery state, `event_id`, unique delivery key, retries, last error code |
| `subscriptions` / `usage_records` | `tenant_id`, `plan_id`, `status`, `current_period_start`, `current_period_end`; `meter`, `quantity`, `source_event_id` (a unidade é fixa por `meter`) |

Persona fica no release de configuração, sem tabela. A entidade do termo de consentimento do procedimento é `procedure_consents` (DEC-51, [ADR 0023](../../adr/0023-autentique-para-termo-de-consentimento.md)); campos de retenção dependem de JUR-22. Documentos do paciente ficam em `patient_documents` (PROJ-4) e a evolução clínica em `clinical_notes` e `clinical_note_addenda` (P1), no módulo `records` ([ADR 0024](../../adr/0024-documentos-do-paciente-e-prontuario.md)).

## 5.3 Entidades de marketing (Meta CAPI no P0 lançamento; resto no P1)

A origem do lead (SYS-MKT-03) é gravada desde o P0 técnico, em `attribution_touches` (5.2). As entidades abaixo entram no P1, salvo a Meta CAPI, que entra no P0 lançamento.

| Entidade | Campos relevantes |
|---|---|
| `marketing_goals` | `tenant_id`, `service_id`, `target_appointments`, `period_start`, `period_end`, `region`, `status` |
| `ad_account_connections` | `tenant_id`, `provider`, `external_account_id`, `currency`, `credential_ref`, `permissions`, `status` |
| `campaign_briefs` | `tenant_id`, `goal_id`, `current_revision`, `status`. Rascunho e checagem de política ficam na revisão |
| `campaign_assets` | `tenant_id`, `revision_id`, `asset_type`, `text` ou `media_object_id`, `review_state` |
| `campaigns` | `tenant_id`, `brief_id`, `approval_id`, `provider`, `external_campaign_id`, `status`, `last_synced_at` |
| `campaign_brief_revisions` | Revisão imutável do briefing e do rascunho: `brief_id`, `revision`, `draft`, `content_hash`, `policy_check`, `config_release_id` |
| `campaign_budget_changes` / `budget_cap_reductions` | Ledger de mudança de verba e reduções operacionais de teto. Tetos de verba no release (`marketing.budget`); `budget_policies` sai |
| `conversion_events` / `conversion_api_connections` | Eventos enviados à Meta CAPI (SYS-MKT-13, P0 lançamento) |
| `campaign_approvals` | `tenant_id`, `revision_id`, `revision_hash`, `approved_by_user_id`, `approved_envelope`, `approved_at`, `expires_at` |
| `campaign_metric_snapshots` | `tenant_id`, `campaign_id`, `period_start`, `period_end`, `spend_minor`, `clicks`, `provider_reported_at`, `synced_at` |
| `optimization_proposals` | `tenant_id`, `campaign_id`, `proposal`, `evidence`, `status`, `risk_level` |

**Índices mandatórios:** `(tenant_id, ...)` nos filtros frequentes; índice único de dedup de mensagem `(provider, channel_account_id, provider_message_id)`; único de idempotência `(tenant_id, operation_type, idempotency_key)`; índice de jobs `(status, due_at)`; índice de eventos `(tenant_id, occurred_at, event_type)`; e índices sobre calendário/profissional/período. Limites de retenção e partição para messages/events devem ser reavaliados com volume real.

## 5.4 Projeções e consistência

- `contacts`, `appointments` e `opportunities` são entidades transacionais.
- `appointment_funnel_daily`, `channel_metrics_daily`, `campaign_attribution_daily` são projeções idempotentes e **reconstruíveis**.
- `domain_events` serve como journal auditável de mudanças **selecionadas**, não pressupõe event sourcing integral do produto.
- Dashboard deve indicar atraso da projeção (`data_freshness_at`) e última sincronização do provider.
- `attended`/`no_show` somente quando `attendance_source ∈ {manual_verified, check_in, trusted_provider}`.
