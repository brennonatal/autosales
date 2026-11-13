# Pendências

Registro único das decisões, aceites, verificações e validações do plano. É a fonte de verdade do status: os outros docs explicam o contexto e apontam para cá. Em caso de divergência, vale o status daqui.

| Prefixo | Tipo | Arquivo |
|---|---|---|
| `DEC-*` | Decisões do dono do produto | [decisoes.md](decisoes.md) |
| `ACE-*` | Aceites de propostas | [aceites.md](aceites.md) |
| `JUR-*` | Decisões jurídicas e LGPD | [juridico.md](juridico.md) |
| `VER-*` | Verificações e levantamentos | [verificacoes.md](verificacoes.md) |
| `VAL-*` | Validações técnicas (engenharia, M0+) | [validacoes.md](validacoes.md) |

Cada arquivo tem duas seções: **Em aberto** e **Resolvidas**.

## Regras

- Item novo entra na seção Em aberto do arquivo do seu tipo, com o próximo ID livre; o doc de origem cita o ID.
- Ao decidir, registre a decisão no ADR ou doc de origem, mude o status para `Decidido (dd/mm/aaaa)` com link para o registro e mova a linha para Resolvidas no mesmo arquivo. A coluna Opções / recomendação passa a se chamar Resolução, e Bloqueia e Dono saem.
- `Obsoleto (dd/mm/aaaa)` marca item que perdeu o sentido porque era só sobre a migração da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)); também vai para Resolvidas.
- Item reaberto volta para Em aberto com o mesmo ID.
- IDs são estáveis: nunca são apagados nem renumerados.
- Ao abrir ou fechar item, atualize o resumo abaixo.

## Colunas

- **Ref.**: IDs antigos usados nos docs (R-*, EP-*, ADR-*, S*, A*, F*, L*). `D*`, `C*` e `E*` vêm da revisão do PRD v1.0 (08/11/2026): `D*` eram decisões pendentes, `C*` contradições do PRD com a operação da v0 e `E*` edições recomendadas ao PRD. A revisão foi fechada pelo ACE-01 com a publicação do [PRD v1.1](../02-requisitos/system-prd.md) em 10/11/2026 e absorvida aqui; o ID novo de cada uma é o da linha onde ela aparece em Ref.
- **Dono**: **Dono** (dono do produto), **Jurídico**, **Clínicas**, **Operação**, **Eng** (engenharia).
- **Onde**: doc ou ADR com o contexto (aberto) ou com a decisão registrada (resolvido).

## Resumo: o que bloqueia o quê

Estado: 12/11/2026. Em ordem de quando trava o plano. Comece pela primeira linha.

| Bloqueia | IDs |
|---|---|
| Agora, no legado (não espera o plano) | VER-15, VER-16, VER-20, VER-48, VER-53 |
| Início do M0d/M0 (contas, acessos, estimativa) | VER-01, VER-04, VER-05, VER-75, VAL-41 |
| Base de vários itens jurídicos (decidir cedo) | JUR-01 |
| M0d: discovery, modelo de dados, UX e design system | VER-07, VER-10, VER-11, VER-13, VER-55 |
| M0: infra, bootstrap e fundação | JUR-02, VER-02, VER-03, VER-54, VAL-01 a VAL-08, VAL-10 a VAL-13, ACE-33, ACE-37, ACE-38, ACE-39 (chaves KMS), ACE-42, ACE-43, VAL-55, VAL-56, VER-71, VER-72, VER-73 |
| M1: agente, configuração e pedidos externos (Google, Meta) | JUR-06, JUR-08, JUR-09, JUR-13 (critério eliminatório do eval de provider), VER-17, VER-18, VER-19, VAL-14 a VAL-18, ACE-35, ACE-41, ACE-45, VER-68, VAL-59 (medição) |
| M2: agenda e CRM | VAL-19, VAL-20, VAL-22, ACE-44 |
| M3a: console | JUR-10, ACE-40, ACE-34 (item 7), ACE-43 (item j) |
| Go-live da clínica piloto (M3b) | DEC-03 (marca até o início do piloto em staging), DEC-16, ACE-23, JUR-03, JUR-07, JUR-12, JUR-13, JUR-14, JUR-16, JUR-20, JUR-21, VER-40 a VER-43, VAL-28, VAL-31, VAL-32, VAL-33, DEC-69, ACE-34, ACE-37, ACE-39, ACE-41, ACE-42, DEC-71, DEC-72, VAL-52, VAL-53, VAL-54, VAL-55, VAL-57, VAL-58, VAL-59, VAL-60, VER-70, VAL-38 |
| Lançamento público (M4) | DEC-19, DEC-36, DEC-48, JUR-11, JUR-15, JUR-17, JUR-18, JUR-22, JUR-25, VER-18, VER-22, VER-44, VER-45, VER-46, VER-52, VER-56, VER-57, VER-58, VER-59, VAL-34, VAL-43, DEC-53, ACE-25, ACE-26, DEC-55, DEC-58, DEC-60, ACE-28, VER-63, VAL-44, VAL-45, VAL-48, ACE-34 (itens 3 e 5), ACE-36, VER-67, VER-69 |
| P1 (M5) e depois | DEC-41, DEC-42, DEC-44, DEC-49, DEC-50, DEC-53, JUR-19, JUR-23, JUR-24, VER-47, VER-57, VAL-36, VAL-42, DEC-57, DEC-59, ACE-27, JUR-29, VER-60, VER-61, VER-62, VAL-46, VAL-47, DEC-67, ACE-30, DEC-68, ACE-31, ACE-43 (item e), VER-74 |
| P3 (M7): Estúdio de conteúdo e estrategista (proposta) | DEC-62 a DEC-66, DEC-70, ACE-29, ACE-32, JUR-30 a JUR-33, VER-64, VER-65, VER-66, VAL-49, VAL-50, VAL-51 |
| Sem bloqueio direto | DEC-30 (fora do plano), DEC-43, VER-06, VER-08, VER-12, VER-14, VER-27, VER-34, VER-35, VER-36, VER-38, VER-49 a VER-51, VAL-24, VAL-35, VAL-37, VAL-39 |

Itens `Decidido` ou `Obsoleto` saem do resumo.
