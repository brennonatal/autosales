# 0020. Plataforma do zero com piso de features

- **Status:** Aceita (revista em parte por [0021](0021-sem-migracao-da-v0.md); critério de fase por DEC-46, 10/11/2026)
- **Data:** 08/11/2026
- **Relacionadas:** [0021](0021-sem-migracao-da-v0.md), [0001](0001-migracao-total-para-gcp.md), [0003](0003-modular-monolith-fastapi.md), [0004](0004-frontend-nextjs.md), [0005](0005-codinome-neutro.md), [0009](0009-identity-platform.md), [0014](0014-calendar-provider-google.md), [0017](0017-migracao-por-clinica-sem-dual-write.md), [0018](0018-substituicao-do-n8n.md), [0019](0019-retencao-e-dados-sensiveis.md)

## Contexto

- O Glow Hub é a v0 do produto. Está em produção com 2 clínicas, desde 07/07/2026 e 27/10/2026 (glow-hub-docs, `CHANGELOG.md`), sobre painel Lovable (TanStack Start), Supabase e um workflow n8n por clínica ([arquitetura atual](../01-estado-atual/arquitetura-atual.md)).
- A v0 nasceu como white-label de outro produto e cresceu por ajuste. Exemplos no as-is ([dados atuais](../01-estado-atual/dados-atuais.md)): conversa ligada ao paciente pelo telefone, sem FK; um único `status` de conversa alimenta funil, score, CRM e etiquetas; etiquetas mantidas por trigger fazendo papel de estado; tokens em texto puro no banco.
- Os documentos anteriores tratavam a plataforma nova como porte da v0 para o GCP, com schema, nomes, rotas e telas próximos aos atuais.
- Diretriz do dono do produto (08/11/2026): o Glow Hub é algo inicial. A plataforma nova precisa ter pelo menos as mesmas features, mas é feita do zero, incluindo modelo do banco, interface e configurações.
- Diretriz do dono do produto (10/11/2026): sem migração da v0; o piso de features vira referência ([0021](0021-sem-migracao-da-v0.md)).

## Decisão

1. A plataforma `autosales` é desenhada do zero: domínio, modelo de dados, nomes, estados, interface (arquitetura de informação, navegação, telas, fluxos, design system), modelo de configuração e desenho do agente. Base de desenho: o [System PRD](../02-requisitos/system-prd.md) e os problemas das clínicas.
2. A v0 serve para duas coisas (revisto por [0021](0021-sem-migracao-da-v0.md)):

   | Papel | O que significa | Onde |
   |---|---|---|
   | Referência | Capacidades e comportamento que as clínicas usam hoje são insumo do catálogo, não gate. Sem piso nem matriz de paridade. Não se copia tela, rota, nome nem schema | [Catálogo de features](../02-requisitos/catalogo-de-features.md), [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md) |
   | Lições | Incidentes e armadilhas da v0 viram requisito ou regra de desenho | [Operação e lições](../01-estado-atual/operacao-e-licoes.md), [Dívidas e riscos](../01-estado-atual/dividas-e-riscos.md) |

3. Não entra no desenho alvo por "ser como hoje": nomes de tabela, coluna ou status da v0 (inclusive status em português como `em_andamento`), tokens, cores, fontes, componentes, rotas, slugs e o menu atual. Nome igual ao da v0 só quando vem do PRD ou do provider (ex.: `appointments`, `phone_number_id`).
4. Removido por [0021](0021-sem-migracao-da-v0.md): não há importação de dados da v0.
5. A marca do produto novo está em aberto (DEC-03), com prazo no início do piloto em staging (M3b); Glow Hub é a marca da v0 e não é reusada ([0005](0005-codinome-neutro.md)). O design system é novo, sobre tema neutro provisório até a marca. Paleta e fontes da v0 são uma opção, não o padrão ([UX e interface](../03-arquitetura/ux-e-interface.md#design-system)).
6. Continua valendo: plataforma toda no GCP em `southamerica-east1` e a stack dos ADRs 0001 a 0019, exceto o [0017](0017-migracao-por-clinica-sem-dual-write.md), substituído por [0021](0021-sem-migracao-da-v0.md).
7. Onde um ADR anterior conflita com esta decisão, vale esta. Trechos revistos: [0004](0004-frontend-nextjs.md) (v0 só referência de capacidade), [0005](0005-codinome-neutro.md) (marca em aberto), [0018](0018-substituicao-do-n8n.md) (persona e policy como seções do release de configuração), [0014](0014-calendar-provider-google.md) (nomes e estados seguem o [modelo de dados](../03-arquitetura/modelo-de-dados.md)).
8. **Critério de fase (DEC-46, 10/11/2026):** P0 técnico é o mínimo para a clínica piloto operar (canal, agente, agenda, CRM básico, inbox, configuração mínima). Feature de origem v0 não tem precedência por ser da v0. O [catálogo de features](../02-requisitos/catalogo-de-features.md) é o oficial, com as fases ajustadas por esse critério (ACE-08, 10/11/2026).
9. Gestão Financeira (simulador, como na v0) e pesquisa NPS entram no P0 lançamento (M4); NPS desligada por padrão (DEC-23, 10/11/2026).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Evoluir a v0 no lugar (refatorar aos poucos no Supabase e no Lovable) | Contraria [0001](0001-migracao-total-para-gcp.md), mantém o n8n no caminho crítico e a fonte de verdade do painel fora do repositório ([0004](0004-frontend-nextjs.md)) |
| Portar schema e telas para a stack nova | Leva para a base nova as decisões de uma versão inicial (telefone como chave, status misturando atendimento e funil, etiquetas como estado, nomes herdados do white-label) |
| Reescrever igual: mesmas telas, rotas, fluxos e regras, só com código novo | Custo de reescrita sem ganho de produto. Copia também o que as clínicas contornam hoje (ex.: tela "Meu Agente" que não alimenta o prompt) |

## Consequências

**Positivas**
- Modelo, estados, configuração e interface nascem do PRD e dos problemas, não do histórico da v0.
- Cada lição da v0 tem destino explícito em requisito ou regra.

**Negativas**
- Mais trabalho de desenho antes do código, e de treino das equipes das clínicas.
- Sem marca definida, o console nasce com tema neutro provisório, só claro no lançamento (DEC-39).

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Marca do produto novo e identidade visual (DEC-03; prazo no início do piloto em staging, M3b).
- [x] D1 da [revisão do PRD](../02-requisitos/revisao-do-prd.md): coleta mínima; campo extra só por tenant em `privacy.contact_optional_fields` com base legal (DEC-10, 10/11/2026).
- [x] Revisão do PRD com os desvios de estado propostos no [Modelo de dados](../03-arquitetura/modelo-de-dados.md#estados-e-enums): aceitos (ACE-03, ACE-04, 10/11/2026), aplicados no PRD v1.1 (ACE-01).
- [x] D5: Gestão Financeira (simulador da v0) mantida, no P0 lançamento (M4) (DEC-23, 10/11/2026).
- [x] Fase dos itens justificados por migração ou paridade (DEC-46, 10/11/2026) e catálogo oficial (ACE-08).
- [ ] Clínica piloto com mais de uma unidade (VER-55). Se sim, unidades (F-AGN-10, EP-44, parte de unidades do EP-10) voltam ao P0 técnico; se não, ficam no M4.
