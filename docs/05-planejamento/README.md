---
id: PLAN-INDEX
kind: doc
title: Planejamento
---

# Planejamento

Índice da pasta. O plano de execução usa a nomenclatura e a hierarquia do Linear (decisão do dono, 18/11/2026), para não precisar de documento de mapeamento.

| Arquivo | Dono de |
|---|---|
| Este arquivo | Hierarquia, árvore de iniciativas, projetos e milestones, convenções, cobertura do PRD, cobertura da observabilidade |
| [`iniciativas/`](iniciativas/) | Uma pasta por iniciativa e, dentro dela, uma pasta por projeto. O `README.md` da iniciativa lista os projetos; o do projeto lista os milestones; cada milestone (`MS-*`) tem o seu arquivo na pasta do projeto |
| [roadmap.md](roadmap.md) | Sequência, gates, critério de pronto e estimativas |
| [riscos.md](riscos.md) | Riscos (`R-*`) |
| [linear.md](linear.md) | Regras de operação do Linear (proposta) |

A plataforma é desenhada do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Os milestones entregam features do [Catálogo de features](../02-requisitos/catalogo-de-features.md); a v0 entra como referência ou lição, nunca como modelo de tela, rota, nome ou schema. Não há migração de dados da v0 ([ADR-0021](../adr/0021-sem-migracao-da-v0.md)).

## Hierarquia

| Nível | O que é | Nome nos outros docs | Onde fica |
|---|---|---|---|
| Iniciativa | Fundação, P0 técnico, Piloto, P0 lançamento, P1, P2, P3 | Fase | Pasta em `iniciativas/`, com `README.md` |
| Projeto | PROJ-0d, PROJ-0, PROJ-1, PROJ-2, PROJ-3a, PROJ-3b, PROJ-4a, PROJ-4b, PROJ-5a a PROJ-5d, PROJ-6, PROJ-7 | — | Pasta `proj-N-<nome>` dentro da iniciativa, com `README.md` (N é o sufixo do `PROJ-*`, com a letra quando houver: `proj-4a` é o PROJ-4a) |
| Milestone | Cada `MS-*` | — | Arquivo `ms-NN-<nome>.md` (NN é o número do `MS-NN`) na pasta do projeto |
| Issue | Tarefa | — | Só no Linear |

Projeto (`PROJ-*`) e milestone (`MS-*`) têm o mesmo nome em todos os docs. Fora desta pasta, a iniciativa também pode ser chamada de fase.

PROJ-3, PROJ-4 e PROJ-5 são rótulos de grupo de projetos: "os projetos do PROJ-4" são PROJ-4a Self-service e PROJ-4b Recursos de lançamento. O PROJ-4 e o PROJ-5 têm um critério de pronto único por grupo, no [roadmap](roadmap.md). O PROJ-3 é a exceção: tem um projeto em cada iniciativa (PROJ-3a em P0 técnico, PROJ-3b em Piloto) e um critério de pronto por projeto, porque o do PROJ-3a fecha o P0 técnico e o do PROJ-3b fecha o PROJ-3 e o Piloto (decisão do dono, 21/11/2026).

## Iniciativas, projetos e milestones

Uma pasta por projeto, com `README.md`. A sequência e o critério de pronto são os do [roadmap](roadmap.md).

