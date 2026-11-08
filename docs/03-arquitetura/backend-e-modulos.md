# Backend e módulos

Estrutura proposta do backend: pacote Python `autosales`, um monolito modular servido por três entrypoints (`api`, `webhooks`, `worker`). Base: PRD seções 0, 2, 5.1, 6 e 12; decisão em [ADR-0003](../adr/0003-modular-monolith-fastapi.md).

## Stack

| Item | Escolha | Observação |
|---|---|---|
| Linguagem | Python 3.12+ | |
| HTTP | FastAPI + Pydantic v2 | OpenAPI gerado do código |
| Banco | SQLAlchemy 2 (async) + asyncpg | Sem ORM mágico em domínio: repositórios explícitos |
| Migrações | Alembic | Executadas por Cloud Run Job, nunca no boot do serviço |
| Cliente HTTP | httpx | Timeouts explícitos em todo adapter |
| Config | pydantic-settings | Segredos vêm do Secret Manager como variáveis do Cloud Run |
| Telemetria | OpenTelemetry | Exporta para Cloud Trace; logs JSON para Cloud Logging |
| Pacotes | uv (workspace) | Ver [monorepo](../04-infra/monorepo.md) |
| Lint e formato | `uvx ruff check`, `uvx ruff format` | |
| Fronteiras | import-linter no CI | Garante as regras de dependência abaixo |
| Testes | pytest + Postgres real (container) | RLS e locks não se testam com SQLite |

## Módulos

Um módulo por contexto do PRD (seção 2). O nome do pacote é o identificador em inglês.

| Módulo (`autosales.modules.*`) | Contexto PRD | Responsabilidades | Tabelas próprias (resumo) |
|---|---|---|---|
| `identity` | Identity & Tenancy | Tenants, usuários, memberships, convites, RBAC, quotas, sessão | `tenants`, `users`, `memberships`, `invites`, `support_grants` |
| `clinic_config` | Clinic Configuration | Clínica, serviços, profissionais, horários, buffers, FAQ, catálogo aprovado com versões | `clinics`, `services`, `professionals`, `service_professionals`, `availability_policies`, `faq_entries`, `config_versions` |
| `channels` | Channel Gateway | Contas de canal, verificação de webhook, normalização, envio, templates, mídia, status de entrega, janela de 24h e elegibilidade de envio | `channel_accounts`, `channel_sessions`, `message_templates`, `provider_event_dedup`, `inbound_events`, `pending_delivery_status`, `media_objects` |
| `conversations` | Conversation & Agent | Conversas, mensagens, handoff, estado curto, agent runtime, copilot, sandbox | `conversations`, `messages`, `conversation_state`, `conversation_reads`, `handoffs`, `agent_turns`, `tool_calls` |
| `scheduling` | Scheduling | Disponibilidade, intents, reserva, remarcação, cancelamento, reconciliação, comparecimento | `appointments`, `appointment_intents`, `calendar_mappings`, `calendar_busy_blocks` |
| `crm` | CRM | Contatos, identidades por canal, oportunidades, funis, timeline, tarefas da equipe | `contacts`, `contact_channel_identities`, `opportunities`, `pipelines`, `pipeline_stages`, `staff_tasks` |
| `messaging_automation` | Messaging Automation | Lembretes, follow-ups, nudges, inatividade, `scheduled_jobs` | `scheduled_jobs`, `automation_rules` |
| `marketing` | Marketing | Briefs, rascunhos, aprovações, campanhas, budgets, sync de métricas (P1) | Tabelas de PRD 5.3 |
| `analytics` | Attribution & Analytics | Origem do lead, atribuição, projeções, funil, relatórios | `lead_sources`, `attribution_touches`, projeções `*_daily` |
| `billing` | Billing & Usage | Planos, assinatura Stripe, franquias, medição | `subscriptions`, `usage_records` |
| `policy` | Policy & Compliance | Persona e policy versionadas, `PolicyDecisionService`, kill switches, consentimento, auditoria | `agent_personas`, `agent_policies`, `kill_switches`, `consent_records`, `audit_logs` |
| `integrations` | Integrations | OAuth, credenciais cifradas (`credential_ref`), adapters de provider (inclusive `EmailSender`), mapeamento de erros | `integration_credentials`, `calendar_connections`, `ad_account_connections` |

