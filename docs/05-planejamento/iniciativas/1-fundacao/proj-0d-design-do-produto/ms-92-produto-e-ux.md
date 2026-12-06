---
id: MS-92
kind: milestone
title: Produto e UX
status: planned
project: PROJ-0d
initiative: INI-1
depends_on:
  - MS-90
blocked_by:
  - VER-05  # agenda das clínicas para protótipos
  - VER-10  # personas e jobs validados antes da UX
  - VER-07  # catálogo revisado pela discovery
resolves:
  - VER-11  # teste dos protótipos dos fluxos 2-4
---

# MS-92 Produto e UX

Milestone do projeto [PROJ-0d Design do produto](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Design |
| Features | F-BAS-01; desenho das telas do PROJ-3a e do fluxo 1 |
| Requisitos | NFR-13 |

## Objetivo

Fechar o desenho da interface do produto novo: como o console se organiza, que telas existem, o que cada uma mostra e faz, como cada estado aparece e como correm os fluxos do dia a dia da clínica. Serve ao PROJ-3a, que só constrói uma área do console depois de ela estar desenhada, e à equipe das clínicas, que testa os protótipos antes da construção. Vem depois da discovery (MS-90), que valida personas e jobs, e é entregue área por área, na ordem em que o PROJ-3a constrói.

## Entregas

O desenho mora em [UX e interface](../../../../03-arquitetura/ux-e-interface.md), aceito como base oficial (ACE-06, ACE-07, 10/11/2026, em [aceites resolvidos](../../../../pendencias/resolvidas/aceites.md)). O dono ajusta tela a tela neste milestone e no PROJ-3a, sem novo aceite formal. A interface é desenhada do zero ([ADR-0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md)): a v0 entra como referência de capacidade e fonte de lições, nunca como modelo de tela, rota ou menu.

- Arquitetura de informação: as áreas do console em três camadas (operar o dia, acompanhar resultados, configurar), mais área pública, ativação e admin da plataforma. Detalhe em [Arquitetura de informação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md).
- Navegação: barra lateral, barra inferior e barra superior por tamanho de tela (desktop, tablet, celular), busca global, contadores, cadeado do item fora do plano e estado do agente no topo. Detalhe em [Navegação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação).
- Visibilidade por papel: o que `owner`, `staff` e `read_only` veem e usam em cada área. É referência para o menu; quem aplica a permissão é a `api`. Detalhe em [Visibilidade por papel](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#visibilidade-por-papel).
- Mapa de rotas: rotas por área (pública, ativação, console, admin, widget), com a tela, as features e a fase de cada uma. Detalhe em [Mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md).
- Inventário de telas: dados e ações principais de cada tela, ligados às features do [catálogo](../../../../02-requisitos/catalogo-de-features.md), e o lugar onde cada configuração é editada. Detalhe em [Inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md).
- Vocabulário de estados: rótulo de UI e tom para os estados de agendamento, conversa, mensagem, configuração, conexões e campanhas. Detalhe em [Vocabulário de estados](../../../../03-arquitetura/ux-e-interface/vocabulario-de-estados.md).
- Fluxos críticos: passo a passo de oito fluxos, em [Fluxos críticos](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md). São eles: 1, cadastro self-service até a primeira conversa no Simulador; 2, atendimento com handoff e devolução ao agente; 3, agendar, remarcar e cancelar; 4, editar e publicar a configuração do agente; 5, aprovar campanha (P1); 6, criar clone de voz com consentimento (P1, proposta); 7, do plano da IA ao post publicado (P3, proposta); 8, editar e exportar vídeo (P3, proposta).
- Padrões de estado: como aparecem carregando, vazio, erro, defasado, sem permissão, fora do plano, conta em ativação ou inativa, simulação e offline. Detalhe em [Padrões de estado](../../../../03-arquitetura/ux-e-interface/padroes-de-estado.md).
- Envio ambíguo no console (atribuído na revisão de 24/11/2026): rótulo e tom da mensagem com `send_state = ambiguous` no [vocabulário de estados](../../../../03-arquitetura/ux-e-interface/vocabulario-de-estados.md#conversa-e-mensagem), e, no [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar), o lugar da opção de reenviar e o tipo `send_ambiguous` na fila de Hoje. O comportamento está no passo 4 de [idempotência](../../../../03-arquitetura/backend-e-modulos.md#idempotência) ("aparece no console com opção de reenviar"); os docs de UX ainda não o descrevem. As telas são construídas no [MS-31](../../2-p0-tecnico/proj-3a-console-novo/ms-31-inbox-com-realtime.md) e no [MS-32](../../2-p0-tecnico/proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md).
- Protótipos dos fluxos 2 ([atendimento com handoff e devolução ao agente](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#2-atendimento-com-handoff-e-devolução-ao-agente)), 3 ([agendar, remarcar e cancelar](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#3-agendar-remarcar-e-cancelar)) e 4 ([editar e publicar a configuração do agente](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#4-editar-e-publicar-a-configuração-do-agente)), testados com a equipe de cada clínica (VER-11, em [verificações](../../../../pendencias/verificacoes.md)), no formato e com o critério de [Protótipos e teste com as clínicas](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#protótipos-e-teste-com-as-clínicas) (decidido em 25/11/2026).
- Desenho das telas que o PROJ-3a constrói (P0 técnico e Piloto) e do fluxo 1, com o console acessível como requisito de partida (F-BAS-01, em [Plataforma e console](../../../../02-requisitos/catalogo-de-features/plataforma-e-console.md); NFR-13, em [requisitos não funcionais](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)): uso em celular e desktop, por teclado, com estados acessíveis, alvo WCAG 2.2 AA nas telas principais. Os critérios e a lista das telas principais estão em [Acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade).

A entrega é área por área, na ordem em que o PROJ-3a constrói. Pelo frontmatter dos milestones do PROJ-3a: navegação para o MS-30, fluxo 2 para a inbox (MS-31), a área correspondente para as telas do P0 técnico (MS-32) e as áreas Admin e Ativação (`/setup/*`) para o MS-33 (atribuído na revisão de 24/11/2026).

## Pronto quando

Detalha a parte deste milestone no critério de pronto do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto), que prevalece em divergência.

- As telas e os estados de cada área estão desenhados antes de o PROJ-3a construir a área (critério de pronto b do roadmap). O sinal de área pronta é a issue da área deste milestone fechada no Linear, apontando para o commit ou PR que atualizou [UX e interface](../../../../03-arquitetura/ux-e-interface.md) ([linear.md](../../../linear.md#ms-32-e-ms-94-em-vários-milestones)) (decidido em 25/11/2026).
- O envio ambíguo está no [vocabulário de estados](../../../../03-arquitetura/ux-e-interface/vocabulario-de-estados.md#conversa-e-mensagem) e no [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar) (rótulo da mensagem, opção de reenviar e tipo do item em Hoje) antes de o MS-31 e o MS-32 construírem essas telas (atribuído na revisão de 24/11/2026).
- O protótipo do fluxo 2 passou no critério de [Protótipos e teste com as clínicas](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#protótipos-e-teste-com-as-clínicas) em cada clínica antes da inbox (MS-31).
- Os protótipos dos fluxos 3 e 4 passaram no mesmo critério em cada clínica antes das telas do P0 técnico (MS-32).
- A VER-11 está respondida e movida para [verificações resolvidas](../../../../pendencias/resolvidas/verificacoes.md), com a síntese dos testes dos fluxos 2, 3 e 4, sem dados de clínica.
- [UX e interface](../../../../03-arquitetura/ux-e-interface.md) segue como base aceita (ACE-06, ACE-07, 10/11/2026) e traz os ajustes que o dono fez tela a tela.
- O desenho das telas principais segue os critérios de [Acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade) (NFR-13).

## Fora do escopo

- Teste do fluxo 1 (cadastro self-service até o Simulador): [MS-40](../../4-p0-lancamento/proj-4a-self-service/ms-40-onboarding-self-service.md), no PROJ-4a, com usuários de fora. Fica fora da VER-11, que este milestone fecha com os fluxos 2, 3 e 4 (atribuído na revisão de 24/11/2026). O desenho do fluxo 1 é deste milestone.
- Desenho fechado das telas do P0 lançamento, P1, P2 e P3 (PROJ-4 em diante): o milestone que constrói cada tela fecha o desenho dela, partindo da base aceita em [UX e interface](../../../../03-arquitetura/ux-e-interface.md) (ACE-06, ACE-07). Tela ainda marcada como proposta depende do aceite próprio dela em [aceites](../../../../pendencias/aceites.md) ([roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto)) (decidido em 25/11/2026).
- Validação de personas e jobs com as clínicas: [MS-90](ms-90-discovery-com-as-clinicas-atuais.md) (VER-10).
- Fundações do design system (tokens, tipografia, espaçamento, tons de estado), tema e especificação dos componentes base e de domínio: [MS-93](ms-93-design-system-e-identidade-visual.md).
- Marca (nome, logotipo, cor, tipografia, tom de voz): [MS-91](ms-91-decisao-de-marca.md) (DEC-03).
- Construção das telas em código: PROJ-3a (MS-30 a MS-33).
- Parte técnica do app `web` (stack, organização do código, auth, cliente de API, SSE): tem dono em [Frontend](../../../../03-arquitetura/frontend.md), não neste desenho. A base do app é o [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md).
- Testes de acessibilidade em tela construída (axe nos testes de ponta a ponta no CI, checagem manual com teclado e leitor de tela): rodam sobre telas construídas, antes de cada milestone com tela nova, não sobre o desenho ([Acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade)). No [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md), o login já passa no axe, e o login, o shell e Meu perfil passam pela checagem manual.
