# Pagamentos e documentos

O que acontece em volta do atendimento: o paciente paga a clínica pelo chat e recebe os documentos do procedimento.

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

## Pagamentos e financeiro (FIN)

O paciente paga a clínica pelo chat e a clínica acompanha o dinheiro. Resolve PB-3 (o sinal reduz a falta). Decisão em [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md) (DEC-45, DEC-47, 10/11/2026). Não confundir com [Conta e cobrança](conta-equipe-e-onboarding.md#conta-e-cobrança-cob), que é a clínica pagando a plataforma.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-FIN-01 | Conta de recebimento | Ativar o recebimento: a plataforma cria a subconta Asaas da clínica a partir dos dados cadastrais. Ver o estado da aprovação e o que falta | Dono, Operação | P1 | SYS-PAY-01 | Novo |
| F-FIN-02 | Cobrança por serviço | Definir por serviço: sem cobrança, sinal obrigatório (valor e prazo para pagar) ou cobrança que não bloqueia a agenda. Vale só depois de publicado | Dono, Operação | P1 | SYS-PAY-02 | Novo |
| F-FIN-03 | Link de pagamento pelo chat | O agente envia o link de pagamento na conversa, com o valor da configuração publicada. A equipe também envia pela conversa. Pix, boleto ou cartão na página do Asaas; a plataforma não guarda CPF nem cartão | Paciente, Sistema, Dono, Equipe | P1 | SYS-PAY-03 | Novo |
| F-FIN-04 | Reserva condicionada ao sinal | Com sinal obrigatório, o horário fica reservado pelo prazo e o paciente só ouve "confirmado" depois do pagamento. Sem pagar, a reserva expira, o horário é liberado e o paciente é avisado. Pagamento que chega depois da expiração vira item da fila de trabalho | Paciente, Sistema | P1 | SYS-PAY-04 | Novo |
| F-FIN-05 | Cobranças | Ver cobranças por contato e agendamento com estado (pendente, paga, expirada, estornada); paga por confirmação manual (fora do link) aparece marcada e não entra nos números de F-FIN-06 ([ADR 0025](../../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)). Também reenviar o link, cancelar e estornar | Dono, Equipe | P1 | SYS-PAY-05 | Novo |
| F-FIN-06 | Gestão financeira | Ver recebido, a receber, estornos e saldo da subconta, por período, serviço e profissional. Só o que passa pela plataforma: pagamento fora do link, mesmo confirmado à mão, fica fora dos números. A tela diz isso e convida a configurar a cobrança por serviço (F-FIN-02), com atalho. Sem contas a pagar, fluxo de caixa, comissão nem lançamento manual ([ADR 0025](../../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)). Liberada por plano (`module.financial`; em que plano: DEC-50) | Dono | P1 | SYS-PAY-06 | Novo |
| F-FIN-07 | Validação de pagamento | O sistema valida cada pagamento contra o Asaas (evento do provider mais reconsulta da cobrança) e só então muda o estado da cobrança e da reserva. O agente de conversa não valida nada: quando o paciente diz que pagou ou manda comprovante, ele só lê esse estado e responde. Comprovante não confirma pagamento. Pagamento feito fora do link vira item da fila de trabalho; a equipe confere e registra a confirmação manual, auditada | Sistema, Dono, Equipe | P1 | SYS-PAY-07 | Novo |
| F-FIN-08 | Nota fiscal ao paciente | Emitir NFS-e da cobrança paga pela subconta da clínica: desligada, manual ou automática ao confirmar o pagamento. Quem emite é o sistema (no pagamento validado) ou a equipe pelo console; o agente de conversa não emite nota nem tem tool para isso. Ver estado, baixar, reenviar ao paciente e cancelar. A clínica é a emitente e cadastra os dados fiscais. Depende de VER-57 e JUR-23 | Dono, Equipe, Sistema | P1 | SYS-PAY-08 | Novo |

## Documentos e prontuário (DOC)

A clínica escreve modelos de documento, o sistema gera o PDF e envia ao paciente pelo chat, e o agente responde dúvidas com o que já foi enviado. Resolve PB-9. Decisão em [ADR 0024](../../adr/0024-documentos-do-paciente-e-prontuario.md) (DEC-52, DEC-38, 10/11/2026). No M4 o documento só preenche variáveis; no P1 entra a evolução clínica e o rascunho redigido por IA, sempre aprovado por quem atendeu. Anamnese estruturada segue fora.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-DOC-01 | Modelos de documento | Escrever modelos (ex.: orientações de pós-procedimento) com variáveis de uma lista fechada (nome do paciente, serviço, data, profissional, clínica) e ligar um modelo a cada serviço, com o atraso de envio. Vale depois de publicado; editar não muda documento já gerado | Dono | P0 lançamento (DEC-52) | SYS-DOC-01 | Novo |
| F-DOC-02 | Envio após o atendimento | Quando o agendamento vira "compareceu", o sistema gera o PDF do modelo do serviço e envia ao paciente pelo WhatsApp no atraso configurado. Com a janela fechada, vai por template com documento (VER-59). Envio bloqueado vira item na fila de trabalho | Paciente, Sistema | P0 lançamento (DEC-52; depende de JUR-25) | SYS-DOC-02 | Novo |
| F-DOC-03 | Documentos do paciente | Ver no contato e no agendamento os documentos gerados e o estado de cada um (agendado, enviado, bloqueado, cancelado), baixar o PDF e reenviar | Dono, Equipe | P0 lançamento (DEC-52) | SYS-DOC-03 | Novo |
| F-DOC-04 | Agente consulta documentos enviados | O agente responde dúvidas do paciente com base nos documentos já enviados a ele. Rascunho e prontuário não chegam ao agente. O que o documento não cobre, ou pede julgamento clínico, vira handoff | Paciente, Sistema | P0 lançamento (DEC-52) | SYS-DOC-04 | Novo |
| F-DOC-05 | Evolução clínica (prontuário) | Quem atendeu registra a evolução do atendimento na tela do agendamento, durante ou depois da consulta. Assinada não muda; correção por adendo. Leem os profissionais vinculados e o dono | Dono, Equipe (profissional vinculado) | P1 (DEC-38; depende de JUR-24) | SYS-DOC-05 | Novo |
| F-DOC-06 | Documento redigido por IA | Modelo do tipo "gerado": a IA redige o documento a partir do modelo e da evolução; quem atendeu revisa, edita e aprova. Sem aprovação, nada é enviado | Dono, Equipe (profissional vinculado), Sistema | P1 (DEC-52; depende de JUR-24) | SYS-DOC-06 | Novo |