Infra compartilhada (não é contexto de negócio) fica em `autosales.core`: config, sessão de banco e tenancy, IDs, erros, outbox, idempotência, enfileiramento, auth, telemetria, relógio.

Nomes de tabela e campos detalhados em [dados-e-tenancy.md](dados-e-tenancy.md).

## Regras de dependência

1. Um módulo só importa de outro módulo pelo seu `public.py` (application interface). `domain/`, `infra/` e `http/` de outro módulo são proibidos.
2. Nenhum módulo grava em tabela de outro. Leitura cruzada também passa pelo `public.py`.
3. Efeito assíncrono entre módulos vai por evento na outbox, não por chamada direta.
4. O grafo de dependências síncronas é acíclico. Quem precisa compor dois módulos que não se conhecem é o entrypoint.
5. `core` não importa nenhum módulo.

Dependências síncronas permitidas (proposta inicial; o import-linter guarda esta tabela):

| Módulo | Pode chamar |
|---|---|
| `conversations` | `clinic_config`, `scheduling`, `crm`, `policy`, `channels`, `integrations` (LLM) |
| `scheduling` | `clinic_config`, `policy`, `integrations` (CalendarProvider) |
| `messaging_automation` | `channels`, `policy`, `clinic_config`, `integrations` (`EmailSender`), `conversations` (só leitura de `ai_mode`, para suspender jobs em handoff) |
| `channels` | `integrations`, `policy` (consentimento, opt-out, kill switch). Janela de 24h é tabela própria (`channel_sessions`) |
| `marketing` | `clinic_config`, `policy`, `integrations` (AdPlatform), `analytics` (agregados) |
| `crm`, `analytics`, `billing` | Só `core`. São chamados pelo entrypoint na composição do inbound e recebem o resto por eventos |
| `identity` | `integrations` (só `EmailSender`, para convites) |
| `policy`, `integrations`, `clinic_config` | Só `core` |

Composições no entrypoint:

| Handler | Sequência |
|---|---|
| `webhooks` WhatsApp | `channels.public.verify_and_parse()` e `channels.public.record_raw_inbound()`: grava `provider_event_dedup`, `inbound_events` e outbox. Nada mais |
| `worker` `/tasks/inbound-process` | `channels.public.touch_session()` (janela 24h), `crm.public.upsert_contact()`, `conversations.public.record_inbound()`, `analytics.public.record_touch()` (origem), na mesma transação. Agenda `agent-turn` e, se houver mídia, `media-prepare` |
| `worker` `/tasks/message-send` | Para mensagem do agente, `conversations.public.agent_send_allowed()` (`ai_mode = auto`); depois `channels.public.send()`, que checa janela, consentimento, opt-out e kill switch |

`channels` não conhece `conversations`, e `conversations` usa `channels.public.send()` só via outbox.

## Camadas dentro de um módulo

```text
modules/scheduling/
  public.py        # interface para outros módulos e entrypoints (funções e DTOs Pydantic)
  domain/          # entidades, state machines, regras puras. Sem I/O
  application/     # casos de uso: abrem transação, chamam domain e repositórios, gravam outbox
  infra/           # repositórios SQLAlchemy, adapters de provider
  http/            # routers FastAPI (api) e handlers de task (worker)
  events.py        # schemas dos eventos que o módulo publica (versionados)
```

Regras:

- `domain` não importa SQLAlchemy, FastAPI nem httpx.
- `application` recebe repositórios e adapters por parâmetro (injeção simples por função; sem container de DI).
- `http` não contém regra de negócio: valida entrada, chama `application`, traduz erro.
- Módulos pequenos podem começar com arquivos (`domain.py`, `service.py`) e virar pasta quando crescerem.

