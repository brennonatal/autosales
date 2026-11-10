# Architecture Decision Records

Registro das decisões de arquitetura da plataforma `autosales`. Cada ADR guarda o contexto, a decisão, as alternativas e as consequências, para que a decisão possa ser revista sem depender da memória de quem a tomou.

## Como usar

- Um arquivo por decisão: `NNNN-titulo-curto.md`, numeração sequencial, nunca reaproveitada.
- Para propor uma decisão nova, copie o template abaixo, use o próximo número livre e abra um PR. A discussão acontece no PR.
- Uma ADR aceita não é editada para mudar a decisão. Crie uma nova ADR que a substitua e marque a antiga como `Substituída por NNNN`.
- Se a ADR nova revê só um trecho, o trecho da antiga é reescrito com link para a nova e o status vira `Aceita (revista em parte por NNNN)`. O resto da decisão continua valendo.
- Correções de texto, links e pontos a validar podem ser feitas na própria ADR.

## Status

| Status | Significado |
|---|---|
| Aceita | Decisão tomada pelo dono do produto. Vale para implementação |
| Proposta | Recomendação técnica com base no PRD e no as-is. Vale como default até ser aceita, alterada ou rejeitada |
| Em aberto | Faltam dados, avaliação ou parecer externo. A ADR lista opções, critérios e recomendação |
| Revista em parte por NNNN | Continua valendo, com trechos alterados por outra ADR. O trecho alterado aponta para ela |
| Substituída por NNNN | Trocada por outra ADR |
| Rejeitada | Avaliada e descartada. Mantida para registro |

## Template

```markdown
# NNNN. Título

- **Status:** Proposta
- **Data:** DD/MM/AAAA
- **Relacionadas:** [NNNN](NNNN-....md), PRD seção X

## Contexto

Situação atual (com fonte quando for fato do as-is), forças e restrições.

## Decisão

O que foi decidido, com escopo e limites.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|

## Consequências

**Positivas**
- ...

**Negativas**
- ...

## Pontos a validar

- [ ] ...
```

## Índice

Status consolidado em [Pendências](../pendencias.md).

| ADR | Título | Status |
|---|---|---|
| [0001](0001-migracao-total-para-gcp.md) | Migração total para GCP | Aceita (revista em parte por 0021) |
| [0002](0002-regiao-e-residencia-de-dados.md) | Região e residência de dados | Proposta (cópia fora da região: Em aberto) |
| [0003](0003-modular-monolith-fastapi.md) | Modular monolith em Python/FastAPI | Aceita |
| [0004](0004-frontend-nextjs.md) | Frontend reescrito em Next.js | Aceita (revista em parte por 0020 e 0021) |
| [0005](0005-codinome-neutro.md) | Codinome neutro `autosales` | Aceita (revista em parte por 0020) |
| [0006](0006-cloud-run-como-compute.md) | Cloud Run como compute | Proposta |
| [0007](0007-cloud-sql-postgres-e-rls.md) | Cloud SQL for PostgreSQL e RLS por tenant | Proposta |
| [0008](0008-filas-outbox-cloud-tasks.md) | Outbox no Postgres e Cloud Tasks | Proposta |
| [0009](0009-identity-platform.md) | Identity Platform como provedor de identidade | Proposta |
| [0010](0010-realtime-sse-listen-notify.md) | Realtime com SSE e LISTEN/NOTIFY | Proposta |
| [0011](0011-segredos-kms-e-secret-manager.md) | Segredos: Secret Manager e envelope com Cloud KMS | Proposta |
| [0012](0012-provider-de-llm.md) | Provider de LLM | Em aberto |
| [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md) | WhatsApp Cloud API direta e Tech Provider | Em aberto (Cloud API direta com app por clínica: Proposta) |
| [0014](0014-calendar-provider-google.md) | CalendarProvider com Google Calendar | Proposta (nomes e estados alinhados ao modelo de dados por 0020) |
| [0015](0015-terraform-e-github-actions.md) | Terraform e GitHub Actions | Proposta |
| [0016](0016-monorepo-uv-pnpm.md) | Monorepo com uv e pnpm workspaces | Proposta (uv e ruff: Aceita) |
| [0017](0017-migracao-por-clinica-sem-dual-write.md) | Migração por clínica, sem dual-write | Substituída por 0021 |
| [0018](0018-substituicao-do-n8n.md) | Substituição do n8n pelo agent runtime | Aceita (revista em parte por 0020 e 0021) |
| [0019](0019-retencao-e-dados-sensiveis.md) | Retenção e dados sensíveis | Em aberto |
| [0020](0020-plataforma-do-zero-com-piso-de-features.md) | Plataforma do zero com piso de features | Aceita (revista em parte por 0021: piso vira referência) |
| [0021](0021-sem-migracao-da-v0.md) | Sem migração da v0 | Aceita |

