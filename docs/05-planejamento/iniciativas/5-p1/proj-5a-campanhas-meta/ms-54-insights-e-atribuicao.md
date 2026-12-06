---
id: MS-54
kind: milestone
title: Insights e atribuição
status: planned
project: PROJ-5a
initiative: INI-5
depends_on:
  - MS-51
  - MS-22
  - MS-53  # campaign_metric_snapshots aponta para campaigns
blocked_by:
  - DEC-41  # tracking Click-to-WhatsApp e janela de atribuição
  - ACE-31  # alcance e grão do gasto sincronizado
  - VER-47  # permissões de Marketing API aprovadas
  - VAL-36  # intervalo de reconciliação do gasto
---

# MS-54 Insights e atribuição

Milestone do projeto [PROJ-5a Campanhas Meta](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-MKT-02, F-MKT-04, F-MKT-09 |
| Requisitos | SYS-MKT-08, SYS-MKT-09, AT-17 |

## Descrição

Sync de gasto e métricas com timestamp, `stale` e `unknown` explícitos, atribuição interna separada da reportada. O desenho fecha o snapshot diário de gasto e se o sync cobre a conta de anúncio inteira, que a DRE gerencial lê (MS-97, ACE-31). Substitui `meta-ads-sync` e `meta-ads-analyze` da v0, cuja tela de tráfego é placeholder sem rotina nem token. O sync roda pelo cron `ads-sync`, com uma task por clínica com conta de anúncio conectada, na fila `marketing` ([Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler); fan-out proposto no ACE-34, que trava o MS-06) (atribuído na revisão de 24/11/2026). Métrica `ads_spend_sync_lag_s` e alerta "Gasto de anúncios" ([Alertas](../../../../04-infra/observabilidade.md#alertas)); as outras métricas do grupo Marketing vêm do MS-51, do MS-52 e do MS-53 ([cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade); atribuído na revisão de 24/11/2026). Escreve o runbook R5, campanha excedendo limiar ou métricas defasadas (item 5 do [PRD 12.3](../../../../02-requisitos/system-prd/12-operacao-e-observabilidade.md#123-manual-runbooks-indispensáveis)), em `docs/runbooks/`, ligado ao alerta "Gasto de anúncios" ([Runbooks](../../../../04-infra/observabilidade.md#runbooks)); a pausa pelo adapter vem do MS-53 e o teto, do MS-52 (atribuído na revisão de 24/11/2026).
