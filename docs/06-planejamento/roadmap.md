# Roadmap

Sequência de milestones da plataforma `autosales`, do desenho do produto e da fundação em GCP até o marketing P2, incluindo a importação das clínicas em produção. Adapta a seção 14 do [PRD](../02-requisitos/system-prd.md) ao fato de já existir um produto rodando (Glow Hub, a v0).

A plataforma é desenhada do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). A v0 dá o piso de features, as lições e os dados a importar. O escopo de cada fase vem do [Catálogo de features](../02-requisitos/catalogo-de-features.md), não das telas da v0.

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
| Desenho | Do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Discovery, produto, UX, design system, marca, modelo de dados e modelo de configuração formam a fase M0d, antes e em paralelo ao M0 |
| Design e discovery | Feitos pelo PO com apoio de design (hipótese). O esforço de PO e design fica fora das semanas de dev; só o modelo de dados e o de configuração contam no caminho crítico. A implementação em código dos componentes do design system (EP-93) é esforço de dev, contado no M3a (EP-30). Se um dev assumir o resto, somar ao caminho crítico ([R-25](riscos.md)) |
| Piso de features | Antes do cutover entram as features de fase P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md). Paridade é de capacidade: o teste compara o resultado da tarefa, não a tela |
| Revisão | Revisar estimativas ao fim de cada milestone com o tempo real gasto |

## Mudanças em relação ao PRD

| PRD (seção 14) | Este roadmap | Motivo |
|---|---|---|
| (não existe) | M0d Design do produto, antes e em paralelo ao M0 | Domínio, dados, configuração e interface desenhados do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)) |
| M0 Foundation | M0 Foundation, com GCP e Terraform definidos | Nuvem escolhida ([ADR-0001](../adr/0001-migracao-total-para-gcp.md)) |
| M1 Clinic Core + Sandbox com chat web | M1 Core + agente, com WhatsApp já no M1 | Clínicas atuais só usam WhatsApp. Chat web fica como sandbox interno |
| M2 Scheduling + CRM | M2 Agenda + CRM cobrindo o piso do catálogo | Agente atual agenda pelo Google Agenda |
| M3 Public Beta | M3 Console novo + cutover + desligamento do legado | Antes de abrir para novos clientes, importar os atuais |
| (dentro do M3) | M4 Lançamento público self-service | Onboarding, billing e Embedded Signup viram milestone próprio |
| M4 Marketing P1 | M5 Marketing P1 | Renumerado |
| M5 Optimization P2 | M6 P2 | Renumerado |

O PRD coloca briefing de campanha e rascunho de copy (SYS-MKT-01, SYS-MKT-02) no P0. Aqui ficam no M5, porque não existem no produto atual e não bloqueiam a migração. Ver [revisao-do-prd.md](../02-requisitos/revisao-do-prd.md).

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
  DM --> M1
  CF --> M1
  M1 --> M2[M2 Agenda + CRM]
  M0 --> W[M3a Console novo]
  UX --> W
  DS --> W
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
| M0d Design do produto | 2 a 3 de dev (modelo de dados e de configuração). Discovery, UX, design system e marca: PO e design, 4 a 6 semanas fora do esforço de dev | Agenda das clínicas para a discovery e os testes de protótipo; decisão de marca pelo dono | Catálogo validado com as clínicas, modelo de dados e de configuração aprovados, fluxos e telas desenhados, design system com tema neutro |
| M0 Foundation | 4 a 6 | — | Staging reproduzível em GCP, deploy com rollback, auth, tenancy, outbox |
| M1 Core + agente | 5 a 7 | — | Agente novo responde no WhatsApp de teste cobrindo as capacidades de conversa da v0 |
| M2 Agenda + CRM | 5 a 7 | — | Agendar, remarcar, cancelar, automações e CRM cobrindo o piso do catálogo |
| M3a Console novo | 6 a 9 | — | Console com o design system novo cobrindo as features P0 técnico do catálogo, e admin |
| M3b Preparação e cutover | 3 a 4 | F2 (mín. 2 semanas) + F3 (T-7 + janela + 7 dias por clínica, uma após a outra) | Clínicas atuais no sistema novo |
| M3c Desligamento | cerca de 1 | F4 (30 dias) antes | Supabase excluído; Glow Hub removido do n8n compartilhado |
| M4 Lançamento público | 4 a 6 | — | Clínica nova entra sozinha, paga e conecta o número |
| M5 Marketing P1 | 6 a 8 | — | Campanha Meta aprovada, publicada e pausável pela clínica |
| M6 P2 | Em aberto | — | Google Ads, otimização limitada, integrações sob demanda |

