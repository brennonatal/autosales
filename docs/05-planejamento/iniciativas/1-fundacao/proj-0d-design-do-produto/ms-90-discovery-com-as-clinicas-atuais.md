---
id: MS-90
kind: milestone
title: Discovery com as clínicas atuais
status: planned
project: PROJ-0d
initiative: INI-1
depends_on: []
blocked_by:
  - VER-04  # acesso de leitura às fontes da v0
  - VER-05  # agenda das clínicas para entrevistas
resolves:
  - VER-07  # discovery levanta o perfil de uso real
  - VER-10  # discovery valida personas e jobs de UX
  - VER-55  # confirma se a clínica piloto tem mais de uma unidade
  - VER-13  # pergunta se as clínicas marcam encaixe de propósito
  - VER-06  # uso real dos itens * na v0, só referência
---

# MS-90 Discovery com as clínicas atuais

Milestone do projeto [PROJ-0d Design do produto](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Design |
| Features | Todas (revisão do catálogo) |
| Requisitos | — |

## Objetivo

O dono do produto entrevista e observa o dono e a equipe das clínicas A e B, as duas clínicas em produção no legado, a v0 ([premissas do roadmap](../../../roadmap.md#premissas-do-plano)), para saber como elas trabalham de fato: tarefas do dia a dia, dores e o que não usam. Com isso, o [catálogo de features](../../../../02-requisitos/catalogo-de-features.md) é revisado contra o uso real e as personas e jobs de [UX e interface](../../../../03-arquitetura/ux-e-interface.md#personas-e-jobs) são validados com quem usa o produto. Vem no começo do plano porque sua saída alimenta Produto e UX (MS-92) e as partes de domínio do modelo de dados (MS-94), e porque a discovery ainda pode mudar o escopo ([R-13](../../../riscos.md#registro)).

## Entregas

- Entrevistas e observação com o dono e a equipe das clínicas A e B, feitas pelo dono do produto (DEC-02, 10/11/2026, em [decisões resolvidas](../../../../pendencias/resolvidas/decisoes.md)). Mínimo por clínica (decidido em 25/11/2026): uma entrevista com o dono, uma com cada persona de [UX e interface](../../../../03-arquitetura/ux-e-interface.md#personas-e-jobs) que trabalha na clínica (recepção/atendente e profissional) e uma sessão de observação da recepção num dia normal. Quando a mesma pessoa acumula papéis, uma entrevista cobre os dois. A agenda dessas sessões é a VER-05. Levantam o perfil de uso real de cada clínica: tarefas do dia a dia, dores, o que não usam e capacidades que estão fora do catálogo (VER-07, em [verificações](../../../../pendencias/verificacoes.md#em-aberto)). É a mitigação do risco de uma capacidade que a clínica usa aparecer só no piloto ou depois do go-live ([R-23](../../../riscos.md#registro)). O que for registrado neste repositório segue as [regras do repositório de docs](../../../../README.md#regras-deste-repositório-de-docs): sem nome, telefone, conversa ou print de clínica ou paciente.
- Registro da discovery (decidido em 25/11/2026): o roteiro e as notas brutas de entrevista e observação ficam no repositório privado `glow-hub-docs`. Neste repositório entra só uma síntese datada, sem dados de clínica (as clínicas aparecem como "clínica A" e "clínica B"), em [Pesquisas](../../../../pesquisa/README.md) (ex.: `discovery-com-as-clinicas.md`), com a linha na tabela do README da pasta e no [índice](../../../../README.md). A síntese traz o perfil de uso real de cada clínica (VER-07). Ela informa e não decide: o que muda vai para o catálogo, para UX e interface e para as pendências.
- [Catálogo de features](../../../../02-requisitos/catalogo-de-features.md) revisado: comparação de todas as features com o uso real da v0. A comparação parte das [funcionalidades da v0](../../../../01-estado-atual/funcionalidades-atuais.md) e lê as fontes que elas citam, o que pede o acesso de leitura às fontes da v0 (VER-04, em [verificações](../../../../pendencias/verificacoes.md#em-aberto); dependências do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto)). O catálogo já é oficial (ACE-08, 10/11/2026, com as fases ajustadas pelo DEC-46, em [aceites resolvidos](../../../../pendencias/resolvidas/aceites.md)); a discovery revisa o catálogo aceito. A v0 é referência: as capacidades dela são insumo do catálogo, não gate de paridade ([premissas do roadmap](../../../roadmap.md#premissas-do-plano), [ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../../../../adr/0021-sem-migracao-da-v0.md)).
- Pedidos novos das clínicas registrados no catálogo, cada um com a iniciativa (coluna Fase). Um pedido só vira P0 técnico se a clínica piloto precisar dele para operar (DEC-46), por decisão do dono ([regras do plano](../../../roadmap.md#regras-do-plano); [R-14](../../../riscos.md#registro)).
- Uso real na v0 dos itens `*` do catálogo anotado (VER-06). Fica só como referência: esses itens já vão para o PROJ-4, P0 lançamento (DEC-46, 10/11/2026; [legenda do catálogo](../../../../02-requisitos/catalogo-de-features.md#legenda)). A VER-06 é respondida por este milestone (atribuído na revisão de 24/11/2026).
- Resposta registrada: a clínica piloto tem mais de uma unidade? (VER-55). Se tiver, unidades (F-AGN-10) voltam ao P0 técnico, no [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md) e no [MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md); se não, ficam no [MS-44](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-44-recursos-da-v0-no-p0-lancamento.md).
- Resposta registrada: as clínicas marcam encaixe (dois atendimentos sobrepostos no mesmo profissional) de propósito? (VER-13). É insumo do `EXCLUDE` de [`appointments`](../../../../03-arquitetura/modelo-de-dados/agenda.md#appointments), fechado no [MS-94](ms-94-modelo-de-dados.md).
- Personas e jobs de [UX e interface](../../../../03-arquitetura/ux-e-interface.md#personas-e-jobs) validados com as clínicas (VER-10). O que a validação mudar é ajustado no próprio doc, que é o dono das personas.

## Pronto quando

- A discovery foi feita com o dono e a equipe das duas clínicas, cumprindo em cada uma o mínimo das Entregas, com as tarefas do dia a dia observadas e o catálogo revisado contra a v0 em uso, como pede o critério de pronto (a) do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto).
- O catálogo revisado e os pedidos novos, cada um com iniciativa, estão no [catálogo de features](../../../../02-requisitos/catalogo-de-features.md). Esta é a saída do milestone. O catálogo segue oficial (ACE-08, 10/11/2026, com as iniciativas do DEC-46), como pede o critério de pronto (a).
- A síntese da discovery, sem dados de clínica, está em [Pesquisas](../../../../pesquisa/README.md), listada na tabela da pasta e no índice dos docs. A VER-07 resolvida aponta para ela (decidido em 25/11/2026).
- VER-06, VER-07, VER-10, VER-13 e VER-55 estão respondidas e movidas para [verificações resolvidas](../../../../pendencias/resolvidas/verificacoes.md), com o registro no doc de origem, como pedem as [regras das pendências](../../../../pendencias/README.md#regras). A resposta da VER-55 é item próprio do critério de pronto (a): se a clínica piloto tiver mais de uma unidade, unidades (F-AGN-10) voltam ao P0 técnico. A resposta da VER-06 fica só como referência e não muda a fase dos itens `*` (DEC-46) (atribuído na revisão de 24/11/2026).
- Tudo isso acontece antes do fim do PROJ-0, que é o gate deste milestone no roadmap (R-13), a tempo de o MS-94 fechar as partes de domínio do modelo de dados, que vêm depois da discovery e antes do PROJ-1.

## Fora do escopo

- Teste dos protótipos dos fluxos críticos 2, 3 e 4 com as equipes das clínicas (VER-11): [MS-92](ms-92-produto-e-ux.md).
- Desenho de fluxos, telas e navegação a partir do catálogo revisado: [MS-92](ms-92-produto-e-ux.md).
- Fechar o `EXCLUDE` de `appointments` e as demais partes de domínio do modelo de dados: [MS-94](ms-94-modelo-de-dados.md). A discovery só entrega o insumo. Se a resposta da VER-13 for sim, o ADR do encaixe também é do MS-94 (atribuído na revisão de 24/11/2026).
- Construir os itens `*` ou confirmar o uso deles como condição de fase: eles já estão no PROJ-4 (DEC-46).
- Paridade com a v0 e levantamento para importação de dados: não existem no plano. Não há migração de dados da v0 ([ADR 0021](../../../../adr/0021-sem-migracao-da-v0.md)), e a verificação do que cada clínica aceitava perder na importação ficou obsoleta (VER-09, 10/11/2026, em [verificações resolvidas](../../../../pendencias/resolvidas/verificacoes.md)).
