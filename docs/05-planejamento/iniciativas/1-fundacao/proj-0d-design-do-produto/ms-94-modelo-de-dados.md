---
id: MS-94
kind: milestone
title: Modelo de dados
status: planned
project: PROJ-0d
initiative: INI-1
depends_on:
  - MS-90  # para as partes de domínio
blocked_by:
  - VER-13  # encaixe define o EXCLUDE de appointments
  - VER-07  # uso real orienta as partes de domínio
---

# MS-94 Modelo de dados

Milestone do projeto [PROJ-0d Design do produto](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Design |
| Features | Base de todas |
| Requisitos | SYS-ID-02 (desenho no schema; aceite no MS-04 e no MS-05), NFR-06 (desenho no schema; medido no MS-05) |

## Objetivo

Fechar o [Modelo de dados](../../../../03-arquitetura/modelo-de-dados.md), a fonte de verdade das tabelas, colunas, estados e índices do Postgres da plataforma, desenhado do zero ([ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Serve a quem implementa o banco: o MS-05 (tenancy) e o MS-04 (identidade) no PROJ-0, e depois os módulos do PROJ-1. Por isso é entregue em duas partes. Identidade e tenancy vêm primeiro, porque o MS-04 e o MS-05 dependem delas. As partes de domínio vêm durante o PROJ-0, depois da discovery (MS-90), e são gate do PROJ-1.

## Entregas

O modelo e os desvios de estado em relação ao PRD já foram aceitos (ACE-03 e ACE-04, 10/11/2026, em [aceites resolvidos](../../../../pendencias/resolvidas/aceites.md)). Este milestone fecha o que ficou em aberto e mantém o documento como base do schema.

Além das respostas da VER-07 e da VER-13 (e do ADR do encaixe, se houver), o que resta são as issues que sobrarem da issue de documentação do Kickoff, que viram issues deste milestone ([encerramento do Kickoff](../../../linear.md#encerramento-do-kickoff)). Não há outro trabalho previsto nem aceite novo (decidido em 25/11/2026).

- Parte 1, identidade e tenancy: tabelas do contexto [Identity e tenancy](../../../../03-arquitetura/modelo-de-dados/identity-e-tenancy.md) fechadas (`tenants`, `users`, `memberships`, `invitations` e as demais do contexto), antes do MS-05 e do MS-04.
- Parte 2, domínio: tabelas dos demais contextos fechadas, um arquivo por contexto, conforme o [mapa de contextos](../../../../03-arquitetura/modelo-de-dados.md#mapa-de-contextos), com o módulo dono de cada um. O uso real das clínicas, levantado na discovery (MS-90, VER-07 em [verificações](../../../../pendencias/verificacoes.md)), orienta esta parte. As tabelas de plataforma que o PROJ-0 cria (MS-05, MS-06 e MS-08, listadas em Fora do escopo) não dependem da discovery: o desenho delas está aceito no ACE-03, e o que segue em aberto nelas tem pendência própria no `blocked_by` do milestone que as cria e fecha lá. A parte 2 não as reabre e revisa só as tabelas de negócio, e esses milestones não esperam por ela (decidido em 25/11/2026).
- Convenções do schema e classificação de dados aplicadas a toda tabela: colunas padrão, PK `(tenant_id, id)`, FK composta que faz a referência a outro tenant falhar no banco, enum como `text` + `CHECK`, classificação (PII, SAÚDE etc.) e classe de retenção. Detalhe em [Convenções deste schema](../../../../03-arquitetura/modelo-de-dados.md#convenções-deste-schema). É a base de dados do isolamento entre clínicas (SYS-ID-02, em [requisitos funcionais](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md); NFR-06, em [requisitos não funcionais](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)).
- Estados e enums: valores de `CHECK` e state machines de todos os contextos, em [Estados e enums](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md). Os desvios em relação ao PRD estão aceitos (ACE-04, 10/11/2026): `qualified` e `won` novos, `needs_human` sai, `booked` é reserva verificada, `attendance_confirmed` é presença, status de entrega sem regressão. Detalhe em [Oportunidade](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#oportunidade).
- Particionamento e expurgo: plano por tabela de alto volume. No volume do P0 nenhuma tabela é particionada, e o desenho deixa a partição possível sem reescrever dados. Detalhe em [Volume, particionamento e expurgo](../../../../03-arquitetura/modelo-de-dados.md#volume-particionamento-e-expurgo).
- `EXCLUDE` de sobreposição em [`appointments`](../../../../03-arquitetura/modelo-de-dados/agenda.md#appointments) fechado. A restrição impede duas reservas vivas sobrepostas no mesmo profissional e está aceita em ACE-03. Falta saber se as clínicas marcam encaixe de propósito (VER-13, respondida pelo MS-90). Se marcam, o encaixe vira flag do serviço e entra por ADR. O ADR é escrito neste milestone, na parte 2 (atribuído na revisão de 24/11/2026): próximo número livre em [`docs/adr/`](../../../../adr/README.md), com o ajuste da constraint em [`appointments`](../../../../03-arquitetura/modelo-de-dados/agenda.md#appointments) e o campo do serviço no doc dono que o ADR indicar (tabela [`services`](../../../../03-arquitetura/modelo-de-dados/configuracao-da-clinica.md#services) ou `services[]` em [Configurações](../../../../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md)). Se o ADR ficar como Proposta, o aceite dele entra em [aceites](../../../../pendencias/aceites.md) com o próximo ID livre, citado no `blocked_by` do MS-21. Se não marcam, não há ADR e a constraint fica como está.
- Desvios do PRD 5.2 registrados em [Diferenças para a versão anterior](../../../../03-arquitetura/modelo-de-dados.md#diferenças-para-a-versão-anterior-de-dados-e-tenancy) (ACE-03): `tenants` sem `plan_id`, tabelas que saem para o release de configuração, renomeações, `EXCLUDE` no lugar de advisory lock.

No Linear, a proposta é este milestone virar dois, um por parte: `MS-94 Identidade e tenancy` e `MS-94 Domínio` ([linear.md](../../../linear.md#ms-32-e-ms-94-em-vários-milestones)).

## Pronto quando

Detalha a parte deste milestone no critério de pronto do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto), que prevalece em divergência.

- As tabelas de identidade e tenancy estão fechadas antes do início do MS-05 e do MS-04 (gate da parte 1 no roadmap).
- As partes de domínio estão fechadas durante o PROJ-0, depois da discovery (MS-90) e antes do PROJ-1 (gate da parte 2 no roadmap).
- O [Modelo de dados](../../../../03-arquitetura/modelo-de-dados.md) segue aceito como fonte do schema, com os desvios do PRD 5.2 (ACE-03) e os desvios de estado (ACE-04), ambos de 10/11/2026 (critério de pronto a do roadmap).
- A VER-13 está respondida em [verificações](../../../../pendencias/verificacoes.md) e o `EXCLUDE` de `appointments` reflete a resposta: mantido como está, ou com o encaixe como flag do serviço, por ADR. Se a resposta for sim, o ADR do encaixe está escrito e os docs donos que ele tocar trazem a flag (atribuído na revisão de 24/11/2026).
- A VER-07 está respondida e o que ela mudou nas partes de domínio está no modelo.
- Toda tabela de tenant do modelo segue as [convenções do schema](../../../../03-arquitetura/modelo-de-dados.md#convenções-deste-schema) (`tenant_id`, PK e FK compostas), de modo que o MS-05 possa provar o isolamento (SYS-ID-02, NFR-06).

## Fora do escopo

- Criar as tabelas, as migrações, a RLS e os testes cross-tenant que medem o NFR-06: [MS-05](../proj-0-foundation/ms-05-tenancy-e-banco.md). Memberships e RBAC na `api` (aceite do SYS-ID-02): [MS-04](../proj-0-foundation/ms-04-auth-e-rbac.md). Aqui as tabelas são só desenhadas. Do contexto Identity e tenancy, o MS-05 cria `tenants`, `users`, `memberships`, `invitations`, `platform_roles` e `support_grants`; `user_preferences` é criada no [MS-31](../../2-p0-tecnico/proj-3a-console-novo/ms-31-inbox-com-realtime.md) e `product_feedback`, no [MS-44](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-44-recursos-da-v0-no-p0-lancamento.md), cada uma com a sua feature (atribuído na revisão de 24/11/2026).
- Convenções gerais, RLS, papéis de banco, funções cross-tenant, realtime e política de retenção: ficam fora do Modelo de dados, em [Dados e tenancy](../../../../03-arquitetura/dados-e-tenancy.md). Esse desenho não tem milestone de design (atribuído na revisão de 24/11/2026). RLS, papéis de banco e funções cross-tenant estão decididos ([ADR-0007](../../../../adr/0007-cloud-sql-postgres-e-rls.md), aceito em ACE-02, 10/11/2026); o [MS-05](../proj-0-foundation/ms-05-tenancy-e-banco.md) implementa e fecha o que segue em aberto: validação em instância real (VAL-04), timeouts por papel (ACE-37) e pgAudit por usuário humano (ACE-43); a policy em `outbox.kind` (ACE-43) é do [MS-06](../proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md), com a tabela. A política de retenção ([ADR-0019](../../../../adr/0019-retencao-e-dados-sensiveis.md), em aberto; prazos na JUR-12) fecha no [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md). Aqui entra só a classe de retenção de cada tabela.
- Implementar as tabelas dos demais contextos: o milestone que entrega o módulo de cada uma. Ainda no PROJ-0, o [MS-05](../proj-0-foundation/ms-05-tenancy-e-banco.md) cria `audit_logs`, `feature_flags` e `feature_flag_targets`, o [MS-06](../proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md) cria `outbox`, `consumer_dedup`, `idempotency_keys`, `domain_events`, `scheduled_jobs` e `cron_runs`, e o [MS-08](../proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md) cria `integration_credentials`; as demais vêm do PROJ-1 em diante, cada módulo com as suas.
- Implementar o encaixe, se o ADR existir: a constraint é do [MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md) e os serviços na configuração publicada são do [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md). Aqui saem só a decisão e o desenho.
- Conteúdo e validação do documento de configuração (JSONB do release): [MS-95](ms-95-modelo-de-configuracao.md), em [Configurações](../../../../03-arquitetura/configuracoes.md).
- Entrevistar as clínicas e responder VER-07 e VER-13: [MS-90](ms-90-discovery-com-as-clinicas-atuais.md). Este milestone usa a resposta.
- Rótulo e tom de cada estado na interface: [MS-92](ms-92-produto-e-ux.md), em [Vocabulário de estados](../../../../03-arquitetura/ux-e-interface/vocabulario-de-estados.md).
- Itens que o modelo lista em [Em aberto](../../../../03-arquitetura/modelo-de-dados.md#em-aberto) e que dependem de revisão jurídica (`JUR-*`) ou de aceite de proposta (voz em ACE-28, Estúdio de conteúdo do P3 em ACE-29, precificação do P1 em ACE-30, DRE gerencial do P1 em ACE-31, edição de vídeo do P3 em ACE-32): fecham com a pendência de cada um, não neste milestone.
