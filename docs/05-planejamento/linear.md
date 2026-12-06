---
id: PLAN-LINEAR
kind: doc
title: Linear
---

# Linear

> **Proposta (18/11/2026).** Nada disto foi criado no Linear ainda. A ordem de criação está em [Implantação](#implantação).

Regras de operação do Linear. Time único: `AUT`.

## Princípio

O Linear acompanha a execução: issues, o status delas, responsável. O plano mora nos docs, inclusive o status de iniciativa, projeto e milestone, que o Linear espelha ([Status](#status)). Em divergência, valem os docs.

Esta pasta já usa a hierarquia do Linear, descrita no [README](README.md). Por isso não há tabela de mapeamento:

- iniciativa é uma pasta em [`iniciativas/`](iniciativas/);
- projeto é uma pasta dentro dela;
- milestone é um arquivo `ms-NN-<nome>.md` na pasta do projeto;
- issue é a tarefa, e só existe no Linear.

Cria-se no Linear o que está nos arquivos, com as exceções de [O que difere dos arquivos](#o-que-difere-dos-arquivos).

## Nomes no Linear

O ID do plano é a ponte, só na direção docs → Linear.

| Item | Onde vai o ID | Exemplo |
|---|---|---|
| Iniciativa | Sem ID no nome. O nome é o `title` do frontmatter do `README.md` da iniciativa | `P0 lançamento` |
| Projeto | Prefixo do nome | `PROJ-1 Core + agente`, `PROJ-5a Campanhas Meta` |
| Milestone | Prefixo do nome | `MS-10 Configuração e catálogo versionado` |
| Issue de tarefa | Descrição. O título é livre | `F-IAG-06`, `SYS-*`, `AT-*`, `DEC-*` que a tarefa cobre |
| Issue de pendência | Prefixo do título | `VER-17: ...` |

- Projeto de um grupo (PROJ-3, PROJ-4, PROJ-5) leva o código completo, com a letra da pasta, e um nome temático: `PROJ-4a Self-service`, `PROJ-5b Pagamento e financeiro`. O código do grupo sozinho (`PROJ-4`) não nomeia projeto no Linear.
- A issue não cita o milestone no texto. As issues de um milestone se acham pelo filtro de milestone, dentro do projeto.
- Nada do Linear entra nos docs: IDs, identificadores curtos e URLs do workspace ficam fora, como diz o `CLAUDE.md`.

## O que difere dos arquivos

### MS-00 no projeto permanente

O [MS-00](iniciativas/1-fundacao/proj-0-foundation/ms-00-higiene-do-legado.md) é do [PROJ-0](iniciativas/1-fundacao/proj-0-foundation/README.md) nos docs, mas é legado, corre em paralelo e não entra no critério de pronto do PROJ-0 ([roadmap](roadmap.md#proj-0-foundation)). No Linear, vira milestone do projeto `Operação e legado`, para não distorcer o progresso do PROJ-0.

`Operação e legado` é permanente, fica fora das iniciativas e não tem data-alvo. Além do MS-00, recebe:

- suporte e incidentes da v0, que segue em produção;
- bug ou dívida de projeto já fechado;
- pesquisa contínua;
- issue de pendência sem item do plano ou ligada a um projeto em proposta ([pendências como issue](#pendências-como-issue)).

### Milestones sob demanda do PROJ-6

O [PROJ-6](iniciativas/6-p2/proj-6-otimizacao-e-integracoes/README.md) é um projeto só, `PROJ-6 Otimização e integrações`. O que muda é quando cada milestone é criado:

- O projeto nasce com MS-60, MS-61, MS-63, MS-65 e MS-66. O MS-65 é proposta: entra só se o DEC-55 já o tiver liberado ([milestones em proposta](#milestones-em-proposta)).
- MS-62 (ERP ou prontuário) e MS-64 (widget de chat web) são sob demanda: só são criados quando houver cliente pedindo ([escopo e fases](../00-visao/escopo-e-fases.md#p2-otimização-limitada-roadmap-proj-6--prd-m5), 21/11/2026).
- O telefone comum (PSTN) dentro do MS-65 também é sob demanda: a issue dele só entra com cliente pedindo.
- O tema escuro do console (DEC-39) não tem milestone: se for pedido, nasce como milestone novo do PROJ-6, com o próximo ID livre da dezena 6x ([roadmap](roadmap.md#proj-6-otimização-e-integrações)) (atribuído na revisão de 24/11/2026).
- O MS-63 nasce com o projeto, mas a execução espera as métricas de fila ou latência pedirem.

### Milestones em proposta

Milestone em proposta só é criado depois da decisão que o libera. O dono é o frontmatter (`status: proposed`, com a decisão no comentário; [Status](README.md#status)); a tabela resume:

| Milestones | Decisão |
|---|---|
| MS-47, MS-59, MS-65 | DEC-55 |
| MS-96 | DEC-67 |
| MS-97 | DEC-68 |
| MS-70 a MS-76 | DEC-62 |

- O projeto `PROJ-5d Voz` só existe se o DEC-55 confirmar. O projeto do PROJ-7 e a iniciativa `P3` só existem depois do DEC-62.
- Não se usa sufixo "(proposta)" no nome. Se for preciso acompanhar a decisão, ela entra como [issue de pendência](#pendências-como-issue).

### MS-32 e MS-94 em vários milestones

Linha entregue em partes, cada uma com gate próprio, vira vários milestones `MS-NN <parte>`. Nenhum ID novo nasce nos docs.

| Linha | Milestones no Linear |
|---|---|
| MS-32 | Um `MS-32 <área>` por área do console, na ordem em que o MS-92 entrega |
| MS-94 | `MS-94 Identidade e tenancy`, antes de MS-04 e MS-05, e `MS-94 Domínio`, gate do PROJ-1 |

MS-92 e MS-93 ficam com um milestone cada e uma issue por área. No MS-93, fundações, tema neutro e componentes base têm mais uma issue, que fecha antes do MS-30. A issue fecha quando o desenho da área (MS-92) ou a especificação dos componentes dela (MS-93) está no doc dono, e aponta para o commit ou PR que o atualizou. É o sinal de pronto que o PROJ-3a confere antes de construir a área, sem aceite formal novo (ACE-06, ACE-07) (decidido em 25/11/2026).

## Dependências entre projetos

Cada projeto recebe a relação "Blocked by" para os projetos de que depende, listados em `depends_on` no frontmatter do README do projeto ([convenções](README.md#frontmatter)). A relação é criada junto com o projeto. Em grupo com mais de um projeto (PROJ-4, PROJ-5), ela vale para cada projeto do grupo.

- Não há relação entre PROJ-0d e PROJ-0: correm em paralelo.
- Projetos do mesmo grupo não se bloqueiam, exceto no PROJ-3: o PROJ-3b depende do PROJ-3a.
- Dependência entre milestones de projetos diferentes vira bloqueio entre issues. Casos em que não há relação entre os projetos, nem direta nem por outro projeto: MS-94 sobre MS-04, MS-05 e MS-14; MS-95 sobre MS-10 e MS-13; MS-92 sobre MS-30 a MS-33; MS-93 sobre MS-30 a MS-33; milestones do PROJ-1 e do PROJ-2 sobre MS-31 a MS-33 (backend de cada tela; o PROJ-3a só tem "Blocked by" PROJ-0); MS-43 sobre MS-45; MS-42 sobre MS-47; MS-54 sobre MS-97.

## Regras de operação

### Criação sob demanda

- **Projeto.** Nasce quando o primeiro milestone dele puder começar, ou quando a primeira issue dele precisar de casa. O segundo caso cobre pendência com espera de terceiro: é o que faz o PROJ-3b nascer cedo.
- **Projeto casca.** Enquanto não começa, o projeto tem só nome, link para o arquivo e status Backlog. Sem milestones e sem datas. Exceção: se a casca nasce para abrigar uma issue de pendência, o milestone dessa issue é criado junto (por exemplo, MS-38 no PROJ-3b).
- **Iniciativa.** Nasce junto com o primeiro projeto dela. Fica aberta enquanto houver projeto aberto: a `Fundação` segue aberta com o PROJ-0d, que vai até o início do piloto em staging (MS-36).
- **Sem sequência linear.** O fim do projeto anterior não é gatilho de criação. Valem as [dependências](#dependências-entre-projetos).

### Status

O status de iniciativa, projeto e milestone tem dono no frontmatter ([Status](README.md#status)). Muda primeiro lá; depois o Linear acompanha:

| Frontmatter | Iniciativa | Projeto |
|---|---|---|
| `proposed` | Não é criada | Não é criado |
| `planned` | Planned | Backlog na [casca](#criação-sob-demanda); Planned quando recebe data-alvo ([datas](#datas)) |
| `in_progress` | Active | In Progress |
| `completed` | Completed | Completed |
| `canceled` | Sem equivalente conhecido ([a confirmar](#a-confirmar)) | Canceled |

- Milestone não tem status no Linear: o progresso vem das issues. O status dele fica só no frontmatter.
- O status `Paused` do projeto não é usado. Projeto parado segue `in_progress`.

### Descrição enxuta

A descrição da iniciativa, do projeto e do milestone traz o ID e o caminho do arquivo no repositório, por exemplo `docs/05-planejamento/iniciativas/2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md`. Não copia a tabela.

### Issue sem milestone

| Caso | Onde fica |
|---|---|
| Bug ou ajuste de milestone cujo projeto está aberto | No milestone |
| Critério de pronto do [roadmap](roadmap.md) que não tem milestone `MS-*` | No projeto, sem milestone e com data. Exemplo no PROJ-1: a verificação OAuth do Google e o pedido de Tech Provider ([README do PROJ-1](iniciativas/2-p0-tecnico/proj-1-core-e-agente/README.md#critério-de-pronto-sem-milestone)) |
| Todo o resto: v0, projeto já fechado, pesquisa, pendência sem item do plano ([pendências como issue](#pendências-como-issue)) | Projeto `Operação e legado` |

### Pendências como issue

O status de toda pendência tem dono em [`docs/pendencias/`](../pendencias/README.md). As pendências abertas não são espelhadas no Linear. Uma pendência vira issue só quando há ação próxima ou espera de terceiro.

- Uma pendência tem uma issue só, mesmo quando trava vários itens. Ela fica no item que tem a pendência no `resolves` do frontmatter (onde a resposta é produzida): no milestone, ou no projeto, sem milestone, quando o `resolves` é do projeto.
- Sem `resolves`, a issue fica no primeiro item, na ordem do [roadmap](roadmap.md), que tem a pendência no `blocked_by`; as do go-live ficam sob MS-38 ou MS-36, no PROJ-3b.
- Os outros itens que têm a pendência no `blocked_by` recebem a relação "Blocked by" para a issue da pendência, nas issues deles que esperam a resposta (o Linear relaciona issue com issue, não milestone com issue).
- Pendência que libera um [milestone em proposta](#milestones-em-proposta) fica no projeto dele, sem milestone, até a decisão; se o projeto também depende da decisão (`PROJ-5d Voz`, PROJ-7), fica em `Operação e legado`.
- Pendência que não está no `blocked_by` nem no `resolves` de nenhum item do plano (trava só feature, tabela, outra pendência ou ação fora do plano) vira issue só com ação próxima, no projeto `Operação e legado`, sem milestone.
- O status muda primeiro em `docs/pendencias/`. Depois a issue fecha.

### Milestone que muda de projeto

A mudança nasce nos docs, com a decisão em `docs/pendencias/`. O ID não muda. O Linear não move nem compartilha milestone entre projetos, então:

1. Recriar o milestone no projeto de destino, copiando a descrição.
2. Mover todas as issues dele, abertas e fechadas, para o projeto de destino.
3. Reatribuir o milestone novo a elas.
4. Apagar o milestone antigo.

Exceção: quando a parte já entregue conta para a saída do projeto de origem, só as issues abertas mudam e o milestone antigo fica.

### Datas

- Só o projeto ativo e o seguinte recebem data-alvo, em resolução de mês ou trimestre.
- A data é hipótese até a VAL-41.
- Milestones ficam sem data.
- A data vive só no Linear. O [roadmap](roadmap.md) continua sem calendário.

### Labels

- Ficam as cinco de tipo: `Feature`, `Bug`, `Improvement`, `Documentation`, `Research`. Toda issue leva uma.
- Entra uma label nova, `Externo`, para issue que espera terceiro (Meta, Google, advogado, clínica).
- Não há grupo de labels pelo tipo do milestone `MS-*` ([convenções](README.md#convenções)): repetiria o que o milestone já mostra.
- Agrupar as cinco num grupo "Tipo" é opcional. Exige antes igualar o escopo delas, porque hoje parte é do workspace e parte é do time.

### Ciclos

Os ciclos servem só como cadência quinzenal, sem estimativa por issue e sem planejamento formal. Se o histórico não for consultado depois de três ciclos, desligar.

### Quem cria issue, pessoa ou agente

Toda issue nasce com:

- projeto obrigatório, e milestone quando houver;
- status Backlog;
- sem ciclo;
- uma label de tipo;
- descrição com os IDs que cobre e o caminho do doc, sem copiar o conteúdo.

A busca por issue existente antes de criar é regra do `CLAUDE.md` (seção do Linear).

### Dados sensíveis

As regras de "O que nunca entra neste repositório" do `CLAUDE.md` valem para issues, comentários e descrições: sem segredos, sem dados de pacientes ou clínicas, sem prompts e regras comerciais de clientes.

## Implantação

### Estado do workspace em 18/11/2026

- Existe um projeto, o Kickoff, com a documentação e a pesquisa em andamento.
- Não há iniciativas.
- Restam as quatro issues de onboarding padrão do Linear e um projeto de teste arquivado.
- Os ciclos estão ligados, com duas semanas, e vazios. O primeiro começa em 23/11/2026.

### Ordem de criação

1. Conferir o plano do workspace e o [limite de issues](#limite-de-250-issues).
2. Ligar iniciativas nas configurações do workspace.
3. Criar a label `Externo`.
4. Criar a iniciativa `Fundação`.
5. Criar o projeto `PROJ-0d Design do produto`, com os milestones do `README.md` do projeto. O MS-94 entra em dois.
6. Criar o projeto `PROJ-0 Foundation`, com os milestones do `README.md` do projeto, menos o MS-00.
7. Criar o projeto `Operação e legado`, fora das iniciativas, com o milestone MS-00.
8. Encerrar o Kickoff.

O resto segue a [criação sob demanda](#criação-sob-demanda). O próximo deve ser o `PROJ-3b Piloto`, como casca, quando a primeira pendência com espera de terceiro precisar de casa. A iniciativa `Piloto` nasce junto.

### Encerramento do Kickoff

Critério: esta proposta aprovada e os projetos PROJ-0d e PROJ-0 criados. Nesse momento:

- a issue de documentação fecha. O que sobrar dela vira issue nos milestones do MS-94 e do MS-95;
- a issue de pesquisa vai para `Operação e legado`;
- as quatro issues de onboarding padrão são canceladas;
- o dono decide o que fazer com o projeto de teste arquivado;
- o projeto Kickoff é concluído.

### Limite de 250 issues

O plano gratuito do Linear bloqueia a criação de issues acima de 250. Projetos, milestones e iniciativas não contam. Enquanto o plano do workspace não for confirmado, não se abrem issues em volume.

Iniciativas existem em todos os planos; basta ligar. Sub-iniciativas são só do plano Enterprise e não são usadas aqui.

### A confirmar

Registrados no [VER-76](../pendencias/verificacoes.md). Aqui fica só por que cada um importa:

- Plano de assinatura e limite de issues: define se a contagem precisa ser acompanhada.
- Conversão de milestone em projeto: importa se um milestone crescer a ponto de virar projeto próprio.
- Automação que põe issue nova no ciclo corrente: a regra é issue nascer sem ciclo.

Fora do VER-76: se iniciativa tem status "Proposed". A regra não usa esse status, porque a `P3` só é criada depois do DEC-62. Também fora do VER-76: se iniciativa tem status de cancelamento, para o `canceled` do frontmatter ([Status](#status)).
