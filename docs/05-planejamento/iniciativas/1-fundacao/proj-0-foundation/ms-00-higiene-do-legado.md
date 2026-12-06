---
id: MS-00
kind: milestone
title: Higiene do legado
status: planned
project: PROJ-0
initiative: INI-1
depends_on: []
blocked_by: []
resolves:
  - VER-12  # confirmar se alguma clínica usa CPF/RG
  - VER-15  # proteger webhooks do n8n e o bucket
  - VER-16  # alerta de agente silencioso na v0
  - VER-48  # causa do silêncio de out/2026 e cobertura dos alertas novos
  - VER-20  # rotação dos segredos expostos
  - VER-22  # estado de Stripe e Resend na v0
  - VER-53  # troca das senhas iniciais no legado
---

# MS-00 Higiene do legado

Milestone do projeto [PROJ-0 Foundation](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Legado |
| Features | F-COB-02 (referência) |
| Requisitos | — |

## Objetivo

Reduzir o risco da v0 (Glow Hub), que segue em produção enquanto a plataforma nova é construída, e levantar na v0 as respostas que o plano novo usa como referência. São ações e verificações no legado que não esperam o sistema novo ([dívidas e riscos](../../../../01-estado-atual/dividas-e-riscos.md#o-que-fazer-na-v0-agora)). O milestone corre em paralelo ao PROJ-0 e não entra no critério de pronto dele ([linear.md](../../../linear.md#ms-00-no-projeto-permanente)).

## Entregas

Os itens S*, A*, D* e F* são as dívidas da v0 em [dívidas e riscos](../../../../01-estado-atual/dividas-e-riscos.md). O status de cada pendência tem dono em [verificações](../../../../pendencias/verificacoes.md).

Onde fica o resultado (atribuído na revisão de 24/11/2026). O resultado de cada ação ou verificação é escrito no doc de origem da pendência, que é o da coluna Onde em [verificações](../../../../pendencias/verificacoes.md#em-aberto), como pedem as [regras das pendências](../../../../pendencias/README.md#regras). Ao fechar, a pendência vai para [verificações resolvidas](../../../../pendencias/resolvidas/verificacoes.md) com o link para esse registro. O registro segue as [regras do repositório de docs](../../../../README.md#regras-deste-repositório-de-docs): sem segredo, ID ou URL de conta, sem nome de clínica (as clínicas aparecem como "clínica A" e "clínica B"), sem conteúdo de conversa e sem preço ou regra comercial.

- VER-15, VER-16, VER-20 e VER-53: na linha do item (S* ou A*) em [dívidas e riscos](../../../../01-estado-atual/dividas-e-riscos.md), com a data.
- VER-12: na linha D1 de [dívidas, LGPD e dados sensíveis](../../../../01-estado-atual/dividas-e-riscos.md#lgpd-e-dados-sensíveis). A caixa da VER-12 em [pontos a validar do ADR 0019](../../../../adr/0019-retencao-e-dados-sensiveis.md#pontos-a-validar) é marcada.
- VER-22: na linha F6 de [dívidas, funcionalidade incompleta](../../../../01-estado-atual/dividas-e-riscos.md#funcionalidade-incompleta). A caixa do Resend em [pontos a validar do ADR 0001](../../../../adr/0001-migracao-total-para-gcp.md#pontos-a-validar) é marcada.
- VER-48: em [observabilidade, alertas](../../../../04-infra/observabilidade.md#alertas), no parágrafo que hoje diz não haver como confirmar a detecção. Se a causa for identificada, ela entra também na coluna Causa da lição L16 em [operação e lições](../../../../01-estado-atual/operacao-e-licoes.md#operação), e a abertura de observabilidade deixa de dizer que a causa não foi identificada.

Ações na v0:

- Credenciais expostas rotacionadas (S1, VER-20): os segredos que passaram por chat, com o n8n atualizado no mesmo passo. Quais são está em [dívidas, segurança](../../../../01-estado-atual/dividas-e-riscos.md#segurança).
- Senhas iniciais trocadas (S2, VER-53): contas criadas à mão para clientes e equipe.
- Webhooks públicos do n8n protegidos (S6, VER-15; decidido em 25/11/2026). Dos 5 webhooks que o painel chama do navegador sem autenticação, o `stripe-checkout` é desativado se a VER-22 mostrar que nenhuma clínica paga pelo checkout atual, e o `onboarding_criar_instancia`, se ficar confirmado que só serve ao fluxo Evolution (S7). Os que seguem em uso (`gerar_prompt`, `testar_agente`, `sugestao-recebida` e os dois anteriores, se não forem desativados) passam a exigir o JWT do Supabase do usuário logado, validado no n8n. A clínica vem do usuário do token, nunca do `clinic_id` do corpo. Segredo compartilhado não serve: mandado pelo navegador, fica no bundle do painel. A mudança no painel é correção de segurança, permitida pelo congelamento abaixo.
- Demais itens de segurança da VER-15: confirmar no código se `kpi-alert-check` aceita chamada sem `x-cron-key` (S14) e, se aceitar, exigir a chave ou tirar o botão de teste; confirmar se o bucket `suggestion-attachments` é público (S12); remover do painel atual, se possível, o card "Conectar WhatsApp" do fluxo Evolution (S7).
- Alerta mínimo de agente silencioso no legado (A2, VER-16): checagem externa simples da última resposta enviada. O Eng define limiar, canal e local na execução, com três regras (decidido em 25/11/2026). Roda fora do n8n e do Supabase da v0. O limiar é em minutos sem resposta depois de mensagem recebida e vale no horário em que o agente da v0 atende, não só no expediente da clínica. O aviso sai por um canal que não depende da v0. Ao fechar a VER-16, limiar, canal e local vão para a linha A2 de dívidas. Mitiga o R-02 de [riscos.md](../../../riscos.md#registro). O silêncio de 24 a 26/10/2026 passou sem alerta ([dívidas, arquitetura e operação](../../../../01-estado-atual/dividas-e-riscos.md#arquitetura-e-operação)).
- Checagem de lock e idempotência no código de `book-evaluation` (A3), que também faz parte da VER-16.

Verificações na v0:

- Causa do silêncio do agente de 24 a 26/10/2026 (VER-48): investigação nos registros da v0 (execuções do n8n, mensagens no Supabase), enquanto existem. O resultado é comparado aos alertas de agente silencioso e de canal silencioso do sistema novo ([observabilidade](../../../../04-infra/observabilidade.md#alertas)), para dizer se eles teriam detectado a falha.
- Uso de CPF e RG (D1, VER-12): confirmar se alguma clínica usa e para quê. O schema novo já os deixa fora (JUR-05, 10/11/2026; [segurança e LGPD](../../../../03-arquitetura/seguranca-e-lgpd.md#cpf-rg-e-dados-de-cadastro)). A resposta é insumo de um eventual ADR próprio de CPF/RG.
- Estado do Stripe (F6, VER-22): confirmar se as clínicas pagam pelo checkout atual (webhook n8n `stripe-checkout`) e se há webhooks Stripe ativos. Serve só de referência para o [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md) e para a feature F-COB-02 ([catálogo](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md)): o checkout fica no PROJ-4a de qualquer forma (DEC-46, 10/11/2026).
- Estado do Resend (F6, VER-22): confirmar se a v0 usa o Resend (conta, domínio verificado, envios reais). Serve só de referência para a escolha do provider de e-mail (VAL-34, [integrações](../../../../03-arquitetura/integracoes.md#e-mail-transacional)): o produto novo não herda conta nem domínio da v0 ([ADR 0021](../../../../adr/0021-sem-migracao-da-v0.md)).

Regra de operação da v0 durante a construção:

- Congelamento de funcionalidades novas no legado (atribuído na revisão de 24/11/2026): enquanto a plataforma nova é construída, a v0 só recebe correção e ajuste de prompt. É mitigação do R-02 e a regra do R-14 em [riscos.md](../../../riscos.md#registro). Pedido de funcionalidade das clínicas não entra na v0: vai para o [catálogo](../../../../02-requisitos/catalogo-de-features.md) com a iniciativa e é priorizado depois do go-live da clínica piloto, salvo exceção do dono (R-14; [regras do plano](../../../roadmap.md#regras-do-plano)). Cada ajuste de prompt feito na v0 vira caso de eval no [MS-16](../../2-p0-tecnico/proj-1-core-e-agente/ms-16-evals-do-agente.md) (R-01). A regra vale durante toda a construção, não só até o fim deste milestone; depois dele, é acompanhada na revisão de riscos ao fim de cada projeto ([gatilhos de revisão](../../../riscos.md#gatilhos-de-revisão)).

## Pronto quando

O [roadmap](../../../roadmap.md#proj-0-foundation) deixa este milestone fora do critério de pronto do PROJ-0 (decidido em 25/11/2026). As condições abaixo vêm das pendências do campo `resolves`; a do congelamento vem do R-02 e do R-14 de [riscos.md](../../../riscos.md#registro).

- VER-20, VER-53, VER-15 e VER-16 resolvidas: as ações foram feitas na v0 e cada pendência foi movida para [verificações resolvidas](../../../../pendencias/resolvidas/verificacoes.md), com link para o registro ([regras das pendências](../../../../pendencias/README.md#regras)).
- O alerta de agente silencioso do legado está ativo, segue as três regras de Entregas e tem limiar, canal e local registrados na linha A2 de [dívidas](../../../../01-estado-atual/dividas-e-riscos.md#arquitetura-e-operação) (VER-16).
- Nenhum dos 5 webhooks do n8n aceita chamada anônima. Os sem uso estão desativados. Os demais recusam chamada sem JWT válido do Supabase e não leem a clínica do corpo (S6, VER-15; decidido em 25/11/2026).
- Congelamento cumprido (atribuído na revisão de 24/11/2026): durante o milestone, a v0 só recebeu correção e ajuste de prompt, e os pedidos de funcionalidade das clínicas foram para o [catálogo](../../../../02-requisitos/catalogo-de-features.md) com a iniciativa (R-02 e R-14, [riscos.md](../../../riscos.md#registro)).
- VER-48 resolvida: a causa está registrada ou, sem causa identificada, fica registrado que os modos de falha estão cobertos pelos alertas de agente e canal silencioso. Falha que esses alertas não pegariam vira aceite novo no [MS-07](ms-07-observabilidade-base.md).
- VER-12 resolvida: está registrado se alguma clínica usa CPF ou RG e com qual finalidade.
- VER-22 resolvida: o estado real de Stripe e de Resend na v0 está registrado.
- Os resultados estão escritos nos lugares indicados em Entregas (atribuído na revisão de 24/11/2026): linhas dos itens em [dívidas e riscos](../../../../01-estado-atual/dividas-e-riscos.md), parágrafo da VER-48 em [observabilidade](../../../../04-infra/observabilidade.md#alertas) e caixas da VER-12 ([ADR 0019](../../../../adr/0019-retencao-e-dados-sensiveis.md#pontos-a-validar)) e do Resend ([ADR 0001](../../../../adr/0001-migracao-total-para-gcp.md#pontos-a-validar)) marcadas. A linha de cada pendência em [verificações resolvidas](../../../../pendencias/resolvidas/verificacoes.md) aponta para o registro na coluna Onde.

## Fora do escopo

- Alerta de agente silencioso do sistema novo: [MS-07](ms-07-observabilidade-base.md). Alerta de canal silencioso do sistema novo: [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) (atribuído na revisão de 24/11/2026). A VER-48 só compara a falha de outubro com os alertas de agente silencioso e de canal silencioso descritos em [observabilidade](../../../../04-infra/observabilidade.md#alertas).
- Checkout de assinatura do produto novo: [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md), no PROJ-4a (DEC-46).
- Escolha do provider de e-mail do produto novo: VAL-34.
- CPF e RG no schema novo: só por ADR próprio, com finalidade e campo cifrado (JUR-05).
- Segredos e credenciais do sistema novo (Secret Manager, KMS): [MS-08](ms-08-segredos-e-credenciais-por-tenant.md).
- Suporte e incidentes do dia a dia da v0: não são entrega deste milestone. É trabalho contínuo, dentro dos 20% de cada semana reservados para legado e suporte ([roadmap, premissas](../../../roadmap.md#premissas-do-plano)). No Linear, fica no projeto permanente `Operação e legado` (proposta, [linear.md](../../../linear.md#ms-00-no-projeto-permanente)).
- Desligamento da v0 e destino dos dados dela: fora do plano da plataforma nova ([ADR 0021](../../../../adr/0021-sem-migracao-da-v0.md)). Não há migração de dados.
