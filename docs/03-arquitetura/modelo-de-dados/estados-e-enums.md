# Estados e enums

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

Valores de `CHECK`. Onde o PRD 4 define a state machine, os nomes são os dele; desvios marcados.

## Atores

`actor_type`: quem fez a ação. Vale para as colunas de autoria (`actor_type`, `sender_type`, `requested_by_type`, `created_by_type`, `cancelled_by_type`, `recorded_by_type`, `activated_by_type`, além de `appointment_intents.source` e `appointments.created_via`). Cada coluna aceita um subconjunto, listado na nota dela. A pessoa fica em `<prefixo>_user_id` → `users` quando o ator é `staff` ou `platform_user`; em `appointments`, fica no intent que fez a mudança (`appointment_intents.requested_by_user_id`).

| Valor | Quem | Ator do PRD 1.1 |
|---|---|---|
| `staff` | Membro da clínica agindo no console, com qualquer papel de `membership_role` (inclusive `owner`). O papel não fica no ator; é lido de `memberships` | `clinic_owner`, `clinic_staff` |
| `platform_user` | Usuário com papel de plataforma (`platform_roles`) | `platform_operator` |
| `contact` | Paciente ou contato externo | `patient_contact` |
| `agent` | Agente de IA, por tool autorizada pelo `PolicyDecisionService` | `sales_agent`; `marketing_agent` nas tabelas de marketing e conteúdo |
| `system` | Worker, webhook, sincronização, reconciliação, job | `system_worker` |

Valores de uma coluna só, que detalham `system`: `automation` em `messages.sender_type` (mensagem de automação da clínica) e `external_calendar` em `appointments.cancelled_by_type` (evento cancelado na agenda externa, visto pela sincronização).