## Estrutura de pastas proposta

```text
apps/api/
  pyproject.toml              # membro do uv workspace
  alembic.ini
  migrations/                 # Alembic, uma linha de migrações para o schema todo
  src/autosales/
    core/
      config.py  db.py  tenancy.py  ids.py  errors.py  outbox.py
      idempotency.py  tasks.py  auth.py  telemetry.py  clock.py
    modules/
      identity/  clinic_config/  channels/  conversations/  scheduling/
      crm/  messaging_automation/  marketing/  analytics/  billing/
      policy/  integrations/
    entrypoints/
      api.py         # FastAPI pública /v1
      webhooks.py    # FastAPI de ingress externo
      worker.py      # FastAPI de tasks /tasks/* e crons /cron/*
      jobs/
        migrate.py   # alembic upgrade head
        etl_clinic.py  # ETL Supabase → Cloud SQL por clínica (ver 05-migracao)
  tests/
    unit/  integration/  contract/   # contract = fixtures de webhook e de provider
```

O layout do monorepo inteiro está em [monorepo.md](../04-infra/monorepo.md).

## Entrypoints

Mesma imagem de container. O comando define o papel.

| Serviço Cloud Run | Comando | Monta | Auth de entrada |
|---|---|---|---|
| `api` | `uvicorn autosales.entrypoints.api:app` | Routers `http/` de cada módulo sob `/api/v1`, SSE `/api/v1/stream` | Cookie de sessão Identity Platform; RBAC por rota |
| `webhooks` | `uvicorn autosales.entrypoints.webhooks:app` | `/webhooks/whatsapp/{channel_account_id}`, `/webhooks/google/calendar`, `/webhooks/meta/...`, `/webhooks/stripe` | Assinatura do provider. Sem sessão de usuário |
| `worker` | `uvicorn autosales.entrypoints.worker:app` | `/tasks/{kind}`, `/cron/{name}` | Token OIDC do Cloud Tasks/Scheduler; Cloud Run sem acesso público, `run.invoker` só para as service accounts das filas |
| Job `migrate` | `python -m autosales.entrypoints.jobs.migrate` | | Service account de migração (dono do schema) |

