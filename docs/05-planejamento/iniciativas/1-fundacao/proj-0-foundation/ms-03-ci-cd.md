---
id: MS-03
kind: milestone
title: CI/CD
status: planned
project: PROJ-0
initiative: INI-1
depends_on:
  - MS-01
  - MS-02
blocked_by:
  - ACE-37  # lock_timeout e linter de migração
  - ACE-38  # pacote de deploy, migração e rollback
  - VER-01  # acesso admin ao GitHub e plano com ruleset na main
  - VAL-56  # plan de PR com SA só de leitura
resolves:
  - VAL-06  # smoke test na URL da tag
  - VAL-07  # max_instance_count com duas revisões vivas, conexões e pooler
---

# MS-03 CI/CD

Milestone do projeto [PROJ-0 Foundation](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | — |
| Requisitos | NFR-15 |

## Objetivo

Quando o milestone termina, todo merge na `main` passa por checks, vira imagem e é publicado em staging sem passo manual, e a mesma imagem pode ser promovida para prod com aprovação, tráfego dividido e rollback em segundos. Serve ao dev e aos agentes de IA que constroem os módulos seguintes: a partir daqui, a única versão que vale é a que o pipeline publicou. Vem depois do monorepo (MS-01) e da infra (MS-02) porque publica o código de um nos recursos do outro. Atende à parte de rollback do NFR-15 ([PRD 11](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)). A decisão é do [ADR-0015](../../../../adr/0015-terraform-e-github-actions.md), e o desenho completo está em [ambientes-e-deploy.md](../../../../04-infra/ambientes-e-deploy.md).

## Entregas

- Workflows do GitHub Actions autenticados no GCP por Workload Identity Federation, sem chave JSON. Cada service account só é assumida pelo repositório, branch e environment certos; a de prod exige o environment `prod`, protegido por aprovação; os environments `staging` e `prod` do GitHub nascem no [MS-02](ms-02-infra-gcp-com-terraform.md) com os workflows de apply (decidido em 25/11/2026) ([Pipeline](../../../../04-infra/ambientes-e-deploy.md#pipeline), [ADR-0015](../../../../adr/0015-terraform-e-github-actions.md)). Depende do acesso admin ao GitHub (VER-01).
- Checks de pull request: ruff, testes Python com Postgres em container, migração aplicada do zero e sobre o schema anterior, lint e build do frontend, cliente OpenAPI atualizado e `terraform fmt`, `validate` e `plan` de staging comentado no PR ([Checks de PR](../../../../04-infra/ambientes-e-deploy.md#checks-de-pr)). O `plan` de PR usa uma service account só de leitura, limitada ao state de staging; falta confirmar que isso funciona com o backend GCS (VAL-56). A checagem de imports entre módulos também roda no CI desde o início ([Convenções do monorepo](../../../../04-infra/monorepo.md#convenções)); a ferramenta é a escolhida no [MS-01](ms-01-monorepo.md) (VAL-10).
- Ruleset do GitHub na `main` ([Checks de PR](../../../../04-infra/ambientes-e-deploy.md#checks-de-pr); decidido em 25/11/2026). PR obrigatório, só squash merge, sem push direto e sem lista de bypass. Um check agregador obrigatório sempre roda e só passa se todos os checks disparados pelo PR passaram. O ruleset em repositório privado depende do plano do GitHub (VER-01).
- Build das imagens `backend` e `web` a cada merge na `main`, com tag igual ao SHA do commit e push no Artifact Registry. A mesma imagem vai para staging e depois para prod, sem rebuild ([Build de imagens](../../../../04-infra/ambientes-e-deploy.md#build-de-imagens)).
- Migração como Cloud Run Job: o pipeline atualiza o job `migrate` para a imagem nova e o executa antes de publicar os serviços. Se o job falha, o deploy para e a versão anterior continua servindo ([Migrações](../../../../04-infra/ambientes-e-deploy.md#migrações)). O entrypoint `migrate` vem do [MS-01](ms-01-monorepo.md); aqui ele passa a tomar `pg_advisory_lock` antes do `alembic upgrade`, para cobrir a execução manual ([jobs](../../../../04-infra/gcp-topologia.md#cloud-run-jobs)) (atribuído na revisão de 24/11/2026).
- Imagem do job `seed` (atribuído na revisão de 24/11/2026): em staging, o pipeline atualiza a imagem do job `seed` junto com a do `migrate`, porque a imagem dos jobs é do CI ([divisão Terraform × CI](../../../../04-infra/ambientes-e-deploy.md#divisão-terraform--ci)). O pipeline não executa o seed: a execução é manual, sob demanda ([Seeds](../../../../04-infra/ambientes-e-deploy.md#seeds), [mudanças manuais](../../../../04-infra/ambientes-e-deploy.md#mudanças-manuais)). O código do seed é do [MS-05](ms-05-tenancy-e-banco.md).
- Deploy por revisão em staging: revisão nova sem tráfego, smoke test na URL da tag e, se passar, 100% do tráfego ([Deploy por revisão e traffic split](../../../../04-infra/ambientes-e-deploy.md#deploy-por-revisão-e-traffic-split)). A forma de o smoke alcançar um serviço com ingress interno é validada aqui (VAL-06).
- Teste da VAL-07 em staging (decidido em 25/11/2026). Um workflow manual de teste divide o tráfego por tag entre duas revisões vivas do mesmo serviço, criadas pelo deploy por revisão, gera carga acima do `max` e desfaz a divisão no fim, sem mudança manual pelo gcloud ([mudanças manuais](../../../../04-infra/ambientes-e-deploy.md#mudanças-manuais)). Ele confere se o `max` de instâncias declarado no nível do serviço limita a soma das revisões. Se não limitar, o [orçamento de conexões](../../../../04-infra/gcp-topologia.md#orçamento-de-conexões) ganha a linha de deploy. Junto fecham o `max_connections` por tier e o pooler, que a VAL-07 também lista.
- Promoção para prod com aprovação manual e traffic split: smoke na URL da tag, canary de 10% por 15 min e depois 100% ([Deploy por revisão e traffic split](../../../../04-infra/ambientes-e-deploy.md#deploy-por-revisão-e-traffic-split)). O canary decide sozinho por métrica, com amostra mínima, e pede promoção manual quando falta amostra (VAL-12, decidida em 25/11/2026).
- Workflow manual `rollback`, que devolve o tráfego à revisão anterior de todos os serviços ([Rollback](../../../../04-infra/ambientes-e-deploy.md#rollback)). É testado em prod, com a imagem do esqueleto (só `GET /health`, sem dado de clínica), pelo mesmo caminho do go-live (decidido em 25/11/2026).
- Runbook de rollback de revisão do Cloud Run, em `docs/runbooks/`: um dos runbooks extras da infra listados em [Runbooks](../../../../04-infra/observabilidade.md#runbooks). Cobre a situação "Revisão nova com erro" da tabela de [Rollback](../../../../04-infra/ambientes-e-deploy.md#rollback): devolver o tráfego à revisão anterior pelo workflow `rollback` e, se o ACE-38 for aceito, o piso do rollback e a regravação da imagem do template (atribuído na revisão de 24/11/2026).
- Workflows de Terraform deste milestone (atribuído na revisão de 24/11/2026; divisão com o MS-02 decidida em 25/11/2026; [Aplicação](../../../../04-infra/ambientes-e-deploy.md#aplicação)): o passo que promove por smoke e canary a revisão criada pelo `apply`, acrescentado ao `terraform-prod` que nasce no [MS-02](ms-02-infra-gcp-com-terraform.md), no grupo `prod-mutation` comum com o deploy; o `plan` de staging nos PRs com `sa-terraform-plan`; e o workflow semanal de drift, na `main`, que roda o `plan` de staging e o de prod com as service accounts só de leitura (ACE-38) e abre issue se houver diferença. O `apply` automático em staging e o `terraform-prod` com aprovação são do MS-02.
- Proteções de migração (proposta da revisão de infraestrutura de 12/11/2026, ACE-37): cada migração roda com `lock_timeout` de 3 s e o job tenta de novo antes de falhar sem aplicar; o CI roda um linter de migração que barra DDL que reescreve tabela ou segura lock longo ([Migrações](../../../../04-infra/ambientes-e-deploy.md#migrações)).
- Trava da migração contract (proposta da revisão de infraestrutura de 12/11/2026, ACE-38): a migração que remove ou renomeia algo declara `requires_deployed`, e o workflow confere, antes de executar o `migrate`, que esse SHA já atende o tráfego de prod. O workflow `rollback` tem um piso: recusa voltar a uma revisão anterior a esse SHA ([Migrações](../../../../04-infra/ambientes-e-deploy.md#migrações)).
- Concorrência e tráfego (proposta, ACE-38): grupo de concurrency `prod-mutation` comum a tudo que muda prod, com o `rollback` fora dele, em grupo próprio; tráfego sempre fixo por tag, nunca na revisão mais recente; e o `rollback` regrava a imagem do template para a da revisão anterior ([Pipeline](../../../../04-infra/ambientes-e-deploy.md#pipeline), [Rollback](../../../../04-infra/ambientes-e-deploy.md#rollback)).
- `platform_bundle` (template de sistema, policy packs, vozes prontas) promovido pelo canary do deploy, sem canary por tenant. A proteção é a suíte do CI (proposta, ACE-38; [Deploy por revisão e traffic split](../../../../04-infra/ambientes-e-deploy.md#deploy-por-revisão-e-traffic-split)).

## Pronto quando

- Um push na `main` gera a imagem no Artifact Registry e o deploy em staging, sem passo manual ([critério de pronto do PROJ-0](../../../roadmap.md#proj-0-foundation)).
- As migrações Alembic rodam como Cloud Run Job no deploy, e uma migração que falha interrompe o deploy. Duas execuções simultâneas do `migrate` não rodam o `alembic upgrade` ao mesmo tempo: a segunda espera o `pg_advisory_lock` ([jobs](../../../../04-infra/gcp-topologia.md#cloud-run-jobs); atribuído na revisão de 24/11/2026).
- A promoção para prod acontece por revisão, com traffic split, e o rollback foi testado em prod (decidido em 25/11/2026). Houve duas promoções seguidas da imagem do esqueleto, sem dado de clínica, e o workflow `rollback` devolveu o tráfego dos quatro serviços à revisão anterior. Sem tráfego em prod, o canary não tem a amostra mínima e a promoção segue pelo caminho manual ([Deploy por revisão e traffic split](../../../../04-infra/ambientes-e-deploy.md#deploy-por-revisão-e-traffic-split)).
- O runbook de rollback de revisão do Cloud Run está escrito em `docs/runbooks/`.
- O smoke test na URL da tag roda em staging contra um serviço com ingress interno, e a VAL-06 está registrada como resolvida em [validações](../../../../pendencias/validacoes.md), com o caminho escolhido.
- A VAL-07 está respondida pelo teste em staging com duas revisões vivas e registrada em [validações](../../../../pendencias/validacoes.md). Se o `max` do serviço não limitar a soma, o orçamento de conexões em [gcp-topologia](../../../../04-infra/gcp-topologia.md#orçamento-de-conexões) tem a linha de deploy.
- Os [checks de PR](../../../../04-infra/ambientes-e-deploy.md#checks-de-pr) rodam nos pull requests, conforme o que cada um altera. Se o ACE-37 for aceito, uma migração com DDL barrado pelo linter falha no CI.
- Um PR com check falho não pode ser mesclado na `main`, um PR que não dispara nenhum check filtrado pode ser mesclado pelo agregador, e push direto na `main` é recusado (ruleset; decidido em 25/11/2026).
- O `terraform-prod`, criado no MS-02, promove por smoke e canary a revisão que o `apply` criar, no grupo `prod-mutation`. O workflow de drift roda o `plan` de staging e o de prod e abre issue quando há diferença ([Aplicação](../../../../04-infra/ambientes-e-deploy.md#aplicação); atribuído na revisão de 24/11/2026).
- As pendências do campo `blocked_by` estão resolvidas: ACE-37 e ACE-38 decididos pelo dono, VER-01 confirmada, VAL-56 fechada ([pendências](../../../../pendencias/README.md)).

## Fora do escopo

- Criação, por Terraform, dos projetos GCP, do Artifact Registry, do provider WIF, das service accounts de CI e de Terraform e dos jobs e serviços Cloud Run, dos environments do GitHub e dos workflows mínimos de apply do Terraform (decidido em 25/11/2026): [MS-02](ms-02-infra-gcp-com-terraform.md). Este milestone só os usa.
- Estrutura do monorepo, ferramentas de lint e teste, entrypoints mínimos com `GET /health` e ambiente Alembic sem revisões, com o entrypoint `migrate`: [MS-01](ms-01-monorepo.md) (atribuído na revisão de 24/11/2026). Este milestone publica e executa o que existe lá.
- Testes cross-tenant e de RLS que rodam no CI, revisões Alembic e teste de migração, a tabela de feature flags e o código do job `seed`: [MS-05](ms-05-tenancy-e-banco.md).
- `outbox.schema_version`, a resposta 5xx a `kind` ou versão desconhecidos e o teste de pré-deploy do formato em duas fases, parte do mesmo pacote ACE-38: [MS-06](ms-06-outbox-filas-e-jobs-agendados.md), com a parte dos documentos de configuração no [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md) (atribuído na revisão de 24/11/2026). O pipeline daqui só executa o teste.
- Limiares e alertas que o canary consulta: [MS-07](ms-07-observabilidade-base.md).
- Suíte de evals do agente como check de PR, ligada ao check agregador: [MS-16](../../2-p0-tecnico/proj-1-core-e-agente/ms-16-evals-do-agente.md), no PROJ-1.
- Contract tests dos providers (NFR-15; [PRD 13.2](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#132-qualidade-de-integrações)): as fixtures e o teste de cada adapter são do milestone que entrega o adapter, a começar por [MS-04](ms-04-auth-e-rbac.md) (e-mail), [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) (WhatsApp), [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md) (LLM) e [MS-20](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-20-google-calendar-provider.md) (Google Calendar) (atribuído na revisão de 24/11/2026; [cobertura do PRD](../../../README.md#cobertura-do-prd)). Aqui só existe o check de `pytest` ([Checks de PR](../../../../04-infra/ambientes-e-deploy.md#checks-de-pr)), que roda também a pasta `apps/api/tests/contract/` ([estrutura de pastas](../../../../03-arquitetura/backend-e-modulos.md#estrutura-de-pastas-proposta)).
- Lint de cor literal, script de contraste dos pares de token e axe nos testes de ponta a ponta do `web` ([convenções do frontend](../../../../03-arquitetura/frontend.md#convenções)): [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md), que os cria junto do design system em código e os liga a este pipeline (fronteira fixada na revisão de 24/11/2026). Aqui os checks de frontend são ESLint, `tsc --noEmit` e build.
