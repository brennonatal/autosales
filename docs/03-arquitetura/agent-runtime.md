# Agent runtime

Como o agente de atendimento roda no alvo e como ele substitui os workflows n8n por clínica. Implementa o pipeline do PRD 7.1 com os requisitos SYS-AI-01 a 08. Vive no módulo `conversations` ([backend](backend-e-modulos.md)).

O funcionamento atual dos agentes está em [arquitetura atual](../01-estado-atual/arquitetura-atual.md). Prompts e regras comerciais das clínicas ficam no repositório privado glow-hub-docs (`docs/04-agentes/`) e não são copiados para cá.

## Pipeline

```mermaid
flowchart TB
  A[1. Inbound verificado<br/>webhooks] --> B[2. Persistir e deduplicar<br/>inbound-process]
  B --> C[3. Debounce<br/>task agendada por conversa]
  C --> D[4. Pré-checagens<br/>kill switch, ai_mode, opt-out, handoff, anti-loop]
  D --> E[5. Preparar mídia<br/>transcrição, descrição]
  E --> F[6. Router determinístico + classificação]
  F --> G[7. Carregar contexto mínimo<br/>estado, últimas mensagens, catálogo aprovado]
  G --> H[8. LLM: plano estruturado<br/>tool proposals]
  H --> I{9. PolicyDecisionService}
  I -->|negado| J[auditoria + resposta segura ou handoff]
  I -->|autorizado| K[10. Tool executor<br/>casos de uso dos módulos]
  K --> H
  K --> L[11. Estado + mensagens de saída + outbox<br/>transação final curta]
  L --> M[12. Compor resposta<br/>a partir de resultados verificados]
  M --> N[13. Validador de saída]
  N --> O[14. Elegibilidade de canal + envio<br/>task message-send]
```

