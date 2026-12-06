---
id: PROJ-2
kind: project
title: Agenda + CRM
status: planned
initiative: INI-2
milestones:
  - MS-20
  - MS-21
  - MS-22
  - MS-23
  - MS-24
depends_on:
  - PROJ-1  # exceto o MS-20, que depende do MS-06, do MS-08 e do MS-10 (frontmatter) e começa durante o PROJ-1, depois do MS-10 (vídeo da verificação do Google, VER-17)
  - MS-02  # domínio de staging do app OAuth Google
blocked_by: []
---

# PROJ-2 Agenda + CRM

Iniciativa: [P0 técnico](../README.md).

Parte de [Planejamento](../../../README.md), que traz a hierarquia, as [convenções](../../../README.md#convenções) (ID, tipo, features, requisitos, dependências) e a [cobertura do PRD](../../../README.md#cobertura-do-prd). Sequência e estimativas em [roadmap.md](../../../roadmap.md).

Um arquivo por milestone, com tipo, features e requisitos na tabela de campos, as dependências no frontmatter e as seções objetivo, entregas, pronto quando e fora do escopo ([seções do milestone](../../../README.md#seções-do-milestone)).

| ID | Milestone |
|---|---|
| [MS-20](ms-20-google-calendar-provider.md) | Google Calendar provider |
| [MS-21](ms-21-scheduling-engine.md) | Scheduling engine |
| [MS-22](ms-22-crm-completo.md) | CRM completo |
| [MS-23](ms-23-automacoes-de-mensagens.md) | Automações de mensagens |
| [MS-24](ms-24-comparecimento-e-metricas.md) | Comparecimento e métricas |

MS-25 (Meta CAPI) e MS-26 (lembrete de consulta) foram para o [PROJ-4b](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/README.md) (DEC-13, DEC-17, 10/11/2026).
