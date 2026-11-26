---
id: PLAN-ROADMAP
kind: doc
title: Roadmap
---

# Roadmap

Sequência de projetos da plataforma `autosales`, do desenho do produto e da fundação em GCP até o marketing P2 e o estúdio de conteúdo P3 (proposta), com a clínica piloto entrando por onboarding no PROJ-3. Adapta a [seção 14](../02-requisitos/system-prd/14-decomposicao-tecnica.md) do [PRD](../02-requisitos/system-prd.md) ao fato de já existir um produto rodando (Glow Hub, a v0).

A plataforma é desenhada do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). A v0 é referência: capacidades, comportamento e lições informam o catálogo. Não há migração de dados da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). O escopo de cada iniciativa vem do [Catálogo de features](../02-requisitos/catalogo-de-features.md), não das telas da v0.

Este documento é o dono da sequência, dos gates, do critério de pronto e das estimativas. O "Pronto quando" de [Escopo e fases](../00-visao/escopo-e-fases.md) (dono do escopo de cada fase) e o "Done" da [seção 14](../02-requisitos/system-prd/14-decomposicao-tecnica.md) do PRD resumem o critério de pronto daqui. As dependências entre itens do plano ficam no frontmatter de cada arquivo ([convenções](README.md#frontmatter)); as linhas "Dependências" daqui são o dono só das condições externas sem ID (contas, acessos, aprovações de terceiros, disponibilidade de pessoas, tração comercial) e do contexto, e terminam com link para o frontmatter do projeto. Não repetem `PROJ-*`, `MS-*` nem pendências (`DEC-*`, `ACE-*`, `JUR-*`, `VER-*`, `VAL-*`): uma condição externa acompanhada por pendência é descrita em palavras, e o ID fica no `blocked_by` ou no `resolves`.

Este documento usa a hierarquia do Linear: iniciativa > projeto > milestone (`MS-*`). A hierarquia, o nome de fase que os outros docs também dão à iniciativa e os milestones de cada projeto estão no [índice](README.md). Riscos em [riscos.md](riscos.md). Operação no Linear em [linear.md](linear.md).

## Premissas do plano

| Premissa | Valor |
|---|---|
| Equipe | 1 dev, o próprio dono do produto, que paraleliza o trabalho com agentes de IA (DEC-01, 10/11/2026). Não há PO nem designer separados. Os tetos de prazo abaixo são os antigos, sem reestimativa: VAL-41 |
| Unidade | Esforço em semanas de dev, separado do tempo de relógio. **Hipótese**, não compromisso. Sem datas de calendário |
| Capacidade | 20% de cada semana reservado para legado, suporte às clínicas e ações externas. Relógio = esforço / 0,8 |
| Ponto de partida | 08/11/2026. 2 clínicas em produção no legado (desde 07/07/2026 e 27/10/2026) |
| Legado | Supabase + n8n + painel Lovable seguem operando para as clínicas da v0. O desligamento da v0 e o destino dos dados dela ficam fora deste plano ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| Canal | WhatsApp Cloud API desde o PROJ-1. A operação é WhatsApp-first |
| Desenho | Do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Discovery, produto, UX, design system, marca, modelo de dados e modelo de configuração formam o projeto PROJ-0d, antes e em paralelo ao PROJ-0 |
| Design e discovery | Feitos pelo mesmo dev: discovery, UX, design system e marca (DEC-02, 10/11/2026). O esforço entra no caminho crítico ([R-25](riscos.md)); quanto, fica em VAL-41. A implementação em código dos componentes do design system (MS-93) é contada no PROJ-3a (MS-30) |
| Critério do P0 técnico | O P0 técnico é o mínimo para a clínica piloto operar: canal, agente, agenda, CRM básico, inbox, configuração mínima (DEC-46, 10/11/2026). Ser da v0 não dá precedência. O resto vai para o P0 lançamento (PROJ-4) ou depois |
| Referência da v0 | Capacidades da v0 são insumo do [catálogo](../02-requisitos/catalogo-de-features.md), não gate. Antes do go-live da clínica piloto entram as features P0 técnico do catálogo. O teste de aceite compara o resultado da tarefa, não a tela |
| Revisão | Revisar estimativas ao fim de cada projeto com o tempo real gasto |

## Mudanças em relação ao PRD

| PRD v1.0 (seção 14) | Este roadmap | Motivo |
|---|---|---|
| (não existe) | PROJ-0d Design do produto, antes e em paralelo ao PROJ-0 | Domínio, dados, configuração e interface desenhados do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)) |
| M0 Foundation | PROJ-0 Foundation, com GCP e Terraform definidos | Nuvem escolhida ([ADR-0001](../adr/0001-migracao-total-para-gcp.md)) |
| M1 Clinic Core + Sandbox com chat web | PROJ-1 Core + agente, com WhatsApp já no PROJ-1 | A clínica piloto opera no WhatsApp (DEC-46, 10/11/2026). Chat web fica como sandbox interno |
| M2 Scheduling + CRM | PROJ-2 Agenda + CRM cobrindo as features P0 técnico do catálogo | Agente atual agenda pelo Google Agenda |
| (não existe) | PROJ-3 Console novo + piloto: PROJ-3a no P0 técnico, junto com o M1 e o M2; PROJ-3b no Piloto | Antes de abrir para novos clientes, a clínica piloto entra por onboarding assistido ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| M3 Public Beta | PROJ-4 Lançamento público | Onboarding, billing e Embedded Signup do M3 do PRD v1.0 formam o PROJ-4 (P0 lançamento) |
| M4 Marketing P1 | PROJ-5 Marketing P1 | Renumerado |
| M5 Optimization P2 | PROJ-6 Otimização e integrações | Renumerado. Recebe também o widget de chat web, que o PRD v1.0 punha no P0 (MS-64) |
| (não existe) | PROJ-7 Estúdio de conteúdo P3 (proposta) | Pedido do dono em 11/11/2026: estrategista de campanhas, geração de imagem e vídeo e posts ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), DEC-62); edição de vídeo ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32) |

O PRD v1.1 (10/11/2026, ACE-09) já usa a numeração deste roadmap.

O PRD v1.0 colocava briefing de campanha e rascunho de copy (SYS-MKT-01, SYS-MKT-02) e o widget de chat web para o site da clínica no P0. Aqui o briefing e a copy ficam no PROJ-5 e o widget no PROJ-6 (MS-64), porque a clínica piloto e o lançamento não precisam deles (mantido no DEC-46, 10/11/2026).

## Visão geral

