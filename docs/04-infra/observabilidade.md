# Observabilidade

Telemetria, dashboards, alertas, SLOs e runbooks da plataforma no GCP. **Aceito** (ACE-02, 10/11/2026); limiares iniciais a recalibrar após 30 dias de produção. Base: PRD seções 11, 12.2 e 12.3 ([system-prd.md](../02-requisitos/system-prd.md)).

Qual milestone entrega cada métrica, dashboard, SLO e alerta está em [cobertura da observabilidade](../05-planejamento/README.md#cobertura-da-observabilidade) (atribuído na revisão de 24/11/2026).

Hoje não há alerta automático de falha do agente. Houve silêncio do agente de 24 a 26/10/2026, com causa não identificada na fonte e sem alerta automático ([operacao-e-licoes.md](../01-estado-atual/operacao-e-licoes.md)). O alerta de agente silencioso é o primeiro a existir.

## Componentes

| Necessidade | Ferramenta |
|---|---|
| Traces | OpenTelemetry SDK (Python e Node) → Cloud Trace |
| Logs | JSON em stdout → Cloud Logging. Sink `_Default` redirecionado para o bucket regional `autosales-logs` em `southamerica-east1`, com filtro de exclusão igual ao do sink de acesso (proposta, ACE-42), para que IP, Data Access logs e pgAudit não fiquem também no bucket de acesso amplo; `_Required` fica em `global` ([gcp-topologia.md](gcp-topologia.md#região)) |
| Métricas | Métricas nativas do GCP + métricas customizadas via OpenTelemetry → Cloud Monitoring |
| Erros | Error Reporting, a partir dos logs com stack trace |
| Alertas | Cloud Monitoring alert policies, criadas pelo Terraform (`modules/monitoring`). O Terraform declara também o metric descriptor das métricas customizadas que as policies e os SLOs leem, para a policy existir antes da primeira série (decidido em 25/11/2026; validação na VAL-67) |
| Disponibilidade externa | Uptime checks do Cloud Monitoring |
| Custo de LLM | Métrica própria por tenant (`agent_llm_cost_usd`). O custo por conversa sai da soma de `agent_turns.cost_micros` da conversa (e, com a proposta do ACE-45, de `media_objects.cost_micros` das mensagens dela), em consulta ou painel, sem rótulo de conversa na métrica (NFR-12; decidido em 25/11/2026); custo por agendamento em [Custo por agendamento](#custo-por-agendamento-nfr-12) |

## Traces

- Instrumentação automática: FastAPI, cliente HTTP (`httpx`), driver do Postgres, Next.js.
- O trace atravessa filas: o enfileirador grava `traceparent` no header da task; o `worker` continua o mesmo trace. Um turno do agente aparece como um trace só, do webhook ao envio.
- Quando o enfileiramento não é inline (proposta da revisão de infraestrutura de 12/11/2026, ACE-42): a linha do `outbox` guarda o `traceparent` da transação de origem em `trace_context`. O `outbox-sweep` usa esse valor no header da task, então o trace segue o da origem mesmo quando o `create_task` inline falhou. O replay de `dead` e o reenvio com `enqueue_generation + 1` abrem trace novo com span link para `trace_context`. Job de `scheduled_jobs` começa o trace no cron que o move para o `outbox`. No [debounce](../03-arquitetura/agent-runtime.md#debounce-de-mensagens), o turno adiciona span links para o `trace_context` das linhas `agent-turn` das outras mensagens do lote.
- Atributos permitidos: `tenant_hash` (HMAC do `tenant_id`, com a chave `tenant-hash-key`, [Secret Manager](gcp-topologia.md#secret-manager)), `conversation_id`, `event_id`, `correlation_id`, `task_name`, `provider`, `model`, `policy_version`, contagem de tokens.
- Proibido em span: texto de mensagem, prompt, resposta do modelo, telefone, nome, e-mail, tokens, payload de webhook.
- Amostragem: 100% em staging e em prod. A amostragem por cabeça do SDK decide no início do trace, antes de saber se haverá erro, então "10% mais todos os erros" exige tail sampling num OpenTelemetry Collector, que não está na topologia. Reduzir só quando o custo do Trace passar do free tier, e então com Collector (`tail_sampling`) ou aceitando perder traces de erro (proposta, ACE-42).

Conteúdo de conversa e decisões do agente para auditoria (SYS-AI-07) ficam no banco, com retenção própria, e não na telemetria ([agent-runtime.md](../03-arquitetura/agent-runtime.md)).

## Logs

Formato: uma linha JSON por evento, campos que o Cloud Logging entende (`severity`, `message`, `logging.googleapis.com/trace`).

| Campo | Obrigatório | Exemplo |
|---|---|---|
| `severity` | sim | `INFO` |
| `message` | sim | `inbound message persisted` |
| `event` | sim | `channel.inbound.persisted` |
| `service` | sim | `webhooks` |
| `tenant_hash` | quando houver tenant | `t_9f2c...` |
| `correlation_id` | sim | `req_01J...` |
| `trace` | sim | gerado pelo SDK |
| `error_code` | em erro | `PROVIDER_TIMEOUT` |

Regras sem PII:

- O logger passa por um filtro de redação que remove chaves conhecidas (`phone`, `wa_id`, `text`, `body`, `email`, `name`, `access_token`, `authorization`) e padrões de telefone e e-mail. Um teste unitário garante que o filtro roda em todos os loggers.
- Não logar corpo de request ou response. Não colocar PII em query string, porque o Cloud Run registra a URL em todo request log.
- Cloud SQL com `log_parameter_max_length=0` e `log_parameter_max_length_on_error=0`. Sem isso, o PostgreSQL 16 grava os valores de bind (telefone, nome, texto) junto com a query lenta ou com erro. Análise de queries lentas pelo Query Insights, que normaliza a consulta ([gcp-topologia.md](gcp-topologia.md#cloud-sql)).
- Texto de exceção também é dado (proposta da revisão de infraestrutura de 12/11/2026, ACE-42). O filtro por chave não alcança a string livre da mensagem nem o stack trace, que vão para o Error Reporting. Por padrão, o `str()` de erro do SQLAlchemy traz `[parameters: ...]` com os valores do INSERT; o `DETAIL` do Postgres traz a linha que falhou (`Failing row contains (...)`, `Key (...)=(...)`); e o `ValidationError` do Pydantic traz `input_value`. Regras:
  - Engine criada com `create_async_engine(..., hide_parameters=True)`, com teste que falha se faltar.
  - Cloud SQL com `log_error_verbosity=terse`, que tira `DETAIL` e `HINT` do log do servidor ([gcp-topologia.md](gcp-topologia.md#cloud-sql)).
  - O handler de log serializa exceção de banco só por tipo, SQLSTATE e nome da constraint, nunca `str(e)`. Erro do Pydantic vai só com `loc` e `type` (`errors(include_input=False)`). O alerta "Duplicidade detectada" usa esse nome de constraint.
  - O teste unitário do filtro inclui `IntegrityError`, `NotNullViolation` e `ValidationError` reais com texto de paciente.
  - Uma métrica baseada em log conta linhas com `Failing row contains` ou `parameters:` (alerta "PII em log").
- Logs de auditoria de negócio (`audit_logs`) ficam no Postgres, não no Cloud Logging.
- Auditoria de acesso a segredo e ao banco (proposta da revisão de infraestrutura de 12/11/2026, ACE-43): os Data Access audit logs do KMS e do Secret Manager (quem decifrou credencial de qual tenant, quem leu chave da plataforma) e os registros do pgAudit (queries de pessoas no Cloud SQL Studio ou pelo proxy) vão, por filtro de `logName`, para o bucket de acesso restrito `autosales-access-logs`, não para `autosales-logs`. O pgAudit do Cloud SQL sai como Data Access audit log de `cloudsql.googleapis.com`, por isso o `DATA_READ` também é ligado nesse serviço ([gcp-topologia.md](gcp-topologia.md#cloud-kms); destino a confirmar no VER-73). O texto da query humana pode trazer PII. Retenção da do bucket; prazo final no JUR-12. É a trilha do runbook R6 e de uma notificação à ANPD ([gcp-topologia.md](gcp-topologia.md#cloud-kms)).
- Retenção do Cloud Logging: 30 dias (padrão) para logs de aplicação. Sem export para BigQuery até haver necessidade.
- Registros de acesso à aplicação (proposta da revisão de infraestrutura de 12/11/2026, ACE-42): o Marco Civil da Internet (Lei 12.965/2014, art. 15) obriga o provedor de aplicação a guardar IP, data e hora de acesso por 6 meses, e investigar um incidente LGPD descoberto semanas depois precisa dos request logs. Um sink separado grava no bucket de logs `autosales-access-logs` (`southamerica-east1`, 6 meses) só os request logs do LB para `app.<dominio>`, os request logs do Cloud Run de `web` e `api` e os eventos de login, sem corpo. O request log do LB e do Cloud Run guarda a URL inteira (`httpRequest.requestUrl`), com a query string, e um sink só filtra entradas, não remove campos. Por isso a regra é da aplicação: a `api` não aceita PII nem token em query string (busca por nome ou telefone vai no corpo de um `POST`), com teste de rota no CI. Acesso restrito ao grupo de break-glass. O IP é dado pessoal: esse bucket é a única exceção à regra de logs sem PII ([segurança](../03-arquitetura/seguranca-e-lgpd.md#logs-sem-pii)). Prazo final no JUR-12. Logging do LB ligado ([gcp-topologia.md](gcp-topologia.md#load-balancer-e-cloud-armor)).

## Métricas

Métricas customizadas, com rótulos de baixa cardinalidade. `tenant_hash` só nas métricas marcadas; com dezenas de tenants o custo é baixo.

| Grupo (PRD 12.2) | Métrica | Rótulos |
|---|---|---|
| Inbound | `webhook_received_total`, `webhook_duplicate_total`, `webhook_rejected_total`, `webhook_ack_latency_ms` | provider, tenant_hash |
| Inbound | `inbound_pending_oldest_age_s` (mensagem recebida sem resposta nem handoff, com agente ativo) | tenant_hash |
| Inbound | `last_inbound_age_s` (tempo desde o último webhook válido) | tenant_hash |
| Inbound (proposta, ACE-42) | `webhook_handler_error_total` (exceção no parse ou na persistência de um webhook com assinatura válida, antes do ack) | provider, event_type |
| Crons (proposta, ACE-42) | `cron_last_success_age_s`: tempo desde o último `succeeded` de cada cron em `cron_runs` ([gcp-topologia.md](gcp-topologia.md#cloud-scheduler)) | name |
| Filas | `outbox_pending_total`, `outbox_pending_oldest_age_s`, `outbox_dead_total`, `outbox_enqueued_stale_total` (linha `enqueued` além da duração máxima de retry da fila; ver [gcp-topologia.md](gcp-topologia.md#cloud-tasks)) | kind |
| Filas | `scheduled_jobs_overdue_total` | kind |
| Filas (proposta, ACE-33) | `queue_oldest_task_age_s`: idade, desde `schedule_at`, da linha `enqueued` mais antiga de cada fila. Mede espera atrás de outras tasks, que a profundidade não mostra | queue |
| Worker (proposta, ACE-33) | `worker_event_loop_lag_ms` (atraso do event loop do processo uvicorn; trabalho de CPU fora do pool de processos aparece aqui, ver [backend-e-modulos](../03-arquitetura/backend-e-modulos.md#módulos)) | |
| Filas | `sweeper_heartbeat` | |
| Realtime | `realtime_listen_reconnect_total` (reconexões da conexão `LISTEN` da `api`, cada uma seguida de `resync` aos streams; ACE-40, aceito em 25/11/2026, ver [dados-e-tenancy](../03-arquitetura/dados-e-tenancy.md#realtime)) | |
| Configuração (proposta, ACE-38) | `config_schema_version_unknown_total` (o resolvedor encontrou release ou rascunho com `schema_version` acima da versão do código e falhou; [armazenamento](../03-arquitetura/configuracoes/classes-de-dado-e-armazenamento.md#armazenamento)) | `tenant_hash` |
| Banco (proposta, ACE-37) | `pg_xact_oldest_age_s`, `pg_lock_waiting_sessions`, `pg_dead_tup_ratio`, `pg_notification_queue_usage`. Métricas de estado lidas pelo `outbox-sweep`: `pg_xact_oldest_age_s` e `pg_lock_waiting_sessions` por grupo de usuário de banco (`service` para os usuários IAM de `api`, `worker`, `webhooks` e `voice`; `other` para papéis humanos e `migrate`), pela função `db_health_stats()` ([dados-e-tenancy](../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant)), porque o usuário do `worker` não tem `pg_monitor` e leria `xact_start` nulo nas sessões alheias; `pg_dead_tup_ratio` de `pg_stat_user_tables` | table, db_user |
| Agente | `agent_turn_latency_ms`, `agent_tool_call_total{status}`, `agent_handoff_total{reason}`, `agent_safety_block_total`, `agent_llm_tokens_total`, `agent_llm_cost_usd`, `agent_llm_error_total`, `agent_turn_throttled_total`, `agent_turn_throttle_wait_ms` (DEC-61), `agent_llm_fallback_total`, `agent_llm_degraded_total` (proposta, [ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md)) | tenant_hash, model, provider |
| LLM (proposta, ACE-34) | `llm_ratelimit_used_ratio`: fração usada da cota de requisições e de tokens por minuto, lida dos cabeçalhos de rate limit da resposta do provider. A cota é da chave da plataforma, uma para todos os tenants ([agent runtime](../03-arquitetura/agent-runtime.md#provider-de-llm-indisponível)) | provider, model, quota (`requests`, `tokens`) |
| Agenda | `appointment_status_total{status}`, `appointment_slot_conflict_total`, `appointments_needs_reconciliation`, `appointments_pending_provider_oldest_age_s`, `calendar_sync_lag_s`, `calendar_provider_error_total{code}`, `calendar_connection_broken` | tenant_hash |
| Mensageria | `message_send_total{status}`, `message_policy_blocked_total{reason}`, `opt_out_total`, `template_status{status}`, `template_sync_drift_total` (status mudado pelo `templates-sync` sem webhook de template recebido; proposta, ACE-42), `channel_connection_broken` (conta de canal em `broken`, como métrica de estado; decidido em 25/11/2026) | tenant_hash |
| Mensageria (proposta, ACE-34) | `message_send_limited_total{reason}` (erro de limite da Meta: taxa, destinatário, tier, frequência de marketing), `bulk_deferred_by_tier_total`, `channel_quality_rating` e `channel_messaging_limit_tier` (estado de `channel_accounts`, como métrica de estado) ([integrações](../03-arquitetura/integracoes.md#limites-de-envio-da-meta)) | tenant_hash |
| Marketing (P1) | `ads_publish_failure_total`, `ads_approval_expired_total`, `ads_spend_sync_lag_s`, `ads_cap_threshold_reached_total`, `ad_account_disconnected` | tenant_hash |
| Tenancy | `cross_tenant_denied_total`, `rbac_denied_total`, `invite_suspicious_total` | route |
| Identidade (proposta, ACE-43) | `idp_call_error_total` (erro nas chamadas da `api` ao Identity Platform) | method |
| Backup (proposta, ACE-39) | `db_export_last_success_age_s` (gravada pelo job `db-export` ao concluir, [gcp-topologia](gcp-topologia.md#cloud-run-jobs)) | |
| Billing | `usage_recorded_total`, `usage_limit_reached_total`, `conversation_unbilled_total`, `usage_duplicate_detected_total` | meter |
| Custo por agendamento (NFR-12; decidido em 25/11/2026) | `agent_llm_cost_per_booking_usd` (parcela de LLM, MS-24), `message_cost_per_booking` (parcela de mensagens da Meta, MS-42) ([cálculo](#custo-por-agendamento-nfr-12)) | tenant_hash, currency |
| Pagamentos e termo (PROJ-4, proposta, ACE-36) | `billing_reconcile_drift_total` (mudança achada pelo `billing-reconcile` sem evento de webhook), `webhook_unresolved_total` (evento autenticado sem tenant ou objeto resolvido, respondido com 2xx) ([reconciliação](../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4)) | provider |
| Voz (proposta) | `tts_render_latency_ms`, `tts_fallback_total{reason}`, `tts_characters_total` | tenant_hash |
| Voz (proposta) | `call_total{direction,status}`, `call_response_latency_ms`, `call_tool_wait_ms`, `call_duration_s` | tenant_hash |
| Voz (proposta) | `voice_cost_micros_total` | tenant_hash |

Critério de "convite suspeito" e de "conversa não faturada" ainda não está definido (DEC-36, aberto; "conversa não faturada" bloqueia o PROJ-4 por causa do excedente do DEC-33); `conversation_unbilled_total` nasce no MS-42 e `invite_suspicious_total`, no MS-43 ([cobertura da observabilidade](../05-planejamento/README.md#cobertura-da-observabilidade)).

Métricas de estado (idade, contagens pendentes, `last_inbound_age_s`, `sweeper_heartbeat`, `cron_last_success_age_s`) são calculadas pelo cron `outbox-sweep` a cada minuto com uma consulta ao banco. Assim funcionam mesmo se nenhum request chegar, que é exatamente o caso de uma queda.

Exportação das métricas de estado: o `worker` tem CPU só durante o request, então o exportador periódico do OpenTelemetry, que roda em segundo plano, pode não exportar antes de a CPU ser limitada ou a instância cair. O handler `/cron/outbox-sweep` grava esses gauges de forma síncrona pela API do Cloud Monitoring (`timeSeries.create`) antes de responder, sob um recurso fixo (`generic_task` com `task_id` constante). Assim há uma série por métrica, não uma por instância, e alerta de ausência não fica ruidoso. Métricas de evento (contadores, latências) seguem pelo OpenTelemetry e, nos handlers de `/cron/*` e `/tasks/*`, com `force_flush()` do MeterProvider antes de responder. Alertas sobre métricas do OpenTelemetry agregam entre instâncias. Alternativa descartada por custo: `worker` com cobrança por instância (CPU sempre alocada).

Métricas nativas usadas: Cloud Run (requests, latência, 5xx, instâncias), Cloud SQL (CPU, memória, disco, operações e bytes de leitura e escrita em disco, conexões, `database/up` e eventos de failover do HA nos logs de operação), Cloud Tasks (`queue/depth`, tentativas), Cloud Scheduler (falhas de execução), LB (requests e respostas do Cloud Armor).

### Custo por agendamento (NFR-12)

Decidido em 25/11/2026. Por tenant e por dia, o numerador é o custo de produção do dia e o denominador é o número de agendamentos criados pelo agente no dia (`appointments.source = agent`); cancelamento posterior não tira o agendamento da conta. O custo de produção tem duas parcelas: o custo de LLM, com a mesma contabilidade do teto diário ([budgets e limites](../03-arquitetura/agent-runtime.md#budgets-e-limites); sem `sandbox` nem `eval`), e o custo das mensagens da Meta (`channel_metrics_daily.cost_micros`, F-ANL-06). As parcelas não são atribuídas por conversa, porque a conversa é uma thread com vários episódios. Cada parcela fica numa métrica própria, na sua moeda, e as duas só são somadas na exibição, convertidas para BRL. Dia sem agendamento do agente não grava a métrica, e um período agrega pela razão entre as somas. Quem calcula é a task por tenant do cron `projections-rebuild`, que grava de forma síncrona, como as métricas de estado. A parcela de LLM é do MS-24, a de mensagens é do MS-42, e o total aparece no painel da plataforma (F-OPS-06, MS-44).

## Dashboards

| Dashboard | Conteúdo |
|---|---|
| Visão geral | SLOs e error budget, alertas abertos, requests e 5xx por serviço |
| Inbound e agente | Webhooks, duplicados, backlog, latência do turno, handoffs, erros de LLM, custo do dia por tenant, custo por agendamento por tenant |
| Agenda | Status de agendamentos, `needs_reconciliation`, sync lag, erros do Google por código |
| Mensageria | Envios por status, bloqueios por política, opt-outs, templates |
| Filas | Profundidade e idade da task mais antiga por fila, outbox (`pending`, `dead`), `scheduled_jobs` vencidos, heartbeat do sweeper |
| Banco | CPU, conexões, disco, queries lentas |
| Por clínica | Mesmos indicadores filtrados por `tenant_hash`. Usado no go-live de cada clínica |

## SLOs

Metas de engenharia do NFR, não SLA contratual.

| SLO | SLI | Meta | Janela |
|---|---|---|---|
| Disponibilidade api/console (NFR-01) | Requests no LB para `web` e `api` sem 5xx, excluindo SSE | 99,5% (≈3,6 h de budget/mês) | 30 dias |
| Ack de webhook (NFR-02) | `webhook_ack_latency_ms` p95 | < 2 s | 30 dias |
| Disponibilidade do ingress (proposta, ACE-42; relacionado a NFR-02) | Requests no LB para `hooks.<dominio>` sem 5xx. Um 5xx rápido não pesa no p95 do ack, por isso a taxa de erro tem SLI próprio | 99,9% | 30 dias |
| Primeira resposta (NFR-03) | Tempo entre a última mensagem do buffer e o envio da resposta, p95 | < 15 s | 30 dias |
| Consistência agenda × provider (aceito em ACE-24, 10/11/2026; relacionado a NFR-05 e AT-04) | Agendamentos confirmados sem evento correspondente no provider | 0 | Contínuo |
| Entrega de lembretes | `scheduled_jobs` de hora marcada executados até 5 min após `due_at`. Jobs de lote (`birthday`, `reactivation`, `satisfaction_survey`, `reengagement_after_window`) ficam fora: o teto por tenant os segura de propósito (proposta, [backend](../03-arquitetura/backend-e-modulos.md#outbox-e-filas)) | 99% | 30 dias |

O tempo de buffer (espera por mensagens seguidas, hoje 5 a 15 s por clínica) fica fora do SLI de primeira resposta e é medido à parte.

NFR-05 em si ("zero duplicidades internas em testes de concorrência; conflito externo detectável e reconciliável") é verificado por teste de concorrência no CI e pelo alerta de `needs_reconciliation`, não por SLO.

## Alertas

Severidade: **P1** aciona o plantão a qualquer hora; **P2** em horário comercial; **P3** vira ticket. Canais: e-mail e app mobile do Google Cloud no início; integrar com o chat da equipe quando houver.

Rotas e paging (proposta da revisão de infraestrutura de 12/11/2026, ACE-42; ferramenta em DEC-71). E-mail e push do app não acordam ninguém às 2h e não têm escalonamento. Por isso:

- Cada alert policy aponta para o canal da sua severidade, criado pelo Terraform em `monitoring/`. P1 vai por webhook do Cloud Monitoring para um serviço de paging com ligação telefônica, ack e repetição. Sem ack em 15 min, liga para o segundo contato. A equipe é um dev e o dono do produto, então não há rotação: um escala para o outro. P2 e P3 vão para e-mail e chat, sem push à noite.
- Dead man switch fora do GCP: o `outbox-sweep` faz um ping por minuto num monitor externo (URL em Secret Manager, [gcp-topologia.md](gcp-topologia.md#secret-manager)). Sem ping por 5 min, o monitor aciona o paging direto, sem passar pelo Cloud Monitoring. Cobre o que os alertas de dentro do projeto não veem: projeto suspenso por faturamento, permissão de escrita de métrica removida, canal de notificação apagado num `apply`.
- Teste mensal: um alerta P1 sintético até o ack.
- Piso de volume nos alertas de razão (proposta, ACE-42). Com duas clínicas, uma falha em 3 turnos à noite dá 33%. Todo alerta com limiar em % só dispara com pelo menos 5 falhas e 20 tentativas na janela; abaixo disso, 3 falhas ou mais na janela viram P2.

| Alerta | Condição inicial | Sev. | Runbook |
|---|---|---|---|
| **Agente silencioso** | `inbound_pending_oldest_age_s > 300` para um tenant por 5 min (mensagem sem resposta nem handoff, agente ativo, fora de conversa pausada; o aviso `provider_delay` do modo degradado conta como resposta, proposta ADR 0033) | P1 | R4 |
| **Canal silencioso** | `last_inbound_age_s > 4 h` para um tenant entre 8h e 20h de Brasília, em tenant com média diária > 10 mensagens | P2 | R3 |
| Sweeper parado | Ausência de `sweeper_heartbeat` (emitido pelo `outbox-sweep`) por 3 min. Sem heartbeat, as métricas de estado também param; este alerta cobre a falta de dados dos alertas de backlog e de agente silencioso | P1 | R11 |
| Monitor externo sem ping (proposta, ACE-42) | Ping do `outbox-sweep` ausente por 5 min, avaliado fora do GCP | P1 | R11 |
| Banco fora (proposta, ACE-42) | `cloudsql.googleapis.com/database/up == 0` por 1 min | P1 | R11 |
| Failover do Cloud SQL (proposta, ACE-42) | Evento de failover do HA nos logs de operação | P2 | R11 |
| Cron sem sucesso (proposta, ACE-42) | `cron_last_success_age_s` de um cron acima de 2× o intervalo, com mínimo de 5 min; nos diários, acima de 26 h. Ex.: `calendar-reconcile` > 30 min, `templates-sync` > 2 h, `ads-sync` e `content-insights-sync` > 12 h | P2 | R7 |
| Cron com falha (proposta, ACE-42) | Execução do Cloud Scheduler com resposta fora de 2xx, depois dos retries do job | P2 | R7 |
| Backlog do outbox | `outbox_pending_oldest_age_s > 300` por 5 min (P2); `> 900` (P1) | P1/P2 | R3, R7 |
| Dead letter | `outbox_dead_total` aumentou | P2 | R3, R7 |
| Task perdida | `outbox_enqueued_stale_total` aumentou (task descartada sem o handler marcar `dead`) | P1 | R3, R7 |
| Fila acumulando (proposta, ACE-33) | `queue_oldest_task_age_s > 60` em `inbound`, `agent-turns` ou `outbound` por 5 min (P1); `> 900` em `delivery-status`, `media`, `outbound-bulk`, `scheduling` ou `automation` por 15 min (P2). Substitui o alerta por `queue/depth > 100`, que só avisava depois do NFR-03 violado | P1/P2 | R3 |
| Event loop travado (proposta, ACE-33) | `worker_event_loop_lag_ms` p95 > 500 por 5 min | P2 | — |
| Lembretes atrasados | `scheduled_jobs_overdue_total > 0` com atraso > 10 min, nos kinds de hora marcada (lote fora, como no SLO) | P2 | R7 |
| Reserva ambígua | `appointments_needs_reconciliation > 0` por 15 min | P2 | R2 |
| Reserva presa | `appointments_pending_provider_oldest_age_s > 120` | P2 | R2 |
| Agenda desconectada | `calendar_connection_broken == 1` (token revogado ou expirado) | P1 | R1 |
| Sync de agenda atrasado | `calendar_sync_lag_s > 1800` | P2 | R1 |
| Erro do Google Calendar | 429/5xx > 10% das chamadas em 15 min | P2 | R1 |
| Erro ao assinar URL de mídia (proposta, ACE-42) | Erro do `signBlob` (IAM Credentials API) > 5% das chamadas em 10 min, e pelo menos 5 erros, ou latência p95 > 1 s. Sem assinatura, nenhuma mídia abre no console de nenhuma clínica ([gcp-topologia.md](gcp-topologia.md#cloud-storage)) | P2 | — |
| Erro de LLM | `agent_llm_error_total` > 5% dos turnos em 10 min, ou latência p95 do LLM > 20 s, ou `agent_llm_degraded_total` > 0 em 5 min (primário e secundário fora, proposta ADR 0033) | P1 | R4 |
| LLM no secundário (proposta, ACE-41) | `agent_llm_fallback_total` > 0 em 10 min (breaker aberto no primário, [ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md)) | P2 | R4 |
| Cota de LLM perto do teto (proposta, ACE-34) | `llm_ratelimit_used_ratio` > 0,7 por 10 min no primário | P2 | R4 |
| Clínica no limite de turnos | `agent_turn_throttle_wait_ms` p95 de um tenant > 10 s por 10 min (`limit.concurrent_agent_turns`, DEC-61; limiar inicial, VAL-48) | P2 | R4 |
| Falha de envio WhatsApp | `message_send_total{status=failed}` > 5% em 15 min, ou qualquer erro de pagamento/conta da WABA | P1 | R3 |
| WhatsApp desconectado (decidido em 25/11/2026) | `channel_connection_broken == 1` (credencial ou conta recusada pela Meta; códigos e eventos na VER-77, [integrações](../03-arquitetura/integracoes.md#conexão-quebrada)) | P1 | R3 |
| Template sem sync (proposta, ACE-42; PRD 12.3, item 11) | `template_sync_drift_total` aumentou (o webhook de template não chegou e o cron corrigiu), ou o alerta de cron sem sucesso do `templates-sync` | P2 | R3 |
| Número WhatsApp em risco (proposta, ACE-34) | `channel_quality_rating` saiu do verde, ou `channel_messaging_limit_tier` caiu, ou `message_send_limited_total` > 1% dos envios do número em 1 h | P2 | R3 |
| Webhook rejeitado | `webhook_rejected_total` > 20 em 10 min (assinatura inválida) | P2 | R6 |
| Pagamento ou termo sem webhook (PROJ-4, proposta, ACE-36) | `billing_reconcile_drift_total` aumentou (o `billing-reconcile` achou mudança no Asaas ou no Autentique sem evento recebido), ou `webhook_unresolved_total{provider=asaas\|autentique}` > 0 em 1 h | P2 | R10 |
| 5xx do webhooks (proposta, ACE-42) | Respostas 5xx no LB para `hooks.<dominio>` > 1% por 5 min e pelo menos 5 respostas | P1 | R3 |
| Erro no handler de webhook (proposta, ACE-42) | `webhook_handler_error_total` ≥ 3 do mesmo `provider` e `event_type` em 10 min. Pega o tipo de evento que quebra enquanto o texto continua chegando | P1 | R3 |
| Borda bloqueando webhooks (proposta, ACE-42; só prod) | Respostas 403 ou 429 do Cloud Armor na política `hooks` ≥ 5 em 5 min (métrica do LB filtrada pela política ou métrica baseada no log do LB, a confirmar em VER-72) | P1 | R3 |
| Borda limitando o console (proposta, ACE-43; só prod) | Respostas 429 do Cloud Armor na política `app` > 1% das requests em 10 min (mesma métrica do alerta acima). Quem recebe o 429 é a equipe da clínica, que não tem como diagnosticar; rever os limites (VAL-60) | P2 | — |
| PII em log (proposta, ACE-42) | Métrica baseada em log com `Failing row contains` ou `parameters:` > 0 ([logs](#logs)) | P2 | R6 |
| Custo de LLM | Custo do dia de um tenant > 3× a média dos últimos 7 dias, ou > 80% do `daily_llm_cost_cap_micros` do tenant (proposta, ACE-42; vale desde o primeiro dia, [budgets](../03-arquitetura/agent-runtime.md#budgets-e-limites)) | P2 | R4 |
| Custo de LLM da plataforma (proposta, ACE-42) | Soma diária de `agent_llm_cost_usd` de todos os tenants acima de um valor absoluto em US$ (limiar a fixar no PROJ-1, pelo MS-16, com o provider escolhido). Pega aumento em todos os tenants ao mesmo tempo (troca de modelo, cache de prompt quebrado), que nunca chega a 3× num tenant e fica fora do orçamento GCP | P1 | R4 |
| Agente em loop | Mais de 8 tool calls por turno ou mais de 20 respostas enviadas na mesma conversa em 10 min | P1 | R4 |
| Configuração ilegível (proposta, ACE-38) | `config_schema_version_unknown_total` > 0 em 5 min. O agente do tenant para de responder | P1 | R4 |
| Tentativa cross-tenant | `cross_tenant_denied_total > 0` | P2 | R6 |
| Duplicidade detectada | `usage_duplicate_detected_total > 0` ou violação de índice único de dedup logada como erro (só pelo nome da constraint, [logs](#logs)) | P3 | R7 |
| 5xx da api/web | > 2% por 5 min | P1 | — |
| Identity Platform com erro (proposta, ACE-43) | `idp_call_error_total` > 5% das chamadas da `api` ao Identity Platform em 5 min, e pelo menos 5 erros. A `api` segue no modo degradado de [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md), mas login e criação de sessão param; a falha volta como 401 e não aparece no SLI de 5xx | P2 | — |
| Latência da api | p95 > 1 s por 10 min (exceto SSE) | P2 | — |
| Slots da api (proposta, ACE-42) | Requisições em curso na `api` (SSE + REST) > 70% de `max` × concorrência por 15 min ([gcp-topologia.md](gcp-topologia.md#cloud-run-serviços)) | P2 | — |
| Burn rate do SLO | Consumo de 2% do budget mensal em 1 h | P1 | — |
| Cloud SQL | CPU > 80% por 15 min; disco > 80%; conexões > 80% de `max_connections` | P2 | — |
| Cloud SQL: I/O (proposta, ACE-37) | Operações de leitura e escrita em disco > 70% do teto de IOPS do tamanho provisionado por 15 min ([gcp-topologia.md](gcp-topologia.md#cloud-sql)) | P2 | — |
| Banco travado (proposta, ACE-37) | `pg_xact_oldest_age_s{db_user=service} > 60` (transação aberta mais antiga dos serviços, fora a conexão `LISTEN` e as tasks de lote marcadas com `application_name = 'autosales-batch'`), ou `pg_lock_waiting_sessions > 0` por 2 min | P1 | — |
| Transação longa de operação (proposta, ACE-37) | `pg_xact_oldest_age_s{db_user=other} > 300` (acima do timeout de 5 min de `autosales_readonly`; o `migrate` roda acompanhado) | P2 | — |
| Banco inchando (proposta, ACE-37) | `pg_dead_tup_ratio > 0,2` em `outbox` ou nas tabelas de dedup por 1 h; `pg_notification_queue_usage > 0,1` | P2 | — |
| Export do banco ausente (proposta, ACE-39) | Execução do job `db-export` falhou, ou `db_export_last_success_age_s > 93600` (26 h sem export concluído em `autosales-prod-db-backup`, [gcp-topologia.md](gcp-topologia.md#cloud-sql)) | P2 | — |
| Uptime | Uptime check de `web`, `api` e `webhooks` (`/health`) falha em 2 regiões. Não usar `/healthz`: o Cloud Run reserva caminhos terminados em `z`. No `webhooks`, o `/health` testa o caminho do ingress (proposta, ACE-42): `SELECT 1` com o papel de banco do ingress e uma decifração KMS de um valor fixo de teste, com o resultado em cache de 30 s, porque o host não tem rate limit | P1 | R3 |
| Gasto de anúncios (P1) | `ads_spend_sync_lag_s > 21600` ou teto atingido | P1 | R5 |
| Orçamento GCP | 50% e 90% do orçamento mensal do projeto (P3); 100% gasto ou previsto (forecasted spend) para o mês (P2, proposta, ACE-42) | P2/P3 | — |
| Provider de voz com erro (proposta) | `tts_fallback_total{reason=provider_error}` ou falha de ligação > 5% em 15 min | P2 | R9 |
| Ligações não atendidas pelo agente acima do normal (proposta) | `call_total{status=rejected\|failed}` > 3× a média de 7 dias para um tenant (a Meta restringe número com baixa taxa de atendimento) | P2 | R9 |
| Custo de voz fora do normal (proposta) | `voice_cost_micros_total` diário > 3× a média de 7 dias | P3 | R9 |
| Calling restrito pela Meta (proposta) | `channel_accounts.calling_status = restricted` | P2 | R9 |
| Clone não apagado no provider (proposta) | `voice-clone-delete` em `dead` | P2 | R9 |

O canal silencioso pega o caso do webhook que deixa de chegar (URL errada no app Meta, app desativado, cobrança). O agente silencioso pega o caso em que a mensagem chega e ninguém responde. Como a causa da queda de outubro não foi identificada, a expectativa é que um dos dois a teria detectado; não há como confirmar (VER-48).

## Runbooks

Os doze do PRD 12.3: os itens 1 a 8 são R1 a R8; o 9 (agente silencioso) fica em R4, o 10 (OAuth do Google) em R1, e o 11 (template sem sync) e o 12 (WABA sem forma de pagamento) em R3. R9 a R11 são extras (propostas). Cada runbook vira um arquivo em `docs/runbooks/` quando o serviço correspondente existir; a lista abaixo fixa numeração e escopo.

| # | Runbook (PRD 12.3) | Alertas | Primeiros passos |
|---|---|---|---|
| R1 | Calendário indisponível ou token revogado | Agenda desconectada, sync atrasado, erro do Google | Ver código do erro; se `invalid_grant`, avisar a clínica para reconectar; agente passa a não oferecer horários daquela agenda até reconectar |
| R2 | Reserva em `needs_reconciliation` | Reserva ambígua, reserva presa | Consultar o evento no provider pelo `provider_event_id` ou token de correlação; aplicar a transição; nunca recriar evento às cegas |
| R3 | WhatsApp com webhook ou fila falhando | Canal silencioso, 5xx do webhooks, erro no handler de webhook, borda bloqueando webhooks, uptime do `webhooks`, backlog, fila acumulando, falha de envio, template sem sync, dead letter, número WhatsApp em risco, WhatsApp desconectado | Número em risco: o lote do número já é contido pela regra ([limites da Meta](../03-arquitetura/integracoes.md#limites-de-envio-da-meta)); ver qual template ou automação puxou bloqueios e avisar a clínica. Erro no `webhooks`: ver `event_type` e revisão no Error Reporting e voltar a revisão anterior; 403/429 da borda: ver a regra do Cloud Armor que bloqueou. A Meta reentrega com backoff, então corrigir rápido evita perda. Conferir URL e assinatura do webhook no app Meta da clínica, status da WABA e forma de pagamento; reprocessar dead letters após corrigir. Depois de queda do Cloud SQL ou do `worker`, replay em lote dos `dead` por `kind`, tenant e intervalo ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#outbox-e-filas)) |
| R4 | Agente em loop ou com falha de segurança | Agente silencioso, erro de LLM, custo, loop, cota de LLM perto do teto, clínica no limite de turnos, configuração ilegível (proposta, ACE-38) | Kill switch do agente para o tenant (handoff para humano); ver trace do turno; voltar versão de policy. Queda de provider: o secundário assume sozinho; com os dois fora, conferir status dos providers e quota (429) e acompanhar o modo degradado e a volta dos handoffs `provider_error` ([agent runtime](../03-arquitetura/agent-runtime.md#provider-de-llm-indisponível)). Trocar o primário só por release com eval. Configuração ilegível: a revisão no ar não lê o `schema_version` do release ou do rascunho do tenant. Voltar o tráfego para uma revisão que leia a versão ([rollback](ambientes-e-deploy.md#rollback)) ou apontar o tenant para um release anterior |
| R5 | Campanha excedendo limiar ou métricas defasadas | Gasto de anúncios | Pausar campanha pelo adapter; confirmar status no provider |
| R6 | Isolamento entre tenants / incidente de vazamento | Tentativa cross-tenant, webhook rejeitado, PII em log | Preservar logs nas primeiras horas: copiar os trechos relevantes de `autosales-logs` e `autosales-access-logs` para um bucket com retention policy travada, antes que os 30 dias apaguem (proposta, ACE-42). PII em log: corrigir a serialização da exceção e restringir o acesso ao log até as entradas vencerem (o Cloud Logging não apaga entrada isolada); identificar rota e ator; seguir plano de incidente LGPD ([seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md)) |
| R7 | Job reprocessado em duplicidade | Cron sem sucesso, cron com falha, lembretes atrasados, duplicidade | Cron parado: ver `cron_runs` e o log da última execução, rodar o cron à mão depois de corrigir (handler de cron é idempotente, como os de task). Duplicidade: ver `dedup_key` e histórico de tentativas; checar se houve efeito externo duplicado; corrigir handler para idempotência |
| R8 | Pedido de exclusão ou exportação de dados | — (sob demanda) | No piloto: registrar o pedido na aba Privacidade da clínica no admin; eliminação pela ação "executar anonimização" (step-up); acesso e exportação com concessão `content_read`; correção pela clínica no console; oposição pelo procedimento da JUR-20 (decidido em 25/11/2026; canal e prazo na JUR-20). Fluxo em [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md) |
| R9 | Voz e ligações (proposta, extra ao PRD 12.3) | Provider de voz com erro, ligações não atendidas, custo de voz, calling restrito, clone não apagado | Kill switch `voice` ou `calls` do tenant (o agente segue por texto); conferir status do provider e o SIP do número na Meta; para clone, reexecutar o delete e registrar a evidência |
| R10 | Webhook de pagamento ou de assinatura eletrônica parado (PROJ-4, proposta, extra ao PRD 12.3, ACE-36) | Pagamento ou termo sem webhook | Ver no painel do Asaas se a fila de webhooks da conta (ou da subconta) foi interrompida; corrigir a causa (segredo, token, deploy) e reativar a fila. Conferir que o `billing-reconcile` está rodando e já aplicou as mudanças; nenhum tenant fica em `restricted` sem reconsulta ([reconciliação](../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4)) |
| R11 | Sweeper parado ou banco indisponível (proposta, extra ao PRD 12.3, ACE-42) | Sweeper parado, monitor externo sem ping, banco fora, failover do Cloud SQL | Nesta ordem: `database/up` e operações da instância Cloud SQL (failover, manutenção); status do job `outbox-sweep` no Cloud Scheduler (pausado, falhando); revisão ativa do `worker` e erros no Error Reporting; erros de `timeSeries.create` (permissão de escrita de métrica). Banco fora além de alguns minutos: avaliar o [restore](#restore-do-cloud-sql) contra o RTO. Banco de volta: conferir backlog do outbox e replay dos `dead` (R3) |

Runbooks extras da infra GCP: restore do Cloud SQL (abaixo), rollback de revisão do Cloud Run ([ambientes-e-deploy.md](ambientes-e-deploy.md#rollback)), rotação de chave KMS e de segredos ([Cloud KMS](gcp-topologia.md#cloud-kms), [Secret Manager](gcp-topologia.md#secret-manager)).

Quem escreve cada runbook está no arquivo do milestone (atribuído na revisão de 24/11/2026): R1 a R4, R6 a R8, R11 e o de restore, [MS-38](../05-planejamento/iniciativas/3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md) (o R8 é atualizado para o fluxo do console no [MS-43](../05-planejamento/iniciativas/4-p0-lancamento/proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md)); R5, [MS-54](../05-planejamento/iniciativas/5-p1/proj-5a-campanhas-meta/ms-54-insights-e-atribuicao.md); R9, [MS-47](../05-planejamento/iniciativas/4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-47-nota-de-voz-e-vozes-prontas.md) (nota de voz) e [MS-59](../05-planejamento/iniciativas/5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md) (ligações e clone); R10, [MS-42](../05-planejamento/iniciativas/4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md); rollback, [MS-03](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-03-ci-cd.md); rotação, [MS-08](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md).

### Restore do Cloud SQL

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-39). Restore é último caso: o padrão é corrigir para frente com migração ([ambientes-e-deploy.md](ambientes-e-deploy.md#rollback)). O risco do restore não é só o tempo. O banco volta para o ponto T, mas os efeitos externos depois de T já aconteceram: a Meta recebeu 200 pelo inbound e não reentrega, eventos foram criados no Google Calendar, e linhas de `outbox` que estavam `pending` em T e foram enviadas depois voltam a `pending`. O `consumer_dedup` também volta no tempo, e o nome da task no Cloud Tasks só deduplica por cerca de 1 h ([gcp-topologia.md](gcp-topologia.md#cloud-tasks)). Sem os passos abaixo, o `outbox-sweep` reenvia WhatsApp e lembretes.

| Passo | O que fazer | Tempo alvo |
|---|---|---|
| 1. Congelar | `gcloud tasks queues pause` em todas as filas e pausa de todos os jobs do Cloud Scheduler. O `webhooks` continua recebendo e gravando na instância atual | Medido no drill |
| 2. Restaurar num clone | PITR para uma instância nova no ponto T, nunca sobre a atual. Com a instância apagada, restaurar do backup retido ou do export lógico ([gcp-topologia.md](gcp-topologia.md#cloud-sql)) | Medido no drill |
| 3. Corrigir para frente (preferido) | Copiar do clone para a instância atual só as tabelas ou linhas afetadas, com o papel `autosales_migrator`. A instância atual mantém os efeitos externos coerentes. Depois, apagar o clone | Medido no drill |
| 4. Cutover (só se a atual estiver inutilizável) | Trocar a variável do nome da instância no Terraform; `terraform state rm` da antiga (que tem `deletion_protection`) e `import` do clone; ligar no clone HA, backups, PITR e export; `apply` atualiza `api`, `webhooks`, `worker`, `voice` e jobs. A antiga fica de pé, sem tráfego, como referência da janela perdida | Medido no drill |
| 5. Reconciliar antes de despausar | No banco restaurado: kill switch `global` de `agent` e `all_outbound`, ligado pela função `platform_set_global_kill_switch()` com acesso break-glass ([agent runtime](../03-arquitetura/agent-runtime.md#controles-de-ativação), [dados](../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant)). Comparar com a instância antiga a janela entre T e o cutover (o momento em que o `webhooks` passa a gravar no clone), não só até o congelamento, porque o `webhooks` segue gravando na antiga depois do passo 1: inbound recebido nessa janela é reimportado de `inbound_events` da antiga; envio que a antiga registra como feito vira `done` no `outbox`; envio sem prova vira `ambiguous` (work item `send_ambiguous`), sem reenvio automático. Agenda: `calendar-reconcile` com sync completo, não incremental; reserva divergente vai para `needs_reconciliation` (R2) | Medido no drill |
| 6. Despausar | Depois de um cutover, purgar as filas (`gcloud tasks queues purge`) antes de despausar: as tasks paradas apontam para linhas de `outbox` da antiga, que não existem no clone, e virariam no-op com `cross_tenant_denied_total` falso. As linhas `pending` e `enqueued` do clone voltam pelo `outbox-sweep`. Depois, filas e Scheduler. Tirar o kill switch global (mesma função) depois de conferir uma amostra de conversas e reservas | Medido no drill |

A soma dos tempos medidos precisa caber no RTO de 1 h (DEC-28); o primeiro drill preenche a coluna de tempo alvo. O drill roda em staging a cada semestre, mede cada passo e testa também o restore a partir do export lógico: todas as linhas de todos os tenants presentes (a RLS não pode filtrar o export) e decrypt de telefone e e-mail com a chave `pii-fields` (VAL-57, amplia o VAL-32).