## Mapeamento do backlog de ADRs do PRD

Status consolidado em [Pendências](../pendencias.md).

O [System PRD](../02-requisitos/system-prd.md), seção 15, listava ADR-001 a ADR-015. A tabela abaixo mostra onde cada um foi tratado. Os que não dependem de arquitetura continuam em aberto e ficam no [registro de riscos](../06-planejamento/riscos.md) e na [revisão do PRD](../02-requisitos/revisao-do-prd.md).

| PRD | Tema | Destino | Nota |
|---|---|---|---|
| ADR-001 | Infra cloud e regiões de dados | [0001](0001-migracao-total-para-gcp.md), [0002](0002-regiao-e-residencia-de-dados.md) | GCP decidido. Região `southamerica-east1`. Cópia de backup fora da região em aberto |
| ADR-002 | Fila durável | [0008](0008-filas-outbox-cloud-tasks.md) | Cloud Tasks + outbox. Pub/Sub só com fan-out real |
| ADR-003 | Identity provider | [0009](0009-identity-platform.md) | Identity Platform |
| ADR-004 | Contrato CalendarProvider e autoridade sobre agenda | [0014](0014-calendar-provider-google.md) | Google Calendar no P0 |
| ADR-005 | Exclusividade com agenda externa | [0014](0014-calendar-provider-google.md) | Best effort + reconciliação, como no default do PRD |
| ADR-006 | WhatsApp Cloud API direta vs BSP | [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md) | Cloud API direta com app por clínica (Proposta). Tech Provider em aberto |
| ADR-007 | Engine de workflows duráveis | [0008](0008-filas-outbox-cloud-tasks.md), [0018](0018-substituicao-do-n8n.md) | Jobs no Postgres + Cloud Tasks. Temporal fora do P0 |
| ADR-008 | Provedor/modelo de LLM e retenção | [0012](0012-provider-de-llm.md), [0019](0019-retencao-e-dados-sensiveis.md) | Escolha por eval. Retenção no provider entra no critério |
| ADR-009 | Consentimento e bases legais | Permanece em aberto (JUR-01) | Depende de parecer jurídico. [0019](0019-retencao-e-dados-sensiveis.md) registra as entradas técnicas |
| ADR-010 | SLA, RPO e RTO | Permanece em aberto (DEC-28) | Com a região e o Cloud SQL definidos ([0002](0002-regiao-e-residencia-de-dados.md), [0007](0007-cloud-sql-postgres-e-rls.md)), dá para estimar custo. Fixar antes do go-live da clínica piloto (M3b, EP-38) |
| ADR-011 | Primeiro segmento e policy pack | Permanece em aberto (DEC-14) | Decisão de produto. As 2 clínicas atuais seguem conselhos profissionais diferentes (ver glow-hub-docs privado, `docs/04-agentes/`) |
| ADR-012 | Tracking de campanhas por WhatsApp | Permanece em aberto (DEC-41) | O as-is já grava `referral`/`ctwa_clid` de Click-to-WhatsApp. Decidir no épico de atribuição |
| ADR-013 | Critérios de promoção L1→L2→L3 de anúncios | Permanece em aberto (DEC-42) | Escopo P1/P2. Hoje a Gestão de Tráfego só sugere (`autopilot_enabled=false`) |
| ADR-014 | Retenção de mensagens e dados de saúde | [0019](0019-retencao-e-dados-sensiveis.md) | Proposta técnica. Prazos dependem do jurídico |
| ADR-015 | Depósitos e pré-pagamento de avaliações | Permanece em aberto (DEC-45) | Fora do P0, como no PRD |
