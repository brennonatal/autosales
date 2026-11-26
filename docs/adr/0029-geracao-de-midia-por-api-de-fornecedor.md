# 0029. Geração de imagem, vídeo e avatar por API de fornecedor, atrás de adapter

- **Status:** Proposta (fornecedor por tipo de mídia em DEC-63, depois do piloto VAL-49)
- **Data:** 11/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0008](0008-filas-outbox-cloud-tasks.md), [0011](0011-segredos-kms-e-secret-manager.md), [0019](0019-retencao-e-dados-sensiveis.md), [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [0032](0032-edicao-de-video-por-plano-de-edicao.md)

## Contexto

- A [0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) põe geração de imagem, de vídeo e de avatar do profissional no P3. Falta decidir onde a inferência roda e como o produto fica independente do fornecedor.
- Pesquisa do dono sobre avatar realista (11/11/2026, fontes no fim). Premissa: vários usuários, geração assíncrona de vídeos curtos, prioridade para semelhança do rosto, voz em português e naturalidade. Ela compara duas arquiteturas:
  - **1. Produto próprio e API de geração.** O fornecedor roda o modelo; o nosso backend cuida de fila, storage, montagem e revisão.
  - **2. Produto próprio e inferência self-hosted.** Voz por Qwen3-TTS (código e pesos Apache 2.0, português suportado) e boca por MuseTalk 1.5 (código MIT) em GPU própria, sobre um vídeo-base gravado pela pessoa.
- Achados da pesquisa:
  - **HeyGen:** criação de Digital Twin a partir de vídeo e geração assíncrona documentadas na API. Guardar os IDs de pessoa e de avatar e escolher um motor listado em `supported_api_engines`.
  - **Higgsfield:** plataforma e modelos seguem fechados. "Open Higgsfield" é o console de API; o SDK Python (Apache 2.0) e o estúdio de código público só chamam a API hospedada. APIs de imagem e de vídeo confirmadas; o contrato REST do Intone (avatar falante) não foi verificado. Soul ID serve de referência de identidade em imagem e não resolve a fala.
  - **Termos da API do Higgsfield (02/09/2026):** exigem funcionalidade própria e restringem revenda ou serviço de geração parecido sem consentimento escrito (§4); a assinatura do site não cobre API (§1.2); opt-out de treino processado em até dez dias úteis (§7.2); saída não pode treinar modelo concorrente (§4.3). Idempotência e assinatura de webhook documentadas; a assinatura depende de configurar o segredo.
  - **MuseTalk:** trabalha numa região facial de 256 × 256, perde detalhe e oscila entre quadros. Os gestos vêm do vídeo-base; exportar em 1080p não aumenta o detalhe do rosto. Serve para plano de busto e cena curta.
  - **Self-hosted:** protótipo numa GPU de cerca de 24 GB, um job por vez (estimativa de engenharia da pesquisa, não requisito oficial). Não existe volume universal a partir do qual fica mais barato.
  - **O avatar de um fornecedor não é portável.** Trocar de fornecedor pode exigir recriar o avatar.
  - A pesquisa não testou o resultado visual com rosto real e não levantou preço.
- Restrições do nosso desenho: efeito externo só pelo `worker`; outbox no Postgres com Cloud Tasks, sem fila nova de outro tipo; dados em `southamerica-east1`, com exceções registradas ([0002](0002-regiao-e-residencia-de-dados.md)); rosto e voz de pessoa identificada são dado biométrico (LGPD art. 5º II e art. 11).
- O Google já é subprocessador pelo Cloud Data Processing Addendum (JUR-03). Modelos de imagem e de vídeo da Vertex AI não entraram na pesquisa (VER-64).

## Decisão

1. **Lançar com a arquitetura 1: API de fornecedor atrás de adapter.** A arquitetura 2 fica como backend experimental atrás da mesma interface, avaliada com o mesmo conjunto de testes. Uma etapa ou formato migra para self-hosted quando atingir a qualidade necessária e mostrar vantagem de custo ou de operação.
2. **Interface `MediaGenerationProvider` em `integrations`**, com um fake para teste e para o Simulador. Métodos: `generate_image`, `generate_video`, `create_avatar`, `generate_avatar_video`, `get_job`, `delete_avatar`. O cliente do fornecedor só é importado em `integrations` (regra no import-linter). O adapter não decide nada: recebe roteiro, áudio e referências já aprovados.
3. **Fornecedor por tipo de mídia, escolhido no DEC-63 depois do piloto (item 10).** Candidatos:
   - avatar falante: HeyGen Digital Twin, primeira integração a testar;
   - imagem e cena sem pessoa identificável: modelos da Vertex AI, por não criarem subprocessador novo, e Higgsfield, só depois de confirmar o enquadramento nos termos (§4) e os endpoints da conta (VER-64).
4. **Pipeline por etapas, com o artefato de cada etapa no nosso storage.** Roteiro aprovado → áudio → cena → montagem → legenda. Se só a cena 3 falhar, o áudio e as outras cenas são reaproveitados; mudar a legenda só refaz a montagem. O resultado do fornecedor é copiado para o bucket `autosales-{env}-assets`; nada é servido a partir da URL do fornecedor.
5. **Montagem nossa, com FFmpeg**: junção de cenas, legenda, normalização de áudio e exportação. Roda no `worker-media`, pela fila `content-render` ([0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) item 11). A edição pelo usuário (corte, transição, trilha, proporções, capa) usa a mesma montagem e está na [0032](0032-edicao-de-video-por-plano-de-edicao.md).
6. **Jobs idempotentes.** A tentativa é gravada antes do envio. A chave de idempotência do fornecedor é usada quando existir. Envio incerto é reconciliado por consulta de status antes de reenviar, porque reenviar custa dinheiro.
7. **Eventos confiáveis.** Webhook do fornecedor em `/webhooks/media/{provider}`, com assinatura verificada antes do parse, dedup em `provider_event_dedup` e consulta de status por job agendado como recuperação.
8. **Reprodutibilidade.** Cada tentativa guarda fornecedor, modelo e versão, parâmetros, hash dos insumos, duração, latência e custo. Trocar de backend é uma mudança explícita no `platform_bundle`.
9. **Controles de LGPD** (texto jurídico em JUR-30 e JUR-32):
   - **Sem dado de paciente.** O fornecedor recebe só roteiro, áudio e mídia da biblioteca. Roteiro e prompt passam pelo lint de PII; IDs são opacos.
   - **Conta da plataforma**, uma por fornecedor, com opt-out de treino ligado antes do primeiro uso. Chave no Secret Manager, usada só pelo `worker`. Nenhuma chave por clínica. Sem contrato que proíba treino e permita exclusão a pedido, o fornecedor não entra em prod.
   - **Avatar é biometria.** Gravação de cadastro e gravação do consentimento ficam no bucket de biometria da [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) (prefixo `avatar/`), com os mesmos controles: lifecycle, soft delete desligado, Data Access audit logs, leitura e delete só pelo `sa-worker`.
   - **Minimização vence portabilidade.** A gravação de cadastro é apagada quando o avatar fica pronto, com teto de 7 dias. Trocar de fornecedor exige regravar, e o termo avisa. A pesquisa sugere guardar o original para migrar; só entra se o JUR-30 aceitar e o termo cobrir.
   - **Exclusão no fornecedor** na revogação, na desativação do usuário e no fim do contrato, com a resposta guardada como evidência. O cron diário de órfãos da [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) passa a cobrir avatar.
   - Processamento fora do Brasil é exceção de residência com essas salvaguardas ([0002](0002-regiao-e-residencia-de-dados.md#pontos-a-validar)).
10. **Decidir por piloto (VAL-49), antes de fechar contrato.** Dez vídeos de 20 a 30 segundos com os mesmos rostos e roteiros, da própria equipe e com consentimento: fala rápida, pausas, sorriso, barba e movimento discreto. Primeiro o visual com o mesmo áudio real; depois o pipeline completo com voz clonada. Medir:
    - semelhança do rosto e da voz;
    - sincronia da boca e estabilidade de dentes, olhos e contorno;
    - percentual aprovado sem regenerar;
    - tempo total, com fila;
    - **custo por minuto aprovado** = todo o custo do piloto ÷ minutos aprovados, contando tentativa descartada, GPU ociosa, storage e operação.
11. **Voz do avatar** é etapa separada do pipeline, decidida no DEC-64: a voz do fornecedor de avatar, ou o clone da [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) com o áudio enviado pronto, quando o endpoint aceitar. O clone da 0026 hoje só tem consentimento para o agente da clínica; usar em conteúdo exige finalidade nova no termo.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Self-hosted desde o início (Qwen3-TTS e MuseTalk em GPU própria) | Qualidade limitada pela região facial de 256 × 256, e ajuste de qualidade, GPU e desempenho ficam com um dev. Volume e taxa de aprovação ainda são desconhecidos. Fica como backend experimental e como saída se nenhum fornecedor cumprir o item 9 |
| Um fornecedor só para imagem, vídeo e avatar | A pesquisa não confirma o avatar falante do Higgsfield por API, e o HeyGen é de avatar. A interface por tipo de mídia custa pouco e evita ficar preso |
| Chamar o fornecedor direto da `api`, com espera | Geração leva minutos e custa dinheiro. Quebra a regra do `worker` e perde idempotência |
| Hospedar o estúdio de código público do Higgsfield | A geração continua indo para a API com chave: não tira custo nem dependência |
| Servir o vídeo pela URL do fornecedor | Some quando o fornecedor expira o link ou a conta muda. Sem controle de acesso por tenant |
| Guardar a gravação de cadastro para migrar de fornecedor | Guarda biometria sem necessidade de uso. Só com parecer e termo (JUR-30) |
| Fila RabbitMQ ou outra fila gerenciada, como a pesquisa sugere para um produto isolado | O plano já tem outbox no Postgres e Cloud Tasks ([0008](0008-filas-outbox-cloud-tasks.md)) |

## Consequências

**Positivas**
- O produto é validado sem operar modelo de vídeo.
- Trocar de fornecedor ou trazer uma etapa para dentro custa um adapter; o resto do pipeline não muda.
- Falha parcial custa só a etapa que falhou.
- Nenhum dado de paciente chega a fornecedor de geração.

**Negativas**
- Custo variável por geração e dependência de disponibilidade, catálogo e termos do fornecedor (R-34).
- O avatar fica preso ao fornecedor: trocar exige regravar.
- Rosto e voz da equipe são processados fora do Brasil, e o modelo do avatar fica no fornecedor até ser apagado.
- O FFmpeg entra na imagem do backend e pede um deploy do `worker` com mais recurso (VAL-50).
- Até dois ou três fornecedores novos, cada um com contrato, DPA e webhook.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Piloto de geração com o conjunto de testes do item 10, arquitetura 1 contra 2 (VAL-49).
- [ ] Fornecedor por tipo de mídia (DEC-63) e voz do avatar (DEC-64).
- [ ] Itens não confirmados dos fornecedores: endpoints, idempotência, webhook, exclusão de avatar, treino, DPA, preço, uso em SaaS com várias clínicas; Vertex AI para imagem e vídeo; GPU em `southamerica-east1` (VER-64).
- [ ] Transferência internacional, treino, retenção e termos de uso dos fornecedores (JUR-32); biometria do avatar e guarda da gravação de cadastro (JUR-30).
- [ ] Peso do FFmpeg na imagem, tempo e memória da montagem (VAL-50, junto do VAL-45).

Fontes da pesquisa do dono, lidas em 11/11/2026: higgsfield.ai/creator-hub/help-center/getting-started/official-higgsfield-platforms; github.com/higgsfield-ai/higgsfield-client; github.com/wide-trace/open-higgsfield; developers.heygen.com/docs/avatar-from-video.md; developers.heygen.com/generate-avatar-video; open.higgsfield.ai/explore/video; open.higgsfield.ai/models/higgsfield-ai/soul/v2/standard/api-reference; github.com/QwenLM/Qwen3-TTS; huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base; github.com/TMElyralab/MuseTalk; docs.higgsfield.ai/docs/concepts/idempotency; docs.higgsfield.ai/docs/how-to/webhooks.md; open.higgsfield.ai/terms-of-service.
