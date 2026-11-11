# 0003. Modular monolith em Python/FastAPI

- **Status:** Aceita
- **Data:** 08/11/2026
- **Relacionadas:** [0006](0006-cloud-run-como-compute.md), [0008](0008-filas-outbox-cloud-tasks.md), [0016](0016-monorepo-uv-pnpm.md), [0018](0018-substituicao-do-n8n.md), PRD seções 0, 2 e 12.1

## Contexto

A lógica de backend do as-is está espalhada em três lugares (glow-hub-docs, `docs/02-arquitetura/`):

- 24 edge functions Deno no Supabase, chamadas pelo painel, pelo n8n e pelo pg_cron.
- Funções e triggers SQL que movem o CRM (`trg_crm_new_conversation`, `trg_sync_opp_from_status` e outras).
- Workflows n8n, um por clínica, com o agente e a integração com o Google Calendar.

Uma regra de negócio pode estar em qualquer uma dessas camadas. A doc do Glow Hub registra que "regras críticas devem estar também na ferramenta ou no servidor", porque o modelo nem sempre obedece ao prompt.

O PRD define 12 contextos de domínio (seção 2), proíbe um módulo de gravar em tabelas de outro e recomenda modular monolith com workers assíncronos, sem serviços separados por antecipação (seção 14).

## Decisão

- Backend em **Python 3.12+, FastAPI e Pydantic**, num único pacote `autosales` em `apps/api` ([monorepo](../04-infra/monorepo.md)).
- Um módulo por contexto do PRD: `identity`, `clinic_config`, `channels`, `conversations` (agente), `scheduling`, `crm`, `messaging_automation`, `marketing`, `analytics`, `billing`, `policy`, `integrations`.
- Mais `core`, infraestrutura transversal que não é contexto de domínio do PRD: outbox, eventos de domínio, idempotência, flags, sessão de banco e tenancy. Dono de `outbox`, `domain_events`, `consumer_dedup`, `idempotency_keys`, `feature_flags` e `feature_flag_targets`. Não importa nenhum módulo ([backend e módulos](../03-arquitetura/backend-e-modulos.md#regras-de-dependência)).
- Cada módulo expõe uma interface de aplicação (funções/serviços Python). Outros módulos chamam essa interface, nunca as tabelas ou o ORM do vizinho. Efeitos assíncronos passam pela outbox ([0008](0008-filas-outbox-cloud-tasks.md)).
- Uma imagem de container, três entrypoints, cada um um serviço Cloud Run ([0006](0006-cloud-run-como-compute.md)):

| Entrypoint | Expõe |
|---|---|
| `api` | API `/api/v1` autenticada para o console (ver [0004](0004-frontend-nextjs.md)), SSE |
| `webhooks` | Rotas de webhook (WhatsApp, Google, Meta), sem autenticação de usuário |
| `worker` | Rotas internas chamadas por Cloud Tasks e Cloud Scheduler |

- Persistência com SQLAlchemy 2 e migrações Alembic ([0007](0007-cloud-sql-postgres-e-rls.md)).
- Regras de negócio no código Python, testáveis. Triggers SQL só para integridade (constraints, `updated_at`), não para mover funil.
- Lint e formatação com `ruff`, dependências com `uv`.

Detalhes em [backend e módulos](../03-arquitetura/backend-e-modulos.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Microserviços por contexto | Overhead de deploy, rede e consistência para um time pequeno e 2 clínicas. O PRD desaconselha |
| Manter edge functions (Deno) portadas para Cloud Run | Mantém lógica fragmentada em dezenas de funções sem camada de domínio comum |
| Node.js/NestJS (uma linguagem com o frontend) | Decisão do dono: Python, pelo ecossistema de IA e avaliação (evals) e pela tipagem com Pydantic |
| Django | ORM e admin acoplados. FastAPI + Pydantic dá OpenAPI tipado direto para gerar o cliente do frontend |

## Consequências

**Positivas**
- Uma correção vale para todas as clínicas ao mesmo tempo, ao contrário do workflow por clínica.
- Transações locais entre módulos quando necessário; debug em um processo.
- OpenAPI gerado pelo FastAPI alimenta o cliente TypeScript do frontend.

**Negativas**
- Fronteiras entre módulos dependem de disciplina. Sem verificação automática, o monolito vira acoplado.
- Escala é por serviço Cloud Run, não por módulo. Separar workers (inbound, scheduling, marketing) fica para quando a carga exigir.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Ferramenta para checar imports entre módulos no CI. Proposta: `import-linter` ([backend e módulos](../03-arquitetura/backend-e-modulos.md#regras-de-dependência)).
- [ ] SQLAlchemy async ou sync com threadpool. Medir com o driver escolhido antes de padronizar.
