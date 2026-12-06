---
id: PROJ-4a
kind: project
title: Self-service
status: planned
initiative: INI-4
milestones:
  - MS-40
  - MS-41
  - MS-42
  - MS-43
depends_on:
  - PROJ-3a
  - PROJ-3b
blocked_by:
  - VAL-70  # cenários de falha parcial do critério de liberação do PRD 13.1
---

# PROJ-4a Self-service

Iniciativa: [P0 lançamento](../README.md). Projetos do grupo PROJ-4: PROJ-4a Self-service (este) e [PROJ-4b Recursos de lançamento](../proj-4b-recursos-de-lancamento/README.md).

Parte de [Planejamento](../../../README.md), que traz a hierarquia, as [convenções](../../../README.md#convenções) (ID, tipo, features, requisitos, dependências) e a [cobertura do PRD](../../../README.md#cobertura-do-prd). Sequência e estimativas em [roadmap.md](../../../roadmap.md).

Núcleo do PROJ-4: a clínica nova entra sozinha, conecta o número e paga. O critério de pronto do PROJ-4 é um só e está no [roadmap](../../../roadmap.md).

Um arquivo por milestone, com tipo, features e requisitos na tabela de campos e as seções objetivo, entregas, pronto quando e fora do escopo ([seções do milestone](../../../README.md#seções-do-milestone)). As dependências ficam no frontmatter.

| ID | Milestone |
|---|---|
| [MS-40](ms-40-onboarding-self-service.md) | Onboarding self-service |
| [MS-41](ms-41-embedded-signup-e-tech-provider.md) | Embedded Signup e Tech Provider |
| [MS-42](ms-42-billing-e-uso.md) | Billing e uso |
| [MS-43](ms-43-lgpd-e-seguranca-pre-lancamento.md) | LGPD e segurança pré-lançamento |

## Critério de pronto sem milestone

Dois itens do critério de pronto do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público) são do grupo e não cabem em um milestone: só dá para conferi-los com os milestones do PROJ-4a e do PROJ-4b prontos, antes de abrir o cadastro. Ficam no projeto, sem milestone (revisão de 25/11/2026). Quem confere é o dev único, que é o dono (DEC-01 e DEC-02, em [decisões resolvidas](../../../../pendencias/resolvidas/decisoes.md)), e a conferência fica numa issue do projeto, sem milestone e com data ([Linear, issue sem milestone](../../../linear.md#issue-sem-milestone)).

- **Critério de liberação do [PRD 13.1](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#131-matriz-mínima).** Tem quatro partes. Nenhum bug P0 aberto de segurança, perda de dados, cobrança incorreta ou ação externa não autorizada. Cenários de falha parcial demonstrados em staging: quais cenários valem para o lançamento está em aberto na VAL-70 ([validações](../../../../pendencias/validacoes.md)). Runbooks acessíveis: R1 a R4, R6 a R8, R11 e o de restore vêm do [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md), o R8 é atualizado no [MS-43](ms-43-lgpd-e-seguranca-pre-lancamento.md), o R10 é do [MS-42](ms-42-billing-e-uso.md) e a parte de nota de voz do R9, do [MS-47](../proj-4b-recursos-de-lancamento/ms-47-nota-de-voz-e-vozes-prontas.md) ([runbooks](../../../../04-infra/observabilidade.md#runbooks)). Política de privacidade, integrações e consentimento revisados: MS-43, com a JUR-18.
- **Itens 1 a 10 da [Definition of Done](../../../../02-requisitos/system-prd/17-definition-of-done.md) do P0**, exceto o item 8 na parte de campanha. No P0 lançamento mudam o item 1 (criar o tenant e configurar sem suporte de engenharia, [MS-40](ms-40-onboarding-self-service.md)), o item 3 (ativação do WhatsApp pelo Embedded Signup, [MS-41](ms-41-embedded-signup-e-tech-provider.md)) e o item 7 (lembrete automático de consulta, [MS-26](../proj-4b-recursos-de-lancamento/ms-26-lembrete-de-consulta-ao-paciente.md)). Os demais chegam do P0 técnico e do Piloto e são conferidos de novo aqui, com o cadastro aberto.

O objetivo do grupo no roadmap, "clínica nova se cadastra, configura, paga e conecta o WhatsApp sem a engenharia", é demonstrado de ponta a ponta aqui, na conferência da Definition of Done: os itens 1 e 3 conferidos juntos, com o cadastro aberto, mais os itens do roadmap (signup até `active`, Embedded Signup e checkout). Cada milestone demonstra a sua parte: o MS-40, os passos 1 a 7 do [fluxo 1](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#1-cadastro-self-service-até-a-primeira-conversa-no-simulador); o MS-41, a ativação com conta cortesia; o MS-42, a ativação por pagamento com o WhatsApp conectado por qualquer modo. A demonstração do projeto junta os passos 1 a 9 com uma conta criada em `/signup` que conecta pelo Embedded Signup, paga pelo checkout, publica a primeira configuração com o gate de eval (DEC-16) e chega a `active`.
