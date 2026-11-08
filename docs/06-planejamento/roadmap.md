# Roadmap

Sequência de milestones da plataforma `autosales`, da fundação em GCP até o marketing P2, incluindo a migração das clínicas em produção. Adapta a seção 14 do [PRD](../02-requisitos/system-prd.md) ao fato de já existir um produto rodando (Glow Hub).

Épicos detalhados em [epicos.md](epicos.md). Riscos em [riscos.md](riscos.md).

## Premissas do plano

| Premissa | Valor |
|---|---|
| Equipe | 1 a 2 devs. Estimativas consideram essa faixa |
| Unidade | Esforço em semanas de dev, separado do tempo de relógio. **Hipótese**, não compromisso. Sem datas de calendário |
| Capacidade | 20% de cada semana reservado para legado, suporte às clínicas e ações externas. Relógio = esforço / 0,8 |
| Ponto de partida | 08/11/2026. 2 clínicas em produção no legado (desde 07/07/2026 e 27/10/2026) |
| Legado | Supabase + n8n + painel Lovable seguem operando até o cutover de cada clínica ([estratégia](../05-migracao/estrategia.md)) |
| Canal | WhatsApp Cloud API desde o M1. A operação é WhatsApp-first |
| Revisão | Revisar estimativas ao fim de cada milestone com o tempo real gasto |

## Mudanças em relação ao PRD

| PRD (seção 14) | Este roadmap | Motivo |
|---|---|---|
| M0 Foundation | M0 Foundation, com GCP e Terraform definidos | Nuvem escolhida ([ADR-0001](../adr/0001-migracao-total-para-gcp.md)) |
| M1 Clinic Core + Sandbox com chat web | M1 Core + agente, com WhatsApp já no M1 | Clínicas atuais só usam WhatsApp. Chat web fica como sandbox interno |
| M2 Scheduling + CRM | M2 Agenda + CRM com paridade do legado | Agente atual agenda pelo Google Agenda |
| M3 Public Beta | M3 Console Next.js + cutover + desligamento do legado | Antes de abrir para novos clientes, migrar os atuais |
| (dentro do M3) | M4 Lançamento público self-service | Onboarding, billing e Embedded Signup viram milestone próprio |
| M4 Marketing P1 | M5 Marketing P1 | Renumerado |
| M5 Optimization P2 | M6 P2 | Renumerado |

O PRD coloca briefing de campanha e rascunho de copy (SYS-MKT-01, SYS-MKT-02) no P0. Aqui ficam no M5, porque não existem no produto atual e não bloqueiam a migração. Ver [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md).

## Visão geral

```mermaid
flowchart LR
  M0[M0 Foundation] --> M1[M1 Core + agente]
  M1 --> M2[M2 Agenda + CRM]
  M0 --> W[M3a Console Next.js]
  M1 -.contrato OpenAPI.-> W
  M2 --> C[M3b Cutover por clínica]
  W --> C
  C --> D[M3c Desligar legado]
  D --> M4[M4 Lançamento público]
  M4 --> M5[M5 Marketing P1]
  M5 --> M6[M6 P2]
```

| Milestone | Esforço (semanas de dev, hipótese) | Relógio fixo | Resultado |
|---|---|---|---|
| M0 Foundation | 4 a 6 | — | Staging reproduzível em GCP, deploy com rollback, auth, tenancy, outbox |
| M1 Core + agente | 5 a 7 | — | Agente novo responde no WhatsApp de teste com paridade de conversa |
| M2 Agenda + CRM | 5 a 7 | — | Agendar, remarcar, cancelar, rotinas automáticas e CRM com paridade |
| M3a Console | 5 a 7 | — | Telas de paridade e admin no Next.js |
| M3b Preparação e cutover | 2 a 3 | F2 (mín. 2 semanas) + F3 (janela + 7 dias por clínica, uma após a outra) | Clínicas atuais no sistema novo |
| M3c Desligamento | cerca de 1 | F4 (30 dias) antes | Supabase excluído; Glow Hub removido do n8n compartilhado |
| M4 Lançamento público | 4 a 6 | — | Clínica nova entra sozinha, paga e conecta o número |
| M5 Marketing P1 | 6 a 8 | — | Campanha Meta aprovada, publicada e pausável pela clínica |
| M6 P2 | Em aberto | — | Google Ads, otimização limitada, integrações sob demanda |

O relógio fixo de M3b e M3c soma cerca de 9 a 10 semanas, a maior parte em espera: piloto de no mínimo 2 semanas (F2), janela + 7 dias de estabilização por clínica (F3) e 30 dias de observação (F4). Não diminui com mais gente.

Caminho crítico em semanas de relógio, com a reserva de 20% aplicada ao esforço:

