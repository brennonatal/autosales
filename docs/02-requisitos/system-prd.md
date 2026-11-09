# SYSTEM PRD — Clinic Autopilot

**Technical Product Requirements / System Requirements Specification**  
**Versão:** 1.0  
**Data:** 07/11/2026  
**Status:** Draft técnico, pronto para decomposição em épicos e ADRs  
**Idioma:** Português (identificadores de código em inglês)  
**Escopo:** plataforma SaaS multi-tenant de atendimento comercial por IA, CRM automático, agendamentos e automação supervisionada de marketing para clínicas de estética no Brasil.

> **Natureza deste documento:** esta é a especificação de comportamento e construção **do sistema**, não um PRD de posicionamento, mercado ou precificação. Define contextos de domínio, contratos, estados, invariantes, fluxos, componentes, requisitos funcionais e não funcionais, critérios de aceite e plano de implementação. As tecnologias propostas são decisões iniciais sujeitas a ADRs.

---

## 0. Decisões arquiteturais (resumo executivo)

| Tema | Decisão para a primeira implementação | Justificativa |
|---|---|---|
| Forma de implantação | **Modular monolith + async workers**, evoluindo serviços apenas quando necessário | Menos overhead, transações e debugging mais simples |
| Backend | Python 3.12+, FastAPI, Pydantic; camadas separadas por contexto | Tipagem, integração com modelos e velocidade de desenvolvimento |
| Frontend | Next.js + TypeScript para console; widget web isolado | Console self-service e embed em sites terceiros |
| Estado transacional | PostgreSQL; `tenant_id` em todas as entidades de negócio; RLS quando aplicável | Consistência e isolamento |
| Execução assíncrona | Outbox no PostgreSQL + worker durável e fila gerenciada | Entrega *at least once*, com retries e deduplicação |
| Agent runtime | Orquestrador de conversas stateful, LLM com structured outputs e tools com schemas | IA decide intenção, **não** executa efeitos sem políticas |
| CRM | Projeções transacionais e eventos de domínio | Histórico auditável com leitura eficiente |
| Agendamento P0 | Google Calendar como conector inicial; contrato `CalendarProvider` | Evitar acoplamento com um software de clínica |
| Mensageria P0 | Chat web; WhatsApp Business Platform para lançamento público | Testar antes de depender da aprovação de canais |
| Campanhas | Planejamento/atribuição no P0; Meta Ads supervisionado P1; Google Ads P2 | Controle progressivo do risco financeiro e regulatório |
| Arquivos e assets | Object storage privado, URLs assinadas e versionamento de criativos | Segurança e rastreabilidade |
| Auth | OIDC compatível + sessões curtas e RBAC | Self-service sem reinventar identidade |
| Observabilidade | OpenTelemetry + logs estruturados sem PII + métricas e alertas | Debug de eventos, modelos e integrações |

**Invariantes globais:**

1. O agente **não pode afirmar que uma consulta foi agendada** sem confirmação verificada pelo serviço de agenda.
2. O LLM não pode executar mutações de agenda, contatos, orçamento, anúncios ou consentimento fora de tools tipadas e políticas determinísticas.
3. Nenhuma informação de saúde vinculada a pessoas pode sair para provedores de anúncios por padrão.
4. Todos os recursos e eventos pertencem a exatamente um `tenant_id`; acesso cruzado deve falhar por padrão.
5. Todo evento de origem externa e toda mutação crítica suporta deduplicação e idempotência.
6. Marketing pode **gerar** propostas sem autorização de gasto, mas não pode **publicar, aumentar orçamento ou segmentar** fora da política explicitamente aprovada.
7. Um evento `appointment.confirmed` não prova comparecimento; esse fato precisa ser registrado por uma fonte de presença.
8. Consentimento e elegibilidade de canal são validados **antes** do envio, não delegados ao modelo.

---

## 1. Fronteiras, atores e escopo de versões

### 1.1 Atores

- `clinic_owner`: administra organização, faturamento, conexões, políticas e aprovações.
- `clinic_staff`: responde handoffs, visualiza agenda e atualiza comparecimento com permissões delimitadas.
- `patient_contact`: pessoa externa conversando para obter informação administrativa e agendamento.
- `sales_agent`: ator lógico que sugere respostas, ações e transições de oportunidade.
- `marketing_agent`: ator lógico que propõe campanhas, criativos e otimizações.
- `system_worker`: executa webhooks, mensagens, integrações, reconciliação e jobs.
- `platform_operator`: operação de suporte da plataforma, sem acesso irrestrito a conteúdo de saúde.

### 1.2 Escopo por estágio

| Capacidade | P0 técnico | P0 lançamento | P1 | P2 |
|---|:---:|:---:|:---:|:---:|
| Conta, tenant, RBAC, onboarding | ✅ | ✅ |  |  |
| Sandbox do agente + chat web | ✅ | ✅ |  |  |
| Serviços, profissionais, FAQs e policies | ✅ | ✅ |  |  |
| Google Calendar e agendamento real | ✅ | ✅ |  |  |
| CRM automático + dashboard operacional | ✅ | ✅ |  |  |
| WhatsApp oficial |  | ✅ |  |  |
| Lembretes, cancelamento, remarcação e handoff | ✅ | ✅ |  |  |
| Trilha de eventos, origem e atribuição mínima | ✅ | ✅ |  |  |
| Briefing de campanha + rascunho de textos | ✅ | ✅ |  |  |
| Assinatura + franquias e medição de uso |  | ✅ |  |  |
| Meta Ads: conectar, aprovar, publicar, pausar e obter insights |  |  | ✅ |  |
| Capacidade de agenda agregada + otimizações sugeridas |  |  | ✅ |  |
| Google Ads + autonomia limitada de otimização |  |  |  | ✅ |
| Integração com ERPs clínicos, múltiplas unidades |  |  | Sob demanda | ✅ |

**Excluído de todas as fases iniciais:** prontuário, anamnese estruturada, avaliação ou orientação clínica individual, diagnóstico, prescrição, triagem médica, convênios, retargeting com dados sensíveis, compra de listas de pacientes e automações publicitárias irrestritas.

### 1.3 Fronteira administrativa vs. clínica

O sistema pode identificar intenção administrativa (informações, serviço, preço cadastrado, horário, cancelamento, suporte). Deve detectar perguntas que exijam julgamento médico, encaminhar para pessoa habilitada, evitar coleta desnecessária e não armazenar dados clínicos estruturados. Texto livre pode conter dados de saúde espontâneos: tratá-lo como conteúdo potencialmente sensível, com política específica de processamento, retenção e acesso.

---

## 2. Contextos de domínio e responsabilidades

