---
id: MS-74
kind: milestone
title: Posts orgânicos
status: proposed  # DEC-62
project: PROJ-7
initiative: INI-7
depends_on:
  - MS-51
  - MS-52
  - MS-70
  - MS-73  # aceite da pessoa retratada em post com avatar (AT-31)
blocked_by:
  - DEC-66  # autonomia e cadência dos posts
  - JUR-31  # publicidade com conteúdo gerado por IA
  - VER-65  # permissões de publicação orgânica na Meta
---

# MS-74 Posts orgânicos

Milestone do projeto [PROJ-7 Estúdio de conteúdo](README.md), iniciativa [P3](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-CNT-06, F-CNT-07, F-CNT-08, F-CNT-09 |
| Requisitos | SYS-CNT-06 a SYS-CNT-09, AT-31 |

## Descrição

Conexão de Instagram e Página por OAuth da clínica (`social_account_connections`), `SocialPublisher`; itens, revisões imutáveis e aprovação por hash (`content_items`, `content_item_revisions`, `content_approvals`), com aceite da pessoa retratada quando há avatar; calendário; publicação na hora ou agendada (`content_publications`, job `content_publish`); rótulo de IA; sync de métricas de post. A publicação de vídeo editado fica no MS-76. Depende de VER-65 e JUR-31. O sync de métricas de post roda pelo cron `content-insights-sync`, com uma task por clínica com Instagram ou Página conectados, na fila `content` ([Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler); fan-out proposto no ACE-34, que trava o MS-06) (atribuído na revisão de 24/11/2026)
