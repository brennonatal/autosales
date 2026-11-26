# Privacidade

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  contacts ||--o{ consent_records : "eventos"
  contacts ||--o{ contact_consents : "estado atual"
  contacts ||--o{ data_subject_requests : "pedidos"
  tenants ||--o{ retention_runs : "expurgos"
```

## `consent_records`

Evento de consentimento, base legal ou opt-out (PRD 5.2). Append-only.

Módulo `policy` · Dados PII (por referência) · Retenção LEGAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `purpose` | text | N | | `service`, `relationship`, `marketing` |
| `action` | text | N | | `grant`, `revoke` |
| `basis` | text | S | | [`legal_basis`](estados-e-enums.md#privacidade). Exigido em `grant` |
| `channel` | text | S | | `whatsapp`, `email`, `in_person`, `phone` |
| `source` | text | N | | `contact_message`, `opt_out_keyword`, `staff`, `outbound_start` |
| `evidence_message_id` | uuid | S | | → `messages` |
| `recorded_by_type` | text | N | | [`actor_type`](estados-e-enums.md#atores): `contact`, `staff`, `agent`, `system` |
| `recorded_by_user_id` | uuid | S | | → `users` |
| `config_release_id` | uuid | S | | → `config_releases`. Release vigente na gravação (policy version do NFR-07; [`policy_version` em cada decisão](../configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão); decidido em 25/11/2026). Nulo só antes do primeiro release publicado do tenant |
| `occurred_at` | timestamptz | N | | |

Índice `(tenant_id, contact_id, purpose, occurred_at DESC)`.

## `contact_consents`

Estado atual por contato e finalidade, gravado na mesma transação de `consent_records`. É o que a elegibilidade de envio lê (F-PRV-01).

PK `(tenant_id, contact_id, purpose)`. Colunas: `status` (`granted`, `revoked`), `basis`, `last_record_id` → `consent_records`, `updated_at`. Módulo `policy` · Dados PII · Retenção LEGAL.

Opt-out ("pare") revoga as três finalidades para envio automático. O contato que escreve de novo continua sendo atendido (resposta a inbound é finalidade `service` iniciada por ele); automações seguem bloqueadas até novo `grant`.

## `procedure_consents`

Termo de consentimento do procedimento enviado para assinatura (F-PRV-07, [ADR 0023](../../adr/0023-autentique-para-termo-de-consentimento.md), DEC-51). Proposta: colunas de retenção fecham com JUR-22.

Colunas: `id`; `appointment_id` → `appointments`; `contact_id` → `contacts`, na FK composta `(tenant_id, appointment_id, contact_id)`; `service_id` → `services`; `release_id` (release de onde veio o texto); `term_key`; `term_sha256` (hash do texto enviado); `provider` (`autentique`); `provider_document_id`; `status` (`pending`, `sent`, `signed`, `refused`, `cancelled`, `failed`); `sent_at`, `signed_at`; `signed_object_path` (PDF assinado no GCS); `created_at`, `updated_at`. `UNIQUE (tenant_id, appointment_id, term_key)` (idempotência do envio); `UNIQUE (provider, provider_document_id)`. Módulo `policy` · Dados SAÚDE · Retenção a definir (JUR-22).

`signed` só é gravado pelo `worker` depois de reconsultar o documento no provider. Remarcação mantém a linha; cancelamento do agendamento leva `pending`/`sent` a `cancelled` e cancela o documento.

## `voice_clone_consents`

Evento de consentimento do locutor para o clone da própria voz (proposta, [ADR 0026](../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), PROJ-5). Append-only. `consent_records` não serve: exige `contact_id`.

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

## `data_subject_requests`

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

## `retention_runs`

Execução do expurgo por classe de dado (F-PRV-06). Em modo `report_only` até os prazos do [ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md) serem fixados.

Módulo `policy` · Dados — · Retenção LEGAL · Append-only

Colunas: `data_class` (classe de retenção), `mode` (`report_only`, `purge`), `cutoff timestamptz`, `rows_affected bigint`, `objects_affected bigint`, `started_at`, `finished_at`, `error_code`.
