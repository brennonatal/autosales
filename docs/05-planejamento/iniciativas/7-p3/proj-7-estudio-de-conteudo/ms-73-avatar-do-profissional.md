---
id: MS-73
kind: milestone
title: Avatar do profissional
status: proposed  # DEC-62
project: PROJ-7
initiative: INI-7
depends_on:
  - MS-72
blocked_by:
  - DEC-63  # fornecedor de avatar
  - DEC-64  # voz do avatar
  - JUR-30  # rosto e voz do profissional
  - JUR-31  # publicidade com conteúdo gerado por IA
  - JUR-32  # fornecedor de avatar
  - VER-64  # itens não confirmados dos fornecedores
  - VAL-49  # piloto de geração de mídia
---

# MS-73 Avatar do profissional

Milestone do projeto [PROJ-7 Estúdio de conteúdo](README.md), iniciativa [P3](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-CNT-05, F-PRV-09 |
| Requisitos | SYS-CNT-05, AT-31 |

## Descrição

`avatar_profiles` e a finalidade de avatar em `likeness_consents` (a tabela nasce no MS-70): termo, gravação de consentimento, step-up, vídeo de cadastro no bucket de biometria (`voice`, prefixo `avatar/`); vídeo com avatar; revogação com exclusão no fornecedor e tarefa sobre o publicado (item `avatar_content_review` em [`work_items`](../../../../03-arquitetura/modelo-de-dados/crm.md#work_items), aberto na mesma transação da revogação; [composições](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência), proposta, ACE-29); cron de órfãos (`voice-orphan-sweep` passa a apagar também avatar sem perfil ativo). Bucket e cron nascem com o clone de voz (MS-59, PROJ-5d); se o clone não existir, este milestone os cria (topologia: [bucket](../../../../04-infra/gcp-topologia.md#cloud-storage) e [cron](../../../../04-infra/gcp-topologia.md#cloud-scheduler)). Voz em DEC-64; JUR-30 bloqueia o milestone