```mermaid
flowchart LR
  subgraph PROJ0d[PROJ-0d Design do produto]
    DSC[Discovery] --> UX[Produto e UX]
    DSC --> DM[Modelo de dados]
    DM --> CF[Modelo de configuração]
    MRC[Marca] -.tema.-> DS[Design system]
    UX --> DS
  end
  DM -- identidade e tenancy --> PROJ0[PROJ-0 Foundation]
  PROJ0 --> PROJ1[PROJ-1 Core + agente]
  DM --> PROJ1
  CF --> PROJ1
  PROJ1 --> PROJ2[PROJ-2 Agenda + CRM]
  PROJ0 --> W[PROJ-3a Console novo]
  UX --> W
  DS --> W
  PROJ1 -.backend de cada tela.-> W
  PROJ2 -.backend de cada tela.-> W
  PROJ2 --> C[PROJ-3b Piloto]
  W --> C
  PROJ0 -.MS-38 em paralelo.-> C
  C --> PROJ4[PROJ-4 Lançamento público]
  PROJ4 --> PROJ5[PROJ-5 Marketing P1]
  PROJ5 --> PROJ6[PROJ-6 Otimização e integrações]
  PROJ5 -.proposta.-> PROJ7[PROJ-7 Estúdio de conteúdo P3]
```

| Projeto ou grupo | Esforço (semanas de dev, hipótese) | Relógio fixo | Resultado |
|---|---|---|---|
| PROJ-0d Design do produto | 2 a 3 (modelo de dados e de configuração). Discovery, UX, design system e marca: mesmo dev (DEC-02), esforço a reestimar em VAL-41 (antes: 4 a 6 semanas de PO e design, fora do esforço de dev) | Agenda das clínicas para a discovery e os testes de protótipo; decisão de marca pelo dono | Catálogo validado com as clínicas, modelo de dados e de configuração aprovados, fluxos e telas desenhados, design system com tema neutro |
| PROJ-0 Foundation | 4 a 6 | — | Staging reproduzível em GCP, deploy com rollback, auth, tenancy, outbox |
| PROJ-1 Core + agente | 5 a 7 | — | Agente novo responde no WhatsApp de teste cobrindo as capacidades de conversa da v0 |
| PROJ-2 Agenda + CRM | 5 a 7 | — | Agendar, remarcar, cancelar, automações e CRM cobrindo as features P0 técnico do catálogo |
| PROJ-3a Console novo | 6 a 9 | — | Console com o design system novo cobrindo as features P0 técnico do catálogo, e admin |
| PROJ-3b Piloto | A reestimar sem a migração (no máximo 3 a 4) | A definir (VAL-41; antes: piloto em staging de no mínimo 2 semanas) | Clínica piloto no ar na plataforma nova, por onboarding |
| PROJ-4 Lançamento público (2 projetos) | 4 a 6 | — | Clínica nova entra sozinha, paga e conecta o número. Proposta: agente responde por nota de voz com voz pronta (DEC-55) |
| PROJ-5 Marketing P1 (4 projetos) | A reestimar em VAL-41 (antes: 6 a 8, só com MS-50 a MS-55) | — | Campanha Meta aprovada, publicada e pausável pela clínica. Paciente paga pelo link do agente, com o horário confirmado só pelo evento do Asaas; gestão financeira e nota fiscal; prontuário mínimo com documento aprovado pelo profissional. Proposta: clone de voz da equipe e ligações recebidas no WhatsApp, precificação por procedimento, DRE gerencial |
| PROJ-6 Otimização e integrações | Em aberto | — | Google Ads, otimização limitada, multiunidade, ligação feita pelo agente (proposta); ERP, widget de chat web e telefone comum só sob demanda |
| PROJ-7 Estúdio de conteúdo P3 (proposta) | Em aberto; estimar depois do piloto VAL-49 | Contrato com fornecedor de geração, App Review da Meta para publicar em Instagram e Página (VER-65), pareceres JUR-30 a JUR-33 | A clínica recebe um plano do estrategista, gera imagem e vídeo com a própria mídia, edita o vídeo, aprova e publica o post |

PROJ-3, PROJ-4 e PROJ-5 são grupos de projetos: PROJ-3 reúne PROJ-3a e PROJ-3b, com estimativa e critério de pronto por projeto, porque cada um fecha uma iniciativa; PROJ-4 e PROJ-5 se dividem em projetos por tema, com estimativa e critério de pronto únicos por grupo.

Em relação ao plano anterior (porte da v0), o desenho do zero acrescenta o PROJ-0d e sobe o PROJ-3a de 5 a 7 para 6 a 9 semanas (design system e telas novos em vez de componentes portados). Sem a migração ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)), saem ETL, import de usuários, cutover com seu relógio fixo e o antigo M3c (sem ID PROJ-*); o esforço do PROJ-3b e o caminho crítico ficam a reestimar. Hipótese, como o resto.

O DEC-46 (10/11/2026) tira do PROJ-1 ao PROJ-3 os itens `*`, o checkout de assinatura (Asaas, DEC-47) e as unidades (salvo VER-55) e os põe no PROJ-4, junto com Meta CAPI, lembrete de consulta, NPS, documentos do paciente (DEC-52) e termo de consentimento (DEC-13, DEC-17, DEC-23, DEC-37). As faixas de PROJ-2, PROJ-3a e PROJ-4 acima são as de antes dessa mudança; reestimar em VAL-41. A do PROJ-5 também: entraram MS-56 a MS-59, MS-96 e MS-97 depois dela.

Caminho crítico em semanas de relógio, com a reserva de 20% aplicada ao esforço:

| Marco | 1 dev com agentes de IA em paralelo (DEC-01) |
|---|---|
| Esforço até o go-live da clínica piloto | PROJ-0d + PROJ-0 + PROJ-1 + PROJ-2 + PROJ-3a + PROJ-3b. Quanto os agentes de IA tiram do caminho crítico, rodando partes em paralelo, fica em VAL-41 |
| Clínica piloto no ar | No máximo 35 a 49 (teto antigo de 1 dev, que deixava discovery, UX, design system e marca fora do esforço de dev); a reestimar em VAL-41 |

Hipótese a validar no fim do PROJ-0d e do PROJ-0. Supõe que UX e design system de cada área ficam prontos antes de o PROJ-3a construí-la; como o mesmo dev faz os dois (DEC-02), o desenho da área vem antes da construção dela. O lançamento público espera o fim do PROJ-3.

### Correspondência entre iniciativas e projetos

Fora desta pasta, os documentos também chamam a iniciativa de fase; projeto (`PROJ-*`) e milestone (`MS-*`) têm o mesmo nome em todos os docs. O PRD v1.0 tem numeração própria (M0 a M5), que não coincide com a dos projetos. Esta tabela é a referência.

