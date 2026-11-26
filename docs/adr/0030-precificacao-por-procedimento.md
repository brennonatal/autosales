# 0030. Precificação por procedimento

- **Status:** Proposta (desenho em ACE-30; fase e plano em DEC-67)
- **Data:** 11/11/2026
- **Relacionadas:** [0022](0022-asaas-como-provider-de-pagamentos.md), [0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md), [0031](0031-dre-gerencial.md), DEC-50, PRD seção 3

## Contexto

- Pedido do dono (11/11/2026): uma tela de precificação com o custo por procedimento (insumos, tempo do profissional, comissão, taxa de cartão, imposto), a margem atual e o preço sugerido a partir de uma margem alvo.
- O [ADR 0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md) tirou do plano o simulador financeiro da v0 e fechou a gestão financeira (F-FIN-06) no que passa pela plataforma: sem número digitado, sem comissão por profissional, sem lançamento manual. O motivo era não misturar número digitado com número validado no provider e não virar um ERP.
- O que já existe no plano e é reaproveitado:
  - preço e duração de cada serviço na configuração publicada (`services[].price_info` e `services[].duration_min`, [Configurações](../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md#serviços-e-preços-informativos-services));
  - módulo `payments` (P1, proposto no [ADR 0022](0022-asaas-como-provider-de-pagamentos.md)), rota `/finance` e entitlement `module.financial`;
  - ciclo rascunho, candidato e publicado: só o publicado tem efeito.
- Restrições que valem aqui:
  - o agente só fala preço que está em `services[].price_info`, e `modify_price` e `offer_discount` são ações proibidas em qualquer tenant (PRD 7.2);
  - efeito externo só pelo `worker`.

## Decisão

1. **Precificação é uma calculadora por serviço, separada dos números da gestão financeira.** F-FIN-09 (P1, proposta) mostra, para cada serviço da configuração publicada, o custo, a margem atual e o preço sugerido. Fica em `/finance/pricing`, sob `module.financial`, sem entitlement novo. Fase e plano em DEC-67.
2. **A clínica digita parâmetros de custo, não lançamentos.** Isso revê em parte o [ADR 0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md), que excluía número digitado e comissão. Os parâmetros servem só para este cálculo:
   - não entram em recebido, a receber, estornos nem saldo (F-FIN-06), que seguem só com cobrança validada no provider;
   - não viram contas a pagar, folha, fluxo de caixa nem pagamento de comissão;
   - a tela diz que o resultado é uma estimativa a partir do que a clínica informou.
   O resto do ADR 0025 continua valendo.
3. **Parâmetros por serviço**, na tabela operacional `service_costs` do módulo `payments`, uma linha por serviço: insumos por atendimento, custo por hora do profissional (o tempo vem de `services[].duration_min`), comissão (percentual sobre o preço ou valor fixo por atendimento), taxa de cartão, imposto e margem alvo. Dinheiro em unidade menor (`*_minor`), como no resto do [modelo de dados](../03-arquitetura/modelo-de-dados.md#convenções-deste-schema). Percentual sobre valor monetário em basis points (`*_bps`, 100 = 1%), convenção nova deste schema. Sem dado pessoal: o custo por hora é do serviço, não de uma pessoa. Colunas, tipos, defaults e `CHECK` em [Modelo de dados](../03-arquitetura/modelo-de-dados/billing.md#precificação-p1-proposta).
4. **Padrões da clínica** na tabela `pricing_defaults`, uma linha por tenant: taxa de cartão, imposto e margem alvo. Em `service_costs`, as três colunas de mesmo nome ficam nulas para herdar o padrão e preenchidas para sobrescrever. Insumos, custo por hora e comissão não têm padrão: são sempre do serviço.
5. **Não vai no release de configuração.** Custo e margem não mudam o comportamento do agente nem da agenda, então não precisam de rascunho, validação nem publicação. A gravação vale na hora e é auditada como as demais (`audit_logs`).
6. **Fórmula.** Com os percentuais em fração do preço:
   - custo direto = insumos + (duração do serviço em horas × custo por hora do profissional) + comissão fixa;
   - percentuais = comissão % + taxa de cartão % + imposto %;
   - custo total = custo direto + preço × percentuais;
   - margem atual = (preço − custo total) / preço;
   - preço sugerido = custo direto / (1 − percentuais − margem alvo), arredondado para cima no centavo.

   Se percentuais + margem alvo ≥ 100%, não há preço sugerido e a tela explica por quê. Sem margem alvo (nem no serviço, nem no padrão), a tela pede para definir uma. Com custo direto igual a 0, o serviço aparece como "sem custo informado", sem margem atual nem preço sugerido: é o caso da linha criada só para sobrescrever imposto, taxa de cartão ou margem alvo. A margem é de contribuição do procedimento: não desconta custo fixo da clínica.

   Exemplo com valores fictícios: insumos de R$ 40,00, 60 minutos a R$ 60,00 por hora, comissão de 10%, cartão de 3% e imposto de 6%. Custo direto de R$ 100,00 e percentuais de 19%. Ao preço de R$ 250,00, o custo total é R$ 147,50 e a margem atual é 41%. Com margem alvo de 50%, o preço sugerido é R$ 322,59.
7. **Preço atual e duração vêm da configuração publicada**, lidos por `clinic_config.public`. Por tipo de `price_info`:

   | `kind` | Preço usado na margem atual |
   |---|---|
   | `fixed` | `amount_minor` |
   | `from` | `amount_minor`, com a marca "a partir de" |
   | `range` | Custo total e margem nas duas pontas (`amount_minor` e `max_amount_minor`) |
   | `on_request`, `free`, ou `amount_minor` ausente ou 0 | Sem custo total nem margem atual. A tela mostra o custo direto, os percentuais e o preço sugerido |

   Buffers de antes e depois não entram no tempo. Serviço sem linha em `service_costs`, ou com custo direto igual a 0, aparece como "sem custo informado".
8. **O preço sugerido não muda preço.** A tela oferece um atalho para editar o preço do serviço no rascunho da configuração. O caminho de sempre continua: rascunho, validação e publicação, e só o publicado tem efeito.
9. **O agente não vê nada disso.** Custo, margem e preço sugerido não entram em prompt, contexto, memória nem resultado de tool, e não há tool nova. O agente segue lendo preço só de `services[].price_info` do release publicado.
10. **Cálculo síncrono e puro na `api`**, feito na leitura; o resultado não é gravado. Sem efeito externo, fila, cron nem recurso GCP novo. `payments` passa a ler `clinic_config.public` de forma síncrona; a aresta entra no grafo junto com as demais do módulo (MS-56).
11. **Quem vê e quem edita.** Só o `owner` vê e edita, na linha do que o DEC-53 recomenda para dado financeiro: é o único papel que vê `/finance` hoje (ator de F-FIN-06; [Visibilidade por papel](../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#visibilidade-por-papel)).

Requisito em [PRD seção 3](../02-requisitos/system-prd/03-requisitos-funcionais.md) (SYS-PAY-09, AT-34), feature em [Catálogo › Pagamentos e financeiro](../02-requisitos/catalogo-de-features/pagamentos-e-documentos.md#pagamentos-e-financeiro-fin) (F-FIN-09), tabelas em [Modelo de dados](../03-arquitetura/modelo-de-dados/billing.md#precificação-p1-proposta), rota em [Mapa de rotas](../03-arquitetura/ux-e-interface/mapa-de-rotas.md) e tela em [Inventário de telas](../03-arquitetura/ux-e-interface/inventario-de-telas.md), milestone MS-96 em [Planejamento › PROJ-5b](../05-planejamento/iniciativas/5-p1/proj-5b-pagamento-e-financeiro/README.md).

## Fora do escopo

- Estoque e baixa de insumo.
- Custo real por atendimento (o que foi de fato gasto em cada agendamento).
- Rateio de custo fixo da clínica (aluguel, energia, salários fixos).
- Cálculo e pagamento de comissão a profissional.
- Importação de planilha.
- Custo diferente por profissional no mesmo serviço.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Guardar os custos em `services[]` do release | Custo não muda o comportamento do agente. Exigiria publicar a cada ajuste e colocaria custo e margem no documento que o agente lê |
| Padrões da clínica como linha de `service_costs` com `service_id` nulo | Linha com metade das colunas sem sentido e unicidade por índice parcial. Uma tabela de uma linha por tenant é mais clara |
| Padrões da clínica no release (`payments.*`) | Mesmo motivo do release: não precisa de publicação, e os parâmetros ficariam em dois lugares |
| Aplicar o preço sugerido direto no serviço | Preço é fato que o agente fala. Só muda por rascunho e publicação, com revisão humana |
| Somar os custos digitados aos números de F-FIN-06 (lucro) | Mistura estimativa com dado validado no provider, o que o ADR 0025 evitou |
| Gravar margem e preço sugerido calculados | São função pura de poucos campos. Gravar criaria projeção para manter em dia |
| Entitlement novo `module.pricing` | Mais uma decisão de plano para uma tela. Fica sob `module.financial` até o dono querer separar (DEC-67) |

## Consequências

**Positivas**
- A clínica vê se cada procedimento dá margem e quanto cobrar, sem planilha.
- Nenhum provider, fila, cron ou módulo novo: duas tabelas e uma tela no `payments`.
- A regra de preço do agente não muda: preço novo só por publicação.

**Negativas**
- Volta a existir número digitado no financeiro, sem validação externa. A tela precisa deixar claro que é estimativa e que não entra nos números de `/finance`.
- A margem não é o lucro da clínica: sem rateio de custo fixo, o dono pode ler o número como lucro (risco R-36).
- A taxa de cartão vale para todo atendimento do serviço, mesmo pago em Pix ou dinheiro: a margem sai conservadora.
- Serviço com preço `on_request` ou `free` fica sem margem atual.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Desenho da precificação: tabelas, fórmula, padrões da clínica e quem vê e edita (ACE-30).
- [ ] Fase, projeto e plano (DEC-67); em que plano entra `module.financial` segue em DEC-50.
- [ ] Rateio de custo fixo da clínica por atendimento: as clínicas pedem? Hoje fora do escopo.
- [ ] Buffers do serviço entram no tempo do profissional?
- [ ] Taxa de cartão única ou média ponderada por meio de pagamento, a partir das cobranças da plataforma.
- [ ] DRE gerencial (proposta, [ADR 0031](0031-dre-gerencial.md), ACE-31): usa o custo total por atendimento desta ADR, multiplicado pelos comparecimentos do mês, como a linha de custo dos procedimentos. Os parâmetros continuam fora dos números de F-FIN-06. O custo por hora e a comissão de quem atende já estão nesse custo e não entram de novo como despesa fixa. Como `service_costs` não guarda histórico e o preço e a duração vêm do release publicado, mudar custo, preço ou duração muda a linha dos meses passados; se as clínicas precisarem fechar o mês, o histórico de custo volta a ser decidido lá.
