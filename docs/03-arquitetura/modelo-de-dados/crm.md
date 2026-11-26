# CRM

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  contacts ||--o{ contact_channel_identities : "identidades"
  contacts ||--o{ contact_tags : "etiquetado"
  tags ||--o{ contact_tags : "aplicada"
  funnels ||--o{ funnel_stages : "etapas"
  contacts ||--o{ opportunities : "episódios"
  funnel_stages ||--o{ opportunities : "na etapa"
  opportunities ||--o{ opportunity_state_history : "timeline"
  opportunities }o--o| appointments : "consulta atual"
  opportunities }o--o| attribution_touches : "origem"
  contacts ||--o{ notes : "notas"
  contacts ||--o{ work_items : "pendências"
  appointments ||--o{ survey_responses : "pesquisa"
```

## `contacts`

A pessoa do outro lado: lead, paciente ou não-paciente. Coleta mínima (PRD 10.2, DEC-10, 10/11/2026). Campo extra só por tenant em `privacy.contact_optional_fields`, com base legal; observações vão para `notes` (SAÚDE). Sem CPF, RG e endereço: entram só por ADR próprio com finalidade e campo cifrado (JUR-05, 10/11/2026, [ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md)).

Módulo `crm` · Dados PII · Retenção TRANSACIONAL; eliminação por pedido do titular anonimiza (abaixo)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `display_name` | text | S | | Nome de preferência |
| `name_source` | text | S | | `contact_stated`, `staff`, `provider_profile` |
| `contact_type` | text | N | `'prospect'` | `prospect`, `non_patient`, `test` |
| `non_patient_reason` | text | S | | `supplier`, `job_applicant`, `sales_pitch`, `other` |
| `birth_date` | date | S | | Só com `privacy.contact_optional_fields` contendo `birth_date` (DEC-10) |
| `city` | text | S | | Idem, com `city` |
| `first_seen_at` | timestamptz | N | | |
| `anonymized_at` | timestamptz | S | | |
| `version` | int | N | 1 | |

Constraints: `CHECK ((contact_type = 'non_patient') = (non_patient_reason IS NOT NULL))`.
Índices: `(tenant_id, lower(display_name) text_pattern_ops)`; `gin (display_name gin_trgm_ops)` para busca parcial (requer `pg_trgm`); `(tenant_id, birth_date) WHERE birth_date IS NOT NULL` (aniversários).

"Paciente" não é coluna: é quem tem agendamento `attended`. Opt-out não é coluna: é `contact_consents`. E-mail do contato, quando `privacy.contact_optional_fields` contém `email`, é identidade `provider = 'email'` em `contact_channel_identities`.

Anonimização (F-PRV-05), executada pela task `contact-anonymize` no `worker` ([composições](../backend-e-modulos.md#regras-de-dependência)), numa transação por contato, nesta ordem:

1. Apaga `channel_sessions` e `test_allowlist_entries` das identidades do contato.
2. Anonimiza as identidades sem apagá-las (`conversations.contact_identity_id` aponta para elas): `external_id_ciphertext`, `display_hint`, `provider_profile_name` nulos; `external_id_hash` trocado por valor aleatório; `status = 'archived'`.
3. Apaga `message_contents` das conversas do contato e marca `messages.content_purged_at`. Marca `retention_until = now()` nos `media_objects` dessas mensagens (`messages.media_object_id`) ainda sem `purged_at`, por `channels.public`. Na execução seguinte, em até 24 h, o `retention-purge` apaga o objeto do bucket e grava `purged_at` ([retenção](../dados-e-tenancy.md#retenção)). Com o expurgo ainda em `report_only`, o objeto só sai quando ele passa a `purge`, o que acontece antes de entrarem dados reais (MS-38) (decidido em 25/11/2026).
4. Apaga `notes` do contato, dos agendamentos e das oportunidades dele, `agent_memory` das conversas dele e `survey_responses` dos agendamentos dele; anula `reply_suggestions.text`, `tool_calls.arguments` e `result` dos turnos das conversas, `handoffs.summary` e `return_note`, `opportunities.objection`, `work_items.resolution_note`.
5. Anula `display_name`, `birth_date`, `city`; grava `anonymized_at`.

Metadados e contagens ficam, ligados ao contato anônimo. Mensagem nova do mesmo número cria identidade e contato novos.

## `contact_channel_identities`

Como alcançar o contato num canal. Telefone nunca é chave.

Módulo `crm` · Dados PII · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `provider` | text | N | | `whatsapp`, `web_chat`, `email` |
| `external_id_hash` | bytea | N | | HMAC do valor canônico (E.164 com nono dígito; e-mail minúsculo) |
| `external_id_ciphertext` | bytea | S | | Valor como o provider entrega (`wa_id` sem normalizar), cifrado. Usado no envio. Nulo só após anonimização |
| `display_hint` | text | S | | Últimos 4 dígitos. Busca curta e exibição mascarada |
| `provider_profile_name` | text | S | | Nome do perfil no WhatsApp |
| `status` | text | N | `'active'` | `active`, `archived` |

Constraints: `UNIQUE (tenant_id, provider, external_id_hash)`; `CHECK (status = 'archived' OR external_id_ciphertext IS NOT NULL)`; `UNIQUE (tenant_id, id, contact_id)` (alvo da FK composta de `conversations`). Índice `(tenant_id, contact_id)`; `(tenant_id, display_hint)`.

## `tags` e `contact_tags`

Etiquetas livres da clínica, aplicadas ao contato (F-ATD-10). Estado e desfecho não são etiqueta.

Módulo `crm` · Dados — · Retenção TRANSACIONAL

| Tabela | Colunas | Constraints |
|---|---|---|
| `tags` | `name text`, `tone text` (token do design system), `status` (`registry_status`) | `UNIQUE (tenant_id, lower(name)) WHERE status = 'active'` |
| `contact_tags` | `contact_id` → `contacts`, `tag_id` → `tags`, `applied_by_user_id` → `users`, `applied_at`. Só a equipe aplica etiqueta | PK `(tenant_id, contact_id, tag_id)`; índice `(tenant_id, tag_id)` |

## `funnels` e `funnel_stages`

Funis da clínica (registro, F-CRM-03). Cada etapa mapeia para um estado canônico de oportunidade. O quadro mostra etapas; regras usam `opportunities.state`.

Módulo `crm` · Dados — · Retenção TRANSACIONAL

| Tabela | Coluna | Tipo | Nulo | Nota |
|---|---|---|---|---|
| `funnels` | `name` | text | N | |
| | `position` | smallint | N | |
| | `status` | text | N | `registry_status` |
| `funnel_stages` | `funnel_id` | uuid | N | → `funnels` |
| | `name` | text | N | |
| | `position` | smallint | N | |
| | `canonical_state` | text | N | Um valor de [`opportunity_state`](estados-e-enums.md#oportunidade) |
| | `status` | text | N | `registry_status` |

Constraints: `UNIQUE (tenant_id, funnel_id, position) DEFERRABLE INITIALLY DEFERRED` (reordenar numa transação). Todo funil ativo tem etapa ativa para `new`, `engaged`, `booked`, `attended` e `lost`: validado no caso de uso. Funil de entrada: `crm.intake_funnel_id` no release, resolvido no entrypoint e passado a `crm.public.upsert_contact()`, que abre a oportunidade nesse funil quando o contato não tem oportunidade aberta e não é `non_patient` (contato novo ou que volta depois de oportunidade terminal). Sem valor publicado, o `crm` usa o funil ativo de menor `position`, que no tenant novo é o funil padrão (decidido em 25/11/2026).

Quando o estado muda, a oportunidade vai para a etapa ativa de menor `position` com o primeiro `canonical_state` da lista que o funil tiver. O cartão mostra o estado real, mesmo numa etapa de fallback. Funil padrão criado com o tenant pelo caso de uso idempotente `crm.public.ensure_default_funnel()` (só cria se o tenant não tem funil), composto no entrypoint da criação do tenant e chamado pelo job `seed` no tenant demo (decidido em 25/11/2026): uma etapa para cada estado de `new`, `engaged`, `qualified`, `booked`, `attended`, `won` e `lost`, nessa ordem. Motivo: são os cinco estados obrigatórios mais os dois marcos que a clínica acompanha no quadro (`qualified`, marco de F-ANL-05; `won`, desfecho após a avaliação). Os demais estados caem em fallback por esta tabela e o cartão mostra o estado real. Os nomes exibidos das etapas são texto de produto, definidos em [UX e interface](../ux-e-interface.md). Restrições aceitas em DEC-06 (10/11/2026): estado canônico fixo com etapas de exibição configuráveis, etapas obrigatórias, uma oportunidade aberta por contato, `won` só após comparecimento, sem arraste para etapas de agenda.

| Estado | Busca de etapa |
|---|---|
| `new`, `engaged`, `booked`, `attended`, `lost` | O próprio (obrigatório) |
| `qualified` | `qualified` → `engaged` |
| `scheduling` | `scheduling` → `qualified` → `engaged` |
| `attendance_confirmed` | `attendance_confirmed` → `booked` |
| `no_show`, `cancelled` | O próprio → `scheduling` → `qualified` → `engaged` |
| `won` | `won` → `attended` |

## `opportunities`

Episódio comercial: do primeiro contato até virar consulta (e tratamento) ou se perder. Dono da state machine do PRD 4.2, com os desvios em [Oportunidade](estados-e-enums.md#oportunidade).

Módulo `crm` · Dados SAÚDE (`objection`, texto livre) · Retenção TRANSACIONAL (`objection` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts` |
| `stage_id` | uuid | N | | → `funnel_stages`. O funil é o da etapa |
| `state` | text | N | `'new'` | [`opportunity_state`](estados-e-enums.md#oportunidade) |
| `state_changed_at` | timestamptz | N | now() | Projeção síncrona de `opportunity_state_history` |
| `lost_reason` | text | S | | [`lost_reason`](estados-e-enums.md#oportunidade). Exigido em `lost`. `not_a_patient` só pela classificação de não-paciente (`classify_outcome`), na mesma transação que marca o contato (decidido em 25/11/2026) |
| `service_interest_id` | uuid | S | | → `services` |
| `estimated_value_minor` | bigint | S | | |
| `currency` | char(3) | N | `'BRL'` | |
| `objection` | text | S | | |
| `expected_close_on` | date | S | | |
| `owner_user_id` | uuid | S | | → `users` |
| `origin_touch_id` | uuid | S | | → `attribution_touches` |
| `current_appointment_id` | uuid | S | | → `appointments`. Projeção eventual, gravada pelo consumidor de `appointment.*` |
| `qualified_at` | timestamptz | S | | Primeira entrada em `qualified` ou estado posterior. Não volta a nulo. Projeção síncrona de `opportunity_state_history` |
| `priority_score` | smallint | S | | 0 a 100 (F-ATD-15) |
| `priority_rule_version` | text | S | | Regra documentada que calculou |
| `closed_at` | timestamptz | S | | Em `won` e `lost`. Projeção síncrona de `opportunity_state_history` |
| `version` | int | N | 1 | |

Constraints: `UNIQUE (tenant_id, id, contact_id)` (alvo da FK composta de `appointments`); `UNIQUE (tenant_id, contact_id) WHERE state NOT IN ('won','lost')` (uma oportunidade aberta por contato, em qualquer funil); `CHECK ((state = 'lost') = (lost_reason IS NOT NULL))`; `CHECK (estimated_value_minor IS NULL OR estimated_value_minor >= 0)`.
Índices: `(tenant_id, stage_id)` (quadro: as etapas do funil); `(tenant_id, state, state_changed_at)` (inatividade, relatórios); `(tenant_id, priority_score DESC) WHERE state NOT IN ('won','lost')`.

Migrações (decidido em 25/11/2026): a tabela nasce no MS-14, já com o `UNIQUE (tenant_id, id, contact_id)`, e sem `current_appointment_id` nem `origin_touch_id`. O MS-21, que cria `appointments`, acrescenta `current_appointment_id` com a FK composta. O MS-22, que cria `attribution_touches`, acrescenta `origin_touch_id` com a FK composta. Cada FK entra em duas etapas (`NOT VALID` e `VALIDATE`; [ambientes e deploy](../../04-infra/ambientes-e-deploy.md#migrações)). É a regra de coluna para tabela de outro milestone, caso (1) ([convenções](../modelo-de-dados.md#convenções-deste-schema)).

## `opportunity_state_history`

Timeline de estado e etapa com ator, horário e causa (F-CRM-05). Fica junto da oportunidade; `domain_events` tem retenção menor.

Módulo `crm` · Dados — · Retenção TRANSACIONAL · Append-only

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `opportunity_id` | uuid | N | | → `opportunities` |
| `from_state`, `to_state` | text | S / N | | |
| `from_stage_id`, `to_stage_id` | uuid | S | | → `funnel_stages` |
| `actor_type` | text | N | | [`actor_type`](estados-e-enums.md#atores): `agent`, `staff`, `system` |
| `actor_user_id` | uuid | S | | → `users` |
| `cause_event_id` | uuid | S | | ID do `domain_events` que causou |
| `occurred_at` | timestamptz | N | | |

Índice `(tenant_id, opportunity_id, occurred_at)`.

## `notes`

Nota livre da equipe sobre contato, agendamento ou oportunidade.

Módulo `crm` · Dados SAÚDE · Retenção CONTEÚDO

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | S | | → `contacts` |
| `appointment_id` | uuid | S | | → `appointments` |
| `opportunity_id` | uuid | S | | → `opportunities` |
| `body` | text | N | | Fora de log, prompt de marketing, CAPI e integrações |
| `author_user_id` | uuid | S | | → `users` |

Constraints: `CHECK (num_nonnulls(contact_id, appointment_id, opportunity_id) = 1)`. Índices por cada FK.

Nota do agendamento é uma nota com `appointment_id`; o agendamento não tem coluna de texto livre.

## `work_items`

Fila de trabalho (F-ATD-16): o que precisa de ação humana. Criada por consumidores de eventos de `conversations`, `channels` (conexão do WhatsApp quebrada, envio ambíguo), `scheduling`, `integrations`, por job de confirmação e pelo cron `unanswered-sweep` (conversa sem resposta, DEC-74).

Módulo `crm` · Dados — (`resolution_note` em SAÚDE) · Retenção TRANSACIONAL (`resolution_note` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `kind` | text | N | | [`work_item_kind`](estados-e-enums.md#crm) |
| `status` | text | N | `'open'` | `open`, `done`, `dismissed`, `expired` |
| `priority` | smallint | N | | Derivada do tipo ([UX, Operar](../ux-e-interface/inventario-de-telas.md#operar)) |
| `dedup_key` | text | N | | Ex.: `attendance_confirmation:{appointment_id}` |
| `contact_id` | uuid | S | | → `contacts` |
| `conversation_id` | uuid | S | | → `conversations` |
| `appointment_id` | uuid | S | | → `appointments` |
| `handoff_id` | uuid | S | | → `handoffs` |
| `channel_account_id` | uuid | S | | → `channel_accounts` (conexão quebrada) |
| `calendar_connection_id` | uuid | S | | → `calendar_connections` (conexão quebrada) |
| `ad_account_connection_id` | uuid | S | | → `ad_account_connections` (conexão quebrada, P1) |
| `due_at` | timestamptz | S | | |
| `assignee_user_id` | uuid | S | | → `users` |
| `resolution` | text | S | | `confirmed`, `rescheduled`, `cancelled`, `no_answer`, `resolved`, `other` |
| `resolution_note` | text | S | | |
| `resolved_by_user_id` | uuid | S | | → `users` |
| `resolved_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, dedup_key) WHERE status = 'open'`; `CHECK (num_nonnulls(channel_account_id, calendar_connection_id, ad_account_connection_id) <= 1)`. Índice `(tenant_id, status, priority, created_at) WHERE status = 'open'`.

Ordem de criação (decidido em 25/11/2026; regra geral nas [convenções do schema](../modelo-de-dados.md#convenções-deste-schema)). O MS-14 cria a tabela com as FKs para tabelas que já existem (`contact_id`, `assignee_user_id`, `resolved_by_user_id`) e com `kind` sem CHECK. `channel_account_id` (MS-11) e `calendar_connection_id` (MS-20) nascem anuláveis com a tabela, porque esses milestones não têm ordem com o MS-14 (`soft_depends_on`); a FK composta de cada uma é criada por quem fechar por último entre o MS-14 e o dono da tabela de destino. `conversation_id` (MS-12), `handoff_id` (MS-13), `appointment_id` (MS-21) e `ad_account_connection_id` (MS-51) vêm de milestones posteriores: cada um acrescenta a coluna com a FK composta. O CHECK `num_nonnulls` nasce no MS-14 com as duas colunas de conexão que já existem e é refeito no MS-51. O primeiro milestone que produz um tipo cria o CHECK de `kind` ([`work_item_kind`](estados-e-enums.md#crm)), e cada um dos seguintes o refaz com o seu tipo.

Itens se fecham sozinhos quando a causa some (handoff fechado, reconciliação resolvida): `status = done`, `resolution = resolved`.

## `survey_responses`

Pesquisa de satisfação após a consulta (F-AUT-09). P0 lançamento (PROJ-4), desligada por padrão (DEC-23, 10/11/2026). Gate `module.relationship`.

Módulo `crm` · Dados SAÚDE (`comment`) · Retenção TRANSACIONAL (`comment` em CONTEÚDO)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `appointment_id` | uuid | N | | → `appointments`. O contato é o do agendamento |
| `sent_message_id` | uuid | S | | → `messages` |
| `score` | smallint | S | | `CHECK (score BETWEEN 0 AND 10)` |
| `comment` | text | S | | |
| `sent_at` | timestamptz | N | | |
| `answered_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, appointment_id)`.