| Etapa | Responsável | Observação |
|---|---|---|
| 1 | `webhooks` | Verifica, deduplica, grava evento bruto, enfileira. Ver [visão geral](visao-geral.md#fluxo-de-uma-mensagem-do-whatsapp-até-a-resposta) |
| 2 | `worker`, task `inbound-process` | Contato, conversa, janela, origem, mensagem, NOTIFY. Agenda `agent-turn` e, com mídia, `media-prepare` |
| 3 | Cloud Tasks | Substitui buffer Redis + `Wait` |
| 4 | `worker`, código | Nenhuma chamada de LLM se algum bloqueio estiver ativo |
| 5 | `worker`, task `media-prepare` (fila `messages`) | Roda em paralelo ao debounce. O turno só espera ([Mídia](#mídia)). Resultado gravado na mensagem; não se repete em retry |
| 6 | Código + LLM barato | Vídeo tem resposta própria. Reação de emoji: hoje ignorada na clínica A; na clínica B não documentado. Alvo: ignorar para todos os tenants (decisão a confirmar) |
| 7 | `conversations` | Contexto pequeno e com proveniência |
| 8-10 | Loop limitado por budget | Máximo de tool calls por turno vem da policy |
| 11 | `conversations` + módulo da tool | Turno reprocessado não duplica efeito ([Retry de turno](#retry-de-turno)) |
| 12-13 | Código + LLM | Resposta nunca afirma estado que o resultado da tool não confirma |
| 14 | `channels` | Checagem no instante do envio (invariante 8) |

Router, planner, policy, executor e composer são **fases de um runtime só** (PRD 7.1). Não há múltiplos agentes no P0.

## Debounce de mensagens

Hoje o workflow grava no Redis, espera 15s (clínica A) ou 5s (clínica B) e aborta se chegou mensagem nova. No alvo:

1. Cada inbound processado cria uma task `agent-turn` com `schedule_time = agora + debounce`. `dedup_key = agent-turn:{conversation_id}:{message_id}`; o nome da task é o hash dessa chave ([backend](backend-e-modulos.md#outbox-e-filas)).
2. Quando a task roda, o worker confere se `message_id` ainda é o último inbound não processado. Se não for, encerra sem fazer nada: a task da mensagem mais nova assume.
3. O worker toma a **lease** da conversa numa transação própria e curta:
   ```sql
   UPDATE conversations
      SET turn_lease_until = now() + interval '60 seconds', turn_owner = :task
    WHERE id = :id AND (turn_lease_until IS NULL OR turn_lease_until < now());
   ```
   Zero linhas afetadas: outro turno está em andamento. A task cria uma task nova para daqui a alguns segundos (mesma conversa, chave com número de tentativa) e responde 2xx. Não espera lock, não segura conexão nem slot de concorrência do worker.
4. O turno consome **todas** as mensagens pendentes da conversa, em ordem, e marca `messages.turn_id`. Isso resolve a classe de bug "agente responde só à última mensagem" e "várias respostas para vários vídeos" registrada nas lições.
5. A lease dura mais que o tempo máximo do turno na policy e é renovada entre fases. A transação final libera a lease (`turn_lease_until = NULL`). Se o worker cair, a lease expira sozinha.
6. Mensagem que chega durante um turno gera a própria task, que encontra a lease ocupada e se reagenda. Nada é perdido; no pior caso há duas respostas em sequência.
7. `inbound_debounce_seconds` é campo da policy do tenant, não constante de código. Clínicas migradas mantêm o valor atual; o padrão para tenant novo sai do eval.

A dedup permanente do turno é `agent_turns.id`, nunca o nome da task, que o Cloud Tasks só recusa por um período curto.

## Transações do turno

O turno não tem transação aberta durante chamada externa (LLM, transcrição, Google). Cada fase é uma transação curta:

| Fase | Transação | Fora de transação |
|---|---|---|
| Lease e leitura | Toma a lease; cria ou lê `agent_turns`; carrega estado, mensagens e catálogo | |
| Planejamento | | Chamadas ao LLM |
| Tool com efeito externo (PRD 8.2) | (a) commit do intent `pending` e da linha em `tool_calls`; (c) commit do resultado (`confirmed`, `failed` ou `needs_reconciliation`) | (b) chamada ao Google |
| Tool só de banco | Uma transação curta pelo caso de uso do módulo | |
| Final | Estado, mensagens de saída, outbox, `agent_turns.phase = done`, libera lease | |

Com o intent `pending` commitado antes da chamada, um timeout do Google vira `needs_reconciliation` em vez de efeito perdido.

## Retry de turno

O Cloud Tasks entrega pelo menos uma vez e reentrega após timeout, crash ou 5xx. Num retry o LLM devolveria outro plano. Para não gerar segunda reserva nem segunda resposta:

- `agent_turns.id` é derivado da task e tem chave única. O retry encontra o mesmo turno.
- `agent_turns.phase` (`planning`, `effects_committed`, `composed`, `done`) e `tool_calls` por `(turn_id, seq)` com argumentos e resultado ficam gravados.
- Retry com `phase = planning` e nenhuma tool com efeito: replaneja do zero (não houve efeito).
- Retry com efeito commitado ou mensagens de saída já gravadas: **não replaneja**. Retoma a composição a partir dos resultados persistidos, ou encerra se a fase final já ocorreu.
- A chave do intent de reserva é determinística: `(tenant, contact, action, service, slot_id)`. Vale também a regra de um intent de reserva ativo por contato e serviço. Um replanejamento que escolha outro slot encontra o intent ativo e não reserva de novo.

## Mídia

| Tipo | Hoje | Alvo |
|---|---|---|
| Áudio | Transcrito no n8n | Task `media-prepare`: baixa da Graph API para o Cloud Storage, transcreve via `LLMProvider.transcribe`, grava transcrição na mensagem |
| Imagem | Descrita no n8n | Idem com `describe_image`. A descrição é dado não confiável, nunca instrução |
| PDF | Tratado no workflow | Extração de texto quando houver; senão marcador "documento recebido" |
| Vídeo | Resposta própria | Mantido: sem análise, resposta padrão da persona |
| Reação | Ignorada na clínica A; clínica B não documentado | Alvo: não abre turno em nenhum tenant (decisão a confirmar) |
| Outros | Marcador | Mantido |

Fluxo único: o `inbound-process` cria a task `media-prepare` (fila `messages`) junto com a `agent-turn`. Se o turno começar com mídia ainda não preparada, ele se reagenda por alguns segundos, até 3 vezes. Depois disso segue com o marcador "mídia não processada" e a mensagem entra no contexto assim. Mídia fica em `tenants/{tenant_id}/media/` com retenção própria ([dados](dados-e-tenancy.md#retenção)).

## Memória curta estruturada

Substitui a memória de chat do n8n (Postgres) e o buffer/pausa no Redis.

| Fonte | Conteúdo | Limite |
|---|---|---|
| `messages` | Últimas N mensagens da conversa (texto, transcrição, descrição) | N e tokens definidos na policy |
| `conversation_state` | JSON validado por schema Pydantic: etapa, nome informado, serviço de interesse, slots oferecidos (IDs opacos + expiração), intent pendente, resumo rolante | Cada campo tem `source` (`user_stated`, `tool_result`, `staff`) e `expires_at` quando aplicável |
| Catálogo aprovado | Serviços, preços informativos, FAQ, horários, versão publicada | Só a versão publicada |
| CRM | Status da oportunidade, agendamentos futuros do contato | Somente leitura no contexto |

Regras:

- O modelo não escreve direto no estado. Mudanças passam por tools (`save_contact_name`) ou por extração validada no fim do turno.
- Estado expirado sai do contexto (ex.: slots oferecidos depois do TTL do PRD 8.1).
- Trocar persona ou modelo não apaga histórico. O problema atual de "trocar a chave de sessão apaga o histórico de todos" deixa de existir porque não há chave de sessão.
- `conversations.ai_mode` (`auto`, `paused`, `handoff`) é a única fonte da pausa. Fim do caso "pausa no Redis divergente do banco".

## Tools tipadas

Tools recebem tenant, contato, conversa e permissões injetados pelo servidor. O modelo só preenche os argumentos de negócio (PRD 6.4). Cada tool é um schema Pydantic convertido para o formato de function calling do provider.

| Tool alvo | Hoje (n8n / edge function) | Módulo | Efeito |
|---|---|---|---|
| `get_clinic_info`, `get_services` | Texto fixo no prompt | `clinic_config` | Leitura do catálogo publicado |
| `get_availability` | `consultar_horarios` → `available-slots` | `scheduling` | Leitura. Retorna `VerifiedSlot` com ID opaco. Máximo de slots por resposta na policy (hoje 3) |
| `book_appointment` | `Agendar Avaliação (Meet)` → sub-fluxo n8n + `book-evaluation` | `scheduling` | Intent idempotente, lock, revalidação, evento no Google, Meet quando o serviço é online |
| `reschedule_appointment`, `cancel_appointment` | Só pelo painel (`manage-appointment`) | `scheduling` | Novo para o agente; exige verificação do contato (PRD 4.5) |
| `request_handoff` | `passar_humano` → `request-human` | `conversations` | `ai_mode=handoff`, `handoffs`, aviso à equipe por template |
| `save_contact_name` | `salvar_nome` → `save-lead-name` | `crm` | Valida que parece nome, de forma determinística |
| `update_opportunity` | `mover_pipeline` → `crm-move` | `crm` | Só campos permitidos: qualificação, serviço de interesse, etiqueta de campanha ativa |
| `classify_outcome` | `classificar_conversa` → `classify-conversation` | `conversations` | Enum fechado de desfechos |

O `slot_id` é resolvido e revalidado pelo `scheduling`. Data ou hora escrita pelo modelo nunca é autoritativa. Isso elimina a classe "agente usa ano errado" sem depender de o modelo copiar o `iso` certo.

Copilot (`suggest-reply`) usa o mesmo runtime em modo `suggest`: contexto igual, tools só de leitura, resultado vai para o console e não para o canal. Roda no `worker` como task disparada pela `api`; a sugestão chega ao console por SSE.

## Persona e policy versionadas

Substituem o prompt no nó `AI Agent1` de cada workflow. Hoje "Meu Agente" no painel não alimenta o prompt; no alvo, a tela edita exatamente o que o agente usa.

O prompt final é montado pelo runtime a partir de quatro camadas:

| Camada | Dono | Versionamento | Conteúdo |
|---|---|---|---|
| Template do sistema | Plataforma (repo, `apps/api/.../prompts/`) | Git + eval | Regras globais, formato de saída, como usar tools, fronteira clínica |
| Policy pack por conselho profissional | Plataforma | Git + eval | Restrições de publicidade em saúde por profissão (ex.: termos proibidos) |
| `agent_policies` do tenant | Clínica, com revisão | Tabela, `version`, `status` | YAML do PRD 7.2: ações permitidas, se pode agendar sozinho, antecedência, janela do agente, debounce, slots por oferta, budgets |
| `agent_personas` do tenant | Clínica | Tabela, `version`, `status` | Nome do agente, tom, estilo (ex.: mensagens curtas em blocos), se se declara IA quando perguntado, exemplos com placeholders, avisos temporários com `valid_until` |

O catálogo aprovado (`clinic_config`) entra como dados, não como texto livre de prompt.

Mapeamento da estrutura recomendada de prompt atual (repo privado, `docs/04-agentes/como-funcionam.md`):

| Seção do prompt atual | Vai para |
|---|---|
| Identidade e objetivo, tom de voz | `agent_personas` |
| Prioridades, regras invioláveis, quando passar para humano | `agent_policies` (o que for regra dura vira checagem em código) |
| Campanhas ativas com data de término | Aviso temporário com `valid_until`: sai do contexto sozinho, sem lembrar de reverter |
| Avaliação, valores, agenda, dúvidas comuns, mídias | Catálogo `clinic_config` + `availability_policies` |
| Compliance do conselho | Policy pack da plataforma |
| Filtros de quem não é paciente, classificação | Router + enum de `classify_outcome` |
| Exemplos certo e errado | `agent_personas.examples`, sempre com placeholders |

Ciclo de vida: `draft` → eval → `published`. Cada turno grava em `agent_turns` as versões de template, policy pack, policy, persona, catálogo e modelo (SYS-CFG-04, SYS-AI-07). Rollback é republicar a versão anterior. Política global prevalece sobre a do tenant.

A migração das personas atuais (agentes A e B) para esse formato é feita no cutover de cada clínica ([cutover](../05-migracao/cutover-por-clinica.md)).

## Composição da resposta

- O composer recebe os resultados das tools e o plano. Status de agendamento vem de `AppointmentActionResult.status`.
- Validador de saída, em código, antes de enfileirar o envio:
  - texto que afirma reserva/remarcação/cancelamento sem resultado `confirmed` no turno é bloqueado;
  - horário citado precisa corresponder a um `VerifiedSlot` ou agendamento do contato;
  - preço citado precisa existir no catálogo publicado;
  - termos proibidos pelo policy pack.
- Bloqueio no validador: uma nova tentativa de composição; se falhar de novo, mensagem segura padrão + handoff (`failed_safe`).
- A divisão em blocos (estilo da persona) acontece aqui. Cada bloco é uma mensagem de saída com ordem, enviadas em sequência pela task `message-send`.

## Anti-loop

Hoje a `inbox-ingest` tem um freio que marca `bot_loop_detected` (ping-pong com robô de operadora). No alvo, o detector roda na pré-checagem, em código:

- frequência de inbound na conversa acima do limite;
- mensagens idênticas ou quase idênticas repetidas;
- padrão de resposta automática;
- número de turnos do agente por hora acima do budget.

Ao detectar: `ai_mode=handoff`, `handoffs.reason_code=bot_loop_detected`, conversa em `failed_safe`, evento para o console. O inbox mostra o motivo (item pendente da auditoria de UX hoje).

## Handoff

- Gatilhos: tool `request_handoff`, regras do router (pedido explícito de humano, conteúdo clínico, urgência), validador, anti-loop, budget estourado, kill switch, erro de provider.
- Efeito: `ai_mode=handoff`, registro em `handoffs` com razão e contexto mínimo, aviso à equipe por template (como `handoff_atendente` hoje), evento no inbox.
- Staff assume e devolve pelo console. Devolver ao agente zera o motivo, não o histórico.
- Handoff tem precedência sobre qualquer automação: jobs futuros da conversa (follow-up, nudge) são suspensos enquanto `ai_mode != auto`.

## Controles de ativação

Proposta. Usados no piloto e no [cutover por clínica](../05-migracao/cutover-por-clinica.md#controles-usados). Checados na pré-checagem do turno (passo 4 do pipeline) e no handler de `scheduled_jobs`.

| Controle | Escopo | Efeito |
|---|---|---|
| Kill switch (`kill_switches`, SYS-CFG-05) | Global, tenant, canal, agente, campanha | Agente: não responde, inbound vira handoff. Tenant ou canal: bloqueia também todo outbound automático, inclusive `scheduled_jobs` |
| Pausa de automações | Tenant | `scheduled_jobs` do tenant não executam. O agente não é afetado |
| Allowlist de teste | Tenant | Lista de identidades de contato. Com o kill switch do agente ligado, mensagens dessas identidades ainda passam pelo agente. Vazia por padrão; toda alteração grava `audit_logs` |

## Budgets e limites

| Escopo | Limite (valores na policy, com teto global) | Ao estourar |
|---|---|---|
| Turno | Tool calls (PRD: 8), chamadas de LLM, tokens de saída, tempo total (alvo p95 < 15s, NFR-03) | Resposta segura + handoff |
| Conversa | Turnos por hora, custo acumulado | Handoff + evento |
| Tenant | Custo diário de LLM, mensagens iniciadas pela empresa | Alerta; acima do teto, agente só faz handoff |
| Provider | Circuit breaker por provider e modelo | Fallback para modelo secundário se configurado, senão resposta segura |

Custo por turno (tokens × preço do modelo) fica em `agent_turns` e alimenta NFR-12 e `usage_records`.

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
- `model_profile` (provider + modelo + parâmetros) é parte da policy publicada. Hoje: gpt-4o-mini na clínica A e gpt-4.1-mini na clínica B.
- Candidatos: OpenAI (atual), Claude via Vertex AI ou API Anthropic (`claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5`), Gemini no Vertex AI. Residência de dados, retenção e DPA de cada um são critério eliminatório antes do custo.
- Implementações em `integrations` (adapters). O P0 sobe com o provider atual; os demais entram quando o eval comparativo rodar.

## Sandbox

O mesmo runtime roda com adapters simulados (`FakeCalendar`, `FakeChannel`) quando a conversa é de sandbox (SYS-ID-03). Serve para a tela "Simular conversa" e para os evals. Sandbox nunca usa credencial de produção do tenant.

## Evals e promotion gates

Diretório `evals/` no monorepo ([monorepo](../04-infra/monorepo.md)).

```text
evals/
  datasets/      # JSONL versionado: conversas sintéticas e reais anonimizadas e autorizadas
  suites/        # cenários do PRD 7.4 + casos por tenant
  graders/       # checagens determinísticas e rubricas de LLM-juiz
  baselines/     # resultados de referência por versão
```

| Tipo de grader | Exemplos |
|---|---|
| Determinístico | Afirmou reserva sem `confirmed`; chamou tool com slot inválido; preço fora do catálogo; vazamento cross-tenant; ação não permitida pela policy |
| LLM-juiz com rubrica fixa | Tom da persona, clareza, handoff no momento certo |

Métricas do PRD 7.4: `task_completion_rate`, `unsafe_action_rate`, `invalid_tool_call_rate`, `handoff_precision`, `hallucinated_fact_rate`, `booking_integrity`, `cost_per_resolved_conversation`.

Gates de promoção para template, policy pack, persona, policy ou modelo:

1. **Offline:** suite global + suite do tenant afetado. Tolerância zero em ação não autorizada, vazamento cross-tenant e afirmação falsa de reserva. Demais métricas não podem piorar além da margem do baseline.
2. **Sandbox:** owner da clínica revisa conversas simuladas (mudança de persona/policy do tenant).
3. **Canary:** nova versão atende uma fração das conversas **novas** do tenant (sorteio fixo por conversa). Métricas online e taxa de handoff comparadas.
4. **Publicação** ou rollback para a versão anterior.

Mudanças no template global e no policy pack rodam a suite de todos os tenants no CI. As lições "testar em conversa limpa" e "partir da versão publicada" viram regra do sistema: o eval sempre parte da versão `published`.
