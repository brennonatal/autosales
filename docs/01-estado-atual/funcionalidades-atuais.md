# Funcionalidades atuais

**Referência da v0, não base do desenho.** Descreve o Glow Hub (v0) como está em produção. Serve só como referência: lições e capacidades úteis. Não gera pendência nem gate ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Modelo de dados, interface e configuração da plataforma nova são feitos do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Alvo: [Catálogo de features](../02-requisitos/catalogo-de-features.md) e [UX e interface](../03-arquitetura/ux-e-interface.md). Telas, rotas e menu daqui não são referência de interface.

Inventário do que o Glow Hub faz hoje, conferido no código do frontend (`glow-hub-frontend/src/routes`) e nos docs de produto (`glow-hub-docs/docs/01-produto/funcionalidades.md`). Serve de referência de capacidades úteis para o [catálogo](../02-requisitos/catalogo-de-features.md).

Legenda de estado: **Funciona** (usado em produção), **Parcial** (funciona com lacunas), **Placeholder** (tela sem dado real ou só visual), **Legado** (código de um fluxo abandonado).

## Telas do painel da clínica

São 17 telas autenticadas (`src/routes/_app/*.tsx`) e 5 rotas públicas. A barra lateral agrupa 14 telas em Operação, Clientes e Equipe, Agente IA, Gestão e Mais. Perfil, Planos e Usuários ficam no menu do usuário.

### Operação

| Tela | Rota | O que faz segundo o código | Chamadas | Estado |
|---|---|---|---|---|
| Dashboard | `/dashboard` | Agenda de hoje com contagem de confirmados e pendentes. Funil por status de conversa (5 contagens). Aviso de onboarding: WhatsApp conectado e especialistas sem horário | `appointments`, `conversations` (count), `agent_configs.whatsapp_connected`, `doctors`, `schedules`. Realtime em `appointments` e `conversations` | Parcial: o aviso de WhatsApp lê `whatsapp_connected`, campo do fluxo legado (ver Meu Agente) |
| Conversas | `/conversas` | Inbox estilo WhatsApp. Lista todas as conversas da clínica ordenadas por última mensagem, sem paginação. Filtro por status e etiqueta. Não lidas por usuário. Score de lead (quente, morno, frio) calculado no navegador (`src/lib/lead-score.ts`). Assumir e devolver ao agente (grava `ai_paused`, `assumed_by`, `assumed_at` direto na tabela). Etiquetas manuais. Envio de texto, áudio gravado no navegador (ogg/opus em base64), imagem (`image/*`) e PDF até 16 MB, também em base64 no corpo. Envio e copilot só ficam habilitados depois de assumir a conversa (`ai_paused`); antes disso o campo mostra "Assuma a conversa para responder". Fora da janela de 24h, só template aprovado. "Nova conversa" envia template para número novo, após checar duplicidade por telefone. Copilot de resposta. Atalho para criar agendamento (cria `patients` se não existir e abre a Agenda). Notificação do navegador quando chega mensagem com a aba em segundo plano. Mídia por URL assinada de 1h | `conversations`, `messages`, `conversation_reads`, `message_templates`, `patients`, `agent_configs`. RPC `mark_conversation_read`, `mark_all_conversations_read`. Functions `whatsapp-send`, `whatsapp-send-media`, `whatsapp-send-template`, `suggest-reply`. Storage `wa-media`. Realtime em `conversations` e `messages` | Funciona. Cada evento Realtime refaz a consulta inteira da lista. O limite de 16 MB vale para qualquer tipo, mas a Cloud API limita imagem a 5 MB (só JPEG/PNG; WebP só como figurinha), áudio e vídeo a 16 MB e documento a 100 MB. Imagem acima de 5 MB ou em outro formato falha na function ou na Meta |
| Agenda | `/agenda` | Visões por período e filtro por especialista. Criar agendamento: horários livres calculados no navegador. A faixa vem só de `business_hours` da clínica (08:00-18:00 se estiver vazio); de `schedules` usa só `slot_duration_minutes` e `is_active`, ignorando `start_time`/`end_time` do especialista. Remove apenas slots com início idêntico (`HH:mm`) a um agendamento não cancelado: um agendamento de 60 min às 10:00 ainda deixa 10:30 livre. Não consulta ocupados do Google; insere direto em `appointments` e depois pede `manage-appointment` (`create_event`) para criar o evento no Google. Remarcar, editar (especialista, cliente, duração, notas), cancelar e excluir via `manage-appointment`. Confirmar e concluir via update direto do status. Painel D-1 com `operator_tasks` (`reminder_24h`): ao resolver, confirma o agendamento e dispara `send-meta-conversion` (`Schedule`) sem bloquear a tela. Detalhe mostra até 50 mensagens da conversa do paciente | `appointments`, `doctors`, `patients`, `schedules`, `agent_configs`, `operator_tasks`, `conversations`, `messages`. Functions `manage-appointment` (ações `create_event`, `edit`, `reschedule`, `cancel`, `delete`), `send-meta-conversion`. Realtime em `appointments` e `operator_tasks` | Parcial. Sem trava contra sobreposição; horário montado no fuso do navegador |
| CRM | `/crm` | Kanban por funil, até 3 funis por clínica (limite só na tela). Mover card (update direto em `opportunities`). Editar procedimento, valor, objeção, previsão de fechamento e notas. Ver mensagens da conversa. Criar funil com estágios (marca ganho e perdido pelo nome do estágio). Definir funil padrão. "Iniciar conversa" envia template e abre a conversa | `pipelines`, `pipeline_stages`, `opportunities`, `messages`, `message_templates`. Function `whatsapp-send-template`. Realtime em `opportunities` | Funciona |

