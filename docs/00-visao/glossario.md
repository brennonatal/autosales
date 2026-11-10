# Glossário

Termos do produto novo (`autosales`) e, ao lado, o nome correspondente na v0 (Glow Hub).

Os termos do produto novo vêm do [Catálogo de features](../02-requisitos/catalogo-de-features.md), de [UX e interface](../03-arquitetura/ux-e-interface.md) (rótulos) e do [Modelo de dados](../03-arquitetura/modelo-de-dados.md) (entidades e estados). Em diferença de rótulo, vale UX e interface. Em diferença de nome técnico, vale o Modelo de dados. A coluna da v0 serve para ler a fonte da importação e as lições. Não é referência de desenho ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)).

Convenções:

- **Termo**: rótulo na interface nova (proposta). "(interno)" quando não aparece na interface.
- **Modelo novo**: tabela, coluna ou enum do [Modelo de dados](../03-arquitetura/modelo-de-dados.md), ou seção do release em [Configurações](../03-arquitetura/configuracoes.md). Tudo nesta coluna é proposta, salvo o que vem do PRD (seções 4 a 6).
- **v0 (importação)**: tabela, campo ou mecanismo da v0 (repositório privado `glow-hub-docs`, `docs/02-arquitetura/banco-de-dados.md`, e [Dados atuais](../01-estado-atual/dados-atuais.md)). "—" quando a v0 não tem.
- O mapeamento campo a campo fica em [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md) (dados transacionais) e em [Configurações, importação da v0](../03-arquitetura/configuracoes.md#importação-da-v0) (configuração).

## Conta e acesso

| Termo | Modelo novo | v0 (importação) | Nota |
|---|---|---|---|
| Clínica | `tenants` (organização) + `locations`; perfil na seção `clinic` do release | `clinics` | Não há tabela `clinics` no novo ([Modelo de dados](../03-arquitetura/modelo-de-dados.md#tenants)) |
| (interno) | `tenant_id` | `clinic_id` | Chave de isolamento. RLS com `SELECT set_config('app.tenant_id', :tenant_id, true)` no início de cada transação (escopo da transação, com bind) + filtro no backend ([Dados e tenancy](../03-arquitetura/dados-e-tenancy.md#rls), [ADR 0007](../adr/0007-cloud-sql-postgres-e-rls.md)) |
| Unidade | `locations`; horário em `locations[].opening_hours` | `clinics.city`, `agent_configs.business_hours` | Uma unidade por padrão. A v0 não tem cadastro de unidades: na clínica B (presencial por unidade, AGD-15) a operação cadastra as unidades a partir do briefing e do prompt durante a importação |
| Equipe | `users` + `memberships` | `profiles` | Papéis: `owner`, `staff`, `read_only` |
| Convite | `invitations` | `clinic_invites` | |
| Acesso de suporte | `platform_roles` + `support_grants` | `admin_users`, `is_admin()` | Papel `platform_support_scoped` do PRD 10.1. Concessão temporária por tenant, com motivo, expiração e auditoria. Sem acesso irrestrito a conteúdo de saúde ([Dados e tenancy](../03-arquitetura/dados-e-tenancy.md#acesso-de-plataforma)) |
| Plano | `plans`, `plan_entitlements`, `subscriptions` (`plan_id`, `status`) | `clinics.plan` | Preços: repositório privado `glow-hub-docs`, `docs/01-produto/planos-e-marca.md` |
| Uso | `usage_records` | — | |
| Cortesia | `subscriptions.billing_mode = 'courtesy'`, `courtesy_reason` | `clinics.is_courtesy`, `courtesy_reason` | Fora das métricas de receita |
| Indicações | `referral_codes`, `tenant_referrals` | `referrals` | |
| Sugestões para a plataforma | `product_feedback` | `suggestions` | |
| (interno) | Sem equivalente | `app_config` (`cron_key`) | Cloud Scheduler e Cloud Tasks autenticam no `worker` com OIDC. Segredos de plataforma no Secret Manager ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |

## Agente e configuração

| Termo | Modelo novo | v0 (importação) | Nota |
|---|---|---|---|
| Agente (área) | Seções `agent.persona`, `agent.policy`, `knowledge` e `handoff` do release (`config_drafts`, `config_releases`) | `agent_configs` e o prompt no workflow n8n | Na v0 a tela de configuração não alimenta o prompt real. Prompts não são convertidos por máquina ([Configurações](../03-arquitetura/configuracoes.md#importação-da-v0)) |
| Rascunho, Publicar, Versões | `config_drafts`, `config_releases`, `config_deployments` | — | `policy_version` = (`config_release_id`, `platform_bundle_version`) + `effective_hash`, gravado em cada decisão ([Configurações](../03-arquitetura/configuracoes.md#policy_version-em-cada-decisão)) |
| Persona | `agent.persona` (nome, tom, idioma, saudação) | `agent_configs.agent_name`, `agent_tone` | Cada clínica escolhe nome e tom |
| Regras de ação | `agent.policy` (`enabled_actions`, `collect_fields`) | Variação de prompt por clínica, `info_to_collect` | |
| Conhecimento | `knowledge` | `agent_configs.additional_instructions` (triagem manual) | Sem base de conhecimento por upload |
| Disponibilidade | `professionals[].weekly_availability`, `scheduling.agent_booking_hours`, `scheduling.online_hours` | `schedules`, `ai_booking_hours`, `online_hours` | Horário da unidade é o teto de toda disponibilidade |
| Exceção de agenda | `availability_exceptions` | — | Bloqueio, férias, feriado. Vale na hora |
| Simulador | `sandbox_sessions`, `sandbox_messages` | — | Não envia mensagem nem cria reserva real |
| Pausar agente | `conversations.ai_mode = 'paused'`; `kill_switches` | `conversations.ai_paused` (só por conversa) | Pausa por conversa: `ai_mode`. Kill switch por clínica, canal, campanha ou global (`kill_switches.scope`), por alvo (`target`: `agent`, `automations`, `all_outbound`, `marketing`) |
| Conexões: WhatsApp | `channel_accounts` + `integration_credentials` (`credential_ref`) | `whatsapp_instances` | Token em texto puro na v0. No novo, cifrado com KMS ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)); token novo no cutover |
| Templates | `message_templates`; finalidade em `channels.template_bindings` | `message_templates` | Nome vem da Meta. Importado pela sincronização, não linha a linha |
| (ferramentas do agente) | Tools tipadas do PRD 6.4 (`get_availability`, `book_appointment` etc.), registradas em `tool_calls` | Ferramentas do workflow n8n (`consultar_horarios`, `salvar_nome`, `mover_pipeline`, `passar_humano` e outras) | Executadas só via `PolicyDecisionService`. Não há dado a importar |

## Atendimento

| Termo | Modelo novo | v0 (importação) | Nota |
|---|---|---|---|
| Conversa | `conversations` (`state`, `ai_mode`) | `conversations` (uma por telefone) | Estados: enum `conversation_state` em `conversations.state` ([Modelo de dados](../03-arquitetura/modelo-de-dados.md#conversa)) |
| Estado da conversa | `conversations.state` (enum `conversation_state`) + `ai_mode`; desfecho em `opportunities.state` | `conversations.status` (valores em português) | A v0 mistura atendimento e funil num campo só. O ETL separa |
| Mensagem | `messages` (metadado) + `message_contents` (texto) | `messages` | Só outbound tem estado: `messages.send_state` e `messages.delivery_state` (monotônico) ([valores](../03-arquitetura/modelo-de-dados.md#canais-e-mensagens)). Inbound não tem estado: o turno do agente o consome via `turn_id` |
| Não lidas | `conversation_read_cursors` | `conversation_reads` | Por usuário |
| Etiquetas | `tags` + `contact_tags` | `conversations.tags` | Etiqueta é do contato. Não-paciente e teste viram `contacts.contact_type`. Etiquetas automáticas de status viram estado |
| Aguardando equipe, Com {nome} | `handoffs` (`reason_code`, `status`, `assigned_user_id`) + `conversations.ai_mode = 'handoff'` | `conversations.ai_paused = true` | Histórico de ciclos append-only. A v0 tem só um booleano |
| Janela de 24h | Regra do Channel Gateway (SYS-CH-04) | `conversations.window_expires_at` | Período em que a Meta permite texto livre após a última mensagem do contato. Fora dela, só template aprovado |
| Sugestão de resposta | `reply_suggestions`; modo `suggest` do agent runtime | Edge function `suggest-reply` ("copilot") | |
| (agrupamento de mensagens) | `agent.policy.inbound_debounce_s` no agent runtime | Redis + espera no workflow n8n | Agrupa mensagens em sequência antes de responder |
| Possível robô | Budget por conversa (SYS-AI-08); `handoffs.reason_code = automated_sender_loop` | Freio na `inbox-ingest`, `bot_loop_detected` | |
| Hoje (fila de trabalho) | `work_items` | `operator_tasks` (tarefas D-1) | Fila única do que pede ação humana (F-ATD-16). Tarefas abertas da v0 não são importadas: o sistema gera |

## Contatos, agenda e CRM

| Termo | Modelo novo | v0 (importação) | Nota |
|---|---|---|---|
| Contato | `contacts` + `contact_channel_identities` | `patients` | Telefone deixa de ser identificador primário. CPF e RG: [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md). Campos opcionais dependem da D1 |
| Nota | `notes` (sujeito: contato, agendamento ou oportunidade) | Observações do paciente | |
| Profissional | `professionals` | `doctors` | |
| Serviço | `services`; duração e intervalos em `services[]` do release | `procedure_durations`, `agent_configs.services` | Buffers não existem na v0 |
| Agendamento | `appointments` + `appointment_intents` | `appointments` (status em português) | `appointment_status` do PRD 4.3, com `needs_reconciliation`. `concluido` da v0 vira `attended` com `attendance_source = manual_verified`, pendente do critério do PRD 5.4 ([Mapeamento](../05-migracao/mapeamento-de-dados.md#appointmentsstatus)) |
| Horário verificado | `verified_slots` | — | |
| (legado) | Sem destino | `pending_appointments` | Perda documentada |
| Conexões: Google Agenda | `calendar_connections`, `calendar_mappings`, `CalendarProvider` | Webhook n8n por clínica | OAuth da plataforma, novo no cutover |
| Presença confirmada | `appointments.attendance_confirmed_at`; `opportunities.state = 'attendance_confirmed'` | Status "confirmado" do agendamento | Selo separado do estado da reserva |
| Compareceu, Faltou | `appointments.status` `attended`, `no_show` + `attendance_source` | `appointments.status = 'concluido'` | Só com fonte confiável. `vw_lead_marcos` serve só para validar a importação |
| Funil, etapa | `funnels`, `funnel_stages` (`canonical_state`) | `pipelines`, `pipeline_stages` (até 3 funis, limite só na tela) | Cada etapa mapeia para um estado canônico ([Modelo de dados](../03-arquitetura/modelo-de-dados.md#funnels-e-funnel_stages)) |
| Oportunidade | `opportunities` (`opportunity_state`) | `opportunities` (movida por triggers) | Estados: `new`, `engaged`, `qualified`, `scheduling`, `booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`, `won`, `lost` ([Modelo de dados](../03-arquitetura/modelo-de-dados.md#oportunidade)) |
| Origem | `attribution_touches` (enum `touch_source`); `opportunities.origin_touch_id` | `conversations.lead_source`, `ctwa_clid` | Sem origem observada: `unknown`, exibido como "Desconhecido" |
| Reengajamento na janela | `automations.reengagement_in_window`; `scheduled_jobs` | `send-nudges` (pg_cron) | F-AUT-01. O painel da v0 chama de "lembrete" |
| Reengajamento fora da janela | `automations.reengagement_after_window`; `scheduled_jobs` | `send-followups` (pg_cron) | F-AUT-02, por template |
| Lembrete de consulta | `scheduled_jobs` (SYS-AUT-01/02) | — (confirmação manual no D-1) | Novo. Fase depende da D6 da [Revisão do PRD](../02-requisitos/revisao-do-prd.md#decisões-pendentes-do-dono-do-produto) |
| Aniversários, reativação | Segmentos de Contatos + `automations` | `patients`, `appointments` | F-AUT-07 (D1), F-AUT-08 |
| Pesquisa de satisfação | `survey_responses` | `nps_responses` | F-AUT-09, D5 |

## Marketing

| Termo | Modelo novo | v0 (importação) | Nota |
|---|---|---|---|
| Conexões: Meta Ads | `ad_account_connections` | `ads_accounts` | P1 |
| Limites de verba | `marketing.budget` no release; `budget_cap_reductions` | `ads_config` | |
| Nível de autonomia | `marketing.autonomy_level` (L0 a L3, PRD 9.2) | `ads_config.autopilot_enabled` | L4 é proibido. Importado como L0 |
| Métricas | `campaign_metric_snapshots` | `ads_metrics_daily` | Gasto da plataforma é estimativa externa, com hora da sincronização |
| Sugestões | `optimization_proposals` | `ads_suggestions` | |
| Aprovação | `campaign_approvals`, `audit_logs` | `ads_decisions_log` | |
| Briefing, Campanha | `campaign_briefs`, `campaign_brief_revisions`, `campaigns` | — | P1 |
| Envio de conversões | `conversion_api_connections`, `conversion_events` | `send-meta-conversion`, `agent_configs.meta_capi_token` | Existe só se a D2 mantiver. Token da v0 não é copiado |

## Conceitos técnicos

| Termo | Significado |
|---|---|
| v0 | O Glow Hub em produção. Piso de features, fonte de lições e fonte de dados da importação ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)) |
| Piso de features | Toda capacidade que as clínicas usam na v0 existe no novo. Paridade de capacidade, não de tela, rota, nome, schema ou comportamento. Lista em [Catálogo de features, checagem de piso](../02-requisitos/catalogo-de-features.md#checagem-de-piso) |
| Paridade | Mesmo que piso de features, lido por linha da [Matriz de paridade](../02-requisitos/matriz-de-paridade.md). Condição para o cutover de uma clínica |
| Importação | ETL que lê a v0 e grava no modelo novo. O modelo não se adapta à v0; o que não tem destino vai para o relatório de perdas (`migration.losses`) |
| Tenant | Organização cliente. Todo recurso pertence a exatamente um tenant |
| Release de configuração | Documento versionado com tudo o que o agente e as automações usam. Rascunho, validação, publicação e volta a uma versão anterior ([Configurações](../03-arquitetura/configuracoes.md)) |
| Intent (de conversa) | Intenção classificada da mensagem: FAQ, agendar, cancelar, remarcar, confirmar, humano, opt-out, clínica/sensível, desconhecida (SYS-AI-01) |
| Intent (de agendamento) | Registro em `appointment_intents`: pedido de reserva, remarcação ou cancelamento persistido antes de chamar o provider. Mesmo nome, coisa diferente da intent de conversa |
| Policy | Regras determinísticas do que o agente pode fazer, na seção `agent.policy` do release. Cada decisão grava o `policy_version` ([Configurações](../03-arquitetura/configuracoes.md#policy_version-em-cada-decisão)). Políticas globais prevalecem sobre as do tenant |
| Persona | Nome, tom e textos do agente por clínica, na seção `agent.persona` do release |
| `PolicyDecisionService` | Componente que autoriza ou nega cada tool call, independente do modelo |
| Tool | Ação tipada que o agente pode propor (consultar horários, reservar, handoff). Execução determinística |
| Sandbox | Modo de simulação: não envia mensagem nem cria reserva ou anúncio reais. Na interface, "Simulador" |
| Kill switch | Pausa por escopo (`global`, `tenant`, `channel_account`, `campaign`) e alvo (`agent`, `automations`, `all_outbound`, `marketing`). Novo inbound vira handoff. Pausa de uma conversa é `conversations.ai_mode`, não kill switch |
| Outbox | Tabela onde eventos são gravados na mesma transação da mudança de negócio. Um processo separado entrega depois via Cloud Tasks ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| `provider_event_dedup` | Dedup de eventos recebidos de providers por `(provider, channel_account_id, provider_event_id)`; no WhatsApp, o id do evento é o `wamid`. Status de entrega é aplicado de forma monotônica, sem rebaixar |
| `consumer_dedup` | Registro `(consumer, event_id)` de eventos já processados por cada consumidor do outbox. É o `inbox_dedup` do PRD 5.2, renomeado |
| `scheduled_jobs` | Jobs com data marcada (reengajamento, lembretes), varridos por um sweeper |
| Idempotency key | Chave que garante que repetir a mesma operação não duplica o efeito |
| `needs_reconciliation` | Estado de agendamento quando o provider não respondeu de forma inequívoca. O paciente não ouve "agendado". Na interface, "Precisa de conferência" |
| `CalendarProvider` | Contrato de agenda. Google Calendar é a primeira implementação ([ADR 0014](../adr/0014-calendar-provider-google.md)) |
| `credential_ref` | Referência a credencial cifrada em `integration_credentials` (envelope com Cloud KMS, [ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |
| `domain_events` | Journal auditável de mudanças selecionadas. Não é event sourcing completo |
| Memória curta | Tabela `agent_memory` do módulo Agente: JSON com etapa, nome informado, slots ofertados e resumo ([Modelo de dados](../03-arquitetura/modelo-de-dados.md#agent_memory)). Não confundir com o enum `conversation_state`, que é o estado da conversa |
| Projeção | Tabela derivada e reconstruível (ex.: `appointment_funnel_daily`) |
| Opt-out | Pedido do contato para não receber mensagens. Cancela jobs futuros |
| WABA | WhatsApp Business Account. Na v0 cada clínica tem app Meta e WABA próprios |
| Tech Provider / Embedded Signup | Modelo da Meta em que a própria clínica conecta o número pela plataforma ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| CAPI | Meta Conversions API |
| `ctwa_clid` | Identificador de clique em anúncio click-to-WhatsApp |
| Cutover | Troca de uma clínica da v0 para a plataforma nova, por importação ([Cutover por clínica](../05-migracao/cutover-por-clinica.md)) |

## Nomes

| Nome | Uso |
|---|---|
| Marca do produto novo | Em aberto (decisão do dono do produto). Até lá, docs usam "plataforma nova" ou `autosales` |
| Glow Hub | Marca da v0. Não é, por padrão, a marca do produto novo |
| `autosales` | Codinome no código e na infra ([ADR 0005](../adr/0005-codinome-neutro.md)) |
| Clinic Autopilot | Título antigo do PRD. Não usar |
| Clara Atende | Produto de origem da v0 (white-label). Explica `patients` e `doctors` na v0; esses nomes não passam para o modelo novo |
| Agentes das clínicas da v0 | Nome e prompt de cada um ficam no repositório privado `glow-hub-docs` (`docs/04-agentes/`) |
