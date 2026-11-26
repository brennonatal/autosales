# 4. State machines e fluxos de execução

Seção 4 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 3. Requisitos funcionais por subsistema](03-requisitos-funcionais.md) · [5. Modelo de dados e contratos internos →](05-dados-e-contratos.md)

## 4.1 Conversa

`open → understanding → action_pending → active → resolved` com saídas `waiting_human`, `suspended_opt_out`, `failed_safe`. Handoff tem precedência sobre mensagens automáticas. Cada estado aponta para uma única conversa e tenant.

## 4.2 Oportunidade

`new → engaged → qualified → scheduling → booked → attendance_confirmed → attended → won` e alternativas `lost`, `no_show`, `cancelled`. Terminais: `won` e `lost`. `booked` = reserva verificada (`appointments.status = confirmed`); `attendance_confirmed` = paciente confirmou presença. O nome `confirmed` fica só em `appointment_status`. Handoff é da conversa, não da oportunidade (sem `needs_human`). Estados de agenda na oportunidade são projeção de `appointments`; a oportunidade não deve ser usada como única fonte de verdade para status de agenda. Diagrama e transições no [Modelo de dados](../../03-arquitetura/modelo-de-dados/estados-e-enums.md#oportunidade) (ACE-04, 10/11/2026).

## 4.3 Agendamento

```mermaid
stateDiagram-v2
  [*] --> requested
  requested --> pending_provider: slot held / command accepted
  pending_provider --> confirmed: provider verified
  pending_provider --> needs_reconciliation: ambiguous timeout
  pending_provider --> failed: definitive failure
  confirmed --> reschedule_pending: reschedule requested
  reschedule_pending --> confirmed: changed / old restored
  reschedule_pending --> needs_reconciliation: ambiguous
  confirmed --> cancel_pending: cancel requested
  cancel_pending --> cancelled: provider verified
  confirmed --> cancelled: cancelled in external calendar (sync)
  cancel_pending --> needs_reconciliation: ambiguous
  confirmed --> attended: verified check-in
  confirmed --> no_show: verified no-show
  attended --> no_show: attendance corrected (audited, ≤ 7 days)
  no_show --> attended: attendance corrected (audited, ≤ 7 days)
  needs_reconciliation --> confirmed: confirmed after sync
  needs_reconciliation --> cancelled: cancelled after sync
  needs_reconciliation --> failed: not found / unrecoverable
```

Correção de comparecimento (DEC-77, decidido em 25/11/2026): `attended` e `no_show` trocam entre si por ação de `owner` ou `staff`, com motivo obrigatório, até 7 dias depois do início do agendamento. A correção é verificação manual (`attendance_source = manual_verified`), grava `audit_logs` e emite `appointment.attendance_corrected`. Não há volta a `confirmed`.

Cancelamento feito direto na agenda externa e visto pela sincronização leva `confirmed` a `cancelled`, com `cancelled_by_type = external_calendar`. Mudança de horário feita direto na agenda externa não altera o agendamento: abre item de reconciliação para a equipe, como o conflito externo (decidido em 25/11/2026).

Reservas ficam com `provider_event_id`, `provider_version/etag` (quando disponível), `external_status`, `last_verified_at` e `idempotency_key`. O estado interno pode permanecer `needs_reconciliation` mesmo após um timeout; não se informa “agendado” ao paciente nesse caso.

## 4.4 Fluxo A — Nova mensagem até agendamento

```mermaid
sequenceDiagram
  participant P as Patient
  participant C as Channel Gateway
  participant A as Sales Agent
  participant S as Scheduling
  participant G as Google Calendar
  participant E as Event/CRM
  P->>C: Quero agendar avaliação
  C->>C: Verify + dedup + persist inbound
  C->>A: process(conversation_id)
  A->>S: get_availability(service_id, date_range)
  S->>G: events.list filtrado (ocupado) + calendar state
  G-->>S: Candidate slots
  S-->>A: Available slots (freshness)
  A-->>P: Oferece opções
  P->>C: Escolho 14h
  C->>A: selected slot
  A->>S: book_appointment(idempotency_key)
  S->>S: lock + revalidate + pending record
  S->>G: create event
  G-->>S: provider_event_id / result
  S->>S: read-after-write / verify
  S-->>E: appointment.booked (outbox)
  S-->>A: confirmed OR needs_reconciliation
  A-->>P: Confirma APENAS se verified
  E-->>E: CRM projection + reminder jobs
```

## 4.5 Fluxo B — Remarcação confiável

1. Identificar agendamento e verificar controle do contato sobre a reserva, com autenticação proporcional ao risco.
2. Solicitar novo horário; obter opções com disponibilidade atual.
3. Criar *intent* `reschedule_pending`, com `old_provider_event_id` e dados da versão anterior.
4. Preferir alteração atômica no mesmo evento, quando o provider permitir. Antes de atualizar, revalidar `etag/version` e horário.
5. Se provider confirmar, atualizar referência e emitir `appointment.rescheduled`.
6. Se houver timeout sem resultado inequívoco, consultar provider pelo ID e reconciliar. **Não** criar outro evento cegamente.
7. Se alteração falhar, manter compromisso antigo; se a situação ficar incerta, escalar antes de confirmar ao paciente.

## 4.6 Fluxo C — Campanha aprovada

```mermaid
sequenceDiagram
  participant O as Clinic Owner
  participant M as Marketing Agent
  participant P as Policy + Approval
  participant X as Campaign Executor
  participant AD as Meta Ads
  participant D as Analytics
  O->>M: Goal + eligible service + budget
  M->>P: Draft campaign + assets + targeting
  P->>P: Content policy + budget preflight
  P-->>O: Preview and explicit approval request
  O->>P: Approves exact revision + spend envelope
  P->>X: Approved execution command
  X->>X: Recheck approval + caps + idempotency
  X->>AD: Create campaign in PAUSED state when supported
  AD-->>X: Provider campaign ID
  X->>AD: Activate according to approval
  AD-->>X: Provider status
  X->>D: campaign.published + provider state
  D->>AD: Poll spend/status/insights
  D-->>O: Internal appointments vs external spend
```

Em falha parcial após criação, o executor deve procurar recurso existente pelo identificador/correlação, nunca assumir que retry equivale a criar uma nova campanha.
