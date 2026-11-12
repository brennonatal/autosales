# 0008. Outbox no Postgres e Cloud Tasks

- **Status:** Aceita (10/11/2026, ACE-02)
- **Data:** 08/11/2026
- **Relacionadas:** [0006](0006-cloud-run-como-compute.md), [0007](0007-cloud-sql-postgres-e-rls.md), [0018](0018-substituicao-do-n8n.md), PRD seções 0, 5.1, 5.2, ADR-002 e ADR-007, NFR-04, NFR-08, AT-02, AT-16

## Contexto

No as-is, o trabalho assíncrono não tem fila durável (glow-hub-docs, `docs/02-arquitetura/`):

- O agrupamento de mensagens usa buffer no Redis e um `Wait` de 15 s (5 s numa das clínicas) dentro da execução do n8n. Se chega mensagem nova, a execução atual para.
- Rotinas rodam por pg_cron chamando edge functions com `x-cron-key`.
- Houve divergência entre pausa no Redis e `conversations.ai_paused`, e uma queda de dois dias sem alerta.

O PRD pede outbox na mesma transação, entrega at-least-once com dedup, retries com jitter, DLQ e replay (5.1, NFR-04, NFR-08), e deixa a escolha da fila (ADR-002) e de engine de workflows (ADR-007) em aberto, com default "jobs no Postgres + fila; Temporal se a complexidade justificar".

## Decisão

**Outbox transacional + Cloud Tasks + sweeper.**

