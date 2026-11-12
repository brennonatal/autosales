# Marketing

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

P1, salvo `conversion_events` (F-MKT-11): a tabela fica no schema e a feature entra no P0 lançamento (M4), opt-in por clínica (DEC-13, 10/11/2026; parecer em JUR-11). Gate `module.marketing`. Política de autonomia em PRD 9.2; tetos de verba no release (`marketing.budget`), com reduções operacionais em `budget_cap_reductions`.

```mermaid
erDiagram
  services ||--o{ marketing_goals : "serviço alvo"
  marketing_goals ||--o{ campaign_briefs : "origina"
  campaign_briefs ||--o{ campaign_brief_revisions : "revisões"
  campaign_brief_revisions ||--o{ campaign_assets : "criativos"
  campaign_brief_revisions ||--o{ campaign_approvals : "aprovada como"
  campaign_approvals ||--o| campaigns : "autoriza"
  ad_account_connections ||--o{ campaigns : "conta"
  campaigns ||--o{ campaign_budget_changes : "ledger"
  campaigns ||--o{ campaign_metric_snapshots : "métricas"
  campaigns ||--o{ optimization_proposals : "sugestões"
  appointments ||--o{ conversion_events : "conversão"
```

| Tabela | Propósito | Colunas principais | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|---|
| `marketing_goals` | Objetivo: serviço, meta, período, região | `service_id` → `services`; `target_appointments int`; `period_start`, `period_end date`; `region jsonb`; `status` (`draft`, `active`, `achieved`, `cancelled`) | `CHECK (period_end >= period_start)` | — | TRANSACIONAL |
| `campaign_briefs` | Briefing de campanha | `goal_id` → `marketing_goals`; `current_revision int`; `status` ([`brief_status`](estados-e-enums.md#marketing)) | Índice `(tenant_id, status)` | — | TRANSACIONAL |
| `campaign_brief_revisions` | Revisão imutável do briefing e do rascunho | `brief_id` → `campaign_briefs`; `revision int`; `draft jsonb`; `content_hash bytea`; `policy_check jsonb`; `config_release_id` → `config_releases`; `created_by_type` ([`actor_type`](estados-e-enums.md#atores): `staff`, `agent`), `created_by_user_id` | `UNIQUE (tenant_id, brief_id, revision)`; append-only | — (lint de PII) | TRANSACIONAL |
| `campaign_assets` | Texto ou mídia de uma revisão | `revision_id` → `campaign_brief_revisions`; `asset_type` (`headline`, `primary_text`, `description`, `cta`, `image`, `video`); `text`; `media_object_id` → `media_objects`; `review_state` (`pending`, `approved`, `rejected`, `flagged`) | `CHECK (num_nonnulls(text, media_object_id) = 1)` | — | TRANSACIONAL |
| `campaign_approvals` | Aprovação da revisão exata e do envelope de gasto (PRD 9.1) | `revision_id` → `campaign_brief_revisions`; `revision_hash bytea`; `approved_envelope jsonb` (tetos, datas, região); `approved_by_user_id`; `step_up_at timestamptz`; `approved_at`; `expires_at`; `invalidated_at`; `invalidation_reason`; `config_release_id` | Append-only, exceto invalidação; índice `(tenant_id, revision_id)` | — | LEGAL |
| `campaigns` | Campanha no provider | `brief_id` → `campaign_briefs`; `approval_id` → `campaign_approvals`; `ad_account_connection_id` → `ad_account_connections`; `provider`; `external_campaign_id`; `correlation_key`; `status` ([`campaign_status`](estados-e-enums.md#marketing)); `status_reason`; `daily_budget_minor`, `currency`; `last_synced_at`; `last_provider_spend_at`; `version` | `UNIQUE (tenant_id, correlation_key)` (busca após falha parcial); `UNIQUE (tenant_id, provider, external_campaign_id) WHERE external_campaign_id IS NOT NULL` | — | TRANSACIONAL |
| `campaign_budget_changes` | Ledger de mudança de verba (PRD 9.4) | `campaign_id` → `campaigns`; `from_daily_minor`, `to_daily_minor`; `approval_id`; `actor_type` ([`actor_type`](estados-e-enums.md#atores): `staff`, `agent`), `actor_user_id`; `reason`; `status` (`requested`, `applied`, `rejected`, `failed`); `applied_at` | Append-only, exceto `status` | — | LEGAL |
| `campaign_metric_snapshots` | Métrica reportada pelo provider | `campaign_id` → `campaigns`; `period_start`, `period_end`; `spend_minor`, `currency`; `impressions`, `clicks`, `conversations_started bigint`; `provider_reported_at`; `synced_at` | `UNIQUE (tenant_id, campaign_id, period_start, period_end)`. A linha de marketing da DRE (P1, proposta, [ADR 0031](../../adr/0031-dre-gerencial.md)) soma `spend_minor` por mês e exige snapshot diário (`period_start = period_end`, dia no fuso da conta de anúncio); fecha no desenho do EP-54, junto com a tabela de gasto por conta de anúncio e dia, se a linha cobrir a conta inteira (ACE-31) | — | TRANSACIONAL |
| `optimization_proposals` | Sugestão do planner (L0) | `campaign_id` → `campaigns`; `proposal jsonb`; `evidence jsonb`; `risk_level` (`low`, `medium`, `high`); `status` (`proposed`, `accepted`, `rejected`, `applied`, `expired`); `decided_by_user_id`; `decided_at`; `decision_reason` | Índice `(tenant_id, status)` | — | TRANSACIONAL |
| `budget_cap_reductions` | Redução de teto que vale na hora (controle operacional) | `scope` (`tenant`, `campaign`); `campaign_id`; `cap_kind` (`daily`, `monthly`, `campaign`); `amount_minor`, `currency`; `reason`; `set_by_user_id`; `superseded_at` | Índice `(tenant_id) WHERE superseded_at IS NULL` | — | LEGAL |
| `conversion_events` | Evento enviado à Meta CAPI (DEC-13). Gatilho `appointment.booked` | `appointment_id` → `appointments`; `conversion_api_connection_id` → `conversion_api_connections`; `event_name`; `event_id` (hash determinístico de `appointment_id` + `event_name`); `fields_sent text[]` (só nomes); `status` (`pending`, `sent`, `failed`, `skipped`); `sent_at`; `error_code` | `UNIQUE (tenant_id, event_id)` | — (o payload com hash SHA-256 exigido pela Meta não é guardado) | OPERACIONAL |

## Conteúdo (P3, proposta)

Proposta em [ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) e [ADR 0029](../../adr/0029-geracao-de-midia-por-api-de-fornecedor.md) (ACE-29). Gate `module.content`; avatar em `module.content_avatar`. Lista no nível de tabela: colunas, tipos e índices fecham no desenho dos épicos EP-70 a EP-75. Nenhuma tabela guarda dado de paciente.

```mermaid
erDiagram
  strategy_runs ||--o{ content_items : "propõe"
  strategy_runs ||--o{ campaign_briefs : "propõe"
  content_items ||--o{ content_item_revisions : "revisões"
  content_item_revisions }o--o{ content_assets : "usa"
  content_item_revisions ||--o{ content_approvals : "aprovada como"
  content_approvals ||--o{ content_publications : "autoriza"
  social_account_connections ||--o{ content_publications : "conta"
  content_publications ||--o{ content_metric_snapshots : "métricas"
  generation_jobs ||--o{ generation_steps : "etapas"
  generation_steps ||--o{ generation_attempts : "tentativas"
  generation_jobs ||--o{ content_assets : "produz"
  avatar_profiles ||--o{ generation_jobs : "fala em"
  likeness_consents ||--|| avatar_profiles : "autoriza"
  content_assets ||--o{ campaign_assets : "criativo de anúncio"
```

| Tabela | Módulo | Propósito | Colunas principais | Constraints e notas |
|---|---|---|---|---|
| `content_assets` | `content` | Item da biblioteca: arquivo enviado pela clínica ou gerado | `origin` (`upload`, `generated`); `media_type` (`image`, `video`, `audio`); caminho no bucket `assets`, `sha256`; `rights_declared_by_user_id`, `rights_declared_at`; `depicted_user_ids uuid[]` (equipe que aparece; sem FK; `gin` para achar a mídia da pessoa na revogação de `likeness_consents`); `ai_generated bool`; `generation_job_id`; `status` (`active`, `archived`, `blocked`) | `CHECK (origin <> 'generated' OR ai_generated)`. Sem declaração de direitos, o arquivo não é usado. PII quando mostra pessoa da equipe |
| `avatar_profiles` | `content` | Avatar de alguém da equipe no fornecedor. Mesmo desenho de [`voice_clones`](configuracao-da-clinica.md#voice_clones) | `subject_user_id` → `users`; `provider`; `provider_avatar_ref`; `voice_source` (`provider`, `voice_clone`; DEC-64); `status` ([`avatar_status`](estados-e-enums.md#marketing)); `failure_code`; `ready_at`, `revoked_at`, `deleted_at`; `provider_delete_evidence jsonb` | Um avatar ativo por pessoa; teto por clínica em `limit.avatars`. Dados BIOMETRIA |
| `likeness_consents` | `policy` | Consentimento de rosto e voz para avatar e para aparecer em mídia. Mesmo desenho de [`voice_clone_consents`](privacidade.md#voice_clone_consents) | `subject_user_id`; `event` (`grant`, `revoke`); versão e hash do termo; SHA-256 da gravação; `purpose` | Append-only; classe LEGAL. Unificar com `voice_clone_consents` se as duas propostas forem aceitas (ACE-29) |
| `content_items` | `content` | Post orgânico ou criativo de anúncio | `kind` (`organic_post`, `ad_creative`); `current_revision int`; `status` ([`content_item_status`](estados-e-enums.md#marketing)); `strategy_run_id` (nulo se criado à mão) | Índice `(tenant_id, status)` |
| `content_item_revisions` | `content` | Revisão imutável: texto, mídias, roteiro e destinos | `item_id`; `revision int`; `caption`; `asset_ids uuid[]` (ordenado; entra no `content_hash`; sem FK, conferido no tenant na transação que cria a revisão imutável; `gin` para achar revisões que usam um asset); `script jsonb`; `targets jsonb`; `content_hash bytea`; `policy_check jsonb`; `config_release_id`; `created_by_type` ([`actor_type`](estados-e-enums.md#atores): `staff`, `agent`), `created_by_user_id` | `UNIQUE (tenant_id, item_id, revision)`; append-only; lint de PII |
| `content_approvals` | `content` | Aprovação da revisão exata. Mesmo desenho de `campaign_approvals` | `revision_id`; `revision_hash bytea`; `approved_by_user_id`, `approved_at`; `subject_approved_by_user_id`, `subject_approved_at` (pessoa retratada, quando há avatar); `invalidated_at`, `invalidation_reason` | Append-only, exceto invalidação; classe LEGAL |
| `content_publications` | `content` | Publicação de uma revisão num destino | `approval_id`; `social_account_connection_id`; `target` (`instagram_feed`, `instagram_reel`, `instagram_story`, `facebook_page`; formatos em VER-65); `scheduled_for`; `status` ([`publication_status`](estados-e-enums.md#marketing)); `external_post_id`; `correlation_key`; `ai_label_applied bool`; `published_at`, `status_reason` | `UNIQUE (tenant_id, correlation_key)` |
| `content_metric_snapshots` | `content` | Métrica de post reportada pelo provider | `publication_id`; `period_start`, `period_end`; `reach`, `impressions`, `engagements bigint`; `provider_reported_at`, `synced_at` | `UNIQUE (tenant_id, publication_id, period_start, period_end)`. Número externo, com timestamp |
| `generation_jobs` | `content` | Pedido de geração | `kind` (`image`, `video`, `avatar_video`); `item_id`; `avatar_profile_id`; `request jsonb` (roteiro aprovado, referências, formato); `status` ([`generation_status`](estados-e-enums.md#marketing)); `cost_micros`; `requested_by_user_id` | Índice `(tenant_id, status)` |
| `generation_steps` | `content` | Etapa do pipeline com o artefato produzido | `job_id`; `step` (`script`, `audio`, `scene`, `compose`, `captions`); `seq int`; `status`; `artifact_asset_id` → `content_assets`; `input_hash bytea` | `UNIQUE (tenant_id, job_id, step, seq)`. Etapa pronta com o mesmo `input_hash` é reaproveitada |
| `generation_attempts` | `content` | Chamada ao fornecedor, gravada antes do envio | `step_id`; `attempt int`; `provider`, `model`, `model_version`; `params jsonb`; `idempotency_key`; `external_job_id`; `status` (`submitting`, `submitted`, `succeeded`, `failed`, `uncertain`); `latency_ms`, `duration_ms`; `cost_micros`; `error_code` | `UNIQUE (tenant_id, step_id, attempt)`; `UNIQUE (provider, external_job_id)`. `uncertain` é reconciliado antes de reenviar |
| `strategy_runs` | `marketing` | Execução do agente estrategista | `trigger` (`scheduled`, `on_demand`); `period_start`, `period_end`; `inputs_hash bytea`; `inputs_summary jsonb` (só agregados); `model_profile`; `config_release_id`; `plan jsonb` (itens com justificativa e evidência); `status` (`running`, `proposed`, `failed`, `expired`); `cost_micros` | Item do plano tem estado próprio (`proposed`, `accepted`, `edited`, `rejected`) dentro de `plan`; aceite cria `campaign_briefs` ou `content_items` |
| `social_account_connections` | `integrations` | Conta do Instagram e Página da clínica | `provider`; `external_account_id`; `account_kind` (`instagram`, `facebook_page`); `status` ([`connection_status`](estados-e-enums.md#registro-e-conexões)); `credential_ref`; `scopes text[]` | `UNIQUE (tenant_id, provider, external_account_id)`. Mesma regra de `ad_account_connections` |

Mudanças em tabelas existentes (P3): `campaign_assets` ganha `content_asset_id` → `content_assets` como terceira forma de conteúdo; `job_kind` ganha `strategy_run`, `content_publish` e `generation_poll`; `work_item_kind` ganha `avatar_content_review`; `usage_records` passa a medir `generated_images`, `generated_video_seconds` e `content_cost_micros`. O kill switch de alvo `marketing` cobre publicação orgânica e estrategista; não há alvo novo.
