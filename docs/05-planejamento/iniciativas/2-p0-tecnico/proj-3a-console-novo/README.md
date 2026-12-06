---
id: PROJ-3a
kind: project
title: Console novo
status: planned
initiative: INI-2
milestones:
  - MS-30
  - MS-31
  - MS-32
  - MS-33
depends_on:
  - PROJ-0  # base técnica; o resto é por milestone: desenho da área (MS-92, MS-93) e backend de cada tela (PROJ-1, PROJ-2)
blocked_by: []
---

# PROJ-3a Console novo

Iniciativa: [P0 técnico](../README.md). Projetos do PROJ-3: PROJ-3a Console novo (este) e [PROJ-3b Piloto](../../3-piloto/proj-3b-piloto/README.md), da iniciativa Piloto.

Parte de [Planejamento](../../../README.md), que traz a hierarquia, as [convenções](../../../README.md#convenções) (ID, tipo, features, requisitos, dependências) e a [cobertura do PRD](../../../README.md#cobertura-do-prd). Sequência e estimativas em [roadmap.md](../../../roadmap.md).

Primeiro projeto do PROJ-3. O PROJ-3b Piloto vem depois. Começa durante o PROJ-1, área por área, quando o desenho da área e o backend de cada tela existem (decisão do dono, 21/11/2026). O critério de pronto deste projeto fecha a iniciativa P0 técnico e está no [roadmap](../../../roadmap.md#proj-3-console-novo--piloto).

Um arquivo por milestone, com tipo, features e requisitos na tabela de campos e as seções objetivo, entregas, pronto quando e fora do escopo ([seções do milestone](../../../README.md#seções-do-milestone)). As dependências ficam no frontmatter.

| ID | Milestone |
|---|---|
| [MS-30](ms-30-console-next-js-base.md) | Console Next.js base |
| [MS-31](ms-31-inbox-com-realtime.md) | Inbox com realtime |
| [MS-32](ms-32-telas-das-features-p0-tecnico.md) | Telas das features P0 técnico |
| [MS-33](ms-33-admin-da-plataforma-e-estado-do-tenant.md) | Admin da plataforma e estado do tenant |

MS-39 (recursos da v0 fora do PRD) foi para o [PROJ-4b](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/README.md) (DEC-46, 10/11/2026).
