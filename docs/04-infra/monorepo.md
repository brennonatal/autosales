# Monorepo

Layout de pastas, ferramentas, convenções e como rodar a plataforma localmente. **Aceito** (ACE-02, 10/11/2026); itens VAL-* abertos podem reabrir um ponto. Decisão de ferramentas em [ADR-0016](../adr/0016-monorepo-uv-pnpm.md).

## Layout

```text
auto-sales-platform/
├── apps/
│   ├── web/                      Next.js (App Router, TypeScript): console da clínica e área admin
│   │   ├── src/app/              Rotas
│   │   ├── src/components/       Componentes do design system novo (base Radix/shadcn gerada do zero)
│   │   ├── Dockerfile            Build standalone
│   │   └── package.json
│   └── api/                      Backend Python: pacote `autosales`
│       ├── pyproject.toml
│       ├── Dockerfile            Uma imagem para api, webhooks, worker e jobs
│       ├── alembic.ini
│       ├── migrations/           Migrações Alembic
│       ├── src/autosales/
│       │   ├── core/             Infra compartilhada: config, db e tenancy, outbox, idempotência, tasks, auth, telemetria
│       │   ├── modules/          Um pacote por contexto de domínio do PRD (lista em backend-e-modulos.md)
│       │   └── entrypoints/      api.py, webhooks.py, worker.py (apps ASGI; voice.py proposto, ADR 0027) e jobs/ (migrate, seed)
│       └── tests/                unit/, integration/, contract/
├── packages/
│   └── api-client/               Cliente TypeScript gerado do OpenAPI da `api`
├── evals/                        Datasets e suites de avaliação do agente (membro do uv workspace)
│   ├── pyproject.toml
│   ├── datasets/                 Conversas sintéticas e anonimizadas, versionadas
│   └── suites/
├── infra/
│   └── terraform/
│       ├── modules/              Módulos reutilizáveis
│       ├── envs/staging/
│       ├── envs/prod/
│       └── ops/                  Projeto autosales-ops (state, Artifact Registry, WIF)
├── docs/                         Esta documentação
├── .github/workflows/            CI/CD
├── compose.yaml                  Dependências locais
├── pyproject.toml                Raiz do uv workspace, config do ruff
├── uv.lock
├── pnpm-workspace.yaml
├── package.json                  Scripts de conveniência da raiz
├── pnpm-lock.yaml
├── .python-version               3.12
└── .nvmrc                        Node LTS vigente
```

### Propósito de cada pasta

| Pasta | Propósito | Dono |
|---|---|---|
| `apps/web` | Interface. Fala só com a `api`, nunca com o banco | Frontend ([frontend.md](../03-arquitetura/frontend.md)) |
| `apps/api/src/autosales/entrypoints` | Composição: cada arquivo monta os routers do seu serviço | Backend |
| `apps/api/src/autosales/core` | Código técnico usado por todos os módulos. Não importa nenhum módulo | Backend |
| `apps/api/src/autosales/modules/<contexto>` | Domínio, aplicação e adapters de um contexto. Fronteiras e estrutura em [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md) | Backend |
| `apps/api/migrations` | Migrações Alembic, uma por PR que muda schema | Backend |
| `packages/api-client` | Tipos e cliente gerados. Não editar à mão | Gerado |
| `evals` | Datasets e suites do agente. Separado para que dependências de avaliação não entrem na imagem de produção | Agente ([agent-runtime.md](../03-arquitetura/agent-runtime.md)) |
| `infra/terraform` | Toda a infra GCP ([ambientes-e-deploy.md](ambientes-e-deploy.md)) | Infra |

## Ferramentas

| Área | Ferramenta | Uso |
|---|---|---|
| Python | `uv` (workspace) | Membros: `apps/api`, `evals`. Um `uv.lock` na raiz |
| Lint e formatação Python | `ruff` (`uvx ruff check`, `uvx ruff format`) | Config única no `pyproject.toml` da raiz |
| Testes Python | `pytest` | Contra Postgres real (container), para testar RLS |
| Migrações | Alembic | Rodadas pelo job `migrate` (`python -m autosales.entrypoints.jobs.migrate`) |
| TypeScript | `pnpm` workspaces | Membros: `apps/web`, `packages/*` |
| Lint TS | ESLint + `tsc --noEmit` | |
| Contêineres | Docker, `compose.yaml` | Dependências locais e build das imagens |
| Infra | Terraform | `infra/terraform` |

