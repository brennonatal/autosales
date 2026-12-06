---
id: PROJ-0
kind: project
title: Foundation
status: planned
initiative: INI-1
milestones:
  - MS-00
  - MS-01
  - MS-02
  - MS-03
  - MS-04
  - MS-05
  - MS-06
  - MS-07
  - MS-08
depends_on:
  - MS-94  # tabelas de identidade e tenancy fechadas; o fino está no MS-04 e no MS-05, o resto do PROJ-0 não espera
blocked_by:
  - VER-75  # preços GCP para a estimativa do PROJ-0
  - VER-76  # plano do Linear antes de abrir issues
  - VAL-02  # estimativa de custos fechada no fim
---

# PROJ-0 Foundation

Iniciativa: [Fundação](../README.md).

Parte de [Planejamento](../../../README.md), que traz a hierarquia, as [convenções](../../../README.md#convenções) (ID, tipo, features, requisitos, dependências) e a [cobertura do PRD](../../../README.md#cobertura-do-prd). Sequência e estimativas em [roadmap.md](../../../roadmap.md).

O [MS-00](ms-00-higiene-do-legado.md) é deste projeto nos docs, mas no Linear vai para o projeto permanente ([linear.md](../../../linear.md#ms-00-no-projeto-permanente)).

Um arquivo por milestone, com tipo, features e requisitos na tabela de campos e, depois dela, as seções objetivo, entregas, pronto quando e fora do escopo ([seções do milestone](../../../README.md#seções-do-milestone)). As dependências ficam no frontmatter.

| ID | Milestone |
|---|---|
| [MS-00](ms-00-higiene-do-legado.md) | Higiene do legado |
| [MS-01](ms-01-monorepo.md) | Monorepo |
| [MS-02](ms-02-infra-gcp-com-terraform.md) | Infra GCP com Terraform |
| [MS-03](ms-03-ci-cd.md) | CI/CD |
| [MS-04](ms-04-auth-e-rbac.md) | Auth e RBAC |
| [MS-05](ms-05-tenancy-e-banco.md) | Tenancy e banco |
| [MS-06](ms-06-outbox-filas-e-jobs-agendados.md) | Outbox, filas e jobs agendados |
| [MS-07](ms-07-observabilidade-base.md) | Observabilidade base |
| [MS-08](ms-08-segredos-e-credenciais-por-tenant.md) | Segredos e credenciais por tenant |
