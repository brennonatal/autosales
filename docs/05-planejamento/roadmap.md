# Roadmap

Sequência de milestones da plataforma `autosales`, do desenho do produto e da fundação em GCP até o marketing P2 e o estúdio de conteúdo P3 (proposta), com a clínica piloto entrando por onboarding no M3. Adapta a [seção 14](../02-requisitos/system-prd/14-decomposicao-tecnica.md) do [PRD](../02-requisitos/system-prd.md) ao fato de já existir um produto rodando (Glow Hub, a v0).

A plataforma é desenhada do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). A v0 é referência: capacidades, comportamento e lições informam o catálogo. Não há migração de dados da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). O escopo de cada fase vem do [Catálogo de features](../02-requisitos/catalogo-de-features.md), não das telas da v0.

Épicos detalhados em [epicos.md](epicos.md). Riscos em [riscos.md](riscos.md).

## Premissas do plano

| Premissa | Valor |
|---|---|
| Equipe | 1 dev, o próprio dono do produto, que paraleliza o trabalho com agentes de IA (DEC-01, 10/11/2026). Não há PO nem designer separados. Os tetos de prazo abaixo são os antigos, sem reestimativa: VAL-41 |
| Unidade | Esforço em semanas de dev, separado do tempo de relógio. **Hipótese**, não compromisso. Sem datas de calendário |
| Capacidade | 20% de cada semana reservado para legado, suporte às clínicas e ações externas. Relógio = esforço / 0,8 |
| Ponto de partida | 08/11/2026. 2 clínicas em produção no legado (desde 07/07/2026 e 27/10/2026) |
| Legado | Supabase + n8n + painel Lovable seguem operando para as clínicas da v0. O desligamento da v0 e o destino dos dados dela ficam fora deste plano ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| Canal | WhatsApp Cloud API desde o M1. A operação é WhatsApp-first |
| Desenho | Do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Discovery, produto, UX, design system, marca, modelo de dados e modelo de configuração formam a fase M0d, antes e em paralelo ao M0 |
| Design e discovery | Feitos pelo mesmo dev: discovery, UX, design system e marca (DEC-02, 10/11/2026). O esforço entra no caminho crítico ([R-25](riscos.md)); quanto, fica em VAL-41. A implementação em código dos componentes do design system (EP-93) é contada no M3a (EP-30) |
| Critério de fase | O P0 técnico é o mínimo para a clínica piloto operar: canal, agente, agenda, CRM básico, inbox, configuração mínima (DEC-46, 10/11/2026). Ser da v0 não dá precedência. O resto vai para o P0 lançamento (M4) ou depois |
| Referência da v0 | Capacidades da v0 são insumo do [catálogo](../02-requisitos/catalogo-de-features.md), não gate. Antes do go-live da clínica piloto entram as features de fase P0 técnico do catálogo. O teste de aceite compara o resultado da tarefa, não a tela |
| Revisão | Revisar estimativas ao fim de cada milestone com o tempo real gasto |

## Mudanças em relação ao PRD

| PRD v1.0 (seção 14) | Este roadmap | Motivo |
|---|---|---|
| (não existe) | M0d Design do produto, antes e em paralelo ao M0 | Domínio, dados, configuração e interface desenhados do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)) |
| M0 Foundation | M0 Foundation, com GCP e Terraform definidos | Nuvem escolhida ([ADR-0001](../adr/0001-migracao-total-para-gcp.md)) |
| M1 Clinic Core + Sandbox com chat web | M1 Core + agente, com WhatsApp já no M1 | A clínica piloto opera no WhatsApp (DEC-46, 10/11/2026). Chat web fica como sandbox interno |
| M2 Scheduling + CRM | M2 Agenda + CRM cobrindo as features P0 técnico do catálogo | Agente atual agenda pelo Google Agenda |
| M3 Public Beta | M3 Console novo + piloto | Antes de abrir para novos clientes, a clínica piloto entra por onboarding assistido ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| (dentro do M3) | M4 Lançamento público self-service | Onboarding, billing e Embedded Signup viram milestone próprio |
| M4 Marketing P1 | M5 Marketing P1 | Renumerado |
| M5 Optimization P2 | M6 P2 | Renumerado |
| (não existe) | M7 Estúdio de conteúdo P3 (proposta) | Pedido do dono em 11/11/2026: estrategista de campanhas, geração de imagem e vídeo e posts ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), DEC-62); edição de vídeo ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32) |