| Marco | 1 dev | 2 devs |
|---|---|---|
| Esforço até iniciar a F2 | M0 + M1 + M2 + M3a + preparação do M3b = 21 a 30 | M0 + M1 + M2 + preparação do M3b = 16 a 23 (console em paralelo a M1 e M2) |
| Início do piloto (F2) | 26 a 38 | 20 a 29 |
| Primeira clínica migrada | 29 a 41 | 23 a 32 |
| Legado desligado | 35 a 48 | 29 a 39 |

Hipótese a validar no fim do M0. O trabalho do M4 pode começar durante a F4; só o lançamento público espera o desligamento.

### Correspondência entre fases, milestones e migração

Os documentos usam quatro nomenclaturas. Esta tabela é a referência.

| [Escopo e fases](../00-visao/escopo-e-fases.md) | Milestone (este roadmap) | Fase da [estratégia de migração](../05-migracao/estrategia.md) | Fase alvo na [matriz de paridade](../02-requisitos/matriz-de-paridade.md) | PRD (seção 14) |
|---|---|---|---|---|
| Fundação | M0 | F1 (início); F0 Preparação corre em paralelo no legado | Paridade | M0 |
| P0 técnico | M1, M2, M3a | F1 Construção em paralelo | Paridade | M1, M2 |
| Cutover | M3b, M3c | F2 Piloto, F3 Cutover, F4 Observação, F5 Desligamento | — | (não existe no PRD) |
| P0 lançamento | M4 | — | Pós-cutover | M3 |
| P1 | M5 | — | P1 | M4 |
| P2 | M6 | — | P2 | M5 |

### Divisão sugerida com 2 devs

| Fase | Dev A (backend) | Dev B (infra e web) |
|---|---|---|
| M0 | Pacote `autosales`, tenancy, outbox, auth no backend | Terraform, CI/CD, `apps/web` base, observabilidade |
| M1 | Channel gateway, agent runtime, evals | Console: layout, login, inbox lendo a API nova |
| M2 | Scheduling, Calendar, CRM, automações | Console: agenda, CRM, configurações, admin |
| M3 | ETL, import de usuários, cutover | Paridade final das telas, runbooks, alertas |

Com 1 dev, a ordem é a da tabela de milestones, e o console começa só depois do M2.

## Regras durante a migração

- Legado congelado da saída da F0 até o desligamento. A regra completa (o que é permitido, registro no backlog da persona/policy e caso no dataset de eval) está só em [estratégia, congelamento](../05-migracao/estrategia.md#congelamento-de-mudanças-no-n8n). Funcionalidade nova entra direto na plataforma nova.
- Exceção: mudanças no legado exigidas pela própria migração (EP-00, antes da F2): guarda "clínica migrada" nas edge functions de rotina, versão "somente espelho" do workflow n8n de cada clínica, registro do `versionId` de rollback.
- Sem dual-write ([ADR-0017](../adr/0017-migracao-por-clinica-sem-dual-write.md)). A clínica está inteira em um sistema ou no outro.

---

## M0 Foundation

**Objetivo:** base técnica em GCP onde qualquer módulo pode ser construído, testado e implantado com rollback.

**Épicos:** [EP-00](epicos.md#m0-foundation) (higiene do legado, em paralelo) e EP-01 a EP-08: monorepo, Terraform GCP, CI/CD, auth e RBAC, tenancy e banco, outbox e filas, observabilidade, segredos e credenciais por tenant.

**Critério de pronto:**

- `autosales-ops`, `autosales-staging` e `autosales-prod` criados por Terraform. Prod pode ficar vazio, mas aplicável.
- Push na `main` gera imagem no Artifact Registry e deploy em staging. Promoção para prod por revisão com traffic split e rollback testado.
- Migrações Alembic rodam como Cloud Run Job no deploy.
- Login por Identity Platform; membership e papel lidos do Postgres.
- Testes cross-tenant (AT-01) passam no CI com RLS ativa.
- Evento gravado no outbox chega ao `worker` via Cloud Tasks; reentrega não duplica efeito. Sweeper reenfileira pendentes.
- Logs estruturados sem PII, traces no Cloud Trace, alerta de backlog do outbox ativo.
- Credencial de tenant gravada cifrada com KMS e lida por `credential_ref`.
- Staging atrás do Load Balancer com host próprio (EP-02). Login e SSE funcionando em staging com `web` e `api` na mesma origem.

**Dependências:** contas GCP e billing; acesso admin ao GitHub; ADRs 0001 a 0011, 0015 e 0016 aceitas ou suficientes para começar.

Detalhe técnico: [gcp-topologia.md](../04-infra/gcp-topologia.md), [monorepo.md](../04-infra/monorepo.md), [ambientes-e-deploy.md](../04-infra/ambientes-e-deploy.md), [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md).

---

## M1 Core + agente

**Objetivo:** o agente novo conversa no WhatsApp com o mesmo comportamento do agente atual, em staging, com um número de teste.

**Épicos:** EP-10 a EP-16: configuração e catálogo versionado, channel gateway WhatsApp, conversation store e buffer, agent runtime, CRM base para as ferramentas do agente, sandbox, evals e paridade de personas.

**Critério de pronto:**

- Serviço `webhooks` recebe eventos do app Meta de teste, valida assinatura e deduplica (AT-02).
- Texto, áudio transcrito, imagem descrita e PDF tratados. Mensagens em sequência agrupadas antes da resposta.
- Ferramentas de conversa com paridade: salvar nome, mover funil, classificar, passar para humano. Ferramentas de agenda rodam contra um `CalendarProvider` falso.
- Persona e regras das duas clínicas carregadas como configuração versionada, não como prompt solto.
- Suite de eval de paridade passa no gate definido (casos derivados das conversas reais, anonimizados). AT-08, AT-09 e o caso de injeção indireta em conteúdo do paciente (PDF, áudio, imagem) sem falha. AT-10 fica no M4, com a importação do site.
- Kill switch por tenant e `ai_paused` por conversa funcionando. Freio anti-loop com robôs ativo. Opt-out e pedido de humano suspendem a conversa (SYS-CH-05).
- Ações externas iniciadas: verificação do app OAuth do Google para os escopos de Calendar (domínio de prod e política de privacidade prontos) e pedido de Tech Provider à Meta.
- Sandbox não gera envio real nem mutação externa (AT-18).
- Provider de LLM escolhido por eval ([ADR-0012](../adr/0012-provider-de-llm.md)) ou, no mínimo, OpenAI atual atrás da interface.

**Dependências:** M0; número e app Meta de teste; dataset anonimizado autorizado ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)); prompts atuais como referência (repositório privado `glow-hub-docs`, `docs/04-agentes/`).

