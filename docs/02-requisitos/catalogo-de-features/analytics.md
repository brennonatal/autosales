# Analytics (ANL)

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

Números para decidir. Toda projeção mostra a hora da última atualização. Resolve PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ANL-01 | Hoje | Ao entrar: agenda de hoje separada por estado da reserva e por confirmação de presença, itens da fila de trabalho e estado do agente e das conexões | Dono, Equipe, Leitura | P0 técnico | PRD 1.2 | Sim |
| F-ANL-02 | Funil | Ver conversão do primeiro contato ao comparecimento por período, com a hora da última atualização. É projeção com frescor (PRD 3.9), sem tempo real: a tela refaz a consulta ao abrir e ao voltar o foco da aba ([Frontend](../../03-arquitetura/frontend.md#inbox-em-tempo-real-sse)) | Dono, Leitura | P0 técnico | SYS-AUT-03 | Sim |
| F-ANL-03 | Agendamentos | Ver agendamentos por dia, dia da semana, profissional e lista recente, por período. Fase (DEC-46): o piloto opera pela agenda e pelo painel Hoje; o relatório não é preciso para operar | Dono, Leitura | P0 lançamento | SYS-AUT-03, SYS-ANL-01 | Sim |
| F-ANL-04 | Desempenho da equipe | Ver por atendente as conversas assumidas e quantas viraram agendamento e comparecimento, a partir do histórico de handoff. Fase (DEC-46): não é preciso para o piloto operar | Dono | P0 lançamento | SYS-ANL-01 | Sim |
| F-ANL-05 | Origem e marcos | Ver por origem e por semana quantos leads foram qualificados, agendados, compareceram ou eram não-pacientes, sem SQL manual | Dono, Leitura | P0 técnico | SYS-MKT-03, SYS-AUT-03, SYS-ANL-02 | Sim |
| F-ANL-06 | Custo de mensagens | Ver custo de envio por período e por template, calculado por mensagem a partir da categoria e da cobrança informadas pela Meta no status (objeto `pricing`) e da tabela de preço vigente, conciliado com a pricing analytics da WABA. Estimativa antes de enviar | Dono, Operação | P0 lançamento | SYS-CH-10, NFR-12 | Sim |
| F-ANL-08 | Gestão Financeira (simulador) | Simular receita e lucro com parâmetros digitados, como na v0. Fora do escopo (DEC-54, 10/11/2026, [ADR 0025](../../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)): a gestão financeira é só [F-FIN-06](pagamentos-e-documentos.md#pagamentos-e-financeiro-fin), com dado real. A precificação por procedimento ([F-FIN-09](pagamentos-e-documentos.md#pagamentos-e-financeiro-fin), proposta) não traz o simulador de volta: calcula custo e margem por serviço e não simula receita. A DRE gerencial ([F-FIN-10](pagamentos-e-documentos.md#pagamentos-e-financeiro-fin), proposta) também não: mostra o resultado de mês que já aconteceu, com receita recebida, lançamentos e gasto sincronizado, sem projeção | Dono | Fora (DEC-54) | SYS-ANL-03 | Sim |
| F-ANL-07 | Alertas de indicador | Definir meta (ex.: taxa de confirmação) e receber alerta quando o número sair da meta. Botão de teste | Dono | P0 lançamento (DEC-46) | SYS-AUT-05 | Sim |