| Iniciativa (fase em [Escopo e fases](../00-visao/escopo-e-fases.md)) | Projetos | PRD v1.0 (seção 14) |
|---|---|---|
| Fundação | [PROJ-0d](iniciativas/1-fundacao/proj-0d-design-do-produto/README.md) (design) e [PROJ-0](iniciativas/1-fundacao/proj-0-foundation/README.md) | M0 (PROJ-0d não existe no PRD) |
| P0 técnico | [PROJ-1](iniciativas/2-p0-tecnico/proj-1-core-e-agente/README.md), [PROJ-2](iniciativas/2-p0-tecnico/proj-2-agenda-e-crm/README.md), [PROJ-3a](iniciativas/2-p0-tecnico/proj-3a-console-novo/README.md) | M1, M2 |
| Piloto | [PROJ-3b](iniciativas/3-piloto/proj-3b-piloto/README.md) | (não existe no PRD) |
| P0 lançamento | PROJ-4, em 2 projetos: [self-service](iniciativas/4-p0-lancamento/proj-4a-self-service/README.md) e [recursos de lançamento](iniciativas/4-p0-lancamento/proj-4b-recursos-de-lancamento/README.md) | M3 |
| P1 | PROJ-5, em 4 projetos: [campanhas Meta](iniciativas/5-p1/proj-5a-campanhas-meta/README.md), [pagamento e financeiro](iniciativas/5-p1/proj-5b-pagamento-e-financeiro/README.md), [prontuário](iniciativas/5-p1/proj-5c-prontuario/README.md) e [voz](iniciativas/5-p1/proj-5d-voz/README.md) | M4 |
| P2 | [PROJ-6](iniciativas/6-p2/proj-6-otimizacao-e-integracoes/README.md) | M5 |
| P3 (proposta, DEC-62) | [PROJ-7](iniciativas/7-p3/proj-7-estudio-de-conteudo/README.md) | (não existe no PRD) |

O PRD v1.1 (10/11/2026, ACE-09) já usa a numeração deste roadmap.

A execução é acompanhada no Linear com estes mesmos nomes: [linear.md](linear.md).

### Sequência com 1 dev

Um dev, o dono do produto, com agentes de IA em paralelo (DEC-01, DEC-02, 10/11/2026). Modelo de identidade e tenancy (primeira parte do MS-94) antes do MS-05 e do MS-04; depois o PROJ-0, com a discovery (MS-90) feita pelo mesmo dev; dentro do PROJ-0, o MS-05 vem antes do MS-04, porque memberships e convites usam as tabelas e a RLS do MS-05, e o envio do convite espera a outbox do MS-06 (decisão do dono, 21/11/2026); no fim do PROJ-0, o resto do MS-94 e o MS-95, como gate do PROJ-1. O console (PROJ-3a) começa durante o PROJ-1, com agentes de IA em paralelo (DEC-01), área por área: cada tela entra quando o desenho da área (MS-92, MS-93) e o backend que ela usa existem; as dependências de cada tela estão no frontmatter dos milestones do PROJ-3a (decisão do dono, 21/11/2026). O MS-20 também começa durante o PROJ-1, para o vídeo da verificação do app Google: depende do MS-06, do MS-08 e do MS-10 (frontmatter) e começa depois do MS-10 (VER-17; decidido em 25/11/2026). Quanto isso encurta o caminho crítico fica em VAL-41.

## Regras do plano

- Pedido que surgir na discovery entra no catálogo com a iniciativa (coluna Fase do catálogo). Só vira P0 técnico se a clínica piloto precisar dele para operar (DEC-46), por decisão do dono.

---

## PROJ-0d Design do produto

**Objetivo:** fechar o desenho do produto novo antes de construir em cima dele: o que entra no P0 técnico, como os dados e a configuração se organizam e como a interface funciona.

Milestones em [PROJ-0d Design do produto](iniciativas/1-fundacao/proj-0d-design-do-produto/README.md). Começa junto com o PROJ-0 e não espera o fim dele. Cada parte tem um gate próprio, ligado ao que ela bloqueia:

| Parte | Milestone | Bloqueia | Gate |
|---|---|---|---|
| Discovery com as clínicas atuais | MS-90 | Produto e UX, modelo de dados | Antes do fim do PROJ-0 (R-13) |
| Decisão de marca | MS-91 | Tema do design system e nome do produto. Domínio e nome do app OAuth não esperam a marca: domínio provisório neutro, congelado até depois do PROJ-3 (DEC-04, 10/11/2026; nome em VER-54) | Marca definitiva (nome, logotipo, cor, tipografia, tom de voz) até o início do piloto em staging (MS-36) (DEC-03, aberto); sem ela, o piloto segue com o tema neutro (R-24). Domínio provisório registrado antes do load balancer do PROJ-0 e da verificação do Google no PROJ-1 (VER-54) |
| Produto e UX | MS-92 | Telas do PROJ-3a | Fluxos e telas de uma área prontos antes de o PROJ-3a construí-la. As telas do PROJ-4 em diante não passam por este gate: o milestone que as constrói fecha o desenho delas a partir da base aceita (ACE-06, ACE-07), e tela ainda em proposta depende do aceite próprio dela (decidido em 25/11/2026) |
| Design system e identidade visual | MS-93 | MS-30 a MS-33 | Fundações e especificação dos componentes base antes do MS-30; componentes de domínio de cada área antes de o PROJ-3a construí-la. A implementação em código é esforço de dev no PROJ-3a (MS-30) |
| Modelo de dados | MS-94 | MS-04 (identidade), MS-05 (tenancy), PROJ-1 | Identidade e tenancy antes do MS-05 e do MS-04; domínio durante o PROJ-0, depois da discovery, antes do PROJ-1 |
| Modelo de configuração | MS-95 | MS-10, MS-13 | Antes do PROJ-1 |

**Critério de pronto (a), antes do PROJ-1:**

- Discovery feita com dono e equipe das duas clínicas: tarefas do dia a dia observadas, [catálogo](../02-requisitos/catalogo-de-features.md) revisado contra a v0 em uso, como referência. Os itens `*` já vão para o P0 lançamento (DEC-46); o uso real deles na v0 (VER-06) fica só como referência.
- Confirmado se a clínica piloto tem mais de uma unidade (VER-55). Se tiver, unidades (F-AGN-10) voltam ao P0 técnico.
- [Catálogo](../02-requisitos/catalogo-de-features.md) (ACE-08, com as iniciativas do DEC-46), [Modelo de dados](../03-arquitetura/modelo-de-dados.md) (ACE-03, com os desvios de estado do PRD 5.2) e [Configurações](../03-arquitetura/configuracoes.md) (ACE-05) aceitos em 10/11/2026.
- [UX e interface](../03-arquitetura/ux-e-interface.md) aceita como base (ACE-06, ACE-07, 10/11/2026); o dono ajusta tela a tela no PROJ-0d e no PROJ-3a, sem novo aceite formal.

**Critério de pronto (b), por área, com gate no PROJ-3a:**

