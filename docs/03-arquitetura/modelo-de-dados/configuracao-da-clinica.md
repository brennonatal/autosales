# Configuração da clínica

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

Três classes de dado ([Configurações](../configuracoes/classes-de-dado-e-armazenamento.md#três-classes-de-dado)): registro (tabelas tipadas), configuração versionada (JSONB por release) e controle operacional (tabelas tipadas, efeito imediato).

```mermaid
erDiagram
  tenants ||--o{ locations : "registro"
  tenants ||--o{ professionals : "registro"
  tenants ||--o{ services : "registro"
  tenants ||--o{ notification_recipients : "registro"
  locations ||--o{ availability_exceptions : "fecha"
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

## `locations`

Unidade de atendimento (registro). Nome e endereço que o agente usa estão no release (`locations[]`).

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `label` | text | N | | Rótulo no console |
| `status` | text | N | `'active'` | [`registry_status`](estados-e-enums.md#registro-e-conexões) |

## `professionals`

Profissional que atende (registro). Nome e especialidade ficam aqui, fora do release, para correção ou anonimização sem tocar documento imutável.

Módulo `clinic_config` · Dados PII · Retenção TRANSACIONAL (anonimizado no arquivamento a pedido)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `display_name` | text | N | | |
| `headline` | text | S | | Especialidade exibível |
| `user_id` | uuid | S | | → `users`, se o profissional também usa o console. Sem papel próprio: o usuário é `staff` ou `read_only` com este vínculo (DEC-08, 10/11/2026) |
| `status` | text | N | `'active'` | `registry_status` |

## `services`

Serviço oferecido (registro). Duração, preço informativo e modalidade estão no release (`services[]`).

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `label` | text | N | | |
| `default_duration_min` | int | S | | Usada pela agenda manual enquanto o serviço não está publicado ([Agenda manual](../configuracoes/classes-de-dado-e-armazenamento.md#agenda-manual)) |
| `status` | text | N | `'active'` | `registry_status` |

Não há tabela de vínculo serviço × profissional: o vínculo é `professionals[].service_ids` no release (desvio do `service_professionals` do PRD 5.2, ver [Configurações](../configuracoes.md#documentos-afetados)).

## `notification_recipients`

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

## `availability_exceptions`

Feriado e fechamento da clínica ou de uma unidade. Controle operacional, vale na hora. Férias e bloqueios de profissional não ficam aqui: são eventos na agenda Google dele, lidos por `calendar_busy_blocks` e pelo provider (DEC-18, [ADR 0014](../../adr/0014-calendar-provider-google.md)).

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `location_id` | uuid | S | | → `locations`. Nulo: a clínica inteira fecha (todos os horários, inclusive online). Preenchido: só os horários presenciais dessa unidade |
| `kind` | text | N | | `holiday`, `closure` |
| `starts_at`, `ends_at` | timestamptz | N | | `CHECK (ends_at > starts_at)` |
| `reason` | text | S | | Sem dado pessoal (lint) |
| `created_by_user_id` | uuid | N | | → `users` |
| `cancelled_at` | timestamptz | S | | |

Índice `(tenant_id, starts_at, ends_at) WHERE cancelled_at IS NULL`.

## `notification_rules`

Quem é avisado de quê (F-BAS-02). Controle operacional; forma em [Configurações](../configuracoes/catalogo-canais-e-automacoes.md#notificações-da-equipe-notifications).

Módulo `clinic_config` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `event` | text | N | | `handoff_opened`, `contact_message_unassigned`, `work_item_created`, `connection_broken` |
| `channels` | text[] | N | | Subconjunto de `browser`, `whatsapp_template`, `email` |
| `recipient_roles` | text[] | N | `'{}'` | |
| `recipient_user_ids` | uuid[] | N | `'{}'` | Sem FK ([lista de IDs](../modelo-de-dados.md#convenções-deste-schema)). Ao salvar, só usuários com membership `active` no tenant. No envio, o destinatário é resolvido de novo: (`recipient_roles` ∪ `recipient_user_ids`) ∩ memberships `active`; ID sem membership ativa é ignorado. Remover membro não toca a regra. Conjunto vazio: aviso aos `owner` ([regra sem destinatário](../configuracoes/catalogo-canais-e-automacoes.md#notificações-da-equipe-notifications)) |
| `include_on_call` | boolean | N | false | |
| `enabled` | boolean | N | true | |

Constraints: `UNIQUE (tenant_id, event)`.

## `kpi_alert_rules`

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
| `recipient_roles` | text[] | N | `'{}'` | Mesmas três colunas de destinatário de `notification_rules` |
| `recipient_user_ids` | uuid[] | N | `'{}'` | Mesma regra de `notification_rules.recipient_user_ids` |
| `include_on_call` | boolean | N | false | |
| `enabled` | boolean | N | true | |
| `last_evaluated_at`, `last_fired_at` | timestamptz | S | | |

## `config_drafts`, `config_releases`, `config_deployments`, `config_deployment_log`

Colunas, regras e ciclo de vida em [Configurações, armazenamento](../configuracoes/classes-de-dado-e-armazenamento.md#armazenamento). Resumo do que é de schema:

| Tabela | PK | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|
| `config_drafts` | `tenant_id` | `document jsonb`, `section_versions jsonb`, `base_release_id` → `config_releases` | Conteúdo da clínica, sem PII (lint) | TRANSACIONAL |
| `config_releases` | `(tenant_id, id)` | `UNIQUE (tenant_id, number)`; trigger rejeita `UPDATE` de `document`; `CHECK (status IN ('candidate','approved','rejected'))`; `CHECK (octet_length(document::text) <= 524288)`; `parent_release_id` → `config_releases`; `eval_run_id` → `eval_runs` | Idem | TRANSACIONAL. Nunca expurgado enquanto alguma decisão o referencia |
| `config_deployments` | `tenant_id` | `active_release_id`, `canary_release_id` → `config_releases`; `CHECK (canary_percent BETWEEN 0 AND 50)`; `version` | — | TRANSACIONAL |
| `config_deployment_log` | `(tenant_id, id)` | Append-only; `CHECK (action IN ('publish','rollback','canary_start','canary_promote','canary_abort'))`; índice `(tenant_id, created_at)` | — | LEGAL |

## `kill_switches`

Kill switch e pausas, de efeito imediato (SYS-CFG-05, [Agent runtime](../agent-runtime.md#controles-de-ativação)). Uma linha por ativação.

Módulo `policy` · Dados — · Retenção LEGAL · `tenant_id` nulo só para escopo `global`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `tenant_id` | uuid | S | | Nulo em `global` |
| `scope` | text | N | | `global`, `tenant`, `channel_account`, `campaign` |
| `channel_account_id` | uuid | S | | → `channel_accounts` |
| `campaign_id` | uuid | S | | → `campaigns` |
| `target` | text | N | | `agent`, `automations`, `all_outbound`, `marketing`, `voice` e `calls` (proposta, ADR 0026, ADR 0027) |
| `reason` | text | N | | |
| `activated_by_type` | text | N | | [`actor_type`](estados-e-enums.md#atores): `staff`, `platform_user`, `system` |
| `activated_by_user_id` | uuid | S | | → `users` |
| `activated_at` | timestamptz | N | now() | |
| `cleared_at` | timestamptz | S | | |
| `cleared_by_user_id` | uuid | S | | → `users` |

PK `id` (não composta, por causa do escopo global). Constraints: `CHECK ((scope = 'global') = (tenant_id IS NULL))`; escopo `channel_account` exige `channel_account_id`, `campaign` exige `campaign_id`. Índice `(tenant_id, target) WHERE cleared_at IS NULL`. RLS: lê `tenant_id = app.tenant_id OR tenant_id IS NULL`; escreve global só por função `platform_*`.

A pausa de automações é `target = 'automations'` com escopo `tenant`.

## `test_allowlist_entries`

Identidades que passam pelo agente quando o kill switch `target = agent` está ligado no escopo `tenant` ou `channel_account` do tenant (piloto). Sem coluna de estado: a lista vale enquanto tiver pelo menos uma entrada sem `removed_at`. O `global` sempre vence; `all_outbound`, `automations` e `ai_mode = paused` não são afetados ([Controles de ativação](../agent-runtime.md#controles-de-ativação); decidido em 25/11/2026).

Módulo `policy` · Dados PII (por referência) · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_identity_id` | uuid | N | | → `contact_channel_identities` |
| `reason` | text | N | | |
| `added_by_user_id` | uuid | N | | → `users` |
| `removed_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, contact_identity_id) WHERE removed_at IS NULL`.

## `feature_flags` (global) e `feature_flag_targets`

Rollout de código ([Configurações](../configuracoes/entitlements-e-feature-flags.md#feature-flags)). Módulo `core` · Dados — · Retenção TRANSACIONAL.

| Tabela | Colunas | Constraints |
|---|---|---|
| `feature_flags` | `key text` PK, `description`, `owner`, `default_value boolean`, `remove_by date NOT NULL` | `CHECK (key ~ '^[a-z_]+\.[a-z_]+$')` |
| `feature_flag_targets` | `flag_key` → `feature_flags`, `tenant_id` → `tenants`, `value boolean`, `set_by_user_id`, `created_at` | PK `(flag_key, tenant_id)` |

## `voice_clones`

Clone da voz de alguém da equipe, criado no provider de voz (proposta, [ADR 0026](../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), ACE-28, PROJ-5). É registro: o release aponta para ele em `agent.voice.voice_ref = clone:<id>`. Vozes prontas não têm linha: ficam no `platform_bundle`.

Módulo `clinic_config` · Dados BIOMETRIA (`provider_voice_ref` identifica o modelo da voz) e PII · Retenção TRANSACIONAL (a linha). O modelo no provider é apagado na revogação, na desativação do locutor ou no fim do contrato ([retenção BIOMETRIA](../dados-e-tenancy.md#retenção), JUR-26, decidido em 11/11/2026).

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `speaker_user_id` | uuid | N | | → `users`. Dono da voz; só ele cria e consente |
| `label` | text | N | | Nome exibido na tela Voz do agente |
| `provider` | text | N | | `elevenlabs` |
| `provider_voice_ref` | text | S | | ID da voz no provider. Nulo até `ready`; mantido depois de `deleted` como evidência |
| `status` | text | N | `'processing'` | [`voice_clone_status`](estados-e-enums.md#registro-e-conexões) |
| `failure_code` | text | S | | `requires_verification`, `provider_rejected`, `sample_quality` |
| `ready_at`, `revoked_at`, `deleted_at` | timestamptz | S | | |
| `provider_delete_evidence` | jsonb | S | | Resposta do provider ao apagar a voz |

Constraints: `UNIQUE (tenant_id, speaker_user_id) WHERE status IN ('processing', 'needs_verification', 'ready')` (um clone ativo por pessoa); `CHECK (status <> 'ready' OR provider_voice_ref IS NOT NULL)`. O teto por clínica (`limit.voice_clones`) é checado no backend. O consentimento fica em [`voice_clone_consents`](privacidade.md#voice_clone_consents), do módulo `policy`.
