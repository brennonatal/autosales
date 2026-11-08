# Escopo e fases

O que entra em cada fase da plataforma nova e o que fica fora. Ajusta as fases do [PRD](../02-requisitos/system-prd.md) (seções 1.2, 14 e 17) ao fato de já existirem 2 clínicas em produção no WhatsApp.

Datas, épicos e sequência estão em [Roadmap](../06-planejamento/roadmap.md) e [Épicos](../06-planejamento/epicos.md). Este documento define só o escopo. A correspondência entre estas fases, os milestones M0 a M6 e as fases F0 a F5 da migração está no [Roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-milestones-e-migração).

## O ajuste principal

O PRD foi escrito como produto novo: chat web e sandbox primeiro, WhatsApp só no lançamento público. A realidade é outra:

- As clínicas já usam o agente no WhatsApp todos os dias, com agendamento direto no Google Agenda, lembretes de reengajamento de lead, follow-ups por template, handoff e CRM automático.
- A equipe já usa o painel (conversas, agenda, CRM, templates, relatórios).
- A migração é por clínica e sem dual-write ([ADR 0017](../adr/0017-migracao-por-clinica-sem-dual-write.md)). Uma clínica só migra quando o sistema novo faz o que ela usa hoje.

Por isso a **paridade de migração é pré-requisito**: entra antes de qualquer item novo do PRD que as clínicas não usam. O que conta como paridade está na [Matriz de paridade](../02-requisitos/matriz-de-paridade.md).

## Fases

```mermaid
flowchart LR
  F[Fundação] --> P0T[P0 técnico<br/>núcleo + paridade]
  P0T --> CUT[Cutover<br/>clínica A, clínica B]
  CUT --> P0L[P0 lançamento<br/>novas clínicas]
  P0L --> P1[P1<br/>Meta Ads supervisionado]
  P1 --> P2[P2<br/>otimização limitada]
```

### Fundação (roadmap M0 = PRD-M0)

Monorepo, CI/CD, Terraform, projetos GCP, Cloud SQL, auth e RBAC, tenants, migrações, outbox, tracing, segredos, feature flags.

Pronto quando: staging reproduzível, testes cross-tenant, audit log, deploy com rollback. Detalhe em [04-infra](../04-infra/gcp-topologia.md).

### P0 técnico: núcleo + paridade

Roadmap M1, M2 e M3a (PRD-M1 e PRD-M2). Traz o WhatsApp para cá.