- Telas e estados da área desenhados (MS-92) e componentes base e de domínio especificados (MS-93) antes de o PROJ-3a construir a área. Fundações do design system (tokens, tipografia, espaçamento, tons de estado), tema neutro provisório, só claro (DEC-39), e componentes base antes do MS-30.
- Protótipo do fluxo crítico da área ([UX e interface](../03-arquitetura/ux-e-interface/fluxos-criticos.md)) testado com a equipe de cada clínica antes de o PROJ-3a construí-la: fluxo 2 antes da inbox (MS-31), fluxos 3 e 4 antes das telas do P0 técnico (MS-32) (VER-11). O fluxo 1 (cadastro self-service) é testado no PROJ-4, no MS-40 (atribuído na revisão de 24/11/2026).
- Tema da marca até o início do piloto em staging (MS-36), ou piloto com o tema neutro. O MS-93 especifica o tema e o MS-36 o aplica no console; se a marca sair depois disso, a aplicação passa para o MS-40 (atribuído na revisão de 24/11/2026).

**Dependências:** disponibilidade das clínicas para entrevistas e testes; acesso de leitura às fontes da v0. Itens do plano e pendências (inclusive a marca): frontmatter do [PROJ-0d](iniciativas/1-fundacao/proj-0d-design-do-produto/README.md) e dos milestones.

---

## PROJ-0 Foundation

**Objetivo:** base técnica em GCP onde qualquer módulo pode ser construído, testado e implantado com rollback.

**Milestones** ([PROJ-0 Foundation](iniciativas/1-fundacao/proj-0-foundation/README.md)): MS-00 (higiene do legado, em paralelo) e MS-01 a MS-08: monorepo, Terraform GCP, CI/CD, auth e RBAC, tenancy e banco, outbox e filas, observabilidade, segredos e credenciais por tenant.

