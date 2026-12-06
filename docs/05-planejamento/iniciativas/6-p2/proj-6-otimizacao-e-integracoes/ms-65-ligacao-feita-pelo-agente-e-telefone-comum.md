---
id: MS-65
kind: milestone
title: Ligação feita pelo agente e telefone comum
status: proposed  # DEC-55
project: PROJ-6
initiative: INI-6
depends_on:
  - MS-59
blocked_by:
  - DEC-55  # iniciativa e escopo das ligações
  - ACE-28  # tabela call_permissions proposta
  - JUR-29  # base legal da ligação feita pelo agente
  - VER-62  # só a parte de telefone comum (PSTN), sob demanda
  - VAL-47  # SIP de saída e limites da Meta
---

# MS-65 Ligação feita pelo agente e telefone comum

Milestone do projeto [PROJ-6 Otimização e integrações](README.md), iniciativa [P2](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-IAG-17 |
| Requisitos | SYS-VOZ-10, AT-29 |

## Descrição

Proposta (DEC-55, [ADR 0027](../../../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)); planejado no PROJ-6, não sob demanda. `call_permissions` com pedido por template e por callback; job `outbound_call` com checagem no instante; suspensão depois de 2 não atendidas; telefone comum por SIP de operadora (VER-62) é a única parte sob demanda: só com cliente pedindo ([escopo e fases](../../../../00-visao/escopo-e-fases.md#p2-otimização-limitada-roadmap-proj-6--prd-m5), 21/11/2026)