### Clientes e Equipe

| Tela | Rota | O que faz | Chamadas | Estado |
|---|---|---|---|---|
| Clientes | `/pacientes` | Cadastro com nome, telefone, e-mail, notas, nascimento, cidade, RG, CPF, endereço, profissão e Instagram. Filtros: sem agendamento, sem e-mail, sem nascimento. Histórico de agendamentos | `patients`, `appointments` | Funciona. Guarda CPF e RG (ver [dívidas](dividas-e-riscos.md)) |
| Especialistas | `/medicos` | Cadastro (nome, área, e-mail, telefone, ativo). Horários por dia da semana com duração de slot. Exclusão bloqueada se houver agendamento futuro | `doctors`, `schedules`, `appointments` | Funciona |

### Agente IA

| Tela | Rota | O que faz | Chamadas | Estado |
|---|---|---|---|---|
| Meu Agente | `/configurar-agente` | Formulário em passos: identidade (nome da clínica e do agente, tom, idioma, saudação), serviços, informações a coletar, horários (`business_hours`), instruções adicionais, follow-up e lembretes (textos de 1h e 5h). Auto-save a cada 1,5 s. Durações por procedimento (`procedure_durations`). Meta CAPI (Pixel, token, código de teste). Alertas de KPI (meta de confirmação, template) com botão de teste, que chama `kpi-alert-check` do navegador com `clinic_id` e `force: true` no corpo. "Salvar" grava e chama o webhook `gerar_prompt` do n8n. "Testar meu agente" conversa via webhook `testar_agente` do n8n. Indicador de completude | `agent_configs` (upsert por `clinic_id`), `procedure_durations`. Function `kpi-alert-check`. Webhooks n8n `gerar_prompt`, `testar_agente` | Parcial: o prompt de produção fica no workflow n8n e não é alimentado automaticamente por esta tela (`docs/04-agentes/como-funcionam.md`). `ai_booking_hours`, `online_hours` e tempos de lembrete não são editáveis aqui. Botão de teste de KPI a confirmar: `kpi-alert-check` é função sem JWT, autenticada por `x-cron-key` (`edge-functions.md`), que o navegador não envia. Ou o botão falha, ou a função aceita chamada sem a chave ([S14](dividas-e-riscos.md#segurança)) |
| Meu Agente: card "Conectar WhatsApp" | idem | Fluxo de QR code via Evolution API: chama `onboarding_criar_instancia` no n8n, consulta estado da instância com chave fixa no código (placeholder), grava `whatsapp_connected` | Webhook n8n, API Evolution, `agent_configs` | **Legado**. Contradiz a decisão de usar só a Cloud API. Não deve ser portado |
| Templates | `/templates` | Lista templates e status. Cria template e envia para análise da Meta. Sincroniza status ao abrir a tela. Configura contato de aviso de handoff (`handoff_notify_name`, `handoff_notify_phone`). Custo estimado de envio por período, contando mensagens de template e multiplicando por tabela de preço fixa no código | `message_templates`, `agent_configs`, `messages`. Functions `submit-template`, `refresh-templates` | Funciona. Preço da Meta fixo no código |

### Gestão

| Tela | Rota | O que faz | Chamadas | Estado |
|---|---|---|---|---|
| Gestão de Tráfego | `/gestao-trafego` | Lê contas de anúncio e guardrails (CPA alvo, CPA de alerta, teto diário, autopilot). Abas Visão geral, Sugestões e Log mostram só textos fixos e "—" | `ads_accounts`, `ads_config` | **Placeholder**. `meta-ads-sync` e `meta-ads-analyze` existem, sem rotina agendada; `ads_metrics_daily` vazia no último levantamento |
| Relatórios | `/relatorios` | Por período: total de agendamentos, confirmados, "Taxa de conversão" (confirmados ÷ total de agendamentos do período), fim de semana, gráfico por dia, por especialista, conversas assumidas por atendente humano, agendamentos recentes | `appointments`, `conversations`, `profiles` | Parcial. A métrica por atendente filtra `assumed_at` no período e `assumed_by` não nulo (`relatorios.tsx`), mas devolver ao agente zera os dois (`conversas.tsx`). Só contam conversas ainda assumidas. Bloqueado na tela para planos fora de Pro, Clínica e Enterprise |
| Gestão Financeira | `/gestao-financeira` | Simulador de receita e lucro com parâmetros digitados. A própria tela avisa que não usa dados reais | nenhuma | **Placeholder** (simulador) |
| Relacionamento | `/relacionamento` | Abas Aniversários (pacientes com nascimento), NPS (últimas 20 respostas) e Reativações (pacientes com agendamento confirmado entre 14 e 180 dias atrás e sem agendamento futuro, com atalho para a conversa) | `patients`, `nps_responses`, `appointments`, `conversations` | Parcial: a tela só lê NPS; o envio de pesquisa NPS não aparece nas fontes. Aba NPS bloqueada para planos fora de Pro, Clínica e Enterprise. Reativação usa "confirmado" como aproximação de "avaliou" |

### Mais e conta

| Tela | Rota | O que faz | Chamadas | Estado |
|---|---|---|---|---|
| Indicações | `/indicacoes` | Mostra código de indicação da clínica e clínicas indicadas. O cadastro aceita o código e o envia nos metadados do `signUp` | `referrals`, `clinics` | Parcial: regra de recompensa não aparece no código |
| Sugestões | `/sugestoes` | Lista e cria sugestões com anexos. Anexos vão para `suggestion-attachments`; a URL salva vem de `getPublicUrl`. Avisa a plataforma por webhook do n8n | `suggestions`, Storage, webhook n8n `sugestao-recebida` | Funciona |
| Perfil | `/perfil` | Edita nome, nome da clínica, telefone e cidade. Pede e-mail de redefinição de senha | `profiles`, `clinics`, Supabase Auth | Parcial: o link do e-mail leva a `/reset-password`, que é stub |
| Planos | `/planos` | Cards Start (R$ 449), Pro (R$ 647), Clínica (R$ 997), Enterprise (personalizado). Assinar chama o webhook `stripe-checkout` do n8n e redireciona para o checkout | webhook n8n | Parcial: estado do Stripe a confirmar (`docs/02-arquitetura/integracoes.md`) |
| Usuários | `/usuarios` | Mostra limite de membros por plano e campo de convite | nenhuma | **Placeholder**: lista mostra só o usuário atual e o convite só exibe um toast. `clinic_invites` existe no banco, mas a tela não usa |

### Rotas públicas

| Rota | Estado |
|---|---|
| `/` | Redireciona para `/login` |
| `/login` | E-mail e senha (Supabase Auth) |
| `/cadastro` | `signUp` com nome, clínica, telefone, cidade e código de indicação nos metadados. O trigger `handle_new_user` cria clínica, perfil e `agent_configs` |
| `/forgot-password` | **Stub**: só o título |
| `/reset-password` | **Stub**: só o título |

### Comportamento transversal

- **Plano:** a clínica nasce com `plan='pending'`. Um banner pede ativação enquanto o plano não está ativo. Para `expired`, `cancelled` e `payment_failed`, um card de bloqueio aparece ao lado do conteúdo, sem impedir o uso das telas. Não há evidência de checagem de plano no servidor nas fontes.
- **Papéis:** o painel não diferencia papéis. Todo membro da clínica acessa todas as telas.
- **Proteção contra tradução automática:** `<meta name="google" content="notranslate">` no layout raiz, porque o Google Tradutor derrubava o React.

## Agente no WhatsApp

Fonte: `docs/02-arquitetura/n8n.md`, `docs/04-agentes/como-funcionam.md`, `docs/04-agentes/clinicas.md`. Prompts e regras comerciais de cada clínica: ver repositório privado `glow-hub-docs` (`docs/04-agentes/`).

| Capacidade | Como funciona hoje | Estado |
|---|---|---|
| Entrada multimodal | Texto, áudio transcrito, imagem descrita, PDF. Vídeo tem resposta própria. Reações ignoradas (clínica A) | Funciona |
| Agrupamento | Buffer Redis com espera de 15 s (A) ou 5 s (B) | Funciona |
| Consultar horários | `available-slots`: janela do agente (`ai_booking_hours` ou `business_hours`), agendamentos e ocupados do Google. Máximo de 3 horários por chamada. Retorna `google_calendar_checked` | Funciona |
| Agendar | Sub-workflow cria evento e Meet no Google e grava via `book-evaluation` | Funciona. Sem lock nem chave de idempotência documentados |
| Handoff | `request-human` pausa a IA e avisa a equipe por template | Funciona |
| CRM e classificação | `crm-move` (qualificação, procedimento, etiqueta de campanha) e `classify-conversation` (desfecho) | Funciona desde 03/11/2026. Antes falhava por `=` literal no corpo |
| Captura de nome | `save-lead-name` recusa o que não parece nome | Funciona |
| Anti-loop | `inbox-ingest` detecta ping-pong com outro robô e marca `bot_loop_detected` | Funciona. Não aparece no painel |
| Identidade | Nome e persona próprios por clínica (repositório privado `glow-hub-docs`, `docs/04-agentes/`). Agendamento autônomo nas duas | Configurado no prompt de cada workflow |
| Origem do lead | `lead_source` e dados de anúncio CTWA gravados na primeira mensagem, desde 06/11/2026 | Funciona |

## Automações e rotinas

Fonte: `docs/03-operacao/rotinas-automaticas.md`. Agendadas no pg_cron, em UTC.

| Rotina | Frequência | O que faz | Estado |
|---|---|---|---|
| `send-nudges` | a cada 15 min | Lembretes em texto dentro da janela de 24h. Tempos por clínica (`nudge_first_after_hours`, `nudge_second_after_hours`) | Funciona |
| `create-reminder-tasks` | de hora em hora | Cria tarefas D-1 para consultas nas próximas 25h | Funciona |
| `kpi-alert-check` | 9h, seg a sex | Alerta de taxa de confirmação abaixo da meta, por template, no máximo 1 vez por semana | Funciona |
| `send-followups` | 10h | Follow-up por template após `followup_days` | Funciona |
| `mark-lost-inactive-daily` | 10h30 | Marca como perdido após 5 dias sem resposta ao follow-up | Funciona. Não consta na lista de edge functions; implementação a confirmar |
| `meta-ads-sync`, `meta-ads-analyze` | não agendadas | Coleta métricas e gera sugestões de anúncio | **Incompleto** |

Excluídas dos lembretes: conversas pausadas e etiquetas `teste`, `fornecedor`, `recrutamento`, `prospeccao`, `descartado`. `send-nudges` e `send-followups` aceitam `?dry=1`.

Automação dentro do banco (triggers): criação de oportunidade para conversa nova, avanço de "Novo" para "Em atendimento" na resposta, reflexo do status da conversa no funil e nas etiquetas. Detalhes em [dados-atuais.md](dados-atuais.md).

## Painel admin

Fonte: `docs/01-produto/funcionalidades.md`. O código não está no repositório do frontend analisado.

Seções listadas: dashboard, clínicas, pagamentos, calculadora, usuários, agentes, onboarding, conexões e ações. A conexão do WhatsApp de uma clínica é feita pela function `admin-connect-whatsapp`. Comportamento detalhado **não verificado**.

## Integrações incompletas

| Item | Situação |
|---|---|
| Gestão de Tráfego | Funções prontas, sem cron, sem token de Marketing API, tela placeholder |
| Meta CAPI | Função pronta. Confirmar quais clínicas têm Pixel e token |
| Stripe | Checkout via n8n. Confirmar preços e webhooks antes de depender |
| Resend | Previsto, sem uso confirmado |
| Convites de equipe | Tabela existe, tela é placeholder |
| Recuperação de senha | Páginas são stub |

## Contagens

| Item | Quantidade | Fonte |
|---|---|---|
| Telas autenticadas | 17 | `src/routes/_app/` |
| Rotas públicas | 5 (uma é só redirecionamento) | `src/routes/` |
| Edge functions | 24 (9 mensagens, 8 agente, 4 rotinas, 3 marketing) | `docs/02-arquitetura/edge-functions.md` |
| Edge functions chamadas pelo painel | 9 | `functions.invoke` em `src/` |
| Webhooks n8n chamados pelo painel | 5 | `fetch` em `src/` |
| Rotinas pg_cron | 5 | `docs/03-operacao/rotinas-automaticas.md` |
| Workflows n8n documentados | 5 (2 SDR, 1 agendamento, 2 sync de agenda). Os 5 webhooks chamados pelo painel não estão documentados em `n8n.md` | `docs/02-arquitetura/n8n.md` |
| Ferramentas do agente | 6 | idem |