O MS-00 corre em paralelo e fica fora do critério de pronto abaixo: é ação no legado, e o fim do PROJ-0 não espera respostas das clínicas nem ações na v0. O critério dele está no próprio arquivo, a partir das pendências do campo `resolves` ([MS-00](iniciativas/1-fundacao/proj-0-foundation/ms-00-higiene-do-legado.md#pronto-quando), [linear.md](linear.md#ms-00-no-projeto-permanente)) (decidido em 25/11/2026).

**Critério de pronto:**

- `autosales-ops`, `autosales-staging` e `autosales-prod` criados por Terraform. Prod aplicado, sem dados nem tráfego de clínica (decidido em 25/11/2026).
- Push na `main` gera imagem no Artifact Registry e deploy em staging. Promoção para prod por revisão com traffic split e rollback testado em prod, com a imagem do esqueleto (decidido em 25/11/2026). Merge na `main` só por PR com os checks passando (ruleset da `main`).
- Migrações Alembic rodam como Cloud Run Job no deploy.
- Login por Identity Platform; membership e papel lidos do Postgres.
- Testes cross-tenant (AT-01) passam no CI com RLS ativa.
- Audit log gravando mutações sensíveis com ator e correlation ID (NFR-07: mecanismo no MS-05, ator de sessão no MS-04; a policy version fica no registro mutado, do MS-10 em diante).
- Evento gravado no outbox chega ao `worker` via Cloud Tasks; reentrega não duplica efeito. Sweeper reenfileira pendentes.
- Logs estruturados sem PII, traces no Cloud Trace, alerta de backlog do outbox ativo.
- Credencial de tenant gravada cifrada com KMS e lida por `credential_ref`.
- Telefone cifrado e decifrado com a DEK do tenant sob a chave `pii-fields`, e hash de busca HMAC com a chave do ambiente (MS-08; atribuído na revisão de 24/11/2026).
- Staging atrás do Load Balancer com host próprio (MS-02). Login e SSE funcionando em staging com `web` e `api` na mesma origem (MS-04, atribuído na revisão de 24/11/2026): o login é demonstrado por chamadas diretas à `api`, sem tela, e o SSE pelo ensaio da VAL-05 em rota de teste. As telas de login são do MS-30 e o stream da inbox, do MS-31.

**Dependências:** contas GCP e billing; acesso admin ao GitHub e plano que permita ruleset na `main` (VER-01); nome do domínio provisório definido (VER-54; o registro é do MS-02); ADRs 0001 a 0011, 0015 e 0016 aceitas em 10/11/2026 (as validações técnicas abertas podem reabrir um ADR). Itens do plano e pendências: frontmatter do [PROJ-0](iniciativas/1-fundacao/proj-0-foundation/README.md) e dos milestones.

Detalhe técnico: [gcp-topologia.md](../04-infra/gcp-topologia.md), [monorepo.md](../04-infra/monorepo.md), [ambientes-e-deploy.md](../04-infra/ambientes-e-deploy.md), [dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md).

---

## PROJ-1 Core + agente

**Objetivo:** o agente novo, com desenho próprio, cobre no WhatsApp as capacidades do agente atual (F-IAG-01 a F-IAG-12 do [catálogo](../02-requisitos/catalogo-de-features/agente-de-ia.md#agente-de-ia-iag)), em staging, com um número de teste.

**Milestones** ([PROJ-1 Core + agente](iniciativas/2-p0-tecnico/proj-1-core-e-agente/README.md)): MS-10 a MS-16: configuração e catálogo versionado, channel gateway WhatsApp, conversation store e buffer, agent runtime, CRM base para as ferramentas do agente e fila de trabalho, sandbox, evals do agente.

**Critério de pronto:**

- Serviço `webhooks` recebe eventos do app Meta de teste, valida assinatura e deduplica (AT-02).
- Texto, áudio transcrito, imagem descrita e PDF tratados. Mensagens em sequência agrupadas antes da resposta.
- Ferramentas de conversa cobrindo as capacidades atuais: salvar nome, mover funil, classificar, passar para humano. Ferramentas de agenda rodam contra um `CalendarProvider` falso, pela porta `scheduling.public` com implementação simulada ([MS-13](iniciativas/2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md)).
- Persona e regras de referência (a partir das clínicas da v0) escritas no [modelo de configuração](../03-arquitetura/configuracoes.md) como release publicado, não como prompt solto.
- Suite de eval do agente passa no gate definido (dataset sintético, que inclui os casos derivados dos ajustes de prompt da v0; os casos reais anonimizados entram no eval da clínica piloto, no PROJ-3b; decidido em 25/11/2026). Compara resultado (agendou, classificou, passou para humano, recusou), não texto. AT-08, AT-09, AT-10 (injeção indireta em mensagem ou conteúdo do paciente: PDF, áudio, imagem) e AT-23 sem falha. É gate do PROJ-1 por segurança (zero falsa reserva, zero vazamento) e porque escolhe o provider de LLM (DEC-29, DEC-46, 10/11/2026). O caso de conteúdo de URL saiu com a importação do site (DEC-34, 10/11/2026).
- Publicação da configuração com os gates por seção aplicados (validação, step-up e quem publica no MS-10; Simulador no MS-15; eval no MS-16) e canary por tenant com promover e abortar (MS-16), como pedem o [ciclo de vida](../03-arquitetura/configuracoes/ciclo-de-vida.md) da configuração e o PRD 7.4 (atribuído na revisão de 24/11/2026).
- Policy packs CFM, CFO e CFBM na configuração (DEC-14, 10/11/2026). Revisão jurídica dos três antes do piloto (JUR-07, [R-26](riscos.md)).
- Kill switch do agente por tenant e por canal (`kill_switches`) e pausa por conversa (`conversations.ai_mode = paused`/`handoff`) funcionando. Ficam no PROJ-1 porque o go-live da clínica piloto os usa (DEC-46). Freio anti-loop com robôs ativo. Opt-out e pedido de humano suspendem a conversa (SYS-CH-05).
- Ações externas iniciadas: verificação do app OAuth do Google para os escopos de Calendar (nome do app, domínio provisório neutro de prod (DEC-04, VER-54), política de privacidade mínima da plataforma (JUR-36) e vídeo do fluxo de conexão gravado em staging com o MS-20 prontos; decidido em 25/11/2026) e pedido de Tech Provider à Meta (modelo B para clínicas novas; a clínica piloto fica no modelo A, app por clínica; DEC-31, 10/11/2026). Este item fica no projeto, sem milestone: são pedidos a terceiro, e o critério pede o pedido feito, não a resposta ([PROJ-1](iniciativas/2-p0-tecnico/proj-1-core-e-agente/README.md#critério-de-pronto-sem-milestone); atribuído na revisão de 24/11/2026).
- Sandbox não gera envio real nem mutação externa (AT-18).
- Provider de LLM do go-live escolhido por eval entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência; JUR-13 é critério eliminatório (DEC-29, 10/11/2026; [ADR-0012](../adr/0012-provider-de-llm.md), VAL-16). Proposta: o modelo secundário, de outro provider, passa no mesmo eval e no JUR-13 ([ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md), ACE-41).

**Dependências:** número e app Meta de teste; prompts atuais como referência (repositório privado `glow-hub-docs`, `docs/04-agentes/`). Itens do plano e pendências: frontmatter do [PROJ-1](iniciativas/2-p0-tecnico/proj-1-core-e-agente/README.md) e dos milestones.

Detalhe: [agent-runtime.md](../03-arquitetura/agent-runtime.md), [integracoes.md](../03-arquitetura/integracoes.md).

---

## PROJ-2 Agenda + CRM

**Objetivo:** cobrir agenda, contatos e CRM e automações (features P0 técnico de F-AGN, F-CRM e F-AUT no [catálogo](../02-requisitos/catalogo-de-features.md)), com as garantias de consistência do PRD.

**Milestones** ([PROJ-2 Agenda + CRM](iniciativas/2-p0-tecnico/proj-2-agenda-e-crm/README.md)): MS-20 a MS-24: Google Calendar provider, scheduling engine, CRM completo, automações de mensagens, comparecimento e métricas. Meta CAPI (MS-25) e lembrete de consulta (MS-26) foram para o PROJ-4 (DEC-13, DEC-17, 10/11/2026).

O MS-20 começa durante o PROJ-1: depende do MS-06, do MS-08 e do MS-10 (frontmatter) e começa depois do MS-10, porque o fluxo de conexão dele em staging é o que aparece no vídeo da verificação do Google, pedida no PROJ-1 (VER-17; decidido em 25/11/2026). Os demais milestones do PROJ-2 esperam o PROJ-1.

**Critério de pronto:**

- OAuth Google por tenant com refresh e alerta de token revogado. A leitura de ocupado (`events.list` filtrado, não a API `freeBusy`; VAL-21, 10/11/2026) respeita compromissos pessoais. Férias e bloqueios entram por evento na agenda Google: dia inteiro ou bloqueio conta como ocupado (DEC-18, 10/11/2026).
- Agendar, remarcar e cancelar com link do Meet quando online e com endereço e instruções de chegada da unidade quando presencial (SYS-CFG-08; endereço decidido em 25/11/2026). AT-03 a AT-06 e AT-15 passam.
- Reserva ambígua vai para `needs_reconciliation` com alerta.
- Features F-AUT-01, F-AUT-02, F-AUT-04 a F-AUT-06, F-ATD-16 rodando por `scheduled_jobs` com simulação (a conversa sem resposta da F-ATD-16, pelo cron `unanswered-sweep`, DEC-74); parâmetros vêm da configuração publicada (os valores da v0 servem só de referência). Opt-out cancela jobs da conversa. AT-07 passa. Alertas de indicador (F-ANL-07) ficam no PROJ-4 (DEC-46).
- Lembrete automático de consulta (F-AUT-03) não é obrigatório para o piloto: entra até o PROJ-4 (DEC-17, 10/11/2026).
- Comparecimento registrado com `attendance_source` e F-ANL-05 (origem e marcos) consultável pela API. A tela é do PROJ-3a, no MS-32 (decidido em 25/11/2026).
- Funis configuráveis (F-CRM-03), etiquetas (as tabelas; aplicar e filtrar pelo console, F-ATD-10, é do PROJ-3a; etiqueta não move a oportunidade, decidido em 25/11/2026), origem do lead (incluindo `ctwa_clid`) e timeline.
- Agente passa a suite completa com Google Calendar real em staging, pela implementação real da porta `scheduling.public` ([MS-21](iniciativas/2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md); decidido em 25/11/2026).

**Dependências:** app OAuth Google em status "In production" (nunca "Testing": refresh token expira em 7 dias), com a verificação dos escopos sensíveis pedida ainda durante o Core + agente, para o domínio de prod e o de staging ([R-20](riscos.md)); [ADR-0014](../adr/0014-calendar-provider-google.md) aceito em 10/11/2026. Itens do plano e pendências: frontmatter do [PROJ-2](iniciativas/2-p0-tecnico/proj-2-agenda-e-crm/README.md) e dos milestones.

Detalhe: [backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md).

---

## PROJ-3 Console novo + piloto

**Objetivo:** a clínica piloto opera na plataforma nova, num console novo que cobre as features P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md). Ela entra por onboarding normal, sem migração de dados ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)).

O PROJ-3 é um grupo de dois projetos, em iniciativas diferentes: PROJ-3a (P0 técnico) e PROJ-3b (Piloto). Cada projeto tem o seu critério de pronto, exceção à regra dos grupos ([convenções](README.md#hierarquia)): o do PROJ-3a fecha o P0 técnico (`INI-2`) e o do PROJ-3b fecha o PROJ-3 e o Piloto (`INI-3`) (decisão do dono, 21/11/2026). O PROJ-3a começa durante o PROJ-1, com agentes de IA em paralelo (DEC-01), área por área: cada tela entra quando o MS-92 e o MS-93 entregam a área e o backend que ela usa existe (dependências no frontmatter de MS-30 a MS-33). O MS-38 (prontidão operacional e jurídica) começa durante o P0 técnico: jurídico, HA, disco, restore, export, Cloud Armor e domínio esperam só o MS-02 e o MS-07, e cada entrega que usa um módulo espera o milestone dele (`soft_depends_on` do MS-38). O go-live (MS-36) espera o P0 técnico (decidido em 25/11/2026).

| Projeto | Conteúdo |
|---|---|
| [PROJ-3a Console novo](iniciativas/2-p0-tecnico/proj-3a-console-novo/README.md) | MS-30 a MS-33: Next.js com o design system novo, inbox com realtime, telas das features P0 técnico, admin da plataforma e estado do tenant. Recursos da v0 fora do PRD (MS-39) e checkout de assinatura (Asaas, DEC-47) foram para o PROJ-4 (DEC-46, 10/11/2026). Arquitetura de informação de [UX e interface](../03-arquitetura/ux-e-interface.md), sem copiar telas, menu ou rotas da v0 |
| [PROJ-3b Piloto](iniciativas/3-piloto/proj-3b-piloto/README.md) | MS-36, MS-38: onboarding da clínica piloto (cadastro assistido pela operação, configuração do zero no console, conexão do WhatsApp, OAuth Google feito pela clínica, eval antes de ligar o agente), prontidão operacional e jurídica, treino da equipe, go-live |

**PROJ-3a pronto (fecha a `INI-2`, P0 técnico):**

- Toda feature P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md) funciona no console novo, desktop e celular. O teste de aceite compara o resultado da tarefa, não a tela.
- Inbox atualiza em tempo real via SSE ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).
- Estado do tenant (`onboarding`, `active`, `restricted`, `suspended`; [`tenant_status`](../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)) aplicado na API, e conta cortesia marcada na assinatura (`subscriptions.billing_mode = 'courtesy'`, MS-33). A exclusão da cortesia das métricas de receita (aceite do SYS-OPS-02) é conferida no P0 lançamento, no MS-42 e no MS-44, onde as métricas passam a existir. Até o checkout, o tenant chega a `active` com WhatsApp conectado e assinatura cortesia marcada pela operação; é o caso da clínica piloto no MS-36 (atribuído na revisão de 24/11/2026). Sem estado `trialing` (DEC-07, 10/11/2026). Checkout de assinatura (Asaas, DEC-47) fica no PROJ-4 (DEC-46, 10/11/2026).

**PROJ-3b pronto (fecha o PROJ-3 e a `INI-3`, Piloto):**

- Antes do go-live, uma pessoa da clínica piloto testou o [tenant de demonstração](../04-infra/ambientes-e-deploy.md#seeds) e a equipe foi treinada por papel. Depois do go-live, atender, assumir e devolver, agendar e remarcar, mover no funil e confirmar presença feitos sem ajuda.
- Toda pessoa com papel `staff` na clínica piloto tem o segundo fator cadastrado antes do go-live (MFA obrigatório, DEC-72, decidido em 25/11/2026) (regra na `api` no MS-04, conferência no MS-36; [segurança, MFA](../03-arquitetura/seguranca-e-lgpd.md#mfa)). Atribuído na revisão de 24/11/2026.
- Controles de ativação no sistema novo: pausa de automações por tenant e allowlist de teste do agente (F-IAG-14, Piloto; DEC-46).
- Piloto em staging com número de teste: login, conversa, agendamento, handoff e injeção de falhas (Google Calendar fora, LLM primário fora, webhook atrasado, worker reiniciado; VAL-31) (decidido em 25/11/2026).
- Tema da marca aplicado no console antes do início do piloto em staging, se a marca estiver decidida até lá (DEC-03); sem ela, o piloto e o go-live seguem com o tema neutro (R-24, MS-36; critério de pronto b do PROJ-0d) (atribuído na revisão de 24/11/2026).
- Runbooks da seção 12.3 do PRD escritos, menos o do item 5 (R5, campanha), escrito no P1 com o serviço ([MS-54](iniciativas/5-p1/proj-5a-campanhas-meta/ms-54-insights-e-atribuicao.md); atribuído na revisão de 24/11/2026). Restore do Cloud SQL testado contra RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026, [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md)). HA regional do Cloud SQL de prod ligada a partir do go-live (DEC-05, 10/11/2026). Proposta da revisão de infraestrutura de 12/11/2026: runbook de restore ensaiado com tempo por passo (VAL-57), failover medido sem perda de task nem de realtime (VAL-52, VAL-58), filas e justiça entre clínicas no teste de carga (etapa do go-live do VAL-53; VAL-54 a, c e d), I/O do disco, espera de commit e lock de migração medidos (VAL-55), quota de LLM do primário e do secundário compatível com o pico (VAL-59) e paging do P1 com ack funcionando (DEC-71).
- Revisão jurídica dos três policy packs (CFM, CFO, CFBM) concluída antes do piloto (JUR-07, DEC-14), e aval jurídico do piso `when_asked` da declaração de IA (JUR-35, DEC-15).
- Política de retenção decidida ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) antes do go-live da clínica piloto com dados reais. DPA do GCP e do provider de LLM, adendo de suboperadores com a clínica piloto, com a lista de subprocessadores que entra nele (JUR-15), e análise de transferência internacional fechados (MS-38). Expurgo de retenção rodando em modo relatório e, com os prazos fixados, em `mode = purge`; pedido de eliminação do titular atendido pela operação, com registro e anonimização do contato (F-PRV-06 e F-PRV-05 mínimo, MS-38; atribuído na revisão de 24/11/2026).
- Configuração da clínica piloto publicada e aprovada por ela, eval rodado antes de ligar o agente, com casos reais anonimizados e autorizados no dataset.
- Clínica piloto no ar na plataforma nova.

**Dependências:** verificação do app OAuth do Google concluída; go-live combinado com a clínica piloto; acesso admin ao app Meta e WABA da clínica piloto; OAuth do Google feito por alguém da clínica piloto; dataset anonimizado autorizado ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)). Itens do plano e pendências: frontmatter do [PROJ-3a](iniciativas/2-p0-tecnico/proj-3a-console-novo/README.md) e do [PROJ-3b](iniciativas/3-piloto/proj-3b-piloto/README.md) e dos milestones.

Detalhe: [frontend.md](../03-arquitetura/frontend.md).

---

## PROJ-4 Lançamento público

**Objetivo:** clínica nova se cadastra, configura, paga e conecta o WhatsApp sem a engenharia.

**Projetos:** [self-service](iniciativas/4-p0-lancamento/proj-4a-self-service/README.md) e [recursos de lançamento](iniciativas/4-p0-lancamento/proj-4b-recursos-de-lancamento/README.md). O critério de pronto abaixo é um só, do grupo.

**Milestones:** MS-40 a MS-46: onboarding self-service, Embedded Signup e Tech Provider, billing e uso, LGPD e segurança pré-lançamento, recursos da v0 no P0 lançamento, termo de consentimento do procedimento, documentos do paciente. Mais MS-25 (Meta CAPI), MS-26 (lembrete de consulta ao paciente) e MS-39 (recursos da v0 fora do PRD), que vieram do PROJ-2 e do PROJ-3 (DEC-13, DEC-17, DEC-46, 10/11/2026). Proposta: MS-47 (nota de voz e vozes prontas, DEC-55).

**Critério de pronto:**

- Itens 1 a 10 da Definition of Done P0 do PRD (seção 17), exceto o item 8 na parte de campanha, que vai para o PROJ-5.
- Signup cria um tenant (clínica) e um owner (SYS-ID-01), usando o estado `onboarding` que já existe desde o PROJ-3. Sem trial: o tenant vai a `active` após WhatsApp conectado e pagamento (DEC-07, 10/11/2026).
- Número conectado por Embedded Signup, sem criação manual de token (modelo B, DEC-31). Sem aprovação da Meta a tempo, conexão assistida.
- Planos do produto novo (nomes e valores em DEC-19; F-COB-02, F-COB-03) cobrados por checkout de assinatura (Asaas, DEC-47) self-service, com cupom e quotas medidas. Excedente de `quota.conversations_month` cobrado por conversa (DEC-33, 10/11/2026), com DEC-36 fechado.
- Features P0 lançamento do [catálogo](../02-requisitos/catalogo-de-features.md) entregues (MS-40 a MS-46, MS-25, MS-26, MS-39), incluindo os itens `*` e as unidades (salvo VER-55) que saíram do P0 técnico (DEC-46).
- Meta CAPI opt-in por clínica e desligada por padrão (DEC-13), com parecer JUR-11. Lembrete de consulta (DEC-17) e pesquisa NPS (DEC-23) desligados por padrão; failover do worker de lembrete sem reenvio (AT-16, MS-26). Termo de consentimento (F-PRV-07, MS-45) assinado no Autentique (DEC-51), com JUR-22 fechado (DEC-37). Documento de pós-procedimento gerado do modelo do serviço e enviado depois de `attended`; o agente responde pelo documento enviado e passa o resto para a equipe (F-DOC-01 a F-DOC-04, MS-46, [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)), com JUR-25 fechado. AT-24 passa.
- Testes do modelo de ameaças (PRD 10.3) no CI, entre eles o de abuso do cadastro e do Simulador com a conta em `onboarding` (PRD 13.2; o teste do teto de custo do Simulador vem do MS-15). Pedido do titular (acesso, correção, exportação e exclusão) atendido por fluxo auditado no console. Do Piloto (MS-38, [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) vêm o cron `retention-purge` com `retention_runs`, a virada do expurgo para `mode = purge`, a tabela `data_subject_requests`, a anonimização do contato e o atendimento mínimo pela operação. No MS-43 entram o fluxo no console da clínica, o arquivo de exportação por contato e a eliminação do tenant encerrado (atribuído na revisão de 24/11/2026).
- Cópia de backup fora da região reavaliada com o parecer da JUR-13 (DEC-73, MS-43); se a escolha for B ou C, a cópia está implementada com os pré-requisitos do ACE-39.
- Etapas do P0 lançamento das medições de carga: render de PDF da VAL-53 (MS-46) e tetos do `claim_due_jobs` com lembrete, reativação e aniversário em rajada, item (b) da VAL-54 (PROJ-4b, sem milestone) (decidido em 25/11/2026).
- Critério de liberação do PRD 13.1 cumprido.
- Se o DEC-55 confirmar: nota de voz com voz pronta pelo Google Cloud TTS (DEC-56; provider em revisão no DEC-60), desligada por padrão; AT-26 e AT-30 passam; VER-63 fechado.

**Dependências:** aprovação da Meta como Tech Provider ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md); sem ela a tempo, conexão assistida); conta Asaas da plataforma, com subcontas habilitadas, e API do Asaas validada; revisão jurídica de termos, privacidade e DPA, com os pareceres sobre a Meta CAPI, o termo de consentimento e os documentos do paciente; template com documento aprovado pela Meta; termos do provider de TTS confirmados, para a nota de voz. Itens do plano e pendências (planos e preços, conversa não faturada, créditos pré-pagos, voz): frontmatter do [PROJ-4a](iniciativas/4-p0-lancamento/proj-4a-self-service/README.md) e do [PROJ-4b](iniciativas/4-p0-lancamento/proj-4b-recursos-de-lancamento/README.md) e dos milestones.

---

## PROJ-5 Marketing P1

**Objetivo:** a clínica aprova e publica campanha Meta na própria conta, com teto e pausa, e vê gasto separado dos resultados internos. Também entram aqui o pagamento do paciente pelo chat e a gestão financeira ([ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md), DEC-45, DEC-47, 10/11/2026): são P1, independentes do marketing, e podem ser entregues antes dele.

**Projetos:** [campanhas Meta](iniciativas/5-p1/proj-5a-campanhas-meta/README.md), [pagamento e financeiro](iniciativas/5-p1/proj-5b-pagamento-e-financeiro/README.md), [prontuário](iniciativas/5-p1/proj-5c-prontuario/README.md) e [voz](iniciativas/5-p1/proj-5d-voz/README.md). O critério de pronto abaixo é um só, do grupo.

**Milestones:** MS-50 a MS-55: briefing e copy, conexão Meta Ads, aprovação e BudgetGuard, executor de campanhas Meta, insights e atribuição, recomendação por capacidade agregada. Mais MS-56 (pagamento do paciente pelo chat), MS-57 (gestão financeira e nota fiscal) e MS-58 (prontuário mínimo e documento redigido por IA, DEC-38, DEC-52). Proposta: MS-59 (clone de voz e ligações recebidas no WhatsApp), MS-96 (precificação por procedimento, [ADR 0030](../adr/0030-precificacao-por-procedimento.md), DEC-67) e MS-97 (DRE gerencial, [ADR 0031](../adr/0031-dre-gerencial.md), DEC-68).

**Critério de pronto:** gate de Marketing P1 do PRD (seção 17). Pagamento: o agente envia o link, o sinal obrigatório segura o horário e só confirma com o evento do Asaas, a reserva não paga expira e libera o horário (F-FIN-01 a F-FIN-05); o agente responde "já paguei" pelo estado real da cobrança e comprovante não confirma nada (F-FIN-07); a clínica vê recebimentos e saldo conforme o plano (F-FIN-06) e emite nota fiscal da cobrança paga (F-FIN-08). Prontuário: quem atendeu escreve e assina a evolução, o LLM redige o documento e nada sai sem a aprovação do profissional (F-DOC-05, F-DOC-06; AT-25 passa). AT-11, AT-12, AT-13 e AT-17 passam. F-MKT-02 (visão de mídia) e F-MKT-09 (atribuição) com dados reais e sync agendado, na área definida em [UX e interface](../03-arquitetura/ux-e-interface.md) (na v0, `meta-ads-sync` e `meta-ads-analyze` não têm rotina agendada). Voz (proposta): o agente atende pelo WhatsApp, declara IA e transcrição, não diz "agendado" sem confirmação e manda a confirmação por texto; clone só com consentimento; AT-27, AT-28 e a parte P1 do AT-29 (ligação recebida). Precificação (proposta): a clínica informa os custos de um serviço e vê custo, margem atual e preço sugerido pela margem alvo; o preço só muda por rascunho e publicação da configuração, os números de F-FIN-06 não mudam e o agente não lê custo nem margem (F-FIN-09; AT-34). DRE gerencial (proposta): o dono vê por mês receita, custo dos procedimentos, despesas fixas, marketing e resultado, com a procedência de cada linha; lançamento manual só entra na DRE, linha sem dado fica vazia e não zero, os números de F-FIN-06 não mudam e o agente não lê nada da DRE (F-FIN-10; AT-35).

**Dependências:** app Meta com permissões de Marketing API aprovadas; [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) cobrindo dados enviados a plataformas de anúncio. Pagamento e financeiro: API do Asaas validada para subcontas, split e emissão de NFS-e, e parecer jurídico sobre pagamento por subcontas. Prontuário: parecer jurídico sobre o prontuário eletrônico. Voz: contrato ElevenLabs Enterprise com Zero Retention Mode ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)), WhatsApp Calling e permissões de ligação da Meta confirmados no Brasil e parecer jurídico sobre ligação e SAC. Itens do plano e pendências: frontmatter do [PROJ-5a](iniciativas/5-p1/proj-5a-campanhas-meta/README.md), do [PROJ-5b](iniciativas/5-p1/proj-5b-pagamento-e-financeiro/README.md), do [PROJ-5c](iniciativas/5-p1/proj-5c-prontuario/README.md) e do [PROJ-5d](iniciativas/5-p1/proj-5d-voz/README.md) e dos milestones.

