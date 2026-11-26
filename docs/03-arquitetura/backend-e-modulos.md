# Backend e módulos

Estrutura proposta do backend: pacote Python `autosales`, um monolito modular servido por três entrypoints (`api`, `webhooks`, `worker`; um quarto, `voice`, proposto em [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). Base: PRD seções 0, 2, 5.1, 6 e 12; decisões em [ADR-0003](../adr/0003-modular-monolith-fastapi.md) e [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md). Módulos e casos de uso nascem dos contextos do PRD e do [Catálogo de features](../02-requisitos/catalogo-de-features.md), não das funções da v0.

## Stack

| Item | Escolha | Observação |
|---|---|---|
| Linguagem | Python 3.12+ | |
| HTTP | FastAPI + Pydantic v2 | OpenAPI gerado do código |
| Banco | SQLAlchemy 2 (async) + asyncpg | Sem ORM mágico em domínio: repositórios explícitos |
| Migrações | Alembic | Executadas por Cloud Run Job, nunca no boot do serviço |
| Cliente HTTP | httpx | Timeouts explícitos em todo adapter |
| Config | pydantic-settings | Segredos vêm do Secret Manager como variáveis do Cloud Run |
| Telemetria | OpenTelemetry | Exporta para Cloud Trace; logs JSON para Cloud Logging |
| Pacotes | uv (workspace) | Ver [monorepo](../04-infra/monorepo.md) |
| Lint e formato | `uvx ruff check`, `uvx ruff format` | |
| Fronteiras | import-linter no CI | Garante as regras de dependência abaixo |
| Testes | pytest + Postgres real (container) | RLS e locks não se testam com SQLite |

## Módulos

Um módulo por contexto do PRD (seção 2). O nome do pacote é o identificador em inglês.

| Módulo (`autosales.modules.*`) | Contexto PRD | Responsabilidades | Tabelas próprias (resumo) |
|---|---|---|---|
| `identity` | Identity & Tenancy | Tenants, usuários, memberships, convites, RBAC, quotas, sessão | `tenants`, `users`, `memberships`, `invitations`, `platform_roles`, `support_grants`, `user_preferences`, `product_feedback` |
| `clinic_config` | Clinic Configuration | Registro de unidades, profissionais e serviços; rascunho, releases versionados (persona, policy, conhecimento, agenda, automações) e resolvedor `EffectiveConfig` ([Configurações](configuracoes.md)) | `locations`, `professionals`, `services`, `notification_recipients`, `availability_exceptions`, `notification_rules`, `kpi_alert_rules`, `config_drafts`, `config_releases`, `config_deployments`, `config_deployment_log`, `voice_clones` (proposta) |
| `channels` | Channel Gateway | Contas de canal, verificação de webhook, normalização, envio, templates, mídia, status de entrega, janela de 24h e elegibilidade de envio; habilitação de ligações por número (proposta, ADR 0027) | `channel_accounts`, `channel_sessions`, `message_templates`, `provider_event_dedup`, `inbound_events`, `pending_delivery_status`, `media_objects`, `whatsapp_rate_cards`, `call_permissions` (PROJ-6, proposta) |
| `conversations` | Conversation & Agent | Conversas, mensagens, handoff, estado curto, agent runtime, copilot, sandbox; nota de voz e sessão de ligação (proposta) | `conversations`, `messages`, `message_contents`, `conversation_read_cursors`, `handoffs`, `agent_memory`, `agent_turns`, `tool_calls`, `reply_suggestions`, `sandbox_sessions`, `sandbox_messages`, `eval_runs`, `call_sessions` (proposta) |
| `scheduling` | Scheduling | Disponibilidade, intents, reserva, remarcação, cancelamento, reconciliação, comparecimento | `appointments`, `appointment_intents`, `verified_slots`, `calendar_mappings`, `calendar_busy_blocks` |
| `crm` | CRM | Contatos, identidades por canal, oportunidades, funis, etiquetas, notas, timeline, fila de trabalho (`work_items`), pesquisa de satisfação | `contacts`, `contact_channel_identities`, `tags`, `contact_tags`, `funnels`, `funnel_stages`, `opportunities`, `opportunity_state_history`, `notes`, `work_items`, `survey_responses` |
| `messaging_automation` | Messaging Automation | Jobs agendados (`job_kind`: reengajamento, lembrete, confirmação de presença (`attendance_confirmation_due`), inatividade, aniversário, pesquisa, reativação, devolução de handoff, alerta de indicador, documento pós-atendimento (`post_care_document`, PROJ-4), termo não assinado na véspera (`consent_term_check`, PROJ-4; proposta, ACE-26), fechamento de ligação sem webhook (`call_session_timeout`, PROJ-5; proposta, ADR 0027), ligação feita pelo agente (`outbound_call`, PROJ-6; proposta, ADR 0027)), planejador diário dos jobs por data e avisos à equipe. Regras vêm do release (`automations`) e de `notification_rules` | `scheduled_jobs`, `notification_deliveries` |
| `marketing` | Marketing | Objetivos, briefs, revisões, aprovações, campanhas, verba, sync de métricas (P1); eventos de conversão (DEC-13, PROJ-4); agente estrategista em lote (P3, proposta, ADR 0028) | `marketing_goals`, `campaign_briefs`, `campaign_brief_revisions`, `campaign_assets`, `campaign_approvals`, `campaigns`, `campaign_budget_changes`, `campaign_metric_snapshots`, `optimization_proposals`, `budget_cap_reductions`, `conversion_events`, `strategy_runs` (P3, proposta) |
| `analytics` | Attribution & Analytics | Origem do lead, atribuição, projeções, funil, relatórios | `attribution_touches`, `projection_checkpoints`, projeções `*_daily` |
| `billing` | Billing & Usage | Planos, entitlements, assinatura da plataforma no Asaas, franquias, medição | `plans`, `plan_entitlements`, `entitlement_overrides`, `billing_customers`, `subscriptions`, `subscription_payments`, `usage_records`, `referral_codes`, `tenant_referrals` |
| `policy` | Policy & Compliance | `PolicyDecisionService` sobre o `EffectiveConfig`, kill switches, consentimento, auditoria | `kill_switches`, `test_allowlist_entries`, `consent_records`, `contact_consents`, `procedure_consents`, `data_subject_requests`, `retention_runs`, `audit_logs`, `voice_clone_consents` (proposta), `likeness_consents` (P3, proposta) |
| `records` (PROJ-4, DEC-52) | Clinical Records | Documentos do paciente a partir de modelos do release, texto renderizado e PDF; evolução clínica e adendos (P1); rascunho redigido por LLM (P1) | `patient_documents`, `clinical_notes` (P1), `clinical_note_addenda` (P1) |
| `content` (P3, proposta, ADR 0028) | Content Studio | Biblioteca de mídia própria, jobs de geração de imagem e vídeo por etapas, edição de vídeo por plano de edição (`edit_plan`; proposta, ADR 0032), avatar do profissional, itens de conteúdo com revisões imutáveis, aprovação e publicação orgânica, métricas de conteúdo | `content_assets`, `avatar_profiles`, `content_items`, `content_item_revisions`, `content_approvals`, `content_publications`, `content_metric_snapshots`, `generation_jobs`, `generation_steps`, `generation_attempts` |
| `integrations` | Integrations | OAuth, credenciais cifradas (`credential_ref`), adapters de provider (inclusive `EmailSender`), mapeamento de erros; `SpeechProvider` (voz, proposta, ADR 0026); `MediaGenerationProvider` e `SocialPublisher` (P3, proposta, ADR 0028 e 0029); `TranscriptionProvider` (P3, proposta, ADR 0032) | `integration_credentials`, `calendar_connections`, `ad_account_connections`, `conversion_api_connections`, `oauth_states`, `social_account_connections` (P3, proposta) |

No PROJ-4 entra o 13º módulo, `records` (documentos do paciente e, no P1, evolução clínica; [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)). No P1 entra o 14º módulo proposto, `payments` (pagamento do paciente e gestão financeira; [ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md)). Tabelas e arestas do grafo fecham no desenho do MS-56. A precificação por procedimento (F-FIN-09, proposta, [ADR 0030](../adr/0030-precificacao-por-procedimento.md), ACE-30) acrescenta ao `payments` as tabelas `service_costs` e `pricing_defaults` e a aresta síncrona `payments` → `clinic_config` (preço e duração do serviço no release publicado); o cálculo é puro, na `api`, sem fila nem efeito externo. A DRE gerencial (F-FIN-10, proposta, [ADR 0031](../adr/0031-dre-gerencial.md), ACE-31) acrescenta ao `payments` a tabela `income_statement_entries`, a coluna `refunded_at` em `patient_charges` e duas arestas síncronas só de leitura: `payments` → `analytics` (comparecimentos por serviço e mês, se há presença registrada no mês, frescor da projeção) e `payments` → `marketing` (gasto reportado do mês, alcance do número, última sincronização, estado da conexão). A aresta `payments` → `clinic_config` passa a ler também `clinic.currency`. Nenhuma cria ciclo: `analytics` só depende do `core`, e `marketing` não chama `payments`. O cálculo é síncrono e puro, na `api`, feito na leitura, sem fila, cron nem efeito externo: o gasto da Meta é o que o `ads-sync` já gravou. As arestas entram na tabela abaixo junto com as demais do módulo (MS-56).

No P3 entra o 15º módulo proposto, `content` (Estúdio de conteúdo; [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), ACE-29). O agente estrategista não é módulo: é um job do `marketing`. Tabelas e arestas fecham no desenho dos milestones MS-70 a MS-76. A edição de vídeo (proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32; MS-76) fica no mesmo módulo: não cria módulo, tabela nem aresta síncrona nova.

Voz e ligações (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)) não criam módulo: cada parte vai para o dono do domínio, e nenhuma aresta síncrona nova é necessária.

