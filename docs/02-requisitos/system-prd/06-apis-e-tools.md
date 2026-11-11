# 6. APIs públicas e contratos das tools

Seção 6 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 5. Modelo de dados e contratos internos](05-dados-e-contratos.md) · [7. Agent runtime, policies e avaliação →](07-agent-runtime.md)

## 6.1 Convenções de API

Base `/api/v1` (ACE-18, 10/11/2026; os caminhos abaixo omitem o prefixo `/api`), auth OIDC/JWT para console, signed session token para widget e assinatura específica nos webhooks. Toda mutação aceita `Idempotency-Key` quando aplicável. Respostas de erro em estrutura consistente:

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
| POST | `/v1/tenants` | Onboarding e organização | `authenticated_user` |
| GET/PUT | `/v1/clinic/configuration` | Clínica, serviços e políticas | owner/staff com escopo |
| POST | `/v1/agent/simulations` | Iniciar sandbox | owner/staff |
| POST | `/v1/agent/simulations/{id}/messages` | Simular conversa | owner/staff |
| GET | `/v1/calendars/availability` | Slots permitidos | server/authorized widget |
| POST | `/v1/appointments` | Reservar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/reschedule` | Remarcar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/cancel` | Cancelar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/attendance` | Registrar comparecimento | staff/owner |
| GET | `/v1/contacts` | Consultar CRM | staff/owner |
| GET | `/v1/conversations` | Inbox e handoffs | staff/owner |
| POST | `/v1/conversations/{id}/handoff` | Ativar humano | server/staff |
| POST | `/v1/conversations/{id}/assume` e `/release` | Assumir e devolver ao agente | staff/owner |
| POST | `/v1/conversations/{id}/read` | Marcar lida (e marcar todas) | staff/owner |
| POST | `/v1/conversations/{id}/messages` | Enviar texto, mídia ou template | staff/owner |
| GET/POST | `/v1/templates` | Templates: listar, criar, submeter | owner |
| GET/PUT | `/v1/funnels`, `/v1/opportunities` | Funis e oportunidades | staff/owner |
| GET/POST | `/v1/work-items` | Fila de trabalho | staff/owner |
| GET/PUT | `/v1/clinic/configuration/persona` | Persona do agente | owner |
| GET/POST | `/v1/admin/...` | Admin da plataforma, escopado e auditado | papéis `platform_*` |
| POST | `/v1/integrations/calendar/connect` | OAuth initiation | owner |
| POST | `/v1/integrations/whatsapp/connect` | Fluxo oficial | owner |
| POST | `/v1/webhooks/{provider}` | Notificações externas | verified provider |
| GET | `/v1/analytics/funnel` | Funil e fontes | staff/owner |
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

**Respostas:** `201 confirmed` apenas quando provider validou; `202 needs_reconciliation` se estado externo ambíguo; `409 SLOT_UNAVAILABLE` se conflito; `422 POLICY_DENIED` quando regra descumprida. Uma operação repetida com mesma chave e corpo retorna mesmo `appointment_id`/resultado atualizado; mesma chave com corpo diferente retorna `409 IDEMPOTENCY_CONFLICT`.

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
    stated_origin?: string;
  }): Promise<CrmActionResult>;
  classify_outcome(input: {
    outcome: "non_patient" | "lost";
    reason_code: string; // enum fechado: non_patient_reason ou lost_reason
  }): Promise<CrmActionResult>;
  get_patient_documents(): Promise<SentPatientDocument[]>; // M4: só documentos `sent` do contato da conversa (SYS-DOC-04)
  get_consent_term_status(input: { appointment_id: string }): Promise<ConsentTermStatus>; // M4, proposta ACE-25: lê o estado do termo; se pendente, o worker reenvia o link; nunca marca como assinado
  create_payment_link(input: { service_id: string; appointment_id?: string }): Promise<PaymentLinkResult>; // P1, a rever no EP-56: valor e modo vêm de services[].payment, nunca do modelo
  get_payment_status(): Promise<PaymentStatus[]>; // P1, a rever no EP-56: única fonte para o agente dizer "pago" (SYS-PAY-07)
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

Eventos mínimos P0: `lead.created`, `conversation.message_received`, `conversation.handoff_requested`, `contact.opted_out`, `appointment.requested`, `appointment.booked`, `appointment.rescheduled`, `appointment.cancelled`, `appointment.attendance_recorded`, `reminder.scheduled`, `reminder.sent`, `integration.disconnected`. Lembretes (`reminder.*`) a partir do P0 lançamento (DEC-17). Documentos: `patient_document.sent` no P0 lançamento e `clinical_note.signed` no P1 (3.12). Marketing P1: `campaign.brief_created`, `campaign.approved`, `campaign.published`, `campaign.paused`, `campaign.metrics_synced`, `campaign.policy_blocked`.

Eventos de voz (proposta, ADR 0027): `call.started`, `call.ended`, `voice_clone.ready`, `voice_clone.revoked`.

**Semântica:** transações locais + outbox; entrega ao worker *at least once*; projeções e consumidores idempotentes, ordenação garantida apenas por aggregate quando explicitamente implementada. Não depender de “exactly once” de webhooks externos.