---

## PROJ-6 Otimização e integrações

**Objetivo:** expandir canais de mídia e autonomia limitada, e extrair componentes só onde a escala pedir.

**Milestones** ([PROJ-6 Otimização e integrações](iniciativas/6-p2/proj-6-otimizacao-e-integracoes/README.md)): MS-60 a MS-66: Google Ads, otimização dentro de envelope, integrações clínicas (ERP ou prontuário), extração de workers, widget de chat web, ligação feita pelo agente e telefone comum (proposta, MS-65), multiunidade (MS-66). Planejados: MS-60, MS-61, MS-63, MS-65 e MS-66. Sob demanda, só com cliente pedindo ([escopo e fases](../00-visao/escopo-e-fases.md#p2-otimização-limitada-roadmap-proj-6--prd-m5), 21/11/2026): MS-62, MS-64 e o telefone comum dentro do MS-65. O tema escuro do console (DEC-39, 10/11/2026: só tema claro no lançamento, escuro depois da marca) também fica aqui, sob demanda e sem milestone próprio, fora do critério de pronto abaixo (atribuído na revisão de 24/11/2026).

**Critério de pronto:** Done do PROJ-6 do PRD v1.1 (políticas limitam alterações financeiras, mudanças reversíveis quando o provider permite, sem exportação de dados sensíveis). Ligação feita pelo agente (proposta, MS-65): só com permissão de ligação vigente e finalidade transacional, bloqueada e auditada sem elas (SYS-VOZ-10; parte P2 do AT-29). Multiunidade (MS-66): a clínica gere várias unidades, com configuração e relatórios por unidade. Os itens sob demanda (MS-62, MS-64 e o telefone comum do MS-65) não entram no critério: cada um tem o próprio critério quando um cliente pedir.

**Dependências:** cliente pedindo, para as integrações clínicas, o widget de chat web e o telefone comum; métricas de fila ou latência, para a extração de workers; para a ligação feita pelo agente, parecer jurídico sobre ligação ativa e, se entrar telefone comum, número fixo no CNPJ da clínica. Itens do plano e pendências: frontmatter do [PROJ-6](iniciativas/6-p2/proj-6-otimizacao-e-integracoes/README.md) e dos milestones.

---

## PROJ-7 Estúdio de conteúdo (P3)

Proposta ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md), [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)). Iniciativa, escopo e ordem em relação ao PROJ-6 em DEC-62.

