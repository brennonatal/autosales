---
id: MS-22
kind: milestone
title: CRM completo
status: planned
project: PROJ-2
initiative: INI-2
depends_on:
  - MS-14
soft_depends_on:
  - MS-12  # só a origem: chamada record_touch no handler inbound-process
  - MS-13  # só a origem declarada: tool update_opportunity
blocked_by: []
---

# MS-22 CRM completo

Milestone do projeto [PROJ-2 Agenda + CRM](README.md), iniciativa [P0 técnico](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | v0 (referência) |
| Features | F-CRM-01 a F-CRM-07, F-IAG-06 (origem declarada) |
| Requisitos | SYS-CRM-02 a SYS-CRM-05, SYS-MKT-03, PRD 10.2 (coleta mínima do contato, F-CRM-02) |

## Objetivo

Quando este milestone termina, o backend do CRM está completo: a clínica tem funis com etapas próprias, cada oportunidade guarda sua linha do tempo com ator e causa, cada lead tem a origem gravada e os contatos podem ser listados, buscados, criados e editados. Serve ao dono e à equipe, que acompanham o lead do primeiro contato até a consulta, e ao sistema, que move a oportunidade sem ação manual. Vem depois do MS-14, que criou só o mínimo de CRM que as tools do agente exigem, e antes do MS-24 e do MS-32, que usam funis, timeline e origem nas métricas e nas telas.

A capacidade existe na v0 e serve de referência, sem herdar schema nem tela ([funcionalidades da v0, tela CRM](../../../../01-estado-atual/funcionalidades-atuais.md#operação)).

## Entregas

- Contatos (F-CRM-01, SYS-CRM-03): listar, buscar, criar e editar contatos, com conversas, agendamentos, oportunidades e linha do tempo no detalhe ([catálogo](../../../../02-requisitos/catalogo-de-features/crm-e-automacoes.md#contatos-e-crm-crm)). Um contato pode ter várias conversas e agendamentos sem perder histórico ([PRD 3.5](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#35-crm-e-automações)). Tabela [`contacts`](../../../../03-arquitetura/modelo-de-dados/crm.md#contacts), criada no MS-14, com busca parcial por nome. Rota proposta `GET /v1/contacts` ([PRD 6.2](../../../../02-requisitos/system-prd/06-apis-e-tools.md#62-superfície-de-api-proposta)).
- Dados do contato (F-CRM-02): só o mínimo necessário (nome de preferência, canal, interesse). Campo extra só por clínica, em [`privacy.contact_optional_fields`](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#consentimento-e-privacidade-privacy), com base legal. Observações viram [`notes`](../../../../03-arquitetura/modelo-de-dados/crm.md#notes), classe SAÚDE. CPF, RG e endereço ficam fora do schema (DEC-10 e JUR-05, decididos em 10/11/2026; [ADR 0019](../../../../adr/0019-retencao-e-dados-sensiveis.md)).
- Funis configuráveis (F-CRM-03, SYS-CRM-04): criar funis com etapas próprias, cada etapa mapeada para um estado canônico de oportunidade. A clínica nasce com um funil padrão, criado com o tenant no MS-14, e escolhe o funil que recebe os leads novos, em `crm.intake_funnel_id` ([Configurações, CRM](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#crm-crm)). Aqui entram criar e editar funis e etapas e a validação das etapas obrigatórias. Tabelas, etapas obrigatórias, funil padrão e regra de fallback de etapa em [`funnels` e `funnel_stages`](../../../../03-arquitetura/modelo-de-dados/crm.md#funnels-e-funnel_stages). Restrições aceitas em DEC-06 (10/11/2026).
- Quadro de oportunidades, no backend (F-CRM-04, SYS-CRM-02, SYS-CRM-04): consulta das oportunidades por etapa, com filtro por responsável, origem e serviço, e mudança de etapa. Etapa mapeada para estado que vem da agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) recusa a mudança manual. Vale uma oportunidade aberta por contato e `won` só após comparecimento (DEC-06). A oportunidade não é fonte de verdade da agenda ([PRD 4.2](../../../../02-requisitos/system-prd/04-estados-e-fluxos.md#42-oportunidade); invariante 7 do [PRD, seção 0](../../../../02-requisitos/system-prd.md#0-decisões-arquiteturais-resumo-executivo)). Estados e transições em [Oportunidade](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#oportunidade) (ACE-04, 10/11/2026). Rotas `/v1/funnels` e `/v1/opportunities` ([PRD 6.2](../../../../02-requisitos/system-prd/06-apis-e-tools.md#62-superfície-de-api-proposta)).
- Aviso de mudança em tempo real (F-CRM-04): a mudança de oportunidade gera o evento `opportunity.updated`, que o Funil e o painel do contato consomem ([Frontend, SSE](../../../../03-arquitetura/frontend.md#inbox-em-tempo-real-sse)). Quem grava a mudança emite o aviso na mesma transação ([Realtime](../../../../03-arquitetura/dados-e-tenancy.md#realtime)); o stream SSE que o leva ao console é do MS-31.
- Ficha da oportunidade (F-CRM-05, SYS-CRM-05): serviço, valor estimado, objeção, data prevista e notas. O valor é guardado em unidade menor, nunca em float. Colunas em [`opportunities`](../../../../03-arquitetura/modelo-de-dados/crm.md#opportunities).
- Timeline com ator e causa (F-CRM-05, SYS-CRM-02): cada transição de estado e de etapa fica registrada com ator, horário e evento causador, na tabela append-only [`opportunity_state_history`](../../../../03-arquitetura/modelo-de-dados/crm.md#opportunity_state_history). A tabela é criada aqui. O MS-14 faz transições (criação da oportunidade, `update_opportunity`, `classify_outcome`) sem gravar histórico; este milestone passa a gravar uma linha em toda transição de estado e de etapa, inclusive nessas, e a partir daqui `state_changed_at`, `qualified_at` e `closed_at` de [`opportunities`](../../../../03-arquitetura/modelo-de-dados/crm.md#opportunities) são projeção síncrona do histórico, como no modelo (atribuído na revisão de 24/11/2026).
- CRM automático completo (F-CRM-06, SYS-CRM-02): resposta (a primeira troca leva `new` → `engaged`; decidido em 25/11/2026), agendamento, comparecimento e desfecho movem a oportunidade sem ação manual; etiqueta não move (decidido em 25/11/2026). Os estados de agenda da oportunidade são projeção de `appointments`: só mudam pelo consumidor idempotente dos eventos `appointment.*` ([Oportunidade](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#oportunidade)). Regra de negócio não mora em trigger de banco, como morava na v0 ([Backend, cobertura das capacidades da v0](../../../../03-arquitetura/backend-e-modulos.md#cobertura-das-capacidades-da-v0)). A base (contato novo gera oportunidade) veio do MS-14.
- Origem do lead (F-CRM-07, SYS-MKT-03): de onde veio cada lead (anúncio Meta com click id `ctwa_clid`, site, orgânico, contato ativo). Gravada uma vez por observação em [`attribution_touches`](../../../../03-arquitetura/modelo-de-dados/analytics-e-projecoes.md#attribution_touches), módulo `analytics`, e ligada à oportunidade por `origin_touch_id`. A coluna `opportunities.origin_touch_id` e a sua FK composta para `attribution_touches` entram na migração deste milestone, que cria a tabela de destino (`NOT VALID` e `VALIDATE`; [`opportunities`](../../../../03-arquitetura/modelo-de-dados/crm.md#opportunities); decidido em 25/11/2026). Sem origem observada fica `unknown`; nada é inferido. A gravação é o caso de uso `analytics.public.record_touch()`, chamado dentro do handler `inbound-process` do `worker`, na mesma transação do contato e da mensagem ([composições no entrypoint](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)). O handler vem do [MS-12](../proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md) sem essa chamada; este milestone entrega a tabela, o caso de uso e a chamada no handler (atribuído na revisão de 24/11/2026). O referral de Click-to-WhatsApp segue [Integrações, origem de anúncio](../../../../03-arquitetura/integracoes.md#origem-de-anúncio). Valores de origem em [`touch_source`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#analytics). Site e orgânico: no P0 só como origem declarada; a captura por UTM chega com o widget ([MS-64](../../6-p2/proj-6-otimizacao-e-integracoes/ms-64-widget-de-chat-web.md); decidido em 25/11/2026). Contato ativo: `record_touch()` aceita o toque `outbound` com `capture_method = staff_action` e `confidence = high`, gravado só se o contato ainda não tem toque; a chamada na nova conversa pela equipe é do [MS-31](../proj-3a-console-novo/ms-31-inbox-com-realtime.md) ([composições](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência); decidido em 25/11/2026).
- Origem declarada na conversa (F-IAG-06, F-CRM-07) (atribuído na revisão de 24/11/2026): quando o contato diz de onde veio, o caso de uso de `crm` por trás da tool `update_opportunity`, pelo argumento `stated_origin`, enum `touch_source` sem `unknown` (decidido em 25/11/2026; [PRD 6.4](../../../../02-requisitos/system-prd/06-apis-e-tools.md#64-interface-de-ferramentas-do-agente)), publica o evento `contact.origin_stated`, e um consumidor idempotente no `analytics` grava o toque em `attribution_touches` com `capture_method = message_text` e `confidence = low`. É observação, não inferência. O caso de uso vem do MS-14 e a tool do MS-13, os dois sem a origem; a publicação do evento, o consumidor e o ajuste da tool são deste milestone ([tools tipadas](../../../../03-arquitetura/agent-runtime.md#tools-tipadas), [Integrações, origem de anúncio](../../../../03-arquitetura/integracoes.md#origem-de-anúncio), [regras de dependência](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)).

Tudo fica no módulo `crm`, salvo a origem, que é do `analytics` (o `crm` só publica o evento da origem declarada) ([Backend e módulos](../../../../03-arquitetura/backend-e-modulos.md#módulos)).

## Pronto quando

- A clínica cria um funil com etapas próprias, mapeia cada etapa para um estado canônico e escolhe o funil de entrada. Funil ativo sem etapa para `new`, `engaged`, `booked`, `attended` ou `lost` é recusado ([`funnels` e `funnel_stages`](../../../../03-arquitetura/modelo-de-dados/crm.md#funnels-e-funnel_stages), DEC-06).
- Mover uma oportunidade para etapa de agenda é recusado, e a segunda oportunidade aberta do mesmo contato é recusada (regra verificável do SYS-CRM-04).
- `won` só é aceito a partir de `attended` (DEC-06).
- A timeline da oportunidade mostra as transições com ator, tempo e evento causador (SYS-CRM-02). Inclui as transições feitas pelas tools do agente (mover no funil e perda), cujos casos de uso vêm do MS-14 (atribuído na revisão de 24/11/2026).
- Um contato com várias conversas e agendamentos mantém todo o histórico (SYS-CRM-03).
- O valor da oportunidade nunca é float (SYS-CRM-05).
- Um lead que chega por anúncio Click-to-WhatsApp tem a origem gravada com o `ctwa_clid`. Um lead sem origem observada fica `unknown`, sem inferência (SYS-MKT-03).
- Um contato que diz na conversa de onde veio tem um toque gravado com `capture_method = message_text` e `confidence = low`; o evento repetido não grava o toque duas vezes (atribuído na revisão de 24/11/2026).
- Resposta (`new` → `engaged` na primeira troca), agendamento, comparecimento e desfecho movem a oportunidade sem ação manual (F-CRM-06).
- A parte deste milestone no critério de pronto do [PROJ-2](../../../roadmap.md#proj-2-agenda--crm) está atendida: funis configuráveis (F-CRM-03), origem do lead (incluindo `ctwa_clid`) e timeline. Das etiquetas, citadas no mesmo critério, as tabelas vêm do MS-14, e aplicar, remover e filtrar pelo console (F-ATD-10) é do MS-31. Nenhuma etiqueta move a oportunidade (decidido em 25/11/2026).

## Fora do escopo

- Prioridade do lead (F-ATD-15, SYS-CRM-06): MS-44, no P0 lançamento.
- Telas de contatos, funil, oportunidade e de funis e etapas (F-CRM-01 a F-CRM-05, F-CRM-07): MS-32. No P0 técnico o comportamento fica no milestone de backend e a tela, no de console ([convenções](../../../README.md#convenções)).
- Contato, oportunidade, funil e etapa e nome do lead no mínimo que as tools do agente exigem (SYS-CRM-01), e as tabelas de etiquetas: MS-14.
- Perda por inatividade (SYS-CRM-07, F-AUT-04): MS-23. Fila de trabalho (F-ATD-16): tabela `work_items` e casos de uso no MS-14; cada tipo de item no milestone que publica o fato (confirmação do dia seguinte e conversa sem resposta no MS-23).
- Registro de comparecimento e relatório por origem e marcos (F-ANL-05): MS-24.
- Meta CAPI: MS-25, no P0 lançamento. Atribuição de campanhas: MS-54, no P1.
- Painel do contato na conversa (F-ATD-13) e iniciar conversa a partir da oportunidade (F-ATD-09): MS-31; o restante do painel fica no MS-44.
- Pedido do titular (F-PRV-05), em que a exclusão anonimiza o contato: a rotina de anonimização (passos em [`contacts`](../../../../03-arquitetura/modelo-de-dados/crm.md#contacts)) e o registro em `data_subject_requests` são do [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md), no Piloto, e usam o `public.py` do `crm` (atribuído na revisão de 24/11/2026); o fluxo no console é do MS-43.
- Handler `inbound-process` (contato, janela de 24h, conversa e mensagem): [MS-12](../proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md). Aqui entra só a chamada de origem dentro dele.
