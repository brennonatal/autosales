# Topologia no GCP

Projetos, região, rede e a lista de recursos por ambiente da plataforma `autosales` no Google Cloud. **Aceito** (ACE-02, 10/11/2026); itens VAL-* abertos podem reabrir um ponto. Decisões de base em [ADR-0001](../adr/0001-migracao-total-para-gcp.md), [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md) e [ADR-0006](../adr/0006-cloud-run-como-compute.md).

## Projetos

| Projeto | Conteúdo | Quem acessa |
|---|---|---|
| `autosales-ops` | Bucket de state do Terraform, Artifact Registry, Workload Identity Federation do GitHub, service accounts de CI | CI e dono da infra |
| `autosales-staging` | Ambiente de staging completo | Equipe de engenharia |
| `autosales-prod` | Produção | CI, plantão com acesso break-glass |

- IDs de projeto são globais. Se `autosales-prod` estiver ocupado, usar sufixo (ex.: `autosales-prod-01`) e manter o nome lógico nos docs.
- Uma conta de faturamento, com orçamento e alerta por projeto (ver [custos.md](custos.md)).
- Staging e prod não compartilham nada além do Artifact Registry e do state. Um erro em staging não alcança dados de prod.

## Região

`southamerica-east1` (São Paulo) para dados e compute: Cloud SQL, Cloud Run, Cloud Tasks, Cloud Scheduler, GCS, KMS, Secret Manager e Artifact Registry. O Supabase da v0 também roda em `sa-east-1` ([dados-atuais.md](../01-estado-atual/dados-atuais.md)).

Exceções conhecidas:

| Serviço | Localização | Situação |
|---|---|---|
| HTTPS Load Balancer, Cloud Armor | Global (borda) | Termina TLS na borda; não armazena dados |
| Identity Platform | Sem escolha de região documentada | **A verificar** onde ficam os dados de usuário. Registrar em [ADR-0009](../adr/0009-identity-platform.md) |
| Cloud Logging: `_Default` | O bucket `_Default` nasce em `global` com o projeto e a localização de um bucket não muda depois | O Terraform cria por projeto um bucket de logs `autosales-logs` em `southamerica-east1` e redireciona o sink `_Default` para ele (equivalente a `gcloud logging sinks update _Default`). O bucket `_Default` original fica sem gravação. Alternativa: definir a localização padrão de storage na organização ou pasta **antes** de criar os projetos, o que exige uma GCP Organization (passo de bootstrap) |
| Cloud Logging: `_Required` | Fica na localização original (`global`) | **Exceção**: logs de auditoria de atividade de admin e de eventos de sistema. Não contêm conteúdo de conversa. Registrar em [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md) |
| Provedores de LLM | Depende do provider | Ver [ADR-0012](../adr/0012-provider-de-llm.md) |
| Provider de voz (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) | M4: Google Cloud TTS em endpoint regional (`us` ou `eu`; sem Brasil). M5: ElevenLabs nos EUA | **Exceção** aceita com salvaguardas: sem retenção e sem treino (ZRM no Enterprise), DPA com as cláusulas da ANPD (JUR-27, decidido em 11/11/2026; [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md#pontos-a-validar)) |

Backup só em `southamerica-east1` até o M4 (DEC-35, opção A, 10/11/2026); reavaliar no M4. Cópia em outra região só depois da análise de transferência internacional ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md)).

## Rede

Uma VPC por projeto de ambiente. Sem VPC compartilhada até haver mais de dois ambientes.

| Item | Configuração |
|---|---|
| VPC | `autosales-vpc`, modo custom |
| Sub-rede | `run-egress`, `southamerica-east1`, `/24`. Direct VPC egress consome IPs por instância do Cloud Run; a folga evita esgotar a faixa no escalonamento |
| Private Services Access | Faixa alocada `/20` para o peering do Cloud SQL |
| Cloud SQL | Somente IP privado. Sem IP público |
| Saída do Cloud Run | Direct VPC egress com `egress=private-ranges-only`. Tráfego para o Cloud SQL passa pela VPC; tráfego para Meta, Google e LLM sai direto pela internet |
| Cloud NAT | **Não criar agora.** Só se algum provider exigir IP fixo de saída (allowlist). Nesse caso: `egress=all-traffic`, Cloud NAT com IP estático reservado |
| Firewall | Padrão negar entrada. Nenhuma VM |

Conexão ao banco: Cloud SQL Python Connector com `ip_type=PRIVATE` e IAM database authentication, sem senha. Cada service account é um usuário IAM do Cloud SQL e recebe só os papéis de banco de que precisa (`GRANT autosales_app TO ...`). Papéis (`autosales_migrator`, `autosales_app`, `autosales_ingress`, `autosales_readonly`) e regras de RLS em [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md).

| Service account | Papéis de banco |
|---|---|
| `sa-api` | `autosales_app` |
| `sa-webhooks` | `autosales_ingress` (resolução de tenant por função `SECURITY DEFINER`) |
| `sa-worker` | `autosales_app` (sweepers por função `SECURITY DEFINER`) |
| `sa-voice` (proposta, M5) | `autosales_app` (resolução do token por `resolve_voice_agent_token`) |
| `sa-migrator` | `autosales_migrator` |