**Objetivo:** a clínica produz e publica conteúdo com a própria mídia, sem agência: um agente estrategista propõe o plano a partir das métricas, a plataforma gera imagem e vídeo, a clínica edita o vídeo (gerado ou próprio) sem sair da plataforma, aprova e publica.

**Milestones** ([PROJ-7 Estúdio de conteúdo](iniciativas/7-p3/proj-7-estudio-de-conteudo/README.md)): MS-70 a MS-76: biblioteca de mídia e kit de marca, pipeline de geração e imagem, vídeo curto e montagem, avatar do profissional, posts orgânicos, agente estrategista, editor de vídeo. Ordem de entrega: MS-70 a MS-74, MS-76 (editor de vídeo, que grava o plano nas revisões do MS-74) e MS-75; o estrategista vem por último porque usa as métricas de criativos e posts que os outros milestones passam a gravar.

**Gate de início:** antes de começar o projeto, fechados o piloto de geração (VAL-49), o fornecedor por tipo de mídia (DEC-63), os itens dos fornecedores (VER-64), as permissões da Meta para publicar (VER-65), os pareceres JUR-30, JUR-31 e JUR-32, o ACE-29 e os planos e franquias (DEC-65). O que cada pendência trava para o milestone ficar pronto está no frontmatter.

