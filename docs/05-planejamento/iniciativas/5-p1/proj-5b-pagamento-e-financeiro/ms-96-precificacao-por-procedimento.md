---
id: MS-96
kind: milestone
title: Precificação por procedimento
status: proposed  # DEC-67
project: PROJ-5b
initiative: INI-5
depends_on:
  - MS-56
blocked_by:
  - DEC-67  # iniciativa e plano da precificação
  - ACE-30  # desenho da precificação
---

# MS-96 Precificação por procedimento

Milestone do projeto [PROJ-5b Pagamento e financeiro](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-FIN-09 |
| Requisitos | SYS-PAY-09, AT-34 |

## Descrição

Proposta ([ADR 0030](../../../../adr/0030-precificacao-por-procedimento.md), ACE-30; iniciativa e plano em DEC-67). Parâmetros de custo por serviço (`service_costs`) e padrões da clínica (`pricing_defaults`) no módulo `payments`, fora do release de configuração e auditados; cálculo síncrono na `api` de custo, margem atual e preço sugerido pela margem alvo, com preço e duração lidos da configuração publicada; tela `/finance/pricing` sob `module.financial`, com atalho para editar o preço no rascunho. Sem tool do agente, fila, cron nem lançamento em F-FIN-06. AT-34 passa. ID fora da dezena 5x, que esgotou no MS-59
