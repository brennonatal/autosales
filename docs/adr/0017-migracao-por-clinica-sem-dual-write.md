# 0017. Migração por clínica, sem dual-write

- **Status:** Proposta (migração entendida como importação para o modelo novo, ver [0020](0020-plataforma-do-zero-com-piso-de-features.md))
- **Data:** 08/11/2026
- **Relacionadas:** [0001](0001-migracao-total-para-gcp.md), [0009](0009-identity-platform.md), [0011](0011-segredos-kms-e-secret-manager.md), [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md), [0014](0014-calendar-provider-google.md), [0018](0018-substituicao-do-n8n.md), [0020](0020-plataforma-do-zero-com-piso-de-features.md)

## Contexto

- 2 clínicas em produção, desde 07/07/2026 e 27/10/2026 (glow-hub-docs, `CHANGELOG.md`).
- Cada clínica tem app da Meta, WABA e webhook próprios, apontando para o workflow n8n dela (`whatsapp-cloud-api.md`). Mudar a URL de callback de um app afeta só aquela clínica.
- A plataforma nova é desenhada do zero ([0020](0020-plataforma-do-zero-com-piso-de-features.md)): [modelo de dados](../03-arquitetura/modelo-de-dados.md), estados, [configurações](../03-arquitetura/configuracoes.md) e interface sem correspondência um a um com a v0. Migrar uma clínica é importar os dados dela para esse modelo.
- O agente roda com memória de conversa no Postgres do n8n e buffer no Redis.

## Decisão

1. **Migração é importação.** O ETL lê a v0 e escreve no modelo novo. O schema não ganha colunas de compatibilidade; o ETL traduz nomes, estados e configuração e registra cada perda no [mapeamento de dados](../05-migracao/mapeamento-de-dados.md). A lista de perdas é aceita pela clínica antes do cutover dela.
2. **Construir a plataforma nova em paralelo**, validada em staging com número de WhatsApp de teste e agendas Google de teste.
3. **Sem dual-write** entre Supabase e Cloud SQL. Em cada momento, uma clínica tem um único sistema ativo.
4. **Cutover por clínica**, em janela curta combinada com a clínica: ETL de snapshot antes, recarga do tenant e `recovery` só de inserção na janela ([modos](../05-migracao/mapeamento-de-dados.md#modos)), um único sistema ativo por clínica, usuários importados ([0009](0009-identity-platform.md)), Google reconectado ([0014](0014-calendar-provider-google.md)), credenciais Meta conforme [0011](0011-segredos-kms-e-secret-manager.md), agente desligado até a validação e troca da URL de webhook como último passo. Passo a passo em [cutover por clínica](../05-migracao/cutover-por-clinica.md#t0-janela).
5. **Rollback:** voltar a URL do webhook para o n8n e republicar o workflow de rollback. O que foi criado no sistema novo é reconciliado conforme o [passo a passo de rollback](../05-migracao/cutover-por-clinica.md#passo-a-passo).
6. **Ordem:** número de teste em staging, depois a clínica de menor risco comercial, depois a outra. Ver [cutover por clínica](../05-migracao/cutover-por-clinica.md).
7. **Desligamento:** só após as duas clínicas migradas e um período de observação sem rollback, com export final arquivado conforme [0019](0019-retencao-e-dados-sensiveis.md): projeto Supabase excluído, projetos Lovable arquivados, e workflows, credenciais e execuções do Glow Hub removidos do n8n compartilhado, que segue atendendo outros clientes ([F5](../05-migracao/estrategia.md#f5-desligamento)).
8. Prompts, personas e regras de cada clínica viram o primeiro release de configuração no modelo novo ([configurações](../03-arquitetura/configuracoes.md#importação-da-v0), [0018](0018-substituicao-do-n8n.md)), com eval antes do cutover.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Big bang (todas as clínicas de uma vez) | Rollback afeta todas; com app por clínica, não há motivo para correr esse risco |
| Dual-write durante semanas | Duas fontes de verdade com schemas diferentes, conflitos e reconciliação sem fim |
| CDC contínuo (replicação lógica Supabase → Cloud SQL) | Modelos diferentes exigem transformação contínua. Para 2 clínicas, snapshot + delta resolve |
| Modo sombra (webhooks novo recebe e repassa ao n8n, processando sem responder) | Útil para comparar respostas, mas acopla os dois sistemas e processa dados reais de pacientes em paralelo. Pode ser reavaliado como variante se o eval offline for insuficiente |
| Migrar clínica junto com troca para Tech Provider | Duas mudanças externas na mesma janela ([0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |

## Consequências

**Positivas**
- Risco limitado a uma clínica por vez; rollback rápido quando ensaiado.
- O sistema novo começa com o histórico da clínica (conversas, agenda, funil), menos as perdas documentadas.
- O ETL é a única peça que conhece a v0 e é descartado na F5.
- Aproveita o cutover para rotacionar credenciais. O App Secret da Meta só é resetado na F5 ([0011](0011-segredos-kms-e-secret-manager.md)).

**Negativas**
- Durante a migração, operar dois sistemas e corrigir incidentes nos dois.
- As capacidades usadas pela clínica precisam estar prontas antes do cutover dela ([matriz de paridade](../02-requisitos/matriz-de-paridade.md), [catálogo de features](../02-requisitos/catalogo-de-features.md)).
- A equipe da clínica muda de interface e de vocabulário no cutover. Treino entra na preparação de cada clínica.
- Rollback depois de horas de operação no sistema novo exige reconciliação manual.
- O n8n gerencia a inscrição de webhook do app da clínica (WhatsApp Trigger do workflow). Ativar, publicar ou desativar o workflow pode alterar a inscrição. Os workflows da clínica ficam intocados até a F5, e o rollback depende deles.

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Lista de perdas da importação aceita por clínica.
- [ ] Duração aceitável da janela para cada clínica e horário de menor volume.
- [ ] Se o histórico de memória do n8n precisa ser migrado ou se `messages` basta como contexto do agente.
- [ ] Período de observação antes do desligamento.
- [ ] Acesso de leitura ao Supabase para o ETL sem expor service role fora do Secret Manager.
- [ ] Rollback ensaiado em staging (F2): editar a URL não basta; conferir que a republicação do workflow restaura a inscrição de webhook para o n8n.
