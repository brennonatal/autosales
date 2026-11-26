# 0025. Gestão financeira só com o que passa pela plataforma

- **Status:** Aceita (DEC-54 e parte do DEC-50, 10/11/2026)
- **Data:** 10/11/2026
- **Relacionadas:** [0020](0020-plataforma-do-zero-com-piso-de-features.md), [0022](0022-asaas-como-provider-de-pagamentos.md), [0030](0030-precificacao-por-procedimento.md), [0031](0031-dre-gerencial.md), DEC-23, DEC-50, DEC-54

## Contexto

- Na v0, a tela "Gestão Financeira" é um simulador de receita e lucro com parâmetros digitados; a própria tela avisa que não usa dados reais (`gestao-financeira.tsx`, glow-hub-frontend; [funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md), [dívidas](../01-estado-atual/dividas-e-riscos.md) F4).
- O DEC-23 levou esse simulador para o P0 lançamento (F-ANL-08, item 9 do [ADR 0020](0020-plataforma-do-zero-com-piso-de-features.md)).
- O [ADR 0022](0022-asaas-como-provider-de-pagamentos.md) criou a gestão financeira com dado real no P1 (F-FIN-06), a partir da subconta Asaas da clínica, e deixou em aberto no DEC-50 o que entra além dos recebimentos, a receber, estornos e saldo.
- O plano ficaria com duas telas financeiras, uma delas sem dado real, e o simulador ocuparia tempo do PROJ-4 sem ajudar a clínica a operar.

## Decisão

1. **Sem simulador financeiro.** F-ANL-08 e SYS-ANL-03 saem do plano; os IDs ficam como `Fora` no catálogo e `Retirado` no PRD (DEC-54). Isso revê em parte o item 9 do [ADR 0020](0020-plataforma-do-zero-com-piso-de-features.md) e o DEC-23; a pesquisa NPS não muda.
2. **A gestão financeira registra só o que passa pela plataforma.** F-FIN-06 (P1) mostra recebido, a receber e estornos das cobranças criadas pela plataforma, por período, serviço e profissional, e o saldo da subconta. Não há contas a pagar, fluxo de caixa, comissão por profissional, conciliação bancária nem lançamento manual.
3. **Pagamento fora do link não entra nos números.** A confirmação manual de pagamento feito fora do link (SYS-PAY-07) libera a reserva, mas fica fora dos números da tela. A cobrança fica `paid` com `confirmation_source = manual` ([modelo de dados](../03-arquitetura/modelo-de-dados.md)) e aparece marcada como confirmação manual em Cobranças (F-FIN-05).
4. **A plataforma incentiva o uso.** A tela diz que mostra só o que passou pela plataforma e convida a configurar a cobrança por serviço (F-FIN-02), com atalho. Como destacar os serviços sem cobrança fica para o desenho da tela (MS-57).
5. **Lançamento manual fica para depois.** Pode entrar se for preciso, com nova decisão.
6. **Em que plano entram** `module.financial` e `module.invoicing`: segue em DEC-50.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter o simulador da v0 no PROJ-4 | Tela sem dado real, custo no PROJ-4 e confusão com `/finance` |
| Lançamento manual já no P1 | Números digitados não são validados contra o provider, e o módulo vira um ERP. Pode entrar depois, se for preciso |
| Contas a pagar, fluxo de caixa e comissão | Fora do foco do produto (agendamento e atendimento). Ficam com a ferramenta que a clínica já usa |

## Consequências

**Positivas**
- PROJ-4 menor.
- Todo número da tela vem de cobrança criada pela plataforma e de estado validado no provider.
- A clínica tem motivo para cobrar pela plataforma, o que reforça o sinal contra a falta (PB-3).

**Negativas**
- Clínica que recebe a maior parte no balcão vê uma visão parcial e precisa de outra ferramenta para o caixa completo.
- O valor do módulo depende de quanto a clínica adota a cobrança pelo chat.

## Pontos a validar

- [ ] DEC-50: em que plano entram a gestão financeira e a nota fiscal.
- [ ] Precificação por procedimento (proposta, [ADR 0030](0030-precificacao-por-procedimento.md), ACE-30): a clínica digita parâmetros de custo, comissão entre eles, só para calcular margem e preço sugerido. Se aceita, revê em parte os itens 2 e 5 desta ADR; os números de F-FIN-06 não mudam.
- [ ] DRE gerencial (proposta, [ADR 0031](0031-dre-gerencial.md), ACE-31): passa a existir lançamento manual de receita recebida por fora e de despesa fixa, só para a DRE, que é uma visão separada. Se aceita, revê em parte os itens 2 e 5 desta ADR. Os números de F-FIN-06 não mudam, o item 3 continua valendo (cobrança confirmada à mão não é somada) e contas a pagar, fluxo de caixa e conciliação bancária seguem fora.
