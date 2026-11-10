# Épicos

Lista de épicos por milestone, com as features do [Catálogo de features](../02-requisitos/catalogo-de-features.md) e os requisitos do [PRD](../02-requisitos/system-prd.md) que cada um cobre. Sequência e estimativas em [roadmap.md](roadmap.md).

A plataforma é desenhada do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Os épicos entregam features do catálogo; a v0 é só referência de lições ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)), nunca modelo de tela, rota, nome ou schema.

## Convenções

| Campo | Significado |
|---|---|
| ID | `EP-xx`. A dezena indica o milestone (EP-0x = M0, EP-1x = M1...). EP-9x = M0d, a fase de design paralela ao M0, numerada à parte para não renumerar os demais |
| Tipo | **Design**: desenho do produto novo antes da construção. **Base**: fundação técnica. **Produto**: feature do catálogo. **Operação**: piloto |
| Features | IDs `F-*` do [catálogo](../02-requisitos/catalogo-de-features.md) que o épico entrega, no todo ou em parte. O comportamento fica no épico de backend; a tela, no épico de console (EP-3x) |
| Requisitos | IDs do PRD: `SYS-*` (seção 3), `AT-*` (seção 13.1), `NFR-*` (seção 11). "—" quando o épico não tem requisito no PRD |
| Dependências | Épicos que precisam estar prontos antes |

O escopo de cada milestone são as features da fase correspondente no catálogo.

## M0d Design do produto

