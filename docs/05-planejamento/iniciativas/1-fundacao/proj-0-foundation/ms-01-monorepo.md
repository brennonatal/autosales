---
id: MS-01
kind: milestone
title: Monorepo
status: planned
project: PROJ-0
initiative: INI-1
depends_on: []
blocked_by: []
resolves:
  - VAL-10  # import-linter, gerador do cliente OpenAPI e evals/ no workspace uv
---

# MS-01 Monorepo

Milestone do projeto [PROJ-0 Foundation](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | — |
| Requisitos | NFR-14 |

## Objetivo

Criar o repositório único da plataforma, com a estrutura de pastas e as ferramentas definidas em [monorepo.md](../../../../04-infra/monorepo.md): backend Python, frontend TypeScript, Terraform, evals e docs no mesmo lugar, para que uma mudança de ponta a ponta caiba em um PR ([ADR-0016](../../../../adr/0016-monorepo-uv-pnpm.md)). É o primeiro milestone de construção do PROJ-0: a infra (MS-02) e o CI/CD (MS-03) dependem dele. Atende à parte de reprodutibilidade do NFR-14 que cabe ao repositório ([PRD 11](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)).

## Entregas

O layout e as ferramentas estão aceitos (ACE-02, 10/11/2026; uv e ruff por decisão do dono, [ADR-0016](../../../../adr/0016-monorepo-uv-pnpm.md)). Este milestone escolhe e registra três pontos da VAL-10: a ferramenta de checagem de imports, o gerador do cliente OpenAPI e `evals/` no workspace uv. As versões de Terraform e do provider são escolhidas no [MS-02](ms-02-infra-gcp-com-terraform.md), e SQLAlchemy async ou sync é medido no [MS-05](ms-05-tenancy-e-banco.md) (decidido em 25/11/2026).

- Estrutura de pastas do monorepo: `apps/web`, `apps/api` (pacote `autosales`), `packages/`, `evals/`, `infra/`, ao lado de `docs/`. O conteúdo e o dono de cada pasta estão em [monorepo.md](../../../../04-infra/monorepo.md#layout).
- uv workspace na raiz, com `pyproject.toml`, um `uv.lock` único e Python 3.12. Membros: `apps/api` e `evals` ([Ferramentas](../../../../04-infra/monorepo.md#ferramentas)). Se `evals/` fica como membro do workspace ou projeto separado é escolhido aqui (VAL-10, [ADR-0016](../../../../adr/0016-monorepo-uv-pnpm.md#pontos-a-validar)).
- pnpm workspaces, com `pnpm-workspace.yaml` e um `pnpm-lock.yaml` único. Membros: `apps/web` e `packages/*` ([Ferramentas](../../../../04-infra/monorepo.md#ferramentas)).
- ruff para lint e formatação do Python, com configuração única no `pyproject.toml` da raiz (`uvx ruff check`, `uvx ruff format`).
- `apps/api`: esqueleto do pacote `autosales`, com `core/`, `modules/` e `entrypoints/` (`api`, `webhooks`, `worker`), pasta de testes e um Dockerfile só para todos os serviços do backend ([Layout](../../../../04-infra/monorepo.md#layout), [estrutura de pastas do backend](../../../../03-arquitetura/backend-e-modulos.md#estrutura-de-pastas-proposta)). A ferramenta que checa imports entre módulos (proposta: `import-linter`) é escolhida aqui (VAL-10, [ADR 0003](../../../../adr/0003-modular-monolith-fastapi.md#pontos-a-validar)). A escolha entre SQLAlchemy async e sync é medida com o driver no [MS-05](ms-05-tenancy-e-banco.md).
- Limite do esqueleto (atribuído na revisão de 24/11/2026): os três entrypoints do backend são apps ASGI mínimos, que sobem e respondem `GET /health`, e o `web` responde do mesmo modo ([Convenções](../../../../04-infra/monorepo.md#convenções)), para as imagens poderem ser publicadas pelo [MS-03](ms-03-ci-cd.md). O ambiente Alembic existe sem nenhuma revisão: `alembic.ini`, `migrations/` e o entrypoint `python -m autosales.entrypoints.jobs.migrate` ([Layout](../../../../04-infra/monorepo.md#layout), [Ferramentas](../../../../04-infra/monorepo.md#ferramentas)). O que o esqueleto não tem está em Fora do escopo.
- `apps/web`: app Next.js (App Router, TypeScript) com Dockerfile de build standalone ([Layout](../../../../04-infra/monorepo.md#layout)).
- `packages/api-client`: cliente TypeScript gerado do OpenAPI da `api`, nunca editado à mão ([OpenAPI e cliente TypeScript](../../../../03-arquitetura/backend-e-modulos.md#openapi-e-cliente-typescript)). O gerador (proposta: `openapi-typescript` com `openapi-fetch`, [backend](../../../../03-arquitetura/backend-e-modulos.md#openapi-e-cliente-typescript)) é escolhido aqui (VAL-10).
- `evals/`: pasta de datasets e suites de avaliação do agente, separada para que as dependências de avaliação não entrem na imagem de produção.
- `infra/terraform`: pastas `modules/`, `envs/staging/`, `envs/prod/` e `ops/` ([Layout](../../../../04-infra/monorepo.md#layout)).
- Arquivos da raiz: `compose.yaml` com os três serviços de dependência local, `postgres`, `auth` (emulador do Firebase Auth) e `gcs` ([Rodar localmente](../../../../04-infra/monorepo.md#rodar-localmente); explicitado na revisão de 24/11/2026), `package.json` com scripts de conveniência, `.python-version`, `.nvmrc` e `.env.example` sem valores. O `compose.yaml` sobe só dependências; os serviços rodam no host.
- Convenções aplicadas desde o primeiro commit: codinome `autosales` em pacotes, imagens e variáveis (`AUTOSALES_*`), código e logs em inglês, nenhum segredo nem dado real no repositório ([Convenções](../../../../04-infra/monorepo.md#convenções)).
- `CLAUDE.md` da raiz do repositório atualizado com os comandos reais do monorepo (instalar dependências, lint e formatação, subir as dependências locais, rodar o `migrate` e os serviços), no lugar do aviso de que o repositório só tem documentação, como pede a seção "Quando o código começar" do próprio `CLAUDE.md` (atribuído na revisão de 25/11/2026).

## Pronto quando

O [critério de pronto do PROJ-0](../../../roadmap.md#proj-0-foundation) não tem item só deste milestone. As condições abaixo vêm de [monorepo.md](../../../../04-infra/monorepo.md) e do frontmatter.

- O repositório tem as pastas e os arquivos de raiz do [layout](../../../../04-infra/monorepo.md#layout), com duas exceções (atribuído na revisão de 24/11/2026): `.github/workflows/`, que nasce com o primeiro workflow, no [MS-02](ms-02-infra-gcp-com-terraform.md) (decidido em 25/11/2026), e o entrypoint `jobs/seed`, que nasce no [MS-05](ms-05-tenancy-e-banco.md).
- Em um clone limpo, os comandos de referência de [Ferramentas](../../../../04-infra/monorepo.md#ferramentas) rodam sem erro: `uv sync`, `uvx ruff check .`, `uvx ruff format --check .` e `pnpm install`.
- `docker compose up -d` sobe `postgres`, `auth` e `gcs` em um clone limpo (atribuído na revisão de 24/11/2026).
- Com o `postgres` do compose no ar, o `migrate` roda sem erro com zero revisões, e `api`, `webhooks`, `worker` e `web` sobem nas portas locais e respondem `GET /health` (atribuído na revisão de 24/11/2026).
- Os dois lockfiles (`uv.lock` e `pnpm-lock.yaml`) estão commitados, um por linguagem.
- Nenhum `.env` commitado; o `.env.example` não tem valores.
- O `CLAUDE.md` da raiz lista os comandos reais, que rodam em um clone limpo, e a seção "Estado do repositório" não diz mais que só há documentação (atribuído na revisão de 25/11/2026).
- Os três pontos da VAL-10 deste milestone (checagem de imports, gerador do cliente OpenAPI e `evals/` no workspace uv) estão escolhidos e registrados na linha da VAL-10 em [validações](../../../../pendencias/validacoes.md). A VAL-10 só passa para [validações resolvidas](../../../../pendencias/resolvidas/validacoes.md) quando o MS-02 e o MS-05 registrarem os seus pontos.

## Fora do escopo

- Recursos GCP e o código Terraform dos projetos ops, staging e prod: [MS-02](ms-02-infra-gcp-com-terraform.md). Aqui só entram as pastas de `infra/terraform`. As versões de Terraform e do provider (outro ponto da VAL-10) também são do MS-02. SQLAlchemy async ou sync (outro ponto da VAL-10): [MS-05](ms-05-tenancy-e-banco.md).
- Workflows de apply do Terraform: [MS-02](ms-02-infra-gcp-com-terraform.md) (decidido em 25/11/2026). Demais workflows do GitHub Actions, checks de PR, build e deploy das imagens: [MS-03](ms-03-ci-cd.md) ([checks de PR](../../../../04-infra/ambientes-e-deploy.md#checks-de-pr)). A pasta `.github/workflows/` não é criada aqui: nasce com o primeiro workflow. A checagem de imports entre módulos roda no CI desde o início ([Convenções](../../../../04-infra/monorepo.md#convenções)); a ferramenta é a escolhida neste milestone (VAL-10).
- Tabelas, RLS, papéis de banco, revisões Alembic, regras e teste de migração e o código do job `seed`: [MS-05](ms-05-tenancy-e-banco.md). Aqui o ambiente Alembic nasce sem revisões. Login e papéis: [MS-04](ms-04-auth-e-rbac.md). Outbox e filas: [MS-06](ms-06-outbox-filas-e-jobs-agendados.md).
- Código do `core` e dos módulos: entra com os milestones seguintes do PROJ-0 (MS-04 a MS-08) e, o domínio, a partir do PROJ-1. Aqui o pacote `autosales` é a estrutura de pastas, os entrypoints mínimos e o ambiente Alembic sem revisões.
- Implementações locais das dependências sem emulador ([Rodar localmente](../../../../04-infra/monorepo.md#rodar-localmente)): nascem com o milestone dono do código (atribuído na revisão de 24/11/2026). Backends locais de Cloud Tasks e de Cloud Scheduler: [MS-06](ms-06-outbox-filas-e-jobs-agendados.md). Backend local do KMS: [MS-08](ms-08-segredos-e-credenciais-por-tenant.md). Fake do WhatsApp: [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md). Fakes do Google Calendar e do LLM: [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md). Fake da Meta: [MS-25](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-25-meta-capi.md) (Conversions API) e [MS-51](../../5-p1/proj-5a-campanhas-meta/ms-51-conexao-meta-ads.md) (Marketing API). Aqui o `compose.yaml` traz só `postgres`, `auth` e `gcs`.
- Turborepo, Nx, Bazel, Redis, Celery, Temporal, Pub/Sub, pasta do widget de chat web e pacote TS de UI compartilhado: não entram agora, pelos motivos de [O que não adicionar ainda](../../../../04-infra/monorepo.md#o-que-não-adicionar-ainda).
