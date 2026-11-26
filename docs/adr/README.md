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

Status consolidado em [Pendências](../pendencias/README.md). Os aceites de 10/11/2026 (ACE-02, ACE-19, DEC-29, DEC-31) não fecham as VAL-* das ADRs: elas seguem abertas e podem reabrir uma ADR.

| ADR | Título | Status |
|---|---|---|
| [0001](0001-migracao-total-para-gcp.md) | Migração total para GCP | Aceita (revista em parte por 0021) |
| [0002](0002-regiao-e-residencia-de-dados.md) | Região e residência de dados | Aceita (ACE-02; cópia fora da região: opção A até o PROJ-4, DEC-35) |
| [0003](0003-modular-monolith-fastapi.md) | Modular monolith em Python/FastAPI | Aceita |
| [0004](0004-frontend-nextjs.md) | Frontend reescrito em Next.js | Aceita (revista em parte por 0020 e 0021) |
| [0005](0005-codinome-neutro.md) | Codinome neutro `autosales` | Aceita (revista em parte por 0020) |
| [0006](0006-cloud-run-como-compute.md) | Cloud Run como compute | Aceita (ACE-02) |
| [0007](0007-cloud-sql-postgres-e-rls.md) | Cloud SQL for PostgreSQL e RLS por tenant | Aceita (ACE-02; RPO/RTO por DEC-28; complemento de 12/11/2026 proposto em ACE-39) |
| [0008](0008-filas-outbox-cloud-tasks.md) | Outbox no Postgres e Cloud Tasks | Aceita (ACE-02; item 6 revisto em parte pelo complemento de 12/11/2026, proposto em ACE-33) |
| [0009](0009-identity-platform.md) | Identity Platform como provedor de identidade | Aceita (ACE-02; complemento de 12/11/2026 proposto em ACE-43; revista em parte por 0034) |
| [0010](0010-realtime-sse-listen-notify.md) | Realtime com SSE e LISTEN/NOTIFY | Aceita (ACE-02; complemento de 12/11/2026: reconexão aceita em ACE-40, 25/11/2026; custo do NOTIFY proposto em ACE-37) |
| [0011](0011-segredos-kms-e-secret-manager.md) | Segredos: Secret Manager e envelope com Cloud KMS | Aceita (ACE-02; complemento de 12/11/2026 proposto em ACE-39 e ACE-43) |
| [0012](0012-provider-de-llm.md) | Provider de LLM | Aceita (DEC-29: escolha por eval no PROJ-1; revisão em parte proposta na 0033, ACE-41) |
| [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md) | WhatsApp Cloud API direta e Tech Provider | Aceita (parte 1: ACE-19; parte 2: DEC-31) |
| [0014](0014-calendar-provider-google.md) | CalendarProvider com Google Calendar | Aceita (ACE-19; nomes e estados alinhados ao modelo de dados por 0020) |
| [0015](0015-terraform-e-github-actions.md) | Terraform e GitHub Actions | Aceita (ACE-02; complemento de 12/11/2026 proposto em ACE-38 e ACE-43) |
| [0016](0016-monorepo-uv-pnpm.md) | Monorepo com uv e pnpm workspaces | Aceita (resto da ADR por ACE-02) |
| [0017](0017-migracao-por-clinica-sem-dual-write.md) | Migração por clínica, sem dual-write | Substituída por 0021 |
| [0018](0018-substituicao-do-n8n.md) | Substituição do n8n pelo agent runtime | Aceita (revista em parte por 0020 e 0021) |
| [0019](0019-retencao-e-dados-sensiveis.md) | Retenção e dados sensíveis | Em aberto (CPF, RG e endereço: decidido por JUR-05) |
| [0020](0020-plataforma-do-zero-com-piso-de-features.md) | Plataforma do zero com piso de features | Aceita (revista em parte por 0021 e 0025: piso vira referência; simulador financeiro retirado; critério de fase por DEC-46) |
| [0021](0021-sem-migracao-da-v0.md) | Sem migração da v0 | Aceita (fases revistas por DEC-46) |
| [0022](0022-asaas-como-provider-de-pagamentos.md) | Asaas como provider de pagamentos | Aceita (DEC-47; VER-56 e JUR-23 podem reabrir; gestão financeira revista em parte por 0025) |
| [0023](0023-autentique-para-termo-de-consentimento.md) | Autentique para assinatura do termo de consentimento | Aceita (DEC-51; VER-58 e JUR-22 podem reabrir) |
| [0024](0024-documentos-do-paciente-e-prontuario.md) | Documentos do paciente e prontuário | Aceita (DEC-52, DEC-38; JUR-24, JUR-25, VER-59 e VAL-43 podem reabrir) |
| [0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md) | Gestão financeira só com o que passa pela plataforma | Aceita (DEC-54; plano em DEC-50) |
| [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) | Voz do agente: provider, nota de voz, vozes prontas e clone | Proposta (DEC-56; fases em DEC-55) |
| [0027](0027-ligacoes-do-agente-pelo-whatsapp.md) | Ligações do agente pelo WhatsApp e serviço `voice` | Proposta (ACE-27; handoff em DEC-59) |
| [0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) | Estúdio de conteúdo e agente estrategista de campanhas | Proposta (DEC-62; arquitetura em ACE-29) |
| [0029](0029-geracao-de-midia-por-api-de-fornecedor.md) | Geração de imagem, vídeo e avatar por API de fornecedor, atrás de adapter | Proposta (fornecedor em DEC-63, depois do VAL-49) |
| [0030](0030-precificacao-por-procedimento.md) | Precificação por procedimento | Proposta (ACE-30; fase e plano em DEC-67) |
| [0031](0031-dre-gerencial.md) | DRE gerencial | Proposta (ACE-31; fase e plano em DEC-68) |
| [0032](0032-edicao-de-video-por-plano-de-edicao.md) | Edição de vídeo por plano de edição, renderizada com FFmpeg | Proposta (ACE-32; trilha em DEC-70) |
| [0033](0033-fallback-de-llm-e-modo-degradado.md) | Fallback de LLM e modo degradado | Proposta (ACE-41; revê em parte a 0012 se aceita) |
| [0034](0034-mfa-obrigatorio-para-staff.md) | MFA obrigatório para staff | Aceita (DEC-72, DEC-78; revê em parte a 0009) |

