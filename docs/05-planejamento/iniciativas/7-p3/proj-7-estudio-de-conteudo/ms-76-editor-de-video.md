---
id: MS-76
kind: milestone
title: Editor de vídeo
status: proposed  # DEC-62
project: PROJ-7
initiative: INI-7
depends_on:
  - MS-72
  - MS-70
  - MS-74
soft_depends_on:
  - MS-73  # só a regra de corte em vídeo com avatar (cenário do AT-36)
blocked_by:
  - DEC-70  # origem da trilha sonora
  - ACE-32  # desenho e dados da edição de vídeo
  - JUR-31  # legenda no policy pack e rótulo de IA do vídeo editado
  - JUR-32  # provider de transcrição como fornecedor
  - JUR-33  # direitos autorais de música
  - VER-66  # itens não confirmados da edição
  - VAL-51  # edição de vídeo no worker-media
---

# MS-76 Editor de vídeo

Milestone do projeto [PROJ-7 Estúdio de conteúdo](README.md), iniciativa [P3](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-CNT-04, F-CNT-01, F-CNT-02 |
| Requisitos | SYS-CNT-10, SYS-CNT-11, AT-36 |

## Descrição

Edição de vídeo gerado e de vídeo próprio da biblioteca por plano de edição (`edit_plan` na revisão imutável): cortar, juntar, transição (corte seco, fade, dissolve), legenda automática editável e queimada, trilha com volume e ducking, exportação em 9:16, 1:1 e 16:9 com ponto focal, capa e kit de marca (marca d'água, cores e fontes). Job `video_edit`: etapa `transcribe` no `worker` (fila `content`); etapas `render` (uma por proporção) e `cover` com FFmpeg no `worker-media` (fila `content-render`); todas reaproveitadas por `input_hash`; prévia em baixa resolução, nunca publicável. `TranscriptionProvider` em `integrations` com fake; legenda passa pelo policy pack e pelo lint de PII. Trilha só com declaração de direitos, senão o render é recusado. Envio de áudio de trilha na biblioteca com declaração de direitos; chaves `content.video.*` e `content.brand.watermark` no release. Salvar o plano cria revisão e invalida a aprovação; prévia e exportação rodam sobre revisão salva; em vídeo com avatar, ordem das cenas fixa e corte só nos limites de cena. Publicação do vídeo editado pelo job `content_publish` do MS-74: a saída da proporção do destino e a capa (SYS-CNT-10). Tela `/marketing/content/[itemId]/edit`. Sem timeline livre, efeitos nem reenquadramento por IA ([ADR 0032](../../../../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32). Depois de VAL-51 e VER-66; origem da trilha em DEC-70; JUR-33; regra da legenda e do rótulo de IA (`ai_generated` herdado) no JUR-31
