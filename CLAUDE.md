# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estado do repositório

Hoje o repositório contém **só documentação** (`docs/`). Nenhum código foi escrito: não há `apps/`, `pyproject.toml`, `package.json`, testes nem CI. Não existe build, lint ou teste para rodar. O trabalho aqui é editar o plano da plataforma `autosales` (SaaS para clínicas de estética: agente de IA no WhatsApp que agenda na agenda real, mais console para a equipe).

`docs/README.md` é o índice e a porta de entrada. Leia-o antes de qualquer mudança.

## Como a documentação se organiza

A regra central é **um assunto, um dono**: cada fato mora em um documento só, e os outros apontam para ele por link em vez de repetir. Antes de escrever algo, descubra qual doc é o dono.

| Assunto | Dono |
|---|---|
| Status de toda decisão, aceite, verificação e validação (abertas e resolvidas) | `docs/pendencias/` (um arquivo por tipo; regras e resumo no `README.md`) |
| Comportamento do sistema (requisitos, regras, fluxos) | `docs/02-requisitos/system-prd.md` (índice, seção 0 e invariantes) e `docs/02-requisitos/system-prd/` (um arquivo por seção, mesma numeração). Documento vivo, editado direto |
| O que o produto faz, por ator e fase (IDs `F-*`) | `docs/02-requisitos/catalogo-de-features.md` (índice, legenda, problemas, mapa de domínios) e `docs/02-requisitos/catalogo-de-features/` (features por domínio, cobertura do PRD) |
| Tabelas, colunas, estados, índices | `docs/03-arquitetura/modelo-de-dados.md` (índice, convenções) e `docs/03-arquitetura/modelo-de-dados/` (um arquivo por contexto, mais `estados-e-enums.md`) |
| O que a clínica configura, release e publicação | `docs/03-arquitetura/configuracoes.md` (índice, princípios, legenda do catálogo) e `docs/03-arquitetura/configuracoes/` (escopos, armazenamento, ciclo de vida, validação, catálogo por seção, exemplo de release) |
| Módulos do backend e dependências permitidas entre eles | `docs/03-arquitetura/backend-e-modulos.md` |
| Telas, rotas e fluxos de UX | `docs/03-arquitetura/ux-e-interface.md` (índice, princípios, personas) e `docs/03-arquitetura/ux-e-interface/` (rotas, telas, estados, fluxos, design system, acessibilidade) |
| Recursos GCP: filas, crons, buckets, service accounts | `docs/04-infra/gcp-topologia.md` |
| Escopo de cada fase | `docs/00-visao/escopo-e-fases.md` |
| Ordem, milestones (M0d a M7) e épicos (`EP-*`) | `docs/05-planejamento/roadmap.md`, `epicos.md` (índice, convenções, cobertura do PRD) e `epicos/` (um arquivo por milestone) |
| Por que algo foi decidido | `docs/adr/NNNN-*.md` |
| Levantamentos datados (preços, comparação de fornecedores). Informam, não decidem | `docs/pesquisa/` |

`docs/01-estado-atual/` descreve o Glow Hub (v0, em produção). É **referência e fonte de lições** (`L*`), não base do desenho: o alvo não herda nomes, schema, rotas nem telas da v0, e não há migração de dados (ADR 0020, ADR 0021).

### IDs cruzados

Os docs se referenciam por IDs estáveis. Nunca renumere nem apague um ID; item resolvido muda de status.

- `DEC-*` decisões do dono, `ACE-*` aceites, `JUR-*` jurídico, `VER-*` verificações, `VAL-*` validações técnicas: um arquivo por prefixo em `docs/pendencias/` (`decisoes.md`, `aceites.md`, `juridico.md`, `verificacoes.md`, `validacoes.md`), cada um com as seções Em aberto e Resolvidas.
- `D*`, `C*` e `E*` são IDs da revisão do PRD v1.0, já fechada (ACE-01); só sobrevivem na coluna Ref. das pendências.
- `F-<área>-NN` features, `EP-NN` épicos, `SYS-*` e `NFR-*` requisitos do PRD, `AT-NN` testes de aceite, `R-NN` riscos, `L*` lições da v0.

### Três nomenclaturas de fase

Os docs usam fases (Fundação, P0 técnico, Piloto, P0 lançamento, P1, P2, P3), milestones do roadmap (M0d, M0, M1, M2, M3a, M3b, M4, M5, M6, M7) e a numeração do PRD v1.0. A tabela de correspondência está em `roadmap.md` ("Correspondência entre fases e milestones"). O PRD v1.1 já usa a numeração do roadmap.

## Regras ao editar

