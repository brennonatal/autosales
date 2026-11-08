# Matriz de paridade

Inventário do que o Glow Hub faz hoje, onde cada coisa vive, se o [System PRD](system-prd.md) cobre e o que acontece com ela na plataforma nova. É o gate funcional do cutover: nenhuma clínica migra antes de os itens "Paridade" estarem prontos.

Levantamento de 08/11/2026 a partir do código das telas (`glow-hub-frontend/src/routes`, `src/components`, `src/lib`) e do repositório privado `glow-hub-docs`. Análise das lacunas e contradições: [Revisão do PRD](revisao-do-prd.md). Descrição do sistema atual: [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md).

## Legenda

**Destino**

| Valor | Significado |
|---|---|
| Manter | Mesmo comportamento na plataforma nova. A implementação muda, a experiência não |
| Redesenhar | A necessidade continua, mas o comportamento ou o modelo muda (estado, segurança, consentimento) |
| Adiar | Não entra na paridade. Volta numa fase posterior |
| Descontinuar (decidido) | Não migra. Decorre de decisão já tomada (desligamento de Supabase e n8n, [ADR 0001](../adr/0001-migracao-total-para-gcp.md) e [ADR 0018](../adr/0018-substituicao-do-n8n.md)) |
| Descontinuar (a decidir) | Proposta de não migrar. Precisa de confirmação do dono do produto |

**Fase alvo**

| Valor | Significado |
|---|---|
| Paridade | Precisa existir antes do cutover da primeira clínica. Corresponde aos milestones M0 a M3a do [Roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-milestones-e-migração), com o WhatsApp já no P0 técnico (E2 e E4 da revisão). O roadmap chama esses itens de "paridade no cutover" |
| Pós-cutover | Entra depois que as duas clínicas migraram, antes de abrir para clínicas novas (M4) |
| P1, P2 | Fases do PRD (seção 1.2) |
| n/a | Sem fase: item descontinuado |

Itens com `*` na fase dependem de confirmar uso real com as clínicas. Um item `Paridade*` só bloqueia o gate do cutover depois que o uso for confirmado. Se não for confirmado antes do piloto (F2), cai para Pós-cutover.

**Cobertura no PRD:** ID do requisito, seção ou "não coberto". "Parcial" quando o PRD trata a necessidade sem o comportamento atual.

Os IDs desta matriz (`INB-01` etc.) são estáveis e podem ser citados em [Épicos](../06-planejamento/epicos.md). Os prefixos não repetem os do PRD (`SYS-*`): conta e acesso usa `ACC`, Meu Agente `AGC`, CRM `FUN`, marketing `MAR`.

