# Glossário

Termos do produto novo (`autosales`) e, ao lado, o nome correspondente na v0 (Glow Hub).

Os termos do produto novo vêm do [Catálogo de features](../02-requisitos/catalogo-de-features.md), de [UX e interface](../03-arquitetura/ux-e-interface.md) (rótulos) e do [Modelo de dados](../03-arquitetura/modelo-de-dados.md) (entidades e estados). Em diferença de rótulo, vale UX e interface. Em diferença de nome técnico, vale o Modelo de dados. A coluna da v0 serve para ler as lições e como a v0 resolvia cada coisa. Não é referência de desenho nem fonte de dados: não há migração da v0 ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md)).

Convenções:

- **Termo**: rótulo na interface nova (base oficial aceita no ACE-06). "(interno)" quando não aparece na interface.
- **Modelo novo**: tabela, coluna ou enum do [Modelo de dados](../03-arquitetura/modelo-de-dados.md) (aceito como fonte do schema no ACE-03), ou seção do release em [Configurações](../03-arquitetura/configuracoes.md) (modelo aceito no ACE-05).
- **v0 (referência)**: tabela, campo ou mecanismo da v0 (repositório privado `glow-hub-docs`, `docs/02-arquitetura/banco-de-dados.md`, e [Dados atuais](../01-estado-atual/dados-atuais.md)). "—" quando a v0 não tem.

## Conta e acesso