- **Mudança de plano se propaga.** Uma decisão costuma tocar vários docs (ex.: mover uma feature de fase afeta catálogo, escopo, roadmap, épicos, rotas de UX e pendências). Procure o ID ou o termo com grep em `docs/` e ajuste todos os pontos.
- **Mapa visual.** `docs/mapa-do-sistema.html` é um resumo visual de todos os componentes, escrito à mão a partir dos Markdown. Sempre que o plano mudar em componentes, módulos, fluxo, agente, configuração, telas, integrações, infra, fases ou roadmap, atualize o mapa na mesma tarefa. Os dados ficam em objetos JS no fim do arquivo (`N` nós do diagrama, `M` módulos, `AREAS` telas, tabelas de filas e crons, roadmap) e nos contadores do topo. Em divergência, vale o Markdown.
- **Pendência nova entra primeiro em `docs/pendencias/<tipo>.md`**, seção Em aberto, com o próximo ID livre; o doc de origem cita o ID. Ao decidir, registre no ADR ou doc de origem, mude o status para `Decidido (dd/mm/aaaa)` com link e mova a linha para a seção Resolvidas do mesmo arquivo; tire o item das seções "em aberto" dos docs de origem. Mantenha o resumo "o que bloqueia o quê" coerente.
- **ADR aceita não é reescrita para mudar a decisão.** Crie uma nova (próximo número livre, template em `docs/adr/README.md`) e marque a antiga como `Substituída por NNNN` ou `Aceita (revista em parte por NNNN)`. Correção de texto e links pode ser feita na própria ADR.
- **Marque a procedência.** Tudo que descreve a v0 cita a fonte (repositórios `glow-hub-docs` ou `glow-hub-frontend`). Tudo que é alvo está marcado como proposta ou aceito, com o ID de `docs/pendencias/`.
- **Idioma.** Português do Brasil no texto; identificadores de código em inglês. Codinome técnico `autosales` (ADR 0005); "Glow Hub" é a marca da v0.
- **Datas absolutas** no formato `dd/mm/aaaa`.

### O que nunca entra neste repositório

Este repositório pode ser compartilhado.

- Segredos, chaves, tokens, IDs ou URLs de projetos (Supabase, Meta, Google, GCP).
- Dados de pacientes ou clínicas: nomes, telefones, e-mails, conversas, prints reais. Clínicas aparecem como "clínica A" e "clínica B".
- Prompts e personas das clínicas, preços e regras comerciais de clientes. Ficam no repositório privado `glow-hub-docs`.

## Arquitetura alvo em uma página

Detalhe em `docs/03-arquitetura/visao-geral.md`. O essencial para não contradizer o desenho ao editar:

- **Stack:** backend Python 3.12 / FastAPI em monolito modular (pacote `autosales`), frontend Next.js, infra 100% GCP em `southamerica-east1` por Terraform.
- **Quatro serviços Cloud Run.** `web` (console e admin), `api` (`/api/v1`, RBAC, SSE), `webhooks` (ingress de WhatsApp, Google, Meta, Asaas) e `worker` (privado). `api`, `webhooks` e `worker` são a mesma imagem com entrypoints diferentes. Um quinto, `voice` (mesma imagem), está proposto para ligações (ADR 0027, ACE-27).
- **Efeito externo só pelo `worker`.** `api` e `webhooks` gravam e enfileiram; quem fala com WhatsApp, Google Calendar e LLM é o `worker`. Única exceção aceita: a `api` troca o código do callback OAuth. Segunda exceção proposta: o `voice` chama o LLM durante uma ligação (ADR 0027); as tools continuam no `worker`.
- **Postgres é a fonte de verdade** (Cloud SQL, RLS por tenant). Outbox no Postgres + Cloud Tasks, entrega "pelo menos uma vez" com idempotência em todo ponto. Sem Redis, Pub/Sub, Temporal ou Celery no P0.
- **12 módulos** por contexto do PRD, mais `core`; `records` (documentos do paciente, M4) e `payments` (P1) entram depois; `content` (Estúdio de conteúdo, P3) está proposto (ADR 0028, ACE-29). Um módulo só importa outro pelo `public.py`, não grava em tabela alheia, e o grafo síncrono permitido é uma tabela fechada em `backend-e-modulos.md`.
- **Agente:** um runtime único para todos os tenants, no módulo `conversations`. O LLM só muda estado por tools tipadas, autorizadas pelo `PolicyDecisionService`; regra crítica fica em código, não em prompt.
- **Configuração por tenant, código único.** Diferenças entre clínicas são releases de configuração publicados (rascunho → candidato → publicado). Só o publicado tem efeito.
- **8 invariantes do PRD** (seção 0) atravessam tudo; a tabela com o mecanismo de cada um está em `visao-geral.md`.

## Quando o código começar

O layout do monorepo, as ferramentas e os comandos planejados estão em `docs/04-infra/monorepo.md` (uv workspace + pnpm, `uvx ruff`, pytest contra Postgres real, `compose.yaml` para dependências locais). São plano, não realidade: confirme que os arquivos existem antes de rodar qualquer comando, e atualize este CLAUDE.md com os comandos reais quando o M0 criar o monorepo.

## Gerenciamento de projeto (Linear)

O acompanhamento de tarefas fica no Linear, acessado pelo servidor MCP `linear-autosales` (tools `mcp__linear-autosales__*`), time `AUT`.

- Use **somente** `linear-autosales` neste repositório. Outros servidores Linear configurados na máquina (ex.: `linear-tensorcare`) pertencem a outros projetos.
- O servidor está declarado em `.mcp.json` na raiz do repositório (só a URL genérica do Linear; a autenticação é OAuth por pessoa, feita em `/mcp`). Se as tools não aparecerem, confira com `claude mcp get linear-autosales`.
- O Linear acompanha a execução (issues, status, responsável). O plano continua nos docs: a regra "um assunto, um dono" vale, e a issue aponta para o ID (`EP-*`, `F-*`, `DEC-*` etc.) em vez de repetir o conteúdo.
- Antes de criar uma issue, procure uma existente com `list_issues` para não duplicar.
- As regras de "O que nunca entra neste repositório" valem também para issues e comentários. IDs e URLs do workspace do Linear não entram nos docs.

## Git

Trunk-based: branch a partir da `main`, PR, squash merge. Mensagens de commit curtas no padrão do histórico (`Docs: <o que mudou>`).
