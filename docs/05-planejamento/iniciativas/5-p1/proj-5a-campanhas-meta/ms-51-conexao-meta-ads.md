---
id: MS-51
kind: milestone
title: Conexão Meta Ads
status: planned
project: PROJ-5a
initiative: INI-5
depends_on:
  - MS-08
blocked_by:
  - VER-47  # permissões de Marketing API aprovadas
  - VAL-35  # requisitos vigentes da Marketing API
---

# MS-51 Conexão Meta Ads

Milestone do projeto [PROJ-5a Campanhas Meta](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-MKT-01 |
| Requisitos | SYS-MKT-04 |

## Descrição

OAuth Meta por tenant, conta de anúncio do cliente, credencial cifrada, revogação; métrica `ad_account_disconnected` ([Métricas](../../../../04-infra/observabilidade.md#métricas); atribuído na revisão de 24/11/2026). A conexão vem com um fake da Marketing API, que grava as chamadas e devolve respostas de fixtures, para local e testes ([Rodar localmente](../../../../04-infra/monorepo.md#rodar-localmente)). Os milestones seguintes do PROJ-5a que chamam a Marketing API (o adapter do MS-53 e o sync do MS-54) acrescentam ao mesmo fake as operações que entregam (atribuído na revisão de 24/11/2026).

A coluna `ad_account_connection_id` de `work_items`, com FK composta, e o CHECK `num_nonnulls` das colunas de conexão refeito com ela entram aqui ([ordem de criação](../../../../03-arquitetura/modelo-de-dados/crm.md#work_items); decidido em 25/11/2026).