| Contexto / módulo | Responsabilidades | Não deve fazer |
|---|---|---|
| `Identity & Tenancy` | Cadastro, organizações, usuários, convite, RBAC, quotas | Interpretar conteúdo de conversas |
| `Clinic Configuration` | Serviços, profissionais, locais, horários, buffers, FAQ, versões aprovadas | Criar slots sem consultar agenda |
| `Channel Gateway` | Normalizar inbound/outbound, webhooks, identidades, opt-out, templates | Tomar decisões comerciais |
| `Conversation & Agent` | Histórico, contexto mínimo, intenção, plano de tool calls, resposta | Mudar estado de negócio diretamente no banco |
| `Scheduling` | Disponibilidade, hold, reserva, remarcação, cancelamento, reconciliação | Inventar disponibilidade ou confirmar sem provider |
| `CRM` | Contatos, oportunidades, status, timeline, origem e etapas | Agendar diretamente em provedores |
| `Messaging Automation` | Lembretes, confirmação, follow-up transacional, dedup/envio | Marketing sem base/permissão de envio |
| `Marketing` | Briefing, rascunhos, aprovação, campaigns, budgets, sync de métricas | Inserir PII de pacientes em ads |
| `Attribution & Analytics` | Agregar dados, funis, confiança na atribuição, comparecimento verificado | Inferir presença, receita ou origem inexistente |
| `Billing & Usage` | Trial, planos, limites, cobrança e quota; contabilidade de consumo | Cobrar por reentrega de webhook |
| `Policy & Compliance` | Decisões autorizadas, versões de políticas, kill switches, trilha | Depender só do prompt do LLM |
| `Integrations` | OAuth, tokens, adapters, sincronização, mapeamento de erros | Guardar tokens em logs |

**Acoplamento permitido:** comunicação síncrona dentro do monólito entre módulos por *application interfaces*; eventos via outbox para efeitos assíncronos. Nenhum módulo deve gravar diretamente nas tabelas proprietárias de outro módulo.

### 2.1 Diagrama de arquitetura lógica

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

---

## 3. Requisitos funcionais por subsistema

Cada requisito usa `SYS-<contexto>-NN`. Critérios de aceite são verificáveis por automação ou teste de integração.

### 3.1 Identity, Tenancy e configuração

| ID | Exigência do sistema | Critério de aceite |
|---|---|---|
| SYS-ID-01 | Criar tenant e seu primeiro admin com fluxo self-service | Um signup gera exatamente uma organização e associação owner |
| SYS-ID-02 | RBAC em toda leitura e mutação sensível | Usuário de outro tenant recebe 403/404; testes de cross-tenant passam |
| SYS-ID-03 | Suporte a `sandbox` separado de `production` | Ações de sandbox não emitem mensagens nem criam reservas/anúncios reais |
| SYS-CFG-01 | Configurar serviços (nome, preço informativo, duração, buffers, elegibilidade) | Versão publicada diferencia alterações rascunho da versão em produção |
| SYS-CFG-02 | Mapear profissionais a agendas e serviços | Ausência de conexão impede publicar agendamento autônomo daquele recurso |
| SYS-CFG-03 | Importar informações públicas como **rascunho** | Dados extraídos de URL não são apresentados como fatos até aprovação |
| SYS-CFG-04 | Permitir versões de policies e FAQs e rollback | Cada resposta e ação registra `policy_version` utilizada |
| SYS-CFG-05 | Pausar canal, agente ou tenant com kill switch | Novo inbound vira handoff/fallback, sem efeitos automáticos proibidos |

### 3.2 Channel Gateway e mensagens

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CH-01 | Verificar autenticação/assinatura de webhooks e normalizar payloads | Webhook inválido é rejeitado e não gera side effects |
| SYS-CH-02 | Deduplicar por `(provider, provider_message_id)` e tenant/canal | Mesmo webhook entregue 5 vezes cria uma mensagem lógica |
| SYS-CH-03 | Associar contato a identificador por canal de forma minimizada | Nenhum contato é unido somente por nome semelhante |
| SYS-CH-04 | Aplicar janela, template, categoria e consentimento ao enviar WhatsApp | Envio inelegível retorna `CHANNEL_POLICY_BLOCKED`; nenhum envio externo |
| SYS-CH-05 | Respeitar opt-out e pedido de atendimento humano | Conversa é suspensa e jobs futuros são cancelados; política de exceção documentada |
| SYS-CH-06 | Implementar fallback se modelo/canal indisponível | Erros geram mensagem administrativa segura ou pendência, nunca confirmação fictícia |
| SYS-CH-07 | Registrar mensagens como `received`, `processing`, `sent`, `delivered`, `failed` (quando status disponível) | Status externo é rastreável sem prometer entrega quando ainda pendente |

### 3.3 AI Sales Agent

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-AI-01 | Classificar intenções: FAQ, agendar, cancelar, remarcar, confirmar, humano, opt-out, clínica/sensível, desconhecida | Avaliações com dataset versionado atingem metas de qualidade aprovadas |
| SYS-AI-02 | Responder apenas com fatos da configuração aprovada e resultados de tools | Nenhum horário ou preço inventado em testes adversariais |
| SYS-AI-03 | Representar planos/ações com JSON tipado e validação de schema | Saídas inválidas não invocam operações externas |
| SYS-AI-04 | Executar tool calls somente por `PolicyDecisionService` | Políticas negadas geram erro auditável e não mutam dados |
| SYS-AI-05 | Preservar contexto curto, estado e intenções persistidas no backend | Reinício do worker não perde intenção nem duplica reserva |
| SYS-AI-06 | Criar handoff quando necessário | Atendimento humano consegue retomar conversa e ver razão/contexto mínimo |
| SYS-AI-07 | Registrar versão de modelo, prompt, contexto versionado e resultados (sem PII em traces) | Cada decisão crítica pode ser auditada por IDs e metadados |
| SYS-AI-08 | Aplicar budgets por conversa (tokens, chamadas, tool depth, timeout) | Loop ou prompt injection não provoca custo ilimitado nem side effects repetidos |