O relógio fixo de M3b e M3c soma cerca de 10 a 11 semanas, a maior parte em espera: piloto de no mínimo 2 semanas (F2), T-7 + janela + 7 dias de estabilização por clínica (F3, cerca de 2 semanas cada, sem sobrepor clínicas) e 30 dias de observação (F4). Não diminui com mais gente. Na F2, uma pessoa de cada clínica testa o tenant de demonstração; o treino por papel corre no T-7 a T-1 de cada clínica ([cutover](../05-migracao/cutover-por-clinica.md#t-7)).

Em relação ao plano anterior (porte da v0), o desenho do zero acrescenta o M0d, sobe o M3a de 5 a 7 para 6 a 9 semanas (design system e telas novos em vez de componentes portados) e o M3b de 2 a 3 para 3 a 4 (ETL transforma para o modelo novo e gera o relatório de perdas). Hipótese, como o resto.

Caminho crítico em semanas de relógio, com a reserva de 20% aplicada ao esforço:

| Marco | 1 dev | 2 devs |
|---|---|---|
| Esforço até iniciar a F2 | M0d (dev) + M0 + M1 + M2 + M3a + preparação do M3b = 25 a 36 | M0d (dev) com M0 + M1 + M2 + preparação do M3b = 18 a 26 (M0d e infra do M0 em paralelo, cerca de 5 a 8; console em paralelo a M1 e M2) |
| Início do piloto (F2) | 31 a 45 | 23 a 33 |
| Primeira clínica migrada | 35 a 49 | 27 a 37 |
| Legado desligado | 42 a 57 | 34 a 45 |

Hipótese a validar no fim do M0d e do M0. Supõe que PO e design entregam UX e design system antes de o M3a precisar das telas; se não, o console espera e o caminho crítico cresce. O trabalho do M4 pode começar durante a F4; só o lançamento público espera o desligamento.

### Correspondência entre fases, milestones e migração

Os documentos usam quatro nomenclaturas. Esta tabela é a referência.

| [Escopo e fases](../00-visao/escopo-e-fases.md) | Milestone (este roadmap) | Fase da [estratégia de migração](../05-migracao/estrategia.md) | Fase alvo na [matriz de paridade](../02-requisitos/matriz-de-paridade.md) | PRD (seção 14) |
|---|---|---|---|---|
| Fundação | M0d (design) e M0 | F1 (início); F0 Preparação corre em paralelo no legado | Paridade | M0 (M0d não existe no PRD) |
| P0 técnico | M1, M2, M3a | F1 Construção em paralelo | Paridade | M1, M2 |
| Cutover | M3b, M3c | F2 Piloto, F3 Cutover, F4 Observação, F5 Desligamento | — | (não existe no PRD) |
| P0 lançamento | M4 | — | Pós-cutover | M3 |
| P1 | M5 | — | P1 | M4 |
| P2 | M6 | — | P2 | M5 |

### Divisão sugerida com 2 devs

| Fase | Dev A (backend) | Dev B (infra e web) | PO e design |
|---|---|---|---|
| M0d | Modelo de dados e modelo de configuração, com o PO | Terraform e CI/CD (início do M0) | Discovery com as clínicas, produto e UX, marca, fundações do design system |
| M0 | Pacote `autosales`, tenancy, outbox, auth no backend; no fim, modelo de domínio e de configuração com o PO | Terraform, CI/CD, `apps/web` base, observabilidade | Protótipos dos fluxos críticos testados com as equipes, especificação dos componentes do design system |
| M1 | Channel gateway, agent runtime, evals | Console: componentes base do design system em código, shell, navegação, login, inbox lendo a API nova | Telas de agenda, contatos, funil, configurações; revisão do que o Dev B entrega |
| M2 | Scheduling, Calendar, CRM, automações | Console: agenda, contatos, funil, configurações, admin | Tema da marca, textos de interface, material de ajuda |
| M3 | ETL, relatório de perdas, import de usuários, cutover | Cobertura final do piso no console, runbooks, alertas | Teste do tenant de demonstração por uma pessoa de cada clínica na F2; treino por papel no T-7 a T-1 de cada clínica; aceite das perdas com cada clínica |

Com 1 dev: modelo de identidade e tenancy (primeira parte do EP-94) antes do EP-04 e do EP-05; depois o M0; no fim do M0, com a discovery (EP-90) concluída, o resto do EP-94 e o EP-95, como gate do M1; o console só depois do M2. A discovery (4 a 6 semanas de PO) cabe no relógio do M0 (5 a 7,5 semanas), então o dev não espera e o caminho crítico acima não muda.

## Regras durante a migração

- Legado congelado da saída da F0 até o desligamento. A regra completa (o que é permitido, registro no backlog da persona/policy e caso no dataset de eval) está só em [estratégia, congelamento](../05-migracao/estrategia.md#congelamento-de-mudanças-no-n8n). Funcionalidade nova entra direto na plataforma nova.
- Pedido que surgir na discovery entra no catálogo com fase. Só vira piso (P0 técnico) por decisão do PO.
- Exceção: mudanças no legado exigidas pela própria migração (EP-00, antes da F2): guarda "clínica migrada" nas edge functions de rotina, versão "somente espelho" do workflow n8n de cada clínica, registro do `versionId` de rollback.
- Sem dual-write ([ADR-0017](../adr/0017-migracao-por-clinica-sem-dual-write.md)). A clínica está inteira em um sistema ou no outro.

---

## M0d Design do produto

**Objetivo:** fechar o desenho do produto novo antes de construir em cima dele: o que entra no piso, como os dados e a configuração se organizam e como a interface funciona.

Começa junto com o M0 e não espera o fim dele. Cada parte tem um gate próprio, ligado ao que ela bloqueia:

| Parte | Épico | Bloqueia | Gate |
|---|---|---|---|
| Discovery com as clínicas atuais | EP-90 | Produto e UX, modelo de dados | Antes do fim do M0, junto com o fechamento da [revisão do PRD](../02-requisitos/revisao-do-prd.md) (R-13) |
| Decisão de marca | EP-91 | Domínio comercial e nome do app OAuth; tema do design system | Nome e domínio comercial (ou domínio provisório, R-24) antes de submeter a verificação do Google no M1. Tema visual até o início da F2; sem ele, piloto e cutover seguem com o tema neutro (R-24) |
| Produto e UX | EP-92 | Telas do M3a | Fluxos e telas de uma área prontos antes de o M3a construí-la |
| Design system e identidade visual | EP-93 | EP-30, EP-31 | Fundações e especificação dos componentes base antes do EP-30. A implementação em código é esforço de dev no M3a (EP-30) |
| Modelo de dados | EP-94 | EP-05 (módulos), M1, EP-34 | Identidade e tenancy antes do EP-04 e do EP-05; domínio durante o M0, depois da discovery, antes do M1 |
| Modelo de configuração | EP-95 | EP-10, EP-13 | Antes do M1 |

**Critério de pronto (a), antes do M1:**

- Discovery feita com dono e equipe das duas clínicas: tarefas do dia a dia observadas, uso real dos itens `*` confirmado ou descartado, [checagem de piso](../02-requisitos/catalogo-de-features.md#checagem-de-piso) revisada contra a v0 em uso. Nenhuma capacidade usada fica sem feature ou sem descontinuação decidida.
- [Catálogo](../02-requisitos/catalogo-de-features.md), [Modelo de dados](../03-arquitetura/modelo-de-dados.md) e [Configurações](../03-arquitetura/configuracoes.md) deixam de ser proposta e são aprovados pelo PO. Desvios de estado em relação ao PRD revisados (ponto a validar do [ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)).
- De [UX e interface](../03-arquitetura/ux-e-interface.md), aprovados: arquitetura de informação, navegação e visibilidade por papel.
- Rascunho da lista de perdas da importação por clínica ([mapeamento](../05-migracao/mapeamento-de-dados.md)), para aceite antes do cutover.
- Protótipos dos fluxos críticos 2, 3 e 4 de [UX e interface](../03-arquitetura/ux-e-interface.md#fluxos-críticos) testados com a equipe de cada clínica. O fluxo 1 (cadastro self-service) é testado no M4.
- Design system com fundações (tokens, tipografia, espaçamento, estados) e tema neutro provisório. Nome e domínio comercial decididos, ou domínio provisório adotado (R-24).

**Critério de pronto (b), por área, com gate no M3a:**

- Telas e estados da área desenhados (EP-92) e componentes base e de domínio especificados (EP-93) antes de o M3a construir a área.
- Tema da marca até o início da F2, ou piloto e cutover com o tema neutro.

**Dependências:** disponibilidade das clínicas para entrevistas e testes; acesso de leitura às fontes da v0; decisão de marca pelo dono.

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

**Dependências:** contas GCP e billing; acesso admin ao GitHub; ADRs 0001 a 0011, 0015 e 0016 aceitas ou suficientes para começar; tabelas de identidade e tenancy do [Modelo de dados](../03-arquitetura/modelo-de-dados.md) fechadas (EP-94).

Detalhe técnico: [gcp-topologia.md](../04-infra/gcp-topologia.md), [monorepo.md](../04-infra/monorepo.md), [ambientes-e-deploy.md](../04-infra/ambientes-e-deploy.md), [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md).

---

## M1 Core + agente

**Objetivo:** o agente novo, com desenho próprio, cobre no WhatsApp as capacidades do agente atual (F-IAG-01 a F-IAG-12 do [catálogo](../02-requisitos/catalogo-de-features.md#agente-de-ia-iag)), em staging, com um número de teste.

**Épicos:** EP-10 a EP-16: configuração e catálogo versionado, channel gateway WhatsApp, conversation store e buffer, agent runtime, CRM base para as ferramentas do agente, sandbox, evals e paridade de personas.

**Critério de pronto:**

- Serviço `webhooks` recebe eventos do app Meta de teste, valida assinatura e deduplica (AT-02).
- Texto, áudio transcrito, imagem descrita e PDF tratados. Mensagens em sequência agrupadas antes da resposta.
- Ferramentas de conversa cobrindo as capacidades atuais: salvar nome, mover funil, classificar, passar para humano. Ferramentas de agenda rodam contra um `CalendarProvider` falso.
- Persona e regras das duas clínicas importadas para o [modelo de configuração](../03-arquitetura/configuracoes.md) como release publicado, não como prompt solto.
- Suite de eval de paridade passa no gate definido (casos derivados das conversas reais, anonimizados). Compara resultado (agendou, classificou, passou para humano, recusou), não texto. AT-08, AT-09 e o caso de injeção indireta em conteúdo do paciente (PDF, áudio, imagem) sem falha. AT-10 fica no M4, com a importação do site.
- Kill switch por tenant (`kill_switches`) e pausa por conversa (`conversations.ai_mode = paused`/`handoff`) funcionando. Freio anti-loop com robôs ativo. Opt-out e pedido de humano suspendem a conversa (SYS-CH-05).
- Ações externas iniciadas: verificação do app OAuth do Google para os escopos de Calendar (nome do app, domínio de prod, comercial ou provisório conforme R-24, e política de privacidade prontos) e pedido de Tech Provider à Meta.
- Sandbox não gera envio real nem mutação externa (AT-18).
- Provider de LLM escolhido por eval ([ADR-0012](../adr/0012-provider-de-llm.md)) ou, no mínimo, OpenAI atual atrás da interface.

**Dependências:** M0; modelo de dados e de configuração aprovados (EP-94, EP-95); número e app Meta de teste; dataset anonimizado autorizado ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)); prompts atuais como referência (repositório privado `glow-hub-docs`, `docs/04-agentes/`).

Detalhe: [agent-runtime.md](../03-arquitetura/agent-runtime.md), [integracoes.md](../03-arquitetura/integracoes.md).

---

## M2 Agenda + CRM

**Objetivo:** cobrir o piso de agenda, contatos e CRM e automações (features P0 técnico de F-AGN, F-CRM e F-AUT no [catálogo](../02-requisitos/catalogo-de-features.md)), com as garantias de consistência do PRD.

**Épicos:** EP-20 a EP-25: Google Calendar provider, scheduling engine, CRM completo, automações de mensagens, comparecimento e métricas, Meta CAPI (condicionado à D2). EP-26 (lembrete de consulta, Novo) só se a D6 o puser no P0.

**Critério de pronto:**

- OAuth Google por tenant com refresh e alerta de token revogado. Free/busy respeita compromissos pessoais.
- Agendar, remarcar e cancelar com link do Meet quando online. AT-03 a AT-06 e AT-15 passam.
- Reserva ambígua vai para `needs_reconciliation` com alerta.
- Features F-AUT-01, F-AUT-02, F-AUT-04 a F-AUT-06, F-ATD-16 e F-ANL-07\* rodando por `scheduled_jobs` com simulação; parâmetros vêm da configuração publicada (os valores da v0 entram só como configuração importada das clínicas A e B). Opt-out cancela jobs da conversa. AT-07 e AT-16 passam.
- Lembrete automático de consulta (SYS-AUT-01) só se a D6 o puser no P0.
- Comparecimento registrado com `attendance_source` e F-ANL-05 (origem e marcos) consultável no console (AGD-08, RPT-06).
- Funis configuráveis (F-CRM-03), etiquetas, origem do lead (incluindo `ctwa_clid`) e timeline.
- Agente de paridade passa a suite completa com Google Calendar real em staging.

**Dependências:** M1; app OAuth Google em status "In production" (nunca "Testing": refresh token expira em 7 dias), com verificação dos escopos sensíveis iniciada no M1, para o domínio de prod e o de staging definido no EP-02 ([R-20](riscos.md)); decisão de [ADR-0014](../adr/0014-calendar-provider-google.md).

Detalhe: [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md).

---

## M3 Console novo + cutover + desligamento

**Objetivo:** as duas clínicas operam inteiramente na plataforma nova, num console novo que cobre o piso de features do [catálogo](../02-requisitos/catalogo-de-features.md), e o legado é desligado.

Tem três partes. M3a pode começar durante M1 com 2 devs, área por área, conforme o EP-92 entrega fluxos e telas.

| Parte | Conteúdo |
|---|---|
| M3a Console novo | EP-30 a EP-33, EP-39: Next.js com o design system novo, inbox com realtime, telas das features P0 técnico, admin da plataforma e estado do tenant, recursos da v0 fora do PRD. Arquitetura de informação de [UX e interface](../03-arquitetura/ux-e-interface.md), sem copiar telas, menu ou rotas da v0 |
| M3b Cutover | EP-34 a EP-36, EP-38: ETL para o modelo novo com relatório de perdas, import de usuários, prontidão operacional e jurídica, treino das equipes, cutover por clínica |
| M3c Desligamento | EP-37, conforme [estratégia F5](../05-migracao/estrategia.md#f5-desligamento): projeto Supabase excluído; credenciais da Meta, workflows, execuções e credenciais Google/Redis/Postgres do Glow Hub removidos do n8n compartilhado (a instância e o Railway seguem, porque atendem outros clientes); Redis do buffer e memória do agente descartados |

**Critério de pronto:**

- Toda feature de fase P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md) (e as P0 técnico\* confirmadas na discovery) funciona no console novo, desktop e celular. Na [checagem de piso](../02-requisitos/catalogo-de-features.md#checagem-de-piso), toda linha da [matriz](../02-requisitos/matriz-de-paridade.md) com fase Paridade tem feature entregue ou descontinuação decidida. O teste de aceite compara o resultado da tarefa, não a tela.
- Na F2, uma pessoa de cada clínica testou o tenant de demonstração ([estratégia](../05-migracao/estrategia.md#f2-piloto-em-staging-com-número-de-teste)). Equipe de cada clínica treinada por papel no T-7 a T-1 ([cutover](../05-migracao/cutover-por-clinica.md#t-7)); no T+7, atender, assumir e devolver, agendar e remarcar, mover no funil e confirmar presença feitos sem ajuda ([T+7](../05-migracao/cutover-por-clinica.md#t7)).
- Lista de perdas da importação aceita por cada clínica antes do seu T-7.
- Estado do tenant (`onboarding`, `active`, `restricted`, `suspended`; [`tenant_status`](../03-arquitetura/modelo-de-dados.md#identity-billing-e-plataforma)) aplicado na API e cortesia fora das métricas (BIL-02, BIL-04, ACC-04). Checkout no backend se o EP-00 o confirmar em uso (BIL-01).
- Inbox atualiza em tempo real via SSE ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).
- ETL ensaiado com dados reais só em banco descartável no `autosales-prod`. Piloto em staging com número de teste e snapshot sintético: login de usuário importado, conversa, agendamento, handoff, rollback ensaiado.
- Runbooks da seção 12.3 do PRD escritos. Restore do Cloud SQL testado. RPO e RTO definidos.
- Política de retenção decidida ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) antes do primeiro cutover com dados reais. DPA do GCP e do provider de LLM, adendo de suboperadores com cada clínica e análise de transferência internacional fechados (EP-38).
- Clínica A e clínica B migradas, cada uma com seu período de observação sem rollback.
- Supabase excluído e Glow Hub removido do n8n compartilhado; export final guardado conforme ADR-0019; tokens antigos revogados; projetos Lovable do painel e do admin da plataforma arquivados.

**Dependências:** M2; EP-92 e EP-93 entregues para as áreas do console; verificação do app OAuth do Google concluída; janela combinada com cada clínica; acesso admin ao app Meta e WABA de cada clínica; reconexão OAuth do Google feita por alguém da clínica.

Detalhe: [frontend.md](../03-arquitetura/frontend.md), [estrategia.md](../05-migracao/estrategia.md), [cutover-por-clinica.md](../05-migracao/cutover-por-clinica.md), [mapeamento-de-dados.md](../05-migracao/mapeamento-de-dados.md).

---

## M4 Lançamento público self-service

**Objetivo:** clínica nova se cadastra, configura, paga e conecta o WhatsApp sem a engenharia.

**Épicos:** EP-40 a EP-44: onboarding self-service, Embedded Signup como Tech Provider, billing e uso, LGPD e segurança pré-lançamento, recursos pós-cutover da matriz.

**Critério de pronto:**

- Itens 1 a 10 da Definition of Done P0 do PRD (seção 17), exceto o item 8 na parte de campanha, que vai para o M5.
- Signup cria um tenant (clínica) e um owner (SYS-ID-01), usando o estado `onboarding` que já existe desde o M3. AT-10 passa na importação do site.
- Número conectado por Embedded Signup, sem criação manual de token.
- Planos do produto novo (nomes e valores a definir pelo PO; F-COB-02, F-COB-03) cobrados por checkout self-service, com cupom e quotas medidas.
- Features de fase P0 lançamento do [catálogo](../02-requisitos/catalogo-de-features.md) entregues (EP-40 a EP-44), incluindo os itens Pós-cutover da matriz.
- Testes do modelo de ameaças (PRD 10.3) no CI. Pedido do titular (acesso, exclusão) atendido por fluxo auditado no console. O mecanismo, o expurgo em modo relatório e o atendimento mínimo pela operação vêm do P0 técnico ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)).
- Critério de liberação do PRD 13.1 cumprido.

**Dependências:** M3; planos e preços do produto novo decididos pelo PO; aprovação Meta como Tech Provider ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)); conta Stripe; revisão jurídica de termos, privacidade e DPA.

---

## M5 Marketing P1

**Objetivo:** a clínica aprova e publica campanha Meta na própria conta, com teto e pausa, e vê gasto separado dos resultados internos.

**Épicos:** EP-50 a EP-55: briefing e copy, conexão Meta Ads, aprovação e BudgetGuard, executor de campanhas, sync de insights e atribuição, recomendação por capacidade agregada.

**Critério de pronto:** gate de Marketing P1 do PRD (seção 17). AT-11, AT-12, AT-13 e AT-17 passam. F-MKT-02 (visão de mídia) e F-MKT-09 (atribuição) com dados reais e sync agendado, na área definida em [UX e interface](../03-arquitetura/ux-e-interface.md) (na v0, `meta-ads-sync` e `meta-ads-analyze` não têm rotina agendada).

**Dependências:** M4; app Meta com permissões de Marketing API aprovadas; [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) cobrindo dados enviados a plataformas de anúncio.

---

## M6 P2

**Objetivo:** expandir canais de mídia e autonomia limitada, e extrair componentes só onde a escala pedir.

**Épicos:** EP-60 a EP-64: Google Ads, otimização dentro de envelope, integrações de ERP e múltiplas unidades, extração de workers, widget de chat web.

**Critério de pronto:** Done do M5 do PRD (políticas limitam alterações financeiras, mudanças reversíveis quando o provider permite, sem exportação de dados sensíveis). Itens sob demanda entram só com cliente pedindo.

**Dependências:** M5; tração comercial que justifique cada épico.