Gates de cada épico em [roadmap, M0d](roadmap.md#m0d-design-do-produto).

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-90 | Discovery com as clínicas piloto | Design | Entrevistas e observação com dono e equipe das clínicas A e B. Se uma não puder, segue com a outra. Tarefas do dia a dia, dores, o que usam da v0 como insumo. Valida personas e jobs de [UX e interface](../03-arquitetura/ux-e-interface.md#personas-e-jobs). Pedidos novos entram no catálogo com fase | — | — | — |
| EP-91 | Decisão de marca | Design | Nome, logotipo, cor primária, tipografia e tom de voz do produto novo, com as entregas listadas em [UX e interface, identidade visual](../03-arquitetura/ux-e-interface.md#identidade-visual). Glow Hub é a marca da v0; a paleta e as fontes da v0 são uma opção, não o padrão. Define o domínio comercial do EP-02. Decisão do dono | — | — | — |
| EP-92 | Produto e UX | Design | Arquitetura de informação, navegação, visibilidade por papel, mapa de rotas, inventário de telas, vocabulário de estados, fluxos críticos e padrões de estado, conforme [UX e interface](../03-arquitetura/ux-e-interface.md). Protótipos dos fluxos 2, 3 e 4 testados com a equipe de cada clínica. Entrega área por área, na ordem em que o M3 constrói | F-BAS-01; desenho de toda feature com tela | NFR-13 | EP-90 |
| EP-93 | Design system e identidade visual | Design | Fundações (tokens, tipografia, espaçamento, estados), componentes base sobre Radix/shadcn gerados do zero e componentes de domínio de [UX e interface](../03-arquitetura/ux-e-interface.md#design-system). Tema neutro provisório; a marca entra por arquivo de tema quando o EP-91 fechar, sem mexer em componente. Acessibilidade AA verificada nos componentes. A implementação em código é esforço de dev, contado no M3 (EP-30). Nenhum token, cor, fonte ou componente da v0 | F-BAS-01 | NFR-13 | EP-92 (fundações). EP-91 só para o arquivo de tema, sem bloquear componentes |
| EP-94 | Modelo de dados | Design | Fechar o [Modelo de dados](../03-arquitetura/modelo-de-dados.md): contextos, tabelas, estados e enums, particionamento e expurgo. Revisar com o PO os desvios de estado em relação ao PRD. Identidade e tenancy primeiro, porque o EP-05 depende delas | Base de todas | SYS-ID-02, NFR-06 | EP-90 (para as partes de domínio) |
| EP-95 | Modelo de configuração | Design | Fechar [Configurações](../03-arquitetura/configuracoes.md): escopos e precedência, três classes de dado, rascunho e release publicado, `policy_version`, validação, catálogo de configurações e entitlements e feature flags | F-CFG-01 a F-CFG-12, F-COB-03 | SYS-CFG-01, SYS-CFG-02, SYS-CFG-04, SYS-CFG-05 | EP-94 |

## M0 Foundation

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-01 | Monorepo | Base | uv workspace, pnpm workspaces, ruff, `apps/web`, `apps/api` (pacote `autosales`), `packages/`, `evals/`, `infra/`. Ver [monorepo.md](../04-infra/monorepo.md) | — | NFR-14 | — |
| EP-02 | Infra GCP com Terraform | Base | Projetos ops, staging e prod. VPC, Cloud SQL, Cloud Run, Artifact Registry, Cloud Tasks, Scheduler, GCS, KMS, Secret Manager. State em GCS. Staging com Load Balancer sem Cloud Armor e hosts próprios (`app-staging`, `hooks-staging`), para ter `web` e `api` na mesma origem (cookie de sessão e SSE, [ADR-0010](../adr/0010-realtime-sse-listen-notify.md)) e domínio próprio para o app OAuth do Google ([gcp-topologia.md](../04-infra/gcp-topologia.md#cloud-run-serviços)). Registrar o domínio comercial a usar: depende da marca (EP-91) ou de um domínio provisório (R-24) | — | NFR-09, NFR-14 | EP-01 |
| EP-03 | CI/CD | Base | GitHub Actions com Workload Identity Federation. Build, testes, deploy por revisão, traffic split, rollback, migração como Cloud Run Job | — | NFR-15 | EP-01, EP-02 |
| EP-04 | Auth e RBAC | Base | Identity Platform (e-mail/senha, MFA para owner). Memberships (`owner`, `staff`, `read_only`) e papéis de plataforma (`platform_roles`, com `support_grants`). Convites: emissão, token com validade, aceite com criação do usuário no Identity Platform e da membership, reenvio e revogação | F-EQP-01, F-EQP-03, F-EQP-04 (mecanismo) | SYS-ID-02 | EP-02, EP-94 (identidade) |
| EP-05 | Tenancy e banco | Base | `tenant_id` em tudo, RLS com `set_config('app.tenant_id', :tenant_id, true)` por transação, com bind ([dados e tenancy](../03-arquitetura/dados-e-tenancy.md#rls)), filtro no backend, Alembic, audit log, feature flags por tenant, testes cross-tenant no CI. Tabelas conforme o [Modelo de dados](../03-arquitetura/modelo-de-dados.md) | F-PRV-04 (mecanismo) | SYS-ID-02, NFR-06, NFR-07, AT-01 | EP-02, EP-04, EP-94 (tenancy) |
| EP-06 | Outbox, filas e jobs agendados | Base | Outbox na transação, envio ao Cloud Tasks com nome de task como dedup, sweeper por minuto, `scheduled_jobs`, DLQ e replay | — | NFR-04, NFR-08, NFR-10 | EP-05 |
| EP-07 | Observabilidade base | Base | OpenTelemetry, logs sem PII, `tenant_hash`, Error Reporting, alertas de backlog e de agente silencioso. Ver [observabilidade.md](../04-infra/observabilidade.md) | F-OPS-07 (sinais) | NFR-11, NFR-12 | EP-02, EP-03 |
| EP-08 | Segredos e credenciais por tenant | Base | Secret Manager para a plataforma. Tokens de tenant cifrados com KMS (envelope) e referenciados por `credential_ref`. Rotação e revogação | F-CFG-11 (mecanismo) | PRD 10.1 | EP-02, EP-05 |

## M1 Core + agente

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-10 | Configuração e catálogo versionado | Produto | Implementa o [modelo de configuração](../03-arquitetura/configuracoes.md): serviços e durações, profissionais e grade, horário de funcionamento, janela de agendamento da IA e horários online, persona e instruções, unidades (unidade por profissional e por agendamento, usada pelo agente; exigida pela clínica B). Rascunho vs publicado, `policy_version`, rollback, kill switch por tenant, usado no piloto | F-CFG-01 a F-CFG-10, F-AGN-10, F-IAG-12 | SYS-CFG-01, SYS-CFG-02, SYS-CFG-04, SYS-CFG-05 | EP-05, EP-95 |
| EP-11 | Channel gateway WhatsApp | Produto | Serviço `webhooks`: assinatura, dedup, normalização, status de entrega. Envio de texto, mídia e template, janela de 24h, lido e "digitando". Mídia no GCS. Submissão e sincronização de templates | F-IAG-01, F-ATD-05, F-ATD-11, F-ATD-14, F-CFG-12 | SYS-CH-01, SYS-CH-02, SYS-CH-03, SYS-CH-04, SYS-CH-07, AT-02 | EP-06, EP-08 |
| EP-12 | Conversation store e buffer | Produto | Histórico, estado da conversa, agrupamento de mensagens em sequência, pausa do agente por conversa, freio anti-loop, origem da mensagem. Opt-out explícito e pedido de humano (SYS-CH-05): detecção no agente (EP-13), conversa suspensa, jobs futuros cancelados pelo EP-23. Entra no M1 porque as automações do M2 enviam mensagens ativas | F-IAG-03, F-IAG-08, F-ATD-04, F-PRV-02 | SYS-AI-05, SYS-CH-05, SYS-CH-06 | EP-11 |
| EP-13 | Agent runtime | Produto | Interface de provider de LLM, structured outputs, tools tipadas, `PolicyDecisionService`, budgets por conversa, transcrição de áudio, descrição de imagem, leitura de PDF, handoff com aviso por template. Desenho próprio, sem portar a estrutura dos workflows n8n. Ver [agent-runtime.md](../03-arquitetura/agent-runtime.md) | F-IAG-01, F-IAG-02, F-IAG-04, F-IAG-05 (ferramenta), F-IAG-07, F-IAG-08, F-IAG-11, F-BAS-02 (aviso de handoff) | SYS-AI-01 a SYS-AI-08, AT-08, AT-09 | EP-10, EP-12, EP-95 |
| EP-14 | CRM base | Produto | Contato, oportunidade, funil e etapa, etiquetas, nome do lead. O mínimo que as ferramentas do agente (salvar nome, mover funil, classificar) exigem | F-CRM-01, F-IAG-06, F-CRM-06 (base) | SYS-CRM-01, SYS-CH-03 | EP-05, EP-94 |
| EP-15 | Sandbox | Produto | Modo `sandbox` sem efeitos externos, simulação de conversa pela API (`/v1/agent/simulations`) | F-IAG-09 | SYS-ID-03, AT-18 | EP-13 |
| EP-16 | Evals do agente | Produto | Dataset versionado em `evals/` com casos sintéticos escritos a partir das lições da v0 e conversas do piloto autorizadas (JUR-06). Suítes de regressão por cenário, que comparam resultado (agendou, classificou, passou para humano), não texto. Suítes de segurança, com caso de injeção indireta em conteúdo enviado pelo paciente (PDF, áudio transcrito, imagem descrita). Gate de promoção de prompt e modelo. Escolha do provider de LLM. O gate é critério de saída do M1 e pré-requisito do EP-45 | F-IAG-10 | SYS-AI-01, SYS-AI-02, AT-08, AT-09, PRD 7.4 | EP-13, EP-15 |

## M2 Agenda + CRM

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-20 | Google Calendar provider | Produto | OAuth por tenant, disponibilidade por `events.list` na agenda do profissional, criar, atualizar e cancelar evento com Meet, alerta de token revogado. Bloqueios por `availability_exceptions`; evento opaco, inclusive de dia inteiro, ocupa (DEC-18). Watch com renovação diária (`calendar-watch-renew`), sync incremental com `syncToken`, full sync no 410 | F-AGN-08 | SYS-SCH-01, SYS-SCH-07, AT-15 | EP-08, EP-06 |
| EP-21 | Scheduling engine | Produto | `VerifiedSlot`, teto de horários por resposta, intents idempotentes, lock por recurso, `pending_provider`, reconciliação, remarcar e cancelar seguros, conflitos externos, unidade do agendamento | F-IAG-05, F-AGN-02, F-AGN-03, F-AGN-04, F-AGN-09, F-AGN-10 | SYS-SCH-02 a SYS-SCH-06, SYS-SCH-09, AT-03 a AT-06, NFR-05 | EP-20, EP-10 |
| EP-22 | CRM completo | Produto | Funis configuráveis, timeline com ator e causa, origem do lead (anúncio Meta com `ctwa_clid`, site, orgânico, contato ativo), contatos. Prioridade do lead fica no EP-44 (F-ATD-15) | F-CRM-01 a F-CRM-07 | SYS-CRM-02, SYS-CRM-03, SYS-MKT-03 | EP-14 |
| EP-23 | Automações de mensagens | Produto | Rotinas por `scheduled_jobs`: reengajamento na janela de 24h, por clínica, reengajamento por template, fila de trabalho do D-1, encerrar por inatividade, exclusões por pausa e etiqueta, simulação. Opt-out (SYS-CH-05): cancelar `scheduled_jobs` da conversa e checar elegibilidade no envio (SYS-AUT-02). Lembrete de consulta ao paciente fica no EP-26 | F-AUT-01, F-AUT-02, F-AUT-04, F-AUT-05, F-AUT-06, F-ATD-16, F-PRV-01, F-PRV-02 | SYS-AUT-02, SYS-CH-05, AT-07, AT-16 | EP-06, EP-11, EP-12, EP-21 |
| EP-24 | Comparecimento e métricas | Produto | Registro de comparecimento: `attended` e `no_show` com `attendance_source` (`manual_verified`), projeções de funil reprocessáveis e marcos consultáveis no console | F-AGN-05, F-AGN-06, F-ANL-02, F-ANL-03 | SYS-SCH-08, SYS-AUT-03, AT-14 | EP-21, EP-22 |

## M3 Console e prontidão

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-30 | Console Next.js base | Base | App Router, login com Identity Platform, shell, navegação e design system novos conforme [UX e interface](../03-arquitetura/ux-e-interface.md), sem portar tokens, telas, menu, rotas ou componentes da v0. Cliente TS gerado do OpenAPI. Ver [frontend.md](../03-arquitetura/frontend.md) | F-BAS-01, F-EQP-01, F-EQP-02 | NFR-13 | EP-03, EP-04, EP-92 (navegação), EP-93 (fundações e componentes base) |
| EP-31 | Inbox com realtime | Produto | Conversas: assumir e devolver ao agente, mídia, templates, etiquetas, não lidas por usuário, janela de 24h, status de entrega, nova conversa com base legal (JUR-10), painel do contato. Realtime por SSE com LISTEN/NOTIFY | F-ATD-01 a F-ATD-11, F-ATD-13 (parte P0 técnico), F-ATD-14, F-IAG-12, F-BAS-02, F-PRV-03 (mínimo) | SYS-AI-06, SYS-CH-04, SYS-CH-07 | EP-30, EP-11, EP-12, EP-92 (fluxo 2), EP-93 (fundações e componentes base) |
| EP-32 | Telas das features P0 | Produto | Telas das demais features P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md), com a arquitetura de informação de [UX e interface](../03-arquitetura/ux-e-interface.md). Escopo: features P0 técnico do catálogo. F-ANL-04 e F-ANL-05 entram no M4b | F-ANL-01 a F-ANL-05, F-AGN-01 a F-AGN-07, F-CRM-01 a F-CRM-05, F-CFG-01 a F-CFG-12, F-EQP-03, F-EQP-04, F-ATD-16, F-IAG-09, F-IAG-11, F-AUT-06 | SYS-CFG-01, SYS-CFG-02, SYS-CRM-02 | EP-30, EP-21, EP-22, EP-23, EP-24, EP-92 (área correspondente) |
| EP-33 | Admin da plataforma e estado do tenant | Produto | Área admin no mesmo `web`: clínicas, usuários, conexões, onboarding assistido com checklist de ativação, acesso de suporte. Estado do tenant (`onboarding`, `active`, `restricted`, `suspended`; [`tenant_status`](../03-arquitetura/modelo-de-dados.md#identity-billing-e-plataforma)) aplicado na API e flag de cortesia fora das métricas. Papel `platform_support_scoped` sem acesso irrestrito a conteúdo | F-OPS-01 a F-OPS-04, F-OPS-07, F-COB-01, F-ONB-02 | PRD 1.1 (`platform_operator`), PRD 10.1 | EP-30, EP-04, EP-92 (área Admin) |
| EP-38 | Prontidão operacional e jurídica | Base | Runbooks da seção 12.3 do PRD, alertas de produção, RPO e RTO definidos, restore testado, Cloud Armor e domínio de prod. Playbook de incidentes (JUR-16). Mecanismo de retenção com expurgo em modo relatório e atendimento do titular pela operação (JUR-20, [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)). Jurídico do piloto: DPA do provider de LLM e transferência internacional (JUR-13, [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md), [ADR-0012](../adr/0012-provider-de-llm.md)), contrato e DPA com as clínicas piloto com revisão do texto do agente (JUR-14, JUR-07), bases legais (JUR-01) | F-PRV-05 (mínimo), F-PRV-06 (mecanismo) | NFR-01, NFR-09, PRD 12.3, PRD 10.2 | EP-07, EP-02 |

## M4a Piloto e M4b Lançamento público

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-45 | Piloto com as clínicas A e B | Operação | Onboarding das duas clínicas como clientes novos pelo fluxo do produto: cadastro pela operação, `/setup`, conexão assistida do WhatsApp (ou Embedded Signup, se aprovado), OAuth Google pela clínica, configuração do agente escrita com a clínica no Simulador, eval do tenant antes de ligar. Checklist de conexão: admin do Workspace libera o app OAuth (VER-40), acesso ao app Meta e à WABA (VER-41), reset do App Secret do app Meta da clínica (VER-20), moeda da WABA conferida e WABA nova se precisar (VER-43), assinatura de webhook pela Graph API (VAL-28). Transição: pedido sobre agendamento feito na v0 vai para handoff; a equipe confirma esses à mão até a última consulta da v0 passar; a clínica registra no console os opt-outs que conhece (R-28). Clínica A primeiro, B 2 semanas depois (DEC-27). Treino por papel antes de ligar; acompanhamento diário nas 2 primeiras semanas; pedidos no catálogo. Sem dados da v0 | F-OPS-01 a F-OPS-03, F-ONB-02 | — | EP-16, EP-21, EP-24, EP-31, EP-32, EP-33, EP-38 |
| EP-26 | Lembrete de consulta ao paciente | Produto | Lembrete de consulta. Desligado por padrão; 1 lembrete 24 h antes (DEC-17). P0 lançamento | F-AUT-03 | SYS-AUT-01 | EP-23 |
| EP-40 | Onboarding self-service | Produto | Signup cria tenant e owner, convite de equipe no onboarding (usa o fluxo de convites do EP-04), assistente de configuração, funil padrão criado no onboarding. Fluxo 1 de [UX e interface](../03-arquitetura/ux-e-interface.md#fluxos-críticos) testado com usuários de fora | F-ONB-01 | SYS-ID-01 | EP-32, EP-10 |
| EP-41 | Embedded Signup e Tech Provider | Produto | Clínica conecta o número pelo Embedded Signup. Pedido à Meta iniciado no M1, porque tem prazo externo (R-03). Começa só com VER-18 aprovado; fora da estimativa do M4b. Fallback: conexão assistida (F-OPS-02). Ver [ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md) | F-ONB-04 | SYS-CH-01, PRD 1.2 | EP-11, EP-40 |
| EP-42 | Billing e uso | Produto | Checkout Stripe, plano e assinatura (F-COB-02), cupom por promotion code nativo do Stripe (sem modelo próprio), gating por plano no backend (F-COB-03), medição de uso e quotas (F-COB-04), F-COB-05. Estado do tenant e cortesia já vêm do EP-33 (M3) | F-COB-02 a F-COB-05 | NFR-12, PRD 1.2 | EP-40, EP-33 |
| EP-43 | LGPD e segurança pré-lançamento | Produto | Testes do modelo de ameaças no CI, termos de uso e política de privacidade revista (JUR-18), registro de operações e lista de subprocessadores (JUR-15). DPA e suboperadores das clínicas piloto ficam no EP-38 | — | PRD 10.2, PRD 10.3 | EP-05, EP-38 |

## M5 P1: Marketing e recursos

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-50 | Briefing e copy | Produto | Objetivo, região, serviço elegível, teto, briefing. Copy gerada só com fatos aprovados. O PRD coloca no P0; ver [roadmap](roadmap.md#mudanças-em-relação-ao-prd) | F-MKT-05, F-MKT-06 | SYS-MKT-01, SYS-MKT-02 | EP-10, EP-13 |
| EP-51 | Conexão Meta Ads | Produto | OAuth Meta por tenant, conta de anúncio do cliente, credencial cifrada, revogação | F-MKT-01 | SYS-MKT-04 | EP-08 |
| EP-52 | Aprovação e BudgetGuard | Produto | Snapshot imutável aprovado com hash, invalidação por edição material, teto por campanha e conta, kill switch, ledger | F-MKT-03, F-MKT-07 | SYS-MKT-05, SYS-MKT-07, AT-11, AT-12, AT-13 | EP-50 |
| EP-53 | Executor de campanhas Meta | Produto | Adapter tipado `create_paused`, `activate`, `pause`, idempotente, `provider_rejected` | F-MKT-08 | SYS-MKT-06 | EP-51, EP-52 |
| EP-54 | Insights e atribuição | Produto | Sync de gasto e métricas com timestamp, `stale` e `unknown` explícitos, atribuição interna separada da reportada. Substitui `meta-ads-sync` e `meta-ads-analyze` da v0, cuja tela de tráfego é placeholder sem rotina nem token. Meta CAPI opt-in (F-MKT-11), com `event_id` determinístico, depois de JUR-11 (DEC-13) | F-MKT-02, F-MKT-04, F-MKT-09, F-MKT-11 | SYS-MKT-08, SYS-MKT-09, AT-17, Invariante 3 (PRD 0) | EP-51, EP-22, EP-21 |
| EP-55 | Recomendação por capacidade agregada | Produto | Capacidade livre de agenda por serviço e período, sem identificar pacientes, alimentando o planner | F-MKT-10 | SYS-MKT-10 | EP-21, EP-54 |
| EP-44 | Recursos P1 | Produto | Prioridade do lead (F-ATD-15), aniversários (F-AUT-07), pesquisa de satisfação (F-AUT-09), sugestões (F-BAS-03), painel da plataforma (F-OPS-06), copilot (F-ATD-12), reativação (F-AUT-08), alerta de indicador (F-ANL-07). Entra por prioridade, fora do gate de marketing | F-ATD-15, F-AUT-07, F-AUT-09, F-BAS-03, F-OPS-06, F-ATD-12, F-AUT-08, F-ANL-07 | — | EP-30, EP-33, EP-13, EP-22, EP-23 |

Itens P1 sem épico, viram épico quando priorizados: F-ONB-03 (importar do site, DEC-34), F-COB-06 (indicações, VER-36), F-ANL-06 (custo de mensagens), F-OPS-05 (pagamentos no admin), F-CFG-08 (conteúdo com vigência), F-PRV-05 fluxo no console (JUR-17), F-PRV-03 relacionamento e marketing.

## M6 P2

| ID | Épico | Tipo | Descrição | Features | Requisitos | Dependências |
|---|---|---|---|---|---|---|
| EP-60 | Google Ads | Produto | Adapter Google Ads com o mesmo contrato do Meta | F-MKT-12 | PRD 1.2 (P2) | EP-53 |
| EP-61 | Otimização dentro de envelope | Produto | Hipóteses com amostra mínima, ajustes automáticos só dentro de envelope aprovado (nível L3) | F-MKT-13 | SYS-MKT-11, SYS-MKT-12 | EP-52, EP-54 |
| EP-62 | Integrações clínicas e multiunidade | Produto | Adapters de ERP ou prontuário via `CalendarProvider`, multiunidade como produto (gestão de unidades, relatórios por unidade). O mínimo de unidades exigido pela clínica B já está no EP-10 e no EP-21. Sob demanda | F-AGN-11, F-CFG-13 | PRD 1.2, ADR backlog 004 | EP-21 |
| EP-63 | Extração de workers | Base | Separar `worker` em inbound, scheduling e marketing quando métricas de fila ou latência pedirem | — | NFR-10 | EP-06, EP-07 |
| EP-64 | Widget de chat web | Produto | Bundle isolado para sites das clínicas com token de sessão assinado. Sob demanda | F-IAG-13 | PRD 12.1 (`web-widget`) | EP-13 |

## Cobertura do PRD

Requisitos sem épico, para revisar em [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md):

| Requisito | Situação |
|---|---|
| ADR backlog 015 (depósito ou pré-pagamento) | Fora do P0 no próprio PRD. Sem épico |
| NFR-02, NFR-03 (latência de webhook e primeira resposta) | Critério transversal de EP-11 e EP-13, medido por EP-07 |
| AT-10, SYS-CFG-03 | Vão com F-ONB-03 para o P1 |

Toda feature do catálogo tem ao menos um épico na coluna Features, exceto os itens P1 sem épico listados no M5. Ao mudar o catálogo, atualizar esta coluna.
