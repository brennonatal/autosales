# Canais e conversas

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

Uma conversa é a thread entre um número da clínica e uma identidade do contato, como no WhatsApp. É longa: o PRD 4.1 descreve o estado do episódio atual dentro dela. Oportunidades são os episódios comerciais ([CRM](crm.md)).

```mermaid
erDiagram
  channel_accounts ||--o{ message_templates : "aprova na Meta"
  channel_accounts ||--o{ conversations : "número da clínica"
  contact_channel_identities ||--o{ conversations : "lado do contato"
  contacts ||--o{ contact_channel_identities : "tem"
  channel_accounts ||--o{ channel_sessions : "janela 24h"
  contact_channel_identities ||--o{ channel_sessions : "janela 24h"
  conversations ||--o{ messages : "contém"
  messages ||--o| message_contents : "conteúdo"
  messages }o--o| media_objects : "anexo"
  messages }o--o| message_templates : "usa"
  conversations ||--o{ handoffs : "ciclos"
  conversations ||--o{ conversation_read_cursors : "lido por"
  channel_accounts ||--o{ inbound_events : "recebe"
  channel_accounts ||--o{ provider_event_dedup : "dedup"
```

## `channel_accounts`

Número de WhatsApp conectado (registro). Futuro: chat web (F-IAG-13).

