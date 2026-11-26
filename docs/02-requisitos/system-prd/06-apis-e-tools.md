# 6. APIs públicas e contratos das tools

Seção 6 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 5. Modelo de dados e contratos internos](05-dados-e-contratos.md) · [7. Agent runtime, policies e avaliação →](07-agent-runtime.md)

## 6.1 Convenções de API

Base `/api/v1` (ACE-18, 10/11/2026; os caminhos abaixo omitem o prefixo `/api`), auth OIDC/JWT para console, signed session token para widget e assinatura específica nos webhooks. Toda mutação aceita `Idempotency-Key` quando aplicável. Repetição com a mesma chave e o mesmo corpo devolve o resultado da primeira; corpo diferente responde 409 `IDEMPOTENCY_CONFLICT`; com a primeira ainda em andamento, responde 409 `IDEMPOTENCY_IN_PROGRESS`, `retryable`, com `Retry-After` ([backend, idempotência](../../03-arquitetura/backend-e-modulos.md#idempotência); decidido em 25/11/2026). Respostas de erro em estrutura consistente:

```json
{
  "error": {
    "code": "SLOT_UNAVAILABLE",
    "message": "O horário não está mais disponível.",
    "retryable": false,
    "correlation_id": "req_01..."
  }
}
```

`tenant_id` é obtido de escopo autenticado ou mapeamento seguro do canal, **nunca confiado cegamente ao payload do cliente**. APIs usam paginação, rate limiting e escopos RBAC.

## 6.2 Superfície de API proposta

| Método | Endpoint | Descrição | Autorização |
|---|---|---|---|
| POST | `/v1/tenants` | Onboarding e organização | Pública, sem sessão: token do reCAPTCHA Enterprise validado pela `api` e rate limit por IP; o usuário é criado pela `api` (proposta, ACE-43 item d) |
| GET/PUT | `/v1/clinic/configuration` | Clínica, serviços e políticas | owner/staff com escopo |
| POST | `/v1/agent/simulations` | Iniciar sandbox | owner/staff |
| POST | `/v1/agent/simulations/{id}/messages` | Simular conversa | owner/staff |
| GET | `/v1/calendars/availability` | Slots permitidos | server/authorized widget |
| POST | `/v1/appointments` | Reservar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/reschedule` | Remarcar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/cancel` | Cancelar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/attendance` | Registrar comparecimento; corrigir `attended`/`no_show` com motivo, até 7 dias depois do início (DEC-77) | staff/owner |
| GET | `/v1/contacts` | Consultar CRM | staff/owner |
| GET | `/v1/conversations` | Inbox e handoffs | staff/owner |
| POST | `/v1/conversations/{id}/handoff` | Ativar humano | server/staff |
| POST | `/v1/conversations/{id}/assume` e `/release` | Assumir e devolver ao agente | staff/owner |
| POST | `/v1/conversations/{id}/read` | Marcar lida (e marcar todas) | staff/owner |
| POST | `/v1/conversations/{id}/messages` | Enviar texto, mídia ou template | staff/owner |
| GET/POST | `/v1/templates` | Templates: listar, criar, submeter | owner |
| GET/PUT | `/v1/funnels`, `/v1/opportunities` | Funis e oportunidades | staff/owner |
| GET/POST | `/v1/work-items` | Fila de trabalho | staff/owner |
| POST | `/v1/automations/simulations` | Simular automação do rascunho ou do candidato, sem envio (F-AUT-06, SYS-ID-03) | owner/staff |
| GET/PUT | `/v1/clinic/configuration/persona` | Persona do agente | owner |
| GET/POST | `/v1/admin/...` | Admin da plataforma, escopado e auditado | papéis `platform_*` |
| POST | `/v1/integrations/calendar/connect` | OAuth initiation | owner |
| POST | `/v1/integrations/whatsapp/connect` | Fluxo oficial | owner |
| POST | `/v1/webhooks/{provider}` | Notificações externas | verified provider |
| GET | `/v1/analytics/funnel` | Funil e fontes | owner/read_only |
| POST | `/v1/marketing/briefs` | Criar campanha rascunho | owner |
| POST | `/v1/marketing/briefs/{id}/approve` | Aprovar revisão imutável | owner |
| POST | `/v1/marketing/campaigns/{id}/publish` | Publicação P1 | owner/system com policy |
| POST | `/v1/marketing/campaigns/{id}/pause` | Pausar P1 | owner/system com policy |
| GET | `/v1/marketing/campaigns/{id}/metrics` | Métricas reconciliadas P1 | owner |
| GET | `/v1/billing/usage` | Franquias e consumo | owner |

Endpoints são contratos lógicos; o contrato final é o OpenAPI gerado pelo `api`. Formatos de OAuth/webhook são especificados por adapter com testes de contrato. Endpoints `/v1/marketing/*` são P1.

**Voz (proposta, ADR 0026, ADR 0027):** `POST /v1/voice-clones` (cria o clone em `processing` e devolve URLs de upload das amostras e da gravação de consentimento), `POST /v1/voice-clones/{id}/consent` (só o próprio locutor, step-up), `POST /v1/voice-clones/{id}/submit`, `POST /v1/voice-clones/{id}/revoke`, `POST /v1/voice-previews` (prévia no Simulador, sem envio), `PUT /v1/channel-accounts/{id}/calling` (habilitar ou pausar ligações no número, step-up). A configuração `agent.voice` vai pelo rascunho, como as demais seções.

## 6.3 Exemplo — comando de agendamento

```http
POST /v1/appointments
Authorization: Bearer <server_or_authorized_actor_token>
Idempotency-Key: appt-intent-01J...
Content-Type: application/json
```

```json
{
  "contact_id": "01J...",
  "service_id": "01J...",
  "professional_id": "01J...",
  "slot": {
    "start": "2026-11-12T14:00:00-03:00",
    "end": "2026-11-12T14:45:00-03:00"
  },
  "conversation_id": "01J..."
}
```

**Respostas:** a `api` faz na própria request o que só depende do banco: validação, policy, idempotência e a reserva provisória (`pending_provider`, `reschedule_pending` ou `cancel_pending`), protegida pelo `EXCLUDE`. Falha nessa etapa volta na hora: `409 SLOT_UNAVAILABLE` quando outra reserva da plataforma já ocupa o horário, `422 POLICY_DENIED` quando uma regra é descumprida e `409 IDEMPOTENCY_CONFLICT` com a mesma chave e corpo diferente. Passando dessa etapa, a resposta é `202` com o agendamento pendente, porque a revalidação no provider e a mutação do evento rodam no `worker`, o único serviço que fala com o provider ([visão geral](../../03-arquitetura/visao-geral.md#princípios-de-construção); [convenção de erros](../../03-arquitetura/backend-e-modulos.md#convenção-de-erros)). O resultado chega por SSE (`appointment.updated`): `confirmed` apenas quando o provider validou, `failed` com `SLOT_UNAVAILABLE` quando o horário estava ocupado no Google, ou `needs_reconciliation` se o estado externo ficou ambíguo (decidido em 25/11/2026). Uma operação repetida com a mesma chave e o mesmo corpo retorna o mesmo `appointment_id` e o resultado atualizado.

## 6.4 Interface de ferramentas do agente

As tools recebem contexto de identidade injetado pelo servidor (tenant, contato, conversa, permissões); **o modelo não escolhe tenant, contato ou permissões**. O alcance de toda tool é o contato da conversa (SYS-AI-15).

```typescript
interface SalesTools {
  get_clinic_info(): Promise<ApprovedClinicInfo>;
  get_services(): Promise<ServiceSummary[]>;
  get_availability(input: {
    service_id: string;
    date_from: string;
    date_to: string;
    professional_id?: string;
  }): Promise<VerifiedSlot[]>;
  book_appointment(input: {
    service_id: string;
    professional_id: string;
    slot_id: string;
    intent_id: string;
  }): Promise<AppointmentActionResult>;
  reschedule_appointment(input: {
    appointment_id: string;
    new_slot_id: string;
    intent_id: string;
  }): Promise<AppointmentActionResult>;
  cancel_appointment(input: {
    appointment_id: string;
    intent_id: string;
  }): Promise<AppointmentActionResult>;
  request_handoff(input: { reason_code: string }): Promise<HandoffResult>;
  save_contact_name(input: { name: string }): Promise<CrmActionResult>;
  update_opportunity(input: {
    state?: "qualified" | "scheduling";
    service_interest_id?: string;
    objection?: string;
    stated_origin?: "meta_ads" | "google_ads" | "website" | "organic" | "outbound" | "referral"; // touch_source sem unknown; só quando o contato diz de onde veio (decidido em 25/11/2026)
  }): Promise<CrmActionResult>;
  classify_outcome(input: {
    outcome: "non_patient" | "lost"; // non_patient também leva a oportunidade aberta do contato a lost com lost_reason = not_a_patient; recusado com agendamento ativo (decidido em 25/11/2026)
    reason_code: string; // enum fechado: non_patient_reason ou lost_reason
  }): Promise<CrmActionResult>;
  get_patient_documents(): Promise<SentPatientDocument[]>; // PROJ-4: só documentos `sent` do contato da conversa (SYS-DOC-04)
  get_consent_term_status(input: { appointment_id: string }): Promise<ConsentTermStatus>; // PROJ-4, proposta ACE-25: lê o estado do termo; se pendente, o worker reenvia o link; nunca marca como assinado
  create_payment_link(input: { service_id: string; appointment_id?: string }): Promise<PaymentLinkResult>; // P1, a rever no MS-56: valor e modo vêm de services[].payment, nunca do modelo
  get_payment_status(): Promise<PaymentStatus[]>; // P1, a rever no MS-56: única fonte para o agente dizer "pago" (SYS-PAY-07)
}
```

Cada tool só entra no turno se a ação correspondente estiver em `agent.policy.enabled_actions`. Ação, módulo dono e efeito de cada tool: [Agent runtime, tools tipadas](../../03-arquitetura/agent-runtime.md#tools-tipadas).

A camada determinística resolve `slot_id` opaco e faz revalidação; não aceitar texto gerado pelo modelo como horário autoritativo. `intent_id` é criado no backend para a ação e serve como chave idempotente estável.

## 6.5 Eventos de domínio

Formato base (dados exemplificativos e não sensíveis):

```json
{
  "event_id": "01J...",
  "event_type": "appointment.booked",
  "schema_version": 1,
  "tenant_id": "01J...",
  "aggregate_type": "appointment",
  "aggregate_id": "01J...",
  "occurred_at": "2026-11-12T17:00:00Z",
  "correlation_id": "conv_01J...",
  "causation_id": "command_01J...",
  "payload": {
    "service_id": "01J...",
    "professional_id": "01J...",
    "status": "confirmed",
    "source": "agent"
  }
}
```

Eventos mínimos P0: `lead.created`, `conversation.message_received`, `conversation.handoff_requested`, `contact.opted_out`, `appointment.requested`, `appointment.booked`, `appointment.rescheduled`, `appointment.cancelled`, `appointment.attendance_recorded`, `appointment.attendance_corrected` (DEC-77), `reminder.scheduled`, `reminder.sent`, `integration.disconnected`, `channel_account.connected`, `subscription.status_changed`. Lembretes (`reminder.*`) a partir do P0 lançamento (DEC-17). Documentos: `patient_document.sent` no P0 lançamento e `clinical_note.signed` no P1 (3.12). Marketing P1: `campaign.brief_created`, `campaign.approved`, `campaign.published`, `campaign.paused`, `campaign.metrics_synced`, `campaign.policy_blocked`. `channel_account.connected` e `subscription.status_changed` alimentam o estado do tenant (`onboarding` → `active` e, a partir do P0 lançamento, `restricted` por `past_due`), decidido pelo `identity` (decidido em 25/11/2026).

Eventos de voz (proposta, ADR 0027): `call.started`, `call.ended`, `voice_clone.ready`, `voice_clone.revoked`.

**Semântica:** transações locais + outbox; entrega ao worker *at least once*; projeções e consumidores idempotentes, ordenação garantida apenas por aggregate quando explicitamente implementada. Não depender de “exactly once” de webhooks externos.
