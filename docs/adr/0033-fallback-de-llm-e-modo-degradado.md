# 0033. Fallback de LLM e modo degradado

- **Status:** Proposta (revisão de infraestrutura de 12/11/2026; aceite em ACE-41)
- **Data:** 12/11/2026
- **Relacionadas:** [0012](0012-provider-de-llm.md) (revista em parte), [0002](0002-regiao-e-residencia-de-dados.md), [0008](0008-filas-outbox-cloud-tasks.md), PRD 7.3, NFR-08, NFR-16

## Contexto

O [ADR 0012](0012-provider-de-llm.md) escolhe um provider de LLM por eval no PROJ-1 (DEC-29, VAL-16) e manda toda troca de modelo ou provider pelo gate de promoção (eval e canary). O [agent runtime](../03-arquitetura/agent-runtime.md#budgets-e-limites) tinha um circuit breaker por provider e modelo com "fallback para modelo secundário do `model_profile`, se houver; senão resposta segura". Nada tornava esse secundário obrigatório nem dizia que ele passa pelo eval.

Cenário: o provider fica 2 h fora do ar, ou devolve 429 de quota (uma chave da plataforma para todos os tenants, copilot incluído; o endpoint regional de São Paulo pode exigir provisioned throughput). O breaker abre e não há secundário. Todo turno de toda clínica vira resposta segura e handoff `provider_error`. Quando o provider volta, as conversas continuam em `ai_mode = handoff` até a equipe devolver uma a uma, porque `handoff.auto_return_after_h` é opcional e o default é nunca. O runbook R4 mandava "trocar provider de LLM", o que exige release novo com eval e canary: horas ou dias.

O desenho falha de forma segura (nada é reservado errado, nada se perde). O problema é disponibilidade: o agente é a função central e uma queda curta do fornecedor vira um dia de atendimento manual.

## Decisão

1. **Modelo secundário obrigatório no go-live.** Todo `model_profile` do bundle usado em produção tem um primário e um secundário de provider independente (ou, no mínimo, região e quota independentes). O secundário roda no mesmo eval do PROJ-1 (VAL-16) e passa pelo mesmo critério eliminatório do JUR-13. Sem secundário aprovado, o perfil não é publicável em produção a partir do PROJ-3b.
2. **Ativação pelo breaker fora do gate.** O par primário e secundário é parte do release publicado e já passou pelo gate. Passar do primário ao secundário quando o breaker abre é automático e não é troca de modelo no sentido do [ADR 0012](0012-provider-de-llm.md) item 3. Trocar quem é o primário ou o secundário continua passando pelo gate.
3. **Breaker por instância.** O estado do breaker fica em memória em cada instância do `worker` (sem Redis, [ADR 0008](0008-filas-outbox-cloud-tasks.md)). Cada instância aprende sozinha em poucos erros. Nenhuma decisão de negócio depende de um estado global do breaker.
4. **Modo degradado antes do handoff.** Se primário e secundário falham no turno, o agente não abre handoff na hora:
   - manda uma vez por conversa a mensagem fixa `agent.persona.fallback_replies.provider_delay` ("já te respondo");
   - mantém `ai_mode = auto` e reagenda o turno com backoff (30 s, 1, 2, 4 min), no mesmo padrão da lease ocupada: responde 2xx e cria task nova com atraso, sem gastar `maxAttempts`;
   - ao passar 10 min desde a primeira mensagem pendente, abre handoff `provider_error`.
5. **Volta automática do `provider_error`.** Todo handoff `provider_error` agenda `handoff_auto_return` em 15 min, mesmo sem `handoff.auto_return_after_h`. O handler devolve a conversa ao agente (`close_reason = auto_returned`) se o ciclo segue aberto, ninguém assumiu (`assigned_user_id` nulo) e uma sonda curta ao `model_profile` responde. Senão reagenda a cada 15 min, por até 24 h. A volta é por tempo e sonda, sem estado compartilhado do breaker.
6. **Quota do copilot separada.** Copilot (e demais usos fora do turno do agente) usa chave ou projeto de quota próprio, quando o provider permitir. Um 429 do copilot não derruba o agente.

Regras de execução no [agent runtime](../03-arquitetura/agent-runtime.md#provider-de-llm-indisponível); runbook R4 e alertas em [observabilidade](../04-infra/observabilidade.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter o secundário opcional ("se houver") | Na prática o go-live sai com um provider só, e a queda dele vira handoff em massa |
| Trocar o provider na hora pelo runbook | Exige release, eval e canary; não serve como failover |
| Endpoint global do provider como fallback | Pode processar fora da região aprovada (JUR-13, [ADR 0002](0002-regiao-e-residencia-de-dados.md)) |
| Estado do breaker compartilhado no Postgres | Mais escrita por chamada de LLM e mais um ponto de falha. Por instância basta, porque a volta do handoff usa sonda |
| Gateway de terceiros com failover | Mais um subprocessador com conteúdo de paciente ([ADR 0012](0012-provider-de-llm.md)) |

## Consequências

**Positivas**
- Queda de um provider não tira o agente do ar; com os dois fora, o paciente recebe aviso e a conversa volta sozinha.
- O R4 deixa de depender de release para responder a queda de provider.

**Negativas**
- Dois adaptadores em produção desde o go-live, e o eval do PROJ-1 roda os dois.
- O secundário pode ter tom diferente (R-16). Aceito, porque ele só entra com o breaker aberto e passou no mesmo eval.
- Mais um contrato e DPA a revisar no JUR-13.

## Pontos a validar

- [ ] Secundário escolhido e aprovado no eval do PROJ-1 (VAL-16) e no JUR-13.
- [ ] Quota e throughput (RPM, TPM) do primário e do secundário no endpoint regional, com a carga do piloto e a margem do copilot (VAL-59).
- [ ] Limiares do breaker (erros para abrir, tempo para meia-abertura) e backoff do modo degradado, medidos no PROJ-1 (VAL-59).
