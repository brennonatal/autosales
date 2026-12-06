---
id: MS-72
kind: milestone
title: Vídeo curto e montagem
status: proposed  # DEC-62
project: PROJ-7
initiative: INI-7
depends_on:
  - MS-71
blocked_by:
  - DEC-63  # fornecedor de geração por mídia
  - JUR-31  # publicidade com conteúdo gerado por IA
  - JUR-32  # fornecedor de cena de vídeo
  - VER-64  # itens não confirmados dos fornecedores
  - VAL-49  # piloto de geração de mídia
  - VAL-50  # montagem com FFmpeg no worker-media
---

# MS-72 Vídeo curto e montagem

Milestone do projeto [PROJ-7 Estúdio de conteúdo](README.md), iniciativa [P3](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-CNT-04 |
| Requisitos | SYS-CNT-03, SYS-CNT-04 |

## Descrição

Roteiro aprovado, cenas geradas, montagem com FFmpeg (junção, legenda, áudio, exportação) no deploy `worker-media`; refazer só a etapa que falhou. A edição (corte, transição, trilha, proporções, capa, kit de marca) fica no MS-76. Tamanho em VAL-50
