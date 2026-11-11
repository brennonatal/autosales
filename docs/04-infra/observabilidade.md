# Observabilidade

Telemetria, dashboards, alertas, SLOs e runbooks da plataforma no GCP. **Aceito** (ACE-02, 10/11/2026); limiares iniciais a recalibrar após 30 dias de produção. Base: PRD seções 11, 12.2 e 12.3 ([system-prd.md](../02-requisitos/system-prd.md)).

Hoje não há alerta automático de falha do agente. Houve silêncio do agente de 24 a 26/10/2026, com causa não identificada na fonte e sem alerta automático ([operacao-e-licoes.md](../01-estado-atual/operacao-e-licoes.md)). O alerta de agente silencioso é o primeiro a existir.

## Componentes

| Necessidade | Ferramenta |
|---|---|
| Traces | OpenTelemetry SDK (Python e Node) → Cloud Trace |
| Logs | JSON em stdout → Cloud Logging. Sink `_Default` redirecionado para o bucket regional `autosales-logs` em `southamerica-east1`; `_Required` fica em `global` ([gcp-topologia.md](gcp-topologia.md#região)) |
| Métricas | Métricas nativas do GCP + métricas customizadas via OpenTelemetry → Cloud Monitoring |
| Erros | Error Reporting, a partir dos logs com stack trace |
| Alertas | Cloud Monitoring alert policies, criadas pelo Terraform (`modules/monitoring`) |
| Disponibilidade externa | Uptime checks do Cloud Monitoring |
| Custo de LLM | Métrica própria por tenant e por conversa (NFR-12) |
| Clínica no limite de turnos | `agent_turn_throttle_wait_ms` p95 de um tenant > 10 s por 10 min (`limit.concurrent_agent_turns`, DEC-61; limiar inicial, VAL-48) | P2 | R4 |

## Traces

- Instrumentação automática: FastAPI, cliente HTTP (`httpx`), driver do Postgres, Next.js.
- O trace atravessa filas: o enfileirador grava `traceparent` no header da task; o `worker` continua o mesmo trace. Um turno do agente aparece como um trace só, do webhook ao envio.
- Atributos permitidos: `tenant_hash` (HMAC do `tenant_id`), `conversation_id`, `event_id`, `correlation_id`, `task_name`, `provider`, `model`, `policy_version`, contagem de tokens.
- Proibido em span: texto de mensagem, prompt, resposta do modelo, telefone, nome, e-mail, tokens, payload de webhook.
- Amostragem: 100% em staging. Em prod, 100% nos primeiros meses (volume baixo); reduzir para 10% com sempre-amostrar em erro quando o custo do Trace passar do free tier.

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
- Logs de auditoria de negócio (`audit_logs`) ficam no Postgres, não no Cloud Logging.
- Retenção do Cloud Logging: 30 dias (padrão). Sem export para BigQuery até haver necessidade.

## Métricas

Métricas customizadas, com rótulos de baixa cardinalidade. `tenant_hash` só nas métricas marcadas; com dezenas de tenants o custo é baixo.

| Grupo (PRD 12.2) | Métrica | Rótulos |
|---|---|---|
| Inbound | `webhook_received_total`, `webhook_duplicate_total`, `webhook_rejected_total`, `webhook_ack_latency_ms` | provider, tenant_hash |
| Inbound | `inbound_pending_oldest_age_s` (mensagem recebida sem resposta nem handoff, com agente ativo) | tenant_hash |
| Inbound | `last_inbound_age_s` (tempo desde o último webhook válido) | tenant_hash |
| Filas | `outbox_pending_total`, `outbox_pending_oldest_age_s`, `outbox_dead_total`, `outbox_enqueued_stale_total` (linha `enqueued` além da duração máxima de retry da fila; ver [gcp-topologia.md](gcp-topologia.md#cloud-tasks)) | kind |
| Filas | `scheduled_jobs_overdue_total` | kind |
| Filas | `sweeper_heartbeat` | |
| Agente | `agent_turn_latency_ms`, `agent_tool_call_total{status}`, `agent_handoff_total{reason}`, `agent_safety_block_total`, `agent_llm_tokens_total`, `agent_llm_cost_usd`, `agent_llm_error_total`, `agent_turn_throttled_total`, `agent_turn_throttle_wait_ms` (DEC-61) | tenant_hash, model, provider |
| Agenda | `appointment_status_total{status}`, `appointment_slot_conflict_total`, `appointments_needs_reconciliation`, `appointments_pending_provider_oldest_age_s`, `calendar_sync_lag_s`, `calendar_provider_error_total{code}`, `calendar_connection_broken` | tenant_hash |
| Mensageria | `message_send_total{status}`, `message_policy_blocked_total{reason}`, `opt_out_total`, `template_status{status}` | tenant_hash |
| Marketing (P1) | `ads_publish_failure_total`, `ads_approval_expired_total`, `ads_spend_sync_lag_s`, `ads_cap_threshold_reached_total`, `ad_account_disconnected` | tenant_hash |
| Tenancy | `cross_tenant_denied_total`, `rbac_denied_total`, `invite_suspicious_total` | route |
| Billing | `usage_recorded_total`, `usage_limit_reached_total`, `conversation_unbilled_total`, `usage_duplicate_detected_total` | meter |
| Voz (proposta) | `tts_render_latency_ms`, `tts_fallback_total{reason}`, `tts_characters_total` | tenant_hash |
| Voz (proposta) | `call_total{direction,status}`, `call_response_latency_ms`, `call_tool_wait_ms`, `call_duration_s` | tenant_hash |
| Voz (proposta) | `voice_cost_micros_total` | tenant_hash |

Critério de "convite suspeito" e de "conversa não faturada" ainda não está definido (DEC-36, aberto; "conversa não faturada" bloqueia o M4 por causa do excedente do DEC-33); as métricas nascem com os épicos de tenancy e billing.

Métricas de estado (idade, contagens pendentes, `last_inbound_age_s`, `sweeper_heartbeat`) são calculadas pelo cron `outbox-sweep` a cada minuto com uma consulta ao banco. Assim funcionam mesmo se nenhum request chegar, que é exatamente o caso de uma queda.

Exportação das métricas de estado: o `worker` tem CPU só durante o request, então o exportador periódico do OpenTelemetry, que roda em segundo plano, pode não exportar antes de a CPU ser limitada ou a instância cair. O handler `/cron/outbox-sweep` grava esses gauges de forma síncrona pela API do Cloud Monitoring (`timeSeries.create`) antes de responder, sob um recurso fixo (`generic_task` com `task_id` constante). Assim há uma série por métrica, não uma por instância, e alerta de ausência não fica ruidoso. Métricas de evento (contadores, latências) seguem pelo OpenTelemetry e, nos handlers de `/cron/*` e `/tasks/*`, com `force_flush()` do MeterProvider antes de responder. Alertas sobre métricas do OpenTelemetry agregam entre instâncias. Alternativa descartada por custo: `worker` com cobrança por instância (CPU sempre alocada).

Métricas nativas usadas: Cloud Run (requests, latência, 5xx, instâncias), Cloud SQL (CPU, memória, disco, conexões, `database/up` e eventos de failover do HA nos logs de operação), Cloud Tasks (`queue/depth`, tentativas), Cloud Scheduler (falhas de execução), LB (requests e respostas do Cloud Armor).

## Dashboards

| Dashboard | Conteúdo |
|---|---|
| Visão geral | SLOs e error budget, alertas abertos, requests e 5xx por serviço |
| Inbound e agente | Webhooks, duplicados, backlog, latência do turno, handoffs, erros de LLM, custo do dia por tenant |
| Agenda | Status de agendamentos, `needs_reconciliation`, sync lag, erros do Google por código |
| Mensageria | Envios por status, bloqueios por política, opt-outs, templates |
| Filas | Profundidade e idade por fila, outbox (`pending`, `dead`), `scheduled_jobs` vencidos, heartbeat do sweeper |
| Banco | CPU, conexões, disco, queries lentas |
| Por clínica | Mesmos indicadores filtrados por `tenant_hash`. Usado no go-live de cada clínica |

## SLOs

Metas de engenharia do NFR, não SLA contratual.

| SLO | SLI | Meta | Janela |
|---|---|---|---|
| Disponibilidade api/console (NFR-01) | Requests no LB para `web` e `api` sem 5xx, excluindo SSE | 99,5% (≈3,6 h de budget/mês) | 30 dias |
| Ack de webhook (NFR-02) | `webhook_ack_latency_ms` p95 | < 2 s | 30 dias |
| Primeira resposta (NFR-03) | Tempo entre a última mensagem do buffer e o envio da resposta, p95 | < 15 s | 30 dias |
| Consistência agenda × provider (aceito em ACE-24, 10/11/2026; relacionado a NFR-05 e AT-04) | Agendamentos confirmados sem evento correspondente no provider | 0 | Contínuo |
| Entrega de lembretes | `scheduled_jobs` executados até 5 min após `due_at` | 99% | 30 dias |

O tempo de buffer (espera por mensagens seguidas, hoje 5 a 15 s por clínica) fica fora do SLI de primeira resposta e é medido à parte.

NFR-05 em si ("zero duplicidades internas em testes de concorrência; conflito externo detectável e reconciliável") é verificado por teste de concorrência no CI e pelo alerta de `needs_reconciliation`, não por SLO.

## Alertas

Severidade: **P1** aciona o plantão a qualquer hora; **P2** em horário comercial; **P3** vira ticket. Canais: e-mail e app mobile do Google Cloud no início; integrar com o chat da equipe quando houver.

| Alerta | Condição inicial | Sev. | Runbook |
|---|---|---|---|
| **Agente silencioso** | `inbound_pending_oldest_age_s > 300` para um tenant por 5 min (mensagem sem resposta nem handoff, agente ativo, fora de conversa pausada) | P1 | R4 |
| **Canal silencioso** | `last_inbound_age_s > 4 h` para um tenant entre 8h e 20h de Brasília, em tenant com média diária > 10 mensagens | P2 | R3 |
| Sweeper parado | Ausência de `sweeper_heartbeat` (emitido pelo `outbox-sweep`) por 3 min | P1 | R7 |
| Backlog do outbox | `outbox_pending_oldest_age_s > 300` por 5 min (P2); `> 900` (P1) | P1/P2 | R3, R7 |
| Dead letter | `outbox_dead_total` aumentou | P2 | R3, R7 |
| Task perdida | `outbox_enqueued_stale_total` aumentou (task descartada sem o handler marcar `dead`) | P1 | R3, R7 |
| Fila acumulando | Cloud Tasks `queue/depth > 100` em `agent-turns` ou `messages` por 10 min | P1 | R3 |
| Lembretes atrasados | `scheduled_jobs_overdue_total > 0` com atraso > 10 min | P2 | R7 |
| Reserva ambígua | `appointments_needs_reconciliation > 0` por 15 min | P2 | R2 |
| Reserva presa | `appointments_pending_provider_oldest_age_s > 120` | P2 | R2 |
| Agenda desconectada | `calendar_connection_broken == 1` (token revogado ou expirado) | P1 | R1 |
| Sync de agenda atrasado | `calendar_sync_lag_s > 1800` | P2 | R1 |
| Erro do Google Calendar | 429/5xx > 10% das chamadas em 15 min | P2 | R1 |
| Erro de LLM | `agent_llm_error_total` > 5% dos turnos em 10 min, ou latência p95 do LLM > 20 s | P1 | R4 |
| Falha de envio WhatsApp | `message_send_total{status=failed}` > 5% em 15 min, ou qualquer erro de pagamento/conta da WABA | P1 | R3 |
| Webhook rejeitado | `webhook_rejected_total` > 20 em 10 min (assinatura inválida) | P2 | R6 |
| Custo de LLM | Custo do dia de um tenant > 3× a média dos últimos 7 dias | P2 | R4 |
| Agente em loop | Mais de 8 tool calls por turno ou mais de 20 respostas enviadas na mesma conversa em 10 min | P1 | R4 |
| Tentativa cross-tenant | `cross_tenant_denied_total > 0` | P2 | R6 |
| Duplicidade detectada | `usage_duplicate_detected_total > 0` ou violação de índice único de dedup logada como erro | P3 | R7 |
| 5xx da api/web | > 2% por 5 min | P1 | — |
| Latência da api | p95 > 1 s por 10 min (exceto SSE) | P2 | — |
| Burn rate do SLO | Consumo de 2% do budget mensal em 1 h | P1 | — |
| Cloud SQL | CPU > 80% por 15 min; disco > 80%; conexões > 80% de `max_connections` | P2 | — |
| Uptime | Uptime check de `web`, `api` e `webhooks` (`/health`) falha em 2 regiões. Não usar `/healthz`: o Cloud Run reserva caminhos terminados em `z` | P1 | — |
| Gasto de anúncios (P1) | `ads_spend_sync_lag_s > 21600` ou teto atingido | P1 | R5 |
| Orçamento GCP | 50%, 90% e 100% do orçamento mensal do projeto | P3 | — |
| Provider de voz com erro (proposta) | `tts_fallback_total{reason=provider_error}` ou falha de ligação > 5% em 15 min | P2 | R9 |
| Ligações não atendidas pelo agente acima do normal (proposta) | `call_total{status=rejected\|failed}` > 3× a média de 7 dias para um tenant (a Meta restringe número com baixa taxa de atendimento) | P2 | R9 |
| Custo de voz fora do normal (proposta) | `voice_cost_micros_total` diário > 3× a média de 7 dias | P3 | R9 |
| Calling restrito pela Meta (proposta) | `channel_accounts.calling_status = restricted` | P2 | R9 |
| Clone não apagado no provider (proposta) | `voice-clone-delete` em `dead` | P2 | R9 |

O canal silencioso pega o caso do webhook que deixa de chegar (URL errada no app Meta, app desativado, cobrança). O agente silencioso pega o caso em que a mensagem chega e ninguém responde. Como a causa da queda de outubro não foi identificada, a expectativa é que um dos dois a teria detectado; não há como confirmar.

## Runbooks

Os oito do PRD 12.3. R9 é extra (proposta). Cada runbook vira um arquivo em `docs/runbooks/` quando o serviço correspondente existir; a lista abaixo fixa numeração e escopo.

| # | Runbook (PRD 12.3) | Alertas | Primeiros passos |
|---|---|---|---|
| R1 | Calendário indisponível ou token revogado | Agenda desconectada, sync atrasado, erro do Google | Ver código do erro; se `invalid_grant`, avisar a clínica para reconectar; agente passa a não oferecer horários daquela agenda até reconectar |
| R2 | Reserva em `needs_reconciliation` | Reserva ambígua, reserva presa | Consultar o evento no provider pelo `provider_event_id` ou token de correlação; aplicar a transição; nunca recriar evento às cegas |
| R3 | WhatsApp com webhook ou fila falhando | Canal silencioso, backlog, fila acumulando, falha de envio, dead letter | Conferir URL e assinatura do webhook no app Meta da clínica, status da WABA e forma de pagamento; reprocessar dead letters após corrigir |
| R4 | Agente em loop ou com falha de segurança | Agente silencioso, erro de LLM, custo, loop | Kill switch do agente para o tenant (handoff para humano); ver trace do turno; voltar versão de policy ou trocar provider de LLM |
| R5 | Campanha excedendo limiar ou métricas defasadas | Gasto de anúncios | Pausar campanha pelo adapter; confirmar status no provider |
| R6 | Isolamento entre tenants / incidente de vazamento | Tentativa cross-tenant, webhook rejeitado | Preservar logs; identificar rota e ator; seguir plano de incidente LGPD ([seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md)) |
| R7 | Job reprocessado em duplicidade | Sweeper parado, lembretes atrasados, duplicidade | Ver `dedup_key` e histórico de tentativas; checar se houve efeito externo duplicado; corrigir handler para idempotência |
| R8 | Pedido de exclusão ou exportação de dados | — (sob demanda) | Fluxo em [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md) |
| R9 | Voz e ligações (proposta, extra ao PRD 12.3) | Provider de voz com erro, ligações não atendidas, custo de voz, calling restrito, clone não apagado | Kill switch `voice` ou `calls` do tenant (o agente segue por texto); conferir status do provider e o SIP do número na Meta; para clone, reexecutar o delete e registrar a evidência |

Runbooks extras da infra GCP: restore por PITR do Cloud SQL, rollback de revisão do Cloud Run ([ambientes-e-deploy.md](ambientes-e-deploy.md#rollback)), rotação de chave KMS e de segredos.
