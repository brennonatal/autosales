# Escopo e fases

O que entra em cada fase e o que fica fora. Ajusta as fases do [PRD](../02-requisitos/system-prd.md) (seções 1.2, 14 e 17). Não há migração da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)).

Sequência e esforço em [Roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-e-milestones) e [Épicos](../06-planejamento/epicos.md). Este documento define só o escopo.

## O ajuste principal

O PRD foi escrito como produto novo: chat web e sandbox primeiro, WhatsApp só no lançamento público. A realidade é outra:

- As clínicas já usam o agente no WhatsApp todos os dias, com agendamento direto no Google Agenda, lembretes de reengajamento de lead, follow-ups por template, handoff e CRM automático.
- A equipe já usa o painel (conversas, agenda, CRM, templates, relatórios).

Por isso o WhatsApp oficial entra no P0 técnico; chat web só como Simulador. As clínicas A e B entram como primeiros clientes no piloto.

Capacidades úteis da v0 entram no catálogo quando fazem sentido; não são gate.

## Fases

```mermaid
flowchart LR
  F[Fundação<br/>M0d design + M0] --> P0T[P0 técnico<br/>núcleo]
  P0T --> PIL[Piloto<br/>clínicas A e B]
  PIL --> P0L[P0 lançamento<br/>novas clínicas]
  P0L --> P1[P1<br/>Meta Ads supervisionado]
  P1 --> P2[P2<br/>otimização limitada]
```

### Fundação (roadmap M0d e M0; PRD-M0)