## Mapeamento do backlog de ADRs do PRD

Status consolidado em [Pendências](../pendencias/README.md).

O [System PRD](../02-requisitos/system-prd.md), [seção 15](../02-requisitos/system-prd/15-decisoes-em-aberto.md), listava ADR-001 a ADR-015. A tabela abaixo mostra onde cada um foi tratado. ADR-011 foi decidido sem ADR própria (DEC-14). ADR-009, ADR-012 e ADR-013 seguem em aberto, com o ID de [Pendências](../pendencias/README.md) na coluna Destino. Riscos ligados ficam no [registro de riscos](../05-planejamento/riscos.md).

| PRD | Tema | Destino | Nota |
|---|---|---|---|
| ADR-001 | Infra cloud e regiões de dados | [0001](0001-migracao-total-para-gcp.md), [0002](0002-regiao-e-residencia-de-dados.md) | GCP decidido. Região `southamerica-east1`. Cópia de backup fora da região: opção A até o PROJ-4, reavaliar no PROJ-4 (DEC-35) |
| ADR-002 | Fila durável | [0008](0008-filas-outbox-cloud-tasks.md) | Cloud Tasks + outbox. Pub/Sub só com fan-out real |
| ADR-003 | Identity provider | [0009](0009-identity-platform.md) | Identity Platform |
| ADR-004 | Contrato CalendarProvider e autoridade sobre agenda | [0014](0014-calendar-provider-google.md) | Google Calendar no P0 |
| ADR-005 | Exclusividade com agenda externa | [0014](0014-calendar-provider-google.md) | Best effort + reconciliação, como no default do PRD |
| ADR-006 | WhatsApp Cloud API direta vs BSP | [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md) | Cloud API direta com app por clínica (ACE-19), modelo da clínica piloto. Tech Provider + Embedded Signup para clínicas novas, pedido no PROJ-1 (DEC-31) |
| ADR-007 | Engine de workflows duráveis | [0008](0008-filas-outbox-cloud-tasks.md), [0018](0018-substituicao-do-n8n.md) | Jobs no Postgres + Cloud Tasks. Temporal fora do P0 |
| ADR-008 | Provedor/modelo de LLM e retenção | [0012](0012-provider-de-llm.md), [0019](0019-retencao-e-dados-sensiveis.md) | Escolha por eval no PROJ-1 entre OpenAI, Claude e Gemini via Vertex (DEC-29). JUR-13 eliminatório. Retenção no provider entra no critério |
| ADR-009 | Consentimento e bases legais | Permanece em aberto (JUR-01) | Depende de parecer jurídico. [0019](0019-retencao-e-dados-sensiveis.md) registra as entradas técnicas |
| ADR-010 | SLA, RPO e RTO | [0007](0007-cloud-sql-postgres-e-rls.md) | RPO 5 min (PITR), RTO 1 h (DEC-28, 10/11/2026). Teste de restore antes do go-live da clínica piloto (PROJ-3b, MS-38) |
| ADR-011 | Primeiro segmento e policy pack | Decidido (DEC-14, 10/11/2026), revisão em aberto (JUR-07) | Policy packs CFM, CFO e CFBM no P0 técnico. JUR-07 cobre as três revisões antes do piloto e quem aprova material publicitário (pendente) |
| ADR-012 | Tracking de campanhas por WhatsApp | Permanece em aberto (DEC-41) | O as-is já grava `referral`/`ctwa_clid` de Click-to-WhatsApp. Decidir no milestone de atribuição |
| ADR-013 | Critérios de promoção L1→L2→L3 de anúncios | Permanece em aberto (DEC-42) | Escopo P1/P2. Hoje a Gestão de Tráfego só sugere (`autopilot_enabled=false`) |
| ADR-014 | Retenção de mensagens e dados de saúde | [0019](0019-retencao-e-dados-sensiveis.md) | Proposta técnica. Prazos dependem do jurídico. CPF, RG e endereço fora do schema (JUR-05) |
| ADR-015 | Depósitos e pré-pagamento de avaliações | [0022](0022-asaas-como-provider-de-pagamentos.md) | Decidido (DEC-45, 10/11/2026): link de pagamento pelo chat no P1 |
