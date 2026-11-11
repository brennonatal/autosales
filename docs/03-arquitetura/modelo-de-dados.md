# Modelo de dados

Schema completo do Postgres (Cloud SQL, PostgreSQL 16) da plataforma `autosales`, desenhado do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Este documento é a fonte de verdade das tabelas, colunas, estados e índices.

Estado: **aceito** como fonte do schema, com os desvios do PRD 5.2, em ACE-03 (10/11/2026). Base: PRD seções 2, 4 e 5, [Catálogo de features](../02-requisitos/catalogo-de-features.md) e [Configurações](configuracoes.md).

Fora daqui:

| Assunto | Documento |
|---|---|
| Convenções gerais, RLS, papéis de banco, funções cross-tenant, realtime, política de retenção | [Dados e tenancy](dados-e-tenancy.md) |
| Conteúdo e validação do documento de configuração (JSONB do release) | [Configurações](configuracoes.md) |
| Módulos e regras de dependência | [Backend e módulos](backend-e-modulos.md) |
| Rótulo e tom de cada estado na interface | [UX e interface](ux-e-interface.md#vocabulário-de-estados) |

## Princípios

1. O modelo nasce dos [problemas](../02-requisitos/catalogo-de-features.md#problemas-que-o-produto-resolve) e das features, não do schema da v0.
2. Nome coincide com a v0 só quando vem do PRD ou do provedor (`conversations`, `messages`, `appointments`, `opportunities`, `message_templates`). O conteúdo e os estados são outros.
3. Uma fonte de verdade por fato. Toda cópia denormalizada é marcada como projeção e diz de que tipo é: **síncrona** (gravada na mesma transação da fonte) ou **eventual** (gravada por consumidor idempotente de evento via outbox, com `consumer_dedup`, e reconciliada a partir da fonte). Decisão de negócio lê a fonte, nunca a projeção eventual.
4. Conteúdo separado de metadado. Texto de mensagem, notas, argumentos de tool e memória do agente ficam em colunas ou tabelas próprias, com retenção própria. O metadado sobrevive ao expurgo do conteúdo.
5. Nada é apagado fisicamente em uso normal. Registro vai para `archived`; agendamento vai para `cancelled`. Exclusão física só no expurgo de retenção, no pedido do titular e na eliminação do tenant.
6. Estados em inglês, `text` + `CHECK`, alinhados às state machines do PRD 4. Desvios estão marcados.

## Convenções deste schema

Complementam as [convenções gerais](dados-e-tenancy.md#convenções-prd-51).

| Item | Regra |
|---|---|
| Schema | `autosales` |
| Colunas padrão de tabela de tenant | `tenant_id uuid NOT NULL`, `id uuid NOT NULL`, `created_at timestamptz NOT NULL DEFAULT now()`, `updated_at timestamptz NOT NULL DEFAULT now()` (trigger `set_updated_at`). Omitidas nas tabelas abaixo. Tabela append-only não tem `updated_at` |
| PK | `PRIMARY KEY (tenant_id, id)`. `id` é UUIDv7 gerado na aplicação, sem default no banco. A PK composta é o alvo das FKs compostas, sem índice extra. Onde há busca por `id` sem tenant (resolução de webhook), há também `UNIQUE (id)`, indicado na tabela |
| FK | Notação `→ tabela`: FK composta `(tenant_id, coluna) REFERENCES tabela (tenant_id, id)`. Referência a outro tenant falha no banco. `ON DELETE` padrão (`NO ACTION`); a eliminação do tenant apaga em ordem de dependência |
| FK e retenção | Proibida FK de tabela com retenção mais longa para tabela com retenção mais curta, salvo `ON DELETE SET NULL (coluna)` (PG16: a lista de colunas evita anular `tenant_id`). Sem isso, a coluna guarda só o ID, sem FK, e a nota diz "Sem FK". Senão o expurgo falha na FK |
| FK para `users` | `→ users` é FK simples para `users(id)` (tabela global) |
| Tabela global | Sem `tenant_id`. PK `id`. Indicada no título |
| Enum | `text` + `CHECK (col IN (...))`. Valores listados em [Estados e enums](#estados-e-enums) |
| Dinheiro | `bigint` em unidade menor (`*_minor`) + `currency char(3)`. Custo de LLM em `*_micros` (milionésimos da unidade) + moeda, porque um turno custa fração de centavo |
| Hash de busca | `bytea`, HMAC-SHA256 com chave do ambiente sobre o valor normalizado ([Dados e tenancy](dados-e-tenancy.md#convenções-prd-51)) |
| Valor cifrado | `bytea`, envelope com a chave `pii-fields` ([Segurança](seguranca-e-lgpd.md#segredos-e-credenciais)) |
| Concorrência otimista | `version int NOT NULL DEFAULT 1` onde indicado. `UPDATE ... WHERE version = :v` |

**Classificação de dados** (coluna "Dados" de cada tabela):

| Código | Significado | Consequência |
|---|---|---|
| — | Sem dado pessoal | |
| PII | Dado pessoal: nome, telefone, e-mail, identificador pseudônimo (hash, click id) | Fora de log e trace. Exportado e eliminado no pedido do titular |
| SAÚDE | Texto livre de paciente ou equipe, que pode conter dado de saúde | Tudo de PII + fora de prompt de marketing, CAPI e integrações. Retenção de conteúdo |
| BIOMETRIA | Amostra de voz ou referência a modelo de voz de pessoa identificada (clone, proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) | Tudo de PII + consentimento específico do titular (JUR-26); nunca em sandbox, eval ou log; apagado na revogação |
| SEGREDO-REF | Guarda `credential_ref` para `integration_credentials` | Nunca guarda o segredo |
| SEGREDO | Ciphertext de credencial | Só `integration_credentials`. Nunca sai da API |

**Classe de retenção** (coluna "Retenção"; prazos e mecanismos em [Dados e tenancy, retenção](dados-e-tenancy.md#retenção)): `CONTEÚDO`, `MÍDIA`, `TRANSACIONAL`, `LEGAL`, `JOURNAL`, `PROJEÇÃO`, `OPERACIONAL`, `HORAS`, `SANDBOX`, `CREDENCIAL`, `BIOMETRIA`.

## Mapa de contextos

| Contexto | Módulo dono | Tabelas |
|---|---|---|
| [Identity e tenancy](#identity-e-tenancy) | `identity` | `tenants`, `users`, `memberships`, `invitations`, `platform_roles`, `support_grants`, `user_preferences`, `product_feedback` |
| [Configuração da clínica](#configuração-da-clínica) | `clinic_config`, `policy`, `core` | `locations`, `professionals`, `services`, `notification_recipients`, `availability_exceptions`, `notification_rules`, `kpi_alert_rules`, `config_drafts`, `config_releases`, `config_deployments`, `config_deployment_log`, `kill_switches`, `test_allowlist_entries`, `feature_flags`, `feature_flag_targets`, `voice_clones` (proposta) |
| [Canais e conversas](#canais-e-conversas) | `channels`, `conversations` | `channel_accounts`, `channel_sessions`, `message_templates`, `provider_event_dedup`, `inbound_events`, `pending_delivery_status`, `media_objects`, `whatsapp_rate_cards`, `conversations`, `messages`, `message_contents`, `conversation_read_cursors`, `handoffs`, `call_sessions` (proposta), `call_permissions` (M6, proposta) |
| [Agente](#agente) | `conversations` | `agent_memory`, `agent_turns`, `tool_calls`, `reply_suggestions`, `sandbox_sessions`, `sandbox_messages`, `eval_runs` |
| [Agenda](#agenda) | `scheduling` | `calendar_mappings`, `calendar_busy_blocks`, `verified_slots`, `appointment_intents`, `appointments` |
| [CRM](#crm) | `crm` | `contacts`, `contact_channel_identities`, `tags`, `contact_tags`, `funnels`, `funnel_stages`, `opportunities`, `opportunity_state_history`, `notes`, `work_items`, `survey_responses` |
| [Automação](#automação) | `messaging_automation` | `scheduled_jobs`, `notification_deliveries` |
| [Marketing](#marketing) | `marketing` | `marketing_goals`, `campaign_briefs`, `campaign_brief_revisions`, `campaign_assets`, `campaign_approvals`, `campaigns`, `campaign_budget_changes`, `campaign_metric_snapshots`, `optimization_proposals`, `budget_cap_reductions`, `conversion_events` |
| [Conteúdo (P3, proposta)](#conteúdo-p3-proposta) | `content`, `marketing`, `policy`, `integrations` | `content_assets`, `avatar_profiles`, `content_items`, `content_item_revisions`, `content_approvals`, `content_publications`, `content_metric_snapshots`, `generation_jobs`, `generation_steps`, `generation_attempts`, `strategy_runs`, `likeness_consents`, `social_account_connections` |
| [Analytics e projeções](#analytics-e-projeções) | `analytics` | `attribution_touches`, `projection_checkpoints`, `appointment_funnel_daily`, `appointment_volume_daily`, `staff_performance_daily`, `channel_metrics_daily`, `campaign_attribution_daily` |
| [Billing](#billing) | `billing` | `plans`, `plan_entitlements`, `entitlement_overrides`, `billing_customers`, `subscriptions`, `payments`, `usage_records`, `referral_codes`, `tenant_referrals` |
| [Documentos e prontuário](#documentos-e-prontuário) | `records` | `patient_documents`, `clinical_notes` (P1), `clinical_note_addenda` (P1) |
| [Privacidade](#privacidade) | `policy` | `consent_records`, `contact_consents`, `procedure_consents`, `data_subject_requests`, `retention_runs`, `voice_clone_consents` (proposta) |
| [Integrações](#integrações) | `integrations` | `integration_credentials`, `calendar_connections`, `ad_account_connections`, `conversion_api_connections`, `oauth_states` |
| [Auditoria, eventos e entrega](#auditoria-eventos-e-entrega) | `core`, `policy` | `outbox`, `consumer_dedup`, `idempotency_keys`, `domain_events`, `audit_logs` |

```mermaid
flowchart LR
  ID[identity] --> CFG[clinic_config]
  CFG --> SCH[scheduling]
  CFG --> CONV[conversations]
  CH[channels] --> CONV
  CRM[crm] --> CONV
  CRM --> SCH
  CONV --> AG[agente]
  SCH --> CRM
  INT[integrations] --> CH
  INT --> SCH
  INT --> MKT[marketing]
  AUT[messaging_automation] --> CH
  ANL[analytics] -.projeta.-> CRM
  ANL -.projeta.-> SCH
  BIL[billing] --> ID
  POL[policy] -.checa.-> CH
  SCH --> REC[records]
  CORE[core: outbox, eventos, auditoria] -.-> ID
```

As setas indicam FK predominante, não dependência de código. A dependência de código está em [Backend e módulos](backend-e-modulos.md#regras-de-dependência).

## Identity e tenancy

```mermaid
erDiagram
  tenants ||--o{ memberships : "tem"
  users ||--o{ memberships : "participa"
  tenants ||--o{ invitations : "emite"
  users ||--o{ platform_roles : "recebe"
  tenants ||--o{ support_grants : "concede acesso"
  users ||--o{ support_grants : "beneficiário"
  users ||--o| user_preferences : "tem"
  tenants ||--o{ product_feedback : "envia"
```

### `tenants`

A clínica como cliente da plataforma. Um tenant pode ter várias unidades (`locations`). Não existe tabela `clinics` separada: perfil exibido está no release ([Configurações](configuracoes.md#perfil-da-clínica-clinic)).

Módulo `identity` · Dados — · Retenção TRANSACIONAL · PK `id` (é o próprio tenant; RLS por `id = app.tenant_id`)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | UUIDv7 |
| `name` | text | N | | Nome interno, para a operação |
| `legal_name` | text | S | | Razão social, para cobrança |
| `tax_id` | text | S | | CNPJ. Dado de empresa |
| `status` | text | N | `'onboarding'` | [`tenant_status`](#identity-billing-e-plataforma) |
| `status_reason` | text | S | | Código do motivo |
| `timezone` | text | N | `'America/Sao_Paulo'` | Projeção de `clinic.timezone` do release ativo, gravada na publicação ([Configurações](configuracoes.md#armazenamento)) |
| `activated_at`, `closed_at` | timestamptz | S | | |
| `erasure_due_at` | timestamptz | S | | Prazo contratual após `closed` |
| `version` | int | N | 1 | |
| `created_at`, `updated_at` | timestamptz | N | now() | |

Desvio do PRD 5.2: `plan_id` e `settings_version` não ficam aqui. Plano está em `subscriptions`; configuração ativa em `config_deployments`.

### `users` (global)

Pessoa que entra no console. Uma pessoa, vários tenants.

Módulo `identity` · Dados PII · Retenção TRANSACIONAL (enquanto houver membership ativa ou papel de plataforma) · RLS própria ([Dados e tenancy](dados-e-tenancy.md#tabelas-sem-tenant))

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | PK |
| `idp_uid` | text | N | | UID do Identity Platform. `UNIQUE` |
| `email` | citext | N | | `UNIQUE`. Normalizado em minúsculas |
| `display_name` | text | N | | |
| `phone_ciphertext` | bytea | S | | Telefone do perfil, cifrado |
| `status` | text | N | `'active'` | `active`, `disabled` |
| `mfa_enrolled_at`, `last_login_at` | timestamptz | S | | |
| `created_at`, `updated_at` | timestamptz | N | now() | |

### `memberships`

Vínculo de usuário com tenant e papel.

Módulo `identity` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `user_id` | uuid | N | | → `users` |
| `role` | text | N | | `owner`, `staff`, `read_only` |
| `status` | text | N | `'active'` | `active`, `suspended`, `removed` |
| `invited_by_user_id` | uuid | S | | → `users` |
| `joined_at`, `removed_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, user_id)`. Índice `(user_id)` para listar tenants do usuário. No P0, uma clínica por usuário: o tenant vem da sessão (DEC-09, 10/11/2026); o schema já admite várias. Pelo menos um `owner` ativo por tenant: checado no caso de uso, com `SELECT ... FOR UPDATE` nas memberships do tenant.

### `invitations`

Convite por e-mail (F-EQP-03).

Módulo `identity` · Dados PII · Retenção OPERACIONAL (90 dias após aceite, revogação ou expiração)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `email` | citext | N | | |
| `role` | text | N | | Mesmo enum de `memberships.role` |
| `token_hash` | bytea | N | | SHA-256 do token do link. `UNIQUE` |
| `status` | text | N | `'pending'` | `pending`, `accepted`, `revoked`, `expired` |
| `expires_at` | timestamptz | N | | |
| `invited_by_user_id` | uuid | N | | → `users` |
| `accepted_user_id` | uuid | S | | → `users` |
| `accepted_at`, `revoked_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, email) WHERE status = 'pending'`.

### `platform_roles` (global)

Papéis da operação da plataforma ([Segurança](seguranca-e-lgpd.md#rbac)).

Módulo `identity` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | PK |
| `user_id` | uuid | N | | → `users` |
| `role` | text | N | | `platform_support_scoped`, `platform_billing`, `platform_admin` (ACE-10, 10/11/2026) |
| `granted_by_user_id` | uuid | N | | → `users` |
| `granted_at` | timestamptz | N | now() | |
| `revoked_at` | timestamptz | S | | |

Constraints: `UNIQUE (user_id, role) WHERE revoked_at IS NULL`. Nenhum papel dá acesso a conteúdo sem `support_grants`.

### `support_grants`

Concessão de acesso da operação a um tenant (F-OPS-04).

Módulo `identity` · Dados — · Retenção LEGAL · Append-only, exceto `revoked_at`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `grantee_user_id` | uuid | N | | → `users`, com papel de plataforma |
| `scope` | text | N | | `config` (configurar e publicar), `content_read` (conversas e contatos), `content_write` |
| `include_health_content` | boolean | N | false | Sem isso, notas e conteúdo de mensagem ficam ocultos |
| `reason` | text | N | | |
| `approved_by_user_id` | uuid | N | | → `users`. Dono do tenant ou papel de plataforma, conforme o escopo |
| `starts_at`, `expires_at` | timestamptz | N | | Expiração curta |
| `revoked_at` | timestamptz | S | | |

Índice `(tenant_id, grantee_user_id, expires_at)`. Concessão ativa: `now() BETWEEN starts_at AND expires_at AND revoked_at IS NULL`.

### `user_preferences` (global)

Preferências pessoais (notificação do navegador, som). PK `user_id` → `users`. Coluna `preferences jsonb NOT NULL DEFAULT '{}'`, validada por Pydantic. Módulo `identity` · Dados — · Retenção TRANSACIONAL.

### `product_feedback`

Sugestão da clínica para a plataforma (F-BAS-03).

Módulo `identity` · Dados PII (pode citar pessoas) · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `author_user_id` | uuid | N | | → `users` |
| `body` | text | N | | |
| `attachment_paths` | text[] | N | `'{}'` | Caminhos no GCS, `tenants/{tenant_id}/feedback/` |
| `status` | text | N | `'received'` | `received`, `under_review`, `planned`, `done`, `declined` |
| `platform_reply` | text | S | | |

## Configuração da clínica

Três classes de dado ([Configurações](configuracoes.md#três-classes-de-dado)): registro (tabelas tipadas), configuração versionada (JSONB por release) e controle operacional (tabelas tipadas, efeito imediato).

```mermaid
erDiagram
  tenants ||--o{ locations : "registro"
  tenants ||--o{ professionals : "registro"
  tenants ||--o{ services : "registro"
  tenants ||--o{ notification_recipients : "registro"
  locations ||--o{ availability_exceptions : "bloqueia"
  professionals ||--o{ availability_exceptions : "bloqueia"
  tenants ||--|| config_drafts : "rascunho"
  tenants ||--o{ config_releases : "versões"
  tenants ||--|| config_deployments : "no ar"
  config_deployments }o--|| config_releases : "active_release_id"
  config_releases ||--o{ config_deployment_log : "histórico"
  tenants ||--o{ notification_rules : "controle"
  tenants ||--o{ kpi_alert_rules : "controle"
  tenants ||--o{ kill_switches : "controle"
  feature_flags ||--o{ feature_flag_targets : "por tenant"
```

### `locations`

Unidade de atendimento (registro). Nome e endereço que o agente usa estão no release (`locations[]`).

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `label` | text | N | | Rótulo no console |
| `status` | text | N | `'active'` | [`registry_status`](#registro-e-conexões) |

### `professionals`

Profissional que atende (registro). Nome e especialidade ficam aqui, fora do release, para correção ou anonimização sem tocar documento imutável.

Módulo `clinic_config` · Dados PII · Retenção TRANSACIONAL (anonimizado no arquivamento a pedido)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `display_name` | text | N | | |
| `headline` | text | S | | Especialidade exibível |
| `user_id` | uuid | S | | → `users`, se o profissional também usa o console. Sem papel próprio: o usuário é `staff` ou `read_only` com este vínculo (DEC-08, 10/11/2026) |
| `status` | text | N | `'active'` | `registry_status` |

### `services`

Serviço oferecido (registro). Duração, preço informativo e modalidade estão no release (`services[]`).

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `label` | text | N | | |
| `default_duration_min` | int | S | | Usada pela agenda manual enquanto o serviço não está publicado ([Agenda manual](configuracoes.md#agenda-manual)) |
| `status` | text | N | `'active'` | `registry_status` |

Não há tabela de vínculo serviço × profissional: o vínculo é `professionals[].service_ids` no release (desvio do `service_professionals` do PRD 5.2, ver [Configurações](configuracoes.md#documentos-afetados)).

### `notification_recipients`

Quem recebe aviso por WhatsApp (plantão). Pode ser usuário ou contato só de aviso, sem assento.

Módulo `clinic_config` · Dados PII · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `display_name` | text | N | | |
| `phone_ciphertext` | bytea | N | | E.164 cifrado |
| `phone_hash` | bytea | N | | HMAC |
| `user_id` | uuid | S | | → `users` |
| `legal_basis` | text | N | | Base legal registrada |
| `is_on_call` | boolean | N | false | Plantão atual. Controle operacional, sem publicação |
| `status` | text | N | `'active'` | `registry_status` |

Constraints: `UNIQUE (tenant_id, phone_hash) WHERE status = 'active'`.

### `availability_exceptions`

Feriado, fechamento, bloqueio e férias. Controle operacional, vale na hora.

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `scope` | text | N | | `tenant`, `location`, `professional` |
| `location_id` | uuid | S | | → `locations` |
| `professional_id` | uuid | S | | → `professionals` |
| `kind` | text | N | | `holiday`, `closure`, `block`, `vacation` |
| `starts_at`, `ends_at` | timestamptz | N | | `CHECK (ends_at > starts_at)` |
| `reason` | text | S | | Sem dado pessoal (lint) |
| `created_by_user_id` | uuid | N | | → `users` |
| `cancelled_at` | timestamptz | S | | |

Constraints: `CHECK ((scope = 'tenant' AND location_id IS NULL AND professional_id IS NULL) OR (scope = 'location' AND location_id IS NOT NULL) OR (scope = 'professional' AND professional_id IS NOT NULL))`. Índice `(tenant_id, starts_at, ends_at) WHERE cancelled_at IS NULL`.

### `notification_rules`

Quem é avisado de quê (F-BAS-02). Controle operacional; forma em [Configurações](configuracoes.md#notificações-da-equipe-notifications).

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `event` | text | N | | `handoff_opened`, `contact_message_unassigned`, `work_item_created`, `connection_broken` |
| `channels` | text[] | N | | Subconjunto de `browser`, `whatsapp_template`, `email` |
| `recipient_roles` | text[] | N | `'{}'` | |
| `recipient_user_ids` | uuid[] | N | `'{}'` | Validados contra `memberships` no caso de uso |
| `include_on_call` | boolean | N | false | |
| `enabled` | boolean | N | true | |

Constraints: `UNIQUE (tenant_id, event)`.

### `kpi_alert_rules`

Alerta de indicador (F-ANL-07). Avaliado pelo job `kpi_alert_evaluation` (`messaging_automation`), que pede o valor agregado a `analytics.public`.

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `metric` | text | N | | Enum fechado, ex.: `confirmation_rate` |
| `comparator` | text | N | | `lt`, `lte`, `gt`, `gte` |
| `threshold` | numeric(9,4) | N | | |
| `window_days` | int | N | 7 | |
| `min_sample` | int | N | 3 | |
| `schedule_days` | smallint[] | N | `'{1,2,3,4,5}'` | ISO, 1 = segunda |
| `schedule_time` | time | N | | Hora local do tenant |
| `recipients` | jsonb | N | | Mesma forma de `notification_rules` |
| `enabled` | boolean | N | true | |
| `last_evaluated_at`, `last_fired_at` | timestamptz | S | | |

### `config_drafts`, `config_releases`, `config_deployments`, `config_deployment_log`

Colunas, regras e ciclo de vida em [Configurações, armazenamento](configuracoes.md#armazenamento). Resumo do que é de schema:

| Tabela | PK | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|
| `config_drafts` | `tenant_id` | `document jsonb`, `section_versions jsonb`, `base_release_id` → `config_releases` | Conteúdo da clínica, sem PII (lint) | TRANSACIONAL |
| `config_releases` | `(tenant_id, id)` | `UNIQUE (tenant_id, number)`; trigger rejeita `UPDATE` de `document`; `CHECK (status IN ('candidate','approved','rejected'))`; `CHECK (octet_length(document::text) <= 524288)`; `parent_release_id` → `config_releases`; `eval_run_id` → `eval_runs` | Idem | TRANSACIONAL. Nunca expurgado enquanto alguma decisão o referencia |
| `config_deployments` | `tenant_id` | `active_release_id`, `canary_release_id` → `config_releases`; `CHECK (canary_percent BETWEEN 0 AND 50)`; `version` | — | TRANSACIONAL |
| `config_deployment_log` | `(tenant_id, id)` | Append-only; `CHECK (action IN ('publish','rollback','canary_start','canary_promote','canary_abort'))`; índice `(tenant_id, created_at)` | — | LEGAL |

### `kill_switches`

Kill switch e pausas, de efeito imediato (SYS-CFG-05, [Agent runtime](agent-runtime.md#controles-de-ativação)). Uma linha por ativação.

Módulo `policy` · Dados — · Retenção LEGAL · `tenant_id` nulo só para escopo `global`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `tenant_id` | uuid | S | | Nulo em `global` |
| `scope` | text | N | | `global`, `tenant`, `channel_account`, `campaign` |
| `channel_account_id` | uuid | S | | → `channel_accounts` |
| `campaign_id` | uuid | S | | → `campaigns` |
| `target` | text | N | | `agent`, `automations`, `all_outbound`, `marketing`, `voice` e `calls` (proposta, ADR 0026, ADR 0027) |
| `reason` | text | N | | |
| `activated_by_type` | text | N | | `user`, `platform_user`, `system` |
| `activated_by_id` | uuid | S | | |
| `activated_at` | timestamptz | N | now() | |
| `cleared_at` | timestamptz | S | | |
| `cleared_by_id` | uuid | S | | |

PK `id` (não composta, por causa do escopo global). Constraints: `CHECK ((scope = 'global') = (tenant_id IS NULL))`; escopo `channel_account` exige `channel_account_id`, `campaign` exige `campaign_id`. Índice `(tenant_id, target) WHERE cleared_at IS NULL`. RLS: lê `tenant_id = app.tenant_id OR tenant_id IS NULL`; escreve global só por função `platform_*`.

A pausa de automações é `target = 'automations'` com escopo `tenant`.

### `test_allowlist_entries`

Identidades que passam pelo agente mesmo com o kill switch do agente ligado (piloto).

Módulo `policy` · Dados PII (por referência) · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_identity_id` | uuid | N | | → `contact_channel_identities` |
| `reason` | text | N | | |
| `added_by_user_id` | uuid | N | | → `users` |
| `removed_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, contact_identity_id) WHERE removed_at IS NULL`.

### `feature_flags` (global) e `feature_flag_targets`

Rollout de código ([Configurações](configuracoes.md#feature-flags)). Módulo `core` · Dados — · Retenção TRANSACIONAL.

| Tabela | Colunas | Constraints |
|---|---|---|
| `feature_flags` | `key text` PK, `description`, `owner`, `default_value boolean`, `remove_by date NOT NULL` | `CHECK (key ~ '^[a-z_]+\.[a-z_]+$')` |
| `feature_flag_targets` | `flag_key` → `feature_flags`, `tenant_id` → `tenants`, `value boolean`, `set_by_user_id`, `created_at` | PK `(flag_key, tenant_id)` |

### `voice_clones`

Clone da voz de alguém da equipe, criado no provider de voz (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), ACE-28, M5). É registro: o release aponta para ele em `agent.voice.voice_ref = clone:<id>`. Vozes prontas não têm linha: ficam no `platform_bundle`.

Módulo `clinic_config` · Dados BIOMETRIA (`provider_voice_ref` identifica o modelo da voz) e PII · Retenção TRANSACIONAL (a linha). O modelo no provider é apagado na revogação, na desativação do locutor ou no fim do contrato ([retenção BIOMETRIA](dados-e-tenancy.md#retenção), JUR-26, decidido em 11/11/2026).

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `speaker_user_id` | uuid | N | | → `users`. Dono da voz; só ele cria e consente |
| `label` | text | N | | Nome exibido na tela Voz do agente |
| `provider` | text | N | | `elevenlabs` |
| `provider_voice_ref` | text | S | | ID da voz no provider. Nulo até `ready`; mantido depois de `deleted` como evidência |
| `status` | text | N | `'processing'` | [`voice_clone_status`](#registro-e-conexões) |
| `failure_code` | text | S | | `requires_verification`, `provider_rejected`, `sample_quality` |
| `ready_at`, `revoked_at`, `deleted_at` | timestamptz | S | | |
| `provider_delete_evidence` | jsonb | S | | Resposta do provider ao apagar a voz |

Constraints: `UNIQUE (tenant_id, speaker_user_id) WHERE status IN ('processing', 'needs_verification', 'ready')` (um clone ativo por pessoa); `CHECK (status <> 'ready' OR provider_voice_ref IS NOT NULL)`. O teto por clínica (`limit.voice_clones`) é checado no backend. O consentimento fica em [`voice_clone_consents`](#voice_clone_consents), do módulo `policy`.

## Canais e conversas

Uma conversa é a thread entre um número da clínica e uma identidade do contato, como no WhatsApp. É longa: o PRD 4.1 descreve o estado do episódio atual dentro dela. Oportunidades são os episódios comerciais ([CRM](#crm)).

```mermaid
erDiagram
  channel_accounts ||--o{ message_templates : "aprova na Meta"
  channel_accounts ||--o{ conversations : "número da clínica"
  contact_channel_identities ||--o{ conversations : "lado do contato"
  contacts ||--o{ contact_channel_identities : "tem"
  channel_accounts ||--o{ channel_sessions : "janela 24h"
  contact_channel_identities ||--o{ channel_sessions : "janela 24h"
  conversations ||--o{ messages : "contém"
  messages ||--o| message_contents : "conteúdo"
  messages }o--o| media_objects : "anexo"
  messages }o--o| message_templates : "usa"
  conversations ||--o{ handoffs : "ciclos"
  conversations ||--o{ conversation_read_cursors : "lido por"
  channel_accounts ||--o{ inbound_events : "recebe"
  channel_accounts ||--o{ provider_event_dedup : "dedup"
```

### `channel_accounts`

Número de WhatsApp conectado (registro). Futuro: chat web (F-IAG-13).

Módulo `channels` · Dados SEGREDO-REF · Retenção TRANSACIONAL · `UNIQUE (id)` para resolver o webhook de `own_app`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `provider` | text | N | | `whatsapp_cloud`, `web_chat` |
| `onboarding_mode` | text | N | | `own_app`, `tech_provider` ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| `label` | text | N | | |
| `phone_number_id` | text | S | | ID do número na Meta |
| `waba_id` | text | S | | |
| `display_phone_masked` | text | S | | Últimos 4 dígitos |
| `credential_ref` | uuid | S | | → `integration_credentials` (token). `ON DELETE SET NULL (credential_ref)` |
| `app_secret_ref` | uuid | S | | → `integration_credentials` (assinatura do webhook). Só `own_app`. `ON DELETE SET NULL (app_secret_ref)` |
| `verify_token_hash` | bytea | S | | SHA-256 do `hub.verify_token` do desafio `GET`. Só `own_app` |
| `status` | text | N | `'pending'` | [`connection_status`](#registro-e-conexões) |
| `status_reason` | text | S | | Código estável (`PROVIDER_AUTH_REVOKED`...) |
| `quality_rating`, `messaging_limit_tier` | text | S | | Sincronizados da Meta |
| `connected_at`, `last_health_check_at` | timestamptz | S | | |
| `calling_status` | text | N | `'disabled'` | [`calling_status`](#canais-e-mensagens). Controle operacional; só o `worker` muda (proposta, ADR 0027) |
| `voice_agent_ref` | text | S | | ID do agente do provider de voz deste número |
| `voice_agent_token_hash` | bytea | S | | SHA-256 do token que o provider envia ao `voice`. O token não é guardado |

Constraints: `UNIQUE (provider, phone_number_id) WHERE status <> 'archived'` (um número, um tenant); `UNIQUE (voice_agent_ref)`, `UNIQUE (voice_agent_token_hash)`; `CHECK (onboarding_mode = 'tech_provider' OR (app_secret_ref IS NOT NULL AND verify_token_hash IS NOT NULL) OR status = 'pending')`. Ativar ou pausar o agente no número é `kill_switches`, não coluna.

Resolução do webhook, por modo (proposta):

| Modo | URL | Assinatura e desafio | Resolução do tenant |
|---|---|---|---|
| `own_app` | `/webhooks/whatsapp/{channel_account_id}` | App secret e verify token da conta (`app_secret_ref`, `verify_token_hash`) | `resolve_channel_account(channel_account_id)` |
| `tech_provider` | Uma URL da plataforma | App secret e verify token da plataforma (Secret Manager) | Depois da assinatura, `resolve_whatsapp_number(phone_number_id)` com o `metadata.phone_number_id` de cada `change` do corpo. `waba_id` confere. Número desconhecido: descartado e contado |

### `channel_sessions`

Janela de atendimento de 24h por identidade e número (SYS-CH-04).

Módulo `channels` · Dados — · Retenção TRANSACIONAL · PK `(tenant_id, channel_account_id, contact_identity_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `contact_identity_id` | uuid | N | | → `contact_channel_identities` |
| `last_inbound_at` | timestamptz | N | | |
| `window_expires_at` | timestamptz | N | | `last_inbound_at + 24h`, sem extensão. Única regra de texto livre |
| `free_entry_expires_at` | timestamptz | S | | Janela de preço de entrada gratuita (CTWA, 72h). Usada só em custo (`pricing`), nunca na elegibilidade de envio |
| `entry_point` | text | S | | `organic`, `ctwa_ad` |

### `message_templates`

Template aprovado pela Meta (registro, sincronizado).

Módulo `channels` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `name` | text | N | | Nome na Meta |
| `language` | text | N | | `pt_BR`... |
| `category` | text | N | | `marketing`, `utility`, `authentication` |
| `provider_template_id` | text | S | | |
| `components` | jsonb | N | | Corpo com placeholders. Sem dado pessoal |
| `status` | text | N | `'draft'` | [`template_status`](#canais-e-mensagens) |
| `rejection_reason` | text | S | | |
| `quality_score` | text | S | | |
| `last_synced_at` | timestamptz | S | | Exibido na tela (lição de template parado) |

Constraints: `UNIQUE (tenant_id, channel_account_id, name, language)`. A finalidade (handoff, lembrete...) é vínculo no release (`channels.template_bindings`), não coluna.

### `provider_event_dedup`

Dedup de webhook de provider. Gravada pelo `webhooks` na mesma transação de `inbound_events` e `outbox`.

Módulo `channels` · Dados — · Retenção OPERACIONAL (7 dias) · Append-only

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `provider` | text | N | | `whatsapp_cloud`, `google_calendar`, `meta_ads`, `asaas`, `autentique` |
| `channel_account_id` | uuid | S | | Nulo para provider sem conta de canal |
| `provider_event_id` | text | N | | Chave composta pelo `webhooks` (tabela abaixo) |
| `received_at` | timestamptz | N | now() | |

Constraints: `UNIQUE NULLS NOT DISTINCT (provider, channel_account_id, provider_event_id)`. Índice `(received_at)` para limpeza.

| `provider` | `channel_account_id` | `provider_event_id` |
|---|---|---|
| `whatsapp_cloud` | Conta resolvida | `{wamid}:{status}` para status; `{wamid}` para mensagem |
| `google_calendar` | Nulo | `{X-Goog-Channel-ID}:{X-Goog-Message-Number}`. O número é por canal de watch e começa em 1 em cada canal |
| `meta_ads` | Nulo | ID do evento ou `{object_id}:{time}:{field}` |
| `asaas` | Nulo | `id` do evento. Subcontas (P1) mandam eventos próprios; o formato e a unicidade entre contas estão em VER-56 |
| `autentique` | Nulo | ID do evento; formato e unicidade a confirmar em VER-58 |

### `inbound_events`

Evento normalizado recebido, antes de virar contato, conversa e mensagem.

Módulo `channels` · Dados PII e SAÚDE (no payload) · Retenção HORAS (payload apagado após `processed`) · Append-only, exceto `status`, `payload`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `kind` | text | N | | `message`, `status`, `template_status`, `account_update`, `reaction` |
| `provider_event_id` | text | N | | |
| `occurred_at` | timestamptz | N | | Hora do provider |
| `payload` | jsonb | S | | Normalizado. Nulo após o expurgo |
| `status` | text | N | `'received'` | `received`, `processed`, `discarded`, `failed` |
| `processed_at` | timestamptz | S | | |
| `error_code` | text | S | | |

Índice `(tenant_id, status, created_at)`.

### `pending_delivery_status`

Status de entrega que chegou antes do `wamid` ser gravado ([Backend, idempotência](backend-e-modulos.md#idempotência)).

Módulo `channels` · Dados — · Retenção HORAS (`expires_at`)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `provider_message_id` | text | N | | |
| `delivery_state` | text | N | | [`delivery_state`](#canais-e-mensagens) |
| `error_code` | text | S | | |
| `pricing` | jsonb | S | | Objeto `pricing` do status |
| `occurred_at` | timestamptz | N | | |
| `expires_at` | timestamptz | N | | |

Constraints: `UNIQUE (tenant_id, channel_account_id, provider_message_id, delivery_state)`.

### `media_objects`

Arquivo de mídia no GCS (`tenants/{tenant_id}/media/`).

Módulo `channels` · Dados SAÚDE (o arquivo pode ter) · Retenção MÍDIA

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `storage_path` | text | N | | Sem nome de pessoa no caminho |
| `kind` | text | N | | `audio`, `image`, `video`, `document`, `sticker` |
| `mime_type` | text | N | | |
| `size_bytes` | bigint | N | | |
| `sha256` | bytea | N | | |
| `origin` | text | N | | `inbound`, `outbound_upload`, `campaign_asset`, `outbound_tts`, `voice_sample`, `voice_consent` (os três últimos: proposta, ADR 0026) |
| `processing_state` | text | N | `'pending'` | `pending`, `ready`, `failed`, `unsupported` |
| `retention_until` | timestamptz | N | | Calculado da política do tenant |
| `purged_at` | timestamptz | S | | Objeto apagado; linha mantida |

Índice `(retention_until) WHERE purged_at IS NULL`.

Retenção por origem (proposta): `voice_sample` e `voice_consent` ficam no bucket `autosales-{env}-voice` e são BIOMETRIA. `voice_sample` é apagada quando o clone fica `ready` ou `failed`, teto de 7 dias; `voice_consent` é apagada junto com a voz (JUR-26).

### `whatsapp_rate_cards` (global)

Tabela de preço da Meta por mercado e categoria, para custo de mensagem (F-ANL-06).

Módulo `channels` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | PK |
| `market` | text | N | | Ex.: `BR` |
| `pricing_category` | text | N | | Mesmo enum de `messages.pricing_category` |
| `unit_price_micros` | bigint | N | | |
| `currency` | char(3) | N | | |
| `valid_from` | date | N | | |
| `valid_until` | date | S | | |

Constraints: `EXCLUDE USING gist (market WITH =, pricing_category WITH =, daterange(valid_from, valid_until) WITH &&)` (requer `btree_gist`).

### `conversations`

Thread com um contato num número.

Módulo `conversations` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `contact_identity_id` | uuid | N | | → `contact_channel_identities` |
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `state` | text | N | `'open'` | [`conversation_state`](#conversa) (PRD 4.1) |
| `state_changed_at` | timestamptz | N | now() | |
| `ai_mode` | text | N | `'auto'` | `auto`, `paused`, `handoff`. Única fonte da pausa |
| `ai_mode_changed_at` | timestamptz | N | now() | |
| `ai_mode_changed_by` | uuid | S | | → `users` |
| `assignee_user_id` | uuid | S | | → `users`. Projeção do handoff aberto, gravada na mesma transação |
| `pinned_release_id` | uuid | S | | → `config_releases`. Pin de canary ([Configurações](configuracoes.md#ciclo-de-vida)) |
| `last_message_at` | timestamptz | S | | |
| `last_inbound_at`, `last_outbound_at` | timestamptz | S | | |
| `awaiting_reply_since` | timestamptz | S | | Inbound sem resposta. Base de "conversa sem resposta" na fila de trabalho |
| `turn_lease_until` | timestamptz | S | | Lease do turno do agente ([Agent runtime](agent-runtime.md#debounce-de-mensagens)) |
| `turn_lease_owner` | text | S | | |
| `version` | int | N | 1 | |

Constraints: `UNIQUE (tenant_id, channel_account_id, contact_identity_id)`; `CHECK ((ai_mode = 'handoff') OR assignee_user_id IS NULL)`.
Índices: `(tenant_id, last_message_at DESC)` (lista do inbox); `(tenant_id, assignee_user_id) WHERE ai_mode = 'handoff'`; `(tenant_id, awaiting_reply_since) WHERE awaiting_reply_since IS NOT NULL`; `(tenant_id, contact_id)`; `(tenant_id, turn_lease_until) WHERE turn_lease_until IS NOT NULL` (contagem de turnos simultâneos da clínica, DEC-61).

Etiquetas não ficam na conversa: são do contato (`contact_tags`). Classificação de desfecho fica na oportunidade.

### `messages`

Metadado de cada mensagem, de entrada e de saída. O texto fica em `message_contents`.

Módulo `conversations` (só ele grava; resultado de envio e status de entrega vêm de `channels.public` e são gravados por `conversations.public`, [Backend](backend-e-modulos.md#regras-de-dependência)) · Dados — · Retenção TRANSACIONAL · Particionamento: ver [Volume, particionamento e expurgo](#volume-particionamento-e-expurgo)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `channel_account_id` | uuid | N | | Denormalizado para a chave de dedup |
| `direction` | text | N | | `inbound`, `outbound` |
| `sender_type` | text | N | | `contact`, `agent`, `staff`, `automation`, `system` |
| `sender_user_id` | uuid | S | | → `users`, quando `staff` |
| `content_type` | text | N | | [`message_content_type`](#canais-e-mensagens) |
| `media_object_id` | uuid | S | | → `media_objects` |
| `message_template_id` | uuid | S | | → `message_templates` |
| `reply_to_message_id` | uuid | S | | Sem FK (pode ter sido expurgado) |
| `provider_message_id` | text | S | | `wamid` |
| `occurred_at` | timestamptz | N | | Hora do provider (inbound) ou do envio |
| `turn_id` | uuid | S | | → `agent_turns`. Inbound: turno que a consumiu. Outbound: turno que a gerou |
| `block_index` | smallint | S | | Ordem na resposta em partes (F-IAG-04) |
| `outbound_key` | text | S | | Chave determinística do envio (turno, job ou ação do console) |
| `send_state` | text | S | | [`send_state`](#canais-e-mensagens). Só outbound |
| `block_reason` | text | S | | Código da elegibilidade negada (F-PRV-01) |
| `delivery_state` | text | S | | [`delivery_state`](#canais-e-mensagens). Só outbound |
| `delivery_error_code` | text | S | | |
| `delivery_updated_at` | timestamptz | S | | |
| `pricing_category` | text | S | | Do objeto `pricing` da Meta |
| `pricing_billable` | boolean | S | | |
| `config_release_id` | uuid | S | | → `config_releases`. Release usado na checagem de envio |
| `content_purged_at` | timestamptz | S | | `message_contents` apagado |

Constraints: `UNIQUE (tenant_id, channel_account_id, provider_message_id) WHERE provider_message_id IS NOT NULL`; `UNIQUE (tenant_id, outbound_key) WHERE outbound_key IS NOT NULL`; `CHECK (direction = 'outbound' OR (send_state IS NULL AND delivery_state IS NULL))`.
Índices: `(tenant_id, conversation_id, occurred_at DESC)`; `(tenant_id, conversation_id) WHERE direction = 'inbound' AND turn_id IS NULL` (pendentes do turno); `(tenant_id, send_state) WHERE send_state IN ('sending','ambiguous')`.

### `message_contents`

Conteúdo da mensagem. Separado para que o expurgo seja `DELETE` em tabela própria, sem reescrever `messages`, e para limitar quem lê conteúdo.

Módulo `conversations` · Dados SAÚDE · Retenção CONTEÚDO · PK `(tenant_id, message_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `message_id` | uuid | N | | → `messages` |
| `body` | text | S | | Texto ou legenda |
| `transcript` | text | S | | Transcrição de áudio |
| `media_description` | text | S | | Descrição de imagem ou leitura de PDF |
| `template_variables` | jsonb | S | | Valores das variáveis do template |
| `occurred_at` | timestamptz | N | | Cópia de `messages.occurred_at`. Relógio da retenção |

Índice `(tenant_id, occurred_at)` para o expurgo. Busca por texto de mensagem fica fora do P0 (DEC-40, 10/11/2026): exigiria índice sobre conteúdo sensível.

### `conversation_read_cursors`

Última leitura por usuário e conversa (F-ATD-02).

Módulo `conversations` · Dados — · Retenção TRANSACIONAL · PK `(tenant_id, conversation_id, user_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `user_id` | uuid | N | | → `users` |
| `last_read_at` | timestamptz | N | | Não lidas: inbound com `occurred_at > last_read_at` |
| `updated_at` | timestamptz | N | now() | |

### `handoffs`

Cada ciclo de transferência para humano. Append-only por ciclo: devolver fecha o ciclo, não apaga quem assumiu (lição da v0, ACE-11). Base de F-ANL-04.

Módulo `conversations` · Dados SAÚDE (`summary`) · Retenção TRANSACIONAL (`summary` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `status` | text | N | `'open'` | [`handoff_status`](#conversa) |
| `reason_code` | text | N | | [`handoff_reason`](#conversa) |
| `requested_by_type` | text | N | | `agent`, `staff`, `contact`, `system` |
| `requested_by_user_id` | uuid | S | | → `users` |
| `summary` | text | S | | Contexto deixado pelo agente |
| `turn_id` | uuid | S | | → `agent_turns` |
| `assigned_user_id` | uuid | S | | → `users` |
| `assigned_at` | timestamptz | S | | |
| `closed_at` | timestamptz | S | | |
| `closed_by_user_id` | uuid | S | | → `users` |
| `close_reason` | text | S | | `returned_to_agent`, `auto_returned`, `resolved_by_staff`, `opt_out` |
| `return_note` | text | S | | Nota ao devolver. CONTEÚDO |

Constraints: `UNIQUE (tenant_id, conversation_id) WHERE status <> 'closed'` (um ciclo aberto por conversa). Índices `(tenant_id, assigned_user_id, assigned_at)`; `(tenant_id, status) WHERE status <> 'closed'`.

### `call_sessions`

Ligação de voz atendida ou feita pelo agente (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-28, M5).

Módulo `conversations` · Dados PII · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `contact_id` | uuid | S | | → `contacts`. Nulo sem caller id |
| `direction` | text | N | | [`call_direction`](#canais-e-mensagens) |
| `provider` | text | N | | `elevenlabs` |
| `provider_call_id` | text | N | | ID da conversa no provider |
| `meta_call_id` | text | S | | WACID, quando o provider repassa |
| `status` | text | N | | [`call_status`](#canais-e-mensagens) |
| `call_message_id` | uuid | S | | → `messages` (`content_type = call`): cartão na conversa. Transcrito em `message_contents.transcript`, resumo em `message_contents.body` |
| `turn_id` | uuid | S | | → `agent_turns` (`kind = call`) |
| `config_release_id` | uuid | N | | → `config_releases`. Fixado na primeira fala |
| `effective_hash` | bytea | N | | |
| `voice_ref` | text | N | | `preset:<key>` ou `clone:<id>` usado |
| `started_at`, `answered_at`, `ended_at` | timestamptz | S | | |
| `duration_s` | int | S | | |
| `end_reason` | text | S | | `completed`, `agent_end_call`, `handoff`, `max_duration`, `not_eligible`, `provider_error`, `timeout` |
| `handoff_id` | uuid | S | | → `handoffs` |
| `cost_micros` | bigint | N | 0 | Provider de voz + LLM |
| `cost_currency` | char(3) | N | `'USD'` | |
| `provider_data_deleted_at` | timestamptz | S | | Conversa apagada no provider |

Constraints: `UNIQUE (tenant_id, provider, provider_call_id)`. Índice parcial `(tenant_id) WHERE status = 'in_progress'` (limite de ligações simultâneas). A ligação toma a lease da conversa; o turno de texto espera o `call-ended`.

### `call_permissions` (M6, proposta)

Permissão da Meta para a empresa ligar para um contato, por número ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). Módulo `channels` · Dados PII · Retenção TRANSACIONAL. Colunas: `channel_account_id` → `channel_accounts`, `contact_identity_id` → `contact_channel_identities`, `kind` (`temporary`, `permanent`), `status` ([`call_permission_status`](#canais-e-mensagens)), `source` (`request_accepted`, `callback`, `profile`), `granted_at`, `expires_at`, `consecutive_missed smallint NOT NULL DEFAULT 0`. `UNIQUE (tenant_id, channel_account_id, contact_identity_id)`. Duas não atendidas seguidas suspendem novas ligações antes de a Meta revogar com 4.

## Agente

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

### `agent_memory`

Memória curta estruturada do agente ([Agent runtime](agent-runtime.md#memória-curta-estruturada)). JSON validado por Pydantic.

Módulo `conversations` · Dados PII e SAÚDE (resumo rolante, nome informado) · Retenção CONTEÚDO · PK `(tenant_id, conversation_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `schema_version` | int | N | | |
| `memory` | jsonb | N | | Etapa, nome informado, interesse, slots ofertados (IDs), intent pendente, resumo. Cada campo com `source` e `expires_at` |
| `version` | int | N | 1 | |
| `updated_at` | timestamptz | N | now() | |

### `agent_turns`

Um turno do agente: auditoria de versões, modelo, custo e resultado. Sem conteúdo.

Módulo `conversations` · Dados — · Retenção LEGAL (prazo de auditoria do [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md))

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `kind` | text | N | | `reply`, `copilot`, `sandbox`, `eval`, `call` (proposta, ADR 0027: um turno por ligação, `trigger_key = call:{call_session_id}`) |
| `conversation_id` | uuid | S | | → `conversations` |
| `sandbox_session_id` | uuid | S | | Sem FK: `sandbox_sessions` tem retenção SANDBOX, mais curta |
| `trigger_key` | text | N | | Derivado da task. Dedup permanente do turno |
| `phase` | text | N | `'planning'` | [`turn_phase`](#agente-1) |
| `outcome` | text | S | | [`turn_outcome`](#agente-1) |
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

### `tool_calls`

Cada chamada de ferramenta de um turno, com a decisão de policy.

Módulo `conversations` · Dados PII (argumentos e resultado) · Retenção LEGAL para metadado, CONTEÚDO para `arguments` e `result`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `turn_id` | uuid | N | | → `agent_turns` |
| `seq` | smallint | N | | Ordem no turno |
| `tool_name` | text | N | | |
| `status` | text | N | | [`tool_call_status`](#agente-1) |
| `policy_rule` | text | S | | Regra que autorizou ou negou |
| `config_release_id` | uuid | S | | → `config_releases`. Mesmo valor do turno; nulo só em turno de sandbox sobre rascunho (checado no caso de uso) |
| `idempotency_key` | text | S | | Para tools com efeito |
| `arguments`, `result` | jsonb | S | | Nulos após o expurgo |
| `error_code` | text | S | | |
| `started_at`, `finished_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, turn_id, seq)`.

### `reply_suggestions`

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

### `sandbox_sessions` e `sandbox_messages`

Conversa simulada (F-IAG-09). Nunca usa credencial de produção e nunca vira `conversations`, para não entrar em métrica.

Módulo `conversations` · Dados SAÚDE (texto digitado pela equipe) · Retenção SANDBOX

| Tabela | Colunas | Constraints |
|---|---|---|
| `sandbox_sessions` | `created_by_user_id` → `users`; `config_source text` (`draft`, `candidate`, `active`); `config_release_id` → `config_releases` (nulo para `draft`); `status` (`active`, `closed`); `expires_at` | Índice `(tenant_id, created_by_user_id, created_at)` |
| `sandbox_messages` | `session_id` → `sandbox_sessions`; `role` (`tester`, `agent`); `body text`; `tool_trace jsonb` (tools que seriam chamadas); `turn_id` → `agent_turns` | Índice `(tenant_id, session_id, created_at)` |

### `eval_runs`

Execução de suíte de avaliação contra um candidato (gate de publicação). Datasets ficam no Git, anonimizados ([Agent runtime](agent-runtime.md#evals-e-promotion-gates)).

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

## Agenda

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

### `calendar_mappings`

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

Constraints: `UNIQUE (tenant_id, professional_id, provider_calendar_id)` (PRD 5.2); `UNIQUE (tenant_id, professional_id) WHERE status = 'active'`.

### `calendar_busy_blocks`

Intervalos ocupados nas agendas mapeadas, mantidos pelo sync e pela reconciliação. A agenda do console lê daqui sem chamar o Google. Sem título nem participantes.

Módulo `scheduling` · Dados — · Retenção TRANSACIONAL (janela móvel: passado de 30 dias, futuro até o horizonte de oferta)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `calendar_mapping_id` | uuid | N | | → `calendar_mappings` |
| `professional_id` | uuid | N | | Denormalizado |
| `provider_event_id` | text | N | | ID da instância (eventos recorrentes) |
| `starts_at`, `ends_at` | timestamptz | N | | |
| `is_all_day` | boolean | N | false | Regra de dia inteiro no [ADR 0014](../adr/0014-calendar-provider-google.md) |
| `transparency` | text | N | `'opaque'` | `opaque`, `transparent` |
| `appointment_id` | uuid | S | | → `appointments`, se o evento é da plataforma |

Constraints: `UNIQUE (tenant_id, calendar_mapping_id, provider_event_id)`. Índice `(tenant_id, professional_id, starts_at)`.

### `verified_slots`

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

### `appointment_intents`

Comando idempotente de reservar, remarcar ou cancelar (PRD 8.2). Registra a tentativa antes da chamada ao provider.

Módulo `scheduling` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `action` | text | N | | `book`, `reschedule`, `cancel` |
| `status` | text | N | `'pending'` | [`intent_status`](#agenda-1) |
| `contact_id` | uuid | N | | → `contacts` |
| `appointment_id` | uuid | S | | → `appointments`. Em `book`, a linha em `pending_provider` criada na mesma transação do intent |
| `verified_slot_id` | uuid | S | | Sem FK: `verified_slots` tem retenção HORAS. O horário fica em `requested_*` |
| `professional_id`, `service_id` | uuid | S | | → registro |
| `requested_starts_at`, `requested_ends_at` | timestamptz | S | | |
| `previous_starts_at`, `previous_ends_at` | timestamptz | S | | Remarcação: horário antigo, para restaurar |
| `previous_provider_event_id` | text | S | | |
| `idempotency_key` | text | N | | Determinística por ação: `book:{contact_id}:{verified_slot_id}`, `reschedule:{appointment_id}:{version}:{verified_slot_id}`, `cancel:{appointment_id}:{version}` |
| `input_hash` | bytea | N | | Mesma chave com entrada diferente: 409 |
| `provider_correlation_key` | text | N | | Gravada no evento externo para busca após timeout |
| `source` | text | N | | `agent`, `staff` |
| `requested_by_user_id` | uuid | S | | → `users` |
| `tool_call_id` | uuid | S | | → `tool_calls` |
| `config_release_id` | uuid | N | | → `config_releases` |
| `cancel_reason` | text | S | | Código; texto livre vai para `notes` |
| `error_code` | text | S | | |
| `resolved_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, idempotency_key)`; `UNIQUE (tenant_id, contact_id, service_id) WHERE action = 'book' AND status IN ('pending','needs_reconciliation')` (um `book` não resolvido por contato e serviço). Índice `(tenant_id, status) WHERE status IN ('pending','needs_reconciliation')`.

### `appointments`

Reserva na agenda. A state machine é a do PRD 4.3. Confirmação de presença e comparecimento são colunas separadas do estado da reserva (ACE-04).

Módulo `scheduling` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `opportunity_id` | uuid | S | | → `opportunities` |
| `professional_id` | uuid | N | | → `professionals` |
| `service_id` | uuid | N | | → `services` |
| `location_id` | uuid | S | | → `locations`. Obrigatório se `mode = 'in_person'` |
| `mode` | text | N | | `in_person`, `online` |
| `status` | text | N | `'requested'` | [`appointment_status`](#agenda-1) |
| `status_changed_at` | timestamptz | N | now() | |
| `starts_at`, `ends_at` | timestamptz | N | | `CHECK (ends_at > starts_at)` |
| `blocked_from`, `blocked_until` | timestamptz | N | | Com buffers do serviço |
| `timezone` | text | N | | Fuso da unidade no momento da reserva |
| `created_via` | text | N | | `agent`, `staff` |
| `meeting_url` | text | S | | Link de vídeo (online) |
| `calendar_mapping_id` | uuid | S | | → `calendar_mappings` |
| `provider_event_id` | text | S | | |
| `provider_etag` | text | S | | |
| `external_status` | text | S | | Status cru do provider |
| `last_verified_at` | timestamptz | S | | Exibido como "Verificado às" |
| `idempotency_key` | text | N | | Do intent que criou |
| `attendance_confirmed_at` | timestamptz | S | | Paciente confirmou que vem (F-AGN-05) |
| `attendance_confirmation_source` | text | S | | `staff`, `contact_reply` |
| `attendance_source` | text | S | | `manual_verified`, `check_in`, `trusted_provider` (PRD 5.4). Exigido em `attended`, `no_show` |
| `attendance_recorded_by_user_id` | uuid | S | | → `users` |
| `attendance_recorded_at` | timestamptz | S | | |
| `cancel_reason` | text | S | | Código |
| `cancelled_by_type` | text | S | | `contact`, `staff`, `agent`, `external_calendar`, `system` |
| `config_release_id` | uuid | S | | Release do slot |
| `version` | int | N | 1 | |

Constraints:

- `UNIQUE (tenant_id, idempotency_key)`.
- `UNIQUE (tenant_id, calendar_mapping_id, provider_event_id) WHERE provider_event_id IS NOT NULL`.
- `CHECK (status NOT IN ('attended','no_show') OR attendance_source IS NOT NULL)`.
- Sem sobreposição no mesmo profissional entre reservas vivas: `EXCLUDE USING gist (tenant_id WITH =, professional_id WITH =, tstzrange(blocked_from, blocked_until) WITH &&) WHERE (status IN ('requested','pending_provider','confirmed','reschedule_pending','cancel_pending','needs_reconciliation'))`. Aceito em ACE-03 (10/11/2026): barreira de exclusividade no banco, junto da intent idempotente e da revalidação no provider; não há advisory lock de agenda ([ADR 0014](../adr/0014-calendar-provider-google.md)). Encaixe intencional, se a clínica precisar, vira flag do serviço e entra por ADR.

Índices: `(tenant_id, professional_id, starts_at)`; `(tenant_id, starts_at)` (agenda do dia); `(tenant_id, contact_id, starts_at DESC)`; `(tenant_id, status) WHERE status = 'needs_reconciliation'`.

Não há exclusão: "excluir" da v0 vira `cancelled` auditado (F-AGN-03).

## CRM

```mermaid
erDiagram
  contacts ||--o{ contact_channel_identities : "identidades"
  contacts ||--o{ contact_tags : "etiquetado"
  tags ||--o{ contact_tags : "aplicada"
  funnels ||--o{ funnel_stages : "etapas"
  contacts ||--o{ opportunities : "episódios"
  funnels ||--o{ opportunities : "no funil"
  funnel_stages ||--o{ opportunities : "na etapa"
  opportunities ||--o{ opportunity_state_history : "timeline"
  opportunities }o--o| appointments : "consulta atual"
  opportunities }o--o| attribution_touches : "origem"
  contacts ||--o{ notes : "notas"
  contacts ||--o{ work_items : "pendências"
  appointments ||--o{ survey_responses : "pesquisa"
```

### `contacts`

A pessoa do outro lado: lead, paciente ou não-paciente. Coleta mínima (PRD 10.2, DEC-10, 10/11/2026). Campo extra só por tenant em `privacy.contact_optional_fields`, com base legal; observações vão para `notes` (SAÚDE). Sem CPF, RG e endereço: entram só por ADR próprio com finalidade e campo cifrado (JUR-05, 10/11/2026, [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)).

Módulo `crm` · Dados PII · Retenção TRANSACIONAL; eliminação por pedido do titular anonimiza (abaixo)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `display_name` | text | S | | Nome de preferência |
| `name_source` | text | S | | `contact_stated`, `staff`, `provider_profile` |
| `contact_type` | text | N | `'prospect'` | `prospect`, `non_patient`, `test` |
| `non_patient_reason` | text | S | | `supplier`, `job_applicant`, `sales_pitch`, `other` |
| `birth_date` | date | S | | Só com `privacy.contact_optional_fields` contendo `birth_date` (DEC-10) |
| `city` | text | S | | Idem, com `city` |
| `first_seen_at` | timestamptz | N | | |
| `anonymized_at` | timestamptz | S | | |
| `version` | int | N | 1 | |

Constraints: `CHECK ((contact_type = 'non_patient') = (non_patient_reason IS NOT NULL))`.
Índices: `(tenant_id, lower(display_name) text_pattern_ops)`; `gin (display_name gin_trgm_ops)` para busca parcial (requer `pg_trgm`); `(tenant_id, birth_date) WHERE birth_date IS NOT NULL` (aniversários).

"Paciente" não é coluna: é quem tem agendamento `attended`. Opt-out não é coluna: é `contact_consents`. E-mail do contato, quando `privacy.contact_optional_fields` contém `email`, é identidade `provider = 'email'` em `contact_channel_identities`.

Anonimização (F-PRV-05), numa transação por contato, nesta ordem:

1. Apaga `channel_sessions` e `test_allowlist_entries` das identidades do contato.
2. Anonimiza as identidades sem apagá-las (`conversations.contact_identity_id` aponta para elas): `external_id_ciphertext`, `display_hint`, `provider_profile_name` nulos; `external_id_hash` trocado por valor aleatório; `status = 'archived'`.
3. Apaga `message_contents` das conversas do contato e marca `messages.content_purged_at`.
4. Apaga `notes`, `agent_memory` e `survey_responses` do contato; anula `reply_suggestions.text`, `tool_calls.arguments` e `result` dos turnos das conversas, `handoffs.summary` e `return_note`, `opportunities.objection`, `work_items.resolution_note`.
5. Anula `display_name`, `birth_date`, `city`; grava `anonymized_at`.

Metadados e contagens ficam, ligados ao contato anônimo. Mensagem nova do mesmo número cria identidade e contato novos.

### `contact_channel_identities`

Como alcançar o contato num canal. Telefone nunca é chave.

Módulo `crm` · Dados PII · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `provider` | text | N | | `whatsapp`, `web_chat`, `email` |
| `external_id_hash` | bytea | N | | HMAC do valor canônico (E.164 com nono dígito; e-mail minúsculo) |
| `external_id_ciphertext` | bytea | S | | Valor como o provider entrega (`wa_id` sem normalizar), cifrado. Usado no envio. Nulo só após anonimização |
| `display_hint` | text | S | | Últimos 4 dígitos. Busca curta e exibição mascarada |
| `provider_profile_name` | text | S | | Nome do perfil no WhatsApp |
| `status` | text | N | `'active'` | `active`, `archived` |

Constraints: `UNIQUE (tenant_id, provider, external_id_hash)`; `CHECK (status = 'archived' OR external_id_ciphertext IS NOT NULL)`. Índice `(tenant_id, contact_id)`; `(tenant_id, display_hint)`.

### `tags` e `contact_tags`

Etiquetas livres da clínica, aplicadas ao contato (F-ATD-10). Estado e desfecho não são etiqueta.

Módulo `crm` · Dados — · Retenção TRANSACIONAL

| Tabela | Colunas | Constraints |
|---|---|---|
| `tags` | `name text`, `tone text` (token do design system), `status` (`registry_status`) | `UNIQUE (tenant_id, lower(name)) WHERE status = 'active'` |
| `contact_tags` | `contact_id` → `contacts`, `tag_id` → `tags`, `applied_by_type`, `applied_by_user_id`, `applied_at` | PK `(tenant_id, contact_id, tag_id)`; índice `(tenant_id, tag_id)` |

### `funnels` e `funnel_stages`

Funis da clínica (registro, F-CRM-03). Cada etapa mapeia para um estado canônico de oportunidade. O quadro mostra etapas; regras usam `opportunities.state`.

Módulo `crm` · Dados — · Retenção TRANSACIONAL

| Tabela | Coluna | Tipo | Nulo | Nota |
|---|---|---|---|---|
| `funnels` | `name` | text | N | |
| | `position` | smallint | N | |
| | `status` | text | N | `registry_status` |
| `funnel_stages` | `funnel_id` | uuid | N | → `funnels` |
| | `name` | text | N | |
| | `position` | smallint | N | |
| | `canonical_state` | text | N | Um valor de [`opportunity_state`](#oportunidade) |
| | `status` | text | N | `registry_status` |

Constraints: `UNIQUE (tenant_id, funnel_id, position) DEFERRABLE INITIALLY DEFERRED` (reordenar numa transação). Todo funil ativo tem etapa ativa para `new`, `engaged`, `booked`, `attended` e `lost`: validado no caso de uso. Funil de entrada: `crm.intake_funnel_id` no release.

Quando o estado muda, a oportunidade vai para a etapa ativa de menor `position` com o primeiro `canonical_state` da lista que o funil tiver. O cartão mostra o estado real, mesmo numa etapa de fallback. Funil padrão criado com o tenant: uma etapa para cada estado de `new`, `engaged`, `qualified`, `booked`, `attended`, `won` e `lost`, nessa ordem. Motivo: são os cinco estados obrigatórios mais os dois marcos que a clínica acompanha no quadro (`qualified`, marco de F-ANL-05; `won`, desfecho após a avaliação). Os demais estados caem em fallback por esta tabela e o cartão mostra o estado real. Os nomes exibidos das etapas são texto de produto, definidos em [UX e interface](ux-e-interface.md). Restrições aceitas em DEC-06 (10/11/2026): estado canônico fixo com etapas de exibição configuráveis, etapas obrigatórias, uma oportunidade aberta por contato, `won` só após comparecimento, sem arraste para etapas de agenda.

| Estado | Busca de etapa |
|---|---|
| `new`, `engaged`, `booked`, `attended`, `lost` | O próprio (obrigatório) |
| `qualified` | `qualified` → `engaged` |
| `scheduling` | `scheduling` → `qualified` → `engaged` |
| `attendance_confirmed` | `attendance_confirmed` → `booked` |
| `no_show`, `cancelled` | O próprio → `scheduling` → `qualified` → `engaged` |
| `won` | `won` → `attended` |

### `opportunities`

Episódio comercial: do primeiro contato até virar consulta (e tratamento) ou se perder. Dono da state machine do PRD 4.2, com os desvios em [Oportunidade](#oportunidade).

Módulo `crm` · Dados SAÚDE (`objection`, texto livre) · Retenção TRANSACIONAL (`objection` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `funnel_id` | uuid | N | | → `funnels` |
| `stage_id` | uuid | N | | → `funnel_stages` |
| `state` | text | N | `'new'` | [`opportunity_state`](#oportunidade) |
| `state_changed_at` | timestamptz | N | now() | |
| `lost_reason` | text | S | | [`lost_reason`](#oportunidade). Exigido em `lost` |
| `service_interest_id` | uuid | S | | → `services` |
| `estimated_value_minor` | bigint | S | | |
| `currency` | char(3) | N | `'BRL'` | |
| `objection` | text | S | | |
| `expected_close_on` | date | S | | |
| `owner_user_id` | uuid | S | | → `users` |
| `origin_touch_id` | uuid | S | | → `attribution_touches` |
| `current_appointment_id` | uuid | S | | → `appointments`. Projeção eventual, gravada pelo consumidor de `appointment.*` |
| `qualified_at` | timestamptz | S | | Primeira entrada em `qualified` ou estado posterior. Não volta a nulo |
| `priority_score` | smallint | S | | 0 a 100 (F-ATD-15) |
| `priority_rule_version` | text | S | | Regra documentada que calculou |
| `closed_at` | timestamptz | S | | Em `won` e `lost` |
| `version` | int | N | 1 | |

Constraints: `UNIQUE (tenant_id, contact_id) WHERE state NOT IN ('won','lost')` (uma oportunidade aberta por contato, em qualquer funil); `CHECK ((state = 'lost') = (lost_reason IS NOT NULL))`; `CHECK (estimated_value_minor IS NULL OR estimated_value_minor >= 0)`.
Índices: `(tenant_id, funnel_id, stage_id)` (quadro); `(tenant_id, state, state_changed_at)` (inatividade, relatórios); `(tenant_id, priority_score DESC) WHERE state NOT IN ('won','lost')`.

### `opportunity_state_history`

Timeline de estado e etapa com ator, horário e causa (F-CRM-05). Fica junto da oportunidade; `domain_events` tem retenção menor.

Módulo `crm` · Dados — · Retenção TRANSACIONAL · Append-only

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `opportunity_id` | uuid | N | | → `opportunities` |
| `from_state`, `to_state` | text | S / N | | |
| `from_stage_id`, `to_stage_id` | uuid | S | | → `funnel_stages` |
| `actor_type` | text | N | | `agent`, `staff`, `system` |
| `actor_user_id` | uuid | S | | → `users` |
| `cause_event_id` | uuid | S | | ID do `domain_events` que causou |
| `occurred_at` | timestamptz | N | | |

Índice `(tenant_id, opportunity_id, occurred_at)`.

### `notes`

Nota livre da equipe sobre contato, agendamento ou oportunidade.

Módulo `crm` · Dados SAÚDE · Retenção CONTEÚDO

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | S | | → `contacts` |
| `appointment_id` | uuid | S | | → `appointments` |
| `opportunity_id` | uuid | S | | → `opportunities` |
| `body` | text | N | | Fora de log, prompt de marketing, CAPI e integrações |
| `author_type` | text | N | | `staff` |
| `author_user_id` | uuid | S | | → `users` |

Constraints: `CHECK (num_nonnulls(contact_id, appointment_id, opportunity_id) = 1)`. Índices por cada FK.

Nota do agendamento é uma nota com `appointment_id`; o agendamento não tem coluna de texto livre.

### `work_items`

Fila de trabalho (F-ATD-16): o que precisa de ação humana. Criada por consumidores de eventos de `conversations`, `scheduling`, `integrations` e por job de confirmação.

Módulo `crm` · Dados — (`resolution_note` em SAÚDE) · Retenção TRANSACIONAL (`resolution_note` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `kind` | text | N | | [`work_item_kind`](#crm-1) |
| `status` | text | N | `'open'` | `open`, `done`, `dismissed`, `expired` |
| `priority` | smallint | N | | Derivada do tipo ([UX, Operar](ux-e-interface.md#operar)) |
| `dedup_key` | text | N | | Ex.: `attendance_confirmation:{appointment_id}` |
| `contact_id` | uuid | S | | → `contacts` |
| `conversation_id` | uuid | S | | → `conversations` |
| `appointment_id` | uuid | S | | → `appointments` |
| `handoff_id` | uuid | S | | → `handoffs` |
| `connection_type` | text | S | | `channel_account`, `calendar_connection`, `ad_account_connection` |
| `connection_id` | uuid | S | | Sem FK (alvo varia com o tipo) |
| `due_at` | timestamptz | S | | |
| `assignee_user_id` | uuid | S | | → `users` |
| `resolution` | text | S | | `confirmed`, `rescheduled`, `cancelled`, `no_answer`, `resolved`, `other` |
| `resolution_note` | text | S | | |
| `resolved_by_user_id` | uuid | S | | → `users` |
| `resolved_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, dedup_key) WHERE status = 'open'`. Índice `(tenant_id, status, priority, created_at) WHERE status = 'open'`.

Itens se fecham sozinhos quando a causa some (handoff fechado, reconciliação resolvida): `status = done`, `resolution = resolved`.

### `survey_responses`

Pesquisa de satisfação após a consulta (F-AUT-09). P0 lançamento (M4), desligada por padrão (DEC-23, 10/11/2026). Gate `module.relationship`.

Módulo `crm` · Dados SAÚDE (`comment`) · Retenção TRANSACIONAL (`comment` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `appointment_id` | uuid | N | | → `appointments` |
| `sent_message_id` | uuid | S | | → `messages` |
| `score` | smallint | S | | `CHECK (score BETWEEN 0 AND 10)` |
| `comment` | text | S | | |
| `sent_at` | timestamptz | N | | |
| `answered_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, appointment_id)`.

## Automação

```mermaid
erDiagram
  scheduled_jobs }o--o| conversations : "sobre"
  scheduled_jobs }o--o| appointments : "sobre"
  scheduled_jobs }o--o| contacts : "sobre"
  scheduled_jobs }o--o| messages : "gerou"
  notification_recipients ||--o{ notification_deliveries : "recebe"
  users ||--o{ notification_deliveries : "recebe"
```

### `scheduled_jobs`

Ação futura: lembrete, reengajamento, inatividade, aniversário, expiração. Um cron por minuto move os vencidos para a `outbox`. O handler lê o release ativo na hora de executar e confere as condições de novo ([Configurações](configuracoes.md#ciclo-de-vida)).

Módulo `messaging_automation` · Dados — · Retenção OPERACIONAL (90 dias após terminal)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `kind` | text | N | | [`job_kind`](#automação-e-entrega) |
| `status` | text | N | `'pending'` | [`job_status`](#automação-e-entrega) |
| `due_at` | timestamptz | N | | |
| `dedup_key` | text | N | | Formato por `kind` na tabela abaixo |
| `step_id` | text | S | | ID estável do passo no release |
| `conversation_id` | uuid | S | | → `conversations` |
| `appointment_id` | uuid | S | | → `appointments` |
| `contact_id` | uuid | S | | → `contacts` |
| `payload` | jsonb | N | `'{}'` | Só IDs e parâmetros. Sem conteúdo |
| `attempt_count` | smallint | N | 0 | |
| `executed_release_id` | uuid | S | | → `config_releases` |
| `result_message_id` | uuid | S | | Mensagem gerada |
| `cancel_reason` | text | S | | `appointment_cancelled`, `contact_replied`, `handoff_open`, `opted_out`, `step_removed`, `feature_disabled`, `kill_switch`... |
| `last_error_code` | text | S | | |
| `finished_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, dedup_key) WHERE status IN ('pending','enqueued')`. Job terminal não bloqueia o próximo ciclo; a chave também leva o discriminador do ciclo.
Índices: `(due_at) WHERE status = 'pending'` (sweeper cross-tenant, via `claim_due_jobs`); `(tenant_id, conversation_id) WHERE status = 'pending'` e `(tenant_id, appointment_id) WHERE status = 'pending'` (cancelar em lote).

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
| `post_care_document` (M4) | `{kind}:{patient_document_id}` |
| `consent_term_check` (M4, proposta, ACE-26) | `{kind}:{appointment_id}`. Vence na véspera do agendamento; remarcação cancela o job e cria outro. Termo ainda não `signed` abre item `consent_term_pending` com `dedup_key` `consent_term_pending:{appointment_id}` |
| `call_session_timeout` (M5, proposta) | `{kind}:{call_session_id}`. Fecha a sessão se o webhook pós-chamada não chegar |
| `outbound_call` (M6, proposta) | `{kind}:{contact_id}:{purpose}:{appointment_id ou conversation_id}` |

### `notification_deliveries`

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

## Marketing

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
| `campaign_briefs` | Briefing de campanha | `goal_id` → `marketing_goals`; `current_revision int`; `status` ([`brief_status`](#marketing-1)) | Índice `(tenant_id, status)` | — | TRANSACIONAL |
| `campaign_brief_revisions` | Revisão imutável do briefing e do rascunho | `brief_id` → `campaign_briefs`; `revision int`; `draft jsonb`; `content_hash bytea`; `policy_check jsonb`; `config_release_id` → `config_releases`; `created_by_type`, `created_by_user_id` | `UNIQUE (tenant_id, brief_id, revision)`; append-only | — (lint de PII) | TRANSACIONAL |
| `campaign_assets` | Texto ou mídia de uma revisão | `revision_id` → `campaign_brief_revisions`; `asset_type` (`headline`, `primary_text`, `description`, `cta`, `image`, `video`); `text`; `media_object_id` → `media_objects`; `review_state` (`pending`, `approved`, `rejected`, `flagged`) | `CHECK (num_nonnulls(text, media_object_id) = 1)` | — | TRANSACIONAL |
| `campaign_approvals` | Aprovação da revisão exata e do envelope de gasto (PRD 9.1) | `revision_id` → `campaign_brief_revisions`; `revision_hash bytea`; `approved_envelope jsonb` (tetos, datas, região); `approved_by_user_id`; `step_up_at timestamptz`; `approved_at`; `expires_at`; `invalidated_at`; `invalidation_reason`; `config_release_id` | Append-only, exceto invalidação; índice `(tenant_id, revision_id)` | — | LEGAL |
| `campaigns` | Campanha no provider | `brief_id` → `campaign_briefs`; `approval_id` → `campaign_approvals`; `ad_account_connection_id` → `ad_account_connections`; `provider`; `external_campaign_id`; `correlation_key`; `status` ([`campaign_status`](#marketing-1)); `status_reason`; `daily_budget_minor`, `currency`; `last_synced_at`; `last_provider_spend_at`; `version` | `UNIQUE (tenant_id, correlation_key)` (busca após falha parcial); `UNIQUE (tenant_id, provider, external_campaign_id) WHERE external_campaign_id IS NOT NULL` | — | TRANSACIONAL |
| `campaign_budget_changes` | Ledger de mudança de verba (PRD 9.4) | `campaign_id` → `campaigns`; `from_daily_minor`, `to_daily_minor`; `approval_id`; `actor_type`, `actor_user_id`; `reason`; `status` (`requested`, `applied`, `rejected`, `failed`); `applied_at` | Append-only, exceto `status` | — | LEGAL |
| `campaign_metric_snapshots` | Métrica reportada pelo provider | `campaign_id` → `campaigns`; `period_start`, `period_end`; `spend_minor`, `currency`; `impressions`, `clicks`, `conversations_started bigint`; `provider_reported_at`; `synced_at` | `UNIQUE (tenant_id, campaign_id, period_start, period_end)` | — | TRANSACIONAL |
| `optimization_proposals` | Sugestão do planner (L0) | `campaign_id` → `campaigns`; `proposal jsonb`; `evidence jsonb`; `risk_level` (`low`, `medium`, `high`); `status` (`proposed`, `accepted`, `rejected`, `applied`, `expired`); `decided_by_user_id`; `decided_at`; `decision_reason` | Índice `(tenant_id, status)` | — | TRANSACIONAL |
| `budget_cap_reductions` | Redução de teto que vale na hora (controle operacional) | `scope` (`tenant`, `campaign`); `campaign_id`; `cap_kind` (`daily`, `monthly`, `campaign`); `amount_minor`, `currency`; `reason`; `set_by_user_id`; `superseded_at` | Índice `(tenant_id) WHERE superseded_at IS NULL` | — | LEGAL |
| `conversion_events` | Evento enviado à Meta CAPI (DEC-13). Gatilho `appointment.booked` | `appointment_id` → `appointments`; `conversion_api_connection_id` → `conversion_api_connections`; `event_name`; `event_id` (hash determinístico de `appointment_id` + `event_name`); `fields_sent text[]` (só nomes); `status` (`pending`, `sent`, `failed`, `skipped`); `sent_at`; `error_code` | `UNIQUE (tenant_id, event_id)` | — (o payload com hash SHA-256 exigido pela Meta não é guardado) | OPERACIONAL |

### Conteúdo (P3, proposta)

Proposta em [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) e [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md) (ACE-29). Gate `module.content`; avatar em `module.content_avatar`. Lista no nível de tabela: colunas, tipos e índices fecham no desenho dos épicos EP-70 a EP-75. Nenhuma tabela guarda dado de paciente.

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
| `content_assets` | `content` | Item da biblioteca: arquivo enviado pela clínica ou gerado | `origin` (`upload`, `generated`); `media_type` (`image`, `video`, `audio`); caminho no bucket `assets`, `sha256`; `rights_declared_by_user_id`, `rights_declared_at`; `depicted_user_ids uuid[]`; `ai_generated bool`; `generation_job_id`; `status` (`active`, `archived`, `blocked`) | `CHECK (origin <> 'generated' OR ai_generated)`. Sem declaração de direitos, o arquivo não é usado. PII quando mostra pessoa da equipe |
| `avatar_profiles` | `content` | Avatar de alguém da equipe no fornecedor. Mesmo desenho de [`voice_clones`](#voice_clones) | `subject_user_id` → `users`; `provider`; `provider_avatar_ref`; `voice_source` (`provider`, `voice_clone`; DEC-64); `status` ([`avatar_status`](#marketing-1)); `failure_code`; `ready_at`, `revoked_at`, `deleted_at`; `provider_delete_evidence jsonb` | Um avatar ativo por pessoa; teto por clínica em `limit.avatars`. Dados BIOMETRIA |
| `likeness_consents` | `policy` | Consentimento de rosto e voz para avatar e para aparecer em mídia. Mesmo desenho de [`voice_clone_consents`](#voice_clone_consents) | `subject_user_id`; `event` (`grant`, `revoke`); versão e hash do termo; SHA-256 da gravação; `purpose` | Append-only; classe LEGAL. Unificar com `voice_clone_consents` se as duas propostas forem aceitas (ACE-29) |
| `content_items` | `content` | Post orgânico ou criativo de anúncio | `kind` (`organic_post`, `ad_creative`); `current_revision int`; `status` ([`content_item_status`](#marketing-1)); `strategy_run_id` (nulo se criado à mão) | Índice `(tenant_id, status)` |
| `content_item_revisions` | `content` | Revisão imutável: texto, mídias, roteiro e destinos | `item_id`; `revision int`; `caption`; `asset_ids uuid[]`; `script jsonb`; `targets jsonb`; `content_hash bytea`; `policy_check jsonb`; `config_release_id`; `created_by_type`, `created_by_user_id` | `UNIQUE (tenant_id, item_id, revision)`; append-only; lint de PII |
| `content_approvals` | `content` | Aprovação da revisão exata. Mesmo desenho de `campaign_approvals` | `revision_id`; `revision_hash bytea`; `approved_by_user_id`, `approved_at`; `subject_approved_by_user_id`, `subject_approved_at` (pessoa retratada, quando há avatar); `invalidated_at`, `invalidation_reason` | Append-only, exceto invalidação; classe LEGAL |
| `content_publications` | `content` | Publicação de uma revisão num destino | `approval_id`; `social_account_connection_id`; `target` (`instagram_feed`, `instagram_reel`, `instagram_story`, `facebook_page`; formatos em VER-65); `scheduled_for`; `status` ([`publication_status`](#marketing-1)); `external_post_id`; `correlation_key`; `ai_label_applied bool`; `published_at`, `status_reason` | `UNIQUE (tenant_id, correlation_key)` |
| `content_metric_snapshots` | `content` | Métrica de post reportada pelo provider | `publication_id`; `period_start`, `period_end`; `reach`, `impressions`, `engagements bigint`; `provider_reported_at`, `synced_at` | `UNIQUE (tenant_id, publication_id, period_start, period_end)`. Número externo, com timestamp |
| `generation_jobs` | `content` | Pedido de geração | `kind` (`image`, `video`, `avatar_video`); `item_id`; `avatar_profile_id`; `request jsonb` (roteiro aprovado, referências, formato); `status` ([`generation_status`](#marketing-1)); `cost_micros`; `requested_by_user_id` | Índice `(tenant_id, status)` |
| `generation_steps` | `content` | Etapa do pipeline com o artefato produzido | `job_id`; `step` (`script`, `audio`, `scene`, `compose`, `captions`); `seq int`; `status`; `artifact_asset_id` → `content_assets`; `input_hash bytea` | `UNIQUE (tenant_id, job_id, step, seq)`. Etapa pronta com o mesmo `input_hash` é reaproveitada |
| `generation_attempts` | `content` | Chamada ao fornecedor, gravada antes do envio | `step_id`; `attempt int`; `provider`, `model`, `model_version`; `params jsonb`; `idempotency_key`; `external_job_id`; `status` (`submitting`, `submitted`, `succeeded`, `failed`, `uncertain`); `latency_ms`, `duration_ms`; `cost_micros`; `error_code` | `UNIQUE (tenant_id, step_id, attempt)`; `UNIQUE (provider, external_job_id)`. `uncertain` é reconciliado antes de reenviar |
| `strategy_runs` | `marketing` | Execução do agente estrategista | `trigger` (`scheduled`, `on_demand`); `period_start`, `period_end`; `inputs_hash bytea`; `inputs_summary jsonb` (só agregados); `model_profile`; `config_release_id`; `plan jsonb` (itens com justificativa e evidência); `status` (`running`, `proposed`, `failed`, `expired`); `cost_micros` | Item do plano tem estado próprio (`proposed`, `accepted`, `edited`, `rejected`) dentro de `plan`; aceite cria `campaign_briefs` ou `content_items` |
| `social_account_connections` | `integrations` | Conta do Instagram e Página da clínica | `provider`; `external_account_id`; `account_kind` (`instagram`, `facebook_page`); `status` ([`connection_status`](#registro-e-conexões)); `credential_ref`; `scopes text[]` | `UNIQUE (tenant_id, provider, external_account_id)`. Mesma regra de `ad_account_connections` |

Mudanças em tabelas existentes (P3): `campaign_assets` ganha `content_asset_id` → `content_assets` como terceira forma de conteúdo; `job_kind` ganha `strategy_run`, `content_publish` e `generation_poll`; `work_item_kind` ganha `avatar_content_review`; `usage_records` passa a medir `generated_images`, `generated_video_seconds` e `content_cost_micros`. O kill switch de alvo `marketing` cobre publicação orgânica e estrategista; não há alvo novo.

## Analytics e projeções

```mermaid
erDiagram
  contacts ||--o{ attribution_touches : "origem"
  conversations ||--o{ attribution_touches : "observada em"
  tenants ||--o{ projection_checkpoints : "frescor"
  tenants ||--o{ appointment_funnel_daily : "projeção"
  tenants ||--o{ channel_metrics_daily : "projeção"
```

### `attribution_touches`

Origem observada do lead (SYS-MKT-03). Gravada uma vez por observação; nada é inferido. Substitui `lead_sources` do PRD 5.2, que vira o enum `source`.

Módulo `analytics` · Dados PII (`click_id`) · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `conversation_id` | uuid | S | | → `conversations` |
| `source` | text | N | | [`touch_source`](#analytics) |
| `capture_method` | text | N | | `ctwa_referral`, `utm`, `message_text`, `staff_action`, `default` |
| `confidence` | text | N | | `high`, `medium`, `low` |
| `is_first_touch` | boolean | N | false | |
| `external_campaign_id`, `external_ad_id` | text | S | | Do referral |
| `click_id` | text | S | | `ctwa_clid` |
| `referral_headline` | text | S | | Texto do anúncio, não do paciente |
| `occurred_at` | timestamptz | N | | |

Constraints: `UNIQUE (tenant_id, contact_id) WHERE is_first_touch`. Índice `(tenant_id, source, occurred_at)`.

### Projeções

Idempotentes e reconstruíveis por janela ([Dados e tenancy, projeções](dados-e-tenancy.md#projeções-prd-54)). Sem dado pessoal. Retenção PROJEÇÃO. Módulo `analytics`. Escritas só pelo `analytics` (upsert pelo grão: `ON CONFLICT` na unique do grão).

| Tabela | Grão (único) | Medidas | Fonte | Features |
|---|---|---|---|---|
| `appointment_funnel_daily` | `(tenant_id, day, source, service_id, location_id)` | `leads`, `engaged`, `qualified`, `booked`, `attendance_confirmed`, `attended`, `no_show`, `lost`, `non_patients`. `qualified` conta pelo dia de `opportunities.qualified_at` | `opportunity_state_history`, `opportunities`, `appointments`, `attribution_touches` | F-ANL-02, F-ANL-05 |
| `appointment_volume_daily` | `(tenant_id, day, professional_id, service_id, location_id)` | `created`, `cancelled`, `attended`, `no_show`, `by_agent`, `by_staff` | `appointments` | F-ANL-03 |
| `staff_performance_daily` | `(tenant_id, day, user_id)` | `handoffs_assigned`, `booked_after_handoff`, `attended_after_handoff`, `first_reply_count`, `first_reply_sum_s`, `first_reply_le_5m`, `first_reply_le_30m`. Medidas somáveis: o período sai das linhas diárias (média e faixas, sem mediana) | `handoffs`, `messages`, `appointments` | F-ANL-04 |
| `channel_metrics_daily` | `(tenant_id, day, channel_account_id, message_template_id)` | `inbound`, `outbound`, `delivered`, `read`, `failed`, `billable`, `cost_micros`, `currency` | `messages`, `whatsapp_rate_cards` | F-ANL-06 |
| `campaign_attribution_daily` (P1) | `(tenant_id, day, campaign_id)` | `spend_minor`, `provider_conversations`, `internal_leads`, `internal_booked`, `internal_attended`, `unknown_share` | `campaign_metric_snapshots`, `attribution_touches` | F-MKT-09 |

`day` é data local no fuso do tenant. Como dimensões podem ser nulas (ex.: agendamento sem unidade), o grão é `UNIQUE NULLS NOT DISTINCT` e a PK é a padrão `(tenant_id, id)`.

### `projection_checkpoints`

Frescor de cada projeção por tenant. O dashboard mostra o atraso a partir daqui.

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `projection` | text | N | | Nome da tabela |
| `data_freshness_at` | timestamptz | N | | Até onde os dados refletem a fonte |
| `last_rebuilt_at` | timestamptz | S | | |
| `status` | text | N | `'ok'` | `ok`, `rebuilding`, `stale` |

PK `(tenant_id, projection)`. Módulo `analytics` · Dados — · Retenção PROJEÇÃO.

## Billing

```mermaid
erDiagram
  plans ||--o{ plan_entitlements : "libera"
  plans ||--o{ subscriptions : "assinado"
  tenants ||--o{ subscriptions : "assina"
  tenants ||--o| billing_customers : "cliente Asaas"
  tenants ||--o{ entitlement_overrides : "exceção"
  tenants ||--o{ payments : "paga"
  tenants ||--o{ usage_records : "consome"
  tenants ||--o| referral_codes : "código"
  tenants ||--o{ tenant_referrals : "indica"
```

| Tabela | Propósito | Colunas principais | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|---|
| `plans` (global) | Plano comercial | `id`; `code text`; `name`; `status` (`active`, `retired`); `price_minor`, `currency`; `interval` (`month`, `year`) | `UNIQUE (code)` | — | TRANSACIONAL |
| `plan_entitlements` (global) | Direito por plano (chaves em [Configurações](configuracoes.md#entitlements-por-plano)) | `plan_id` → `plans`; `key`; `value jsonb`; `version int` | PK `(plan_id, key)`; escrita só por `platform_*` | — | TRANSACIONAL |
| `entitlement_overrides` | Exceção comercial ou cortesia por tenant | `key`; `value jsonb`; `reason`; `granted_by_user_id`; `expires_at` | Append-only; índice `(tenant_id, key, created_at DESC)`; vale o mais recente não expirado | — | LEGAL |
| `billing_customers` | Cliente do tenant no provider (Asaas, [ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md)), reaproveitado entre assinaturas | `provider_customer_id text` | PK `tenant_id`; `UNIQUE (provider_customer_id)`. Lido por `resolve_billing_customer` | — | LEGAL (fiscal) |
| `subscriptions` | Assinatura do tenant | `plan_id` → `plans`; `billing_mode` (`asaas`, `courtesy`, `manual_invoice`); `status` ([`subscription_status`](#identity-billing-e-plataforma)); `provider_subscription_id`; `current_period_start`, `current_period_end`; `cancel_at`; `courtesy_reason`; `promotion_code`; `version` | `UNIQUE (tenant_id) WHERE status IN ('incomplete','active','past_due')`; `UNIQUE (provider_subscription_id)`; histórico de assinaturas do mesmo cliente fica em linhas separadas; `CHECK ((billing_mode = 'courtesy') = (courtesy_reason IS NOT NULL))` | — | LEGAL (fiscal) |
| `payments` | Cobrança da assinatura reportada pelo Asaas, para a operação (F-OPS-05) | `subscription_id` → `subscriptions`; `provider_payment_id`; `amount_minor`, `currency`; `status` (`succeeded`, `failed`, `refunded`); `occurred_at` | `UNIQUE (provider_payment_id)` | — | LEGAL (fiscal) |
| `usage_records` | Medição de consumo (F-COB-04, NFR-12) | `meter` (`conversations`, `business_initiated_messages`, `llm_cost_micros`, `tts_characters`, `call_seconds`, `voice_cost_micros` (proposta, ADR 0026)); `quantity bigint`; `unit`; `period_start date`; `source_event_id`; `occurred_at` | `UNIQUE (tenant_id, meter, source_event_id)` (reentrega não cobra duas vezes); índice `(tenant_id, meter, period_start)` | — | LEGAL (fiscal) |
| `referral_codes` | Código de indicação do tenant (F-COB-06) | `code text`; `status` (`active`, `disabled`) | PK `tenant_id`; `UNIQUE (code)` | — | TRANSACIONAL |
| `tenant_referrals` | Indicação de um tenant por outro | `tenant_id` = quem indicou; `referred_tenant_id` → `tenants`; `code`; `status` (`pending`, `qualified`, `rewarded`, `void`); `reward_minor`, `currency`; `qualified_at`, `rewarded_at` | `UNIQUE (referred_tenant_id)`. O indicado não lê a linha (RLS do indicador) | — | TRANSACIONAL |

### Pagamento do paciente (P1, proposta)

Decidido no [ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md) (DEC-45, DEC-47, 10/11/2026; o provider é decisão "a princípio", VER-56 e JUR-23 podem reabrir). Módulo `payments` (proposto no ADR). Colunas, estados e a reserva que espera pagamento fecham no desenho do EP-56 (VAL-42); classe de dado e retenção em JUR-23.

| Tabela | Propósito | Colunas principais | Constraints e índices |
|---|---|---|---|
| `payment_accounts` | Subconta Asaas da clínica | `provider_account_id`; `status` (`pending`, `active`, `rejected`, `disabled`); `credential_ref`; `webhook_token_hash` (hash do token do webhook da subconta; proposta, VER-56) | PK `tenant_id`; `UNIQUE (provider_account_id)`. Lida por `resolve_payment_account`, que devolve `tenant_id` e `webhook_token_hash` |
| `patient_charges` | Cobrança enviada ao paciente | `contact_id`; `appointment_id` (nulo se avulsa); `service_id`; `kind` (`deposit`, `charge`); `amount_minor`, `currency`; `status` (`pending`, `paid`, `expired`, `refunded`, `cancelled`); `provider_charge_id`; `payment_url`; `expires_at`; `paid_at`; `confirmation_source` (`provider`, `manual`), `confirmed_by_user_id` (pagamento fora do link, F-FIN-07); `invoice_status` (`none`, `pending`, `issued`, `failed`, `cancelled`), `provider_invoice_id` (F-FIN-08) | `UNIQUE (provider_charge_id)`; uma cobrança `pending` de sinal por agendamento. Sem CPF nem dado de cartão |

Cortesia é `subscriptions.billing_mode = 'courtesy'`, fora das métricas de receita (F-OPS-01).

## Documentos e prontuário

Decidido no [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md) (DEC-52, DEC-38, 10/11/2026). Módulo `records`. Classe de dado e retenção em JUR-25 (documentos) e JUR-24 (evolução).

```mermaid
erDiagram
  appointments ||--o{ patient_documents : "gera"
  contacts ||--o{ patient_documents : "recebe"
  appointments ||--o| clinical_notes : "evolução (P1)"
  clinical_notes ||--o{ clinical_note_addenda : "correções (P1)"
```

### `patient_documents`

Documento gerado a partir de um modelo do release e enviado ao paciente (F-DOC-02, F-DOC-03). O agente lê só os `sent` (F-DOC-04).

Módulo `records` · Dados SAÚDE · Retenção a definir (JUR-25)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `appointment_id` | uuid | N | | → `appointments` |
| `service_id` | uuid | N | | → `services` |
| `release_id` | uuid | N | | Release de onde veio o modelo |
| `template_key` | text | N | | `document_templates[].key` |
| `kind` | text | N | | `post_care` |
| `source` | text | N | | `template` (M4), `llm_draft` (P1) |
| `status` | text | N | | [`patient_document_status`](#documentos-e-prontuário-1) |
| `body_text` | text | N | | Texto renderizado. É o que o agente lê |
| `body_sha256` | bytea | N | | Hash do texto enviado |
| `pdf_object_path` | text | S | | PDF no bucket `documents` |
| `clinical_note_id` | uuid | S | | → `clinical_notes` (P1, `llm_draft`) |
| `approved_by_user_id`, `approved_at` | uuid, timestamptz | S | | → `users`. Obrigatórios para `llm_draft` sair de `draft` |
| `send_due_at` | timestamptz | S | | Vencimento do job `post_care_document` |
| `sent_message_id`, `sent_at` | uuid, timestamptz | S | | → `messages` |
| `block_reason` | text | S | | `CHANNEL_POLICY_BLOCKED`, `template_missing`, `render_failed` |

Constraints: `UNIQUE (tenant_id, appointment_id, template_key)` (idempotência); `CHECK (source <> 'llm_draft' OR status IN ('draft','cancelled') OR approved_by_user_id IS NOT NULL)`. Índice `(tenant_id, contact_id, status)` para a tool do agente.

Comparecimento desfeito antes do envio leva `scheduled` a `cancelled` e cancela o job. Reenvio pela equipe usa a mesma linha e grava em `audit_logs`.

### Evolução clínica (P1, proposta)

Fecha no desenho do EP-58, com JUR-24.

| Tabela | Propósito | Colunas principais | Constraints e índices |
|---|---|---|---|
| `clinical_notes` | Evolução do atendimento, escrita por quem atendeu (F-DOC-05) | `appointment_id`; `contact_id`; `professional_id`; `author_user_id` (ligado ao profissional por `professionals.user_id`); `body` (SAÚDE); `status` (`open`, `signed`); `signed_at` | `UNIQUE (tenant_id, appointment_id)`. Trigger recusa `UPDATE` de `body` com `status = 'signed'`. Retenção a definir (JUR-24; mínimo de 20 anos pela Lei 13.787/2018) |
| `clinical_note_addenda` | Correção de evolução assinada | `clinical_note_id`; `author_user_id`; `body` (SAÚDE) | Append-only |

## Privacidade

```mermaid
erDiagram
  contacts ||--o{ consent_records : "eventos"
  contacts ||--o{ contact_consents : "estado atual"
  contacts ||--o{ data_subject_requests : "pedidos"
  tenants ||--o{ retention_runs : "expurgos"
```

### `consent_records`

Evento de consentimento, base legal ou opt-out (PRD 5.2). Append-only.

Módulo `policy` · Dados PII (por referência) · Retenção LEGAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `purpose` | text | N | | `service`, `relationship`, `marketing` |
| `action` | text | N | | `grant`, `revoke` |
| `basis` | text | S | | [`legal_basis`](#privacidade-1). Exigido em `grant` |
| `channel` | text | S | | `whatsapp`, `email`, `in_person`, `phone` |
| `source` | text | N | | `contact_message`, `opt_out_keyword`, `staff`, `outbound_start` |
| `evidence_message_id` | uuid | S | | → `messages` |
| `recorded_by_type` | text | N | | `contact`, `staff`, `agent`, `system` |
| `recorded_by_user_id` | uuid | S | | → `users` |
| `occurred_at` | timestamptz | N | | |

Índice `(tenant_id, contact_id, purpose, occurred_at DESC)`.

### `contact_consents`

Estado atual por contato e finalidade, gravado na mesma transação de `consent_records`. É o que a elegibilidade de envio lê (F-PRV-01).

PK `(tenant_id, contact_id, purpose)`. Colunas: `status` (`granted`, `revoked`), `basis`, `last_record_id` → `consent_records`, `updated_at`. Módulo `policy` · Dados PII · Retenção LEGAL.

Opt-out ("pare") revoga as três finalidades para envio automático. O contato que escreve de novo continua sendo atendido (resposta a inbound é finalidade `service` iniciada por ele); automações seguem bloqueadas até novo `grant`.

### `procedure_consents`

Termo de consentimento do procedimento enviado para assinatura (F-PRV-07, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md), DEC-51). Proposta: colunas de retenção fecham com JUR-22.

Colunas: `id`; `appointment_id` → `appointments`; `contact_id` → `contacts`; `service_id` → `services`; `release_id` (release de onde veio o texto); `term_key`; `term_sha256` (hash do texto enviado); `provider` (`autentique`); `provider_document_id`; `status` (`pending`, `sent`, `signed`, `refused`, `cancelled`, `failed`); `sent_at`, `signed_at`; `signed_object_path` (PDF assinado no GCS); `created_at`, `updated_at`. `UNIQUE (tenant_id, appointment_id, term_key)` (idempotência do envio); `UNIQUE (provider, provider_document_id)`. Módulo `policy` · Dados SAÚDE · Retenção a definir (JUR-22).

`signed` só é gravado pelo `worker` depois de reconsultar o documento no provider. Remarcação mantém a linha; cancelamento do agendamento leva `pending`/`sent` a `cancelled` e cancela o documento.

### `voice_clone_consents`

Evento de consentimento do locutor para o clone da própria voz (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), M5). Append-only. `consent_records` não serve: exige `contact_id`.

Módulo `policy` · Dados PII · Retenção LEGAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `voice_clone_id` | uuid | S | | → `voice_clones`. `ON DELETE SET NULL (voice_clone_id)` |
| `speaker_user_id` | uuid | N | | → `users` |
| `action` | text | N | | `grant`, `revoke` |
| `term_version` | text | S | | Exigido em `grant` |
| `term_sha256` | bytea | S | | Hash do texto aceito. Exigido em `grant` |
| `consent_media_id` | uuid | S | | → `media_objects` (`origin = voice_consent`): gravação da frase de consentimento, apagada junto com a voz. `ON DELETE SET NULL (consent_media_id)` |
| `consent_media_sha256` | bytea | S | | Hash da gravação. Exigido em `grant`; fica como prova depois que a gravação é apagada |
| `reason` | text | S | | Em `revoke`: `speaker`, `owner`, `user_deactivated` |
| `recorded_by_user_id` | uuid | N | | → `users` |
| `mfa_verified_at` | timestamptz | S | | Step-up do `grant` |
| `occurred_at` | timestamptz | N | now() | |

Constraints: `CHECK (action <> 'grant' OR recorded_by_user_id = speaker_user_id)` (só o próprio locutor consente); `grant` exige `term_version`, `term_sha256`, `consent_media_id` e `consent_media_sha256`. Índice `(tenant_id, voice_clone_id, occurred_at DESC)`. Consentimento vigente = último evento do clone é `grant`.

### `data_subject_requests`

Pedido do titular (F-PRV-05).

Módulo `policy` · Dados PII · Retenção LEGAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | S | | → `contacts`. Nulo até identificar |
| `kind` | text | N | | `access`, `correction`, `export`, `deletion`, `opposition` |
| `status` | text | N | `'received'` | `received`, `identity_check`, `in_progress`, `completed`, `rejected` |
| `received_via` | text | N | | `whatsapp`, `email`, `staff`, `platform` |
| `due_at` | timestamptz | N | | Prazo legal |
| `handled_by_user_id` | uuid | S | | → `users` |
| `outcome_note` | text | S | | Sem conteúdo do titular |
| `export_object_path` | text | S | | Arquivo de exportação no GCS, com expiração |
| `completed_at` | timestamptz | S | | |

### `retention_runs`

Execução do expurgo por classe de dado (F-PRV-06). Em modo `report_only` até os prazos do [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) serem fixados.

Módulo `policy` · Dados — · Retenção LEGAL · Append-only

Colunas: `data_class` (classe de retenção), `mode` (`report_only`, `purge`), `cutoff timestamptz`, `rows_affected bigint`, `objects_affected bigint`, `started_at`, `finished_at`, `error_code`.

## Integrações

```mermaid
erDiagram
  integration_credentials ||--o{ channel_accounts : "credential_ref"
  integration_credentials ||--o{ calendar_connections : "credential_ref"
  integration_credentials ||--o{ ad_account_connections : "credential_ref"
  integration_credentials ||--o{ conversion_api_connections : "credential_ref"
  calendar_connections ||--o{ calendar_mappings : "agendas"
```

| Tabela | Propósito | Colunas principais | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|---|
| `integration_credentials` | Segredo cifrado por envelope ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) | `provider`; `kind` (`oauth_refresh_token`, `access_token`, `app_secret`, `api_token`); `ciphertext bytea`; `wrapped_dek bytea`; `kms_key_version text`; `rotated_at`; `revoked_at` | Nunca devolvida pela API. Só `integrations` lê | SEGREDO | CREDENCIAL (apagada após revogação + 30 dias) |
| `calendar_connections` | Conta Google conectada (registro) | `provider` (`google`); `external_account_id`; `account_email citext`; `credential_ref` → `integration_credentials`; `scopes text[]`; `status` (`connection_status`); `status_reason`; `last_success_at` | `UNIQUE (tenant_id, provider, external_account_id) WHERE status <> 'archived'` | PII (`account_email`), SEGREDO-REF | TRANSACIONAL |
| `ad_account_connections` | Conta de anúncios (P1) | `provider` (`meta_ads`, `google_ads`); `external_account_id`; `currency`; `credential_ref`; `permissions text[]`; `status`; `status_reason` | `UNIQUE (tenant_id, provider, external_account_id) WHERE status <> 'archived'` | SEGREDO-REF | TRANSACIONAL |
| `conversion_api_connections` | Pixel e token da CAPI (DEC-13) | `provider` (`meta`); `pixel_id`; `credential_ref`; `test_event_code`; `status` | `UNIQUE (tenant_id, provider, pixel_id) WHERE status <> 'archived'` | SEGREDO-REF | TRANSACIONAL |
| `oauth_states` | Estado anti-CSRF do fluxo OAuth | `state_hash bytea`; `user_id` → `users`; `provider`; `purpose`; `expires_at` | PK `(tenant_id, id)`; `UNIQUE (state_hash)` | — | HORAS |

`credential_ref` aponta para `integration_credentials(tenant_id, id)` por FK composta com `ON DELETE SET NULL (credential_ref)`: a credencial é apagada 30 dias após a revogação e a conexão fica sem referência (status `disconnected` ou `archived`).

## Auditoria, eventos e entrega

Infraestrutura de consistência ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md), [Backend](backend-e-modulos.md#outbox-e-filas)).

```mermaid
erDiagram
  outbox }o--o| domain_events : "publica"
  domain_events ||--o{ consumer_dedup : "consumido uma vez"
  tenants ||--o{ idempotency_keys : "mutações"
  tenants ||--o{ audit_logs : "trilha"
  provider_event_dedup ||--|| inbound_events : "aceito uma vez"
```

### `outbox`

Task a enfileirar no Cloud Tasks, gravada na mesma transação da mudança.

Módulo `core` · Dados — · Retenção OPERACIONAL (7 dias após `done`; `dead` até tratado) · `tenant_id` nulo só em task de plataforma · PK `id`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | |
| `tenant_id` | uuid | S | | → `tenants` |
| `kind` | text | N | | Tipo da task e fila |
| `dedup_key` | text | N | | Chave de dedup do efeito |
| `enqueue_generation` | smallint | N | 0 | Nome da task = hash(`dedup_key`:`enqueue_generation`). Incrementa só no replay de `dead` e no reenvio de `enqueued` perdida ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| `payload` | jsonb | N | | IDs e dados mínimos. Sem conteúdo |
| `domain_event_id` | uuid | S | | Evento que originou, se houver |
| `schedule_at` | timestamptz | N | now() | |
| `status` | text | N | `'pending'` | [`outbox_status`](#automação-e-entrega) |
| `attempts` | smallint | N | 0 | |
| `last_error_code` | text | S | | |
| `enqueued_at`, `done_at` | timestamptz | S | | |
| `created_at` | timestamptz | N | now() | |

Constraints: `UNIQUE (dedup_key)`. Índices: `(schedule_at) WHERE status = 'pending'` (claim por `schedule_at <= now()`); `(enqueued_at) WHERE status = 'enqueued'`; `(tenant_id, status) WHERE status = 'dead'`.

### `consumer_dedup`

Efeito de consumidor aplicado uma vez, na mesma transação do efeito. É o `inbox_dedup` do PRD 5.2.

PK `(consumer, event_id)`. Colunas: `tenant_id`, `processed_at`. Módulo `core` · Dados — · Retenção OPERACIONAL (30 dias, maior que a janela de retry).

### `idempotency_keys`

Mutação HTTP crítica com `Idempotency-Key` (PRD 6.3).

Módulo `core` · Dados — · Retenção OPERACIONAL (24 h)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `operation_type` | text | N | | `operation_id` da rota |
| `idempotency_key` | text | N | | |
| `request_hash` | bytea | N | | Corpo diferente com a mesma chave: 409 `IDEMPOTENCY_CONFLICT` |
| `user_id` | uuid | S | | → `users` |
| `status` | text | N | `'in_progress'` | `in_progress`, `completed` |
| `response_status` | smallint | S | | |
| `response_body` | jsonb | S | | Só IDs e estados; nada de conteúdo |
| `expires_at` | timestamptz | N | | |

Constraints: `UNIQUE (tenant_id, operation_type, idempotency_key)`. Índice `(expires_at)`.

### `domain_events`

Journal de eventos selecionados (PRD 5.4, 6.5). Não é event sourcing. Fonte de timeline, de consumidores e do rebuild de projeções.

Módulo `core` (cada módulo grava os próprios eventos via `core`) · Dados — (payload mínimo, sem PII) · Retenção JOURNAL · Append-only · PK `(tenant_id, id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `event_type` | text | N | | `appointment.booked`... Validado contra o registro de schemas (`events.py` de cada módulo), sem `CHECK` |
| `schema_version` | smallint | N | | |
| `aggregate_type` | text | N | | |
| `aggregate_id` | uuid | N | | |
| `payload` | jsonb | N | | IDs e estados |
| `actor_type` | text | N | | `user`, `platform_user`, `agent`, `system`, `contact` |
| `actor_id` | uuid | S | | |
| `correlation_id`, `causation_id` | text | S | | |
| `occurred_at` | timestamptz | N | | |
| `recorded_at` | timestamptz | N | now() | |

Índices: `(tenant_id, occurred_at, event_type)` (PRD 5.3); `(tenant_id, aggregate_type, aggregate_id, occurred_at)`.

### `audit_logs`

Quem fez o quê (NFR-07, F-PRV-04). Append-only: o papel de runtime só tem `INSERT` e `SELECT`.

Módulo `policy` · Dados — (`metadata_redacted` sem PII) · Retenção LEGAL · `tenant_id` nulo só em ação de plataforma sem tenant · PK `id`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | |
| `tenant_id` | uuid | S | | |
| `actor_type` | text | N | | `user`, `platform_user`, `agent`, `system_worker`, `contact` |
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

## Estados e enums

Valores de `CHECK`. Onde o PRD 4 define a state machine, os nomes são os dele; desvios marcados.

### Conversa

`conversation_state` (PRD 4.1). Vale para o episódio corrente da thread.

```mermaid
stateDiagram-v2
  [*] --> open: inbound novo
  open --> understanding: turno começou
  understanding --> action_pending: tool com efeito em curso
  understanding --> active: respondeu
  action_pending --> active: resultado
  active --> understanding: nova mensagem
  active --> resolved: desfecho ou inatividade
  resolved --> open: inbound novo
  open --> waiting_human: handoff
  understanding --> waiting_human: handoff
  active --> waiting_human: handoff
  action_pending --> waiting_human: handoff
  understanding --> failed_safe: falha, loop, budget
  action_pending --> failed_safe: falha
  failed_safe --> waiting_human: handoff aberto
  waiting_human --> active: devolvida ao agente
  waiting_human --> resolved: resolvida pela equipe
  suspended_opt_out --> open: contato escreve de novo
```

Opt-out leva qualquer estado a `suspended_opt_out` (omitido no diagrama). `failed_safe` é transitório: dura até o handoff abrir, na mesma transação do turno que falhou. A interface mostra a falha por `handoffs.reason_code` (`safe_failure`, `automated_sender_loop`), não pelo estado.

| Enum | Valores |
|---|---|
| `conversation_state` | `open`, `understanding`, `action_pending`, `active`, `resolved`, `waiting_human`, `suspended_opt_out`, `failed_safe` |
| `ai_mode` | `auto`, `paused`, `handoff` |
| `handoff_status` | `open` (sem responsável), `assigned`, `closed` |
| `handoff_reason` | `contact_requested`, `clinical_question`, `urgent`, `complaint`, `price_negotiation`, `custom_topic`, `no_progress`, `automated_sender_loop`, `budget_exceeded`, `kill_switch`, `provider_error`, `safe_failure`, `staff_takeover`, `change_needs_human`, `call_handoff` (proposta) |

`ai_mode` e `state` são independentes: `ai_mode` diz quem responde; `state` diz em que ponto está o atendimento. Handoff tem precedência sobre automação: com `ai_mode <> 'auto'`, jobs da conversa ficam suspensos.

### Oportunidade

`opportunity_state` (PRD 4.2, com desvios aceitos em ACE-04).

```mermaid
stateDiagram-v2
  [*] --> new
  new --> engaged: houve troca
  engaged --> qualified: qualificado (agente ou equipe)
  engaged --> scheduling: pediu ou recebeu horários
  qualified --> scheduling: pediu ou recebeu horários
  scheduling --> booked: reserva verificada
  new --> booked: reserva direta
  engaged --> booked: reserva direta
  qualified --> booked: reserva direta
  booked --> attendance_confirmed: presença confirmada
  booked --> attended
  attendance_confirmed --> attended: comparecimento verificado
  booked --> no_show
  attendance_confirmed --> no_show
  booked --> cancelled: reserva cancelada
  attendance_confirmed --> cancelled
  cancelled --> scheduling: nova tentativa
  no_show --> scheduling: nova tentativa
  attended --> won: fechou tratamento (manual)
  new --> lost
  engaged --> lost
  qualified --> lost
  scheduling --> lost
  cancelled --> lost
  no_show --> lost
  attended --> lost
  won --> [*]
  lost --> [*]
```

| Enum | Valores |
|---|---|
| `opportunity_state` | `new`, `engaged`, `qualified`, `scheduling`, `booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`, `won`, `lost` |
| `lost_reason` | `no_response`, `not_interested`, `price`, `chose_competitor`, `not_a_patient`, `unreachable`, `no_conversion_after_visit`, `other` |

Desvios do PRD 4.2 (aceitos em ACE-04, 10/11/2026):

- `booked` = reserva verificada (`appointments.status = confirmed`). `attendance_confirmed` = paciente confirmou presença (`attendance_confirmed_at`). Resolve C3 sem estado duplicado. O nome `confirmed` existe só em `appointment_status`, para query, evento e log não confundirem os dois fatos.
- `qualified` novo: lead qualificado pela tool de funil do agente ou pela equipe. Grava `qualified_at` e o evento `opportunity.qualified`. Fonte do marco de F-ANL-05. Reserva direta pula o estado, mas grava `qualified_at`.
- `won` novo: venda do tratamento após a avaliação. Cobre o registro de venda que as clínicas fazem no funil da v0. Só a partir de `attended` (DEC-06).
- `needs_human` removido: handoff é da conversa (`ai_mode`, `handoffs`). Ter o mesmo fato na oportunidade criaria duas fontes.
- Terminais: `won`, `lost`. Contato que volta depois de terminal abre oportunidade nova.
- Estados de agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) e `current_appointment_id` são projeção eventual de `appointments` ([princípio 3](#princípios)): só mudam pelo consumidor de `appointment.*`, idempotente, e o rebuild por janela reconcilia a partir de `appointments`. O quadro não aceita arraste para eles (F-CRM-04).

### Agenda

`appointment_status`: igual ao PRD 4.3, sem desvio. Diagrama no [PRD](../02-requisitos/system-prd.md#43-agendamento).

| Enum | Valores |
|---|---|
| `appointment_status` | `requested`, `pending_provider`, `confirmed`, `reschedule_pending`, `cancel_pending`, `needs_reconciliation`, `failed`, `cancelled`, `attended`, `no_show` |
| `intent_status` | `pending`, `succeeded`, `failed`, `needs_reconciliation`, `expired` |
| `attendance_source` | `manual_verified`, `check_in`, `trusted_provider` |
| `attendance_confirmation_source` | `staff`, `contact_reply` |
| `appointment_mode` | `in_person`, `online` |

### Canais e mensagens

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> blocked: elegibilidade negada
  queued --> sending
  sending --> sent: wamid gravado
  sending --> failed: erro definitivo
  sending --> ambiguous: retry sem wamid
  ambiguous --> sending: reenvio manual
```

| Enum | Valores |
|---|---|
| `send_state` | `queued`, `sending`, `sent`, `ambiguous`, `failed`, `blocked` |
| `delivery_state` | `accepted`, `sent`, `delivered`, `read`, `failed`. Ordem `accepted` < `sent` < `delivered` < `read`; transição para trás é ignorada; `failed` aceito só a partir de `accepted` ou `sent` e terminal (ACE-04) |
| `message_content_type` | `text`, `image`, `audio`, `video`, `document`, `sticker`, `location`, `contacts`, `template`, `interactive`, `reaction`, `unsupported`, `call` (proposta, ADR 0027) |
| `template_status` | `draft`, `submitted`, `approved`, `rejected`, `paused`, `disabled` |
| `pricing_category` | `marketing`, `utility`, `authentication`, `service`, `referral_conversion` |
| `call_status` | `queued` (M6), `ringing` (M6), `in_progress`, `completed`, `missed` (M6), `rejected`, `failed` (proposta, ADR 0027) |
| `call_direction` | `inbound`, `outbound` (M6) |
| `calling_status` | `disabled`, `enabling`, `enabled`, `restricted` (restrição da Meta), `disabling` |
| `call_permission_status` | `granted`, `expired`, `revoked` (M6) |

### Agente

| Enum | Valores |
|---|---|
| `turn_phase` | `planning`, `effects_committed`, `composed`, `done`, `failed` |
| `turn_outcome` | `replied`, `handed_off`, `safe_failure`, `skipped`, `blocked` |
| `tool_call_status` | `requested`, `denied`, `succeeded`, `failed`, `needs_reconciliation` |

### CRM

| Enum | Valores |
|---|---|
| `contact_type` | `prospect`, `non_patient`, `test` |
| `work_item_kind` | `handoff_open`, `appointment_reconciliation`, `attendance_confirmation`, `unanswered_conversation`, `connection_broken`, `send_ambiguous`, `data_subject_request`, `patient_document` (envio bloqueado no M4; rascunho aguardando aprovação no P1), `consent_term_pending` (termo não assinado na véspera; M4, proposta, ACE-26) |
| `work_item_status` | `open`, `done`, `dismissed`, `expired` |

### Documentos e prontuário

| Enum | Valores |
|---|---|
| `patient_document_status` | `draft` (P1), `scheduled`, `sent`, `blocked`, `cancelled` |

### Automação e entrega

| Enum | Valores |
|---|---|
| `job_kind` | `reengagement_in_window`, `reengagement_after_window`, `appointment_reminder`, `attendance_confirmation_due`, `inactivity_close`, `birthday`, `satisfaction_survey`, `reactivation`, `handoff_auto_return`, `kpi_alert_evaluation`, `post_care_document` (M4), `consent_term_check` (M4, proposta, ACE-26), `call_session_timeout` (M5), `outbound_call` (M6) (proposta) |
| `job_status` | `pending`, `enqueued`, `done`, `skipped` (condição mudou), `cancelled`, `failed` |
| `outbox_status` | `pending`, `enqueued`, `done`, `dead` |

### Marketing

| Enum | Valores |
|---|---|
| `brief_status` | `draft`, `pending_approval`, `approved`, `approval_invalidated`, `archived` |
| `campaign_status` | `publishing`, `active`, `paused`, `provider_rejected`, `ended`, `failed` |
| `autonomy_level` | `L0`, `L1`, `L2`, `L3` (L4 não existe) |
| `content_item_status` (P3, proposta) | `draft`, `pending_approval`, `approved`, `approval_invalidated`, `archived` |
| `publication_status` (P3, proposta) | `scheduled`, `publishing`, `published`, `provider_rejected`, `failed`, `deleted` |
| `generation_status` (P3, proposta) | `queued`, `running`, `needs_review`, `succeeded`, `failed`, `cancelled` |
| `avatar_status` (P3, proposta) | `processing`, `needs_verification`, `ready`, `failed`, `revoked`, `deleted` |

### Analytics

| Enum | Valores |
|---|---|
| `touch_source` | `meta_ads`, `google_ads`, `website`, `organic`, `outbound`, `referral`, `unknown` |
| `capture_method` | `ctwa_referral`, `utm`, `message_text`, `staff_action`, `default` |
| `confidence` | `high`, `medium`, `low` |

### Privacidade

| Enum | Valores |
|---|---|
| `consent_purpose` | `service`, `relationship`, `marketing` |
| `legal_basis` | `consent`, `contract`, `legitimate_interest`, `health_protection`, `legal_obligation`. Lista final depende de revisão jurídica (ADR-009 do PRD, D3) |

### Registro e conexões

| Enum | Valores |
|---|---|
| `registry_status` | `active`, `archived` |
| `connection_status` | `pending`, `connected`, `needs_attention`, `broken`, `disconnected`, `archived` |
| `voice_clone_status` | `processing`, `needs_verification`, `ready`, `failed`, `revoked`, `deleted` (proposta, ADR 0026) |

### Identity, billing e plataforma

```mermaid
stateDiagram-v2
  [*] --> onboarding
  onboarding --> active: WhatsApp conectado + pagamento (DEC-07)
  active --> restricted: assinatura past_due
  restricted --> active: pagamento regularizado
  active --> suspended: operação
  restricted --> suspended: operação
  suspended --> active: operação
  active --> closed: assinatura cancelled
  restricted --> closed
  suspended --> closed
  closed --> erased: prazo contratual
```

| Enum | Valores |
|---|---|
| `tenant_status` | `onboarding`, `active`, `restricted`, `suspended`, `closed`, `erased`. Estado de acesso, decidido por `identity` a partir de eventos de `billing` e do checklist. A API aplica o bloqueio (F-COB-01) |
| `subscription_status` | Derivado das cobranças da assinatura no Asaas (ADR 0022; mapeamento exato em VER-56). `incomplete`: criada, primeira cobrança não paga; existe para a conta não operar sem pagamento. `active`: em dia (também cortesia e fatura manual). `past_due`: cobrança vencida; leva o tenant a `restricted`. `cancelled`: assinatura encerrada; a linha fica como histórico. Sem `trialing`: não há trial (DEC-07, 10/11/2026). O Simulador funciona em `onboarding` sem ser trial |
| `membership_role` | `owner`, `staff`, `read_only` |
| `platform_role` | `platform_support_scoped`, `platform_billing`, `platform_admin` |

## Volume, particionamento e expurgo

No volume do P0, nenhuma tabela precisa de partição. O desenho deixa a partição possível sem reescrever dados.

| Tabela | Crescimento | Plano |
|---|---|---|
| `messages` | Maior tabela. Linear em conversas | Sem partição no P0. Gatilho para particionar: 50 milhões de linhas ou índice de inbox acima de 10% da RAM da instância. Partição por `RANGE (id)`: UUIDv7 é ordenado por tempo, então o limite de cada mês é um UUID com o timestamp do dia 1 e o resto zerado. A PK `(tenant_id, id)` já inclui a chave de partição. As uniques sem `id` (`provider_message_id`, `outbound_key`) não valem em tabela particionada: passam para uma tabela de chaves `message_keys` (não particionada, só chave → `id`) na mesma transação |
| `message_contents` | Igual a `messages`, mas expurgada | Expurgo por `DELETE ... WHERE tenant_id = :t AND occurred_at < :cutoff` em lotes de 5 mil, com `messages.content_purged_at` na mesma transação do lote. Se particionada junto com `messages`, o expurgo de um tenant continua por `DELETE` (a partição é por tempo, não por tenant) |
| `domain_events` | Um evento por mudança selecionada | Sem partição no P0. Mesmo esquema de `RANGE (id)` por mês. Retenção JOURNAL: partição inteira sai com `DETACH` + `DROP`, sem `DELETE` linha a linha. Antes de descartar, as projeções precisam estar reconstruídas além da janela |
| `agent_turns`, `tool_calls` | Um turno por resposta | Sem partição. Expurgo de `arguments` e `result` por `UPDATE` em lote |
| `audit_logs` | Moderado | Sem partição. Exportação anual para GCS antes do expurgo legal |
| `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys`, `inbound_events`, `pending_delivery_status`, `verified_slots`, `oauth_states` | Alto giro | `dedup-cleanup` e `retention-purge` em lotes. `autovacuum` agressivo por tabela (`autovacuum_vacuum_scale_factor = 0.02`) |

Regra para toda nova unique em tabela candidata a partição: ou inclui `id`, ou nasce numa tabela de chaves.

## Diferenças para a versão anterior de Dados e tenancy

[Dados e tenancy](dados-e-tenancy.md) listava as entidades. A lista saiu de lá; este documento passa a ser a fonte das tabelas. Diferenças:

| Antes | Agora | Motivo |
|---|---|---|
| Linhas migradas mantêm UUID da v0; derivadas em UUIDv5 (E34) | UUIDv7 gerado na aplicação para tudo | Não há importação da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Ordem por tempo e partição por `id` sem exceção |
| PK `id` + FK composta `(tenant_id, id)` sem regra de índice | PK `(tenant_id, id)`; `UNIQUE (id)` só onde há busca sem tenant | Alvo de FK composta sem índice extra |
| `tenants.plan_id`, `plan_status` | `subscriptions.plan_id`, `subscriptions.status`; `tenants.status` é estado de acesso | Tier, cobrança e acesso são fatos diferentes |
| `conversations.assumed_by`, `assumed_at`, `tags` | `handoffs` (ciclos) + `conversations.assignee_user_id` (projeção); etiquetas em `contact_tags` | Histórico append-only; etiqueta é da pessoa |
| `conversation_reads` | `conversation_read_cursors` | Nome novo |
| Tabela `conversation_state` (memória curta) | `agent_memory`, coluna `memory` | O nome colidia com o enum de estado da conversa |
| `messages.content` | `message_contents` (tabela própria) | Expurgo por `DELETE`, acesso a conteúdo separado |
| `staff_tasks` | `work_items` | Fila de trabalho unificada (F-ATD-16), não tarefa D-1 |
| `pipelines`, `pipeline_stages` | `funnels`, `funnel_stages` com `canonical_state` | Já estava em [Configurações](configuracoes.md); consolidado |
| `lead_sources` | Enum `touch_source` em `attribution_touches`; `opportunities.origin_touch_id` | Catálogo fixo não precisa de tabela |
| `opportunities.state` com `needs_human` | Sem `needs_human`; com `qualified` e `won`; `attendance_confirmed` = presença confirmada | [Oportunidade](#oportunidade) |
| Notas de contato (`patients.notes`) | `notes` com sujeito contato, agendamento ou oportunidade | Uma tabela de texto livre com uma retenção |
| `calendar_connections.watch_*` | Watch e `sync_token` em `calendar_mappings` | O watch é por agenda, não por conta |
| Relacionamento (`nps_responses`, `referrals`, `suggestions`) "se mantidos" | `survey_responses`, `referral_codes` + `tenant_referrals`, `product_feedback` | Features F-AUT-09, F-COB-06, F-BAS-03 |
| — | `verified_slots`, `contact_consents`, `data_subject_requests`, `retention_runs`, `notification_rules`, `notification_deliveries`, `kpi_alert_rules`, `test_allowlist_entries`, `reply_suggestions`, `sandbox_*`, `eval_runs`, `payments`, `whatsapp_rate_cards`, `projection_checkpoints`, `appointment_volume_daily`, `staff_performance_daily`, `oauth_states`, `campaign_brief_revisions`, `campaign_budget_changes`, `conversion_events` | Features do catálogo sem tabela antes |
| PRD 5.2 `clinics`, `service_professionals`, `availability_policies`, `budget_policies` | Não existem. Perfil, vínculos, grade e verba no release | [Configurações](configuracoes.md#documentos-afetados) |

Documentos alinhados a este modelo nesta rodada: [Glossário](../00-visao/glossario.md).

## Em aberto

Status consolidado em [Pendências](../pendencias/README.md).

| Tema | Dependência |
|---|---|
| Bases legais aceitas e registro do contato ativo (JUR-10) | D3, revisão jurídica |
| Prazos das classes de retenção (JUR-12) | [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) |
| `EXCLUDE` de sobreposição em `appointments` com encaixe intencional (VER-13) | Validar com as clínicas |
| Retenção de `procedure_consents` e do PDF assinado (DEC-37, DEC-51) | JUR-22: base legal, classe SAÚDE e retenção. Feature no M4 |
| Base legal e retenção de `patient_documents` e do PDF (DEC-52) | JUR-25. Feature no M4 |
| Guarda, acesso e autoria de `clinical_notes` (DEC-38) | JUR-24. Feature no P1 |
| Prazo de guarda da prova de consentimento do clone (`voice_clone_consents`) | JUR-12 |
| Tabelas, colunas e enums de voz (proposta) | ACE-28 |
| Tabelas e enums do Estúdio de conteúdo (P3, proposta) | ACE-29; biometria do avatar em JUR-30 |
