---
id: MS-53
kind: milestone
title: Executor de campanhas Meta
status: planned
project: PROJ-5a
initiative: INI-5
depends_on:
  - MS-51
  - MS-52
blocked_by:
  - JUR-19  # dados enviados à plataforma de anúncio
  - VER-47  # permissões de Marketing API aprovadas
---

# MS-53 Executor de campanhas Meta

Milestone do projeto [PROJ-5a Campanhas Meta](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-MKT-08 |
| Requisitos | SYS-MKT-06 |

## Descrição

Adapter tipado `create_paused`, `activate`, `pause`, idempotente, `provider_rejected`; métrica `ads_publish_failure_total` ([Métricas](../../../../04-infra/observabilidade.md#métricas); atribuído na revisão de 24/11/2026).

A tabela `campaigns` nasce aqui. Por isso o kill switch por campanha também: este milestone cria, na tabela `kill_switches` do MS-10, a coluna `kill_switches.campaign_id` → `campaigns` com a FK composta (`NOT VALID` e `VALIDATE`), o escopo `campaign` no CHECK e o CHECK "`campaign` exige `campaign_id`". O alvo `marketing` no escopo `tenant` vem do [MS-52](ms-52-aprovacao-e-budgetguard.md) ([convenção](../../../../03-arquitetura/modelo-de-dados.md#convenções-deste-schema); decidido em 25/11/2026).
