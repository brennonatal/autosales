# Billing

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  plans ||--o{ plan_entitlements : "libera"
  plans ||--o{ subscriptions : "assinado"
  tenants ||--o{ subscriptions : "assina"
  tenants ||--o| billing_customers : "cliente Asaas"
  tenants ||--o{ entitlement_overrides : "exceção"
  tenants ||--o{ subscription_payments : "paga"
  tenants ||--o{ usage_records : "consome"
  tenants ||--o| referral_codes : "código"
  tenants ||--o{ tenant_referrals : "indica"
```

| Tabela | Propósito | Colunas principais | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|---|
| `plans` (global) | Plano comercial | `id`; `code text`; `name`; `status` (`active`, `retired`); `price_minor`, `currency`; `interval` (`month`, `year`); `is_internal bool NOT NULL DEFAULT false` (plano interno, fora da tabela comercial e do checkout; [plano interno](../configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19)) | `UNIQUE (code)` | — | TRANSACIONAL |
| `plan_entitlements` (global) | Direito por plano (chaves em [Configurações](../configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)) | `plan_id` → `plans`; `key`; `value jsonb`; `version int` | PK `(plan_id, key)`; escrita só por `platform_*` | — | TRANSACIONAL |
| `entitlement_overrides` | Exceção comercial ou cortesia por tenant | `key`; `value jsonb`; `reason`; `granted_by_user_id`; `expires_at` | Append-only; índice `(tenant_id, key, created_at DESC)`; vale o mais recente não expirado | — | LEGAL |
| `billing_customers` | Cliente do tenant no provider (Asaas, [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md)), reaproveitado entre assinaturas | `provider_customer_id text` | PK `tenant_id`; `UNIQUE (provider_customer_id)`. Lido por `resolve_billing_customer` | — | LEGAL (fiscal) |
| `subscriptions` | Assinatura do tenant | `plan_id` → `plans`; `billing_mode` (`asaas`, `courtesy`, `manual_invoice`); `status` ([`subscription_status`](estados-e-enums.md#identity-billing-e-plataforma)); `provider_subscription_id`; `current_period_start`, `current_period_end`; `cancel_at`; `courtesy_reason`; `promotion_code`; `version` | `UNIQUE (tenant_id) WHERE status IN ('incomplete','active','past_due')`; `UNIQUE (provider_subscription_id)`; histórico de assinaturas do mesmo cliente fica em linhas separadas; `CHECK ((billing_mode = 'courtesy') = (courtesy_reason IS NOT NULL))` | — | LEGAL (fiscal) |
| `subscription_payments` | Cobrança da assinatura reportada pelo Asaas, para a operação (F-OPS-05) | `subscription_id` → `subscriptions`; `provider_payment_id`; `amount_minor`, `currency`; `status` (`succeeded`, `failed`, `refunded`); `occurred_at` | `UNIQUE (provider_payment_id)` | — | LEGAL (fiscal) |
| `usage_records` | Medição de consumo (F-COB-04, NFR-12) | `meter` (`conversations`, `business_initiated_messages`, `llm_cost_micros`, `tts_characters`, `call_seconds`, `voice_cost_micros` (proposta, ADR 0026), `generated_images`, `generated_video_seconds`, `content_cost_micros`, `transcribed_seconds`, `rendered_video_seconds` (P3, proposta, ADR 0028, ADR 0029, ADR 0032); valores em [`usage_meter`](estados-e-enums.md#identity-billing-e-plataforma)); `quantity bigint` (a unidade é fixa por `meter`); `period_start date`; `source_event_id`; `occurred_at` | `UNIQUE (tenant_id, meter, source_event_id)` (reentrega não cobra duas vezes); índice `(tenant_id, meter, period_start)` | — | LEGAL (fiscal) |
| `referral_codes` | Código de indicação do tenant (F-COB-06) | `code text`; `status` (`active`, `disabled`) | PK `tenant_id`; `UNIQUE (code)` | — | TRANSACIONAL |
| `tenant_referrals` | Indicação de um tenant por outro | `tenant_id` = quem indicou; `referred_tenant_id` → `tenants`; `code`; `status` (`pending`, `qualified`, `rewarded`, `void`); `reward_minor`, `currency`; `qualified_at`, `rewarded_at` | `UNIQUE (referred_tenant_id)`. O indicado não lê a linha (RLS do indicador) | — | TRANSACIONAL |

## Pagamento do paciente (P1, proposta)

Decidido no [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md) (DEC-45, DEC-47, 10/11/2026; o provider é decisão "a princípio", VER-56 e JUR-23 podem reabrir). Módulo `payments` (proposto no ADR). Colunas, estados e a reserva que espera pagamento fecham no desenho do MS-56 (VAL-42); classe de dado e retenção em JUR-23.

| Tabela | Propósito | Colunas principais | Constraints e índices |
|---|---|---|---|
| `payment_accounts` | Subconta Asaas da clínica | `provider_account_id`; `status` (`pending`, `active`, `rejected`, `disabled`); `credential_ref`; `webhook_token_hash` (hash do token do webhook da subconta; proposta, VER-56) | PK `tenant_id`; `UNIQUE (provider_account_id)`. Lida por `resolve_payment_account`, que devolve `tenant_id` e `webhook_token_hash` |
| `patient_charges` | Cobrança enviada ao paciente | `contact_id`; `appointment_id` (nulo se avulsa); `service_id`; `kind` (`deposit`, `charge`); `amount_minor`, `currency`; `status` (`pending`, `paid`, `expired`, `refunded`, `cancelled`); `provider_charge_id`; `payment_url`; `expires_at`; `paid_at`; `refunded_at` (proposta, [ADR 0031](../../adr/0031-dre-gerencial.md); ver [DRE gerencial](#dre-gerencial-p1-proposta)); `confirmation_source` (`provider`, `manual`), `confirmed_by_user_id` (pagamento fora do link, F-FIN-07); `invoice_status` (`none`, `pending`, `issued`, `failed`, `cancelled`), `provider_invoice_id` (F-FIN-08) | `UNIQUE (provider_charge_id)`; uma cobrança `pending` de sinal por agendamento. Sem CPF nem dado de cartão |

Cortesia é `subscriptions.billing_mode = 'courtesy'`, fora das métricas de receita (F-OPS-01). No plano, `plans`, `plan_entitlements`, `entitlement_overrides` e o vínculo do tenant ao plano em `subscriptions` são criados no [MS-10](../../05-planejamento/iniciativas/2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md), com a leitura de entitlements; o modo cortesia é entregue no [MS-33](../../05-planejamento/iniciativas/2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md); as demais tabelas e os outros modos, no [MS-42](../../05-planejamento/iniciativas/4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md) (atribuído na revisão de 24/11/2026). Antes dos planos da DEC-19, a assinatura cortesia e o tenant demo apontam para o plano interno (`code = 'internal'`, `is_internal = true`), criado por migração no MS-10, com os valores de [plano interno](../configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19) (VAL-65 e DEC-75, decididas em 25/11/2026). Levar a clínica piloto a um plano comercial depois da DEC-19 é troca de plano, no MS-42.

## Precificação (P1, proposta)

Proposta no [ADR 0030](../../adr/0030-precificacao-por-procedimento.md) (desenho em ACE-30; fase e plano em DEC-67). Módulo `payments`. São parâmetros de custo digitados pela clínica para a calculadora de F-FIN-09: não são lançamentos, não entram nos números de F-FIN-06 e ficam fora do release de configuração. Preço e duração do serviço vêm do release publicado; margem e preço sugerido são calculados na leitura e não são gravados. Fórmula e regras no ADR.

| Tabela | Propósito | Colunas principais | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|---|
| `service_costs` | Parâmetros de custo de um serviço | `service_id` → `services`; `supplies_cost_minor bigint NOT NULL DEFAULT 0` (insumos por atendimento); `professional_hourly_cost_minor bigint NOT NULL DEFAULT 0` (custo por hora; o tempo vem de `services[].duration_min`); `commission_kind` ([`commission_kind`](estados-e-enums.md#identity-billing-e-plataforma)) `NOT NULL DEFAULT 'percent'`; `commission_bps int` (só com `percent`); `commission_minor bigint` (só com `fixed`); `card_fee_bps int`, `tax_bps int`, `target_margin_bps int` (nulo herda de `pricing_defaults`); `currency` | `UNIQUE (tenant_id, service_id)`; `CHECK` de `*_bps` entre 0 e 10000, e `target_margin_bps < 10000`; `CHECK` de `*_minor >= 0`; `CHECK` de que a coluna de comissão do outro `commission_kind` está nula; a do tipo escolhido pode ficar nula ou em 0, e as duas contam como sem comissão. Serviço sem linha, ou com custo direto igual a 0, aparece como "sem custo informado" | — | TRANSACIONAL |
| `pricing_defaults` | Padrões da clínica herdados por `service_costs` | `card_fee_bps int NOT NULL DEFAULT 0`; `tax_bps int NOT NULL DEFAULT 0`; `target_margin_bps int` (nulo = sem margem alvo padrão) | PK `tenant_id`; os mesmos `CHECK` de `*_bps` | — | TRANSACIONAL |

Gravação vale na hora e vai para `audit_logs`. O custo por hora é do serviço, não de uma pessoa, por isso não há dado pessoal.

## DRE gerencial (P1, proposta)

Proposta no [ADR 0031](../../adr/0031-dre-gerencial.md) (desenho em ACE-31; fase e plano em DEC-68). Módulo `payments`. A DRE (F-FIN-10) é calculada na leitura e não é gravada: só os lançamentos manuais têm tabela. Eles aparecem só na DRE, não entram nos números de F-FIN-06 e ficam fora do release de configuração. As demais linhas vêm de `patient_charges`, de `service_costs` com `appointment_volume_daily` (`analytics`) e de `campaign_metric_snapshots` (`marketing`). Regras de cada linha no ADR.

| Tabela | Propósito | Colunas principais | Constraints e índices | Dados | Retenção |
|---|---|---|---|---|---|
| `income_statement_entries` | Lançamento manual da DRE: receita recebida fora da plataforma ou despesa fixa | `entry_type` ([`income_statement_entry_type`](estados-e-enums.md#identity-billing-e-plataforma)) `NOT NULL`; `category` ([`fixed_expense_category`](estados-e-enums.md#identity-billing-e-plataforma); só em `fixed_expense`); `description text` (opcional, texto livre); `start_month date NOT NULL`, `end_month date` (primeiro dia do mês; `end_month` nulo = despesa fixa que repete sem data para acabar); `amount_minor bigint NOT NULL`, `currency` (= `clinic.currency` do release publicado, validada na gravação); `status` (`active`, `archived`) `NOT NULL DEFAULT 'active'`; `created_by_user_id` → `users` | `CHECK` de que `start_month` e `end_month` são dia 1; `CHECK (end_month >= start_month)`; `CHECK` de que `revenue` tem `end_month = start_month` e `category` nula; `CHECK` de que `fixed_expense` tem `category`; `CHECK (amount_minor > 0)`; índice `(tenant_id, start_month) WHERE status = 'active'`. Sem exclusão física: vai para `archived`. Sem vencimento, fornecedor nem estado de pago (não é contas a pagar) | PII (a descrição pode trazer nome de funcionário ou fornecedor) | TRANSACIONAL |

RLS por tenant, como as demais. Gravação vale na hora e vai para `audit_logs`, sem o texto da descrição. O valor de cada mês de uma despesa que repete é calculado na leitura, sem cron e sem cópia de linha.

Coluna nova em [`patient_charges`](#pagamento-do-paciente-p1-proposta): `refunded_at timestamptz` (nulo até o estorno), para a receita da plataforma descontar o estorno no mês em que ele aconteceu. `refunded_amount_minor` só entra se o desenho do MS-56 permitir estorno parcial. A mesma regra vale para F-FIN-06 e fecha no desenho do MS-56 e do MS-57.

A validar no desenho do MS-54, não decidido: se a linha de marketing cobrir a conta de anúncio inteira, o `marketing` ganha uma tabela de gasto por conta de anúncio e dia; nos dois casos `campaign_metric_snapshots` precisa ser diário ([Marketing](marketing.md)).