`platform_user` só entra em coluna operacional onde o [RBAC](../seguranca-e-lgpd.md#rbac) dá escrita a papel de plataforma; o acesso por concessão fica em `audit_logs.support_grant_id`. `actor_id` de `domain_events` e `audit_logs` não tem FK: `users.id` em `staff` e `platform_user`, `contacts.id` em `contact`, nulo em `agent` e `system` (o turno vem por `correlation_id`).

## Conversa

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

`ai_mode` e `state` são independentes: `ai_mode` diz quem responde; `state` diz em que ponto está o atendimento. Handoff tem precedência sobre automação: com `ai_mode <> 'auto'`, jobs da conversa que enviam mensagem ficam suspensos até a devolução ao agente, sem cancelamento ([handoff](../agent-runtime.md#handoff)).

## Oportunidade

`opportunity_state` (PRD 4.2, com desvios aceitos em ACE-04).

```mermaid
stateDiagram-v2
  [*] --> new
  new --> engaged: houve troca
  new --> qualified: qualificado (agente ou equipe)
  new --> scheduling: pediu ou recebeu horários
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
  attended --> no_show: comparecimento corrigido (DEC-77)
  no_show --> attended: comparecimento corrigido (DEC-77)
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

- `booked` = reserva verificada (`appointments.status = confirmed`). `attendance_confirmed` = paciente confirmou presença (`attendance_confirmed_at`). Fecha esse ponto do ACE-04 sem estado duplicado. O nome `confirmed` existe só em `appointment_status`, para query, evento e log não confundirem os dois fatos.
- `qualified` novo: lead qualificado pela tool de funil do agente ou pela equipe. Grava `qualified_at` e o evento `opportunity.qualified`. Fonte do marco de F-ANL-05. Reserva direta pula o estado, mas grava `qualified_at`.
- `won` novo: venda do tratamento após a avaliação. Cobre o registro de venda que as clínicas fazem no funil da v0. Só a partir de `attended` (DEC-06).
- `needs_human` removido: handoff é da conversa (`ai_mode`, `handoffs`). Ter o mesmo fato na oportunidade criaria duas fontes.
- Terminais: `won`, `lost`. Contato que volta depois de terminal abre oportunidade nova, em `crm.public.upsert_contact()` na mensagem seguinte, salvo o `non_patient` ([funil de entrada](crm.md#funnels-e-funnel_stages); decidido em 25/11/2026).
- Estados de agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) e `current_appointment_id` são projeção eventual de `appointments` ([princípio 3](../modelo-de-dados.md#princípios)): só mudam pelo consumidor de `appointment.*`, idempotente, e o rebuild por janela reconcilia a partir de `appointments`. O quadro não aceita arraste para eles (F-CRM-04).
- A troca entre `attended` e `no_show` só acontece pelo evento `appointment.attendance_corrected` e só se a oportunidade ainda estiver num desses dois estados; em `won`, `lost` ou depois de nova tentativa, a correção não move a oportunidade (DEC-77, decidido em 25/11/2026).

Transições a partir de `new` (decidido em 25/11/2026): `new` → `qualified` e `new` → `scheduling` existem porque a tool `update_opportunity` pode qualificar ou pedir horários antes de o CRM automático registrar a troca (`new` → `engaged`, MS-22), como já vale para a reserva direta.

## Agenda

`appointment_status`: igual ao PRD 4.3, sem desvio. Diagrama no [PRD](../../02-requisitos/system-prd/04-estados-e-fluxos.md#43-agendamento).

| Enum | Valores |
|---|---|
| `appointment_status` | `requested`, `pending_provider`, `confirmed`, `reschedule_pending`, `cancel_pending`, `needs_reconciliation`, `failed`, `cancelled`, `attended`, `no_show` |
| `intent_status` | `pending`, `succeeded`, `failed`, `needs_reconciliation`, `expired` |
| `attendance_source` | `manual_verified`, `check_in`, `trusted_provider` |
| `attendance_confirmation_source` | `staff`, `contact_reply` |
| `appointment_mode` | `in_person`, `online` |

## Canais e mensagens

```mermaid
stateDiagram-v2
  [*] --> queued
  queued --> blocked: elegibilidade negada
  queued --> sending
  sending --> sent: wamid gravado
  sending --> failed: erro definitivo
  sending --> ambiguous: retry sem wamid, lease vencida
  ambiguous --> sent: wamid chega depois (proposta)
  ambiguous --> sending: reenvio manual
```

| Enum | Valores |
|---|---|
| `send_state` | `queued`, `sending`, `sent`, `ambiguous`, `failed`, `blocked` |
| `delivery_state` | `accepted`, `sent`, `delivered`, `read`, `failed`. Ordem `accepted` < `sent` < `delivered` < `read`; transição para trás é ignorada; `failed` aceito só a partir de `accepted` ou `sent` e terminal (ACE-04) |
| `message_content_type` | `text`, `image`, `audio`, `video`, `document`, `sticker`, `location`, `contacts`, `template`, `interactive`, `reaction`, `unsupported`, `call` (proposta, ADR 0027) |
| `template_status` | `draft`, `submitted`, `approved`, `rejected`, `paused`, `disabled` |
| `pricing_category` | `marketing`, `utility`, `authentication`, `service`, `referral_conversion` |
| `call_status` | `queued` (PROJ-6), `ringing` (PROJ-6), `in_progress`, `completed`, `missed` (PROJ-6), `rejected`, `failed` (proposta, ADR 0027) |
| `call_direction` | `inbound`, `outbound` (PROJ-6) |
| `calling_status` | `disabled`, `enabling`, `enabled`, `restricted` (restrição da Meta), `disabling` |
| `call_permission_status` | `granted`, `expired`, `revoked` (PROJ-6) |

## Agente

| Enum | Valores |
|---|---|
| `turn_phase` | `planning`, `effects_committed`, `composed`, `done`, `failed` |
| `turn_outcome` | `replied`, `handed_off`, `safe_failure`, `skipped`, `blocked` |
| `tool_call_status` | `requested`, `denied`, `succeeded`, `failed`, `needs_reconciliation` |

## CRM

| Enum | Valores |
|---|---|
| `contact_type` | `prospect`, `non_patient`, `test` |
| `work_item_kind` | `handoff_open`, `appointment_reconciliation`, `attendance_confirmation`, `unanswered_conversation`, `connection_broken`, `send_ambiguous`, `data_subject_request`, `patient_document` (envio bloqueado no PROJ-4; rascunho aguardando aprovação no P1), `consent_term_pending` (termo não assinado na véspera; PROJ-4, proposta, ACE-26), `payment_verification` (paciente diz que pagou fora do link e a equipe confere e registra a confirmação manual, F-FIN-07; P1, proposta, [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md), fecha no MS-56), `avatar_content_review` (conteúdo com avatar revogado a revisar; P3, proposta, [ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), ACE-29) |
| `work_item_status` | `open`, `done`, `dismissed`, `expired` |

## Documentos e prontuário

| Enum | Valores |
|---|---|
| `patient_document_status` | `draft` (P1), `scheduled`, `sent`, `blocked`, `cancelled` |

## Automação e entrega

| Enum | Valores |
|---|---|
| `job_kind` | `reengagement_in_window`, `reengagement_after_window`, `appointment_reminder`, `attendance_confirmation_due`, `inactivity_close`, `birthday`, `satisfaction_survey`, `reactivation`, `handoff_auto_return`, `kpi_alert_evaluation`, `post_care_document` (PROJ-4), `consent_term_check` (PROJ-4, proposta, ACE-26), `call_session_timeout` (PROJ-5), `outbound_call` (PROJ-6) (proposta); no P3 (proposta, [ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) e [ADR 0029](../../adr/0029-geracao-de-midia-por-api-de-fornecedor.md), ACE-29): `strategy_run`, `content_publish`, `generation_poll` |
| `job_status` | `pending`, `enqueued`, `done`, `skipped` (condição mudou), `cancelled`, `failed` |
| `outbox_status` | `pending`, `enqueued`, `done`, `dead` |

## Marketing

| Enum | Valores |
|---|---|
| `brief_status` | `draft`, `pending_approval`, `approved`, `approval_invalidated`, `archived` |
| `campaign_status` | `publishing`, `active`, `paused`, `provider_rejected`, `ended`, `failed` |
| `autonomy_level` | `L0`, `L1`, `L2`, `L3` (L4 não existe) |
| `content_item_status` (P3, proposta) | `draft`, `pending_approval`, `approved`, `approval_invalidated`, `archived` |
| `publication_status` (P3, proposta) | `scheduled`, `publishing`, `published`, `provider_rejected`, `failed`, `deleted` |
| `generation_status` (P3, proposta) | `queued`, `running`, `needs_review`, `succeeded`, `failed`, `cancelled` |
| `avatar_status` (P3, proposta) | `processing`, `needs_verification`, `ready`, `failed`, `revoked`, `deleted` |

## Analytics

| Enum | Valores |
|---|---|
| `touch_source` | `meta_ads`, `google_ads`, `website`, `organic`, `outbound`, `referral`, `unknown` |
| `capture_method` | `ctwa_referral`, `utm` (P2, widget de chat web), `message_text`, `staff_action`. Sem observação não há linha: `origin_touch_id` nulo é lido como `unknown` (`default` saiu do enum; decidido em 25/11/2026) |
| `confidence` | `high`, `medium`, `low` |

## Privacidade

| Enum | Valores |
|---|---|
| `consent_purpose` | `service`, `relationship`, `marketing` |
| `legal_basis` | `consent`, `contract`, `legitimate_interest`, `health_protection`, `legal_obligation`. Lista final depende de revisão jurídica (ADR-009 do PRD, JUR-10) |

## Registro e conexões

| Enum | Valores |
|---|---|
| `registry_status` | `active`, `archived` |
| `connection_status` | `pending`, `connected`, `needs_attention`, `broken`, `disconnected`, `archived` |
| `voice_clone_status` | `processing`, `needs_verification`, `ready`, `failed`, `revoked`, `deleted` (proposta, ADR 0026) |

## Identity, billing e plataforma

```mermaid
stateDiagram-v2
  [*] --> onboarding
  onboarding --> active: WhatsApp conectado + pagamento (DEC-07)
  active --> restricted: assinatura past_due
  restricted --> active: pagamento regularizado
  active --> suspended: operação
  restricted --> suspended: operação
  suspended --> active: operação
  suspended --> restricted: operação, com assinatura past_due
  onboarding --> closed: encerramento pela operação
  active --> closed: assinatura cancelled ou encerramento pela operação
  restricted --> closed: assinatura cancelled ou encerramento pela operação
  suspended --> closed: assinatura cancelled ou encerramento pela operação
  closed --> erased: prazo contratual
```

| Enum | Valores |
|---|---|
| `tenant_status` | `onboarding`, `active`, `restricted`, `suspended`, `closed`, `erased`. Estado de acesso, decidido por `identity` a partir dos eventos `subscription.status_changed` (`billing`) e `channel_account.connected` (`channels`), num handler do `worker` composto no entrypoint que lê o estado atual dos dois ([composições](../backend-e-modulos.md#regras-de-dependência); decidido em 25/11/2026). O checklist de ativação é gate do go-live do agente, não do estado. A API aplica o bloqueio (F-COB-01): responde `PLAN_INACTIVE` (tela Conta inativa) com o tenant em `restricted`, `suspended` ou `closed`, e em `onboarding` valem as rotas da conta em ativação (DEC-80, decidido em 25/11/2026; MS-33). O "pagamento" da transição `onboarding` → `active` (DEC-07) é ter assinatura em `active`, que inclui cortesia e fatura manual (ver `subscription_status`); antes do checkout do PROJ-4, a única forma é a cortesia marcada pela operação, entregue no MS-33 (atribuído na revisão de 24/11/2026). Suspender e reativar é ação do `platform_admin` na tela Clínica (MS-33, DEC-80); a reativação volta ao estado que a assinatura dá: `active`, ou `restricted` se a assinatura estiver `past_due`, este só a partir do MS-42 (decidido em 25/11/2026). `closed` vem da assinatura `cancelled` (billing, MS-42) ou da ação "encerrar contrato" da operação na tela Clínica do admin, a partir de qualquer estado anterior, só `platform_admin`, com step-up, motivo em `status_reason` e `audit_logs` (MS-43). A ação leva também a assinatura cortesia a `cancelled`. Na transição para `closed`, o `identity` grava `closed_at` e `erasure_due_at` = encerramento + prazo contratual (termos da JUR-18; para a clínica piloto, o contrato do MS-38) (decidido em 25/11/2026) |
| `subscription_status` | Derivado das cobranças da assinatura no Asaas (ADR 0022; mapeamento exato em VER-56). `incomplete`: criada, primeira cobrança não paga; existe para a conta não operar sem pagamento. `active`: em dia (também cortesia e fatura manual). `past_due`: cobrança vencida; leva o tenant a `restricted` depois de reconsulta ao Asaas ([reconciliação](../integracoes.md#webhook-parado-e-reconciliação-proj-4), proposta). `cancelled`: assinatura encerrada; a linha fica como histórico. Sem `trialing`: não há trial (DEC-07, 10/11/2026). O Simulador funciona em `onboarding` sem ser trial |
| `usage_meter` | Coluna `meter` de `usage_records`; a unidade é fixa por valor. `conversations`, `business_initiated_messages`, `llm_cost_micros`; `tts_characters`, `call_seconds`, `voice_cost_micros` (proposta, ADR 0026); `generated_images`, `generated_video_seconds`, `content_cost_micros`, `transcribed_seconds`, `rendered_video_seconds` (P3, proposta, ADR 0028, ADR 0029, ADR 0032) |
| `commission_kind` | `percent`, `fixed`. Como a comissão entra no custo do serviço em `service_costs` (P1, proposta, ADR 0030) |
| `income_statement_entry_type` | `revenue`, `fixed_expense`. Tipo do lançamento manual da DRE em `income_statement_entries` (P1, proposta, ADR 0031). `revenue` é de um mês só; `fixed_expense` pode repetir |
| `fixed_expense_category` | `rent` (aluguel), `non_clinical_staff` (pessoal que não atende), `utilities` (contas de consumo), `software`, `third_party_services` (serviços de terceiros), `other`. Lista inicial, fecha no ACE-31 (P1, proposta, ADR 0031) |
| `income_statement_entry_status` | `active`, `archived`. Lançamento não é apagado (P1, proposta, ADR 0031) |
| `membership_role` | `owner`, `staff`, `read_only` |
| `platform_role` | `platform_support_scoped`, `platform_billing`, `platform_admin` |
