---
id: MS-64
kind: milestone
title: Widget de chat web
status: planned  # sob demanda
project: PROJ-6
initiative: INI-6
depends_on:
  - MS-13
blocked_by:
  - DEC-44  # escopo e esforço do milestone
---

# MS-64 Widget de chat web

Milestone do projeto [PROJ-6 Otimização e integrações](README.md), iniciativa [P2](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-IAG-13 |
| Requisitos | PRD 1.2, PRD 12.1 |

## Descrição

Bundle isolado para sites das clínicas com token de sessão assinado. O script sai do bucket público `autosales-{env}-widget`, em host próprio no Load Balancer, e só `/api/v1/widget/*` tem CORS, limitado às origens do tenant ([gcp-topologia](../../../../04-infra/gcp-topologia.md#cloud-storage), proposta). Sob demanda

Origem do lead pelo site (F-CRM-07, SYS-MKT-03): o widget grava o toque `website` com `capture_method = utm` a partir dos parâmetros UTM da página. Até aqui, site e orgânico só entram como origem declarada na conversa ([Integrações, origem de anúncio](../../../../03-arquitetura/integracoes.md#origem-de-anúncio); decidido em 25/11/2026).
