# 0023. Autentique para assinatura do termo de consentimento

- **Status:** Aceita (DEC-51, 10/11/2026; VER-58 e JUR-22 podem reabrir)
- **Data:** 10/11/2026
- **Relacionadas:** [0008](0008-filas-outbox-cloud-tasks.md), [0011](0011-segredos-kms-e-secret-manager.md), [0019](0019-retencao-e-dados-sensiveis.md), [0024](0024-documentos-do-paciente-e-prontuario.md) (renderizador de PDF compartilhado em `core`), DEC-37, DEC-51, JUR-22, F-PRV-07, MS-45

## Contexto

- O termo de consentimento do procedimento entra no produto até o PROJ-4 (DEC-37). É o contrato prévio entre a clínica e o paciente, assinado antes do atendimento. A forma de coleta estava em aberto em JUR-22.
- Um aceite por link numa página nossa, com trilha de evidência, já seria assinatura eletrônica simples (Lei 14.063/2020). O dono quer mais força de prova: documento assinado com trilha de auditoria emitida por terceiro.
- O conteúdo do termo revela o procedimento: é dado de saúde (classe SAÚDE, [modelo de dados](../03-arquitetura/modelo-de-dados.md#convenções-deste-schema); retenção pelo mecanismo da [ADR 0019](0019-retencao-e-dados-sensiveis.md)).
- O schema não guarda CPF nem RG (JUR-05).

## Decisão

1. **Provider de assinatura: Autentique**, pela API. Conta da plataforma, documento identificado por tenant. Adapter `SignatureProvider` no módulo `integrations` (`create_document`, `get_document`, `cancel_document`, `download_signed`), chamado só pelo `worker`.
2. **Escopo: só o termo clínica ↔ paciente** (F-PRV-07). Contrato da plataforma com a clínica (JUR-14, JUR-18) fica fora desta ADR.
3. **Texto do termo no release de configuração**, por serviço (`consent_terms[]`, `services[].consent_term`). O documento enviado guarda o hash do texto e o release de origem; mudar o termo não altera documento já enviado.
4. **Fluxo.**
   - `appointment.booked` de serviço com termo → task `consent-term-send` no `worker`: grava `procedure_consents` (`pending`), gera o PDF, cria o documento no Autentique com chave de idempotência derivada do ID interno e envia o link de assinatura ao paciente pelo WhatsApp (mesma elegibilidade de envio, SYS-CH-04).
   - Webhook em `POST /webhooks/autentique` → valida, deduplica, enfileira `consent-term-sync`. O `worker` reconsulta o documento na API antes de mudar o estado (`signed`, `refused`), baixa o PDF assinado com a trilha de auditoria e o guarda no GCS.
   - Remarcação mantém o termo; cancelamento do agendamento cancela o documento pendente.
5. **Assinado é fato do provider, não do agente.** O agente só lê o estado (tool de leitura) e pode reenviar o link; nunca marca como assinado. Print ou foto do termo na conversa não vale como assinatura.
6. **Termo pendente não bloqueia a agenda.** A equipe vê o estado no agendamento e recebe item na fila de trabalho na véspera se o termo não estiver assinado. Bloqueio automático fica para quando uma clínica pedir.
7. **Sem CPF no nosso banco.** Signatário identificado por nome e telefone. Se o Autentique exigir CPF para a validade que a clínica quer, a coleta é na tela do Autentique (VER-58, JUR-05).
8. **Módulo.** Tabela `procedure_consents` em `policy`, dono do consentimento. A task do `worker` compõe `scheduling`, `clinic_config`, `policy`, `integrations` e `channels` no entrypoint; o grafo síncrono não muda.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Aceite próprio por link, evidência no Postgres | Sem provider novo e sem custo por documento, mas prova mais fraca e sem PDF de auditoria de terceiro. Preterido pelo dono |
| Clicksign, ZapSign, DocuSign | Não avaliados a fundo. Autentique escolhido pelo dono; o adapter permite trocar |
| Clínica conecta a própria conta Autentique | Onboarding pior e credencial por tenant para um documento de rotina |
| Termo em papel, foto anexada pela equipe | Não automatiza o envio nem o estado |

## Consequências

**Positivas**
- Documento assinado com trilha de auditoria de terceiro, ligado ao agendamento.
- Envio e acompanhamento automáticos, sem a equipe correr atrás do paciente.

**Negativas**
- Mais um provider: webhook, adapter, segredo, conta e custo por documento (VER-58; entra no preço dos planos, DEC-19).
- Autentique vira suboperador com dado de saúde (JUR-22, DPA).
- PDF assinado é dado SAÚDE no GCS, com retenção a fixar (JUR-22, JUR-12).

## Pontos a validar

- [ ] VER-58: API do Autentique (criação de documento por API, link de assinatura sem e-mail do signatário, envio pelo nosso WhatsApp, webhook e sua autenticação, ID de evento para dedup, download do PDF assinado, cancelamento, CPF obrigatório ou não, limites, custo por documento, residência dos dados).
- [ ] JUR-22: base legal, classe de dado, retenção do termo e do PDF assinado, Autentique como suboperador.
- [ ] VER-69: se o Autentique pausa ou descarta webhooks depois de falhas, e como listar documentos pendentes para a reconciliação (complemento de 12/11/2026, proposta, [integrações](../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4)).
