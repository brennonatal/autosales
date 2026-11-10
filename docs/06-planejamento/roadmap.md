# Roadmap

Sequência de milestones da plataforma `autosales`, do desenho do produto ao P2. Não há migração da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)): as clínicas A e B entram como primeiros clientes no piloto (M4a). O escopo de cada fase vem do [catálogo](../02-requisitos/catalogo-de-features.md). Épicos em [epicos.md](epicos.md), riscos em [riscos.md](riscos.md), pendências em [pendencias.md](../pendencias.md).

## Premissas do plano

| Premissa | Valor |
|---|---|
| Equipe | 1 dev (DEC-01). Com 2, o M3 corre em paralelo a M1 e M2 |
| Unidade | Semanas de dev. **Hipótese**, sem datas de calendário |
| Capacidade | 20% reservado para suporte, ações externas e trabalho fora do plano (a v0 segue rodando com a mesma gente, [R-02](riscos.md)). Relógio = esforço / 0,8 |
| Ponto de partida | 10/11/2026, nenhum código |
| Canal | WhatsApp Cloud API desde o M1 |
| Desenho | Do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). A v0 é só referência ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| Design e discovery | PO com apoio de design (DEC-02), fora das semanas de dev. Exceção: modelo de dados e de configuração |
| Revisão | Estimativas revistas no fim de cada milestone (VAL-39) |

## O que o dono vê, e quando

| Milestone | O que o dono vê |
|---|---|
| M0d | Protótipo navegável dos fluxos 1 a 4, modelo de dados e catálogo aprovados |
| M1 | Agente conversando no WhatsApp de teste e no Simulador |
| M2 | Agendamento real numa agenda Google de teste |
| M3 | Console completo num tenant demo em staging |
| M4a | Clínicas A e B atendendo pacientes reais |
| M4b | Cadastro público |

## Mudanças em relação ao PRD

| PRD (seção 14) | Este roadmap |
|---|---|
| (não existe) | M0d Design do produto |
| M0 Foundation | M0 Foundation, com GCP e Terraform |
| M1 Clinic Core + Sandbox com chat web | M1 Core + agente, com WhatsApp. Chat web só no Simulador |
| M2 Scheduling + CRM | M2 Agenda + CRM |
| (dentro do M3 Public Beta) | M3 Console e prontidão |
| (não existe) | M4a Piloto com as clínicas A e B |
| M3 Public Beta | M4b Lançamento público self-service, com lembrete |
| M4 Marketing P1 | M5 P1: Marketing e recursos |
| M5 Optimization P2 | M6 P2 |

SYS-MKT-01 e SYS-MKT-02 ficam no M5. O widget de chat web fica no M6. Copilot e relacionamento ficam no P1. Ver [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md).

## Visão geral

```mermaid
flowchart LR
  subgraph M0d[M0d Design do produto]
    DSC[Discovery] --> UX[Produto e UX]
    DSC --> DM[Modelo de dados]
    DM --> CF[Modelo de configuração]
    MRC[Marca] -.tema.-> DS[Design system]
    UX --> DS
  end
  DM -- identidade e tenancy --> M0[M0 Foundation]
  M0 --> M1[M1 Core + agente]
  CF --> M1
  M1 --> M2[M2 Agenda + CRM]
  M0 --> M3[M3 Console]
  UX --> M3
  DS --> M3
  M1 -.OpenAPI.-> M3
  M2 --> M4a[M4a Piloto]
  M3 --> M4a
  M4a --> M4b[M4b Lançamento]
  M4b --> M5[M5 P1]
  M5 --> M6[M6 P2]
```

O M4b começa durante o M4a.

