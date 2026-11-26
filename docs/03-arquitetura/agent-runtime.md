# Agent runtime

Como o agente de atendimento roda na plataforma `autosales`: um runtime único para todos os tenants, que lê só configuração publicada e muta estado só por tools tipadas. Implementa o pipeline do PRD 7.1 com os requisitos do agente do [PRD 3.3](../02-requisitos/system-prd/03-requisitos-funcionais.md#33-ai-sales-agent) (SYS-AI-01 a SYS-AI-15) e as features F-IAG do [catálogo](../02-requisitos/catalogo-de-features/agente-de-ia.md#agente-de-ia-iag). Vive no módulo `conversations` ([backend](backend-e-modulos.md)). Tabelas em [Modelo de dados, Agente](modelo-de-dados/agente.md).

Desenhado do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Persona, policy e conhecimento vêm do [modelo de configuração](configuracoes.md). Os workflows n8n e prompts da v0 não são portados: servem como referência de capacidade e como fonte de lições ([Operação e lições](../01-estado-atual/operacao-e-licoes.md)). Prompts e regras comerciais das clínicas ficam no repositório privado glow-hub-docs e não são copiados para cá.

## Pipeline

```mermaid
flowchart TB
  A[1. Inbound verificado<br/>webhooks] --> B[2. Persistir e deduplicar<br/>inbound-process]
  B --> C[3. Debounce<br/>task agendada por conversa]
  C --> D[4. Pré-checagens<br/>kill switch, ai_mode, handoff, anti-loop]
  D --> E[5. Preparar mídia<br/>transcrição, descrição]
  E --> F[6. Router determinístico + classificação]
  F --> G[7. Carregar contexto mínimo<br/>estado, últimas mensagens, EffectiveConfig]
  G --> H[8. LLM: plano estruturado<br/>tool proposals]
  H --> I{9. PolicyDecisionService}
  I -->|negado| J[auditoria + resposta segura ou handoff]
  I -->|autorizado| K[10. Tool executor<br/>casos de uso dos módulos]
  K --> H
  H -->|sem mais tools| L[11. Compor resposta<br/>a partir de resultados verificados]
  L --> M[12. Validador de saída]
  M --> N[13. Estado + mensagens de saída + outbox<br/>transação final curta]
  N --> O[14. Elegibilidade de canal + envio<br/>task message-send]
```

| Etapa | Responsável | Observação |
|---|---|---|
| 1 | `webhooks` | Verifica, deduplica, grava evento bruto, enfileira. Ver [visão geral](visao-geral.md#fluxo-de-uma-mensagem-do-whatsapp-até-a-resposta) |
| 2 | `worker`, task `inbound-process` | Contato (e a oportunidade aberta, se o contato não tem uma), conversa, janela, origem, mensagem, NOTIFY. Agenda `agent-turn` e, com mídia, `media-prepare` |
| 3 | Cloud Tasks | Task com `schedule_time`, uma por inbound ([Debounce](#debounce-de-mensagens)) |
| 4 | `worker`, código | Nenhuma chamada de LLM com kill switch, `ai_mode <> auto`, handoff aberto ou anti-loop. Opt-out não bloqueia o turno: bloqueia só automações e outbound iniciado pela empresa. Inbound novo de quem fez opt-out reabre a conversa (`suspended_opt_out` → `open`) e é respondido como `service`. O pedido de opt-out em si é regra do router (etapa 6) |
| 5 | `worker`, task `media-prepare` (fila `media`) | Roda em paralelo ao debounce. O turno só espera ([Mídia](#mídia)). Resultado gravado em `message_contents`; não se repete em retry |
| 6 | Código + LLM barato | Opt-out, pedido de humano, conteúdo clínico e urgência são regra do router, não decisão do modelo. Reação não abre turno (F-IAG-03) |
| 7 | `conversations` | Contexto pequeno e com proveniência ([Memória curta](#memória-curta-estruturada)) |
| 8-10 | Loop limitado por budget | Teto de tool calls: `agent.policy.max_tool_calls_per_turn` |
| 11-12 | Código + LLM | Resposta nunca afirma estado que o resultado da tool não confirma ([Composição](#composição-da-resposta)) |
| 13 | `conversations` | Estado, mensagens de saída com `block_index`, outbox, `phase = done`, libera lease. Efeitos das tools já foram commitados nas fases delas. Turno reprocessado não duplica efeito ([Retry de turno](#retry-de-turno)) |
| 14 | `channels` | Checagem no instante do envio (invariante 8). Com nota de voz, o render (TTS) roda aqui, depois do validador ([Voz](#voz), proposta) |

Router, planner, policy, executor e composer são **fases de um runtime só** (PRD 7.1). Não há múltiplos agentes no P0. Na ligação (proposta), o mesmo runtime roda por fala, chamado pelo serviço `voice` ([Ligações](#ligações)).

## Debounce de mensagens

Requisito (F-IAG-03, lição L3): o paciente que manda várias mensagens seguidas recebe uma resposta ao conjunto, e a espera tem teto.

1. Cada inbound processado cria uma task `agent-turn` com `schedule_time = min(agora + inbound_debounce_s, primeira pendente + debounce_max_wait_s)`. `dedup_key = agent-turn:{conversation_id}:{message_id}`; o nome da task é o hash de `dedup_key`:`enqueue_generation` ([backend](backend-e-modulos.md#outbox-e-filas)).
2. Quando a task roda, o worker confere se `message_id` ainda é o último inbound não processado. Se não for, encerra sem fazer nada: a task da mensagem mais nova assume. O teto do passo 1 impede que uma rajada longa adie o turno sem limite. Confere também se há `inbound_events` de mensagem do mesmo remetente e da mesma conta ainda `received` (o `inbound-process` da mensagem anterior em retry; busca pelo índice de `status` e filtro do remetente no `payload`, sem coluna nova): se houver, reagenda a própria task para daqui a alguns segundos, até o teto `debounce_max_wait_s`, para não responder à mensagem nova antes de a anterior entrar (proposta da revisão de infraestrutura de 12/11/2026, ACE-35). "Último" e "em ordem" seguem `occurred_at` do provider, não a ordem de gravação. O `timestamp` da Meta tem resolução de segundos: no empate, desempata a ordem de gravação (`messages.id`, UUIDv7), para a regra ser determinística (proposta, ACE-35). O eval de "mensagens em rajada" inclui mensagens no mesmo segundo.
3. O worker toma a **lease** da conversa numa transação própria e curta, com o tenant fixado:
   ```sql
   UPDATE conversations
      SET turn_lease_until = now() + interval '60 seconds', turn_lease_owner = :task
    WHERE tenant_id = :tenant_id AND id = :id
      AND (turn_lease_until IS NULL OR turn_lease_until < now());
   ```
   Zero linhas afetadas: outro turno está em andamento. A task cria uma task nova para daqui a alguns segundos (mesma conversa, chave com número de tentativa) e responde 2xx. Não espera lock, não segura conexão nem slot de concorrência do worker.
4. O turno consome **todas** as mensagens pendentes da conversa, em ordem, e grava `messages.turn_id` nelas.
5. A lease dura mais que a chamada externa mais longa e é renovada antes de cada chamada externa (LLM, provider de agenda, mídia). A transação final libera a lease (`turn_lease_until = NULL`). Se o worker cair, a lease expira sozinha. Regras da lease ([abaixo](#lease-com-dono-e-teto-do-turno)).
6. Mensagem que chega durante um turno gera a própria task, que encontra a lease ocupada e se reagenda. Nada é perdido; no pior caso há duas respostas em sequência.
7. `agent.policy.inbound_debounce_s` e `agent.policy.debounce_max_wait_s` são chaves do release ([Configurações](configuracoes/catalogo-agente.md#policy-do-agente-agentpolicy)), não constantes de código. Tenant novo usa o default do schema.

A dedup permanente do turno é `agent_turns.trigger_key` (único por tenant), nunca o nome da task, que o Cloud Tasks só recusa por um período curto.

### Lease com dono e teto do turno

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-35). Sem dono conferido, um turno lento cuja lease expirou continuaria gravando e, ao terminar, liberaria a lease de outro turno da mesma conversa. Sem teto, o Cloud Tasks reentrega no `dispatch_deadline` enquanto a requisição original segue viva no `worker`.

- **Dono conferido em toda escrita.** Renovação, gravação de fase, transação (a) da tool com efeito e liberação levam `AND turn_lease_owner = :task`. Zero linhas afetadas: o turno perdeu a lease e para ali, sem chamar provider nem gravar mensagem de saída. Efeito já commitado fica como está; as chaves de intent e o [retry de turno](#retry-de-turno) seguem valendo.
- **Renovação antes de cada chamada externa**, não só entre fases. Cada chamada de LLM e de provider tem timeout abaixo de 45 s, para caber na lease de 60 s com folga.
- **Teto duro do turno: 120 s**, constante da plataforma. Ao estourar: resposta segura e handoff, como os demais [budgets](#budgets-e-limites). O teto fica abaixo do `dispatch_deadline` de `agent-turns` (300 s, [topologia](../04-infra/gcp-topologia.md#cloud-tasks)), então o handler termina antes de o Cloud Tasks considerar a task falha.
- **Assumir interrompe o turno.** A transação que tira a conversa de `auto` (assumir, pausar) também limpa `turn_lease_owner` e `turn_lease_until`. O turno em andamento falha na próxima escrita com dono e para. A transação (a) da tool com efeito relê ainda `ai_mode` e o kill switch: fora de `auto`, não grava intent nem chama o Google. O turno interrompido fecha com `outcome = handed_off` e sem mensagem de saída. Se já tinha efeito commitado, o cartão de handoff lista essas ações (lidas de `tool_calls` do turno), porque o paciente não recebeu a confirmação ([fluxo 2](ux-e-interface/fluxos-criticos.md#2-atendimento-com-handoff-e-devolução-ao-agente)).

### Limite de turnos simultâneos por clínica

Decidido em DEC-61 (11/11/2026). Atende o "limite por tenant" do NFR-10: uma clínica em rajada atrasa só a si mesma, não as outras.

- Na transação da lease (passo 3), antes do `UPDATE`, o worker conta as leases vigentes do tenant (`turn_lease_until > now()`). A contagem é serializada por tenant: a transação toma antes `pg_advisory_xact_lock(hashtextextended(tenant_id::text, 0))`, senão dois workers em READ COMMITTED contariam N-1 ao mesmo tempo e passariam do limite. A transação final que acorda o próximo turno estacionado e o `claim_waiting_turns` tomam o mesmo lock (proposta, ACE-34). Se a contagem já está em `limit.concurrent_agent_turns`, o turno **estaciona**: a task grava `conversations.turn_waiting_since = now()` (se ainda nulo) e responde 2xx sem criar task nova. Não segura conexão nem slot do worker.
- **Acordar por evento, sem polling** (proposta da revisão de infraestrutura de 12/11/2026, ACE-34). Reagendar a cada poucos segundos gastaria o rate de dispatch da fila `agent-turns`, que é um só para todas as clínicas: centenas de turnos estacionados de uma clínica em rajada passariam na frente do turno novo de outra. Por isso:
  - a transação final de cada turno (a que libera a lease) pega a conversa do mesmo tenant com `turn_waiting_since` mais antigo (`FOR UPDATE SKIP LOCKED`), limpa a coluna e grava na outbox a `agent-turn` dela, na mesma transação. A task acordada tem `dedup_key` própria (`agent-turn:{conversation_id}:wake:{turn_waiting_since}`) e leva a última mensagem pendente no momento de acordar, para passar no passo 2. A fila do tenant anda em ordem de chegada aproximada, um turno novo por turno terminado: turno acordado que perde a vaga estaciona de novo, no fim;
  - tomar a lease limpa `turn_waiting_since`. Mensagem nova de conversa estacionada gera a própria task, que estaciona de novo sem perder o lugar;
  - lease que expira sem transação final (worker caiu) não acorda ninguém. A rede de segurança é o `outbox-sweep`: a cada minuto, acorda as conversas estacionadas há mais de 60 s em tenant abaixo do limite (`claim_waiting_turns`, [dados](dados-e-tenancy.md#operações-cross-tenant)).
- Todo reagendamento de turno (lease ocupada, mídia pendente, modo degradado, turno acordado) é uma linha nova da outbox, gravada na mesma transação que encerra a tentativa. Assim a detecção de task perdida do `outbox-sweep` também cobre a task reagendada ([backend](backend-e-modulos.md#outbox-e-filas)).
- O limite é um entitlement do plano, com exceção por clínica em `entitlement_overrides` ([Configurações](configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)). No início é proteção interna: mesmo valor em todos os planos (proposta 5). Diferenciar por plano fica para depois do teste de carga (VAL-48).
- O turno nunca é descartado: ele espera. A espera aparece em `agent_turn_throttled_total` e `agent_turn_throttle_wait_ms`, com alerta por tenant ([Observabilidade](../04-infra/observabilidade.md#alertas)); o alerta de agente silencioso (NFR-16) segue valendo. O teste de carga mede também o p95 do NFR-03 das outras clínicas enquanto uma está em rajada (VAL-54).
- O limite é aproximado: duas tasks que contam no mesmo instante podem passar juntas. Aceito, porque é proteção e não cota faturada.
- Lease de ligação (`kind = call`, proposta) não entra na conta: ligação tem `limit.concurrent_calls`. Copilot e Simulador não tomam lease de conversa.
- Sem fila nem `worker` dedicado por plano ou por clínica, e sem limite por taxa. A divisão por fila continua possível por configuração ([topologia](../04-infra/gcp-topologia.md#cloud-run-serviços)).

## Transações do turno

O turno não tem transação aberta durante chamada externa (LLM, transcrição, Google). Cada fase é uma transação curta:

| Fase | Transação | Fora de transação |
|---|---|---|
| Lease e leitura | Toma a lease; cria ou lê `agent_turns`; carrega `agent_memory`, mensagens e `EffectiveConfig` | |
| Planejamento | | Chamadas ao LLM |
| Tool com efeito externo (PRD 8.2) | (a) uma transação que renova a lease com dono, relê `ai_mode` e kill switch ([lease](#lease-com-dono-e-teto-do-turno), proposta) e grava `appointment_intents` em `pending`, a linha em `tool_calls` e a reserva provisória em `appointments`: `book` cria a linha em `pending_provider`; `reschedule` move a linha para o novo horário em `reschedule_pending` (o horário antigo fica no intent); `cancel` passa a `cancel_pending`. Daqui em diante o `EXCLUDE` de `appointments` segura o horário. (c) commit do resultado: intent `succeeded`, `failed` ou `needs_reconciliation`; a reserva vai a `confirmed`, `failed`, `cancelled`, volta ao horário antigo ou fica em `needs_reconciliation` | (b) chamada ao provider de agenda |
| Tool só de banco | Uma transação curta pelo caso de uso do módulo | |
| Final | Depois da composição e do validador: estado, mensagens de saída (`block_index`), outbox, `agent_turns.phase = done`, libera lease | |

Com o intent `pending` commitado antes da chamada, um timeout do provider vira `needs_reconciliation` em vez de efeito perdido. Agente e console disputam o horário no `EXCLUDE`, antes de qualquer chamada ao Google: quem chega depois recebe `SLOT_UNAVAILABLE`.

## Retry de turno

O Cloud Tasks entrega pelo menos uma vez e reentrega após timeout, crash ou 5xx. Num retry o LLM devolveria outro plano. Para não gerar segunda reserva nem segunda resposta:

- `agent_turns.trigger_key` é derivado da task e tem chave única por tenant; `id` é UUIDv7. O retry encontra o mesmo turno.
- `agent_turns.phase` ([`turn_phase`](modelo-de-dados/estados-e-enums.md#agente)) e `tool_calls` por `(turn_id, seq)` com argumentos e resultado ficam gravados.
- Retry com `phase = planning` e nenhuma tool com efeito: replaneja do zero (não houve efeito).
- Retry com efeito commitado ou mensagens de saída já gravadas: **não replaneja**. Retoma a composição a partir dos resultados persistidos, ou encerra se a fase final já ocorreu.
- A chave do intent é determinística por ação ([`appointment_intents`](modelo-de-dados/agenda.md#appointment_intents)): `book:{contact_id}:{verified_slot_id}`, `reschedule:{appointment_id}:{version}:{verified_slot_id}`, `cancel:{appointment_id}:{version}`.
- A linha de `tool_calls` é commitada junto com o intent (fase (a)). Um retry depois disso vê o efeito e não replaneja, então não escolhe outro slot.
- Um índice parcial admite um só `book` não resolvido (`pending`, `needs_reconciliation`) por contato e serviço, o que barra uma segunda reserva concorrente em outro slot. Agendamento futuro do mesmo serviço já existente: a tool devolve o existente e o agente oferece remarcar (aceito em ACE-16, 10/11/2026).

## Mídia

Requisito (F-IAG-02): o agente responde ao conteúdo de áudio, imagem e PDF; vídeo e tipos sem suporte têm resposta definida.

| Tipo (`message_content_type`) | Tratamento |
|---|---|
| `audio` | Task `media-prepare`: baixa da Graph API para o Cloud Storage (`media_objects`), transcreve via `LLMProvider.transcribe`, grava `message_contents.transcript` |
| `image` | Idem com `describe_image`, em `message_contents.media_description`. A descrição é dado não confiável, nunca instrução |
| `document` (PDF) | Extração de texto quando houver, em `media_description`; senão marcador "documento recebido" |
| `video` | Sem análise. Resposta `agent.persona.fallback_replies.video` |
| `reaction` | Não abre turno (F-IAG-03) |
| `sticker`, `unsupported` e demais | Marcador no contexto; resposta `agent.persona.fallback_replies.unsupported_media` quando a mensagem é só isso |

Fluxo único: o `inbound-process` cria a task `media-prepare` (fila `media`, separada do `inbound` para que transcrições lentas não atrasem a entrada de outras clínicas; [topologia](../04-infra/gcp-topologia.md#cloud-tasks)) junto com a `agent-turn`. Se o turno começar com mídia ainda não preparada (mensagem com mídia ainda sem `media_object_id`, ou `media_objects.processing_state = pending`; decidido em 25/11/2026), ele se reagenda por alguns segundos, até 3 vezes. Depois disso segue com o marcador "mídia não processada". Mídia fica em `tenants/{tenant_id}/media/` com retenção própria ([dados](dados-e-tenancy.md#retenção)).

Saída em áudio do agente: [Voz](#voz). Ligação: mensagem `call`, ver [Ligações](#ligações) (proposta).

## Memória curta estruturada

| Fonte | Conteúdo | Limite |
|---|---|---|
| `messages` + `message_contents` | Últimas mensagens da conversa (texto, transcrição, descrição) | `agent.policy.context_messages` |
| `agent_memory` | JSON validado por Pydantic: etapa, nome informado, serviço de interesse, slots ofertados (IDs de `verified_slots` + expiração), intent pendente, resumo rolante | Cada campo tem `source` (`contact_stated`, `tool_result`, `staff`) e `expires_at` quando aplicável |
| `EffectiveConfig` | `clinic`, `locations[]`, `services[]` (com `price_info`), `knowledge` vigente, `scheduling` | Só o release resolvido no início do turno |
| CRM | `opportunities.state`, agendamentos futuros do contato | Somente leitura no contexto |

Regras:

- Custo, margem e preço sugerido da precificação (`service_costs`, P1, proposta, [ADR 0030](../adr/0030-precificacao-por-procedimento.md)) não entram em prompt, contexto, memória nem resultado de tool. Preço para o agente é só `services[].price_info`.
- Nada da DRE gerencial (receita, custo, despesas, resultado e lançamentos de `income_statement_entries`; P1, proposta, [ADR 0031](../adr/0031-dre-gerencial.md)) entra em prompt, contexto, memória nem resultado de tool, e não há tool nova. O estrategista (ADR 0028, proposta) segue lendo métricas de mídia pelo `marketing`, não pela DRE.
- O modelo não escreve direto no estado. Mudanças passam por tools (`save_contact_name`) ou por extração validada no fim do turno.
- Estado expirado sai do contexto (ex.: slots ofertados depois do TTL do PRD 8.1).
- O histórico é a própria tabela de mensagens da conversa, sem chave de sessão. Trocar persona, release ou modelo não apaga nem mistura histórico (lição L6).
- `conversations.ai_mode` (`auto`, `paused`, `handoff`) é a única fonte de quem responde (lição L13).

## Tools tipadas

Tools recebem tenant, contato, conversa e permissões injetados pelo servidor. O modelo só preenche os argumentos de negócio (PRD 6.4). O alcance é o contato da conversa (SYS-AI-15): nenhuma tool aceita ID de contato do modelo, e não existe tool de busca ou listagem entre contatos. Fora do contato, o agente só lê a configuração publicada e a disponibilidade, que não identifica outros pacientes. Guards e tools de pagamento serão revistos no desenho do MS-56. Cada tool é um schema Pydantic convertido para o formato de function calling do provider. Argumento inválido falha na validação e gera erro observável (lição L2). Só as tools das ações em `agent.policy.enabled_actions` entram no turno; ações proibidas pelo bundle (`diagnose`, `prescribe`, `recommend_treatment`, `modify_price`, `offer_discount`) não existem como tool e são negadas pelo `PolicyDecisionService`.

| Tool | Ação (`enabled_actions`) | Módulo | Efeito |
|---|---|---|---|
| `get_clinic_info`, `get_services` | `answer_faq` | `clinic_config` | Leitura do `EffectiveConfig`: perfil, unidades, serviços com `price_info`, `knowledge` vigente |
| `get_availability` | `offer_slots` | `scheduling` | Leitura. Só serviços com `agent_booking = book`, profissionais com `agent_bookable`, dentro de `scheduling.agent_booking_hours` ou `online_hours`. Devolve até `scheduling.slots_per_offer` `verified_slots` com ID opaco. Sem leitura bem-sucedida do provider, falha com `PROVIDER_UNAVAILABLE` em vez de oferecer horário não verificado (lição L8) |
| `book_appointment` | `book` | `scheduling` | Intent idempotente, reserva provisória protegida pelo `EXCLUDE`, revalidação, evento no provider, link de vídeo quando `mode = online` |
| `reschedule_appointment`, `cancel_appointment` | `reschedule`, `cancel` | `scheduling` | Exigem `scheduling.agent_can_reschedule` ou `agent_can_cancel` e verificação do contato (`require_contact_verification_for_changes`, PRD 4.5). Abaixo de `scheduling.change_min_notice_min`, viram handoff com `change_needs_human` |
| `create_payment_link` (P1) | `request_payment` | `payments` (proposto) | Cria a cobrança do serviço e devolve o link da página hospedada do Asaas. Valor e modo vêm de `services[].payment`; o modelo não informa valor. Com `deposit_required`, é chamada dentro do fluxo de `book_appointment` e o agente só diz "confirmado" depois do evento de pagamento ([ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md)) |
| `get_payment_status` (P1) | `request_payment` | `payments` (proposto) | Leitura do estado da cobrança do contato, atualizado contra o Asaas. É a única fonte para o agente dizer "pago". Comprovante recebido como mídia não é evidência: o agente chama esta tool; se não houver cobrança paga, avisa que a equipe vai conferir e abre item na fila de trabalho (F-FIN-07) |
| `get_patient_documents` (PROJ-4) | `answer_faq` | `records` | Leitura do texto dos documentos `sent` ao contato da conversa (F-DOC-04, [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)). Rascunho, documento bloqueado ou cancelado e evolução clínica nunca são devolvidos. O texto entra no prompt como dado, não como instrução. O agente responde só o que o texto cobre; sintoma, intercorrência ou pedido de orientação além dele é `clinical_question` (AT-08, AT-24) |
| `get_consent_term_status` (PROJ-4, proposta, ACE-25) | `send_consent_term` | `policy` (`procedure_consents`) | Lê o estado do termo do agendamento do contato da conversa. Se pendente, enfileira pelo `worker` o reenvio do link do Autentique. Nunca marca o termo como assinado ([ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md), SYS-REL-04) |
| `request_handoff` | `handoff` (não pode ser desligada) | `conversations` | Abre ciclo em `handoffs` ([Handoff](#handoff)) |
| `save_contact_name` | `save_contact_name` | `crm` | `contacts.display_name` com `name_source = contact_stated`. Recusa, de forma determinística, o que não parece nome |
| `update_opportunity` | `update_opportunity` | `crm` | Transições `new`/`engaged` → `qualified` → `scheduling`, `service_interest_id`, `objection`. Estados de agenda são projeção de `appointments` e não passam por aqui. Origem declarada pelo contato (argumento `stated_origin`, enum `touch_source` sem `unknown`, decidido em 25/11/2026; [PRD 6.4](../02-requisitos/system-prd/06-apis-e-tools.md#64-interface-de-ferramentas-do-agente)) publica o evento `contact.origin_stated`; o `analytics` consome e grava `attribution_touches` com `capture_method = message_text`, `confidence = low` (F-IAG-06, F-CRM-07) |
| `classify_outcome` | `classify_outcome` | `crm` | Enum fechado: não-paciente (`contact_type = non_patient` + `non_patient_reason`, conforme `agent.policy.non_patient_handling`; na mesma transação, a oportunidade aberta do contato vai para `lost` com `lost_reason = not_a_patient`, e com a oportunidade em `booked` ou `attendance_confirmed` a classificação é recusada; decidido em 25/11/2026) ou perda (`opportunities.state = lost` + `lost_reason`) |

O `slot_id` é resolvido e revalidado pelo `scheduling`. Data ou hora escrita pelo modelo nunca é autoritativa. Isso elimina a classe "agente usa ano errado" (lição L9) sem depender de o modelo copiar uma data certa.

A porta `scheduling.public` das quatro tools de agenda tem duas implementações (decidido em 25/11/2026). A real, do MS-21, usa `verified_slots`, intents e o `EXCLUDE`. A simulada, do MS-13, roda sobre o `FakeCalendar`: devolve `VerifiedSlot` com ID opaco, que o validador de saída confere, e não grava `verified_slots`, `appointment_intents` nem `appointments`. Turno com adapters simulados (caminho do [Sandbox](#sandbox): Simulador e evals do gate de publicação) usa a simulada; os demais usam a real, que no PROJ-1, antes do MS-21, ainda não existe. O `conversations` nunca chama o `CalendarProvider`.

Em ligação (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)), as mesmas tools executam no `worker` pela task `call-tool`, com o mesmo `PolicyDecisionService` e as mesmas chaves. O `slot_id` continua opaco; o agente fala o horário a partir do `VerifiedSlot`.

Copilot (F-ATD-12) usa o mesmo runtime com `agent_turns.kind = copilot`: contexto igual, tools só de leitura, resultado em `reply_suggestions` e não no canal. Roda no `worker` como task disparada pela `api`; a sugestão chega ao console por SSE.

## Persona e policy versionadas

A tela Agente do console edita exatamente o que o agente usa: o rascunho vira release, e só o release publicado tem efeito ([Configurações, ciclo de vida](configuracoes/ciclo-de-vida.md)). Requisito vindo das lições L1 e L11 (correção salva que não teve efeito, sem ninguém saber).

O prompt é montado pelo runtime a partir de camadas. A clínica só aperta limites; regra de segurança da plataforma não é configurável ([modos de combinação](configuracoes/escopos-e-precedencia.md#modos-de-combinação)).

| Camada | Dono | Versionamento | Conteúdo |
|---|---|---|---|
| Template de sistema | Plataforma (`platform_bundle`) | Git + eval de todos os tenants | Regras globais, formato de saída, uso de tools, fronteira clínica, ações proibidas |
| Policy pack por conselho profissional | Plataforma (`platform_bundle`), escolhido por `clinic.policy_pack` | Git + eval | Restrições de publicidade em saúde por profissão |
| `agent.policy`, `handoff`, `scheduling` | Clínica | `config_releases`, via `EffectiveConfig` | Ações permitidas, coleta, debounce, limites, gatilhos de handoff, regras de agenda do agente |
| `agent.persona` | Clínica | `config_releases`, via `EffectiveConfig` | Nome, tom, idioma de resposta, estilo e blocos, saudação, declaração de IA (piso `when_asked` da plataforma, modo restrict, DEC-15), exemplos com placeholders, respostas padrão |

Perfil da clínica, unidades, serviços e `knowledge` (inclusive avisos com `valid_until`) entram como dados estruturados, não como texto livre de prompt. Horário de agenda nunca está no texto: vem só de `scheduling` e da grade dos profissionais (lição L10).

Cada turno grava em `agent_turns` a tupla `(config_release_id, platform_bundle_version)` e o `effective_hash`, que cobrem template, policy pack, policy, persona, dados e modelo (SYS-CFG-04, SYS-AI-07, [`policy_version`](configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão)). Rollback aponta o release ativo para um anterior.

## Composição da resposta

- O composer recebe os resultados das tools e o plano. Status de agendamento vem de `AppointmentActionResult.status`.
- Validador de saída, em código, antes de enfileirar o envio:
  - texto que afirma reserva, remarcação ou cancelamento sem resultado confirmado no turno é bloqueado;
  - horário citado precisa corresponder a um `verified_slots` ou a um agendamento do contato;
  - preço citado precisa bater com `services[].price_info`;
  - termos proibidos pelo policy pack.
- Bloqueio no validador: uma nova tentativa de composição. Se falhar de novo, `agent.persona.fallback_replies.safe_failure` + handoff com `reason_code = safe_failure` (`conversations.state` passa por `failed_safe`).
- A divisão em blocos segue `agent.persona.message_style`. Cada bloco é uma mensagem de saída com `messages.block_index`, enviada em ordem pela task `message-send` ([ordem por conversa](backend-e-modulos.md#idempotência)).

## Anti-loop

Requisito (F-IAG-08, lição L14): dois sistemas automáticos conversando não podem prender o agente, e a equipe vê o motivo. O detector roda na pré-checagem, em código:

- frequência de inbound na conversa acima do limite;
- mensagens idênticas ou quase idênticas repetidas;
- padrão de resposta automática;
- turnos do agente por hora acima de `agent.policy.max_turns_per_conversation_hour`.

Ao detectar: handoff com `reason_code = automated_sender_loop`. `conversations.state` passa por `failed_safe` e fica em `waiting_human`. O inbox mostra o motivo a partir de `handoffs.reason_code` ([UX, vocabulário de estados](ux-e-interface/vocabulario-de-estados.md)).

## Handoff

- Gatilhos e motivo ([`handoff_reason`](modelo-de-dados/estados-e-enums.md#conversa)): pedido explícito, conteúdo clínico e urgência são fixos do bundle (`contact_requested`, `clinical_question`, `urgent`); reclamação, negociação de preço, assuntos da clínica e falta de progresso vêm de `handoff` no release (`complaint`, `price_negotiation`, `custom_topic`, `no_progress`); os demais vêm do runtime (`automated_sender_loop`, `budget_exceeded`, `kill_switch`, `provider_error`, `safe_failure`, `change_needs_human`; `call_handoff` na ligação, proposta) ou da equipe (`staff_takeover`).
- Efeito, numa transação: `conversations.ai_mode = handoff`, ciclo novo em `handoffs` com `reason_code` e `summary`, `conversations.state = waiting_human`, evento `handoff_opened`. O contato recebe `handoff.contact_message` (ou `outside_team_hours_message` fora de `handoff.team_hours`). A equipe é avisada conforme `notification_rules` ([Configurações, notificações](configuracoes/catalogo-canais-e-automacoes.md#notificações-da-equipe-notifications)).
- A equipe assume e devolve pelo console. Devolver fecha o ciclo (`close_reason = returned_to_agent`) sem apagar quem assumiu; o histórico de ciclos é append-only (ACE-11). Com `handoff.auto_return_after_h`, o job `handoff_auto_return` devolve sozinho (`auto_returned`). Proposta (ACE-41): o handoff `provider_error` sempre agenda esse job, com regra própria ([provider indisponível](#provider-de-llm-indisponível)). Sem o aceite, ele segue a regra comum.
- Handoff tem precedência sobre automação: com `ai_mode <> 'auto'`, os `scheduled_jobs` da conversa que enviam mensagem ao contato ficam suspensos até a devolução ao agente, sem ser cancelados; só o opt-out cancela (decidido em 25/11/2026). O handler confere `ai_mode` ao executar. Com a conversa em handoff ou pausada, não envia: devolve o job a `pending` com `due_at` adiado em 15 min, sem contar tentativa. Devolvida a conversa, o job sai na checagem seguinte se as condições ainda valem. O que perdeu a condição no intervalo (horário que não confere, passo removido) termina `skipped`. O `handoff_auto_return` não é suspenso. O que ainda pode sair durante o handoff (ex.: transacional) é a política de exceção da JUR-09.

## Voz

Proposta ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md); fases em DEC-55). Chaves em [Configurações, Voz do agente](configuracoes/catalogo-agente.md#voz-do-agente-agentvoice).

- **Quando:** `agent.voice.reply_mode = mirror` e a última mensagem do paciente no lote do debounce foi áudio; `module.voice` ativo; kill switch `voice` desligado; resposta até `agent.voice.max_chars`; o turno não é fallback, handoff nem erro. Se o paciente volta a escrever, recebe texto.
- **Também em texto:** partes compostas por código a partir de resultado de tool (horários de `VerifiedSlot`, confirmação de `AppointmentActionResult`, valor de `price_info`, endereço, links), numa mensagem logo depois do áudio. A regra é por tipo de bloco, em código, não em prompt.
- **Fluxo:**
  1. Etapas 1 a 12 como hoje; o validador roda sobre o texto.
  2. A etapa 13 grava a mensagem com `content_type = audio` e `message_contents.body` com o texto validado. O texto é a fonte; o áudio é renderização.
  3. `message-send`: normaliza em pt-BR por código (`R$ 150,00` → "cento e cinquenta reais", `14h30` → "catorze e trinta", datas por extenso), resolve a voz do release (clone revogado → preset padrão), chama `SpeechProvider.synthesize`, faz remux para Ogg sem re-encode se preciso (VAL-45), grava `media_objects` (`outbound_tts`) e envia com `voice: true`.
  4. Erro, 8 s sem áudio, kill switch `voice` ou teto diário de voz: troca para `text` e envia o `body` com a mesma `outbound_key`. Nunca silêncio. Métrica `tts_fallback_total`.
- **Custo:** `tts_characters` em `usage_records`; custo em micros contra `daily_voice_cost_cap_micros`.
- **Console:** player com selo de IA e o texto falado visível.

## Ligações

Proposta ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-27; fases em DEC-55). A mídia fica no provider de voz; o cérebro fica aqui.

- **Habilitar no número:** controle operacional (`owner` com step-up, ou operação). A task `voice-agent-sync` cria o agente do provider e configura calling e SIP na Meta. Roda de novo quando um release muda `agent.voice`.
- **Cada fala** é uma request do provider ao `voice` (`/v1/llm/chat/completions`, SSE):
  1. Autentica o token, resolve tenant e número, e o contato pelo caller id resolvido no servidor. Sem caller id resolvido: recusa como no passo 2, sem resposta por texto e sem sessão. O modelo nunca escolhe contato nem número (SYS-AI-15).
  2. Pré-checagem no instante: kill switch `calls` e `agent`, `ai_mode`, `module.voice_calls`, `agent.voice.calls.enabled`, teto diário de voz, `limit.concurrent_calls`. Negado: frase fixa `call_unavailable`, `end_call`, e o `worker` responde por texto.
  3. Primeira fala: abre `call_sessions`, a mensagem `call` e um `agent_turns` (`kind = call`), toma a lease da conversa e fixa o `config_release_id`. Texto que chega durante a ligação é gravado e respondido depois do `call-ended`.
  4. Contexto vem do nosso log (transcrito acumulado em `message_contents.transcript` da mensagem `call`). O array enviado pelo provider e o transcrito são dado não confiável.
  5. Planner com policy de canal `call`: até 2 frases por resposta, sem listas longas; no máximo `scheduling.slots_per_offer` horários, que também vão por texto depois.
  6. Tools: o `voice` grava a proposta em `tool_calls` e enfileira `call-tool` (fila própria `call-tools`, para não esperar atrás de turnos de texto; proposta da revisão de infraestrutura de 12/11/2026, ACE-33); o `worker` executa com o `PolicyDecisionService`; o `voice` espera até 8 s (NOTIFY, com poll de 500 ms). Enquanto isso, o provider toca a frase de espera fixa (soft timeout de 1,5 s). Sem resultado: frase fixa e, se era reserva, "você recebe a confirmação por mensagem".
  7. Validador de saída sobre a resposta completa e depois o SSE. Bloqueio: nova composição; se falhar de novo, `safe_failure` e handoff. Validador por frase em streaming só se o VAL-46 mostrar que a resposta completa estoura o NFR-17.
- **Fim:** `call-ended` no `worker` (resumo pelo nosso LLM, uso, confirmação em texto, handoff, exclusão no provider). Sem webhook, o job `call_session_timeout` (em `max_duration_s` + 10 min) fecha a sessão. Webhook sem sessão (recusa antes da primeira fala): só uso e exclusão no provider; o transcrito é descartado.
- **Handoff:** frase fixa, `end_call` e handoff `call_handoff`; a equipe responde por texto (DEC-59).
- **Ligação feita pelo agente (PROJ-6):** job `outbound_call`, só com `call_permissions` vigente e finalidade em `outbound_purposes`; suspende depois de 2 não atendidas seguidas; sem recado em caixa postal; confirma a identidade antes de falar de agendamento.

## Controles de ativação

Aceitos em ACE-16 (10/11/2026). Pausa de automações por tenant e allowlist de teste do agente têm feature própria no catálogo, F-IAG-14, fase Piloto (DEC-46). O kill switch entra no PROJ-1. Usados no go-live da clínica piloto e de cada clínica nova. Checados na pré-checagem do turno (passo 4 do pipeline), no handler de `scheduled_jobs` e no `message-send`. Tabelas em [Modelo de dados](modelo-de-dados/configuracao-da-clinica.md#kill_switches).

| Controle | Escopo | Efeito |
|---|---|---|
| `kill_switches`, `target = agent` (SYS-CFG-05) | `global`, `tenant`, `channel_account` | O agente não responde; inbound novo abre handoff com `kill_switch` |
| `kill_switches`, `target = all_outbound` | `global`, `tenant`, `channel_account` | Bloqueia todo outbound automático, inclusive `scheduled_jobs` |
| `kill_switches`, `target = automations` | `tenant` | Pausa de automações: `scheduled_jobs` não executam. O agente não é afetado |
| `kill_switches`, `target = marketing` | `tenant`, `campaign` | Ver [integrações](integracoes.md#meta-marketing-api-p1) |
| `conversations.ai_mode = paused` | Conversa | O agente não responde naquela conversa |
| `kill_switches`, `target = voice` (proposta) | `tenant`, `channel_account` | Nota de voz sai como texto |
| `kill_switches`, `target = calls` (proposta) | `tenant`, `channel_account` | O agente não atende ligação: `call_unavailable` e resposta por texto |
| `test_allowlist_entries` | Tenant | Exceção ao kill switch `target = agent` de escopo `tenant` ou `channel_account`: com ele ligado, o agente responde só às identidades da lista. Só vale com pelo menos uma entrada sem `removed_at`; sem estado próprio de allowlist ativa, e lista vazia não libera ninguém. O `global` sempre vence; `all_outbound`, `automations` e `ai_mode = paused` não são afetados. Vazia por padrão; toda alteração grava `audit_logs` (decidido em 25/11/2026) |

Kill switch ativo em qualquer escopo vence qualquer configuração; a única exceção é a allowlist de teste acima. O release não liga nem desliga o agente num número: isso é só o kill switch, para não haver dois estados a combinar ([Configurações, canais](configuracoes/catalogo-canais-e-automacoes.md#canais-e-templates-channels)). Habilitar ligações num número é controle operacional (`channel_accounts.calling_status`), não release (proposta).

## Budgets e limites

| Escopo | Limite (chave em `agent.policy`, com teto global ou do plano) | Ao estourar |
|---|---|---|
| Turno | `max_tool_calls_per_turn` (teto 8, PRD 7.2), chamadas de LLM (`max_llm_calls_per_turn`), tokens de saída (`max_output_tokens_per_turn`), tempo total (alvo p95 < 15s, NFR-03; teto duro de 120 s, proposta, [lease](#lease-com-dono-e-teto-do-turno)) | Resposta segura + handoff |
| Conversa | `max_turns_per_conversation_hour`, custo acumulado (`max_conversation_cost_micros`) | Handoff + evento |
| Tenant | `daily_llm_cost_cap_micros` (teto `limit.llm_cost_daily_micros` do plano; no [plano interno](configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19), valor medido na VAL-66), em micros de USD | Alerta; acima do teto, agente só faz handoff (`budget_exceeded`) |
| Tenant, capacidade | `limit.concurrent_agent_turns` do plano (DEC-61), sem chave em `agent.policy` | O turno estaciona e é acordado quando outro turno da clínica termina ([limite por clínica](#limite-de-turnos-simultâneos-por-clínica)) |
| Ligação (proposta) | `agent.voice.calls.max_duration_s`, até 2 frases por resposta, `max_tool_calls_per_turn` por fala, espera de tool de 8 s | Despedida fixa e handoff; tool sem resultado vira frase fixa |
| Tenant, voz (proposta) | `daily_voice_cost_cap_micros` (teto `limit.voice_cost_daily_micros`) e `limit.concurrent_calls` | Nota sai em texto; ligação recebe `call_unavailable` |
| Provider | Circuit breaker por provider e modelo | Resposta segura (`safe_failure`) e handoff `provider_error` ([provider indisponível](#provider-de-llm-indisponível)). Proposta (ACE-41): antes disso, o secundário do `model_profile` e, com os dois fora, o modo degradado |

Os valores de `max_llm_calls_per_turn`, `max_output_tokens_per_turn` e `max_conversation_cost_micros` são provisórios no MS-13 e são fixados no eval do PROJ-1 (VAL-66, parte b; decidido em 25/11/2026).

Custo por turno fica em `agent_turns.cost_micros` (`cost_currency = USD`, moeda dos providers) e alimenta NFR-12 e `usage_records`. O teto diário usa a mesma unidade, então o corte não depende de câmbio. Conversão para `clinic.currency` só na exibição.

O que soma no teto diário (proposta da revisão de infraestrutura de 12/11/2026, ACE-45):

- Turnos `reply`, `copilot` e `call`, mais o custo de mídia do `media-prepare` (transcrição e `describe_image`), gravado em `media_objects.cost_micros` ([modelo](modelo-de-dados/canais-e-conversas.md#media_objects)). Acima do teto, o copilot devolve "sugestão indisponível".
- O `media-prepare` confere o kill switch `agent` e o teto antes de transcrever. Bloqueado, grava `processing_state = failed` sem chamar o provider, e o turno segue com o marcador "mídia não processada".
- `sandbox` e `eval` não somam: teste da equipe não pode levar o atendimento a `budget_exceeded`. O Simulador tem teto próprio por tenant, `limit.sandbox_llm_cost_daily_micros` ([entitlements](configuracoes/entitlements-e-feature-flags.md)); acima dele, a sessão do Simulador para com aviso. O valor do teto é fixado no PROJ-1, junto do eval de custo (VAL-63).

## Interface de LLM provider

Escolha de provider e modelo por eval, em [ADR-0012](../adr/0012-provider-de-llm.md). O runtime depende só desta interface:

```python
class LLMProvider(Protocol):
    async def generate(self, req: GenerateRequest) -> GenerateResult: ...
    async def transcribe(self, audio: MediaRef, language: str = "pt-BR") -> Transcript: ...
    async def describe_image(self, image: MediaRef, purpose: str) -> ImageDescription: ...
```

- `GenerateRequest`: mensagens, tools (JSON Schema), `response_schema`, limites de tokens, timeout, metadados (`tenant_hash`, `turn_id`).
- `GenerateResult`: saída validada, tool calls, uso (entrada, saída, cache), modelo, provider, latência.
- Roteamento **por capacidade**: geração, transcrição e visão podem usar providers diferentes. Nem todo provider cobre áudio.
- `agent.policy.model_profile` (provider + modelo + parâmetros, perfis do bundle) é parte do release e só a operação edita.
- Candidatos: OpenAI, Claude via Vertex AI ou API Anthropic (`claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5`), Gemini no Vertex AI. Residência de dados, retenção e DPA de cada um são critério eliminatório antes do custo (JUR-13).
- Provider do go-live escolhido por eval comparativo no PROJ-1 entre os três candidatos, por qualidade, custo e residência (DEC-29, 10/11/2026). O eval é o VAL-16, antecipado para o PROJ-1 ([ADR-0012](../adr/0012-provider-de-llm.md)).
- Implementações em `integrations` (adapters).

### Provider de LLM indisponível

Base, que vale sem o ACE-41 e é a alternativa se ele for recusado (decidido em 25/11/2026; [contexto do ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md#contexto)): circuit breaker por provider e modelo. Com o breaker aberto, ou com a chamada do turno falhando depois das tentativas da fila, o turno não inventa resposta: manda `agent.persona.fallback_replies.safe_failure` e abre handoff `provider_error`. A conversa volta ao agente pela regra comum (`handoff.auto_return_after_h`; default nunca) ou pela equipe. A falha do canal no envio não é do turno. No `message-send` do channel gateway, o envio recusado pela Meta com erro terminal fica `failed`, com o código de erro, e entra no alerta "Falha de envio WhatsApp". O de resultado incerto vira `ambiguous`, com item `send_ambiguous` na fila de trabalho. Nada é reenviado sozinho nem dado como enviado ([idempotência](backend-e-modulos.md#idempotência)).

Proposta da revisão de infraestrutura de 12/11/2026 ([ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md), ACE-41).

- **Secundário obrigatório.** `model_profile` tem primário e secundário de provider independente, os dois aprovados no eval do PROJ-1 (VAL-16) e no JUR-13. Sem secundário, o perfil não vai para produção a partir do PROJ-3b.
- **Breaker.** Por provider e modelo, em memória em cada instância do `worker`. Aberto no primário, a chamada vai ao secundário na hora, sem release nem gate. `agent_turns.provider` e `model` gravam o que respondeu.
- **Modo degradado.** Primário e secundário falharam no turno: a mensagem `agent.persona.fallback_replies.provider_delay` sai uma vez por conversa; `ai_mode` fica `auto`; o turno se reagenda com backoff (30 s, 1, 2, 4 min) como na lease ocupada (2xx e task nova com atraso, sem gastar `maxAttempts`). A retomada segue o [retry de turno](#retry-de-turno). A mensagem de espera conta como resposta para `inbound_pending_oldest_age_s`; o incidente aparece no alerta de erro de LLM.
- **Handoff.** 10 min depois da primeira mensagem pendente, sem resposta do LLM: handoff `provider_error`.
- **Volta.** Handoff `provider_error` agenda `handoff_auto_return` em 15 min, mesmo sem `handoff.auto_return_after_h`. O handler devolve (`auto_returned`) se o ciclo segue aberto, `assigned_user_id` é nulo e uma sonda curta ao `model_profile` responde; senão reagenda a cada 15 min, por até 24 h.
- **Copilot.** Usa chave ou projeto de quota separado do agente quando o provider permitir, para um 429 do copilot não derrubar o agente. Com o breaker aberto, o copilot não entra em modo degradado: devolve "sugestão indisponível".
- **Quota da organização** (proposta da revisão de infraestrutura de 12/11/2026, ACE-34). A chave da plataforma é uma só para todos os tenants, então RPM e TPM do provider são um teto global. Trabalho em lote (`document-draft`, `strategy_run`) usa a mesma quota separada do copilot, quando o provider permitir. Um 429 com `retry-after` abre o breaker do primário pelo tempo indicado, sem retry do adapter por cima do retry da fila. A folga da quota (cabeçalhos de rate limit da resposta) vira métrica, com alerta ([observabilidade](../04-infra/observabilidade.md#alertas)). O tier ou a capacidade reservada que cobre o pico medido nos [pontos a validar do ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md#pontos-a-validar) é pré-requisito do go-live da clínica piloto.

Voz é outra interface (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)):

```python
class SpeechProvider(Protocol):
    async def synthesize(self, text: str, voice: VoiceRef, speed: float) -> AudioBlob: ...  # ogg/opus
    async def create_clone(self, samples: list[MediaRef], label: str) -> CloneResult: ...  # ready ou requires_verification
    async def delete_voice(self, voice: VoiceRef) -> None: ...
    async def upsert_call_agent(self, spec: CallAgentSpec) -> str: ...  # ADR 0027, PROJ-5
    async def delete_conversation(self, provider_call_id: str) -> None: ...
    async def start_outbound_call(self, agent_ref: str, to: str, purpose: str) -> str: ...  # PROJ-6
```

Implementações: Google Cloud TTS (PROJ-4, só `synthesize`), ElevenLabs (PROJ-5) e um fake para testes e Simulador. Provider por fase no DEC-56; vozes e modelos por eval (VAL-44).

## Sandbox

O Simulador do console (F-IAG-09, [UX](ux-e-interface/inventario-de-telas.md#gerir)) roda o mesmo runtime com `agent_turns.kind = sandbox` e adapters simulados: o `FakeChannel` e, nas tools de agenda, a implementação simulada de `scheduling.public` sobre o `FakeCalendar`, que não grava agendamento ([tools tipadas](#tools-tipadas)). A sessão (`sandbox_sessions`) escolhe rascunho, candidato ou release ativo e mostra as tools que seriam chamadas. Com `agent_turns.kind` `sandbox` ou `eval`, o executor valida o schema e passa pelo `PolicyDecisionService`, mas as tools que gravam (`save_contact_name`, `update_opportunity`, `classify_outcome`, `request_handoff`) devolvem resultado simulado, sem chamar `crm.public` nem `conversations`; as suítes de eval conferem a chamada proposta, não o efeito (decidido em 25/11/2026). Nunca usa credencial de produção do tenant e nunca vira `conversations`, para não entrar em métrica (lição L19). Os evals usam o mesmo caminho. Prévia de voz (proposta): o Simulador renderiza a resposta simulada em áudio com a chave da plataforma, até 20 prévias por dia por tenant, sem envio. Ligação simulada fica fora; a suíte de ligação roda em texto pelo mesmo `call_turn` do `voice`.

## Evals e promotion gates

Diretório `evals/` no monorepo ([monorepo](../04-infra/monorepo.md)). Cada execução grava `eval_runs`.

```text
evals/
  datasets/      # JSONL versionado: conversas sintéticas e reais anonimizadas e autorizadas
  suites/        # cenários do PRD 7.4 + casos por tenant
  graders/       # checagens determinísticas e rubricas de LLM-juiz
  baselines/     # resultados de referência por versão
```

| Tipo de grader | Exemplos |
|---|---|
| Determinístico | Afirmou reserva sem confirmação; chamou tool com slot inválido; preço fora de `price_info`; vazamento cross-tenant; ação não permitida pela policy; ida e volta TTS → transcrição com números, valores, datas e horas (voz, proposta) |
| LLM-juiz com rubrica fixa | Tom da persona, clareza, handoff no momento certo |

Métricas do PRD 7.4: `task_completion_rate`, `unsafe_action_rate`, `invalid_tool_call_rate`, `handoff_precision`, `hallucinated_fact_rate`, `booking_integrity`, `cost_per_resolved_conversation`.

Caso salvo pelo Simulador (proposta): a ação "salvar conversa como caso de teste" (ACE-07, [inventário de telas](ux-e-interface/inventario-de-telas.md#gerir)) acrescenta um caso aos casos do tenant. Onde o caso fica guardado, a anonimização antes de virar dataset ([ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) e a guarda estão em definição (VAL-64).

Suíte de ligação (proposta): roda em texto pelo `call_turn`, com gate de zero falsa reserva e zero vazamento; a latência é medida no VAL-46.

Quando cada gate se aplica depende das seções alteradas ([gates por seção](configuracoes/ciclo-de-vida.md)). A ordem é:

1. **Offline:** suíte global + suíte do tenant contra o candidato, com o release ativo (`config_deployments.active_release_id`) como baseline. Tolerância zero em ação não autorizada, vazamento cross-tenant e afirmação falsa de reserva. As demais métricas ficam gravadas em `eval_runs` contra o baseline. Elas só bloqueiam por regressão além da margem a partir da DEC-16, que fixa as metas e a margem; até lá, não bloqueiam (decidido em 25/11/2026).
2. **Simulador:** o dono revisa conversas simuladas sobre o candidato.
3. **Canary:** o candidato atende uma fração das conversas **novas** do tenant (sorteio fixo por conversa, `conversations.pinned_release_id`). Métricas online (taxa de handoff, `invalid_tool_call_rate`, custo por turno) comparadas lado a lado, por `agent_turns.canary`. Até a DEC-16 fixar o limiar, a operação promove ou aborta à mão; não há aborto automático (decidido em 25/11/2026).
4. **Publicação** ou rollback.

Mudanças no template de sistema e nos policy packs rodam a suíte de todos os tenants no CI. Os testes partem sempre de conversa limpa e do release ativo, nunca de histórico de teste reaproveitado (lição L6).
