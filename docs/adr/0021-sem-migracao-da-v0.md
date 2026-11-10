# 0021. Sem migração da v0

- **Status:** Aceita (fases revistas por DEC-46, 10/11/2026)
- **Data:** 10/11/2026
- **Relacionadas:** [0001](0001-migracao-total-para-gcp.md), [0004](0004-frontend-nextjs.md), [0017](0017-migracao-por-clinica-sem-dual-write.md), [0018](0018-substituicao-do-n8n.md), [0020](0020-plataforma-do-zero-com-piso-de-features.md)

## Contexto

- A v0 (Glow Hub) está em produção com 2 clínicas (glow-hub-docs, `CHANGELOG.md`), sobre Lovable, Supabase e n8n ([arquitetura atual](../01-estado-atual/arquitetura-atual.md)).
- O [0017](0017-migracao-por-clinica-sem-dual-write.md) previa migrar cada clínica por importação: ETL, lista de perdas, cutover em janela e rollback para o n8n. O [0020](0020-plataforma-do-zero-com-piso-de-features.md) tratava a v0 como piso de features e fonte de dados.
- Diretriz do dono do produto (10/11/2026): remover a migração do planejamento. A plataforma nova não se prende à v0, nem ao schema nem à interface. A clínica piloto (estética) entra por onboarding normal. A v0 serve de referência.

## Decisão

1. **Não há migração de dados da v0.** Sem ETL, importação, lista de perdas, cutover nem rollback para o n8n. Esta ADR substitui o [0017](0017-migracao-por-clinica-sem-dual-write.md).
2. **A clínica piloto entra por onboarding normal:** cadastro assistido pela operação enquanto não há self-service, configuração do zero no console, conexão do WhatsApp, OAuth do Google feito pela clínica e eval antes de ligar o agente.
3. Clínicas da v0 entram pelo mesmo onboarding, como qualquer cliente, quando for o caso.
4. **A v0 é referência.** Capacidades, comportamento e lições da v0 informam o [catálogo de features](../02-requisitos/catalogo-de-features.md) e o desenho ([funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md)). Não há piso, gate nem matriz de paridade.
5. O desligamento da v0 (Supabase, n8n, Lovable) e o destino dos dados dela ficam fora do plano da plataforma nova.
6. Roadmap: o M3 vira "Console novo + piloto". O M3b é o onboarding e o go-live da clínica piloto. O M3c (desligamento) sai do plano ([roadmap](../06-planejamento/roadmap.md#m3-console-novo--piloto)).
7. Trechos revistos: [0001](0001-migracao-total-para-gcp.md) (desligamento fora do plano), [0004](0004-frontend-nextjs.md) (console cobre o catálogo, sem piso), [0018](0018-substituicao-do-n8n.md) (prompts da v0 como referência; remoção dos workflows fora do plano), [0020](0020-plataforma-do-zero-com-piso-de-features.md) (piso vira referência; sai a v0 como fonte de dados). Onde outro ADR cita migração, importação ou cutover da v0, vale esta.
8. **Fases sem justificativa de migração (DEC-46, 10/11/2026):** P0 técnico é o mínimo para a clínica piloto operar. O tipo "v0 (referência) + Novo" deixa de bloquear o go-live por paridade; bloqueia só o que o piloto precisa. Critério e catálogo em [0020](0020-plataforma-do-zero-com-piso-de-features.md) (decisão 8).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Migração por clínica, por importação ([0017](0017-migracao-por-clinica-sem-dual-write.md)) | Prende o desenho e o plano à v0: ETL, mapeamento do schema antigo, lista de perdas, cutover e rollback para o n8n no caminho crítico |
| v0 como piso de features, com matriz de paridade ([0020](0020-plataforma-do-zero-com-piso-de-features.md)) | Faz da v0 um gate. Pela diretriz, as capacidades da v0 são insumo do catálogo |

## Consequências

**Positivas**
- O plano não tem ETL, mapeamento de dados, lista de perdas, cutover nem rollback.
- Modelo de dados e interface sem amarra ao schema e às telas da v0.
- O go-live da clínica piloto usa o mesmo onboarding de qualquer cliente.

**Negativas**
- O histórico das clínicas (conversas, agenda, funil) fica na v0. A plataforma nova começa sem ele.
- A configuração de cada clínica é feita do zero no console.
- Enquanto houver clínica na v0, a v0 segue operando fora do plano da plataforma nova.

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Configuração da clínica piloto aprovada pela clínica e eval rodado antes do go-live.
- [ ] Conta Google da clínica piloto liberada para o app e quem autoriza o OAuth.
- [x] Fase dos itens cuja justificativa era a migração ou a paridade revista (DEC-46, 10/11/2026).
- [ ] A clínica piloto tem mais de uma unidade (VER-55)? Define a fase das unidades.
