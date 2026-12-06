---
id: MS-02
kind: milestone
title: Infra GCP com Terraform
status: planned
project: PROJ-0
initiative: INI-1
depends_on:
  - MS-01
blocked_by:
  - ACE-33  # filas por classe e manutenção do SQL
  - ACE-34  # attempt_deadline e retry dos crons
  - ACE-37  # Connector e max por serviço
  - ACE-38  # SAs de plan do Terraform (staging e prod); grupos de concurrency dos workflows de apply
  - ACE-39  # chaves KMS, lien e db-export
  - ACE-42  # logs de acesso, LB e flags
  - ACE-43  # SAs de Terraform por ambiente (item a também nos workflows de apply), SAs invocadoras, Data Access, pgAudit
  - JUR-02  # bucket _Required em global
  - VER-01  # contas GCP com billing e acesso admin ao GitHub (workflows de apply e environments)
  - VER-02  # Organization GCP (passo 0)
  - VER-03  # IDs dos projetos livres
  - VER-54  # domínio do LB e certificados
  - VER-71  # backups retidos e destroy do KMS
  - VER-72  # flag log_error_verbosity no Cloud SQL
  - VER-73  # pgAudit: flag e destino dos registros
  - VAL-01  # topologia GCP
  - VAL-03  # residência no bootstrap
  - VAL-62  # só o segredo da chave HMAC do hash de busca (lista do Secret Manager)
resolves:
  - VAL-10  # versões de Terraform e do provider google
  - VAL-56  # IAM condition no bucket de state
---

# MS-02 Infra GCP com Terraform

