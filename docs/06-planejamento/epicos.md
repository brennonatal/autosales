# Épicos

Lista de épicos por milestone, com os requisitos do [PRD](../02-requisitos/system-prd.md) que cada um cobre. Sequência e estimativas em [roadmap.md](roadmap.md).

## Convenções

| Campo | Significado |
|---|---|
| ID | `EP-xx`. A dezena indica o milestone (EP-0x = M0, EP-1x = M1...) |
| Tipo | **Base**: fundação técnica. **Paridade**: existe no legado e precisa existir no novo antes do cutover. **Paridade\***: idem, mas depende de confirmar uso real ou de uma decisão em aberto (`*` da matriz). **Paridade + Novo**: a descrição separa a parte de paridade, que bloqueia o cutover, da parte nova, que não bloqueia salvo indicação. **Migração**: só existe para sair do legado. **Novo**: capacidade que o legado não tem |
| Matriz | IDs da [matriz de paridade](../02-requisitos/matriz-de-paridade.md) (`AGD-15`, `ROT-01` etc.) quando o épico entrega itens dela |
| Requisitos | IDs do PRD: `SYS-*` (seção 3), `AT-*` (seção 13.1), `NFR-*` (seção 11). "—" quando o épico não tem requisito no PRD |
| Dependências | Épicos que precisam estar prontos antes |

A lista do que tem paridade obrigatória no cutover está na [matriz de paridade](../02-requisitos/matriz-de-paridade.md). Épicos de paridade seguem a matriz.

## M0 Foundation

