# 0020. Plataforma do zero com piso de features

- **Status:** Aceita
- **Data:** 08/11/2026
- **Relacionadas:** [0001](0001-migracao-total-para-gcp.md), [0003](0003-modular-monolith-fastapi.md), [0004](0004-frontend-nextjs.md), [0005](0005-codinome-neutro.md), [0009](0009-identity-platform.md), [0014](0014-calendar-provider-google.md), [0017](0017-migracao-por-clinica-sem-dual-write.md), [0018](0018-substituicao-do-n8n.md), [0019](0019-retencao-e-dados-sensiveis.md)

## Contexto

- O Glow Hub é a v0 do produto. Está em produção com 2 clínicas, desde 07/07/2026 e 27/10/2026 (glow-hub-docs, `CHANGELOG.md`), sobre painel Lovable (TanStack Start), Supabase e um workflow n8n por clínica ([arquitetura atual](../01-estado-atual/arquitetura-atual.md)).
- A v0 nasceu como white-label de outro produto e cresceu por ajuste. Exemplos no as-is ([dados atuais](../01-estado-atual/dados-atuais.md)): conversa ligada ao paciente pelo telefone, sem FK; um único `status` de conversa alimenta funil, score, CRM e etiquetas; etiquetas mantidas por trigger fazendo papel de estado; tokens em texto puro no banco.
- Os documentos anteriores tratavam a plataforma nova como porte da v0 para o GCP, com schema, nomes, rotas e telas próximos aos atuais.
- Diretriz do dono do produto (08/11/2026): o Glow Hub é algo inicial. A plataforma nova precisa ter pelo menos as mesmas features, mas é feita do zero, incluindo modelo do banco, interface e configurações.

## Decisão

1. A plataforma `autosales` é desenhada do zero: domínio, modelo de dados, nomes, estados, interface (arquitetura de informação, navegação, telas, fluxos, design system), modelo de configuração e desenho do agente. Base de desenho: o [System PRD](../02-requisitos/system-prd.md) e os problemas das clínicas.
2. A v0 serve para três coisas:

   | Papel | O que significa | Onde |
   |---|---|---|
   | Piso de features | Toda capacidade que as clínicas usam hoje existe no novo. Paridade de capacidade, não de tela, rota, nome, schema ou comportamento. Descontinuar capacidade da v0 só com decisão registrada do dono do produto; cada caso fica na checagem de piso com o motivo | [Catálogo de features](../02-requisitos/catalogo-de-features.md), [Matriz de paridade](../02-requisitos/matriz-de-paridade.md) |
   | Lições | Incidentes e armadilhas da v0 viram requisito ou regra de desenho | [Operação e lições](../01-estado-atual/operacao-e-licoes.md), [Dívidas e riscos](../01-estado-atual/dividas-e-riscos.md) |
   | Fonte de dados | Os dados das clínicas existentes são importados para o modelo novo | [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md) |

3. Não entra no desenho alvo por "ser como hoje": nomes de tabela, coluna ou status da v0 (inclusive status em português como `em_andamento`), tokens, cores, fontes, componentes, rotas, slugs e o menu atual. Nome igual ao da v0 só quando vem do PRD ou do provider (ex.: `appointments`, `phone_number_id`).
4. O schema novo não se adapta ao ETL. O ETL se adapta ao [Modelo de dados](../03-arquitetura/modelo-de-dados.md) e registra cada perda no [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md).
5. A marca do produto novo está em aberto; Glow Hub é a marca da v0 ([0005](0005-codinome-neutro.md)). O design system é novo, com identidade visual a definir. Paleta e fontes da v0 são uma opção, não o padrão ([UX e interface](../03-arquitetura/ux-e-interface.md#design-system)).
6. Continua valendo: migração total para GCP em `southamerica-east1`, desligamento de Supabase e n8n, a stack dos ADRs 0001 a 0019 e a migração clínica a clínica sem dual-write, agora entendida como importação para a plataforma nova ([0017](0017-migracao-por-clinica-sem-dual-write.md)).
7. Onde um ADR anterior conflita com esta decisão, vale esta. Trechos revistos: [0004](0004-frontend-nextjs.md) (v0 só referência de capacidade), [0005](0005-codinome-neutro.md) (marca em aberto), [0017](0017-migracao-por-clinica-sem-dual-write.md) (importação), [0018](0018-substituicao-do-n8n.md) (persona e policy como seções do release de configuração), [0014](0014-calendar-provider-google.md) (nomes e estados seguem o [modelo de dados](../03-arquitetura/modelo-de-dados.md)).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Evoluir a v0 no lugar (refatorar aos poucos no Supabase e no Lovable) | Contraria [0001](0001-migracao-total-para-gcp.md), mantém o n8n no caminho crítico e a fonte de verdade do painel fora do repositório ([0004](0004-frontend-nextjs.md)) |
| Portar schema e telas para a stack nova | Leva para a base nova as decisões de uma versão inicial (telefone como chave, status misturando atendimento e funil, etiquetas como estado, nomes herdados do white-label) |
| Reescrever igual: mesmas telas, rotas, fluxos e regras, só com código novo | Custo de reescrita sem ganho de produto. Copia também o que as clínicas contornam hoje (ex.: tela "Meu Agente" que não alimenta o prompt) |
| Schema novo com colunas de compatibilidade para o ETL | Deixa colunas mortas em produção depois da importação e prende o modelo à v0 |

## Consequências

**Positivas**
- Modelo, estados, configuração e interface nascem do PRD e dos problemas, não do histórico da v0.
- O ETL é a única peça que conhece a v0, e é descartado na F5.
- Cada lição da v0 tem destino explícito em requisito ou regra.

**Negativas**
- Mais trabalho de desenho antes do código, e de treino das equipes das clínicas, que mudam de tela e de vocabulário.
- A importação tem perdas. Cada uma precisa estar documentada e aceita pela clínica antes do cutover.
- A matriz de paridade é lida como capacidade. Teste de paridade compara resultado, não tela.
- Sem marca definida, o console nasce com tema neutro provisório.

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Marca do produto novo e identidade visual (dono do produto).
- [ ] Lista de perdas da importação aceita por clínica (inclui a decisão D1 da [revisão do PRD](../02-requisitos/revisao-do-prd.md) sobre quais campos do cadastro migram).
- [ ] Revisão do PRD com os desvios de estado propostos no [Modelo de dados](../03-arquitetura/modelo-de-dados.md#estados-e-enums).
- [ ] D5: Gestão Financeira (MAR-07) mantida, redesenhada ou descontinuada (dono do produto).
- [ ] Checagem de piso do [Catálogo de features](../02-requisitos/catalogo-de-features.md#checagem-de-piso) sem capacidade da v0 sem destino.