## Diagrama

```mermaid
flowchart LR
  subgraph Internet
    U[Equipe da clínica / admin]
    META[WhatsApp Cloud API / Meta]
    GOOG[Google Calendar]
    LLM[Provider de LLM]
    VOZ[Provider de voz<br/>proposta]
  end

  subgraph prod[autosales-prod / southamerica-east1]
    LB[HTTPS LB global + Cloud Armor]
    WEB[Cloud Run: web]
    API[Cloud Run: api]
    WH[Cloud Run: webhooks]
    WRK[Cloud Run: worker<br/>ingress interno]
    VC[Cloud Run: voice<br/>proposta]
    TQ[Cloud Tasks]
    SCH[Cloud Scheduler]
    JOB[Cloud Run Jobs<br/>migrate]
    SQL[(Cloud SQL Postgres 16<br/>HA a partir do go-live, IP privado)]
    GCS[(GCS privado)]
    KMS[Cloud KMS]
    SM[Secret Manager]
    IDP[Identity Platform]
  end

  subgraph ops[autosales-ops]
    AR[Artifact Registry]
    TF[(GCS: tfstate)]
    WIF[Workload Identity Federation]
  end

  GH[GitHub Actions] --> WIF
  WIF --> AR
  WIF --> JOB
  U --> LB
  META -->|webhook| LB
  GOOG -->|push| LB
  LB --> WEB
  LB --> API
  LB --> WH
  WEB -->|server-side via app.dominio/api| LB
  U -. login .-> IDP
  API --> SQL
  WH --> SQL
  WH --> TQ
  API --> TQ
  SCH --> WRK
  TQ --> WRK
  WRK --> SQL
  WRK --> GCS
  WRK --> META
  WRK --> GOOG
  WRK --> LLM
  VOZ --> LB
  LB --> VC
  VC --> SQL
  VC --> TQ
  VC --> LLM
  WRK --> VOZ
  API --> GCS
  API --> KMS
  WH --> KMS
  WRK --> KMS
  API --> SM
  WRK --> SM
  JOB --> SQL
  AR -. imagens .-> WEB
  AR -. imagens .-> API
```

## Recursos por ambiente

Staging tem a mesma forma de prod, com tamanhos menores, sem HA e sem Cloud Armor. Inclui o load balancer, para que login, cookie e SSE funcionem como em prod. Nomes abaixo sem prefixo de projeto.

### Cloud Run: serviços

`api`, `webhooks`, `worker` e o `voice` proposto usam a **mesma imagem** do backend com entrypoints ASGI diferentes. Cada entrypoint monta só os seus routers, então uma rota da `api` não existe no serviço `webhooks`. Layout em [monorepo.md](monorepo.md).

| Serviço | Papel | Ingress (staging e prod) | Auth do Cloud Run | Staging | Prod (inicial) |
|---|---|---|---|---|---|
| `web` | Next.js standalone: console da clínica e área admin | `internal-and-cloud-load-balancing` | público (`allUsers` invoker); auth na aplicação | min 0, max 2, 1 vCPU, 512 MiB | min 1, max 5, 1 vCPU, 1 GiB |
| `api` | FastAPI autenticada, SSE do inbox | `internal-and-cloud-load-balancing` | público; cookie de sessão do Identity Platform validado na aplicação | min 0, max 2, 1 vCPU, 512 MiB, concorrência 80, timeout 3600 s | min 1, max 4, 1 vCPU, 1 GiB, concorrência 200 (conexões SSE ociosas contam como requisição), timeout 3600 s |
| `webhooks` | Recebe WhatsApp, Google, Meta, Asaas e Autentique; valida assinatura, persiste, enfileira, responde | `internal-and-cloud-load-balancing` | público; assinatura do provider validada na aplicação | min 0, max 2, 1 vCPU, 512 MiB | min 1 (ack p95 < 2 s, NFR-02), max 4, timeout 30 s |
| `worker` | Recebe tasks do Cloud Tasks e chamadas do Cloud Scheduler | `internal` | privado; só `sa-tasks-invoker` tem `run.invoker` | min 0, max 3, 1 vCPU, 1 GiB, concorrência 10 | min 0, max 8, 1 vCPU, 1 GiB, concorrência 10, timeout 600 s |
| `voice` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), M5) | Endpoint do agente em ligação (Custom LLM do provider de voz): chama o LLM e enfileira as tools para o `worker` | `internal-and-cloud-load-balancing` | público; token por agente validado na aplicação | min 0, max 1, 1 vCPU, 512 MiB, concorrência 20, timeout 60 s | min 1 só depois que a primeira clínica ligar as ligações, max 2, 1 vCPU, 512 MiB, concorrência 20, timeout 60 s |
| `worker-media` (P3, proposta, [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md)) | Mesmo entrypoint do `worker`, com mais CPU e memória, só para a fila `content-render`: montagem de vídeo com FFmpeg e, com a edição de vídeo (proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)), render por proporção, capa e prévia | `internal` | privado; só `sa-tasks-invoker` tem `run.invoker` | min 0, max 1, 2 vCPU, 2 GiB, concorrência 1 | min 0, max 2, 2 vCPU, 2 GiB, concorrência 1, timeout 900 s. Valores a medir no VAL-50 e, com a edição, no VAL-51 |

