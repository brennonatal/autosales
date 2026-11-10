# 0021. Sem migração da v0: clínicas atuais entram como clientes novos

- **Status:** Aceita
- **Data:** 10/11/2026
- **Relacionadas:** [0017](0017-migracao-por-clinica-sem-dual-write.md) (substituída), [0020](0020-plataforma-do-zero-com-piso-de-features.md) (revista em parte), [0001](0001-migracao-total-para-gcp.md), [0009](0009-identity-platform.md), [0011](0011-segredos-kms-e-secret-manager.md), [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md), [0014](0014-calendar-provider-google.md), [0018](0018-substituicao-do-n8n.md), [0019](0019-retencao-e-dados-sensiveis.md)

## Contexto

- O plano anterior migrava as 2 clínicas da v0 por importação: ETL, cutover por clínica (F0 a F5, T-7, T0), rollback para o n8n, gate de paridade e desligamento do legado (0017, 0020).
- Essa trilha somava ao caminho crítico ETL, import de usuários, ensaios, janelas de cutover e 30 dias de observação, e prendia cerca de 60 pendências a dados e à operação da v0.
- Diretriz do dono do produto (10/11/2026): não migrar a plataforma antiga (dados e UX); construir do zero da melhor forma; cortar pendências que atrasam o escopo.

## Decisão

1. Não há migração da v0: nem dados (conversas, contatos, agenda, CRM, mídia, opt-outs), nem usuários, nem configuração, nem prompts, nem UX.
2. As clínicas A e B entram como clientes novos, os primeiros do produto, no piloto (M4a do [roadmap](../06-planejamento/roadmap.md)). Fazem o onboarding normal: cadastro, configuração, conexão do WhatsApp e do Google, treino. Começam com histórico vazio.
3. Saem do plano: ETL, cutover, rollback para a v0, gate de paridade, guarda 'clínica migrada', desligamento do legado e higiene da v0 (rotação de segredos da v0, webhooks do n8n, senhas iniciais). A operação da v0 segue fora deste plano até cada clínica trocar de sistema.
4. Nenhum segredo da v0 é reaproveitado. Na conexão do piloto, o App Secret do app Meta da clínica é resetado (ou um app novo é criado), porque passou por chat (VER-20).
5. A v0 vira referência: lições ([operação e lições](../01-estado-atual/operacao-e-licoes.md), [dívidas e riscos](../01-estado-atual/dividas-e-riscos.md)) e capacidades úteis ([funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md)). Não é gate e não gera pendência. O [catálogo de features](../02-requisitos/catalogo-de-features.md) é a única fonte de escopo.
6. O piloto usa o produto como qualquer cliente. Sem Embedded Signup, a conexão do WhatsApp é assistida pela operação (0013). Condição comercial padrão: cortesia até o lançamento público (DEC-07).
7. Substitui 0017. Revê em parte 0020: o piso de features vira referência de features úteis. Ajusta 0009 (sem import de usuários), 0011 (sem tratamento de segredos da v0), 0014 (OAuth feito na conexão), 0018 (remoção do n8n fora do plano) e 0019 (sem export final da v0).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Importar os dados para o modelo novo (0017) | Custo e risco altos para 2 clínicas; atrasa o produto; prende pendências à v0 |
| Importar só contatos e agenda futura | Ainda exige ETL, dedup por telefone, base legal de importação e reconciliação com o Google, com ganho pequeno |
| Lançar direto ao público, sem piloto com A e B | Perde clientes que conhecem o problema e testam antes do público |

## Consequências

**Positivas**
- Caminho crítico sem ETL, ensaios nem janelas de cutover.
- Cerca de 60 pendências saem do registro.
- Modelo de dados sem schema `migration`, sem papéis de ETL e sem valores de importação.
- O piloto testa o onboarding real do produto.

**Negativas**
- As clínicas começam sem histórico: conversas, contatos, funil e relatórios anteriores ficam na v0.
- Agendamentos futuros feitos na v0 aparecem só como ocupado (freeBusy): o agente não os acha para remarcar ou cancelar e a confirmação do D-1 não roda. Pedido sobre agendamento sem registro vai para handoff; a equipe confirma à mão até a última consulta da v0 passar ([R-28](../06-planejamento/riscos.md)).
- Opt-outs registrados na v0 não vêm. A clínica registra à mão no console os que conhece (R-28).
- Conectar ao produto o número que a v0 usa muda a assinatura de webhook do app Meta (R-26). A WABA pode precisar ser recriada para faturar em BRL (R-27).
- Na troca, a clínica decide a data e deixa de usar a v0 para aquele número; isso é operação da v0, fora deste plano.
- Evals começam sem conversas reais da v0: dataset sintético a partir das lições (JUR-06).

## Pontos a validar

- [ ] Data de entrada de cada clínica no piloto, combinada com ela durante o M3.