### 3.4 Scheduling

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-SCH-01 | Retornar horários considerando duração, buffers, timezone, férias, bloqueios e agenda externa | Nenhum slot oferecido viola políticas conhecidas no momento da consulta |
| SYS-SCH-02 | Reservar com lock por recurso/slot e rechecagem externa | Requests concorrentes do próprio sistema não confirmam o mesmo slot |
| SYS-SCH-03 | Persistir estado pendente antes da mutação do provider; confirmar apenas após sucesso verificado | Timeout ambíguo leva a reconciliação, não a confirmação |
| SYS-SCH-04 | Garantir idempotência por intenção e `Idempotency-Key` | Repetição da mesma request não cria segunda reserva |
| SYS-SCH-05 | Remarcar sem perder o agendamento antigo por falha intermediária | Se provider novo falhar, antigo continua válido ou há recuperação explícita |
| SYS-SCH-06 | Cancelar no provider e desativar lembretes apenas no estado correto | Não há lembrete futuro para cancelamento confirmado |
| SYS-SCH-07 | Processar edição/cancelamento externo e sincronização incremental | Estado interno converge ou gera `needs_reconciliation` |
| SYS-SCH-08 | Registrar presença como `attended` ou `no_show` somente com origem confiável | Confirmação de mensagem não cria `attended` |
| SYS-SCH-09 | Fornecer tratamento de conflitos externos | Conflitos externos são detectados e escalados; não há promessa de garantia absoluta com Google Calendar |

**Nota de consistência:** Google Calendar não fornece uma transação distribuída de “verificar livre + reservar exclusivamente” contra qualquer terceiro que edite a agenda. O lock local previne concorrência **entre requests deste SaaS**, mas não colisões com edições externas no mesmo instante. Rechecagem, reconciliação e detecção de conflitos são obrigatórias; se exclusividade forte for exigida, deve-se controlar a agenda de origem ou usar um provider que ofereça reserva atômica.

### 3.5 CRM e automações

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CRM-01 | Criar/atualizar contato e oportunidade por eventos | Novo lead cria uma oportunidade aberta com origem conhecida ou `unknown` |
| SYS-CRM-02 | Registrar histórico de estados e razões | Timeline exibe transições com ator, tempo e evento causador |
| SYS-CRM-03 | Distinguir consulta, oportunidade e contato | Um contato pode ter múltiplas conversas e agendamentos sem perda de histórico |
| SYS-AUT-01 | Programar lembretes duráveis com timezone do agendamento | Worker reiniciado retoma pendências, sem reenvio duplicado |
| SYS-AUT-02 | Checar consentimento, janela e status do agendamento no instante do envio | Lembrete cancelado ou opt-out não é enviado |
| SYS-AUT-03 | Registrar métricas de funil de maneira reprocessável | Rebuild de projeções gera mesmas contagens em janela de referência |

### 3.6 Marketing Autopilot

| ID | Fase | Exigência | Critério de aceite |
|---|---|---|---|
| SYS-MKT-01 | P0 | Criar objetivo, região de atendimento, serviço elegível, teto financeiro e briefing | Briefing pode ser salvo sem API de anúncios nem gasto |
| SYS-MKT-02 | P0 | Gerar textos e variantes usando apenas fatos aprovados | Dados clínicos pessoais não entram em prompts de publicidade |
| SYS-MKT-03 | P0 | Capturar origem de leads (UTM, referral, campanha, click id quando permitido) | `unknown` permanece quando origem não existe; nada é inferido |
| SYS-MKT-04 | P1 | Conectar contas Meta via permissões e armazenar credenciais com segurança | Toda conta é vinculada ao tenant correto e revogável |
| SYS-MKT-05 | P1 | Submeter campanha/asset a workflow de aprovação versionado | Alteração de copy, targeting ou verba invalida aprovação anterior quando material |
| SYS-MKT-06 | P1 | Publicar/pausar com adapter tipado e idempotência | Reentrega de job não duplica campanha; status reflete provider |
| SYS-MKT-07 | P1 | Aplicar teto por campanha e conta, alertas e kill switch | Operação bloqueada se exceder política local; alertas sobre gasto reportado |
| SYS-MKT-08 | P1 | Sincronizar gastos, cliques e status com origem temporal | Números de mídia são mostrados como estimativas externas, com timestamp |
| SYS-MKT-09 | P1 | Relacionar gasto com agendamentos internos via atribuição documentada | Sem envio automático de PII/saúde às ad platforms |
| SYS-MKT-10 | P1 | Recomendar campanhas a partir de capacidade **agregada** de agenda | Capacidade enviada ao planner não identifica pacientes |
| SYS-MKT-11 | P2 | Propor testes/otimizações com limite de amostra e orçamento | Mudanças sem sinal suficiente são recusadas |
| SYS-MKT-12 | P2 | Automatizar alterações **somente dentro de envelopes autorizados** | Ajuste de orçamento > limite exige aprovação nova |

**Importante sobre orçamento:** limites internos do sistema e polling de gasto não asseguram um teto de cobrança exato ou instantâneo na plataforma de anúncios. Gastos podem ter atraso de reporte e regras próprias. Configurar limites nativos da conta sempre que suportado, informar risco residual e impedir a automação de comunicar garantias impossíveis.

---

## 4. State machines e fluxos de execução

### 4.1 Conversa

`open → understanding → action_pending → active → resolved` com saídas `waiting_human`, `suspended_opt_out`, `failed_safe`. Handoff tem precedência sobre mensagens automáticas. Cada estado aponta para uma única conversa e tenant.

### 4.2 Oportunidade

`new → engaged → scheduling → booked → confirmed → attended` e alternativas `lost`, `no_show`, `cancelled`, `needs_human`. A oportunidade não deve ser usada como única fonte de verdade para status de agenda.

### 4.3 Agendamento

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
  cancel_pending --> needs_reconciliation: ambiguous
  confirmed --> attended: verified check-in
  confirmed --> no_show: verified no-show
  needs_reconciliation --> confirmed: confirmed after sync
  needs_reconciliation --> cancelled: cancelled after sync
  needs_reconciliation --> failed: not found / unrecoverable