| Capacidade | Origem | Nota |
|---|---|---|
| Tenant, usuários, RBAC, convites | PRD | Onboarding feito pela operação da plataforma, como hoje |
| Serviços, especialistas, horários, FAQs, policies versionadas | PRD | Substitui `agent_configs` e o prompt no n8n |
| Persona por clínica como configuração versionada | Proposta | Prompts atuais das clínicas viram policy + persona. Ver [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Sandbox do agente (chat web interno) | PRD | Usado para validar cada clínica antes do cutover |
| **WhatsApp Cloud API** (inbound, outbound, mídia, templates, status, janela de 24h) | PRD P0 lançamento → **P0 técnico** | Sem ele não há migração |
| Áudio transcrito, imagem descrita, PDF | Paridade | Já em produção |
| Buffer de mensagens em sequência, anti-loop com outros robôs | Paridade | Já em produção |
| Google Calendar: disponibilidade, reservar, remarcar, cancelar, link do Meet, reconciliação | PRD + paridade | `needs_reconciliation` é novo |
| Handoff, opt-out, kill switch | PRD | Hoje o handoff é `ai_paused` |
| Checagem de elegibilidade no envio (janela, template, opt-out, consentimento mínimo) | PRD invariante 8, SYS-CH-04, SYS-AUT-02 | Vale desde a primeira clínica migrada, porque o sistema envia follow-ups e templates por conta própria. Consentimento por finalidade completo fica no P0 lançamento |
| Reengajamento de lead (nudges na janela de 24h) e follow-up por template | Paridade (ROT-01, ROT-02) | Substitui `send-nudges`, `send-followups` e pg_cron por `scheduled_jobs` |
| Lembrete automático de consulta ao paciente | PRD (SYS-AUT-01/02) | Não existe hoje; a confirmação é manual no D-1. Fase conforme a D6 da [Revisão do PRD](../02-requisitos/revisao-do-prd.md#decisões-pendentes-do-dono-do-produto) |
| Registro de comparecimento (`attended`/`no_show`, `attendance_source=manual_verified`) pela equipe | PRD invariante 7, SYS-SCH-08 + paridade AGD-08 | EP-24. Base do marco "compareceu" e do relatório semanal |
| CRM automático (contato, oportunidade, funil) | PRD + paridade | Até 3 funis; cada estágio mapeia para um estado canônico de oportunidade (FUN-02, C5) |
| Origem do lead (incluindo `ctwa_clid`) | PRD + paridade | Já em produção desde 06/11/2026 |
| Console: conversas, agenda, CRM, clientes, especialistas, Meu Agente, templates, dashboard e relatórios | Paridade | Reescrito em Next.js. Ver [Frontend](../03-arquitetura/frontend.md) |
| Admin da plataforma: clínicas, usuários, conexões, onboarding | Paridade | Área do mesmo app `web` |
| Itens `Paridade*` da matriz: copilot, alertas de KPI, reativação, gating por plano e estado do plano das clínicas atuais (BIL-01, BIL-03) | Paridade* | Entram se o uso real for confirmado. Meta CAPI tem condição extra: ver abaixo |
| Alerta de agente silencioso, backlog de filas, sync de agenda | Lição operacional | Ver [Observabilidade](../04-infra/observabilidade.md) |
| Evals do agente com dataset versionado | PRD 7.4 | Gate antes do cutover de cada clínica |

Meta CAPI (MAR-05, AGC-11) só entra no cutover se a D2 for resolvida (opt-in por clínica, lista fechada de campos sem procedimento, revisão jurídica) e o uso real for confirmado. Caso contrário fica desligada na migração.

Pronto quando:

- a clínica de teste em staging opera ponta a ponta no WhatsApp;
- cada linha com fase alvo `Paridade` da [matriz](../02-requisitos/matriz-de-paridade.md), e as `Paridade*` cujo uso foi confirmado, está coberta;
- o app OAuth do Google está publicado em produção (não Testing) e a verificação dos scopes de Calendar foi iniciada ou concluída ([ADR 0014](../adr/0014-calendar-provider-google.md)). Em Testing, o refresh token expira em 7 dias.

### Cutover das clínicas em produção

Uma clínica de cada vez, primeiro um número de teste em staging. Supabase e n8n são desligados depois das duas migradas e de um período de observação. Procedimento em [Cutover por clínica](../05-migracao/cutover-por-clinica.md).

### P0 lançamento: novas clínicas (roadmap M4 = PRD-M3, ajustado)

Abrir a plataforma para clínicas novas.

| Capacidade | Nota |
|---|---|
| Cobrança self-service e medição de uso para clínicas novas | Stripe estava previsto no legado e não confirmado. Sem trial (decisão do Glow Hub). Gating por plano das clínicas atuais fica no P0 técnico |
| Onboarding self-service (SYS-ID-01) com Embedded Signup | Condicionado à aprovação como Tech Provider ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)). Sem aprovação, fallback é a conexão assistida (C6 da [Revisão do PRD](../02-requisitos/revisao-do-prd.md#contradições-com-a-realidade)) |
| Consentimento por finalidade (EP-43) e revisão jurídica das bases legais | Antes de abrir (PRD ADR-009). A checagem de elegibilidade no envio já vem do P0 técnico |
| Runbooks e testes de segurança | PRD 12.3 e 13 |

Dois itens P0 do PRD saem desta fase porque não existem hoje e não bloqueiam a migração: briefing de campanha e rascunho de textos (SYS-MKT-01, SYS-MKT-02) vão para o P1, e o widget de chat web para o site da clínica vai para o P2, sob demanda. Ver [Roadmap](../06-planejamento/roadmap.md#mudanças-em-relação-ao-prd).

Itens do legado fora do PRD com fase `Pós-cutover` na [Matriz de paridade](../02-requisitos/matriz-de-paridade.md) entram aqui: indicações, sugestões, NPS e aniversários. O simulador financeiro depende da decisão D5 e pode ser descontinuado.

Pronto quando: itens 1 a 10 da Definition of Done do PRD (seção 17), exceto a parte de campanha do item 8, que vai para o P1. Ver [Roadmap, M4](../06-planejamento/roadmap.md#m4-lançamento-público-self-service).

### P1: marketing supervisionado e capacidade (roadmap M5 = PRD-M4)

| Capacidade | Nota |
|---|---|
| Briefing de campanha e rascunho de textos | PRD P0, movido para cá. Copy só com fatos aprovados |
| Meta Ads: conectar conta, aprovar revisão exata e verba, publicar, pausar, sincronizar métricas | PRD-M4. A Gestão de Tráfego atual só lê métricas e sugere, e o sync nunca foi agendado |
| Teto de verba, alertas e kill switch de campanha | PRD SYS-MKT-07 |
| Capacidade de agenda agregada para planejar campanhas | Sem identificar pacientes |
| Atribuição: gasto da plataforma vs agendamentos internos | Medidas separadas |

Pronto quando: gate do Marketing P1 do PRD (seção 17).

### P2: otimização limitada (roadmap M6 = PRD-M5)

| Capacidade | Nota |
|---|---|
| Google Ads | PRD-M5 |
| Ajustes automáticos dentro de envelope aprovado (L3) | L4 proibido |
| Múltiplas unidades por tenant | PRD. O atendimento presencial por unidade da clínica B já é paridade (AGD-15 da matriz, C12); P2 é a gestão de várias unidades |
| Integração com ERPs clínicos | Sob demanda |
| Widget de chat web para o site da clínica | PRD P0, movido para cá. Sob demanda |

### Backlog do Glow Hub

Itens do backlog atual (repositório privado `glow-hub-docs`, `docs/01-produto/backlog.md`) que não estão no PRD. Ficam para depois da paridade e são priorizados em [Épicos](../06-planejamento/epicos.md):

- Tempo médio de resposta humana por atendente.
- Alerta de lead quente.
- Copilot com contexto de reativação.
- Agendar sem sair da conversa (painel lateral). O registro de comparecimento em si já está no P0 técnico.
- Alerta de margem no orçamento.
- Ignorar agradecimentos repetidos depois de encerrada a conversa.
- Score de lead com refinamento por IA. O score atual vai para o backend no `Pós-cutover` (INB-16).
- Modo em que a IA observa o humano antes de assumir (grande escopo). P2, sob demanda.

"Ativar Gestão de Tráfego" (alta prioridade no backlog) é coberto pelo P1. Termo de consentimento, prontuário, anamnese e vertical cirúrgico estão em [Em aberto](#em-aberto).

## Fora de escopo

União do PRD (seção 1.2) com o fora de escopo e as decisões do Glow Hub.

| Item | Fonte |
|---|---|
| Diagnóstico, prescrição, triagem médica, avaliação ou orientação clínica individual | PRD |
| Prontuário clínico | PRD. Estava em "grande escopo" no backlog do Glow Hub |
| Anamnese estruturada | PRD. Estava em média prioridade no backlog do Glow Hub |
| Convênios | PRD |
| Retargeting, custom audiences ou lookalikes com dados de pacientes ou de saúde | PRD |
| Compra de listas de pacientes | PRD |
| Automação publicitária irrestrita (L4) | PRD |
| Depósito ou pré-pagamento de avaliação | PRD ADR-015, fora do P0 |
| Base de conhecimento por upload | Glow Hub |
| Antes e depois por IA | Glow Hub (risco jurídico) |
| Monitoramento de reputação, radar de tendências | Glow Hub |
| Conciliação financeira, estoque | Glow Hub |
| App nativo, assinatura pela App Store | Glow Hub |
| Trial | Glow Hub. O PRD prevê trial em Billing; prevalece a decisão do Glow Hub até revisão |
| WhatsApp não oficial (QR code) | Glow Hub |
| Transcrição de consulta, automação em máquina virtual, base multimodal | Glow Hub, descartados em benchmarks |
| Serviços separados ou event sourcing completo por antecipação | PRD, seção 14 |
| Temporal ou engine de workflow dedicada no P0 | PRD ADR-007 |

## Em aberto

Pontos em que o PRD e o Glow Hub divergem. Resolução em [Revisão do PRD](../02-requisitos/revisao-do-prd.md).

| Ponto | PRD | Glow Hub |
|---|---|---|
| Termo de consentimento do procedimento | Fora da fronteira administrativa (implícito) | Alta prioridade no backlog |
| Prontuário, anamnese, vertical cirúrgico | Excluídos | Backlog de média prioridade e grande escopo |
| Importar dados do site da clínica como rascunho (SYS-CFG-03) | P0 | Sem base de conhecimento por upload |
| Meta CAPI dispara conversão quando o agendamento é confirmado (D2) | Invariante 3: nada de saúde vinculado a pessoa vai para ads | Função `send-meta-conversion` pronta (dados em hash, `event_id`). Uso real por clínica não confirmado (`funcionalidades.md`). Hash é dado pseudonimizado, não anonimiza |

Resolvidos na revisão: onboarding self-service (C6, ver P0 lançamento) e funis configuráveis (C5, ver P0 técnico).