| Iniciativa | Projeto | Milestones |
|---|---|---|
| [1. Fundação](iniciativas/1-fundacao/README.md) | [PROJ-0d Design do produto](iniciativas/1-fundacao/proj-0d-design-do-produto/README.md) | MS-90, MS-91, MS-92, MS-93, MS-94, MS-95 |
| [1. Fundação](iniciativas/1-fundacao/README.md) | [PROJ-0 Foundation](iniciativas/1-fundacao/proj-0-foundation/README.md) | MS-00, MS-01, MS-02, MS-03, MS-04, MS-05, MS-06, MS-07, MS-08 |
| [2. P0 técnico](iniciativas/2-p0-tecnico/README.md) | [PROJ-1 Core + agente](iniciativas/2-p0-tecnico/proj-1-core-e-agente/README.md) | MS-10, MS-11, MS-12, MS-13, MS-14, MS-15, MS-16 |
| [2. P0 técnico](iniciativas/2-p0-tecnico/README.md) | [PROJ-2 Agenda + CRM](iniciativas/2-p0-tecnico/proj-2-agenda-e-crm/README.md) | MS-20, MS-21, MS-22, MS-23, MS-24 |
| [2. P0 técnico](iniciativas/2-p0-tecnico/README.md) | [PROJ-3a Console novo](iniciativas/2-p0-tecnico/proj-3a-console-novo/README.md) | MS-30, MS-31, MS-32, MS-33 |
| [3. Piloto](iniciativas/3-piloto/README.md) | [PROJ-3b Piloto](iniciativas/3-piloto/proj-3b-piloto/README.md) | MS-36, MS-38 |
| [4. P0 lançamento](iniciativas/4-p0-lancamento/README.md) | [PROJ-4a Self-service](iniciativas/4-p0-lancamento/proj-4a-self-service/README.md) | MS-40, MS-41, MS-42, MS-43 |
| [4. P0 lançamento](iniciativas/4-p0-lancamento/README.md) | [PROJ-4b Recursos de lançamento](iniciativas/4-p0-lancamento/proj-4b-recursos-de-lancamento/README.md) | MS-44, MS-45, MS-46, MS-47, MS-25, MS-26, MS-39 |
| [5. P1](iniciativas/5-p1/README.md) | [PROJ-5a Campanhas Meta](iniciativas/5-p1/proj-5a-campanhas-meta/README.md) | MS-50, MS-51, MS-52, MS-53, MS-54, MS-55 |
| [5. P1](iniciativas/5-p1/README.md) | [PROJ-5b Pagamento e financeiro](iniciativas/5-p1/proj-5b-pagamento-e-financeiro/README.md) | MS-56, MS-57, MS-96, MS-97 |
| [5. P1](iniciativas/5-p1/README.md) | [PROJ-5c Prontuário](iniciativas/5-p1/proj-5c-prontuario/README.md) | MS-58 |
| [5. P1](iniciativas/5-p1/README.md) | [PROJ-5d Voz](iniciativas/5-p1/proj-5d-voz/README.md) | MS-59 |
| [6. P2](iniciativas/6-p2/README.md) | [PROJ-6 Otimização e integrações](iniciativas/6-p2/proj-6-otimizacao-e-integracoes/README.md) | MS-60, MS-61, MS-62, MS-63, MS-64, MS-65, MS-66 |
| [7. P3](iniciativas/7-p3/README.md) | [PROJ-7 Estúdio de conteúdo](iniciativas/7-p3/proj-7-estudio-de-conteudo/README.md) | MS-70, MS-71, MS-72, MS-73, MS-74, MS-75, MS-76 |

