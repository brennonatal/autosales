---
id: MS-06
kind: milestone
title: Outbox, filas e jobs agendados
status: planned
project: PROJ-0
initiative: INI-1
depends_on:
  - MS-05
soft_depends_on:
  - MS-03  # teste de pré-deploy, que roda no pipeline de deploy, e demonstrações em staging com Cloud Tasks e Cloud Run reais (entrega pelo Cloud Tasks, tasks.get, claim do token OIDC da VER-73), que usam a imagem publicada pelo pipeline
blocked_by:
  - ACE-33  # mapeamento kind para fila e sweeper
  - ACE-34  # claim_due_jobs e fan-out dos crons
  - ACE-38  # outbox.schema_version e kind desconhecido
  - ACE-42  # cron_runs e outbox.trace_context
  - ACE-43  # handler confere produtor e outbox; policy RESTRICTIVE em outbox.kind
  - VER-73  # claim email do token OIDC
resolves:
  - VAL-61  # como o teste de pré-deploy lê prod
---

# MS-06 Outbox, filas e jobs agendados

Milestone do projeto [PROJ-0 Foundation](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | F-OPS-07 (DLQ e replay, mecanismo) |
| Requisitos | NFR-04, NFR-08, NFR-10 |

## Objetivo

Quando este milestone termina, qualquer módulo consegue pedir um efeito assíncrono com segurança: grava uma linha em `outbox` na mesma transação da mudança de negócio, e a task chega ao `worker` pelo Cloud Tasks pelo menos uma vez, sem duplicar o efeito na reentrega. Também passam a existir o mecanismo de jobs agendados (`scheduled_jobs`), o registro de execução dos crons, a idempotência das mutações HTTP (`Idempotency-Key`), o journal de eventos (`domain_events`) e a limpeza diária das tabelas de alto giro. Vem depois do MS-05, porque as tabelas usam o Alembic, a RLS e os papéis de banco de lá, e antes dos milestones que enfileiram trabalho: o envio do convite do MS-04, o canal WhatsApp, a agenda e as automações.

O mecanismo básico está decidido no [ADR 0008](../../../../adr/0008-filas-outbox-cloud-tasks.md). Boa parte do detalhe abaixo é proposta da revisão de infraestrutura de 12/11/2026 ([backend-e-modulos.md](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas)) e está marcada com o ID do aceite em [pendências](../../../../pendencias/aceites.md).

## Entregas

Outbox e envio ao Cloud Tasks:

- Tabela `outbox`, gravada na transação de negócio, com `status` `pending`, `enqueued`, `done` e `dead`. Colunas e índices no [modelo de dados](../../../../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#outbox). Inclui as colunas propostas `schema_version` (ACE-38) e `trace_context` (ACE-42).
- Policy RESTRICTIVE em `outbox.kind` para o papel `autosales_ingress`: o `webhooks` só insere na `outbox` os `kind` que ele cria ([dados e tenancy](../../../../03-arquitetura/dados-e-tenancy.md#rls)). A lista de kinds é uma constante no código, a mesma da conferência do produtor mais abaixo ([topologia](../../../../04-infra/gcp-topologia.md#cloud-tasks)); o milestone que cria um kind do `webhooks` o acrescenta à lista. Proposta da revisão de infraestrutura de 12/11/2026 (ACE-43); atribuído na revisão de 24/11/2026, vindo do MS-05.
- Enfileiramento depois do commit e antes de responder, em `api`, `webhooks` e `worker`. O nome da task é o hash de `dedup_key` e `enqueue_generation` e serve de dedup de curto prazo; `ALREADY_EXISTS` conta como sucesso ([backend](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas), [limites do Cloud Tasks](../../../../04-infra/gcp-topologia.md#cloud-tasks)). O `webhooks` marca a linha como `enqueued` pela função `mark_outbox_enqueued`, criada aqui, porque o papel `autosales_ingress` só tem `INSERT` na `outbox` ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant); atribuído na revisão de 24/11/2026).
- `create_task` no caminho da request com timeout de 500 ms e sem retry do cliente. Se falhar, a request responde normalmente e a linha fica `pending` para o sweeper (proposta, ACE-33).
- Mapeamento `kind` → fila por classe de latência, conforme a tabela de filas da [topologia](../../../../04-infra/gcp-topologia.md#cloud-tasks) (proposta, ACE-33).
- Dedup permanente do consumidor em `consumer_dedup`, gravada na mesma transação do efeito ([idempotência](../../../../03-arquitetura/backend-e-modulos.md#idempotência), [modelo](../../../../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#consumer_dedup)). É o que atende ao NFR-04: o nome da task nunca é a garantia.
- Tabela `domain_events`, do módulo `core`: journal de eventos selecionados, append-only, com retenção JOURNAL ([modelo](../../../../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#domain_events)). Entra também o caso de uso do `core` que grava um evento na mesma transação da mudança de negócio e o valida contra o registro de schemas (`events.py` de cada módulo). Cada módulo grava os próprios eventos no milestone que os cria. A tabela fica aqui porque é infraestrutura do `core`, como a `outbox`, e alimenta a timeline e o rebuild de projeções do [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md) (decidido em 25/11/2026).
- Teste de pré-deploy do formato em duas fases, nas partes de `outbox` e `domain_events` (proposta, ACE-38; atribuído na revisão de 24/11/2026): o leitor de uma versão antiga de payload só sai quando não resta linha dela em `outbox` (`pending`, `enqueued` ou `dead`) nem evento dela em `domain_events`, e quem confere é um teste de pré-deploy contra prod ([formato em duas fases](../../../../04-infra/ambientes-e-deploy.md#formato-novo-em-duas-fases), item 3). O teste roda no pipeline de deploy do [MS-03](ms-03-ci-cd.md). Onde ele roda e com qual service account e papel de banco está na VAL-61 ([validações](../../../../pendencias/validacoes.md)), respondida aqui. A parte de releases e rascunhos de configuração é do [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md).

Idempotência de mutação HTTP (atribuído na revisão de 24/11/2026):

- Tabela `idempotency_keys`, do módulo `core`, única por `(tenant_id, operation_type, idempotency_key)`, com `request_hash`, estado e resposta ([modelo](../../../../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#idempotency_keys)).
- Mecanismo de `Idempotency-Key` na `api`: a requisição repetida com a mesma chave e o mesmo corpo não repete o efeito e devolve o mesmo resultado, e a mesma chave com corpo diferente responde 409 `IDEMPOTENCY_CONFLICT`; a repetição com a original ainda em `in_progress` responde 409 `IDEMPOTENCY_IN_PROGRESS` com `Retry-After`, e a linha `in_progress` órfã (mais de 60 s) é retomada; a mutação e a marca `completed` ficam na mesma transação (decidido em 25/11/2026) ([idempotência](../../../../03-arquitetura/backend-e-modulos.md#idempotência); [PRD 6](../../../../02-requisitos/system-prd/06-apis-e-tools.md), seções 6.1 e 6.3). Aqui entra só o mecanismo; cada rota crítica o adota no milestone do assunto.

Handler de task no `worker` (`/tasks/{kind}`):

- DLQ na aplicação, porque o Cloud Tasks não tem dead letter nativa: na última tentativa (`X-CloudTasks-TaskRetryCount` contra o `max_attempts` da fila) o handler marca `dead`, registra o erro e responde 2xx. Erro `retryable=false` vira `dead` direto ([backend](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas)).
- `kind` ou `schema_version` desconhecidos respondem 5xx, para a task tentar de novo na revisão nova ([formato em duas fases](../../../../04-infra/ambientes-e-deploy.md#formato-novo-em-duas-fases); proposta, ACE-38).
- Uma camada de retry por tipo de erro: no máximo 1 retry rápido no handler; rate limit com `Retry-After` devolve a linha a `pending` com novo `schedule_at`, jitter e nova geração, e responde 2xx ([integrações](../../../../03-arquitetura/integracoes.md#regras-comuns); proposta, ACE-33).
- Idade máxima por kind: kind preso a um horário confere a idade antes de agir e descarta o que perdeu o sentido ([backend](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas); proposta, ACE-33).
- Conferência do produtor: o `worker` lê o claim `email` do token OIDC e confere por rota quem pode chamar `/cron/*` e cada `/tasks/{kind}`; o handler confere que a linha de `outbox` existe com o `tenant_id` e o `kind` do payload ([topologia](../../../../04-infra/gcp-topologia.md#cloud-tasks); proposta, ACE-43). Depende de o Cloud Run entregar o claim legível (VER-73, em [verificações](../../../../pendencias/verificacoes.md), que traz a alternativa).

Sweeper (`/cron/outbox-sweep`, a cada minuto):

- Reenfileira `pending` com a mesma geração. Para `enqueued` além da janela de retry da fila, incrementa `enqueue_generation` e reenfileira até um teto; acima dele marca `dead` ([cron na topologia](../../../../04-infra/gcp-topologia.md#cloud-scheduler)).
- Perda confirmada por `tasks.get`: `NOT_FOUND` na geração atual reenfileira sem esperar a janela teórica, que fica como teto ([backend](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas); proposta, ACE-33).
- Funções `SECURITY DEFINER` `claim_pending_outbox` e `claim_stale_enqueued`, com `FOR UPDATE SKIP LOCKED`, pelas quais o sweeper lê a `outbox` de todas as clínicas ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant); atribuído na revisão de 24/11/2026). Seguem a convenção de função cross-tenant do [MS-05](ms-05-tenancy-e-banco.md). Se a VAL-04, respondida no MS-05, levar à alternativa registrada nela (`outbox` e `scheduled_jobs` sem RLS, com `GRANT` restrito), vale o que a pendência registrar.

Replay:

- Replay de `dead` por item, com nova geração ([ADR 0008](../../../../adr/0008-filas-outbox-cloud-tasks.md)).
- Replay em lote por `kind`, clínica e intervalo de tempo (proposta, ACE-33).
- As duas funções `SECURITY DEFINER` de escrita estreita pelas quais a `api` faz o replay entre clínicas, inclusive na `outbox` de plataforma: `platform_replay_outbox(ids)` e `platform_replay_outbox_batch(kind, tenant_id, desde, até)`. Elas só passam `dead` a `pending`, com `enqueue_generation` + 1, e o `outbox-sweep` enfileira as linhas na rodada seguinte. O `EXECUTE` é do `autosales_app` ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant), [acesso de plataforma](../../../../03-arquitetura/dados-e-tenancy.md#acesso-de-plataforma)). A rota `/api/v1/admin/*` e a tela são do MS-33 (decidido em 25/11/2026).

Jobs agendados e crons:

- Tabela `scheduled_jobs` ([modelo](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs)) e o cron `/cron/scheduled-jobs-sweep`, que a cada minuto move os vencidos para a outbox. Cancelar um job é um `UPDATE` de status. A tabela é do módulo `messaging_automation` no [modelo de dados](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs); nasce aqui porque tem uso antes das automações do MS-23 (a volta automática do handoff, no [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md)). Este milestone entrega só o mecanismo, sem nenhum `job_kind` de negócio (confirmado na revisão de 24/11/2026). A tabela nasce só com as colunas sem destino futuro (`kind`, `status`, `due_at`, `dedup_key`, `step_id`, `payload`, `attempt_count`, `cancel_reason`, `last_error_code`, `finished_at`), a `UNIQUE (tenant_id, dedup_key)` parcial e o índice `(due_at) WHERE status = 'pending'`. As colunas que apontam para tabelas posteriores entram com a FK no milestone da tabela de destino: `executed_release_id` no MS-10, `conversation_id` e `result_message_id` no MS-12, `contact_id` no MS-14 e `appointment_id` no MS-21. Cada valor do CHECK de `job_kind` entra no milestone que cria o kind ([convenção](../../../../03-arquitetura/modelo-de-dados.md#convenções-deste-schema); decidido em 25/11/2026).
- Função `claim_due_jobs` em duas classes: hora marcada primeiro, lote com teto por rodada e por clínica ([dados e tenancy](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant), regra em [backend](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas); proposta, ACE-34). Atende à parte de jobs agendados do NFR-10. Os tetos do lote entram com os valores iniciais do backend; o recálculo com a duração do envio medida é a VAL-54 (b), medida no [PROJ-4b, sem milestone](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/README.md#critério-de-pronto-sem-milestone), depois dos milestones que geram lote (MS-26, MS-39, MS-44) (decidido em 25/11/2026).
- Crons por clínica em fan-out: o handler do cron só enumera as clínicas e grava uma task por clínica na outbox ([topologia](../../../../04-infra/gcp-topologia.md#cloud-scheduler); proposta, ACE-34). A enumeração é a função `list_tenants_for_job`, criada aqui; o critério de cada job entra com o milestone do cron ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant); atribuído na revisão de 24/11/2026).
- Tabela `cron_runs`: todo handler `/cron/{name}` grava uma linha ao começar e ao terminar e só responde 2xx se terminou ([modelo](../../../../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#cron_runs-global); proposta, ACE-42). A tabela é global e sem RLS. O `autosales_app` tem `SELECT`, `INSERT` e `UPDATE`, sem `DELETE` ([tabelas sem tenant](../../../../03-arquitetura/dados-e-tenancy.md#tabelas-sem-tenant); decidido em 25/11/2026).
- Cron `/cron/dedup-cleanup`, diário, com uma task por clínica na fila `default` (fan-out, proposta, ACE-34): apaga as linhas vencidas das tabelas de alto giro que nascem neste milestone, `outbox`, `consumer_dedup`, `idempotency_keys` e os `scheduled_jobs` terminais, com a retenção proposta para cada tabela ([cron na topologia](../../../../04-infra/gcp-topologia.md#cloud-scheduler), [retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção), [tabelas de alto giro](../../../../03-arquitetura/modelo-de-dados.md#volume-particionamento-e-expurgo)). Antes do fan-out, o handler apaga na própria request as linhas sem tenant, que a RLS esconde das tasks por clínica: `cron_runs` (proposta, ACE-42) e as linhas de `outbox` com `tenant_id` nulo. Usa a função `SECURITY DEFINER` `purge_platform_rows`, criada aqui ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant); decidido em 25/11/2026). Tabela de outro módulo que a retenção manda limpar pelo `dedup-cleanup` entra no cron no milestone que a cria: `provider_event_dedup` e `pending_delivery_status` no [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) e os convites terminais no [MS-04](ms-04-auth-e-rbac.md) (atribuído na revisão de 24/11/2026), `oauth_states` no [MS-20](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-20-google-calendar-provider.md) e `verified_slots` no [MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md) (decidido em 25/11/2026).

Ambiente local e testes (atribuído na revisão de 24/11/2026; [Rodar localmente](../../../../04-infra/monorepo.md#rodar-localmente)):

- Backend local do Cloud Tasks, escolhido por `AUTOSALES_TASKS_BACKEND`: `http` faz POST direto no `worker` local e respeita o `schedule_time`; `inline`, nos testes, executa o handler na mesma transação de teste.
- Substituto local do Cloud Scheduler: um loop no `worker` local chama `/cron/outbox-sweep` e `/cron/scheduled-jobs-sweep` a cada minuto, só com `AUTOSALES_ENV=local`. Nos testes, o cron é chamado direto.
- Guarda de ambiente (decidido em 25/11/2026; [Rodar localmente](../../../../04-infra/monorepo.md#rodar-localmente)): o `worker` confere o token OIDC em toda rota, salvo com `AUTOSALES_ENV=local` e nos testes. Fora do local, a validação de configuração na partida, no `core`, recusa `AUTOSALES_TASKS_BACKEND` diferente de `cloud_tasks` e adapter fake ou emulador escolhido por variável de ambiente (os adapters simulados do Simulador e dos evals, por turno, não entram). O Terraform dos serviços e jobs declara `AUTOSALES_ENV` e `AUTOSALES_TASKS_BACKEND=cloud_tasks`.

Requisitos atendidos, com o texto no [PRD, seção 11](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md): NFR-04 (idempotência), NFR-08 (retries, DLQ e replay controlado) e NFR-10 (lote de jobs agendados com teto por clínica).

## Pronto quando

Detalha a linha do outbox no critério de pronto do [PROJ-0 no roadmap](../../../roadmap.md#proj-0-foundation).

- Um evento gravado na `outbox` chega ao `worker` pelo Cloud Tasks.
- A reentrega da mesma task não duplica o efeito (NFR-04).
- Um evento gravado por um módulo de teste fica em `domain_events` na mesma transação da mudança e some com o rollback dela. Um evento com `event_type` ou `schema_version` fora do registro de schemas é recusado (decidido em 25/11/2026).
- No teste do mecanismo, uma mutação repetida com a mesma `Idempotency-Key` e o mesmo corpo não gera segundo efeito e devolve o mesmo resultado, e a mesma chave com corpo diferente responde 409 `IDEMPOTENCY_CONFLICT` (NFR-04; atribuído na revisão de 24/11/2026). Com a original em andamento, a repetição responde 409 `IDEMPOTENCY_IN_PROGRESS` com `Retry-After`, e uma linha `in_progress` parada há mais de 60 s é retomada pela requisição seguinte sem efeito duplo (decidido em 25/11/2026).
- Uma linha deixada em `pending` é reenfileirada pelo sweeper.
- Uma task que esgota as tentativas termina em `dead`, e o replay a faz rodar de novo com nova geração (NFR-08), pela função `platform_replay_outbox`, chamada como `autosales_app`.
- Um `scheduled_jobs` vencido vira task pela outbox; um job cancelado antes do vencimento não vira.
- Um `create_task` que falha ou passa de 500 ms não derruba a request: ela responde normalmente e a linha fica `pending` até o sweeper (proposta, ACE-33). `ALREADY_EXISTS` conta como sucesso, e a linha enfileirada pelo `webhooks` passa a `enqueued` por `mark_outbox_enqueued`.
- Cada `kind` registrado vai para a fila da sua classe de latência, conforme a tabela de filas da topologia (proposta, ACE-33).
- No teste do mecanismo: uma task com `kind` ou `schema_version` desconhecido recebe 5xx e não vira `dead` (proposta, ACE-38); um erro `retryable=false` vira `dead` direto; um rate limit com `Retry-After` devolve a linha a `pending` com novo `schedule_at` e nova geração; um kind com idade máxima descarta a task vencida sem efeito (propostas, ACE-33).
- Uma linha `enqueued` cuja task sumiu é reenfileirada com nova geração, pelo `tasks.get` com `NOT_FOUND` ou pela janela de retry da fila, e passa a `dead` acima do teto (proposta, ACE-33).
- Uma task de produtor fora da lista da rota responde 403, e uma task sem linha de `outbox` com o `tenant_id` e o `kind` do payload responde 2xx sem efeito (proposta, ACE-43; VER-73).
- O replay em lote reenfileira as linhas `dead` de um `kind`, de uma clínica e de um intervalo, com nova geração em cada uma (proposta, ACE-33), pela função `platform_replay_outbox_batch`, inclusive com linhas de duas clínicas e da `outbox` de plataforma numa chamada só.
- Com jobs de lote de duas clínicas vencidos junto com um job de hora marcada, o `claim_due_jobs` devolve primeiro o de hora marcada e respeita os tetos por rodada e por clínica (proposta, ACE-34).
- Um cron em fan-out grava uma task por clínica devolvida por `list_tenants_for_job`. Todo handler `/cron/*` grava a execução em `cron_runs` e só responde 2xx se terminou (propostas, ACE-34 e ACE-42).
- O sweeper, rodando como `autosales_app`, reenfileira linhas de duas clínicas diferentes pelas funções `claim_pending_outbox` e `claim_stale_enqueued`; nenhum papel tem `BYPASSRLS` (atribuído na revisão de 24/11/2026).
- Um `INSERT` na `outbox` feito como `autosales_ingress` com `kind` fora da lista do `webhooks` falha no banco (proposta, ACE-43; atribuído na revisão de 24/11/2026).
- O `dedup-cleanup` apaga as linhas vencidas de `outbox`, `consumer_dedup`, `idempotency_keys` e `cron_runs` e os `scheduled_jobs` terminais. As linhas sem tenant (`cron_runs` e `outbox` de plataforma) saem na etapa global, por `purge_platform_rows`. Ele não apaga linha dentro da retenção nem `outbox` em `dead` e registra a execução em `cron_runs`. O `autosales_app` não consegue fazer `DELETE` direto em `cron_runs` (atribuído na revisão de 24/11/2026; etapa global decidida em 25/11/2026).
- Na máquina do dev, sem Cloud Tasks nem Cloud Scheduler, um evento gravado na `outbox` chega ao `worker` local e os dois sweeps rodam sozinhos. Os testes rodam sem os dois serviços: o backend `inline` executa o handler e o cron é chamado direto (atribuído na revisão de 24/11/2026).
- Com `AUTOSALES_ENV` diferente de `local`, a aplicação não sobe com `AUTOSALES_TASKS_BACKEND=http` (teste automatizado), e em staging o `worker` recusa chamada sem token OIDC válido (decidido em 25/11/2026).
- Se o ACE-38 for aceito, o teste de pré-deploy barra o deploy que tira o leitor de uma versão enquanto resta linha dela em `outbox` (`pending`, `enqueued` ou `dead`) ou evento dela em `domain_events`, e a VAL-61 está registrada como resolvida em [validações](../../../../pendencias/validacoes.md) (atribuído na revisão de 24/11/2026).
- Os aceites ACE-33, ACE-34, ACE-38, ACE-42 e ACE-43 estão decididos, e a VER-73 está respondida. Se uma proposta for recusada ou a VER-73 não valer, a entrega correspondente segue a alternativa registrada na pendência.

## Fora do escopo

- Criação das filas, dos jobs do Cloud Scheduler e das service accounts invocadoras no Terraform: [MS-02](ms-02-infra-gcp-com-terraform.md).
- Papéis de banco, inclusive o `autosales_ingress`, e a convenção das funções `SECURITY DEFINER`: [MS-05](ms-05-tenancy-e-banco.md).
- Métricas, alertas de fila e de cron, ping do `outbox-sweep` no monitor externo e trace contínuo pelo outbox: [MS-07](ms-07-observabilidade-base.md). Inclui os alertas "Sweeper parado", "Dead letter", "Task perdida" e "Lembretes atrasados", o SLO de entrega de lembretes e o dashboard "Filas" (atribuído na revisão de 24/11/2026).
- Passo do `outbox-sweep` que acorda turnos do agente estacionados e a função `claim_waiting_turns` (proposta, ACE-34, item 1): [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md), junto com o turno estacionado (atribuído na revisão de 24/11/2026). Função `db_health_stats()` e as métricas de banco lidas pelo `outbox-sweep`: MS-07.
- Handlers de negócio de cada `kind` e de cada cron: entram com o milestone do assunto, que depende deste. A lista de filas e crons tem dono na [topologia](../../../../04-infra/gcp-topologia.md#cloud-tasks). Os crons `outbox-sweep`, `scheduled-jobs-sweep` e `dedup-cleanup` estão nas Entregas acima; o milestone que entrega cada um dos outros (índice atribuído na revisão de 24/11/2026; em divergência, vale o milestone citado):
  - Crons do P0 técnico e do Piloto: `templates-sync` no [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md); `calendar-watch-renew` no [MS-20](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-20-google-calendar-provider.md); `calendar-reconcile` no [MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md); `projections-rebuild` no [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md); `unanswered-sweep` no [MS-23](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md) (DEC-74, 25/11/2026); `retention-purge` em modo relatório e o uso do `db-export` no [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md) (o job e o cron do `db-export` são do [MS-02](ms-02-infra-gcp-com-terraform.md)).
  - Crons de fases posteriores: `automation-planner` no [MS-39](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-39-recursos-da-v0-fora-do-prd.md); `billing-reconcile` no [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md); `ads-sync` no [MS-54](../../5-p1/proj-5a-campanhas-meta/ms-54-insights-e-atribuicao.md); `voice-orphan-sweep` no [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md); `content-insights-sync` no [MS-74](../../7-p3/proj-7-estudio-de-conteudo/ms-74-posts-organicos.md).
  - Kinds do P0 técnico: `invitation-send` no [MS-04](ms-04-auth-e-rbac.md); `inbound-process` no [MS-12](../../2-p0-tecnico/proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md) (handler; o MS-11 enfileira a task pelo `webhooks` e entrega o caso de uso da janela de 24h); `delivery-status`, `message-send` e `message-send-bulk` no MS-11; `media-prepare` no MS-11 (download e `media_objects`), no MS-12 (ligação à mensagem; decidido em 25/11/2026) e no [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md) (transcrição e descrição); `agent-turn` no MS-12 (agendamento da task) e no MS-13 (turno); job `handoff_auto_return` no MS-13; mutações e sync de agenda no MS-20 e no MS-21; jobs de automação no [MS-23](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md); consumidor de `subscription.status_changed` e `channel_account.connected` (estado do tenant) no [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md); projeções no MS-24.
  - Kind do Piloto: `contact-anonymize` no [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md) (decidido em 25/11/2026).
  - Kinds e jobs de fases posteriores entram com o milestone da feature.
- Rotas `/api/v1/admin/*` que chamam as funções de replay e tela de filas e DLQ com replay no admin (F-OPS-07): [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md).
- Filas `marketing` (P1), `call-tools` (PROJ-5), `content` e `content-render` (P3): ver a [tabela de filas](../../../../04-infra/gcp-topologia.md#cloud-tasks).
- Teste de pré-deploy sobre releases e rascunhos de configuração em versão antiga: [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md). O pipeline que executa o teste: [MS-03](ms-03-ci-cd.md).
- Rotas que usam a `Idempotency-Key`: entram com o milestone do assunto, por exemplo o agendamento pelo console no [MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md) (SYS-SCH-04). A geração da chave no cliente do console é do [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md). A idempotência por ação de agenda (`appointment_intents`) é do MS-21, e a do turno (`agent_turns.trigger_key`), do [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md).
