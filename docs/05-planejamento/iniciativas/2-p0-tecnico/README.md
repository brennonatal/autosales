---
id: INI-2
kind: initiative
title: P0 técnico
status: planned
projects:
  - PROJ-1
  - PROJ-2
  - PROJ-3a
depends_on:
  - INI-1  # PROJ-0, MS-94 e MS-95; o resto do PROJ-0d segue em paralelo: MS-92 e MS-93 área por área, antes de o PROJ-3a construí-la; MS-91 até o início do piloto em staging (MS-36)
---

# Iniciativa 2: P0 técnico

Parte de [Planejamento](../../README.md), que traz a hierarquia e as [convenções](../../README.md#convenções). Nos outros docs esta iniciativa é a fase P0 técnico; o escopo dela tem dono em [Escopo e fases](../../../00-visao/escopo-e-fases.md#p0-técnico-núcleo--capacidades-da-v0).

## Projetos

Uma pasta por projeto. A sequência, os gates e o critério de pronto estão no [roadmap](../../roadmap.md); as dependências entre itens do plano, no frontmatter de cada iniciativa, projeto e milestone ([convenções](../../README.md#frontmatter)).

| Projeto | Milestones | Roadmap |
|---|---|---|
| [PROJ-1 Core + agente](proj-1-core-e-agente/README.md) | [MS-10](proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md), [MS-11](proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md), [MS-12](proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md), [MS-13](proj-1-core-e-agente/ms-13-agent-runtime.md), [MS-14](proj-1-core-e-agente/ms-14-crm-base.md), [MS-15](proj-1-core-e-agente/ms-15-sandbox.md), [MS-16](proj-1-core-e-agente/ms-16-evals-do-agente.md) | [PROJ-1 Core + agente](../../roadmap.md#proj-1-core--agente) |
| [PROJ-2 Agenda + CRM](proj-2-agenda-e-crm/README.md) | [MS-20](proj-2-agenda-e-crm/ms-20-google-calendar-provider.md), [MS-21](proj-2-agenda-e-crm/ms-21-scheduling-engine.md), [MS-22](proj-2-agenda-e-crm/ms-22-crm-completo.md), [MS-23](proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md), [MS-24](proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md) | [PROJ-2 Agenda + CRM](../../roadmap.md#proj-2-agenda--crm) |
| [PROJ-3a Console novo](proj-3a-console-novo/README.md) | [MS-30](proj-3a-console-novo/ms-30-console-next-js-base.md), [MS-31](proj-3a-console-novo/ms-31-inbox-com-realtime.md), [MS-32](proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md), [MS-33](proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md) | [PROJ-3 Console novo + piloto](../../roadmap.md#proj-3-console-novo--piloto) |

O PROJ-3a começa durante o PROJ-1, área por área, quando o backend de cada tela existe, e é o último a terminar: a iniciativa fecha com o critério "PROJ-3a pronto" do [roadmap](../../roadmap.md#proj-3-console-novo--piloto).

Anterior: [Fundação](../1-fundacao/README.md). Próxima: [Piloto](../3-piloto/README.md).
