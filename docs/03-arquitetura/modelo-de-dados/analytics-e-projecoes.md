# Analytics e projeções

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  contacts ||--o{ attribution_touches : "origem"
  conversations ||--o{ attribution_touches : "observada em"
  tenants ||--o{ projection_checkpoints : "frescor"
  tenants ||--o{ appointment_funnel_daily : "projeção"
  tenants ||--o{ channel_metrics_daily : "projeção"
```

## `attribution_touches`

Origem observada do lead (SYS-MKT-03). Gravada uma vez por observação; nada é inferido. Sem observação não há linha: `opportunities.origin_touch_id` fica nulo e é lido como `unknown` (decidido em 25/11/2026). Substitui `lead_sources` do PRD 5.2, que vira o enum `source`.

Módulo `analytics` · Dados PII (`click_id`) · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `conversation_id` | uuid | S | | → `conversations`, na FK composta `(tenant_id, conversation_id, contact_id)`: a conversa é do mesmo contato |
| `source` | text | N | | [`touch_source`](estados-e-enums.md#analytics) |
| `capture_method` | text | N | | [`capture_method`](estados-e-enums.md#analytics): `ctwa_referral`, `utm`, `message_text`, `staff_action` |
| `confidence` | text | N | | `high`, `medium`, `low` |
| `is_first_touch` | boolean | N | false | |
| `external_campaign_id`, `external_ad_id` | text | S | | Do referral |
| `click_id` | text | S | | `ctwa_clid` |
| `referral_headline` | text | S | | Texto do anúncio, não do paciente |
| `occurred_at` | timestamptz | N | | |

Constraints: `UNIQUE (tenant_id, contact_id) WHERE is_first_touch`. Índice `(tenant_id, source, occurred_at)`.

## Projeções

Idempotentes e reconstruíveis por janela ([Dados e tenancy, projeções](../dados-e-tenancy.md#projeções-prd-54)). Sem dado pessoal. Retenção PROJEÇÃO. Módulo `analytics`. Escritas só pelo `analytics` (upsert pelo grão: `ON CONFLICT` na unique do grão).

| Tabela | Grão (único) | Medidas | Fonte | Features |
|---|---|---|---|---|
| `appointment_funnel_daily` | `(tenant_id, day, source, service_id, location_id)` | `leads`, `engaged`, `qualified`, `booked`, `attendance_confirmed`, `attended`, `no_show`, `lost`, `non_patients`. `qualified` conta pelo dia de `opportunities.qualified_at`. A oportunidade fechada com `lost_reason = not_a_patient` não conta em `leads` nem em `lost`; conta em `non_patients` (decidido em 25/11/2026) | `opportunity_state_history`, `opportunities`, `appointments`, `attribution_touches` | F-ANL-02, F-ANL-05 |
| `appointment_volume_daily` | `(tenant_id, day, professional_id, service_id, location_id)` | `created`, `cancelled`, `attended`, `no_show`, `by_agent`, `by_staff` | `appointments` | F-ANL-03 |
| `staff_performance_daily` | `(tenant_id, day, user_id)` | `handoffs_assigned`, `booked_after_handoff`, `attended_after_handoff`, `first_reply_count`, `first_reply_sum_s`, `first_reply_le_5m`, `first_reply_le_30m`. Medidas somáveis: o período sai das linhas diárias (média e faixas, sem mediana) | `handoffs`, `messages`, `appointments` | F-ANL-04 |
| `channel_metrics_daily` | `(tenant_id, day, channel_account_id, message_template_id)` | `inbound`, `outbound`, `delivered`, `read`, `failed`, `billable`, `cost_micros`, `currency` | `messages`, `whatsapp_rate_cards` | F-ANL-06 |
| `campaign_attribution_daily` (P1) | `(tenant_id, day, campaign_id)` | `spend_minor`, `provider_conversations`, `internal_leads`, `internal_booked`, `internal_attended`, `unknown_share` | `campaign_metric_snapshots`, `attribution_touches` | F-MKT-09 |

`day` é data local no fuso do tenant. Como dimensões podem ser nulas (ex.: agendamento sem unidade), o grão é `UNIQUE NULLS NOT DISTINCT` e a PK é a padrão `(tenant_id, id)`.

A DRE gerencial (F-FIN-10, P1, proposta, [ADR 0031](../../adr/0031-dre-gerencial.md)) lê por `analytics.public` os `attended` de `appointment_volume_daily` por serviço e mês, se há presença registrada no mês e o frescor da projeção. Mês sem presença registrada volta como indisponível, não como zero.

## `projection_checkpoints`

Frescor de cada projeção por tenant. O dashboard mostra o atraso a partir daqui.

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `projection` | text | N | | Nome da tabela |
| `data_freshness_at` | timestamptz | N | | Até onde os dados refletem a fonte |
| `last_rebuilt_at` | timestamptz | S | | |
| `status` | text | N | `'ok'` | `ok`, `rebuilding`, `stale` |

PK `(tenant_id, projection)`. Módulo `analytics` · Dados — · Retenção PROJEÇÃO.