M0d: discovery, produto e UX, design system, marca, modelo de dados e modelo de configuração ([roadmap](../06-planejamento/roadmap.md#m0d-design-do-produto)). M0: monorepo, CI/CD, Terraform, projetos GCP, Cloud SQL, auth e RBAC, tenants, migrações, outbox, tracing, segredos, feature flags.

Pronto quando: staging reproduzível, testes cross-tenant, audit log, deploy com rollback. Detalhe em [04-infra](../04-infra/gcp-topologia.md).

### P0 técnico: núcleo

Roadmap M1, M2 e M3 (PRD-M1 e PRD-M2). Traz o WhatsApp para cá.

| Capacidade | Origem | Nota |
|---|---|---|
| Tenant, usuários, RBAC, convites | PRD | Onboarding assistido pela operação até o P0 lançamento |
| Serviços, profissionais, unidades, disponibilidade, conhecimento e policy em release versionado | PRD | Modelo novo em [Configurações](../03-arquitetura/configuracoes.md) |
| Persona por clínica como configuração versionada | Proposta | Cada clínica escreve a configuração no onboarding; prompts da v0 não são usados. Ver [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Sandbox do agente (chat web interno) | PRD | Usado para validar cada clínica antes de ligar |
| **WhatsApp Cloud API** (inbound, outbound, mídia, templates, status, janela de 24h) | PRD P0 lançamento → **P0 técnico** | As clínicas piloto atendem só por WhatsApp |
| Áudio transcrito, imagem descrita, PDF | v0 (referência) | Já em produção |
| Buffer de mensagens em sequência, anti-loop com outros robôs | v0 (referência) | Já em produção |
| Google Calendar: disponibilidade, reservar, remarcar, cancelar, link do Meet, reconciliação | PRD + v0 (referência) | `needs_reconciliation` é novo |
| Handoff, opt-out, kill switch | PRD | Hoje o handoff é `ai_paused` |
| Checagem de elegibilidade no envio (janela, template, opt-out, consentimento mínimo) | PRD invariante 8, SYS-CH-04, SYS-AUT-02 | Vale desde o piloto. Consentimento por finalidade completo fica no P0 lançamento |
| Reengajamento na janela e fora da janela (F-AUT-01, F-AUT-02) | v0 (referência) | Na v0: nudges e follow-ups (`send-nudges`, `send-followups`, pg_cron). No novo: `scheduled_jobs` |
| Registro de comparecimento (`attended`/`no_show`, `attendance_source=manual_verified`) pela equipe | PRD invariante 7, SYS-SCH-08 + v0 (referência) | EP-24. Base dos indicadores de comparecimento e de origem (F-ANL-02, F-ANL-05). Na v0: marco de `vw_lead_marcos` e relatório semanal em SQL manual |
| CRM automático (contato, oportunidade, funil) | PRD + v0 (referência) | Funis configuráveis; cada etapa mapeia para um estado canônico de oportunidade (F-CRM-03, C5) |
| Origem do lead (incluindo `ctwa_clid`) | PRD + v0 (referência) | Já em produção desde 06/11/2026 |
| Console da clínica com as capacidades da v0: atendimento, agenda, funil, contatos, configuração do agente, templates, indicadores | v0 (referência) | Interface nova em Next.js, sem replicar telas nem menu da v0. Ver [UX e interface](../03-arquitetura/ux-e-interface.md) e [Frontend](../03-arquitetura/frontend.md) |
| Admin da plataforma: clínicas, usuários, conexões, onboarding | v0 (referência) | Área do mesmo app `web` |
| Alerta de agente silencioso, backlog de filas, sync de agenda | Lição operacional | Ver [Observabilidade](../04-infra/observabilidade.md) |
| Evals do agente com dataset versionado | PRD 7.4 | Gate antes de ligar cada clínica |

Meta CAPI fica no P1, opt-in, depois de revisão jurídica (DEC-13).

Pronto quando:

- a clínica de teste em staging opera ponta a ponta no WhatsApp;
- toda feature P0 técnico do [Catálogo de features](../02-requisitos/catalogo-de-features.md) funciona;
- o app OAuth do Google está publicado em produção (não Testing) e a verificação dos scopes de Calendar foi submetida ([ADR 0014](../adr/0014-calendar-provider-google.md)). Em Testing, o refresh token expira em 7 dias.

### Piloto: clínicas A e B (roadmap M4a)

As clínicas A e B entram como clientes novos. Onboarding do zero: cadastro pela operação, `/setup`, conexão assistida do WhatsApp e OAuth Google feito pela clínica. Nenhum dado da v0 é trazido. Cortesia até o lançamento (DEC-07). Uma clínica de cada vez (DEC-27).

Agendamentos futuros feitos na v0 aparecem só como ocupado na agenda. A equipe confirma esses à mão (R-28).

Pronto quando: critérios do M4a no [roadmap](../06-planejamento/roadmap.md#m4a-piloto-com-as-clínicas-a-e-b).

### P0 lançamento: novas clínicas (roadmap M4b = PRD-M3, ajustado)

Abrir a plataforma para clínicas novas.

| Capacidade | Nota |
|---|---|
| Cobrança self-service e medição de uso para clínicas novas | Stripe estava previsto na v0 e não confirmado. Sem trial (DEC-07) |
| Gating por plano | P0 lançamento |
| Plano e assinatura, cupom, quotas | |
| Onboarding self-service (SYS-ID-01) com Embedded Signup | Condicionado à aprovação como Tech Provider ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)). Sem aprovação, fallback é a conexão assistida (C6 da [Revisão do PRD](../02-requisitos/revisao-do-prd.md#contradições-com-a-realidade)) |
| Consentimento por finalidade (EP-43) e revisão jurídica das bases legais | Antes de abrir (PRD ADR-009). A checagem de elegibilidade no envio já vem do P0 técnico |
| Lembrete de consulta (DEC-17) | Desligado por padrão, 24 h antes. O piloto usa a fila de confirmação do D-1 |
| Relatórios de desempenho da equipe e de origem e marcos (F-ANL-04, F-ANL-05) | |
| Painel do contato completo (F-ATD-13) | |
| Runbooks e testes de segurança | PRD 12.3 e 13 |

Dois itens P0 do PRD saem desta fase porque não existem hoje: briefing de campanha e rascunho de textos (SYS-MKT-01, SYS-MKT-02) vão para o P1, e o widget de chat web para o site da clínica vai para o P2, sob demanda. Ver [Roadmap](../06-planejamento/roadmap.md#mudanças-em-relação-ao-prd).

Saem desta fase para o P1: copilot, reativação, alerta de indicador, prioridade do lead, aniversários, pesquisa de satisfação, sugestões, painel da plataforma (EP-44), importar do site (DEC-34), indicações (VER-36), custo de mensagens, pagamentos no admin, conteúdo com vigência e fluxo do titular no console (até lá, pela operação). Briefing e rascunho de campanha também vão para o P1; widget para o P2.

Pronto quando: itens 1 a 10 da Definition of Done do PRD (seção 17), exceto a parte de campanha do item 8, que vai para o P1. Ver [Roadmap, M4b](../06-planejamento/roadmap.md#m4b-lançamento-público-self-service).

### P1: marketing supervisionado e capacidade (roadmap M5 = PRD-M4)

| Capacidade | Nota |
|---|---|
| Briefing de campanha e rascunho de textos | PRD P0, movido para cá. Copy só com fatos aprovados |
| Meta Ads: conectar conta, aprovar revisão exata e verba, publicar, pausar, sincronizar métricas | PRD-M4. A Gestão de Tráfego atual só lê métricas e sugere, e o sync nunca foi agendado |
| Meta CAPI opt-in (DEC-13) | |
| Teto de verba, alertas e kill switch de campanha | PRD SYS-MKT-07 |
| Capacidade de agenda agregada para planejar campanhas | Sem identificar pacientes |
| Atribuição: gasto da plataforma vs agendamentos internos | Medidas separadas |
| Recursos de relacionamento e produtividade (EP-44): copilot, reativação, alerta de indicador, prioridade do lead, aniversários, pesquisa, sugestões, painel da plataforma | |
| Importar dados do site como rascunho (F-ONB-03) | |
| Indicação entre clínicas (F-COB-06) | |
| Custo de mensagens (F-ANL-06), pagamentos no admin (F-OPS-05), conteúdo com vigência (F-CFG-08), fluxo do titular no console (F-PRV-05) | |

Pronto quando: gate do Marketing P1 do PRD (seção 17).

### P2: otimização limitada (roadmap M6 = PRD-M5)

| Capacidade | Nota |
|---|---|
| Google Ads | PRD-M5 |
| Ajustes automáticos dentro de envelope aprovado (L3) | L4 proibido |
| Múltiplas unidades por tenant | PRD. Unidade por agendamento já está no P0 técnico; P2 é a gestão de várias unidades |
| Integração com ERPs clínicos | Sob demanda |
| Widget de chat web para o site da clínica | PRD P0, movido para cá. Sob demanda |

## Ideias da v0 fora do PRD

Itens do backlog atual (repositório privado `glow-hub-docs`, `docs/01-produto/backlog.md`) que não estão no PRD. Entram no catálogo quando priorizadas, depois do lançamento (DEC-43):

- Tempo médio de resposta humana por atendente.
- Alerta de lead quente.
- Copilot com contexto de reativação.
- Painel do contato completo na conversa: remarcar, mudar etapa, etiquetar (F-ATD-13, parte P0 lançamento). Dados do contato, próximos agendamentos e o atalho de agendar a partir da conversa estão no P0 técnico.
- Alerta de margem no orçamento.
- Ignorar agradecimentos repetidos depois de encerrada a conversa.
- Score de lead com refinamento por IA. Score de lead no P1 (F-ATD-15).
- Modo em que a IA observa o humano antes de assumir (grande escopo). P2, sob demanda.

"Ativar Gestão de Tráfego" (alta prioridade no backlog) é coberto pelo P1. Termo de consentimento, prontuário, anamnese e vertical cirúrgico estão em [Fora de escopo](#fora-de-escopo).

## Fora de escopo

União do PRD (seção 1.2) com o fora de escopo e as decisões de produto tomadas na v0 (coluna Fonte: "Glow Hub").

| Item | Fonte |
|---|---|
| Diagnóstico, prescrição, triagem médica, avaliação ou orientação clínica individual | PRD |
| Prontuário clínico | PRD. Estava em "grande escopo" no backlog do Glow Hub (DEC-38) |
| Anamnese estruturada | PRD. Estava em média prioridade no backlog do Glow Hub (DEC-38) |
| Vertical cirúrgico | Backlog do Glow Hub (DEC-38) |
| Termo de consentimento do procedimento | DEC-37 |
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
| Trial | Glow Hub e DEC-07: sem trial |
| WhatsApp não oficial (QR code) | Glow Hub |
| Transcrição de consulta, automação em máquina virtual, base multimodal | Glow Hub, descartados em benchmarks |
| Serviços separados ou event sourcing completo por antecipação | PRD, seção 14 |
| Temporal ou engine de workflow dedicada no P0 | PRD ADR-007 |

## Em aberto

Sem itens abertos. DEC-13, DEC-37 e DEC-38 têm default; DEC-34 foi adiado para o P1 ([Pendências](../pendencias.md)).