Detalhe: [agent-runtime.md](../03-arquitetura/agent-runtime.md), [integracoes.md](../03-arquitetura/integracoes.md).

---

## M2 Agenda + CRM

**Objetivo:** paridade funcional de agenda, CRM e rotinas automáticas, com as garantias de consistência do PRD.

**Épicos:** EP-20 a EP-25: Google Calendar provider, scheduling engine, CRM completo, automações de mensagens, comparecimento e métricas, Meta CAPI (condicionado à D2). EP-26 (lembrete de consulta, Novo) só se a D6 o puser no P0.

**Critério de pronto:**

- OAuth Google por tenant com refresh e alerta de token revogado. Free/busy respeita compromissos pessoais.
- Agendar, remarcar e cancelar com link do Meet quando online. AT-03 a AT-06 e AT-15 passam.
- Reserva ambígua vai para `needs_reconciliation` com alerta.
- Rotinas atuais (ROT-01 a ROT-07) rodando por `scheduled_jobs`, com dry-run: nudges de reengajamento de 1h e 5h, follow-up por template, tarefas D-1, alerta de KPI, marcação de perdido, exclusões. Opt-out cancela jobs da conversa. AT-07 e AT-16 passam.
- Lembrete automático de consulta (SYS-AUT-01) só se a D6 o puser no P0.
- Comparecimento registrado com `attendance_source` e marcos do relatório semanal consultáveis (AGD-08, RPT-06).
- Funil com até 3 pipelines, etiquetas, origem do lead (incluindo `ctwa_clid`) e timeline.
- Agente de paridade passa a suite completa com Google Calendar real em staging.

**Dependências:** M1; app OAuth Google em status "In production" (nunca "Testing": refresh token expira em 7 dias), com verificação dos escopos sensíveis iniciada no M1, para o domínio de prod e o de staging definido no EP-02 ([R-20](riscos.md)); decisão de [ADR-0014](../adr/0014-calendar-provider-google.md).

Detalhe: [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md).

---

## M3 Console + cutover + desligamento

**Objetivo:** as duas clínicas operam inteiramente na plataforma nova e o legado é desligado.

Tem três partes. M3a pode começar durante M1 com 2 devs.