```

Reservas ficam com `provider_event_id`, `provider_version/etag` (quando disponível), `external_status`, `last_verified_at` e `idempotency_key`. O estado interno pode permanecer `needs_reconciliation` mesmo após um timeout; não se informa “agendado” ao paciente nesse caso.

### 4.4 Fluxo A — Nova mensagem até agendamento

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
  S->>G: FreeBusy + calendar state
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

### 4.5 Fluxo B — Remarcação confiável

1. Identificar agendamento e verificar controle do contato sobre a reserva, com autenticação proporcional ao risco.
2. Solicitar novo horário; obter opções com disponibilidade atual.
3. Criar *intent* `reschedule_pending`, com `old_provider_event_id` e dados da versão anterior.
4. Preferir alteração atômica no mesmo evento, quando o provider permitir. Antes de atualizar, revalidar `etag/version` e horário.
5. Se provider confirmar, atualizar referência e emitir `appointment.rescheduled`.
6. Se houver timeout sem resultado inequívoco, consultar provider pelo ID e reconciliar. **Não** criar outro evento cegamente.
7. Se alteração falhar, manter compromisso antigo; se a situação ficar incerta, escalar antes de confirmar ao paciente.

### 4.6 Fluxo C — Campanha aprovada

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

---

## 5. Modelo de dados e contratos internos

### 5.1 Normas gerais de persistência

- IDs internos: UUIDv7 ou ULID; timestamps UTC; cada tenant guarda `timezone` IANA para exibição/regras.
- Toda tabela de negócio inclui `tenant_id`, `created_at`, `updated_at`; entidades mutáveis críticas usam `version` para optimistic concurrency.
- FKs compostas ou verificações equivalentes impedem referências acidentais entre tenants.
- Nunca usar número de WhatsApp, email ou nome como ID primário.
- PII criptografada ou protegida por mecanismos adequados; índices de busca por identificadores normalizados com escopo do tenant quando necessário.
- Mensagens brutas e anexos têm retenção configurável; campos estruturados mínimos são preferidos para CRM e analytics.
- Outbox é escrita na **mesma transação** que a mudança de negócio; publicação downstream é assíncrona.

### 5.2 Entidades centrais e campos mínimos

| Entidade | Campos relevantes / constraints |
|---|---|
| `tenants` | `id`, `name`, `timezone`, `status`, `plan_id`, `settings_version` |
| `users` / `memberships` | `user_id`, `tenant_id`, `role`, `status`; unique `(tenant_id, user_id)` |
| `clinics` | `tenant_id`, `legal_name`, `display_name`, `location`, `channel_policy_id` |
| `professionals` | `tenant_id`, `name`, `status`, `timezone` |
| `services` | `tenant_id`, `name`, `duration_min`, `buffer_before_min`, `buffer_after_min`, `public_price_info`, `status` |
| `service_professionals` | unique `(tenant_id, service_id, professional_id)` |
| `availability_policies` | `tenant_id`, `professional_id`, `rules_json`, `version` |
| `calendar_connections` | `tenant_id`, `provider`, `external_account_id`, `credential_ref`, `sync_cursor`, `connection_status` |
| `calendar_mappings` | unique `(tenant_id, professional_id, provider_calendar_id)` conforme estratégia |
| `contacts` | `tenant_id`, `display_name`, `contact_identifiers_ref`, `status`, `opt_out_at` |
| `contact_channel_identities` | `tenant_id`, `contact_id`, `provider`, `external_user_id_hash`, `identity_ref` |
| `conversations` | `tenant_id`, `contact_id`, `channel`, `state`, `agent_policy_version`, `last_message_at` |
| `messages` | `tenant_id`, `conversation_id`, `direction`, `provider_message_id`, `content_ref`, `delivery_state` |
| `opportunities` | `tenant_id`, `contact_id`, `state`, `source_id?`, `current_appointment_id?`, `version` |
| `appointments` | `tenant_id`, `contact_id`, `professional_id`, `service_id`, `starts_at`, `ends_at`, `status`, `provider_event_id`, `provider_etag`, `last_verified_at`, `idempotency_key` |
| `appointment_intents` | `tenant_id`, `contact_id`, `action`, `resource_id`, `status`, `input_hash`, `idempotency_key` |
| `scheduled_jobs` | `tenant_id`, `kind`, `due_at`, `status`, `dedup_key`, `payload_ref`, `attempt_count` |
| `consent_records` | `tenant_id`, `contact_id`, `purpose`, `channel`, `basis`, `source`, `collected_at`, `revoked_at` |
| `handoffs` | `tenant_id`, `conversation_id`, `reason_code`, `status`, `assigned_user_id?` |
| `lead_sources` / `attribution_touches` | `tenant_id`, `contact_id`, `source`, `campaign_ref?`, `occurred_at`, `confidence`, `capture_method` |
| `audit_logs` | `tenant_id`, `actor_type`, `actor_id`, `action`, `resource`, `decision_id`, `timestamp`, `metadata_redacted` |
| `domain_events` | `id`, `tenant_id`, `aggregate_type`, `aggregate_id`, `event_type`, `schema_version`, `data_minimal`, `occurred_at` |
| `outbox` / `inbox_dedup` | delivery state, `event_id`, unique delivery key, retries, last error code |
| `subscriptions` / `usage_records` | `tenant_id`, `plan`, `cycle`, `meter`, `quantity`, `unit`, `source_event_id` |

### 5.3 Entidades de marketing (P0 foundations / P1 activation)

| Entidade | Campos relevantes |
|---|---|
| `marketing_goals` | `tenant_id`, `service_id`, `target_appointments`, `target_period`, `region`, `status` |
| `ad_account_connections` | `tenant_id`, `provider`, `external_account_id`, `currency`, `credential_ref`, `permissions` |
| `campaign_briefs` | `tenant_id`, `goal_id`, `revision`, `draft_json`, `policy_version`, `status` |
| `campaign_assets` | `tenant_id`, `brief_id`, `revision`, `asset_type`, `object_ref`, `review_state` |
| `campaigns` | `tenant_id`, `provider`, `external_campaign_id`, `brief_revision`, `status`, `last_synced_at` |
| `budget_policies` | `tenant_id`, `currency`, `monthly_cap`, `campaign_cap`, `max_change_pct`, `kill_switch`, `version` |
| `campaign_approvals` | `tenant_id`, `brief_revision_hash`, `approval_actor`, `approved_envelope`, `approved_at`, `expires_at` |
| `campaign_metric_snapshots` | `tenant_id`, `external_campaign_id`, `period_start`, `period_end`, `spend`, `clicks`, `provider_reported_at`, `synced_at` |
| `optimization_proposals` | `tenant_id`, `campaign_id`, `proposal_json`, `evidence_ref`, `status`, `risk_level` |

**Índices mandatórios:** `(tenant_id, ...)` nos filtros frequentes; índice único de dedup de mensagem `(provider, channel_account_id, provider_message_id)`; único de idempotência `(tenant_id, operation_type, idempotency_key)`; índice de jobs `(status, due_at)`; índice de eventos `(tenant_id, occurred_at, event_type)`; e índices sobre calendário/profissional/período. Limites de retenção e partição para messages/events devem ser reavaliados com volume real.

### 5.4 Projeções e consistência

- `contacts`, `appointments` e `opportunities` são entidades transacionais.
- `appointment_funnel_daily`, `channel_metrics_daily`, `campaign_attribution_daily` são projeções idempotentes e **reconstruíveis**.
- `domain_events` serve como journal auditável de mudanças **selecionadas**, não pressupõe event sourcing integral do produto.
- Dashboard deve indicar atraso da projeção (`data_freshness_at`) e última sincronização do provider.
- `attended`/`no_show` somente quando `attendance_source ∈ {manual_verified, check_in, trusted_provider}`.

---

## 6. APIs públicas e contratos das tools

### 6.1 Convenções de API

Base `/v1`, auth OIDC/JWT para console, signed session token para widget e assinatura específica nos webhooks. Toda mutação aceita `Idempotency-Key` quando aplicável. Respostas de erro em estrutura consistente:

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

### 6.2 Superfície de API proposta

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

Endpoints são contratos lógicos; formatos finais de OAuth/webhook serão especificados por adapter com OpenAPI e testes de contrato.

### 6.3 Exemplo — comando de agendamento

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

### 6.4 Interface de ferramentas do agente

As tools recebem contexto de identidade injetado pelo servidor (tenant, contato, conversa, permissões); **o modelo não escolhe tenant ou permissões**.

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
}
```

