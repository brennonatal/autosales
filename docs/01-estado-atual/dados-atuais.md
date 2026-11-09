# Dados atuais

**Referência da v0, não base do desenho.** Descreve o Glow Hub (v0) como está em produção. Serve de piso de features, fonte de lições e fonte de dados da importação. Modelo de dados, interface e configuração da plataforma nova são feitos do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Alvo: [Modelo de dados](../03-arquitetura/modelo-de-dados.md). Nenhuma tabela, coluna ou status daqui passa para o modelo novo por existir na v0.

Modelo de dados do Supabase em produção: tabelas, campos que controlam comportamento, funções, triggers e storage. Sem dados reais. Entrada para o [mapeamento de dados](../05-migracao/mapeamento-de-dados.md).

Fontes: `glow-hub-docs/docs/02-arquitetura/banco-de-dados.md` (lista oficial de tabelas e funções) e colunas observadas nas consultas do frontend (`glow-hub-frontend/src`). A lista de colunas abaixo não é o schema completo: é o que o código lê ou grava. Antes do ETL, extrair o schema real com `pg_dump --schema-only`.

## Visão geral

- Supabase Postgres, região `sa-east-1`.
- Todas as tabelas públicas com RLS. Isolamento por `clinic_id`, com `get_my_clinic_id()` e `is_admin()` nas políticas.
- Nomes herdados da Clara Atende: `patients` (clientes) e `doctors` (especialistas).
- Fora do banco: memória do agente no Postgres do n8n, buffer no Redis, credenciais OAuth do Google no n8n.

```mermaid
erDiagram
  clinics ||--o{ profiles : tem
  clinics ||--|| agent_configs : tem
  clinics ||--o{ whatsapp_instances : tem
  clinics ||--o{ conversations : tem
  conversations ||--o{ messages : tem
  conversations ||--o{ conversation_reads : "lida por"
  conversations ||--o| opportunities : gera
  pipelines ||--o{ pipeline_stages : tem
  pipeline_stages ||--o{ opportunities : contém
  clinics ||--o{ patients : tem
  clinics ||--o{ doctors : tem
  doctors ||--o{ schedules : tem
  patients ||--o{ appointments : tem
  doctors ||--o{ appointments : atende
  appointments ||--o{ operator_tasks : gera
```

A ligação entre `conversations` e `patients` é pelo telefone (`lead_phone` = `patients.phone`), sem chave estrangeira. O painel normaliza para só dígitos antes de comparar.

## Tabelas

