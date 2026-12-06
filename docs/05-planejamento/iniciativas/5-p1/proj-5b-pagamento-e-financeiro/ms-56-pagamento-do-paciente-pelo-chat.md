---
id: MS-56
kind: milestone
title: Pagamento do paciente pelo chat
status: planned
project: PROJ-5b
initiative: INI-5
depends_on:
  - MS-21
  - MS-42
blocked_by:
  - DEC-49  # taxa por transação (split)
  - DEC-53  # quem edita e publica `payments`
  - ACE-31  # `refunded_at` e estorno inteiro ou parcial
  - ACE-36  # billing-reconcile cobrindo as subcontas
  - ACE-43  # item e: IP fixo do worker
  - JUR-23  # responsabilidade e termos das subcontas
  - VER-56  # API do Asaas e subcontas
  - VER-74  # allowlist de IP do Asaas
  - VAL-42  # reserva aguardando pagamento
---

# MS-56 Pagamento do paciente pelo chat

Milestone do projeto [PROJ-5b Pagamento e financeiro](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-FIN-01, F-FIN-02, F-FIN-03, F-FIN-04, F-FIN-05, F-FIN-07 |
| Requisitos | SYS-PAY-01 a SYS-PAY-05, SYS-PAY-07 |

## Descrição

Subconta Asaas por clínica criada pela plataforma, cobrança por serviço na configuração (sem cobrança, sinal obrigatório, cobrança sem bloquear), tool do agente e ação da equipe que enviam o link, reserva aguardando pagamento com expiração, webhook e conciliação, estorno, verificação de pagamento pelo agente e confirmação manual de pagamento feito fora do link, pelo item `payment_verification` da fila de trabalho (proposta, [estados e enums](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#crm)) ([ADR 0022](../../../../adr/0022-asaas-como-provider-de-pagamentos.md); DEC-45, DEC-47, 10/11/2026). Depende de VER-56, VAL-42, JUR-23 e DEC-49. O desenho do estorno fecha a data do estorno (`refunded_at`) e se há estorno parcial, que a DRE gerencial lê (MS-97, ACE-31). Se o Asaas tiver allowlist de IP por chave, o `worker` sai por IP estático (Cloud NAT) (proposta, ACE-43 item e, VER-74). O `billing-reconcile` passa a cobrir as subcontas (proposta, ACE-36)

A função `SECURITY DEFINER` `resolve_payment_account`, que resolve o tenant no webhook da subconta a partir de `payment_accounts`, é criada aqui ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant); atribuído na revisão de 24/11/2026).