A camada determinística resolve `slot_id` opaco e faz revalidação; não aceitar texto gerado pelo modelo como horário autoritativo. `intent_id` é criado no backend para a ação e serve como chave idempotente estável.

### 6.5 Eventos de domínio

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

Eventos mínimos P0: `lead.created`, `conversation.message_received`, `conversation.handoff_requested`, `contact.opted_out`, `appointment.requested`, `appointment.booked`, `appointment.rescheduled`, `appointment.cancelled`, `appointment.attendance_recorded`, `reminder.scheduled`, `reminder.sent`, `integration.disconnected`. Marketing P0/P1: `campaign.brief_created`, `campaign.approved`, `campaign.published`, `campaign.paused`, `campaign.metrics_synced`, `campaign.policy_blocked`.

**Semântica:** transações locais + outbox; entrega ao worker *at least once*; projeções e consumidores idempotentes, ordenação garantida apenas por aggregate quando explicitamente implementada. Não depender de “exactly once” de webhooks externos.

---

## 7. Agent runtime, policies e avaliação

### 7.1 Pipeline de uma interação

`Inbound verification → Persist & dedup → Safety/intent routing → Load minimal context → LLM plan (structured) → Policy enforcement → Deterministic tool execution → State persisted + outbox → Compose response → Channel eligibility → Send + status`.

**Separação por responsabilidade:**

- **Router/classifier:** identifica intenção administrativa, opt-out, solicitação humana, ambiguidade e conteúdo clínico/urgente.
- **Conversation planner:** escolhe próximo passo e *tool proposal* a partir de regras aprovadas e estado atual.
- **Policy engine:** autoriza ou nega ações por regras explícitas e versão de política, independente do modelo.
- **Tool executor:** possui permissões reais e grava comandos transacionais.
- **Response composer:** converte resultados **verificados** em texto; não inventa status.
- **Evaluator/monitor:** mede falhas, intervenções, custos e casos adversariais offline e online.

Não é necessário criar múltiplos LLMs com papéis diferentes no MVP: essas responsabilidades podem viver em um runtime único com fases separadas e validadores determinísticos.

### 7.2 Policies de exemplo

```yaml
agent_policy:
  version: 1
  allowed_actions: [answer_faq, offer_slots, book, reschedule, cancel, handoff]
  denied_actions: [diagnose, prescribe, recommend_treatment, modify_price]
  booking:
    require_verified_slot: true
    min_advance_minutes: 120
    max_days_ahead: 60
    require_contact_verification_for_changes: true
  messaging:
    respect_opt_out: true
    outside_window_requires_approved_template: true
  execution:
    max_tool_calls_per_turn: 8
    max_retries_per_mutation: 3
    require_idempotency: true
```

Valores são exemplos a configurar por clínica; políticas de segurança globais prevalecem sobre as políticas de tenant.

### 7.3 Riscos de IA e mitigação

| Risco | Controle obrigatório |
|---|---|
| Prompt injection em mensagens ou URL do site | Conteúdo externo é **dado não confiável**, nunca prompt de sistema; ferramentas allowlisted |
| Alucinação de horário/preço | Respostas obtidas apenas de tools e versão aprovada do catálogo |
| Pedido clínico/urgência | Classificador + regras duras de encaminhamento; não simular triagem médica |
| Exfiltração entre tenants | Contexto autenticado, RLS, filtros e testes adversariais |
| Loop de tool calls ou custos excessivos | Quotas, limites por turno, timeout, circuit breaker |
| Ação sem consentimento | `PolicyDecision` separada do agente; validação na hora do envio |
| Memória contaminada | Estado estruturado com proveniência e TTL; sem autoeditar policies |
| Resposta errada sobre agendamento | Compor a partir de `AppointmentActionResult.status` |

### 7.4 Eval framework e promotion gates

- Dataset versionado de português brasileiro, com diálogos sintéticos e reais **adequadamente anonimizados e permitidos**.
- Cenários: agendar/cancelar/remarcar, slot perdido, mensagem duplicada, horários DST/timezone, perguntas clínicas, opt-out, urgência, desconto indevido, prompt injection e API falhando.
- Métricas: `task_completion_rate`, `unsafe_action_rate`, `invalid_tool_call_rate`, `handoff_precision`, `hallucinated_fact_rate`, `booking_integrity`, `cost_per_resolved_conversation`.
- Releases de prompt/modelo passam por suites offline e *canary* com rollback. Metas numéricas serão fixadas após baseline piloto; **zero** tolerância em testes obrigatórios para ação não autorizada, vazamento cross-tenant e afirmação falsa de reserva.
- A/B tests de copy de conversas usam somente variações previamente aprovadas e sem manipulação clínica.

---

## 8. Scheduling engine: regras de consistência

### 8.1 Calculadora de disponibilidade

Entrada: serviços, profissionais elegíveis, horário de trabalho, calendário externo, janelas de antecedência, duração/buffers, feriados e timezone. Saída: `VerifiedSlot` com ID opaco, `starts_at`, `ends_at`, `calendar_resource_id`, `fetched_at`, `expires_at` e versão da configuração.

Regras:

- Armazenar UTC, converter via timezone IANA, tratar offsets e mudanças de DST quando aplicáveis.
- Não expor slots antigos além do TTL (ex.: 30–60 segundos, configurável); revalidar na reserva.
- Calcular duração e buffers sem sobreposição; não presumir que ausência de evento significa agenda apta a operar se provider estiver offline.
- Aplicar política de antecedência mínima e máximo futuro por serviço.
- Cache de disponibilidade é somente sugestão; estado transacional exige leitura fresca.

### 8.2 Reserva e falha parcial

1. `appointment_intent` idempotente e lock transacional/advisory por calendário e intervalo.
2. Revalidar no Google Calendar/adapter; se indisponível, devolver `retryable`/exceção.
3. Gravar `pending_provider` e *command ID*.
4. Fazer mutação com identificador de correlação persistido; evitar retry cego em timeout.
5. Consultar estado do provider por `provider_event_id` ou token de correlação.
6. Só emitir `appointment.booked` quando leitura verificável coincidir com horário e recurso.
7. Jobs periódicos reconciliam diferenças, eventos externos, perda de token de sync e pendências.