| Grupo | Tabela | Conteúdo | Colunas observadas no código |
|---|---|---|---|
| Conta | `clinics` | Clínica, plano, Stripe, cortesia | `name`, `plan`, `selected_plan`, `trial_active`, `trial_ends_at`, `owner_name`, `phone`, `city`, `is_courtesy`, `courtesy_reason` |
| | `profiles` | Usuário ligado à clínica | `id` (= `auth.users.id`), `clinic_id`, `full_name`, `role` |
| | `admin_users` | Admins da plataforma | |
| | `clinic_invites` | Convites de equipe (sem uso no painel) | |
| | `app_config` | Configuração interna, incluindo `cron_key` | |
| Agente | `agent_configs` | Configuração do agente por clínica, uma linha por clínica (`UNIQUE(clinic_id)`) | ver seção abaixo |
| | `whatsapp_instances` | Número, WABA, token e status | `access_token` em texto puro |
| | `message_templates` | Templates da Meta | `name`, `meta_template_name`, `language`, `category`, `body_text`, `status` |
| Atendimento | `conversations` | Uma conversa por telefone por clínica | `lead_name`, `lead_phone`, `status`, `ai_paused`, `assumed_by`, `assumed_at`, `returned_at`, `tags`, `last_message_at`, `last_message_preview`, `last_message_role`, `window_expires_at`, `lead_source`, campos de anúncio (`ad_ctwa_clid` e outros), `bot_loop_detected` |
| | `messages` | Mensagens | `conversation_id`, `clinic_id`, `role` (vistos no código: `user`, `agent`, `assistant`, `tool`; distribuição real a confirmar com `SELECT role, is_human, count(*)`), `is_human` (separa humano da IA nas enviadas), `content`, `message_type` (texto, `audio`, `image`, `video`, `document`, `template`), `media_path`, `template_name`, `status` (`sent`, `delivered`, `read`, `failed`) |
| | `conversation_reads` | Última leitura por usuário | `conversation_id`, `last_read_at` |
| Clientes | `patients` | Cadastro | `full_name`, `phone`, `email`, `notes`, `birth_date`, `city`, `rg`, `cpf`, `address`, `profession`, `instagram` |
| | `doctors` | Especialistas | `full_name`, `specialty`, `email`, `phone`, `is_active` |
| | `schedules` | Horário por dia da semana | `doctor_id`, `day_of_week`, `start_time`, `end_time`, `slot_duration_minutes`, `is_active` |
| | `procedure_durations` | Duração por procedimento (`UNIQUE(clinic_id, procedure_name)`) | `procedure_name`, `duration_minutes` |
| Agenda | `appointments` | Agendamentos | `doctor_id`, `patient_id`, `start_time`, `end_time`, `status`, `notes`, `meet_link`, referência do evento Google (nome da coluna a confirmar) |
| | `pending_appointments` | Legado do fluxo original | |
| | `operator_tasks` | Tarefas do painel D-1 | `kind` (`reminder_24h`), `due_at`, `appointment_id`, `resolved_at`, `resolved_by` |
| CRM | `pipelines` | Funis (até 3, limite só na tela) | `name`, `is_default`, `position` |
| | `pipeline_stages` | Estágios | `pipeline_id`, `name`, `position`, `is_won`, `is_lost` |
| | `opportunities` | Oportunidades | `pipeline_id`, `stage_id`, `conversation_id`, `lead_name`, `lead_phone`, `procedure`, `value`, `objection`, `expected_close_date`, `status`, `notes`, `position` |
| Relacionamento | `nps_responses` | Respostas NPS | `patient_id`, `score`, `comment`, `responded_at` |
| | `referrals` | Indicações entre clínicas | `referrer_clinic_id`, `referred_clinic_id`, `referral_code`, `status` |
| | `suggestions` | Sugestões das clínicas | `title`, `description`, `status`, `attachments` (URLs de `getPublicUrl`) |
| Tráfego | `ads_accounts` | Contas de anúncio | `platform`, `account_id`, `account_name`, `is_active` |
| | `ads_config` | Guardrails | `autopilot_enabled`, `target_cost_per_result`, `alert_cost_per_result`, `max_daily_spend` |
| | `ads_metrics_daily`, `ads_suggestions`, `ads_decisions_log` | Métricas, sugestões e log | Vazias ou sem uso no painel |
| Legado | tabela `leads_<clínica>` de uma clínica | Fora do fluxo atual. Tem coluna de CPF | |

Funil padrão criado no onboarding: Novo, Em atendimento, Qualificado, Avaliação agendada, Compareceu, Ganho, Perdido (`docs/03-operacao/onboarding-clinica.md`).

## Campos que controlam comportamento

### `conversations`

| Campo | Valores | Efeito |
|---|---|---|
| `status` | `em_andamento`, `agendado`, `sem_interesse`, `perdido`, `descartado` | Funil do dashboard, score de lead, sincronização com CRM e etiquetas |
| `ai_paused` | bool | Se verdadeiro, o agente não responde. Fonte única do handoff (antes havia cópia divergente no Redis) |
| `assumed_by`, `assumed_at` | usuário, data | Gravados pelo painel ao assumir e zerados ao devolver ao agente. Base do relatório por atendente, que por isso perde as conversas devolvidas. `returned_at` não é gravado pelo painel. Não há histórico de handoffs |
| `tags` | `lead`, `agendado`, `perdido` (automáticas); `recrutamento`, `fornecedor`, `prospeccao`, `teste`, `descartado` (manuais); etiquetas de campanha | Filtros do inbox; exclusão de lembretes e follow-ups |
| `window_expires_at` | timestamp | Fim da janela de 24h. Painel e `whatsapp-send*` bloqueiam texto livre depois dele |
| `lead_source` | `anuncio_meta`, `site_google`, `organico`, `contato_ativo` | Gravado uma vez na primeira mensagem. Conversas anteriores a 06/11/2026 não têm |
| `bot_loop_detected` | bool | Freio anti-loop com outros robôs |