O Linear difere desta árvore em poucos pontos, listados em [linear.md](linear.md#o-que-difere-dos-arquivos).

## Convenções

Campos do arquivo de cada milestone:

| Campo | Significado |
|---|---|
| ID | `MS-xx`. A dezena indica o projeto de origem (MS-0x = PROJ-0, MS-1x = PROJ-1...). MS-9x = PROJ-0d, o projeto de design paralelo ao PROJ-0, numerado à parte para não renumerar os demais. Milestone que muda de projeto mantém o ID e muda de arquivo (MS-25, MS-26 e MS-39 estão no PROJ-4b). A dezena 5x esgotou no MS-59: o MS-96 e o MS-97 são do PROJ-5b |
| Milestone | Nome do milestone |
| Tipo | **Design**: desenho do produto novo antes da construção. **Base**: fundação técnica. **v0 (referência)**: a capacidade existe na v0 e serve de referência para a feature nova ([funcionalidades da v0](../01-estado-atual/funcionalidades-atuais.md); capacidade, não tela). **v0 (referência)\***: deixou de ser usado; os itens `*` do catálogo foram para o P0 lançamento (PROJ-4) (DEC-46, 10/11/2026). **v0 (referência) + Novo**: o texto do milestone separa a parte que vem da v0 da parte nova (nas Entregas, no formato das [seções do milestone](#seções-do-milestone)). A regra vale feature a feature: basta uma feature da linha Features com "Novo" ou "Parcial" na coluna v0 do [catálogo](../02-requisitos/catalogo-de-features.md) para o Tipo ser este; "Parcial" conta como novo (decidido em 25/11/2026). Não há bloqueio de go-live por paridade: bloqueia só o que a clínica piloto precisa para operar (DEC-46). **Legado**: ação na v0, que segue em operação. **Novo**: capacidade que a v0 não tem |
| Features | IDs `F-*` do [catálogo](../02-requisitos/catalogo-de-features.md) que o milestone entrega, no todo ou em parte. No P0 técnico, o comportamento fica no milestone de backend (PROJ-1, PROJ-2) e a tela, no milestone de console do PROJ-3a (MS-30 a MS-33). A partir do Piloto, cada milestone entrega o comportamento e a própria tela |
| Requisitos | IDs do [PRD](../02-requisitos/system-prd.md): `SYS-*` (seção 3), `AT-*` (seção 13.1), `NFR-*` (seção 11). "—" quando o milestone não tem requisito no PRD. Requisito dividido entre milestones leva entre parênteses a parte que o milestone fecha (ex.: `SYS-AUT-01 (jobs duráveis)`, `SYS-AUT-04 (consentimento mínimo)`); o milestone que fecha o aceite completo diz isso na mesma marca. Nos milestones de console do PROJ-3a entram só os requisitos com aceite observável na tela, com "(tela)" quando o aceite também é conferido no backend (decidido em 25/11/2026) |

As dependências não ficam na tabela: estão no frontmatter (abaixo).

### Seções do milestone

Depois da tabela de campos, o arquivo do milestone diz o que se espera dele, nestas seções e nesta ordem (decisão do dono, 23/11/2026). As iniciativas 1 a 4 já seguem o formato. As iniciativas 5 a 7 ainda têm uma seção única "Descrição" e são reescritas no formato uma de cada vez, antes de a iniciativa começar; nessa reescrita, as atribuições escritas como frase na Descrição viram Entregas e Pronto quando (decidido em 25/11/2026).

| Seção | Conteúdo |
|---|---|
| Objetivo | Duas ou três frases: o que passa a existir quando o milestone termina, para quem e por que ele vem neste ponto do plano |
| Entregas | Lista. Cada item é uma entrega concreta, que dá para conferir (um módulo, uma tabela, uma tela, um job, um documento aprovado, um runbook), com o link para o doc dono do detalhe e o ID da decisão ou pendência que a define. O item resume e aponta; não copia o doc dono |
| Pronto quando | Lista de condições observáveis que mostram que o milestone terminou: um teste que passa (`AT-*`), uma medida (`NFR-*`), uma demonstração, uma aprovação. Detalha a parte do milestone no critério de pronto do projeto, que continua com dono no [roadmap](roadmap.md); em divergência, vale o roadmap. Pedido ou submissão a terceiro que está no critério do projeto não entra no "Pronto quando" de nenhum milestone: fica no projeto, sem milestone (campo `resolves`, em [Frontmatter](#frontmatter)) |
| Fora do escopo | O que alguém poderia esperar deste milestone e não está nele, com o milestone ou a fase que entrega. "—" quando não há |

Tudo o que as seções afirmam vem de um doc dono (PRD, catálogo, arquitetura, infra, roadmap, ADR, pendências). O milestone não cria requisito nem decisão: o que falta definir vira pendência em [`docs/pendencias/`](../pendencias/README.md).

### Frontmatter

Todo arquivo desta pasta abre com um bloco YAML. O código identificador, o status e as dependências têm dono aqui; o texto do arquivo não os repete.

| Campo | Em | Significado |
|---|---|---|
| `id` | todos | Código estável. Milestone: `MS-NN`. Projeto: `PROJ-0d`, `PROJ-0`, `PROJ-1`, `PROJ-2`, `PROJ-3a`, `PROJ-3b`, `PROJ-4a`, `PROJ-4b`, `PROJ-5a` a `PROJ-5d`, `PROJ-6`, `PROJ-7` (a letra é a da pasta; no Linear o nome do projeto leva o código completo, com a letra, ver [linear.md](linear.md#nomes-no-linear)). Iniciativa: `INI-1` a `INI-7`, na ordem das pastas. Docs da raiz: `PLAN-INDEX`, `PLAN-ROADMAP`, `PLAN-RISCOS`, `PLAN-LINEAR` |
| `kind` | todos | `milestone`, `project`, `initiative` ou `doc` |
| `title` | todos | Título, sem o código |
| `status` | milestone, projeto, iniciativa | Situação do item: `proposed`, `planned`, `in_progress`, `completed` ou `canceled` (valores e regras em [Status](#status)). Item em proposta leva no comentário a decisão que o libera (`status: proposed  # DEC-55`); milestone criado só com cliente pedindo leva `# sob demanda` |
| `project`, `initiative` | milestone, projeto | Onde o item fica na árvore |
| `milestones`, `projects` | projeto, iniciativa | Filhos, na ordem da tabela do README |
| `depends_on` | milestone, projeto, iniciativa | Itens do plano (`MS-*`, `PROJ-*`, `INI-*`) que precisam estar prontos antes. Ressalva de escopo vai como comentário YAML (`- MS-94  # identidade`). Lista vazia: `[]` |
| `soft_depends_on` | milestone | Dependência que não bloqueia o início (só aparece quando existe) |
| `blocked_by` | milestone, projeto | Pendências em aberto (`DEC-*`, `ACE-*`, `JUR-*`, `VER-*`, `VAL-*`) que precisam estar resolvidas para o item ficar pronto, com comentário curto do que travam. Vai no nível mais específico: no milestone quando dá para atribuir; no projeto só o que trava o projeto inteiro. Grupos (`PROJ-3`, `PROJ-4`, `PROJ-5`) não recebem o campo. É o dono de "o que esta pendência trava": a coluna Bloqueia das [pendências](../pendencias/README.md) não repete item do plano. O status continua com dono em pendências; ao resolver uma pendência, tire o ID daqui. Lista vazia: `[]` |
| `resolves` | milestone, projeto | Pendências em aberto que o próprio item responde, porque o trabalho dele produz a resposta (discovery, protótipo, spike, teste, medição). Ex.: o MS-90 responde a VER-10, que trava o MS-92. Escolha de ferramenta feita pelo próprio milestone também é `resolves` (ex.: VAL-11 no MS-30) (decidido em 25/11/2026). Uma pendência fica no `blocked_by` ou no `resolves` de um item, nunca nos dois; quem responde vem antes de quem ela trava. Decisão do dono, aceite e jurídico em geral não têm `resolves`. Pedido ou submissão a terceiro (Meta, Google) não é `resolves`, porque a resposta vem de fora: o pedido fica no critério de pronto do roadmap, no projeto e sem milestone (ex.: [ações externas do PROJ-1](iniciativas/2-p0-tecnico/proj-1-core-e-agente/README.md#critério-de-pronto-sem-milestone)), e a pendência fica só no `blocked_by` de quem espera a resposta. Pendência resolvida em etapas ou partes (ex.: VAL-53, VAL-54, JUR-15) mantém o ID: fica no `resolves` de cada item que mede ou produz uma etapa, com a etapa no comentário, e no `blocked_by` só de quem espera uma etapa ou parte fechada antes dele, também com ela no comentário; a regra "quem responde vem antes" vale por etapa. Ela passa para o arquivo de resolvidas do tipo ([pendências](../pendencias/README.md), `resolvidas/<tipo>.md`) na última etapa, e a coluna Status registra as etapas fechadas (decidido em 25/11/2026). Só aparece quando existe |

O projeto e a iniciativa repetem no frontmatter só os IDs. As condições externas sem ID (contas, acessos, aprovações de terceiros, disponibilidade de pessoas, tração comercial) e o contexto ficam nas linhas "Dependências" do [roadmap](roadmap.md), que não citam itens do plano nem pendências e apontam para o frontmatter do projeto.

O critério do P0 técnico está nas [premissas do roadmap](roadmap.md#premissas-do-plano).

### Status

O campo `status` é o dono da situação de cada iniciativa, projeto e milestone (decisão do dono, 06/12/2026). O status das issues fica só no Linear; o das pendências, em [`docs/pendencias/`](../pendencias/README.md).

| Valor | Significado |
|---|---|
| `proposed` | Proposta: o item só entra no plano se a decisão citada no comentário o liberar. Não é criado no Linear ([milestones em proposta](linear.md#milestones-em-proposta)) |
| `planned` | No plano, ainda não começou |
| `in_progress` | Em execução |
| `completed` | Pronto. Milestone: o "Pronto quando" está cumprido. Projeto: o critério de pronto do [roadmap](roadmap.md) está cumprido. Iniciativa: todos os projetos estão `completed` ou `canceled` |
| `canceled` | Saiu do plano. O arquivo e o ID ficam |

- O status muda primeiro aqui e depois no Linear ([status no Linear](linear.md#status)).
- `proposed` vira `planned` quando a decisão libera o item, ou `canceled` quando não libera. O comentário sai junto.
- Iniciativa e projeto passam a `in_progress` quando o primeiro filho passa.
- Iniciativa e projeto não ficam `completed` com filho `planned` ou `in_progress`.
- O MS-00 não conta para o status do PROJ-0 nem da Fundação: está fora do critério de pronto do PROJ-0 ([roadmap](roadmap.md#proj-0-foundation)) e, no Linear, fica em `Operação e legado` ([linear.md](linear.md#ms-00-no-projeto-permanente)).

## Cobertura do PRD

Requisitos sem milestone:

| Requisito | Situação |
|---|---|
| NFR-15, parte dos contract tests dos providers | Critério transversal (atribuído na revisão de 24/11/2026): cada milestone que entrega um adapter de provider entrega também as fixtures versionadas e o teste de contrato dele ([integrações](../03-arquitetura/integracoes.md#regras-comuns), [PRD 13.2](../02-requisitos/system-prd/13-testes-de-aceitacao.md#132-qualidade-de-integrações)). Nas iniciativas 1 a 3: MS-04 (e-mail), MS-11 (WhatsApp), MS-13 (LLM) e MS-20 (Google Calendar). Na iniciativa 4: MS-41 (webhook e conexão do modo `tech_provider`), MS-42 (Asaas), MS-45 (Autentique), MS-25 (Meta Conversions API), MS-47 (Google Cloud TTS; proposta) e as extensões do adapter do WhatsApp no MS-26 (template com botões e resposta ao botão) e no MS-46 (documento e template com cabeçalho de documento). Nos milestones das iniciativas 5 a 7 vale a mesma regra. Os testes rodam no check de `pytest` do MS-03, que fica com a parte de rollback do NFR-15 |
| SYS-CFG-03 (importar do site como rascunho) | Fora: a importação do site saiu (DEC-34, 10/11/2026; F-ONB-03). Sem milestone. O AT-10 virou injeção em mensagem ou mídia do paciente e está no MS-16 |
| SYS-ANL-03 (simulador financeiro) | Retirado: simulador sem dado real fica fora (DEC-54, 10/11/2026; F-ANL-08). Sem milestone |

Toda feature do catálogo tem ao menos um milestone no campo Features. Ao mudar o catálogo, atualizar este campo.

## Cobertura da observabilidade

Qual milestone entrega cada métrica, dashboard, SLO e alerta de [observabilidade.md](../04-infra/observabilidade.md) (atribuído na revisão de 24/11/2026). Condições, limiares, severidades e runbooks continuam lá. Esta seção é a dona da divisão entre milestones; as Entregas de cada milestone resumem a sua parte e apontam para cá.

1. **Plataforma, no MS-07.** O pipeline (traces, logs, métricas, `modules/monitoring`, rotas por severidade) e todo sinal cuja fonte já existe no fim do PROJ-0: métricas nativas do GCP, `outbox`, `scheduled_jobs`, `cron_runs`, Postgres, Load Balancer, Identity Platform e tenancy.
2. **Domínio, no milestone que entrega o módulo.** Ele emite as métricas do seu grupo (as de estado entram na consulta do `outbox-sweep`), cria a alert policy e o dashboard do domínio em `modules/monitoring` e confere em staging que a policy recebe a métrica.
3. **Exceção já escrita.** Alertas que o MS-07 já listava pelo nome e que leem métrica de módulo posterior ("Agente silencioso", "Erro no handler de webhook", "Template sem sync", "Custo de LLM da plataforma") e os SLOs do NFR-02 e do NFR-03: o MS-07 declara a policy ou o SLO, com o metric descriptor da métrica (decidido em 25/11/2026; VAL-67); o milestone do módulo emite a métrica. O disparo do "Agente silencioso" (NFR-16) é demonstrado no MS-13. A métrica `invite_suspicious_total` é de tenancy, mas nasce no MS-43 e não no MS-07: o critério depende da DEC-36, e o abuso de convite só aparece com o cadastro aberto (confirmado pelo dono em 25/11/2026).
4. **Produção, no MS-38.** Aplica em prod as policies do P0 técnico, confere o canal da severidade e o runbook de cada uma, ativa as que só valem em prod e monta o dashboard "Por clínica". A primeira prova do paging, em staging, é do MS-07; o MS-38 faz o teste mensal e confere o paging em prod (decidido em 25/11/2026). A recalibração dos limiares depois de 30 dias de produção fica fora dos milestones.

| Milestone | Dashboards | SLOs | Alertas | Métricas (grupo em observabilidade.md) |
|---|---|---|---|---|
| MS-07 | Visão geral, Filas, Banco | Disponibilidade api/console (NFR-01), Entrega de lembretes, Disponibilidade do ingress (proposta, ACE-42); declara Ack de webhook (NFR-02) e Primeira resposta (NFR-03) | Aceitos: Agente silencioso (policy), Backlog do outbox, Sweeper parado, Dead letter, Task perdida, Lembretes atrasados, 5xx da api/web, Latência da api, Uptime, Burn rate do SLO, Cloud SQL, Orçamento GCP, Tentativa cross-tenant, Duplicidade detectada (parte de log). Propostas (ACE-33, ACE-37, ACE-42, ACE-43): Monitor externo sem ping, Banco fora, Failover do Cloud SQL, Cron sem sucesso, Cron com falha, Fila acumulando, Event loop travado, 5xx do webhooks, Erro no handler de webhook, Borda bloqueando webhooks, Borda limitando o console, PII em log, Custo de LLM da plataforma, Template sem sync, Erro ao assinar URL de mídia, Slots da api, Identity Platform com erro, Cloud SQL: I/O, Banco travado, Transação longa de operação, Banco inchando | Crons, Filas, Worker, Banco, Identidade; do grupo Tenancy, `cross_tenant_denied_total` e `rbac_denied_total` |
| MS-10 | — | — | Configuração ilegível (proposta, ACE-38) | `config_schema_version_unknown_total` (proposta, ACE-38) |
| MS-11 | Mensageria; Inbound e agente (painéis de inbound) | SLI do NFR-02 (`webhook_ack_latency_ms`) | Canal silencioso, Webhook rejeitado, Falha de envio WhatsApp, Número WhatsApp em risco (proposta, ACE-34), WhatsApp desconectado (decidido em 25/11/2026) | Inbound (menos `inbound_pending_oldest_age_s`), Mensageria (menos `opt_out_total`), `channel_connection_broken` |
| MS-12 | — | — | — | `opt_out_total` |
| MS-13 | Inbound e agente (painéis do agente e custo do dia por tenant) | SLI do NFR-03 | Erro de LLM, Clínica no limite de turnos, Custo de LLM, Agente em loop; LLM no secundário (proposta, ACE-41); Cota de LLM perto do teto (proposta, ACE-34); demonstração do Agente silencioso | Agente (`agent_llm_fallback_total` e `agent_llm_degraded_total`: proposta, ACE-41), LLM (proposta, ACE-34), `inbound_pending_oldest_age_s` |
| MS-16 | — | — | Limiar do Custo de LLM da plataforma (proposta, ACE-42) | — |
| MS-20 | — | — | Agenda desconectada, Sync de agenda atrasado, Erro do Google Calendar | `calendar_sync_lag_s`, `calendar_provider_error_total`, `calendar_connection_broken` |
| MS-21 | Agenda | Consistência agenda × provider (ACE-24) | Reserva ambígua, Reserva presa | `appointment_status_total`, `appointment_slot_conflict_total`, `appointments_needs_reconciliation`, `appointments_pending_provider_oldest_age_s` |
| MS-24 | Inbound e agente (painel de custo por agendamento) | — | — | `agent_llm_cost_per_booking_usd` (parcela de LLM do custo por agendamento, NFR-12; decidido em 25/11/2026) |
| MS-31 | — | — | — | Realtime (ACE-40) |
| MS-38 | Por clínica | — | Export do banco ausente (proposta, ACE-39); aplicação e revisão em prod dos alertas do P0 técnico | Backup (`db_export_last_success_age_s`, gravada pelo job `db-export` do MS-02) |
| MS-42 | — | — | Pagamento ou termo sem webhook (proposta, ACE-36), Duplicidade detectada (parte de uso) | Billing, Pagamentos e termo, `message_cost_per_booking` (parcela de mensagens do custo por agendamento, NFR-12) |
| MS-43 | — | — | — | `invite_suspicious_total` (critério na DEC-36) |
| MS-45 | — | — | — | Série `provider=autentique` de `webhook_unresolved_total` |
| MS-47 | — | — | Provider de voz com erro (parte de TTS), Custo de voz fora do normal (propostas) | Voz (`tts_*`, `voice_cost_micros_total`) |
| MS-51 a MS-54 | — | — | Gasto de anúncios (MS-54) | Marketing: `ad_account_disconnected` (MS-51), `ads_approval_expired_total` e `ads_cap_threshold_reached_total` (MS-52), `ads_publish_failure_total` (MS-53), `ads_spend_sync_lag_s` (MS-54) |
| MS-59 | — | — | Provider de voz com erro (parte de ligações), Ligações não atendidas pelo agente acima do normal, Calling restrito pela Meta, Clone não apagado no provider (propostas) | Voz (`call_*`) |

Os dados da saúde operacional (F-OPS-07) seguem a mesma regra: filas, DLQ e crons no MS-07 (o mecanismo de DLQ e replay é do MS-06); agente silencioso no MS-13 (policy no MS-07); conexões quebradas no MS-11 (WhatsApp) e no MS-20 (agenda); reconciliações abertas no MS-21; templates presos e WABA sem forma de pagamento (`CHANNEL_BILLING_MISSING`) no MS-11. A tela é do MS-33.