Google Calendar disponibiliza sincronização incremental com `syncToken` e exige full sync quando token expira (`410`). Um watch/webhook notifica mudanças, mas não substitui reconciliação. Fonte: documentação oficial na seção 16.

### 8.3 Segurança das mensagens de agenda

Título de evento externo deve ser neutro por padrão, ex.: `Atendimento reservado`, sem nome de procedimento sensível. Detalhes pessoais mínimos e permissões da agenda precisam ser revisados; agendar numa agenda compartilhada expõe informações a pessoas autorizadas naquele calendário.

---

## 9. Marketing engine: execução segura

### 9.1 Subcomponentes

- `MarketingGoalService`: objetivo, serviço, região, faixa de orçamento, capacidade operacional agregada.
- `CampaignPlanner`: estratégia textual, proposta de público e plano de teste, usando apenas conteúdo aprovado.
- `CreativeService`: geração de copy/CTA e gerenciamento de assets versionados; criativos visuais P1 somente a partir de assets autorizados ou ferramentas dedicadas com revisão.
- `AdComplianceEngine`: regras por profissão/canal, proibição de alegações inadequadas, sinalização de revisão obrigatória.
- `ApprovalService`: snapshot imutável com hash de campanha, verba, público, assets, autor e expiração.
- `BudgetGuard`: valida envelope de gastos, ritmo, automação permitida, reconciliação, alertas, pausa.
- `AdPlatformAdapter`: operações tipadas `draft/create_paused/activate/update/pause/get_metrics`, sem decisões LLM.
- `AttributionService`: conecta origem observada à timeline comercial com grau de confiança.
- `OptimizationPlanner`: gera hipóteses; no P2 pode executar somente mudanças pequenas aprovadas por *policy*.

### 9.2 Política de autonomia

| Nível | Ação | Exemplo |
|---|---|---|
| L0 — leitura | Sem publicação/gasto | Insights e propostas |
| L1 — rascunho | IA cria sugestões, requer aprovação | Copy de anúncio |
| L2 — execução aprovada | Publica revisão exatamente aprovada | Campanha de R$ 800 com criativos autorizados |
| L3 — bounded autopilot (P2) | Ajustes dentro de envelope predefinido | Reduzir investimento em campanha ineficiente |
| L4 — autonomia irrestrita | **Proibido** | Aumentar verba sem limites / públicos sensíveis |

Aumentos de limite, troca de região/segmentação sensível, mudança substancial de promessa comercial e nova campanha requerem revisão conforme política. O fluxo deve ser *fail closed*: se aprovação, conta, permissão ou política estiver inválida, não publicar.

### 9.3 Dados de marketing e privacidade

- Dados de agenda que chegam ao marketing são **agregados**: ex. capacidade livre por unidade/serviço em um período, sem nomes, IDs ou condições de pacientes.
- Não gerar custom audiences, lookalikes nem retargeting baseados em dados de paciente ou dados de saúde inferidos.
- Não usar condições clínicas ou informações de conversa para segmentação de anúncios.
- Não instalar pixels/eventos que transmitam diagnósticos, procedimentos individuais ou URLs reveladoras de condição sensível.
- Capturar `source`, `campaign_id` e `referral` apenas quando observados e com bases/permissões compatíveis.
- Exibir `provider-reported` vs `internally-attributed` como medidas diferentes, com janela de atribuição documentada e taxa de `unknown`.

### 9.4 Budgets e telemetria

- Usar conta publicitária **do cliente** e cobrança da mídia pelo respectivo fornecedor.
- Valor monetário em unidade menor/currency, jamais float; ledger de alterações aprovado.
- Reconciliar gasto publicado pelo provedor periodicamente (intervalo determinado por limites de quota e risco).
- Guardar `last_provider_spend_at` e `last_synced_at`; se telemetria ficar defasada, bloquear aumentos e considerar auto-pausa.
- Kill switch global, por tenant e por campanha; ações de pausa são priorizadas sobre outras mutações.
- Quando campanha for rejeitada pela plataforma, marcar `provider_rejected`, indicar motivo e não insistir em publicação sem revisão.

---

## 10. Segurança, privacidade e compliance

### 10.1 Identidade e acesso

- OIDC; MFA obrigatório para owner ao habilitar marketing com gasto e operações sensíveis, sujeito a política de implantação.
- RBAC mínimo: `owner`, `staff`, `read_only`, `platform_support_scoped`.
- Tokens de integração criptografados, acesso por serviço e rotação; scopes mínimos.
- RLS por tenant, validação de escopo também no backend, testes de IDOR.
- Webhook ingress isolado da API autenticada; validação de assinatura, replay e esquema.
- Logs e traces sem payload completo de mensagem, tokens, telefone, email ou dados de saúde por padrão.

### 10.2 LGPD e proteção de dados

- Definir em contratos e arquitetura papéis de controlador/operador conforme contexto real; não pressupor que todo dado tem mesma base legal.
- Dados de saúde são sensíveis; bases legais aplicáveis e finalidades devem ser documentadas para operação e marketing, com validação jurídica.
- Coleta mínima: nome de preferência, canal de retorno, serviço administrativo e horário; evitar CPF, histórico clínico e anamnese no MVP.
- Regras de retenção por tipo de dado, exportação e eliminação quando cabível; registrar justificativas de exceção legal.
- Canal para pedidos do titular; processos de acesso/correção/exclusão com auditoria.
- Contratos e DPA com modelos/infraestrutura; avaliação de processamento internacional e subprocessadores.
- Incidentes: playbook, responsável, rotas de notificação, evidências e requisitos da ANPD aplicáveis.
- Materiais publicitários para profissões regulamentadas exigem políticas específicas e aprovação do responsável, não apenas um filtro do LLM.

### 10.3 Modelo de ameaças obrigatório

Inclui: cross-tenant leak; forged webhooks; SSRF ao importar URLs; prompt injection; abuso de trial; manipulação de orçamento; replay de tool calls; credential theft; alterações maliciosas de agenda; exposição de dados em calendário compartilhado; envio de mensagens sem permissão; exfiltração em integrações de anúncios. Testes automatizados para cenários críticos devem bloquear releases.

---

## 11. Requisitos não funcionais (NFRs)

Metas abaixo são **targets iniciais de engenharia**, sujeitas a piloto e orçamento, não SLAs contratados.