### `agent_configs`

| Campo | Efeito | Editável no painel |
|---|---|---|
| `clinic_display_name`, `agent_name`, `agent_tone`, `language`, `greeting_auto`, `services`, `info_to_collect`, `additional_instructions` | Insumos do agente. Não alimentam o prompt de produção automaticamente | Sim |
| `business_hours` | Agenda da equipe; janela do agente quando `ai_booking_hours` é nula; base dos slots na Agenda | Sim |
| `ai_booking_hours` | Janela que o agente pode oferecer | Não (SQL) |
| `online_hours` | Horários de avaliação online | Não (SQL) |
| `nudge_enabled`, `nudge_1h_body`, `nudge_5h_body` | Textos dos lembretes | Sim |
| `nudge_first_after_hours`, `nudge_second_after_hours` | Tempo dos lembretes. Zero no segundo desativa | Não (SQL) |
| `followup_enabled`, `followup_days`, `followup_template_name` | Follow-up por template | Parcial (nome do template não) |
| `handoff_notify_name`, `handoff_notify_phone` | Quem recebe aviso de handoff e alertas de KPI | Sim, em Templates |
| `kpi_alerts_enabled`, `kpi_confirm_rate_target`, `kpi_alert_template_name` | Alerta de taxa de confirmação | Sim |
| `meta_pixel_id`, `meta_capi_token`, `meta_test_event_code` | Meta CAPI. O token é carregado inteiro no navegador (`select('*')` em `agent_configs`) e mantido no estado da tela, em campo de senha | Sim |
| `calendar_sync_webhook_url`, `calendar_sync_secret` | Endpoint e segredo do workflow n8n de agenda da clínica | Não |
| `whatsapp_connected`, `whatsapp_instance_name`, `whatsapp_number`, `onboarding_status` | Fluxo legado de QR code (Evolution). O dashboard ainda lê `whatsapp_connected` | Legado |

### Outros

- `appointments.status`: `agendado`, `confirmado`, `cancelado`, `concluido`. "Compareceu" no relatório depende de a equipe marcar `concluido`.
- `clinics.plan`: valores vistos no código: `pending`, `start`, `pro`, `clinica`, `enterprise`, `active`, `expired`, `cancelled`, `payment_failed`. Cada componente usa uma lista própria:

  | Componente | Regra |
  |---|---|
  | `TrialBanner.tsx` | Ativos: `active`, `start`, `pro`, `clinica`. `enterprise` fica de fora, então uma clínica Enterprise vê o banner de ativação |
  | `PlanBlocker.tsx` | Bloqueados: `expired`, `cancelled`, `payment_failed` |
  | `relatorios.tsx`, aba NPS de `relacionamento.tsx` | Liberados: `pro`, `clinica`, `enterprise`. `start` e `active` ficam bloqueados |

  Enum a normalizar no mapeamento para o modelo de assinatura. Levantar os valores reais com `SELECT DISTINCT plan` antes.
- `clinics.is_courtesy`, `courtesy_reason`: tiram a clínica das métricas de receita.

## Funções, triggers e visões

Fonte: `docs/02-arquitetura/banco-de-dados.md`.

