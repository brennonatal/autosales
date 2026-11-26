# 0022. Asaas como provider de pagamentos

- **Status:** Aceita (DEC-47, 10/11/2026, decisão "a princípio": VER-56 e JUR-23 podem reabrir; gestão financeira revista em parte por [0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md))
- **Data:** 10/11/2026
- **Relacionadas:** [0001](0001-migracao-total-para-gcp.md), [0008](0008-filas-outbox-cloud-tasks.md), [0011](0011-segredos-kms-e-secret-manager.md), [0019](0019-retencao-e-dados-sensiveis.md), [0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md), PRD seção 15 (ADR-015), DEC-45, DEC-47 a DEC-50

## Contexto

- O plano previa Stripe só para a assinatura da plataforma (clínica paga a plataforma), no PROJ-4. O estado do Stripe na v0 nunca foi confirmado (VER-22) e a conta do produto novo não existia (VER-45).
- Pagamento do paciente à clínica (depósito ou pré-pagamento de avaliação) estava em aberto e fora do P0 (PRD ADR-015, DEC-45).
- O dono quer que o agente envie link de pagamento ao paciente pelo chat, e que a plataforma tenha gestão financeira separada por plano.
- O público é clínica brasileira e paciente brasileiro: Pix e boleto são o meio esperado.
- O schema não guarda CPF nem RG (JUR-05, [ADR 0019](0019-retencao-e-dados-sensiveis.md)).

## Decisão

1. **Um provider de pagamentos: Asaas.** Substitui o Stripe em todo o plano. Não há Stripe no produto novo.
2. **Assinatura da plataforma (PROJ-4).** Assinatura recorrente no Asaas, na conta da plataforma. A clínica assina e vê faturas em `/settings/billing`, tela própria (o Asaas não tem portal do cliente equivalente ao do Stripe; a fatura abre na página hospedada do Asaas). Estados e regras de DEC-07 e DEC-32 não mudam.
3. **Pagamento do paciente (P1, PROJ-5).** Entra no escopo e fecha DEC-45.
   - O agente (tool tipada) e a equipe (pela conversa) enviam link de pagamento no WhatsApp.
   - Configurável por serviço, no release de configuração: sem cobrança, sinal obrigatório (o horário fica reservado por um prazo e só confirma com o pagamento; sem pagar, a reserva expira e o horário é liberado) ou cobrança que não bloqueia a agenda.
   - O agente só diz "pago" ou "confirmado" depois do evento do provider. Valor e condição vêm da configuração publicada, nunca do modelo.
4. **Subcontas da plataforma.** Cada clínica recebe numa subconta Asaas criada pela plataforma. O dinheiro do paciente vai para a subconta da clínica; a plataforma não guarda saldo de clínica em conta própria. Taxa da plataforma por transação (split) é decisão comercial em aberto (DEC-49).
5. **Sem CPF no nosso banco.** O paciente informa os dados de pagador na página hospedada do Asaas. A plataforma guarda só o ID da cobrança, valor, estado e o link. Se a API exigir CPF na criação da cobrança, a decisão volta (VER-56, JUR-05).
6. **Gestão financeira (P1).** A clínica vê recebimentos, a receber, estornos e saldo da subconta, por serviço e profissional, só do que passa pela plataforma, sem contas a pagar, fluxo de caixa, comissão nem lançamento manual ([0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)). Liberada por plano (entitlement); em que plano entra: DEC-50. O simulador financeiro do PROJ-4 saiu do plano (DEC-54, [0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)).
7. **Mesmas regras de integração.** Webhook no serviço `webhooks` (autentica, deduplica pelo ID do evento, grava, enfileira); toda chamada ao Asaas sai do `worker`; idempotência em todo ponto ([0008](0008-filas-outbox-cloud-tasks.md)). A chave de API da subconta é credencial do tenant, cifrada por envelope ([0011](0011-segredos-kms-e-secret-manager.md)).
8. **Validação de pagamento é do sistema, não do agente.** O `worker` valida o pagamento contra o provider (evento mais reconsulta da cobrança) e muda o estado. Quando o paciente diz que pagou ou manda comprovante, o agente de conversa só lê esse estado (tool de leitura) e responde. Comprovante (imagem ou PDF) nunca confirma pagamento: é fácil de forjar. Pagamento feito fora do link (Pix direto para a clínica) não é verificável pela plataforma: o agente avisa que a equipe vai conferir e abre item na fila de trabalho; a equipe registra a confirmação manual, auditada.
9. **Nota fiscal.** Duas notas, as duas pelo Asaas (VER-57):
   - Da clínica para o paciente (P1): NFS-e emitida pela subconta da clínica sobre a cobrança paga. Por clínica: desligada, manual ou automática ao confirmar o pagamento. A clínica é a emitente e responde pelos dados fiscais (inscrição municipal, código de serviço, alíquota); a plataforma só dispara e mostra o estado. Quem dispara é o sistema, no pagamento validado, ou a equipe pelo console; o agente de conversa não emite nota. Os dados do tomador ficam no Asaas.
   - Da plataforma para a clínica (PROJ-4): NFS-e da assinatura, emitida pela conta da plataforma a cada cobrança paga.
