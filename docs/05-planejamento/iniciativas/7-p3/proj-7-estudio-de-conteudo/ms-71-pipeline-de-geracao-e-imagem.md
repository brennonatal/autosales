---
id: MS-71
kind: milestone
title: Pipeline de geração e imagem
status: proposed  # DEC-62
project: PROJ-7
initiative: INI-7
depends_on:
  - MS-70
  - MS-08
  - MS-42
blocked_by:
  - DEC-63  # fornecedor de geração por mídia
  - JUR-31  # publicidade com conteúdo gerado por IA
  - JUR-32  # fornecedores de geração de mídia
  - VER-64  # itens não confirmados dos fornecedores
  - VAL-49  # piloto de geração de mídia
---

# MS-71 Pipeline de geração e imagem

Milestone do projeto [PROJ-7 Estúdio de conteúdo](README.md), iniciativa [P3](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-CNT-03, F-CNT-09 |
| Requisitos | SYS-CNT-03, SYS-CNT-04, SYS-CNT-09, AT-32 |

## Descrição

`MediaGenerationProvider` em `integrations` com fake; `generation_jobs`, `generation_steps`, `generation_attempts`; fila `content`; webhook `/webhooks/media/{provider}` e consulta de status; cópia do resultado para o storage próprio; lint de PII e policy pack antes de gerar; teto diário de custo e medição de uso. Geração de imagem com mídia própria como referência. Fornecedor em DEC-63, depois de VAL-49 e VER-64; JUR-32
