---
id: MS-97
kind: milestone
title: DRE gerencial
status: proposed  # DEC-68
project: PROJ-5b
initiative: INI-5
depends_on:
  - MS-54
  - MS-56
  - MS-57
  - MS-96
blocked_by:
  - DEC-68  # iniciativa e plano da DRE
  - ACE-30  # precificação aceita, base do custo
  - ACE-31  # desenho da DRE gerencial
---

# MS-97 DRE gerencial

Milestone do projeto [PROJ-5b Pagamento e financeiro](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-FIN-10 |
| Requisitos | SYS-PAY-10, AT-35 |

## Descrição

Proposta ([ADR 0031](../../../../adr/0031-dre-gerencial.md), ACE-31; iniciativa e plano em DEC-68). Visão por mês com receita (plataforma mais lançamento manual), custo dos procedimentos (comparecimentos × custo da precificação), despesas fixas (lançamento manual) e marketing (gasto reportado pela Meta), com a procedência em cada linha; lançamentos em `income_statement_entries` no módulo `payments`, fora do release de configuração e auditados; `refunded_at` em `patient_charges`; cálculo síncrono na `api`, com leitura de `analytics` e `marketing` pelo `public.py`; tela `/finance/income-statement` sob `module.financial`, só para o `owner`. Sem conciliação bancária, contas a pagar, tool do agente, fila nem cron, e sem mudar os números de F-FIN-06. AT-35 passa. ID fora da dezena 5x, que esgotou no MS-59