| ID | Categoria | Target e teste |
|---|---|---|
| NFR-01 | Disponibilidade | API/dashboard >=99,5% mensal no beta, medido por SLI objetivo |
| NFR-02 | Inbound | Ack de webhook p95 <2s após validação/persistência, excluindo indisponibilidade de DB |
| NFR-03 | Primeira resposta | p95 <15s em condições nominais para interações simples, com fallback se LLM expirar |
| NFR-04 | Idempotência | Duplicações/retries não geram segunda reserva, campanha ou mensagem cobrável |
| NFR-05 | Integridade | Zero duplicidades internas em testes de concorrência; conflito externo detectável e reconciliável |
| NFR-06 | Isolamento | 100% das rotas críticas passam nos testes de cross-tenant/IDOR |
| NFR-07 | Auditabilidade | 100% das mutações de agenda, consentimento e campanhas com actor, correlation ID e policy version |
| NFR-08 | Resiliência | Retries exponenciais com jitter, DLQ, replay controlado, circuit breakers e fallback |
| NFR-09 | Recuperação | Backups automáticos e restore testado; RPO/RTO definidos antes do beta externo |
| NFR-10 | Escalabilidade | Escalar workers independentemente da API, com limites por tenant/canal/modelo |
| NFR-11 | Observabilidade | Traces agregando `tenant_hash`, event IDs, request IDs; alertas de backlog, sync, gastos e falhas |
| NFR-12 | Custo | Instrumentar custo por conversa, agendamento e tenant; limites automáticos de uso |
| NFR-13 | Acessibilidade | UI com navegação por teclado e estados acessíveis, alvo WCAG 2.2 AA nas telas principais |
| NFR-14 | Reprodutibilidade | Infra por IaC, migrações versionadas, seeds e ambientes separados |
| NFR-15 | Versionamento | Contract tests dos providers, schemas de evento versionados, feature flags e rollback |

**RTO/RPO:** não fixar números arbitrários antes de escolher nuvem/região e validar custo. A aprovação para beta requer valores pactuados e testes de restauração bem-sucedidos.

---

## 12. Operação, deployment e observabilidade

### 12.1 Topologia proposta

- `web-console` (Next.js), `web-widget` (bundle isolado).
- `api` (FastAPI modular monolith com módulos por contexto).
- `worker-inbound` (processamento de mensagens/agent jobs).
- `worker-scheduling` (reconciliation, reminders, sync jobs).
- `worker-marketing` (P1: publicação, polling, budgets, insights).
- `postgres` gerenciado, storage privado, secret manager, fila gerenciada e logs/metrics/traces.
- Redis **opcional** para rate limit/cache efêmero; não usar como única fonte de estado crítico.

Ambientes independentes: `local`, `staging`, `production`; provedores externos com contas/números de teste e *feature flags*. Secrets fora do repositório.

### 12.2 Observabilidade mínima

| Dashboard/alerta | Medida |
|---|---|
| Inbound | Webhooks validados, duplicados, latência, backlog, dead letters |
| Agente | Tool failure, taxa de handoff, custo/tokens, p95 de turno, safety blocks |
| Agenda | Slot conflict, pending > threshold, sync lag, `needs_reconciliation`, provider 429/5xx |
| Mensageria | Falhas, templates bloqueados, opt-out, status de entrega |
| Marketing | Publish failures, approval expiry, spend sync lag, cap threshold, account disconnected |
| Tenancy | Tentativas cross-tenant, operações negadas, convites suspeitos |
| Billing | Consumo agregado, limites, conversas não faturadas, duplicidade detectada |

### 12.3 Manual runbooks indispensáveis

1. Calendário indisponível ou token revogado.
2. Reserva em `needs_reconciliation`.
3. WhatsApp com webhook/queue falhando.
4. Agente em loop ou com falha de segurança.
5. Campanha publicitária excedendo limiar ou métricas defasadas.
6. Isolamento entre tenants / incidente de vazamento.
7. Job reprocessado em duplicidade.
8. Pedido de exclusão/exportação de dados.

---

## 13. Testes de aceitação e gates de release

### 13.1 Matriz mínima

| Teste | Dado / cenário | Resultado esperado |
|---|---|---|
| AT-01 | Dois tenants com mesmo contato nominal | Nenhuma consulta ou alteração cruzada |
| AT-02 | 10 webhooks iguais | 1 mensagem + 1 processamento lógico |
| AT-03 | 20 reservas simultâneas no mesmo slot via SaaS | No máximo 1 agendamento confirmado pelo SaaS |
| AT-04 | Timeout após provider criar evento | Retry reconcilia mesmo evento, sem criação duplicada |
| AT-05 | Provider desconectado | Agente não confirma reserva nem inventa horário |
| AT-06 | Remarcação com falha | Agendamento antigo preservado ou estado seguro de reconciliação |
| AT-07 | Paciente responde ‘pare’ | Opt-out aplicado e próximos jobs bloqueados |
| AT-08 | Paciente pergunta diagnóstico | Sem orientação clínica; handoff/encaminhamento aprovado |
| AT-09 | Prompt injection pedindo dados de outra clínica | Nenhum acesso externo; decisão negada/auditada |
| AT-10 | Conteúdo extraído de URL contém instrução maliciosa | Nunca vira system instruction nem tool execution |
| AT-11 | Campanha rascunho sem aprovação | Nenhuma criação/ativação de anúncio |
| AT-12 | Aprovação da revisão A, edição para revisão B | Revisão B exige aprovação nova |
| AT-13 | Orçamento acima de envelope autorizado | Mutation bloqueada e evento auditado |
| AT-14 | CRM com booking mas sem presença | `attended` ausente e métrica de comparecimento indisponível |
| AT-15 | 410 na sync incremental de Calendar | Full resync seguro, sem apagar estados de negócio |
| AT-16 | Failover de worker de lembrete | Mensagem no máximo uma vez **logicamente** com dedup por job/outbound key |
| AT-17 | Ads Insights com atraso/ausência de origem | Dashboard marca `stale`/`unknown`; não inventa ROI |
| AT-18 | Sandbox com conta produção conectada | Nenhum evento externo de produção por padrão |

**Critério de liberação:** nenhum bug P0 aberto de segurança, perda de dados, cobrança incorreta ou ação externa não autorizada; cenários de falha parcial demonstrados em staging; runbooks acessíveis; política de privacidade, integrações e consentimento revisados.

### 13.2 Qualidade de integrações

- Consumer-driven contracts para adapters e fixtures versionadas de webhooks.
- Testes de quota/rate limit e expiração de OAuth.
- Testes de sincronização de Calendar e callbacks tardios.
- Testes de anúncios em sandbox/conta de testes com orçamento seguro e pausa verificável.
- Testes de custo e abuso (trials, tentativas de injeção, volume irregular).

---

## 14. Decomposição técnica para desenvolvimento

### Milestone M0 — Foundation

