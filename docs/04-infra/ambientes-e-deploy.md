# Ambientes e deploy

Ambientes, pipeline de CI/CD, migrações, rollback, Terraform e regras para mudanças manuais. **Aceito** (ACE-02, 10/11/2026); itens VAL-* abertos podem reabrir um ponto. Decisão em [ADR-0015](../adr/0015-terraform-e-github-actions.md). Recursos citados estão em [gcp-topologia.md](gcp-topologia.md).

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
| Liberar funcionalidade por clínica | Clínica piloto recebe a nova tela de inbox antes das demais |
| Desligar caminho novo sem deploy | Voltar ao comportamento anterior de lembretes |

Kill switch e liberação comercial não são flags: kill switch é controle operacional ([agent-runtime.md](../03-arquitetura/agent-runtime.md#controles-de-ativação)) e recurso de plano é entitlement ([Configurações](../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#feature-flags)).

Toda flag tem dono e data de remoção. Flag de lançamento é apagada após 30 dias em 100%.

Versões de prompt e policy por clínica são dados versionados, não flags nem deploy ([agent-runtime.md](../03-arquitetura/agent-runtime.md)).

## Pipeline

GitHub Actions. Autenticação no GCP por Workload Identity Federation ([ADR-0015](../adr/0015-terraform-e-github-actions.md)). Nenhuma chave JSON.

| Onde | Condição |
|---|---|
| Provider WIF em `autosales-ops` | `assertion.repository_id` e `assertion.repository_owner_id` deste repositório. IDs imutáveis: um repositório ou organização apagado e recriado com o mesmo nome não herda o acesso |
| `sa-terraform-plan` | Condição do provider. Workflows de PR de forks não recebem token OIDC. Só faz `plan` de staging: lê só o prefixo `staging/` do state (proposta da revisão de infraestrutura de 12/11/2026, ACE-38) |
| `sa-terraform-plan-prod` (proposta, ACE-38) | Condição do provider + `assertion.ref == 'refs/heads/main'`. `plan` de prod nunca roda em PR: o state guarda valores sensíveis e um PR pode alterar o workflow ([ADR-0015](../adr/0015-terraform-e-github-actions.md)) |
| `sa-deployer-staging`, `sa-terraform-staging` (apply em staging) | Condição do provider + `assertion.ref == 'refs/heads/main'` + `assertion.environment == 'staging'` |
| `sa-deployer-prod`, `sa-terraform-prod` (apply em prod) | Condição do provider + `assertion.ref == 'refs/heads/main'` + `assertion.environment == 'prod'` |

O WIF não enxerga a aprovação do GitHub. A regra de proteção do environment `prod` (revisores obrigatórios) só vale porque o token só traz `environment: prod` depois que o job daquele environment foi aprovado. E só vale se nenhuma SA assumível sem esse token tiver papel em prod: por isso o Terraform tem uma SA por ambiente, como o deploy (proposta da revisão de infraestrutura de 12/11/2026, ACE-43, [gcp-topologia.md](gcp-topologia.md#service-accounts)).

Execuções não se sobrepõem: o workflow usa `concurrency: staging-mutation` e `concurrency: prod-mutation` (grupos descritos abaixo) com `cancel-in-progress: false`. Antes de promover para 100%, o job confere que o SHA ainda é o mais recente aprovado para o ambiente; se não for, não promove.

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-38): o grupo de concurrency é um por ambiente para tudo que muda o ambiente, não só para o deploy. `deploy-prod` e `terraform-prod` usam o mesmo grupo `prod-mutation` (e `staging-mutation` em staging). Assim um `apply` nunca roda no meio de um canary, como o ADR-0015 exige. No GitHub Actions, uma execução pendente nova cancela a pendente anterior do mesmo grupo, então o prod pode pular SHAs. Isso é esperado e é por isso que a migração contract tem a [trava abaixo](#migrações).

O `rollback` fica fora desse grupo, num grupo próprio (`prod-rollback`, `staging-rollback`). No grupo comum, ele esperaria o deploy em canary terminar (até os 15 min sem alerta) e seria cancelado por um push na `main` que entrasse na fila depois dele. O primeiro passo do `rollback` cancela as execuções ativas e pendentes do grupo de mutação do ambiente (`gh run cancel`) e só então chama `update-traffic`.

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
| Lint de CSS que barra cor literal fora de `styles/tokens.css` e script de contraste dos pares de token ([frontend.md](../03-arquitetura/frontend.md#convenções)) | Mudança em `apps/web` |
| Cliente OpenAPI atualizado | Mudança em `apps/api` ou `packages/api-client` |
| Suite de evals do agente | Mudança no runtime do agente, tools, policies padrão ou `evals/`. Testes de tolerância zero (ação não autorizada, vazamento cross-tenant, falsa confirmação de reserva) bloqueiam o merge |
| `terraform fmt`, `validate` e `plan` de staging (com `sa-terraform-plan`, só leitura), com o plan no comentário do PR. O `plan` de prod roda só na `main`, antes do `apply` ([Aplicação](#aplicação)) | Mudança em `infra/` |

Proteção da `main` (decidido em 25/11/2026; entregue no [MS-03](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-03-ci-cd.md)). Um ruleset do GitHub na `main` exige pull request, permite só squash merge, recusa push direto e não tem lista de bypass. Os checks da tabela são filtrados por caminho, e um check obrigatório que não roda deixaria o PR travado. Por isso o único check obrigatório é um agregador (ex.: `ci-ok`), que sempre roda e só passa se todos os checks disparados pelo PR passaram. É o que faz o "bloqueiam o merge" valer para a suíte de evals, que entra no agregador no MS-16. O ruleset em repositório privado depende do plano do GitHub (VER-01).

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

- **Expand/contract.** A migração precisa funcionar com o código atual e com o novo. Remover coluna exige dois deploys **em prod**: parar de usar, depois remover.
- **Contract amarrado ao SHA em prod** (proposta da revisão de infraestrutura de 12/11/2026, ACE-38). Como o prod pode pular SHAs, o commit que para de usar a coluna e o que a remove podem chegar juntos, e o `migrate` apagaria a coluna enquanto a revisão antiga ainda serve 100% do tráfego. Por isso a migração que remove ou renomeia algo (contract) declara no cabeçalho `requires_deployed = <SHA que parou de usar>`. Um passo do workflow de deploy no GitHub Actions, antes de executar o job `migrate`, faz a conferência: checkout com histórico completo, `gcloud run services describe` com a SA de deploy para ler o label `commit-sha` da revisão que atende 100% do tráfego em cada serviço, e `git merge-base --is-ancestor` contra os `requires_deployed` pendentes. Se algum SHA não contém o requisito, o job não é executado. O job em si não faz a conferência: a imagem não traz o `.git` e `sa-migrator` não lê o Cloud Run. O deploy para e quem publica promove antes o SHA intermediário.
- **Piso do rollback.** O workflow `rollback`, no mesmo esquema (passo do Actions com checkout completo e `git merge-base`), recusa revisão cujo SHA não contém o `requires_deployed` de toda migração contract já aplicada em prod (lida da cadeia do Alembic) nem o deploy K de um [formato novo](#formato-novo-em-duas-fases) cuja flag de gravação está ligada. Abaixo do piso, o caminho é corrigir para frente.
- `alembic downgrade` não roda em produção. Rollback de código não depende de rollback de schema.
- Migração longa (backfill) roda como job separado, em lotes, fora do caminho do deploy.
- Índices em tabela grande com `CREATE INDEX CONCURRENTLY`, em migração própria fora de transação.
- Toda tabela de negócio nova nasce com `tenant_id` e RLS ([dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md)). O teste de migração verifica.
- **Lock com limite** (proposta da revisão de infraestrutura de 12/11/2026, ACE-37). DDL como `ALTER TABLE` pede `ACCESS EXCLUSIVE`. Se esperar atrás de uma transação aberta, todas as leituras e escritas naquela tabela entram na fila atrás dele, e os pools lotam em segundos. Por isso cada migração roda com `SET lock_timeout = '3s'` e um `statement_timeout` próprio. Sem lock, o job tenta de novo com backoff (até 5 vezes) e depois falha sem aplicar; o deploy para, como no passo 2. Timeouts dos outros papéis em [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md#timeouts-por-papel).
- **Constraint em duas etapas.** Enums são `text` + `CHECK`, então mudar um enum é trocar constraint. `ADD CONSTRAINT ... NOT VALID` numa migração e `VALIDATE CONSTRAINT` na seguinte, para não varrer a tabela segurando o lock. O CI roda um linter de migração (ex.: `squawk`) que barra DDL que reescreve tabela ou pega lock longo.
- O `migrate` de prod não roda junto com backfill nem com os crons de lote (`retention-purge`, `dedup-cleanup`, `projections-rebuild`, [horários](gcp-topologia.md#cloud-scheduler)).
- O teste de migração roda também contra volume próximo ao de produção (VAL-55): o seed sintético do staging é pequeno e não mostra lock nem varredura longa.

### Deploy por revisão e traffic split

Cada serviço (`web`, `api`, `webhooks`, `worker`; `voice` quando existir, proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)) é publicado assim:

```bash
gcloud run deploy api --image=...:${SHA} --no-traffic --tag=sha-${SHORT_SHA}
# smoke test na URL da tag (https://sha-<short>---api-<...>.run.app)
gcloud run services update-traffic api --to-tags=sha-${SHORT_SHA}=10    # prod: canary
gcloud run services update-traffic api --to-tags=sha-${SHORT_SHA}=100   # após 15 min sem alerta
```

- O tráfego fica sempre fixo numa revisão com nome ou tag, nunca em `--to-latest` (proposta da revisão de infraestrutura de 12/11/2026, ACE-38). Mudança de variável ou segredo pelo Terraform cria revisão nova ([ADR-0015](../adr/0015-terraform-e-github-actions.md)); com tráfego fixo ela nasce com 0% e não pula smoke nem canary. O workflow `terraform-prod` dá tag a essa revisão e a promove pelo mesmo caminho: smoke, canary e 100%.

- A URL da tag (`run.app`) obedece ao ingress do serviço: com `internal-and-cloud-load-balancing` ou `internal`, o runner do GitHub não alcança. Proposta, **a validar no PROJ-0**: o smoke roda como Cloud Run Job (`smoke`) com Direct VPC egress `all-traffic` e Private Google Access na sub-rede, o que conta como tráfego interno, chamando a URL da tag (no `worker`, com token OIDC de uma SA com `run.invoker`). Alternativa: rota no Load Balancer por cabeçalho para a revisão com tag.
- Staging vai direto a 100% após o smoke.
- Prod: smoke na URL da tag, depois 15 min em 10%. O workflow consulta Cloud Monitoring (`monitoring.viewer` de `sa-deployer-prod`): taxa de 5xx da revisão nova, latência p95 e erros de provider. Acima dos limiares de [observabilidade.md](observabilidade.md), o tráfego volta para a revisão anterior.
- Amostra mínima: a decisão automática só vale com pelo menos 200 requests na revisão nova (valor inicial). Abaixo disso, o workflow estende a janela por mais 15 min e, se ainda faltar amostra, pede promoção manual.
- Com 2 clínicas, `webhooks` e `worker` recebem poucas requests em 10% por 15 min e o gate quase nunca tem amostra. Até haver mais tenants, a proteção real é o smoke test na URL da tag mais o rollback rápido. O canary passa a ter efeito com volume.
- Tasks do Cloud Tasks e chamadas do Cloud Scheduler também seguem o traffic split do `worker`. No canary e depois de um rollback, a revisão antiga recebe tasks gravadas pela nova.
- O `platform_bundle` (template de sistema, policy packs, vozes prontas) viaja na imagem. O canary dele é este: 10% das requests de todos os tenants, sem escolher clínica, e dois turnos da mesma conversa podem rodar em bundles diferentes durante a janela (cada um grava o seu `platform_bundle_version`). Não há canary de bundle por tenant (proposta da revisão de infraestrutura de 12/11/2026, ACE-38). A proteção é a suíte de todos os tenants no CI. Troca de modelo não depende disso: vai pelo `model_profile` do release, que tem canary por tenant ([ciclo de vida](../03-arquitetura/configuracoes/ciclo-de-vida.md)).

#### Formato novo em duas fases

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-38). Vale para payload de task (`outbox`), evento (`domain_events`) e documento de configuração (`config_releases`, `config_drafts`). A revisão antiga não sabe ler um formato ou um `kind` que não existia quando foi escrita, então ler e gravar entram em deploys diferentes:

1. Deploy K aprende a ler a versão nova (ou o `kind` novo) e continua gravando a antiga.
2. Deploy K+1 passa a gravar a nova, atrás de uma flag em `feature_flags`. A flag só liga depois que K+1 está em 100%. Desligar a flag volta a gravar o formato antigo sem deploy.
3. O leitor da versão antiga só sai quando não resta nenhuma linha dela em `outbox` (`pending`, `enqueued` ou `dead`), nenhum evento dela em `domain_events` nem release ou rascunho que dependa dele sem upgrade. Quem confere é um teste de pré-deploy contra prod, não a contagem de deploys. Onde o teste roda e com qual service account e papel de banco está em aberto (VAL-61, [validações](../pendencias/validacoes.md)).

Com a flag ligada, o [piso do rollback](#migrações) é o deploy K. Para voltar abaixo dele, desligar a flag antes. Task com `kind` ou `schema_version` que a revisão não conhece responde 5xx (retentável), nunca `dead` por erro de negócio: a próxima tentativa tende a cair na revisão nova. Regra do documento de configuração em [Configurações](../03-arquitetura/configuracoes/classes-de-dado-e-armazenamento.md).

### Rollback

| Situação | Ação |
|---|---|
| Revisão nova com erro | `gcloud run services update-traffic <svc> --to-revisions=<anterior>=100`. Segundos. Workflow manual `rollback` no Actions faz isso para os quatro serviços (cinco com o `voice` proposto). Proposta (ACE-38): o workflow respeita o [piso do rollback](#migrações) e também regrava a imagem do template para a da revisão anterior (`gcloud run deploy <svc> --image=<anterior> --no-traffic`), para que a próxima revisão criada pelo Terraform não volte com a imagem ruim |
| Release de configuração ilegível depois de rollback de código | Não deve acontecer com o [formato em duas fases](#formato-novo-em-duas-fases). Se acontecer, apontar o tenant para um release anterior, sem deploy |
| Migração com erro de dados | Corrigir para frente com nova migração. Em último caso, PITR do Cloud SQL para um clone, com filas congeladas e reconciliação dos efeitos externos ([runbook de restore](observabilidade.md#restore-do-cloud-sql)) |
| Prompt ou policy de clínica com problema | Voltar a versão anterior pela configuração, sem deploy ([agent-runtime.md](../03-arquitetura/agent-runtime.md)) |

## Seeds

| Ambiente | Seed |
|---|---|
| `local` | Job `seed` (`python -m autosales.entrypoints.jobs.seed`): tenant demo, owner e staff de teste, serviços, profissionais, horários, release v1 publicado, assinatura cortesia do tenant demo no [plano interno](../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19) (DEC-75), funil padrão, conversas fictícias |
| `staging` | O mesmo seed, executado pelo job `seed` sob demanda, com a SA `sa-seed`, que cria os usuários de teste no Identity Platform de staging (decidido em 25/11/2026; papel mínimo na VAL-08). Usuários de teste com e-mails de domínio de teste; o owner e o staff de teste cadastram o TOTP no primeiro login (MFA obrigatório para os dois, [ADR 0034](../adr/0034-mfa-obrigatorio-para-staff.md)) |
| `production` | Só dados de referência obrigatórios por migração (ex.: o plano interno da DEC-75, criado por migração no MS-10). Nenhum dado fictício. O primeiro `platform_admin` nasce pelo job `bootstrap-platform-admin`, nunca por seed nem por migração |

Primeiro `platform_admin` (staging e prod; decidido em 25/11/2026): job Cloud Run `bootstrap-platform-admin` (`python -m autosales.entrypoints.jobs.bootstrap_platform_admin`), executado uma vez por ambiente e entregue no [MS-04](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md). O e-mail vai como argumento da execução, nunca no repositório; em prod, quem executa usa a elevação temporária de [Mudanças manuais](#mudanças-manuais), onde a execução está entre as exceções permanentes. O job cria o usuário no Identity Platform pelo Admin SDK, sem senha, ou reaproveita o usuário se ele já existe, e grava `users`, `platform_roles` (`platform_admin`, com `granted_by_user_id` igual ao próprio usuário) e `audit_logs` (ator `system`) pela função `platform_bootstrap_admin` ([operações cross-tenant](../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant)), que recusa se já houver `platform_admin` ativo. A pessoa define a senha por "Esqueci a senha" e cadastra o TOTP no primeiro login. O job roda com a `sa-api`. O primeiro `owner` de cada clínica nasce por convite da área admin ([MS-33](../05-planejamento/iniciativas/2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md)) e, do P0 lançamento em diante, também pelo cadastro (MS-40); em local e staging, também pelo `seed`.

Dados de produção nunca são copiados para staging. Para reproduzir um caso real, criar fixture sintética equivalente.

Release do tenant demo (decidido em 25/11/2026): o seed grava no tenant demo um release v1 já publicado, para o agente responder em local e staging. É a única publicação fora dos gates do [ciclo de vida](../03-arquitetura/configuracoes/ciclo-de-vida.md): sem Simulador, eval e step-up, com `status = approved`, `eval_run_id`, `created_by_user_id` e `published_by_user_id` nulos, e `config_deployment_log` com `action = publish`, `actor_type = system` e `reason = seed`. Só grava se o tenant demo ainda não tem release. O seed nunca roda em produção.

Tenant de demonstração do go-live (decidido em 25/11/2026): não é o tenant demo. É um tenant próprio em staging, criado pela operação na área admin ([MS-33](../05-planejamento/iniciativas/2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md)) e configurado como a clínica piloto, só com contatos e dados fictícios, a agenda Google de teste e o número de teste do WhatsApp ([contas de teste](#contas-de-teste-dos-providers)). O seed não toca nele, porque pode rodar de novo no tenant demo. A operação convida a pessoa da clínica piloto, que testa nele as tarefas do dia a dia antes do go-live (MS-36; R-22, R-23). É o mesmo tenant do ensaio em staging (VAL-31) e do treino da equipe por papel.

## Contas de teste dos providers

| Provider | Staging e local | Observação |
|---|---|---|
| WhatsApp Cloud API | App Meta de desenvolvimento com o número de teste que a Meta fornece, e um número piloto dedicado para testes de ponta a ponta | Templates de teste aprovados no app de teste |
| Google Calendar | Conta Google de teste com agendas por profissional fictício. Cliente OAuth separado, com o app em status "In production" (em "Testing" o refresh token expira em 7 dias, [ADR-0014](../adr/0014-calendar-provider-google.md)); antes do go-live da clínica piloto, conferir o token depois de 7 dias | Elimina o teste em agenda real |
| Meta Marketing API e CAPI | Conta de anúncios de teste e pixel de teste | CAPI com `test_event_code` |
| LLM | Chave e projeto separados por ambiente, com limite de gasto mensal | Custos de staging visíveis à parte |
| Asaas | Sandbox | Quando o billing entrar |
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
│   ├── cloud-run-job/      Job (migrate, seed, bootstrap-platform-admin), SA, Direct VPC egress para o Cloud SQL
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
└── ops/                    autosales-ops: bucket de state, Artifact Registry, WIF, sa-deployer-*, sa-terraform-staging, sa-terraform-prod, sa-terraform-plan, sa-terraform-plan-prod
```

### Estado

- Bucket `autosales-ops-tfstate`, versionamento ligado, prefixo por ambiente. Lock nativo do backend GCS.
- `ops/` é aplicado uma vez de forma manual (bootstrap) com state local, depois migrado para o bucket que ele mesmo criou.
- `envs/staging` e `envs/prod` nunca são aplicados à mão, nem no primeiro `apply`: os workflows de apply (`terraform-staging` e `terraform-prod`) e os environments `staging` e `prod` do GitHub nascem com o `ops/`, no MS-02, e fazem o primeiro `apply` de cada ambiente (decidido em 25/11/2026).
- Projetos GCP e vínculo de faturamento: criados no bootstrap.

### Divisão Terraform × CI

| Recurso | Terraform controla | CI controla | `lifecycle.ignore_changes` |
|---|---|---|---|
| Serviços Cloud Run (`web`, `api`, `webhooks`, `worker`; `voice`, proposta) | Existência e configuração (SA, recursos, escala, VPC, variáveis, segredos montados) | Imagem e distribuição de tráfego entre revisões | `template[0].containers[0].image`, `traffic`, anotações do cliente de deploy |
| Jobs Cloud Run (`migrate`, `seed`, `bootstrap-platform-admin`) | Existência e configuração (SA, recursos, VPC, segredos) | Imagem | `template[0].template[0].containers[0].image`, anotações do cliente de deploy |

Sem isso, cada `apply` desfaz o deploy do CI, e um `apply` no meio de um deploy faria o próximo `migrate` rodar com imagem antiga.

Na criação, no bootstrap do [MS-02](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-02-infra-gcp-com-terraform.md), o Terraform aponta serviços e jobs para uma imagem pública de placeholder, porque o Artifact Registry ainda não tem imagem do produto. O primeiro deploy do CI troca a imagem, e o `ignore_changes` mantém a troca. Não há deploy manual de imagem (decidido em 25/11/2026).

### Aplicação

- PR com mudança em `infra/` mostra o `plan` de staging (`sa-terraform-plan`). O `plan` de prod roda só na `main`, com `sa-terraform-plan-prod` (proposta, ACE-38).
- `apply` em staging após merge, automático, pelo workflow `terraform-staging`, no environment `staging` e no grupo `staging-mutation` (nome e entrega no MS-02 decididos em 25/11/2026).
- `apply` em prod pelo workflow `terraform-prod`, com aprovação manual no environment `prod` do GitHub.
- `terraform-prod` usa o grupo de concurrency `prod-mutation`, o mesmo do deploy, e promove a revisão que o `apply` criar por smoke e canary ([traffic split](#deploy-por-revisão-e-traffic-split)). O `rollback` fica fora do grupo e cancela os dois antes de agir ([Pipeline](#pipeline)).
- Drift: workflow semanal, na `main`, roda `plan` de staging com `sa-terraform-plan` e de prod com `sa-terraform-plan-prod`, e abre issue se houver diferença.

Segredos novos seguem esta ordem, porque revisão que monta segredo sem versão falha no deploy:

1. `apply` cria o segredo vazio (variável da integração ainda `false`).
2. Alguém com acesso adiciona a versão (`gcloud secrets versions add`).
3. PR liga a variável da integração (ex.: `enable_asaas = true`); o `apply` monta o segredo no serviço.
4. Deploy normal.

## Mudanças manuais

| Regra | Detalhe |
|---|---|
| Padrão | Nenhuma mudança manual em staging ou prod pelo console ou `gcloud` |
| Break-glass | Permitido em incidente. Quem fizer registra no canal de incidente o que mudou e abre PR no Terraform em até 24 h |
| Exceções permanentes | Valores de segredos (`gcloud secrets versions add`), execução do job `seed`, execução única do job `bootstrap-platform-admin` por ambiente ([Seeds](#seeds)), rollback de tráfego |
| Acesso humano a prod | Grupo de plantão com papel de leitura. Escrita via elevação temporária (IAM condition com expiração), registrada |
| Acesso a dados de prod | Só via ferramenta auditada; consulta direta ao banco com Cloud SQL Studio ou proxy, com registro do motivo ([seguranca-e-lgpd.md](../03-arquitetura/seguranca-e-lgpd.md)) e das queries pelo pgAudit (proposta, ACE-43, [gcp-topologia.md](gcp-topologia.md#cloud-sql)) |

Lição do atual: alteração salva e não publicada no n8n ficou duas semanas sem efeito ([operacao-e-licoes.md](../01-estado-atual/operacao-e-licoes.md)). No sistema novo, a única versão que vale é a que o pipeline publicou, e a revisão ativa de cada serviço aparece no Cloud Run com o SHA.
