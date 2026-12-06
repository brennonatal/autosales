---
id: MS-07
kind: milestone
title: Observabilidade base
status: planned
project: PROJ-0
initiative: INI-1
depends_on:
  - MS-02
  - MS-03
soft_depends_on:
  - MS-06  # só os alertas de fila e cron, as métricas de banco lidas pelo outbox-sweep, o ping do outbox-sweep e o trace pelo outbox
  - MS-04  # só o alerta de Identity Platform e a métrica rbac_denied_total
  - MS-05  # só cross_tenant_denied_total e as métricas de banco lidas por db_health_stats()
blocked_by:
  - DEC-71  # ferramenta de paging e monitor externo
  - ACE-33  # alertas por idade de task e lag
  - ACE-37  # alertas de banco e I/O
  - ACE-42  # pacote de alertas, SLO e traces
  - ACE-43  # alertas de erro do Identity Platform e de 429 do Cloud Armor no console
  - VER-72  # métrica 403/429 do Cloud Armor
resolves:
  - VAL-67  # policy e SLO sobre métrica sem série (spike no Terraform de staging)
---

# MS-07 Observabilidade base

Milestone do projeto [PROJ-0 Foundation](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | F-OPS-07 (sinais de plataforma) |
| Requisitos | NFR-01 (SLO declarado), NFR-11, NFR-12 (canal da métrica), NFR-16 |

## Objetivo

Quando este milestone termina, os serviços da plataforma emitem traces, logs estruturados sem PII, erros e métricas no GCP, e os primeiros alertas avisam a equipe quando o outbox acumula ou quando o agente deixa uma mensagem sem resposta. Serve à operação e à engenharia: hoje não há alerta automático de falha do agente, e o silêncio de 24 a 26/10/2026 passou sem aviso ([observabilidade.md](../../../../04-infra/observabilidade.md)). Vem no PROJ-0 para que todo módulo construído depois já nasça instrumentado e para que os sinais de plataforma da saúde operacional (F-OPS-07: filas, DLQ e crons) existam antes da tela que os mostra.

O desenho está aceito (ACE-02, 10/11/2026) em [observabilidade.md](../../../../04-infra/observabilidade.md). Os itens marcados como proposta vêm da revisão de infraestrutura de 12/11/2026 ([observabilidade.md](../../../../04-infra/observabilidade.md#alertas)) e dependem das pendências do campo `blocked_by`.

## Entregas

Base (aceita, ACE-02):

- Traces com OpenTelemetry. SDK em Python e Node enviando ao Cloud Trace, com instrumentação automática de FastAPI, cliente HTTP, driver do Postgres e Next.js. O trace atravessa as filas pelo `traceparent` no header da task. Os spans só levam os atributos permitidos, entre eles `tenant_hash`, `event_id` e `correlation_id` (NFR-11), e nunca texto de mensagem, prompt, telefone, nome ou token. Detalhe em [Traces](../../../../04-infra/observabilidade.md#traces).
- Logs sem PII. Uma linha JSON por evento no Cloud Logging, com os campos obrigatórios (`severity`, `message`, `event`, `service`, `correlation_id`, `trace`) e `tenant_hash` quando houver tenant. O logger passa por um filtro de redação, com teste unitário que garante que ele roda em todos os loggers. Detalhe em [Logs](../../../../04-infra/observabilidade.md#logs) e em [segurança](../../../../03-arquitetura/seguranca-e-lgpd.md#logs-sem-pii).
- `tenant_hash`. O tenant aparece em traces, logs e métricas só como HMAC do `tenant_id` ([Traces](../../../../04-infra/observabilidade.md#traces), [Métricas](../../../../04-infra/observabilidade.md#métricas)). A chave HMAC é o segredo `tenant-hash-key` do Secret Manager, lido por `api`, `webhooks` e `worker` ([Secret Manager](../../../../04-infra/gcp-topologia.md#secret-manager); decidido em 25/11/2026).
- Error Reporting. Erros agrupados a partir dos logs com stack trace ([Componentes](../../../../04-infra/observabilidade.md#componentes)).
- Métricas. Métricas customizadas pelo OpenTelemetry no Cloud Monitoring. As métricas de estado (idades, contagens pendentes, `sweeper_heartbeat`) são calculadas pelo cron `outbox-sweep` a cada minuto e gravadas de forma síncrona, para funcionarem mesmo quando nenhum request chega. Do NFR-12, este milestone entrega só o canal: métrica customizada com `tenant_hash` ([Componentes](../../../../04-infra/observabilidade.md#componentes)). A métrica `agent_llm_cost_usd`, o custo por turno e por conversa e os limites automáticos são do MS-13; a medição de uso e o custo de mensagens, do MS-42 (atribuído na revisão de 24/11/2026). Detalhe em [Métricas](../../../../04-infra/observabilidade.md#métricas).
- Alertas de backlog e de agente silencioso. Alert policies do Cloud Monitoring criadas pelo Terraform (`modules/monitoring`). O alerta "Backlog do outbox" usa `outbox_pending_oldest_age_s`. O alerta "Agente silencioso" (NFR-16) usa `inbound_pending_oldest_age_s` e é o primeiro a existir. Condições e severidades em [Alertas](../../../../04-infra/observabilidade.md#alertas). Se a investigação da VER-48, feita no [MS-00](ms-00-higiene-do-legado.md), achar uma falha que os alertas de agente silencioso e de canal silencioso não pegariam, ela vira aceite novo neste milestone ([verificações](../../../../pendencias/verificacoes.md)).
- Demais alertas de plataforma (atribuído na revisão de 24/11/2026). "Sweeper parado", "Dead letter", "Task perdida", "Lembretes atrasados", "5xx da api/web", "Latência da api", "Uptime" (uptime checks de `web`, `api` e `webhooks`), "Burn rate do SLO", "Cloud SQL" (CPU, disco, conexões), "Orçamento GCP" (níveis aceitos no ACE-24), "Tentativa cross-tenant" e a parte de log de "Duplicidade detectada" (violação de índice único de dedup). Com as métricas dos grupos Filas e Tenancy que eles usam (`outbox_dead_total`, `outbox_enqueued_stale_total`, `scheduled_jobs_overdue_total`, `cross_tenant_denied_total`, `rbac_denied_total`). Condições e severidades em [Alertas](../../../../04-infra/observabilidade.md#alertas). A regra que divide os sinais entre milestones está em [cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade).
- SLOs (atribuído na revisão de 24/11/2026). SLO de disponibilidade api/console (NFR-01) e de entrega de lembretes, e a declaração dos SLOs de ack de webhook (NFR-02) e de primeira resposta (NFR-03), cujo SLI é emitido pelo MS-11 e pelo MS-13 ([SLOs](../../../../04-infra/observabilidade.md#slos)).
- Dashboards "Visão geral", "Filas" e "Banco" (atribuído na revisão de 24/11/2026; [Dashboards](../../../../04-infra/observabilidade.md#dashboards)). Os dashboards de domínio vêm com o milestone do módulo.

Propostas da revisão de infraestrutura de 12/11/2026 ([Alertas](../../../../04-infra/observabilidade.md#alertas)), que só valem depois do aceite:

- Alertas de fila e de event loop (proposta, [ACE-33](../../../../pendencias/aceites.md)). "Fila acumulando", pela idade da task mais antiga de cada fila, e "Event loop travado", pelo lag do event loop do `worker`.
- Métricas de banco (proposta, [ACE-37](../../../../pendencias/aceites.md); atribuído na revisão de 24/11/2026): função `SECURITY DEFINER` `db_health_stats()`, criada aqui e chamada pelo `outbox-sweep`, que dá `pg_xact_oldest_age_s` e `pg_lock_waiting_sessions` por grupo de usuário de banco, sem texto de query ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant), [Métricas](../../../../04-infra/observabilidade.md#métricas)). O `pg_monitor` do dono da função vem do bootstrap dos papéis, no [MS-05](ms-05-tenancy-e-banco.md).
- Alertas de banco (proposta, [ACE-37](../../../../pendencias/aceites.md)). "Banco travado", "Transação longa de operação", "Banco inchando" e "Cloud SQL: I/O" ("Transação longa de operação": atribuído na revisão de 24/11/2026).
- Alertas de cron (proposta, ACE-42). "Cron sem sucesso" e "Cron com falha". A leitura vem da tabela [`cron_runs`](../../../../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#cron_runs-global), criada no MS-06.
- SLO e alertas do ingress de webhooks (proposta, ACE-42). SLO de disponibilidade do ingress ([SLOs](../../../../04-infra/observabilidade.md#slos)) e os alertas "5xx do webhooks", "Erro no handler de webhook" e "Borda bloqueando webhooks". A métrica das respostas 403 e 429 do Cloud Armor está por confirmar ([VER-72](../../../../pendencias/verificacoes.md)).
- Rotas por severidade e paging (proposta, ACE-42). Cada alert policy aponta para o canal da sua severidade. O P1 chega por ligação telefônica, com ack. A ferramenta de paging é a [DEC-71](../../../../pendencias/decisoes.md).
- Monitor externo ao GCP (proposta, ACE-42). O `outbox-sweep` faz um ping por minuto num monitor fora do GCP, que aciona o paging quando o ping para. A ferramenta também é a DEC-71. O valor de `deadman-ping-url` entra aqui, pelo mecanismo do [MS-08](ms-08-segredos-e-credenciais-por-tenant.md) (decidido em 25/11/2026).
- Regras e alerta contra PII em log (proposta, ACE-42). Texto de exceção tratado como dado: engine com `hide_parameters=True`, exceção de banco serializada só por tipo, SQLSTATE e constraint, e o alerta "PII em log" sobre uma métrica baseada em log. Detalhe em [Logs](../../../../04-infra/observabilidade.md#logs).
- Trace contínuo pelo outbox (proposta, ACE-42). O trace segue o da origem pela coluna `outbox.trace_context`, com span links no replay, no reenvio e no debounce. Amostragem de 100% em staging e em prod. Detalhe em [Traces](../../../../04-infra/observabilidade.md#traces).
- Piso de volume nos alertas em % (proposta, ACE-42). Alerta com limiar em % só dispara com um mínimo de falhas e de tentativas na janela.
- Demais alertas do pacote (proposta, [ACE-42](../../../../pendencias/aceites.md)). "Banco fora", "Failover do Cloud SQL", "Template sem sync", "Erro ao assinar URL de mídia" (`signBlob`), "Slots da api" (ocupação de slots da `api`) e "Custo de LLM da plataforma". Também o gasto previsto e a severidade P2 no nível de 100% do "Orçamento GCP" e o `/health` do `webhooks` que testa o caminho do ingress, usado pelo alerta "Uptime" (atribuído na revisão de 24/11/2026).
- Alerta "Identity Platform com erro" (proposta, [ACE-43](../../../../pendencias/aceites.md)). E o alerta "Borda limitando o console" (proposta, ACE-43; só prod), sobre a mesma métrica do Cloud Armor da VER-72; passa a valer quando o MS-38 aplica o Cloud Armor em prod (atribuído na revisão de 24/11/2026).

Os alertas de fila e de cron, as métricas de banco lidas pelo `outbox-sweep`, o ping do `outbox-sweep` e o trace pelo outbox dependem do MS-06 (campo `soft_depends_on`); o alerta de Identity Platform e a métrica `rbac_denied_total` dependem do MS-04, e `cross_tenant_denied_total` e as métricas de banco, do MS-05 (mesmo campo). O resto do milestone não espera por eles.

Alguns alertas listados acima leem métrica de módulo que vem depois (atribuído na revisão de 24/11/2026): "Agente silencioso" (`inbound_pending_oldest_age_s`, emitida pelo MS-13), "Erro no handler de webhook" e "Template sem sync" (`webhook_handler_error_total` e `template_sync_drift_total`, emitidas pelo MS-11) e "Custo de LLM da plataforma" (`agent_llm_cost_usd`, emitida pelo MS-13; limiar fixado pelo MS-16). O MS-07 declara a policy em `modules/monitoring`; o milestone do módulo emite a métrica e confere em staging que a policy a recebe. Para a policy e o SLO existirem antes da primeira série, o Terraform de `modules/monitoring` declara também o metric descriptor de cada métrica customizada que eles leem (`google_monitoring_metric_descriptor`, com tipo, unidade e rótulos da [tabela de métricas](../../../../04-infra/observabilidade.md#métricas)) (decidido em 25/11/2026). Se isso funciona é a VAL-67, respondida por este milestone num spike no Terraform de staging ([validações](../../../../pendencias/validacoes.md)).

## Pronto quando

- A parte do MS-07 no critério de pronto do [PROJ-0 no roadmap](../../../roadmap.md#proj-0-foundation) está cumprida: logs estruturados sem PII, traces no Cloud Trace e alerta de backlog do outbox ativo.
- O teste unitário do filtro de redação passa e garante que o filtro roda em todos os loggers ([Logs](../../../../04-infra/observabilidade.md#logs)).
- Um trace mostra o caminho inteiro de um evento que passa por uma fila, do enfileirador ao `worker`, com `tenant_hash`, event ID e request ID (NFR-11, [PRD 11](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)).
- O alerta de agente silencioso está criado como alert policy, com a condição de [Alertas](../../../../04-infra/observabilidade.md#alertas): inbound elegível sem resposta além do limiar (NFR-16).
- As alert policies de plataforma aceitas (ACE-02) listadas em Entregas estão criadas pelo Terraform em staging, os SLOs aceitos estão declarados e os dashboards "Visão geral", "Filas" e "Banco" existem. As policies que leem métrica de módulo posterior ficam declaradas, com o metric descriptor da métrica, e a VAL-67 está respondida; a métrica e a conferência em staging são do milestone do módulo (atribuído na revisão de 24/11/2026).
- Com o MS-06 pronto e o ACE-37 aceito, `pg_xact_oldest_age_s` e `pg_lock_waiting_sessions` chegam ao Cloud Monitoring separadas pelos grupos `service` e `other`, lidas por `db_health_stats()` (atribuído na revisão de 24/11/2026).
- Se a ACE-42 for aceita: em staging, um alerta P1 sintético segue a rota da severidade até o ack, na ferramenta da DEC-71, e, com o MS-06 pronto, a parada do ping do `outbox-sweep` aciona o paging pelo monitor externo. É a primeira prova do paging; o teste mensal e a conferência em prod são do [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md) (decidido em 25/11/2026).
- As pendências do campo `blocked_by` estão resolvidas (DEC-71, ACE-33, ACE-37, ACE-42, ACE-43, VER-72) e os itens aceitos estão entregues como descritos em [observabilidade.md](../../../../04-infra/observabilidade.md#alertas).

## Fora do escopo

- Tela de saúde operacional (`/admin/health`, F-OPS-07). Este milestone entrega só os sinais de plataforma (filas, DLQ e crons); agente silencioso vem do MS-13, conexões quebradas do MS-11 e do MS-20, reconciliações abertas do MS-21 e templates presos do MS-11 (atribuído na revisão de 24/11/2026); a tela é do [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md).
- Runbooks do PRD 12.3, aplicação e revisão dos alertas em prod, alerta "Export do banco ausente", dashboard "Por clínica", teste mensal do paging do P1 e restore testado: [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md) (alertas em prod, export e dashboard: atribuído na revisão de 24/11/2026).
- Tabela `cron_runs`, coluna `outbox.trace_context`, sweeper, DLQ e replay: [MS-06](ms-06-outbox-filas-e-jobs-agendados.md). O MS-07 só lê e alerta.
- Bucket `autosales-access-logs`, logging do LB, Data Access logs e as flags `log_error_verbosity=terse` e pgAudit do Cloud SQL: [MS-02](ms-02-infra-gcp-com-terraform.md). O `pgaudit.log` por usuário IAM humano (script de onboarding de acesso): [MS-05](ms-05-tenancy-e-banco.md).
- Cumprir o NFR-02 e o NFR-03 (latência de webhook e de primeira resposta). São critério do MS-11 (NFR-02) e do MS-13 (NFR-03); o MS-07 só entrega a medição ([cobertura do PRD](../../../README.md#cobertura-do-prd)).
- Limiar do alerta de custo de LLM da plataforma: fixado no PROJ-1, pelo MS-16 ([Alertas](../../../../04-infra/observabilidade.md#alertas)).
- Métricas de conversa não faturada (`conversation_unbilled_total`, MS-42) e de convite suspeito (`invite_suspicious_total`, MS-43): o critério está em aberto (DEC-36, [Métricas](../../../../04-infra/observabilidade.md#métricas)) (milestones atribuídos na revisão de 24/11/2026).
- Métricas, alertas, SLOs e dashboards de domínio (canal, mensageria, agente, agenda, billing, marketing, voz): no milestone que entrega o módulo ([cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade)). Entre eles, "Canal silencioso" ([MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md)), "Sync de agenda atrasado" ([MS-20](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-20-google-calendar-provider.md)) e "Reserva presa" ([MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md)) (atribuído na revisão de 24/11/2026).
- Custo de LLM por turno, conversa e tenant e limites automáticos (NFR-12): [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md). Medição de uso e custo de mensagens: MS-42, no P0 lançamento. Custo por agendamento: parcela de LLM no [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md) e parcela de mensagens no MS-42 (decidido em 25/11/2026). Aqui o NFR-12 não tem condição de pronto própria (atribuído na revisão de 24/11/2026).
- Recalibração dos limiares: depois de 30 dias de produção ([observabilidade.md](../../../../04-infra/observabilidade.md)).
