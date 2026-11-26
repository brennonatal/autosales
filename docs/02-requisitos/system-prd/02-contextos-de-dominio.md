# 2. Contextos de domínio e responsabilidades

Seção 2 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 1. Fronteiras, atores e escopo de versões](01-fronteiras-e-atores.md) · [3. Requisitos funcionais por subsistema →](03-requisitos-funcionais.md)

| Contexto / módulo | Responsabilidades | Não deve fazer |
|---|---|---|
| `Identity & Tenancy` | Cadastro, organizações, usuários, convite, RBAC, quotas | Interpretar conteúdo de conversas |
| `Clinic Configuration` | Serviços, profissionais, locais, horários, buffers, FAQ, versões aprovadas | Criar slots sem consultar agenda |
| `Channel Gateway` | Normalizar inbound/outbound, webhooks, identidades, opt-out, templates; habilitar ligações por número (WhatsApp Calling) e permissão de ligação (PROJ-6) (proposta) | Tomar decisões comerciais |
| `Conversation & Agent` | Histórico, contexto mínimo, intenção, plano de tool calls, resposta; inbox humano (assumir, devolver, não lidas, etiquetas); nota de voz e sessão de ligação (proposta, ADR 0027) | Mudar estado de negócio diretamente no banco |
| `Scheduling` | Disponibilidade, hold, reserva, remarcação, cancelamento, reconciliação | Inventar disponibilidade ou confirmar sem provider |
| `CRM` | Contatos, oportunidades, status, timeline, origem e etapas | Agendar diretamente em provedores |
| `Messaging Automation` | Lembretes e confirmação (transacionais); follow-up e cutucões (comerciais, com base legal e opt-out próprios); dedup/envio | Marketing sem base/permissão de envio |
| `Marketing` | Briefing, rascunhos, aprovação, campaigns, budgets, sync de métricas | Inserir PII de pacientes em ads |
| `Attribution & Analytics` | Agregar dados, funis, confiança na atribuição, comparecimento verificado | Inferir presença, receita ou origem inexistente |
| `Billing & Usage` | Planos, ativação sem trial (DEC-07), limites, cobrança, quota e excedente por conversa (DEC-33); estado de acesso do tenant separado do estado da assinatura (valores no [Modelo de dados](../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)); conta cortesia, cupom e indicação entre clínicas; contabilidade de consumo | Cobrar por reentrega de webhook |
| `Policy & Compliance` | Decisões autorizadas, versões de políticas, kill switches, trilha; consentimento de clone de voz (proposta) | Depender só do prompt do LLM |
| `Integrations` | OAuth, tokens, adapters, sincronização, mapeamento de erros; adapter de voz `SpeechProvider` (proposta, ADR 0026) | Guardar tokens em logs |
| `Clinical Records` (PROJ-4, [ADR 0024](../../adr/0024-documentos-do-paciente-e-prontuario.md)) | Documentos do paciente a partir de modelos, PDF, evolução clínica (P1), rascunho por LLM (P1) | Enviar documento redigido por LLM sem aprovação do profissional; expor evolução ou rascunho ao agente de conversa |
| `Patient Payments` (P1, [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md); módulo `payments`, proposto) | Subconta da clínica no provider, cobrança por serviço do release publicado, link de pagamento, validação pelo evento do provider, estorno, gestão financeira e nota fiscal só do que passa pela plataforma (SYS-PAY-01 a SYS-PAY-08); precificação por procedimento e DRE gerencial (SYS-PAY-09, SYS-PAY-10, proposta) | Confirmar pagamento por comprovante; aceitar valor informado pelo modelo; expor custo, margem ou DRE ao agente de conversa |
| `Content Studio` (P3, proposta, [ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)) | Biblioteca de mídia própria, kit de marca, jobs de geração de imagem e vídeo, edição de vídeo por plano de edição ([ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md)), avatar do profissional, itens de conteúdo, aprovação e publicação orgânica | Usar imagem ou dado de paciente; publicar sem aprovação da revisão; gerar avatar sem consentimento vigente; usar trilha sem direito de uso comprovado |

**Acoplamento permitido:** comunicação síncrona dentro do monólito entre módulos por *application interfaces*; eventos via outbox para efeitos assíncronos. Nenhum módulo deve gravar diretamente nas tabelas proprietárias de outro módulo.

## 2.1 Diagrama de arquitetura lógica

```mermaid
flowchart TD
  U[Clinic owner / staff] --> FE[Web console]
  P[Patient contact] --> WG[Web chat widget]
  WA[WhatsApp Platform] --> GW[Channel Gateway / Webhooks]
  WG --> GW
  FE --> API[Authenticated API]
  GW --> API
  API --> AG[Conversation & Agent Runtime]
  API --> CFG[Clinic Configuration / Policy Engine]
  AG --> CFG
  AG --> SCH[Scheduling Service]
  AG --> CRM[CRM Service]
  AG --> MSG[Messaging Scheduler]
  API --> MK[Marketing / Campaign Service]
  MK --> POL[Approval & Budget Policy]
  MK --> ATTR[Attribution / Analytics]
  SCH --> CAL[CalendarProvider Adapter]
  CAL --> GCal[Google Calendar / future EHR adapters]
  MK --> AD[AdPlatform Adapter]
  AD --> META[Meta Ads / future Google Ads]
  API --> PG[(PostgreSQL + Outbox)]
  SCH --> PG
  CRM --> PG
  MSG --> PG
  MK --> PG
  GW --> PG
  PG --> WRK[Durable Workers / Queue]
  WRK --> MSG
  WRK --> CAL
  WRK --> AD
  WRK --> ATTR
  API --> OBS[Telemetry / Audit]
  WRK --> OBS
```
