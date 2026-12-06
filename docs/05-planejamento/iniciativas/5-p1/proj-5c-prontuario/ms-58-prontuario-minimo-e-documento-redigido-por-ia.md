---
id: MS-58
kind: milestone
title: Prontuário mínimo e documento redigido por IA
status: planned
project: PROJ-5c
initiative: INI-5
depends_on:
  - MS-46
blocked_by:
  - JUR-24  # regras legais do prontuário eletrônico
---

# MS-58 Prontuário mínimo e documento redigido por IA

Milestone do projeto [PROJ-5c Prontuário](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-DOC-05, F-DOC-06 |
| Requisitos | SYS-DOC-05, SYS-DOC-06, AT-25 |

## Descrição

DEC-38 e DEC-52, 10/11/2026, [ADR 0024](../../../../adr/0024-documentos-do-paciente-e-prontuario.md). Evolução clínica por atendimento (`clinical_notes`, adendos append-only), escrita só pelo usuário ligado ao profissional do agendamento, lida pelos profissionais vinculados e pelo `owner`; modelo `generated`, task `document-draft` com LLM e aprovação do profissional antes do envio; rascunho parado abre o item `patient_document` na fila de trabalho ([`work_items`](../../../../03-arquitetura/modelo-de-dados/crm.md#work_items), [ADR 0024](../../../../adr/0024-documentos-do-paciente-e-prontuario.md)). Regras legais em JUR-24, que bloqueia o milestone