| Milestone | Esforço (semanas de dev, 1 dev, hipótese) | Relógio fixo | Resultado |
|---|---|---|---|
| M0d | 2 a 3 de dev. PO e design: 4 a 6, fora do esforço de dev | Agenda das clínicas (VER-05) | Protótipo e modelos aprovados |
| M0 | 4 a 6 | — | Staging reproduzível |
| M1 | 4 a 6 | — | Agente no WhatsApp de teste |
| M2 | 4 a 6 | — | Agenda e CRM |
| M3 | 6 a 8 | — | Console P0 técnico e prontidão |
| M4a | 1 a 2 | 4 a 6 semanas de piloto | Clínicas A e B em produção |
| M4b | 3 a 5, em paralelo ao M4a. EP-41 fora da conta, só com VER-18 aprovado | — | Cadastro público |
| M5 | 6 a 8 para o marketing. EP-44 por prioridade, fora da conta | — | Campanha Meta |
| M6 | Em aberto | — | — |

Caminho crítico em semanas de relógio, com a reserva de 20%:

| Marco | 1 dev | 2 devs |
|---|---|---|
| Início do piloto | 25 a 37 | 19 a 29 |
| Lançamento público | 30 a 46 | 23 a 35 |

Hipótese a recalibrar no fim do M0d e do M0. Supõe UX e design system entregues antes de o M3 precisar das telas. O início do piloto cai perto de 30/06/2027, prazo de BRL das WABAs ([R-27](riscos.md)).

## Correspondência entre fases e milestones

| [Escopo e fases](../00-visao/escopo-e-fases.md) | Milestone | PRD (seção 14) |
|---|---|---|
| Fundação | M0d e M0 | M0 |
| P0 técnico | M1, M2, M3 | M1, M2 |
| Piloto | M4a | — |
| P0 lançamento | M4b | M3 |
| P1 | M5 | M4 |
| P2 | M6 | M5 |

## Divisão sugerida com 2 devs

| Fase | Dev A (backend) | Dev B (infra e web) | PO e design |
|---|---|---|---|
| M0d | Modelo de dados e modelo de configuração, com o PO | Terraform e CI/CD (início do M0) | Discovery com as clínicas, produto e UX, marca, fundações do design system |
| M0 | Pacote `autosales`, tenancy, outbox, auth no backend; no fim, modelo de domínio e de configuração com o PO | Terraform, CI/CD, `apps/web` base, observabilidade | Protótipos dos fluxos críticos testados com as clínicas, especificação dos componentes do design system |
| M1 | Channel gateway, agent runtime, evals | Console: componentes base do design system em código, shell, navegação, login, inbox lendo a API nova | Telas de agenda, contatos, funil, configurações; revisão do que o Dev B entrega |
| M2 | Scheduling, Calendar, CRM, automações | Console: agenda, contatos, funil, configurações, admin | Tema da marca, textos de interface, material de ajuda |
| M3 | Prontidão (EP-38), alertas, runbooks | Console | Sessão de usabilidade no tenant demo |
| M4a e M4b | Piloto (EP-45) e billing (EP-42) | Onboarding self-service (EP-40), lembrete (EP-26), relatórios de lançamento. Embedded Signup (EP-41) só com VER-18 aprovado | Onboarding e treino das clínicas piloto |

Com 1 dev: modelo de identidade e tenancy (primeira parte do EP-94) antes do EP-04 e do EP-05; console depois do M2.

## Regras de escopo

- Pedido da discovery ou do piloto entra no catálogo com fase.
- Antes do piloto, só vira P0 técnico por decisão do PO.
- Mudança de escopo é registrada em [pendências](../pendencias.md).
- A v0 só recebe correção ([R-02](riscos.md)).

---

## M0d Design do produto

**Objetivo:** o dono vê o sistema inteiro antes do código: o que faz, as telas, os dados e a configuração.

**Épicos:** EP-90 a EP-95: discovery com as clínicas A e B, marca, produto e UX, design system, modelo de dados, modelo de configuração.

**Critério de pronto:**