Infra compartilhada (não é contexto de negócio) fica em `autosales.core`: config, sessão de banco e tenancy, IDs, erros, outbox, idempotência, enfileiramento, auth, telemetria, relógio e renderização de PDF (HTML → PDF, usada pelo termo de consentimento e pelos documentos do paciente; biblioteca em VAL-43).

Trabalho de CPU no `worker` (render HTML → PDF, remux de áudio com ffmpeg da nota de voz) roda fora do event loop, num `ProcessPoolExecutor` do `core` com no máximo 1 processo por instância, e o handler aguarda o resultado sem travar os outros requests da instância (proposta da revisão de infraestrutura de 12/11/2026, ACE-33). Sem isso, um render de 1 a 3 s para o loop do processo uvicorn e atrasa os turnos do agente na mesma instância; o autoscaler do Cloud Run não enxerga loop travado. O lag do event loop é métrica ([observabilidade](../04-infra/observabilidade.md#métricas)).

Tabelas, campos e estados detalhados em [Modelo de dados](modelo-de-dados.md). `core` guarda `outbox`, `consumer_dedup`, `idempotency_keys`, `cron_runs` (proposta, ACE-42), `domain_events`, `feature_flags` e `feature_flag_targets`.

## Regras de dependência

1. Um módulo só importa de outro módulo pelo seu `public.py` (application interface). `domain/`, `infra/` e `http/` de outro módulo são proibidos.
2. Nenhum módulo grava em tabela de outro. Leitura cruzada também passa pelo `public.py`.
3. Efeito assíncrono entre módulos vai por evento na outbox, não por chamada direta.
4. O grafo de dependências síncronas é acíclico. Quem precisa compor dois módulos que não se conhecem é o entrypoint.
5. `core` não importa nenhum módulo.

Dependências síncronas permitidas (aceitas em ACE-18, 10/11/2026; o import-linter guarda esta tabela):

| Módulo | Pode chamar |
|---|---|
| `conversations` | `clinic_config`, `scheduling`, `crm`, `policy`, `channels`, `integrations` (LLM; voz, proposta), `records` (só leitura de documentos `sent` do contato, tool `get_patient_documents`; PROJ-4) |
| `scheduling` | `clinic_config`, `policy`, `integrations` (CalendarProvider) |
| `messaging_automation` | `channels`, `policy`, `clinic_config` (release, `kpi_alert_rules`), `integrations` (`EmailSender`), `conversations` (só leitura: `ai_mode`, para suspender jobs em handoff, e as conversas candidatas da simulação, F-AUT-06), `crm` (leitura de contato e oportunidade; perda por inatividade e gravação de `survey_responses` pelos casos de uso de `crm.public`), `scheduling` (releitura do agendamento antes do lembrete, último agendamento na reativação), `analytics` (agregados para `kpi_alert_evaluation`), `identity` (só leitura de memberships ativas por papel e do e-mail do usuário, para os destinatários dos avisos à equipe; decidido em 25/11/2026) |
| `channels` | `integrations`, `policy` (consentimento, opt-out, kill switch). Janela de 24h é tabela própria (`channel_sessions`) |
| `marketing` | `clinic_config`, `policy`, `integrations` (AdPlatform; LLM do estrategista, P3), `analytics` (agregados), `content` (criativo aprovado e métricas de conteúdo; P3, proposta) |
| `crm`, `analytics`, `billing` | Só `core`. São chamados pelo entrypoint e por outros módulos via `public.py`, e recebem o resto por eventos. A origem declarada na conversa chega ao `analytics` pelo evento `contact.origin_stated`, publicado por `crm` |
| `identity` | `integrations` (só `EmailSender`, no handler `invitation-send` do `worker`; a `api` grava o convite e a outbox) |
| `policy` | `clinic_config` (`EffectiveConfig`) |
| `clinic_config` | `billing` (entitlements no resolvedor). Validação referencial e publicação são compostas no entrypoint ([Configurações](configuracoes/classes-de-dado-e-armazenamento.md#armazenamento)) |
| `records` | `clinic_config` (modelo e serviço do release), `integrations` (LLM do rascunho, P1). Não chama `channels`: o envio é composto no entrypoint |
| `content` (P3, proposta) | `clinic_config` (kit de marca, fatos aprovados, entitlements), `policy` (policy pack, kill switch, consentimento de imagem), `integrations` (`MediaGenerationProvider`, `SocialPublisher`, LLM de roteiro e legenda; `TranscriptionProvider` da legenda automática, ADR 0032). Não conhece `marketing` |
| `integrations` | Só `core` |

O cliente HTTP ou SDK do provider de voz só é importado em `integrations` (proposta, ADR 0026; regra no import-linter). O mesmo vale para os fornecedores de geração de mídia e de publicação orgânica (P3, proposta, ADR 0029) e para o provider de transcrição (P3, proposta, ADR 0032).

Alerta de indicador: o job `kpi_alert_evaluation` lê a regra em `clinic_config`, pede o valor agregado a `analytics.public` e avisa a equipe. O `analytics` não conhece regra de alerta.

Composições no entrypoint:

| Handler | Sequência |
|---|---|
| `webhooks` WhatsApp | `channels.public.verify_and_parse()` (material de verificação vindo da função de resolução) e `channels.public.record_raw_inbound()`: grava `provider_event_dedup`, `inbound_events` e outbox. Depois do commit, `create_task` e `mark_outbox_enqueued`. Nada mais |
| `worker` `/tasks/inbound-process` | `clinic_config.public` resolve `crm.intake_funnel_id` do release publicado para a conta de canal (nulo sem valor publicado); `crm.public.upsert_contact()` (contato, identidade e, se o contato não tem oportunidade aberta e não é `non_patient`, oportunidade aberta no funil de entrada, recebido como parâmetro porque o `crm` só importa `core`; decidido em 25/11/2026), `channels.public.touch_session()` (janela 24h, chaveada pela identidade), `conversations.public.record_inbound()`, `analytics.public.record_touch()` (origem), na mesma transação. Se a mensagem é a resposta ao botão "Confirmo presença" do lembrete (P0 lançamento, MS-26; DEC-76), `scheduling.public` grava a confirmação de presença (`contact_reply`) pelo mesmo caso de uso da equipe e `crm.public` fecha o item `attendance_confirmation`, na mesma transação. Agenda `agent-turn` e, se houver mídia, `media-prepare` |
| `api` criar tenant (`/admin/tenants/new`, MS-33; signup, MS-40) e job `seed` (tenant demo) | Na mesma transação: `identity.public` cria o tenant (no signup, também o owner) e `crm.public.ensure_default_funnel()` cria o funil padrão, de forma idempotente ([funis](modelo-de-dados/crm.md#funnels-e-funnel_stages)). O `identity` não chama o `crm` (decidido em 25/11/2026) |
| `worker` `/tasks/delivery-status` | Evento de status, em fila própria (proposta da revisão de infraestrutura de 12/11/2026, ACE-33): `conversations.public.apply_delivery_status()`; com `wamid` ainda desconhecido, `channels.public.park_delivery_status()` (`pending_delivery_status`); evento `template_status`: `channels.public.apply_template_status()` (`message_templates`, aviso `message_template.updated`); evento `account_update`: `channels.public.apply_account_update()` (`channel_accounts.quality_rating` e `messaging_limit_tier`; proposta, ACE-34) (decidido em 25/11/2026) |
| `worker` `/tasks/message-send` | Para mensagem do agente, `conversations.public.agent_send_allowed()` (`ai_mode = auto`). `conversations.public.begin_send()` grava `send_state = sending` com prazo (`send_lease_until`, proposta; [idempotência](#idempotência)). `channels.public.send()` checa a janela e, por `policy.public`, consentimento, opt-out e kill switch, chama o provider e devolve `SendResult` (`wamid` ou `block_reason`) sem gravar em `messages`. `conversations.public.record_send_result()` grava o resultado e aplica os status que `channels.public.take_pending_statuses(wamid)` devolver |
| `worker` eventos `subscription.status_changed` e `channel_account.connected` (estado do tenant, MS-33) | `billing.public` lê o estado da assinatura do tenant; `channels.public` diz se há conta de WhatsApp `connected`; `identity.public.evaluate_tenant_status()` aplica a transição, idempotente, na mesma transação: `onboarding` → `active` com as duas condições (DEC-07) e, a partir do MS-42, `active` → `restricted` com `past_due`. Lê o estado atual, então a ordem dos eventos não importa (decidido em 25/11/2026) |
| `api` checklist de ativação (F-ONB-02, MS-33) | Só leitura: `clinic_config.public` (serviços, profissionais, persona), `channels.public` (WhatsApp `connected`, templates obrigatórios aprovados), `integrations.public` (conta Google conectada) e `scheduling.public` (agenda mapeada aos profissionais), `conversations.public` (teste no sandbox feito). `/setup/go-live` usa a mesma consulta como gate do agente (DEC-46). Não muda `tenant_status` (decidido em 25/11/2026) |
| `api` pedido de eliminação e `worker` `/tasks/contact-anonymize` (F-PRV-05, MS-38) | Na `api`: `policy.public` grava o pedido em `data_subject_requests` e a outbox `contact-anonymize` (fila `default`), com `audit_logs`. No `worker`, numa transação por contato, na ordem de [`contacts`](modelo-de-dados/crm.md#contacts): `channels.public` apaga `channel_sessions` e `policy.public` apaga `test_allowlist_entries` das identidades; `crm.public` anonimiza as identidades; `conversations.public` apaga `message_contents` e marca `content_purged_at`, e `channels.public` marca `retention_until = now()` nos `media_objects` dessas mensagens; `crm.public` apaga `notes` e `survey_responses` e anula `opportunities.objection` e `work_items.resolution_note`; `conversations.public` apaga `agent_memory` e anula `reply_suggestions.text`, `tool_calls.arguments`/`result` e `handoffs.summary`/`return_note`; `crm.public` anula os campos do contato e grava `anonymized_at`; `policy.public` conclui o pedido e grava `audit_logs` (decidido em 25/11/2026) |
| `worker` `/cron/retention-purge` (F-PRV-06, MS-38) | O cron faz fan-out por `list_tenants_for_job`, uma task por tenant na fila `default`. Na task, cada módulo expurga as próprias classes pelo `public.py`, com o corte da [retenção](dados-e-tenancy.md#retenção): `conversations` (CONTEÚDO, SANDBOX), `crm` (CONTEÚDO de `notes` e textos livres), `channels` (MÍDIA no GCS e `purged_at`; HORAS), `scheduling` e `integrations` (HORAS, CREDENCIAL), `policy` (`audit_logs` por idade, com export). `policy.public` grava `retention_runs` com o `mode` vigente (decidido em 25/11/2026) |
| `worker` `/tasks/media-prepare` | `channels.public` baixa a mídia, grava no bucket e cria `media_objects`; `conversations.public.attach_media()` liga `messages.media_object_id` na mesma transação. Depois, as etapas de transcrição e descrição (decidido em 25/11/2026) |
| `api` `POST /v1/conversations/{id}/messages` | Com mídia, `channels.public.register_upload(upload_id)` confere o objeto e calcula o `sha256` antes da transação; na transação, cria o `media_objects` `outbound_upload`, e `conversations` grava a mensagem de saída e a outbox `message-send` (decidido em 25/11/2026) |
| `api` nova conversa pela equipe (`/inbox/new`) | Na transação que registra a base legal, `analytics.public.record_touch(source = outbound, capture_method = staff_action, confidence = high)`, só se o contato ainda não tem toque (decidido em 25/11/2026) |
| `api` `POST /v1/automations/simulations` (F-AUT-06, SYS-ID-03; decidido em 25/11/2026) | `messaging_automation.public.simulate()` lê o release indicado (rascunho ou candidato) por `clinic_config.public` e aplica gatilho, elegibilidade (`channels.public`, `policy.public`), exclusões (`crm.public`) e limites, só em leitura; devolve destinatários e textos. Não grava `scheduled_jobs`, outbox nem `messages`. Revisar e publicar chama a mesma rota com o candidato para mostrar a simulação no diff |
| `worker` evento `handoff_opened` | Com `handoff.auto_return_after_h` preenchido, ou com motivo `provider_error` (proposta, ADR 0033, ACE-41), `messaging_automation.public.schedule()` cria o job `handoff_auto_return` (`dedup_key` `{kind}:{handoff_id}`) (decidido em 25/11/2026) |
| `worker` job `handoff_auto_return` | `conversations.public.auto_return_handoff(handoff_id)` devolve a conversa ao agente (`close_reason = auto_returned`) se o ciclo segue aberto. No `provider_error` (proposta, ADR 0033, ACE-41), só se `assigned_user_id` é nulo e a sonda ao `model_profile` (por `integrations`) responde; senão `messaging_automation.public.schedule()` reagenda em 15 min, até 24 h. `messaging_automation` não escreve em `conversations` (decidido em 25/11/2026) |
| `worker` evento `appointment.attendance_recorded` (`attended`) | `clinic_config.public` resolve `services[].post_care_document`; `records.public.create_document()` grava `patient_documents` (`scheduled`), renderiza texto e PDF; `messaging_automation.public.schedule()` cria o job `post_care_document`. Com `automations.satisfaction_survey` ligada, `messaging_automation.public.schedule()` cria também o job `satisfaction_survey` para `after_attended_h` depois (MS-44). A correção para `no_show` cancela os jobs pendentes do agendamento (evento `appointment.attendance_corrected`, linha abaixo; DEC-77) |
| `worker` evento `appointment.attendance_corrected` (PROJ-4, MS-46 e MS-44; DEC-77) | Para `no_show`: `records.public` leva o documento `scheduled` do agendamento a `cancelled`, e `messaging_automation.public` cancela os jobs `post_care_document` e `satisfaction_survey` pendentes. Para `attended`: a mesma sequência de `appointment.attendance_recorded` |
| `worker` job `post_care_document` | `scheduling.public` relê o agendamento (ainda `attended`); `records.public.get_document()` (`scheduled`, aprovado se `llm_draft`); envio pelo mesmo caminho de `/tasks/message-send` (documento com legenda na janela, template `post_care_document` fora); `records.public.mark_sent()` ou `mark_blocked()` + `crm.public` abre `work_items` `patient_document` |
| `worker` job `consent_term_check` (PROJ-4; proposta, ACE-26) | `scheduling.public` relê o agendamento (ainda ativo); `policy.public` lê o estado em `procedure_consents`; se o termo não está assinado, `crm.public` abre `work_items` `consent_term_pending` |
| `worker` `/tasks/document-draft` (P1) | Evolução assinada com modelo `generated`: `records.public.draft_from_note()` chama o LLM por `integrations` e grava `draft`. A aprovação pela `api` leva a `scheduled` e cria o job |
| `api` e `worker` planner de campanha com capacidade agregada (P1, MS-55) | `scheduling.public.free_capacity()` devolve a capacidade livre por unidade, serviço e período, só contagens, sem nome, ID nem condição de paciente (SYS-MKT-10); o entrypoint passa o resultado a `marketing.public` como dado de entrada do planner. `marketing` não importa `scheduling` |
| `worker` `/tasks/message-send`, mensagem com voz (proposta, ADR 0026) | `clinic_config.public` resolve a voz do release (clone `revoked` → preset padrão); `conversations` normaliza o texto em pt-BR; `integrations.public` `synthesize()`; `channels.public` grava `media_objects` (`outbound_tts`) e envia com `voice=True`. Erro, 8 s sem áudio, kill switch `voice` ou teto diário de voz: troca `content_type` para `text` e envia o `body` com a mesma `outbound_key`. `billing.public` registra `tts_characters` |
| `worker` `/tasks/voice-clone-create` (PROJ-5, proposta) | `integrations.public` `create_clone()` com as amostras do bucket; `clinic_config.public` marca o clone `ready`, `needs_verification` ou `failed`; as amostras são apagadas |
| `api` revogar clone, `identity` desativar usuário (PROJ-5, proposta) | Na mesma transação: `policy.public` grava `revoke` em `voice_clone_consents` e `clinic_config.public` marca o clone `revoked`; outbox `voice-clone-delete` (`worker`: `integrations.public` `delete_voice()` com retry; evidência em `voice_clones`) |
| `worker` `/tasks/voice-agent-sync` (PROJ-5, proposta) | Ao habilitar ligações num número e ao publicar release que muda `agent.voice`: `clinic_config.public` resolve voz, saudação e duração; `integrations.public` `upsert_call_agent()`; `channels.public` grava `voice_agent_ref`, hash do token e `calling_status` e chama `POST /<PHONE_NUMBER_ID>/settings` (calling + SIP) |
| `voice` `/v1/llm/chat/completions` (PROJ-5, proposta) | `resolve_voice_agent_token()`; `policy.public` (kill switch `calls` e `agent`), `billing.public` (entitlement, teto, limite de simultâneas); na primeira fala, `clinic_config.public` resolve `crm.intake_funnel_id` e `crm.public.upsert_contact()` pelo caller id (contato, identidade e oportunidade aberta pela mesma regra do inbound-process) e `conversations.public.open_call()` (lease, `call_sessions`, mensagem `call`, `agent_turns` `kind = call`); `conversations.public.call_turn()` planeja, grava propostas de tool e a outbox `call-tool`, espera o resultado, valida e devolve SSE |
| `worker` `/tasks/call-tool` (PROJ-5, proposta) | Mesmo tool executor do turno de texto: `PolicyDecisionService` e casos de uso de `scheduling`, `crm`, `conversations`; grava `tool_calls` e dá NOTIFY `call_tool_done` |
| `webhooks` `/webhooks/voice/elevenlabs` (PROJ-5, proposta) | HMAC verificado antes do parse; `resolve_voice_agent_ref()`; grava `provider_event_dedup`, `inbound_events` e outbox `call-ended` |
| `worker` `/tasks/call-ended` (PROJ-5, proposta) | `conversations.public.close_call()` (status, duração, motivo, custo do provider de voz, resumo pelo LLM com custo no turno `call`, libera a lease; sem sessão, descarta o transcrito); `billing.public` registra `call_seconds` e `voice_cost_micros`; confirmação em texto de cada `AppointmentActionResult` `confirmed` da ligação pelo `message-send`; handoff quando pedido; `integrations.public` `delete_conversation()` |
| `worker` job `outbound_call` (PROJ-6, proposta) | `channels.public` checa `call_permissions` vigente e opt-out; `policy.public` checa kill switch; `integrations.public` `start_outbound_call()` |

| `worker` `/tasks/content-generate` (P3, proposta, ADR 0029) | `content.public` checa lint de PII, policy pack, consentimento de imagem, teto diário e franquia (`billing.public`); grava a tentativa em `generation_attempts` antes do envio; `integrations.public` chama o fornecedor com a chave de idempotência. Envio incerto é reconciliado por `get_job()` antes de reenviar |
| `webhooks` `/webhooks/media/{provider}` (P3, proposta) | Assinatura verificada antes do parse; grava `provider_event_dedup`, `inbound_events` e outbox `content-result` |
| `worker` `/tasks/content-result` e job `generation_poll` (P3, proposta) | `integrations.public` baixa o resultado; `content.public` copia para o bucket `assets`, fecha a etapa, registra custo (`billing.public`) e enfileira a próxima etapa ou a montagem (`content-render`, no `worker-media`) |
| `api` salvar plano de edição (P3, proposta, ADR 0032) | `content.public` valida o plano (operações fechadas, ordem e corte de vídeo com avatar só nos limites de cena, trilha com declaração de direitos) e grava revisão nova com o `edit_plan`, o que invalida a aprovação. Não cria job |
| `api` pedir prévia ou exportar (P3, proposta, ADR 0032) | Sobre uma revisão já salva, sem criar revisão: `content.public` checa a duração máxima do entitlement (`clinic_config.public`) e o teto diário (`billing.public`), e cria o `generation_jobs` `video_edit` (`revision_id` da revisão salva; `preview = true` na prévia) com as etapas e a outbox. A `api` não transcreve nem renderiza |
| `worker` `/tasks/content-transcribe` (P3, proposta, ADR 0032) | Etapa `transcribe`, na fila `content`, só para vídeo enviado ou com fala gravada: `content.public` checa o teto diário (`billing.public`); `integrations.public` `TranscriptionProvider.transcribe()`; `content.public` grava os segmentos e fecha a etapa; `billing.public` registra `transcribed_seconds`. O texto passa pelo policy pack e pelo lint de PII antes do render. Vídeo gerado de roteiro não tem esta etapa |
| `worker-media` `/tasks/content-render` (P3, proposta, ADR 0029 e 0032) | Montagem da geração e etapas `render` (uma por proporção) e `cover` da edição, com FFmpeg. `content.public` relê o plano da revisão e o kit de marca do release da revisão (`config_release_id`, por `clinic_config.public`), que entra no `input_hash`; recusa trilha sem declaração de direitos (SYS-CNT-11); reaproveita etapa pronta com o mesmo `input_hash`; grava cada saída no bucket `assets` e em `content_assets` (`origin = edited`, com o `generation_job_id`); `billing.public` registra `rendered_video_seconds`. Prévia: mesma fila, baixa resolução, nunca publicável. Sem chamada a provider externo |
| `worker` job `content_publish` (P3, proposta, ADR 0028 e 0032) | `content.public` relê a aprovação da revisão exata (e o aceite da pessoa retratada, se houver avatar); para vídeo editado, escolhe a saída `origin = edited` da proporção do `target` (9:16 para `instagram_reel` e `instagram_story`, 1:1 para `instagram_feed`), vinda de job concluído da revisão aprovada, e a capa da revisão; sem essa saída, não publica; `policy.public` checa o kill switch `marketing`; `integrations.public` `SocialPublisher.publish()` com `correlation_key`; `content.public` grava `content_publications` |
| `worker` job `strategy_run` (P3, proposta, ADR 0028) | O entrypoint lê a capacidade livre em `scheduling.public.free_capacity()`, como no planner do MS-55, e a entrega a `marketing.public`, que monta as entradas só com agregados (`analytics.public`, `content.public`, `clinic_config.public`, mais essa capacidade), chama o LLM por `integrations` com tools de leitura e saída estruturada, valida no policy pack e grava `strategy_runs`. Texto vindo do provider entra como dado. Nenhuma tool publica, gasta ou gera mídia |
| `api` aceitar item do plano (P3, proposta) | `marketing.public` cria o briefing (fluxo do P1) ou `content.public` cria o rascunho de post, com `strategy_run_id` |
| `api` revogar avatar, `identity` desativar usuário (P3, proposta) | Na mesma transação: `policy.public` grava `revoke` em `likeness_consents` e `content.public` marca o avatar `revoked`; outbox `avatar-delete` (`worker`: `delete_avatar()` com evidência) e `crm.public` abre `work_items` `avatar_content_review` |
| `worker` `/cron/projections-rebuild`, custo por agendamento (NFR-12; decidido em 25/11/2026) | Na task do tenant: `scheduling.public` conta os agendamentos com `source = agent` criados no dia; `conversations.public` soma o custo de LLM de produção do dia (contabilidade do teto diário). A partir do PROJ-4, o custo de mensagens do dia vem de `channel_metrics_daily` (F-ANL-06). O resultado vira métrica ([cálculo](../04-infra/observabilidade.md#custo-por-agendamento-nfr-12)), sem tabela |

`channels` não conhece `conversations`, e `conversations` usa `channels.public.send()` só via outbox. As colunas de envio e entrega de `messages` são gravadas só por `conversations`; `channels` devolve resultados e grava apenas as tabelas dele (`channel_sessions`, `pending_delivery_status`).

## Camadas dentro de um módulo

```text
modules/scheduling/
  public.py        # interface para outros módulos e entrypoints (funções e DTOs Pydantic)
  domain/          # entidades, state machines, regras puras. Sem I/O
  application/     # casos de uso: abrem transação, chamam domain e repositórios, gravam outbox
  infra/           # repositórios SQLAlchemy, adapters de provider
  http/            # routers FastAPI (api) e handlers de task (worker)
  events.py        # schemas dos eventos que o módulo publica (versionados)
```

Regras:

- `domain` não importa SQLAlchemy, FastAPI nem httpx.
- `application` recebe repositórios e adapters por parâmetro (injeção simples por função; sem container de DI).
- `http` não contém regra de negócio: valida entrada, chama `application`, traduz erro.
- Módulos pequenos podem começar com arquivos (`domain.py`, `service.py`) e virar pasta quando crescerem.

## Estrutura de pastas proposta

```text
apps/api/
  pyproject.toml              # membro do uv workspace
  alembic.ini
  migrations/                 # Alembic, uma linha de migrações para o schema todo
  src/autosales/
    core/
      config.py  db.py  tenancy.py  ids.py  errors.py  outbox.py
      idempotency.py  tasks.py  auth.py  telemetry.py  clock.py  pdf.py
    modules/
      identity/  clinic_config/  channels/  conversations/  scheduling/
      crm/  messaging_automation/  marketing/  analytics/  billing/
      policy/  integrations/  records/  content/ (P3, proposta)
    entrypoints/
      api.py         # FastAPI pública /api/v1
      webhooks.py    # FastAPI de ingress externo
      worker.py      # FastAPI de tasks /tasks/* e crons /cron/*
      jobs/
        migrate.py   # alembic upgrade head
  tests/
    unit/  integration/  contract/   # contract = fixtures de webhook e de provider
```

O layout do monorepo inteiro está em [monorepo.md](../04-infra/monorepo.md).

## Entrypoints

Mesma imagem de container. O comando define o papel.

| Serviço Cloud Run | Comando | Monta | Auth de entrada |
|---|---|---|---|
| `api` | `uvicorn autosales.entrypoints.api:app` | Routers `http/` de cada módulo sob `/api/v1`, SSE `/api/v1/stream` | Cookie de sessão Identity Platform; RBAC por rota |
| `webhooks` | `uvicorn autosales.entrypoints.webhooks:app` | `/webhooks/whatsapp/{channel_account_id}` (`own_app`), `/webhooks/whatsapp` (`tech_provider`), `/webhooks/google/calendar`, `/webhooks/meta/...`, `/webhooks/asaas`, `/webhooks/autentique` (PROJ-4), `/webhooks/voice/elevenlabs` (PROJ-5, proposta), `/webhooks/media/{provider}` (P3, proposta) | Assinatura do provider. Sem sessão de usuário |
| `worker` | `uvicorn autosales.entrypoints.worker:app` | `/tasks/{kind}`, `/cron/{name}` | Token OIDC do Cloud Tasks/Scheduler; Cloud Run sem acesso público, `run.invoker` só para as SAs invocadoras. A aplicação confere o claim `email` do token por rota: `/cron/*` só do Scheduler, cada `kind` só dos produtores permitidos (proposta, ACE-43, [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks)) |
| `voice` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), PROJ-5) | `uvicorn autosales.entrypoints.voice:app` | `/v1/llm/chat/completions` (Custom LLM do provider de voz) | Token do agente no header `Authorization`, comparado por hash em tempo constante; sem cookie de sessão |
| Job `migrate` | `python -m autosales.entrypoints.jobs.migrate` | | Service account de migração (dono do schema) |

O `webhooks` faz o mínimo: verifica, deduplica, grava o evento bruto normalizado, enfileira e responde. Contato, conversa, janela, origem, download de mídia, LLM e chamadas a provider ficam no `worker`. Isso mantém o ack abaixo de 2s (NFR-02), isola a superfície pública e permite um papel de banco restrito (`autosales_ingress`, [dados](dados-e-tenancy.md#rls), [segurança](seguranca-e-lgpd.md#webhooks-isolados)).

**Prefixo de rota.** A `api` monta tudo em `/api/v1`, nos três ambientes (ACE-18, 10/11/2026). O PRD (6.1) escreve `/v1/...`; aqui o caminho completo é `/api/v1/...`. O Load Balancer encaminha `app.<domínio>/api/*` para a `api` sem reescrever caminho. Staging tem o mesmo Load Balancer. Em local, o `next.config` do `web` repassa `/api/:path*` para a `api` local com o mesmo caminho ([frontend](frontend.md#auth-com-identity-platform)). Uma forma só, sem `root_path` nem `urlRewrite`.

## Transações e tenancy

Todo caso de uso roda em uma transação com o tenant fixado:

```python
async with tenant_tx(tenant_id) as tx:   # BEGIN; SELECT set_config('app.tenant_id', :tenant_id, true)
    appt = await repo.get(tx, appointment_id)
    ...
    await outbox.add(tx, event)           # mesma transação
# COMMIT; em seguida, ainda dentro da request, cria as tasks que a transação gerou
```

- `SET LOCAL` não aceita parâmetro de bind. `set_config(..., true)` tem o mesmo escopo de transação e aceita. Interpolar o tenant em string SQL é proibido.
- Na `api`, o `tenant_id` vem da membership ativa da sessão. No `webhooks`, das funções de resolução (`resolve_channel_account`, `resolve_whatsapp_number`, `resolve_watch_channel`, `resolve_billing_customer`, `resolve_payment_account`) ([dados](dados-e-tenancy.md#operações-cross-tenant)). No `worker`, do payload da task, que foi gerado pelo próprio sistema; o handler confere, com o tenant fixado, que a linha de `outbox` da task existe com esse `tenant_id` e esse `kind` (proposta, ACE-43). Nunca do corpo enviado pelo cliente (PRD 6.1).
- Repositórios também filtram por `tenant_id`. RLS é a segunda barreira, não a única.
- Detalhes de RLS e papéis de banco em [dados-e-tenancy.md](dados-e-tenancy.md#rls).

## Outbox e filas

Decisão em [ADR-0008](../adr/0008-filas-outbox-cloud-tasks.md). Resumo do mecanismo:

```mermaid
flowchart LR
  TX[Transação de negócio] -->|INSERT outbox<br/>status=pending| OB[(outbox)]
  TX -->|COMMIT| AC[antes de responder:<br/>create_task nome=hash dedup_key:geração]
  AC -->|ok ou ALREADY_EXISTS| EN[status=enqueued]
  AC -->|falhou| P[fica pending]
  SW[Cloud Scheduler 1/min<br/>/cron/outbox-sweep] -->|pending > 30s| AC
  SW -->|enqueued além da janela de retry:<br/>geração+1, até um teto| AC
  SW -->|acima do teto| DEAD
  CT[Cloud Tasks] -->|POST /tasks/kind| H[handler idempotente]
  H -->|consumer_dedup + efeito<br/>na mesma tx| DONE[status=done]
  H -->|retry count = max_attempts - 1 e falhou| DEAD[status=dead + alerta]
```

| Campo de `outbox` | Uso |
|---|---|
| `id` (UUIDv7), `tenant_id` | |
| `kind` | Tipo da task (`agent-turn`, `message-send`, `appointment-booked`...) e fila de destino |
| `dedup_key` | Único. Chave de dedup do efeito |
| `enqueue_generation` | O nome da task no Cloud Tasks é hash(`dedup_key`:`enqueue_generation`) (sha256 truncado). Incrementa só quando a task anterior foi perdida ou no replay |
| `payload` | IDs e dados mínimos. Sem conteúdo de mensagem |
| `schema_version` | Versão do formato do `payload` (proposta, ACE-38) |
| `trace_context` | `traceparent` W3C da transação de origem, para o sweeper e o replay não perderem o trace ([observabilidade](../04-infra/observabilidade.md#traces); proposta, ACE-42) |
| `schedule_at` | Para tasks com atraso (debounce do agente) |
| `status` | `pending`, `enqueued`, `done`, `dead` |
| `attempts`, `last_error_code` | Diagnóstico |

Regras:

- **Enfileirar antes de responder.** A task é criada depois do commit e antes de a request devolver a resposta, em `api`, `webhooks` e `worker`. No Cloud Run a CPU é estrangulada depois da resposta, então nada de `BackgroundTasks` do FastAPI para enqueue. A chamada leva dezenas de ms e cabe no orçamento de 2s do NFR-02. No caminho da request ela tem timeout curto (500 ms) e nenhum retry do cliente; se falhar ou estourar, a request responde normalmente e a linha fica `pending` para o sweeper, cuja latência (cerca de 1 min) vira a do caso degradado (proposta da revisão de infraestrutura de 12/11/2026, ACE-33). Quem cria a task marca a linha `enqueued`; o `webhooks`, sem `UPDATE` em tabela, usa a função `mark_outbox_enqueued` ([dados](dados-e-tenancy.md#operações-cross-tenant)). O sweeper é só rede de segurança.
- **Nome da task = hash(`dedup_key`:`enqueue_generation`).** Hash evita prefixo sequencial (UUIDv7 ordenado por tempo aumenta latência no Cloud Tasks). O Cloud Tasks recusa nome repetido por cerca de 1 h após a execução ou exclusão em filas criadas pela API (cerca de 9 dias em filas de `queue.yaml`). O sweeper reenvia `pending` com a mesma geração, e `ALREADY_EXISTS` conta como sucesso. A dedup permanente é `consumer_dedup` `(consumer, event_id)`, gravada na mesma transação do efeito, e `agent_turns.trigger_key` para turnos. Nunca o nome da task.
- **Sem DLQ nativa no Cloud Tasks.** As filas não usam `max_retry_duration`; o limite é `max_attempts`. O handler compara `X-CloudTasks-TaskRetryCount` com `max_attempts` lido da mesma config do Terraform; na última tentativa marca `dead`, registra o erro e retorna 2xx.
- **Task perdida sem `dead`.** Timeout do handler, OOM, crash da instância ou 5xx da plataforma na última tentativa fazem o Cloud Tasks apagar a task sem o handler marcar nada. O `outbox-sweep` também procura `enqueued` mais antigo que `schedule_at` + janela máxima de retry da fila: incrementa `enqueue_generation` e reenfileira até um teto; acima dele marca `dead` e alerta. `dead` tem replay manual pelo admin, também com nova geração (função `platform_replay_outbox`, [operações cross-tenant](dados-e-tenancy.md#operações-cross-tenant); a linha volta a `pending` e o `outbox-sweep` a enfileira); sem ela o nome repetido daria `ALREADY_EXISTS` e a task não rodaria.
- **Perda confirmada pelo Cloud Tasks** (proposta da revisão de infraestrutura de 12/11/2026, ACE-33). Num failover do banco o handler não consegue marcar `dead`, e a janela teórica de `agent-turns` passa de 25 min. Por isso, para `enqueued` com mais de 3 min além de `schedule_at`, o sweeper chama `tasks.get` com o nome da geração atual (permissão `cloudtasks.viewer` de `sa-worker`, [gcp-topologia](../04-infra/gcp-topologia.md#service-accounts)). `NOT_FOUND` é task perdida: reenfileira com nova geração por `UPDATE ... WHERE status = 'enqueued' AND enqueue_generation = :g`, que não pega linha que o handler acabou de marcar `done`. A janela teórica fica como teto ([gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks)).
- **Idade máxima por kind** (proposta, ACE-33). Depois de uma queda, tasks atrasadas rodam todas juntas. Kind preso a um horário confere a idade antes de agir: lembrete e confirmação de presença cuja consulta já começou são descartados (`skipped`), como já acontece com o horário que não confere ([modelo](modelo-de-dados/automacao.md#scheduled_jobs)). Turno do agente não tem idade máxima: responder tarde é melhor que não responder, e a janela de 24h continua checada no `message-send`.
- **Replay em lote.** Além do replay por item, o admin reenfileira `dead` por `kind`, tenant e intervalo de tempo, com nova geração em cada linha (proposta, ACE-33), pela função `platform_replay_outbox_batch`, que cobre também a `outbox` de plataforma. É o passo de recuperação depois de uma queda longa do banco ou do `worker` (runbook R3 em [observabilidade](../04-infra/observabilidade.md#runbooks)).
- **Retry:** backoff exponencial configurado por fila no Terraform. Erro `retryable=false` responde 2xx com `dead` direto, para não queimar tentativas. `kind` ou `schema_version` que a revisão não conhece não é erro de negócio: responde 5xx e a task tenta de novo ([formato em duas fases](../04-infra/ambientes-e-deploy.md#formato-novo-em-duas-fases), proposta, ACE-38).
- **Filas iniciais, por classe de latência** (divisão da antiga `messages` proposta na revisão de infraestrutura de 12/11/2026, ACE-33): `agent-turns`, `inbound` (`inbound-process`), `delivery-status`, `media` (`media-prepare`), `outbound` (`message-send` do agente e da equipe), `outbound-bulk` (`message-send-bulk`, envio originado por automação, mesmo handler), `scheduling`, `automation`, `default`. `marketing` no P1. Cada fila com taxa máxima própria para proteger o provider; o Cloud Tasks não tem prioridade dentro da fila, então tráfego em lote não divide fila com tráfego interativo. Parâmetros em [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks). Voz (proposta): `voice-clone-create`, `voice-clone-delete`, `voice-agent-sync` e `call-ended` na fila `media`; `call-tool` na fila própria `call-tools` (PROJ-5). Estúdio de conteúdo (P3, proposta): fila `content` (geração, resultado, publicação, estrategista) e fila `content-render` (montagem de vídeo), esta apontando para o deploy `worker-media`. A edição de vídeo (proposta, ADR 0032) não cria fila: a transcrição vai pela `content`; render, capa e prévia vão pela `content-render`.
- **Jobs agendados** (tipos em `job_kind` no [Modelo de dados](modelo-de-dados/estados-e-enums.md#automação-e-entrega)) ficam em `scheduled_jobs (status, due_at)`. Um cron por minuto move os vencidos para a outbox. Cancelar um lembrete é um `UPDATE` de status, sem caçar task no Cloud Tasks.
- **Justiça entre clínicas nos jobs** (proposta da revisão de infraestrutura de 12/11/2026, ACE-34). A ordem só por `due_at` deixaria o lote de uma clínica (a primeira reativação sobre uma base grande, por exemplo) na frente dos lembretes de todas, nas filas `automation` e `outbound-bulk`, que são FIFO. Por isso o `claim_due_jobs` ([dados](dados-e-tenancy.md#operações-cross-tenant)) reivindica em duas classes:
  - **lote** (`birthday`, `reactivation`, `satisfaction_survey`, `reengagement_after_window`): no máximo 250 por rodada no total e 50 por tenant, em round-robin por `tenant_id`. O claim tem duas etapas, porque o Postgres recusa `FOR UPDATE` no mesmo nível de uma window function: uma subquery com `ROW_NUMBER() OVER (PARTITION BY tenant_id ORDER BY due_at)` escolhe os IDs candidatos (`rn <= bulk_per_tenant`, `LIMIT bulk_limit`), e o `SELECT ... WHERE id IN (...) FOR UPDATE SKIP LOCKED` externo trava essas linhas. O total por rodada deve caber no que a `outbound-bulk` escoa em um minuto, limitado pelo rate (5 disp/s) e pela concorrência (3) vezes a duração média do envio. Assim o lembrete espera no máximo cerca de uma rodada atrás de lote. O que passa do teto fica `pending` para a rodada seguinte e não conta como lembrete atrasado ([observabilidade](../04-infra/observabilidade.md#slos));
  - **hora marcada** (todos os demais kinds, como `appointment_reminder`, `attendance_confirmation_due`, `handoff_auto_return`, `call_session_timeout`): reivindicados primeiro, sem teto por tenant.
  - Valores iniciais (250 e 50), a recalcular com a duração do envio medida no teste de carga (VAL-54).
- **Pub/Sub** só quando houver fan-out real para vários consumidores independentes. Temporal fora do P0 (ADR-007 do PRD).

### Crons (Cloud Scheduler → `worker /cron/*`)

A lista completa (nome, horário, o que faz, o que substitui) fica só em [gcp-topologia](../04-infra/gcp-topologia.md#cloud-scheduler). Do lado do backend, cada nome é um handler em `/cron/{name}`: `outbox-sweep`, `scheduled-jobs-sweep`, `automation-planner` (PROJ-4), `calendar-reconcile`, `calendar-watch-renew`, `templates-sync`, `unanswered-sweep` (conversa sem resposta na fila de trabalho, DEC-74; caso de uso de `conversations`, que abre e fecha o item por `crm.public`), `projections-rebuild`, `retention-purge`, `dedup-cleanup` (limpeza de `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys`, `pending_delivery_status`, `cron_runs`, `scheduled_jobs` terminais, `invitations` terminais, `verified_slots` e `oauth_states` (decidido em 25/11/2026); as linhas sem tenant saem numa etapa global, por `purge_platform_rows`, [retenção](dados-e-tenancy.md#retenção)), `billing-reconcile` (PROJ-4, proposta, [reconciliação de Asaas e Autentique](integracoes.md#webhook-parado-e-reconciliação-proj-4)), `ads-sync` (P1), `voice-orphan-sweep` (PROJ-5, proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) e `content-insights-sync` (P3, proposta, [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)). O `db-export` não passa por `/cron`: o Scheduler executa o job de mesmo nome. Inatividade é `scheduled_jobs` (`inactivity_close`), recriado a cada mensagem da conversa e movido pelo `scheduled-jobs-sweep`. Jobs por data que nenhum evento dispara (`birthday`, `reactivation`, `kpi_alert_evaluation`) são criados uma vez por dia pelo `automation-planner`, a partir do release ativo e de `kpi_alert_rules`, com a `dedup_key` do [modelo](modelo-de-dados/automacao.md#scheduled_jobs). Nenhum deles tem cron próprio. Todo handler de cron registra a execução em `cron_runs`, base do alerta de cron parado (proposta, [gcp-topologia](../04-infra/gcp-topologia.md#cloud-scheduler)).

## Idempotência

| Ponto | Chave | Onde |
|---|---|---|
| Webhook de provider | `(provider, channel_account_id, provider_event_id)` | Índice único em `provider_event_dedup` |
| Status de entrega | `provider_message_id` + regra de não rebaixar `delivery_state` | `channels`. `wamid` ainda desconhecido: vai para `pending_delivery_status` e é aplicado quando o `wamid` for gravado |
| Mutação HTTP crítica | `(tenant_id, operation_type, Idempotency-Key)` | Tabela `idempotency_keys` com `request_hash` e resposta |
| Ação de agenda (agente e console) | Chave determinística por ação: `book:{contact_id}:{verified_slot_id}`, `reschedule:{appointment_id}:{version}:{verified_slot_id}`, `cancel:{appointment_id}:{version}`. Mais um `book` não resolvido por contato e serviço | `appointment_intents` ([agent runtime](agent-runtime.md#retry-de-turno)) |
| Turno do agente | `agent_turns.trigger_key` derivado da task | Único `(tenant_id, trigger_key)` em `agent_turns`; `tool_calls` único por `(turn_id, seq)` |
| Consumidor de evento | `(consumer, event_id)` | `consumer_dedup` |
| Task | Hash de `dedup_key`:`enqueue_generation` | Nome da task no Cloud Tasks. Dedup de curto prazo apenas |
| Envio de mensagem | `outbound_key` por job ou turno + `send_state` | `messages` de saída, único por tenant. Ver abaixo |
| Nota de voz (proposta) | Mesma `outbound_key` da mensagem; render idempotente por `message_id` (reaproveita o `media_objects` no retry) | `messages`, `media_objects` |
| Geração de mídia (P3, proposta) | Tentativa gravada antes do envio, com `idempotency_key` por etapa e número da tentativa; evento do fornecedor: `(provider, external_job_id, event)` | `generation_attempts`, `provider_event_dedup` |
| Publicação orgânica (P3, proposta) | `correlation_key` por item, revisão e destino | `content_publications`, único por tenant |
| Ligação (proposta) | Tool da ligação: `(turn_id, seq)` em `tool_calls` e as chaves de `appointment_intents`; evento pós-chamada: `(provider, provider_call_id, event)` | `tool_calls`, `provider_event_dedup` |

**Envio ao WhatsApp não é idempotente no provider.** A Cloud API não aceita chave de idempotência. `outbound_key` só deduplica a linha no banco. Regra do `message-send`:

1. Transação própria grava `messages.send_state = sending` antes da chamada, com `send_lease_until = now() + 90 s` (proposta, ACE-35).
2. Chamada à Graph API fora de transação. O handler corta a chamada (e o render da nota de voz) antes do `dispatch_deadline` de 60 s das filas `outbound` e `outbound-bulk`, para o retry nunca encontrar a tentativa original ainda viva ([topologia](../04-infra/gcp-topologia.md#cloud-tasks)).
3. Transação grava `wamid` e `send_state = sent`, e aplica status que estiver em `pending_delivery_status`.
4. Em retry, linha em `sending` com `send_lease_until` no futuro é tentativa em andamento: o handler responde 5xx e o Cloud Tasks tenta de novo depois (proposta). Linha em `sending` sem `wamid` e com a lease vencida é ambígua: não reenvia sozinha. Vira `ambiguous`, aparece no console com opção de reenviar, e conta em métrica. Risco aceito em ACE-16 (10/11/2026): na dúvida, a plataforma prefere não mandar duas vezes ao paciente.
5. `ambiguous` vira `sent` quando o `wamid` aparece depois: gravado pela tentativa original atrasada, ou trazido por um status de entrega que carrega a `outbound_key` em `biz_opaque_callback_data` (proposta; comportamento da Meta a confirmar em VER-68). A transição fecha o `work_item` `send_ambiguous` e aplica os status pendentes.
6. Ordem por conversa (proposta, ACE-35). O Cloud Tasks não garante ordem. Uma task `message-send` por turno envia os blocos em sequência, em ordem `(created_at, block_index)`. Antes de enviar, o handler confere se há saída anterior da mesma conversa (do agente, da equipe ou de automação) ainda em `queued` ou `sending`; se houver, responde 5xx e o Cloud Tasks tenta de novo depois. Assim o turno N+1 ou a mensagem do console não passa à frente do turno N em backoff. Bloco que vira `ambiguous` não segura a conversa, mas os blocos seguintes do mesmo turno não saem: viram `failed` e entram no mesmo `work_item` `send_ambiguous`, para a equipe reenviar o conjunto.

Detalhe do lado do provider em [integrações](integracoes.md#whatsapp-cloud-api).

Mesma chave com corpo diferente retorna `409 IDEMPOTENCY_CONFLICT` (PRD 6.3). Mesma chave e mesmo corpo com a original ainda em `in_progress` retorna `409 IDEMPOTENCY_IN_PROGRESS`, com `retryable: true` e `Retry-After: 1`. A chave é gravada em transação própria antes da mutação; a mutação e a marca `completed` (com a resposta) vão na mesma transação. Uma linha `in_progress` com `updated_at` de mais de 60 s é órfã: a próxima requisição com a mesma chave e o mesmo corpo a retoma (`UPDATE` condicional que renova `updated_at`) e executa a mutação, sem risco de efeito duplo. 60 s fica acima do `statement_timeout` e do `idle_in_transaction_session_timeout` da `api` (decidido em 25/11/2026).

## Convenção de erros

Formato de resposta do PRD 6.1:

```json
{ "error": { "code": "SLOT_UNAVAILABLE", "message": "O horário não está mais disponível.", "retryable": false, "correlation_id": "..." } }
```

- `core/errors.py` define `AppError(code, http_status, retryable, message)`. Cada módulo declara seus códigos em um enum.
- `correlation_id` é o trace ID do OpenTelemetry. Aparece no log e na resposta.
- `message` é segura para exibir ao usuário em pt-BR. Detalhe técnico vai só para o log, sem PII.
- Erros de provider são mapeados no adapter para códigos estáveis (`PROVIDER_UNAVAILABLE`, `PROVIDER_AUTH_REVOKED`, `CHANNEL_POLICY_BLOCKED`, `WINDOW_EXPIRED`, `CHANNEL_BILLING_MISSING`; voz, proposta: `VOICE_PROVIDER_UNAVAILABLE`, `CALLS_NOT_ELIGIBLE`, `VOICE_CONSENT_REQUIRED`...). O código cru do provider fica em `metadata` do log.
- O enum de códigos entra no OpenAPI para o frontend tratar por código, não por texto.

| HTTP | Uso |
|---|---|
| 400 | Payload inválido (Pydantic) |
| 401 / 403 | Sem sessão / sem papel. Operador de plataforma sem concessão de suporte ativa para conteúdo do tenant: 403 `SUPPORT_GRANT_REQUIRED` (SYS-OPS-03, DEC-79) |
| 404 | Recurso inexistente **ou de outro tenant** (não revelar existência) |
| 409 | Conflito: slot, versão (`version` otimista), idempotência |
| 422 | `POLICY_DENIED` e regras de negócio |
| 202 | Aceito com estado pendente (`needs_reconciliation`, ou ação de agenda do console que passou pelas checagens de banco e segue no `worker`). O que falha no banco (horário já reservado, policy, idempotência) volta como 409 ou 422 na própria request (decidido em 25/11/2026) |

## OpenAPI e cliente TypeScript

1. FastAPI gera o schema da `api`. Rotas de `webhooks` e `worker` ficam fora do schema público.
2. Um comando exporta `openapi.json` para `packages/api-client/`.
3. `openapi-typescript` gera os tipos; o cliente usa `openapi-fetch`. Nada escrito à mão.
4. O CI regenera e falha se houver diff não commitado. Mudança de contrato aparece no PR.

`operation_id` estável por rota (`module_action`), para nomes legíveis no cliente.

## Cobertura das capacidades da v0

Nenhuma edge function, trigger ou workflow da v0 é portado. As capacidades da v0 ([funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md)) são referência para o [catálogo](../02-requisitos/catalogo-de-features.md). Tabela de referência entre a capacidade da v0, a feature e o módulo dono (inventário da v0 em [arquitetura atual](../01-estado-atual/arquitetura-atual.md)):

| Capacidade da v0 (função, rotina ou workflow) | Feature que cobre | Módulo dono |
|---|---|---|
| `inbox-ingest` | F-IAG-01, F-ATD-01 | `channels`, `conversations` |
| `whatsapp-send`, `whatsapp-send-media`, `whatsapp-send-template` | F-ATD-05, F-ATD-06, F-ATD-08 | `channels` |
| `wa-status`, `wa-typing` | F-ATD-11, F-ATD-14 | `channels` |
| `submit-template`, `refresh-templates` | F-CFG-12 | `channels` |
| `admin-connect-whatsapp` | F-OPS-02, F-ONB-04 | `channels`, `integrations` |
| `available-slots`, `book-evaluation`, `manage-appointment` | F-IAG-05, F-AGN-02, F-AGN-03 | `scheduling` |
| `request-human` | F-IAG-07, F-ATD-04 | `conversations` |
| `crm-move`, `classify-conversation`, `save-lead-name` | F-IAG-06 | `crm` |
| `suggest-reply` | F-ATD-12 | `conversations` |
| `send-nudges`, `send-followups` | F-AUT-01, F-AUT-02 | `messaging_automation` |
| `create-reminder-tasks` | F-ATD-16 | `crm` (`work_items`), `messaging_automation` |
| `kpi-alert-check` | F-ANL-07 | `analytics`, `messaging_automation` |
| `mark-lost-inactive-daily` (pg_cron) | F-AUT-04 | `messaging_automation` (`inactivity_close`), `crm` |
| Workflow do agente por clínica (n8n) | F-IAG-* | `conversations` |
| Sync de agenda (n8n) | F-AGN-* | `scheduling` |
| `send-meta-conversion` | F-MKT-11 | `marketing` (adapter em `integrations`) |
| `meta-ads-sync`, `meta-ads-analyze` | F-MKT-02, F-MKT-04 | `marketing` (P1) |

Por design, regra de negócio não mora em trigger de banco. Na v0, triggers criavam e moviam oportunidades e sincronizavam etiquetas ([dados atuais](../01-estado-atual/dados-atuais.md#funções-triggers-e-visões)). No alvo, efeito entre módulos é consumidor de evento idempotente; trigger fica só para o mecânico (`updated_at`, `NOTIFY`, imutabilidade de `config_releases.document`).
