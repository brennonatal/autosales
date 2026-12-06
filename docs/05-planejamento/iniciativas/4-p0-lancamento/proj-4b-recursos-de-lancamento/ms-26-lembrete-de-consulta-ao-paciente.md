---
id: MS-26
kind: milestone
title: Lembrete de consulta ao paciente
status: planned
project: PROJ-4b
initiative: INI-4
depends_on:
  - MS-23  # regras comuns de automação
  - MS-24  # registro da confirmação de presença
  - MS-32  # telas Automações e Agenda, que recebem a parte deste milestone
  - MS-11  # adapter do WhatsApp, fixtures e teste de contrato estendidos aqui; envio pelo message-send-bulk
  - MS-12  # handler inbound-process, que recebe a resposta ao botão
  - MS-21  # cancelamento e remarcação que cancelam o job; scheduling.public
  - MS-06  # scheduled_jobs e sweep; o kind appointment_reminder entra no CHECK aqui (redundante: o MS-23 já espera o MS-06)
blocked_by:
  - ACE-34  # itens 3 e 5: jobs agendados e limites Meta
  - ACE-33  # item 5: idade máxima do lembrete (descarte depois do início da consulta)
  - JUR-09  # exceção ao opt-out e ao handoff para o lembrete transacional (SYS-AUT-04)
  - DEC-93  # casos de borda da criação do job: publicação com agendamentos futuros e passo já vencido
---

# MS-26 Lembrete de consulta ao paciente