Notas:

- `internal` aceita Cloud Tasks e Cloud Scheduler do **mesmo projeto**, desde que usem a URL `run.app` padrão. Por isso o `worker` não passa pelo load balancer.
- **Caminho `web` → `api`.** Chamadas server-side do Next.js (guarda de sessão, primeira carga em server components) vão pela URL pública do load balancer (`https://app.<dominio>/api/...`), repassando o cookie de sessão do usuário. Não usam a URL `run.app` da `api`: com ingress `internal-and-cloud-load-balancing`, uma chamada de outro serviço Cloud Run só conta como interna se sair pela VPC, e o `web` não tem Direct VPC egress. Alternativa, se a latência extra pesar: `web` com Direct VPC egress `all-traffic`, Private Google Access na sub-rede e token de identidade para a `api`.
- Staging usa o mesmo desenho, com hosts próprios (`app-staging.<dominio>`, `hooks-staging.<dominio>`). As URLs `run.app` de `web`, `api` e `webhooks` não aceitam tráfego direto. Motivo: `run.app` está na Public Suffix List, então em dois hosts `run.app` o cookie HttpOnly não seria compartilhado e o console precisaria de CORS e `withCredentials`, diferente de prod ([frontend.md](../03-arquitetura/frontend.md)).
- Timeout máximo de requisição do Cloud Run é 60 min; a `api` usa 3600 s nos dois ambientes. Timeout do backend do load balancer com serverless NEG para conexões longas: **a verificar**, item aberto em [ADR-0010](../adr/0010-realtime-sse-listen-notify.md#pontos-a-validar). Ao cair, o cliente reconecta e refaz as consultas da tela; não há replay de eventos ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).
- Orçamento de conexões com o Cloud SQL na seção [Cloud SQL](#orçamento-de-conexões). Os `max` acima já cabem nele; subir `max` exige refazer a conta.
- Separar `worker` em `worker-inbound`, `worker-scheduling` e `worker-marketing` só quando uma fila prejudicar a latência de outra. A divisão é por configuração de deploy, sem mudar código.
- Com ligações ligadas, o `worker` de prod passa a min 1: a tool da ligação vai por Cloud Tasks e não pode esperar cold start (proposta, VAL-46). Se o salto pelo Cloud Tasks estourar o NFR-17, a alternativa é o `voice` chamar o `worker` direto, com `run.invoker` para `sa-voice` e Direct VPC egress.
- O `worker-media` (P3, proposta) é a primeira separação do `worker` por fila: FFmpeg usa uma CPU inteira por vários segundos e não pode dividir instância com turno do agente. É só configuração de deploy e de destino da fila; usa a mesma SA do `worker`. As instâncias dele entram no [orçamento de conexões](#orçamento-de-conexões) do Cloud SQL, e o `sa-webhooks` ganha acesso aos segredos de webhook dos fornecedores de geração.
- A edição de vídeo (P3, proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)) aumenta a carga do `worker-media`: até três proporções por vídeo (um render cada), transições, legenda queimada, trilha com ducking e prévias em baixa resolução. Não cria serviço, fila nem SA. CPU, memória, `max`, timeout e concorrência da fila são revistos com o tempo e a memória por minuto de vídeo medidos no VAL-51; subir o `max` exige refazer o [orçamento de conexões](#orçamento-de-conexões). A transcrição da legenda não roda aqui: é chamada a provider, no `worker`, pela fila `content`.

### Cloud Run: jobs

| Job | Imagem | O que faz | Quando roda |
|---|---|---|---|
| `migrate` | backend | `python -m autosales.entrypoints.jobs.migrate` (`alembic upgrade head`) com o papel `autosales_migrator` | Antes de cada deploy ([ambientes-e-deploy.md](ambientes-e-deploy.md)) |
| `seed` | backend | `python -m autosales.entrypoints.jobs.seed`: dados sintéticos | Só staging |

Os jobs usam Direct VPC egress (`private-ranges-only`) para alcançar o IP privado do Cloud SQL e SA própria (`sa-migrator`). O `migrate` toma `pg_advisory_lock` antes do `alembic upgrade`, para que duas execuções simultâneas não colidam.

### Cloud SQL

| Item | Staging | Prod |
|---|---|---|
| Versão | PostgreSQL 16, edição Enterprise | Idem |
| Máquina | `db-g1-small` (shared core, sem SLA) | `db-custom-1-3840` (1 vCPU, 3,75 GB) no início; subir para 2 vCPU com carga |
| Disponibilidade | Zonal | Zonal até perto do go-live da clínica piloto; **HA regional** a partir do go-live (DEC-05, 10/11/2026) |
| Disco | SSD 10 GB, auto-crescimento | SSD 20 GB, auto-crescimento |
| Backups | Diários, 7 retidos | Diários, 30 retidos |
| PITR | Ligado, 3 dias de logs | Ligado, 7 dias de logs |
| Rede | IP privado | IP privado |
| Flags | `cloudsql.iam_authentication=on`, `max_connections=50`, `log_min_duration_statement=500`, `log_parameter_max_length=0`, `log_parameter_max_length_on_error=0` | Idem, com `max_connections=100` |
| Query Insights | Ligado | Ligado |
| Proteção | | `deletion_protection` no Terraform e na instância |

`log_parameter_max_length*=0`: no PostgreSQL 16 o padrão (-1) grava os valores dos parâmetros de bind junto com a query lenta ou com erro. Esses valores incluem telefone, nome e texto de mensagem, e iriam para o Cloud Logging. Com 0, o log mostra só a query. Para análise de queries lentas, Query Insights normaliza a consulta ([observabilidade.md](observabilidade.md#logs)).

`max_connections` fica explícito com o valor padrão do Cloud SQL para a memória do tier (50 para `db-g1-small`, 100 para 3,75 GB; **a verificar** na doc vigente). Assim a conta abaixo não muda sem aviso numa troca de tier.

### Orçamento de conexões

Regra: soma de `max instâncias × (pool + LISTEN)` de todos os serviços, mais jobs e reserva, abaixo de 80% de `max_connections` (limiar do alerta em [observabilidade.md](observabilidade.md#alertas)). Pool com `max_overflow=0`. Nenhum handler segura conexão durante chamada a LLM ou provider externo: abre transação curta antes, fecha, chama o provider, abre outra transação para gravar o resultado. Por isso o pool do `worker` é menor que a concorrência.

| Item | Staging | Prod |
|---|---|---|
| `api` | 2 inst. × (pool 2 + 1 LISTEN) = 6 | 4 inst. × (pool 4 + 1 LISTEN) = 20 |
| `webhooks` | 2 inst. × pool 2 = 4 | 4 inst. × pool 2 = 8 |
| `worker` | 3 inst. × pool 3 = 9 | 8 inst. × pool 4 = 32 |
| `voice` (proposta, M5) | 1 inst. × (pool 2 + 1 LISTEN) = 3 | 2 inst. × (pool 2 + 1 LISTEN) = 6 |
| Jobs (`migrate` 2; `seed` 2 só staging) | 4 | 2 |
| Reserva: superusuário do Cloud SQL, acesso humano (Cloud SQL Studio, proxy) | 10 | 10 |
| **Total** | **36 de 50 (72%)** | **78 de 100 (78%)** |

Com o `voice`, prod fica a 2 pontos do limiar de 80%: ligar ligações em prod pode pedir o Cloud SQL com 2 vCPU.

Para crescer: subir para 2 vCPU (o padrão de `max_connections` sobe com a memória) ou aumentar `max_connections` por flag acompanhando a memória. Revisar esta tabela a cada mudança de `max` nos serviços.

Restore testado é pré-requisito do go-live da clínica piloto (EP-38, NFR-09). RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026), registrados em [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md).

### Cloud Tasks

Valores iniciais, iguais em staging e prod. Limites relevantes do serviço:

- `schedule_time` no máximo **30 dias** no futuro. Não afeta lembretes: eles ficam em `scheduled_jobs` e só viram task quando vencem. `schedule_time` é usado para atrasos curtos, como o buffer do agente.
- Nome da task explícito deduplica: um nome usado, executado ou removido recentemente retorna `ALREADY_EXISTS`. A janela é curta e inconsistente na documentação (~1 h na referência da API, até 24 h na página de conceitos); não contar com mais de 1 h. A deduplicação durável fica no Postgres (`outbox`, `provider_event_dedup`, `consumer_dedup`). O nome da task só evita enfileirar duas vezes no curto prazo.
- Nomes sequenciais (timestamp ou UUIDv7 como prefixo) aumentam latência. O nome é sempre o hash da chave de dedup, inclusive em `agent-turns` (hash de `conversation_id` + `message_id`); IDs legíveis vão no payload e nos headers, para rastreio.
- Até 500 dispatches/s e 5.000 concorrentes por fila; `dispatch_deadline` de HTTP entre 15 s e 30 min.
- Ao esgotar as tentativas, a task é descartada. Não há dead letter nativa: na última tentativa o handler marca a linha do `outbox` como `dead` e responde 2xx. `dead` gera alerta e tem replay pelo admin ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#outbox-e-filas)).
- A última tentativa pode não chegar ao handler: estouro de `dispatch_deadline`, instância derrubada ou 5xx antes de ler `X-CloudTasks-TaskRetryCount`. A linha ficaria em `enqueued` para sempre. Por isso o `outbox-sweep` também procura linhas `enqueued` mais antigas que a duração máxima de retry da fila (soma dos backoffs + deadline × tentativas, calculada a partir da tabela abaixo; as filas não usam `max_retry_duration`), reenfileira com nova `enqueue_generation` até um teto, acima dele marca `dead`, e incrementa `outbox_enqueued_stale_total`, que tem alerta. O replay pelo admin também re-enfileira com nome = hash(`dedup_key`:`enqueue_generation`) e geração nova, porque o nome antigo pode seguir bloqueado ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)).
- Não há limite por tenant na fila. Justiça entre tenants é feita na aplicação (NFR-10): o turno do agente checa `limit.concurrent_agent_turns` ao tomar a lease e se reagenda acima do limite (DEC-61, [Agent runtime](../03-arquitetura/agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)). A concorrência de `agent-turns` é o teto global e deve acompanhar a soma esperada dos limites das clínicas ativas (VAL-48); subir junto o `max` do `worker` exige refazer o [orçamento de conexões](#orçamento-de-conexões).

| Fila | Conteúdo | Rate (disp/s) | Concorrência | Tentativas | Backoff mín/máx | Doublings | Deadline |
|---|---|---|---|---|---|---|---|
| `agent-turns` | Turno do agente após o buffer de mensagens; `call-tool` da ligação (proposta, M5) | 20 | 20 | 5 | 2 s / 60 s | 4 | 300 s |
| `messages` | Processamento de entrada (`inbound-process`), download e preparo de mídia (`media-prepare`), envio de mensagens e templates WhatsApp (`message-send`); nota de voz dentro do `message-send`; `voice-clone-create`, `voice-clone-delete`, `voice-agent-sync`, `call-ended` (proposta) | 20 | 10 | 8 | 5 s / 300 s | 5 | 60 s |
| `scheduling` | Mutações e sync de agenda, reconciliação | 5 | 5 | 10 | 10 s / 600 s | 5 | 120 s |
| `automation` | Lembretes, follow-ups, reações de CRM a eventos, documento pós-atendimento (render do PDF e envio) e rascunho por LLM (`document-draft`, P1) | 10 | 10 | 5 | 10 s / 600 s | 4 | 120 s |
| `default` | Demais consumidores do outbox: projeções, Meta CAPI | 10 | 5 | 10 | 10 s / 600 s | 5 | 120 s |
| `marketing` (P1) | Publicação, pausa e sync de Meta Ads | 2 | 2 | 10 | 30 s / 3600 s | 6 | 300 s |
| `content` (P3, proposta) | Envio e resultado de geração de mídia, consulta de status, publicação orgânica, sync de métricas de post, `strategy_run`, `avatar-delete`; transcrição para legenda (`content-transcribe`, ADR 0032) | 2 | 4 | 8 | 30 s / 1800 s | 6 | 300 s |
| `content-render` (P3, proposta) | Montagem de vídeo com FFmpeg; render por proporção, capa e prévia da edição de vídeo (ADR 0032). Destino: `worker-media`. Valores a rever no VAL-51 | 1 | 2 | 3 | 60 s / 600 s | 3 | 900 s |

Todas apontam para o `worker` com token OIDC de `sa-tasks-invoker`. O worker é idempotente: cada handler checa o estado no banco antes de agir.

### Cloud Scheduler

Todos chamam `/cron/{name}` do `worker` com OIDC de `sa-tasks-invoker`. Cron em UTC, como o pg_cron da v0 (Brasília é UTC-3). Intervalo mínimo do Cloud Scheduler é 1 minuto. Esta tabela é a lista de referência; a cobertura das funções da v0 por feature e módulo está em [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#cobertura-das-capacidades-da-v0). Horários iniciais; os do pg_cron da v0 servem de referência.

| Job | Cron (UTC) | O que faz | Equivalente na v0 (referência) |
|---|---|---|---|
| `outbox-sweep` | `* * * * *` | Reenfileira outbox `pending` com a mesma geração. `enqueued` além da janela de retry ganha `enqueue_generation + 1` e é reenfileirada até um teto; acima dele, `dead` ([ADR-0008](../adr/0008-filas-outbox-cloud-tasks.md)). Grava heartbeat e métricas de estado ([observabilidade.md](observabilidade.md#métricas)) | — |
| `scheduled-jobs-sweep` | `* * * * *` | Move `scheduled_jobs` vencidos para a outbox (`reengagement_*`, `appointment_reminder`, `attendance_confirmation_due`, `inactivity_close`, `satisfaction_survey`, `birthday`, `reactivation`, `handoff_auto_return`, `kpi_alert_evaluation`, `post_care_document`; `consent_term_check` no M4, proposta ACE-26; `call_session_timeout` no M5 e `outbound_call` no M6, proposta) | `send-nudges`, `send-followups`, `create-reminder-tasks`, `mark-lost-inactive`, execução do `kpi-alert-check` |
| `automation-planner` | `0 9 * * *` | Cria os jobs por data que nenhum evento dispara, a partir do release ativo de cada tenant: `birthday`, `reactivation` e `kpi_alert_evaluation` (pelo `schedule_days` e `schedule_time` de `kpi_alert_rules`) | Horário fixo do `kpi-alert-check` |
| `calendar-reconcile` | `*/15 * * * *` | Resolve `pending_provider` e `needs_reconciliation`, sync incremental | Workflow de sync de agenda no n8n |
| `calendar-watch-renew` | `0 6 * * *` | Renova canais de watch do Google Calendar | — |
| `templates-sync` | `0 * * * *` | Sincroniza status de templates WhatsApp | `refresh-templates` |
| `projections-rebuild` | `0 7 * * *` | Reprocessa projeções de funil e relatórios | SQL manual do relatório semanal |
| `retention-purge` | `0 6 * * *` | Retenção de mensagens, mídia e `inbound_events.payload` ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) | — |
| `dedup-cleanup` | `30 6 * * *` | Limpa `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys`, `pending_delivery_status` ([retenção](../03-arquitetura/dados-e-tenancy.md#retenção)) | — |
| `voice-orphan-sweep` (M5, proposta) | `0 8 * * *` | Lista as vozes do workspace do provider de voz e apaga a que não tem clone ativo no banco ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) | — |
| `content-insights-sync` (P3, proposta) | `0 */6 * * *` | Sync de alcance e engajamento dos posts publicados ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)). O `voice-orphan-sweep` passa a apagar também avatar sem perfil ativo. O estrategista não tem cron: o `automation-planner` cria o job `strategy_run` | — |
| `ads-sync` (P1) | `0 */6 * * *` | Sync de gasto e métricas Meta Ads | `meta-ads-sync` (nunca agendado) |

### Cloud Storage

Todos com uniform bucket-level access, public access prevention e acesso só por URL assinada de curta duração (15 min). Caminho sempre prefixado por tenant: `tenants/{tenant_id}/...`.

| Bucket | Conteúdo | Lifecycle | Projeto |
|---|---|---|---|
| `autosales-{env}-media` | Mídia do WhatsApp (entrada e saída); nota de voz do agente (`outbound_tts`, proposta) | Exclusão conforme retenção ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) | staging, prod |
| `autosales-{env}-voice` (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) | Só BIOMETRIA: amostras de clone em `samples/` e gravação da frase de consentimento em `consent/`. No P3 (proposta, ADR 0029): gravação de cadastro e consentimento do avatar em `avatar/`, com os mesmos controles. Soft delete desligado; Data Access audit logs ligados; upload do navegador por URL assinada de escrita; leitura e delete só pelo `sa-worker` | `samples/` apagado em 7 dias pelo lifecycle; `consent/` apagado pelo `worker` junto com a voz | staging, prod (criar no M5) |
| `autosales-{env}-assets` | Assets de campanha, com versionamento. No P3 (proposta): biblioteca de mídia da clínica e artefatos de geração por etapa; prévias e arquivos intermediários da edição de vídeo em prefixo próprio ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md) item 9) | Versões antigas apagadas após 90 dias. Regra própria (proposta) para o prefixo de prévias e intermediários: apagados por lifecycle, prazo a fechar no ACE-32. Saída final é `content_assets` e não entra nessa regra | staging, prod (criar no M5) |
| `autosales-{env}-documents` | Termos de consentimento assinados (PDF do Autentique, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)) e documentos do paciente gerados pelo `worker` ([ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)) | Exclusão conforme retenção (JUR-22, JUR-25) | staging, prod (criar no M4) |
| `autosales-{env}-exports` | Exportações LGPD e relatórios | Apagar após 7 dias | staging, prod |
| `autosales-ops-tfstate` | State do Terraform | Versionamento ligado, 50 versões | ops |

URLs assinadas no Cloud Run usam `signBlob` via IAM, porque não há chave privada no container. A SA que assina precisa de `iam.serviceAccountTokenCreator` sobre si mesma.

### Secret Manager

Segredos da plataforma, um por integração. Replicação gerenciada pelo usuário em `southamerica-east1`. O Terraform cria o segredo vazio; o valor é adicionado fora do Terraform para não ficar no state.

Uma revisão do Cloud Run que monta segredo sem versão falha no deploy. Por isso cada integração tem uma variável no módulo do ambiente (ex.: `enable_asaas`) e o segredo só é montado quando ela é `true`. Ordem de bootstrap em [ambientes-e-deploy.md](ambientes-e-deploy.md#aplicação).

| Segredo | Usado por |
|---|---|
| `openai-api-key` (e o do provider escolhido em [ADR-0012](../adr/0012-provider-de-llm.md)) | `worker` (inclui o copilot); `voice` (proposta, M5) |
| `google-oauth-client-secret` | `api` (callback OAuth), `worker` (refresh) |
| `meta-app-secret` | `webhooks`, `api`. Só existe quando houver app de Tech Provider ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| `asaas-api-key` | `worker` (quando o billing entrar; só o `worker` chama o Asaas, [ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md)) |
| `asaas-webhook-token` | `webhooks` (quando o billing entrar) |
| `autentique-api-token`, `autentique-webhook-secret` | `worker`, `webhooks` (M4, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)) |
| `resend-api-key` | `worker` |
| `elevenlabs-api-key` (proposta, M5, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)). O Google Cloud TTS do M4 não tem segredo: usa a identidade do `worker` | `worker` |
| `elevenlabs-webhook-secret` (proposta, M5) | `webhooks` |
| `<fornecedor>-api-key` de cada fornecedor de geração de mídia (P3, proposta, [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md); nomes depois do DEC-63). Vertex AI, se escolhida, usa a identidade do `worker` | `worker` |
| Chave do provider de transcrição, só se não for serviço do Google (P3, proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md); VER-66). Serviço do Google usa a identidade do `worker`, sem segredo | `worker` |
| `<fornecedor>-webhook-secret` (P3, proposta) | `webhooks` |

