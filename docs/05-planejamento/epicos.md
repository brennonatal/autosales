# Épicos

Lista de épicos por milestone, com as features do [Catálogo de features](../02-requisitos/catalogo-de-features.md) e os requisitos do [PRD](../02-requisitos/system-prd.md) que cada um cobre. Sequência e estimativas em [roadmap.md](roadmap.md).

A plataforma é desenhada do zero ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Os épicos entregam features do catálogo; a v0 entra como referência ou lição, nunca como modelo de tela, rota, nome ou schema. Não há migração de dados da v0 ([ADR-0021](../adr/0021-sem-migracao-da-v0.md)).

## Convenções

| Campo | Significado |
|---|---|
| ID | `EP-xx`. A dezena indica o milestone (EP-0x = M0, EP-1x = M1...). EP-9x = M0d, a fase de design paralela ao M0, numerada à parte para não renumerar os demais. Épico que muda de milestone mantém o ID e passa para a seção do milestone novo (EP-25, EP-26 e EP-39 estão no M4). A dezena 5x esgotou no EP-59: o EP-96 e o EP-97 são do M5 |
| Tipo | **Design**: desenho do produto novo antes da construção. **Base**: fundação técnica. **v0 (referência)**: a capacidade existe na v0 e serve de referência para a feature nova ([funcionalidades da v0](../01-estado-atual/funcionalidades-atuais.md); capacidade, não tela). **v0 (referência)\***: deixou de ser usado; os itens `*` do catálogo foram para o P0 lançamento (M4) (DEC-46, 10/11/2026). **v0 (referência) + Novo**: a descrição separa a parte que vem da v0 da parte nova. Não há bloqueio de go-live por paridade: bloqueia só o que a clínica piloto precisa para operar (DEC-46). **Legado**: ação na v0, que segue em operação. **Novo**: capacidade que a v0 não tem |
| Features | IDs `F-*` do [catálogo](../02-requisitos/catalogo-de-features.md) que o épico entrega, no todo ou em parte. O comportamento fica no épico de backend; a tela, no épico de console (EP-3x) |
| Requisitos | IDs do PRD: `SYS-*` (seção 3), `AT-*` (seção 13.1), `NFR-*` (seção 11). "—" quando o épico não tem requisito no PRD |
| Dependências | Épicos que precisam estar prontos antes |

O go-live da clínica piloto exige as features de fase P0 técnico do catálogo. Critério de fase: P0 técnico é o mínimo para a clínica piloto operar (DEC-46, 10/11/2026).

## Épicos por milestone

Um arquivo por milestone. Épico que muda de milestone muda de arquivo e mantém o ID.

| Milestone | Épicos |
|---|---|
| [M0d Design do produto](epicos/m0d-design-do-produto.md) | EP-90, EP-91, EP-92, EP-93, EP-94, EP-95 |
| [M0 Foundation](epicos/m0-foundation.md) | EP-00, EP-01, EP-02, EP-03, EP-04, EP-05, EP-06, EP-07, EP-08 |
| [M1 Core + agente](epicos/m1-core-e-agente.md) | EP-10, EP-11, EP-12, EP-13, EP-14, EP-15, EP-16 |
| [M2 Agenda + CRM](epicos/m2-agenda-e-crm.md) | EP-20, EP-21, EP-22, EP-23, EP-24 |
| [M3 Console novo + piloto](epicos/m3-console-novo-e-piloto.md) | EP-30, EP-31, EP-32, EP-33, EP-36, EP-38 |
| [M4 Lançamento público self-service](epicos/m4-lancamento-publico.md) | EP-40, EP-41, EP-42, EP-43, EP-44, EP-45, EP-46, EP-47, EP-25, EP-26, EP-39 |
| [M5 Marketing P1](epicos/m5-marketing-p1.md) | EP-50, EP-51, EP-52, EP-53, EP-54, EP-55, EP-56, EP-57, EP-58, EP-59, EP-96, EP-97 |
| [M6 P2](epicos/m6-p2.md) | EP-60, EP-61, EP-62, EP-63, EP-64, EP-65 |
| [M7 Estúdio de conteúdo P3](epicos/m7-estudio-de-conteudo-p3.md) | EP-70, EP-71, EP-72, EP-73, EP-74, EP-75, EP-76 |

## Cobertura do PRD

Requisitos sem épico:

| Requisito | Situação |
|---|---|
| NFR-02, NFR-03 (latência de webhook e primeira resposta) | Critério transversal de EP-11 e EP-13, medido por EP-07 |
| SYS-CFG-03, AT-10 (importar do site como rascunho; instrução maliciosa em conteúdo de URL) | Fora: a importação do site saiu (DEC-34, 10/11/2026; F-ONB-03). Sem épico |

Toda feature do catálogo tem ao menos um épico na coluna Features. Ao mudar o catálogo, atualizar esta coluna.