10. **Módulos.** A assinatura fica em `billing`. O pagamento do paciente é dinheiro da clínica, não receita da plataforma: proposta de módulo próprio `payments` no P1, com o grafo de dependências fechado no desenho do milestone (MS-56).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter Stripe para a assinatura e usar Asaas só para o paciente | Dois providers, dois webhooks, duas conciliações, para um dev só |
| Stripe em tudo (Connect para as clínicas) | Mais caro e menos natural para Pix e boleto; cadastro de conta conectada mais pesado para clínica pequena |
| Clínica conecta a própria conta Asaas (chave de API dela) | Recomendação técnica inicial: a plataforma fica fora do fluxo do dinheiro. Rejeitada pelo dono: onboarding pior e sem possibilidade de taxa por transação |
| Só registrar pagamento manual (Pix da clínica, comprovante na conversa) | Não automatiza a confirmação nem condiciona a agenda |

## Consequências

**Positivas**
- Um provider, um adapter, um webhook.
- Pix e boleto nativos para clínica e paciente.
- Subconta permite onboarding sem a clínica contratar nada à parte e abre receita por transação.
- Sinal obrigatório ataca a falta do paciente (PB-3).

**Negativas**
- A plataforma entra na cadeia de pagamento: cadastro e aprovação de subconta, suporte financeiro, estorno e contestação passam por nós (R-27, JUR-23).
- Reserva que espera pagamento é estado novo na agenda e toca as invariantes de reserva (desenho em VAL-42).
- Tela de assinatura e faturas é nossa, sem portal pronto.
- Autenticação do webhook do Asaas é por token fixo no cabeçalho, mais fraca que assinatura HMAC com timestamp: o efeito depende de deduplicação e de reconsultar o estado da cobrança na API.
- Dado financeiro do paciente passa a existir (valor pago, serviço): classe de dado e retenção a definir (JUR-23).

## Pontos a validar

- [ ] VER-56: API do Asaas (subcontas e aprovação, webhook por subconta e sua autenticação, ID de evento, página hospedada coletando os dados do pagador, assinatura com cupom e troca de plano, split, tarifas).
- [ ] VER-74: allowlist de IP por chave de API e autorização de saque e transferência por webhook no Asaas (complementa a VER-56). Se existirem, entram antes do pagamento do paciente, com IP de saída fixo no `worker` (proposta da revisão de infraestrutura de 12/11/2026, ACE-43, [integrações](../03-arquitetura/integracoes.md#asaas)).
- [ ] VER-57: emissão de NFS-e pelo Asaas (municípios cobertos, o que a subconta precisa cadastrar, custo por nota, dados do tomador, cancelamento).
- [ ] VER-45: conta Asaas da plataforma.
- [ ] VER-69: interrupção da fila de webhooks depois de falhas seguidas e descarte de eventos antigos; listagem de cobranças e assinaturas por data de alteração para a reconciliação (complemento de 12/11/2026, proposta, [integrações](../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4)).
- [ ] JUR-23: responsabilidade da plataforma com subcontas, termos, Asaas como suboperador, classe e retenção do dado financeiro do paciente.
- [ ] VAL-42: estado de reserva aguardando pagamento, expiração e corrida entre pagamento e expiração.
- [ ] DEC-48: créditos pré-pagos no lugar do excedente por conversa.
- [ ] DEC-49: taxa da plataforma por transação.
- [ ] DEC-50: em que plano entra a gestão financeira (escopo fechado pelo [0025](0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)).
