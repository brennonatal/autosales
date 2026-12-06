---
id: MS-57
kind: milestone
title: Gestão financeira e nota fiscal
status: planned
project: PROJ-5b
initiative: INI-5
depends_on:
  - MS-56
blocked_by:
  - DEC-50  # plano de module.financial e invoicing
  - ACE-31  # estorno contado pelo mês de refunded_at
  - JUR-23  # responsabilidade fiscal da NFS-e
  - VER-57  # NFS-e ao paciente pela subconta da clínica
---

# MS-57 Gestão financeira e nota fiscal

Milestone do projeto [PROJ-5b Pagamento e financeiro](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-FIN-06, F-FIN-08 |
| Requisitos | SYS-PAY-06, SYS-PAY-08 |

## Descrição

Recebimentos, a receber, estornos e saldo da subconta, por serviço e profissional, só do que passa pela plataforma ([ADR 0025](../../../../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)), liberados por plano (DEC-50). NFS-e ao paciente pela subconta da clínica (VER-57, JUR-23). Estornos contam pelo mês de `refunded_at` (proposta), mesma regra que a DRE gerencial lê (MS-97, ACE-31)