- Protótipo navegável dos fluxos 1 a 4 de [UX e interface](../03-arquitetura/ux-e-interface.md#fluxos-críticos) aprovado pelo dono.
- Fluxos 2, 3 e 4 testados com ao menos uma clínica piloto.
- [Catálogo](../02-requisitos/catalogo-de-features.md) com fase em toda feature e lista P0 técnico aprovados.
- [Modelo de dados](../03-arquitetura/modelo-de-dados.md) e [Configurações](../03-arquitetura/configuracoes.md) aprovados. Identidade e tenancy antes do EP-04 e do EP-05.
- Arquitetura de informação, navegação e visibilidade por papel aprovadas.
- Design system com tokens, tipografia, espaçamento, estados e componentes base sobre tema neutro.

**Dependências:** VER-05. Se uma clínica não puder, segue com a disponível.

---

## M0 Foundation

**Objetivo:** base técnica em GCP onde qualquer módulo pode ser construído, testado e implantado com rollback.

**Épicos:** EP-01 a EP-08: monorepo, Terraform GCP, CI/CD, auth e RBAC, tenancy e banco, outbox e filas, observabilidade, segredos e credenciais por tenant.

**Bootstrap no dia 1:** empresa titular das contas (DEC-46), contas GCP e GitHub (VER-01), CDPA aceito (JUR-03), domínio registrado (DEC-04), VER-02 e VER-03 conferidos, créditos pedidos (VER-51).

**Critério de pronto:**

- Bootstrap feito.
- `autosales-ops`, `autosales-staging` e `autosales-prod` criados por Terraform. Prod pode ficar vazio, mas aplicável.
- Push na `main` gera imagem no Artifact Registry e deploy em staging. Promoção para prod por revisão com traffic split e rollback testado.
- Migrações Alembic rodam como Cloud Run Job no deploy.
- Login por Identity Platform; membership e papel lidos do Postgres.
- Testes cross-tenant (AT-01) passam no CI com RLS ativa.
- Evento gravado no outbox chega ao `worker` via Cloud Tasks; reentrega não duplica efeito. Sweeper reenfileira pendentes.
- Logs estruturados sem PII, traces no Cloud Trace, alerta de backlog do outbox ativo.
- Credencial de tenant gravada cifrada com KMS e lida por `credential_ref`.
- Login e SSE funcionando em staging com `web` e `api` na mesma origem.
- Estimativa de custos fechada (VAL-02).

**Dependências:** DEC-46, VER-01, DEC-04; identidade e tenancy do [Modelo de dados](../03-arquitetura/modelo-de-dados.md) fechados (EP-94).

Detalhe técnico: [gcp-topologia.md](../04-infra/gcp-topologia.md), [monorepo.md](../04-infra/monorepo.md), [ambientes-e-deploy.md](../04-infra/ambientes-e-deploy.md), [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md).

---

## M1 Core + agente

**Objetivo:** o agente novo atende no WhatsApp de teste, em staging, com configuração versionada e eval como gate.

**Épicos:** EP-10 a EP-16.

**Critério de pronto:**

- Serviço `webhooks` recebe eventos do app Meta de teste, valida assinatura e deduplica (AT-02).
- Texto, áudio transcrito, imagem descrita e PDF tratados. Mensagens em sequência agrupadas com teto de espera.
- Ferramentas de conversa: salvar nome, mover funil, classificar, passar para humano. Agenda contra um `CalendarProvider` falso.
- Release de configuração de um tenant demo publicado pelo fluxo de rascunho e publicação.
- Suite de eval com dataset sintético (JUR-06) passa: AT-08, AT-09 e injeção indireta em PDF, áudio e imagem. Tolerância zero para ação não autorizada, vazamento entre tenants e falsa reserva (DEC-16).
- Kill switch por tenant, pausa por conversa, freio anti-loop, opt-out e pedido de humano funcionando.
- Simulador sem envio real nem mutação externa (AT-18).
- OpenAI atrás da interface de provider ([ADR 0012](../adr/0012-provider-de-llm.md)).
- Política de privacidade inicial publicada pelo PO, com o encarregado (JUR-22).
- Verificação do app OAuth do Google submetida (VER-17).
- Pedido de Tech Provider à Meta enviado (VER-18).

**Dependências:** M0; EP-94 e EP-95 aprovados; conta Meta Business e app Meta de teste (VER-19).

Detalhe: [agent-runtime.md](../03-arquitetura/agent-runtime.md), [integracoes.md](../03-arquitetura/integracoes.md).

---

## M2 Agenda + CRM

**Objetivo:** agendar, remarcar e cancelar na agenda Google real, com automações e CRM completos, com as garantias do PRD.

**Épicos:** EP-20 a EP-24.

**Critério de pronto:**

- OAuth Google por tenant com refresh e alerta de token revogado. Free/busy respeita compromissos pessoais e bloqueios: férias por configuração, evento opaco conta como ocupado (DEC-18).
- Agendar, remarcar e cancelar com link do Meet quando online. AT-03 a AT-06 e AT-15 passam.
- Reserva ambígua vai para `needs_reconciliation` com alerta.
- F-AUT-01, F-AUT-02, F-AUT-04 a F-AUT-06 e F-ATD-16 rodando por `scheduled_jobs` com simulação; parâmetros vêm da configuração publicada. Opt-out cancela jobs da conversa. AT-07 e AT-16 passam.
- Comparecimento registrado com `attendance_source`.
- Funis configuráveis (F-CRM-03), etiquetas, origem do lead (incluindo `ctwa_clid`) e timeline.
- Suite de eval completa com Google Calendar real em staging. Token OAuth de staging válido após 7 dias.

**Dependências:** M1; app OAuth Google em status "In production" (nunca "Testing": refresh token expira em 7 dias), para o domínio de prod e o de staging ([R-20](riscos.md)); [ADR 0014](../adr/0014-calendar-provider-google.md).

Detalhe: [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md).

---

## M3 Console e prontidão

**Objetivo:** o console novo cobre todo o P0 técnico do catálogo e a plataforma está pronta para receber dados reais.

**Épicos:** EP-30 a EP-33 e EP-38. Com 2 devs, o console começa durante o M1, área por área, conforme o EP-92 entrega fluxos e telas.

**Critério de pronto:**

- Toda feature P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md) funciona no console, desktop e celular.
- Inbox atualiza em tempo real por SSE ([ADR 0010](../adr/0010-realtime-sse-listen-notify.md)).
- Admin: clínicas, conexões assistidas, checklist de ativação, estado do tenant aplicado na API, acesso de suporte escopado.
- Runbooks da seção 12.3 do PRD escritos. Alertas de produção ativos.
- Restore PITR testado e documentado (VAL-32). RPO e RTO registrados no [ADR 0007](../adr/0007-cloud-sql-postgres-e-rls.md).
- Cloud Armor e domínio de prod ativos.
- Expurgo em `report_only`. Atendimento do titular pela operação (JUR-20) e playbook de incidentes (JUR-16) prontos.

