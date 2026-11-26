# 0031. DRE gerencial

- **Status:** Proposta (desenho em ACE-31; fase e plano em DEC-68)
- **Data:** 11/11/2026
- **Relacionadas:** [0022](0022-asaas-como-provider-de-pagamentos.md), [0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md), [0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [0030](0030-precificacao-por-procedimento.md), DEC-50, DEC-67, PRD seção 3

## Contexto

- Pedido do dono (11/11/2026): uma DRE gerencial com quatro linhas e a origem de cada uma. Receita: a da plataforma, mais lançamento manual. Custo dos procedimentos: vem da precificação. Despesas fixas: lançamento manual. Marketing: puxado automaticamente do Meta Ads. Sem conciliação bancária e sem contas a pagar.
- O [ADR 0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md) fechou a gestão financeira (F-FIN-06) no que passa pela plataforma, sem lançamento manual, e deixou no item 5 que ele "pode entrar se for preciso, com nova decisão". Esta é a nova decisão.
- O [ADR 0030](0030-precificacao-por-procedimento.md) (proposta, ACE-30) propõe rever o 0025 em um ponto: a clínica digita parâmetros de custo por serviço, só para a calculadora de F-FIN-09. A margem que sai dali é de contribuição: não desconta custo fixo, e o dono pode ler como lucro (R-36). A DRE é onde o custo fixo e o marketing aparecem.
- O que já existe no plano e é reaproveitado:
  - cobranças do paciente (`patient_charges`) e os números de recebido e estornos de F-FIN-06, no módulo `payments`;
  - custo por serviço (`service_costs`, `pricing_defaults`) e a fórmula do ADR 0030;
  - comparecimentos por serviço e dia na projeção `appointment_volume_daily`, do módulo `analytics` ([Modelo de dados](../03-arquitetura/modelo-de-dados/analytics-e-projecoes.md#projeções));
  - gasto reportado pela Meta por campanha (`campaign_metric_snapshots`), sincronizado pelo cron `ads-sync` (F-MKT-01, F-MKT-02, SYS-MKT-08), no módulo `marketing`;
  - rota `/finance` e entitlement `module.financial`.
- Restrições que valem aqui:
  - os números de F-FIN-06 seguem só com cobrança validada no provider (ADR 0025, SYS-PAY-06);
  - número de mídia é estimativa externa, mostrada com o horário da sincronização (SYS-MKT-08);
  - comparecimento sem registro de presença aparece como indisponível, não como zero ([Dados e tenancy](../03-arquitetura/dados-e-tenancy.md#projeções-prd-54), AT-14);
  - efeito externo só pelo `worker`, e o grafo síncrono entre módulos é uma tabela fechada ([Backend e módulos](../03-arquitetura/backend-e-modulos.md#regras-de-dependência)).

## Decisão

1. **A DRE gerencial é uma visão separada, por mês.** F-FIN-10 (P1, proposta) mostra receita, custo dos procedimentos, despesas fixas, marketing e resultado do mês escolhido, no fuso da clínica (a linha de marketing é a exceção, item 8). Fica em `/finance/income-statement`, sob `module.financial`, sem entitlement novo. Fase e plano em DEC-68.
   - O seletor vai até o mês corrente. Não há mês futuro.
   - O mês corrente aparece marcado como "parcial, até hoje": a despesa fixa entra pelo valor do mês inteiro e as demais linhas vão até a data. Sem pró-rata.
2. **Os números de F-FIN-06 não mudam.** Recebido, a receber, estornos e saldo seguem só com cobrança validada no provider. Lançamento manual e estimativa de custo aparecem só na DRE.
3. **Lançamento manual passa a existir, só para a DRE.** Isso revê em parte os itens 2 e 5 do [ADR 0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md). São dois tipos: receita recebida fora da plataforma e despesa fixa. Não é contas a pagar: o lançamento não tem vencimento, fornecedor nem estado de pago ou a pagar. Não há conciliação bancária nem importação de extrato. O resto do ADR 0025 continua valendo.
4. **Cada linha mostra de onde vem o número.**

   | Linha | De onde vem | Procedência mostrada na tela | Mês em que conta |
   |---|---|---|---|
   | Receita da plataforma | Recebido menos estornos, na base de F-FIN-06 | Plataforma (validado no provider), com a hora da última atualização | Mês do pagamento e mês do estorno (caixa) |
   | Receita manual | Lançamentos de receita | Manual (digitado pela clínica) | Mês informado no lançamento |
   | Custo dos procedimentos | Comparecimentos do mês × custo do serviço na precificação (ADR 0030) | Estimativa da precificação, com a hora da projeção de comparecimentos | Mês do atendimento (competência), com o custo, o preço e a duração de hoje |
   | Despesas fixas | Lançamentos de despesa fixa | Manual (digitado pela clínica) | Cada mês entre o mês inicial e o mês final do lançamento (competência) |
   | Marketing | Gasto reportado pela Meta | Número externo (Meta Ads), com o horário da última sincronização e o alcance do número | Mês do gasto, pelo dia que a Meta reporta, no fuso da conta de anúncio. Não é o mês do pagamento da fatura da Meta |

5. **Receita.**
   - Receita da plataforma: recebido menos estornos do mês, na mesma base de F-FIN-06, que é a cobrança validada no provider (`confirmation_source = provider`).
     - Recebido do mês: cobranças com `paid_at` no mês, em `paid` ou `refunded`. A cobrança estornada depois continua no recebido do mês em que foi paga.
     - Estornos do mês: cobranças com data de estorno no mês. Assim o estorno não é descontado duas vezes e não muda mês passado.
     - Para isso `patient_charges` ganha `refunded_at` (proposta). Hoje a tabela só tem `paid_at` e o estado `refunded`, e o mês do estorno não é calculável. O estorno é do valor inteiro da cobrança; se o desenho do MS-56 permitir estorno parcial, entra também `refunded_amount_minor`. A regra é a mesma para F-FIN-06 e fecha no desenho do MS-56 e do MS-57.
   - Receita manual: soma dos lançamentos de receita do mês. É o que a clínica recebeu por fora (balcão, maquininha, Pix direto).
   - Cobrança confirmada à mão (`confirmation_source = manual`, item 3 do ADR 0025, SYS-PAY-07): não é somada. Segue fora da receita da plataforma, e esse dinheiro entra pelo lançamento manual, como todo o resto recebido por fora. Assim o sistema nunca conta o mesmo pagamento duas vezes. A tela mostra o total das cobranças confirmadas à mão no mês como aviso ("não somado; inclua na receita manual, se ainda não incluiu"), para a clínica não esquecer nem lançar em dobro.
   - Cobertura: o custo dos procedimentos conta todo comparecimento, e a receita só o que foi cobrado pela plataforma ou lançado. Em mês com comparecimento e sem nenhum lançamento de receita manual, a tela avisa que a receita pode estar incompleta. Só aviso, sem bloquear.
6. **Custo dos procedimentos.** Para cada serviço: comparecimentos do mês (agendamentos `attended`, pelo dia do atendimento) × custo total por atendimento do ADR 0030 (custo direto + preço publicado × percentuais de comissão, cartão e imposto).
   - Preço usado nos percentuais: `amount_minor` em `fixed` e `from`; a ponta de baixo em `range`. Em `on_request`, `free` ou sem valor, entra só o custo direto.
   - Os percentuais incidem sobre o preço publicado, não sobre a receita do mês: a receita manual não tem serviço.
   - Serviço "sem custo informado" (sem linha em `service_costs` ou com custo direto igual a 0) soma 0. A tela diz quantos comparecimentos ficaram sem custo e leva a `/finance/pricing`.
   - Serviço que saiu do release publicado não tem preço nem duração: soma 0 e entra na mesma contagem, com texto próprio ("serviço fora da configuração atual").
   - Só entra atendimento `attended` na agenda da plataforma, e `attended` só existe com presença registrada (`appointments.attendance_source`). Falta (`no_show`) e cancelamento não têm custo.
   - Mês sem nenhum registro de presença: `analytics.public` devolve comparecimento indisponível, a linha fica vazia (não zero) e o resultado sai marcado como "sem custo dos procedimentos" (AT-14). Com registro em só parte dos atendimentos, a linha soma o que tem registro, e a tela diz que atendimento sem presença registrada não entra.
   - `service_costs` não guarda histórico, e o preço e a duração vêm do release publicado hoje: mudar custo, preço ou duração muda a linha dos meses passados. A linha é estimativa, e a tela diz isso.
7. **Despesas fixas.** Cada lançamento tem categoria, descrição opcional, mês inicial, mês final e valor.
   - Categorias, lista inicial a fechar no ACE-31: aluguel, pessoal que não atende (recepção, administrativo), contas de consumo, software, serviços de terceiros, outros. O profissional que atende já está no custo dos procedimentos (custo por hora e comissão do ADR 0030) e não entra de novo aqui; a tela diz isso na categoria.
   - Despesa de um mês só: mês final igual ao inicial, que é o padrão da tela.
   - Despesa que repete: mês final posterior, ou vazio para repetir sem data para acabar. O valor de cada mês é calculado na leitura, sem cron e sem cópia de linha.
   - Editar o valor ou arquivar vale para todos os meses do lançamento, passados incluídos, e a tela avisa antes. Para parar de repetir, a clínica preenche o mês final. Para mudar o valor a partir de um mês, a tela encerra o lançamento no mês anterior e cria outro.
   - Receita manual não repete: o mês final é sempre igual ao inicial (`CHECK`).
8. **Marketing.** É o gasto reportado pela Meta no mês, lido de `marketing.public`, que devolve o total, a moeda, a hora da última sincronização, o alcance do número e se há conta conectada. É o mesmo número de F-MKT-02. A DRE não faz chamada externa: lê o que o `ads-sync` gravou.
   - Fonte: soma de `campaign_metric_snapshots.spend_minor` dos dias do mês. Hoje isso cobre só campanha criada pela plataforma (`campaigns` nasce de briefing aprovado). Campanha criada direto no Gerenciador de Anúncios fica fora, e a tela diz o alcance ("só campanhas criadas pela plataforma").
   - Cobrir a conta de anúncio inteira é ponto a validar, e é o recomendado: o `ads-sync`, que já roda no `worker`, passa a trazer também o gasto no nível da conta, e o `marketing` ganha uma tabela de gasto por conta e dia. Vale para a DRE e para F-MKT-02, e fecha no desenho do MS-54.
   - A soma por mês exige snapshot diário (um por campanha e dia, `period_start = period_end`), como a projeção `campaign_attribution_daily` já supõe. Snapshot que cruza a virada do mês não tem como ser repartido. Fecha no MS-54.
   - O dia é o que a Meta reporta, no fuso da conta de anúncio, que pode ser diferente do fuso da clínica. A tela diz isso junto da procedência.
   - Sem conta Meta conectada, ou sem `module.marketing` no plano, a linha fica vazia (não zero), com convite para conectar (F-MKT-01), e o resultado sai marcado como "sem marketing".
   - Sincronização `stale` mostra o último número, com a marca.
   - A moeda da clínica é `clinic.currency` do release publicado, lida pela aresta `payments` → `clinic_config` do ADR 0030. Conta de anúncio em outra moeda: a linha mostra o valor na moeda da conta, não entra no resultado, e a tela avisa.
9. **Resultado.** resultado = receita da plataforma + receita manual − custo dos procedimentos − despesas fixas − marketing. Com receita maior que 0, a tela mostra também o resultado como percentual da receita. Linha vazia (custo indisponível, marketing sem conta) não entra na conta, e o resultado sai com a marca correspondente.

   Exemplo de um mês fechado, com valores fictícios:

   | Linha | Valor | Como se chega |
   |---|---|---|
   | Receita da plataforma | R$ 18.000,00 | Recebido de R$ 18.500,00 menos estornos de R$ 500,00 |
   | Receita manual | R$ 12.000,00 | Um lançamento: recebido no balcão |
   | Custo dos procedimentos | R$ 8.850,00 | 60 comparecimentos do serviço do exemplo do ADR 0030, a R$ 147,50 cada. Outros 20 comparecimentos, de um serviço sem custo informado, somam 0 e geram o aviso |
   | Despesas fixas | R$ 10.500,00 | Aluguel de R$ 4.000,00, pessoal que não atende (recepção e administrativo) de R$ 6.000,00 e software de R$ 500,00 |
   | Marketing | R$ 3.000,00 | Gasto reportado pela Meta |
   | Resultado | R$ 7.650,00 | 30.000,00 − 8.850,00 − 10.500,00 − 3.000,00; 25,5% da receita |

   O profissional que atende já está nos R$ 147,50 (R$ 60,00 de hora e 10% de comissão por atendimento) e não entra de novo em despesas fixas. No mesmo mês, R$ 1.200,00 em cobranças confirmadas à mão aparecem como aviso e não são somados.
10. **A DRE mistura regimes, e a tela diz isso.** A receita é caixa; custo, despesas fixas e marketing são competência. Um sinal pago num mês para um atendimento do mês seguinte põe a receita em um mês e o custo no outro. A DRE é gerencial: não é demonstração contábil, não serve para fins fiscais e não é o lucro apurado da clínica. O aviso é fixo na tela.
11. **Lançamentos na tabela operacional `income_statement_entries`**, do módulo `payments`, com RLS por tenant como as demais: tipo (`revenue`, `fixed_expense`), categoria (só na despesa fixa), descrição, mês inicial, mês final (nulo só na despesa fixa que repete sem data para acabar), valor em unidade menor (`amount_minor`) com `currency`, estado (`active`, `archived`) e quem criou. A moeda é a `clinic.currency` do release publicado; a tela não aceita lançamento em outra moeda. Fica fora do release de configuração: lançamento não muda o comportamento do agente nem da agenda. A gravação vale na hora e é auditada (`audit_logs`). Lançamento não é apagado: vai para `archived`. A descrição é texto livre e pode trazer nome de pessoa (um funcionário, um fornecedor): classe PII, fora de log e trace. Colunas, tipos e `CHECK`, e a coluna `refunded_at` de `patient_charges` (item 5), em [Modelo de dados](../03-arquitetura/modelo-de-dados/billing.md#dre-gerencial-p1-proposta).
12. **Cálculo síncrono e puro na `api`**, feito na leitura; o resultado não é gravado. Sem efeito externo, fila, cron nem recurso GCP novo. São duas arestas síncronas novas, só de leitura, propostas para a tabela de dependências:
    - `payments` → `analytics`: comparecimentos por serviço e mês (`appointment_volume_daily`), se há presença registrada no mês e o frescor da projeção;
    - `payments` → `marketing`: gasto reportado do mês, alcance, última sincronização e estado da conexão.

    A aresta `payments` → `clinic_config` (preço e duração do serviço, moeda da clínica) já vem do ADR 0030. Nenhuma cria ciclo: `analytics` só depende do `core`, e `marketing` não chama `payments`. Entram no grafo junto com as demais do módulo (MS-56).
13. **O agente de conversa não vê nada da DRE.** Receita, custo, despesas, resultado e lançamentos não entram em prompt, contexto, memória nem resultado de tool, e não há tool nova. O estrategista ([ADR 0028](0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), proposta) continua lendo métricas de mídia pelo `marketing`, não pela DRE, e não lê `income_statement_entries` nem `service_costs`.
14. **Quem vê e quem edita.** Só o `owner` vê a DRE e edita os lançamentos, como em F-FIN-09 e na linha do que o DEC-53 recomenda para dado financeiro.

Requisito em [PRD seção 3](../02-requisitos/system-prd/03-requisitos-funcionais.md) (SYS-PAY-10, AT-35), feature em [Catálogo › Pagamentos e financeiro](../02-requisitos/catalogo-de-features/pagamentos-e-documentos.md#pagamentos-e-financeiro-fin) (F-FIN-10), tabela em [Modelo de dados](../03-arquitetura/modelo-de-dados/billing.md#dre-gerencial-p1-proposta), rota em [Mapa de rotas](../03-arquitetura/ux-e-interface/mapa-de-rotas.md) e tela em [Inventário de telas](../03-arquitetura/ux-e-interface/inventario-de-telas.md), milestone MS-97 em [Planejamento › PROJ-5b](../05-planejamento/iniciativas/5-p1/proj-5b-pagamento-e-financeiro/README.md).

## Fora do escopo

- Conciliação bancária e importação de extrato ou planilha.
- Contas a pagar: vencimento, fornecedor, estado de pago ou a pagar, lembrete.
- Fluxo de caixa e projeção de meses futuros.
- Folha de pagamento e cálculo ou pagamento de comissão. O total do pessoal que não atende pode entrar como despesa fixa.
- DRE contábil ou fiscal: plano de contas, depreciação, imposto sobre o lucro, competência em todas as linhas.
- Gasto do Google Ads puxado automaticamente, até F-MKT-12 (P2).
- Gasto de marketing digitado na linha de marketing.
- Fechamento de mês (congelar os números) e histórico de custo por serviço.
- Rateio de despesa fixa por procedimento, que segue fora como no ADR 0030.
- Exportação para o contador.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Somar lançamento manual e custo aos números de F-FIN-06 | Mistura número digitado e estimativa com dado validado no provider, o que o ADR 0025 evitou. A DRE é uma tela separada |
| Somar sozinha a cobrança confirmada à mão (`confirmation_source = manual`) | O valor é conhecido, mas a clínica que lança o total recebido no balcão contaria esse dinheiro duas vezes. Fica como aviso; é ponto a validar |
| Estorno abatendo o mês do pagamento original | Dispensa `refunded_at`, mas muda mês passado e deixa de ser caixa |
| Custo dos procedimentos como lançamento manual do mês | O dono pediu que venha da precificação, e o custo por serviço já está lá |
| Aplicar comissão, cartão e imposto sobre a receita do mês | A receita manual não tem serviço, e a comissão é por serviço |
| Contar o custo por cobrança paga, em vez de por comparecimento | Só cobriria o que passou pela plataforma; o atendimento pago no balcão ficaria sem custo |
| Guardar histórico de custo ou fechar o mês | Tabela de fotografia e ação de fechamento para uma visão gerencial. Entra se as clínicas pedirem (ponto a validar) |
| Tabela à parte para despesa recorrente, ou cron que copia os lançamentos todo mês | Mês inicial e mês final no próprio lançamento resolvem, sem cron e sem segunda tabela |
| Pró-rata da despesa fixa no mês corrente | Conta a mais para um número que se corrige sozinho no fim do mês. A marca "parcial, até hoje" basta |
| Contas a pagar completo | Vira ERP. O ADR 0025 deixou fora e o pedido confirma |
| Digitar o gasto de marketing, ou categoria "marketing" em despesas fixas | O número já é sincronizado da Meta. Digitar criaria dois números para o mesmo gasto |
| Ler o gasto na projeção `campaign_attribution_daily` do `analytics`, com uma aresta a menos | A projeção não diz se há conta conectada nem a hora da sincronização, e o número de F-MKT-02 é do `marketing` |
| Compor as leituras no handler da `api`, sem aresta nova | A regra do que entra em cada linha ficaria no entrypoint. As arestas são só de leitura e não criam ciclo |
| Lançamentos no release de configuração | Não mudam o comportamento do agente. Exigiria publicar a cada lançamento |
| Entitlement novo para a DRE | Mais uma decisão de plano para uma tela. Fica sob `module.financial` até o dono querer separar (DEC-68) |

## Consequências

**Positivas**
- O dono vê num lugar só se o mês deu resultado, com custo fixo e marketing, sem planilha. Completa a margem por procedimento do ADR 0030.
- Uma tabela e uma tela no `payments`, mais uma coluna em `patient_charges`. Nenhum provider, fila, cron ou módulo novo. Se a linha de marketing cobrir a conta de anúncio inteira, o `ads-sync` muda e o `marketing` ganha uma tabela (MS-54).
- Os números de `/finance` continuam todos validados no provider.
- Mais um motivo para conectar o Meta Ads e preencher a precificação.

**Negativas**
- Volta o lançamento manual que o ADR 0025 tirou: número digitado, sem validação externa, na mesma área do número validado. O que separa os dois é a procedência em cada linha.
- O dono pode ler a DRE como contábil, fiscal ou como lucro real (risco R-37).
- Regimes misturados: receita em caixa, o resto em competência.
- Mês passado muda: a linha de custo, quando o custo, o preço ou a duração muda ou o serviço sai da configuração; a despesa fixa, quando um lançamento recorrente é editado ou arquivado.
- Evitar contagem em dobro depende da clínica: receita por fora lançada duas vezes; salário de quem atende lançado como despesa fixa e também como custo por hora na precificação; agência ou anúncio lançado como despesa fixa e também vindo da Meta. A tela avisa, não impede.
- Cobertura desigual: o custo conta todo comparecimento, e a receita só o que foi cobrado pela plataforma ou lançado. A clínica que recebe no balcão e não lança vê resultado pior que o real. A tela avisa.
- O custo só cobre atendimento com presença registrada. Com registro em parte dos atendimentos, o custo sai subestimado; sem nenhum, a linha fica vazia.
- A linha de marketing, com o modelo de hoje, só tem campanha criada pela plataforma, e o mês dela é cortado no fuso da conta de anúncio.
- No mês corrente a despesa fixa entra inteira contra receita parcial: o resultado parece pior até o mês fechar.
- Duas arestas síncronas a mais saindo do `payments`.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Desenho da DRE: linhas, procedência, tabela, recorrência, arestas e quem vê e edita (ACE-31).
- [ ] Fase, projeto e plano (DEC-68); em que plano entra `module.financial` segue em DEC-50.
- [ ] Linha de marketing: gasto da conta de anúncio inteira (recomendado; muda o `ads-sync` e cria uma tabela de gasto por conta e dia no `marketing`) ou só das campanhas criadas pela plataforma, que é o que `campaign_metric_snapshots` tem hoje? Nos dois casos o snapshot precisa ser diário. Fecha no desenho do MS-54 (ACE-31).
- [ ] Cobrança confirmada à mão: aviso sem somar (recomendado) ou sublinha própria somada à receita?
- [ ] Estorno: `refunded_at` em `patient_charges` e estorno sempre do valor inteiro (recomendado), ou estorno parcial com `refunded_amount_minor`? Fecha no desenho do MS-56.
- [ ] Linha de custo com o custo, o preço e a duração de hoje: basta, ou as clínicas precisam fechar o mês?
- [ ] Lista de categorias de despesa fixa. Marketing fora do Meta Ads (agência, outros canais) fica em "serviços de terceiros" ou "outros" (recomendado), ou ganha sublinha manual na linha de marketing?
- [ ] Tarifa do Asaas e eventual taxa da plataforma (DEC-49): linha própria com o valor real, ou ficam na taxa de cartão estimada da precificação?
- [ ] Nome na tela: "DRE gerencial" com o aviso, ou "Resultado do mês", para não parecer documento contábil?
- [ ] Vários meses lado a lado na tela (desenho no MS-97).