| Termo | Modelo novo | v0 (referência) | Nota |
|---|---|---|---|
| Clínica | `tenants` (organização) + `locations`; perfil na seção `clinic` do release | `clinics` | Não há tabela `clinics` no novo ([Modelo de dados](../03-arquitetura/modelo-de-dados/identity-e-tenancy.md#tenants)) |
| (interno) | `tenant_id` | `clinic_id` | Chave de isolamento. RLS com `SELECT set_config('app.tenant_id', :tenant_id, true)` no início de cada transação (escopo da transação, com bind) + filtro no backend ([Dados e tenancy](../03-arquitetura/dados-e-tenancy.md#rls), [ADR 0007](../adr/0007-cloud-sql-postgres-e-rls.md)) |
| Unidade | `locations`; horário em `locations[].opening_hours` | `clinics.city`, `agent_configs.business_hours` | Uma unidade por padrão. A v0 não tem cadastro de unidades: o atendimento presencial por unidade fica só no prompt e na agenda. Fase: P0 lançamento, salvo VER-55 (DEC-46) |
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

| Termo | Modelo novo | v0 (referência) | Nota |
|---|---|---|---|
| Agente (área) | Seções `agent.persona`, `agent.policy`, `knowledge` e `handoff` do release (`config_drafts`, `config_releases`) | `agent_configs` e o prompt no workflow n8n | Na v0 a tela de configuração não alimenta o prompt real |
| Rascunho, Publicar, Versões | `config_drafts`, `config_releases`, `config_deployments` | — | `policy_version` = (`config_release_id`, `platform_bundle_version`) + `effective_hash`, gravado em cada decisão ([Configurações](../03-arquitetura/configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão)) |
| Persona | `agent.persona` (nome, tom, idioma, saudação) | `agent_configs.agent_name`, `agent_tone` | Cada clínica escolhe nome e tom |
| Regras de ação | `agent.policy` (`enabled_actions`, `collect_fields`) | Variação de prompt por clínica, `info_to_collect` | |
| Conhecimento | `knowledge` | `agent_configs.additional_instructions` (triagem manual) | Sem base de conhecimento por upload |
| Disponibilidade | `professionals[].weekly_availability`, `scheduling.agent_booking_hours`, `scheduling.online_hours` | `schedules`, `ai_booking_hours`, `online_hours` | Horário da unidade é o teto de toda disponibilidade |
| Exceção de agenda | `availability_exceptions` | — | Feriado ou fechamento da clínica ou de uma unidade. Vale na hora. Férias e bloqueios de profissional são eventos na agenda Google (DEC-18) |
| Simulador | `sandbox_sessions`, `sandbox_messages` | — | Não envia mensagem nem cria reserva real |
| Pausar agente | `conversations.ai_mode = 'paused'`; `kill_switches` | `conversations.ai_paused` (só por conversa) | Pausa por conversa: `ai_mode`. Kill switch por clínica, canal, campanha ou global (`kill_switches.scope`), por alvo (`target`: `agent`, `automations`, `all_outbound`, `marketing`) |
| Conexões: WhatsApp | `channel_accounts` + `integration_credentials` (`credential_ref`) | `whatsapp_instances` | Token em texto puro na v0. No novo, cifrado com KMS ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |
| Templates | `message_templates`; finalidade em `channels.template_bindings` | `message_templates` | Nome vem da Meta, lido pela sincronização com a Meta |
| (ferramentas do agente) | Tools tipadas do PRD 6.4 (`get_availability`, `book_appointment` etc.), registradas em `tool_calls` | Ferramentas do workflow n8n (`consultar_horarios`, `salvar_nome`, `mover_pipeline`, `passar_humano` e outras) | Executadas só via `PolicyDecisionService` |
| Voz do agente | Seção `agent.voice` do release; vozes prontas no `platform_bundle`; clones em `voice_clones` | — | Proposta ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)). Vale para nota de voz e ligação |
| Voz pronta | `agent.voice.voice_ref = preset:<key>` | — | Criada pela plataforma, a mesma para todas as clínicas |
| Clone de voz | `voice_clones` e `voice_clone_consents` (`voice_ref = clone:<id>`) | — | Só a própria voz de alguém da equipe, com consentimento revogável |

## Atendimento

| Termo | Modelo novo | v0 (referência) | Nota |
|---|---|---|---|
| Conversa | `conversations` (`state`, `ai_mode`) | `conversations` (uma por telefone) | Estados: enum `conversation_state` em `conversations.state` ([Modelo de dados](../03-arquitetura/modelo-de-dados/estados-e-enums.md#conversa)) |
| Estado da conversa | `conversations.state` (enum `conversation_state`) + `ai_mode`; desfecho em `opportunities.state` | `conversations.status` (valores em português) | A v0 mistura atendimento e funil num campo só. No novo são separados |
| Mensagem | `messages` (metadado) + `message_contents` (texto) | `messages` | Só outbound tem estado: `messages.send_state` e `messages.delivery_state` (monotônico) ([valores](../03-arquitetura/modelo-de-dados/estados-e-enums.md#canais-e-mensagens)). Inbound não tem estado: o turno do agente o consome via `turn_id` |
| Não lidas | `conversation_read_cursors` | `conversation_reads` | Por usuário |
| Etiquetas | `tags` + `contact_tags` | `conversations.tags` | Etiqueta é do contato. Não-paciente e teste viram `contacts.contact_type`. Etiquetas automáticas de status viram estado |
| Aguardando equipe, Com {nome} | `handoffs` (`reason_code`, `status`, `assigned_user_id`) + `conversations.ai_mode = 'handoff'` | `conversations.ai_paused = true` | Histórico de ciclos append-only. A v0 tem só um booleano |
| Janela de 24h | Regra do Channel Gateway (SYS-CH-04) | `conversations.window_expires_at` | Período em que a Meta permite texto livre após a última mensagem do contato. Fora dela, só template aprovado |
| Sugestão de resposta | `reply_suggestions`; modo `suggest` do agent runtime | Edge function `suggest-reply` ("copilot") | |
| (agrupamento de mensagens) | `agent.policy.inbound_debounce_s` no agent runtime | Redis + espera no workflow n8n | Agrupa mensagens em sequência antes de responder |
| Possível robô | Budget por conversa (SYS-AI-08); `handoffs.reason_code = automated_sender_loop` | Freio na `inbox-ingest`, `bot_loop_detected` | |
| Hoje (fila de trabalho) | `work_items` | `operator_tasks` (tarefas D-1) | Fila única do que pede ação humana (F-ATD-16) |
| Nota de voz | `messages.content_type = audio`, com o texto falado em `message_contents.body`, enviada com `voice: true` | Áudio gravado pela equipe (F-ATD-06) | O texto é a fonte; o áudio é renderização |
| Ligação | `call_sessions` e mensagem `content_type = call` na conversa | — | Proposta ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)), pelo WhatsApp Calling |
| Permissão de ligação | `call_permissions` | — | Regra da Meta para a empresa ligar (P2) |

## Contatos, agenda e CRM

| Termo | Modelo novo | v0 (referência) | Nota |
|---|---|---|---|
| Contato | `contacts` + `contact_channel_identities` | `patients` | Telefone deixa de ser identificador primário. CPF e RG: [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md). Campo opcional só por clínica, em `privacy.contact_optional_fields`, com base legal (DEC-10) |
| Nota | `notes` (sujeito: contato, agendamento ou oportunidade) | Observações do paciente | |
| Profissional | `professionals` | `doctors` | |
| Serviço | `services`; duração e intervalos em `services[]` do release | `procedure_durations`, `agent_configs.services` | Buffers não existem na v0 |
| Agendamento | `appointments` + `appointment_intents` | `appointments` (status em português) | `appointment_status` do PRD 4.3, com `needs_reconciliation` |
| Horário verificado | `verified_slots` | — | |
| Conexões: Google Agenda | `calendar_connections`, `calendar_mappings`, `CalendarProvider` | Webhook n8n por clínica | OAuth da plataforma, feito pela clínica |
| Presença confirmada | `appointments.attendance_confirmed_at`; `opportunities.state = 'attendance_confirmed'` | Status "confirmado" do agendamento | Selo separado do estado da reserva |
| Compareceu, Faltou | `appointments.status` `attended`, `no_show` + `attendance_source` | `appointments.status = 'concluido'` | Só com fonte confiável |
| Funil, etapa | `funnels`, `funnel_stages` (`canonical_state`) | `pipelines`, `pipeline_stages` (até 3 funis, limite só na tela) | Cada etapa mapeia para um estado canônico ([Modelo de dados](../03-arquitetura/modelo-de-dados/crm.md#funnels-e-funnel_stages)) |
| Oportunidade | `opportunities` (`opportunity_state`) | `opportunities` (movida por triggers) | Estados: `new`, `engaged`, `qualified`, `scheduling`, `booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`, `won`, `lost` ([Modelo de dados](../03-arquitetura/modelo-de-dados/estados-e-enums.md#oportunidade)) |
| Origem | `attribution_touches` (enum `touch_source`); `opportunities.origin_touch_id` | `conversations.lead_source`, `ctwa_clid` | Sem origem observada: `unknown`, exibido como "Desconhecido" |
| Reengajamento na janela | `automations.reengagement_in_window`; `scheduled_jobs` | `send-nudges` (pg_cron) | F-AUT-01. O painel da v0 chama de "lembrete" |
| Reengajamento fora da janela | `automations.reengagement_after_window`; `scheduled_jobs` | `send-followups` (pg_cron) | F-AUT-02, por template |
| Lembrete de consulta | `scheduled_jobs` (SYS-AUT-01/02) | — (confirmação manual no D-1) | Novo. P0 lançamento (PROJ-4), desligado por padrão (DEC-17, 10/11/2026) |
| Aniversários, reativação | Segmentos de Contatos + `automations` | `patients`, `appointments` | F-AUT-07 (data de nascimento como campo opcional, DEC-10), F-AUT-08 |
| Pesquisa de satisfação | `survey_responses` | `nps_responses` | F-AUT-09. P0 lançamento, desligada por padrão (DEC-23, 10/11/2026) |

## Marketing

| Termo | Modelo novo | v0 (referência) | Nota |
|---|---|---|---|
| Conexões: Meta Ads | `ad_account_connections` | `ads_accounts` | P1 |
| Limites de verba | `marketing.budget` no release; `budget_cap_reductions` | `ads_config` | |
| Nível de autonomia | `marketing.autonomy_level` (L0 a L3, PRD 9.2) | `ads_config.autopilot_enabled` | L4 é proibido. Começa em L0 |
| Métricas | `campaign_metric_snapshots` | `ads_metrics_daily` | Gasto da plataforma é estimativa externa, com hora da sincronização |
| Sugestões | `optimization_proposals` | `ads_suggestions` | |
| Aprovação | `campaign_approvals`, `audit_logs` | `ads_decisions_log` | |
| Briefing, Campanha | `campaign_briefs`, `campaign_brief_revisions`, `campaigns` | — | P1 |
| Envio de conversões | `conversion_api_connections`, `conversion_events` | `send-meta-conversion`, `agent_configs.meta_capi_token` | P0 lançamento, opt-in por clínica, desligado por padrão (DEC-13, 10/11/2026). Depende de JUR-11 |
| Estúdio de conteúdo | Módulo `content`: `content_assets`, `content_items`, `generation_jobs`, `content_publications` | — | P3, proposta ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)). Biblioteca de mídia própria, geração de imagem e vídeo, edição de vídeo, posts orgânicos |
| Agente estrategista | Job `strategy_run` do `marketing`; `strategy_runs` | `meta-ads-analyze` (sugestões, sem rotina) | P3, proposta. Propõe plano de campanhas, criativos e posts a partir de agregados; não publica nem gasta |
| Avatar do profissional | `avatar_profiles`, `likeness_consents` | — | P3, proposta. Só a própria pessoa, com consentimento; dado biométrico (JUR-30) |
| Plano de edição | `edit_plan` em `content_item_revisions`: clipes, transições, legenda, trilha, saídas e capa | — | P3, proposta ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)). Documento JSON versionado que descreve a edição do vídeo. O navegador edita o plano; o `worker-media` renderiza. Mudar o plano cria revisão e invalida a aprovação |
| Trilha (sonora) | `content_assets` com `media_type = audio` e declaração de direitos | — | P3, proposta. Música de fundo do vídeo, com volume e redução automática sob a fala (ducking). Só com direito de uso comprovado (SYS-CNT-11); origem em DEC-70, parecer em JUR-33 |
| Proporção (de vídeo) | `content.video.default_aspect_ratios`; saídas do plano de edição | — | P3, proposta. Formato de exportação: 9:16 (Reels e Stories), 1:1 (feed) ou 16:9 (paisagem). Corte central com ponto focal por clipe |
| Custo por minuto aprovado | Todo o custo de geração dividido pelos minutos que a clínica aprovou | — | Métrica do piloto VAL-49 ([ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md)) |

## Conceitos técnicos

| Termo | Significado |
|---|---|
| v0 | O Glow Hub em produção. Referência de capacidades e fonte de lições. Não há migração de dados da v0 ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| Tenant | Organização cliente. Todo recurso pertence a exatamente um tenant |
| Release de configuração | Documento versionado com tudo o que o agente e as automações usam. Rascunho, validação, publicação e volta a uma versão anterior ([Configurações](../03-arquitetura/configuracoes.md)) |
| Modelo de documento | Texto da clínica com variáveis, ligado a um serviço, que vira o PDF enviado ao paciente depois do atendimento (`document_templates[]`, F-DOC-01; [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)) |
| Evolução clínica | Registro do atendimento escrito por quem atendeu, no agendamento. É o prontuário mínimo do P1 (`clinical_notes`, F-DOC-05, DEC-38) |
| Intent (de conversa) | Intenção classificada da mensagem: FAQ, agendar, cancelar, remarcar, confirmar, humano, opt-out, clínica/sensível, desconhecida (SYS-AI-01) |
| Intent (de agendamento) | Registro em `appointment_intents`: pedido de reserva, remarcação ou cancelamento persistido antes de chamar o provider. Mesmo nome, coisa diferente da intent de conversa |
| Policy | Regras determinísticas do que o agente pode fazer, na seção `agent.policy` do release. Cada decisão grava o `policy_version` ([Configurações](../03-arquitetura/configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão)). Políticas globais prevalecem sobre as do tenant |
| Persona | Nome, tom e textos do agente por clínica, na seção `agent.persona` do release |
| `PolicyDecisionService` | Componente que autoriza ou nega cada tool call, independente do modelo |
| Tool | Ação tipada que o agente pode propor (consultar horários, reservar, handoff). Execução determinística |
| Sandbox | Modo de simulação: não envia mensagem nem cria reserva ou anúncio reais. Na interface, "Simulador" |
| Kill switch | Pausa por escopo (`global`, `tenant`, `channel_account`, `campaign`) e alvo (`agent`, `automations`, `all_outbound`, `marketing`; `voice` e `calls`, proposta). Novo inbound vira handoff. Pausa de uma conversa é `conversations.ai_mode`, não kill switch |
| Outbox | Tabela onde eventos são gravados na mesma transação da mudança de negócio. Um processo separado entrega depois via Cloud Tasks ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| `provider_event_dedup` | Dedup de eventos recebidos de providers por `(provider, channel_account_id, provider_event_id)`; no WhatsApp, o id do evento é o `wamid`. Status de entrega é aplicado de forma monotônica, sem rebaixar |
| `consumer_dedup` | Registro `(consumer, event_id)` de eventos já processados por cada consumidor do outbox. É o `inbox_dedup` do PRD 5.2, renomeado |
| `scheduled_jobs` | Jobs com data marcada (reengajamento, lembretes), varridos por um sweeper |
| Idempotency key | Chave que garante que repetir a mesma operação não duplica o efeito |
| `needs_reconciliation` | Estado de agendamento quando o provider não respondeu de forma inequívoca. O paciente não ouve "agendado". Na interface, "Precisa de conferência" |
| `CalendarProvider` | Contrato de agenda. Google Calendar é a primeira implementação ([ADR 0014](../adr/0014-calendar-provider-google.md)) |
| `credential_ref` | Referência a credencial cifrada em `integration_credentials` (envelope com Cloud KMS, [ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |
| `domain_events` | Journal auditável de mudanças selecionadas. Não é event sourcing completo |
| Memória curta | Tabela `agent_memory` do módulo Agente: JSON com etapa, nome informado, slots ofertados e resumo ([Modelo de dados](../03-arquitetura/modelo-de-dados/agente.md#agent_memory)). Não confundir com o enum `conversation_state`, que é o estado da conversa |
| Projeção | Tabela derivada e reconstruível (ex.: `appointment_funnel_daily`) |
| Opt-out | Pedido do contato para não receber mensagens. Cancela jobs futuros |
| WABA | WhatsApp Business Account. Na v0 cada clínica tem app Meta e WABA próprios |
| Tech Provider / Embedded Signup | Modelo da Meta em que a própria clínica conecta o número pela plataforma ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| CAPI | Meta Conversions API |
| `ctwa_clid` | Identificador de clique em anúncio click-to-WhatsApp |
| Clínica piloto | Primeira clínica (estética) na plataforma nova. Entra por onboarding normal, configurada do zero, sem dados da v0 (PROJ-3b, [ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| TTS | Texto em fala. Google Cloud TTS no PROJ-4 e ElevenLabs no PROJ-5 (DEC-56, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) |
| WhatsApp Calling | Ligações de voz pela Cloud API, ligadas por número; a Meta entrega a chamada por SIP ao provider de voz ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)) |
| SIP | Protocolo de sinalização de chamada usado entre a Meta e o provider de voz |
| Custom LLM | Modo do agente de voz em que o provider chama o nosso serviço `voice` a cada fala; cérebro e tools ficam no `autosales` |
| IVC | Instant Voice Clone: clone a partir de 1 a 2 minutos de áudio |

## Nomes

| Nome | Uso |
|---|---|
| Marca do produto novo | Em aberto (decisão do dono do produto). Até lá, docs usam "plataforma nova" ou `autosales` |
| Glow Hub | Marca da v0. Não é reusada no produto novo (DEC-03, 10/11/2026) |
| `autosales` | Codinome no código e na infra ([ADR 0005](../adr/0005-codinome-neutro.md)) |
| Clinic Autopilot | Título antigo do PRD. Não usar |
| Clara Atende | Produto de origem da v0 (white-label). Explica `patients` e `doctors` na v0; esses nomes não passam para o modelo novo |
| Agentes das clínicas da v0 | Nome e prompt de cada um ficam no repositório privado `glow-hub-docs` (`docs/04-agentes/`) |
