# 8. Scheduling engine: regras de consistência

Seção 8 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 7. Agent runtime, policies e avaliação](07-agent-runtime.md) · [9. Marketing engine: execução segura →](09-marketing-engine.md)

## 8.1 Calculadora de disponibilidade

Entrada: serviços, profissionais elegíveis, horário de trabalho, calendário externo, janelas de antecedência, duração/buffers, feriados e timezone. Saída: `VerifiedSlot` com ID opaco, `starts_at`, `ends_at`, `calendar_resource_id`, `fetched_at`, `expires_at` e versão da configuração.

Regras:

- Armazenar UTC, converter via timezone IANA, tratar offsets e mudanças de DST quando aplicáveis.
- Não expor slots antigos além do TTL (ex.: 30–60 segundos, configurável); revalidar na reserva.
- Calcular duração e buffers sem sobreposição; não presumir que ausência de evento significa agenda apta a operar se provider estiver offline.
- Aplicar política de antecedência mínima e máximo futuro por serviço.
- Cache de disponibilidade é somente sugestão; estado transacional exige leitura fresca.

## 8.2 Reserva e falha parcial

1. `appointment_intent` idempotente e barreira de exclusividade no banco: `EXCLUDE` gist em `appointments` por profissional e intervalo, sem advisory lock (ACE-03, 10/11/2026; [Modelo de dados](../../03-arquitetura/modelo-de-dados/agenda.md#appointments)).
2. Gravar `pending_provider` e *command ID* numa transação curta. O `EXCLUDE` rejeita sobreposição com outra reserva da plataforma (`SLOT_UNAVAILABLE`).
3. Fora de transação, no `worker`, revalidar no Google Calendar/adapter com leitura fresca de ocupado. Horário ocupado leva a reserva a `failed`, com `SLOT_UNAVAILABLE`; provider indisponível devolve `retryable`/exceção. A reserva provisória vem antes de qualquer chamada ao provider ([transações do turno](../../03-arquitetura/agent-runtime.md#transações-do-turno); decidido em 25/11/2026).
4. Fazer mutação com identificador de correlação persistido; evitar retry cego em timeout.
5. Consultar estado do provider por `provider_event_id` ou token de correlação.
6. Só emitir `appointment.booked` quando leitura verificável coincidir com horário e recurso.
7. Jobs periódicos reconciliam diferenças, eventos externos, perda de token de sync e pendências.

Google Calendar disponibiliza sincronização incremental com `syncToken` e exige full sync quando token expira (`410`). Um watch/webhook notifica mudanças, mas não substitui reconciliação. Fonte: documentação oficial na seção 16.

## 8.3 Segurança das mensagens de agenda

Título de evento externo deve ser neutro por padrão, ex.: `Atendimento reservado`, sem nome de procedimento sensível. Detalhes pessoais mínimos e permissões da agenda precisam ser revisados; agendar numa agenda compartilhada expõe informações a pessoas autorizadas naquele calendário.
