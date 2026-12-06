---
id: MS-93
kind: milestone
title: Design system e identidade visual
status: planned
project: PROJ-0d
initiative: INI-1
depends_on:
  - MS-92  # navegação, vocabulário e padrões de estado; telas da área antes dos componentes de domínio dela
soft_depends_on:
  - MS-91  # só a especificação do tema da marca, sem bloquear componentes
blocked_by: []
---

# MS-93 Design system e identidade visual

Milestone do projeto [PROJ-0d Design do produto](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Design |
| Features | F-BAS-01 |
| Requisitos | NFR-13 |

## Objetivo

Especificar o design system do console novo: as fundações (tokens, tipografia, espaçamento, tons de estado), os componentes base e os componentes de domínio, sobre um tema neutro provisório. Serve ao PROJ-3a, que implementa tudo em código a partir do [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md) e só constrói uma área depois de os componentes dela estarem especificados. Vem depois do desenho de produto e UX (MS-92) e não espera a marca (MS-91): a marca entra depois por um arquivo de tema, sem mexer em componente.

## Entregas

O detalhe mora em [Design system](../../../../03-arquitetura/ux-e-interface/design-system.md), parte de [UX e interface](../../../../03-arquitetura/ux-e-interface.md). Esse doc é o entregável: os valores do tema neutro, a tabela de pares de cor com a razão de contraste calculada e uma ficha por componente. O dono aprova sem aceite novo, como no ACE-06 e no ACE-07, e cada parte fecha com a issue dela no Linear ([linear.md](../../../linear.md#ms-32-e-ms-94-em-vários-milestones)) (decidido em 25/11/2026). O design system é novo ([ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md)): nenhum token, cor, fonte ou componente da v0 é portado. A paleta e as fontes da v0 são só uma opção a avaliar na definição da marca.

- Fundações: tokens em três camadas (primitivo, semântico, componente), com os tokens semânticos mínimos de superfície, texto, borda e foco, ação, tons de estado e dados. Inclui escala tipográfica, espaçamento e forma, movimento e ícones. Detalhe em [Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações).
- Tema neutro provisório: os valores primitivos do tema, a camada de token que só o arquivo de tema usa, sobre os quais os componentes são feitos enquanto a marca está em aberto (DEC-03, em [decisões](../../../../pendencias/decisoes.md); [R-24](../../../riscos.md#registro)). O arquivo de tema em código é do [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md). Só tema claro no lançamento; o escuro vem depois da marca (DEC-39, 10/11/2026). Os tokens semânticos já nascem com variante escura, para não acoplar componente a cor clara ([Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações)).
- Componentes base: especificação dos componentes sobre Radix, via shadcn/ui, gerados do zero e ajustados aos tokens, com as escolhas de toast, busca global, gráficos e datas. Detalhe em [Base técnica](../../../../03-arquitetura/ux-e-interface/design-system.md#base-técnica).
- Componentes de domínio: especificação dos componentes compostos sobre a base, como `StatusBadge`, `HandoffCard`, `SlotPicker`, `AppointmentCard`, `DraftBar` e `AiMark`. A lista completa, com o uso de cada um, está em [Base técnica](../../../../03-arquitetura/ux-e-interface/design-system.md#base-técnica). Os estados que eles mostram vêm do [vocabulário de estados](../../../../03-arquitetura/ux-e-interface/vocabulario-de-estados.md).
- Identidade visual: especificação do tema da marca, que troca o tema neutro quando o MS-91 fechar: os valores primitivos do tema, a partir da cor primária e da tipografia que a marca entregar, com os pares de cor dentro dos limites AA de [Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações). A aplicação no arquivo de tema do console é do [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md) (atribuído na revisão de 24/11/2026). O que a marca precisa entregar está em [Identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual). É a dependência que não bloqueia os componentes.
- Acessibilidade AA verificada nos componentes (F-BAS-01, em [Plataforma e console](../../../../02-requisitos/catalogo-de-features/plataforma-e-console.md); NFR-13, em [requisitos não funcionais](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)): contraste de texto, borda, ícone e anel de foco dentro dos limites de [Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações), foco visível, alvo de toque e estado sempre com texto e ícone, conforme [Acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade). Antes do código, o AA dos pares é a razão de contraste calculada e registrada na tabela de pares de [Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações), e o foco, o alvo de toque e o rótulo ficam na ficha de cada componente; o script do MS-30 automatiza a mesma conta (decidido em 25/11/2026).

A entrega segue a ordem do PROJ-3a: fundações, tema neutro e componentes base antes do MS-30; componentes de domínio área por área, antes de o PROJ-3a construir a área. Os docs não mapeiam cada componente de domínio para uma área: a divisão fica nas issues por área deste milestone no Linear (decidido em 25/11/2026).

## Pronto quando

Detalha a parte deste milestone no critério de pronto do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto), que prevalece em divergência.

- Fundações do design system (tokens, tipografia, espaçamento, tons de estado), tema neutro provisório, só claro (DEC-39), e especificação dos componentes base estão prontos antes do MS-30 (gate do MS-93 e critério de pronto b do roadmap).
- Os componentes base e de domínio de cada área estão especificados antes de o PROJ-3a construir a área (critério de pronto b do roadmap).
- Os pares de cor do tema neutro, com a razão de contraste calculada na tabela de pares, e as fichas dos componentes especificados cumprem os limites AA de [Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações) (NFR-13). Cada parte tem a sua issue fechada no Linear, apontando para o commit ou PR que atualizou o doc.
- A marca entra só pelo arquivo de tema, sem alterar componente. O tema da marca está especificado a tempo de o [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md) aplicá-lo no console antes do início do piloto em staging; sem a decisão de marca, o piloto segue com o tema neutro (critério de pronto b do roadmap).
- Nenhum token, cor, fonte ou componente vem da v0.

## Fora do escopo

- Implementação do design system em código: é esforço de dev, contado no PROJ-3a ([MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md)). Aplicar o tema da marca no arquivo de tema do console também é esforço de dev: [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md) (atribuído na revisão de 24/11/2026).
- Script de contraste que lê o arquivo de tema e lint que barra cor literal fora dele, os dois no CI ([Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações)): são código, entregues no [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md). Aqui a acessibilidade AA é verificada na especificação dos componentes.
- Documentação viva dos componentes (proposta de Storybook ou página interna `/_ui`): a escolha é feita no MS-30 ([Base técnica](../../../../03-arquitetura/ux-e-interface/design-system.md#base-técnica)).
- Decisão de marca (nome, logotipo, cor primária, tipografia, tom de voz): [MS-91](ms-91-decisao-de-marca.md) (DEC-03, aberto).
- Tema escuro: só tema claro no lançamento (DEC-39, 10/11/2026). Aqui entra só a variante escura dos tokens semânticos na especificação. Ligar o tema escuro fica no [PROJ-6](../../6-p2/proj-6-otimizacao-e-integracoes/README.md), P2, sob demanda e sem milestone próprio, depois da marca e com os pares passando no script de contraste ([Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações)) (atribuído na revisão de 24/11/2026).
- Telas, fluxos, vocabulário e padrões de estado: [MS-92](ms-92-produto-e-ux.md).
- Testes de acessibilidade em tela construída (axe no CI, teclado e leitor de tela): rodam sobre as telas do PROJ-3a ([Acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade)).
