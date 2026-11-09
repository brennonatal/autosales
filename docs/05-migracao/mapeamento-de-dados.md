# Mapeamento de dados

Como os dados de cada clínica da v0 (Supabase) são **importados** para a plataforma nova. Estratégia geral em [estrategia.md](estrategia.md).

O destino é o [Modelo de dados](../03-arquitetura/modelo-de-dados.md), fonte de verdade de tabelas, colunas e enums, e o modelo de [Configurações](../03-arquitetura/configuracoes.md). Os dois foram desenhados do zero e não têm tabela, coluna ou estado para acomodar a v0 ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). O ETL se adapta a eles. O que não tem destino é descartado com regra registrada ou fica como decisão em aberto, e tudo entra na [lista de perdas](#perdas-da-importação) que a clínica aceita antes do cutover. Regras de carga impostas pelo modelo em [Modelo de dados, importação](../03-arquitetura/modelo-de-dados.md#importação-da-v0).

Fontes do schema atual: `docs/02-arquitetura/banco-de-dados.md` do glow-hub-docs e o uso das tabelas no frontend (`src/routes/_app/*.tsx`, `src/contexts/AuthContext.tsx`). O levantamento coluna a coluna contra o banco real é atividade da F0. Onde a coluna exata não aparece nas fontes, o texto diz "coluna a confirmar".

Convenções desta página:
- **Proposta**: tudo o que descreve o destino.
- **A decidir**: item sem destino fechado. Bloqueia o ETL só se indicado. Status consolidado em [Pendências](../pendencias.md).
- **A confirmar na F0**: afirmação sobre o sistema atual que as fontes não sustentam por inteiro.
- Entidades sem equivalente no PRD estão marcadas com "fora do PRD" e devem entrar em [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md).

## Regras gerais do ETL

| Regra | Detalhe |
|---|---|
| Identificadores | Nenhum UUID da v0 é reaproveitado. Toda linha gravada pelo ETL, inclusive as derivadas (contatos vindos de `conversations`, identidades, `handoffs`, `attribution_touches`, `subscriptions`, `media_objects`, `memberships`, `domain_events` `*.migrated`), recebe UUIDv7 determinístico: tempo do `created_at` de origem, resto de `SHA-256(namespace ‖ tabela de origem ‖ id de origem ‖ finalidade)` ([regra](../03-arquitetura/modelo-de-dados.md#importação-da-v0)). Reexecutar gera o mesmo `id`. `migration.id_map` liga origem e destino. `clinics.id` gera o `tenant_id` |
| Idempotência | Upsert pelo `id` determinístico. Mensagens e `domain_events` entram com `INSERT ... ON CONFLICT DO NOTHING` |
| Escopo | Sempre por clínica (`--tenant <id>`). Nunca mistura tenants numa execução. Exceção: o passo global `platform_users` ([modos](#modos)) |
| Modos | `platform_users`, `config`, `full`, `reload` e `recovery`. Ver [modos](#modos) |
| Papel no destino | `autosales_importer`, sujeito a RLS, com `app.tenant_id` fixado por transação. `users` e `platform_roles` só por função `SECURITY DEFINER` estreita ([Dados e tenancy](../03-arquitetura/dados-e-tenancy.md)) |
| Leitura do Supabase | Papel de migração com `BYPASSRLS`. Todas as tabelas públicas têm RLS por `get_my_clinic_id()`, e um papel sem `BYPASSRLS` leria zero linhas sem erro. Conexão pelo pooler de sessão do Supavisor (porta 5432, IPv4): o host direto do banco só tem IPv6 sem o add-on de IPv4, e a saída do Cloud Run é IPv4. Toda a leitura de um tenant numa única transação `REPEATABLE READ READ ONLY`. O `now()` dessa transação fica em `migration.runs.source_watermark` só como registro. Nenhum modo filtra por ele: a diferença entre origem e destino é sempre por anti-join de IDs |
| Contagem de referência | Tirada por outro caminho (SQL como `postgres` no editor do Supabase), nunca pelo próprio ETL. Assim "0 lidas = 0 gravadas" não passa na validação |
| Execução | Cloud Run Job no projeto `autosales-prod` |
| Fora do ETL | `channel_accounts`, `integration_credentials`, `calendar_connections`, `calendar_mappings`, `config_releases` e `config_deployments`, usuários do Identity Platform, `scheduled_jobs`, credenciais de `ad_account_connections` e `conversion_api_connections`. Criados pelo runbook. Nenhum modo os altera. `channel_accounts` existe antes do primeiro `full` (T-7): `conversations` e `messages` apontam para ele |
| Registro e configuração | Escritos só pelo modo `config`, que roda uma vez em produção antes do T-7: `tenants` (`status = 'onboarding'`), `subscriptions`, `billing_customers`, `memberships`, registro (`locations`, `professionals`, `services`, `tags`, `funnels`, `funnel_stages`, `notification_recipients`), controle operacional importado (`notification_rules`, `kpi_alert_rules`, `notification_recipients.is_on_call`, todos com `enabled = false` até o [T0 passo 19](cutover-por-clinica.md#t0-janela)), `ad_account_connections` e `conversion_api_connections` (`status = 'pending'`, sem credencial) e o rascunho `config_drafts`, nunca um release. A publicação segue o ciclo normal ([Configurações, importação](../03-arquitetura/configuracoes.md#importação-da-v0)). Depois do `config`, mudanças na v0 entram pelo diff manual do T-1. `full`, `reload` e `recovery` nunca tocam `config_drafts` nem atualizam linha de registro: só inserem, com `ON CONFLICT DO NOTHING`, registro que surgiu na v0 depois do `config` (ex.: etiqueta nova), listado no relatório |
| Projeções | Não são importadas. `appointment_funnel_daily`, `appointment_volume_daily`, `staff_performance_daily`, `channel_metrics_daily` e `opportunities.current_appointment_id` são reconstruídas por janela depois da carga |
| Sem destino | Descartar com regra em `migration.losses` ou registrar como decisão em aberto. Nunca criar coluna ou estado no modelo novo para guardar o valor |
| Tempo | `timestamptz` copiados em UTC. `created_at` e `occurred_at` com a data de origem (relógio da retenção). Horários de funcionamento em JSON são interpretados em `America/Sao_Paulo`, gravado em `tenants.timezone` |
| Telefones | Ver [telefones](#telefones). Telefone nunca vira chave primária (PRD 5.1) |
| Dinheiro | `numeric` em reais vira inteiro em centavos com `currency = 'BRL'` |
| Rastreabilidade | `migration.id_map` (origem → destino, com `run_id`) e `migration.losses` (perdas e uniões). As tabelas de domínio não têm coluna de importação. Um `domain_event` `*.migrated` por agregado, com `id` determinístico, abre a timeline |
| Logs | O job registra contagens e IDs, nunca conteúdo, nome ou telefone |

### Modos

| Modo | Quando | O que faz |
|---|---|---|
| `platform_users` | Uma vez, antes do primeiro `config`. Idempotente | Passo global, fora do `id_map` de qualquer tenant: `auth.users`/`profiles` → `users` e `admin_users` → `platform_roles`. Só insere ou atualiza; nunca apaga. Nenhum modo de tenant toca essas tabelas |
| `config` | Uma vez por clínica em produção, antes do T-7 (ver [pré-requisitos](cutover-por-clinica.md#pré-requisitos)) | Tenant, assinatura, `memberships`, registro, controle operacional importado e `config_drafts` (regra em [Registro e configuração](#regras-gerais-do-etl)). Repetir só antes de a operação começar a reescrever o rascunho |
| `full` | T-1 e ensaios | Carga completa dos dados transacionais do tenant |
| `reload` | T0 passo 4. Também em nova carga depois de um abort antes do passo 7 | Upsert pelo `id` determinístico e anti-join de IDs por tabela contra a origem, sem apagar em bloco. Linha cuja origem sumiu: agendamento vira `cancelled` com `cancel_reason = 'source_deleted'` (o modelo não exclui agendamento); demais tabelas transacionais, exclusão da linha do ETL, com regra `source_deleted`. FK que impeça a exclusão falha a execução e vai para o relatório. Cobre exclusões físicas na origem (agendamento com action `delete` em `manage-appointment`, `agenda.tsx`; `doctors` e `schedules` em `medicos.tsx`; `procedure_durations` em `configurar-agente.tsx`) e mudanças que podem não mover `updated_at` (o painel grava `updated_at` pelo cliente, `crm.tsx`, e triggers e edge functions também alteram linhas). Registro que sumiu da origem não é apagado: vira `archived` pelo diff do T-1 |
| `recovery` | T0 passos 14 e 17, depois da troca do webhook | Só insere (`ON CONFLICT DO NOTHING`). Anti-join de IDs de origem do tenant contra `migration.id_map`, limitado a `messages`, mídia e contatos e conversas ausentes no destino. O volume é pequeno e a repetição é inofensiva. Nunca atualiza conversa, oportunidade, handoff ou agendamento que já existe no destino: depois da troca o sistema novo é o dono desse estado. Os derivados das conversas tocadas são fechados no [T0 passo 17](cutover-por-clinica.md#t0-janela) |

Nova tentativa depois de abort no passo 7 ou adiante, ou depois de um [rollback](cutover-por-clinica.md#rollback): o runtime já gravou linhas que apontam para as do ETL (`appointment_intents`, `calendar_busy_blocks`, `opportunity_state_history`, `handoffs`, `work_items`). O tenant é limpo em ordem de dependência do [modelo](../03-arquitetura/modelo-de-dados.md#convenções-deste-schema): saem as tabelas transacionais e as de runtime; ficam `tenants`, `subscriptions`, `billing_customers`, `memberships`, registro, controle operacional, `config_drafts`, releases e as tabelas fora do ETL. Depois, `full`.

### Telefones

| Uso | Regra |
|---|---|
| Chave de comparação | Forma canônica E.164. Celular brasileiro sempre com nono dígito: `55` + DDD + `9` + 8 dígitos. O `wa_id` que a Meta entrega para muitos números brasileiros vem sem o 9 (gravado em `conversations.lead_phone` por `glow_upsert_conversation`), e o número digitado em `patients.phone` costuma ter |
| Envio | Uma identidade por telefone canônico. `external_id_ciphertext` guarda o `wa_id` da inbound mais recente desse telefone, exatamente como recebido (é o que a Meta aceita no envio). Sem inbound, o número da conversa mais recente |
| Contato | Chave `(tenant_id, telefone canônico)`. `id` determinístico a partir de `patients.id`, se existir paciente com esse telefone; senão do hash do telefone canônico. Se um paciente aparece depois (ex.: no `reload`), as FKs são reapontadas para o `id` derivado do paciente |
| Conversa | A v0 tem uma conversa por `lead_phone` cru. Com e sem nono dígito (ex.: contato ativo por `whatsapp-send-template` com o número digitado e resposta com o `wa_id` da Meta), a mesma pessoa tem duas conversas, e o modelo exige `UNIQUE (tenant_id, channel_account_id, contact_identity_id)`. Regra: conversas do mesmo telefone canônico viram uma. Sobrevive a de `last_message_at` mais recente (empate: menor `id` de origem). Mensagens, handoffs, `conversation_read_cursors` e `attribution_touches` são reapontados para ela. Estado e `ai_mode`: os da sobrevivente, salvo handoff aberto em qualquer uma, que passa para a sobrevivente. Origem do lead: a da conversa mais antiga. Registro em `migration.losses` (`conversation_merge`) |
| Relatório | Quantas uniões de contato e de conversa aconteceram só por causa do nono dígito |

## Visão geral por tabela

Situação: **Importa** (com conversão), **Regenera** (o sistema novo recria a partir de outros dados), **Descarta** (perda registrada), **A decidir**.

| Tabela atual | Destino no modelo novo | Situação |
|---|---|---|
| `clinics` | `tenants`, `subscriptions`, `billing_customers`, registro `locations`; `clinic.*` e `locations[]` no rascunho | Importa dividida |
| `profiles` | `users` + `memberships` | Importa |
| `auth.users` | Identity Platform + `users.idp_uid` | Importa (import de hash) |
| `admin_users` | `users` + `platform_roles` (`platform_support_scoped`) | Importa com escopo reduzido, no passo global `platform_users` |
| `clinic_invites` | Nenhum (`invitations` nasce vazia) | Descarta |
| `app_config` | Nenhum | Descarta |
| `agent_configs` | `config_drafts` ([Configurações](../03-arquitetura/configuracoes.md#importação-da-v0)), `notification_recipients`, `conversion_api_connections` | Importa dividida |
| `whatsapp_instances` | `channel_accounts` (fora do PRD) + `integration_credentials` | Regenera pelo runbook |
| `message_templates` | `message_templates` (fora do PRD) | Regenera pela sincronização com a Meta |
| `conversations` | `contacts`, `contact_channel_identities`, `conversations`, `handoffs`, `attribution_touches`, `channel_sessions`, `contact_tags`, `opportunities` | Importa dividida |
| `messages` | `messages` + `message_contents` + `media_objects` + objeto no Cloud Storage | Importa |
| `conversation_reads` | `conversation_read_cursors` | Importa |
| `patients` | `contacts`, `contact_channel_identities`, `notes` | Importa com campos descartados |
| `doctors` | Registro `professionals` + `professionals[]` no rascunho | Importa |
| `schedules` | `professionals[].weekly_availability` no rascunho | Importa |
| `procedure_durations` | Registro `services` + `services[]` no rascunho | Importa |
| `appointments` | `appointments`, `notes` | Importa com conversão de status |
| `pending_appointments` | Nenhum | Descarta |
| `operator_tasks` | `work_items` | Regenera |
| `pipelines`, `pipeline_stages`, `opportunities` | `funnels`, `funnel_stages`, `opportunities`, `opportunity_state_history`, `notes` | Importa, com fusão de oportunidades abertas |
| `nps_responses` | `survey_responses` | A decidir (D5) |
| `referrals` | `referral_codes`, `tenant_referrals` | A decidir |
| `suggestions` (+ bucket `suggestion-attachments`) | `product_feedback` | A decidir |
| `ads_accounts`, `ads_config` | `ad_account_connections`, `marketing.budget` no rascunho | Importa só vinculação e tetos |
| `ads_metrics_daily`, `ads_suggestions`, `ads_decisions_log` | Nenhum | Descarta |
| `leads_<clinica>` (tabela legada de uma clínica) | Nenhum | Descarta |
| `vw_lead_marcos` | Projeção `appointment_funnel_daily` | Regenera |
| Bucket `wa-media` | Cloud Storage + `media_objects` | Importa |

## Conta e acesso

### `clinics`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `tenants.id` | UUIDv7 determinístico; vira o `tenant_id` de tudo |
| `name` | `tenants.name` | Cópia. Nome exibido pelo agente vem de `agent_configs.clinic_display_name` (`clinic.display_name`). `legal_name` e `tax_id` preenchidos pela operação |
| — | `tenants.status`, `status_reason` | `onboarding`, `status_reason = 'v0_import'` no `config`. No [T0 passo 13](cutover-por-clinica.md#t0-janela) passa ao estado que a assinatura implica: `active`, ou `restricted` se `subscriptions.status = 'past_due'`. `incomplete` e `cancelled` bloqueiam o passo 13 até decisão do dono do produto |
| — | Registro `locations` | Uma unidade por padrão (`label` = nome da clínica), referenciada por `locations[0]`. A v0 não tem cadastro de unidades: na clínica B (presencial por unidade, AGD-15) a operação cadastra as unidades a partir do briefing e do prompt |
| `plan` | `subscriptions.status` e `subscriptions.plan_id` | Ver tabela abaixo |
| `selected_plan` | `subscriptions.plan_id`, quando `plan` não traz o tier | Semântica a confirmar na F0 |
| `phone` | Nenhum | Descarta. O telefone que o paciente usa é o do `channel_accounts` |
| `city` | `locations[0].address.city` no rascunho | Regra em [Configurações](../03-arquitetura/configuracoes.md#importação-da-v0) |
| `is_courtesy`, `courtesy_reason` | `subscriptions.billing_mode = 'courtesy'`, `subscriptions.courtesy_reason` | Mantém a exclusão de métricas de receita. Motivo vazio na v0: `v0_courtesy` (o modelo exige motivo) |
| Campos de Stripe (coluna a confirmar) | `billing_customers.stripe_customer_id`, `subscriptions.stripe_subscription_id`, `billing_mode = 'stripe'` | Cópia de IDs externos, se houver assinatura |
| — | `subscriptions.billing_mode` | `courtesy` se `is_courtesy`; senão `stripe` se há ID de assinatura do Stripe; senão `manual_invoice`. Confirmar na F0 com o dono do produto |
| `trial_active`, `trial_ends_at` | Nenhum | Descartar. Produto não tem trial |
| `owner_name` | Nenhum | Descartar. O dono é a membership `owner` |
| `referral_code` | `referral_codes.code` | A decidir, junto com `referrals` |
| — | `tenants.timezone` | `America/Sao_Paulo` |

Conversão de `clinics.plan` (valores vistos no código, [dados-atuais.md](../01-estado-atual/dados-atuais.md#outros)):

| `clinics.plan` | `subscriptions.status` | Tier da v0 (entrada do de-para de plano) |
|---|---|---|
| `pending` | `incomplete` | `selected_plan`, se preenchido |
| `start`, `pro`, `clinica`, `enterprise` | `active` | O próprio valor |
| `active` | `active` | `selected_plan`. Sem valor: decisão do dono do produto na F0 |
| `expired`, `cancelled` | `cancelled` | `selected_plan` |
| `payment_failed` | `past_due` | `selected_plan` |

Os planos novos (`plans.code`, entitlements) são outros e estão em aberto ([F-COB-02](../02-requisitos/catalogo-de-features.md#conta-e-cobrança-cob), [Configurações, entitlements](../03-arquitetura/configuracoes.md#entitlements-por-plano)). `subscriptions.plan_id` sai de um de-para tier da v0 → plano novo, fechado com essa decisão. Se a clínica perder capacidade que usa hoje, a diferença vira `entitlement_overrides` com motivo, até a renegociação. Bloqueante do ETL da clínica: de-para fechado.

Clínica de cortesia fica `active`, com `billing_mode = 'courtesy'`. Valor fora da lista (`SELECT DISTINCT plan` na F0) bloqueia o ETL da clínica.

### `auth.users` → Identity Platform

Decisão em [ADR-0009](../adr/0009-identity-platform.md).

| Item | Transformação |
|---|---|
| `id` | Vira o `uid` (localId) no Identity Platform e `users.idp_uid`. `users.id` é UUIDv7 determinístico, ligado em `migration.id_map` |
| `email`, `email_confirmed_at` | `email`, `emailVerified` |
| `encrypted_password` (bcrypt) | Import com algoritmo `BCRYPT`. Usuário entra com a senha atual |
| Sessões e refresh tokens | Não migram. Todos fazem login de novo no console novo |
| `raw_user_meta_data` | Não migra. O que o trigger `handle_new_user` usava já está em `clinics` e `profiles` |
| Contas sem senha (só convite ou OAuth) | A decidir na F0 após levantamento. Fallback: link de definição de senha |
| MFA | Não existe hoje. Owner cadastra MFA no primeiro login, conforme política em [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md) |

O `importUsers` do Identity Platform não tem modo de teste. A validação do arquivo é feita por script próprio (hash bcrypt `$2a$`/`$2b$`, e-mails únicos, `uid` em formato UUID), e o import real é ensaiado com contas de teste no projeto de staging.

Pendência herdada: contas criadas manualmente com senha inicial (`SECURITY.md`, pendência 2). Destino: importadas sem hash de senha, com link de redefinição enviado antes do cutover ([segurança](../03-arquitetura/seguranca-e-lgpd.md#mfa)). O modelo não ganha coluna para isso. Lista levantada na F0.

### `profiles`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `users.id` (determinístico) | `users.idp_uid` = `auth.users.id`. Gravado no passo global `platform_users` |
| `full_name` | `users.display_name` | Cópia |
| `clinic_id` | `memberships.tenant_id` | Uma membership por perfil com clínica, gravada pelo modo `config`. Perfil sem clínica não migra |
| `role` | `memberships.role` | A decidir: valores distintos levantados na F0. Proposta: quem criou a clínica vira `owner`; demais viram `staff`. `read_only` não tem origem |

Perfis de "clínica vazia" criados pelo trigger para membros de equipe (`docs/03-operacao/onboarding-clinica.md`) não migram. O ETL ignora clínicas sem `whatsapp_instances`, sem conversas e sem membros além do criador, depois de conferência manual.

### `admin_users`

Viram `users` com `platform_roles.role = 'platform_support_scoped'`, no passo global `platform_users` ([modos](#modos)), nunca no escopo de um tenant. O acesso irrestrito de `is_admin()` não é reproduzido (PRD 1.1, `platform_operator`). Acesso amplo de suporte fica para um fluxo com justificativa e auditoria, descrito em [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md).

### `clinic_invites` e `app_config`

- `clinic_invites`: descartar convites. A tela de convite do painel atual simula o envio (`usuarios.tsx` mostra só um aviso), então não há fluxo real a preservar. Convites pendentes, se existirem, são refeitos no sistema novo.
- `app_config` (`cron_key`): descartar. Rotinas passam a ser chamadas pelo Cloud Scheduler com identidade de serviço.

## Configuração do agente

### `agent_configs`

A tabela mistura persona, agenda, automações, integrações e segredos. No modelo novo isso se divide em seções do rascunho de configuração (`clinic`, `agent.persona`, `agent.policy`, `scheduling`, `automations`, `channels`, `marketing`), registro (`notification_recipients`), controle operacional (`notification_rules`, `kpi_alert_rules`, `notification_recipients.is_on_call`, gravados desligados pelo modo `config` e ligados no T0 passo 19) e conexões (`conversion_api_connections`, `pending` e sem credencial). O mapeamento campo a campo, inclusive o que é descartado, está em [Configurações, importação da v0](../03-arquitetura/configuracoes.md#importação-da-v0), fonte única. Credenciais seguem a seção [Credenciais](#credenciais): `meta_capi_token` não é copiado (token novo, antigo revogado na F5).

O rascunho importado não vai ao ar sozinho. Persona, policy, `knowledge` e `handoff` são reescritos pela operação a partir do prompt da clínica (conteúdo só no repositório privado), avaliados e aprovados pela clínica antes do [T0 passo 9](cutover-por-clinica.md#t0-janela).

### `whatsapp_instances`

Não é lida pelo ETL. Os valores servem de entrada para o cadastro do canal pelo runbook no T-7.

| Campo atual | Destino | Transformação |
|---|---|---|
| `phone_number_id`, WABA (colunas a confirmar) | `channel_accounts.phone_number_id`, `waba_id` (fora do PRD) | `provider = 'whatsapp_cloud'`, `onboarding_mode = 'own_app'` (cada clínica da v0 tem app próprio) |
| Número | `channel_accounts.display_phone_masked` | Só os últimos 4 dígitos |
| `access_token` (texto puro) | `integration_credentials` (`kind = 'access_token'`), via `channel_accounts.credential_ref` | Preferência: token novo de System User gerado na janela. Cópia cifrada do atual só como fallback. [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md) |
| App Secret do app da Meta (hoje fora do banco) | `integration_credentials` (`kind = 'app_secret'`), via `channel_accounts.app_secret_ref` | Valida a assinatura do webhook da clínica. Rotação: ver [credenciais](#credenciais) |
| Status | `channel_accounts.status` (`connection_status`) | Não copiado. `pending` no cadastro; recalculado pela Graph API |
| — | `channel_accounts.verify_token_hash` | Verify token gerado novo |

### `message_templates`

Não são copiados linha a linha. A sincronização com a Meta, depois do cadastro do canal, cria o registro `message_templates` (nome, idioma, categoria, `components`, `status`). A tabela da v0 só serve para casar vínculos.

| Campo atual | Uso na importação |
|---|---|
| `meta_template_name`, `language` | Chave para casar com o template sincronizado. Alimenta `channels.template_bindings.*` no rascunho e `messages.message_template_id` das mensagens importadas |
| `name`, `body_text` | Descarta. O corpo vem da Meta |
| Status de aprovação | Descarta. Há registros aprovados na Meta que seguem "pendente" no banco da v0 (`whatsapp-cloud-api.md`) |

Templates vivem na WABA da clínica e não mudam com a importação. Template da v0 sem par na Meta vai para o relatório.

## Atendimento

### `conversations`

Uma linha atual por telefone cru e clínica (`glow_upsert_conversation`). Gera várias entidades.

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `conversations.id` | UUIDv7 determinístico. Duas conversas do mesmo telefone canônico viram uma ([telefones](#telefones), `conversation_merge`) |
| — | `conversations.channel_account_id` | O canal cadastrado no T-7 (um número por clínica na v0) |
| `lead_phone` | `contact_channel_identities` (`provider = 'whatsapp'`) + `conversations.contact_identity_id` | Ver [telefones](#telefones). `external_id_hash` + `external_id_ciphertext`, `display_hint` |
| `lead_name` | `contacts.display_name`, `name_source = 'import'` | Cópia se o contato ainda não tiver nome. Remove `=` no início (bug do `=` literal nas ferramentas do n8n, presente desde o início e corrigido em 03/11/2026; `CHANGELOG.md`, `armadilhas-e-incidentes.md`) |
| `status` | `conversations.state` + `opportunities.state` | Ver [conversão de status](#conversões-de-status). `state_changed_at` = `last_message_at` |
| `ai_paused` | `conversations.ai_mode` + `handoffs` | `false`: `ai_mode = 'auto'`. `true` com `status = 'em_andamento'`: `ai_mode = 'handoff'` e um handoff aberto, `reason_code = 'staff_takeover'`, `requested_by_type = 'staff'`, `status = 'assigned'` se há `assumed_by`, senão `open`. `true` com status terminal: ver [precedência](#conversationsstatus) |
| `assumed_by`, `assumed_at` | `handoffs.assigned_user_id`, `assigned_at`; `conversations.assignee_user_id` se o handoff está aberto | `user_id` traduzido por `migration.id_map` |
| `assumed_at`, `returned_at` | `handoffs` | Par preenchido com a IA ativa cria handoff `closed`, `close_reason = 'returned_to_agent'`. Só o último ciclo é recuperável |
| `bot_loop_detected` | `handoffs`, `reason_code = 'automated_sender_loop'`, `requested_by_type = 'system'` | `ai_mode = 'handoff'`, `state = 'waiting_human'`. Com status terminal: ver [precedência](#conversationsstatus) |
| `tags` | `tags` + `contact_tags` (etiqueta é do contato) | Depois da limpeza de `=` e da conversão em [etiquetas](#etiquetas) |
| `lead_source`, `ad_ctwa_clid` e campos de `referral` (`source_id`, `headline`, `body`) | `attribution_touches` (`source`, `click_id`, `external_ad_id`, `referral_headline`) | Ver [origem do lead](#origem-do-lead). `referral.body` descarta |
| `window_expires_at` | `channel_sessions` | Não copiado. `last_inbound_at` = última inbound importada; `window_expires_at` = + 24h |
| `last_message_at` | `conversations.last_message_at` | Cópia |
| — | `last_inbound_at`, `last_outbound_at`, `awaiting_reply_since` | Derivados das mensagens importadas. `awaiting_reply_since` = inbound sem outbound posterior. Alimenta a fila de trabalho desde o T0 |
| `last_message_preview`, `last_message_role` | Nenhum | Descarta. Derivados |
| Marcadores de lembrete e follow-up enviados (colunas a confirmar) | Usados para gerar `scheduled_jobs` | Ver [jobs agendados](#jobs-agendados). Bloqueante: precisa ser levantado na F0 |

Toda conversa gera uma oportunidade no modelo novo (proposta): a da v0, se existir para o contato, ou uma nova no funil de `crm.intake_funnel_id`, com o estado da [conversão](#conversationsstatus). Assim o quadro do funil e os relatórios cobrem o mesmo universo de contatos que o funil por status da v0. Conversa nova trazida pelo `recovery` recebe a oportunidade no fechamento do [T0 passo 17](cutover-por-clinica.md#t0-janela).

### `messages`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `messages.id` | UUIDv7 determinístico |
| `conversation_id` | `messages.conversation_id` | Cópia, ou a sobrevivente da união de conversas ([telefones](#telefones)) |
| — | `messages.channel_account_id` | O da conversa |
| `role` + `is_human` | `direction` + `sender_type` | `user` → `inbound`/`contact`. `assistant` ou `agent` com `is_human = true` → `outbound`/`staff`. `assistant` ou `agent` sem humano → `outbound`/`agent`, salvo mensagem de rotina: template igual a `agent_configs.followup_template_name` (`send-followups`) ou texto igual a `nudge_1h_body`/`nudge_5h_body` (`send-nudges`) → `outbound`/`automation`. Critério confirmado na F0; se não for confiável (ex.: corpo personalizado por contato), tudo fica `agent` e entra na lista de perdas (`automation_authorship_unknown`). `tool` (registro interno de ferramenta) descarta, regra `tool_message`; confirmar na F0 |
| — | `sender_user_id` | Nulo, salvo se a F0 achar na v0 quem da equipe enviou |
| Horário (`created_at`, coluna a confirmar) | `occurred_at` | Cópia |
| `content` | `message_contents.body` | `message_contents.occurred_at` = `messages.occurred_at`. Rótulos automáticos de mídia ("Mensagem de voz", "Imagem") não viram texto: o tipo já está em `content_type` |
| `message_type` | `messages.content_type` | Texto → `text`; `audio`, `image`, `video`, `document`, `template` → mesmo valor. Outro valor → `unsupported`, contado no relatório |
| `template_name` | `messages.message_template_id` | Casado por nome e idioma com o template sincronizado. Sem par: nulo, contado no relatório |
| `media_path` | `media_objects` + `messages.media_object_id` | Ver [mídia](#mídia) |
| `status` | `send_state` + `delivery_state` (só outbound) | `send_state = 'sent'` e `delivery_state` igual (`sent`, `delivered`, `read`); `failed` → `send_state = 'failed'`, `delivery_state = 'failed'`. Inbound: ambos nulos |
| ID da Meta (`wamid`) | `provider_message_id` | Cópia. **Bloqueante da F0:** confirmar que `messages` guarda o `wamid` |
| Transcrição de áudio e descrição de imagem | `message_contents.transcript`, `media_description` | Hoje geradas no n8n. Verificar na F0 se ficam em `messages`. Se não ficam, não há o que importar |
| — | `turn_id`, `outbound_key`, `pricing_*`, `config_release_id` | Nulos. Não existem na v0 |

Mensagens entram com `INSERT ... ON CONFLICT DO NOTHING`, sem alvo: cobre o `id` e a chave única de dedup (`tenant_id`, `channel_account_id`, `provider_message_id`). Uma mensagem que o sistema novo já recebeu com `id` próprio (ex.: reenvio da Meta durante a troca de URL) não é rejeitada: conta como "descartada por regra (já recebida)". Se o `wamid` não existir no Supabase, a dedup na janela da troca usa (`conversation_id`, horário, hash do conteúdo).

### `conversation_reads`

Vira `conversation_read_cursors` (`last_read_at` por usuário e conversa), com `user_id` e `conversation_id` traduzidos por `migration.id_map`. Usado pelo contador de não lidas.

## Clientes e agenda

### `patients`

Contato do PRD. Coleta mínima conforme PRD 10.2 e [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md).

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `contacts.id` | UUIDv7 determinístico. Regra de união em [telefones](#telefones) |
| `full_name` | `contacts.display_name`, `name_source = 'import'` | Cópia |
| `phone` | `contact_channel_identities` | Mesma regra de `conversations` |
| `email` | `contact_channel_identities` com `provider = 'email'` | Cifrado. Só se `privacy.contact_optional_fields` contiver `email` (D1). Senão, descarta |
| `notes` | `notes` com `contact_id`, `author_type = 'import'` | Cópia. Pode conter dado de saúde espontâneo (PRD 1.3) |
| `cpf`, `rg` | Nenhum | **Descarta** (proposta, ADR-0019) |
| `address` | Nenhum | Descarta (proposta). Fora da coleta mínima |
| `birth_date`, `city` | `contacts.birth_date`, `contacts.city` | Só se a D1 os mantiver (`privacy.contact_optional_fields`). Senão, descarta |
| `profession`, `instagram` | Nenhum | Descarta. O modelo novo não tem esses campos |
| `created_at` | `contacts.created_at`; `first_seen_at` | `first_seen_at` = o menor entre `created_at` e a primeira mensagem do contato |
| — | `contacts.contact_type` | `prospect`, salvo etiqueta de [não-paciente ou teste](#etiquetas). "Paciente" não é tipo: é quem tem agendamento `attended` |

**Pacientes com o mesmo telefone canônico no tenant.** Sobrevive o de `created_at` mais antigo (empate: menor `id`). Campos vazios do sobrevivente são preenchidos pelos outros. Os `appointments` dos demais são reapontados para o sobrevivente. O relatório traz quantos pacientes foram unidos e quantos agendamentos foram reapontados.

### `doctors` e `schedules`

| Atual | Destino | Transformação |
|---|---|---|
| `doctors.id`, `full_name`, `is_active` | Registro `professionals` (`id` determinístico, `display_name`, `status` `active`/`archived`) | Cópia |
| `doctors.specialty` | `professionals.headline` | Cópia |
| `doctors.email`, `doctors.phone` | Nenhum | Descarta ([Configurações](../03-arquitetura/configuracoes.md#importação-da-v0)). Se o profissional usa o console, liga a `users` por `professionals.user_id` |
| — | `professionals[]` no rascunho (`location_ids`, `service_ids`, `agent_bookable`) | `location_ids` = a unidade padrão, ou as unidades em que o profissional atende (clínica B, preenchido pela operação). `service_ids` preenchido pela operação com a clínica (a v0 não liga profissional a serviço) |
| `schedules` (`day_of_week`, `start_time`, `end_time`, `slot_duration_minutes`, `is_active`) | `professionals[].weekly_availability` no rascunho | Regra em [Configurações](../03-arquitetura/configuracoes.md#importação-da-v0), que prevalece. `slot_duration_minutes` descarta |
| — | `calendar_mappings` | Criado pelo runbook após a reconexão do Google, ligando profissional ao calendário |

### `procedure_durations`

Registro `services` e `services[]` no rascunho saem do modo `config`, pela regra única de [Configurações, importação da v0](../03-arquitetura/configuracoes.md#importação-da-v0) (casamento com `agent_configs.services`, serviço sem duração, duração sem serviço, arredondamento de `duration_min`). O registro ativo já serve à agenda manual; o agente só oferece o serviço depois que o release com `services[]` é publicado ([Configurações, três classes](../03-arquitetura/configuracoes.md#três-classes-de-dado)). `services[].price_info` não tem origem no banco: preços estão no prompt e entram pela reescrita da configuração, com aprovação da clínica. Até lá, `on_request`.

### `appointments`

| Campo atual | Destino | Transformação |
|---|---|---|
| `id` | `appointments.id` | UUIDv7 determinístico |
| `patient_id` | `contact_id` | Cópia, ou o sobrevivente da união de pacientes |
| `doctor_id` | `professional_id` | Cópia |
| — | `service_id` | **A decidir, bloqueia o ETL** (`NOT NULL` no modelo; não há serviço no agendamento atual). Decisão por clínica na F0. Proposta: (a) um serviço do registro indicado pela clínica como o da avaliação; ou (b) serviço "Avaliação" criado pelo modo `config`, `id` determinístico (`namespace ‖ tenant ‖ 'import_service'`), `default_duration_min` nulo, `status = 'archived'` e fora de `services[]`, para o agente e a agenda manual não o oferecerem |
| `start_time`, `end_time` | `starts_at`, `ends_at`; `blocked_from`, `blocked_until` iguais | UTC. A v0 não tem buffer |
| — | `timezone` | `tenants.timezone` |
| `status` | `status`, `status_changed_at` + campos de presença | Ver [conversão de status](#appointmentsstatus) |
| ID do evento no Google (coluna a confirmar) | `provider_event_id` | Cópia. `calendar_mapping_id` preenchido no passo 8 do T0, pelo profissional |
| `meet_link` | `appointments.meeting_url` | Cópia |
| — | `appointments.mode`, `location_id` | Proposta: `online` com `meet_link`; `in_person` sem, com `location_id` da unidade padrão (clínica B: unidade indicada pela operação). Confirmar na F0 se existe agendamento presencial |
| `notes` | `notes` com `appointment_id`, `author_type = 'import'` | Cópia. Conteúdo sensível. O agendamento não tem coluna de texto |
| — | `opportunity_id` | A oportunidade do contato, se aberta no momento do agendamento; senão nulo |
| — | `idempotency_key` | `import:<id de origem>` |
| — | `created_via` | `import` |
| — | `last_verified_at` | Preenchido no passo 8 do T0 |

### `pending_appointments`

Legado do fluxo original, fora do uso. Descarta.

### `operator_tasks`

Tarefas `reminder_24h` do painel D-1. Não são importadas. O equivalente no modelo novo é o `work_items` de `kind = 'attendance_confirmation'`, criado pelo job `attendance_confirmation_due` a partir dos agendamentos futuros, conforme `scheduling.confirmation_lead_h`. Aparece na tela Hoje ([UX, Operar](../03-arquitetura/ux-e-interface.md#operar)). Tarefas abertas no momento do cutover são conferidas manualmente no T0.

## CRM

### `pipelines`, `pipeline_stages`, `opportunities`

O CRM atual tem até 3 funis por clínica, com estágios livres e `opportunities.status` em `open`, `won`, `lost` (derivado de `is_won`/`is_lost` do estágio, `crm.tsx`). O modelo novo tem `funnels` e `funnel_stages`, cada etapa com `canonical_state` ([Modelo de dados](../03-arquitetura/modelo-de-dados.md#funnels-e-funnel_stages)), e uma oportunidade aberta por contato.

| Campo atual | Destino | Transformação |
|---|---|---|
| `pipelines` (`name`, `is_default`, `position`) | Registro `funnels` (`name`, `position`, `status = 'active'`); `is_default` vira `crm.intake_funnel_id` no rascunho | Cópia |
| `pipeline_stages` (`name`, `position`, `is_won`, `is_lost`) | Registro `funnel_stages` (`name`, `position`, `canonical_state`) | Ver tabela de estágios |
| `opportunities.id` | `opportunities.id` | UUIDv7 determinístico. Várias abertas do mesmo contato: fusão ([regra](../03-arquitetura/modelo-de-dados.md#importação-da-v0)). Proposta, válida enquanto a unique for por contato: depende da contagem da F0 e da D9 ([Modelo, em aberto](../03-arquitetura/modelo-de-dados.md#em-aberto)) |
| `conversation_id`, `lead_name`, `lead_phone` | `contact_id` | Contato pela conversa. Sem conversa, pelo telefone canônico. Nome e telefone não ficam na oportunidade |
| `stage_id`, `pipeline_id`, `position` | `stage_id`, `funnel_id` + `state` | Ver precedência abaixo. `position` dentro da etapa descarta |
| `status` | `state`, `lost_reason`, `closed_at` | Ver precedência abaixo. `lost_reason` vem da [conversão](#conversationsstatus); estágio perdido sem outra fonte: `other`. `closed_at` = última atualização na origem |
| — | `qualified_at` | Preenchido quando o estado final é `qualified` ou posterior: horário da entrada no estágio, se a v0 tiver; senão `updated_at` da origem |
| — | `origin_touch_id` | O `attribution_touches` de primeiro toque do contato |
| `procedure` | `service_interest_id` | Texto livre. Liga a `services` se o nome bater; senão vira `notes` com `opportunity_id` |
| `value` | `estimated_value_minor`, `currency = 'BRL'` | Conversão para centavos |
| `objection`, `expected_close_date`, `notes` | `objection`, `expected_close_on`, `notes` com `opportunity_id` | Cópia |
| — | `owner_user_id`, `priority_score` | Nulos. Prioridade recalculada pelo sistema |
| Histórico de movimentação | Não existe hoje | `opportunity_state_history` começa com uma linha `actor_type = 'import'` e o evento `opportunity.migrated` |

**Precedência para `opportunities.state`.** Duas fontes podem divergir: o estágio do funil e o `conversations.status` (ex.: conversa `agendado` com oportunidade em "Perdido"). Ordem:

1. Estágio final (`is_won`, `is_lost`) ou `opportunities.status` `won`/`lost`.
2. Estado derivado de `conversations.status` ([conversão](#conversationsstatus)).
3. Estado do estágio aberto.

Estados de agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) não saem dessa precedência: são projeção de `appointments` ([Oportunidade](../03-arquitetura/modelo-de-dados.md#oportunidade)) e são recalculados a partir dos agendamentos importados depois do passo 8 do T0. Estágio ou status que implica estado de agenda sem agendamento correspondente (ex.: card movido à mão para "Avaliação agendada" ou "Compareceu", ou agendamento apagado na v0) entra como `qualified`, com `qualified_at`, e vai para o relatório e a lista de perdas com a regra `booking_state_without_appointment`.

Cada divergência entre as fontes vai para o relatório do ETL e é revisada no T-1.

**Estágios do funil padrão** (`docs/03-operacao/onboarding-clinica.md`):

| Estágio atual | `canonical_state` |
|---|---|
| Novo | `new` |
| Em atendimento | `engaged` |
| Qualificado | `qualified` (grava `qualified_at`) |
| Avaliação agendada | `booked` |
| Compareceu | `attended` |
| Ganho | `won` |
| Perdido | `lost` |

O nome da etapa é dado da clínica e vem como está. O `canonical_state` é o que o modelo novo usa nas regras.

Estágios customizados criados pelas clínicas: mapeados um a um na F0 com a clínica. Estágio sem mapeamento bloqueia o ETL daquela clínica. O modelo exige etapa ativa para `new`, `engaged`, `booked`, `attended` e `lost` em todo funil ativo ([funis](../03-arquitetura/modelo-de-dados.md#funnels-e-funnel_stages)). Funil da v0 sem alguma delas ganha a etapa faltante no fim, com nome combinado com a clínica, e o caso entra no relatório.

## Relacionamento e tráfego

| Tabela | Destino | Observação |
|---|---|---|
| `nps_responses` (`patient_id`, `score`, `comment`, `responded_at`) | `survey_responses` | A decidir (D5). O destino exige `appointment_id`, que a v0 não tem. Proposta: ligar ao último agendamento passado do contato antes de `responded_at`; sem agendamento, descarta. `sent_at` = `responded_at` |
| `referrals` (`status`: `pending`, `converted`, `rewarded`) e `clinics.referral_code` | `referral_codes`, `tenant_referrals` (`pending`, `qualified`, `rewarded`, `void`) | A decidir (F-COB-06). Se importar: `converted` → `qualified`; só indicações em que as duas clínicas existem na plataforma nova |
| `suggestions` (+ anexos) | `product_feedback` | A decidir (F-BAS-03). Proposta: exportar para o backlog do produto e não importar como dado do tenant |
| `ads_accounts` | `ad_account_connections` | Só a vinculação, `status = 'pending'`. Token cadastrado de novo, cifrado |
| `ads_config` | `marketing.budget` no rascunho | Regra em [Configurações](../03-arquitetura/configuracoes.md#importação-da-v0): `autopilot_enabled` descarta, `marketing.autonomy_level = L0`. Valores revistos na ativação do P1 |
| `ads_metrics_daily` | Nenhum | Descarta. Vazia no último levantamento. `campaign_metric_snapshots` é ressincronizada da Meta quando o módulo for ativado |
| `ads_suggestions`, `ads_decisions_log` | Nenhum | Descarta (proposta). Geradas sem dados de métrica. Exportadas para arquivo se tiverem conteúdo |

## Legado

- `leads_<clinica>` (tabela legada de leads de uma clínica): fora do fluxo atual e tem coluna de CPF. Descarta. Fica só no backup final até o fim da retenção (ADR-0019).
- `vw_lead_marcos`: não é importada. A projeção `appointment_funnel_daily` é reconstruída a partir dos dados importados e validada contra ela no T+1, para um período anterior ao cutover. Compara os marcos que existem nos dois; diferença explicada pela conversão de estados vai para o relatório.

## Conversões de status

### `conversations.status`

O status da v0 mistura atendimento e desfecho comercial. No modelo novo isso se divide em `conversation_state` e `opportunity_state` ([enums](../03-arquitetura/modelo-de-dados.md#estados-e-enums)). Nenhum valor em português sobrevive.

| Status atual | `conversations.state` | `opportunities.state` | Observação |
|---|---|---|---|
| `em_andamento` | `active` (`waiting_human` se `ai_paused` ou `bot_loop_detected`) | Do estágio do funil; `engaged` se não houver | |
| `agendado` | `resolved` | `booked`; `attendance_confirmed` se o agendamento tem presença confirmada; `attended` se `concluido` | Estados de agenda da oportunidade são projeção de `appointments` ([Oportunidade](../03-arquitetura/modelo-de-dados.md#oportunidade)). Recalculados depois do passo 8 do T0 |
| `sem_interesse` | `resolved` | `lost`, `lost_reason = 'not_interested'` | |
| `perdido` | `resolved` | `lost`, `lost_reason = 'no_response'` | Inclui o "perdido após 5 dias sem resposta" da rotina `mark-lost-inactive` |
| `descartado` | `resolved` | `lost`, `lost_reason = 'not_a_patient'` | `contacts.contact_type = 'non_patient'`, `non_patient_reason` da etiqueta ou `other` |

**Pausa com status terminal.** `ai_paused` ou `bot_loop_detected` com status `agendado`, `sem_interesse`, `perdido` ou `descartado`: o handoff é criado já `closed`, `close_reason = 'resolved_by_staff'`, `closed_at` = `last_message_at`, e a conversa fica `resolved` com `ai_mode = 'auto'`. O modelo não tem `resolved` com handoff aberto. O caso vai para o relatório.

Estados `open`, `understanding`, `action_pending`, `suspended_opt_out` e `failed_safe` não têm origem. Opt-out não é registrado hoje.

**Consentimento dos importados (proposta, bloqueia o ETL).** A elegibilidade de envio (F-PRV-01) exige consentimento e trata a falta como exclusão ([Configurações, automações](../03-arquitetura/configuracoes.md#automações-automations)). Sem linha, todo reengajamento gerado no T0 passo 18 terminaria `skipped`, e F-AUT-01, F-AUT-02 e F-AUT-08 parariam. Regra: o `full` grava, por contato importado que não é `test` nem `non_patient`, um `consent_records` `action = 'grant'`, `source = 'import'`, `recorded_by_type = 'system'`, `occurred_at` = `first_seen_at`, e o `contact_consents` correspondente, para a finalidade `service` e, se a D3 permitir, `relationship`. A `basis` é a definida na D3 ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md), ADR-009 do PRD). Nenhuma linha de `marketing`. Sem a D3 fechada, o ETL da clínica não roda.

### `appointments.status`

O `confirmado` atual significa "paciente confirmou presença" (marcado pela equipe no painel D-1, `agenda.tsx`). No PRD, `confirmed` significa "reserva verificada no provider" (PRD 4.3). Os conceitos são diferentes. O ETL roda antes de o sistema novo ter credencial do Google, então nenhum agendamento futuro sai do ETL como `confirmed`.

| Status atual | Condição | Status no ETL | Depois do passo 8 do T0 |
|---|---|---|---|
| `agendado` | Futuro | `needs_reconciliation` | Evento ativo no Google pelo `provider_event_id`: `confirmed`, `attendance_confirmed_at` nulo. Evento cancelado: `cancelled`. Sem `provider_event_id` ou evento não encontrado: resolução manual |
| `confirmado` | Futuro | `needs_reconciliation` | Igual ao anterior, com `attendance_confirmed_at` = data da migração e `attendance_confirmation_source = 'import'` |
| `agendado` | Passado | `confirmed` | Histórico, não verificado no provider (`last_verified_at` nulo). Presença desconhecida, não vira `no_show`. Sobreposição: regra `appointment_overlap` |
| `confirmado` | Passado | `confirmed` | Histórico. `attendance_confirmed_at` = data da migração, `attendance_confirmation_source = 'import'` |
| `cancelado` | Qualquer | `cancelled` | |
| `concluido` | Qualquer | `attended` | `attendance_source = manual_verified`. A decidir se o registro antigo atende ao critério do PRD 5.4 |

Agendamento sem evento no Google pode existir hoje: o painel grava antes de sincronizar e só avisa quando a sincronização falha (`agenda.tsx`).

**Exceção à state machine do PRD 4.3.** O ETL grava `confirmed`, `attended` e `cancelled` direto, sem as transições (`pending_provider → confirmed` exige verificação no provider; `attended` exige `confirmed`). Só vale para `created_via = 'import'`; `last_verified_at` nulo marca o histórico não verificado. Registrada na [revisão do PRD](../02-requisitos/revisao-do-prd.md) e no [modelo, Agenda](../03-arquitetura/modelo-de-dados.md#agenda-1).

**Histórico e Reativação (REL-03, F-AUT-08).** Na v0, a lista de reativação é quem tem agendamento passado `confirmado` e nenhum futuro `agendado`/`confirmado` (`relacionamento.tsx`). No modelo novo, "paciente" é quem tem agendamento `attended`, e `concluido` é pouco usado na v0. Sem regra, o segmento e a classificação de paciente saem quase vazios no T0. Decisão em aberto, ligada ao PRD 5.4:

| Opção | Efeito |
|---|---|
| (a) Proposta | F-AUT-08 e a classificação de paciente contam também agendamento passado `confirmed` com `created_via = 'import'` e `attendance_confirmed_at` preenchido (o `confirmado` passado da v0). Nada muda no estado gravado |
| (b) | `confirmado` passado vira `attended` com `attendance_source = 'manual_verified'`. Exige aceitar que a confirmação de presença da v0 vale como comparecimento |

O roteiro de aceite confere REL-03 com os dados importados ([checagem de paridade](estrategia.md#checagem-de-paridade)).

### Etiquetas

| Etiqueta atual | Destino |
|---|---|
| Qualquer etiqueta com `=` no início | `=` removido antes da conversão (mesmo bug de `lead_name`; `armadilhas-e-incidentes.md`) |
| `lead`, `agendado`, `perdido`, `descartado` | Não migram. Derivadas dos estados |
| `recrutamento`, `fornecedor`, `prospeccao` | `contacts.contact_type = 'non_patient'`, `non_patient_reason` = `job_applicant`, `supplier`, `sales_pitch` |
| `teste` | `contacts.contact_type = 'test'`. Excluído de métricas e automações, como hoje |
| Etiquetas de campanha e demais | Registro `tags` (nome da v0, `tone` padrão do design system) + `contact_tags` |

### Origem do lead

Hoje `lead_source` é gravado uma vez, na primeira mensagem (`banco-de-dados.md`), e `anuncio_meta` sem `ad_ctwa_clid` é identificado pela mensagem padrão (`relatorio-semanal.md`). As colunas `capture_method` e `confidence` são proposta de mapeamento. A regra atual de detecção de `site_google` é confirmada na F0.

| `lead_source` atual | `attribution_touches.source` | `capture_method` | `confidence` |
|---|---|---|---|
| `anuncio_meta` com `ad_ctwa_clid` | `meta_ads` | `ctwa_referral` | `high` |
| `anuncio_meta` sem `ad_ctwa_clid` | `meta_ads` | `message_text` | `low` |
| `site_google` | `website` | `message_text` (a confirmar na F0) | `low` |
| `organico` | `organic` | `default` | `low` |
| `contato_ativo` | `outbound` | `staff_action` | `high` |
| Nulo (conversa anterior a 06/11/2026) | `unknown` | `default` | `low` |

Uma linha por contato, com `is_first_touch = true`, `conversation_id` da conversa de origem e `occurred_at` = criação da conversa. `opportunities.origin_touch_id` aponta para ela. Nada é inferido para conversas sem registro (SYS-MKT-03).

## Jobs agendados

Hoje lembretes e follow-ups são calculados pelas rotinas a partir do estado das conversas, sem fila. No modelo novo são linhas em `scheduled_jobs`, com os parâmetros do release publicado (`automations.*`), não os da v0.

| Rotina da v0 | `job_kind` no modelo novo | Configuração que governa |
|---|---|---|
| `send-nudges` | `reengagement_in_window` | `automations.reengagement_in_window` |
| `send-followups` | `reengagement_after_window` | `automations.reengagement_after_window` |
| `mark-lost-inactive` | `inactivity_close` | `automations.inactivity_close` |
| `create-reminder-tasks` | `attendance_confirmation_due` (cria `work_items`) | `scheduling.confirmation_lead_h` |
| `kpi-alert-check` | `kpi_alert_evaluation` | `kpi_alert_rules`, gravada pelo modo `config` com `enabled = false` e ligada no T0 passo 19 se a v0 tinha `kpi_alerts_enabled` |
| — (a v0 não envia lembrete de consulta ao paciente) | `appointment_reminder` | `automations.appointment_reminder`, desligado até a D6 |

Regras:

- O ETL não cria jobs. Eles são gerados num passo próprio do cutover, depois do último `recovery` e com o release já publicado ([T0 passo 18](cutover-por-clinica.md#t0-janela)), com o T0 real e os marcadores mais recentes. Gerar de novo apaga os jobs pendentes do tenant e recria.
- Nenhum job com `due_at` anterior à geração.
- Para conversas abertas, cria o próximo passo de reengajamento só se o marcador equivalente da v0 indicar que ainda não foi enviado. O `step_id` vem do release.
- `appointment_reminder` só é gerado se a automação estiver ligada no release.
- Ficam fora, como na regra atual (`rotinas-automaticas.md`): contatos `test` e `non_patient`, contatos com etiqueta em `automations.exclusions.tag_ids`, conversas com `ai_mode` diferente de `auto`.
- O handler confere as condições de novo ao executar: kill switches, `ai_mode`, exclusões, consentimento (o do contato importado vem da [regra de consentimento](#conversationsstatus)) e mensagem mais recente da conversa. Job cuja condição mudou termina como `skipped` ou `cancelled` com motivo.

## Mídia

| Item | Atual | Destino (proposta) |
|---|---|---|
| Bucket | `wa-media`, privado | Bucket de mídia do ambiente, privado, `southamerica-east1` ([gcp-topologia.md](../04-infra/gcp-topologia.md)) |
| Caminho | `{clinic_id}/{uuid}.{ext}` | `tenants/{tenant_id}/media/{uuid}.{ext}`, mantendo `uuid` e extensão |
| Acesso | URL assinada do Supabase gerada no painel | URL assinada do Cloud Storage gerada pela `api` |
| Cópia | | Job lista os objetos do tenant e copia. Calcula MD5 dos bytes durante o download e compara com o `md5Hash` (ou `crc32c`) que o Cloud Storage informa após o upload. O `eTag` do Supabase não é usado: só é MD5 em upload de parte única. Carga completa em T-1; objetos novos no `reload` e no `recovery` |
| Referência | `messages.media_path` | Linha em `media_objects` com `id` derivado da mensagem: `storage_path`, `kind` (do `message_type`), `mime_type`, `size_bytes`, `sha256` calculado no download, `origin` (`inbound` ou `outbound_upload`, pela direção), `processing_state = 'ready'`, `retention_until` contado da data da mensagem. `messages.media_object_id` aponta para ela |

Objetos órfãos (sem mensagem) são contados e não copiados. Mensagem com `media_path` sem objeto é registrada no relatório do ETL.

## Credenciais

Inventário para cadastro no sistema novo e para revogação na [F5](estrategia.md#f5-desligamento). Nenhum valor é copiado para este repositório.

| Credencial | Onde está hoje | Quem usa hoje | Destino | Rotação ou revogação |
|---|---|---|---|---|
| Token de System User do WhatsApp (por clínica) | `whatsapp_instances.access_token`, texto puro | Workflow de SDR no n8n e edge functions de envio (lista a confirmar na F0) | Token novo gerado no T0 passo 10, KMS, `credential_ref` | Token antigo revogado na F5. Se o fallback do passo 10 foi usado, rotacionar na F5 |
| App Secret do app da Meta (por clínica) | Credencial do WhatsApp Trigger no n8n | n8n (assinatura e criação da assinatura de webhook). Edge functions: a confirmar na F0 | `app_secret_ref`, KMS, cadastrado no T-7 | Segredo já exposto: rotacionar na F0. Todos: rotacionar na F5. Ordem em [estrategia.md](estrategia.md#rotação-de-credenciais) |
| `WHATSAPP_TOKEN` | Edge Secret | Edge functions (lista a confirmar na F0) | Não migra | Revogar na F5 |
| Chave service role do Supabase | Edge Secrets e credenciais do n8n | Edge functions, workflows do n8n | Não migra | Apagar das credenciais do n8n na F5. Deixa de existir com o projeto |
| OpenAI do agente | Credencial do n8n | Workflows de SDR | Não migra. O sistema novo usa chave própria no Secret Manager | Revogar na F5 |
| Postgres e Redis do agente | Credenciais do n8n | Workflows de SDR | Não migra | Apagar na F5 |
| Token de conversões Meta | `agent_configs.meta_capi_token`, texto puro | `send-meta-conversion` | Token novo em `integration_credentials`, via `conversion_api_connections.credential_ref`. Só se a D2 mantiver a CAPI | Antigo revogado na F5 |
| OAuth do Google Agenda | Credencial do n8n | Workflows de SDR e de agendamento | Nova `calendar_connections` pelo OAuth do sistema novo. Refresh token em `integration_credentials` | Credencial do n8n apagada na F5 |
| Segredo do webhook de agenda | `agent_configs.calendar_sync_secret` e nó do n8n | Sync de agenda | Descartar | Some com o workflow na F5 |
| `cron_key` | `app_config` | pg_cron chamando edge functions | Descartar | Some com o projeto |
| `OPENAI_API_KEY`, `META_ADS_TOKEN` | Edge Secrets | Edge functions | Secret Manager. Chaves novas, não copiadas | Antigas revogadas na F5 |

## Validação

O relatório do ETL, por tenant, traz para cada tabela: linhas lidas, gravadas, descartadas por regra e rejeitadas por erro. A conferência no T0 usa:

| Verificação | Critério |
|---|---|
| Contagem por tabela | Contagem de referência tirada no Supabase por fora do ETL = lidas = gravadas + descartadas por regra documentada. Rejeitadas = 0 |
| Excluídas na origem | Anti-join de IDs por tabela e tenant: nenhuma linha migrada no destino sem correspondente na origem. Contagem no relatório |
| Contatos | Telefones canônicos distintos em `conversations` ∪ `patients` ∪ `opportunities` sem conversa = contatos criados com telefone. Paciente sem telefone vira contato sem identidade de canal, contado à parte. Uniões pelo nono dígito, conversas unidas (`conversation_merge`) e pacientes duplicados unidos aparecem no relatório |
| Mensagens | Contagem por conversa de destino = soma das conversas de origem unidas nela, descontadas as "já recebidas". Amostra de 50 mensagens com hash de conteúdo igual |
| Agendamentos futuros | Lista igual à do Supabase, todos em `needs_reconciliation`. A checagem contra o Google é feita no passo 8 do T0 |
| Funil | Contagem esperada: oportunidades da origem − fundidas (`open_opportunity_merge`) + criadas a partir de conversas sem oportunidade. Toda diferença por estágio é explicada por regra em `migration.losses` (fusão, etapa acrescentada, `booking_state_without_appointment`) ou pelo recálculo dos estados de agenda depois do passo 8. Divergências de precedência listadas |
| Mídia | Quantidade, bytes e hash iguais aos objetos referenciados |
| Usuários | Todos os membros da clínica importados e com login testado por amostragem |
| Perdas | Toda linha descartada tem regra em `migration.losses`. Nenhuma regra fora da [lista de perdas](#perdas-da-importação) aceita pela clínica |
| Rascunho de configuração | `config_drafts` passa na validação estrutural. Pendências (serviço sem profissional, agenda sem mapeamento, template sem par) listadas |
| Controle operacional e consentimento | `notification_rules`, `kpi_alert_rules` e plantão presentes conforme a v0, todos desligados até o passo 19. `contact_consents` `service` em todo contato importado elegível |

## Perdas da importação

Status consolidado em [Pendências](../pendencias.md) (aceite: ACE-21).

O que a v0 tem e o modelo novo não recebe, ou recebe só com decisão pendente. A lista é apresentada a cada clínica e aceita por ela antes do T-7 ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [pré-requisitos do cutover](cutover-por-clinica.md#pré-requisitos)). Perdas de configuração estão em [Configurações, importação da v0](../03-arquitetura/configuracoes.md#importação-da-v0).

| Item da v0 | Decisão | Onde |
|---|---|---|
| CPF, RG, endereço do paciente | Descarta. Fica só no backup final até o fim da retenção | [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) |
| Profissão e Instagram do paciente | Descarta | [`patients`](#patients) |
| Data de nascimento, cidade e e-mail do paciente | Em aberto (D1, DEC-10). Sem base legal registrada, descarta | [`patients`](#patients) |
| E-mail e telefone de profissional | Descarta | [`doctors` e `schedules`](#doctors-e-schedules) |
| Telefone comercial, `owner_name`, trial da clínica | Descarta | [`clinics`](#clinics) |
| Tier do plano da v0 | Em aberto: de-para para os planos novos (F-COB-02, DEC-19) | [`clinics`](#clinics) |
| Convites pendentes, `app_config`, sessões, `raw_user_meta_data` | Descarta. Convites refeitos no console novo | [Conta e acesso](#conta-e-acesso) |
| Mensagens `tool`, prévia e papel da última mensagem | Descarta | [`messages`](#messages), [`conversations`](#conversations) |
| Autor humano de mensagem enviada pela equipe | Nulo, salvo se a F0 achar a coluna | [`messages`](#messages) |
| Autoria automação × agente, se a F0 não achar critério | Tudo `agent` (`automation_authorship_unknown`) | [`messages`](#messages) |
| Conversas duplicadas pelo nono dígito | Unidas numa só (`conversation_merge`) | [Telefones](#telefones) |
| Estágio de agenda sem agendamento | Vira `qualified` (`booking_state_without_appointment`) | [CRM](#crm) |
| Ciclos de handoff anteriores ao último | Perda. A v0 sobrescreve `assumed_by` | [`conversations`](#conversations) |
| Etiquetas de status (`lead`, `agendado`, `perdido`, `descartado`) | Viram estado; a etiqueta some | [Etiquetas](#etiquetas) |
| Oportunidades abertas em mais de um funil | Fusão (proposta, depende da contagem da F0 e da D9, DEC-06): sobra uma, o resto vira nota | [CRM](#crm) |
| Sobreposição de agendamentos passados | O mais recente vira `cancelled` (`import_overlap`) | [Modelo, importação](../03-arquitetura/modelo-de-dados.md#importação-da-v0) |
| Agendamentos sem serviço | A decidir (DEC-21), bloqueia o ETL: serviço indicado pela clínica ou "Avaliação" arquivado (proposta) | [`appointments`](#appointments) |
| `concluido` como comparecimento verificado; `confirmado` passado na Reativação | Em aberto (PRD 5.4, DEC-20) | [`appointments.status`](#appointmentsstatus) |
| `pending_appointments`, `leads_<clinica>` | Descarta | [`pending_appointments`](#pending_appointments), [Legado](#legado) |
| Tarefas D-1 abertas | Regeneradas como `work_items`; conferência manual no T0 | [`operator_tasks`](#operator_tasks) |
| Status de template, corpo do template na v0 | Descarta. Vem da Meta | [`message_templates`](#message_templates) |
| NPS, indicações, sugestões | Em aberto (D5, F-COB-06, F-BAS-03; DEC-23, DEC-24, DEC-25) | [Relacionamento e tráfego](#relacionamento-e-tráfego) |
| Métricas, sugestões e log de anúncios | Descarta | [Relacionamento e tráfego](#relacionamento-e-tráfego) |
| Memória do agente no n8n, buffer Redis, execuções | Descarta | [estrategia.md](estrategia.md#o-que-acontece-com-cada-tipo-de-dado) |
| Opt-out e base legal de contato | Não existem na v0. Consentimento `service` (e `relationship`, se a D3 permitir) gravado com `source = 'import'`; base definida na D3 (JUR-04), bloqueante | [`conversations.status`](#conversationsstatus) |
