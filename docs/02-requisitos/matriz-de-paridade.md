# Matriz de paridade

Inventário das capacidades que o Glow Hub (v0) entrega hoje às clínicas. É o piso de features do produto novo ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)): cada capacidade aponta a feature do [Catálogo de features](catalogo-de-features.md) que a cobre e a fase em que precisa existir.

A paridade é de capacidade. Tela, rota, nome, schema, estado e comportamento da plataforma nova vêm do catálogo e dos docs de arquitetura ([Modelo de dados](../03-arquitetura/modelo-de-dados.md), [Configurações](../03-arquitetura/configuracoes.md), [UX e interface](../03-arquitetura/ux-e-interface.md), [Agent runtime](../03-arquitetura/agent-runtime.md)), não da v0. O teste de paridade compara resultado, não tela.

É o gate funcional do cutover: nenhuma clínica é importada antes de toda linha "Paridade" que ela usa passar no seu caso do roteiro de aceite ([checagem de paridade](../05-migracao/estrategia.md#checagem-de-paridade)). O gate é de capacidade: quando uma feature ampla cobre uma capacidade estreita (ex.: F-ATD-16 para o painel D-1), basta a parte que entrega a capacidade. Quando só parte da feature entra no gate, a nota diz qual.

Levantamento de 08/11/2026 a partir do código das telas (`glow-hub-frontend/src/routes`, `src/components`, `src/lib`) e do repositório privado `glow-hub-docs`. Análise das lacunas e contradições: [Revisão do PRD](revisao-do-prd.md). Descrição da v0: [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md).

## Legenda

**Colunas**

| Coluna | Conteúdo |
|---|---|
| Capacidade da v0 | O que a clínica consegue fazer hoje |
| Onde vive na v0 | Arquivo, função ou tabela da v0. Serve para achar a fonte de dados da importação e a origem das lições. Não é referência de desenho |
| Cobertura no PRD | ID do requisito, seção ou "não coberto". "Parcial" quando o PRD trata a necessidade sem cobrir toda a capacidade |
| Coberta por | Feature do catálogo que entrega a capacidade, ou descontinuação (tabela abaixo) |
| Fase alvo | Quando a feature precisa estar pronta (tabela abaixo) |
| Nota | Lição da v0, regra de importação ou decisão pendente. Não descreve a solução: ela está na feature |

**Coberta por**

| Valor | Significado |
|---|---|
| `F-*` | Feature do [catálogo](catalogo-de-features.md). Pode cobrir a capacidade com outro desenho, outro nome e outro fluxo |
| Descontinuado (decidido) | Não existe no produto novo. Decorre de decisão tomada (desligamento de Supabase e n8n, [ADR 0001](../adr/0001-migracao-total-para-gcp.md) e [ADR 0018](../adr/0018-substituicao-do-n8n.md)) |
| Descontinuado (a decidir, Dn) | Proposta de não ter no produto novo. Depende da decisão `Dn` em [Decisões pendentes](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto) |

Quando a linha é um mecanismo da v0 (n8n, geração de prompt, captura de erro do Lovable), a coluna diz a feature que cobre a necessidade e que o mecanismo é descontinuado.

**Fase alvo**

| Valor | Significado |
|---|---|
| Paridade | Precisa existir antes do cutover da primeira clínica. Milestones M0d, M0 a M3a do [Roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-milestones-e-migração), com o WhatsApp já no P0 técnico (E2 e E4 da revisão). No catálogo: Fundação e P0 técnico |
| Pós-cutover | Depois que as duas clínicas foram importadas, antes de abrir para clínicas novas (M4). No catálogo: P0 lançamento |
| P1, P2 | Fases do PRD (seção 1.2) |
| n/a | Sem fase: item descontinuado |

Itens com `*` na fase dependem de confirmar uso real com as clínicas. Um item `Paridade*` só bloqueia o gate do cutover depois que o uso for confirmado. Prazo: a discovery do M0d ([EP-90](../06-planejamento/epicos.md), antes do fim do M0, [Roadmap](../06-planejamento/roadmap.md#m0d-design-do-produto)). Item que a discovery não conseguir fechar tem como prazo final o início do piloto (fase F2 da [migração](../05-migracao/estrategia.md#f2-piloto-em-staging-com-número-de-teste)); sem confirmação até lá, cai para Pós-cutover.

Quando o catálogo propõe uma fase diferente para a feature, a nota diz. A fase desta matriz continua valendo para o gate até a proposta ser aceita.

Nomes de tabela, coluna, status e tela nas colunas "Capacidade da v0" e "Onde vive na v0" são da v0. Nomes alvo só vêm do [Modelo de dados](../03-arquitetura/modelo-de-dados.md). Um nome alvo citado na nota aponta para lá.

Os IDs desta matriz (`INB-01` etc.) são estáveis. O catálogo ([checagem de piso](catalogo-de-features.md#checagem-de-piso)) e os [Épicos](../06-planejamento/epicos.md) os citam. Os prefixos não repetem os do PRD (`SYS-*`) nem os do catálogo (`F-*`): conta e acesso usa `ACC`, Meu Agente `AGC`, CRM `FUN`, marketing `MAR`.

## Conta e acesso

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| ACC-01 | Login com e-mail e senha | `login.tsx`, Supabase Auth | SYS-ID-01, 10.1 | F-EQP-01 | Paridade | Importação: hash de senha importado para o Identity Platform, sem reset ([ADR 0009](../adr/0009-identity-platform.md)) |
| ACC-02 | Esqueci minha senha e redefinição | `forgot-password.tsx`, `reset-password.tsx` | Não coberto | F-EQP-01 | Paridade | |
| ACC-03 | Cadastro self-service: cria clínica, perfil e configuração do agente; aceita código de indicação | `cadastro.tsx`, trigger `handle_new_user` | SYS-ID-01 | F-ONB-01, F-OPS-01 | Pós-cutover | As clínicas atuais entram pela importação (F-OPS-08). Clínica nova durante a migração é criada pela operação. Lição: na v0 a criação roda num trigger de auth |
| ACC-04 | Banner "ative seu plano" em `pending`; bloqueio em `expired`, `cancelled`, `payment_failed` | `DashboardLayout.tsx`, `TrialBanner.tsx`, `PlanBlocker.tsx` | Parcial (Billing, sem req.) | F-COB-01 | Paridade | Lição: na v0 o bloqueio é só no frontend. A promessa "dados salvos por 30 dias" vira regra de retenção ([ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) |
| ACC-05 | Meu Perfil: nome, telefone, nome da clínica, cidade, troca de senha | `perfil.tsx` | Não coberto | F-EQP-02, F-CFG-01 | Paridade | |
| ACC-06 | Usuários: listar membros e convidar por e-mail, com limite por plano | `usuarios.tsx`, tabela `clinic_invites` | SYS-ID-01, SYS-ID-02 | F-EQP-03 | Paridade | Na v0 a lista é fixa e o convite é simulado no frontend; a equipe é vinculada à mão (onboarding-clinica.md) |
| ACC-07 | Papéis: `profiles.role`, admin da plataforma por `admin_users` / `is_admin()` | `AuthContext.tsx`, políticas RLS | 10.1 (RBAC) | F-EQP-04, F-OPS-04 | Paridade | Papéis alvo no [Modelo de dados](../03-arquitetura/modelo-de-dados.md#identity-billing-e-plataforma) |
| ACC-08 | Bloqueio da tradução automática do navegador (`notranslate`) | `__root.tsx` | Não coberto | F-BAS-01 | Paridade | Lição: a tradução do navegador derruba o React |

## Dashboard

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| DSH-01 | Agenda de hoje: total, confirmadas, pendentes, canceladas, com atualização em tempo real | `dashboard.tsx`, Realtime em `appointments` | 1.2 ("dashboard operacional") | F-ANL-01 | Paridade | |
| DSH-02 | Funil de atendimento por status da conversa e taxa de conversão, com atualização em tempo real | `dashboard.tsx`, Realtime em `conversations` | SYS-AUT-03, 5.4 | F-ANL-02 | Paridade | |
| DSH-03 | Status do agente (ativo, aguardando WhatsApp, pendente) e cartão "configure em 3 passos" | `dashboard.tsx` | 17 (item 1) | F-ANL-01, F-ONB-02 | Paridade | |

## Conversas (inbox)

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| INB-01 | Lista com busca por nome ou telefone, filtros por status e "não lidas", prévia da última mensagem; separador por dia na conversa | `conversas.tsx` | 6.2 (`GET /v1/conversations`) | F-ATD-01 | Paridade | |
| INB-02 | Não lidas por usuário; marcar lida; marcar todas | `conversation_reads`, `mark_conversation_read`, `mark_all_conversations_read`, `get_conversation_counts` | Não coberto | F-ATD-02 | Paridade | |
| INB-03 | Lista e conversa atualizadas em tempo real | Supabase Realtime (`conversations`, `messages`) | Não coberto | F-ATD-03 | Paridade | Mecanismo alvo: SSE com LISTEN/NOTIFY ([ADR 0010](../adr/0010-realtime-sse-listen-notify.md)) |
| INB-04 | Notificação do navegador para mensagem do cliente com aba em segundo plano | `conversas.tsx` | Não coberto | F-BAS-02 | Paridade | Depende de F-ATD-03 |
| INB-05 | Assumir conversa (pausa o agente) e devolver ao agente | `conversas.tsx` (update direto em `conversations`) | SYS-AI-06, SYS-CH-05, `POST /v1/conversations/{id}/handoff` | F-ATD-04, F-IAG-12 | Paridade | O PRD não cobre a devolução. Lição: na v0 devolver apaga quem assumiu (ver RPT-04) |
| INB-06 | Resposta em texto livre dentro da janela de 24h; recusa com `window_expired` fora dela | `whatsapp-send` | SYS-CH-04 | F-ATD-05 | Paridade | |
| INB-07 | Áudio gravado no navegador e enviado como mensagem de voz | `conversas.tsx` (opus-recorder), `whatsapp-send-media` | Não coberto | F-ATD-06 | Paridade | |
| INB-08 | Envio de imagem e PDF até 16 MB, qualquer `image/*` | `whatsapp-send-media`, bucket `wa-media`, `conversas.tsx` | Não coberto | F-ATD-06 | Paridade | Lição: passam imagens que a Meta recusa (webp, heic, gif, acima de 5 MB). Limites da Cloud API por tipo: imagem jpeg/png até 5 MB, documento até 100 MB, áudio e vídeo até 16 MB |
| INB-09 | Exibição de áudio, imagem, vídeo e documento recebidos por URL assinada | `conversas.tsx` (`MediaBubble`), bucket `wa-media` | Parcial (5.1, retenção de anexos) | F-ATD-07 | Paridade | |
| INB-10 | Envio de template aprovado com variáveis e prévia, fora da janela | `whatsapp-send-template` | SYS-CH-04 | F-ATD-08 | Paridade | |
| INB-11 | "Nova conversa": template para número que ainda não é lead; se já existe, abre a conversa | `conversas.tsx`, `whatsapp-send-template` | Não coberto; conflita com invariante 8 | F-ATD-09, F-PRV-03 | Paridade | Registro de base legal no envio ativo (D3). Do F-PRV-03, só o mínimo (registro da base legal do contato ativo) entra no gate; o restante é P0 lançamento |
| INB-12 | Etiquetas manuais na conversa e filtro por etiqueta | `conversations.tags` | Não coberto | F-ATD-10 | Paridade | Lição: na v0 a etiqueta também faz papel de classificação (AGT-16) e de exclusão de automação (ROT-06) |
| INB-13 | Status de entrega `sent`, `delivered`, `read`, `failed`, sem rebaixar | `wa-status`, `apply_message_status` | SYS-CH-07 (sem `read`) | F-ATD-11 | Paridade | Regra de ordem e de `failed` na E10 da revisão |
| INB-14 | Indicador e controle da janela de 24h | `window_expires_at`, `trg_bump_conversation_last_message` | SYS-CH-04 | F-ATD-05 | Paridade | Importação: as fontes não dizem se o trigger da v0 dispara em outbound. O ETL recalcula a janela a partir da última mensagem inbound em vez de copiá-la. Regra alvo em [`channel_sessions`](../03-arquitetura/modelo-de-dados.md#channel_sessions) |
| INB-15 | Copilot: sugerir resposta com IA | `suggest-reply` (OpenAI) | Não coberto | F-ATD-12 | Paridade* | Passa pela interface de provider ([ADR 0012](../adr/0012-provider-de-llm.md)) |
| INB-16 | Score de lead quente, morno, frio na lista | `lib/lead-score.ts` (no navegador) | Não coberto | F-ATD-15 | Pós-cutover | Lição: na v0 o cálculo roda no navegador |
| INB-17 | Atalho "Agendar": localiza ou cria o cliente pelo telefone e abre a agenda | `conversas.tsx` | Não coberto | F-ATD-13 | Paridade | Do F-ATD-13, só a parte de gate entra (dados do contato, próximos agendamentos e atalho Agendar). Remarcar, mudar etapa, etiquetar e opt-out no painel são P0 lançamento ([backlog](../00-visao/escopo-e-fases.md#backlog-do-glow-hub)) |
| INB-18 | Marcar como lida no WhatsApp e mostrar "digitando" | `wa-typing` | Não coberto | F-ATD-14 | Paridade | |

## Agente no WhatsApp

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| AGT-01 | Recebimento do webhook da Meta | n8n (WhatsApp Trigger), um workflow por clínica | SYS-CH-01 | F-IAG-01 | Paridade | Lição: workflow clonado com `clinic_id` antigo já entregou mensagem na clínica errada (L4 em [Operação e lições](../01-estado-atual/operacao-e-licoes.md)) |
| AGT-02 | Ingestão: grava mensagem, baixa mídia, deduplica, informa se a IA está pausada | `inbox-ingest` | SYS-CH-01, SYS-CH-02 | F-IAG-01 | Paridade | |
| AGT-03 | Origem do lead gravada uma vez (anúncio Meta com `ctwa_clid`, site/Google, orgânico, contato ativo) | `inbox-ingest`, `conversations.lead_source` | SYS-MKT-03 | F-CRM-07 | Paridade | Importação: conversas anteriores a 06/11/2026 ficam com origem `unknown` ([mapeamento](../05-migracao/mapeamento-de-dados.md#origem-do-lead)) |
| AGT-04 | Status de entrega encaminhado para atualização | n8n → `wa-status` | SYS-CH-07 | F-ATD-11 | Paridade | |
| AGT-05 | Reações de emoji não acionam o agente | n8n | Não coberto | F-IAG-03 | Paridade | Na v0 só num dos workflows |
| AGT-06 | Freio anti-loop com outros robôs (`bot_loop_detected`) | `inbox-ingest` | Parcial (SYS-AI-08) | F-IAG-08 | Paridade | Lição: o loop não aparece no painel da v0 |
| AGT-07 | Buffer de mensagens em sequência: espera fixa de 15 s ou 5 s, conforme a clínica, reiniciada a cada mensagem nova; responde ao conjunto | n8n + Redis ([Arquitetura atual](../01-estado-atual/arquitetura-atual.md)) | Não coberto | F-IAG-03 | Paridade | Lição: a espera reinicia sem teto (E27 da revisão) |
| AGT-08 | Transcrição de áudio | n8n (OpenAI) | Não coberto | F-IAG-02 | Paridade | |
| AGT-09 | Descrição de imagem | n8n (OpenAI) | Não coberto | F-IAG-02 | Paridade | |
| AGT-10 | PDF lido; vídeo com resposta própria; outros tipos viram marcador | n8n | Não coberto | F-IAG-02 | Paridade | |
| AGT-11 | Resposta por LLM com memória da conversa | n8n AI Agent, OpenAI | SYS-AI-01 a SYS-AI-05, 7.1 | F-IAG-01 | Paridade | |
| AGT-12 | Resposta quebrada em várias mensagens | n8n | Não coberto | F-IAG-04 | Paridade | |
| AGT-13 | Ferramenta de horários: janela do agente, agendamentos, Google busy, no máximo 3 opções | `available-slots` | SYS-SCH-01, 6.4 (`get_availability`), 8.1 | F-IAG-05 | Paridade | Lição: o agente já negou dia disponível e usou ano errado ao responder sem a ferramenta ([Operação e lições](../01-estado-atual/operacao-e-licoes.md)) |
| AGT-14 | Ferramenta de agendamento com evento no Google e link do Meet | n8n sub-fluxo, `book-evaluation` | SYS-SCH-02 a SYS-SCH-04, 6.4 (`book_appointment`) | F-IAG-05, F-AGN-08 | Paridade | |
| AGT-15 | Ferramenta de captura de nome, recusando o que não parece nome | `save-lead-name` | Não coberto | F-IAG-06 | Paridade | |
| AGT-16 | Ferramenta de classificação de desfecho e etiqueta (inclui não-paciente) | `classify-conversation` | Parcial (SYS-AI-01) | F-IAG-06 | Paridade | |
| AGT-17 | Ferramenta de movimentação de funil: qualificação, procedimento, etiqueta de campanha | `crm-move` | Parcial (SYS-CRM-01, SYS-CRM-02) | F-IAG-06 | Paridade | |
| AGT-18 | Passar para humano: pausa a IA e avisa a equipe por template | `request-human` | SYS-AI-06, 6.4 (`request_handoff`) | F-IAG-07, F-BAS-02 | Paridade | Aviso por template não está no PRD |
| AGT-19 | Persona por clínica: nome, tom, se declara IA quando perguntado | prompt no n8n, `agent_configs.agent_name` | Não coberto | F-CFG-05 | Paridade | Importação: prompts por clínica no repositório privado `glow-hub-docs` (`docs/04-agentes/`) são a fonte da persona e da policy publicadas pela operação |
| AGT-20 | Campanha temporária no texto do agente, com data de reversão manual | prompt, `additional_instructions`, texto do cutucão | Não coberto | F-CFG-08 | Paridade | Lição: reversão depende de alguém lembrar |
| AGT-21 | Regras de conselho profissional (CFO, CFBM) no comportamento do agente | prompt | Parcial (9.1, só anúncios; 16 cita CFM) | F-CFG-09 | Paridade | |
| AGT-22 | Agente agenda sozinho ou só qualifica, por clínica | variação de prompt | 7.2 (`allowed_actions`) | F-CFG-07 | Paridade | |
| AGT-23 | Desenho Dispatcher, Wrapper e Core no n8n | n8n, fora de uso | n/a | Descontinuado (a decidir, D7) | n/a | Sem capacidade para o usuário |

## Agenda

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| AGD-01 | Visões dia, semana e mês; filtro por especialista; navegação e "hoje" | `agenda.tsx` | Não coberto (UI) | F-AGN-01 | Paridade | |
| AGD-02 | Criar agendamento manual: especialista, cliente com busca, horário da grade; sincroniza Google | `agenda.tsx` (insert direto) + `manage-appointment` | 6.2 (`POST /v1/appointments`) | F-AGN-02 | Paridade | Lição: na v0 grava antes de sincronizar com o Google |
| AGD-03 | Remarcar | `manage-appointment` | SYS-SCH-05, 4.5 | F-AGN-03 | Paridade | |
| AGD-04 | Cancelar | `manage-appointment` | SYS-SCH-06 | F-AGN-03 | Paridade | |
| AGD-05 | Editar detalhes (especialista, cliente, duração) e observações | `manage-appointment` | Não coberto | F-AGN-04 | Paridade | |
| AGD-06 | Excluir agendamento | `manage-appointment` | Não coberto | F-AGN-03 | Paridade | A capacidade (tirar da agenda) é coberta por cancelamento auditado |
| AGD-07 | Confirmar consulta (`confirmado` = paciente confirmou) | `agenda.tsx` (update direto) | Conflito com `confirmed` do PRD (4.3) | F-AGN-05 | Paridade | Na v0 a confirmação de presença é um estado da reserva (C3 da revisão) |
| AGD-08 | Concluir consulta (base do marco "compareceu") | `agenda.tsx` (update direto) | SYS-SCH-08, 6.2 (`attendance`) | F-AGN-06 | Paridade | |
| AGD-09 | Detalhe: perfil do cliente, consultas concluídas, primeiro contato, resumo da conversa | `agenda.tsx` | Não coberto | F-AGN-07 | Paridade | |
| AGD-10 | Painel D-1 "Próximas 24 horas": tarefa por consulta, link do Meet, atalho wa.me, marcar feita, confirmar retorno, tempo real, notificação do navegador para tarefa nova | `operator_tasks`, `create-reminder-tasks`, `agenda.tsx` | Não coberto | F-ATD-16, F-BAS-02 | Paridade | No gate basta o item de confirmação do dia seguinte da fila, com tempo real e notificação. Na v0, confirmar dispara a Meta CAPI pelo navegador (MAR-05). Importação: tarefas abertas não migram; o sistema gera os itens da fila |
| AGD-11 | Criar, atualizar e cancelar evento no Google | n8n (workflows de sync por clínica) | SYS-SCH-02 a SYS-SCH-07 | F-AGN-08 | Paridade | Cutover: cada clínica reconecta o OAuth ([ADR 0014](../adr/0014-calendar-provider-google.md)) |
| AGD-12 | Horários ocupados no Google, ignorando dia inteiro, cancelados e "livre" | n8n (ação `busy`) | SYS-SCH-01 (FreeBusy) | F-AGN-08 | Paridade | FreeBusy não preserva a regra de dia inteiro. Decisão em [ADR 0014](../adr/0014-calendar-provider-google.md) e [Integrações](../03-arquitetura/integracoes.md). Caso de teste de paridade com evento de dia inteiro |
| AGD-13 | Link do Google Meet para avaliação online | n8n (`create_meet`) | Não coberto | F-AGN-08 | Paridade | |
| AGD-14 | Janela do agente separada do horário da clínica; horários online | `agent_configs` (`ai_booking_hours`, `online_hours`) | Parcial (7.2) | F-CFG-04 | Paridade | Lição: horários em três lugares na v0 ([UX, lições](../03-arquitetura/ux-e-interface.md#lições-da-v0-aplicadas)) |
| AGD-15 | Presencial por unidade (clínica B) | prompt e agenda da clínica | Parcial (2, "locais"; 1.2 põe unidades em P2) | F-AGN-10, F-CFG-03 | Paridade | C12 da revisão |
| AGD-16 | Tabela `pending_appointments` | legado do fluxo original | n/a | Descontinuado (a decidir, D7) | n/a | Não é importada |

## CRM

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| FUN-01 | Kanban de oportunidades: mover o card para qualquer estágio, inclusive ganho, com atualização em tempo real | `crm.tsx` (menu "Mover para…", Realtime em `opportunities`) | Parcial (SYS-CRM-01, SYS-CRM-02) | F-CRM-04 | Paridade | O desenho alvo restringe: etapas mapeadas para estados de agenda não aceitam arraste (a ação abre na agenda); ganho só depois de comparecimento. Aceite pendente em D9. Casos no roteiro de aceite ([Funil](../05-migracao/estrategia.md#checagem-de-paridade)) |
| FUN-02 | Até 3 funis, funil principal, criar funil com 2 ou mais estágios quaisquer | `pipelines`, `pipeline_stages`, `crm.tsx` | Não coberto (4.2 é fixo) | F-CRM-03 | Paridade | C5 da revisão. O desenho alvo restringe: todo funil ativo precisa de etapas para `new`, `engaged`, `booked`, `attended` e `lost`; uma oportunidade aberta por contato, em qualquer funil (a v0 não impede várias). Aceite pendente em D9. Importação: regra `open_opportunity_merge` ([Modelo de dados](../03-arquitetura/modelo-de-dados.md#importação-da-v0)) e etapa faltante acrescentada a funil customizado ([Mapeamento](../05-migracao/mapeamento-de-dados.md#pipelines-pipeline_stages-opportunities)) |
| FUN-03 | A clínica começa com um funil pronto que cobre a jornada até o comparecimento | Funil padrão criado à mão no onboarding (Novo, Em atendimento, Qualificado, Avaliação agendada, Compareceu, Ganho, Perdido) | Não coberto | F-CRM-03 | Paridade | Etapas do funil padrão alvo no [Modelo de dados](../03-arquitetura/modelo-de-dados.md#funnels-e-funnel_stages) |
| FUN-04 | Movimentação automática: conversa nova cria oportunidade, resposta avança, status reflete no funil, etiquetas acompanham | triggers `trg_crm_new_conversation`, `trg_advance_opp_on_reply`, `trg_sync_opp_from_status`, `trg_sync_conversation_tags`; `crm_move_opp`, `crm_qualify_opp` | SYS-CRM-01 | F-CRM-06 | Paridade | |
| FUN-05 | Ficha: procedimento, valor, objeção, data prevista, notas, histórico da conversa | `crm.tsx` | Parcial (5.2 `opportunities`) | F-CRM-05 | Paridade | |
| FUN-06 | Iniciar conversa com template a partir da oportunidade | `crm.tsx`, `whatsapp-send-template` | Não coberto; invariante 8 | F-ATD-09 | Paridade | D3 |
| FUN-07 | Status da conversa: `em_andamento`, `agendado`, `sem_interesse`, `perdido`, `descartado` | `conversations.status` | Parcial (4.1 tem outros estados) | F-CRM-06 | Paridade | Lição: o status da v0 mistura atendimento e funil. Correspondência v0 → alvo só no [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md) |

## Clientes e especialistas

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| CLI-01 | Clientes: lista, busca, criar, editar, detalhe com histórico de agendamentos | `pacientes.tsx` | SYS-CRM-03 (`contacts`) | F-CRM-01 | Paridade | |
| CLI-02 | Campos CPF, RG, endereço, profissão, Instagram, cidade, aniversário, observações | `patients` | Conflito com 10.2 (coleta mínima) | F-CRM-02 | Paridade | D1 e [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) antes do ETL. Perdas em [Modelo de dados, importação](../03-arquitetura/modelo-de-dados.md#importação-da-v0) |
| CLI-03 | Especialistas: nome, especialidade, e-mail, telefone, ativo; exclusão bloqueada com agendamento futuro | `medicos.tsx`, `doctors` | SYS-CFG-02 (`professionals`) | F-CFG-03 | Paridade | |
| CLI-04 | Grade semanal por especialista: início, fim, duração do slot, dia ativo | `schedules` | Parcial (`availability_policies`) | F-CFG-04 | Paridade | |
| CLI-05 | Duração por procedimento | `procedure_durations` (Meu Agente) | SYS-CFG-01 (`services.duration_min`) | F-CFG-02 | Paridade | |
| CLI-06 | Contagem de agendamentos no mês por especialista | `medicos.tsx` | Não coberto | F-ANL-03 | Paridade | F-ANL-03 já está no gate por RPT-01 a RPT-05 |

## Meu Agente (configuração)

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| AGC-01 | Nome da clínica exibido, nome do agente, tom de voz, idioma, saudação por horário, prévia da apresentação | `configurar-agente.tsx`, `agent_configs` | Não coberto | F-CFG-05 | Paridade | |
| AGC-02 | Lista de serviços oferecidos com sugestões | `agent_configs.services` | SYS-CFG-01 | F-CFG-02 | Paridade | |
| AGC-03 | Horário de funcionamento por dia, com cópia de segunda para os demais | `agent_configs.business_hours` | SYS-CFG-01 | F-CFG-01 | Paridade | |
| AGC-04 | Informações que o agente deve coletar do lead | `agent_configs.info_to_collect` | Parcial (10.2) | F-CFG-07 | Paridade | Limitado à coleta mínima (PRD 10.2) |
| AGC-05 | Instruções especiais (uma por linha) | `agent_configs.additional_instructions` | SYS-CFG-04 | F-CFG-06 | Paridade | Lição: na v0 "Meu Agente" não alimenta o prompt em produção (como-funcionam.md) |
| AGC-06 | Indicador de completude da configuração | `configurar-agente.tsx` | Não coberto | F-ONB-02 | Paridade | F-ONB-02 já está no gate por DSH-03 e TPL-06; a operação usa o checklist no onboarding assistido |
| AGC-07 | Gerar prompt ao salvar | webhook n8n `gerar_prompt` | SYS-CFG-04 | F-CFG-10 (necessidade); mecanismo descontinuado (a decidir, D7) | n/a | A publicação de configuração cobre a necessidade |
| AGC-08 | Testar o agente em chat | webhook n8n `testar_agente` | SYS-ID-03, 6.2 (`/v1/agent/simulations`) | F-IAG-09 | Paridade | |
| AGC-09 | Follow-up de leads inativos: liga/desliga, dias sem resposta | `followup_enabled`, `followup_days` | Parcial (2, Messaging Automation) | F-AUT-02 | Paridade | Base legal própria (C10 da revisão) |
| AGC-10 | Cutucões de 1h e 5h com texto editável; zero no segundo desativa | `nudge_*` | Não coberto | F-AUT-01 | Paridade | |
| AGC-11 | Meta CAPI: Pixel ID, token, test event code | `agent_configs.meta_pixel_id`, `meta_capi_token`, `meta_test_event_code` | Não coberto; invariante 3 | F-MKT-11, F-CFG-11 | Paridade* | Lição: token em texto puro na v0. D2 |
| AGC-12 | Alertas de KPI: liga/desliga, meta de taxa de confirmação, template, botão de teste | `kpi-alert-check` | Não coberto (E16 da revisão) | F-ANL-07 | Paridade* | |
| AGC-13 | Conectar WhatsApp por QR code, reconectar e desconectar | código legado em `configurar-agente.tsx` (instância Evolution via webhook n8n) | n/a | Descontinuado (a decidir, D7) | n/a | Contradiz "só API oficial". Conexão coberta por F-CFG-11, F-OPS-02 e F-ONB-04 |
| AGC-14 | Solicitar conexão pela API oficial (contato com o suporte) | `configurar-agente.tsx` | 6.2 (`/v1/integrations/whatsapp/connect`) | F-CFG-11, F-OPS-02 | Paridade | Embedded Signup depois (F-ONB-04, [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |

## Templates

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| TPL-01 | Lista de templates com status (rascunho, em análise, aprovado, rejeitado) | `templates.tsx`, `message_templates` | Parcial (2, Channel Gateway) | F-CFG-12 | Paridade | |
| TPL-02 | Criar template (nome, categoria, conteúdo, exemplos de variáveis) e enviar para análise da Meta | `submit-template` | Não coberto | F-CFG-12 | Paridade | |
| TPL-03 | Sincronizar status com a Meta | `refresh-templates`, botão Atualizar | Não coberto | F-CFG-12 | Paridade | Lição: sem clique no botão, o status fica "pendente" no painel |
| TPL-04 | Contato de handoff: nome e WhatsApp que recebem o aviso | `agent_configs.handoff_notify_name`, `handoff_notify_phone` | Não coberto | F-BAS-02 | Paridade | |
| TPL-05 | Custos de envio Meta por período: total, mensagens, custo médio, por template | `templates.tsx` (preço fixo por categoria no código) | Parcial (NFR-12) | F-ANL-06 | Pós-cutover | Lição: preço fixo no código. A Meta cobra por mensagem de template desde 01/07/2025, com faixas de volume e gratuidades |
| TPL-06 | Templates obrigatórios por clínica (handoff, follow-up) | onboarding manual | Não coberto | F-CFG-12, F-ONB-02 | Paridade | |

## Rotinas automáticas

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| ROT-01 | Cutucões dentro da janela de 24h, a cada 15 min | pg_cron → `send-nudges` | Parcial (SYS-AUT-01, SYS-AUT-02) | F-AUT-01 | Paridade | Mecanismo alvo: `scheduled_jobs` + sweeper ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)). Importação: marcadores de envio da v0 só geram jobs no cutover |
| ROT-02 | Follow-up por template, diário | pg_cron → `send-followups` | Parcial (SYS-AUT-01, SYS-AUT-02) | F-AUT-02 | Paridade | |
| ROT-03 | Tarefas D-1 para consultas nas próximas 25h, de hora em hora | pg_cron → `create-reminder-tasks` | Não coberto | F-ATD-16 | Paridade | |
| ROT-04 | Alerta de KPI em dias úteis | pg_cron → `kpi-alert-check` | Não coberto | F-ANL-07 | Paridade* | |
| ROT-05 | Marcar perdido após 5 dias sem resposta ao follow-up | pg_cron `mark-lost-inactive-daily` | Não coberto | F-AUT-04 | Paridade | |
| ROT-06 | Exclusões: conversas pausadas e etiquetas `teste`, `fornecedor`, `recrutamento`, `prospeccao`, `descartado` | edge functions de rotina | Parcial (SYS-AUT-02) | F-AUT-05 | Paridade | Lição: na v0 a exclusão depende de etiqueta |
| ROT-07 | Modo `?dry=1`: calcula sem enviar | `send-nudges`, `send-followups` | SYS-ID-03 | F-AUT-06 | Paridade | |
| ROT-08 | Autenticação das rotinas por `cron_key` | `app_config` | n/a | Descontinuado (decidido) | n/a | Identidade de serviço ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) |

## Relacionamento

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| REL-01 | Aniversariantes do mês com mensagem pronta por link wa.me | `relacionamento.tsx` | Não coberto | F-AUT-07 | Pós-cutover | Lição: o link abre o WhatsApp do usuário, fora do número oficial. D1 (campo de data de nascimento) |
| REL-02 | NPS: média, % de promotores, NPS, lista de respostas (Pro em diante) | `relacionamento.tsx`, `nps_responses` | Não coberto | F-AUT-09 | Pós-cutover | A coleta das respostas não aparece no frontend nem nas edge functions listadas. D5 |
| REL-03 | Reativação: clientes com consulta confirmada no passado e sem consulta futura, com atalho para a conversa | `relacionamento.tsx` | Não coberto | F-AUT-08 | Paridade* | |

## Relatórios

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| RPT-01 | KPIs do período: total, confirmados, fins de semana, taxa de conversão (Pro em diante) | `relatorios.tsx` | 6.2 (`/v1/analytics/funnel`) | F-ANL-02, F-ANL-03 | Paridade | |
| RPT-02 | Agendamentos por dia (gráfico) | `relatorios.tsx` | Parcial (5.4) | F-ANL-03 | Paridade | |
| RPT-03 | Por especialista | `relatorios.tsx` | Não coberto | F-ANL-03 | Paridade | |
| RPT-04 | Por atendente humano: assumidas, viraram agendamento, viraram confirmado, % de fechamento | `relatorios.tsx` (`assumed_by`) | Não coberto | F-ANL-04 | Paridade | Lição: na v0 "devolver ao agente" apaga `assumed_by` e `assumed_at` (`conversas.tsx`), e o relatório filtra `assumed_by` não nulo: conversa devolvida some (E13 da revisão). Importação: o histórico anterior ao cutover só cobre conversas ainda assumidas; o resto não é recuperável |
| RPT-05 | Agendamentos recentes | `relatorios.tsx` | Não coberto | F-ANL-03 | Paridade | |
| RPT-06 | Relatório semanal por origem com marcos (qualificado, agendado, compareceu, não paciente) | `vw_lead_marcos` + SQL manual (relatorio-semanal.md) | Parcial (SYS-MKT-03, SYS-MKT-09, 5.4) | F-ANL-05 | Paridade | Lição: depende de SQL manual |

## Marketing

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| MAR-01 | Gestão de Tráfego, visão geral: gasto hoje, conversas 24h, CPA médio 7d, anúncios ativos, contas registradas | `gestao-trafego.tsx`, `ads_accounts` | SYS-MKT-08 (P1) | F-MKT-02 | P1 | Na v0 sem dados: `ads_metrics_daily` vazia |
| MAR-02 | Guardrails: CPA alvo, CPA de alerta, teto de gasto diário, autopilot desligado (só leitura) | `ads_config` | SYS-MKT-07, 9.2 | F-MKT-03 | P1 | Edição não implementada na v0 |
| MAR-03 | Coleta de métricas de anúncios | `meta-ads-sync` (sem rotina agendada) | SYS-MKT-08 | F-MKT-02 | P1 | |
| MAR-04 | Sugestões e log de decisões | `meta-ads-analyze` (sem rotina), `ads_suggestions`, `ads_decisions_log` | 9.2 (L0), SYS-MKT-08 (P1) | F-MKT-04 | P1 | Otimização (SYS-MKT-11) é P2, em F-MKT-13 |
| MAR-05 | Meta CAPI: evento `Schedule` com dados por hash e `event_id` ao confirmar consulta no D-1 | `send-meta-conversion` | Não coberto; invariante 3 | F-MKT-11 | Paridade* | Lição: na v0 só o caminho D-1 dispara, pelo navegador, com erro silencioso; o "Confirmar" da agenda não dispara. Gatilho, campos e entrega em D2 e E20 da revisão |
| MAR-06 | Etiqueta de campanha aplicada pela ferramenta do agente | `crm-move` | Parcial (SYS-MKT-03) | F-IAG-06, F-CRM-07 | Paridade | |
| MAR-07 | Gestão Financeira: simulador de receita, custos, marketing e resultado, sem dados reais | `gestao-financeira.tsx` | Não coberto | Descontinuado (a decidir, D5) | n/a | |

## Planos e cobrança

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| BIL-01 | Página de planos: Start R$ 449, Pro R$ 647, Clínica R$ 997, Enterprise sob consulta; checkout Stripe | `planos.tsx`, webhook n8n `stripe-checkout` | Parcial (2, Billing; 6.2 `/v1/billing/usage`) | F-COB-02 | Paridade* | Planos e preços do produto novo em aberto. Estado do Stripe a confirmar (funcionalidades.md). Se as clínicas atuais pagam pelo checkout da v0, a parte de assinatura do EP-42 sobe para o M3 |
| BIL-02 | A conta só entra em operação depois de cumprir os requisitos de ativação, com o motivo exibido enquanto não cumpre | `clinics.plan` (nasce `pending`; ativa com WhatsApp configurado e pagamento confirmado) | Conflito (PRD prevê trial) | F-COB-01 | Paridade | Requisitos de ativação e trial do produto novo em D10 (C2 da revisão) |
| BIL-03 | Gating por plano: Relatórios e NPS no Pro em diante, Sugestões no Start em diante, usuários 1/3/ilimitado, 500 conversas/mês no Start | telas + `planos.tsx`, `usuarios.tsx` | Parcial (quotas em Identity & Tenancy) | F-COB-03 | Paridade* | Lição: na v0 só no frontend e sem medição de conversas. Mesma regra de BIL-01 |
| BIL-04 | Contas cortesia fora das métricas de receita | `clinics.is_courtesy`, `courtesy_reason` | Não coberto | F-OPS-01 | Paridade | Importação: a marcação de cortesia é carregada ([Modelo de dados, billing](../03-arquitetura/modelo-de-dados.md#billing)) |
| BIL-05 | Cupom de primeiro mês | Stripe | Não coberto | F-COB-05 | Pós-cutover | |
| BIL-06 | Indicação entre clínicas: código próprio, uso no cadastro, status pendente, convertida, recompensa; compartilhar por WhatsApp | `indicacoes.tsx`, `referrals`, `cadastro.tsx` | Não coberto | F-COB-06, F-ONB-01 | Pós-cutover | |

## Feedback

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| FDB-01 | Sugestões e melhorias: texto, até 3 imagens, status (recebida, em análise, planejada, concluída) | `sugestoes.tsx`, `suggestions`, Storage | Não coberto | F-BAS-03 | Pós-cutover | |

## Admin da plataforma

O código do admin vive em outro projeto Lovable e não foi lido nesta revisão. As linhas vêm de `funcionalidades.md` e das edge functions. Detalhar quando o código for levantado.

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| ADM-01 | Lista e gestão de clínicas, plano, cortesia | admin Lovable | Parcial (1.1 `platform_operator`) | F-OPS-01 | Paridade | |
| ADM-02 | Conexão do WhatsApp da clínica pelo admin | `admin-connect-whatsapp` | 6.2 (`/v1/integrations/whatsapp/connect`) | F-OPS-02 | Paridade | |
| ADM-03 | Usuários, agentes, onboarding, conexões, ações | admin Lovable | Não coberto | F-OPS-03, F-OPS-04, F-CFG-01 a F-CFG-12 | Paridade | A operação configura e publica pela clínica, com acesso escopado e auditado (PRD 10.1) |
| ADM-04 | Pagamentos e calculadora | admin Lovable | Não coberto | F-OPS-05 | Pós-cutover | |
| ADM-05 | Dashboard da plataforma | admin Lovable | Não coberto | F-OPS-06 | Pós-cutover | |

## Plataforma e legado

| ID | Capacidade da v0 | Onde vive na v0 | Cobertura no PRD | Coberta por | Fase alvo | Nota |
|---|---|---|---|---|---|---|
| PLT-01 | Um workflow n8n por clínica, clonado a cada onboarding | n8n | n/a | F-IAG-01 (necessidade); mecanismo descontinuado (decidido) | n/a | Um runtime para todas as clínicas ([ADR 0018](../adr/0018-substituicao-do-n8n.md)) |
| PLT-02 | Credenciais por clínica (WhatsApp, CAPI, secret de agenda) | `whatsapp_instances`, `agent_configs` | 10.1 | F-CFG-11, F-OPS-02 | Paridade | Lição: texto puro na v0. Credenciais cifradas ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)). Rotação no cutover ([mapeamento](../05-migracao/mapeamento-de-dados.md)) |
| PLT-03 | Edge functions, pg_cron, Supabase Realtime, Storage | Supabase | n/a | Descontinuado (decidido) | n/a | Infraestrutura sem capacidade própria; as capacidades estão nas linhas acima. Desligamento em [Estratégia de migração](../05-migracao/estrategia.md) |
| PLT-04 | Tabela legada de leads de uma clínica (com CPF) | Supabase | Conflito com 10.2 | Descontinuado (a decidir, D1) | n/a | Não é importada; fica só no backup final ([ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) |
| PLT-05 | Captura de erros do Lovable | `lib/lovable-error-reporting.ts` | NFR-11 | F-OPS-07 (necessidade); mecanismo descontinuado (decidido) | n/a | [Observabilidade](../04-infra/observabilidade.md) |

## Funcionalidades novas do PRD sem equivalente na v0

Não fazem parte do piso. Ficam listadas para não se perderem no roadmap. Todas as features "Novo" estão no [catálogo](catalogo-de-features.md).

| Funcionalidade do PRD | Requisito | Feature | Situação na v0 |
|---|---|---|---|
| Lembrete automático de consulta ao paciente | SYS-AUT-01, SYS-AUT-02 | F-AUT-03 | Não existe. Confirmação é manual no D-1 (D6) |
| Sync incremental Google → plataforma e `needs_reconciliation` | SYS-SCH-07, 8.2 | F-AGN-09 | Não existe |
| Opt-out explícito e registro de consentimento | SYS-CH-05, `consent_records` | F-PRV-02, F-PRV-03 | Não existe nas fontes |
| Kill switch por canal, agente e tenant | SYS-CFG-05 | F-IAG-12 | Só pausa por conversa |
| Versão publicada de configuração e rollback | SYS-CFG-04 | F-CFG-10 | Não existe |
| Importar dados públicos do site como rascunho | SYS-CFG-03 | F-ONB-03 | Não existe |
| Briefing de campanha e rascunho de textos | SYS-MKT-01, SYS-MKT-02 | F-MKT-05, F-MKT-06 | Não existe |
| Chat web e widget | 1.2 | F-IAG-09 (sandbox), F-IAG-13 (widget) | Não existe |
| Medição de uso para franquia | 1.2, `usage_records` | F-COB-04 | Não existe |