| ID | Épico | Tipo | Descrição | Requisitos | Dependências |
|---|---|---|---|---|---|
| EP-00 | Higiene do legado | Migração | Itens que não esperam o sistema novo ([dívidas e riscos](../01-estado-atual/dividas-e-riscos.md#o-que-fazer-antes-da-migração)): rotacionar credenciais expostas (S1), trocar senhas iniciais (S2), proteger webhooks públicos do n8n (S6), alerta mínimo de agente silencioso no legado (A2; mitiga R-02 de [riscos.md](riscos.md)), decisão sobre CPF/RG (D1). Confirmar se as clínicas pagam pelo checkout atual (webhook n8n `stripe-checkout`) e se há webhooks Stripe ativos (BIL-01): a resposta decide se o checkout entra no M3. Em paralelo ao M0. **Antes da F2**, mudanças no legado exigidas pela migração ([estratégia](../05-migracao/estrategia.md#f0-preparação), [cutover](../05-migracao/cutover-por-clinica.md)): guarda "clínica migrada" (`migrated_at`) em `send-nudges`, `send-followups`, `create-reminder-tasks`, `kpi-alert-check` e `mark-lost-inactive`; versão "somente espelho" do workflow n8n de cada clínica em rascunho; registro do `versionId` de rollback e do id do nó WhatsApp Trigger; procedimento de bloqueio do painel antigo por clínica (ban dos usuários no Supabase Auth) e de desbloqueio no rollback | — | — |
| EP-01 | Monorepo | Base | uv workspace, pnpm workspaces, ruff, `apps/web`, `apps/api` (pacote `autosales`), `packages/`, `evals/`, `infra/`. Ver [monorepo.md](../04-infra/monorepo.md) | NFR-14 | — |
| EP-02 | Infra GCP com Terraform | Base | Projetos ops, staging e prod. VPC, Cloud SQL, Cloud Run, Artifact Registry, Cloud Tasks, Scheduler, GCS, KMS, Secret Manager. State em GCS. Staging com Load Balancer sem Cloud Armor e hosts próprios (`app-staging`, `hooks-staging`), para ter `web` e `api` na mesma origem (cookie de sessão e SSE, [ADR-0010](../adr/0010-realtime-sse-listen-notify.md)) e domínio próprio para o app OAuth do Google ([gcp-topologia.md](../04-infra/gcp-topologia.md#cloud-run-serviços)). Registrar o domínio comercial a usar | NFR-09, NFR-14 | EP-01 |
| EP-03 | CI/CD | Base | GitHub Actions com Workload Identity Federation. Build, testes, deploy por revisão, traffic split, rollback, migração como Cloud Run Job | NFR-15 | EP-01, EP-02 |
| EP-04 | Auth e RBAC | Base | Identity Platform (e-mail/senha, MFA para owner). Memberships e papéis `owner`, `staff`, `read_only`, `platform_support_scoped` | SYS-ID-02 | EP-02 |
| EP-05 | Tenancy e banco | Base | `tenant_id` em tudo, RLS com `SET LOCAL app.tenant_id`, filtro no backend, Alembic, audit log, feature flags por tenant, testes cross-tenant no CI | SYS-ID-02, NFR-06, NFR-07, AT-01 | EP-02, EP-04 |
| EP-06 | Outbox, filas e jobs agendados | Base | Outbox na transação, envio ao Cloud Tasks com nome de task como dedup, sweeper por minuto, `scheduled_jobs`, DLQ e replay | NFR-04, NFR-08, NFR-10 | EP-05 |
| EP-07 | Observabilidade base | Base | OpenTelemetry, logs sem PII, `tenant_hash`, Error Reporting, alertas de backlog e de agente silencioso. Ver [observabilidade.md](../04-infra/observabilidade.md) | NFR-11, NFR-12 | EP-02, EP-03 |
| EP-08 | Segredos e credenciais por tenant | Base | Secret Manager para a plataforma. Tokens de tenant cifrados com KMS (envelope) e referenciados por `credential_ref`. Rotação e revogação | PRD 10.1 | EP-02, EP-05 |

## M1 Core + agente

| ID | Épico | Tipo | Descrição | Requisitos | Dependências |
|---|---|---|---|---|---|
| EP-10 | Configuração e catálogo versionado | Paridade + Novo | **Paridade:** serviços e durações, profissionais e grade, horário de funcionamento, janela de agendamento da IA e horários online, persona e instruções, unidades (`locations`: unidade por profissional e por agendamento, usada pelo agente; AGD-15, exigido pela clínica B). Matriz: AGC-01 a AGC-05, AGC-09, AGC-10, CLI-03 a CLI-05, AGD-14, AGD-15, AGT-19 a AGT-22. **Novo** (não está na matriz como paridade): rascunho vs publicado, `policy_version`, rollback, kill switch por tenant. O kill switch entra mesmo assim no M1, porque o runbook de cutover o usa | SYS-CFG-01, SYS-CFG-02, SYS-CFG-04, SYS-CFG-05 | EP-05 |
| EP-11 | Channel gateway WhatsApp | Paridade | Serviço `webhooks`: assinatura, dedup, normalização, status de entrega. Envio de texto, mídia e template, janela de 24h, lido e "digitando". Mídia no GCS. Submissão e sincronização de templates | SYS-CH-01, SYS-CH-02, SYS-CH-03, SYS-CH-04, SYS-CH-07, AT-02 | EP-06, EP-08 |
| EP-12 | Conversation store e buffer | Paridade + Novo | **Paridade:** histórico, estado da conversa, agrupamento de mensagens em sequência (substitui o buffer Redis do n8n; AGT-07), `ai_paused`, freio anti-loop (AGT-06), origem da mensagem (AGT-03). **Novo:** opt-out explícito e pedido de humano (SYS-CH-05): detecção no agente (EP-13), conversa suspensa com `ai_paused`, jobs futuros cancelados pelo EP-23. Não existe no legado, mas entra antes do cutover porque as automações do M2 enviam mensagens ativas | SYS-AI-05, SYS-CH-05, SYS-CH-06 | EP-11 |
| EP-13 | Agent runtime | Paridade | Interface de provider de LLM, structured outputs, tools tipadas, `PolicyDecisionService`, budgets por conversa, transcrição de áudio, descrição de imagem, leitura de PDF, handoff com aviso por template. Ver [agent-runtime.md](../03-arquitetura/agent-runtime.md) | SYS-AI-01 a SYS-AI-08, AT-08, AT-09 | EP-10, EP-12 |
| EP-14 | CRM base | Paridade | Contato, oportunidade, funil e estágio, etiquetas, nome do lead. O mínimo que as ferramentas do agente (salvar nome, mover funil, classificar) exigem | SYS-CRM-01, SYS-CH-03 | EP-05 |
| EP-15 | Sandbox | Novo | Modo `sandbox` sem efeitos externos, simulação de conversa pela API (`/v1/agent/simulations`) | SYS-ID-03, AT-18 | EP-13 |
| EP-16 | Evals e paridade do agente | Paridade | Dataset versionado em `evals/` a partir de conversas reais anonimizadas e autorizadas. Suites de paridade por persona (clínica A e B), suites de segurança, incluindo caso próprio de injeção indireta em conteúdo enviado pelo paciente (PDF, áudio transcrito, imagem descrita). AT-10 (URL) fica no EP-40, onde existe a importação do site. Gate de promoção de prompt e modelo. Personas e regras das clínicas como configuração versionada. Escolha do provider de LLM. O gate é critério de saída da F1 e dependência do EP-36 | SYS-AI-01, SYS-AI-02, AT-08, AT-09, PRD 7.4 | EP-13, EP-15 |

## M2 Agenda + CRM

| ID | Épico | Tipo | Descrição | Requisitos | Dependências |
|---|---|---|---|---|---|
| EP-20 | Google Calendar provider | Paridade + Novo | **Paridade:** OAuth por tenant (hoje é credencial no n8n; reconexão obrigatória no cutover), disponibilidade por `events.list` na agenda do profissional, criar, atualizar e cancelar evento com Meet (AGD-11 a AGD-13), alerta de token revogado. A regra de dia inteiro (hoje ignorado, AGD-12) fica em aberto no [ADR-0014](../adr/0014-calendar-provider-google.md), ligada a SYS-SCH-01: férias e bloqueios entram por configuração ou por evento de dia inteiro. **Novo:** watch com renovação diária (`calendar-watch-renew`), sync incremental com `syncToken`, full sync no 410 | SYS-SCH-01, SYS-SCH-07, AT-15 | EP-08, EP-06 |
| EP-21 | Scheduling engine | Paridade | `VerifiedSlot`, teto de horários por resposta, intents idempotentes, lock por recurso, `pending_provider`, reconciliação, remarcar e cancelar seguros, conflitos externos, unidade do agendamento (`locations`, AGD-15). Matriz: AGD-01 a AGD-06, AGT-13, AGT-14 | SYS-SCH-02 a SYS-SCH-06, SYS-SCH-09, AT-03 a AT-06, NFR-05 | EP-20, EP-10 |
| EP-22 | CRM completo | Paridade | Até 3 funis, timeline com ator e causa, origem do lead (anúncio Meta com `ctwa_clid`, site, orgânico, contato ativo), score de lead no servidor, clientes | SYS-CRM-02, SYS-CRM-03, SYS-MKT-03 | EP-14 |
| EP-23 | Automações de mensagens | Paridade | Rotinas atuais por `scheduled_jobs`: nudges de reengajamento de 1h e 5h na janela de 24h, por clínica (ROT-01, AGC-10), follow-up por template (ROT-02), tarefas D-1 (ROT-03), alerta de KPI e sua configuração (ROT-04, AGC-12, Paridade\*), marcar perdido por inatividade (ROT-05), exclusões por pausa e etiqueta (ROT-06), dry-run (ROT-07). Opt-out (SYS-CH-05): cancelar `scheduled_jobs` da conversa e checar elegibilidade no envio (SYS-AUT-02). Lembrete de consulta ao paciente fica no EP-26 | SYS-AUT-02, SYS-CH-05, AT-07, AT-16 | EP-06, EP-11, EP-12, EP-21 |
| EP-24 | Comparecimento e métricas | Paridade | Hoje o registro é manual: concluir consulta (AGD-08) e relatório semanal por origem com marcos (RPT-06, SQL manual). Redesenho: `attended` e `no_show` com `attendance_source` (`manual_verified`), projeções de funil reprocessáveis e marcos consultáveis no console | SYS-SCH-08, SYS-AUT-03, AT-14 | EP-21, EP-22 |
| EP-25 | Meta CAPI | Paridade\* | Evento `Schedule` com hash e `event_id` ao confirmar presença no painel D-1 (AGD-10, MAR-05), com a configuração por clínica (AGC-11), como hoje. Condicionado à decisão D2 ([revisão do PRD](../02-requisitos/revisao-do-prd.md)): opt-in por clínica, lista fechada de campos, revisão jurídica, invariante 3 do PRD | Invariante 3 (PRD 0) | EP-21, EP-08 |
| EP-26 | Lembrete de consulta ao paciente | Novo | Lembrete automático no fuso do agendamento. Não existe hoje: a confirmação é manual no D-1. Condicionado à D6: entra no M2 se a D6 o puser no P0; senão, fica para depois do cutover | SYS-AUT-01 | EP-23 |

## M3 Console + cutover + desligamento

| ID | Épico | Tipo | Descrição | Requisitos | Dependências |
|---|---|---|---|---|---|
| EP-30 | Console Next.js base | Base | App Router, login com Identity Platform, layout e menu, tokens de cor e fonte e componentes shadcn/ui portados do painel atual, cliente TS gerado do OpenAPI. Ver [frontend.md](../03-arquitetura/frontend.md) | NFR-13 | EP-03, EP-04 |
| EP-31 | Inbox com realtime | Paridade | Tela Conversas: assumir e devolver ao agente, mídia, templates, etiquetas, não lidas por usuário, janela de 24h, status de entrega, nova conversa. Realtime por SSE com LISTEN/NOTIFY | SYS-AI-06, SYS-CH-04, SYS-CH-07 | EP-30, EP-11, EP-12 |
| EP-32 | Telas de paridade | Paridade | Dashboard, Agenda (com painel D-1), CRM, Clientes, Especialistas, Meu Agente, Templates, Relatórios, Usuários, Perfil, Planos. Escopo exato pela matriz de paridade. A tela Planos fica só leitura, salvo se o EP-00 confirmar checkout em uso (BIL-01) | SYS-CFG-01, SYS-CFG-02, SYS-CRM-02 | EP-30, EP-21, EP-22, EP-23, EP-24 |
| EP-33 | Admin da plataforma e estado do tenant | Paridade | Área admin no mesmo `web`: clínicas, usuários, conexões, onboarding assistido, ações (ADM-01 a ADM-03). Estado do tenant `pending`/`active`/bloqueado aplicado na API (BIL-02, ACC-04) e flag de cortesia fora das métricas (BIL-04; uma das clínicas em produção é cortesia). Se o EP-00 confirmar checkout em uso, checkout Stripe no backend (BIL-01, BIL-03) entra aqui. Papel `platform_support_scoped` sem acesso irrestrito a conteúdo | PRD 1.1 (`platform_operator`), PRD 10.1 | EP-30, EP-04 |
| EP-34 | ETL Supabase → Cloud SQL | Migração | Cloud Run Job idempotente por clínica: snapshot, transformação para o schema novo, mídia para GCS, tokens recifrados com KMS, validação por contagem e amostragem. Ensaio com dados reais só em banco descartável no `autosales-prod`; staging só com snapshot sintético. Ver [mapeamento-de-dados.md](../05-migracao/mapeamento-de-dados.md) | — | EP-05, EP-08, EP-10, EP-12, EP-21, EP-22 |
| EP-35 | Import de usuários | Migração | Usuários do Supabase Auth para Identity Platform com hash bcrypt, sem reset de senha. Memberships recriadas | — | EP-04, EP-34 |
| EP-36 | Cutover por clínica | Migração | Piloto em staging com número de teste, depois clínica A e clínica B: janela, ETL, import, reconexão OAuth Google, troca da URL de webhook no app Meta, observação. Inclui os controles do cutover no sistema novo: pausa de automações por tenant e allowlist de teste do agente ([agent-runtime](../03-arquitetura/agent-runtime.md#controles-de-ativação)). Rollback é republicar no n8n a versão de rollback do workflow, que recria a assinatura de webhook. Ver [cutover-por-clinica.md](../05-migracao/cutover-por-clinica.md) | — | EP-00 (mudanças no legado), EP-16, EP-20, EP-24, EP-31, EP-32, EP-33, EP-34, EP-35, EP-38. Condicionais (Paridade\*): EP-25, EP-39 |
| EP-37 | Desligamento do legado | Migração | Conforme [estratégia F5](../05-migracao/estrategia.md#f5-desligamento): export final com retenção do ADR-0019, rotação e revogação de tokens e chaves. No n8n compartilhado com outros clientes (a instância e o Railway continuam): remover as credenciais da Meta, os workflows, as execuções e as credenciais Google, Redis e Postgres do Glow Hub; descartar Redis do buffer e memória do agente. O workflow `stripe-checkout` só sai depois que o checkout estiver no backend novo, se estiver em uso. Desligar edge functions e pg_cron e excluir o projeto Supabase. Arquivar o projeto Lovable do painel e o projeto Lovable do admin da plataforma | — | EP-36 |
| EP-38 | Prontidão operacional e jurídica | Base | Runbooks da seção 12.3 do PRD, alertas de produção, RPO e RTO definidos, restore testado, Cloud Armor e domínio de prod. Jurídico do cutover: DPA do GCP e do provider de LLM, adendo de suboperadores no contrato com cada clínica, análise de transferência internacional ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md), [ADR-0012](../adr/0012-provider-de-llm.md)) | NFR-01, NFR-09, PRD 12.3, PRD 10.2 | EP-07, EP-02 |
| EP-39 | Recursos do as-is fora do PRD | Paridade\* | Itens Paridade e Paridade\* da matriz sem requisito no PRD: copilot de resposta (INB-15\*), reativação (REL-03\*), relatório por atendente (RPT-04). Itens Paridade\* sem uso confirmado caem para o EP-44. O simulador financeiro (MAR-07) fica fora do plano até a decisão D5 | — | EP-30, EP-13, EP-22 |

## M4 Lançamento público self-service

| ID | Épico | Tipo | Descrição | Requisitos | Dependências |
|---|---|---|---|---|---|
| EP-40 | Onboarding self-service | Novo | Signup cria tenant e owner, convite de equipe, assistente de configuração, import do site como rascunho com proteção contra SSRF, funil padrão criado no onboarding | SYS-ID-01, SYS-CFG-03, AT-10 | EP-32, EP-10 |
| EP-41 | Embedded Signup e Tech Provider | Novo | Clínica conecta o número pelo Embedded Signup. Hoje é manual (WABA, System User, token). Pedido à Meta iniciado no M1, porque tem prazo externo (R-03). Ver [ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md) | SYS-CH-01, PRD 1.2 | EP-11, EP-40 |
| EP-42 | Billing e uso | Novo | Stripe self-service, cupom de primeiro mês (BIL-05), gating por plano no backend (BIL-03), medição de uso e quotas, custo por conversa. Estado do tenant e cortesia já vêm do EP-33 (M3); checkout também, se o EP-00 o confirmar em uso | NFR-12, PRD 1.2 | EP-40, EP-33 |
| EP-43 | LGPD e segurança pré-lançamento | Novo | Pedidos do titular (acesso, correção, exclusão) com auditoria, consentimento por finalidade para marketing (`consent_records`), testes do modelo de ameaças no CI, termos e privacidade para clientes novos. DPA e suboperadores das clínicas atuais ficam no EP-38 | PRD 10.2, PRD 10.3 | EP-05, EP-22 |
| EP-44 | Recursos pós-cutover | Paridade | Itens com fase alvo Pós-cutover na matriz: INB-16 (score no backend), CLI-06, AGC-06, TPL-05, REL-01 (aniversários por template), REL-02 (NPS, depende de D5), BIL-06 (indicações), FDB-01 (sugestões), ADM-04, ADM-05. Mais os Paridade\* do EP-39 sem uso confirmado. Entram depois das duas clínicas migradas e antes de abrir para clínicas novas | — | EP-30, EP-33 |

## M5 Marketing P1

| ID | Épico | Tipo | Descrição | Requisitos | Dependências |
|---|---|---|---|---|---|
| EP-50 | Briefing e copy | Novo | Objetivo, região, serviço elegível, teto, briefing. Copy gerada só com fatos aprovados. O PRD coloca no P0; ver [roadmap](roadmap.md#mudanças-em-relação-ao-prd) | SYS-MKT-01, SYS-MKT-02 | EP-10, EP-13 |
| EP-51 | Conexão Meta Ads | Novo | OAuth Meta por tenant, conta de anúncio do cliente, credencial cifrada, revogação | SYS-MKT-04 | EP-08 |
| EP-52 | Aprovação e BudgetGuard | Novo | Snapshot imutável aprovado com hash, invalidação por edição material, teto por campanha e conta, kill switch, ledger | SYS-MKT-05, SYS-MKT-07, AT-11, AT-12, AT-13 | EP-50 |
| EP-53 | Executor de campanhas Meta | Novo | Adapter tipado `create_paused`, `activate`, `pause`, idempotente, `provider_rejected` | SYS-MKT-06 | EP-51, EP-52 |
| EP-54 | Insights e atribuição | Novo | Sync de gasto e métricas com timestamp, `stale` e `unknown` explícitos, atribuição interna separada da reportada. Substitui `meta-ads-sync` e `meta-ads-analyze` e dá dados reais à Gestão de Tráfego, que hoje é placeholder sem rotina nem token (MAR-01 a MAR-04, Adiar/P1) | SYS-MKT-08, SYS-MKT-09, AT-17 | EP-51, EP-22 |
| EP-55 | Recomendação por capacidade agregada | Novo | Capacidade livre de agenda por serviço e período, sem identificar pacientes, alimentando o planner | SYS-MKT-10 | EP-21, EP-54 |

## M6 P2

| ID | Épico | Tipo | Descrição | Requisitos | Dependências |
|---|---|---|---|---|---|
| EP-60 | Google Ads | Novo | Adapter Google Ads com o mesmo contrato do Meta | PRD 1.2 (P2) | EP-53 |
| EP-61 | Otimização dentro de envelope | Novo | Hipóteses com amostra mínima, ajustes automáticos só dentro de envelope aprovado (nível L3) | SYS-MKT-11, SYS-MKT-12 | EP-52, EP-54 |
| EP-62 | Integrações clínicas e multiunidade | Novo | Adapters de ERP ou prontuário via `CalendarProvider`, multiunidade como produto (gestão de unidades, relatórios por unidade). O mínimo de `locations` exigido pela clínica B (AGD-15) já está no EP-10 e no EP-21. Sob demanda | PRD 1.2, ADR backlog 004 | EP-21 |
| EP-63 | Extração de workers | Base | Separar `worker` em inbound, scheduling e marketing quando métricas de fila ou latência pedirem | NFR-10 | EP-06, EP-07 |
| EP-64 | Widget de chat web | Novo | Bundle isolado para sites das clínicas com token de sessão assinado. Sob demanda | PRD 12.1 (`web-widget`) | EP-13 |

## Cobertura do PRD

Requisitos sem épico, para revisar em [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md):

| Requisito | Situação |
|---|---|
| ADR backlog 015 (depósito ou pré-pagamento) | Fora do P0 no próprio PRD. Sem épico |
| NFR-02, NFR-03 (latência de webhook e primeira resposta) | Critério transversal de EP-11 e EP-13, medido por EP-07 |