## Conta e acesso

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| ACC-01 | Login com e-mail e senha | `login.tsx`, Supabase Auth | SYS-ID-01, 10.1 | Manter | Paridade | Identity Platform com import do hash, sem reset de senha ([ADR 0009](../adr/0009-identity-platform.md)) |
| ACC-02 | Esqueci minha senha e redefinição | `forgot-password.tsx`, `reset-password.tsx` | Não coberto | Manter | Paridade | Fluxo nativo do Identity Platform |
| ACC-03 | Cadastro self-service: cria clínica, perfil e `agent_configs`; aceita código de indicação | `cadastro.tsx`, trigger `handle_new_user` | SYS-ID-01 | Redesenhar | Pós-cutover | Criação no backend (`POST /v1/tenants`), não em trigger de auth. As clínicas atuais entram pelo ETL; clínica nova durante a migração é criada pelo admin (ADM-01). Self-service é o EP-40 (M4) |
| ACC-04 | Banner "ative seu plano" em `pending`; bloqueio em `expired`, `cancelled`, `payment_failed` | `DashboardLayout.tsx`, `TrialBanner.tsx`, `PlanBlocker.tsx` | Parcial (Billing, sem req.) | Redesenhar | Paridade | Bloqueio aplicado no backend. A promessa "dados salvos por 30 dias" vira regra de retenção ([ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) |
| ACC-05 | Meu Perfil: nome, telefone, nome da clínica, cidade, troca de senha | `perfil.tsx` | Não coberto | Manter | Paridade | |
| ACC-06 | Usuários: listar membros e convidar por e-mail, com limite por plano | `usuarios.tsx`, tabela `clinic_invites` | SYS-ID-01, SYS-ID-02 (convite em Identity & Tenancy) | Redesenhar | Paridade | Hoje a lista é fixa e o convite é simulado no frontend. Equipe é vinculada à mão em `profiles.clinic_id` (onboarding-clinica.md) |
| ACC-07 | Papéis: `profiles.role`, admin da plataforma por `admin_users` / `is_admin()` | `AuthContext.tsx`, políticas RLS | 10.1 (RBAC) | Redesenhar | Paridade | `owner`, `staff`, `read_only`, `platform_support_scoped` |
| ACC-08 | Bloqueio da tradução automática do navegador (`notranslate`) | `__root.tsx` | Não coberto | Manter | Paridade | Evita crash do React. Detalhe de [Frontend](../03-arquitetura/frontend.md) |

## Dashboard

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| DSH-01 | Agenda de hoje: total, confirmadas, pendentes, canceladas, com atualização em tempo real | `dashboard.tsx`, Realtime em `appointments` | 1.2 ("dashboard operacional") | Manter | Paridade | |
| DSH-02 | Funil de atendimento por status da conversa e taxa de conversão | `dashboard.tsx` | SYS-AUT-03, 5.4 | Redesenhar | Paridade | Projeção com `data_freshness_at` |
| DSH-03 | Status do agente (ativo, aguardando WhatsApp, pendente) e cartão "configure em 3 passos" | `dashboard.tsx` | 17 (item 1) | Redesenhar | Paridade | |

## Conversas (inbox)

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| INB-01 | Lista com busca por nome ou telefone, filtros por status e "não lidas", prévia da última mensagem; separador por dia na conversa | `conversas.tsx` | 6.2 (`GET /v1/conversations`) | Manter | Paridade | |
| INB-02 | Não lidas por usuário; marcar lida; marcar todas | `conversation_reads`, `mark_conversation_read`, `mark_all_conversations_read`, `get_conversation_counts` | Não coberto | Manter | Paridade | |
| INB-03 | Lista e conversa atualizadas em tempo real | Supabase Realtime (`conversations`, `messages`) | Não coberto | Redesenhar | Paridade | SSE com LISTEN/NOTIFY ([ADR 0010](../adr/0010-realtime-sse-listen-notify.md)) |
| INB-04 | Notificação do navegador para mensagem do cliente com aba em segundo plano | `conversas.tsx` | Não coberto | Manter | Paridade | Depende de INB-03 |
| INB-05 | Assumir conversa (pausa o agente, grava `assumed_by`, `assumed_at`) e devolver ao agente | `conversas.tsx` (update direto em `conversations`) | SYS-AI-06, SYS-CH-05, `POST /v1/conversations/{id}/handoff` | Redesenhar | Paridade | PRD não cobre a devolução. Mutação pela API com auditoria |
| INB-06 | Resposta em texto livre dentro da janela de 24h; recusa com `window_expired` fora dela | `whatsapp-send` | SYS-CH-04 | Manter | Paridade | Composer só habilitado com a conversa assumida |
| INB-07 | Áudio gravado no navegador e enviado como mensagem de voz (ogg/opus, `voice: true`) | `conversas.tsx` (opus-recorder), `whatsapp-send-media` | Não coberto | Manter | Paridade | |
| INB-08 | Envio de imagem e PDF até 16 MB, qualquer `image/*` | `whatsapp-send-media`, bucket `wa-media`, `conversas.tsx` | Não coberto | Redesenhar | Paridade | MIME e limite validados no backend por tipo, conforme a mídia suportada da Cloud API (imagem jpeg/png até 5 MB, documento até 100 MB, áudio e vídeo até 16 MB), com erro claro na UI. Hoje passam imagens que a Meta recusa (webp, heic, gif, acima de 5 MB). Upload por URL assinada do Cloud Storage, sem base64 no JSON |
| INB-09 | Exibição de áudio, imagem, vídeo e documento recebidos por URL assinada | `conversas.tsx` (`MediaBubble`), bucket `wa-media` | Parcial (5.1, retenção de anexos) | Manter | Paridade | |
| INB-10 | Envio de template aprovado com variáveis e prévia, fora da janela | `whatsapp-send-template` | SYS-CH-04 | Manter | Paridade | |
| INB-11 | "Nova conversa": template para número que ainda não é lead; se já existe, abre a conversa | `conversas.tsx`, `whatsapp-send-template` | Não coberto; conflita com invariante 8 | Redesenhar | Paridade | Exigir registro de base legal no envio ativo (D3 da revisão) |
| INB-12 | Etiquetas manuais na conversa e filtro por etiqueta | `conversations.tags` | Não coberto | Redesenhar | Paridade | Separar etiqueta livre de classificação de não-paciente (AGT-16) |
| INB-13 | Status de entrega `sent`, `delivered`, `read`, `failed`, sem rebaixar | `wa-status`, `apply_message_status` | SYS-CH-07 (sem `read`) | Manter | Paridade | Regra de ordem e de `failed` na E10 da revisão |
| INB-14 | Indicador e controle da janela de 24h | `window_expires_at`, `trg_bump_conversation_last_message` | SYS-CH-04 | Manter | Paridade | No alvo, `window_expires_at` = última mensagem inbound do cliente + 24h, calculado no backend, nunca estendido por outbound. As fontes não dizem se o trigger atual dispara em outbound: conferir antes do ETL e recalcular a coluna em vez de copiá-la |
| INB-15 | Copilot: sugerir resposta com IA | `suggest-reply` (OpenAI) | Não coberto | Manter | Paridade* | Passa pela interface de provider ([ADR 0012](../adr/0012-provider-de-llm.md)) |
| INB-16 | Score de lead quente, morno, frio na lista | `lib/lead-score.ts` (no navegador) | Não coberto | Redesenhar | Pós-cutover | Calcular no backend |
| INB-17 | Atalho "Agendar": localiza ou cria o cliente pelo telefone e abre a agenda | `conversas.tsx` | Não coberto | Redesenhar | Paridade | Backlog de UX pede agendar em painel lateral |
| INB-18 | Marcar como lida no WhatsApp e mostrar "digitando" | `wa-typing` | Não coberto | Manter | Paridade | |

## Agente no WhatsApp

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| AGT-01 | Recebimento do webhook da Meta, um workflow por clínica | n8n (WhatsApp Trigger) | SYS-CH-01 | Redesenhar | Paridade | Serviço `webhooks` multi-tenant com validação de assinatura ([ADR 0018](../adr/0018-substituicao-do-n8n.md)) |
| AGT-02 | Ingestão: grava mensagem, baixa mídia, deduplica, informa se a IA está pausada | `inbox-ingest` | SYS-CH-01, SYS-CH-02 | Manter | Paridade | |
| AGT-03 | Origem do lead gravada uma vez (anúncio Meta com `ctwa_clid`, site/Google, orgânico, contato ativo) | `inbox-ingest`, `conversations.lead_source` | SYS-MKT-03 | Manter | Paridade | Conversas anteriores a 06/11/2026 ficam com origem `unknown` ([mapeamento](../05-migracao/mapeamento-de-dados.md#origem-do-lead)) |
| AGT-04 | Status de entrega encaminhado para atualização | n8n → `wa-status` | SYS-CH-07 | Manter | Paridade | |
| AGT-05 | Reações de emoji não acionam o agente | n8n | Não coberto | Manter | Paridade | Hoje só num dos workflows; unificar |
| AGT-06 | Freio anti-loop com outros robôs (`bot_loop_detected`) | `inbox-ingest` | Parcial (SYS-AI-08) | Manter | Paridade | Exibir no painel está no backlog de UX |
| AGT-07 | Buffer de mensagens em sequência: espera fixa de 15 s ou 5 s, conforme a clínica, reiniciada a cada mensagem nova; compara quantidade, responde ao conjunto | n8n + Redis ([Arquitetura atual](../01-estado-atual/arquitetura-atual.md)) | Não coberto | Redesenhar | Paridade | Sem Redis. Teto de espera desde a primeira mensagem do lote (E27 da revisão). Ver [Agent runtime](../03-arquitetura/agent-runtime.md) |
| AGT-08 | Transcrição de áudio | n8n (OpenAI) | Não coberto | Manter | Paridade | Interface de provider |
| AGT-09 | Descrição de imagem | n8n (OpenAI) | Não coberto | Manter | Paridade | |
| AGT-10 | PDF lido; vídeo com resposta própria; outros tipos viram marcador | n8n | Não coberto | Manter | Paridade | |
| AGT-11 | Resposta por LLM com memória da conversa em Postgres | n8n AI Agent, OpenAI (gpt-4o-mini, gpt-4.1-mini) | SYS-AI-01 a SYS-AI-05, 7.1 | Redesenhar | Paridade | Runtime no `worker`, contexto mínimo persistido no backend |
| AGT-12 | Resposta quebrada em várias mensagens | n8n | Não coberto | Manter | Paridade | Parâmetro da persona |
| AGT-13 | Ferramenta de horários: janela do agente, agendamentos, Google busy, no máximo 3 opções, retorna `google_calendar_checked` | `available-slots` | SYS-SCH-01, 6.4 (`get_availability`), 8.1 | Redesenhar | Paridade | Limite de opções vira policy. Slot opaco elimina erro de data e ano |
| AGT-14 | Ferramenta de agendamento com evento no Google e link do Meet | n8n sub-fluxo, `book-evaluation` | SYS-SCH-02 a SYS-SCH-04, 6.4 (`book_appointment`) | Redesenhar | Paridade | State machine e idempotência do PRD |
| AGT-15 | Ferramenta de captura de nome, recusando o que não parece nome | `save-lead-name` | Não coberto | Manter | Paridade | |
| AGT-16 | Ferramenta de classificação de desfecho e etiqueta (inclui não-paciente) | `classify-conversation` | Parcial (SYS-AI-01) | Redesenhar | Paridade | |
| AGT-17 | Ferramenta de movimentação de funil: qualificação, procedimento, etiqueta de campanha | `crm-move` | Parcial (SYS-CRM-01, SYS-CRM-02) | Redesenhar | Paridade | Via evento de domínio |
| AGT-18 | Passar para humano: pausa a IA e avisa a equipe por template | `request-human` | SYS-AI-06, 6.4 (`request_handoff`) | Manter | Paridade | Aviso por template não está no PRD |
| AGT-19 | Persona por clínica: nome, tom, se declara IA quando perguntado | prompt no n8n, `agent_configs.agent_name` | Não coberto | Redesenhar | Paridade | Persona e policy versionadas. Prompts: repositório privado `glow-hub-docs` (`docs/04-agentes/`) |
| AGT-20 | Campanha temporária no texto do agente, com data de reversão manual | prompt, `additional_instructions`, texto do cutucão | Não coberto | Redesenhar | Paridade | Configuração com vigência, sem reversão manual |
| AGT-21 | Regras de conselho profissional (CFO, CFBM) no comportamento do agente | prompt | Parcial (9.1, só anúncios; 16 cita CFM) | Redesenhar | Paridade | Policy pack por conselho |
| AGT-22 | Agente agenda sozinho ou só qualifica, por clínica | variação de prompt | 7.2 (`allowed_actions`) | Redesenhar | Paridade | |
| AGT-23 | Desenho Dispatcher, Wrapper e Core no n8n | n8n, fora de uso | n/a | Descontinuar (a decidir) | n/a | Não é o caminho de produção |

## Agenda

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| AGD-01 | Visões dia, semana e mês; filtro por especialista; navegação e "hoje" | `agenda.tsx` | Não coberto (UI) | Manter | Paridade | |
| AGD-02 | Criar agendamento manual: especialista, cliente com busca, horário da grade; sincroniza Google | `agenda.tsx` (insert direto) + `manage-appointment` | 6.2 (`POST /v1/appointments`) | Redesenhar | Paridade | Hoje grava antes de sincronizar. No alvo passa pela state machine |
| AGD-03 | Remarcar | `manage-appointment` | SYS-SCH-05, 4.5 | Redesenhar | Paridade | |
| AGD-04 | Cancelar | `manage-appointment` | SYS-SCH-06 | Redesenhar | Paridade | |
| AGD-05 | Editar detalhes (especialista, cliente, duração) e observações | `manage-appointment` | Não coberto | Manter | Paridade | |
| AGD-06 | Excluir agendamento | `manage-appointment` | Não coberto | Redesenhar | Paridade | Virar cancelamento auditado |
| AGD-07 | Confirmar consulta (`confirmado` = paciente confirmou) | `agenda.tsx` (update direto) | Conflito com `confirmed` do PRD (4.3) | Redesenhar | Paridade | Campo de confirmação de presença separado do estado da reserva (C3 da revisão) |
| AGD-08 | Concluir consulta (base do marco "compareceu") | `agenda.tsx` (update direto) | SYS-SCH-08, 6.2 (`attendance`) | Redesenhar | Paridade | `attendance_source = manual_verified` |
| AGD-09 | Detalhe: perfil do cliente, consultas concluídas, primeiro contato, resumo da conversa | `agenda.tsx` | Não coberto | Manter | Paridade | |
| AGD-10 | Painel D-1 "Próximas 24 horas": tarefa por consulta, link do Meet, atalho wa.me, marcar feita, confirmar retorno, tempo real | `operator_tasks`, `create-reminder-tasks`, `agenda.tsx` | Não coberto | Manter | Paridade | Inclui notificação do navegador para nova tarefa D-1 com a aba em segundo plano (`agenda.tsx`, canal `operator-tasks-realtime`). Ao confirmar, dispara Meta CAPI (MAR-05) |
| AGD-11 | Criar, atualizar e cancelar evento no Google | n8n (workflows de sync por clínica) | SYS-SCH-02 a SYS-SCH-07 | Redesenhar | Paridade | Integração direta ([ADR 0014](../adr/0014-calendar-provider-google.md)). OAuth reconectado no cutover |
| AGD-12 | Horários ocupados no Google, ignorando dia inteiro, cancelados e "livre" | n8n (ação `busy`) | SYS-SCH-01 (FreeBusy) | Redesenhar | Paridade | FreeBusy não preserva a regra de dia inteiro. Usar `events.list` (`singleEvents=true`) filtrado na agenda do profissional, ou decidir mudar a regra ([ADR 0014](../adr/0014-calendar-provider-google.md), [Integrações](../03-arquitetura/integracoes.md)). Caso de teste de paridade com evento de dia inteiro |
| AGD-13 | Link do Google Meet para avaliação online | n8n (`create_meet`) | Não coberto | Manter | Paridade | |
| AGD-14 | Janela do agente (`ai_booking_hours`) separada do horário da clínica; horários online (`online_hours`) | `agent_configs` | Parcial (7.2) | Redesenhar | Paridade | |
| AGD-15 | Presencial por unidade (clínica B) | prompt e agenda da clínica | Parcial (2, "locais"; 1.2 põe unidades em P2) | Redesenhar | Paridade | Entidade `locations` |
| AGD-16 | Tabela `pending_appointments` | legado do fluxo original | n/a | Descontinuar (a decidir) | n/a | Não migrar |

## CRM

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| FUN-01 | Kanban de oportunidades com arrastar entre estágios | `crm.tsx` | Parcial (SYS-CRM-01, SYS-CRM-02) | Manter | Paridade | |
| FUN-02 | Até 3 funis, funil principal, criar funil com estágios | `pipelines`, `pipeline_stages` | Não coberto (4.2 é fixo) | Redesenhar | Paridade | Estágios mapeados para estado canônico (C5) |
| FUN-03 | Funil padrão (Novo, Em atendimento, Qualificado, Avaliação agendada, Compareceu, Ganho, Perdido) | criado à mão no onboarding | Não coberto | Redesenhar | Paridade | Seed automático na criação do tenant |
| FUN-04 | Movimentação automática: conversa nova cria oportunidade, resposta avança, status reflete no funil, etiquetas acompanham | triggers `trg_crm_new_conversation`, `trg_advance_opp_on_reply`, `trg_sync_opp_from_status`, `trg_sync_conversation_tags`; `crm_move_opp`, `crm_qualify_opp` | SYS-CRM-01 | Redesenhar | Paridade | Projeções sobre eventos de domínio |
| FUN-05 | Ficha: procedimento, valor, objeção, data prevista, notas, histórico da conversa | `crm.tsx` | Parcial (5.2 `opportunities`) | Manter | Paridade | Valor em unidade menor |
| FUN-06 | Iniciar conversa com template a partir da oportunidade | `crm.tsx`, `whatsapp-send-template` | Não coberto; invariante 8 | Redesenhar | Paridade | Mesma regra de INB-11 |
| FUN-07 | Status da conversa: `em_andamento`, `agendado`, `sem_interesse`, `perdido`, `descartado` | `conversations.status` | Parcial (4.1 tem outros estados) | Redesenhar | Paridade | Ver [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md) |

## Clientes e especialistas

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| CLI-01 | Clientes: lista, busca, criar, editar, detalhe com histórico de agendamentos | `pacientes.tsx` | SYS-CRM-03 (`contacts`) | Manter | Paridade | |
| CLI-02 | Campos CPF, RG, endereço, profissão, Instagram, cidade, aniversário, observações | `patients` | Conflito com 10.2 (coleta mínima) | Redesenhar | Paridade | Decisão D1 e [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) antes do ETL |
| CLI-03 | Especialistas: nome, especialidade, e-mail, telefone, ativo; exclusão bloqueada com agendamento futuro | `medicos.tsx`, `doctors` | SYS-CFG-02 (`professionals`) | Manter | Paridade | |
| CLI-04 | Grade semanal por especialista: início, fim, duração do slot, dia ativo | `schedules` | Parcial (`availability_policies`) | Redesenhar | Paridade | |
| CLI-05 | Duração por procedimento | `procedure_durations` (Meu Agente) | SYS-CFG-01 (`services.duration_min`) | Redesenhar | Paridade | Junta com o catálogo de serviços (AGC-02) |
| CLI-06 | Contagem de agendamentos no mês por especialista | `medicos.tsx` | Não coberto | Manter | Pós-cutover | |

## Meu Agente (configuração)

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| AGC-01 | Nome da clínica exibido, nome do agente, tom de voz, idioma, saudação por horário, prévia da apresentação | `configurar-agente.tsx`, `agent_configs` | Não coberto | Redesenhar | Paridade | Persona versionada (AGT-19) |
| AGC-02 | Lista de serviços oferecidos com sugestões | `agent_configs.services` | SYS-CFG-01 | Redesenhar | Paridade | Catálogo com preço informativo e versão publicada |
| AGC-03 | Horário de funcionamento por dia, com cópia de segunda para os demais | `agent_configs.business_hours` | SYS-CFG-01 | Manter | Paridade | |
| AGC-04 | Informações que o agente deve coletar do lead | `agent_configs.info_to_collect` | Parcial (10.2) | Redesenhar | Paridade | Limitar à coleta mínima |
| AGC-05 | Instruções especiais (uma por linha) | `agent_configs.additional_instructions` | SYS-CFG-04 | Redesenhar | Paridade | Hoje "Meu Agente" não alimenta o prompt em produção (como-funcionam.md). No alvo, a configuração é a fonte |
| AGC-06 | Indicador de completude da configuração | `configurar-agente.tsx` | Não coberto | Manter | Pós-cutover | |
| AGC-07 | Gerar prompt ao salvar | webhook n8n `gerar_prompt` | SYS-CFG-04 | Descontinuar (a decidir) | n/a | Prompt montado a partir de persona e policy |
| AGC-08 | Testar o agente em chat | webhook n8n `testar_agente` | SYS-ID-03, 6.2 (`/v1/agent/simulations`) | Redesenhar | Paridade | Sandbox do PRD, sem efeitos externos |
| AGC-09 | Follow-up de leads inativos: liga/desliga, dias sem resposta | `followup_enabled`, `followup_days` | Parcial (2, Messaging Automation) | Manter | Paridade | Base legal própria (C10) |
| AGC-10 | Cutucões de 1h e 5h com texto editável; zero no segundo desativa | `nudge_*` | Não coberto | Manter | Paridade | |
| AGC-11 | Meta CAPI: Pixel ID, token, test event code | `agent_configs.meta_pixel_id`, `meta_capi_token`, `meta_test_event_code` | Não coberto; invariante 3 | Redesenhar | Paridade* | Token cifrado com KMS ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)). Decisão D2 |
| AGC-12 | Alertas de KPI: liga/desliga, meta de taxa de confirmação, template, botão de teste | `kpi-alert-check` | Não coberto (E16 da revisão) | Manter | Paridade* | |
| AGC-13 | Conectar WhatsApp por QR code, reconectar e desconectar | código legado em `configurar-agente.tsx` (instância Evolution via webhook n8n) | n/a | Descontinuar (a decidir) | n/a | Contradiz a decisão "só API oficial" |
| AGC-14 | Solicitar conexão pela API oficial (contato com o suporte) | `configurar-agente.tsx` | 6.2 (`/v1/integrations/whatsapp/connect`) | Redesenhar | Paridade | Conexão assistida pelo admin (ADM-02). Embedded Signup depois ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |

## Templates

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| TPL-01 | Lista de templates com status (rascunho, em análise, aprovado, rejeitado) | `templates.tsx`, `message_templates` | Parcial (2, Channel Gateway) | Manter | Paridade | |
| TPL-02 | Criar template (nome, categoria, conteúdo, exemplos de variáveis) e enviar para análise da Meta | `submit-template` | Não coberto | Manter | Paridade | |
| TPL-03 | Sincronizar status com a Meta | `refresh-templates`, botão Atualizar | Não coberto | Redesenhar | Paridade | Sync agendado e por webhook; hoje fica "pendente" no painel |
| TPL-04 | Contato de handoff: nome e WhatsApp que recebem o aviso | `agent_configs.handoff_notify_name`, `handoff_notify_phone` | Não coberto | Manter | Paridade | |
| TPL-05 | Custos de envio Meta por período: total, mensagens, custo médio, por template | `templates.tsx` (preço fixo por categoria no código) | Parcial (NFR-12) | Redesenhar | Pós-cutover | A Meta cobra por mensagem de template desde 01/07/2025, com faixas de volume e gratuidades. Custo calculado a partir do objeto `pricing` dos webhooks de status, guardado por mensagem, e conciliado com a pricing analytics da WABA. Tabela de preço só como estimativa antes do envio |
| TPL-06 | Templates obrigatórios por clínica (handoff, follow-up) | onboarding manual | Não coberto | Manter | Paridade | Checklist do onboarding |

## Rotinas automáticas

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| ROT-01 | Cutucões dentro da janela de 24h, a cada 15 min | pg_cron → `send-nudges` | Parcial (SYS-AUT-01, SYS-AUT-02) | Redesenhar | Paridade | `scheduled_jobs` + sweeper ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| ROT-02 | Follow-up por template, diário | pg_cron → `send-followups` | Parcial (SYS-AUT-01, SYS-AUT-02) | Redesenhar | Paridade | |
| ROT-03 | Tarefas D-1 para consultas nas próximas 25h, de hora em hora | pg_cron → `create-reminder-tasks` | Não coberto | Redesenhar | Paridade | |
| ROT-04 | Alerta de KPI em dias úteis | pg_cron → `kpi-alert-check` | Não coberto | Redesenhar | Paridade* | |
| ROT-05 | Marcar perdido após 5 dias sem resposta ao follow-up | pg_cron `mark-lost-inactive-daily` | Não coberto | Manter | Paridade | Prazo configurável |
| ROT-06 | Exclusões: conversas pausadas e etiquetas `teste`, `fornecedor`, `recrutamento`, `prospeccao`, `descartado` | edge functions de rotina | Parcial (SYS-AUT-02) | Manter | Paridade | |
| ROT-07 | Modo `?dry=1`: calcula sem enviar | `send-nudges`, `send-followups` | SYS-ID-03 | Manter | Paridade | |
| ROT-08 | Autenticação das rotinas por `cron_key` | `app_config` | n/a | Descontinuar (decidido) | n/a | Cloud Scheduler com identidade de serviço |

## Relacionamento

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| REL-01 | Aniversariantes do mês com mensagem pronta por link wa.me | `relacionamento.tsx` | Não coberto | Redesenhar | Pós-cutover | O link abre o WhatsApp do usuário, fora do número oficial. No alvo, envio por template na plataforma |
| REL-02 | NPS: média, % de promotores, NPS, lista de respostas (Pro em diante) | `relacionamento.tsx`, `nps_responses` | Não coberto | Adiar | Pós-cutover | A coleta das respostas não aparece no frontend nem nas edge functions listadas. Decisão D5 |
| REL-03 | Reativação: clientes com consulta confirmada no passado e sem consulta futura, com atalho para a conversa | `relacionamento.tsx` | Não coberto | Manter | Paridade* | |

## Relatórios

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| RPT-01 | KPIs do período: total, confirmados, fins de semana, taxa de conversão (Pro em diante) | `relatorios.tsx` | 6.2 (`/v1/analytics/funnel`) | Redesenhar | Paridade | Projeção |
| RPT-02 | Agendamentos por dia (gráfico) | `relatorios.tsx` | Parcial (5.4) | Manter | Paridade | |
| RPT-03 | Por especialista | `relatorios.tsx` | Não coberto | Manter | Paridade | |
| RPT-04 | Por atendente humano: assumidas, viraram agendamento, viraram confirmado, % de fechamento | `relatorios.tsx` (`assumed_by`) | Não coberto | Redesenhar | Paridade | Hoje "devolver ao agente" apaga `assumed_by` e `assumed_at` (`conversas.tsx`), e o relatório filtra `assumed_by` não nulo: conversa devolvida some. No alvo, sai do histórico append-only de handoff (E13). O histórico anterior ao cutover só cobre conversas ainda assumidas; o resto não é recuperável |
| RPT-05 | Agendamentos recentes | `relatorios.tsx` | Não coberto | Manter | Paridade | |
| RPT-06 | Relatório semanal por origem com marcos (qualificado, agendado, compareceu, não paciente) | `vw_lead_marcos` + SQL manual (relatorio-semanal.md) | Parcial (SYS-MKT-03, SYS-MKT-09, 5.4) | Redesenhar | Paridade | Projeção consultável no console, sem SQL manual |

## Marketing

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| MAR-01 | Gestão de Tráfego, visão geral: gasto hoje, conversas 24h, CPA médio 7d, anúncios ativos, contas registradas | `gestao-trafego.tsx`, `ads_accounts` | SYS-MKT-08 (P1) | Adiar | P1 | Hoje sem dados: `ads_metrics_daily` vazia |
| MAR-02 | Guardrails: CPA alvo, CPA de alerta, teto de gasto diário, autopilot desligado (só leitura) | `ads_config` | SYS-MKT-07, 9.2 | Adiar | P1 | Edição não implementada |
| MAR-03 | Coleta de métricas de anúncios | `meta-ads-sync` (sem rotina agendada) | SYS-MKT-08 | Adiar | P1 | |
| MAR-04 | Sugestões e log de decisões | `meta-ads-analyze` (sem rotina), `ads_suggestions`, `ads_decisions_log` | 9.2 (L0), SYS-MKT-08 (P1) | Adiar | P1 | Sugestões são L0 do PRD. Otimização com `optimization_proposals` é SYS-MKT-11 (P2) |
| MAR-05 | Meta CAPI: evento `Schedule` com dados por hash e `event_id` ao confirmar consulta no D-1 | `send-meta-conversion` | Não coberto; invariante 3 | Redesenhar | Paridade* | Opt-in, lista fechada de campos, revisão jurídica (D2). Hoje só o caminho D-1 dispara, pelo navegador, com erro silencioso; o "Confirmar" da agenda não dispara. Gatilho decidido de forma explícita em D2 (proposta: confirmação de presença, não reserva), emitido via outbox, `event_id` determinístico (hash de `appointment_id` + `event_name`), retry com DLQ (E20 da revisão) |
| MAR-06 | Etiqueta de campanha aplicada pela ferramenta do agente | `crm-move` | Parcial (SYS-MKT-03) | Manter | Paridade | |
| MAR-07 | Gestão Financeira: simulador de receita, custos, marketing e resultado, sem dados reais | `gestao-financeira.tsx` | Não coberto | Descontinuar (a decidir) | n/a | Decisão D5 |

## Planos e cobrança

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| BIL-01 | Página de planos: Start R$ 449, Pro R$ 647, Clínica R$ 997, Enterprise sob consulta; checkout Stripe | `planos.tsx`, webhook n8n `stripe-checkout` | Parcial (2, Billing; 6.2 `/v1/billing/usage`) | Redesenhar | Paridade* | Stripe direto no backend (EP-42, M4). Estado do Stripe a confirmar (funcionalidades.md). Se as clínicas atuais pagam pelo checkout atual, a parte de assinatura do EP-42 sobe para o M3 |
| BIL-02 | Clínica nasce `pending`; ativa após WhatsApp configurado e pagamento confirmado | `clinics.plan` | Conflito (PRD prevê trial) | Manter | Paridade | C2 da revisão |
| BIL-03 | Gating por plano: Relatórios e NPS no Pro em diante, Sugestões no Start em diante, usuários 1/3/ilimitado, 500 conversas/mês no Start | telas + `planos.tsx`, `usuarios.tsx` | Parcial (quotas em Identity & Tenancy) | Redesenhar | Paridade* | Entitlements no backend. Hoje só no frontend e sem medição de conversas. Mesma regra de BIL-01 |
| BIL-04 | Contas cortesia fora das métricas de receita | `clinics.is_courtesy`, `courtesy_reason` | Não coberto | Manter | Paridade | O ETL preserva `is_courtesy` |
| BIL-05 | Cupom de primeiro mês | Stripe | Não coberto | Manter | Pós-cutover | |
| BIL-06 | Indicação entre clínicas: código próprio, uso no cadastro, status pendente, convertida, recompensa; compartilhar por WhatsApp | `indicacoes.tsx`, `referrals`, `cadastro.tsx` | Não coberto | Manter | Pós-cutover | |

## Feedback

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| FDB-01 | Sugestões e melhorias: texto, até 3 imagens, status (recebida, em análise, planejada, concluída) | `sugestoes.tsx`, `suggestions`, Storage | Não coberto | Manter | Pós-cutover | |

## Admin da plataforma

O código do admin vive em outro projeto Lovable e não foi lido nesta revisão. As linhas vêm de `funcionalidades.md` e das edge functions. Detalhar quando o código for levantado.

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| ADM-01 | Lista e gestão de clínicas, plano, cortesia | admin Lovable | Parcial (1.1 `platform_operator`) | Redesenhar | Paridade | Área admin dentro do app `web` |
| ADM-02 | Conexão do WhatsApp da clínica pelo admin | `admin-connect-whatsapp` | 6.2 (`/v1/integrations/whatsapp/connect`) | Redesenhar | Paridade | Token cifrado com KMS |
| ADM-03 | Usuários, agentes, onboarding, conexões, ações | admin Lovable | Não coberto | Redesenhar | Paridade | Acesso escopado e auditado (10.1) |
| ADM-04 | Pagamentos e calculadora | admin Lovable | Não coberto | Redesenhar | Pós-cutover | |
| ADM-05 | Dashboard da plataforma | admin Lovable | Não coberto | Redesenhar | Pós-cutover | |

## Plataforma e legado

| ID | Funcionalidade atual | Onde vive hoje | Cobertura no PRD | Destino | Fase alvo | Observação |
|---|---|---|---|---|---|---|
| PLT-01 | Um workflow n8n por clínica, clonado a cada onboarding | n8n | n/a | Descontinuar (decidido) | n/a | Um runtime para todas as clínicas ([ADR 0018](../adr/0018-substituicao-do-n8n.md)) |
| PLT-02 | Tokens por clínica em texto puro (WhatsApp, CAPI, secret de agenda) | `whatsapp_instances`, `agent_configs` | 10.1 | Redesenhar | Paridade | KMS envelope ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |
| PLT-03 | Edge functions, pg_cron, Supabase Realtime, Storage | Supabase | n/a | Descontinuar (decidido) | n/a | Substituídos por `api`, `worker`, Cloud Scheduler, SSE e Cloud Storage. Desligamento em [Estratégia de migração](../05-migracao/estrategia.md) |
| PLT-04 | Tabela legada de leads de uma clínica (com CPF) | Supabase | Conflito com 10.2 | Descontinuar (a decidir) | n/a | Não migrar sem decisão D1 |
| PLT-05 | Captura de erros do Lovable | `lib/lovable-error-reporting.ts` | NFR-11 | Descontinuar (decidido) | n/a | Error Reporting do GCP ([Observabilidade](../04-infra/observabilidade.md)) |

## Funcionalidades novas do PRD sem equivalente hoje

Não são paridade. Ficam listadas para não se perderem no roadmap.

| Funcionalidade do PRD | Requisito | Situação hoje |
|---|---|---|
| Lembrete automático de consulta ao paciente | SYS-AUT-01, SYS-AUT-02 | Não existe. Confirmação é manual no D-1 (decisão D6) |
| Sync incremental Google → plataforma e `needs_reconciliation` | SYS-SCH-07, 8.2 | Não existe |
| Opt-out explícito e registro de consentimento | SYS-CH-05, `consent_records` | Não existe nas fontes |
| Kill switch por canal, agente e tenant | SYS-CFG-05 | Só `ai_paused` por conversa |
| Versão publicada de configuração e rollback | SYS-CFG-04 | Não existe |
| Importar dados públicos do site como rascunho | SYS-CFG-03 | Não existe |
| Briefing de campanha e rascunho de textos | SYS-MKT-01, SYS-MKT-02 | Não existe |
| Chat web e widget | 1.2 | Não existe |
| Medição de uso para franquia | 1.2, `usage_records` | Não existe |