O `webhooks` faz o mínimo: verifica, deduplica, grava o evento bruto normalizado, enfileira e responde. Contato, conversa, janela, origem, download de mídia, LLM e chamadas a provider ficam no `worker`. Isso mantém o ack abaixo de 2s (NFR-02), isola a superfície pública e permite um papel de banco restrito (`autosales_ingress`, [dados](dados-e-tenancy.md#rls), [segurança](seguranca-e-lgpd.md#webhooks-isolados)).

**Prefixo de rota.** A `api` monta tudo em `/api/v1`, nos três ambientes. O PRD (6.1) escreve `/v1/...`; aqui o caminho completo é `/api/v1/...`. O Load Balancer encaminha `app.<domínio>/api/*` para a `api` sem reescrever caminho. Staging tem o mesmo Load Balancer. Em local, o `next.config` do `web` repassa `/api/:path*` para a `api` local com o mesmo caminho ([frontend](frontend.md#auth-com-identity-platform)). Uma forma só, sem `root_path` nem `urlRewrite`.

## Transações e tenancy

Todo caso de uso roda em uma transação com o tenant fixado:

```python
async with tenant_tx(tenant_id) as tx:   # BEGIN; SELECT set_config('app.tenant_id', :tenant_id, true)
    appt = await repo.get(tx, appointment_id)
    ...
    await outbox.add(tx, event)           # mesma transação
# COMMIT; em seguida, ainda dentro da request, cria as tasks que a transação gerou
```

- `SET LOCAL` não aceita parâmetro de bind. `set_config(..., true)` tem o mesmo escopo de transação e aceita. Interpolar o tenant em string SQL é proibido.
- Na `api`, o `tenant_id` vem da membership ativa da sessão. No `webhooks`, da função `resolve_channel_account` ([dados](dados-e-tenancy.md#operações-cross-tenant)). No `worker`, do payload da task, que foi gerado pelo próprio sistema. Nunca do corpo enviado pelo cliente (PRD 6.1).
- Repositórios também filtram por `tenant_id`. RLS é a segunda barreira, não a única.
- Detalhes de RLS e papéis de banco em [dados-e-tenancy.md](dados-e-tenancy.md#rls).

## Outbox e filas

Decisão em [ADR-0008](../adr/0008-filas-outbox-cloud-tasks.md). Resumo do mecanismo:

```mermaid
flowchart LR
  TX[Transação de negócio] -->|INSERT outbox<br/>status=pending| OB[(outbox)]
  TX -->|COMMIT| AC[antes de responder:<br/>create_task nome=hash dedup_key]
  AC -->|ok ou ALREADY_EXISTS| EN[status=enqueued]
  AC -->|falhou| P[fica pending]
  SW[Cloud Scheduler 1/min<br/>/cron/outbox-sweep] -->|pending > 30s| AC
  SW -->|enqueued além da janela de retry| DEAD
  CT[Cloud Tasks] -->|POST /tasks/kind| H[handler idempotente]
  H -->|consumer_dedup + efeito<br/>na mesma tx| DONE[status=done]
  H -->|retry count = max_attempts - 1 e falhou| DEAD[status=dead + alerta]
```

| Campo de `outbox` | Uso |
|---|---|
| `id` (UUIDv7), `tenant_id` | |
| `kind` | Tipo da task (`agent-turn`, `message-send`, `appointment-booked`...) e fila de destino |
| `dedup_key` | Único. O nome da task no Cloud Tasks é um hash dele (sha256 truncado) |
| `payload` | IDs e dados mínimos. Sem conteúdo de mensagem |
| `schedule_at` | Para tasks com atraso (debounce do agente) |
| `status` | `pending`, `enqueued`, `done`, `dead` |
| `attempts`, `last_error_code` | Diagnóstico |

Regras:

- **Enfileirar antes de responder.** A task é criada depois do commit e antes de a request devolver a resposta, em `api`, `webhooks` e `worker`. No Cloud Run a CPU é estrangulada depois da resposta, então nada de `BackgroundTasks` do FastAPI para enqueue. A chamada leva dezenas de ms e cabe no orçamento de 2s do NFR-02. O sweeper é só rede de segurança.
- **Nome da task = hash da `dedup_key`.** Hash evita prefixo sequencial (UUIDv7 ordenado por tempo aumenta latência no Cloud Tasks). O Cloud Tasks recusa nome repetido por até cerca de 1h a 24h após a execução; `ALREADY_EXISTS` no `create_task` conta como sucesso no reenvio do sweeper. A dedup permanente é `consumer_dedup` `(consumer, event_id)`, gravada na mesma transação do efeito, e `agent_turns.id` para turnos. Nunca o nome da task.
- **Sem DLQ nativa no Cloud Tasks.** As filas não usam `max_retry_duration`; o limite é `max_attempts`. O handler compara `X-CloudTasks-TaskRetryCount` com `max_attempts` lido da mesma config do Terraform; na última tentativa marca `dead`, registra o erro e retorna 2xx.
- **Task perdida sem `dead`.** Timeout do handler, OOM, crash da instância ou 5xx da plataforma na última tentativa fazem o Cloud Tasks apagar a task sem o handler marcar nada. O `outbox-sweep` também procura `enqueued` mais antigo que `schedule_at` + janela máxima de retry da fila: marca `dead` e alerta. `dead` tem replay manual pelo admin.
- **Retry:** backoff exponencial configurado por fila no Terraform. Erro `retryable=false` responde 2xx com `dead` direto, para não queimar tentativas.
- **Filas iniciais:** `agent-turns`, `messages` (inclui `inbound-process`, `media-prepare` e `message-send`), `scheduling`, `automation`, `default`. `marketing` no P1. Cada fila com taxa máxima própria para proteger o provider. Parâmetros em [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks).
- **Jobs agendados** (lembretes, follow-ups, expiração de hold) ficam em `scheduled_jobs (status, due_at)`. Um cron por minuto move os vencidos para a outbox. Cancelar um lembrete é um `UPDATE` de status, sem caçar task no Cloud Tasks.
- **Pub/Sub** só quando houver fan-out real para vários consumidores independentes. Temporal fora do P0 (ADR-007 do PRD).

### Crons (Cloud Scheduler → `worker /cron/*`)

A lista completa (nome, horário, o que faz, o que substitui) fica só em [gcp-topologia](../04-infra/gcp-topologia.md#cloud-scheduler). Do lado do backend, cada nome é um handler em `/cron/{name}`: `outbox-sweep`, `scheduled-jobs-sweep`, `calendar-reconcile`, `calendar-watch-renew`, `templates-sync`, `inactivity-mark-lost`, `kpi-alerts`, `projections-rebuild`, `retention-purge`, `dedup-cleanup` (limpeza de `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys` e `pending_delivery_status`, [retenção](dados-e-tenancy.md#retenção)) e `ads-sync` (P1).

## Idempotência

| Ponto | Chave | Onde |
|---|---|---|
| Webhook de provider | `(provider, channel_account_id, provider_event_id)` | Índice único em `provider_event_dedup` |
| Status de entrega | `provider_message_id` + regra de não rebaixar status | `channels` (como `apply_message_status` hoje). `wamid` ainda desconhecido: vai para `pending_delivery_status` e é aplicado quando o `wamid` for gravado |
| Mutação HTTP crítica | `(tenant_id, operation_type, Idempotency-Key)` | Tabela `idempotency_keys` com `request_hash` e resposta |
| Ação do agente | Chave determinística `(tenant, contact, action, service, slot_id)` | `appointment_intents.idempotency_key` ([agent runtime](agent-runtime.md#retry-de-turno)) |
| Turno do agente | `agent_turns.id` derivado da task | Único em `agent_turns`; `tool_calls` único por `(turn_id, seq)` |
| Consumidor de evento | `(consumer, event_id)` | `consumer_dedup` |
| Task | Hash da `dedup_key` | Nome da task no Cloud Tasks. Dedup de curto prazo apenas |
| Envio de mensagem | `outbound_key` por job ou turno + `send_state` | `messages` de saída, único por tenant. Ver abaixo |

**Envio ao WhatsApp não é idempotente no provider.** A Cloud API não aceita chave de idempotência. `outbound_key` só deduplica a linha no banco. Regra do `message-send`:

1. Transação própria grava `messages.send_state = sending` antes da chamada.
2. Chamada à Graph API fora de transação.
3. Transação grava `wamid` e `send_state = sent`, e aplica status que estiver em `pending_delivery_status`.
4. Em retry, linha em `sending` sem `wamid` é ambígua: não reenvia sozinha. Vira `ambiguous`, aparece no console com opção de reenviar, e conta em métrica. Risco aceito: na dúvida, a plataforma prefere não mandar duas vezes ao paciente.

Detalhe do lado do provider em [integrações](integracoes.md#whatsapp-cloud-api).

Mesma chave com corpo diferente retorna `409 IDEMPOTENCY_CONFLICT` (PRD 6.3).

## Convenção de erros

Formato de resposta do PRD 6.1:

```json
{ "error": { "code": "SLOT_UNAVAILABLE", "message": "O horário não está mais disponível.", "retryable": false, "correlation_id": "..." } }
```

- `core/errors.py` define `AppError(code, http_status, retryable, message)`. Cada módulo declara seus códigos em um enum.
- `correlation_id` é o trace ID do OpenTelemetry. Aparece no log e na resposta.
- `message` é segura para exibir ao usuário em pt-BR. Detalhe técnico vai só para o log, sem PII.
- Erros de provider são mapeados no adapter para códigos estáveis (`PROVIDER_UNAVAILABLE`, `PROVIDER_AUTH_REVOKED`, `CHANNEL_POLICY_BLOCKED`, `WINDOW_EXPIRED`...). O código cru do provider fica em `metadata` do log.
- O enum de códigos entra no OpenAPI para o frontend tratar por código, não por texto.

| HTTP | Uso |
|---|---|
| 400 | Payload inválido (Pydantic) |
| 401 / 403 | Sem sessão / sem papel |
| 404 | Recurso inexistente **ou de outro tenant** (não revelar existência) |
| 409 | Conflito: slot, versão (`version` otimista), idempotência |
| 422 | `POLICY_DENIED` e regras de negócio |
| 202 | Aceito com estado pendente (`needs_reconciliation`, ou ação de agenda do console processada no `worker`) |

## OpenAPI e cliente TypeScript

1. FastAPI gera o schema da `api`. Rotas de `webhooks` e `worker` ficam fora do schema público.
2. Um comando exporta `openapi.json` para `packages/api-client/`.
3. `openapi-typescript` gera os tipos; o cliente usa `openapi-fetch`. Nada escrito à mão.
4. O CI regenera e falha se houver diff não commitado. Mudança de contrato aparece no PR.

`operation_id` estável por rota (`module_action`), para nomes legíveis no cliente.

## Mapeamento das edge functions atuais

Cada edge function vira um caso de uso em um módulo. Inventário atual em [arquitetura atual](../01-estado-atual/arquitetura-atual.md).

| Edge function | Módulo alvo | Forma |
|---|---|---|
| `inbox-ingest` | `channels` + `conversations` | Rota no `webhooks` + tasks `inbound-process` e `media-prepare` |
| `whatsapp-send`, `whatsapp-send-media`, `whatsapp-send-template` | `channels` | `POST /api/v1/conversations/{id}/messages` + task `message-send` |
| `wa-status` | `channels` | Rota no `webhooks` |
| `wa-typing` | `channels` | Chamada no início do turno do agente e ao abrir conversa no console |
| `submit-template`, `refresh-templates` | `channels` | API + cron `templates-sync` + webhook de status de template |
| `admin-connect-whatsapp` | `channels` + `integrations` | Área admin; depois Embedded Signup ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| `available-slots`, `book-evaluation`, `manage-appointment` | `scheduling` | Tools do agente (no `worker`). No console, disponibilidade lê `calendar_busy_blocks`; reservar, remarcar e cancelar viram task no `worker` com resposta 202 ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)) |
| `request-human` | `conversations` | Tool `request_handoff` + API |
| `crm-move`, `classify-conversation`, `save-lead-name` | `crm`, `conversations` | Tools do agente com escopo limitado |
| `suggest-reply` | `conversations` | Copilot no runtime, sem tools com efeito |
| `send-nudges`, `send-followups`, `create-reminder-tasks` | `messaging_automation` | `scheduled_jobs` |
| `kpi-alert-check` | `analytics` | Cron |
| `send-meta-conversion` | `marketing` (adapter em `integrations`) | Consumidor do evento definido em D2 (`appointment.booked`, `appointment.confirmed` ou `appointment.attended`), ver [integrações](integracoes.md#meta-conversions-api) |
| `meta-ads-sync`, `meta-ads-analyze` | `marketing` | P1 |

Triggers de banco que hoje fazem regra de negócio (`trg_crm_new_conversation`, `trg_advance_opp_on_reply`, `trg_sync_opp_from_status`, `trg_sync_conversation_tags`, `handle_new_user`) viram consumidores de eventos em `crm` e caso de uso de onboarding em `identity`. Trigger fica só para coisas mecânicas (`updated_at`, `NOTIFY`).