Comandos de referência:

```bash
uv sync                                   # instala o workspace Python
uvx ruff check . && uvx ruff format --check .
uv run --package autosales pytest
uv run --package autosales python -m autosales.entrypoints.jobs.migrate
pnpm install
pnpm --filter web dev
pnpm --filter api-client generate        # regenera o cliente a partir do OpenAPI
```

## Convenções

- **Nomes:** codinome `autosales` em pacotes, imagens, recursos e variáveis de ambiente (`AUTOSALES_*`). A marca comercial aparece só em texto de UI e docs de produto. "Glow Hub" é a marca da v0 e não é reusada; a marca nova segue em aberto (DEC-03, [ADR-0005](../adr/0005-codinome-neutro.md)).
- **Idioma:** código, identificadores e mensagens de log em inglês. Docs em português.
- **Configuração:** `pydantic-settings` no backend, lida de variáveis de ambiente. Segredos chegam como variáveis montadas do Secret Manager pelo Cloud Run. Nenhum `.env` commitado; `.env.example` sem valores.
- **Imagem do backend:** uma só. O serviço escolhe o entrypoint pelo comando (`uvicorn autosales.entrypoints.api:app`, `...webhooks:app`, `...worker:app`; `...voice:app` proposto, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)).
- **Health check:** `GET /health` em todos os serviços. Nunca caminho terminado em `z` (`/healthz`, `/livez`): o Cloud Run reserva alguns e responde com o 404 do Google sem chegar ao container. No `webhooks`, o `/health` também testa banco e KMS ([observabilidade.md](observabilidade.md#alertas)).
- **Portas locais:** `web` 3000, `api` 8000, `webhooks` 8001, `worker` 8002, Postgres 5432.
- **Fronteiras de módulo:** um contexto não importa internals de outro, só o `public.py`. `import-linter` no CI desde o início ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md#regras-de-dependência)).
- **Contrato api ↔ web:** o OpenAPI gerado pelo FastAPI é a fonte. O CI falha se `packages/api-client` estiver desatualizado.
- **Branches:** trunk-based. PR para `main`, squash merge, PR pequeno. Imposto pelo ruleset da `main` ([Checks de PR](ambientes-e-deploy.md#checks-de-pr)).
- **Migrações:** expand/contract. Uma migração nunca quebra a versão anterior do código; a migração contract declara `requires_deployed` ([ambientes-e-deploy.md](ambientes-e-deploy.md#migrações)).
- **Segredos e dados reais:** nunca no repositório. Fixtures de webhook e datasets de eval só com dados sintéticos ou anonimizados.

## Rodar localmente

`compose.yaml` sobe só as dependências. Os serviços rodam no host, com reload.

| Serviço no compose | Imagem | Papel |
|---|---|---|
| `postgres` | `postgres:16` | Banco. Mesma versão de prod |
| `auth` | Node com `firebase-tools` (`emulators:start --only auth`) | Emulador do Firebase Auth, compatível com os tokens do Identity Platform |
| `gcs` | `fsouza/fake-gcs-server` | Storage compatível com a API do GCS |

Dependências sem emulador oficial usam implementações locais escolhidas por variável de ambiente:

| Dependência | Local | Testes |
|---|---|---|
| Cloud Tasks | `AUTOSALES_TASKS_BACKEND=http`: o enfileirador faz POST direto no `worker` local, respeitando `schedule_time` com um timer em processo | `inline`: executa o handler na mesma transação de teste |
| Cloud Scheduler | Loop em segundo plano no `worker` local chamando `/cron/outbox-sweep` e `/cron/scheduled-jobs-sweep` a cada minuto (só com `AUTOSALES_ENV=local`) | Chamada direta |
| Cloud KMS | Chave local fixa (`AUTOSALES_KMS_BACKEND=local`) | Idem |
| WhatsApp, Google Calendar, Meta | Fakes que gravam chamadas e devolvem respostas de fixtures | Idem |
| LLM | Provider real com chave de dev, ou fake com respostas gravadas | Fake |

Guarda de ambiente (decidido em 25/11/2026): só com `AUTOSALES_ENV=local` e nos testes o `worker` aceita chamada sem token OIDC (backend `http` do Cloud Tasks e loop local do Scheduler) e deixa de conferir o claim `email` ([Cloud Tasks](gcp-topologia.md#cloud-tasks)). Fora do ambiente local, a validação de configuração na partida, no `core`, recusa subir com `AUTOSALES_KMS_BACKEND=local`, com `AUTOSALES_TASKS_BACKEND` diferente de `cloud_tasks` ou com adapter fake ou emulador escolhido por variável de ambiente (Auth, GCS, WhatsApp, Google, Meta, LLM). Os adapters simulados que o Simulador e os evals injetam por turno (`agent_turns.kind` `sandbox` ou `eval`) não entram nessa regra ([Sandbox](../03-arquitetura/agent-runtime.md#sandbox)). O Terraform declara `AUTOSALES_ENV` (`staging`, `production`), `AUTOSALES_TASKS_BACKEND=cloud_tasks` e `AUTOSALES_KMS_BACKEND=cloud_kms` em cada serviço e job. Assim, uma revisão com configuração local falha na partida e o deploy para.

Fluxo:

```bash
docker compose up -d
uv run --package autosales python -m autosales.entrypoints.jobs.migrate
uv run --package autosales python -m autosales.entrypoints.jobs.seed   # tenant demo, serviços, profissionais fictícios, release v1 publicado
uv run --package autosales uvicorn autosales.entrypoints.api:app --port 8000 --reload
uv run --package autosales uvicorn autosales.entrypoints.webhooks:app --port 8001 --reload
uv run --package autosales uvicorn autosales.entrypoints.worker:app --port 8002 --reload
pnpm --filter web dev
```

Para testar com o número de teste da Meta, expor `webhooks` por um túnel (cloudflared ou ngrok) e apontar o webhook do app de teste para a URL do túnel. Contas de teste em [ambientes-e-deploy.md](ambientes-e-deploy.md#contas-de-teste-dos-providers).

## O que não adicionar ainda

| Item | Por quê | Quando reconsiderar |
|---|---|---|
| Turborepo, Nx, Bazel | Dois apps e um pacote. Scripts do pnpm e do uv bastam | Build do CI acima de ~10 min por falta de cache |
| Redis | O PRD o trata como opcional. Buffer e pausa do agente ficam no Postgres e no Cloud Tasks; o Redis atual já gerou divergência de estado ([operacao-e-licoes.md](../01-estado-atual/operacao-e-licoes.md)) | Rate limit distribuído com carga real |
| Celery, RQ, Dramatiq | Cloud Tasks já entrega, faz retry e limita taxa | Não previsto |
| Temporal | Fora do P0 (ADR-007 do PRD) | Fluxos de várias etapas com compensação ficarem difíceis de manter em `scheduled_jobs` |
| Pub/Sub | Sem fan-out real hoje | Evento com mais de um consumidor independente |
| Microsserviços, repositórios separados | Modular monolith ([ADR-0003](../adr/0003-modular-monolith-fastapi.md)) | Necessidade demonstrada de deploy ou escala independentes |
| Helm, Kubernetes | Cloud Run | Não previsto |
| Widget de chat web (`apps/widget`) | O PRD prevê, mas a fase depende de [escopo-e-fases.md](../00-visao/escopo-e-fases.md). Criar a pasta antes do milestone é scaffolding sem uso | No milestone do chat web |
| Pacote TS de UI compartilhado | Só existe um app web | Segundo app consumindo os mesmos componentes |
| Dockerfile por entrypoint | Mesma imagem serve todos | Se a imagem do worker precisar de dependências pesadas que a api não usa |