O PRD v1.1 (10/11/2026, E30) já usa a numeração deste roadmap.

O PRD coloca briefing de campanha e rascunho de copy (SYS-MKT-01, SYS-MKT-02) no P0. Aqui ficam no M5, porque a clínica piloto e o lançamento não precisam deles (mantido no DEC-46, 10/11/2026).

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
  M2 --> C[M3b Piloto]
  W --> C
  C --> M4[M4 Lançamento público]
  M4 --> M5[M5 Marketing P1]
  M5 --> M6[M6 P2]
  M5 -.proposta.-> M7[M7 Estúdio de conteúdo P3]
```

| Milestone | Esforço (semanas de dev, hipótese) | Relógio fixo | Resultado |
|---|---|---|---|
| M0d Design do produto | 2 a 3 (modelo de dados e de configuração). Discovery, UX, design system e marca: mesmo dev (DEC-02), esforço a reestimar em VAL-41 (antes: 4 a 6 semanas de PO e design, fora do esforço de dev) | Agenda das clínicas para a discovery e os testes de protótipo; decisão de marca pelo dono | Catálogo validado com as clínicas, modelo de dados e de configuração aprovados, fluxos e telas desenhados, design system com tema neutro |
| M0 Foundation | 4 a 6 | — | Staging reproduzível em GCP, deploy com rollback, auth, tenancy, outbox |
| M1 Core + agente | 5 a 7 | — | Agente novo responde no WhatsApp de teste cobrindo as capacidades de conversa da v0 |
| M2 Agenda + CRM | 5 a 7 | — | Agendar, remarcar, cancelar, automações e CRM cobrindo as features P0 técnico do catálogo |
| M3a Console novo | 6 a 9 | — | Console com o design system novo cobrindo as features P0 técnico do catálogo, e admin |
| M3b Piloto | A reestimar sem a migração (no máximo 3 a 4) | A definir (VAL-41; antes: piloto em staging de no mínimo 2 semanas) | Clínica piloto no ar na plataforma nova, por onboarding |
| M4 Lançamento público | 4 a 6 | — | Clínica nova entra sozinha, paga e conecta o número. Proposta: agente responde por nota de voz com voz pronta (DEC-55) |
| M5 Marketing P1 | 6 a 8 | — | Campanha Meta aprovada, publicada e pausável pela clínica. Proposta: clone de voz da equipe e ligações recebidas no WhatsApp |
| M6 P2 | Em aberto | — | Google Ads, otimização limitada, integrações sob demanda, ligação feita pelo agente (proposta) |
| M7 Estúdio de conteúdo P3 (proposta) | Em aberto; estimar depois do piloto VAL-49 | Contrato com fornecedor de geração, App Review da Meta para publicar em Instagram e Página (VER-65), pareceres JUR-30 a JUR-33 | A clínica recebe um plano do estrategista, gera imagem e vídeo com a própria mídia, edita o vídeo, aprova e publica o post |

Em relação ao plano anterior (porte da v0), o desenho do zero acrescenta o M0d e sobe o M3a de 5 a 7 para 6 a 9 semanas (design system e telas novos em vez de componentes portados). Sem a migração ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)), saem ETL, import de usuários, cutover com seu relógio fixo e o M3c; o esforço do M3b e o caminho crítico ficam a reestimar. Hipótese, como o resto.

O DEC-46 (10/11/2026) tira do M1 ao M3 os itens `*`, o checkout de assinatura (Asaas, DEC-47) e as unidades (salvo VER-55) e os põe no M4, junto com Meta CAPI, lembrete de consulta, NPS, documentos do paciente (DEC-52) e termo de consentimento (DEC-13, DEC-17, DEC-23, DEC-37). As faixas de M2, M3a e M4 acima são as de antes dessa mudança; reestimar em VAL-41.

Caminho crítico em semanas de relógio, com a reserva de 20% aplicada ao esforço:

| Marco | 1 dev com agentes de IA em paralelo (DEC-01) |
|---|---|
| Esforço até o go-live da clínica piloto | M0d + M0 + M1 + M2 + M3a + M3b. Quanto os agentes de IA tiram do caminho crítico, rodando partes em paralelo, fica em VAL-41 |
| Clínica piloto no ar | No máximo 35 a 49 (teto antigo de 1 dev, que deixava discovery, UX, design system e marca fora do esforço de dev); a reestimar em VAL-41 |

Hipótese a validar no fim do M0d e do M0. Supõe que UX e design system de cada área ficam prontos antes de o M3a construí-la; como o mesmo dev faz os dois (DEC-02), o desenho da área vem antes da construção dela. O lançamento público espera o fim do M3.

### Correspondência entre fases e milestones

Os documentos usam três nomenclaturas. Esta tabela é a referência.

| [Escopo e fases](../00-visao/escopo-e-fases.md) | Milestone (este roadmap) | PRD v1.0 (seção 14) |
|---|---|---|
| Fundação | M0d (design) e M0 | M0 (M0d não existe no PRD) |
| P0 técnico | M1, M2, M3a | M1, M2 |
| Piloto | M3b | (não existe no PRD) |
| P0 lançamento | M4 | M3 |
| P1 | M5 | M4 |
| P2 | M6 | M5 |
| P3 (proposta, DEC-62) | M7 | (não existe no PRD) |

O PRD v1.1 (10/11/2026, E30) já usa a numeração deste roadmap.

### Sequência com 1 dev

Um dev, o dono do produto, com agentes de IA em paralelo (DEC-01, DEC-02, 10/11/2026). Modelo de identidade e tenancy (primeira parte do EP-94) antes do EP-04 e do EP-05; depois o M0, com a discovery (EP-90) feita pelo mesmo dev; no fim do M0, o resto do EP-94 e o EP-95, como gate do M1. O console vem depois do M2, salvo o que os agentes de IA adiantarem em paralelo, área por área, conforme o EP-92 entrega. Quanto isso encurta o caminho crítico fica em VAL-41.

## Regras do plano

- Pedido que surgir na discovery entra no catálogo com fase. Só vira P0 técnico se a clínica piloto precisar dele para operar (DEC-46), por decisão do dono.

---

## M0d Design do produto

**Objetivo:** fechar o desenho do produto novo antes de construir em cima dele: o que entra no P0 técnico, como os dados e a configuração se organizam e como a interface funciona.

Começa junto com o M0 e não espera o fim dele. Cada parte tem um gate próprio, ligado ao que ela bloqueia:

| Parte | Épico | Bloqueia | Gate |
|---|---|---|---|
| Discovery com as clínicas atuais | EP-90 | Produto e UX, modelo de dados | Antes do fim do M0 (R-13) |
| Decisão de marca | EP-91 | Tema do design system e nome do produto. Domínio e nome do app OAuth não esperam a marca: domínio provisório neutro, congelado até depois do M3 (DEC-04, 10/11/2026; nome em VER-54) | Marca definitiva (nome, logotipo, cor, tipografia, tom de voz) até o início do piloto em staging (M3b) (DEC-03, aberto); sem ela, o piloto segue com o tema neutro (R-24). Domínio provisório registrado antes do load balancer do M0 e da verificação do Google no M1 (VER-54) |
| Produto e UX | EP-92 | Telas do M3a | Fluxos e telas de uma área prontos antes de o M3a construí-la |
| Design system e identidade visual | EP-93 | EP-30, EP-31 | Fundações e especificação dos componentes base antes do EP-30. A implementação em código é esforço de dev no M3a (EP-30) |
| Modelo de dados | EP-94 | EP-05 (módulos), M1 | Identidade e tenancy antes do EP-04 e do EP-05; domínio durante o M0, depois da discovery, antes do M1 |
| Modelo de configuração | EP-95 | EP-10, EP-13 | Antes do M1 |

**Critério de pronto (a), antes do M1:**

- Discovery feita com dono e equipe das duas clínicas: tarefas do dia a dia observadas, [catálogo](../02-requisitos/catalogo-de-features.md) revisado contra a v0 em uso, como referência. Os itens `*` já vão para o P0 lançamento (DEC-46); o uso real deles na v0 (VER-06) fica só como referência.
- Confirmado se a clínica piloto tem mais de uma unidade (VER-55). Se tiver, unidades (F-AGN-10) voltam ao P0 técnico.
- [Catálogo](../02-requisitos/catalogo-de-features.md) (ACE-08, com as fases do DEC-46), [Modelo de dados](../03-arquitetura/modelo-de-dados.md) (ACE-03, com os desvios de estado do PRD 5.2) e [Configurações](../03-arquitetura/configuracoes.md) (ACE-05) aceitos em 10/11/2026.
- [UX e interface](../03-arquitetura/ux-e-interface.md) aceita como base (ACE-06, ACE-07, 10/11/2026); o dono ajusta tela a tela no M0d e no M3a, sem novo aceite formal.
- Protótipos dos fluxos críticos 2, 3 e 4 de [UX e interface](../03-arquitetura/ux-e-interface/fluxos-criticos.md) testados com a equipe de cada clínica. O fluxo 1 (cadastro self-service) é testado no M4.
- Design system com fundações (tokens, tipografia, espaçamento, estados) e tema neutro provisório, só claro (DEC-39). Domínio provisório neutro registrado (DEC-04, VER-54).

**Critério de pronto (b), por área, com gate no M3a:**

- Telas e estados da área desenhados (EP-92) e componentes base e de domínio especificados (EP-93) antes de o M3a construir a área.
- Tema da marca até o início do M3b, ou piloto com o tema neutro.

**Dependências:** disponibilidade das clínicas para entrevistas e testes; acesso de leitura às fontes da v0; decisão de marca pelo dono.

---

## M0 Foundation

**Objetivo:** base técnica em GCP onde qualquer módulo pode ser construído, testado e implantado com rollback.

**Épicos:** [EP-00](epicos/m0-foundation.md) (higiene do legado, em paralelo) e EP-01 a EP-08: monorepo, Terraform GCP, CI/CD, auth e RBAC, tenancy e banco, outbox e filas, observabilidade, segredos e credenciais por tenant.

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

**Dependências:** contas GCP e billing; acesso admin ao GitHub; ADRs 0001 a 0011, 0015 e 0016 aceitas (ACE-02, 10/11/2026; as VAL-* abertas podem reabrir um ADR); domínio provisório registrado (VER-54); tabelas de identidade e tenancy do [Modelo de dados](../03-arquitetura/modelo-de-dados.md) fechadas (EP-94).

Detalhe técnico: [gcp-topologia.md](../04-infra/gcp-topologia.md), [monorepo.md](../04-infra/monorepo.md), [ambientes-e-deploy.md](../04-infra/ambientes-e-deploy.md), [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md).

---

## M1 Core + agente

**Objetivo:** o agente novo, com desenho próprio, cobre no WhatsApp as capacidades do agente atual (F-IAG-01 a F-IAG-12 do [catálogo](../02-requisitos/catalogo-de-features/agente-de-ia.md#agente-de-ia-iag)), em staging, com um número de teste.

**Épicos:** EP-10 a EP-16: configuração e catálogo versionado, channel gateway WhatsApp, conversation store e buffer, agent runtime, CRM base para as ferramentas do agente, sandbox, evals do agente.

**Critério de pronto:**

- Serviço `webhooks` recebe eventos do app Meta de teste, valida assinatura e deduplica (AT-02).
- Texto, áudio transcrito, imagem descrita e PDF tratados. Mensagens em sequência agrupadas antes da resposta.
- Ferramentas de conversa cobrindo as capacidades atuais: salvar nome, mover funil, classificar, passar para humano. Ferramentas de agenda rodam contra um `CalendarProvider` falso.
- Persona e regras de referência (a partir das clínicas da v0) escritas no [modelo de configuração](../03-arquitetura/configuracoes.md) como release publicado, não como prompt solto.
- Suite de eval do agente passa no gate definido (casos derivados das conversas reais, anonimizados). Compara resultado (agendou, classificou, passou para humano, recusou), não texto. AT-08, AT-09 e o caso de injeção indireta em conteúdo do paciente (PDF, áudio, imagem) sem falha. É gate do M1 por segurança (zero falsa reserva, zero vazamento) e porque escolhe o provider de LLM (DEC-29, DEC-46, 10/11/2026). AT-10 fica sem épico: a importação do site saiu (DEC-34, 10/11/2026).
- Policy packs CFM, CFO e CFBM na configuração (DEC-14, 10/11/2026). Revisão jurídica dos três antes do piloto (JUR-07, [R-26](riscos.md)).
- Kill switch por tenant (`kill_switches`) e pausa por conversa (`conversations.ai_mode = paused`/`handoff`) funcionando. Ficam no M1 porque o go-live da clínica piloto os usa (DEC-46). Freio anti-loop com robôs ativo. Opt-out e pedido de humano suspendem a conversa (SYS-CH-05).
- Ações externas iniciadas: verificação do app OAuth do Google para os escopos de Calendar (nome do app, domínio provisório neutro de prod (DEC-04, VER-54) e política de privacidade prontos) e pedido de Tech Provider à Meta (modelo B para clínicas novas; a clínica piloto fica no modelo A, app por clínica; DEC-31, 10/11/2026).
- Sandbox não gera envio real nem mutação externa (AT-18).
- Provider de LLM do go-live escolhido por eval entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência; JUR-13 é critério eliminatório (DEC-29, 10/11/2026; [ADR-0012](../adr/0012-provider-de-llm.md), VAL-16). Proposta: o modelo secundário, de outro provider, passa no mesmo eval e no JUR-13 ([ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md), ACE-41).

**Dependências:** M0; modelo de dados e de configuração aprovados (EP-94, EP-95); número e app Meta de teste; dataset anonimizado autorizado ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)); prompts atuais como referência (repositório privado `glow-hub-docs`, `docs/04-agentes/`).

Detalhe: [agent-runtime.md](../03-arquitetura/agent-runtime.md), [integracoes.md](../03-arquitetura/integracoes.md).

---

## M2 Agenda + CRM

**Objetivo:** cobrir agenda, contatos e CRM e automações (features P0 técnico de F-AGN, F-CRM e F-AUT no [catálogo](../02-requisitos/catalogo-de-features.md)), com as garantias de consistência do PRD.

**Épicos:** EP-20 a EP-24: Google Calendar provider, scheduling engine, CRM completo, automações de mensagens, comparecimento e métricas. Meta CAPI (EP-25) e lembrete de consulta (EP-26) foram para o M4 (DEC-13, DEC-17, 10/11/2026).

**Critério de pronto:**

- OAuth Google por tenant com refresh e alerta de token revogado. Free/busy respeita compromissos pessoais. Férias e bloqueios entram por evento na agenda Google: dia inteiro ou bloqueio conta como ocupado (DEC-18, 10/11/2026).
- Agendar, remarcar e cancelar com link do Meet quando online. AT-03 a AT-06 e AT-15 passam.
- Reserva ambígua vai para `needs_reconciliation` com alerta.
- Features F-AUT-01, F-AUT-02, F-AUT-04 a F-AUT-06, F-ATD-16 rodando por `scheduled_jobs` com simulação; parâmetros vêm da configuração publicada (os valores da v0 servem só de referência). Opt-out cancela jobs da conversa. AT-07 e AT-16 passam. Alertas de indicador (F-ANL-07) ficam no M4 (DEC-46).
- Lembrete automático de consulta (SYS-AUT-01) não é obrigatório para o piloto: entra até o M4 (DEC-17, 10/11/2026).
- Comparecimento registrado com `attendance_source` e F-ANL-05 (origem e marcos) consultável no console.
- Funis configuráveis (F-CRM-03), etiquetas, origem do lead (incluindo `ctwa_clid`) e timeline.
- Agente passa a suite completa com Google Calendar real em staging.

**Dependências:** M1; app OAuth Google em status "In production" (nunca "Testing": refresh token expira em 7 dias), com verificação dos escopos sensíveis iniciada no M1, para o domínio de prod e o de staging definido no EP-02 ([R-20](riscos.md)); [ADR-0014](../adr/0014-calendar-provider-google.md) aceito (ACE-19, 10/11/2026).

Detalhe: [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md).

---

## M3 Console novo + piloto

**Objetivo:** a clínica piloto opera na plataforma nova, num console novo que cobre as features P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md). Ela entra por onboarding normal, sem migração de dados ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)).

Tem duas partes. M3a pode começar durante o M1, com agentes de IA em paralelo (DEC-01), área por área, conforme o EP-92 entrega fluxos e telas.

| Parte | Conteúdo |
|---|---|
| M3a Console novo | EP-30 a EP-33: Next.js com o design system novo, inbox com realtime, telas das features P0 técnico, admin da plataforma e estado do tenant. Recursos da v0 fora do PRD (EP-39) e checkout de assinatura (Asaas, DEC-47) foram para o M4 (DEC-46, 10/11/2026). Arquitetura de informação de [UX e interface](../03-arquitetura/ux-e-interface.md), sem copiar telas, menu ou rotas da v0 |
| M3b Piloto | EP-36 (só a parte de go-live), EP-38: onboarding da clínica piloto (cadastro assistido pela operação, configuração do zero no console, conexão do WhatsApp, OAuth Google feito pela clínica, eval antes de ligar o agente), prontidão operacional e jurídica, treino da equipe, go-live |

**Critério de pronto:**

- Toda feature de fase P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md) funciona no console novo, desktop e celular. O teste de aceite compara o resultado da tarefa, não a tela.
- Antes do go-live, uma pessoa da clínica piloto testou o tenant de demonstração e a equipe foi treinada por papel. Depois do go-live, atender, assumir e devolver, agendar e remarcar, mover no funil e confirmar presença feitos sem ajuda.
- Estado do tenant (`onboarding`, `active`, `restricted`, `suspended`; [`tenant_status`](../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)) aplicado na API e cortesia fora das métricas. Sem estado `trialing` (DEC-07, 10/11/2026). Checkout de assinatura (Asaas, DEC-47) fica no M4 (DEC-46, 10/11/2026).
- Controles de ativação no sistema novo: pausa de automações por tenant e allowlist de teste do agente (F-IAG-14, P0 técnico; DEC-46).
- Inbox atualiza em tempo real via SSE ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).
- Piloto em staging com número de teste: login, conversa, agendamento, handoff.
- Runbooks da seção 12.3 do PRD escritos. Restore do Cloud SQL testado contra RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026, [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md)). HA regional do Cloud SQL de prod ligada a partir do go-live (DEC-05, 10/11/2026). Proposta da revisão de infraestrutura de 12/11/2026: runbook de restore ensaiado com tempo por passo (VAL-57), failover medido sem perda de task nem de realtime (VAL-52, VAL-58), filas e justiça entre clínicas no teste de carga (VAL-53, VAL-54), quota de LLM do primário e do secundário compatível com o pico (VAL-59) e paging do P1 com ack funcionando (DEC-71).
- Revisão jurídica dos três policy packs (CFM, CFO, CFBM) concluída antes do piloto (JUR-07, DEC-14).
- Política de retenção decidida ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) antes do go-live da clínica piloto com dados reais. DPA do GCP e do provider de LLM, adendo de suboperadores com a clínica piloto e análise de transferência internacional fechados (EP-38).
- Configuração da clínica piloto publicada e aprovada por ela, eval rodado antes de ligar o agente.
- Clínica piloto no ar na plataforma nova.

**Dependências:** M2; EP-92 e EP-93 entregues para as áreas do console; verificação do app OAuth do Google concluída; go-live combinado com a clínica piloto; acesso admin ao app Meta e WABA da clínica piloto; OAuth do Google feito por alguém da clínica piloto.

Detalhe: [frontend.md](../03-arquitetura/frontend.md).

---

## M4 Lançamento público self-service

**Objetivo:** clínica nova se cadastra, configura, paga e conecta o WhatsApp sem a engenharia.

**Épicos:** EP-40 a EP-46: onboarding self-service, Embedded Signup como Tech Provider, billing e uso, LGPD e segurança pré-lançamento, recursos da v0 de fase P0 lançamento, termo de consentimento, documentos do paciente. Mais EP-25 (Meta CAPI), EP-26 (lembrete de consulta) e EP-39 (recursos da v0 fora do PRD), que vieram do M2 e do M3 (DEC-13, DEC-17, DEC-46, 10/11/2026). Proposta: EP-47 (nota de voz e vozes prontas, DEC-55).

**Critério de pronto:**

- Itens 1 a 10 da Definition of Done P0 do PRD (seção 17), exceto o item 8 na parte de campanha, que vai para o M5.
- Signup cria um tenant (clínica) e um owner (SYS-ID-01), usando o estado `onboarding` que já existe desde o M3. Sem trial: o tenant vai a `active` após WhatsApp conectado e pagamento (DEC-07, 10/11/2026).
- Número conectado por Embedded Signup, sem criação manual de token (modelo B, DEC-31). Sem aprovação da Meta a tempo, conexão assistida.
- Planos do produto novo (nomes e valores em DEC-19; F-COB-02, F-COB-03) cobrados por checkout de assinatura (Asaas, DEC-47) self-service, com cupom e quotas medidas. Excedente de `quota.conversations_month` cobrado por conversa (DEC-33, 10/11/2026), com DEC-36 fechado.
- Features de fase P0 lançamento do [catálogo](../02-requisitos/catalogo-de-features.md) entregues (EP-40 a EP-46, EP-25, EP-26, EP-39), incluindo os itens `*` e as unidades (salvo VER-55) que saíram do P0 técnico (DEC-46).
- Meta CAPI opt-in por clínica e desligada por padrão (DEC-13), com parecer JUR-11. Lembrete de consulta (DEC-17) e pesquisa NPS (DEC-23) desligados por padrão. Termo de consentimento (F-PRV-07, EP-45) assinado no Autentique (DEC-51), com JUR-22 fechado (DEC-37). Documento de pós-procedimento gerado do modelo do serviço e enviado depois de `attended`; o agente responde pelo documento enviado e passa o resto para a equipe (F-DOC-01 a F-DOC-04, EP-46, [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)), com JUR-25 fechado. AT-24 passa.
- Testes do modelo de ameaças (PRD 10.3) no CI. Pedido do titular (acesso, exclusão) atendido por fluxo auditado no console. O mecanismo, o expurgo em modo relatório e o atendimento mínimo pela operação vêm do P0 técnico ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)).
- Critério de liberação do PRD 13.1 cumprido.
- Se o DEC-55 confirmar: nota de voz com voz pronta pelo Google Cloud TTS (DEC-56), desligada por padrão; AT-26 e AT-30 passam; VER-63 fechado.

**Dependências:** M3; planos e preços do produto novo (DEC-19, prazo início do M4); DEC-36 ("conversa não faturada"), por causa do DEC-33; aprovação Meta como Tech Provider ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md), DEC-31); conta Asaas da plataforma (VER-45) e API validada (VER-56); decisão sobre créditos pré-pagos (DEC-48); revisão jurídica de termos, privacidade e DPA; pareceres JUR-11 (CAPI), JUR-22 (termo de consentimento) e JUR-25 (documentos do paciente); template com documento (VER-59) e renderizador de PDF (VAL-43); para o EP-47: DEC-55, DEC-58, ACE-28, VER-63, VAL-44, VAL-45.

---

## M5 Marketing P1

**Objetivo:** a clínica aprova e publica campanha Meta na própria conta, com teto e pausa, e vê gasto separado dos resultados internos. Também entram aqui o pagamento do paciente pelo chat e a gestão financeira ([ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md), DEC-45, DEC-47, 10/11/2026): são P1, independentes do marketing, e podem ser entregues antes dele.

**Épicos:** EP-50 a EP-55: briefing e copy, conexão Meta Ads, aprovação e BudgetGuard, executor de campanhas, sync de insights e atribuição, recomendação por capacidade agregada. Mais EP-56 (pagamento do paciente), EP-57 (gestão financeira) e EP-58 (prontuário mínimo e documento redigido por IA, DEC-38, DEC-52). Proposta: EP-59 (clone de voz e ligações recebidas no WhatsApp), EP-96 (precificação por procedimento, [ADR 0030](../adr/0030-precificacao-por-procedimento.md), DEC-67) e EP-97 (DRE gerencial, [ADR 0031](../adr/0031-dre-gerencial.md), DEC-68).

**Critério de pronto:** gate de Marketing P1 do PRD (seção 17). Pagamento: o agente envia o link, o sinal obrigatório segura o horário e só confirma com o evento do Asaas, a reserva não paga expira e libera o horário (F-FIN-01 a F-FIN-05); o agente responde "já paguei" pelo estado real da cobrança e comprovante não confirma nada (F-FIN-07); a clínica vê recebimentos e saldo conforme o plano (F-FIN-06) e emite nota fiscal da cobrança paga (F-FIN-08). Prontuário: quem atendeu escreve e assina a evolução, o LLM redige o documento e nada sai sem a aprovação do profissional (F-DOC-05, F-DOC-06; AT-25 passa). AT-11, AT-12, AT-13 e AT-17 passam. F-MKT-02 (visão de mídia) e F-MKT-09 (atribuição) com dados reais e sync agendado, na área definida em [UX e interface](../03-arquitetura/ux-e-interface.md) (na v0, `meta-ads-sync` e `meta-ads-analyze` não têm rotina agendada). Voz (proposta): o agente atende pelo WhatsApp, declara IA e transcrição, não diz "agendado" sem confirmação e manda a confirmação por texto; clone só com consentimento; AT-27 a AT-29. Precificação (proposta): a clínica informa os custos de um serviço e vê custo, margem atual e preço sugerido pela margem alvo; o preço só muda por rascunho e publicação da configuração, os números de F-FIN-06 não mudam e o agente não lê custo nem margem (F-FIN-09; AT-34). DRE gerencial (proposta): o dono vê por mês receita, custo dos procedimentos, despesas fixas, marketing e resultado, com a procedência de cada linha; lançamento manual só entra na DRE, linha sem dado fica vazia e não zero, os números de F-FIN-06 não mudam e o agente não lê nada da DRE (F-FIN-10; AT-35).

**Dependências:** M4; app Meta com permissões de Marketing API aprovadas; [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) cobrindo dados enviados a plataformas de anúncio. Para EP-56 e EP-57: billing no Asaas do M4 (EP-42), VER-56, VER-57, VAL-42, JUR-23, DEC-49 e DEC-50. Para EP-58: EP-46 e JUR-24. Para o EP-59: ACE-27, DEC-57, DEC-59, contrato ElevenLabs Enterprise com ZRM (DEC-56), JUR-29 (pergunta do SAC), VER-60, VER-61, VAL-46. Para o EP-96: ACE-30, DEC-67 e EP-56. Para o EP-97: ACE-31, DEC-68, EP-54, EP-56, EP-57 e EP-96 (a precificação aceita, ACE-30).

---

## M6 P2

**Objetivo:** expandir canais de mídia e autonomia limitada, e extrair componentes só onde a escala pedir.

**Épicos:** EP-60 a EP-64: Google Ads, otimização dentro de envelope, integrações de ERP e múltiplas unidades, extração de workers, widget de chat web. Proposta: EP-65 (ligação feita pelo agente; telefone comum sob demanda).

**Critério de pronto:** Done do M6 do PRD v1.1 (políticas limitam alterações financeiras, mudanças reversíveis quando o provider permite, sem exportação de dados sensíveis). Itens sob demanda entram só com cliente pedindo.

**Dependências:** M5; tração comercial que justifique cada épico; para o EP-65: JUR-29, VER-62, VAL-47.

---

## M7 Estúdio de conteúdo (P3)

Proposta ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md), [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)). Fase, escopo e ordem em relação ao M6 em DEC-62.

**Objetivo:** a clínica produz e publica conteúdo com a própria mídia, sem agência: um agente estrategista propõe o plano a partir das métricas, a plataforma gera imagem e vídeo, a clínica edita o vídeo (gerado ou próprio) sem sair da plataforma, aprova e publica.

**Épicos:** EP-70 a EP-76: biblioteca de mídia e kit de marca, pipeline de geração e imagem, vídeo curto e montagem, avatar do profissional, posts orgânicos, agente estrategista, editor de vídeo. Ordem de entrega: EP-70 a EP-74, EP-76 (editor de vídeo, que grava o plano nas revisões do EP-74) e EP-75; o estrategista vem por último porque usa as métricas de criativos e posts que os outros épicos passam a gravar.

**Critério de pronto:** a clínica aceita um item do plano do estrategista, gera o criativo com a própria mídia, aprova a revisão exata e vê o post publicado e medido (F-MKT-14, F-CNT-01 a F-CNT-09). Vídeo com avatar só publica com o aceite da pessoa retratada, e a revogação apaga o avatar no fornecedor (AT-31). Nenhum dado de paciente chega a fornecedor de geração (AT-32). O estrategista não publica, não gasta e não gera mídia sozinho (AT-33). Edição de vídeo: a clínica corta, junta, põe transição, legenda, trilha e capa em um vídeo gerado ou próprio, exporta em 9:16, 1:1 e 16:9 com o kit de marca, e o que publica é a revisão aprovada; trilha sem declaração de direitos é recusada, e mudar o plano de edição invalida a aprovação (SYS-CNT-10, SYS-CNT-11; AT-36).

**Dependências:** M5 (EP-51 a EP-54: conexão Meta, aprovação, executor e métricas). Não depende do M6. Antes de começar: piloto de geração (VAL-49) e fornecedor por tipo de mídia (DEC-63); itens dos fornecedores (VER-64); permissões da Meta para publicar (VER-65); JUR-30, JUR-31 e JUR-32; ACE-29; planos e franquias (DEC-65). Para o EP-73: DEC-64. Para o EP-72: VAL-50. Para o EP-76: ACE-32, VAL-51, VER-66, DEC-70, JUR-32 (provider de transcrição) e JUR-33.
