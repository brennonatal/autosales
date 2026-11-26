# Pendências

Registro único das decisões, aceites, verificações e validações do plano. É a fonte de verdade do status: os outros docs explicam o contexto e apontam para cá. Em caso de divergência, vale o status daqui.

| Prefixo | Tipo | Em aberto | Resolvidas |
|---|---|---|---|
| `DEC-*` | Decisões do dono do produto | [decisoes.md](decisoes.md) | [resolvidas/decisoes.md](resolvidas/decisoes.md) |
| `ACE-*` | Aceites de propostas | [aceites.md](aceites.md) | [resolvidas/aceites.md](resolvidas/aceites.md) |
| `JUR-*` | Decisões jurídicas e LGPD | [juridico.md](juridico.md) | [resolvidas/juridico.md](resolvidas/juridico.md) |
| `VER-*` | Verificações e levantamentos | [verificacoes.md](verificacoes.md) | [resolvidas/verificacoes.md](resolvidas/verificacoes.md) |
| `VAL-*` | Validações técnicas (engenharia, PROJ-0+) | [validacoes.md](validacoes.md) | [resolvidas/validacoes.md](resolvidas/validacoes.md) |

O arquivo de cada tipo tem só a seção **Em aberto**, com a linha completa. As resolvidas e obsoletas ficam em `resolvidas/<tipo>.md`, com o mesmo nome de arquivo e linha curta: ID, Ref., Item (a pergunta), Resolução (o que ficou decidido, em uma ou duas frases), Status e Onde. Assim o arquivo do dia a dia carrega só o que está em aberto (decidido em 25/11/2026).

## Regras

- Item novo entra na seção Em aberto do arquivo do seu tipo, com o próximo ID livre: o maior número já usado no tipo, olhando os dois arquivos (`<tipo>.md` e `resolvidas/<tipo>.md`), mais um. O doc de origem cita o ID.
- Ao decidir, registre a decisão no ADR ou doc de origem e mova a linha para `resolvidas/<tipo>.md` já encurtada, com o status `Decidido (dd/mm/aaaa)` e o link para o registro na coluna Onde. Opções / recomendação vira Resolução (a opção ou resposta escolhida, em uma ou duas frases, sem histórico nem opções recusadas), e Bloqueia e Dono saem. O detalhe mora no doc de origem; o que não estiver em doc nenhum (valor, limite, regra, exceção, condição) fica na Resolução, mesmo que ela passe do tamanho (decidido em 25/11/2026).
- Pendência resolvida em etapas ou partes fica no arquivo do tipo, Em aberto, até a última; a coluna Status registra as etapas já fechadas, com data, e o frontmatter cita a etapa no comentário ([frontmatter](../05-planejamento/README.md#frontmatter); decidido em 25/11/2026).
- `Obsoleto (dd/mm/aaaa)` marca item que perdeu o sentido porque era só sobre a migração da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)); também vai para `resolvidas/<tipo>.md`, no mesmo formato curto.
- Item reaberto sai de `resolvidas/<tipo>.md` e volta para o arquivo do tipo, Em aberto, com o mesmo ID e a linha completa.
- IDs são estáveis: nunca são apagados nem renumerados; só mudam de arquivo.
- O que cada pendência trava no plano fica no frontmatter dos milestones e projetos: `blocked_by` (o item espera a resposta) e `resolves` (o item produz a resposta) ([convenções do planejamento](../05-planejamento/README.md#frontmatter)). Ao abrir item, cite-o nesses campos; ao fechar, tire-o deles.

## Colunas

- **Ref.**: IDs antigos usados nos docs (R-*, MS-*, ADR-*, S*, A*, F*, L*). `D*`, `C*` e `E*` vêm da revisão do PRD v1.0 (08/11/2026): `D*` eram decisões pendentes, `C*` contradições do PRD com a operação da v0 e `E*` edições recomendadas ao PRD. A revisão foi fechada pelo ACE-01 com a publicação do [PRD v1.1](../02-requisitos/system-prd.md) em 10/11/2026 e absorvida aqui; o ID novo de cada uma é o da linha onde ela aparece em Ref.
- **Bloqueia** e **Dono** só existem no arquivo do tipo (em aberto).
- **Bloqueia**: só o que o frontmatter do plano não expressa: feature, tabela ou restrição, outra pendência, ação fora do plano. Milestone e projeto travados ficam no `blocked_by` deles. "—" quando não há nada além disso.
- **Dono**: **Dono** (dono do produto), **Jurídico**, **Clínicas**, **Operação**, **Eng** (engenharia).
- **Onde**: doc ou ADR com o contexto (aberto, no arquivo do tipo) ou com a decisão registrada (resolvido, em `resolvidas/<tipo>.md`, onde os links relativos sobem um nível a mais: `../../`).

## O que cada pendência trava

O frontmatter dos milestones e projetos de [`05-planejamento/`](../05-planejamento/README.md#frontmatter) é o dono: `blocked_by` lista o que a pendência trava e `resolves` o item que produz a resposta. Para ver tudo de uma pendência, procure o ID em `docs/05-planejamento/`. A ordem em que elas travam o plano é a ordem do [roadmap](../05-planejamento/roadmap.md).

Em aberto sem milestone nem projeto (não travam o plano; contexto na coluna Bloqueia): DEC-30, DEC-43, VAL-24, VAL-37, VAL-39, VER-08, VER-14, VER-27, VER-34, VER-35, VER-38, VER-49, VER-50, VER-51, VER-52. Ao abrir uma pendência que não trava item do plano, acrescente-a aqui; ao resolver, tire-a.
