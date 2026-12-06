---
id: MS-59
kind: milestone
title: Clone de voz e ligações recebidas no WhatsApp
status: proposed  # DEC-55
project: PROJ-5d
initiative: INI-5
depends_on:
  - MS-47
  - MS-41
blocked_by:
  - DEC-55  # iniciativa e escopo da voz e ligações
  - DEC-57  # declaração de IA na ligação
  - DEC-58  # plano dos módulos e cota de voz
  - DEC-59  # handoff na ligação sem transferência
  - DEC-60  # provider da nota de voz e clone
  - ACE-27  # arquitetura de ligações
  - ACE-28  # dados e configuração de voz
  - ACE-33  # fila call-tools e max do worker
  - JUR-29  # pergunta do SAC na ligação
  - VER-60  # WhatsApp Calling no Brasil
  - VER-61  # itens não confirmados da ElevenLabs
  - VAL-44  # eval cego de TTS pt-BR
  - VAL-46  # SIP da Meta e latência da ligação
  - JUR-18  # termo do locutor do clone de voz
  - JUR-34  # aval da declaração de IA na voz
resolves:
  - VAL-53  # etapa do P1: espera do call-tool com agent-turns saturada
---

# MS-59 Clone de voz e ligações recebidas no WhatsApp

Milestone do projeto [PROJ-5d Voz](README.md), iniciativa [P1](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-CFG-14 (parte P1), F-CFG-15, F-IAG-16, F-ATD-17 (parte P1), F-PRV-08 |
| Requisitos | SYS-VOZ-05 a SYS-VOZ-09, NFR-17, AT-27 a AT-29 |

## Descrição

Proposta (DEC-55, [ADR 0026](../../../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [ADR 0027](../../../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). Clone IVC com termo, gravação de consentimento, step-up e revogação imediata (`voice_clones`, `voice_clone_consents`); parte P1 da voz do agente (F-CFG-14): escolha do clone e seção `agent.voice.calls` (saudação, duração máxima); serviço `voice` (Custom LLM); `voice-agent-sync` com SIP da Meta; `call-tool` no worker; `call_sessions`; `call-ended` com resumo, confirmação em texto e exclusão no provider; cartão de ligação no inbox; kill switch `calls`; handoff `call_handoff`. Último ID livre da dezena 5x. A task `call-tool` vai na fila própria `call-tools`; ligar ligações exige subir o `max` do `worker` e refazer o orçamento de conexões ([gcp-topologia.md](../../../../04-infra/gcp-topologia.md#cloud-tasks), proposta, ACE-33). Métricas `call_*` e alertas "Ligações não atendidas pelo agente acima do normal", "Calling restrito pela Meta", "Clone não apagado no provider" e a parte de ligações de "Provider de voz com erro" ([Alertas](../../../../04-infra/observabilidade.md#alertas), proposta; atribuído na revisão de 24/11/2026). Completa o runbook R9 (proposta, extra ao PRD 12.3; [Runbooks](../../../../04-infra/observabilidade.md#runbooks)) com a parte de ligações e clone: ligações não atendidas, calling restrito pela Meta, SIP do número, kill switch `calls` e clone não apagado no provider; a parte de nota de voz vem do [MS-47](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-47-nota-de-voz-e-vozes-prontas.md) (atribuído na revisão de 24/11/2026). Entrega também o cron `voice-orphan-sweep`, que apaga no provider a voz sem clone ativo no banco ([Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler), [ADR 0026](../../../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) (atribuído na revisão de 24/11/2026).

As funções `SECURITY DEFINER` `resolve_voice_agent_token` (serviço `voice`) e `resolve_voice_agent_ref` (webhook pós-chamada) são criadas aqui ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant); proposta, ADR 0027; atribuído na revisão de 24/11/2026).

Mede a última etapa da VAL-53: `agent-turns` saturada, medindo a espera do `call-tool` (complementa a VAL-46) ([validações](../../../../pendencias/validacoes.md); decidido em 25/11/2026).
