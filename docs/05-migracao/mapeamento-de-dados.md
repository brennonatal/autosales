# Mapeamento de dados

Correspondência entre o schema atual do Supabase e as entidades da plataforma nova, para o ETL de migração. Estratégia geral em [estrategia.md](estrategia.md); modelo alvo em [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md) e na seção 5 do [PRD](../02-requisitos/system-prd.md).

Fontes do schema atual: `docs/02-arquitetura/banco-de-dados.md` do glow-hub-docs e o uso das tabelas no frontend (`src/routes/_app/*.tsx`, `src/contexts/AuthContext.tsx`). O levantamento coluna a coluna contra o banco real é atividade da F0. Onde a coluna exata não aparece nas fontes, o texto diz "coluna a confirmar".

Convenções desta página:
- **Proposta**: tudo o que descreve o destino.
- **A decidir**: item sem destino fechado. Bloqueia o ETL só se indicado.
- **A confirmar na F0**: afirmação sobre o sistema atual que as fontes não sustentam por inteiro.
- Entidades sem equivalente no PRD estão marcadas com "fora do PRD" e devem entrar em [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md).

## Regras gerais do ETL

| Regra | Detalhe |
|---|---|
| Identificadores de origem | UUIDs atuais preservados. `clinics.id` vira `tenant_id`. São UUIDs aleatórios, não ordenáveis por tempo: exceção à regra de UUIDv7, registrada em [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md#convenções-prd-51) e no item E34 da [revisão do PRD](../02-requisitos/revisao-do-prd.md). Nenhum código do sistema novo ordena por `id`; ordem é sempre por `created_at` |
| Linhas derivadas | Linha de destino sem `id` na origem (contatos vindos de `conversations`, `contact_channel_identities`, `handoffs`, `attribution_touches`, `subscriptions`, `availability_policies`, `media_objects`, `memberships`, `domain_events` `*.migrated`) recebe UUIDv5 determinístico: `uuid5(namespace da migração, tabela de origem + id de origem + finalidade)`. Reexecutar gera o mesmo `id` |
| UUIDv7 | Só para linhas criadas pelo runtime do sistema novo. O ETL nunca gera UUIDv7 |
| Idempotência | Upsert pelo `id` (de origem ou derivado). Mensagens e `domain_events` entram com `INSERT ... ON CONFLICT DO NOTHING` |
| Escopo | Sempre por clínica (`--tenant <id>`). Nunca mistura tenants numa execução |
| Modos | `full`, `reload` e `recovery`. Ver [modos](#modos) |
| Leitura do Supabase | Papel de migração com `BYPASSRLS`. Todas as tabelas públicas têm RLS por `get_my_clinic_id()`, e um papel sem `BYPASSRLS` leria zero linhas sem erro. Conexão pelo pooler de sessão do Supavisor (porta 5432, IPv4): o host direto do banco só tem IPv6 sem o add-on de IPv4, e a saída do Cloud Run é IPv4. Toda a leitura de um tenant numa única transação `REPEATABLE READ READ ONLY`. A marca d'água é o `now()` lido dentro dessa transação, menos 5 minutos |
| Contagem de referência | Tirada por outro caminho (SQL como `postgres` no editor do Supabase), nunca pelo próprio ETL. Assim "0 lidas = 0 gravadas" não passa na validação |
| Execução | Cloud Run Job no projeto `autosales-prod` |
| Fora do ETL | `channel_accounts`, `calendar_connections`, `calendar_mappings`, persona/policy, usuários do Identity Platform e `scheduled_jobs`. São criados pelo runbook e sobrevivem a um `reload` |
| Tempo | `timestamptz` copiados em UTC. Horários de funcionamento em JSON são interpretados em `America/Sao_Paulo`, gravado em `tenants.timezone` |
| Telefones | Ver [telefones](#telefones). Telefone nunca vira chave primária (PRD 5.1) |
| Dinheiro | `numeric` em reais vira inteiro em centavos com `currency = 'BRL'` |
| Rastreabilidade | Cada linha migrada recebe `migrated_at` e `migration_run_id`. Um `domain_event` `*.migrated` por agregado, com `id` determinístico, abre a timeline |
| Logs | O job registra contagens e IDs, nunca conteúdo, nome ou telefone |

### Modos

| Modo | Quando | O que faz |
|---|---|---|
| `full` | T-1 e ensaios | Carga completa do tenant |
| `reload` | T0 passo 4. Também em nova carga depois de um abort | Numa transação no destino: apaga as linhas do tenant gravadas pelo ETL (`migration_run_id` preenchido) e recarrega tudo. Cobre exclusões físicas na origem (agendamento com action `delete` em `manage-appointment`, `agenda.tsx`; `doctors` e `schedules` em `medicos.tsx`; `procedure_durations` em `configurar-agente.tsx`) e mudanças que podem não mover `updated_at` (o painel grava `updated_at` pelo cliente, `crm.tsx`, e triggers e edge functions também alteram linhas). Com duas clínicas pequenas, custa menos do que um delta por marca d'água |
| `recovery` | T0 passos 14 e 17, depois da troca do webhook | Só insere (`ON CONFLICT DO NOTHING`). Limitado a `messages`, mídia e contatos e conversas novos criados no Supabase depois da marca d'água anterior. Nunca atualiza conversa, oportunidade, handoff ou agendamento que já existe no destino: depois da troca o sistema novo é o dono desse estado |

Nova tentativa de cutover depois de um [rollback](cutover-por-clinica.md#rollback): o tenant é apagado por inteiro no destino, exceto as tabelas fora do ETL, e recebe `full`. Linhas criadas pelo runtime não têm `migration_run_id` e um `reload` não as removeria.

Item bloqueante da F0: listar as tabelas com trigger que mantém `updated_at`. Se o `reload` for trocado por um delta, cada tabela precisa de anti-join de IDs por tenant para tratar exclusões.

### Telefones

| Uso | Regra |
|---|---|
| Chave de comparação | Forma canônica E.164. Celular brasileiro sempre com nono dígito: `55` + DDD + `9` + 8 dígitos. O `wa_id` que a Meta entrega para muitos números brasileiros vem sem o 9 (gravado em `conversations.lead_phone` por `glow_upsert_conversation`), e o número digitado em `patients.phone` costuma ter |
| Envio | `contact_channel_identities` guarda o `wa_id` exatamente como recebido, além do hash da forma canônica |
| Contato | Chave `(tenant_id, telefone canônico)`. `id` = `patients.id` se existir paciente com esse telefone; senão UUIDv5 do telefone canônico. Se um paciente aparece depois (ex.: no `reload`), as FKs são reapontadas para o `id` do paciente |
| Relatório | Quantas uniões aconteceram só por causa do nono dígito |

## Visão geral por tabela

| Tabela atual | Destino | Situação |
|---|---|---|
| `clinics` | `tenants`, `clinics`, `subscriptions` | Migra |
| `profiles` | `users` + `memberships` | Migra |
| `auth.users` | Identity Platform | Migra (import) |
| `admin_users` | Papel de plataforma | Migra com escopo reduzido |
| `clinic_invites` | Convites pendentes | Descartar (proposta) |
| `app_config` | Nenhum | Descartar |
| `agent_configs` | Persona/policy, `availability_policies`, configuração de automações, conexões | Migra dividida |
| `whatsapp_instances` | `channel_accounts` (fora do PRD) + credencial cifrada | Migra |
| `message_templates` | `message_templates` (fora do PRD) | Migra e ressincroniza |
| `conversations` | `contacts`, `contact_channel_identities`, `conversations`, `handoffs`, `attribution_touches`, `channel_sessions` | Migra dividida |
| `messages` | `messages` + `media_objects` + objeto no Cloud Storage | Migra |
| `conversation_reads` | `conversation_reads` (fora do PRD) | Migra |
| `patients` | `contacts` | Migra com campos descartados |
| `doctors` | `professionals` | Migra |
| `schedules` | `availability_policies` | Migra |
| `procedure_durations` | `services` | Migra |
| `appointments` | `appointments` | Migra com conversão de status |
| `pending_appointments` | Nenhum | Descartar (legado) |
| `operator_tasks` | `staff_tasks` | Não migra. Regenerado |
| `pipelines`, `pipeline_stages`, `opportunities` | `pipelines`, `pipeline_stages`, `opportunities` | Migra, a decidir parcial |
| `nps_responses`, `referrals`, `suggestions` | A decidir | Depende da [matriz de paridade](../02-requisitos/matriz-de-paridade.md) |
| `ads_accounts`, `ads_config`, `ads_metrics_daily`, `ads_suggestions`, `ads_decisions_log` | Entidades de marketing | Não migra dados de métrica |
| `leads_<clinica>` (tabela legada de uma clínica) | Nenhum | Descartar |
| `vw_lead_marcos` | Projeção reconstruída | Recriada |
| Bucket `wa-media` | Cloud Storage | Migra |

## Conta e acesso

### `clinics`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `tenants.id` e `clinics.tenant_id` | Mesmo UUID |
| `name` | `clinics.display_name`, `tenants.name` | Cópia. `legal_name` preenchido no onboarding novo |
| `plan` | `tenants.plan_status` e `tenants.plan_id` | Ver tabela abaixo |
| `selected_plan` | `tenants.plan_id`, quando `plan` não traz o tier | Semântica a confirmar na F0 |
| `phone` | `clinics.phone` | Cópia. Telefone comercial, dado da empresa |
| `city` | `clinics.city` | Cópia. Editado em Meu Perfil (ACC-05, fase Paridade) |
| `is_courtesy`, `courtesy_reason` | `subscriptions` (flag de cortesia) | Cópia. Mantém a exclusão de métricas de receita |
| Campos de Stripe (coluna a confirmar) | `subscriptions` | Cópia de IDs externos, se houver assinatura ativa |
| `trial_active`, `trial_ends_at` | Nenhum | Descartar. Produto não tem trial |
| `owner_name` | Nenhum | Descartar. O dono é a membership `owner` |
| `referral_code` | Módulo de indicações | A decidir, junto com `referrals` |
| — | `tenants.timezone` | `America/Sao_Paulo` |

Conversão de `clinics.plan` (valores vistos no código, [dados-atuais.md](../01-estado-atual/dados-atuais.md#outros)):

| `clinics.plan` | `tenants.plan_status` | `tenants.plan_id` |
|---|---|---|
| `pending` | `pending` | `selected_plan`, se preenchido |
| `start`, `pro`, `clinica`, `enterprise` | `active` | O próprio valor |
| `active` | `active` | `selected_plan`. Sem valor: decisão do dono do produto na F0 |
| `expired`, `cancelled`, `payment_failed` | O mesmo valor | `selected_plan` |

Clínica de cortesia fica `active`. Valor fora da lista (`SELECT DISTINCT plan` na F0) bloqueia o ETL da clínica. O estado operacional do tenant durante o cutover (inativo, ativo) é controlado pelo runbook, não pelo plano.

### `auth.users` → Identity Platform

Decisão em [ADR-0009](../adr/0009-identity-platform.md).

| Item | Transformação |
|---|---|
| `id` | Vira o `uid` (localId) no Identity Platform. Mantém o vínculo com `profiles.id` sem tabela de tradução |
| `email`, `email_confirmed_at` | `email`, `emailVerified` |
| `encrypted_password` (bcrypt) | Import com algoritmo `BCRYPT`. Usuário entra com a senha atual |
| Sessões e refresh tokens | Não migram. Todos fazem login de novo no console novo |
| `raw_user_meta_data` | Não migra. O que o trigger `handle_new_user` usava já está em `clinics` e `profiles` |
| Contas sem senha (só convite ou OAuth) | A decidir na F0 após levantamento. Fallback: link de definição de senha |
| MFA | Não existe hoje. Owner cadastra MFA no primeiro login, conforme política em [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md) |

O `importUsers` do Identity Platform não tem modo de teste. A validação do arquivo é feita por script próprio (hash bcrypt `$2a$`/`$2b$`, e-mails únicos, `uid` em formato UUID), e o import real é ensaiado com contas de teste no projeto de staging.

Pendência herdada: contas criadas manualmente com senha inicial (`SECURITY.md`, pendência 2). O import não tem flag nativa de troca obrigatória de senha. Proposta: flag em `users` (`must_change_password`) que o `web` verifica no login, ou envio de link de redefinição para essas contas. Lista levantada na F0.

### `profiles`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `users.id` | Mesmo UUID do `auth.users` |
| `full_name` | `users.display_name` | Cópia |
| `clinic_id` | `memberships.tenant_id` | Uma membership por perfil com clínica. Perfil sem clínica não migra |
| `role` | `memberships.role` | A decidir: valores distintos levantados na F0. Proposta: quem criou a clínica vira `owner`; demais viram `staff`. `read_only` não tem origem |

Perfis de "clínica vazia" criados pelo trigger para membros de equipe (`docs/03-operacao/onboarding-clinica.md`) não migram. O ETL ignora clínicas sem `whatsapp_instances`, sem conversas e sem membros além do criador, depois de conferência manual.

### `admin_users`

Viram usuários com papel de plataforma `platform_support_scoped`. O acesso irrestrito de `is_admin()` não é reproduzido (PRD 1.1, `platform_operator`). Acesso amplo de suporte fica para um fluxo com justificativa e auditoria, descrito em [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md).

### `clinic_invites` e `app_config`

- `clinic_invites`: descartar convites. A tela de convite do painel atual simula o envio (`usuarios.tsx` mostra só um aviso), então não há fluxo real a preservar. Convites pendentes, se existirem, são refeitos no sistema novo.
- `app_config` (`cron_key`): descartar. Rotinas passam a ser chamadas pelo Cloud Scheduler com identidade de serviço.

## Configuração do agente

### `agent_configs`

A tabela mistura persona, agenda, automações, integrações e segredos. No sistema novo cada parte tem dono próprio.

| Campo atual | Destino | Transformação |
|---|---|---|
| `agent_name` | Persona (configuração versionada) | Cópia |
| `additional_instructions` | Persona | Revisão manual. Hoje não alimenta o prompt do workflow (`docs/04-agentes/como-funcionam.md`). O prompt real vem do nó `AI Agent1` do n8n |
| Prompt do workflow (n8n) | Persona + policy | Reescrita manual em blocos (identidade, regras, compliance, tom, handoff). Conteúdo no repositório privado glow-hub-docs (`docs/04-agentes/`) |
| `business_hours` | `availability_policies` (agenda da equipe) | JSON convertido para `rules_json` |
| `ai_booking_hours` | `availability_policies` (janela do agente) ou policy de booking | Se nulo, usa `business_hours`, como hoje |
| `online_hours` | `availability_policies` do serviço online | Cópia |
| `nudge_enabled`, `nudge_first_after_hours`, `nudge_second_after_hours`, `nudge_1h_body`, `nudge_5h_body` | Configuração de automações (Messaging Automation) | Cópia. Textos revisados com a clínica |
| `followup_enabled`, `followup_days`, `followup_template_name` | Configuração de automações | Cópia |
| `handoff_notify_phone`, `handoff_notify_name` (e `handoff_phone`, coluna a confirmar) | Policy de handoff | Cópia. Telefone da equipe tratado como dado pessoal |
| `kpi_alerts_enabled`, `kpi_confirm_rate_target`, `kpi_alert_template_name` | Configuração de alertas da clínica | A decidir (paridade) |
| `meta_pixel_id`, `meta_test_event_code` | Conexão de conversões Meta | Cópia |
| `meta_capi_token` | Credencial cifrada via `credential_ref` | Cifrada com KMS. Proposta: gerar token novo no cutover |
| `calendar_sync_webhook_url`, `calendar_sync_secret` | Nenhum | Descartar. Substituídos por `calendar_connections` com OAuth direto |
| Regras de identificação como IA e `ai_can_schedule` (hoje no prompt) | Policy | Viram campos explícitos da policy |

### `whatsapp_instances`

| Campo atual | Destino | Transformação |
|---|---|---|
| Número, `phone_number_id`, WABA (colunas a confirmar) | `channel_accounts` (fora do PRD) | Cadastrado pelo runbook no T-7, a partir destes valores. Telefone da clínica é dado da empresa |
| `access_token` (texto puro) | Credencial cifrada com KMS, referenciada por `credential_ref` | Preferência: token novo de System User gerado na janela e cadastrado direto no sistema novo. Cópia cifrada do atual só como fallback. [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md) |
| App Secret do app da Meta (hoje fora do banco) | `webhook_secret_ref`, cifrado | Necessário para validar a assinatura do webhook por clínica. Rotação: ver [credenciais](#credenciais) |
| Status | `channel_accounts.status` | Recalculado pela Graph API após o cadastro |
| — | Verify token do webhook | Gerado novo por canal |

### `message_templates`

| Campo atual | Destino | Transformação |
|---|---|---|
| `meta_template_name`, `name`, `body_text`, `language` | `message_templates` (fora do PRD) | Cópia |
| Status de aprovação | Ressincronizado | Não confiar no valor copiado: há registros aprovados na Meta que seguem "pendente" no banco (`whatsapp-cloud-api.md`). Rodar sync após o cadastro do canal |

Templates vivem na WABA da clínica e não mudam com a migração.

## Atendimento

### `conversations`

Uma linha atual por telefone e clínica (`glow_upsert_conversation`). Gera várias entidades.

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `conversations.id` | Mesmo UUID |
| `lead_phone` | `contact_channel_identities` | Ver [telefones](#telefones). `external_user_id_hash` + identidade cifrada |
| `lead_name` | `contacts.display_name` | Cópia se o contato ainda não tiver nome. Remove `=` no início (bug do `=` literal nas ferramentas do n8n, presente desde o início e corrigido em 03/11/2026; `CHANGELOG.md`, `armadilhas-e-incidentes.md`) |
| `status` | `conversations.state` + `opportunities.state` | Ver [conversão de status](#conversões-de-status) |
| `ai_paused` | `conversations.ai_mode` + `handoffs` | `true` vira `ai_mode = handoff` e handoff `open` com `assigned_user_id = assumed_by`. `false` vira `ai_mode = auto` |
| `assumed_by`, `assumed_at` | `conversations.assumed_by`, `conversations.assumed_at` | Cópia |
| `assumed_at`, `returned_at` | `handoffs` | Par preenchido cria handoff `closed`. Só o último ciclo é recuperável |
| `bot_loop_detected` | `handoffs` com `reason_code = bot_loop_detected` | Conversa vai para `waiting_human` |
| `tags` | `conversations.tags` | Copiadas depois da limpeza de `=` e da conversão em [etiquetas](#etiquetas) |
| `lead_source`, `ad_ctwa_clid` e campos de `referral` (`source_id`, `headline`, `body`) | `lead_sources` / `attribution_touches` | Ver [origem do lead](#origem-do-lead) |
| `window_expires_at` | `channel_sessions.window_expires_at` | Recalculado a partir da última mensagem recebida, não copiado |
| `last_message_at` | `conversations.last_message_at` | Cópia |
| Marcadores de lembrete e follow-up enviados (colunas a confirmar) | Usados para gerar `scheduled_jobs` | Ver [jobs agendados](#jobs-agendados). Bloqueante: precisa ser levantado na F0 |

### `messages`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `messages.id` | Mesmo UUID |
| `conversation_id` | `messages.conversation_id` | Cópia |
| `role` + `is_human` | `direction` + `sender_type` | `user` → `inbound`/`contact`. `assistant` ou `agent` com `is_human = true` → `outbound`/`staff`. `assistant` ou `agent` sem humano → `outbound`/`agent`. `tool` (registro interno de ferramenta) não migra como mensagem; confirmar na F0 |
| `content` | `content_ref` | Armazenamento conforme [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md). Rótulos automáticos de mídia ("Mensagem de voz", "Imagem") viram metadado, não texto |
| `message_type` | `messages.content_type` | Cópia (texto, áudio, imagem, vídeo, documento, template) |
| `media_path` | `media_objects` + `messages.media_object_id` | Uma linha em `media_objects` por objeto copiado. Ver [mídia](#mídia) |
| `status` | `delivery_state` | `sent` → `sent`, `delivered` → `delivered`, `read` → `read`, `failed` → `failed`. O PRD (SYS-CH-07) não lista `read`: a decidir em [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md). Proposta: incluir |
| ID da Meta (`wamid`) | `provider_message_id` | Cópia. **Bloqueante da F0:** confirmar que `messages` guarda o `wamid` |
| Transcrição de áudio e descrição de imagem | `messages.transcript_ref` | Hoje geradas no n8n. Verificar na F0 se ficam em `messages`. Se não ficam, não há o que migrar |

Mensagens entram com `INSERT ... ON CONFLICT DO NOTHING`, sem alvo: cobre o `id` e a chave única de dedup (`provider`, `channel_account_id`, `provider_message_id`). Uma mensagem que o sistema novo já recebeu com `id` próprio (ex.: reenvio da Meta durante a troca de URL) não é rejeitada: conta como "descartada por regra (já recebida)". Se o `wamid` não existir no Supabase, a dedup na janela da troca usa (`conversation_id`, horário, hash do conteúdo).

### `conversation_reads`

Migra como está (última leitura por usuário e conversa). Fora do PRD; usado pelo contador de não lidas do inbox.

## Clientes e agenda

### `patients`

Contato do PRD. Coleta mínima conforme PRD 10.2 e [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md).

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `contacts.id` | Mesmo UUID. Regra de união em [telefones](#telefones) |
| `full_name` | `contacts.display_name` | Cópia |
| `phone` | `contact_channel_identities` | Mesma regra de `conversations` |
| `email` | Identidade de contato (e-mail) | Cópia, cifrado |
| `notes` | Nota do contato, tratada como conteúdo sensível | Cópia. Pode conter dado de saúde espontâneo (PRD 1.3) |
| `cpf`, `rg` | Nenhum | **Descartar** (proposta, ADR-0019) |
| `address` | Nenhum | Descartar (proposta). Fora da coleta mínima |
| `birth_date` | A decidir | Usado pela tela Relacionamento (aniversários). Migra só se o recurso entrar na matriz de paridade |
| `city`, `profession`, `instagram` | A decidir | Proposta: descartar. Sem uso no fluxo do agente |
| `created_at` | `contacts.created_at` | Cópia |

**Pacientes com o mesmo telefone canônico no tenant.** Sobrevive o de `created_at` mais antigo (empate: menor `id`). Campos vazios do sobrevivente são preenchidos pelos outros. Os `appointments` dos demais são reapontados para o sobrevivente. O relatório traz quantos pacientes foram unidos e quantos agendamentos foram reapontados.

### `doctors` e `schedules`

| Atual | Destino | Transformação |
|---|---|---|
| `doctors.id`, `full_name`, `is_active` | `professionals` (`id`, `name`, `status`) | Cópia. `timezone` = do tenant |
| `doctors.specialty` | `professionals` (descrição) | Cópia |
| `doctors.email`, `doctors.phone` | A decidir | Contato do profissional. Proposta: não migrar sem uso definido |
| `schedules` (`day_of_week`, `start_time`, `end_time`, `slot_duration_minutes`, `is_active`) | `availability_policies.rules_json` por profissional | Uma regra por dia ativo. `slot_duration_minutes` vira granularidade de oferta |
| — | `calendar_mappings` | Criado após a reconexão do Google, ligando profissional ao calendário |

### `procedure_durations`

`procedure_name`, `duration_minutes` viram `services` (`name`, `duration_min`). Buffers ficam zerados. `public_price_info` não tem origem no banco: preços estão no prompt e são cadastrados no onboarding da persona, com aprovação da clínica. Serviço entra como `draft` até essa aprovação.

### `appointments`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `appointments.id` | Mesmo UUID |
| `patient_id` | `contact_id` | Cópia, ou o sobrevivente da união de pacientes |
| `doctor_id` | `professional_id` | Cópia |
| — | `service_id` | A decidir. Não há serviço no agendamento atual. Proposta: serviço "Avaliação" criado por tenant para os registros migrados |
| `start_time`, `end_time` | `starts_at`, `ends_at` | UTC |
| `status` | `status` + campos de presença | Ver [conversão de status](#appointmentsstatus) |
| ID do evento no Google (coluna a confirmar) | `provider_event_id` | Cópia |
| `meet_link` | `appointments.meeting_url` | Cópia |
| — | `appointments.mode` | Proposta: `online` com `meet_link`, `in_person` sem. Confirmar na F0 se existe agendamento presencial |
| `notes` | Nota do agendamento, conteúdo sensível | Cópia |
| — | `idempotency_key` | `legacy:<id>` |
| — | `last_verified_at` | Preenchido no passo 8 do T0 |

### `pending_appointments`

Legado do fluxo original, fora do uso. Descartar.

### `operator_tasks`

Tarefas `reminder_24h` do painel D-1. Não migram para `staff_tasks`: o sistema novo gera as tarefas a partir dos agendamentos futuros. Tarefas abertas no momento do cutover são conferidas manualmente no T0.

## CRM

### `pipelines`, `pipeline_stages`, `opportunities`

O CRM atual tem até 3 funis por clínica, com estágios livres e `opportunities.status` em `open`, `won`, `lost` (derivado de `is_won`/`is_lost` do estágio, `crm.tsx`). O PRD tem uma state machine única de oportunidade e não modela funis. Proposta: funis e estágios continuam como visão configurável, e cada estágio aponta para um estado canônico do PRD. Registro em [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md).

| Campo atual | Destino | Transformação |
|---|---|---|
| `pipelines` (`name`, `is_default`, `position`) | `pipelines` (fora do PRD) | Cópia |
| `pipeline_stages` (`name`, `position`, `is_won`, `is_lost`) | `pipeline_stages` + estado canônico | Ver tabela de estágios |
| `opportunities.id` | `opportunities.id` | Mesmo UUID |
| `conversation_id`, `lead_name`, `lead_phone` | `contact_id` | Contato pela conversa. Sem conversa, pelo telefone canônico |
| `stage_id`, `pipeline_id`, `position` | Estágio na visão + `state` | Ver precedência abaixo |
| `status` | `state` | Ver precedência abaixo |
| `procedure` | Serviço de interesse | Texto livre. Liga a `services` se o nome bater; senão fica como nota |
| `value` | Valor estimado em centavos | Conversão para inteiro |
| `objection`, `expected_close_date`, `notes` | Campos da oportunidade | Cópia. A decidir no PRD |
| Histórico de movimentação | Não existe hoje | Timeline começa com `opportunity.migrated` |

**Precedência para `opportunities.state`.** Duas fontes podem divergir: o estágio do funil e o `conversations.status` (ex.: conversa `agendado` com oportunidade em "Perdido"). Ordem:

1. Estágio final (`is_won`, `is_lost`) ou `opportunities.status` `won`/`lost`.
2. Estado derivado de `conversations.status` ([conversão](#conversationsstatus)).
3. Estado do estágio aberto.

Cada divergência entre as fontes vai para o relatório do ETL e é revisada no T-1.

**Estágios do funil padrão** (`docs/03-operacao/onboarding-clinica.md`):

| Estágio atual | Estado PRD |
|---|---|
| Novo | `new` |
| Em atendimento | `engaged` |
| Qualificado | `engaged` + marcador de qualificação |
| Avaliação agendada | `booked` |
| Compareceu | `attended` |
| Ganho | A decidir. O PRD termina em `attended` e não modela venda fechada. Proposta: estado `won` |
| Perdido | `lost` |

Estágios customizados criados pelas clínicas: mapeados um a um na F0 com a clínica. Estágio sem mapeamento bloqueia o ETL daquela clínica.

## Relacionamento e tráfego

| Tabela | Destino | Observação |
|---|---|---|
| `nps_responses` | A decidir | Depende da matriz de paridade |
| `referrals` (`status`: `pending`, `converted`, `rewarded`) e `clinics.referral_code` | A decidir | Programa de indicação. Fora do PRD |
| `suggestions` | A decidir | Feedback da clínica para a plataforma. Proposta: exportar para o backlog do produto e não migrar como dado do tenant |
| `ads_accounts` | `ad_account_connections` | Só a vinculação. Token cadastrado de novo, cifrado |
| `ads_config` | `budget_policies` | `autopilot_enabled` copiado. A decisão atual é mantê-lo `false` (`docs/01-produto/decisoes.md`); valor gravado conferido na F0. Valores revistos na ativação do P1 |
| `ads_metrics_daily` | Não migra | Vazia no último levantamento. Ressincronizada da Meta quando o módulo for ativado |
| `ads_suggestions`, `ads_decisions_log` | Não migra (proposta) | Geradas sem dados de métrica. Exportadas para arquivo se tiverem conteúdo |

## Legado

- `leads_<clinica>` (tabela legada de leads de uma clínica): fora do fluxo atual e tem coluna de CPF. Não migra. Fica só no backup final até o fim da retenção (ADR-0019).
- `vw_lead_marcos`: não migra. A projeção equivalente do sistema novo (funil por origem) é validada contra ela no T+1, para um período anterior ao cutover.

## Conversões de status

### `conversations.status`

O status atual é desfecho comercial da conversa. No PRD isso se divide entre o estado da conversa e o da oportunidade.

| Status atual | `conversations.state` | `opportunities.state` | Observação |
|---|---|---|---|
| `em_andamento` | `active` (`waiting_human` se `ai_paused`) | Do estágio do funil; `engaged` se não houver | |
| `agendado` | `resolved` | `booked` ou `confirmed`, conforme o agendamento | O estado do agendamento é a fonte (PRD 4.2) |
| `sem_interesse` | `resolved` | `lost`, motivo `not_interested` | |
| `perdido` | `resolved` | `lost`, motivo `no_response` | Inclui o "perdido após 5 dias sem resposta" da rotina `mark-lost-inactive` |
| `descartado` | `resolved` | Sem oportunidade aberta. A decidir: estado `disqualified` ou remoção da oportunidade | Contato marcado como não paciente |

Estados `understanding`, `action_pending`, `suspended_opt_out` e `failed_safe` não têm origem. Opt-out não é registrado hoje: nenhum `consent_records` é criado pela migração (ver [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) e ADR-009 do PRD).

### `appointments.status`

O `confirmado` atual significa "paciente confirmou presença" (marcado pela equipe no painel D-1, `agenda.tsx`). No PRD, `confirmed` significa "reserva verificada no provider" (PRD 4.3). Os conceitos são diferentes. O ETL roda antes de o sistema novo ter credencial do Google, então nenhum agendamento futuro sai do ETL como `confirmed`.

| Status atual | Condição | Status no ETL | Depois do passo 8 do T0 |
|---|---|---|---|
| `agendado` | Futuro | `needs_reconciliation` | Evento ativo no Google pelo `provider_event_id`: `confirmed`, `patient_confirmed_at` nulo. Evento cancelado: `cancelled`. Sem `provider_event_id` ou evento não encontrado: resolução manual |
| `confirmado` | Futuro | `needs_reconciliation` | Igual ao anterior, com `patient_confirmed_at` = data da migração |
| `agendado` | Passado | `confirmed` | Histórico, não verificado no provider. Presença desconhecida, não vira `no_show` |
| `confirmado` | Passado | `confirmed` | Histórico. `patient_confirmed_at` = data da migração. A decidir: campo próprio no PRD |
| `cancelado` | Qualquer | `cancelled` | |
| `concluido` | Qualquer | `attended` | `attendance_source = manual_verified`. A decidir se o registro antigo atende ao critério do PRD 5.4 |

Agendamento sem evento no Google pode existir hoje: o painel grava antes de sincronizar e só avisa quando a sincronização falha (`agenda.tsx`).

### Etiquetas

| Etiqueta atual | Destino |
|---|---|
| Qualquer etiqueta com `=` no início | `=` removido antes da conversão (mesmo bug de `lead_name`; `armadilhas-e-incidentes.md`) |
| `lead`, `agendado`, `perdido`, `descartado` | Não migram. Derivadas dos estados |
| `recrutamento`, `fornecedor`, `prospeccao` | Categoria do contato (não paciente). A decidir nome do campo |
| `teste` | Contato de teste. Excluído de métricas e automações, como hoje |
| Etiquetas de campanha | `conversations.tags` |

### Origem do lead

Hoje `lead_source` é gravado uma vez, na primeira mensagem (`banco-de-dados.md`), e `anuncio_meta` sem `ad_ctwa_clid` é identificado pela mensagem padrão (`relatorio-semanal.md`). As colunas `capture_method` e `confidence` são proposta de mapeamento. A regra atual de detecção de `site_google` é confirmada na F0.

| `lead_source` atual | `attribution_touches.source` | `capture_method` | `confidence` |
|---|---|---|---|
| `anuncio_meta` com `ad_ctwa_clid` | `meta_ads` | `ctwa_referral` | alta |
| `anuncio_meta` sem `ad_ctwa_clid` | `meta_ads` | `message_text` | baixa |
| `site_google` | `website` | `message_text` (a confirmar na F0) | baixa |
| `organico` | `organic` | `default` | baixa |
| `contato_ativo` | `outbound` | `staff_action` | alta |
| Nulo (conversa anterior a 06/11/2026) | `unknown` | — | — |

Nada é inferido para conversas sem registro (SYS-MKT-03).

## Jobs agendados

Hoje lembretes e follow-ups são calculados pelas rotinas a partir do estado das conversas, sem fila. No sistema novo são linhas em `scheduled_jobs`.

- O ETL não cria jobs. Eles são gerados num passo próprio do cutover, depois do último `recovery` ([T0 passo 18](cutover-por-clinica.md#t0-janela)), com o T0 real e os marcadores mais recentes. Gerar de novo apaga os jobs pendentes do tenant e recria.
- Nenhum job com `due_at` anterior à geração.
- Para conversas abertas, cria o próximo lembrete ou follow-up só se o marcador equivalente do sistema antigo indicar que ainda não foi enviado.
- Lembretes de agendamentos futuros são criados a partir de `appointments`.
- Conversas com etiqueta `teste`, `fornecedor`, `recrutamento`, `prospeccao`, `descartado` ou pausadas ficam fora, como na regra atual (`rotinas-automaticas.md`).
- O handler confere as condições de novo ao executar: pausa de automações e kill switch do tenant, `ai_mode`, etiquetas e mensagem mais recente da conversa. Job cuja condição mudou é descartado.

## Mídia

| Item | Atual | Destino (proposta) |
|---|---|---|
| Bucket | `wa-media`, privado | Bucket de mídia do ambiente, privado, `southamerica-east1` ([gcp-topologia.md](../04-infra/gcp-topologia.md)) |
| Caminho | `{clinic_id}/{uuid}.{ext}` | `tenants/{tenant_id}/media/{uuid}.{ext}`, mantendo `uuid` e extensão |
| Acesso | URL assinada do Supabase gerada no painel | URL assinada do Cloud Storage gerada pela `api` |
| Cópia | | Job lista os objetos do tenant e copia. Calcula MD5 dos bytes durante o download e compara com o `md5Hash` (ou `crc32c`) que o Cloud Storage informa após o upload. O `eTag` do Supabase não é usado: só é MD5 em upload de parte única. Carga completa em T-1; objetos novos no `reload` e no `recovery` |
| Referência | `messages.media_path` | Linha em `media_objects` (caminho, tipo, tamanho, hash) com `id` derivado da mensagem; `messages.media_object_id` aponta para ela |

Objetos órfãos (sem mensagem) são contados e não copiados. Mensagem com `media_path` sem objeto é registrada no relatório do ETL.

## Credenciais

Inventário para cadastro no sistema novo e para revogação na [F5](estrategia.md#f5-desligamento). Nenhum valor é copiado para este repositório.

| Credencial | Onde está hoje | Quem usa hoje | Destino | Rotação ou revogação |
|---|---|---|---|---|
| Token de System User do WhatsApp (por clínica) | `whatsapp_instances.access_token`, texto puro | Workflow de SDR no n8n e edge functions de envio (lista a confirmar na F0) | Token novo gerado no T0 passo 10, KMS, `credential_ref` | Token antigo revogado na F5. Se o fallback do passo 10 foi usado, rotacionar na F5 |
| App Secret do app da Meta (por clínica) | Credencial do WhatsApp Trigger no n8n | n8n (assinatura e criação da assinatura de webhook). Edge functions: a confirmar na F0 | `webhook_secret_ref`, KMS, cadastrado no T-7 | Segredo já exposto: rotacionar na F0. Todos: rotacionar na F5. Ordem em [estrategia.md](estrategia.md#rotação-de-credenciais) |
| `WHATSAPP_TOKEN` | Edge Secret | Edge functions (lista a confirmar na F0) | Não migra | Revogar na F5 |
| Chave service role do Supabase | Edge Secrets e credenciais do n8n | Edge functions, workflows do n8n | Não migra | Apagar das credenciais do n8n na F5. Deixa de existir com o projeto |
| OpenAI do agente | Credencial do n8n | Workflows de SDR | Não migra. O sistema novo usa chave própria no Secret Manager | Revogar na F5 |
| Postgres e Redis do agente | Credenciais do n8n | Workflows de SDR | Não migra | Apagar na F5 |
| Token de conversões Meta | `agent_configs.meta_capi_token`, texto puro | `send-meta-conversion` | Token novo, KMS | Antigo revogado na F5 |
| OAuth do Google Agenda | Credencial do n8n | Workflows de SDR e de agendamento | Nova conexão OAuth no sistema novo. Refresh token cifrado com KMS | Credencial do n8n apagada na F5 |
| Segredo do webhook de agenda | `agent_configs.calendar_sync_secret` e nó do n8n | Sync de agenda | Descartar | Some com o workflow na F5 |
| `cron_key` | `app_config` | pg_cron chamando edge functions | Descartar | Some com o projeto |
| `OPENAI_API_KEY`, `META_ADS_TOKEN` | Edge Secrets | Edge functions | Secret Manager. Chaves novas, não copiadas | Antigas revogadas na F5 |

## Validação

O relatório do ETL, por tenant, traz para cada tabela: linhas lidas, gravadas, descartadas por regra e rejeitadas por erro. A conferência no T0 usa:

| Verificação | Critério |
|---|---|
| Contagem por tabela | Contagem de referência tirada no Supabase por fora do ETL = lidas = gravadas + descartadas por regra documentada. Rejeitadas = 0 |
| Excluídas na origem | Anti-join de IDs por tabela e tenant: nenhuma linha migrada no destino sem correspondente na origem. Contagem no relatório |
| Contatos | Telefones canônicos distintos em `conversations` ∪ `patients` = contatos criados. Uniões pelo nono dígito e pacientes duplicados unidos aparecem no relatório |
| Mensagens | Contagem por conversa igual, descontadas as "já recebidas". Amostra de 50 mensagens com hash de conteúdo igual |
| Agendamentos futuros | Lista igual à do Supabase, todos em `needs_reconciliation`. A checagem contra o Google é feita no passo 8 do T0 |
| Funil | Oportunidades por estágio iguais às do Supabase. Divergências de precedência listadas |
| Mídia | Quantidade, bytes e hash iguais aos objetos referenciados |
| Usuários | Todos os membros da clínica importados e com login testado por amostragem |
