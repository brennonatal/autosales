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
| Cloud Logging: `_Default` | O bucket `_Default` nasce em `global` com o projeto e a localização de um bucket não muda depois | O Terraform cria por projeto um bucket de logs `autosales-logs` em `southamerica-east1` e redireciona o sink `_Default` para ele (equivalente a `gcloud logging sinks update _Default`). O bucket `_Default` original fica sem gravação. Alternativa: definir a localização padrão de storage na organização ou pasta **antes** de criar os projetos, o que exige uma GCP Organization (passo de bootstrap). Um segundo bucket, `autosales-access-logs`, também em `southamerica-east1` e com retenção de 6 meses, recebe por sink próprio só os registros de acesso (proposta, ACE-42, [observabilidade.md](observabilidade.md#logs)). O sink `_Default` leva um filtro de exclusão com o mesmo filtro do sink de acesso (logName `cloudaudit.googleapis.com%2Fdata_access`, request logs do LB para `app.` e de `web` e `api`), senão cada entrada ficaria duplicada no bucket de 30 dias |
| Cloud Logging: `_Required` | Fica na localização original (`global`) | **Exceção**: logs de auditoria de atividade de admin e de eventos de sistema. Não contêm conteúdo de conversa. Registrar em [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md) |
| Provedores de LLM | Depende do provider | Ver [ADR-0012](../adr/0012-provider-de-llm.md) |
| Provider de voz (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) | PROJ-4: Google Cloud TTS em endpoint regional (`us` ou `eu`; sem Brasil). PROJ-5: ElevenLabs nos EUA | **Exceção** aceita com salvaguardas: sem retenção e sem treino (ZRM no Enterprise), DPA com as cláusulas da ANPD (JUR-27, decidido em 11/11/2026; [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md#pontos-a-validar)) |

Backup só em `southamerica-east1` até o PROJ-4 (DEC-35, opção A, 10/11/2026); reavaliar no PROJ-4 (DEC-73, MS-43). Cópia em outra região só depois da análise de transferência internacional ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md)).

## Rede

Uma VPC por projeto de ambiente. Sem VPC compartilhada até haver mais de dois ambientes.

| Item | Configuração |
|---|---|
| VPC | `autosales-vpc`, modo custom |
| Sub-rede | `run-egress`, `southamerica-east1`, `/24`. Direct VPC egress consome IPs por instância do Cloud Run; a folga evita esgotar a faixa no escalonamento |
| Private Services Access | Faixa alocada `/20` para o peering do Cloud SQL |
| Cloud SQL | Somente IP privado. Sem IP público |
| Saída do Cloud Run | Direct VPC egress com `egress=private-ranges-only`. Tráfego para o Cloud SQL passa pela VPC; tráfego para Meta, Google e LLM sai direto pela internet |
| Cloud NAT | **Não criar agora.** Só se algum provider exigir IP fixo de saída (allowlist). Nesse caso: `egress=all-traffic`, Cloud NAT com IP estático reservado. Exceção prevista (proposta da revisão de infraestrutura de 12/11/2026, ACE-43): antes do pagamento do paciente (P1), o `worker` sai por IP estático, se o Asaas oferecer allowlist de IP por chave (VER-74). A chave da plataforma e as das subcontas movimentam dinheiro das clínicas; com allowlist, uma chave vazada não funciona fora do nosso IP. Detalhe em [Asaas](../03-arquitetura/integracoes.md#asaas) |
| Firewall | Padrão negar entrada. Nenhuma VM |

Conexão ao banco: Cloud SQL Python Connector com `ip_type=PRIVATE` e IAM database authentication, sem senha. Cada service account é um usuário IAM do Cloud SQL e recebe só os papéis de banco de que precisa (`GRANT autosales_app TO ...`). Papéis (`autosales_migrator`, `autosales_app`, `autosales_ingress`, `autosales_readonly`) e regras de RLS em [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md). O connector usa `refresh_strategy="lazy"` em todos os serviços e jobs (proposta da revisão de infraestrutura de 12/11/2026, ACE-37): fora de request o Cloud Run tira a CPU, e a renovação em segundo plano do certificado e do token IAM não rodaria numa instância ociosa (`min 1` à noite).

| Service account | Papéis de banco |
|---|---|
| `sa-api` | `autosales_app` |
| `sa-webhooks` | `autosales_ingress` (resolução de tenant por função `SECURITY DEFINER`) |
| `sa-worker` | `autosales_app` (sweepers por função `SECURITY DEFINER`) |
| `sa-voice` (proposta, PROJ-5) | `autosales_app` (resolução do token por `resolve_voice_agent_token`) |
| `sa-migrator` | `autosales_migrator` |
| `sa-seed` (só staging) | `autosales_migrator` (job `seed`; decidido em 25/11/2026) |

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
| `webhooks` | Recebe WhatsApp, Google, Meta, Asaas e Autentique; valida assinatura, persiste, enfileira, responde | `internal-and-cloud-load-balancing` | público; assinatura do provider validada na aplicação | min 0, max 2, 1 vCPU, 512 MiB, concorrência 20 (VAL-38) | min 1 (ack p95 < 2 s, NFR-02), max 4, concorrência 20 (VAL-38), timeout 30 s |
| `worker` | Recebe tasks do Cloud Tasks e chamadas do Cloud Scheduler | `internal` | privado; `run.invoker` só para as SAs invocadoras, uma por produtor, e a aplicação confere o produtor por rota (proposta, ACE-43, [service accounts](#service-accounts)) | min 0, max 3, 1 vCPU, 1 GiB, concorrência 10 | min 0, max 8, 1 vCPU, 1 GiB, concorrência 10, timeout 600 s |
| `voice` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), PROJ-5) | Endpoint do agente em ligação (Custom LLM do provider de voz): chama o LLM e enfileira as tools para o `worker` | `internal-and-cloud-load-balancing` | público; token por agente validado na aplicação | min 0, max 1, 1 vCPU, 512 MiB, concorrência 20, timeout 60 s | min 1 só depois que a primeira clínica ligar as ligações, max 2, 1 vCPU, 512 MiB, concorrência 20, timeout 60 s |
| `worker-media` (P3, proposta, [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md)) | Mesmo entrypoint do `worker`, com mais CPU e memória, só para a fila `content-render`: montagem de vídeo com FFmpeg e, com a edição de vídeo (proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)), render por proporção, capa e prévia | `internal` | privado; só `sa-tasks-invoker` tem `run.invoker` | min 0, max 1, 2 vCPU, 2 GiB, concorrência 1 | min 0, max 2, 2 vCPU, 2 GiB, concorrência 1, timeout 900 s. Valores a medir no VAL-50 e, com a edição, no VAL-51 |

Notas:

- `internal` aceita Cloud Tasks e Cloud Scheduler do **mesmo projeto**, desde que usem a URL `run.app` padrão. Por isso o `worker` não passa pelo load balancer.
- **Caminho `web` → `api`.** Chamadas server-side do Next.js (guarda de sessão, primeira carga em server components) vão pela URL pública do load balancer (`https://app.<dominio>/api/...`), repassando o cookie de sessão do usuário. Não usam a URL `run.app` da `api`: com ingress `internal-and-cloud-load-balancing`, uma chamada de outro serviço Cloud Run só conta como interna se sair pela VPC, e o `web` não tem Direct VPC egress. Alternativa, se a latência extra pesar: `web` com Direct VPC egress `all-traffic`, Private Google Access na sub-rede e token de identidade para a `api`.
- Staging usa o mesmo desenho, com hosts próprios (`app-staging.<dominio>`, `hooks-staging.<dominio>`, `voice-staging.<dominio>` e `widget-staging.<dominio>`; tabela em [Load balancer e Cloud Armor](#load-balancer-e-cloud-armor)). As URLs `run.app` de `web`, `api` e `webhooks` não aceitam tráfego direto. Motivo: `run.app` está na Public Suffix List, então em dois hosts `run.app` o cookie HttpOnly não seria compartilhado e o console precisaria de CORS e `withCredentials`, diferente de prod ([frontend.md](../03-arquitetura/frontend.md)).
- Timeout máximo de requisição do Cloud Run é 60 min; a `api` usa 3600 s nos dois ambientes. Timeout do backend do load balancer com serverless NEG para conexões longas: **a verificar**, item aberto em [ADR-0010](../adr/0010-realtime-sse-listen-notify.md#pontos-a-validar). Ao cair, o cliente reconecta e refaz as consultas da tela; não há replay de eventos ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)). Se só a conexão `LISTEN` cair (failover, manutenção do Cloud SQL), a instância manda `resync` aos streams abertos ([dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md#realtime)).
- Orçamento de conexões com o Cloud SQL na seção [Cloud SQL](#orçamento-de-conexões). Os `max` acima já cabem nele; subir `max` exige refazer a conta.
- Até o go-live da clínica piloto, os serviços de prod rodam com 0 instâncias mínimas, sem dado nem tráfego de clínica. Os mínimos da coluna Prod entram no [MS-38](../05-planejamento/iniciativas/3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md), como o Cloud SQL na menor instância até perto do go-live (DEC-05) (decidido em 25/11/2026).
- **Slots da `api`.** SSE e REST dividem os mesmos slots: cada aba aberta prende um por até 1 h ([frontend.md](../03-arquitetura/frontend.md#inbox-em-tempo-real-sse)). Prod tem 4 × 200 = 800. Com ~50 clínicas × 4 pessoas × 2 abas, o SSE ocupa cerca de 400; o resto fica para REST. Perto do teto, o REST passa a receber 429/503 enquanto os streams seguem abertos. A saída é subir o `max` (refazendo o orçamento de conexões: o stream não usa o pool, só o `LISTEN` da instância) ou separar o stream num serviço próprio da mesma imagem. Alerta de ocupação em [observabilidade.md](observabilidade.md#alertas) (proposta da revisão de infraestrutura de 12/11/2026, a medir no VAL-38).
- Serviços Python ligam o startup CPU boost (proposta da revisão de infraestrutura de 12/11/2026, a medir no VAL-38). O `webhooks` tem concorrência explícita coerente com o pool 2 (20 inicial) e `pool_timeout` de 2 s: sem conexão livre, responde 503 rápido e o provider reentrega, em vez de esperar até o timeout de 30 s.
- Separar `worker` em `worker-inbound`, `worker-scheduling` e `worker-marketing` só quando uma fila prejudicar a latência de outra (P2, [MS-63](../05-planejamento/iniciativas/6-p2/proj-6-otimizacao-e-integracoes/ms-63-extracao-de-workers.md), quando as métricas pedirem). A divisão é por configuração de deploy, sem mudar código.
- Trabalho de CPU no `worker` comum (render HTML → PDF dos documentos, remux de áudio com ffmpeg da nota de voz) não roda no event loop: vai para um pool de processos com no máximo 1 em execução por instância (proposta da revisão de infraestrutura de 12/11/2026, ACE-33; mecanismo em [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#módulos)). Se o lag do event loop medido no teste de carga (VAL-53) passar do alerta, esse trabalho vai para um deploy próprio com concorrência 1, como o `worker-media`.
- Com ligações ligadas, o `worker` de prod passa a min 1: a tool da ligação vai por Cloud Tasks, na fila própria `call-tools`, e não pode esperar cold start (proposta, VAL-46). Se o salto pelo Cloud Tasks estourar o NFR-17, a alternativa é o `voice` chamar o `worker` direto, com `run.invoker` para `sa-voice` e Direct VPC egress.
- O `worker-media` (P3, proposta) é uma separação do `worker` por fila que já nasce no desenho, sem esperar métrica; as do MS-63 (P2) vêm antes dela só se a latência de fila pedir. Motivo: FFmpeg usa uma CPU inteira por vários segundos e não pode dividir instância com turno do agente. É só configuração de deploy e de destino da fila; usa a mesma SA do `worker`. As instâncias dele entram no [orçamento de conexões](#orçamento-de-conexões) do Cloud SQL, e o `sa-webhooks` ganha acesso aos segredos de webhook dos fornecedores de geração. O sistema de arquivos gravável do Cloud Run fica em memória e conta nos 2 GiB (proposta da revisão de infraestrutura de 12/11/2026): o FFmpeg lê os insumos por URL assinada do bucket e grava a saída no bucket, e só os intermediários ficam no disco local. O VAL-50 e o VAL-51 medem a memória do container (`container/memory/utilizations`), somando arquivos e processo.
- A edição de vídeo (P3, proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)) aumenta a carga do `worker-media`: até três proporções por vídeo (um render cada), transições, legenda queimada, trilha com ducking e prévias em baixa resolução. Não cria serviço, fila nem SA. CPU, memória, `max`, timeout e concorrência da fila são revistos com o tempo e a memória por minuto de vídeo medidos no VAL-51; subir o `max` exige refazer o [orçamento de conexões](#orçamento-de-conexões). A transcrição da legenda não roda aqui: é chamada a provider, no `worker`, pela fila `content`.

### Cloud Run: jobs

| Job | Imagem | O que faz | Quando roda |
|---|---|---|---|
| `migrate` | backend | `python -m autosales.entrypoints.jobs.migrate` (`alembic upgrade head`) com o papel `autosales_migrator` | Antes de cada deploy ([ambientes-e-deploy.md](ambientes-e-deploy.md)) |
| `seed` | backend | `python -m autosales.entrypoints.jobs.seed`: dados sintéticos, com a SA `sa-seed`, que cria os usuários de teste no Identity Platform de staging (decidido em 25/11/2026) | Só staging |
| `db-export` (proposta da revisão de infraestrutura de 12/11/2026, ACE-39) | backend | `python -m autosales.entrypoints.jobs.db_export`: pede ao Cloud SQL o export lógico (serverless export, sem carga na instância; **a verificar**, VER-71) para `autosales-prod-db-backup` com nome datado (`AAAA/MM/DD/autosales.sql.gz`), espera a operação terminar e grava `db_export_last_success_age_s` ([métricas](observabilidade.md#métricas)). Não conecta no banco | Diário, pelo [Cloud Scheduler](#cloud-scheduler). Só prod |
| `kms-rewrap` (decidido em 25/11/2026) | backend | `python -m autosales.entrypoints.jobs.kms_rewrap`: reembrulha as `wrapped_dek` de `tenant-credentials` ou `pii-fields` com a versão primária atual, uma transação por tenant com o tenant fixado (tenants por `list_tenants_for_job`), com a SA `sa-worker` e o papel `autosales_app` | Manual, só na rotação por comprometimento; `run.jobsExecutor` só para o grupo de break-glass ([Cloud KMS](#cloud-kms)) |
| `bootstrap-platform-admin` | backend | `python -m autosales.entrypoints.jobs.bootstrap_platform_admin`: cria o primeiro `platform_admin` do ambiente ([Seeds](ambientes-e-deploy.md#seeds); decidido em 25/11/2026) | Uma vez por ambiente (staging e prod), manual |

Os jobs `migrate`, `seed` e `kms-rewrap` usam Direct VPC egress (`private-ranges-only`) para alcançar o IP privado do Cloud SQL; `migrate` e `seed` com SA própria, `sa-migrator` e `sa-seed` (só staging; decidido em 25/11/2026), e `kms-rewrap` com a `sa-worker` (decidido em 25/11/2026). O `db-export` só chama a Admin API do Cloud SQL, com SA própria (`sa-db-export`). O `migrate` toma `pg_advisory_lock` antes do `alembic upgrade`, para que duas execuções simultâneas não colidam. O `bootstrap-platform-admin` usa Direct VPC egress e a `sa-api`, que já tem o papel do Identity Platform e o usuário IAM do `autosales_app` (decidido em 25/11/2026).

### Cloud SQL

| Item | Staging | Prod |
|---|---|---|
| Versão | PostgreSQL 16, edição Enterprise | Idem |
| Máquina | `db-g1-small` (shared core, sem SLA) | `db-custom-1-3840` (1 vCPU, 3,75 GB) no início; subir para 2 vCPU com carga |
| Disponibilidade | Zonal | Zonal até perto do go-live da clínica piloto; **HA regional** a partir do go-live (DEC-05, 10/11/2026) |
| Disco | SSD 10 GB, auto-crescimento | SSD 20 GB, auto-crescimento até perto do go-live; **100 GB** a partir do go-live da clínica piloto, dimensionado por IOPS (proposta, ACE-37) |
| Backups | Diários, 7 retidos | Diários, 30 retidos |
| PITR | Ligado, 3 dias de logs | Ligado, 7 dias de logs |
| Rede | IP privado | IP privado |
| Flags | `cloudsql.iam_authentication=on`, `max_connections=50`, `log_min_duration_statement=500`, `log_parameter_max_length=0`, `log_parameter_max_length_on_error=0`, `log_error_verbosity=terse` (proposta, ACE-42) | Idem, com `max_connections=100` |
| Query Insights | Ligado | Ligado |
| Auditoria de acesso humano (proposta da revisão de infraestrutura de 12/11/2026, ACE-43) | Igual a prod, para testar | Flag `cloudsql.enable_pgaudit=on` e extensão `pgaudit`. `pgaudit.log = 'read, write, ddl'` gravado por `ALTER ROLE` em cada usuário IAM humano, pelo script de onboarding de acesso ([timeouts por papel](../03-arquitetura/dados-e-tenancy.md#timeouts-por-papel)), e no `postgres`; nunca no grupo (de plantão ou break-glass), porque o Postgres só aplica a configuração do usuário que fez o login. Nunca nos usuários IAM dos serviços, que fariam um log por query. Alternativa: `ALTER DATABASE ... SET pgaudit.log` com override `'none'` em cada usuário IAM de serviço. `pgaudit.log_parameter` desligado. Configuração por usuário IAM e destino dos registros **a verificar** (VER-73). Sem isso, a consulta pelo Cloud SQL Studio ou pelo proxy registra só o motivo informado, não o que foi lido |
| Manutenção (proposta da revisão de infraestrutura de 12/11/2026, ACE-33) | Janela fixa no domingo às 05:00 UTC (02:00 em Brasília), fora do horário das clínicas, do `db-export` (04:00) e dos crons de lote (06:00 a 07:00) | Idem; ciclo de manutenção mais tardio que staging, para a atualização passar antes em staging. Deny period nas semanas de go-live assistido de clínica, aplicado pela operação por variável do Terraform de prod com a data combinada; o primeiro, o da clínica piloto, é aplicado no MS-38. Go-live self-service não tem data marcada e não usa deny period (decidido em 25/11/2026) |
| Proteção | | `deletion_protection` no Terraform e na instância |
| Backups após exclusão da instância (proposta, ACE-39) | | Backups automáticos retidos depois da exclusão da instância e backup final na exclusão (**a verificar** na edição Enterprise, VER-71). Sem isso, apagar a instância apaga os 30 backups e o PITR |
| Nome da instância no Terraform (proposta, ACE-39) | | Variável única, lida por todos os serviços e jobs. Trocar de instância depois de um restore é mudar essa variável ([runbook de restore](observabilidade.md#restore-do-cloud-sql)) |
| Export lógico (proposta, ACE-39) | | Diário, pelo job `db-export`, para `autosales-prod-db-backup` ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md#cópia-de-backup-fora-da-região)). É a cópia que sobrevive à exclusão da instância |

`log_parameter_max_length*=0`: no PostgreSQL 16 o padrão (-1) grava os valores dos parâmetros de bind junto com a query lenta ou com erro. Esses valores incluem telefone, nome e texto de mensagem, e iriam para o Cloud Logging. Com 0, o log mostra só a query. Para análise de queries lentas, Query Insights normaliza a consulta ([observabilidade.md](observabilidade.md#logs)).

`log_error_verbosity=terse` (proposta da revisão de infraestrutura de 12/11/2026, ACE-42; flag a confirmar no Cloud SQL, VER-72): o `log_parameter_max_length*` não cobre a linha `DETAIL` de erro de constraint (`Failing row contains (...)`, `Key (...)=(...)`), que traz a linha inteira, com texto de mensagem e nome. Com `terse`, o servidor não grava `DETAIL` nem `HINT`. A aplicação continua recebendo o erro completo do driver; a regra de como logá-lo fica em [observabilidade.md](observabilidade.md#logs).

Failover do HA e manutenção da edição Enterprise param o banco por cerca de 30 a 60 s, às vezes mais. As filas do Cloud Tasks têm orçamento de retry de pelo menos 10 min para atravessar essa parada sem perder task ([Cloud Tasks](#cloud-tasks)). A edição Enterprise Plus (manutenção quase sem parada) fica para reavaliar junto com o tamanho da instância ([ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md)). A parada real é medida em staging para a manutenção e no prod com HA, antes do go-live, para o failover (VAL-52).

`max_connections` fica explícito com o valor padrão do Cloud SQL para a memória do tier (50 para `db-g1-small`, 100 para 3,75 GB; **a verificar** na doc vigente). Assim a conta abaixo não muda sem aviso numa troca de tier.

Disco por IOPS, não por espaço (proposta da revisão de infraestrutura de 12/11/2026, ACE-37). No Cloud SQL Enterprise, IOPS e vazão do SSD crescem com o tamanho do disco: cerca de 30 IOPS e 0,48 MB/s por GB (**a verificar**, VER-70). Com 20 GB, o teto fica perto de 600 IOPS e 10 MB/s, divididos entre WAL, autovacuum das tabelas de alto giro, os crons de lote (`retention-purge`, `dedup-cleanup`, `projections-rebuild`, em horários separados na tabela de [crons](#cloud-scheduler)) e `CREATE INDEX CONCURRENTLY`. Quando o disco é o gargalo, a CPU fica baixa e o alerta de CPU não dispara; subir vCPU não resolve. Por isso prod vai para 100 GB no go-live, e o alerta de I/O fica em [observabilidade.md](observabilidade.md#alertas). O teste de carga do go-live mede I/O (VAL-55).

### Orçamento de conexões

Regra: soma de `max instâncias × (pool + LISTEN)` de todos os serviços, mais jobs e reserva, abaixo de 80% de `max_connections` (limiar do alerta em [observabilidade.md](observabilidade.md#alertas)). Pool com `max_overflow=0` e `pool_pre_ping=True`, para que uma conexão morta depois de failover ou manutenção seja trocada antes do uso (aceito em 25/11/2026, ACE-40). Nenhum handler segura conexão durante chamada a LLM ou provider externo: abre transação curta antes, fecha, chama o provider, abre outra transação para gravar o resultado. Por isso o pool do `worker` é menor que a concorrência. O banco garante a regra com `statement_timeout` e `idle_in_transaction_session_timeout` por papel ([dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md#timeouts-por-papel)).

| Item | Staging | Prod |
|---|---|---|
| `api` | 2 inst. × (pool 2 + 1 LISTEN) = 6 | 4 inst. × (pool 4 + 1 LISTEN) = 20 |
| `webhooks` | 2 inst. × pool 2 = 4 | 4 inst. × pool 2 = 8 |
| `worker` | 3 inst. × pool 3 = 9 | 8 inst. × pool 4 = 32 |
| `voice` (proposta, PROJ-5) | 1 inst. × (pool 2 + 1 LISTEN) = 3 | 2 inst. × (pool 2 + 1 LISTEN) = 6 |
| Jobs (`migrate` 2; `seed` 2 só staging) | 4 | 2 |
| Reserva: superusuário do Cloud SQL, acesso humano (Cloud SQL Studio, proxy) | 10 | 10 |
| **Total** | **36 de 50 (72%)** | **78 de 100 (78%)** |

Com o `voice`, prod fica a 2 pontos do limiar de 80%: ligar ligações em prod pode pedir o Cloud SQL com 2 vCPU.

Duas revisões no ar (proposta da revisão de infraestrutura de 12/11/2026, ACE-37). No canary e depois da troca de tráfego, a revisão antiga mantém instâncias, cada uma com pool e `LISTEN`: os streams SSE da `api` ficam nela até o timeout de 3600 s. O `max` por revisão não limita essa soma. Por isso o `max` da tabela de [serviços](#cloud-run-serviços) é declarado no nível do serviço (`scaling.max_instance_count` do `google_cloud_run_v2_service`), que conta as instâncias de todas as revisões (**a verificar** no PROJ-0, VAL-07, com duas revisões vivas no [MS-03](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-03-ci-cd.md)). Se não valer, a conta acima ganha uma linha de deploy com a `api` em dobro. No `worker` o split divide a mesma carga, sem dobrar instâncias.

Para crescer: subir para 2 vCPU (o padrão de `max_connections` sobe com a memória) ou aumentar `max_connections` por flag acompanhando a memória. Revisar esta tabela a cada mudança de `max` nos serviços.

Restore testado é pré-requisito do go-live da clínica piloto (MS-38, NFR-09). RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026), registrados em [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md). Passos, congelamento das filas e reconciliação dos efeitos externos no [runbook de restore](observabilidade.md#restore-do-cloud-sql) (proposta, ACE-39).

### Cloud Tasks

Valores iniciais, iguais em staging e prod. Limites relevantes do serviço:

- `schedule_time` no máximo **30 dias** no futuro. Não afeta lembretes: eles ficam em `scheduled_jobs` e só viram task quando vencem. `schedule_time` é usado para atrasos curtos, como o buffer do agente.
- Nome da task explícito deduplica: um nome usado, executado ou removido recentemente retorna `ALREADY_EXISTS`. A janela é curta e inconsistente na documentação (~1 h na referência da API, até 24 h na página de conceitos); não contar com mais de 1 h. A deduplicação durável fica no Postgres (`outbox`, `provider_event_dedup`, `consumer_dedup`). O nome da task só evita enfileirar duas vezes no curto prazo.
- Nomes sequenciais (timestamp ou UUIDv7 como prefixo) aumentam latência. O nome é sempre o hash da chave de dedup, inclusive em `agent-turns` (hash de `conversation_id` + `message_id`); IDs legíveis vão no payload e nos headers, para rastreio.
- Até 500 dispatches/s e 5.000 concorrentes por fila; `dispatch_deadline` de HTTP entre 15 s e 30 min.
- Ao esgotar as tentativas, a task é descartada. Não há dead letter nativa: na última tentativa o handler marca a linha do `outbox` como `dead` e responde 2xx. `dead` gera alerta e tem replay pelo admin ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#outbox-e-filas)).
- A última tentativa pode não chegar ao handler: estouro de `dispatch_deadline`, instância derrubada ou 5xx antes de ler `X-CloudTasks-TaskRetryCount`. A linha ficaria em `enqueued` para sempre. Por isso o `outbox-sweep` também procura linhas `enqueued` mais antigas que a duração máxima de retry da fila (soma dos backoffs + deadline × tentativas, calculada a partir da tabela abaixo; as filas não usam `max_retry_duration`), reenfileira com nova `enqueue_generation` até um teto, acima dele marca `dead`, e incrementa `outbox_enqueued_stale_total`, que tem alerta. O replay pelo admin também re-enfileira com nome = hash(`dedup_key`:`enqueue_generation`) e geração nova, porque o nome antigo pode seguir bloqueado ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)).
- **Perda detectada pelo estado real** (proposta da revisão de infraestrutura de 12/11/2026, ACE-33). O `outbox-sweep` confirma a perda pelo estado real da task, sem esperar a janela teórica, que fica como teto. Exige `cloudtasks.tasks.get` para `sa-worker` ([service accounts](#service-accounts)). Mecanismo em [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#outbox-e-filas).
- **Orçamento de retry de pelo menos 10 min por fila** (proposta, ACE-33). Falha rápida (5xx durante failover ou manutenção do Cloud SQL, revisão do `worker` em crash loop) queima as tentativas só pelos backoffs. Com 5 tentativas de 2 a 16 s, o antigo `agent-turns` desistia em cerca de 30 s, menos que um failover. Cada fila abaixo soma backoffs de pelo menos 10 min. Poucas tentativas não deixam o turno mais rápido, só fazem a task sumir durante a parada. Idade máxima por kind em [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#outbox-e-filas).
- **Filas por classe de latência** (proposta, ACE-33). O Cloud Tasks não tem prioridade dentro de uma fila. A antiga fila `messages` misturava entrada do paciente, status de entrega, transcrição e envio em lote numa concorrência de 10: alguns áudios em transcrição ou os status de uma campanha atrasavam o `inbound-process` de todas as clínicas. Ela foi dividida em `inbound`, `delivery-status`, `media`, `outbound` e `outbound-bulk`. O `call-tool` da ligação sai de `agent-turns` para `call-tools`, para não esperar atrás de turnos de texto que seguram o slot por segundos. A divisão é só Terraform e mapeamento `kind` → fila, sem código novo.
- **Soma das concorrências cabe no `worker`.** A soma das concorrências das filas que apontam para o `worker` fica abaixo de `max` × concorrência do `worker` (80 em prod). Acima disso o Cloud Run devolve 429, e cada 429 gasta uma tentativa. Hoje: 73 no P0, 75 com `marketing`, 79 com `content`. `call-tools` (PROJ-5) passa de 80: ligar ligações exige subir o `max` do `worker` e refazer o [orçamento de conexões](#orçamento-de-conexões).
- **Handler termina antes do `dispatch_deadline`** (proposta, ACE-35). Ao estourar o deadline, o Cloud Tasks agenda o retry, mas a requisição original segue rodando no `worker` até o timeout do serviço (600 s), que é um só para todas as filas. Por isso o corte fica no próprio handler: o turno do agente tem teto de 120 s, abaixo dos 300 s de `agent-turns` ([agent runtime](../03-arquitetura/agent-runtime.md#lease-com-dono-e-teto-do-turno)); o `message-send` corta a chamada antes dos 60 s de `outbound` e marca `sending` com prazo de 90 s ([backend](../03-arquitetura/backend-e-modulos.md#idempotência)). Handler novo segue a mesma regra.
- Não há limite por tenant na fila. Justiça entre tenants é feita na aplicação (NFR-10): o turno do agente checa `limit.concurrent_agent_turns` ao tomar a lease e, acima do limite, estaciona sem criar task e é acordado quando outro turno da clínica termina (DEC-61; acordar por evento é proposta, ACE-34; [Agent runtime](../03-arquitetura/agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)). Assim a clínica em rajada não gasta o rate de dispatch da fila com reagendamentos. Nos jobs agendados, o `claim_due_jobs` limita o lote por tenant ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#outbox-e-filas)). A concorrência de `agent-turns` é o teto global e deve acompanhar a soma esperada dos limites das clínicas ativas (VAL-48); subir junto o `max` do `worker` exige refazer o [orçamento de conexões](#orçamento-de-conexões).

| Fila | Conteúdo | Rate (disp/s) | Concorrência | Tentativas | Backoff mín/máx | Doublings | Deadline |
|---|---|---|---|---|---|---|---|
| `agent-turns` | Turno do agente após o buffer de mensagens | 20 | 20 | 15 | 2 s / 60 s | 5 | 300 s |
| `call-tools` (proposta, PROJ-5) | `call-tool` da ligação. Concorrência = soma esperada de `limit.concurrent_calls`, a rever no VAL-46 | 50 | 10 | 16 | 1 s / 60 s | 5 | 60 s |
| `inbound` | Processamento de mensagem recebida (`inbound-process`). Handler curto | 50 | 15 | 12 | 2 s / 120 s | 5 | 60 s |
| `delivery-status` | Status de entrega da Meta (`delivery-status`: sent, delivered, read, failed), status de template e atualização de qualidade e limite do número. Pode atrasar | 20 | 5 | 10 | 10 s / 300 s | 5 | 60 s |
| `media` | Download, transcrição e descrição de mídia recebida (`media-prepare`); `voice-clone-create`, `voice-clone-delete`, `voice-agent-sync`, `call-ended` (proposta) | 10 | 5 | 8 | 5 s / 300 s | 5 | 120 s |
| `outbound` | Envio de resposta do agente e da equipe e de templates WhatsApp (`message-send`); nota de voz dentro do `message-send` | 20 | 10 | 8 | 5 s / 300 s | 5 | 60 s |
| `outbound-bulk` | Envio originado por automação (lembrete, reativação, aniversário, follow-up): mesmo handler, `kind` `message-send-bulk` | 5 | 3 | 8 | 5 s / 300 s | 5 | 60 s |
| `scheduling` | Mutações e sync de agenda, reconciliação. O `calendar-reconcile` espalha as suas tasks na janela de 15 min; o `calendar-watch-renew` também vira uma task por tenant ([crons](#cloud-scheduler)) | 5 | 5 | 10 | 10 s / 600 s | 5 | 120 s |
| `automation` | Lembretes, follow-ups, reações de CRM a eventos, documento pós-atendimento (render do PDF e envio) e rascunho por LLM (`document-draft`, P1); task por tenant do `automation-planner` (proposta, [crons](#cloud-scheduler)); task por tenant do `unanswered-sweep` (conversa sem resposta, DEC-74) | 10 | 5 | 8 | 10 s / 600 s | 4 | 120 s |
| `default` | Demais consumidores do outbox: projeções, Meta CAPI; tasks por tenant dos crons `templates-sync`, `projections-rebuild`, `retention-purge` e `dedup-cleanup`; tasks por conta Asaas do `billing-reconcile` (proposta, [crons](#cloud-scheduler)); anonimização do contato (`contact-anonymize`, F-PRV-05, Piloto) | 10 | 5 | 10 | 10 s / 600 s | 5 | 120 s |
| `marketing` (P1) | Publicação, pausa e sync de Meta Ads | 2 | 2 | 10 | 30 s / 3600 s | 6 | 300 s |
| `content` (P3, proposta) | Envio e resultado de geração de mídia, consulta de status, publicação orgânica, sync de métricas de post, `strategy_run`, `avatar-delete`; transcrição para legenda (`content-transcribe`, ADR 0032) | 2 | 4 | 8 | 30 s / 1800 s | 6 | 300 s |
| `content-render` (P3, proposta) | Montagem de vídeo com FFmpeg; render por proporção, capa e prévia da edição de vídeo (ADR 0032). Destino: `worker-media`. Valores a rever no VAL-51 | 1 | 2 | 5 | 60 s / 600 s | 3 | 900 s |

Todas apontam para o `worker` com token OIDC, menos a `content-render`, que aponta para o `worker-media`. O worker é idempotente: cada handler checa o estado no banco antes de agir.

**Quem pode mandar o quê ao `worker`** (proposta da revisão de infraestrutura de 12/11/2026, ACE-43). Com uma identidade única para todas as tasks e crons, quem comprometesse o `webhooks` ou o `voice` criaria task de qualquer `kind`, de qualquer tenant, e o `worker` decifraria a credencial e agiria. Por isso o token OIDC identifica o produtor:

- Uma SA invocadora por produtor ([service accounts](#service-accounts)): `sa-tasks-invoker` para tasks criadas pela `api` e pelo `worker` (inclui o `outbox-sweep`, que enfileira também as linhas que o replay do admin devolve a `pending`; [operações cross-tenant](../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant), decidido em 25/11/2026), `sa-invoker-ingress` para as do `webhooks`, `sa-invoker-voice` para as do `voice` (PROJ-5) e `sa-invoker-scheduler` só para o Cloud Scheduler. Cada serviço tem `iam.serviceAccountUser` só na sua invocadora; nenhum serviço de runtime age como `sa-invoker-scheduler`.
- O `worker` lê o claim `email` do token e confere por rota: `/cron/*` só de `sa-invoker-scheduler`; `/tasks/{kind}` aceita `sa-tasks-invoker` em todo `kind`, `sa-invoker-ingress` só nos kinds que o `webhooks` cria (`inbound-process`, `delivery-status` e um por rota de webhook de Google, Asaas, Autentique, voz e geração de mídia) e `sa-invoker-voice` só em `call-tool`. Produtor fora da lista responde 403 e conta em `cross_tenant_denied_total`. A lista de kinds do ingress é uma constante no código, a mesma usada pela policy de `outbox` do papel `autosales_ingress` ([dados](../03-arquitetura/dados-e-tenancy.md#rls)). Se o Cloud Run entrega o token ao container com o claim legível: VER-73. A conferência só é dispensada com `AUTOSALES_ENV=local` e nos testes ([guarda de ambiente](monorepo.md#rodar-localmente); decidido em 25/11/2026).
- `cloudtasks.enqueuer` por fila, não por projeto: `sa-webhooks` só nas filas dos kinds do ingress, `sa-voice` só em `call-tools`.
- O handler confere que a linha de `outbox` da task existe com o `tenant_id` e o `kind` do payload, dentro da transação com o tenant fixado (RLS devolve zero linhas para tenant trocado). Sem a linha, responde 2xx sem efeito e conta em `cross_tenant_denied_total`.

### Cloud Scheduler

Todos chamam `/cron/{name}` do `worker` com OIDC de `sa-invoker-scheduler` (proposta, ACE-43; antes `sa-tasks-invoker`), menos o `db-export`, que executa o job de mesmo nome com OAuth de `sa-db-export`. Cron em UTC, como o pg_cron da v0 (Brasília é UTC-3). Intervalo mínimo do Cloud Scheduler é 1 minuto. Esta tabela é a lista de referência; a cobertura das funções da v0 por feature e módulo está em [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#cobertura-das-capacidades-da-v0). Horários iniciais; os do pg_cron da v0 servem de referência.

Crons por tenant em fan-out (proposta da revisão de infraestrutura de 12/11/2026, ACE-34). Percorrer os tenants em série dentro de uma request faria um Google lento numa clínica atrasar todas as outras, e uma request que cai no meio deixaria os tenants restantes sem execução até a próxima rodada. Por isso:

- O handler de um cron por tenant (`calendar-reconcile`, `calendar-watch-renew`, `templates-sync`, `projections-rebuild`, `retention-purge`, `dedup-cleanup`, `unanswered-sweep`, `automation-planner` (PROJ-4); `ads-sync` no P1 e `content-insights-sync` no P3, proposta) só chama `list_tenants_for_job` e grava na outbox uma task por tenant, com `dedup_key = cron:{job}:{tenant_id}:{janela}`, na fila do assunto (`scheduling` para agenda, `automation` para o planner e o `unanswered-sweep`, `marketing` para o `ads-sync`, `content` para o `content-insights-sync`, `default` para os demais). Cada task tem retry, `dead` e alerta próprios. O espalhamento por hash de `tenant_id` do `calendar-reconcile` vale para todos: cada task recebe atraso dentro de uma janela curta do cron.
- O `billing-reconcile` (PROJ-4) não é por tenant: faz fan-out por conta Asaas, com uma task para a conta da plataforma e, no P1, uma por subconta de `payment_accounts`, na fila `default` ([reconciliação](../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4)). Mesma regra de retry, `dead` e alerta por task.
- A task por tenant cabe no deadline da fila (120 s; 300 s na `marketing` e na `content`). `retention-purge` e `projections-rebuild` trabalham em lotes e, se sobrar trabalho, gravam uma task de continuação. A concorrência da `default` (5) limita quantos tenants rodam lote ao mesmo tempo; os horários separados dos crons de lote (ver [Cloud SQL](#cloud-sql)) continuam valendo.
- `outbox-sweep` e `scheduled-jobs-sweep` não são por tenant e seguem numa request só, curta. O `dedup-cleanup` tem uma etapa global antes do fan-out. Na própria request, ele apaga as linhas sem tenant (`cron_runs` e `outbox` com `tenant_id` nulo) pela função `purge_platform_rows` ([operações cross-tenant](../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant)) e só depois grava uma task por tenant (decidido em 25/11/2026).
- `attempt_deadline` e `retry_config` de cada job do Cloud Scheduler ficam explícitos no Terraform: deadline de 120 s (o handler só enumera e enfileira; o padrão do Scheduler para alvo HTTP é 180 s, **a verificar**) e até 3 tentativas com backoff. Falha de execução de qualquer cron tem alerta ([observabilidade.md](observabilidade.md#alertas)).

| Job | Cron (UTC) | O que faz | Equivalente na v0 (referência) |
|---|---|---|---|
| `outbox-sweep` | `* * * * *` | Reenfileira outbox `pending` com a mesma geração. `enqueued` além da janela de retry ganha `enqueue_generation + 1` e é reenfileirada até um teto; acima dele, `dead` ([ADR-0008](../adr/0008-filas-outbox-cloud-tasks.md)). Grava heartbeat e métricas de estado ([observabilidade.md](observabilidade.md#métricas)). Acorda turnos do agente estacionados há mais de 60 s em clínica abaixo do limite (`claim_waiting_turns`, proposta, [agent runtime](../03-arquitetura/agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)) | — |
| `scheduled-jobs-sweep` | `* * * * *` | Move `scheduled_jobs` vencidos para a outbox (`reengagement_*`, `appointment_reminder`, `attendance_confirmation_due`, `inactivity_close`, `satisfaction_survey`, `birthday`, `reactivation`, `handoff_auto_return`, `kpi_alert_evaluation`, `post_care_document`; `consent_term_check` no PROJ-4, proposta ACE-26; `call_session_timeout` no PROJ-5 e `outbound_call` no PROJ-6, proposta). Hora marcada primeiro; lote com teto por rodada e por tenant ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#outbox-e-filas), proposta, ACE-34) | `send-nudges`, `send-followups`, `create-reminder-tasks`, `mark-lost-inactive`, execução do `kpi-alert-check` |
| `automation-planner` (PROJ-4) | `0 9 * * *` | Cria os jobs por data que nenhum evento dispara, a partir do release ativo de cada tenant: `birthday`, `reactivation` e `kpi_alert_evaluation` (pelo `schedule_days` e `schedule_time` de `kpi_alert_rules`). O `due_at` de `birthday` e `reactivation` é espalhado por hash do `contact_id` numa janela de 2 h a partir de `automations.birthday.send_at_local` (aniversário) ou das 09:00 no fuso da clínica (reativação, fora do `quiet_hours` padrão), em vez de cair todo no mesmo minuto (proposta, ACE-34) | Horário fixo do `kpi-alert-check` |
| `calendar-reconcile` | `*/15 * * * *` | Resolve `pending_provider` e `needs_reconciliation`, sync incremental. Cada task de sync recebe `schedule_time` com atraso por hash de `tenant_id` dentro dos 15 min, para não encher a fila `scheduling` no minuto cheio na frente das mutações do console (proposta da revisão de infraestrutura de 12/11/2026, ACE-33) | Workflow de sync de agenda no n8n |
| `calendar-watch-renew` | `0 6 * * *` | Renova canais de watch do Google Calendar que vencem em até 72 h, para que uma execução falha seja coberta pelas dos dias seguintes; para o canal antigo ([integrações](../03-arquitetura/integracoes.md#google-calendar), proposta, ACE-33) | — |
| `templates-sync` | `0 * * * *` | Sincroniza status de templates WhatsApp. Relê também `quality_rating` e `messaging_limit_tier` de cada número (proposta, [limites da Meta](../03-arquitetura/integracoes.md#limites-de-envio-da-meta)) | `refresh-templates` |
| `unanswered-sweep` | `*/5 * * * *` | Abre o item `unanswered_conversation` da fila de trabalho para a conversa pausada ou em handoff, sem item de handoff aberto, com mensagem do paciente sem resposta além de `handoff.unanswered_after_min`, contado dentro de `handoff.team_hours`, e fecha o item que perdeu a causa. Uma task por tenant na fila `automation` (fan-out acima; DEC-74, decidido em 25/11/2026; MS-23) | — |
| `projections-rebuild` | `0 7 * * *` | Reprocessa projeções de funil e relatórios | SQL manual do relatório semanal |
| `retention-purge` | `0 6 * * *` | Retenção de mensagens, mídia e `inbound_events.payload` ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) | — |
| `dedup-cleanup` | `30 6 * * *` | Limpa `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys`, `pending_delivery_status`, `cron_runs` (proposta), `scheduled_jobs` terminais, `invitations` terminais ou vencidos (`pending` depois de `expires_at`, com os 90 dias contados de `expires_at`), `verified_slots` (MS-21) e `oauth_states` (MS-20) vencidos (decidido em 25/11/2026) ([retenção](../03-arquitetura/dados-e-tenancy.md#retenção)). As linhas sem tenant (`cron_runs` e `outbox` de plataforma) saem numa etapa global, antes do fan-out (decidido em 25/11/2026) | — |
| `db-export` (só prod; proposta, ACE-39) | `0 4 * * *` | Executa o job `db-export` (export lógico diário para `autosales-prod-db-backup`). Horário fora dos crons de lote e da janela de manutenção de domingo | — |
| `voice-orphan-sweep` (PROJ-5, proposta) | `0 8 * * *` | Lista as vozes do workspace do provider de voz e apaga a que não tem clone ativo no banco ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) | — |
| `content-insights-sync` (P3, proposta) | `0 */6 * * *` | Sync de alcance e engajamento dos posts publicados ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)). Uma task por tenant com Instagram ou Página conectados, na fila `content` (fan-out acima). O `voice-orphan-sweep` passa a apagar também avatar sem perfil ativo; se o clone de voz (MS-59) não existir, o MS-73 cria o cron. O estrategista não tem cron: o `automation-planner` cria o job `strategy_run` | — |
| `ads-sync` (P1) | `0 */6 * * *` | Sync de gasto e métricas Meta Ads. Uma task por tenant com conta de anúncio conectada, na fila `marketing` (fan-out acima, proposta, ACE-34) | `meta-ads-sync` (nunca agendado) |
| `billing-reconcile` (PROJ-4, proposta, ACE-36) | `20 * * * *` | Relê no Asaas cobranças e assinaturas alteradas desde a última execução bem-sucedida e, no Autentique, os termos pendentes; aplica o mesmo handler do webhook. Uma task para a conta da plataforma e, no P1, uma por subconta, na fila `default` ([reconciliação](../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4)) | — |

Vigilância dos crons (proposta da revisão de infraestrutura de 12/11/2026, ACE-42). Um handler que engole erro e responde 200 não aparece como falha do Scheduler, e o Scheduler não avisa quando um cron simplesmente não roda. Por isso:

- Todo handler `/cron/{name}` grava uma linha em `cron_runs` ao começar e ao terminar ([modelo de dados](../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#cron_runs-global)) e só responde 2xx se terminou. Nos crons em fan-out, `succeeded` quer dizer "enfileirou todos os tenants"; falha de um tenant aparece pelo dead letter da task. O `retention-purge` continua gravando `retention_runs` por classe.
- O `outbox-sweep` lê `cron_runs` e exporta `cron_last_success_age_s` por cron. Alertas em [observabilidade.md](observabilidade.md#alertas).

### Cloud Storage

Todos com uniform bucket-level access, public access prevention e acesso só por URL assinada de curta duração: 15 min, exceto a leitura de mídia pelo console, de 1 h (ACE-18, [frontend](../03-arquitetura/frontend.md#mídia-no-console)). Caminho sempre prefixado por tenant: `tenants/{tenant_id}/...`; no bucket de mídia, também o prefixo temporário `uploads/{tenant_id}/` do upload pelo navegador (decidido em 25/11/2026). Única exceção: o bucket do widget (P2, proposta, abaixo), que só guarda o bundle estático.

| Bucket | Conteúdo | Lifecycle | Projeto |
|---|---|---|---|
| `autosales-{env}-media` | Mídia do WhatsApp (entrada e saída); nota de voz do agente (`outbound_tts`, proposta). CORS (decidido em 25/11/2026): só a origem do console do ambiente (host `app` e `app-staging`), método `PUT`, cabeçalho `Content-Type`, `max_age` de 300 s, para o upload do navegador por URL assinada em `uploads/{tenant_id}/`; o `register_upload()` copia o objeto para `tenants/{tenant_id}/media/` ([frontend](../03-arquitetura/frontend.md#mídia-no-console)) | Exclusão conforme retenção ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)); `uploads/` apagado em 1 dia (upload não registrado; decidido em 25/11/2026) | staging, prod |
| `autosales-{env}-voice` (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) | Só BIOMETRIA: amostras de clone em `samples/` e gravação da frase de consentimento em `consent/`. No P3 (proposta, ADR 0029): gravação de cadastro e consentimento do avatar em `avatar/`, com os mesmos controles. Soft delete desligado; Data Access audit logs ligados; upload do navegador por URL assinada de escrita, com o mesmo CORS do bucket de mídia (decidido em 25/11/2026); leitura e delete só pelo `sa-worker` | `samples/` apagado em 7 dias pelo lifecycle; `consent/` apagado pelo `worker` junto com a voz | staging, prod (criar no PROJ-5; se o clone de voz não existir, no MS-73) |
| `autosales-{env}-assets` | Assets de campanha, com versionamento. No P3 (proposta): biblioteca de mídia da clínica e artefatos de geração por etapa; prévias e arquivos intermediários da edição de vídeo em prefixo próprio ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md) item 9) | Versões antigas apagadas após 90 dias. Regra própria (proposta) para o prefixo de prévias e intermediários: apagados por lifecycle, prazo a fechar no ACE-32. Saída final é `content_assets` e não entra nessa regra | staging, prod (criar no PROJ-5) |
| `autosales-{env}-documents` | Termos de consentimento assinados (PDF do Autentique, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)) e documentos do paciente gerados pelo `worker` ([ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)) | Exclusão conforme retenção (JUR-22, JUR-25) | staging, prod (criar no PROJ-4) |
| `autosales-{env}-exports` | Exportações LGPD e relatórios | Apagar após 7 dias | staging, prod |
| `autosales-{env}-widget` (P2, proposta, MS-64) | Script de embed do widget de chat web, versionado por caminho ([frontend](../03-arquitetura/frontend.md#widget-de-chat-web)). Exceção à regra acima: sem public access prevention e com leitura pública (`allUsers` com `storage.objectViewer`), servido como backend bucket do Load Balancer. Só arquivos do bundle, sem prefixo de tenant e nunca dado de tenant ou paciente. Escrita só pela SA de deploy do ambiente (`sa-deployer-{env}`) | Versões antigas mantidas enquanto houver site embutindo o caminho; regra a fechar no MS-64 | staging, prod (criar no MS-64) |
| `autosales-prod-db-backup` (proposta, ACE-39) | Export lógico diário do Cloud SQL ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md#cópia-de-backup-fora-da-região)). Sem prefixo de tenant: o export é da instância inteira. Escrita só pelo agente de serviço do Cloud SQL (`storage.objectCreator`); leitura só pelo grupo de break-glass; nenhuma identidade de CI lê objetos. Soft delete desligado (`retention_duration_seconds = 0`): a retention policy travada já impede apagar antes de 30 dias, e o soft delete deixaria o export recuperável por mais 7 | Retention policy de 30 dias travada (Bucket Lock, VAL-03), igual aos 30 backups automáticos, para não alongar o prazo em que o dado do titular sobrevive em backup ([retenção](../03-arquitetura/dados-e-tenancy.md#retenção)). Lifecycle apaga ao vencer | prod |
| `autosales-ops-tfstate` | State do Terraform | Versionamento ligado, 50 versões | ops |

URLs assinadas no Cloud Run usam `signBlob` via IAM, porque não há chave privada no container. A SA que assina precisa de `iam.serviceAccountTokenCreator` sobre si mesma. Cada `signBlob` é uma chamada de rede ao IAM Credentials API, com cota por projeto; por isso a `api` guarda a URL assinada por objeto na memória da instância e a reaproveita até a metade da validade (proposta da revisão de infraestrutura de 12/11/2026, ACE-43). Latência e erro do `signBlob` são medidos como dependência ([observabilidade.md](observabilidade.md#alertas)).

### Secret Manager

Segredos da plataforma, um por integração. Replicação gerenciada pelo usuário em `southamerica-east1`. O Terraform cria o segredo vazio; o valor é adicionado fora do Terraform para não ficar no state.

Uma revisão do Cloud Run que monta segredo sem versão falha no deploy. Por isso cada integração tem uma variável no módulo do ambiente (ex.: `enable_asaas`) e o segredo só é montado quando ela é `true`. Ordem de bootstrap em [ambientes-e-deploy.md](ambientes-e-deploy.md#aplicação).

Rotação (proposta da revisão de infraestrutura de 12/11/2026, ACE-43). O segredo entra como variável, resolvida na partida da instância; uma instância viva (`min 1`) fica dias com o valor antigo. Por isso o Terraform monta versão numérica fixa, nunca `latest`, e a rotação segue esta ordem:

1. `gcloud secrets versions add` com o valor novo.
2. PR troca o número da versão; o `apply` cria revisão nova, promovida por smoke, canary e 100% ([traffic split](ambientes-e-deploy.md#deploy-por-revisão-e-traffic-split)).
3. Só depois de 100% na revisão nova, e sem instância na antiga, revogar a chave antiga no provider e desabilitar a versão antiga.

Segredo que valida webhook (`meta-app-secret`, `asaas-webhook-token`, `autentique-webhook-secret`, `*-webhook-secret`) muda dos dois lados. Na rotação o `webhooks` monta também a versão anterior e aceita as duas, com métrica por versão aceita; a anterior sai no PR seguinte, quando a métrica dela zerar. App Secret do modo `own_app`, que fica no banco: regra em [seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md#webhooks-isolados).

| Segredo | Usado por |
|---|---|
| `openai-api-key` (e o do provider escolhido em [ADR-0012](../adr/0012-provider-de-llm.md)) | `worker` (inclui o copilot); `voice` (proposta, PROJ-5) |
| `google-oauth-client-secret` | `api` (callback OAuth), `worker` (refresh) |
| `meta-app-secret` | `webhooks`, `api`. Só existe quando houver app de Tech Provider ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| `asaas-api-key` | `worker` (quando o billing entrar; só o `worker` chama o Asaas, [ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md)) |
| `asaas-webhook-token` | `webhooks` (quando o billing entrar) |
| `autentique-api-token`, `autentique-webhook-secret` | `worker`, `webhooks` (PROJ-4, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)) |
| `resend-api-key` | `worker` |
| `elevenlabs-api-key` (proposta, PROJ-5, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)). O Google Cloud TTS do PROJ-4 não tem segredo: usa a identidade do `worker` | `worker` |
| `elevenlabs-webhook-secret` (proposta, PROJ-5) | `webhooks` |
| `deadman-ping-url` (proposta, ACE-42): URL de ping do monitor externo ao GCP ([observabilidade.md](observabilidade.md#alertas)) | `worker` (`outbox-sweep`) |
| `tenant-hash-key`: chave HMAC do `tenant_hash` de traces, logs e métricas ([observabilidade](observabilidade.md#traces)); separada da chave do hash de busca (decidido em 25/11/2026) | `api`, `webhooks`, `worker`; `voice` (proposta, PROJ-5) |
| `<fornecedor>-api-key` de cada fornecedor de geração de mídia (P3, proposta, [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md); nomes depois do DEC-63). Vertex AI, se escolhida, usa a identidade do `worker` | `worker` |
| Chave do provider de transcrição, só se não for serviço do Google (P3, proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md); VER-66). Serviço do Google usa a identidade do `worker`, sem segredo | `worker` |
| `<fornecedor>-webhook-secret` (P3, proposta) | `webhooks` |

A chave HMAC do hash de busca de telefone e e-mail ([dados e tenancy](../03-arquitetura/dados-e-tenancy.md#convenções-prd-51)) também é segredo da plataforma, mas ainda não tem linha nesta tabela: o nome e os serviços que a leem estão a definir (VAL-62). Ela é diferente da `tenant-hash-key`.

Tokens por tenant não vão para o Secret Manager. Ficam no banco, cifrados com KMS.

### Cloud KMS

| Keyring / chave | Uso | Rotação |
|---|---|---|
| `autosales` / `tenant-credentials` | Envelope dos tokens por tenant: WhatsApp, app secret por clínica, Google OAuth, Meta, CAPI. Referenciados por `credential_ref` | Automática a cada 90 dias. Versões antigas ficam ativas para decifrar |
| `autosales` / `pii-fields` | DEK por tenant para telefone e e-mail em `contact_channel_identities` e campos de cadastro cifrados ([segurança](../03-arquitetura/seguranca-e-lgpd.md#segredos-e-credenciais)) | Idem |

Keyring por projeto de ambiente, em `southamerica-east1`, proteção `SOFTWARE`. CMEK no Cloud SQL e no GCS fica fora: a cifra padrão do Google basta no porte atual e CMEK adiciona dependência operacional. Detalhes em [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md).

Backups e export dependem destas chaves (proposta da revisão de infraestrutura de 12/11/2026, ACE-39). Os backups e o export lógico guardam o ciphertext de `pii-fields` e `tenant-credentials`, e as chaves `SOFTWARE` não saem do projeto. Perder a versão da chave ou o projeto torna esses campos ilegíveis em todo backup. Por isso:

- `destroy_scheduled_duration` das duas chaves no máximo permitido (120 dias, **a verificar**, VER-71). O valor é fixado na criação da chave, então entra no Terraform do PROJ-0.
- IAM deny policy em `cloudkms.cryptoKeyVersions.destroy` para todos, menos o grupo de break-glass (suporte do deny a essa permissão **a verificar**, VER-71).
- Lien de projeto (`google_resource_manager_lien`, restrição `resourcemanager.projects.delete`) em `autosales-prod`, independente do lien que o Bucket Lock cria (VAL-03). Apagar o projeto exige remover o lien antes.

Rotação por comprometimento (decidido em 25/11/2026). Na suspeita de uso indevido de uma versão de chave: criar versão primária nova; rodar o job `kms-rewrap`, que reembrulha cada `wrapped_dek` com a versão nova e grava `kms_key_version`; conferir que nenhuma linha usa a versão antiga; desabilitar a versão antiga. Ela só é destruída, pelo grupo de break-glass, depois de vencer o último backup ou export que a usa; até lá fica desabilitada e só é reabilitada para um restore. Se a suspeita for de DEK ou segredo exposto, e não da chave, a credencial é trocada no provider (`tenant-credentials`) ou o campo é recifrado com DEK nova (`pii-fields`; onde a DEK fica é a VAL-62). Passos no runbook de rotação do MS-08.

Trilha de quem decifrou e de quem leu segredo (proposta da revisão de infraestrutura de 12/11/2026, ACE-43). Os Data Access audit logs vêm desligados por padrão no Cloud KMS e no Secret Manager, então a trilha que o [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md) promete não existiria. O módulo `security` liga `DATA_READ` (`google_project_iam_audit_config`) para `cloudkms.googleapis.com`, `secretmanager.googleapis.com` e `cloudsql.googleapis.com` (por onde sai o pgAudit; a confirmar no VER-73) em prod. Os registros vão para o bucket de acesso restrito, com o pgAudit do [Cloud SQL](#cloud-sql) ([observabilidade.md](observabilidade.md#logs)). Volume: um registro por decrypt de `tenant-credentials` (um por envio e por chamada a provider) e um por leitura de DEK de `pii-fields`, que tem cache.

### Identity Platform

| Item | Configuração |
|---|---|
| Instância | Uma por projeto (staging e prod têm bases de usuários separadas) |
| Provedores | E-mail e senha |
| MFA | TOTP obrigatório para `owner`, `staff` e todo papel de plataforma, com step-up nas operações sensíveis; a `api` impõe a regra, porque o Identity Platform não obriga MFA por papel ([segurança](../03-arquitetura/seguranca-e-lgpd.md#mfa), [ADR-0009](../adr/0009-identity-platform.md), [ADR-0034](../adr/0034-mfa-obrigatorio-para-staff.md)). SMS desligado (custo por SMS) |
| Multi-tenancy do Identity Platform | Não usar. Tenant e papel ficam no Postgres (`memberships`) |
| Domínios autorizados | Domínio do `web` em cada ambiente |
| E-mails de autenticação | Redefinição de senha e verificação de e-mail em pt-BR, remetente no domínio de envio e link para `/auth/action` do `web` de cada ambiente. Template do Identity Platform ou envio próprio: VAL-34. Configurados no MS-04 (decidido em 25/11/2026) |
| Proteção do login (proposta da revisão de infraestrutura de 12/11/2026, ACE-43) | O navegador manda e-mail e senha direto ao Identity Platform (`identitytoolkit.googleapis.com`), sem passar pelo Load Balancer, então o Cloud Armor não limita tentativa de senha. A proteção fica aqui: proteção contra enumeração de e-mail ligada; reCAPTCHA Enterprise no login por senha, em modo de auditoria nas 2 primeiras semanas e depois bloqueando; chave de API do `web` restrita por referrer HTTP ao domínio do ambiente; cadastro pelo cliente (`signUp`) desligado, com o usuário criado pela `api` (Admin SDK) no cadastro e no aceite de convite, que já passam por ela, pelo job `seed` (só staging; decidido em 25/11/2026) e pelo job `bootstrap-platform-admin` (primeiro `platform_admin`; decidido em 25/11/2026) ([ADR-0009](../adr/0009-identity-platform.md)). O reCAPTCHA do Identity Platform só vale nas chamadas do cliente, e o Admin SDK não passa por ele. Por isso a `api` valida ela mesma um token do reCAPTCHA Enterprise (`createAssessment`) em `POST /api/v1/tenants` e no aceite de convite, com o mesmo modo de auditoria antes de bloquear. Blocking function (`beforeSignIn`) para limite e alerta só se o reCAPTCHA não bastar |

### Artifact Registry

| Item | Configuração |
|---|---|
| Repositório | `autosales` (Docker), em `autosales-ops`, `southamerica-east1` |
| Imagens | `backend` e `web`, tag = SHA do commit |
| Leitura | Agente de serviço do Cloud Run de staging e de prod com `artifactregistry.reader` |
| Limpeza | Manter as 30 versões mais recentes de cada imagem; nunca apagar imagem com tag `prod-*`. A tag é `prod-<short_sha>`, uma por imagem promovida ([ambientes-e-deploy.md](ambientes-e-deploy.md#build-de-imagens)) |

### Load balancer e Cloud Armor

Nos dois ambientes. Cloud Armor só em prod.

`<dominio>` é um domínio provisório neutro, congelado até depois do PROJ-3 (DEC-04, 10/11/2026). O nome ainda não foi registrado: VER-54 ([Pendências](../pendencias/verificacoes.md)).

| Item | Configuração |
|---|---|
| LB | Application Load Balancer externo global, certificados gerenciados pelo Google |
| Logging do LB (proposta, ACE-42) | Ligado no módulo `edge`, sample rate 1.0, nos dois hosts. Vem desligado por padrão. Os request logs de `app.<dominio>` alimentam o bucket de registros de acesso (6 meses); os de `hooks.<dominio>` alimentam o alerta de 5xx e de bloqueio do Cloud Armor ([observabilidade.md](observabilidade.md#logs)) |
| Hosts (prod) | `app.<dominio>/api/*` → `api`, resto de `app.<dominio>` → `web` (mesma origem, cookie HttpOnly, sem CORS; ver [frontend.md](../03-arquitetura/frontend.md)). `hooks.<dominio>` → `webhooks`. `voice.<dominio>` → `voice` (proposta, PROJ-5). `widget.<dominio>` → backend bucket `autosales-{env}-widget` (proposta, MS-64): só o script estático. As chamadas do widget vão a `app.<dominio>/api/v1/widget/*`, a única parte da `api` com CORS, limitado às origens permitidas do tenant; o resto da `api` continua sem CORS |
| Hosts (staging) | Mesmo mapa em `app-staging.<dominio>`, `hooks-staging.<dominio>`, `voice-staging.<dominio>` e `widget-staging.<dominio>` (MS-64) |
| Backends | Serverless NEGs em `southamerica-east1` |
| Cloud Armor: `app` | Regras pré-configuradas OWASP (SQLi, XSS) em modo preview por 2 semanas, depois enforce. Rate limit (proposta da revisão de infraestrutura de 12/11/2026, ACE-43; antes 300 req/min por IP em tudo): 10 req/min por IP em `POST /api/v1/auth/session`, no aceite de convite e em `POST /api/v1/tenants` (cadastro); request com o cookie `__session` limitada por cookie (`enforce_on_key = HTTP_COOKIE`), 300 req/min por sessão; request sem o cookie limitada por IP, 300 req/min. Motivo: por IP, as chamadas SSR do `web` saem pelos IPs de saída do Cloud Run e dividiriam um limite só entre todas as clínicas, e uma recepção atrás de um NAT dividiria 300 req/min entre todas as abas (refetch por evento SSE, um `GET /media/{id}` por miniatura). O SSR repassa o cookie do usuário, então cai no limite da sessão dele. Cookie falso escapa do limite por IP, mas a `api` o recusa com 401 sem consulta ao banco. Valores e combinação das regras a validar (VAL-60). 429 dessa política tem alerta ([observabilidade.md](observabilidade.md#alertas)) |
| Cloud Armor: `hooks` | Sem bloqueio geográfico (Meta e Google entregam de fora do Brasil). **Sem rate limit por IP**: Meta e Google entregam de poucos IPs compartilhados por todos os tenants, e cada mensagem enviada gera vários webhooks de status. Um 429 na borda atrasaria o inbound (NFR-02). Na borda ficam só limite de tamanho de corpo e regras de método e caminho. A proteção fica no serviço: assinatura validada antes de qualquer gravação, sem consulta ao banco nem ao KMS quando o segredo já está em cache (no modo `own_app` há uma resolução por conta, com cache e limite de falta de cache; [integrações](../03-arquitetura/integracoes.md#webhooks), proposta, ACE-43) e deduplicação em `provider_event_dedup`. Rajada de status (por exemplo, a Meta reentregando o backlog depois de uma indisponibilidade) vai para a fila `delivery-status`, com taxa própria, e não atrasa o `inbound` ([Cloud Tasks](#cloud-tasks)) |
| Cloud Armor: `voice` (proposta) | Sem rate limit por IP: o provider de voz entrega de poucos IPs, sem IP fixo abaixo do Enterprise. Na borda, só limite de corpo, método e caminho. A proteção é o token por agente, verificado antes de qualquer I/O |
| Tier | Cloud Armor Standard |

### Service accounts

Uma SA por serviço, papéis mínimos. Papéis de Cloud SQL valem para o papel de banco correspondente via IAM auth.

| SA | Papéis |
|---|---|
| `sa-web` | `logging.logWriter`, `monitoring.metricWriter`, `cloudtrace.agent` |
| `sa-api` | Os três acima; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` nos segredos listados para a `api`; `cloudkms.cryptoKeyEncrypter` em `tenant-credentials` e `cryptoKeyEncrypterDecrypter` em `pii-fields`; `storage.objectAdmin` em `media` e `exports`; `storage.objectViewer` em `documents` (PROJ-4, quando existir; URL assinada de download); `iam.serviceAccountTokenCreator` em si mesma (URL assinada); `cloudtasks.enqueuer`; `iam.serviceAccountUser` em `sa-tasks-invoker`; papel mínimo do Identity Platform para `createSessionCookie`, `revokeRefreshTokens` e a remoção do segundo fator no reset de MFA pela operação (candidato `roles/firebaseauth.admin`; confirmar o mínimo no MS-04, VAL-08); `recaptchaenterprise.agent` para o `createAssessment` do cadastro e do convite (proposta, ACE-43) |
| `sa-webhooks` | Os três de telemetria; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` em `meta-app-secret`, `asaas-webhook-token`, `autentique-webhook-secret` (PROJ-4) e `elevenlabs-webhook-secret` (PROJ-5, proposta), quando existirem; `cloudkms.cryptoKeyDecrypter` só em `tenant-credentials` (app secret por clínica); `cloudtasks.enqueuer` só nas filas dos kinds do ingress e `iam.serviceAccountUser` só em `sa-invoker-ingress` (proposta, ACE-43; antes `enqueuer` no projeto e `sa-tasks-invoker`) |
| `sa-worker` | Os três de telemetria; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` nos segredos do worker; `cloudkms.cryptoKeyEncrypterDecrypter` em `tenant-credentials` e `pii-fields`; `storage.objectAdmin` em `media`, `assets`, `exports`, `documents` (PROJ-4) e `voice` (PROJ-5, proposta), quando existirem; `iam.serviceAccountTokenCreator` em si mesma; `cloudtasks.enqueuer`; `cloudtasks.viewer` nas filas, para o `tasks.get` do `outbox-sweep` (proposta, ACE-33); `iam.serviceAccountUser` em `sa-tasks-invoker` |
| `sa-voice` (proposta, PROJ-5) | Os três de telemetria; `cloudsql.client`, `cloudsql.instanceUser`; `secretmanager.secretAccessor` no segredo do LLM; `cloudtasks.enqueuer` só na fila `call-tools` e `iam.serviceAccountUser` só em `sa-invoker-voice` (proposta, ACE-43). Sem KMS e sem Storage: não decifra credencial de tenant |
| `sa-tasks-invoker` | `run.invoker` só no `worker` e no `worker-media`. Identidade dos tokens OIDC das tasks criadas pela `api` e pelo `worker`. Até a revisão de infraestrutura de 12/11/2026 era também a identidade das tasks do `webhooks` e do `voice` e do Cloud Scheduler |
| `sa-invoker-ingress`, `sa-invoker-voice` (PROJ-5), `sa-invoker-scheduler` (proposta, ACE-43) | `run.invoker` só no `worker`. Identidade dos tokens OIDC das tasks do `webhooks`, das tasks do `voice` e das chamadas do Cloud Scheduler, nessa ordem. O `worker` limita o que cada uma pode chamar ([Cloud Tasks](#cloud-tasks)) |
| `sa-migrator` | `cloudsql.client`, `cloudsql.instanceUser` (papel `autosales_migrator`) |
| `sa-seed` (só staging; decidido em 25/11/2026) | `cloudsql.client`, `cloudsql.instanceUser` (papel `autosales_migrator`); papel mínimo do Identity Platform para criar os usuários de teste pelo Admin SDK (VAL-08; até ela fechar, o candidato da VAL-08); `logging.logWriter` |
| `sa-db-export` (só prod; proposta, ACE-39) | Papel customizado com `cloudsql.instances.export` e `cloudsql.instances.get` na instância de prod; `run.jobsExecutor` no job `db-export` (identidade do Cloud Scheduler e do job); `monitoring.metricWriter`, `logging.logWriter`. Sem leitura no bucket de backup e sem usuário no banco. Quem grava no bucket é o agente de serviço do Cloud SQL |
| `sa-deployer-staging`, `sa-deployer-prod` (em `autosales-ops`, via WIF) | Uma por ambiente ([ADR-0015](../adr/0015-terraform-e-github-actions.md)): `run.developer` e `iam.serviceAccountUser` nas SAs de runtime só do seu projeto. Staging: `artifactregistry.writer` no repositório `autosales` (build e push). Prod: papel customizado só com `artifactregistry.tags.create`, `tags.update`, `tags.get`, `tags.list` no repositório `autosales` (tag `prod-<short_sha>`, sem push de imagem) e `monitoring.viewer` em `autosales-prod` (decisão do canary). A de prod só pode ser assumida com token cujo `environment` seja `prod` ([ambientes-e-deploy.md](ambientes-e-deploy.md#pipeline)) |
| `sa-terraform-staging`, `sa-terraform-prod` (em `autosales-ops`, via WIF; proposta da revisão de infraestrutura de 12/11/2026, ACE-43; antes uma `sa-terraform` só) | Uma por ambiente, como as `sa-deployer-*`: permissões amplas **só no projeto do seu ambiente**, mais o prefixo do seu ambiente no bucket de state. A de staging não tem papel em `autosales-prod`. Só podem ser assumidas da `main` com token cujo `environment` seja o do ambiente. Sem isso, o `apply` de staging, que roda sem aprovação, receberia uma SA que também é admin de prod e contornaria a aprovação do environment `prod` |
| `sa-terraform-plan` (em `autosales-ops`, via WIF) | Só leitura e só staging (proposta da revisão de infraestrutura de 12/11/2026, ACE-38): `roles/viewer` em `autosales-staging` e leitura no bucket de state limitada ao prefixo `staging/` por IAM condition de nome de objeto (VAL-56). Sem acesso a valores de segredo. Usada pelo `plan` de PR e pelo plan semanal de drift de staging. Assumível por PR do próprio repositório; forks excluídos |
| `sa-terraform-plan-prod` (em `autosales-ops`, via WIF; proposta, ACE-38) | Só leitura: `roles/viewer` em `autosales-prod` e leitura no prefixo `prod/` do bucket de state. Só assumível com `ref` da `main` ([ADR-0015](../adr/0015-terraform-e-github-actions.md): plan de prod nunca em PR). Usada pelo plan antes do `apply` em prod e pelo plan semanal de drift de prod |

Nenhuma SA tem chave JSON. CI entra por Workload Identity Federation ([ambientes-e-deploy.md](ambientes-e-deploy.md)).

## O que não criar agora

| Recurso | Quando reconsiderar |
|---|---|
| Pub/Sub | Quando um evento tiver mais de um consumidor independente ([ADR-0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| Memorystore (Redis) | Se rate limit ou cache precisarem de estado compartilhado que o Postgres não atenda bem |
| Cloud NAT e IP fixo | Se um provider exigir allowlist de IP. Previsto para o `worker` antes do pagamento do paciente (P1), se o Asaas tiver allowlist por chave (proposta, ACE-43, VER-74) |
| GKE | Não previsto |
| CMEK em Cloud SQL e GCS | Se contrato de cliente ou auditoria exigir |
| Réplica de leitura do Cloud SQL | Quando relatórios competirem com o tráfego transacional |
| Shared VPC, VPC Service Controls | Com mais projetos ou exigência de perímetro |
| Media server próprio (VM ou GKE com UDP) para ligações | Se o VAL-46 reprovar o SIP direto e o LiveKit Cloud também, ou acima de cerca de 4.000 a 5.000 min/mês de ligação na plataforma ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)) |
| GPU (Cloud Run com GPU ou VM) para geração de mídia self-hosted | Se o piloto VAL-49 mostrar qualidade suficiente e custo por minuto aprovado menor que o da API, ou se nenhum fornecedor cumprir os controles de LGPD ([ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md)). Disponibilidade na região em VER-64 |
