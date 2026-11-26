# 0028. Estúdio de conteúdo e agente estrategista de campanhas

- **Status:** Proposta (fase e escopo em DEC-62; arquitetura e dados em ACE-29)
- **Data:** 11/11/2026
- **Relacionadas:** [0003](0003-modular-monolith-fastapi.md), [0008](0008-filas-outbox-cloud-tasks.md), [0012](0012-provider-de-llm.md), [0019](0019-retencao-e-dados-sensiveis.md), [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [0029](0029-geracao-de-midia-por-api-de-fornecedor.md), [0032](0032-edicao-de-video-por-plano-de-edicao.md), PRD seções 3.6, 3.14 e 9

## Contexto

- O plano de marketing até o P2 cobre anúncio pago: briefing escrito pelo dono, rascunho de texto, aprovação, publicação na Meta, métricas e sugestões (P1); Google Ads e ajuste dentro de envelope (P2). O criativo visual do P1 vem só de arquivo enviado pela clínica (PRD 9.1, `CreativeService`). Não há geração de imagem ou vídeo, nem post orgânico.
- Pedido do dono (11/11/2026), a princípio para um P3, por ser grande:
  - um agente LLM que gera campanhas estratégicas a partir das métricas de anúncios da Meta;
  - um módulo de geração de imagem e outro de vídeo, com uso da imagem própria da clínica;
  - geração de posts.
- O dono trouxe uma pesquisa sobre avatar realista (11/11/2026), tratada na [0029](0029-geracao-de-midia-por-api-de-fornecedor.md).
- O que já existe no plano e é reaproveitado:
  - ator lógico `marketing_agent` (PRD 1.1) e os subcomponentes `CampaignPlanner` e `OptimizationPlanner` (PRD 9.1), hoje sem desenho;
  - aprovação de revisão imutável com hash (`campaign_approvals`), `BudgetGuard`, kill switch `marketing` e a política de autonomia L0 a L3 (PRD 9.2);
  - policy pack do conselho aplicado a texto de marketing (`AdComplianceEngine`, F-CFG-09);
  - métricas da Meta (`campaign_metric_snapshots`), atribuição interna (`campaign_attribution_daily`) e capacidade agregada de agenda (F-MKT-10);
  - bucket `autosales-{env}-assets`, outbox com Cloud Tasks e `scheduled_jobs`.
- Restrições que valem aqui:
  - invariante 3: nada de saúde vinculado a pessoa vai para anúncio;
  - invariante 6: marketing propõe, mas não publica nem gasta fora da política;
  - efeito externo só pelo `worker`;
  - "antes e depois por IA" está fora de escopo ([escopo](../00-visao/escopo-e-fases.md#fora-de-escopo));
  - publicidade em saúde segue o conselho da clínica (CFM, CFO, CFBM), com quem aprova material publicitário pendente em JUR-07.

## Decisão

1. **Escopo do P3 (PROJ-7), chamado Estúdio de conteúdo.** Quatro capacidades, entregues nesta ordem: biblioteca de mídia própria e kit de marca; geração de imagem e de vídeo; posts orgânicos em Instagram e Facebook; agente estrategista. Depende do PROJ-5a (conexão Meta, aprovação, métricas), não do PROJ-6. A ordem entre PROJ-6 e PROJ-7 é decisão do dono (DEC-62).
2. **É marketing supervisionado, com a mesma política de autonomia.** No P3 a IA fica em L1 (propõe e rascunha) e a plataforma em L2 (executa a revisão exatamente aprovada). Post orgânico entra na invariante 6: nada é publicado sem aprovação da revisão. Publicação automática de post (L3 orgânico) fica fora (DEC-66).
3. **O estrategista é o `CampaignPlanner` e o `OptimizationPlanner` do PRD 9.1 rodando como agente em lote**, no módulo `marketing`. Não é o runtime de conversa e não fala com paciente.
   - Roda por período (semanal, proposta) ou a pedido, como job `strategy_run` em `scheduled_jobs`.
   - Lê só agregados, por tools tipadas de leitura: métricas reportadas pela Meta, atribuição interna, capacidade livre de agenda, desempenho de criativos e posts, fatos aprovados do release, kit de marca e itens da biblioteca. Nenhum dado de contato, conversa ou agendamento individual.
   - Escreve só propostas: um plano com itens (campanha, criativo, post, ajuste), cada um com justificativa e a evidência usada. Não tem tool que publica, gasta ou gera mídia.
   - Item aceito pelo dono vira briefing (fluxo do P1, F-MKT-05 a F-MKT-08) ou rascunho de post. A geração de mídia só começa depois do aceite, dentro do teto de custo.
   - Telemetria defasada (`marketing.budget.telemetry_stale_after_h`) faz o plano sair sem proposta de aumento de verba (PRD 9.4).
   - Cada execução fica em `strategy_runs`: hash das entradas, modelo, custo e o plano, para explicar por que a IA propôs aquilo.
4. **Módulo novo `content`**, o 15º, dono de biblioteca, kit de marca, jobs de geração, avatares, itens de conteúdo, aprovações e publicações. `marketing` chama `content.public` para usar um criativo aprovado numa campanha; `content` não conhece `marketing`. O estrategista fica em `marketing` porque decide sobre campanha e verba.
5. **Mídia própria da clínica.** A biblioteca recebe fotos e vídeos do espaço, da equipe, de equipamento e a identidade visual, com declaração de direitos no envio.
   - Imagem de paciente não entra, em nenhuma fase: nem como arquivo da biblioteca, nem como referência de geração.
   - Pessoa identificável só da equipe, com consentimento registrado (item 7).
   - Não há reconhecimento facial automático para checar isso: seria tratamento de dado biométrico. O controle é a declaração no envio e a aprovação humana.
6. **O que a geração pode dizer e mostrar.** Texto, roteiro e legenda usam só fatos aprovados do release e passam pelo policy pack do conselho, como o texto de anúncio do P1. Ficam bloqueados por código, antes de gerar: antes e depois, resultado de procedimento simulado em corpo ou rosto, depoimento de paciente sintético, promessa de resultado, figura pública e rosto de terceiro. Prompt de geração passa pelo mesmo lint de PII do briefing.
7. **Avatar do profissional.** Vídeo em que alguém da equipe fala um roteiro, gerado a partir do rosto e da voz da pessoa.
   - Só a própria pessoa, usuária ativa da clínica e maior de 18 anos, com o próprio login, termo separado do contrato de trabalho, gravação do consentimento e step-up. Mesmo desenho do clone de voz ([0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 6).
   - Cada vídeo com avatar só é aprovado com o aceite da pessoa retratada, além do dono. O avatar fala em nome dela.
   - Revogação pela pessoa, pelo dono ou automática na desativação do usuário: bloqueia nova geração na hora, apaga o avatar no provider com evidência e abre tarefa para a clínica decidir sobre o que já foi publicado. Post publicado pela plataforma pode ser apagado por ela; anúncio que usa o vídeo é pausado.
   - Rosto e voz são dado biométrico, classe `BIOMETRIA` (JUR-30).
8. **Aprovação por revisão imutável.** Cada item de conteúdo tem revisões com hash do texto, das mídias e dos destinos. A aprovação vale para a revisão exata; edição material invalida. Mesmo mecanismo de `campaign_approvals`.
9. **Publicação orgânica por adapter tipado.** Interface `SocialPublisher` em `integrations`, com Instagram e Página do Facebook da clínica, conectados por OAuth da clínica (nunca token global). Publicar agora ou agendar (`scheduled_jobs`, tipo `content_publish`), idempotente por `correlation_key`. Conta, permissão, aprovação ou política inválida: não publica (fail closed). O kill switch `marketing` cobre publicação e estrategista.
10. **Marca de IA.** Todo conteúdo gerado leva a marca internamente (`ai_generated`) e, no canal, o rótulo de conteúdo feito com IA sempre que a plataforma oferecer (VER-65). Regra final em JUR-31.
11. **Execução.** `api` grava e enfileira; `worker` chama provider de geração e de publicação; resultado de geração chega por `webhooks`, com consulta de status como recuperação. Filas novas `content` e `content-render`. A montagem de vídeo (FFmpeg) roda num deploy do `worker` com mais CPU e memória (`worker-media`, mesma imagem), que só recebe a fila `content-render`, dimensionado no VAL-50. Detalhe na [0029](0029-geracao-de-midia-por-api-de-fornecedor.md); edição de vídeo na [0032](0032-edicao-de-video-por-plano-de-edicao.md).
12. **Custo sob controle.** Teto diário de custo de geração por clínica, franquia por plano e medição em `usage_records`. Gate `module.content`; avatar em `module.content_avatar`. Planos e preço em DEC-65.

Requisitos em PRD 3.14, features em [Catálogo › Conteúdo](../02-requisitos/catalogo-de-features/marketing-e-conteudo.md#conteúdo-cnt), tabelas em [Modelo de dados](../03-arquitetura/modelo-de-dados/marketing.md#conteúdo-p3-proposta), chaves em [Configurações › Conteúdo](../03-arquitetura/configuracoes/catalogo-marketing-e-conteudo.md#conteúdo-content-p3), telas em [UX e interface](../03-arquitetura/ux-e-interface/mapa-de-rotas.md).

## Fora do P3

- Responder comentário ou mensagem direta do Instagram (seria um canal novo de atendimento).
- Outras redes (TikTok, YouTube, LinkedIn, Google Business Profile).
- Publicação automática de post sem aprovação e ajuste automático de calendário (L3 orgânico).
- Editor de vídeo livre na tela. O usuário edita roteiro, legenda e ordem das cenas; o resto é nova geração. A [0032](0032-edicao-de-video-por-plano-de-edicao.md) propõe trazer para o P3 uma edição limitada (cortar, juntar, transição, legenda, trilha, proporções, capa e kit de marca); o editor livre continua fora.
- Conversa livre com o estrategista. No P3 ele entrega um plano e o dono aceita, edita ou recusa cada item.
- Público personalizado, lookalike ou segmentação a partir de dado de paciente (já fora, PRD 9.3).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Colocar tudo no módulo `marketing` | Biblioteca, geração e post orgânico não são campanha paga. `marketing` já tem 11 tabelas e passaria a ter dois motivos para mudar |
| Estrategista com autonomia para publicar e ajustar verba | É L3 ou L4. L3 só entra no P2 e dentro de envelope; L4 é proibido (PRD 9.2) |
| Estrategista dentro do runtime de conversa | O runtime atende paciente em tempo real, com tools de agenda. O estrategista roda em lote, sobre agregados, com outro conjunto de tools e outro eval |
| Geração sem biblioteca própria, só por texto | Não atende o pedido de usar a imagem da clínica, e imagem genérica de banco não diferencia a clínica |
| Checar rosto de paciente por reconhecimento facial | Trata biometria de quem não consentiu. Declaração e aprovação humana bastam |
| Trazer imagem e post para o P1 | O P1 já carrega Meta Ads, pagamentos, prontuário e voz. A geração depende de providers novos, de parecer jurídico e de um piloto de qualidade |

## Consequências

**Positivas**
- A clínica ganha o ciclo inteiro: plano, criativo, aprovação, publicação e medição, sem agência.
- Nenhum mecanismo novo de controle: aprovação por hash, `BudgetGuard`, kill switch, policy pack, outbox e `scheduled_jobs` já existem no plano.
- O estrategista só lê agregados e só escreve proposta: o pior caso é um plano ruim, que o dono recusa.

**Negativas**
- Um módulo, duas filas (`content` e `content-render`), um deploy de `worker` e duas integrações novas (geração e publicação orgânica).
- Custo variável novo por geração, com taxa de reprovação ainda desconhecida ([custos](../04-infra/custos.md#7-conteúdo-gerado)).
- Avatar traz dado biométrico de rosto e risco de imagem da pessoa retratada (R-33).
- Depende de aprovação da Meta para publicar em Instagram e Página (VER-65) e de três pareceres jurídicos (JUR-30 a JUR-32; a edição de vídeo acrescenta o JUR-33, [ADR 0032](0032-edicao-de-video-por-plano-de-edicao.md)).

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Fase, escopo e ordem em relação ao PROJ-6 (DEC-62); autonomia e cadência do estrategista (DEC-66); planos e franquias (DEC-65).
- [ ] Arquitetura, tabelas e configuração do estúdio (ACE-29).
- [ ] Avatar: biometria, direito de imagem, termo e conteúdo já publicado na revogação (JUR-30).
- [ ] Publicidade com conteúdo gerado por IA, rótulo de IA e quem aprova (JUR-31, com JUR-07).
- [ ] Permissões da Meta para publicar em Instagram e Página, limites e rótulo de IA pela API (VER-65).
- [ ] Montagem com FFmpeg e tamanho do `worker-media` (VAL-50).