Sem gate: sessão de usabilidade no tenant demo com ao menos uma clínica piloto.

**Dependências:** M0; EP-92 e EP-93 entregues por área; contrato OpenAPI do M1.

Detalhe: [frontend.md](../03-arquitetura/frontend.md).

---

## M4a Piloto com as clínicas A e B

**Objetivo:** as clínicas A e B operam no produto como clientes novos, com onboarding do zero e sem dados da v0.

**Épicos:** EP-45.

**Pré-requisitos:**

- JUR-01, JUR-13 e JUR-14 fechados, com revisão do texto do agente das clínicas (JUR-07).
- Verificação do Google concluída (VER-17).
- M2 e M3 prontos.
- HA regional em prod a partir do piloto (DEC-05).

**Escopo:**

- Clínica A primeiro. A B entra após 2 semanas sem incidente alto (DEC-27).
- Clínicas em cortesia até o M4b (DEC-07).
- Checklist de conexão do EP-45: admin do Workspace libera o app OAuth; acesso ao app Meta e à WABA; App Secret resetado (VER-20); moeda da WABA conferida (VER-43); assinatura de webhook pela Graph API (VAL-28).
- Transição de agendamentos futuros e opt-outs da v0 ([R-28](riscos.md)).

**Critério de pronto:**

