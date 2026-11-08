# Glossário

Termos usados na interface, nas tabelas legadas (Supabase do Glow Hub) e nas entidades novas do [PRD](../02-requisitos/system-prd.md). Serve para ler os dois sistemas lado a lado durante a migração.

Convenções:

- **UI**: como aparece no painel atual.
- **Legado**: tabela ou campo no Supabase atual (repositório privado `glow-hub-docs`, `docs/02-arquitetura/banco-de-dados.md`).
- **Novo**: entidade ou conceito do PRD (seção 5). Itens marcados *(proposta)* não estão no PRD: estão definidos em [Dados e tenancy](../03-arquitetura/dados-e-tenancy.md) ou vêm de ADRs com status Proposta.
- O mapeamento campo a campo fica em [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md).

## Conta e acesso

| UI | Legado | Novo | Nota |
|---|---|---|---|
| Clínica | `clinics` | `tenants` + `clinics` | No PRD o tenant é a organização; `clinics` guarda dados da unidade. Hoje é 1 para 1 |
| (interno) | `clinic_id` | `tenant_id` | Chave de isolamento. Legado: RLS via `get_my_clinic_id()`. Novo: `SET LOCAL app.tenant_id` por transação + filtro no backend *(proposta, [ADR 0007](../adr/0007-cloud-sql-postgres-e-rls.md))* |
| Usuários | `profiles` (papel na clínica) | `users` + `memberships` | Papéis de membership: `owner`, `staff`, `read_only` |
| Convite | `clinic_invites` | `invites` *(proposta)* | PRD cita convite no contexto Identity, sem tabela |
| Admin | `admin_users`, `is_admin()` | `platform_roles` + `support_grants` *(proposta)* | Implementam o papel `platform_support_scoped` do PRD 10.1. Concessão temporária por tenant, com motivo, expiração e auditoria. Sem acesso irrestrito a conteúdo de saúde. Ver [Dados e tenancy](../03-arquitetura/dados-e-tenancy.md#identity-configuração-e-políticas) |
| Planos | `clinics.plan` (`pending` até ativar) | `tenants.plan_status` *(proposta)* + `subscriptions`, `usage_records` | Planos e preços: repositório privado `glow-hub-docs`, `docs/01-produto/planos-e-marca.md` |
| Cortesia | `clinics.is_courtesy`, `courtesy_reason` | `tenants.is_courtesy`, `tenants.courtesy_reason` *(proposta)* | Fica fora de métricas de receita |
| (interno) | `app_config` (`cron_key`) | Sem equivalente *(proposta)* | Cloud Scheduler e Cloud Tasks autenticam no `worker` com OIDC (`sa-tasks-invoker`). Outros segredos de plataforma no Secret Manager ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |

## Agente e canal

| UI | Legado | Novo | Nota |
|---|---|---|---|
| Meu Agente | `agent_configs` | `agent_policies` (PRD `agent_policy`) + `agent_personas` *(proposta)* + configuração da clínica | Hoje o prompt real vive no nó `AI Agent1` do workflow n8n; "Meu Agente" não o alimenta. No novo, policy (o que pode fazer) e persona (nome, tom, textos) são configuração versionada com `policy_version` |
| Nome do agente | `agent_configs.agent_name` | campo da persona | Cada clínica escolhe. Exemplos em produção: Iara e Teresa |
| Horário do agente | `ai_booking_hours`, `business_hours`, `online_hours` | `availability_policies` + regras de booking da policy | |
| Pode agendar sozinho | variação de prompt por clínica | `allowed_actions` da policy | "`ai_can_schedule` como configuração" estava em avaliação no Glow Hub |
| Número de WhatsApp | `whatsapp_instances` | `channel_accounts` *(proposta)* | Token sai do texto puro para `credential_ref` cifrado com KMS *(proposta, [ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md))* |
| Templates | `message_templates` | `message_templates` *(proposta)* | Templates aprovados pela Meta. Usados pelo Channel Gateway |
| (ferramentas do agente) | `consultar_horarios`, `Agendar Avaliação (Meet)`, `salvar_nome`, `mover_pipeline`, `classificar_conversa`, `passar_humano` | tools tipadas (PRD 6.4): `get_availability`, `book_appointment`, etc. | Executadas só via `PolicyDecisionService` |

## Atendimento

| UI | Legado | Novo | Nota |
|---|---|---|---|
| Conversa | `conversations` (uma por telefone) | `conversations` | Estados novos: `open`, `understanding`, `action_pending`, `active`, `resolved`, `waiting_human`, `suspended_opt_out`, `failed_safe` |
| Status da conversa | `conversations.status` (`em_andamento`, `agendado`, `sem_interesse`, `perdido`, `descartado`) | dividido entre `conversations.state` e `opportunities.state` | O legado mistura atendimento e funil num campo só |
| Mensagem | `messages` | `messages` | Estados: `received`, `processing`, `sent`, `delivered`, `read`, `failed`. PRD SYS-CH-07 + `read` por paridade (INB-13) |
| Não lidas | `conversation_reads` | `conversation_reads` *(proposta)* | Não lidas por usuário |
| Etiquetas | `conversations.tags` | `conversations.tags` *(proposta)* | Inclui grupos fora do funil: `fornecedor`, `recrutamento`, `prospeccao`, `teste` |
| Handoff | `conversations.ai_paused = true` | `handoffs` (`reason_code`, `status`, `assigned_user_id`) + `conversations.ai_mode` (`auto`, `paused`, `handoff`) *(proposta)* | Conversa passada do agente para uma pessoa. No legado é um booleano |
| Janela de 24h | `conversations.window_expires_at` | regra do Channel Gateway (SYS-CH-04) | Período em que a Meta permite texto livre após a última mensagem do cliente. Fora dela, só template aprovado |
| Copilot | edge function `suggest-reply` | modo `suggest` do agent runtime *(proposta)* | Sugestão de resposta para o atendente. Sem requisito explícito no PRD (1.1 prevê `sales_agent` sugerindo respostas); o modo copilot no inbox da equipe não está especificado |
| Buffer de mensagens | Redis no n8n (espera de alguns segundos) | *(proposta, ver [Agent runtime](../03-arquitetura/agent-runtime.md))* | Agrupa mensagens em sequência antes de responder |
| Anti-loop | freio na `inbox-ingest`, `bot_loop_detected` | budget por conversa (SYS-AI-08) | Contra conversa infinita com outro robô |

## Clientes, agenda e CRM

| UI | Legado | Novo | Nota |
|---|---|---|---|
| Cliente | `patients` | `contacts` + `contact_channel_identities` | Telefone deixa de ser identificador primário. CPF e RG do legado: ver [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) |
| Especialista | `doctors`, `schedules` | `professionals`, `availability_policies` | |
| Procedimento / duração | `procedure_durations` | `services` (`duration_min`, buffers), `service_professionals` | |
| Agendamento | `appointments` (`agendado`, `confirmado`, `cancelado`, `concluido`) | `appointments` + `appointment_intents` | Estados novos em PRD 4.3, incluindo `needs_reconciliation`. `concluido` não equivale a `attended` |
| (legado) | `pending_appointments` | sem equivalente | Legado do fluxo original |
| Google Agenda | webhook n8n por clínica (`calendar_sync_webhook_url`) | `calendar_connections`, `calendar_mappings`, `CalendarProvider` | OAuth passa a ser da plataforma |
| Próximas 24 horas (D-1) | `operator_tasks` | `staff_tasks` *(proposta)* | Tarefas da equipe para confirmar consultas |
| Nudge de reengajamento (lead) | `send-nudges` (pg_cron, a cada 15 min) | `scheduled_jobs` | Texto livre dentro da janela de 24h. Paridade (ROT-01). O painel chama de "lembrete" |
| Follow-up por template | `send-followups` (pg_cron, diário) | `scheduled_jobs` | Paridade (ROT-02) |
| Tarefa D-1 da equipe | `create-reminder-tasks` (pg_cron, de hora em hora) | `staff_tasks` *(proposta)* | Paridade. Gera as tarefas de "Próximas 24 horas" |
| Lembrete de consulta ao paciente | não existe (confirmação manual no D-1) | `scheduled_jobs` (SYS-AUT-01/02) | Novo, fora da paridade. Fase depende da D6 da [Revisão do PRD](../02-requisitos/revisao-do-prd.md#decisões-pendentes-do-dono-do-produto) |
| Funil | `pipelines`, `pipeline_stages` | `pipelines`, `pipeline_stages` *(proposta)* | Até 3 funis por clínica hoje. Cada estágio mapeia para um ou mais `opportunities.state` do PRD ([Dados e tenancy](../03-arquitetura/dados-e-tenancy.md)) |
| Oportunidade | `opportunities` (movida por triggers) | `opportunities` | Estados: `new`, `engaged`, `scheduling`, `booked`, `confirmed`, `attended`, `lost`, `no_show`, `cancelled`, `needs_human` |
| Origem do lead | `conversations.lead_source` (`anuncio_meta`, `site_google`, `organico`, `contato_ativo`), `ctwa_clid` | `lead_sources`, `attribution_touches` | Sem origem observada, fica `unknown` |
| Comparecimento | marco "compareceu" em `vw_lead_marcos` | `attended` / `no_show` com `attendance_source` | Só com fonte confiável |
| Relacionamento (aniversários, reativação) | `patients`, `appointments` | `contacts`, `appointments` | Reativação é `Paridade*` (REL-03), aniversários `Pós-cutover` (REL-01). Ver [Matriz de paridade](../02-requisitos/matriz-de-paridade.md) |
| Indicações, Sugestões, NPS | `referrals`, `suggestions`, `nps_responses` | *(a definir)* | Fora do PRD, `Pós-cutover` (BIL-06, FDB-01, REL-02). NPS depende da D5 |

## Marketing

| UI | Legado | Novo | Nota |
|---|---|---|---|
| Gestão de Tráfego | `ads_accounts`, `ads_config` | `ad_account_connections`, `budget_policies` | |
| Métricas de anúncio | `ads_metrics_daily` | `campaign_metric_snapshots` | Gasto da plataforma é estimativa externa, com timestamp |
| Sugestões de tráfego | `ads_suggestions` | `optimization_proposals` | |
| Log de decisões | `ads_decisions_log` | `campaign_approvals`, `audit_logs` | |
| Autopilot de tráfego | `autopilot_enabled` | níveis L0 a L4 (PRD 9.2) | L4 é proibido |
| Conversões Meta | `send-meta-conversion`, `agent_configs.meta_capi_token` | *(a definir)* | Envio de eventos à Meta precisa ser revisto à luz da invariante 3. Ver [Revisão do PRD](../02-requisitos/revisao-do-prd.md) |

## Conceitos técnicos

| Termo | Significado |
|---|---|
| Tenant | Organização cliente. Todo recurso pertence a exatamente um tenant |
| Intent (de conversa) | Intenção classificada da mensagem: FAQ, agendar, cancelar, remarcar, confirmar, humano, opt-out, clínica/sensível, desconhecida (SYS-AI-01) |
| Intent (de agendamento) | Registro em `appointment_intents`: pedido de reserva, remarcação ou cancelamento persistido antes de chamar o provider. Mesmo nome, coisa diferente da intent de conversa |
| Policy | Regras determinísticas do que o agente pode fazer, versionadas (`policy_version`). Políticas globais prevalecem sobre as do tenant |
| Persona | Nome, tom e textos do agente por clínica *(proposta)*. Substitui o prompt editado à mão no n8n |
| `PolicyDecisionService` | Componente que autoriza ou nega cada tool call, independente do modelo |
| Tool | Ação tipada que o agente pode propor (consultar horários, reservar, handoff). Execução determinística |
| Sandbox | Modo de simulação: não envia mensagem nem cria reserva ou anúncio reais |
| Kill switch | Pausa de canal, agente ou tenant. Novo inbound vira handoff |
| Outbox | Tabela onde eventos são gravados na mesma transação da mudança de negócio. Um processo separado entrega depois (Cloud Tasks *(proposta)*). Ver [ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md) |
| `provider_event_dedup` | Dedup de eventos recebidos de providers por `(provider, channel_account_id, provider_event_id)`; no WhatsApp, o id do evento é o `wamid`. Status de entrega é aplicado de forma monotônica por `(provider_message_id, status)`, sem rebaixar. Outros webhooks (Google, Meta Ads) deduplicam pela chave do próprio provider |
| `consumer_dedup` | Registro `(consumer, event_id)` de eventos já processados por cada consumidor do outbox. Deduplica o efeito. É o `inbox_dedup` do PRD 5.3, renomeado ([dados e tenancy](../03-arquitetura/dados-e-tenancy.md)) |
| `scheduled_jobs` | Jobs com data marcada (nudges, follow-ups), varridos por um sweeper |
| Idempotency key | Chave que garante que repetir a mesma operação não duplica o efeito |
| `needs_reconciliation` | Estado de agendamento quando o provider não respondeu de forma inequívoca. O paciente não ouve "agendado" |
| `CalendarProvider` | Contrato de agenda. Google Calendar é a primeira implementação. Ver [ADR 0014](../adr/0014-calendar-provider-google.md) |
| `credential_ref` | Referência a credencial cifrada (envelope com Cloud KMS *(proposta, ADR 0011)*), em vez do token em texto puro |
| `domain_events` | Journal auditável de mudanças selecionadas. Não é event sourcing completo |
| Projeção | Tabela derivada e reconstruível (ex.: `appointment_funnel_daily`) |
| Opt-out | Pedido do contato para não receber mensagens. Cancela jobs futuros |
| WABA | WhatsApp Business Account. Hoje cada clínica tem app Meta e WABA próprios |
| Tech Provider / Embedded Signup | Modelo da Meta em que a própria clínica conecta o número pela plataforma. Ver [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md) |
| CAPI | Meta Conversions API |
| `ctwa_clid` | Identificador de clique em anúncio click-to-WhatsApp |
| Cutover | Troca de uma clínica do sistema legado para o novo. Ver [Cutover por clínica](../05-migracao/cutover-por-clinica.md) |
| Paridade | Conjunto de funções do legado que o sistema novo precisa cobrir antes do cutover |

## Nomes

| Nome | Uso |
|---|---|
| Glow Hub | Marca comercial atual. Só em UI e docs de produto |
| `autosales` | Codinome no código e na infra |
| Clinic Autopilot | Título antigo do PRD |
| Clara Atende | Produto de origem do Glow Hub (white-label). Explica `patients` e `doctors` |
| Iara, Teresa | Agentes das duas clínicas em produção. Prompts no repositório privado glow-hub-docs (docs/04-agentes/) |
