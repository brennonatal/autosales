---
id: PROJ-3b
kind: project
title: Piloto
status: planned
initiative: INI-3
milestones:
  - MS-36
  - MS-38
depends_on:
  - PROJ-2  # só o MS-36; o MS-38 começa com MS-02 e MS-07 e espera cada módulo pelo soft_depends_on (decidido em 25/11/2026)
  - PROJ-3a  # só o MS-36 (MS-31, MS-32 e MS-33); idem para o MS-38
blocked_by: []
---

# PROJ-3b Piloto

Iniciativa: [Piloto](../README.md). Projetos do PROJ-3: [PROJ-3a Console novo](../../2-p0-tecnico/proj-3a-console-novo/README.md), da iniciativa P0 técnico, e PROJ-3b Piloto (este).

Parte de [Planejamento](../../../README.md), que traz a hierarquia, as [convenções](../../../README.md#convenções) (ID, tipo, features, requisitos, dependências) e a [cobertura do PRD](../../../README.md#cobertura-do-prd). Sequência e estimativas em [roadmap.md](../../../roadmap.md).

Segundo projeto do PROJ-3, depois do PROJ-3a Console novo. O critério de pronto deste projeto fecha o PROJ-3 e a iniciativa Piloto e está no [roadmap](../../../roadmap.md#proj-3-console-novo--piloto).

Um arquivo por milestone, com tipo, features e requisitos na tabela de campos e as seções objetivo, entregas, pronto quando e fora do escopo ([seções do milestone](../../../README.md#seções-do-milestone)). As dependências ficam no frontmatter.

| ID | Milestone |
|---|---|
| [MS-36](ms-36-go-live-da-clinica-piloto.md) | Go-live da clínica piloto |
| [MS-38](ms-38-prontidao-operacional-e-juridica.md) | Prontidão operacional e jurídica |
