---
id: PROJ-4b
kind: project
title: Recursos de lançamento
status: planned
initiative: INI-4
milestones:
  - MS-44
  - MS-45
  - MS-46
  - MS-47
  - MS-25
  - MS-26
  - MS-39
depends_on:
  - PROJ-3a
  - PROJ-3b
blocked_by: []
resolves:
  - VAL-54  # (b) tetos do claim_due_jobs com lembrete, reativação e aniversário em rajada
---

# PROJ-4b Recursos de lançamento

Iniciativa: [P0 lançamento](../README.md). Projetos do grupo PROJ-4: [PROJ-4a Self-service](../proj-4a-self-service/README.md) e PROJ-4b Recursos de lançamento (este).

Parte de [Planejamento](../../../README.md), que traz a hierarquia, as [convenções](../../../README.md#convenções) (ID, tipo, features, requisitos, dependências) e a [cobertura do PRD](../../../README.md#cobertura-do-prd). Sequência e estimativas em [roadmap.md](../../../roadmap.md).

Recursos que entram até o lançamento público, em paralelo com o PROJ-4a Self-service. O critério de pronto do PROJ-4 é um só e está no [roadmap](../../../roadmap.md).

Um arquivo por milestone, com tipo, features e requisitos na tabela de campos e as seções objetivo, entregas, pronto quando e fora do escopo ([seções do milestone](../../../README.md#seções-do-milestone)). As dependências ficam no frontmatter.

| ID | Milestone |
|---|---|
| [MS-44](ms-44-recursos-da-v0-no-p0-lancamento.md) | Recursos da v0 no P0 lançamento |
| [MS-45](ms-45-termo-de-consentimento-do-procedimento.md) | Termo de consentimento do procedimento |
| [MS-46](ms-46-documentos-do-paciente.md) | Documentos do paciente |
| [MS-47](ms-47-nota-de-voz-e-vozes-prontas.md) | Nota de voz e vozes prontas |
| [MS-25](ms-25-meta-capi.md) | Meta CAPI |
| [MS-26](ms-26-lembrete-de-consulta-ao-paciente.md) | Lembrete de consulta ao paciente |
| [MS-39](ms-39-recursos-da-v0-fora-do-prd.md) | Recursos da v0 fora do PRD |

## Critério de pronto sem milestone

A medição (b) da [VAL-54](../../../../pendencias/validacoes.md), tetos do `claim_due_jobs` recalculados com lembrete (MS-26), reativação (MS-39) e aniversário (MS-44) de várias clínicas em rajada, fica no projeto, sem milestone, porque pede os três envios juntos (decidido em 25/11/2026). Roda depois desses três milestones e faz parte do critério de pronto do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público).

A aprovação pela Meta do template com cabeçalho de documento da finalidade `post_care_document` é dependência externa do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público) ("template com documento aprovado pela Meta"; formato e limites na VER-59). A submissão é pedido a terceiro: fica no projeto, sem milestone. Quem espera a resposta é o [MS-46](ms-46-documentos-do-paciente.md), para demonstrar em staging o envio com a janela fechada. Quem submete é cada clínica, pela tela de Templates (F-CFG-12), e, em staging, a engenharia, para o número de teste.
