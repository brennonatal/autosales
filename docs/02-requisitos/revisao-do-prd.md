# Revisão do PRD

Revisão crítica do [System PRD](system-prd.md) (v1.0, 07/11/2026, rascunho) contra o que roda hoje no Glow Hub. Lista o que manter, o que falta, o que contradiz a operação e as edições recomendadas. As edições foram aplicadas no [PRD v1.1](system-prd.md) em 10/11/2026; o status de cada uma está na [tabela de edições](#edições-recomendadas-ao-prd).

Leitura conforme o [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md) e o [ADR 0021](../adr/0021-sem-migracao-da-v0.md): o produto novo é desenhado do zero e a v0 é referência de capacidades e fonte de lições. Não há migração de dados da v0. Quando esta revisão cita uma tela, tabela ou estado da v0, é para registrar a capacidade ou a lição, não para propor que o PRD a reproduza.

Revisão feita em 08/11/2026. Fontes do estado atual: repositório privado `glow-hub-docs` (README, CHANGELOG, SECURITY, `docs/01-produto` a `docs/05-ux`) e o código do painel `glow-hub-frontend` (`src/routes/_app/*.tsx`). O inventário das capacidades da v0 está em [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md). As features novas estão no [Catálogo de features](catalogo-de-features.md).

## Resumo

- O núcleo técnico do PRD é bom e deve ser mantido: invariantes, state machine de agendamento, idempotência, outbox, política fora do LLM, evals e isolamento por tenant.
- O PRD desenha o produto do zero, e isso continua valendo ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). O que falta vem da v0, como referência: o Glow Hub já opera há 4 meses com 2 clínicas, e boa parte do que as clínicas usam no dia a dia não está no PRD: inbox humano completo, mídia, templates, copilot, buffer de mensagens, funis customizáveis, painel D-1, relacionamento, relatórios por atendente, admin da plataforma e planos.
- Três pontos do PRD contradizem a operação: a ordem dos canais (chat web antes do WhatsApp), o trial e a semântica de `confirmed` no agendamento.
- Decididas pelo dono do produto: GCP, Next.js, codinome `autosales`, backend FastAPI, substituição do n8n, plataforma do zero com a v0 como referência, sem migração da v0, e uv/ruff ([0001](../adr/0001-migracao-total-para-gcp.md), [0003](../adr/0003-modular-monolith-fastapi.md), [0004](../adr/0004-frontend-nextjs.md), [0005](../adr/0005-codinome-neutro.md), [0018](../adr/0018-substituicao-do-n8n.md), [0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [0021](../adr/0021-sem-migracao-da-v0.md), [0016](../adr/0016-monorepo-uv-pnpm.md) em parte). Região, Cloud Tasks, Identity Platform, `CalendarProvider` e WhatsApp direto com app por clínica passaram a Aceito em 10/11/2026 (ACE-02, ACE-19); o modelo para clínicas novas foi decidido em DEC-31. Juntas, essas decisões respondem a maior parte do backlog de ADRs do PRD (seção 15 do v1.1).
- O plano de marcos (seção 14) não tem o console novo nem o piloto antes do Public Beta (E30).
- Modelo de dados, configuração e UX do produto novo agora têm documento próprio e divergem do PRD em pontos que exigem edição ([seção abaixo](#modelo-de-dados-configuração-e-ux)).

## O que está sólido

| Tema | Seção do PRD | Por que manter |
|---|---|---|
| Invariantes globais | 0 | Codificam lições que o Glow Hub aprendeu na prática: o agente já negou dia disponível e usou ano errado por responder sem consultar a ferramenta (repositório privado `glow-hub-docs`, `docs/03-operacao/armadilhas-e-incidentes.md`; resumo em [Operação e lições](../01-estado-atual/operacao-e-licoes.md)). A regra "datas e horários só vêm das ferramentas" vira invariante de sistema |
| Política fora do modelo | 3.3 (SYS-AI-03, SYS-AI-04), 7.1 | No Glow Hub, "o modelo nem sempre obedece só ao prompt. Regras críticas devem estar também na ferramenta ou no servidor" (armadilhas-e-incidentes.md). O `PolicyDecisionService` formaliza isso |
| State machine de agendamento e reconciliação | 4.3, 4.5, 8.2 | Hoje não há estado `needs_reconciliation`. Quando a credencial do Google expira, nenhum agendamento conclui e não há estado nem alerta específico (n8n.md, regra 5) |
| Idempotência e dedup | 3.2 (SYS-CH-02), 6.3, NFR-04 | O as-is deduplica na `inbox-ingest`, mas não tem chave de idempotência em agendamento |
| Outbox na mesma transação | 5.1, 6.5 | Substitui a cadeia atual n8n → edge function → trigger, sem garantia de entrega |
| Slot opaco (`slot_id`) | 6.4 | Elimina a classe de erro "agente copia data errada" |
| Fronteira administrativa vs. clínica | 1.3 | Alinhada com as decisões do Glow Hub: sem antes e depois por IA, sem prontuário |
| Eval framework com gates | 7.4 | Hoje mudança de prompt é testada à mão "em conversa limpa" (deploy-e-mudancas.md). Uma correção já ficou 2 semanas só em rascunho no n8n (n8n.md) |
| Autonomia de marketing em níveis | 9.2 | Coerente com `autopilot_enabled=false` da Gestão de Tráfego |
| Isolamento por tenant com testes | 3.1 (SYS-ID-02), NFR-06, AT-01 | O as-is depende só de RLS por `clinic_id`. Já houve mensagem caindo em outra clínica por `clinic_id` antigo em workflow clonado |
| Observabilidade e runbooks | 12.2, 12.3 | O agente ficou mudo de 24 a 26/10/2026 sem alerta |
| Monólito modular, extração só com necessidade | 0, 14 | Adequado para 2 clínicas e equipe pequena. Ver [ADR 0003](../adr/0003-modular-monolith-fastapi.md) |

## Lacunas: o que roda em produção e o PRD não cobre

As tabelas descrevem capacidades da v0, como referência ([Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md)). Os nomes de arquivo, função, tabela e status são da v0 e servem para achar a fonte; o desenho que cobre cada capacidade está no [Catálogo de features](catalogo-de-features.md).

### Inbox da equipe

| Funcionalidade atual | Fonte | Lacuna no PRD |
|---|---|---|
| Caixa de entrada estilo WhatsApp com busca, filtros por status e por etiqueta, prévia da última mensagem | `conversas.tsx` | PRD só tem `GET /v1/conversations` |
| Não lidas por usuário, marcar lida e marcar todas | `conversation_reads`, RPCs `mark_conversation_read`, `mark_all_conversations_read` | Não coberto |
| Atualização em tempo real e notificação do navegador com aba em segundo plano | Supabase Realtime em `conversas.tsx`, `agenda.tsx`, `dashboard.tsx` | Não coberto. Alvo em [ADR 0010](../adr/0010-realtime-sse-listen-notify.md) |
| Assumir e devolver ao agente (`ai_paused`, `assumed_by`, `assumed_at`) | `conversas.tsx` | PRD cobre a entrada no handoff (SYS-AI-06), não a devolução nem quem assumiu |
| Envio de texto, áudio gravado no navegador como mensagem de voz, imagem e PDF até 16 MB (sem limite por tipo; a Cloud API aceita imagem só jpeg/png até 5 MB) | `whatsapp-send`, `whatsapp-send-media`, `conversas.tsx` | Não coberto |
| Exibição de áudio, imagem, vídeo e documento recebidos, por URL assinada | bucket `wa-media` | Só retenção de anexos (5.1) |
| Templates: envio com variáveis e prévia, criação, submissão à Meta, sync de status, custo por categoria | `templates.tsx`, `submit-template`, `refresh-templates` | SYS-CH-04 cita templates só como regra de elegibilidade |
| Status de entrega `sent`, `delivered`, `read`, `failed`, sem rebaixar | `wa-status`, `apply_message_status` | SYS-CH-07 não tem `read` nem a regra de não rebaixar |
| Marcar como lida no WhatsApp e mostrar "digitando" | `wa-typing` | Não coberto |
| "Nova conversa" e "Iniciar conversa": template para número que ainda não é lead | `conversas.tsx`, `crm.tsx` | Não coberto, e conflita com a invariante 8 (consentimento antes do envio) |
| Etiquetas manuais (`lead`, `recrutamento`, `fornecedor`, `prospeccao`, `teste`, campanha) | `conversations.tags` | Não coberto |
| Copilot de resposta para a equipe | `suggest-reply` | Não coberto |

### Agente

| Funcionalidade atual | Fonte | Lacuna no PRD |
|---|---|---|
| Buffer de mensagens em sequência: espera fixa de 15 s ou 5 s, conforme a clínica, reiniciada a cada mensagem nova, e responde ao conjunto ([Arquitetura atual](../01-estado-atual/arquitetura-atual.md)) | n8n + Redis (n8n.md) | Não coberto. Afeta NFR-03 |
| Transcrição de áudio, descrição de imagem, leitura de PDF, resposta própria para vídeo | n8n | Não coberto |
| Reações de emoji não acionam o agente | n8n (CHANGELOG 06/11) | Não coberto |
| Freio anti-loop com robôs de operadora (`bot_loop_detected`) | `inbox-ingest` | SYS-AI-08 trata loop de tool calls, não loop entre bots |
| Resposta quebrada em várias mensagens | n8n | Não coberto |
| Captura de nome com rejeição do que não parece nome | `save-lead-name` | Não coberto |
| Classificação de desfecho, inclusive não-paciente (fornecedor, recrutamento, prospecção) | `classify-conversation` | SYS-AI-01 classifica intenção, não desfecho nem tipo de contato |
| Aviso à equipe por template quando há handoff | `request-human`, `handoff_notify_phone` | Não coberto |
| Persona por clínica: nome do agente, tom, idioma, saudação por horário, se declara IA quando perguntado | `agent_configs`, prompts por clínica | Não coberto. PRD tem policy, não persona |
| Campanha temporária no texto do agente com data de reversão | prompt + `additional_instructions` (deploy-e-mudancas.md) | Não coberto. Precisa de vigência |
| Clínica escolhe se o agente agenda sozinho ou só qualifica | variação de prompt; `ai_can_schedule` em avaliação (decisoes.md) | Coberto em conceito por `allowed_actions` (7.2) |
| Teto de 3 horários por oferta | `available-slots` | Não coberto. Vira parâmetro de policy |
| Teste do agente em chat no painel | webhook n8n `testar_agente` em `configurar-agente.tsx` | Coberto pelo sandbox (SYS-ID-03, M1) |

Prompts e regras comerciais das clínicas não são reproduzidos aqui. Ver repositório privado `glow-hub-docs` (`docs/04-agentes/`).

### Agenda

| Funcionalidade atual | Fonte | Lacuna no PRD |
|---|---|---|
| Visões dia, semana e mês, filtro por especialista | `agenda.tsx` | Não coberto (UI) |
| Criar, editar (especialista, cliente, duração), observações e excluir pelo painel | `agenda.tsx`, `manage-appointment` | PRD cobre reservar, remarcar, cancelar. Editar e excluir não |
| Painel D-1 "Próximas 24 horas": tarefa por consulta, link do Meet, atalho para WhatsApp, marcar feita e confirmar | `operator_tasks`, `create-reminder-tasks` | Não coberto |
| Link do Google Meet para avaliação online | n8n `create_meet` | Não coberto. PRD não tem modalidade online/presencial |
| Janela do agente (`ai_booking_hours`) diferente do horário da clínica, e horários online (`online_hours`) | `agent_configs` | Parcial em 7.2 (`min_advance_minutes`, `max_days_ahead`) |
| Grade semanal por especialista com duração de slot | `schedules`, `medicos.tsx` | Parcial: `availability_policies.rules_json` |
| Atendimento presencial em mais de uma unidade | clínica B (repositório privado `glow-hub-docs`, `docs/04-agentes/`) | PRD cita "locais" em Clinic Configuration, mas põe múltiplas unidades em P2 |

Lacuna no sentido oposto: nas fontes não há envio automático de lembrete de consulta ao paciente. Os "lembretes" do Glow Hub (`send-nudges`) são cutucões de reengajamento dentro da janela de 24h. A confirmação de véspera é feita pela equipe no painel D-1. O PRD (SYS-AUT-01) assume lembrete automático. É funcionalidade nova, sem equivalente na v0.

### CRM, relacionamento e relatórios

| Funcionalidade atual | Fonte | Lacuna no PRD |
|---|---|---|
| Funis customizáveis (até 3), funil principal, kanban com arrastar | `crm.tsx`, `pipelines`, `pipeline_stages` | PRD tem state machine fixa de oportunidade (4.2) |
| Movimentação automática: conversa nova cria oportunidade, resposta avança, status reflete no funil | triggers `trg_crm_new_conversation`, `trg_advance_opp_on_reply`, `trg_sync_opp_from_status` | Coberto em conceito (SYS-CRM-01) |
| Ficha da oportunidade: procedimento, valor, objeção, data prevista, notas, histórico | `crm.tsx` | `opportunities` do PRD não tem esses campos |
| Score de lead quente/morno/frio | `lib/lead-score.ts`, calculado no navegador | Não coberto |
| Marcar perdido após 5 dias sem resposta ao follow-up | pg_cron `mark-lost-inactive-daily` | Não coberto |
| Follow-up por template e cutucões de 1h e 5h configuráveis | `send-followups`, `send-nudges`, Meu Agente | PRD só fala em follow-up "transacional" e põe marketing sob permissão |
| Aniversariantes do mês, reativação de quem avaliou e não fechou, NPS | `relacionamento.tsx`, `nps_responses` | Não coberto |
| Relatórios: KPIs de agendamento, por dia, por especialista, por atendente humano | `relatorios.tsx` | Só `GET /v1/analytics/funnel` |
| Relatório semanal por origem com marcos (qualificado, agendado, compareceu) | `vw_lead_marcos` (relatorio-semanal.md) | Parcial: SYS-MKT-03, 5.4 |
| Alerta de KPI por WhatsApp quando a taxa de confirmação cai abaixo da meta | `kpi-alert-check` | Não coberto |

### Marketing e atribuição

| Funcionalidade atual | Fonte | Lacuna no PRD |
|---|---|---|
| Origem do lead gravada na primeira mensagem, com `ctwa_clid` de anúncio Click-to-WhatsApp | `inbox-ingest`, `conversations.lead_source` | Coberto (SYS-MKT-03). ADR-012 do PRD já tem resposta prática |
| Meta Conversions API: evento `Schedule` com dados por hash ao confirmar consulta no D-1 | `send-meta-conversion`, `agenda.tsx` | Não coberto. Tensão com invariante 3 e seção 9.3 |
| Gestão de Tráfego: métricas, sugestões, log de decisões, guardrails (CPA alvo, CPA de alerta, teto diário) | `gestao-trafego.tsx`, `ads_*` | Coberto em P1 (SYS-MKT-07, SYS-MKT-08); sugestões = L0 da 9.2. Hoje está sem dados: não há rotina agendada para `meta-ads-sync` |
| Gestão Financeira: simulador sem dados reais | `gestao-financeira.tsx` | Não coberto |

### Conta, planos e plataforma

| Funcionalidade atual | Fonte | Lacuna no PRD |
|---|---|---|
| Painel admin da plataforma: dashboard, clínicas, pagamentos, calculadora, usuários, agentes, onboarding, conexões, ações | projeto Lovable separado (`frontend-admin/` em 02-arquitetura/frontend.md; telas em funcionalidades.md) | PRD só define o ator `platform_operator` e o papel `platform_support_scoped`, sem requisitos |
| Planos Start, Pro, Clínica e Enterprise; checkout Stripe | `planos.tsx`, webhook n8n `stripe-checkout` | Billing sem requisitos numerados |
| Estados de plano: `pending`, ativo, `payment_failed`, `cancelled`, `expired`, com banner e bloqueio | `TrialBanner.tsx`, `PlanBlocker.tsx` | PRD fala em trial |
| Gating por plano: Relatórios e NPS a partir do Pro, Sugestões a partir do Start, usuários 1/3/ilimitado, 500 conversas no Start | `relatorios.tsx`, `relacionamento.tsx`, `sugestoes.tsx`, `usuarios.tsx`, `planos.tsx` | Parcial: "quotas" em Identity & Tenancy. Hoje o gating é só no frontend |
| Contas cortesia fora das métricas de receita | `clinics.is_courtesy` | Não coberto |
| Programa de indicação entre clínicas: código, uso no cadastro, status e recompensa | `indicacoes.tsx`, `referrals`, `cadastro.tsx` | Não coberto |
| Canal de sugestões com anexos e status | `sugestoes.tsx` | Não coberto |
| Convite de usuários | `usuarios.tsx` | Coberto (Identity & Tenancy). Observação: hoje a tela é simulada no frontend e a equipe é vinculada à mão (onboarding-clinica.md) |

### Compliance

| Funcionalidade atual | Fonte | Lacuna no PRD |
|---|---|---|
| Regras de conselho profissional: CFO (clínica A) e CFBM (clínica B). Sem "promoção", "desconto" ou "oferta", sem promessa de resultado, sem marca de produto | decisoes.md, como-funcionam.md | PRD cita só CFM e aplica compliance a anúncios (`AdComplianceEngine`). No Glow Hub a regra vale para o texto do agente na conversa |
| Declaração de assistente virtual configurável por clínica | decisoes.md | PRD não trata. Precisa de piso global definido por política e revisão jurídica |

## Contradições com a realidade

| # | O PRD diz | A realidade | Proposta | Status no PRD v1.1 |
|---|---|---|---|---|
| C1 | Chat web no P0 técnico; WhatsApp oficial só no lançamento público (0, 1.2, M3) | Operação é WhatsApp-first desde 07/07/2026. Chat web não existe | WhatsApp oficial no P0 técnico. Chat web vira sandbox interno (M1). Widget para sites fica para depois | Resolvida no v1.1: WhatsApp no P0 técnico, chat web só sandbox (DEC-46) |
| C2 | Billing com "Trial"; ameaça "abuso de trial"; testes de abuso de trials (2, 10.3, 13.2) | "Sem trial": a clínica nasce `pending` e só ativa após configurar o WhatsApp e pagar. Motivo registrado na v0: a conexão oficial exige configuração manual (planos-e-marca.md, decisoes.md) | Decisão pendente (D10). O motivo da v0 deixa de valer com Embedded Signup (F-ONB-04). Até a decisão, o PRD não fixa trial nem regra de ativação | Resolvida: sem trial (DEC-07, 10/11/2026); SYS-ID-04 |
| C3 | `confirmed` = reserva verificada no provider (4.3) | `confirmado` = paciente confirmou presença no D-1. A reserva no Google é implícita em `agendado` | Separar o estado da reserva (`appointments.status`, PRD 4.3) da confirmação de presença (`attendance_confirmed_at`), como no [Modelo de dados](../03-arquitetura/modelo-de-dados.md#appointments). Na oportunidade, `booked` = reserva verificada e `attendance_confirmed` = presença confirmada (E35). `confirmed` fica só em `appointment_status` | Resolvida: E35 (ACE-04); SYS-SCH-11 |
| C4 | Google Calendar como conector direto com `syncToken`, watch e reconciliação (8.2) | Google acessado pelo n8n, com OAuth por clínica guardado nas credenciais do n8n. Ações `busy`, `create`, `update`, `cancel`, `create_meet`. Nas fontes não há sync do Google para a plataforma | Integração direta no backend ([ADR 0014](../adr/0014-calendar-provider-google.md)). Sync incremental é funcionalidade nova. Cada clínica conecta o OAuth no onboarding | Resolvida: ADR 0014 aceito (ACE-19); SYS-SCH-07 |
| C5 | Oportunidade com estados fixos (4.2) | Funis e estágios customizáveis por clínica, até 3 | Estado canônico fixo no backend + estágios de exibição configuráveis mapeados para ele | Resolvida: DEC-06 (10/11/2026); SYS-CRM-04 |
| C6 | Onboarding self-service e ativação de canal sem engenharia (SYS-ID-01, M3 "self-service onboarding", 17 item 3) | Conexão do WhatsApp é manual, por clínica, com app Meta, WABA e System User próprios | Manter conexão assistida até haver Tech Provider com Embedded Signup ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) | Resolvida: conexão assistida até Embedded Signup (DEC-31); SYS-ID-01, item 3 da 17 |
| C7 | Coleta mínima: evitar CPF e histórico clínico (10.2) | Cadastro de clientes tem CPF, RG, endereço, profissão, Instagram, aniversário. Há tabela legada com CPF (SECURITY.md) | Decidir campos e retenção em [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Resolvida: DEC-10 e JUR-05 (10/11/2026) |
| C8 | Nenhuma informação de saúde vinculada a pessoas sai para provedores de anúncios por padrão (invariante 3, 9.3) | Meta CAPI envia evento de agendamento com dados por hash quando a clínica configura Pixel e token | Compatível com "por padrão" só se for opt-in explícito. Definir o que pode ir no evento (sem procedimento) e validar juridicamente | Resolvida no produto: opt-in, desligada por padrão (DEC-13); parecer JUR-11 aberto |
| C9 | Consentimento validado antes do envio (invariante 8, SYS-CH-04) | Equipe pode iniciar conversa por template com qualquer número | Exigir registro de base legal no envio ativo | Aplicada: SYS-CH-14; bases pendentes de JUR-10 |
| C10 | Lembretes e follow-up "transacionais" (2) | Follow-up e cutucões são reengajamento comercial | Tratar como automação comercial, com base legal e opt-out próprios | Aplicada: SYS-AUT-04; bases em JUR-01 |
| C11 | Compliance de publicidade por CFM (16, ref. 10) | Clínicas em produção seguem CFO e CFBM | Policy pack por conselho, aplicado também à conversa (ADR-011 do PRD) | Resolvida: DEC-14 (CFM, CFO, CFBM); SYS-CFG-11; revisão em JUR-07 |
| C12 | Múltiplas unidades em P2 (1.2) | A clínica B já agenda presencial por unidade | `locations` no P0 técnico (F-AGN-10) | Revista: unidades no P0 lançamento, salvo VER-55 (DEC-46) |
| C13 | NFR-03: primeira resposta p95 < 15 s | O buffer espera de propósito (15 s ou 5 s, conforme a clínica) e reinicia a espera a cada mensagem nova, sem teto | Medir a partir do fechamento do buffer; tempo de buffer medido à parte ([Observabilidade](../04-infra/observabilidade.md)). Buffer com teto e medida ponta a ponta (E27) | Aplicada: E27 |

## Modelo de dados, configuração e UX

Com o [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), três assuntos que o PRD trata de forma resumida ganharam documento próprio, desenhado do zero. Propostos em 08/11/2026 e aceitos em 10/11/2026 (ACE-03, ACE-05, ACE-06). Onde divergem do PRD, a divergência vira edição (E35 a E39).

| Assunto | Documento | Relação com o PRD |
|---|---|---|
| Schema completo, estados e enums | [Modelo de dados](../03-arquitetura/modelo-de-dados.md) | Parte das seções 4 e 5. Mantém os nomes do PRD para as entidades que continuam existindo, salvo os desvios listados em E36 e E37. Desvios marcados no próprio doc ([Estados e enums](../03-arquitetura/modelo-de-dados.md#estados-e-enums), [Diferenças](../03-arquitetura/modelo-de-dados.md#diferenças-para-a-versão-anterior-de-dados-e-tenancy)) |
| O que é configurável, escopos, rascunho, publicação e versão | [Configurações](../03-arquitetura/configuracoes.md) | Detalha SYS-CFG-01 a 05, 7.2 e 9.4. O ID da publicação é o `policy_version` do PRD |
| Arquitetura de informação, rotas, telas, fluxos, estados exibidos, design system, acessibilidade | [UX e interface](../03-arquitetura/ux-e-interface.md) | O PRD não tem seção de interface. Cobre NFR-13 e traduz as invariantes 1 e 5.4 em regra de tela |
| Capacidades por ator e fase | [Catálogo de features](catalogo-de-features.md) | Mapeia cada requisito `SYS-*` para features `F-*` ([cobertura](catalogo-de-features.md#cobertura-do-prd)) |

Nada nesses documentos segue o schema ou a interface da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)).

## Itens do PRD com resposta nas novas ADRs

O destino e o status de cada ADR-001 a ADR-015 do PRD estão no [README de ADRs](../adr/README.md#mapeamento-do-backlog-de-adrs-do-prd). GCP (ADR-001 do PRD, [0001](../adr/0001-migracao-total-para-gcp.md)) e a substituição do n8n (parte de ADR-007, [0018](../adr/0018-substituicao-do-n8n.md)) são decisões do dono do produto, com status Aceita. Os ADRs da fundação e de integração passaram a Aceito em 10/11/2026 (ACE-02, ACE-19); o status de cada item do backlog está na seção 15 do PRD v1.1.

O que esta revisão acrescenta é a dependência entre os ADRs do PRD ainda abertos e as contradições acima:

| ADR do PRD | Bloqueia |
|---|---|
| ADR-009 (consentimento e bases legais) | C8, C9, C10 e a decisão D3 |
| ADR-011 (segmento e policy pack) | C11. Decidido: três packs (DEC-14, 10/11/2026); revisão em JUR-07 |
| ADR-010 (SLA, RPO, RTO) | Go-live da clínica piloto (M3b). Decidido: RPO 5 min, RTO 1 h (DEC-28, 10/11/2026) |
| ADR-014 (retenção e dados de saúde, [0019](../adr/0019-retencao-e-dados-sensiveis.md)) | C7 e D1. CPF, RG e endereço decididos (JUR-05, 10/11/2026); prazos em JUR-12 |

Itens que o PRD não previa: frontend Next.js ([0004](../adr/0004-frontend-nextjs.md)) e codinome ([0005](../adr/0005-codinome-neutro.md)), decididos; Cloud Run ([0006](../adr/0006-cloud-run-como-compute.md)), realtime por SSE ([0010](../adr/0010-realtime-sse-listen-notify.md)), segredos com KMS ([0011](../adr/0011-segredos-kms-e-secret-manager.md)), Terraform e GitHub Actions ([0015](../adr/0015-terraform-e-github-actions.md)), monorepo ([0016](../adr/0016-monorepo-uv-pnpm.md)), propostos; substituição do n8n ([0018](../adr/0018-substituicao-do-n8n.md)), plataforma do zero com a v0 como referência ([0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)) e sem migração da v0 ([0021](../adr/0021-sem-migracao-da-v0.md)), aceitas; retenção e dados sensíveis ([0019](../adr/0019-retencao-e-dados-sensiveis.md)), em aberto.

## Decisões pendentes do dono do produto

Status consolidado em [Pendências](../pendencias.md).

Itens que esta revisão não resolve e que bloqueiam requisito.

| # | Pergunta | Bloqueia | Status |
|---|---|---|---|
| D1 (DEC-10, JUR-05) | Quais campos o cadastro de contatos tem (CPF, RG, endereço)? | Modelo de dados (`contacts`), [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Decidido (10/11/2026): DEC-10 e JUR-05 |
| D2 (DEC-13) | Meta CAPI continua? Com quais dados no evento? | E20, invariante 3 | Decidido (10/11/2026): DEC-13. Parecer JUR-11 aberto |
| D3 (JUR-10) | Envio ativo de template para número novo: qual registro de base legal exigir? | E11, F-ATD-09 (iniciar conversa pelo inbox ou pelo CRM) | Aberto (JUR-10) |
| D4 (DEC-15) | Existe piso global para o agente se declarar IA quando perguntado? | Persona, policy pack | Decidido (10/11/2026): DEC-15, sujeito a aval jurídico |
| D5 (DEC-23) | Gestão Financeira (simulador) e NPS (sem coleta identificada nas fontes): manter, adiar ou descontinuar? | Escopo (EP-39, EP-44) | Decidido (10/11/2026): DEC-23. Simulador e NPS no P0 lançamento |
| D6 (DEC-17) | Lembrete automático de consulta ao paciente entra antes ou depois do go-live da clínica piloto? | Escopo do M2 (EP-26), item 7 do DoD (E32) | Decidido (10/11/2026): DEC-17. P0 lançamento (M4), fora do M2 |
| D7 (DEC-11) | Obsoleto: confirmar a descontinuação de quatro capacidades da v0 perdeu o sentido sem piso ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) | — | Obsoleto (10/11/2026): DEC-11 |
| D8 (DEC-03) | Marca do produto novo (nome, logotipo, identidade visual). Glow Hub é a marca da v0 | E1, design system em [UX e interface](../03-arquitetura/ux-e-interface.md#identidade-visual) | Aberto (DEC-03), com escopo reduzido: tema neutro provisório; marca até o início do M3b |
| D9 (DEC-06, VER-08) | O funil novo restringe o que a v0 permite: etapas obrigatórias (`new`, `engaged`, `booked`, `attended`, `lost`) em todo funil, uma oportunidade aberta por contato, ganho só depois de comparecimento, sem arraste para etapas de estado de agenda. As clínicas aceitam? Validar na discovery (EP-90). Se não, o [Modelo de dados](../03-arquitetura/modelo-de-dados.md#funnels-e-funnel_stages) muda | F-CRM-03, F-CRM-04 | Decidido (10/11/2026): DEC-06. VER-08 vira só validação |
| D10 (DEC-07) | Modelo de trial e ativação do produto novo. A v0 não tem trial porque a conexão oficial exige configuração manual (decisoes.md); o motivo deixa de valer com Embedded Signup (F-ONB-04, [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)). Quais requisitos ativam a conta? | C2, E7, F-COB-01; estados de assinatura e acesso no [Modelo de dados](../03-arquitetura/modelo-de-dados.md#identity-billing-e-plataforma) | Decidido (10/11/2026): DEC-07. Sem trial |

## Edições recomendadas ao PRD

Status consolidado em [Pendências](../pendencias.md).

Numeradas para referência em épicos e PRs. Aplicadas no PRD v1.1 em 10/11/2026 (ACE-01, ACE-09 a ACE-16), ajustadas pelas decisões do dono do produto da mesma data. A coluna Status diz se a edição foi aplicada como proposta, ajustada (com o motivo) ou não aplicada.

| # | Seção | Mudança proposta | Status (10/11/2026) |
|---|---|---|---|
| E1 (ACE-14) | Cabeçalho | Trocar o título "Clinic Autopilot" pelo nome do produto (em aberto, D8; Glow Hub é a marca da v0) e citar o codinome `autosales` para código e infra. Versão 1.1, com link para esta revisão e para o [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md) | Ajustada: nome do produto pendente (DEC-03); título usa o codinome |
| E2 (ACE-09) | 0 (tabela) | Mensageria P0: "WhatsApp Cloud API oficial; chat web como sandbox interno". Agendamento P0: "Google Calendar direto, sem intermediário" | Aplicada |
| E3 (ACE-02) | 0 (tabela) | Registrar as escolhas de infra: GCP na região `southamerica-east1`, Cloud Run, Cloud SQL, Cloud Tasks, Identity Platform, SSE, segredos com KMS e Secret Manager. Linkar ADRs 0001, 0002, 0006 a 0011 | Aplicada; ADRs aceitos (ACE-02) |
| E4 (ACE-09) | 1.2 | Mover "WhatsApp oficial" para P0 técnico. Adicionar linhas: inbox humano, copilot, relacionamento, relatórios por atendente, admin da plataforma, planos (trial conforme D10). Adicionar nota "v0 como referência" com link para o [Catálogo de features](catalogo-de-features.md) e o [ADR 0021](../adr/0021-sem-migracao-da-v0.md) | Ajustada: fases pelo DEC-46 (copilot, relacionamento, relatórios, pagamentos, unidades salvo VER-55 no P0 lançamento); sem trial (DEC-07); lembrete, NPS, Gestão Financeira, termo e CAPI no P0 lançamento |
| E5 (ACE-09) | 1.2 (excluído) | Explicitar que agendar avaliação online por vídeo é ato administrativo e está no escopo | Aplicada |
| E6 (ACE-10) | 1.1 | Detalhar `platform_operator`: o que o admin vê e faz (clínicas, conexões, pagamentos, onboarding), sempre escopado e auditado | Aplicada |
| E7 (ACE-10) | 2 | Billing & Usage: trial e requisitos de ativação conforme D10. Separar estado de acesso do tenant de estado da assinatura; os valores ficam no [Modelo de dados](../03-arquitetura/modelo-de-dados.md#identity-billing-e-plataforma), não no PRD. Incluir conta cortesia, cupom e indicação entre clínicas | Ajustada: sem trial (DEC-07); excedente por conversa (DEC-33); SYS-ID-04 |
| E8 (ACE-11) | 2 | Conversation & Agent: incluir o inbox humano (assumir, devolver, não lidas, etiquetas) como responsabilidade explícita | Aplicada |
| E9 (ACE-11) | 3.1 | Novos requisitos de configuração: persona (nome, tom, idioma, saudação, declaração de IA); janela de agendamento do agente separada do horário da clínica; modalidade online/presencial com link de vídeo; conteúdo temporário com vigência (campanhas); locais/unidades. Seções e campos em [Configurações, catálogo](../03-arquitetura/configuracoes.md#catálogo-de-configurações) | Ajustada: SYS-CFG-06 a 11; piso `when_asked` (DEC-15); unidades no P0 lançamento salvo VER-55; policy pack (DEC-14) |
| E10 (ACE-04) | 3.2 | SYS-CH-07: incluir `read` e a regra de status. Ordem `sent` < `delivered` < `read`; transição para trás é ignorada. `failed` é aceito a partir de `accepted`/`sent`, é terminal e é ignorado depois de `delivered`/`read`. Dedup por (`provider_message_id`, `status`). Guardar o código de erro do `failed` | Aplicada |
| E11 (ACE-11) | 3.2 | Novos requisitos de canal: mídia inbound (download, storage privado, tipos); mídia outbound (voz em ogg/opus, imagem, PDF; MIME e limites por tipo conforme a Cloud API, validados no backend); ciclo de vida de templates (criação, submissão, sync de status, custo a partir do objeto `pricing` dos webhooks de status); buffer de mensagens sequenciais; ignorar reações; detecção de loop com outros bots; leitura e "digitando"; envio ativo para número novo com registro de base legal | Ajustada: SYS-CH-08 a 14; bases do envio ativo pendentes de JUR-10 |
| E12 (ACE-11) | 3.3 | Novos requisitos do agente: transcrição e descrição de mídia pela interface de provider; resposta em várias mensagens conforme persona; captura de nome; classificação de desfecho e de não-paciente; aviso de handoff à equipe por template; copilot de resposta para a equipe, sem envio automático | Ajustada: SYS-AI-09 a 14; copilot no P0 lançamento (DEC-46) |
| E13 (ACE-11) | Nova 3.x "Inbox humano" | Lista, busca, filtros, não lidas por usuário, tempo real, notificação, assumir e devolver, etiquetas. Histórico de handoff append-only (quem assumiu, quando, quando devolveu), base do relatório por atendente. Hoje "devolver" apaga `assumed_by` e `assumed_at` (`conversas.tsx`) | Ajustada: nova 3.7 (SYS-INB-*); busca por texto de mensagem fora (DEC-40) |
| E14 (ACE-04, ACE-12) | 3.4 | Operações manuais da equipe: criar, editar, observações. "Excluir" vira cancelamento auditado. Confirmação de presença do paciente separada de `appointment_status = confirmed` (C3). Fila de trabalho da equipe (F-ATD-16, `work_items`), que cobre o painel D-1 da v0. Número máximo de opções por oferta como parâmetro de policy | Aplicada (SYS-SCH-10 a 13); férias e bloqueios por DEC-18 |
| E15 (ACE-12) | 3.5 | CRM: funis configuráveis mapeados para estado canônico (C5); campos de oportunidade (procedimento, valor em unidade menor, objeção, data prevista); score de lead calculado no backend; perda por inatividade configurável | Ajustada: restrições do DEC-06 (SYS-CRM-04 a 07) |
| E16 (ACE-12) | 3.5 | Automações: separar lembrete transacional de follow-up e cutucão comercial, com base legal e opt-out por tipo (C10). Incluir alerta de KPI para a clínica | Ajustada: lembrete no P0 lançamento (DEC-17); alerta de KPI no P0 lançamento (DEC-46) |
| E17 (ACE-12) | Nova 3.x "Relacionamento" | Aniversários, reativação de quem avaliou e não fechou, NPS (depende de D5). Envios passam pelas mesmas regras de canal e consentimento | Ajustada: nova 3.8; NPS (DEC-23) e termo de consentimento (DEC-37, JUR-22); P0 lançamento |
| E18 (ACE-12) | Nova 3.x "Relatórios" | Por período, por especialista, por atendente humano, por origem com marcos (qualificado, agendado, compareceu). Todos como projeções com `data_freshness_at` | Ajustada: nova 3.9 no P0 lançamento (DEC-46); Gestão Financeira (DEC-23) |
| E19 (ACE-10) | Nova 3.x "Admin da plataforma" | Clínicas, usuários, conexões, onboarding, pagamentos. Acesso a conteúdo de conversa só com escopo e trilha (10.1) | Aplicada: nova 3.10, com fase por parte |
| E20 (ACE-13) | 3.6 e invariante 3 | Requisito de Meta CAPI opt-in por clínica, com lista fechada de campos, sem procedimento nem dado de saúde, e revisão jurídica (D2). Citar a exceção na invariante 3. Fixar o gatilho do evento `Schedule` em D2 (hoje só a confirmação no D-1 dispara, pelo navegador e com erro silencioso). Emitir via outbox, com `event_id` determinístico (hash de `appointment_id` + `event_name`) e retry com DLQ | Ajustada: SYS-MKT-13 no P0 lançamento, gatilho `appointment.booked` (DEC-13); JUR-11 aberto |
| E21 (ACE-14) | 4.1, 4.2, 4.3 | Não trazer os estados da v0 para o PRD. As state machines do PRD seguem como base dos enums, com os desvios de E35 | Aplicada |
| E22 (ACE-03) | 5.2 | Novas entidades, com os nomes do [Modelo de dados](../03-arquitetura/modelo-de-dados.md): `message_templates`, `conversation_read_cursors`, `funnels`, `funnel_stages`, `work_items`, `locations`, `media_objects`, `tenant_referrals` + `referral_codes`, `product_feedback`, `survey_responses` (D5). Persona no release de configuração, sem tabela. `contacts.birth_date` com base legal (D1) | Ajustada: campos opcionais por `privacy.contact_optional_fields` (DEC-10); `survey_responses` (DEC-23) |
| E23 (ACE-14) | 5.1 e 10.2 | Remeter a decisão sobre CPF, RG e endereço ao [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) (D1) | Ajustada: CPF, RG e endereço fora do schema (JUR-05, decidido), em vez de só remeter ao ADR 0019 |
| E24 (ACE-14) | 6.2 | Endpoints faltantes: envio de texto, mídia e template; assumir e devolver; marcar lida; templates; funis e oportunidades; fila de trabalho; persona; admin. Contrato final em OpenAPI gerado pelo `api` | Aplicada; base `/api/v1` (ACE-18) |
| E25 (ACE-11) | 7.4 | Cenários de eval vindos da operação: mensagens em rajada, áudio, vídeo, reação, bot de operadora, data com ano errado, pedido fora da janela do agente, campanha vencida, vocabulário vetado pelo conselho, contato não-paciente | Aplicada; mais eval por persona como gate do M1 e escolha do provider (DEC-29, DEC-46) |
| E26 (ACE-13) | 9.1, 10.2, 16 | Incluir CFO e CFBM nas referências. Aplicar o policy pack de conselho também ao texto do agente (C11) | Aplicada (DEC-14); aprovador de material em JUR-07 |
| E27 (ACE-11) | 11 | NFR-03 medido a partir do fechamento do buffer (C13, [Observabilidade](../04-infra/observabilidade.md)). Buffer com teto de espera (ex.: 30 a 45 s desde a primeira mensagem do lote, configurável), porque hoje a espera reinicia a cada mensagem. Medida ponta a ponta, da primeira mensagem inbound do lote até a primeira resposta, acompanhada à parte. Novo NFR: detecção de agente silencioso, com alerta quando inbound elegível fica sem resposta além de um limiar | Aplicada (SYS-CH-11, NFR-03, NFR-16) |
| E28 (ACE-02) | 12.1 | Topologia alvo: `web`, `api`, `webhooks`, `worker` no Cloud Run; workers separados só com escala; Redis fora ([ADR 0006](../adr/0006-cloud-run-como-compute.md), [ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) | Aplicada |
| E29 (ACE-15) | 12.2 e 12.3 | Alertas e runbooks vindos da operação: agente silencioso, OAuth do Google expirado, template aprovado sem sync, WABA sem forma de pagamento (erro 141006). Gate: app OAuth do Google publicado e verificado para os escopos de Calendar antes do go-live da clínica piloto (em modo Testing o refresh token expira em 7 dias). Pedido iniciado no M1, como o Tech Provider | Aplicada |
| E30 (ACE-09) | 14 | Inserir o [M0d Design do produto](../06-planejamento/roadmap.md#m0d-design-do-produto) antes e em paralelo ao M0 (domínio, dados, configuração e UX desenhados do zero, EP-90 a EP-95, [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Inserir o M3 Console novo + piloto depois do M2: console Next.js (M3a) e piloto (M3b), com onboarding e go-live da clínica piloto. Public Beta vira M4 e o Marketing P1, M5. Ver [Roadmap](../06-planejamento/roadmap.md) | Ajustada: seção 14 resume o Roadmap (M0d a M6); M3b por onboarding, sem migração |
| E31 (ACE-14) | 15 | Substituir o backlog de ADRs por um link para o [mapeamento no README de ADRs](../adr/README.md#mapeamento-do-backlog-de-adrs-do-prd) | Ajustada: tabela mantida com coluna de status e link para o mapeamento |
| E32 (ACE-09) | 17 | Item 3 do DoD (e SYS-ID-01): ativação do WhatsApp por conexão assistida até haver Embedded Signup (C6). Item 7: lembrete automático só se D6 o puser no P0. Item 8: sem rascunho de campanha no P0 (E33) | Ajustada: item 7 sem lembrete no P0 técnico (DEC-17) |
| E33 (ACE-09) | 1.2, 3.6, 14, 17 | Briefing e rascunho de campanha (SYS-MKT-01, SYS-MKT-02) saem do P0 e vão para o Marketing P1 (M5 do [Roadmap](../06-planejamento/roadmap.md#mudanças-em-relação-ao-prd)). Não existem no as-is. A seção 14 já põe goals/briefs no milestone de Marketing P1; alinhar 1.2, 3.6 e o item 8 da 17 | Aplicada |
| E34 (ACE-03) | 5.1 | Retirada: tratava só do ETL, que saiu do plano ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) | Não aplicada: retirada com a migração (ADR 0021) |
| E35 (ACE-04) | 4.2 | Estados da oportunidade conforme o [Modelo de dados](../03-arquitetura/modelo-de-dados.md#oportunidade): incluir `qualified` e `won` (terminal); remover `needs_human` (handoff é da conversa); `booked` = reserva verificada e `attendance_confirmed` = presença confirmada (C3). O nome `confirmed` fica só em `appointment_status`. Estados de agenda na oportunidade são projeção de `appointments` | Aplicada (ACE-04) |
| E36 (ACE-03) | 5.2 | Remeter a tabela ao [Modelo de dados](../03-arquitetura/modelo-de-dados.md) como fonte do schema. Mudanças: `tenants` sem `plan_id` e `settings_version` (plano em `subscriptions`, configuração ativa em `config_deployments`); `clinics`, `service_professionals` e `availability_policies` saem (perfil, vínculos e grade no release de configuração); `lead_sources` vira enum em `attribution_touches`; o `content_ref` de `messages` vira a tabela `message_contents`; `handoffs` ganha ciclos append-only (E13); `inbox_dedup` vira `consumer_dedup`; o cursor de sync do Google sai de `calendar_connections.sync_cursor` para `calendar_mappings.sync_token` (o watch é por agenda); `conversations.agent_policy_version` sai, substituído por `config_release_id` em cada mensagem e turno (E38) | Aplicada (ACE-03) |
| E37 (ACE-03) | 5.3, 9.4 | `budget_policies` sai: tetos de verba no release (`marketing.budget`), reduções operacionais e ledger de mudança de verba em tabelas próprias ([Modelo de dados, marketing](../03-arquitetura/modelo-de-dados.md#marketing)). Incluir `campaign_brief_revisions` e `conversion_events` (D2) | Aplicada; `conversion_events` no P0 lançamento (DEC-13) |
| E38 (ACE-05) | 3.1 (SYS-CFG-04, SYS-CFG-05), 7.2 | Configuração como release único por tenant (rascunho, publicação, rollback), com escopos e precedência, e `policy_version` = `(config_release_id, platform_bundle_version)` em cada decisão ([Configurações](../03-arquitetura/configuracoes.md#policy_version-em-cada-decisão)). Controles operacionais (kill switch, pausa, plantão) valem na hora, fora da publicação | Aplicada; controles de ativação (F-IAG-14, DEC-46) |
| E39 (ACE-06) | 0, 11 (NFR-13), 12.1 | Linkar [UX e interface](../03-arquitetura/ux-e-interface.md) como referência de interface: um app `web` com console da clínica e área admin, widget em P2. Princípios de tela que viram requisito: estado de verificação explícito (invariante 1), dado defasado marcado (5.4), bloqueio com motivo, simulação nunca toca dado real | Aplicada |
| E40 (ACE-04) | 4.3, 5.4 | Retirada: a exceção de importação de agendamentos saiu com a migração ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) | Não aplicada: retirada com a migração (ADR 0021) |