Milestone do projeto [PROJ-0 Foundation](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | — |
| Requisitos | NFR-09, NFR-14 |

## Objetivo

Os três projetos GCP da plataforma (`autosales-ops`, `autosales-staging` e `autosales-prod`) passam a existir, criados e mantidos por Terraform, com o staging completo e atrás de um Load Balancer em domínio próprio, e o prod aplicado sem dados nem tráfego de clínica. É a base onde os outros milestones do PROJ-0 implantam: o CI/CD (MS-03), o banco (MS-05), o login (MS-04), as filas (MS-06), a observabilidade (MS-07) e os segredos (MS-08). Vem logo depois do monorepo (MS-01), porque o código Terraform mora em `infra/` e todo o resto do projeto depende de um ambiente para rodar.

## Entregas

Os recursos, os tamanhos e os nomes têm dono em [gcp-topologia.md](../../../../04-infra/gcp-topologia.md) (aceito, com pontos abertos nas pendências do frontmatter). O layout do Terraform tem dono em [ambientes-e-deploy.md](../../../../04-infra/ambientes-e-deploy.md#terraform) e a decisão, em [ADR-0015](../../../../adr/0015-terraform-e-github-actions.md). Os itens marcados como proposta vêm da revisão de infraestrutura de 12/11/2026 ([gcp-topologia.md](../../../../04-infra/gcp-topologia.md)) e esperam o aceite indicado em [aceites](../../../../pendencias/aceites.md).

Base:

- Projetos ops, staging e prod ([projetos](../../../../04-infra/gcp-topologia.md#projetos)). Staging e prod só compartilham o Artifact Registry e o state. Antes: contas com billing (VER-01), Organization GCP (VER-02, passo 0) e IDs livres (VER-03), em [verificações](../../../../pendencias/verificacoes.md).
- State do Terraform em GCS, no bucket `autosales-ops-tfstate`, com um prefixo por ambiente ([estado](../../../../04-infra/ambientes-e-deploy.md#estado)). As versões de Terraform e do provider `google` são fixadas aqui e registradas na VAL-10 (decidido em 25/11/2026).
- Conteúdo do projeto `autosales-ops`, que o Terraform de `ops/` cria no bootstrap: além do bucket de state e do Artifact Registry, o Workload Identity Federation do GitHub e as service accounts de CI, `sa-deployer-staging` e `sa-deployer-prod` ([projetos](../../../../04-infra/gcp-topologia.md#projetos), [layout do Terraform](../../../../04-infra/ambientes-e-deploy.md#layout)). Os workflows de deploy que usam as `sa-deployer-*` são do MS-03.
- Service accounts de Terraform (proposta; ACE-38, ACE-43; [service accounts](../../../../04-infra/gcp-topologia.md#service-accounts)): `sa-terraform-staging` e `sa-terraform-prod`, cada uma só no seu projeto (item do ACE-43), e `sa-terraform-plan-prod`, só de leitura, ao lado da `sa-terraform-plan`, que fica só para staging (item do ACE-38). A restrição da SA de plan de staging ao prefixo `staging/` do bucket de state é testada aqui, no bootstrap de `autosales-ops` (VAL-56). Os workflows de apply que usam as SAs de apply são deste milestone (item seguinte); o `plan` de PR e o drift semanal, que usam as SAs de plan, são do [MS-03](ms-03-ci-cd.md) (decidido em 25/11/2026).
- Workflows mínimos de apply do Terraform no GitHub Actions (decidido em 25/11/2026; [Aplicação](../../../../04-infra/ambientes-e-deploy.md#aplicação), [Pipeline](../../../../04-infra/ambientes-e-deploy.md#pipeline), [ADR-0015](../../../../adr/0015-terraform-e-github-actions.md)). Environments `staging` e `prod` do GitHub, o `prod` com revisores obrigatórios; o WIF das SAs de apply exige `assertion.environment`. `terraform-staging` roda `plan` e `apply` de `envs/staging` depois do merge de mudança em `infra/` na `main`, com `sa-terraform-staging`, no environment `staging` e no grupo `staging-mutation`. `terraform-prod` roda o `plan` de prod na `main`, espera a aprovação manual no environment `prod` e aplica com `sa-terraform-prod`, no grupo `prod-mutation`. O primeiro `apply` de `envs/staging` e de `envs/prod` é feito por eles; o único `apply` manual é o bootstrap do `ops/`. A promoção por smoke e canary da revisão criada pelo `apply` entra no `terraform-prod` no [MS-03](ms-03-ci-cd.md).
- VPC, com sub-rede para a saída do Cloud Run e acesso privado ao Cloud SQL ([rede](../../../../04-infra/gcp-topologia.md#rede)). A topologia toda é validada na VAL-01 e a residência dos dados no bootstrap (logs, backup), na VAL-03. O bucket de logs `_Required` fica em `global` e depende do aceite jurídico JUR-02 ([jurídico](../../../../pendencias/juridico.md)).
- Artifact Registry, em `autosales-ops` ([Artifact Registry](../../../../04-infra/gcp-topologia.md#artifact-registry)).

Cloud Run:

- Serviços do Cloud Run (`web`, `api`, `webhooks`, `worker`), cada um com SA própria e papéis mínimos ([serviços](../../../../04-infra/gcp-topologia.md#cloud-run-serviços), [service accounts](../../../../04-infra/gcp-topologia.md#service-accounts)), e os jobs `migrate` e `seed` (só staging, com a SA `sa-seed`, cujo papel do Identity Platform é o candidato da VAL-08 até o [MS-04](ms-04-auth-e-rbac.md) fechá-la; decidido em 25/11/2026) ([jobs](../../../../04-infra/gcp-topologia.md#cloud-run-jobs)). O Terraform cuida da existência e da configuração; a imagem e o tráfego são do CI ([divisão Terraform × CI](../../../../04-infra/ambientes-e-deploy.md#divisão-terraform--ci)). Na criação, serviços e jobs apontam para uma imagem pública de placeholder, porque o Artifact Registry ainda não tem imagem do produto. O primeiro deploy do [MS-03](ms-03-ci-cd.md) troca a imagem, e o `ignore_changes` mantém a troca. Assim o staging já atende atrás do Load Balancer no fim deste milestone (decidido em 25/11/2026). Em prod, `web`, `api` e `webhooks` nascem com 0 instâncias mínimas, por variável do Terraform. Os mínimos da coluna Prod de [serviços](../../../../04-infra/gcp-topologia.md#cloud-run-serviços) entram no [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md), antes do go-live, como o Cloud SQL na menor instância (DEC-05) (decidido em 25/11/2026).
- Proposta: Cloud SQL Connector com `refresh_strategy="lazy"` e `max` de instâncias declarado no nível do serviço (ACE-37). O teste em staging com duas revisões vivas, que diz se esse `max` limita a soma das revisões (VAL-07, [orçamento de conexões](../../../../04-infra/gcp-topologia.md#orçamento-de-conexões)), é do [MS-03](ms-03-ci-cd.md), que publica as revisões (decidido em 25/11/2026).
- Proposta: startup CPU boost nos serviços Python e, no `webhooks`, concorrência 20 e `pool_timeout` de 2 s (a medir na VAL-38).

Cloud SQL ([Cloud SQL](../../../../04-infra/gcp-topologia.md#cloud-sql)):

- Instância PostgreSQL de staging e de prod, só com IP privado, com backups diários e PITR, que são a base do NFR-09.
- Disco de prod de 20 GB com auto-crescimento e tamanho parametrizado, para o aumento a 100 GB no go-live (MS-38).
- Proposta: janela de manutenção fixa (ACE-33).
- Proposta: flag `log_error_verbosity=terse`, para o log do banco não gravar a linha com dado pessoal (ACE-42; flag a confirmar na VER-72), e pgAudit para o acesso humano (ACE-43; configuração por usuário IAM a confirmar na VER-73). Daqui é a flag `cloudsql.enable_pgaudit` da instância; a extensão `pgaudit` e o `pgaudit.log` por usuário IAM humano, gravado pelo script de onboarding de acesso, são do [MS-05](ms-05-tenancy-e-banco.md) (atribuído na revisão de 24/11/2026).

Filas e crons:

- Filas do Cloud Tasks ([Cloud Tasks](../../../../04-infra/gcp-topologia.md#cloud-tasks)). Proposta: filas por classe de latência, cada uma com orçamento de retry de pelo menos 10 min (ACE-33).
- Jobs do Cloud Scheduler ([Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler)). Proposta: `attempt_deadline` e `retry_config` explícitos em cada cron (ACE-34).
- Proposta: uma SA invocadora por produtor de task, com `cloudtasks.enqueuer` por fila e não por projeto (ACE-43; [quem pode mandar o quê ao `worker`](../../../../04-infra/gcp-topologia.md#cloud-tasks), [service accounts](../../../../04-infra/gcp-topologia.md#service-accounts)).

Armazenamento, chaves e segredos:

- Buckets do GCS, privados ([Cloud Storage](../../../../04-infra/gcp-topologia.md#cloud-storage)).
- Keyring e chaves do KMS (`tenant-credentials` e `pii-fields`) e segredos do Secret Manager. O Terraform cria cada segredo vazio, sem montá-lo nos serviços; o valor entra fora do Terraform, para não ficar no state ([Cloud KMS](../../../../04-infra/gcp-topologia.md#cloud-kms), [Secret Manager](../../../../04-infra/gcp-topologia.md#secret-manager)). O segredo da chave HMAC do hash de busca ainda não está na lista do Secret Manager; entra aqui quando a VAL-62 fechar (atribuído na revisão de 24/11/2026).
- Instância do Identity Platform em staging e em prod, criada pelo módulo `security` do Terraform, o mesmo do KMS e do Secret Manager ([layout](../../../../04-infra/ambientes-e-deploy.md#layout)): uma instância por projeto, com bases de usuários separadas, provedor de e-mail e senha, domínio do `web` de cada ambiente como domínio autorizado e multi-tenancy do Identity Platform desligado ([Identity Platform](../../../../04-infra/gcp-topologia.md#identity-platform), [ADR-0009](../../../../adr/0009-identity-platform.md)). MFA, proteção do login e o uso da instância pela `api` são do [MS-04](ms-04-auth-e-rbac.md) (atribuído na revisão de 24/11/2026).
- Proposta (ACE-39): lien em `autosales-prod` e proteção de destruição das chaves KMS, criadas já com `destroy_scheduled_duration` no máximo, porque esse valor é fixado na criação da chave (máximo e retenção de backups a confirmar na VER-71).
- Proposta (ACE-39): job, cron e SA `db-export` e bucket `autosales-prod-db-backup`, para o export lógico diário do banco de prod ([jobs](../../../../04-infra/gcp-topologia.md#cloud-run-jobs)).
- Proposta (ACE-42, ACE-43): bucket de logs `autosales-access-logs`, logging do Load Balancer e Data Access logs do KMS e do Secret Manager em prod ([região](../../../../04-infra/gcp-topologia.md#região), [Cloud KMS](../../../../04-infra/gcp-topologia.md#cloud-kms)).

Borda e domínio:

- Staging com Load Balancer, sem Cloud Armor, e hosts próprios (`app-staging`, `hooks-staging`). Motivo: ter `web` e `api` na mesma origem, para o cookie de sessão e o SSE ([ADR-0010](../../../../adr/0010-realtime-sse-listen-notify.md)), e ter domínio próprio para o app OAuth do Google ([gcp-topologia.md](../../../../04-infra/gcp-topologia.md#cloud-run-serviços)). O comportamento do cookie, do SSE e do rewrite de `/api` no Load Balancer é validado na VAL-05 ([validações](../../../../pendencias/validacoes.md)), que o [MS-04](ms-04-auth-e-rbac.md) responde com um ensaio em staging; ajuste no Load Balancer que o ensaio pedir é feito lá (atribuído na revisão de 24/11/2026).
- Registro do domínio provisório neutro, congelado até depois do PROJ-3 (DEC-04, 10/11/2026, [decisões resolvidas](../../../../pendencias/resolvidas/decisoes.md)). O nome está em VER-54. O registro é entrega deste milestone, não do PROJ-0d (decisão do dono, 23/11/2026).
- DNS configurado: hosts e certificados. Os registros de envio de e-mail (SPF, DKIM e DMARC) dependem do provider escolhido na VAL-34 e são do [MS-04](ms-04-auth-e-rbac.md) (decidido em 25/11/2026).

## Pronto quando

A parte deste milestone no [critério de pronto do PROJ-0](../../../roadmap.md#proj-0-foundation):

- `autosales-ops`, `autosales-staging` e `autosales-prod` estão criados por Terraform. Prod está aplicado com os recursos das Entregas, sem dados nem tráfego de clínica (decidido em 25/11/2026). Entram inclusive os de proposta, conforme o aceite do ACE-39, do ACE-42 e do ACE-43: lien, chaves KMS com `destroy_scheduled_duration`, `db-export`, bucket de backup e Data Access logs, com disco de 20 GB e serviços com 0 instâncias mínimas. O que fica para o go-live está em Fora do escopo.
- O state está no bucket GCS, e a infra de cada ambiente é reproduzível a partir do código, em ambientes separados (NFR-14, [requisitos não funcionais](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)).
- Staging atende atrás do Load Balancer com host próprio, com `web` e `api` na mesma origem. O resto desse item do critério do projeto (login e SSE funcionando em staging) fecha com o [MS-04](ms-04-auth-e-rbac.md), que depende deste: login demonstrado por chamadas diretas à `api` e SSE pelo ensaio da VAL-05.
- O domínio provisório está registrado e o DNS responde nos hosts de staging, com certificado.
- A instância do Identity Platform existe em staging, criada pelo Terraform, com o provedor de e-mail e senha habilitado e o host `app-staging` como domínio autorizado. Em prod a instância existe, criada pelo mesmo módulo, sem usuário de clínica (regra do primeiro item; decidido em 25/11/2026).
- O Cloud SQL tem backups automáticos e PITR ligados (NFR-09). O restore testado não é daqui (ver Fora do escopo).
- A VAL-56 está respondida, com o teste no bootstrap de `autosales-ops`, e registrada em [validações](../../../../pendencias/validacoes.md).
- Uma mudança em `infra/` mesclada na `main` é aplicada em staging pelo workflow, sem passo manual, e o `terraform-prod` só aplica em prod depois da aprovação no environment `prod`. O primeiro `apply` de `envs/staging` e de `envs/prod` foi feito por esses workflows (decidido em 25/11/2026).
- As versões de Terraform e do provider `google` estão fixadas no código de `infra/terraform` e registradas na linha da VAL-10 em [validações](../../../../pendencias/validacoes.md).
- As pendências do `blocked_by` do frontmatter estão resolvidas em [pendências](../../../../pendencias/README.md).

## Fora do escopo

- Pipeline de build, deploy, traffic split, rollback e migração como Cloud Run Job; o `plan` de PR, o workflow semanal de drift e o passo de promoção por smoke e canary do `terraform-prod`: [MS-03](ms-03-ci-cd.md), que depende deste. Aqui o `ops/` é aplicado à mão no bootstrap ([Estado](../../../../04-infra/ambientes-e-deploy.md#estado)), e `envs/staging` e `envs/prod`, pelos workflows mínimos de apply (decidido em 25/11/2026). O teste da VAL-07 com duas revisões vivas também é do MS-03 (decidido em 25/11/2026).
- Login, sessão, MFA e proteção do login no Identity Platform (ACE-43): MS-04. Política do Cloud Armor, inclusive o rate limit nas rotas de sessão, convite e cadastro: MS-38 (decidido em 25/11/2026). Aqui só existe a instância, com o provedor de e-mail e senha e os domínios autorizados.
- Ensaio da VAL-05 (cookie de sessão, SSE e rewrite de `/api` atrás do Load Balancer): MS-04, que tem a sessão. Aqui o Load Balancer só é criado.
- Schema, papéis de banco, RLS, revisões Alembic, a extensão `pgaudit` e o script de onboarding de acesso humano ao banco (timeouts e `pgaudit.log` por usuário IAM): MS-05. O ambiente Alembic sem revisões e o entrypoint `migrate` vêm do [MS-01](ms-01-monorepo.md), e o código do job `seed` é do [MS-05](ms-05-tenancy-e-banco.md) (atribuído na revisão de 24/11/2026). Aqui só existem os jobs Cloud Run `migrate` e `seed`, o `seed` só em staging.
- Outbox, handlers das tasks e dos crons e sweeper: MS-06. Aqui só existem as filas e os jobs do Scheduler.
- Alertas (inclusive o de orçamento GCP e os uptime checks), métricas, dashboards de plataforma e traces: MS-07. Alerta "Export do banco ausente" (proposta, ACE-39): MS-38 (atribuído na revisão de 24/11/2026).
- Mecanismo de montagem dos segredos (variável `enable_<nome>` e versão numérica fixa), envelope das credenciais por tenant, cifra de campo com `pii-fields`, hash de busca e rotação, com o runbook de rotação de chave KMS e de segredos: MS-08 (cifra de campo, hash e runbook atribuídos na revisão de 24/11/2026). Os valores dos segredos entram no milestone de cada integração (decidido em 25/11/2026). A rotação automática das chaves KMS é atributo da chave e fica aqui, na criação ([Cloud KMS](../../../../04-infra/gcp-topologia.md#cloud-kms)).
- Disco de prod de 100 GB, HA regional do Cloud SQL, instâncias mínimas dos serviços de prod, deny period de manutenção na semana do go-live (proposta, ACE-33), restore testado, Cloud Armor e domínio de prod: MS-38, no go-live da clínica piloto.
- Cópia de backup fora da região: reavaliada no PROJ-4 (DEC-73, MS-43).
- Marca e nome definitivos do produto: MS-91. O domínio daqui é provisório.
- Recursos de fases posteriores, pelas marcas de fase de [gcp-topologia.md](../../../../04-infra/gcp-topologia.md): serviços `voice` e `worker-media`, SAs `sa-voice` e `sa-invoker-voice`, filas `marketing`, `content`, `content-render` e `call-tools`, crons `automation-planner`, `ads-sync`, `billing-reconcile`, `voice-orphan-sweep` e `content-insights-sync`, buckets de documentos, assets, voz e widget, hosts `voice` e `widget` e os segredos marcados com fase (Autentique, ElevenLabs e fornecedores de geração de mídia). Também os recursos de [O que não criar agora](../../../../04-infra/gcp-topologia.md#o-que-não-criar-agora), como Pub/Sub, Redis e Cloud NAT.