Tokens por tenant não vão para o Secret Manager. Ficam no banco, cifrados com KMS.

### Cloud KMS

| Keyring / chave | Uso | Rotação |
|---|---|---|
| `autosales` / `tenant-credentials` | Envelope dos tokens por tenant: WhatsApp, app secret por clínica, Google OAuth, Meta, CAPI. Referenciados por `credential_ref` | Automática a cada 90 dias. Versões antigas ficam ativas para decifrar |
| `autosales` / `pii-fields` | DEK por tenant para telefone e e-mail em `contact_channel_identities` e campos de cadastro cifrados ([segurança](../03-arquitetura/seguranca-e-lgpd.md#segredos-e-credenciais)) | Idem |

Keyring por projeto de ambiente, em `southamerica-east1`, proteção `SOFTWARE`. CMEK no Cloud SQL e no GCS fica fora: a cifra padrão do Google basta no porte atual e CMEK adiciona dependência operacional. Detalhes em [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md).

### Identity Platform

| Item | Configuração |
|---|---|
| Instância | Uma por projeto (staging e prod têm bases de usuários separadas) |
| Provedores | E-mail e senha |
| MFA | TOTP obrigatório para `owner`. SMS desligado (custo por SMS) |
| Multi-tenancy do Identity Platform | Não usar. Tenant e papel ficam no Postgres (`memberships`) |
| Domínios autorizados | Domínio do `web` em cada ambiente |

### Artifact Registry

| Item | Configuração |
|---|---|
| Repositório | `autosales` (Docker), em `autosales-ops`, `southamerica-east1` |
| Imagens | `backend` e `web`, tag = SHA do commit |
| Leitura | Agente de serviço do Cloud Run de staging e de prod com `artifactregistry.reader` |
| Limpeza | Manter as 30 versões mais recentes de cada imagem; nunca apagar imagem com tag `prod-*`. A tag é `prod-<short_sha>`, uma por imagem promovida ([ambientes-e-deploy.md](ambientes-e-deploy.md#build-de-imagens)) |

### Load balancer e Cloud Armor

Nos dois ambientes. Cloud Armor só em prod.

`<dominio>` é um domínio provisório neutro, congelado até depois do M3 (DEC-04, 10/11/2026). O nome ainda não foi registrado: VER-54 ([Pendências](../pendencias/verificacoes.md)).

| Item | Configuração |
|---|---|
| LB | Application Load Balancer externo global, certificados gerenciados pelo Google |
| Hosts (prod) | `app.<dominio>/api/*` → `api`, resto de `app.<dominio>` → `web` (mesma origem, cookie HttpOnly, sem CORS; ver [frontend.md](../03-arquitetura/frontend.md)). `hooks.<dominio>` → `webhooks`. `voice.<dominio>` → `voice` (proposta, M5) |
| Hosts (staging) | Mesmo mapa em `app-staging.<dominio>`, `hooks-staging.<dominio>` e `voice-staging.<dominio>` |
| Backends | Serverless NEGs em `southamerica-east1` |
| Cloud Armor: `app` | Regras pré-configuradas OWASP (SQLi, XSS) em modo preview por 2 semanas, depois enforce. Rate limit por IP: 300 req/min geral, 10 req/min nas rotas de login e convite |
| Cloud Armor: `hooks` | Sem bloqueio geográfico (Meta e Google entregam de fora do Brasil). **Sem rate limit por IP**: Meta e Google entregam de poucos IPs compartilhados por todos os tenants, e cada mensagem enviada gera vários webhooks de status. Um 429 na borda atrasaria o inbound (NFR-02). Na borda ficam só limite de tamanho de corpo e regras de método e caminho. A proteção fica no serviço: validação de assinatura antes de qualquer I/O e limite por canal na aplicação |
| Cloud Armor: `voice` (proposta) | Sem rate limit por IP: o provider de voz entrega de poucos IPs, sem IP fixo abaixo do Enterprise. Na borda, só limite de corpo, método e caminho. A proteção é o token por agente, verificado antes de qualquer I/O |
| Tier | Cloud Armor Standard |

### Service accounts

Uma SA por serviço, papéis mínimos. Papéis de Cloud SQL valem para o papel de banco correspondente via IAM auth.

| SA | Papéis |
|---|---|
| `sa-web` | `logging.logWriter`, `monitoring.metricWriter`, `cloudtrace.agent` |
| `sa-api` | Os três acima; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` nos segredos listados para a `api`; `cloudkms.cryptoKeyEncrypter` em `tenant-credentials` e `cryptoKeyEncrypterDecrypter` em `pii-fields`; `storage.objectAdmin` em `media` e `exports`; `storage.objectViewer` em `documents` (M4, quando existir; URL assinada de download); `iam.serviceAccountTokenCreator` em si mesma (URL assinada); `cloudtasks.enqueuer`; `iam.serviceAccountUser` em `sa-tasks-invoker`; papel mínimo do Identity Platform para `createSessionCookie` e `revokeRefreshTokens` (candidato `roles/firebaseauth.admin`; confirmar o mínimo no M0) |
| `sa-webhooks` | Os três de telemetria; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` em `meta-app-secret`, `asaas-webhook-token`, `autentique-webhook-secret` (M4) e `elevenlabs-webhook-secret` (M5, proposta), quando existirem; `cloudkms.cryptoKeyDecrypter` só em `tenant-credentials` (app secret por clínica); `cloudtasks.enqueuer`; `iam.serviceAccountUser` em `sa-tasks-invoker` |
| `sa-worker` | Os três de telemetria; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` nos segredos do worker; `cloudkms.cryptoKeyEncrypterDecrypter` em `tenant-credentials` e `pii-fields`; `storage.objectAdmin` em `media`, `assets`, `exports`, `documents` (M4) e `voice` (M5, proposta), quando existirem; `iam.serviceAccountTokenCreator` em si mesma; `cloudtasks.enqueuer`; `iam.serviceAccountUser` em `sa-tasks-invoker` |
| `sa-voice` (proposta, M5) | Os três de telemetria; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` no segredo do LLM; `cloudtasks.enqueuer`; `iam.serviceAccountUser` em `sa-tasks-invoker`. Sem KMS e sem Storage: não decifra credencial de tenant |
| `sa-tasks-invoker` | `run.invoker` só no serviço `worker`. Identidade dos tokens OIDC do Cloud Tasks e do Cloud Scheduler |
| `sa-migrator` | `cloudsql.client`, `cloudsql.instanceUser` (papel `autosales_migrator`) |
| `sa-deployer-staging`, `sa-deployer-prod` (em `autosales-ops`, via WIF) | Uma por ambiente ([ADR-0015](../adr/0015-terraform-e-github-actions.md)): `run.developer` e `iam.serviceAccountUser` nas SAs de runtime só do seu projeto. Staging: `artifactregistry.writer` no repositório `autosales` (build e push). Prod: papel customizado só com `artifactregistry.tags.create`, `tags.update`, `tags.get`, `tags.list` no repositório `autosales` (tag `prod-<short_sha>`, sem push de imagem) e `monitoring.viewer` em `autosales-prod` (decisão do canary). A de prod só pode ser assumida com token cujo `environment` seja `prod` ([ambientes-e-deploy.md](ambientes-e-deploy.md#pipeline)) |
| `sa-terraform` (em `autosales-ops`, via WIF) | Permissões amplas nos projetos de ambiente. Só pode ser assumida da `main` com token cujo `environment` seja `prod` (apply em prod) ou `staging` (apply em staging) |
| `sa-terraform-plan` (em `autosales-ops`, via WIF) | Só leitura: `roles/viewer` nos projetos de ambiente e leitura no bucket de state. Sem acesso a valores de segredo. Usada pelo `plan` de PR e pelo plan semanal de drift. Assumível por PR do próprio repositório; forks excluídos |

Nenhuma SA tem chave JSON. CI entra por Workload Identity Federation ([ambientes-e-deploy.md](ambientes-e-deploy.md)).

## O que não criar agora

| Recurso | Quando reconsiderar |
|---|---|
| Pub/Sub | Quando um evento tiver mais de um consumidor independente ([ADR-0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| Memorystore (Redis) | Se rate limit ou cache precisarem de estado compartilhado que o Postgres não atenda bem |
| Cloud NAT e IP fixo | Se um provider exigir allowlist de IP |
| GKE | Não previsto |
| CMEK em Cloud SQL e GCS | Se contrato de cliente ou auditoria exigir |
| Réplica de leitura do Cloud SQL | Quando relatórios competirem com o tráfego transacional |
| Shared VPC, VPC Service Controls | Com mais projetos ou exigência de perímetro |
| Media server próprio (VM ou GKE com UDP) para ligações | Se o VAL-46 reprovar o SIP direto e o LiveKit Cloud também, ou acima de cerca de 4.000 a 5.000 min/mês de ligação na plataforma ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)) |
| GPU (Cloud Run com GPU ou VM) para geração de mídia self-hosted | Se o piloto VAL-49 mostrar qualidade suficiente e custo por minuto aprovado menor que o da API, ou se nenhum fornecedor cumprir os controles de LGPD ([ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md)). Disponibilidade na região em VER-64 |
