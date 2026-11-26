# 0032. Edição de vídeo por plano de edição, renderizada com FFmpeg

- **Status:** Proposta (desenho e dados em ACE-32; origem da trilha em DEC-70)
- **Data:** 11/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0008](0008-filas-outbox-cloud-tasks.md), [0012](0012-provider-de-llm.md), [0019](0019-retencao-e-dados-sensiveis.md), [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [0029](0029-geracao-de-midia-por-api-de-fornecedor.md), PRD seção 3.14

## Contexto

- Pedido do dono (11/11/2026): "Edição de vídeo (amplia F-CNT-04): cortar, juntar, transições, legendar automaticamente, pôr trilha, exportar em 9:16, 1:1 e 16:9, aplicar capa e o kit de marca."
- O que o plano já tem para vídeo, tudo no P3 (PROJ-7) e como proposta:
  - a [0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) deixou "editor de vídeo livre na tela" fora do P3: o usuário edita roteiro, legenda e ordem das cenas, e o resto é nova geração;
  - a [0029](0029-geracao-de-midia-por-api-de-fornecedor.md) item 5 prevê montagem nossa com FFmpeg (junção de cenas, legenda, normalização de áudio e exportação) no `worker-media`, pela fila `content-render`;
  - `generation_jobs` e `generation_steps` com reaproveitamento de etapa por `input_hash`; revisão imutável com hash em `content_item_revisions`; kit de marca em `content.brand`; biblioteca em `content_assets`, que já aceita `media_type = audio`.
- O que falta:
  - vídeo próprio da biblioteca (F-CNT-01) não tem como ser cortado, legendado nem exportado em outra proporção;
  - não há transição, trilha, capa nem marca d'água;
  - a montagem da 0029 sai em um formato só.
- Restrições que valem aqui:
  - efeito externo só pelo `worker`; outbox no Postgres com Cloud Tasks ([0008](0008-filas-outbox-cloud-tasks.md));
  - a aprovação vale para a revisão exata, e edição material invalida (SYS-CNT-06);
  - texto publicado passa pelo policy pack do conselho e pelo lint de PII (SYS-CNT-03);
  - imagem e voz de paciente não entram na biblioteca; pessoa identificável só da equipe, com consentimento ([0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) item 5);
  - música em vídeo comercial exige direito de uso, e a biblioteca de música da Meta não cobre publicação comercial por API (a confirmar no JUR-33).

## Decisão

1. **Escopo: oito operações fechadas, sobre vídeo gerado e vídeo próprio.** A edição vale para vídeo gerado (F-CNT-04, F-CNT-05) e para vídeo da biblioteca (F-CNT-01). F-CNT-04 é ampliada e passa a se chamar "Gerar e editar vídeo curto". As operações:
   - **cortar:** início e fim de cada clipe;
   - **juntar:** clipes em ordem;
   - **transições:** entre clipes, de uma lista curta (corte seco, fade, dissolve);
   - **legendar automaticamente:** legenda gerada e editável (item 4);
   - **pôr trilha:** trilha sonora com volume e redução automática sob a fala, o ducking (item 5);
   - **exportar em 9:16, 1:1 e 16:9** (item 6);
   - **aplicar capa** (item 7);
   - **aplicar o kit de marca:** logo como marca d'água, cores e fontes na legenda e na capa. As fontes saem de uma lista fechada de fontes de licença aberta, embutidas na imagem do `worker-media`; fonte enviada pela clínica fica fora por ora (a fechar no ACE-32).

   Fora do escopo: timeline livre com várias faixas, efeitos, filtros de rosto ou de corpo, keyframes, edição colaborativa em tempo real e reenquadramento automático por IA.
2. **Plano de edição declarativo.** A edição é um documento JSON versionado, `edit_plan` (coluna nova), gravado na revisão imutável do item (`content_item_revisions`). Ele guarda:
   - clipes: asset, ponto de entrada e de saída;
   - transições entre clipes;
   - legenda: segmentos com tempo e texto, e o estilo;
   - trilha: asset, volume e ducking;
   - saídas: proporções e ponto focal por clipe;
   - capa: quadro do vídeo ou imagem da biblioteca, com título opcional.

   O kit de marca não fica no plano: vem do release publicado no momento em que a revisão foi criada (`content.brand`), fixado em `content_item_revisions.config_release_id`. Kit novo só vale em revisão nova. O navegador só edita o plano e não renderiza o arquivo final. Não há editor de vídeo no cliente como fonte de verdade.
3. **Render no `worker-media`, com FFmpeg, pela fila `content-render`** ([0029](0029-geracao-de-midia-por-api-de-fornecedor.md) item 5). A `api` grava o plano e enfileira; não renderiza.
   - Salvar o plano grava revisão nova e invalida a aprovação (item 8). Não cria job.
   - Pedir prévia ou exportar cria um `generation_jobs` `video_edit` que aponta para uma revisão já salva. Não cria revisão. Antes de criar o job, a `api` checa a duração máxima e o teto diário (item 10).
   - A etapa `transcribe` roda no `worker`, pela fila `content` (handler `/tasks/content-transcribe`); `render` e `cover` rodam no `worker-media`, pela `content-render`. O `worker-media` não chama provider externo.
   - `generation_jobs.kind` ganha `video_edit` (novo), com `revision_id` → `content_item_revisions` e `preview bool` (colunas novas), em vez de guardar a revisão e a marca de prévia no `request jsonb`.
   - `generation_steps.step` ganha `transcribe`, `render` e `cover` (novos). Há um `render` por proporção, separados por `seq`.
   - Etapa pronta com o mesmo `input_hash` é reaproveitada: mudar só a legenda não refaz a transcrição; pedir mais uma proporção só renderiza essa. O kit de marca do release da revisão entra no `input_hash` de `render` e de `cover`.
   - Prévia: render em baixa resolução pela mesma fila, marcado como prévia e nunca publicável.
4. **Legenda automática é texto publicado.**
   - Vídeo gerado a partir de roteiro: a legenda sai do roteiro aprovado, sem transcrição.
   - Vídeo enviado ou com fala gravada: transcrição pela interface `TranscriptionProvider` (nova) em `integrations`, com fake para teste, chamada só pelo `worker`. `LLMProvider.transcribe` atende a conversa, que só precisa do texto corrido; a legenda precisa de segmentos com marcação de tempo por palavra, por isso a interface separada. O roteamento por capacidade (VAL-14, [0012](0012-provider-de-llm.md)) e o provider podem ser os mesmos. Provider em VER-66.
   - O texto é editável e passa pelo policy pack do conselho e pelo lint de PII, como qualquer texto (SYS-CNT-03).
   - A legenda é queimada no vídeo (burn-in). Arquivo de legenda separado (SRT) fica fora por ora.
5. **Trilha sonora só com direito de uso comprovado** (SYS-CNT-11).
   - Fontes aceitas: áudio enviado pela clínica na biblioteca, com declaração de direitos (`content_assets`, `media_type = audio`); ou, se o DEC-70 aprovar, trilha de um catálogo licenciado pela plataforma.
   - Recomendação do DEC-70: lançar só com áudio da clínica; catálogo próprio depois do parecer JUR-33.
   - Sem áudio de terceiros "da moda" e sem a biblioteca de música da Meta.
   - Sem declaração de direitos, o render é recusado.
6. **Exportação em três proporções.** 9:16 (Reels e Stories), 1:1 (feed) e 16:9 (paisagem).
   - Corte central, com ponto focal ajustável por clipe. Sem barras por padrão.
   - Cada saída vira um `content_assets` derivado, com `origin = edited` (valor novo) e `derived_from_asset_ids` (coluna nova, lista sem FK, imutável, com `gin`). Todo asset citado no `edit_plan` entra também em `asset_ids` da revisão, para que a busca por asset na revogação de imagem ache os clipes, a trilha e a capa. Prévia e intermediário também são `content_assets`; o lifecycle apaga só o arquivo e a linha passa a `expired`. `origin = generated` não serve para vídeo próprio só editado.
   - `ai_generated` é herdado: verdadeiro se qualquer insumo for gerado por IA.
   - Resolução e bitrate dentro do que a Meta aceita por formato (VER-65, VER-66).
   - Cada saída referencia o job que a gerou (`generation_job_id`), e o job aponta a revisão por FK (`generation_jobs.revision_id`). O job `content_publish` só publica saída de exportação concluída da revisão aprovada. Por isso a aprovação só é aceita depois do export concluído das proporções dos destinos.
   - Proporção por destino: 9:16 para `instagram_reel` e `instagram_story`; 1:1 para `instagram_feed`. A proporção de `facebook_page` e o destino da 16:9 (Página ou só download) fecham no ACE-32, depois do VER-66. Sem a saída da proporção do destino, não publica.
   - Cada saída pode ser baixada por URL assinada.
7. **Capa.** Quadro escolhido do vídeo ou imagem da biblioteca, inclusive gerada por F-CNT-03, com título opcional nas fontes e cores do kit. A capa faz parte da revisão e do hash aprovado. Se a API da Meta aceita capa de Reels: VER-66.
8. **Aprovação e proteção da pessoa retratada.**
   - Toda mudança no plano de edição cria revisão nova e invalida a aprovação (SYS-CNT-06).
   - Vídeo com avatar editado pede de novo o aceite da pessoa retratada.
   - Editar não muda a fala do avatar. Em vídeo com avatar, a ordem das cenas com fala é fixa e o corte só é permitido nos limites de cena (remover cena inteira das pontas); reordenar cenas ou cortar dentro da fala é bloqueado por código (R-33).
9. **LGPD e segurança.**
   - Vídeo próprio segue a regra da biblioteca: sem imagem nem voz de paciente; pessoa identificável só da equipe, com consentimento.
   - O áudio enviado à transcrição pode ter voz da equipe. Não leva dado de paciente, e o provider precisa estar coberto por DPA (VER-66, JUR-32). Preferência por serviço do Google, que não cria subprocessador novo.
   - Prévias e arquivos intermediários ficam no bucket `autosales-{env}-assets`, com regra de lifecycle própria (nova).
10. **Limites, custo e configuração.**
    - Duração máxima do vídeo editado pelo entitlement `limit.content_video_max_seconds` (novo; proposta: 90 s), checada pela `api` no pedido de prévia ou de exportação. O plano acima do limite pode ser salvo, mas não renderiza.
    - Transcrição e render medidos em `usage_records`, com `transcribed_seconds` e `rendered_video_seconds` (novos), e somados no teto diário `content.daily_generation_cost_cap_micros`.
    - A edição não consome `quota.generated_video_seconds_month`. Franquia própria de render ou de transcrição, se houver, é chave nova e decisão do DEC-65.
    - Chaves novas no release: `content.video.default_aspect_ratios` (lista, padrão `["9:16"]`) e `content.video.captions` (`{enabled, style}`). `content.brand` ganha `watermark` (`{enabled, position}`).
11. **UX: editor simples, dentro da tela do item.** Rota proposta `/marketing/content/[itemId]/edit`, como etapa de `/marketing/content/[itemId]`. Lista de clipes arrastável, corte por alças, transição entre clipes, legenda como lista de falas editável, seletor de trilha, proporções com prévia e ponto focal, e capa. Acessível por teclado. Não é uma timeline profissional.
12. **Entrega.** Milestone novo MS-76 "Editor de vídeo" no PROJ-7, depois de MS-72 (geração e montagem), de MS-70 (biblioteca e kit de marca) e de MS-74 (revisões e aprovação). A regra de avatar do item 8 depende do MS-73. Requisitos SYS-CNT-10 e SYS-CNT-11; teste de aceite AT-36. Antes de construir: validação técnica VAL-51.

Esta ADR revê em parte o item "Editor de vídeo livre na tela" de "Fora do P3" da [0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md#fora-do-p3): a edição limitada às oito operações do item 1 entra no P3; o editor livre continua fora. A montagem da [0029](0029-geracao-de-midia-por-api-de-fornecedor.md) item 5 não muda: a edição usa o mesmo FFmpeg, o mesmo deploy e a mesma fila.

Requisitos em PRD 3.14, features em [Catálogo › Conteúdo](../02-requisitos/catalogo-de-features/marketing-e-conteudo.md#conteúdo-cnt), tabelas em [Modelo de dados](../03-arquitetura/modelo-de-dados/marketing.md#conteúdo-p3-proposta), chaves em [Configurações › Conteúdo](../03-arquitetura/configuracoes/catalogo-marketing-e-conteudo.md#conteúdo-content-p3), telas em [UX e interface](../03-arquitetura/ux-e-interface/mapa-de-rotas.md), milestones em [PROJ-7](../05-planejamento/iniciativas/7-p3/proj-7-estudio-de-conteudo/README.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Editor de timeline completo no navegador (ffmpeg.wasm ou WebCodecs) como fonte de verdade | O arquivo publicado sairia da máquina do usuário: resultado varia por navegador e aparelho, não é reproduzível e não fecha com a aprovação por hash. Pesado em celular. O navegador fica só com a edição do plano e a prévia |
| API de edição de terceiro (serviço de render em nuvem) | Mais um subprocessador recebendo vídeo com rosto e voz da equipe, mais contrato e DPA. O FFmpeg já está no `worker-media` pela [0029](0029-geracao-de-midia-por-api-de-fornecedor.md) |
| Deixar a clínica editar fora (CapCut, por exemplo) e só enviar o arquivo | Continua possível, pela biblioteca. Mas não resolve vídeo gerado, perde o kit de marca, a checagem da legenda pelo conselho e a prova de direito da trilha, e tira a clínica do fluxo |
| Reenquadramento automático por IA para as três proporções | Custo e fornecedor novos, e erro difícil de prever em rosto. Corte central com ponto focal ajustável resolve vídeo curto |
| Trilha da biblioteca de música da Meta ou áudio "da moda" | A licença não cobre uso comercial por API. Risco de o post cair ou de a conta ser restringida (R-38, JUR-33) |
| Render dentro da `api`, com espera | Render leva de segundos a minutos e usa CPU e memória. Quebra a regra do `worker` e perde idempotência |
| Guardar só o arquivo final, sem plano de edição | Qualquer ajuste refaz tudo, não dá para reaproveitar etapa e a revisão não explica o que foi aprovado |

## Consequências

**Positivas**
- A clínica fecha o vídeo dentro da plataforma, inclusive o que ela mesma gravou.
- Nenhum mecanismo novo de execução: mesma fila, mesmo deploy, mesmo FFmpeg e mesmas tabelas de job da [0029](0029-geracao-de-midia-por-api-de-fornecedor.md).
- O plano de edição entra no hash da revisão: o que foi aprovado é exatamente o que é renderizado e publicado.
- Render reproduzível e barato de refazer: só a etapa que mudou roda de novo.
- Legenda e capa passam pelos mesmos controles de texto do resto do estúdio.

**Negativas**
- Mais carga no `worker-media`: três proporções e prévias multiplicam o tempo de render (VAL-51).
- Um provider a mais, o de transcrição, com DPA e custo por segundo (VER-66).
- Trilha sem direito derruba o post ou restringe a conta da clínica; legenda automática errada publica texto que o conselho barra (R-38).
- O editor é limitado de propósito: quem quer efeito ou timeline livre continua editando fora.
- Cada edição de vídeo com avatar pede novo aceite da pessoa retratada, o que atrasa a publicação.
- Mais uma tela complexa para manter acessível.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Desenho e dados da edição de vídeo: `edit_plan`, valores novos de `kind`, `step` e `origin`, chaves de configuração e rota; lista fechada de fontes do kit de marca no render; proporção de `facebook_page` e destino da 16:9 (ACE-32).
- [ ] Origem da trilha sonora: só áudio da clínica com declaração de direitos, ou também catálogo licenciado pela plataforma (DEC-70).
- [ ] Direitos autorais de música em vídeo comercial publicado em Instagram e Facebook: licença de sincronização, ECAD, biblioteca de música da Meta e responsabilidade por declaração falsa da clínica (JUR-33).
- [ ] Provider de transcrição em pt-BR com marcação de tempo por palavra, preço e cobertura do Cloud DPA; capa de Reels, proporções e durações aceitas pela API de publicação da Meta, e como ela trata áudio embutido em vídeo publicado por API, junto do VER-65 (VER-66).
- [ ] Render nas três proporções, transições, legenda queimada e trilha com ducking no `worker-media`; tempo e memória por minuto de vídeo; prévia em baixa resolução; qualidade da transcrição pt-BR com termos de estética, junto do VAL-50 (VAL-51).