1. Toda mudança de negócio que gera efeito assíncrono grava uma linha em `outbox` na mesma transação (`id`, `tenant_id`, `kind`, `payload`, `dedup_key`, `enqueue_generation`, `status`, `attempts`, `schedule_at`, `enqueued_at`, `last_error_code`; colunas em [modelo de dados](../03-arquitetura/modelo-de-dados/auditoria-eventos-e-entrega.md#outbox), mecanismo em [backend e módulos](../03-arquitetura/backend-e-modulos.md#outbox-e-filas)).
2. Depois do commit, o processo tenta criar a task no Cloud Tasks com **nome = hash(`dedup_key` + ':' + `enqueue_generation`)**. Hash evita nomes sequenciais, que a documentação do Cloud Tasks indica como causa de latência. `ALREADY_EXISTS` conta como sucesso: a task daquela geração já existe (falha entre o create e o update de status).
3. **Sweeper:** Cloud Scheduler chama o `worker` a cada minuto. Ele:
   - reenfileira outbox `pending` antiga (falha entre commit e enqueue) com a **mesma** `enqueue_generation`. Se o create anterior tinha dado certo e só o update de status falhou, o `ALREADY_EXISTS` evita a task duplicada;
   - trata linhas `enqueued` mais antigas que a janela máxima de retry da fila (soma dos backoffs até `maxAttempts` mais `dispatchDeadline` × tentativas; as filas não usam `maxRetryDuration`, o limite é só `maxAttempts`). Isso cobre a task descartada sem o handler marcar `dead` (timeout, OOM, 5xx/429 antes do handler). A task foi perdida, então incrementa `enqueue_generation` e reenfileira, até um teto; acima do teto marca `dead` e alerta;
   - promove `scheduled_jobs` vencidos.
4. **Jobs agendados** (lembretes, follow-ups, reconciliação): fonte de verdade na tabela `scheduled_jobs` (`kind`, `due_at`, `status`, `dedup_key`). Cancelar = mudar status no banco. O worker relê o status antes de executar.
5. **Idempotência no consumidor:** o nome da task deduplica só por tempo limitado: cerca de 1 h após a execução ou exclusão em filas criadas pela API do Cloud Tasks (cerca de 9 dias em filas de `queue.yaml`), conforme a referência de `CreateTask` (`projects.locations.queues.tasks.create`). Por isso o worker registra o processamento em `consumer_dedup` (o `inbox_dedup` do PRD)/estado da entidade e ignora repetição. Webhooks deduplicam em `provider_event_dedup` por `(provider, channel_account_id, provider_event_id)`.
6. **Filas por tipo de trabalho**, cada uma com limite de taxa e política de retry próprios (`maxAttempts` e backoff; sem `maxRetryDuration`, para que a última tentativa sempre chegue ao handler que marca `dead`): `agent-turns`, `messages`, `scheduling`, `automation`, `default` e, no P1, `marketing`. Taxas e retries em [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks). (Lista revista em proposta pelo [complemento de 12/11/2026](#complemento-de-12112026-filas-por-classe-de-latência-e-perda-de-task), ACE-33.)
7. **DLQ:** Cloud Tasks não tem dead-letter nativa. Após o máximo de tentativas, o worker marca a linha como `dead`, registra o erro e dispara alerta. Replay (manual, pelo admin) = incrementar `enqueue_generation` e voltar o status para `pending`. Sem a nova geração, o nome repetido daria `ALREADY_EXISTS` e a task não rodaria.
8. **Debounce do agente:** substitui o `Wait` do n8n por task com `scheduleTime` alguns segundos à frente; ao executar, o worker processa só se não chegou mensagem mais nova. Detalhe em [agent runtime](../03-arquitetura/agent-runtime.md).
9. **Pub/Sub** só quando houver fan-out real (vários consumidores do mesmo evento). **Temporal** fora do P0.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Pub/Sub como fila principal | Sem agendamento por mensagem nem nome de task para dedup. Fan-out ainda não existe |
| Celery/RQ + Memorystore Redis | Estado crítico fora do Postgres, mais um serviço pago e worker sempre ligado. O PRD só admite Redis como cache efêmero |
| Fila só no Postgres (SKIP LOCKED, pgmq) com worker em polling | Exige instância sempre ligada com CPU alocada. Válido se Cloud Tasks virar gargalo |
| Temporal (Cloud ou self-hosted) | Complexidade operacional sem fluxo longo que a justifique no P0 (PRD ADR-007) |
| Cloud Workflows | Bom para orquestração entre APIs, ruim para lógica de domínio testável em Python |
| Agendar direto no Cloud Tasks (até 30 dias à frente) sem `scheduled_jobs` | Cancelar e consultar ficam difíceis, e o estado sai do banco |

## Consequências

**Positivas**
- Nenhum efeito se perde entre commit e fila: o sweeper cobre a lacuna.
- Retries, backoff e limite de taxa por fila configurados no Cloud Tasks, sem código.
- Backlog de cada fila, idade da linha `enqueued` mais antiga por fila e linhas `dead` viram métricas e alertas ([observabilidade](../04-infra/observabilidade.md)).

**Negativas**
- Dedup em duas camadas (nome da task e consumidor idempotente). Todo handler precisa ser idempotente.
- Ordem não é garantida pelo Cloud Tasks. Processamento por conversa: transação curta com advisory lock reivindica o turno e grava lease (`locked_until`), com commit. A chamada ao LLM roda fora de transação. O resultado é gravado em outra transação curta que confere o lease. Assim nenhum turno segura conexão do pool durante I/O externo ([agent runtime](../03-arquitetura/agent-runtime.md#debounce-de-mensagens)).
- Latência mínima do sweeper é 1 min para o caso de falha no enqueue.

## Complemento de 12/11/2026: filas por classe de latência e perda de task

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-33). Detalha os itens 3 e 7 e revê em parte o item 6 (critério e lista de filas), se o ACE-33 for aceito:

- **Item 6.** As filas passam a ser separadas por classe de latência, não só por tipo de trabalho, porque o Cloud Tasks não tem prioridade dentro de uma fila. A fila `messages` vira `inbound`, `delivery-status`, `media`, `outbound` e `outbound-bulk`, e o `call-tool` da ligação ganha a fila `call-tools`. Cada fila tem orçamento de retry de pelo menos 10 min, para atravessar failover ou manutenção do Cloud SQL. Valores em [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks).
- **Item 3.** O sweeper confirma a perda de uma linha `enqueued` com `tasks.get` (`NOT_FOUND`) depois de poucos minutos, em vez de esperar a janela teórica de retry, que passa de 25 min em `agent-turns`. A janela fica como teto.
- **Item 7.** Replay também em lote, por `kind`, tenant e intervalo. Kinds presos a um horário (lembrete) conferem a idade antes de agir e descartam o que perdeu o sentido ([backend e módulos](../03-arquitetura/backend-e-modulos.md#outbox-e-filas)).

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Limite de 30 dias de `scheduleTime` e `dispatchDeadline` máximo para HTTP targets na documentação vigente.
- [ ] Cotas de criação de tasks e taxa por fila no volume esperado.
- [ ] Janela de debounce por clínica (o as-is usa 15 s e 5 s) como configuração.