Módulo `channels` · Dados SEGREDO-REF · Retenção TRANSACIONAL · `UNIQUE (id)` para resolver o webhook de `own_app`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `provider` | text | N | | `whatsapp_cloud`, `web_chat` |
| `onboarding_mode` | text | N | | `own_app`, `tech_provider` ([ADR 0013](../../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| `label` | text | N | | |
| `phone_number_id` | text | S | | ID do número na Meta |
| `waba_id` | text | S | | |
| `display_phone_masked` | text | S | | Últimos 4 dígitos |
| `credential_ref` | uuid | S | | → `integration_credentials` (token). `ON DELETE SET NULL (credential_ref)` |
| `app_secret_ref` | uuid | S | | → `integration_credentials` (assinatura do webhook). Só `own_app`. `ON DELETE SET NULL (app_secret_ref)` |
| `previous_app_secret_ref` | uuid | S | | → `integration_credentials`. App Secret anterior, aceito até o `revoked_at` dele, na janela de 24 h da rotação ([rotação e revogação](integracoes.md#rotação-e-revogação); proposta, ACE-43 item h; decidido em 25/11/2026). Só `own_app`. `ON DELETE SET NULL (previous_app_secret_ref)` |
| `verify_token_hash` | bytea | S | | SHA-256 do `hub.verify_token` do desafio `GET`. Só `own_app` |
| `status` | text | N | `'pending'` | [`connection_status`](estados-e-enums.md#registro-e-conexões) |
| `status_reason` | text | S | | Código estável (`PROVIDER_AUTH_REVOKED`...) |
| `quality_rating`, `messaging_limit_tier` | text | S | | Sincronizados da Meta |
| `connected_at`, `last_health_check_at` | timestamptz | S | | |
| `calling_status` | text | N | `'disabled'` | [`calling_status`](estados-e-enums.md#canais-e-mensagens). Controle operacional; só o `worker` muda (proposta, ADR 0027) |
| `voice_agent_ref` | text | S | | ID do agente do provider de voz deste número |
| `voice_agent_token_hash` | bytea | S | | SHA-256 do token que o provider envia ao `voice`. O token não é guardado |

Constraints: `UNIQUE (provider, phone_number_id) WHERE status <> 'archived'` (um número, um tenant); `UNIQUE (voice_agent_ref)`, `UNIQUE (voice_agent_token_hash)`; `CHECK (onboarding_mode = 'tech_provider' OR (app_secret_ref IS NOT NULL AND verify_token_hash IS NOT NULL) OR status = 'pending')`. Ativar ou pausar o agente no número é `kill_switches`, não coluna.

Resolução do webhook, por modo (proposta):

| Modo | URL | Assinatura e desafio | Resolução do tenant |
|---|---|---|---|
| `own_app` | `/webhooks/whatsapp/{channel_account_id}` | App secret e verify token da conta (`app_secret_ref`, `verify_token_hash`) | `resolve_channel_account(channel_account_id)` |
| `tech_provider` | Uma URL da plataforma | App secret e verify token da plataforma (Secret Manager) | Depois da assinatura, `resolve_whatsapp_number(phone_number_id)` com o `metadata.phone_number_id` de cada `change` do corpo. `waba_id` confere. Número desconhecido: descartado e contado |

## `channel_sessions`

Janela de atendimento de 24h por identidade e número (SYS-CH-04).

Módulo `channels` · Dados — · Retenção TRANSACIONAL · PK `(tenant_id, channel_account_id, contact_identity_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `contact_identity_id` | uuid | N | | → `contact_channel_identities` |
| `last_inbound_at` | timestamptz | N | | |
| `window_expires_at` | timestamptz | N | | `last_inbound_at + 24h`, sem extensão. Única regra de texto livre |
| `free_entry_expires_at` | timestamptz | S | | Janela de preço de entrada gratuita (CTWA, 72h). Usada só em custo (`pricing`), nunca na elegibilidade de envio |
| `entry_point` | text | S | | `organic`, `ctwa_ad` |

## `message_templates`

Template aprovado pela Meta (registro, sincronizado).

Módulo `channels` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `name` | text | N | | Nome na Meta |
| `language` | text | N | | `pt_BR`... |
| `category` | text | N | | `marketing`, `utility`, `authentication` |
| `provider_template_id` | text | S | | |
| `components` | jsonb | N | | Corpo com placeholders. Sem dado pessoal |
| `status` | text | N | `'draft'` | [`template_status`](estados-e-enums.md#canais-e-mensagens) |
| `rejection_reason` | text | S | | |
| `quality_score` | text | S | | |
| `last_synced_at` | timestamptz | S | | Exibido na tela (lição de template parado) |

Constraints: `UNIQUE (tenant_id, channel_account_id, name, language)`. A finalidade (handoff, lembrete...) é vínculo no release (`channels.template_bindings`), não coluna.

## `provider_event_dedup`

Dedup de webhook de provider. Gravada pelo `webhooks` na mesma transação de `inbound_events` e `outbox`.

Módulo `channels` · Dados — · Retenção OPERACIONAL (7 dias) · Append-only

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `provider` | text | N | | `whatsapp_cloud`, `google_calendar`, `meta_ads`, `asaas`, `autentique` |
| `channel_account_id` | uuid | S | | Nulo para provider sem conta de canal |
| `provider_event_id` | text | N | | Chave composta pelo `webhooks` (tabela abaixo) |
| `received_at` | timestamptz | N | now() | |

Constraints: `UNIQUE NULLS NOT DISTINCT (provider, channel_account_id, provider_event_id)`. Índice `(received_at)` para limpeza.

| `provider` | `channel_account_id` | `provider_event_id` |
|---|---|---|
| `whatsapp_cloud` | Conta resolvida | `{wamid}:{status}` para status; `{wamid}` para mensagem |
| `google_calendar` | Nulo | `{X-Goog-Channel-ID}:{X-Goog-Message-Number}`. O número é por canal de watch e começa em 1 em cada canal |
| `meta_ads` | Nulo | ID do evento ou `{object_id}:{time}:{field}` |
| `asaas` | Nulo | `id` do evento. Subcontas (P1) mandam eventos próprios; o formato e a unicidade entre contas estão em VER-56 |
| `autentique` | Nulo | ID do evento; formato e unicidade a confirmar em VER-58 |

## `inbound_events`

Evento normalizado recebido, antes de virar contato, conversa e mensagem.

Módulo `channels` · Dados PII e SAÚDE (no payload) · Retenção HORAS (payload apagado após `processed`) · Append-only, exceto `status`, `payload`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `kind` | text | N | | `message`, `status`, `template_status`, `account_update`, `reaction` |
| `provider_event_id` | text | N | | |
| `occurred_at` | timestamptz | N | | Hora do provider |
| `payload` | jsonb | S | | Normalizado. Nulo após o expurgo |
| `status` | text | N | `'received'` | `received`, `processed`, `discarded`, `failed` |
| `processed_at` | timestamptz | S | | |
| `error_code` | text | S | | |

Índice `(tenant_id, status, created_at)`.

## `pending_delivery_status`

Status de entrega que chegou antes do `wamid` ser gravado ([Backend, idempotência](../backend-e-modulos.md#idempotência)).

Módulo `channels` · Dados — · Retenção HORAS (`expires_at`)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `provider_message_id` | text | N | | |
| `delivery_state` | text | N | | [`delivery_state`](estados-e-enums.md#canais-e-mensagens) |
| `error_code` | text | S | | |
| `pricing` | jsonb | S | | Objeto `pricing` do status |
| `occurred_at` | timestamptz | N | | |
| `expires_at` | timestamptz | N | | |

Constraints: `UNIQUE (tenant_id, channel_account_id, provider_message_id, delivery_state)`.

## `media_objects`

Arquivo de mídia no GCS (`tenants/{tenant_id}/media/`).

Módulo `channels` · Dados SAÚDE (o arquivo pode ter) · Retenção MÍDIA

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `storage_path` | text | N | | Sem nome de pessoa no caminho |
| `kind` | text | N | | `audio`, `image`, `video`, `document`, `sticker` |
| `mime_type` | text | N | | |
| `size_bytes` | bigint | N | | |
| `sha256` | bytea | N | | |
| `origin` | text | N | | `inbound`, `outbound_upload`, `campaign_asset`, `outbound_tts`, `voice_sample`, `voice_consent` (os três últimos: proposta, ADR 0026) |
| `processing_state` | text | N | `'pending'` | `pending`, `ready`, `failed`, `unsupported` |
| `cost_micros` | bigint | N | 0 | Custo de transcrição ou descrição no `media-prepare`, em micros de USD. Soma no teto diário de LLM (proposta, ACE-45, [budgets](../agent-runtime.md#budgets-e-limites)) |
| `retention_until` | timestamptz | N | | Calculado da política do tenant |
| `purged_at` | timestamptz | S | | Objeto apagado; linha mantida |

Índice `(retention_until) WHERE purged_at IS NULL`.

Retenção por origem (proposta): `voice_sample` e `voice_consent` ficam no bucket `autosales-{env}-voice` e são BIOMETRIA. `voice_sample` é apagada quando o clone fica `ready` ou `failed`, teto de 7 dias; `voice_consent` é apagada junto com a voz (JUR-26).

## `whatsapp_rate_cards` (global)

Tabela de preço da Meta por mercado e categoria, para custo de mensagem (F-ANL-06).

Módulo `channels` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | PK |
| `market` | text | N | | Ex.: `BR` |
| `pricing_category` | text | N | | Mesmo enum de `messages.pricing_category` |
| `unit_price_micros` | bigint | N | | |
| `currency` | char(3) | N | | |
| `valid_from` | date | N | | |
| `valid_until` | date | S | | |

Constraints: `EXCLUDE USING gist (market WITH =, pricing_category WITH =, daterange(valid_from, valid_until) WITH &&)` (requer `btree_gist`).

## `conversations`

Thread com um contato num número.

Módulo `conversations` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts`. Cópia de `contact_channel_identities.contact_id`, na FK composta `(tenant_id, contact_identity_id, contact_id)` |
| `contact_identity_id` | uuid | N | | → `contact_channel_identities` |
| `channel_account_id` | uuid | N | | → `channel_accounts` |
| `state` | text | N | `'open'` | [`conversation_state`](estados-e-enums.md#conversa) (PRD 4.1) |
| `state_changed_at` | timestamptz | N | now() | |
| `ai_mode` | text | N | `'auto'` | `auto`, `paused`, `handoff`. Única fonte da pausa |
| `ai_mode_changed_at` | timestamptz | N | now() | |
| `ai_mode_changed_by_user_id` | uuid | S | | → `users` |
| `assignee_user_id` | uuid | S | | → `users`. Projeção do handoff aberto, gravada na mesma transação |
| `pinned_release_id` | uuid | S | | → `config_releases`. Pin de canary ([Configurações](../configuracoes/ciclo-de-vida.md)) |
| `last_message_at` | timestamptz | S | | Projeção síncrona de `messages` (esta coluna e as três abaixo), gravada com a mensagem |
| `last_inbound_at`, `last_outbound_at` | timestamptz | S | | Para exibição. A janela de 24h lê `channel_sessions`, não esta coluna |
| `awaiting_reply_since` | timestamptz | S | | Inbound sem resposta. Base de "conversa sem resposta" na fila de trabalho |
| `turn_lease_until` | timestamptz | S | | Lease do turno do agente ([Agent runtime](../agent-runtime.md#debounce-de-mensagens)) |
| `turn_lease_owner` | text | S | | Dono da lease. Toda escrita do turno confere o dono; assumir a conversa limpa a coluna (proposta, ACE-35, [Agent runtime](../agent-runtime.md#lease-com-dono-e-teto-do-turno)) |
| `turn_waiting_since` | timestamptz | S | | Turno estacionado pelo limite da clínica, à espera de ser acordado (proposta, ACE-34, [Agent runtime](../agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)) |
| `version` | int | N | 1 | |

Constraints: `UNIQUE (tenant_id, channel_account_id, contact_identity_id)`; `UNIQUE (tenant_id, id, channel_account_id)` (alvo da FK composta de `messages`); `UNIQUE (tenant_id, id, contact_id)` (alvo da FK composta de `attribution_touches`); `CHECK ((ai_mode = 'handoff') OR assignee_user_id IS NULL)`.
Índices: `(tenant_id, last_message_at DESC)` (lista do inbox); `(tenant_id, assignee_user_id) WHERE ai_mode = 'handoff'`; `(tenant_id, awaiting_reply_since) WHERE awaiting_reply_since IS NOT NULL`; `(tenant_id, contact_id)`; `(tenant_id, turn_lease_until) WHERE turn_lease_until IS NOT NULL` (contagem de turnos simultâneos da clínica, DEC-61); `(tenant_id, turn_waiting_since) WHERE turn_waiting_since IS NOT NULL` (próximo turno estacionado da clínica, proposta).

Etiquetas não ficam na conversa: são do contato (`contact_tags`). Classificação de desfecho fica na oportunidade.

## `messages`

Metadado de cada mensagem, de entrada e de saída. O texto fica em `message_contents`.

Módulo `conversations` (só ele grava; resultado de envio e status de entrega vêm de `channels.public` e são gravados por `conversations.public`, [Backend](../backend-e-modulos.md#regras-de-dependência)) · Dados — · Retenção TRANSACIONAL · Particionamento: ver [Volume, particionamento e expurgo](../modelo-de-dados.md#volume-particionamento-e-expurgo)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `channel_account_id` | uuid | N | | Cópia de `conversations.channel_account_id` para a chave de dedup, na FK composta `(tenant_id, conversation_id, channel_account_id)` |
| `direction` | text | N | | `inbound`, `outbound` |
| `sender_type` | text | N | | [`actor_type`](estados-e-enums.md#atores): `contact`, `agent`, `staff`, `system`, mais `automation` |
| `sender_user_id` | uuid | S | | → `users`, quando `staff` |
| `content_type` | text | N | | [`message_content_type`](estados-e-enums.md#canais-e-mensagens) |
| `media_object_id` | uuid | S | | → `media_objects` |
| `message_template_id` | uuid | S | | → `message_templates` |
| `reply_to_message_id` | uuid | S | | Sem FK (pode ter sido expurgado) |
| `provider_message_id` | text | S | | `wamid` |
| `occurred_at` | timestamptz | N | | Hora do provider (inbound) ou do envio |
| `turn_id` | uuid | S | | → `agent_turns`. Inbound: turno que a consumiu. Outbound: turno que a gerou |
| `block_index` | smallint | S | | Ordem na resposta em partes (F-IAG-04) |
| `outbound_key` | text | S | | Chave determinística do envio (turno, job ou ação do console) |
| `send_state` | text | S | | [`send_state`](estados-e-enums.md#canais-e-mensagens). Só outbound |
| `send_lease_until` | timestamptz | S | | Prazo da tentativa em `sending`. Antes dele, retry não marca `ambiguous` (proposta, ACE-35, [backend](../backend-e-modulos.md#idempotência)) |
| `block_reason` | text | S | | Código da elegibilidade negada (F-PRV-01) |
| `delivery_state` | text | S | | [`delivery_state`](estados-e-enums.md#canais-e-mensagens). Só outbound |
| `delivery_error_code` | text | S | | |
| `delivery_updated_at` | timestamptz | S | | |
| `pricing_category` | text | S | | Do objeto `pricing` da Meta |
| `pricing_billable` | boolean | S | | |
| `config_release_id` | uuid | S | | → `config_releases`. Release usado na checagem de envio |
| `content_purged_at` | timestamptz | S | | `message_contents` apagado |

Constraints: `UNIQUE (tenant_id, channel_account_id, provider_message_id) WHERE provider_message_id IS NOT NULL`; `UNIQUE (tenant_id, id, occurred_at)` (alvo da FK composta de `message_contents`); `UNIQUE (tenant_id, outbound_key) WHERE outbound_key IS NOT NULL`; `CHECK (direction = 'outbound' OR (send_state IS NULL AND delivery_state IS NULL))`.
Índices: `(tenant_id, conversation_id, occurred_at DESC, id DESC)` (`id` desempata o mesmo segundo, [agent runtime](../agent-runtime.md#debounce-de-mensagens)); `(tenant_id, conversation_id) WHERE direction = 'inbound' AND turn_id IS NULL` (pendentes do turno); `(tenant_id, send_state) WHERE send_state IN ('sending','ambiguous')`.

## `message_contents`

Conteúdo da mensagem. Separado para que o expurgo seja `DELETE` em tabela própria, sem reescrever `messages`, e para limitar quem lê conteúdo.

Módulo `conversations` · Dados SAÚDE · Retenção CONTEÚDO · PK `(tenant_id, message_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `message_id` | uuid | N | | → `messages`, na FK composta `(tenant_id, message_id, occurred_at)` com `ON UPDATE CASCADE` (a saída grava a hora do envio depois do insert) |
| `body` | text | S | | Texto ou legenda |
| `transcript` | text | S | | Transcrição de áudio |
| `media_description` | text | S | | Descrição de imagem ou leitura de PDF |
| `template_variables` | jsonb | S | | Valores das variáveis do template |
| `occurred_at` | timestamptz | N | | Cópia de `messages.occurred_at`. Relógio da retenção |

Índice `(tenant_id, occurred_at)` para o expurgo. Busca por texto de mensagem fica fora do P0 (DEC-40, 10/11/2026): exigiria índice sobre conteúdo sensível.

## `conversation_read_cursors`

Última leitura por usuário e conversa (F-ATD-02).

Módulo `conversations` · Dados — · Retenção TRANSACIONAL · PK `(tenant_id, conversation_id, user_id)`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `user_id` | uuid | N | | → `users` |
| `last_read_at` | timestamptz | N | | Não lidas: inbound com `occurred_at > last_read_at` |
| `updated_at` | timestamptz | N | now() | |

## `handoffs`

Cada ciclo de transferência para humano. Append-only por ciclo: devolver fecha o ciclo, não apaga quem assumiu (lição da v0, ACE-11). Base de F-ANL-04.

Módulo `conversations` · Dados SAÚDE (`summary`) · Retenção TRANSACIONAL (`summary` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `status` | text | N | `'open'` | [`handoff_status`](estados-e-enums.md#conversa) |
| `reason_code` | text | N | | [`handoff_reason`](estados-e-enums.md#conversa) |
| `requested_by_type` | text | N | | [`actor_type`](estados-e-enums.md#atores): `agent`, `staff`, `contact`, `system` |
| `requested_by_user_id` | uuid | S | | → `users` |
| `summary` | text | S | | Contexto deixado pelo agente |
| `turn_id` | uuid | S | | → `agent_turns` |
| `assigned_user_id` | uuid | S | | → `users` |
| `assigned_at` | timestamptz | S | | |
| `closed_at` | timestamptz | S | | |
| `closed_by_user_id` | uuid | S | | → `users` |
| `close_reason` | text | S | | `returned_to_agent`, `auto_returned`, `resolved_by_staff`, `opt_out` |
| `return_note` | text | S | | Nota ao devolver. CONTEÚDO |

Constraints: `UNIQUE (tenant_id, conversation_id) WHERE status <> 'closed'` (um ciclo aberto por conversa). Índices `(tenant_id, assigned_user_id, assigned_at)`; `(tenant_id, status) WHERE status <> 'closed'`.

## `call_sessions`

Ligação de voz atendida ou feita pelo agente (proposta, [ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-28, PROJ-5).

Módulo `conversations` · Dados PII · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `conversation_id` | uuid | N | | → `conversations` |
| `direction` | text | N | | [`call_direction`](estados-e-enums.md#canais-e-mensagens) |
| `provider` | text | N | | `elevenlabs` |
| `provider_call_id` | text | N | | ID da conversa no provider |
| `meta_call_id` | text | S | | WACID, quando o provider repassa |
| `status` | text | N | | [`call_status`](estados-e-enums.md#canais-e-mensagens) |
| `call_message_id` | uuid | S | | → `messages` (`content_type = call`): cartão na conversa. Transcrito em `message_contents.transcript`, resumo em `message_contents.body` |
| `turn_id` | uuid | S | | → `agent_turns` (`kind = call`). Release, `effective_hash` e custo de LLM ficam no turno. Nulo só antes da primeira fala (ligação feita pelo agente e não atendida, PROJ-6) |
| `voice_ref` | text | N | | `preset:<key>` ou `clone:<id>` usado |
| `started_at`, `answered_at`, `ended_at` | timestamptz | S | | |
| `duration_s` | int | S | | |
| `end_reason` | text | S | | `completed`, `agent_end_call`, `handoff`, `max_duration`, `not_eligible`, `provider_error`, `timeout` |
| `handoff_id` | uuid | S | | → `handoffs` |
| `cost_micros` | bigint | N | 0 | Só o provider de voz (minutos). O LLM da ligação, inclusive o resumo, fica em `agent_turns.cost_micros` do turno |
| `cost_currency` | char(3) | N | `'USD'` | |
| `provider_data_deleted_at` | timestamptz | S | | Conversa apagada no provider |

Constraints: `UNIQUE (tenant_id, provider, provider_call_id)`; `CHECK (status NOT IN ('in_progress','completed') OR turn_id IS NOT NULL)`. Índice parcial `(tenant_id) WHERE status = 'in_progress'` (limite de ligações simultâneas). A ligação toma a lease da conversa; o turno de texto espera o `call-ended`. Contato e número vêm da conversa. Ligação sem caller id resolvido não abre sessão ([ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), item 4).

## `call_permissions` (PROJ-6, proposta)

Permissão da Meta para a empresa ligar para um contato, por número ([ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). Módulo `channels` · Dados PII · Retenção TRANSACIONAL. Colunas: `channel_account_id` → `channel_accounts`, `contact_identity_id` → `contact_channel_identities`, `kind` (`temporary`, `permanent`), `status` ([`call_permission_status`](estados-e-enums.md#canais-e-mensagens)), `source` (`request_accepted`, `callback`, `profile`), `granted_at`, `expires_at`, `consecutive_missed smallint NOT NULL DEFAULT 0`. `UNIQUE (tenant_id, channel_account_id, contact_identity_id)`. Duas não atendidas seguidas suspendem novas ligações antes de a Meta revogar com 4.
