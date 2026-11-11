# 0016. Monorepo com uv e pnpm workspaces

- **Status:** Aceita (uv e ruff: decisão do dono; resto: 10/11/2026, ACE-02)
- **Data:** 08/11/2026
- **Relacionadas:** [0003](0003-modular-monolith-fastapi.md), [0004](0004-frontend-nextjs.md), [0015](0015-terraform-e-github-actions.md)

## Contexto

- No as-is, o código vive em três lugares fora de controle de versão comum: projeto Lovable, Supabase e n8n. O espelho local do frontend está desatualizado e há uma pasta com código morto (glow-hub-docs, `docs/02-arquitetura/frontend.md`). A doc é um repositório separado.
- A plataforma nova tem backend Python, frontend TypeScript, Terraform, evals e docs, que mudam juntos: um campo novo na API muda backend, cliente gerado e tela.
- Decisão do dono: uv (workspace) para Python e ruff para lint.

## Decisão

Um monorepo, `auto-sales-platform`:

```text
apps/
  web/            Next.js (pnpm)
  api/            pacote Python autosales; entrypoints api, webhooks, worker (uv)
packages/
  api-client/     cliente TS gerado do OpenAPI da api
infra/
  terraform/      modules/, ops/, envs/staging/, envs/prod/
evals/            datasets e suítes do agente (uv)
docs/
```

- **Python:** workspace uv na raiz (`pyproject.toml` com `[tool.uv.workspace]`), `uv.lock` único. `ruff` para lint e formatação. Python 3.12+.
- **TypeScript:** pnpm workspaces (`pnpm-workspace.yaml`), `pnpm-lock.yaml` único.
- **Contrato:** a `api` exporta OpenAPI; o CI regenera `packages/api-client` e falha se o resultado diferir do commitado.
- **Sem Turborepo/Nx/Bazel** até build ou CI ficarem lentos. Path filters no GitHub Actions resolvem o que construir.
- Novos pacotes só quando houver segundo consumidor real.

Detalhes em [monorepo](../04-infra/monorepo.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Repositórios separados (web, api, infra) | Mudança de contrato vira PRs coordenados em vários repositórios e versões de cliente publicadas |
| Turborepo ou Nx | Cache de build e grafo de tarefas para um repositório com 2 apps. Adicionar quando o CI pedir |
| Bazel ou Pants | Custo de adoção alto para o tamanho do projeto |
| Poetry ou pip-tools | Decisão do dono: uv |
| npm ou yarn workspaces | pnpm é mais rápido, economiza disco e é estrito com dependências não declaradas |

## Consequências

**Positivas**
- Uma mudança de ponta a ponta em um PR, com CI validando o contrato.
- Lockfiles únicos por linguagem.

**Negativas**
- CI precisa de filtros para não rodar tudo a cada PR.
- Duas cadeias de ferramentas (uv e pnpm) no mesmo repositório.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] `evals/` como membro do workspace uv ou projeto separado (depende de compartilhar código com `autosales`).
- [ ] Gerador do cliente OpenAPI ([0004](0004-frontend-nextjs.md)).