- Clínica A com ao menos 4 semanas e clínica B com ao menos 2 semanas em produção.
- Zero falsa reserva, zero vazamento entre tenants e zero ação não autorizada no período.
- Nenhum incidente alto aberto nas últimas 2 semanas.
- Equipes fazem as tarefas do dia sem ajuda: atender, assumir e devolver, agendar, remarcar, mover no funil, confirmar presença.
- Metas numéricas de eval fixadas com o baseline do piloto (DEC-16).
- Pedidos do piloto triados no catálogo com fase.

---

## M4b Lançamento público self-service

**Objetivo:** clínica nova se cadastra, configura, paga e conecta o WhatsApp sem a engenharia.

**Épicos:** EP-40, EP-41 (só com VER-18 aprovado), EP-42, EP-43, EP-26.

**Critério de pronto:**

- Itens 1 a 10 da Definition of Done P0 do PRD (seção 17), sem a parte de campanha do item 8.
- Signup cria tenant e owner (SYS-ID-01). Fluxo 1 testado com usuários de fora.
- Número conectado por Embedded Signup se VER-18 for aprovado. Senão, lançamento com conexão assistida documentado.
- Planos de DEC-19 cobrados por Stripe, com cupom, quotas medidas e gating no backend.
- Features P0 lançamento do [catálogo](../02-requisitos/catalogo-de-features.md) entregues, incluindo lembrete desligado por padrão, F-ANL-04, F-ANL-05 e F-ATD-13 completo.
- Testes do modelo de ameaças (PRD 10.3) no CI.
- Critério de liberação do PRD 13.1 cumprido, exceto AT-10.
- Termos, política de privacidade revista e DPA publicados (JUR-18). Registro de operações e subprocessadores pronto (JUR-15).
- Clínicas piloto passam de cortesia para plano, ou com condição registrada.
- Marca final aplicada (DEC-03).

**Dependências:** M3; M4a cumprido; conta Stripe (VER-45); planos (DEC-19); marca (DEC-03); [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md).

---

## M5 P1: Marketing e recursos

**Objetivo:** a clínica aprova e publica campanha Meta na própria conta, com teto e pausa, e vê gasto separado dos resultados internos. Recursos P1 de relacionamento entram por prioridade.

**Épicos:** EP-50 a EP-55 e EP-44.

**Critério de pronto:**

- Gate de Marketing P1 do PRD (seção 17).
- AT-11, AT-12, AT-13 e AT-17 passam.
- F-MKT-02 e F-MKT-09 com dados reais e sync agendado, na área definida em [UX e interface](../03-arquitetura/ux-e-interface.md).
- CAPI opt-in no EP-54, depois da revisão jurídica (JUR-11, DEC-13).
- [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) estendido a dados de anúncio (JUR-19).
- Permissões da Marketing API aprovadas (VER-47).

Fora do gate, por prioridade:

- EP-44: copilot, reativação, alerta de indicador, prioridade do lead, aniversários, pesquisa, sugestões, painel da plataforma.
- Itens P1 sem épico: F-ONB-03, F-COB-06, F-ANL-06, F-OPS-05, F-CFG-08, fluxo do titular no console (F-PRV-05), consentimento de relacionamento e marketing (F-PRV-03).

**Dependências:** M4b.

---

## M6 P2

**Objetivo:** expandir canais de mídia e autonomia limitada, e extrair componentes só onde a escala pedir.

**Épicos:** EP-60 a EP-64: Google Ads, otimização dentro de envelope, integrações de ERP e múltiplas unidades, extração de workers, widget de chat web.

**Critério de pronto:** Done do M5 do PRD (políticas limitam alterações financeiras, mudanças reversíveis quando o provider permite, sem exportação de dados sensíveis). Cada épico entra só com cliente pedindo (DEC-44).

**Dependências:** M5; tração comercial que justifique cada épico.