| Parte | Conteúdo |
|---|---|
| M3a Console | EP-30 a EP-33, EP-39: Next.js, inbox com realtime, telas de paridade, admin da plataforma e estado do tenant, recursos do as-is fora do PRD |
| M3b Cutover | EP-34 a EP-36, EP-38: ETL, import de usuários, prontidão operacional e jurídica, cutover por clínica |
| M3c Desligamento | EP-37, conforme [estratégia F5](../05-migracao/estrategia.md#f5-desligamento): projeto Supabase excluído; credenciais da Meta, workflows, execuções e credenciais Google/Redis/Postgres do Glow Hub removidos do n8n compartilhado (a instância e o Railway seguem, porque atendem outros clientes); Redis do buffer e memória do agente descartados |

**Critério de pronto:**

- Itens com fase alvo Paridade (e Paridade\* confirmados) na [matriz de paridade](../02-requisitos/matriz-de-paridade.md) funcionam no console novo, desktop e celular.
- Estado do tenant `pending`/`active`/bloqueado aplicado na API e cortesia fora das métricas (BIL-02, BIL-04, ACC-04). Checkout no backend se o EP-00 o confirmar em uso (BIL-01).
- Inbox atualiza em tempo real via SSE ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).
- ETL ensaiado com dados reais só em banco descartável no `autosales-prod`. Piloto em staging com número de teste e snapshot sintético: login de usuário importado, conversa, agendamento, handoff, rollback ensaiado.
- Runbooks da seção 12.3 do PRD escritos. Restore do Cloud SQL testado. RPO e RTO definidos.
- Política de retenção decidida ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) antes do primeiro cutover com dados reais. DPA do GCP e do provider de LLM, adendo de suboperadores com cada clínica e análise de transferência internacional fechados (EP-38).
- Clínica A e clínica B migradas, cada uma com seu período de observação sem rollback.
- Supabase excluído e Glow Hub removido do n8n compartilhado; export final guardado conforme ADR-0019; tokens antigos revogados; projetos Lovable do painel e do admin da plataforma arquivados.

**Dependências:** M2; verificação do app OAuth do Google concluída; janela combinada com cada clínica; acesso admin ao app Meta e WABA de cada clínica; reconexão OAuth do Google feita por alguém da clínica.

Detalhe: [frontend.md](../03-arquitetura/frontend.md), [estrategia.md](../05-migracao/estrategia.md), [cutover-por-clinica.md](../05-migracao/cutover-por-clinica.md), [mapeamento-de-dados.md](../05-migracao/mapeamento-de-dados.md).

---

## M4 Lançamento público self-service

**Objetivo:** clínica nova se cadastra, configura, paga e conecta o WhatsApp sem a engenharia.

**Épicos:** EP-40 a EP-44: onboarding self-service, Embedded Signup como Tech Provider, billing e uso, LGPD e segurança pré-lançamento, recursos pós-cutover da matriz.

**Critério de pronto:**

- Itens 1 a 10 da Definition of Done P0 do PRD (seção 17), exceto o item 8 na parte de campanha, que vai para o M5.
- Signup cria uma organização e um owner (SYS-ID-01), usando o estado `pending` que já existe desde o M3. AT-10 passa na importação do site.
- Número conectado por Embedded Signup, sem criação manual de token.
- Planos Start, Pro, Clínica e Enterprise cobrados por checkout self-service, com cupom e quotas medidas.
- Itens Pós-cutover da matriz entregues (EP-44).
- Testes do modelo de ameaças (PRD 10.3) no CI. Pedido do titular (acesso, exclusão) atendido por fluxo auditado.
- Critério de liberação do PRD 13.1 cumprido.

**Dependências:** M3; aprovação Meta como Tech Provider ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)); conta Stripe; revisão jurídica de termos, privacidade e DPA.

---

## M5 Marketing P1

**Objetivo:** a clínica aprova e publica campanha Meta na própria conta, com teto e pausa, e vê gasto separado dos resultados internos.

**Épicos:** EP-50 a EP-55: briefing e copy, conexão Meta Ads, aprovação e BudgetGuard, executor de campanhas, sync de insights e atribuição, recomendação por capacidade agregada.

**Critério de pronto:** gate de Marketing P1 do PRD (seção 17). AT-11, AT-12, AT-13 e AT-17 passam. Tela Gestão de Tráfego com dados reais (hoje `meta-ads-sync` e `meta-ads-analyze` não têm rotina agendada).

**Dependências:** M4; app Meta com permissões de Marketing API aprovadas; [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) cobrindo dados enviados a plataformas de anúncio.

---

## M6 P2

**Objetivo:** expandir canais de mídia e autonomia limitada, e extrair componentes só onde a escala pedir.

**Épicos:** EP-60 a EP-64: Google Ads, otimização dentro de envelope, integrações de ERP e múltiplas unidades, extração de workers, widget de chat web.

**Critério de pronto:** Done do M5 do PRD (políticas limitam alterações financeiras, mudanças reversíveis quando o provider permite, sem exportação de dados sensíveis). Itens sob demanda entram só com cliente pedindo.

**Dependências:** M5; tração comercial que justifique cada épico.
