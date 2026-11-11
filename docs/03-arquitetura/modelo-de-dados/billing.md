# Billing

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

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
| `plan_entitlements` (global) | Direito por plano (chaves em [Configurações](../configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)) | `plan_id` → `plans`; `key`; `value jsonb`; `version int` | PK `(plan_id, key)`; escrita só por `platform_*` | — | TRANSACIONAL |
| `entitlement_overrides` | Exceção comercial ou cortesia por tenant | `key`; `value jsonb`; `reason`; `granted_by_user_id`; `expires_at` | Append-only; índice `(tenant_id, key, created_at DESC)`; vale o mais recente não expirado | — | LEGAL |
| `billing_customers` | Cliente do tenant no provider (Asaas, [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md)), reaproveitado entre assinaturas | `provider_customer_id text` | PK `tenant_id`; `UNIQUE (provider_customer_id)`. Lido por `resolve_billing_customer` | — | LEGAL (fiscal) |
| `subscriptions` | Assinatura do tenant | `plan_id` → `plans`; `billing_mode` (`asaas`, `courtesy`, `manual_invoice`); `status` ([`subscription_status`](estados-e-enums.md#identity-billing-e-plataforma)); `provider_subscription_id`; `current_period_start`, `current_period_end`; `cancel_at`; `courtesy_reason`; `promotion_code`; `version` | `UNIQUE (tenant_id) WHERE status IN ('incomplete','active','past_due')`; `UNIQUE (provider_subscription_id)`; histórico de assinaturas do mesmo cliente fica em linhas separadas; `CHECK ((billing_mode = 'courtesy') = (courtesy_reason IS NOT NULL))` | — | LEGAL (fiscal) |
| `payments` | Cobrança da assinatura reportada pelo Asaas, para a operação (F-OPS-05) | `subscription_id` → `subscriptions`; `provider_payment_id`; `amount_minor`, `currency`; `status` (`succeeded`, `failed`, `refunded`); `occurred_at` | `UNIQUE (provider_payment_id)` | — | LEGAL (fiscal) |
| `usage_records` | Medição de consumo (F-COB-04, NFR-12) | `meter` (`conversations`, `business_initiated_messages`, `llm_cost_micros`, `tts_characters`, `call_seconds`, `voice_cost_micros` (proposta, ADR 0026)); `quantity bigint`; `unit`; `period_start date`; `source_event_id`; `occurred_at` | `UNIQUE (tenant_id, meter, source_event_id)` (reentrega não cobra duas vezes); índice `(tenant_id, meter, period_start)` | — | LEGAL (fiscal) |
| `referral_codes` | Código de indicação do tenant (F-COB-06) | `code text`; `status` (`active`, `disabled`) | PK `tenant_id`; `UNIQUE (code)` | — | TRANSACIONAL |
| `tenant_referrals` | Indicação de um tenant por outro | `tenant_id` = quem indicou; `referred_tenant_id` → `tenants`; `code`; `status` (`pending`, `qualified`, `rewarded`, `void`); `reward_minor`, `currency`; `qualified_at`, `rewarded_at` | `UNIQUE (referred_tenant_id)`. O indicado não lê a linha (RLS do indicador) | — | TRANSACIONAL |

## Pagamento do paciente (P1, proposta)

Decidido no [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md) (DEC-45, DEC-47, 10/11/2026; o provider é decisão "a princípio", VER-56 e JUR-23 podem reabrir). Módulo `payments` (proposto no ADR). Colunas, estados e a reserva que espera pagamento fecham no desenho do EP-56 (VAL-42); classe de dado e retenção em JUR-23.

| Tabela | Propósito | Colunas principais | Constraints e índices |
|---|---|---|---|
| `payment_accounts` | Subconta Asaas da clínica | `provider_account_id`; `status` (`pending`, `active`, `rejected`, `disabled`); `credential_ref`; `webhook_token_hash` (hash do token do webhook da subconta; proposta, VER-56) | PK `tenant_id`; `UNIQUE (provider_account_id)`. Lida por `resolve_payment_account`, que devolve `tenant_id` e `webhook_token_hash` |
| `patient_charges` | Cobrança enviada ao paciente | `contact_id`; `appointment_id` (nulo se avulsa); `service_id`; `kind` (`deposit`, `charge`); `amount_minor`, `currency`; `status` (`pending`, `paid`, `expired`, `refunded`, `cancelled`); `provider_charge_id`; `payment_url`; `expires_at`; `paid_at`; `confirmation_source` (`provider`, `manual`), `confirmed_by_user_id` (pagamento fora do link, F-FIN-07); `invoice_status` (`none`, `pending`, `issued`, `failed`, `cancelled`), `provider_invoice_id` (F-FIN-08) | `UNIQUE (provider_charge_id)`; uma cobrança `pending` de sinal por agendamento. Sem CPF nem dado de cartão |

Cortesia é `subscriptions.billing_mode = 'courtesy'`, fora das métricas de receita (F-OPS-01).