**Critério de pronto:** a clínica aceita um item do plano do estrategista, gera o criativo com a própria mídia, aprova a revisão exata e vê o post publicado e medido (F-MKT-14, F-CNT-01 a F-CNT-09). Vídeo com avatar só publica com o aceite da pessoa retratada, e a revogação apaga o avatar no fornecedor (AT-31). Nenhum dado de paciente chega a fornecedor de geração (AT-32). O estrategista não publica, não gasta e não gera mídia sozinho (AT-33). Edição de vídeo: a clínica corta, junta, põe transição, legenda, trilha e capa em um vídeo gerado ou próprio, exporta em 9:16, 1:1 e 16:9 com o kit de marca, e o que publica é a revisão aprovada; trilha sem declaração de direitos é recusada, e mudar o plano de edição invalida a aprovação (SYS-CNT-10, SYS-CNT-11; AT-36).

**Dependências:** termos e itens dos fornecedores de geração de mídia confirmados; permissões da Meta para publicar conteúdo orgânico (App Review); pareceres jurídicos sobre avatar do profissional (rosto e voz), publicidade com conteúdo gerado por IA, fornecedores de geração e de transcrição e direitos autorais de música. Itens do plano e pendências: frontmatter do [PROJ-7](iniciativas/7-p3/proj-7-estudio-de-conteudo/README.md) e dos milestones.
