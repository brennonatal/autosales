---
id: MS-52
kind: milestone
title: Aprovação e BudgetGuard
status: planned
project: PROJ-5a
initiative: INI-5
depends_on:
  - MS-50
blocked_by:
  - DEC-42  # critérios de promoção da autonomia
  - JUR-07  # quem aprova material publicitário
---

# MS-52 Aprovação e BudgetGuard

Milestone do projeto [PROJ-5a Campanhas Meta](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-MKT-03, F-MKT-07 |
| Requisitos | SYS-MKT-05, SYS-MKT-07, AT-11, AT-12, AT-13 |

## Descrição

Snapshot imutável aprovado com hash, invalidação por edição material, teto por campanha e conta, kill switch, ledger; métricas `ads_approval_expired_total` e `ads_cap_threshold_reached_total`, a segunda usada pelo alerta "Gasto de anúncios" do MS-54 ([Métricas](../../../../04-infra/observabilidade.md#métricas); atribuído na revisão de 24/11/2026). O alvo `marketing` da tabela `kill_switches` do MS-10 entra aqui, no escopo `tenant`, com a lógica do BudgetGuard. O escopo `campaign`, com a coluna `kill_switches.campaign_id` e a FK composta, nasce no [MS-53](ms-53-executor-de-campanhas-meta.md), dono da tabela `campaigns` ([convenção](../../../../03-arquitetura/modelo-de-dados.md#convenções-deste-schema); decidido em 25/11/2026).
