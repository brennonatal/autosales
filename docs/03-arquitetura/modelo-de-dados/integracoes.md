# Integrações

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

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
| `integration_credentials` | Segredo cifrado por envelope ([ADR 0011](../../adr/0011-segredos-kms-e-secret-manager.md)) | `provider`; `kind` (`oauth_refresh_token`, `access_token`, `app_secret`, `api_token`); `ciphertext bytea`; `wrapped_dek bytea`; `kms_key_version text`; `rotated_at`; `revoked_at` | Nunca devolvida pela API. Só `integrations` lê | SEGREDO | CREDENCIAL (apagada após revogação + 30 dias) |
| `calendar_connections` | Conta Google conectada (registro) | `provider` (`google`); `external_account_id`; `account_email citext`; `credential_ref` → `integration_credentials`; `scopes text[]`; `status` (`connection_status`); `status_reason`; `last_success_at` | `UNIQUE (tenant_id, provider, external_account_id) WHERE status <> 'archived'` | PII (`account_email`), SEGREDO-REF | TRANSACIONAL |
| `ad_account_connections` | Conta de anúncios (P1) | `provider` (`meta_ads`, `google_ads`); `external_account_id`; `currency`; `credential_ref`; `permissions text[]`; `status`; `status_reason` | `UNIQUE (tenant_id, provider, external_account_id) WHERE status <> 'archived'` | SEGREDO-REF | TRANSACIONAL |
| `conversion_api_connections` | Pixel e token da CAPI (DEC-13) | `provider` (`meta`); `pixel_id`; `credential_ref`; `test_event_code`; `status` | `UNIQUE (tenant_id, provider, pixel_id) WHERE status <> 'archived'` | SEGREDO-REF | TRANSACIONAL |
| `oauth_states` | Estado anti-CSRF do fluxo OAuth | `state_hash bytea`; `user_id` → `users`; `provider`; `purpose`; `expires_at` | PK `(tenant_id, id)`; `UNIQUE (state_hash)` | — | HORAS |

`credential_ref` aponta para `integration_credentials(tenant_id, id)` por FK composta com `ON DELETE SET NULL (credential_ref)`: a credencial é apagada 30 dias após a revogação e a conexão fica sem referência (status `disconnected` ou `archived`).
