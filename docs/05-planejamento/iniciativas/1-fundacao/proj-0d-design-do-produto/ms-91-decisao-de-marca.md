---
id: MS-91
kind: milestone
title: Decisão de marca
status: planned
project: PROJ-0d
initiative: INI-1
depends_on: []
blocked_by: []
resolves:
  - DEC-03  # marca definitiva do produto novo
---

# MS-91 Decisão de marca

Milestone do projeto [PROJ-0d Design do produto](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Design |
| Features | — |
| Requisitos | NFR-13 |

## Objetivo

O dono do produto decide a marca do produto novo: nome, logotipo, cor primária, tipografia e tom de voz (DEC-03, aberto). Ele mesmo produz os itens, como o logotipo e a escala de cor, com agentes de IA e sem designer separado (DEC-02, 10/11/2026, em [decisões resolvidas](../../../../pendencias/resolvidas/decisoes.md)). Glow Hub, marca da v0, não é reusado ([ADR 0005](../../../../adr/0005-codinome-neutro.md)). O milestone tem prazo no início do piloto em staging (PROJ-3b), para a equipe da clínica piloto treinar com a aparência final ([R-24](../../../riscos.md#registro)). O piloto em staging, com número de teste e antes do go-live, é entrega do [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md). Até lá, o console usa o tema neutro provisório e o design system não fica bloqueado.

## Entregas

A lista do que a decisão de marca precisa entregar, com o requisito de cada item, tem dono em [UX e interface, identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual). Todos os itens são decisão do dono (DEC-03, aberto, em [decisões](../../../../pendencias/decisoes.md)). A marca aparece só em interface, e-mails, templates de mensagem e docs de produto, e entra por configuração e por um arquivo de tema, não por código ([ADR 0005](../../../../adr/0005-codinome-neutro.md)).

- Nome do produto. É o nome que falta no cabeçalho do [PRD](../../../../02-requisitos/system-prd.md), que hoje diz "nome pendente (DEC-03)". O codinome `autosales` continua em código e infra ([ADR 0005](../../../../adr/0005-codinome-neutro.md)).
- Logotipo: SVG, versão monocromática e versão reduzida para ícone de 32px ([identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual)).
- Cor primária: escala de 50 a 950 em que o tom de ação passa AA sobre o fundo claro, 4.5:1 para o texto do botão ([identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual); NFR-13, em [requisitos não funcionais](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)).
- Tipografia: família para a interface e, se o dono quiser, uma de display só para site e materiais. Os critérios da família de interface estão nas [fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações). A paleta e as fontes da v0 são uma opção a avaliar, não o padrão ([ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md)).
- Tom de voz: base para os textos de interface e para os pontos de partida da persona ([identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual)).

## Pronto quando

- O dono decidiu nome, logotipo, cor primária, tipografia e tom de voz, e cada item atende ao requisito da tabela de [identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual).
- A decisão está registrada nos docs donos, sem ADR nova (decidido em 25/11/2026). O nome vai em [visão, Marca e codinome](../../../../00-visao/visao-da-plataforma.md#marca-e-codinome), no [glossário](../../../../00-visao/glossario.md#nomes) e no cabeçalho do [PRD](../../../../02-requisitos/system-prd.md). Logotipo, escala de cor, tipografia e tom de voz vão em [identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual). O ponto a validar da marca está marcado como feito, com link, no [ADR 0005](../../../../adr/0005-codinome-neutro.md#pontos-a-validar) e no [ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md#pontos-a-validar). A DEC-03 está com status Decidido e em [decisões resolvidas](../../../../pendencias/resolvidas/decisoes.md), com link para esses docs, como pedem as [regras das pendências](../../../../pendencias/README.md#regras), e saiu do `resolves` deste milestone.
- A decisão saiu até o início do piloto em staging (MS-36), como pede o gate do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto). Sem ela, o piloto e o go-live seguem com o tema neutro ([R-24](../../../riscos.md#registro)).

## Fora do escopo

- Domínio e nome do app OAuth. Não esperam a marca: o domínio é provisório e neutro, congelado até depois do PROJ-3 (DEC-04, 10/11/2026). O nome do domínio é a VER-54 (aberta), e o registro acontece no [MS-02](../proj-0-foundation/ms-02-infra-gcp-com-terraform.md), antes do load balancer do PROJ-0 e da verificação do Google no PROJ-1 ([roadmap](../../../roadmap.md#proj-0d-design-do-produto)).
- Tema neutro provisório, fundações e componentes do design system: [MS-93](ms-93-design-system-e-identidade-visual.md). Os componentes são feitos sobre o tema neutro e a marca entra depois por um arquivo de tema, sem mexer em componente.
- Troca do tema neutro pelo tema da marca: a especificação do tema é do [MS-93](ms-93-design-system-e-identidade-visual.md), que tem este milestone como dependência que não bloqueia; a aplicação no console é do [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md) (atribuído na revisão de 24/11/2026). Aqui sai só a decisão.
- Implementação do design system em código: [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md), no PROJ-3a.
- Tema escuro: só tema claro no lançamento; o escuro vem depois da marca (DEC-39, 10/11/2026), no [PROJ-6](../../6-p2/proj-6-otimizacao-e-integracoes/README.md), P2, sob demanda e sem milestone próprio (atribuído na revisão de 24/11/2026).
