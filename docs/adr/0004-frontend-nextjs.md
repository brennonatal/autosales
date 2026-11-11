# 0004. Frontend reescrito em Next.js

- **Status:** Aceita (revista em parte por [0020](0020-plataforma-do-zero-com-piso-de-features.md) e [0021](0021-sem-migracao-da-v0.md))
- **Data:** 08/11/2026
- **Relacionadas:** [0006](0006-cloud-run-como-compute.md), [0009](0009-identity-platform.md), [0010](0010-realtime-sse-listen-notify.md), [0016](0016-monorepo-uv-pnpm.md), [0020](0020-plataforma-do-zero-com-piso-de-features.md), PRD seção 0

## Contexto

O painel atual (glow-hub-docs, `docs/02-arquitetura/frontend.md`; código em glow-hub-frontend):

- TanStack Start, React 19, TypeScript, Tailwind v4 (tokens em `src/styles.css`), shadcn/ui, framer-motion. Hospedado no Lovable.
- 17 telas em `src/routes/_app/*.tsx`, ~9 mil linhas, mais login, cadastro e recuperação de senha. O painel admin é referência separada.
- A fonte de verdade é o projeto Lovable. O espelho local está desatualizado. Colar código no chat do Lovable corrompe o JSX.
- O navegador fala direto com o Supabase (`supabase-js`): consultas às tabelas protegidas por RLS, `functions.invoke` para edge functions, Realtime por `postgres_changes` e Storage com URL assinada.
- Lições de UI: `notranslate` no root (Google Tradutor derruba o React), `min-w-0` em layouts flex no celular.

O PRD define Next.js + TypeScript para o console e um widget web isolado.

## Decisão

- Novo frontend em **Next.js (App Router) e TypeScript**, em `apps/web`, build `output: "standalone"`, servido pelo serviço Cloud Run `web`.
- Um app para o console da clínica e para a área admin da plataforma (rotas `/admin`, acesso só para papéis de plataforma).
- O frontend **não acessa o banco**. Toda leitura e escrita passa pela `api` ([0003](0003-modular-monolith-fastapi.md)), com cliente TypeScript gerado do OpenAPI em `packages/`.
- **Caminhos:** `web` e `api` na mesma origem. O Load Balancer manda `app.<domínio>/api/*` para a `api` sem reescrever caminho; a `api` monta as rotas em `/api/v1` em todos os ambientes ([backend](../03-arquitetura/backend-e-modulos.md#entrypoints)). Staging tem o mesmo Load Balancer, com host próprio ([gcp-topologia](../04-infra/gcp-topologia.md#cloud-run-serviços)). Em desenvolvimento local, `next.config` repassa `/api/:path*` para a `api` local com o mesmo caminho.
- **Sessão (aceita em ACE-17, 10/11/2026; ver [frontend](../03-arquitetura/frontend.md#auth-com-identity-platform)):** cookie HttpOnly emitido pela `api` em `POST /api/v1/auth/session`.
- O painel atual é só referência de capacidade e fonte de lições ([0020](0020-plataforma-do-zero-com-piso-de-features.md)). Nada dele é portado: nem código, nem tokens, cores, fontes, componentes, layouts, rotas ou menu. Arquitetura de informação, telas, fluxos e design system são desenhados do zero em [UX e interface](../03-arquitetura/ux-e-interface.md). Lições de UI (ex.: `notranslate`, `min-w-0`) entram como requisito.
- Marca na UI vem de um arquivo de tema e de configuração; o código usa o codinome. A marca do produto novo está em aberto ([0005](0005-codinome-neutro.md)).
- O widget de chat web do PRD fica para depois, como bundle separado.

Detalhes em [frontend](../03-arquitetura/frontend.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter TanStack Start, tirar do Lovable e evoluir | O código assume acesso direto ao Supabase em todas as telas. Trocar a camada de dados equivale a reescrever. O PRD já define Next.js |
| Vite SPA (React Router) | Funciona, mas Next.js dá SSR para o shell autenticado, route handlers e convenção conhecida, sem custo relevante a mais |
| Remix / React Router framework | Sem ganho sobre Next.js para o caso; menos familiar para contratação |
| Continuar no Lovable gerando Next.js | Fonte de verdade fora do repositório, sem revisão de código nem CI |

## Consequências

**Positivas**
- Código no monorepo, com PR, CI e deploy por revisão.
- Fronteira única de autorização na `api`, testável (NFR-06).
- Tipos compartilhados com o backend via OpenAPI.

**Negativas**
- Desenhar e construir o console do zero, cobrindo as features P0 técnico do [catálogo de features](../02-requisitos/catalogo-de-features.md). A v0 é referência de capacidade, não de tela ([0021](0021-sem-migracao-da-v0.md)).
- Realtime precisa de solução própria ([0010](0010-realtime-sse-listen-notify.md)).
- Next.js em Cloud Run não tem CDN de borda automática como na Vercel; assets estáticos via Load Balancer com Cloud CDN, se necessário.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Sessão por cookie HttpOnly emitido pela `api`, com SSE e rewrite de `/api` no Load Balancer, testada em staging.
- [ ] Gerador do cliente OpenAPI (ex.: `openapi-typescript` + `openapi-fetch`).
- [ ] Domínio do admin: proposta atual é o mesmo host com `/admin` ([frontend](../03-arquitetura/frontend.md#área-admin)). Host separado só se o Cloud Armor precisar de regra própria.
