---
id: MS-55
kind: milestone
title: Recomendação por capacidade agregada
status: planned
project: PROJ-5a
initiative: INI-5
depends_on:
  - MS-21
  - MS-54
blocked_by: []
---

# MS-55 Recomendação por capacidade agregada

Milestone do projeto [PROJ-5a Campanhas Meta](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-MKT-10 |
| Requisitos | SYS-MKT-10 |

## Descrição

Capacidade livre de agenda por serviço e período, sem identificar pacientes, alimentando o planner. `marketing` não importa `scheduling`: o entrypoint lê `scheduling.public.free_capacity()` e passa o agregado a `marketing.public` ([composições no entrypoint](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência))
