# Ambientes e deploy

Ambientes, pipeline de CI/CD, migrações, rollback, Terraform e regras para mudanças manuais. **Proposta** para o M0. Decisão em [ADR-0015](../adr/0015-terraform-e-github-actions.md). Recursos citados estão em [gcp-topologia.md](gcp-topologia.md).

## Ambientes

| Ambiente | Onde | Dados | Providers externos | Quem publica |
|---|---|---|---|---|
| `local` | Máquina do dev, `compose.yaml` ([monorepo.md](monorepo.md#rodar-localmente)) | Seed sintético | Fakes; opcionalmente contas de teste | O dev |
| `staging` | `autosales-staging` | Seed sintético e conversas de teste. **Nunca** cópia de produção | Contas e números de teste | CI, a cada merge na `main` |
| `production` | `autosales-prod` | Reais | Contas das clínicas | CI, com aprovação manual |

Hoje não existe staging: edge function publicada vale na hora e o teste de agendamento grava na agenda real da profissional ([operacao-e-licoes.md](../01-estado-atual/operacao-e-licoes.md)). Staging com número de teste resolve isso.

Sandbox do agente (SYS-ID-03) é um modo dentro de cada ambiente, não um ambiente. Ver [agent-runtime.md](../03-arquitetura/agent-runtime.md).

## Feature flags

Tabela `feature_flags` no Postgres, com escopo global ou por tenant. Lida pelo backend com cache curto (30 s). Sem serviço externo de flags.

| Uso | Exemplo |
|---|---|
| Liberar funcionalidade por clínica | Clínica migrada recebe a nova tela de inbox antes das demais |
| Desligar caminho novo sem deploy | Voltar ao comportamento anterior de lembretes |

Kill switch e liberação comercial não são flags: kill switch é controle operacional ([agent-runtime.md](../03-arquitetura/agent-runtime.md#controles-de-ativação)) e recurso de plano é entitlement ([Configurações](../03-arquitetura/configuracoes.md#feature-flags)).

Toda flag tem dono e data de remoção. Flag de lançamento é apagada após 30 dias em 100%.

Versões de prompt e policy por clínica são dados versionados, não flags nem deploy ([agent-runtime.md](../03-arquitetura/agent-runtime.md)).

## Pipeline

GitHub Actions. Autenticação no GCP por Workload Identity Federation ([ADR-0015](../adr/0015-terraform-e-github-actions.md)). Nenhuma chave JSON.

| Onde | Condição |
|---|---|
| Provider WIF em `autosales-ops` | `assertion.repository_id` e `assertion.repository_owner_id` deste repositório. IDs imutáveis: um repositório ou organização apagado e recriado com o mesmo nome não herda o acesso |
| `sa-terraform-plan` | Condição do provider. Workflows de PR de forks não recebem token OIDC |
| `sa-deployer-staging`, `sa-terraform` (apply em staging) | Condição do provider + `assertion.ref == 'refs/heads/main'` + `assertion.environment == 'staging'` |
| `sa-deployer-prod`, `sa-terraform` (apply em prod) | Condição do provider + `assertion.ref == 'refs/heads/main'` + `assertion.environment == 'prod'` |

O WIF não enxerga a aprovação do GitHub. A regra de proteção do environment `prod` (revisores obrigatórios) só vale porque o token só traz `environment: prod` depois que o job daquele environment foi aprovado.

Execuções não se sobrepõem: o workflow usa `concurrency: deploy-staging` e `concurrency: deploy-prod` com `cancel-in-progress: false`. Antes de promover para 100%, o job confere que o SHA ainda é o mais recente aprovado para o ambiente; se não for, não promove.

```mermaid
flowchart LR
  PR[Pull request] --> CHK[Checks]
  CHK --> MERGE[Merge na main]
  MERGE --> BUILD[Build imagens<br/>tag = SHA]
  BUILD --> AR[(Artifact Registry)]
  AR --> STG_MIG[staging: job migrate]
  STG_MIG --> STG_DEP[staging: deploy sem tráfego]
  STG_DEP --> STG_SMOKE[smoke na URL da tag]
  STG_SMOKE --> STG_100[staging: 100%]
  STG_100 --> APPROVE{Aprovação<br/>environment prod}
  APPROVE --> PRD_MIG[prod: job migrate]
  PRD_MIG --> PRD_DEP[prod: deploy sem tráfego]
  PRD_DEP --> PRD_SMOKE[smoke na URL da tag]
  PRD_SMOKE --> CANARY[canary 10%<br/>15 min]
  CANARY -->|métricas ok e amostra mínima| PRD_100[prod: 100%]
  CANARY -->|amostra insuficiente| MANUAL[promoção manual]
  CANARY -->|erro| RB[rollback]
```

### Checks de PR

| Check | Quando |
|---|---|
| `uvx ruff check` e `uvx ruff format --check` | Sempre |
| `pytest` com Postgres em container, incluindo testes cross-tenant e de RLS | Mudança em `apps/api` |
| Migração aplica do zero e sobre o schema anterior | Mudança em `apps/api/migrations` |
| ESLint, `tsc --noEmit`, build do Next.js | Mudança em `apps/web` ou `packages` |
| Cliente OpenAPI atualizado | Mudança em `apps/api` ou `packages/api-client` |
| Suite de evals do agente | Mudança no runtime do agente, tools, policies padrão ou `evals/`. Testes de tolerância zero (ação não autorizada, vazamento cross-tenant, falsa confirmação de reserva) bloqueiam o merge |
| `terraform fmt`, `validate` e `plan` dos ambientes afetados (com `sa-terraform-plan`, só leitura), com o plan no comentário do PR | Mudança em `infra/` |

### Build de imagens

- Duas imagens: `backend` e `web`. Build com cache do Docker em camadas do Artifact Registry.
- Tag = SHA do commit. A mesma imagem (mesmo digest) vai para staging e depois para prod. Não há rebuild por ambiente.
- Configuração por ambiente vem de variáveis do Cloud Run, nunca do build. Exceção: variáveis `NEXT_PUBLIC_*` do Next.js são embutidas no build; manter nelas só valores iguais nos dois ambientes ou ler configuração pública de um endpoint em runtime ([frontend.md](../03-arquitetura/frontend.md)).
- Após o deploy em prod, a imagem recebe também a tag `prod-<short_sha>` para não ser apagada pela limpeza. Tag por SHA, não por data: dois deploys no mesmo dia não movem a mesma tag. Quem grava a tag é `sa-deployer-prod`, com papel restrito a tags ([gcp-topologia.md](gcp-topologia.md#service-accounts)).

### Migrações

1. O pipeline atualiza o job `migrate` para a imagem nova e executa `gcloud run jobs execute migrate --wait`. O job toma `pg_advisory_lock` antes do `alembic upgrade`; o `concurrency` do workflow já evita duas execuções, o lock cobre execução manual.
2. Se o job falhar, o deploy para. A versão anterior continua servindo.
3. Só depois os serviços são publicados.

Regras:

- **Expand/contract.** A migração precisa funcionar com o código atual e com o novo. Remover coluna exige dois deploys: parar de usar, depois remover.
- `alembic downgrade` não roda em produção. Rollback de código não depende de rollback de schema.
- Migração longa (backfill) roda como job separado, em lotes, fora do caminho do deploy.
- Índices em tabela grande com `CREATE INDEX CONCURRENTLY`, em migração própria fora de transação.
- Toda tabela de negócio nova nasce com `tenant_id` e RLS ([dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md)). O teste de migração verifica.

### Deploy por revisão e traffic split

Cada serviço (`web`, `api`, `webhooks`, `worker`) é publicado assim:

```bash
gcloud run deploy api --image=...:${SHA} --no-traffic --tag=sha-${SHORT_SHA}
# smoke test na URL da tag (https://sha-<short>---api-<...>.run.app)
gcloud run services update-traffic api --to-tags=sha-${SHORT_SHA}=10    # prod: canary
gcloud run services update-traffic api --to-latest                       # após 15 min sem alerta
```

- A URL da tag (`run.app`) obedece ao ingress do serviço: com `internal-and-cloud-load-balancing` ou `internal`, o runner do GitHub não alcança. Proposta, **a validar no M0**: o smoke roda como Cloud Run Job (`smoke`) com Direct VPC egress `all-traffic` e Private Google Access na sub-rede, o que conta como tráfego interno, chamando a URL da tag (no `worker`, com token OIDC de uma SA com `run.invoker`). Alternativa: rota no Load Balancer por cabeçalho para a revisão com tag.
- Staging vai direto a 100% após o smoke.
- Prod: smoke na URL da tag, depois 15 min em 10%. O workflow consulta Cloud Monitoring (`monitoring.viewer` de `sa-deployer-prod`): taxa de 5xx da revisão nova, latência p95 e erros de provider. Acima dos limiares de [observabilidade.md](observabilidade.md), o tráfego volta para a revisão anterior.
- Amostra mínima: a decisão automática só vale com pelo menos 200 requests na revisão nova (valor inicial). Abaixo disso, o workflow estende a janela por mais 15 min e, se ainda faltar amostra, pede promoção manual.
- Com 2 clínicas, `webhooks` e `worker` recebem poucas requests em 10% por 15 min e o gate quase nunca tem amostra. Até haver mais tenants, a proteção real é o smoke test na URL da tag mais o rollback rápido. O canary passa a ter efeito com volume.
- Tasks do Cloud Tasks e chamadas do Cloud Scheduler também seguem o traffic split do `worker`. Handlers precisam aceitar payloads da versão anterior e da nova durante o canary.
- Mudança de formato de payload de task ou evento: versionar (`schema_version`) e aceitar as duas versões por um ciclo de deploy.

### Rollback

| Situação | Ação |
|---|---|
| Revisão nova com erro | `gcloud run services update-traffic <svc> --to-revisions=<anterior>=100`. Segundos. Workflow manual `rollback` no Actions faz isso para os quatro serviços |
| Migração com erro de dados | Corrigir para frente com nova migração. Em último caso, PITR do Cloud SQL para instância nova e troca de conexão ([observabilidade.md](observabilidade.md#runbooks)) |
| Prompt ou policy de clínica com problema | Voltar a versão anterior pela configuração, sem deploy ([agent-runtime.md](../03-arquitetura/agent-runtime.md)) |
| Cutover de clínica com problema | Republicar a versão de rollback do workflow no n8n, que recria a assinatura de webhook ([cutover-por-clinica.md](../05-migracao/cutover-por-clinica.md#rollback)) |

## Seeds

| Ambiente | Seed |
|---|---|
| `local` | Job `seed` (`python -m autosales.entrypoints.jobs.seed`): tenant demo, owner e staff de teste, serviços, profissionais, horários, conversas fictícias |
| `staging` | O mesmo seed, executado pelo job `seed` sob demanda. Usuários de teste com e-mails de domínio de teste |
| `production` | Só dados de referência obrigatórios por migração (ex.: planos). Nenhum dado fictício |

Dados de produção nunca são copiados para staging. Para reproduzir um caso real, criar fixture sintética equivalente.

## Contas de teste dos providers

| Provider | Staging e local | Observação |
|---|---|---|
| WhatsApp Cloud API | App Meta de desenvolvimento com o número de teste que a Meta fornece, e um número piloto dedicado para testes de ponta a ponta | Primeiro cutover é desse número ([estrategia.md](../05-migracao/estrategia.md)). Templates de teste aprovados no app de teste |
| Google Calendar | Conta Google de teste com agendas por profissional fictício. Cliente OAuth separado, com o app em status "In production" (em "Testing" o refresh token expira em 7 dias, [ADR-0014](../adr/0014-calendar-provider-google.md)); a F2 confere o token depois de 7 dias | Elimina o teste em agenda real |
| Meta Marketing API e CAPI | Conta de anúncios de teste e pixel de teste | CAPI com `test_event_code` |
| LLM | Chave e projeto separados por ambiente, com limite de gasto mensal | Custos de staging visíveis à parte |
| Stripe | Modo de teste | Quando o billing entrar |
| Resend | Domínio de teste | |
| Identity Platform | Instância própria de staging | Usuários de teste não existem em prod |

Credenciais dessas contas ficam no Secret Manager de `autosales-staging` (plataforma) ou cifradas no banco de staging (por tenant), como em prod.

## Terraform

### Layout

```text
infra/terraform/
├── modules/
│   ├── network/            VPC, sub-rede, Private Services Access
│   ├── cloud-run-service/  Serviço, SA, IAM de invoker, Direct VPC egress
│   ├── cloud-run-job/      Job (migrate, seed, etl-clinic), SA, Direct VPC egress para o Cloud SQL
│   ├── cloud-sql/          Instância, bancos, usuários IAM, backups
│   ├── tasks/              Filas do Cloud Tasks
│   ├── scheduler/          Jobs do Cloud Scheduler
│   ├── storage/            Buckets e lifecycle
│   ├── security/           KMS, Secret Manager (sem valores), Identity Platform
│   ├── edge/               Load balancer, certificados, Cloud Armor
│   └── monitoring/         Alertas, dashboards, uptime checks, canais
├── envs/
│   ├── staging/            main.tf, terraform.tfvars, backend gcs prefix=staging
│   └── prod/               backend gcs prefix=prod
└── ops/                    autosales-ops: bucket de state, Artifact Registry, WIF, sa-deployer-*, sa-terraform, sa-terraform-plan
```

### Estado

- Bucket `autosales-ops-tfstate`, versionamento ligado, prefixo por ambiente. Lock nativo do backend GCS.
- `ops/` é aplicado uma vez de forma manual (bootstrap) com state local, depois migrado para o bucket que ele mesmo criou.
- Projetos GCP e vínculo de faturamento: criados no bootstrap.

### Divisão Terraform × CI

| Recurso | Terraform controla | CI controla | `lifecycle.ignore_changes` |
|---|---|---|---|
| Serviços Cloud Run (`web`, `api`, `webhooks`, `worker`) | Existência e configuração (SA, recursos, escala, VPC, variáveis, segredos montados) | Imagem e distribuição de tráfego entre revisões | `template[0].containers[0].image`, `traffic`, anotações do cliente de deploy |
| Jobs Cloud Run (`migrate`, `seed`, `etl-clinic`) | Existência e configuração (SA, recursos, VPC, segredos) | Imagem | `template[0].template[0].containers[0].image`, anotações do cliente de deploy |

Sem isso, cada `apply` desfaz o deploy do CI, e um `apply` no meio de um deploy faria o próximo `migrate` rodar com imagem antiga.

### Aplicação

- PR com mudança em `infra/` mostra o `plan` (`sa-terraform-plan`).
- `apply` em staging após merge, automático.
- `apply` em prod pelo workflow `terraform-prod`, com aprovação manual no environment `prod` do GitHub.
- Drift: workflow semanal roda `plan` nos dois ambientes com `sa-terraform-plan` e abre issue se houver diferença.

Segredos novos seguem esta ordem, porque revisão que monta segredo sem versão falha no deploy:

1. `apply` cria o segredo vazio (variável da integração ainda `false`).
2. Alguém com acesso adiciona a versão (`gcloud secrets versions add`).
3. PR liga a variável da integração (ex.: `enable_stripe = true`); o `apply` monta o segredo no serviço.
4. Deploy normal.

## Mudanças manuais

| Regra | Detalhe |
|---|---|
| Padrão | Nenhuma mudança manual em staging ou prod pelo console ou `gcloud` |
| Break-glass | Permitido em incidente. Quem fizer registra no canal de incidente o que mudou e abre PR no Terraform em até 24 h |
| Exceções permanentes | Valores de segredos (`gcloud secrets versions add`), execução dos jobs `etl-clinic` e `seed`, rollback de tráfego |
| Acesso humano a prod | Grupo de plantão com papel de leitura. Escrita via elevação temporária (IAM condition com expiração), registrada |
| Acesso a dados de prod | Só via ferramenta auditada; consulta direta ao banco com Cloud SQL Studio ou proxy, com registro do motivo ([seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md)) |

Lição do atual: alteração salva e não publicada no n8n ficou duas semanas sem efeito ([operacao-e-licoes.md](../01-estado-atual/operacao-e-licoes.md)). No sistema novo, a única versão que vale é a que o pipeline publicou, e a revisão ativa de cada serviço aparece no Cloud Run com o SHA.