| Item | Tipo | Função |
|---|---|---|
| `handle_new_user` | trigger em `auth.users` | Cria clínica, perfil e `agent_configs` a partir dos metadados do `signUp`. Membro de equipe precisa ser religado à mão e a clínica vazia apagada |
| `get_my_clinic_id`, `is_admin` | função | Base das políticas RLS |
| `glow_upsert_conversation` | função | Cria ou localiza conversa |
| `trg_bump_conversation_last_message` | trigger | Atualiza último contato e janela de 24h |
| `trg_crm_new_conversation` | trigger | Cria oportunidade para conversa nova |
| `trg_advance_opp_on_reply` | trigger | Move de "Novo" para "Em atendimento" |
| `trg_sync_opp_from_status` | trigger | Reflete status da conversa no funil |
| `trg_sync_conversation_tags` | trigger | Mantém etiquetas conforme o status |
| `crm_move_opp`, `crm_qualify_opp` | função | Movimentação do funil |
| `apply_message_status` | função | Atualiza entrega sem rebaixar status |
| `mark_conversation_read`, `mark_all_conversations_read`, `get_conversation_counts` | RPC | Não lidas por usuário. As duas primeiras são chamadas pelo painel |
| `vw_lead_marcos` | visão (`security_invoker`) | Marcos por lead: origem, anúncio, qualificado, agendado, compareceu, campanha, não paciente. Base do relatório semanal |

Parte relevante da regra de negócio mora nesses triggers. No sistema novo ela vira código de domínio com eventos (ver [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md)).

## Storage

| Bucket | Acesso | Caminho | Uso |
|---|---|---|---|
| `wa-media` | Privado. Painel usa URL assinada de 1h | `{clinic_id}/{uuid}.{ext}` | Mídia recebida e enviada no WhatsApp |
| `suggestion-attachments` | A confirmar. `banco-de-dados.md` não lista o bucket. O painel usa `getPublicUrl`, que monta a URL sem checar acesso: se o bucket é público, os anexos ficam expostos; se é privado, os links salvos não abrem | `{clinic_id}/{suggestion_id}/{timestamp}_{nome}` | Anexos de sugestões |

## Realtime

Canais `postgres_changes` assinados pelo painel. Todos sem filtro de `clinic_id`; o isolamento depende da RLS.

| Tabela | Tela |
|---|---|
| `conversations` | Conversas, Dashboard |
| `messages` | Conversas (por conversa aberta e global para notificação) |
| `appointments` | Agenda, Dashboard |
| `operator_tasks` | Agenda (D-1) |
| `opportunities` | CRM |

No alvo isso vira SSE com LISTEN/NOTIFY ([ADR 0010](../adr/0010-realtime-sse-listen-notify.md)).

## Onde ficam segredos ligados a dados

Fonte: `glow-hub-docs/SECURITY.md`. Sem valores. Inventário único: [dívidas e riscos](dividas-e-riscos.md) referencia esta tabela.

| Segredo | Onde |
|---|---|
| Token Meta por clínica | `whatsapp_instances.access_token` (texto puro) |
| App Secret (e App ID) do app Meta por clínica | Credencial do WhatsApp Trigger no n8n. Fora do banco. Um app por clínica, então não há App Secret único da plataforma. Entrada a coletar por clínica no ETL ([mapeamento](../05-migracao/mapeamento-de-dados.md)) |
| Token CAPI | `agent_configs.meta_capi_token` (texto puro) |
| Segredo do webhook de agenda | `agent_configs.calendar_sync_secret` (texto puro) e nó do n8n |
| Chave das rotinas | `app_config.cron_key` |
| Service role, OpenAI, WhatsApp, Meta Ads | Edge Secrets do Supabase e credenciais do n8n |
| OAuth Google, Postgres, Redis, OpenAI do agente | Credenciais do n8n |

## Ver também

- [Arquitetura atual](arquitetura-atual.md)
- [Dívidas e riscos](dividas-e-riscos.md)
- [Dados e tenancy no alvo](../03-arquitetura/dados-e-tenancy.md)