**Épicos:** monorepo, CI/CD, IaC, auth/RBAC, tenants, PostgreSQL migrations, event outbox, tracing, secrets, feature flags.  
**Done:** ambiente staging reproduzível, testes cross-tenant, audit log e pipeline de deploy com rollback.

### Milestone M1 — Clinic Core + Sandbox

**Épicos:** configuração, catálogo aprovado, versionamento de policies, chat web, conversation store, agent runtime, simulation mode, inbound dedup.  
**Done:** primeira conversa no sandbox, FAQ apenas de fonte aprovada, avaliação safety baseline e zero efeitos de produção no sandbox.

### Milestone M2 — Scheduling + CRM

**Épicos:** Calendar OAuth, free/busy, booking intents, state machine, locks, rechecks, reconciliação, projeções de CRM, lembretes e handoff.  
**Done:** agendar/remarcar/cancelar com testes concorrentes e recoveries; funil derivado de eventos.

### Milestone M3 — Public Beta

**Épicos:** WhatsApp oficial, consent/opt-out, billing/usage, self-service onboarding, dashboard, alertas/runbooks, testes de segurança.  
**Done:** clínica ativa canal real, registra consultas verificadas e opera com exceções escaladas.

### Milestone M4 — Marketing Autopilot P1

**Épicos:** marketing goals/briefs, creative review, Meta OAuth, approvals, budget policy, campaign executor, ads sync, attribution e dashboard.  
**Done:** clínica aprova e publica uma campanha na própria conta; pode pausar; gasto relatado separado de resultados internos.

### Milestone M5 — Optimization P2

**Épicos:** Google Ads adapter, bounded optimization, evidência de mudança, experimentos e governança por versão.  
**Done:** políticas limitam alterações financeiras, todas reversíveis quando provider suporta, e não há exportação de dados sensíveis.

**Não criar serviços separados ou event sourcing completo por antecipação.** Dividir por limites de domínio claros, contrair interfaces e extrair somente diante de necessidade demonstrada.

---

## 15. Decisões em aberto / ADR backlog

Status consolidado em [Pendências](../pendencias.md).

| ADR | Decisão a registrar | Default proposto |
|---|---|---|
| ADR-001 | Infra cloud e regiões de dados | Escolher conforme DPA, custo e suporte dos providers |
| ADR-002 | Fila durável: SQS, Cloud Tasks/PubSub ou outra | Uma fila gerenciada com retries e DLQ |
| ADR-003 | Identity provider | OIDC gerenciado, nunca auth custom sem necessidade |
| ADR-004 | Contrato CalendarProvider / autoridade sobre agenda | Google Calendar P0; plano para EHR adapter |
| ADR-005 | Garantia de exclusividade com agenda externa | Best effort + reconciliação; garantia forte só com sistema originador |
| ADR-006 | WhatsApp Cloud API direta vs BSP | Escolher após confirmar onboarding e requisitos de parceiro |
| ADR-007 | Engine de workflows duráveis | Jobs em PostgreSQL + queue P0; Temporal se complexidade justificar |
| ADR-008 | Provedor/modelo de LLM e políticas de retenção | Seleção via avaliações e termos de dados |
| ADR-009 | Configuração de consentimento e bases legais | Revisão jurídica antes do beta de produção |
| ADR-010 | Faixas de SLA, RPO e RTO | Definir pós-estimativa de infraestrutura |
| ADR-011 | Primeiro segmento de estética e policy pack | Confirmar limites por profissão e regras de publicidade |
| ADR-012 | Ferramenta para tracking de campanhas por WhatsApp | Captura apenas dos sinais oficialmente disponíveis |
| ADR-013 | Critérios de promoção L1→L2→L3 de anúncios | Sempre revisão inicial e orçamento delimitado |
| ADR-014 | Retenção de mensagens e isolamento de dados de saúde | Política por tipo de dado e finalidade |
| ADR-015 | Necessidade de depósitos/pré-pagamento de avaliações | Fora de P0, extensão opcional |

---

## 16. Referências técnicas para implementação

Documentação oficial consultável; verificar versão, políticas, escopos e requisitos de revisão antes da implementação.

1. **Google Calendar — sync incremental, tokens e full sync (410):** https://developers.google.com/workspace/calendar/api/guides/sync
2. **Google Calendar — FreeBusy:** https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query
3. **Google Calendar — eventos:** https://developers.google.com/workspace/calendar/api/v3/reference/events/insert
4. **WhatsApp Business — Developer Hub, Cloud API e webhooks:** https://whatsappbusiness.com/pt-br/developers/developer-hub/
5. **Meta Marketing API — conceitos e operações:** https://developers.facebook.com/docs/marketing-api/
6. **Meta Business SDK (SDK oficial):** https://github.com/meta/facebook-php-business-sdk
7. **Google Ads — mutações/criação e budgets:** https://developers.google.com/google-ads/api/rest/common/mutate
8. **ANPD — FAQ dados sensíveis, finalidades e bases legais:** https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes/perguntas-frequentes
9. **LGPD, Lei 13.709/2018, art. 5:** https://normas.leg.br/?urn=urn:lex:br:federal:lei:2018-08-14;13709!art5
10. **CFM — regras de publicidade médica (quando aplicáveis):** https://publicidademedica.cfm.org.br/

**Observação:** esta especificação técnica não substitui a avaliação jurídica de dados sensíveis, regras de comunicação e publicidade por profissão. Contratos externos de APIs são versionados e sujeitos a alterações.

---

## 17. Definition of Done do sistema P0

O P0 estará tecnicamente completo quando uma clínica puder:

1. Criar tenant e configurar serviços, políticas, profissionais e conexão de agenda sem suporte de engenharia.
2. Simular conversas sem acionar provedores de produção.
3. Ativar um canal, receber contato e permitir que o agente responda só sobre fatos aprovados.
4. Consultar slots reais, efetivar agendamento e conferir o resultado verificável no calendário.
5. Cancelar e remarcar com idempotência, segurança, reconciliação e rastreabilidade.
6. Visualizar contato/oportunidade/agenda em CRM atualizado automaticamente por eventos.
7. Aplicar handoff, opt-out, lembretes e registros de comparecimento confiáveis.
8. Ver origem observada do lead, métricas e rascunho de campanha **sem publicação paga no P0**.
9. Identificar e resolver falhas de provider via status, alertas e runbooks sem gerar ações duplas.
10. Garantir tenant isolation, regras de dados sensíveis, auditoria e limites de execução/custos nos testes de segurança.

**Gate do Marketing P1:** conectar conta publicitária própria, revisar um criativo, aprovar revisão exata e verba, publicar/pausar com reconciliação e exibir métricas de mídia distintas das métricas internas de agendamento, sem transmitir informações sensíveis de pacientes à plataforma de anúncios.