Milestone do projeto [PROJ-4b Recursos de lançamento](README.md), iniciativa [P0 lançamento](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | v0 (referência) + Novo |
| Features | F-AUT-03, F-AGN-05 (fonte `contact_reply`) |
| Requisitos | SYS-AUT-01 (lembrete; fecha o aceite), SYS-AUT-02 (no lembrete), SYS-AUT-04 (opt-out comercial não bloqueia o lembrete transacional, conforme JUR-09), SYS-SCH-06 (lembrete; fecha o aceite), SYS-SCH-11 (fonte `contact_reply`), AT-16, NFR-15 (contract tests: template com botões e resposta ao botão) |

## Objetivo

Quando este milestone termina, o paciente com consulta marcada recebe pelo WhatsApp um lembrete automático antes da consulta, no fuso do agendamento, e confirma a presença com um toque no botão do próprio lembrete. A clínica liga o lembrete na configuração (ele nasce desligado) e deixa de depender só da confirmação manual da equipe na véspera. Vem depois do go-live da clínica piloto e até o lançamento público (DEC-17, 10/11/2026; [escopo, P0 lançamento](../../../../00-visao/escopo-e-fases.md#p0-lançamento-novas-clínicas-roadmap-proj-4--prd-m3-ajustado)): o piloto opera sem ele, e o milestone usa o que o P0 técnico já entregou, as regras comuns de automação do [MS-23](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md) e o registro da confirmação de presença do [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md).

## Entregas

O tipo é "v0 (referência) + Novo", pela regra feature a feature das [convenções](../../../README.md#convenções). Vem da v0, como referência, a confirmação de presença (F-AGN-05, "Sim" na coluna v0 do [catálogo](../../../../02-requisitos/catalogo-de-features/agenda.md#agenda-agn)): na v0 ela é manual, com uma tarefa criada na véspera para a equipe ([funcionalidades da v0](../../../../01-estado-atual/funcionalidades-atuais.md)). São novos o lembrete automático ao paciente (F-AUT-03, "Novo" no [catálogo](../../../../02-requisitos/catalogo-de-features/crm-e-automacoes.md#automações-e-relacionamento-aut)), que não existe na v0, e a confirmação gravada a partir da resposta do paciente. O milestone veio do PROJ-2 (DEC-17, em [decisões resolvidas](../../../../pendencias/resolvidas/decisoes.md)).

Lembrete de consulta (F-AUT-03), no módulo `messaging_automation` ([módulos](../../../../03-arquitetura/backend-e-modulos.md#módulos)):

- Chave `automations.appointment_reminder` (`enabled`, `offsets_min` com até 3 passos) com efeito no release publicado. Padrão: desligado, 1 lembrete 24 h antes (`[1440]`; DEC-17). Definição no [catálogo de configurações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#automações-automations).
- Job `appointment_reminder` em [`scheduled_jobs`](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs), um por agendamento e por passo, com `due_at` calculado no fuso do agendamento (SYS-AUT-01, [PRD 3.5](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#35-crm-e-automações)) e `dedup_key` `{kind}:{appointment_id}:{starts_at em epoch}:{step_id}` (formato em validação na VAL-22, que trava o MS-23). O kind entra aqui no CHECK de [`job_kind`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#automação-e-entrega), pela regra do milestone que produz o valor ([convenções do schema](../../../../03-arquitetura/modelo-de-dados.md#convenções-deste-schema)). A tabela, o cron `scheduled-jobs-sweep` e o `claim_due_jobs` já existem (MS-06).
- Cancelamento junto com a consulta (SYS-SCH-06, [PRD 3.4](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#34-scheduling)): agendamento cancelado cancela o job (`cancel_reason = appointment_cancelled`), inclusive quando o cancelamento vem do Google Calendar ([integrações](../../../../03-arquitetura/integracoes.md#comportamento)). Remarcação muda `starts_at`: o job antigo é cancelado e, se escapar, o handler o descarta porque o horário não confere. Com isto fecha o aceite do SYS-SCH-06, que o [MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md) deixou aberto na parte de lembrete.
- Handler do job, com as condições conferidas de novo no instante do envio (SYS-AUT-02): lê o release ativo na hora de executar (lembrete desligado ou passo removido cancela o job com motivo), relê o agendamento por `scheduling.public` ([regras de dependência](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)) e confere janela, template, opt-out e consentimento. Lembrete de consulta que já começou é descartado (`skipped`), pela idade máxima por kind ([outbox e filas](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas); proposta, ACE-33 item 5, em [aceites](../../../../pendencias/aceites.md)).
- Envio pelo template vinculado à finalidade `appointment_reminder` em `channels.template_bindings` ([canais e templates](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#canais-e-templates-channels)), pelo kind `message-send-bulk` na fila `outbound-bulk` ([Cloud Tasks](../../../../04-infra/gcp-topologia.md#cloud-tasks)), com o handler de envio do [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md). `result_message_id` liga o job à mensagem gerada.
- Regras comuns de automação do MS-23 aplicadas ao lembrete: `automations.enabled`, horário de silêncio (o job é adiado), teto de mensagens automáticas por contato por dia, exclusões, kill switch e suspensão em handoff ou pausa ([automações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#automações-automations), [handoff](../../../../03-arquitetura/agent-runtime.md#handoff)). Pela regra comum, com a conversa em handoff ou pausada o job do lembrete fica suspenso, sem cancelamento, e o opt-out cancela os jobs pendentes com motivo `opted_out`. Se o lembrete, como envio transacional, é exceção a alguma das duas regras, quem define é a política da JUR-09 ([jurídico](../../../../pendencias/juridico.md)), em aberto e que trava este milestone.
- Lembrete como envio transacional (SYS-AUT-04, [PRD 3.5](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#35-crm-e-automações)): o opt-out comercial não bloqueia o lembrete, conforme a política da JUR-09 (em aberto). É a parte do SYS-AUT-04 deste milestone; o consentimento mínimo veio do MS-23 e o consentimento por finalidade é do [MS-43](../proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md). O job nasce na reação do `messaging_automation` aos eventos `appointment.booked` e `appointment.rescheduled` ([PRD 6.5](../../../../02-requisitos/system-prd/06-apis-e-tools.md#65-eventos-de-domínio)), pelo padrão "evento no `worker` → `messaging_automation.public.schedule()`" das [composições no entrypoint](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência); este milestone acrescenta a linha à tabela. Como o opt-out comercial se distingue do total, e sob qual finalidade o lembrete sai, segue o parecer da JUR-09; o dado por finalidade já existe em [`contact_consents`](../../../../03-arquitetura/modelo-de-dados/privacidade.md#contact_consents). Se o parecer pedir consentimento por finalidade, o MS-43 passa a vir antes deste milestone, e a dependência soft do MS-43 no MS-26 é revista junto, para não formar ciclo. Os casos de borda da criação (publicação com agendamentos futuros já existentes e passo vencido no momento da reserva) estão em aberto na DEC-93.
- Template obrigatório: com `automations.appointment_reminder.enabled` ligado, a publicação exige o vínculo `appointment_reminder` com template `approved` e com os dois botões de resposta rápida ([templates obrigatórios](../../../../03-arquitetura/configuracoes/validacao-segredos-e-auditoria.md#validação)). A aprovação do template é da Meta, por conta de canal; sem ela a clínica não consegue ligar o lembrete. A clínica cria e submete o template pela tela de Templates (`/settings/templates`, F-CFG-12, [catálogo](../../../../02-requisitos/catalogo-de-features/configuracao-da-clinica.md); [templates](../../../../03-arquitetura/integracoes.md#templates)), na conta de canal dela; em staging, a engenharia submete o do número de teste pela mesma tela. Este milestone estende o cadastro (`message_templates.components`) e a tela de Templates do MS-32 com os botões de resposta rápida, como estende o adapter.
- Prioridade sobre o envio em lote (proposta, ACE-34 itens 3 e 5, que travam este milestone): `appointment_reminder` é kind de hora marcada, reivindicado antes do lote e sem teto por tenant no `claim_due_jobs` ([outbox e filas](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas)); no orçamento diário por número, o lote para em 80% do tier e o restante fica para lembretes e confirmações, e o lembrete segue saindo com `quality_rating` amarelo ou vermelho ([limites de envio da Meta](../../../../03-arquitetura/integracoes.md#limites-de-envio-da-meta)). Os dois mecanismos vêm do MS-06 e do MS-11; aqui o kind `appointment_reminder` entra na classe de hora marcada e fica fora do corte de lote. Valores de tier e de `quality_rating` a confirmar na VER-67 ([verificações](../../../../pendencias/verificacoes.md)), que trava o MS-11.
- Eventos de domínio `reminder.scheduled` e `reminder.sent`, que o [PRD 6.5](../../../../02-requisitos/system-prd/06-apis-e-tools.md#65-eventos-de-domínio) põe a partir do P0 lançamento.
- Sem reenvio em falha do `worker` (AT-16, [PRD 13.1](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#131-matriz-mínima)): a mensagem sai no máximo uma vez logicamente, com dedup por job e por chave de outbound ([idempotência](../../../../03-arquitetura/backend-e-modulos.md#idempotência), [ADR 0008](../../../../adr/0008-filas-outbox-cloud-tasks.md)).

Confirmação de presença pela resposta do paciente (F-AGN-05, fonte `contact_reply`; DEC-76, decidida em 25/11/2026, em [decisões resolvidas](../../../../pendencias/resolvidas/decisoes.md)):

- Envio do lembrete com os dois botões de resposta rápida do template vinculado a `appointment_reminder`, "Confirmo presença" e "Preciso remarcar" ([catálogo de configurações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#automações-automations)): no envio, cada botão leva um payload que identifica o agendamento (DEC-76; o formato do payload fica registrado nas fixtures deste milestone). O template com botões precisa de aprovação da Meta.
- Normalização no `channels`: a resposta ao botão vira conteúdo `interactive` ([`message_content_type`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#canais-e-mensagens)), com o payload.
- "Confirmo presença", na composição do `inbound-process` ([regras de dependência](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)): `scheduling.public` grava `attendance_confirmed_at` com `attendance_confirmation_source = contact_reply` ([`appointments`](../../../../03-arquitetura/modelo-de-dados/agenda.md#appointments)), pelo mesmo caso de uso da equipe, entregue no MS-24, e `crm.public` fecha o item `attendance_confirmation` aberto ([`work_items`](../../../../03-arquitetura/modelo-de-dados/crm.md#work_items)), na mesma transação. Só grava se o agendamento for do contato da conversa, estiver `confirmed` e ainda não tiver começado, em qualquer `ai_mode`. Não muda o estado da reserva (SYS-SCH-11) e não cria `attended`.
- "Preciso remarcar" segue como mensagem: vai para o agente, pelo fluxo de remarcação, ou para a equipe, conforme o `ai_mode` da conversa.
- Fixtures versionadas e teste de contrato do adapter do WhatsApp estendidos com o envio de template com botões e o webhook de resposta ao botão, com payload real anonimizado (NFR-15; [regras comuns](../../../../03-arquitetura/integracoes.md#regras-comuns), [cobertura do PRD](../../../README.md#cobertura-do-prd)).

Console (a partir do Piloto, cada milestone entrega a própria tela; [convenções](../../../README.md#convenções)):

- Lembrete de consulta na tela Automações (`/agent/automations` e `/agent/automations/[automationKey]`, [mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica)): estado, gatilho, passos e próximos envios, com ligar, desligar e editar os passos no rascunho ([inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#gerir)). A lista e as demais automações são do [MS-32](../../2-p0-tecnico/proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md).
- Ao cancelar um agendamento, os lembretes futuros dele somem da lista de próximos envios ([fluxo 3](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#3-agendar-remarcar-e-cancelar)). O horário aparece no fuso do agendamento ([i18n e textos](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#i18n-e-textos)).

Observabilidade:

- Nenhuma métrica, alerta ou dashboard novo: o milestone não tem linha na [cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade). O kind `appointment_reminder` entra, pela classe de hora marcada, no SLO "Entrega de lembretes" e no alerta "Lembretes atrasados" (`scheduled_jobs_overdue_total`, por `kind`), declarados no MS-07 ([SLOs](../../../../04-infra/observabilidade.md#slos), [alertas](../../../../04-infra/observabilidade.md#alertas)).

## Pronto quando

Parte do MS-26 no critério de pronto do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público): "Lembrete de consulta (DEC-17) [...] desligados por padrão; failover do worker de lembrete sem reenvio (AT-16, MS-26)" e as features P0 lançamento entregues. Em divergência, vale o roadmap.

- Num tenant novo `automations.appointment_reminder.enabled` está desligado e nenhum lembrete é enviado (DEC-17).
- Desligar o lembrete, ou remover um passo, e publicar cancela os jobs pendentes com motivo (`feature_disabled`, `step_removed`) quando eles vencem, e nada é enviado ([ciclo de vida](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md), [`scheduled_jobs`](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs)).
- Com o lembrete ligado e publicado, um agendamento gera 1 lembrete 24 h antes, calculado no fuso do agendamento, e o paciente o recebe pelo template com os dois botões (SYS-AUT-01, F-AUT-03).
- AT-16 passa: com falha do `worker` no meio do envio do lembrete, a mensagem sai no máximo uma vez ([PRD 13.1](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#131-matriz-mínima)).
- Com o `worker` reiniciado, os lembretes pendentes são retomados sem reenvio duplicado (SYS-AUT-01; com isto fecha o aceite).
- Com dois passos em `offsets_min`, o paciente recebe dois lembretes, cada um uma vez; um quarto passo é recusado na validação ([catálogo de configurações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#automações-automations)).
- Não há lembrete futuro para um agendamento com cancelamento confirmado, inclusive o cancelado no Google Calendar, e o lembrete de um agendamento remarcado sai só para o horário novo (SYS-SCH-06).
- Lembrete de agendamento cancelado não é enviado, e o de contato com opt-out também não: o opt-out cancela os jobs pendentes com motivo `opted_out` (SYS-AUT-02), salvo a exceção que a JUR-09 definir para o envio transacional.
- Lembrete de consulta que já começou termina `skipped` (proposta, ACE-33 item 5).
- O opt-out comercial não bloqueia o lembrete transacional, conforme a política da JUR-09 (SYS-AUT-04, parte deste milestone).
- Lembrete que vence dentro de `automations.quiet_hours` é adiado e sai depois do intervalo; com `automations.enabled` desligado ou com o kill switch ligado, não sai ([automações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#automações-automations)).
- Os eventos `reminder.scheduled` e `reminder.sent` são emitidos para o lembrete agendado e para o enviado ([PRD 6.5](../../../../02-requisitos/system-prd/06-apis-e-tools.md#65-eventos-de-domínio)).
- Publicar com o lembrete ligado e sem vínculo `appointment_reminder` aprovado, com os dois botões, é recusado na validação ([templates obrigatórios](../../../../03-arquitetura/configuracoes/validacao-segredos-e-auditoria.md#validação)).
- O toque em "Confirmo presença" grava `attendance_confirmed_at` com fonte `contact_reply`, fecha o item `attendance_confirmation` aberto e não muda `appointment_status`, com a conversa em `auto`, em handoff ou pausada (SYS-SCH-11, DEC-76). O selo "Presença confirmada" ([vocabulário de estados](../../../../03-arquitetura/ux-e-interface/vocabulario-de-estados.md#agendamento)) aparece no agendamento, na tela de Agenda do MS-32, sem mudança de tela neste milestone.
- O mesmo toque não grava nada se o agendamento não for do contato da conversa, não estiver `confirmed` ou já tiver começado, e em nenhum caso cria `attended` (DEC-76).
- O toque em "Preciso remarcar" chega como mensagem ao agente ou à equipe e não altera o agendamento sozinho (DEC-76).
- Um lembrete vencido é reivindicado antes dos jobs de lote pendentes de outra clínica, e com o orçamento de lote do número esgotado o lembrete ainda sai (proposta, ACE-34 itens 3 e 5).
- O teste de contrato do adapter do WhatsApp passa com as fixtures de template com botões e de resposta ao botão (NFR-15).
- Na tela Automações, o lembrete aparece com estado e próximos envios, e o lembrete de um agendamento cancelado some da lista. O horário aparece no fuso do agendamento.
- As pendências que travam o milestone estão resolvidas: ACE-34 (itens 3 e 5, classe de hora marcada e limites de envio da Meta), ACE-33 (item 5, idade máxima do lembrete), JUR-09 (exceção ao opt-out e ao handoff, aplicada ao lembrete como a política definir) e DEC-93. Status em [pendências](../../../../pendencias/README.md).

## Fora do escopo

- Tabela `scheduled_jobs`, cron `scheduled-jobs-sweep` e `claim_due_jobs`: [MS-06](../../1-fundacao/proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md). SLO "Entrega de lembretes" e alerta "Lembretes atrasados": [MS-07](../../1-fundacao/proj-0-foundation/ms-07-observabilidade-base.md).
- Regras comuns de automação (elegibilidade no envio, exclusões, opt-out, limites, suspensão em handoff), job `attendance_confirmation_due` e item `attendance_confirmation` da fila de trabalho: [MS-23](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md).
- Colunas e caso de uso da confirmação de presença, registro pela equipe (fonte `staff`) e registro de comparecimento (`attended`, `no_show`): [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md). A resposta do paciente nunca gera comparecimento. No P0 técnico o sistema não manda mensagem ao paciente sobre a consulta, e quem confirma é a equipe; a fonte `contact_reply` ficou neste milestone (atribuído na revisão de 24/11/2026).
- Adapter do WhatsApp, janela de 24h, ciclo de vida e sync de templates e orçamento diário por número: [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md). Handler `inbound-process`: [MS-12](../../2-p0-tecnico/proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md). Tela de Templates e lista de Automações: [MS-32](../../2-p0-tecnico/proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md).
- Medição (b) da VAL-54, tetos do `claim_due_jobs` com lembrete, reativação e aniversário em rajada: fica no [PROJ-4b, sem milestone](README.md#critério-de-pronto-sem-milestone), e roda depois deste milestone, do MS-39 e do MS-44.
- Tool nova no agente para confirmar presença: não há; a confirmação entra pelo botão, na composição do `inbound-process` (DEC-76).
- Consentimento por finalidade: [MS-43](../proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md).
- Aniversários e pesquisa de satisfação (F-AUT-07, F-AUT-09): [MS-44](ms-44-recursos-da-v0-no-p0-lancamento.md). Reativação (F-AUT-08) e alerta de indicador (F-ANL-07): [MS-39](ms-39-recursos-da-v0-fora-do-prd.md). Documento de pós-procedimento depois de `attended`: [MS-46](ms-46-documentos-do-paciente.md).
- Pausa de automações por tenant (F-IAG-14): [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md).
