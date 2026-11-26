# Modelo de dados

Schema completo do Postgres (Cloud SQL, PostgreSQL 16) da plataforma `autosales`, desenhado do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Este índice e os arquivos em [`modelo-de-dados/`](modelo-de-dados/) são a fonte de verdade das tabelas, colunas, estados e índices. Aqui ficam princípios, convenções, classificação, mapa de contextos, volume e pendências; as tabelas ficam num arquivo por contexto, e os valores de enum e as state machines em [Estados e enums](modelo-de-dados/estados-e-enums.md).

Estado: **aceito** como fonte do schema, com os desvios do PRD 5.2, em ACE-03 (10/11/2026). Base: PRD seções 2, 4 e 5, [Catálogo de features](../02-requisitos/catalogo-de-features.md) e [Configurações](configuracoes.md).

Fora daqui:

| Assunto | Documento |
|---|---|
| Convenções gerais, RLS, papéis de banco, funções cross-tenant, realtime, política de retenção | [Dados e tenancy](dados-e-tenancy.md) |
| Conteúdo e validação do documento de configuração (JSONB do release) | [Configurações](configuracoes.md) |
| Módulos e regras de dependência | [Backend e módulos](backend-e-modulos.md) |
| Rótulo e tom de cada estado na interface | [UX e interface](ux-e-interface/vocabulario-de-estados.md) |

## Princípios

1. O modelo nasce dos [problemas](../02-requisitos/catalogo-de-features.md#problemas-que-o-produto-resolve) e das features, não do schema da v0.
2. Nome coincide com a v0 só quando vem do PRD ou do provedor (`conversations`, `messages`, `appointments`, `opportunities`, `message_templates`). O conteúdo e os estados são outros.
3. Uma fonte de verdade por fato. Toda cópia denormalizada é marcada como projeção e diz de que tipo é: **síncrona** (gravada na mesma transação da fonte) ou **eventual** (gravada por consumidor idempotente de evento via outbox, com `consumer_dedup`, e reconciliada a partir da fonte). Decisão de negócio lê a fonte, nunca a projeção eventual.
4. Conteúdo separado de metadado. Texto de mensagem, notas, argumentos de tool e memória do agente ficam em colunas ou tabelas próprias, com retenção própria. O metadado sobrevive ao expurgo do conteúdo.
5. Nada é apagado fisicamente em uso normal. Registro vai para `archived`; agendamento vai para `cancelled`. Exclusão física só no expurgo de retenção, no pedido do titular e na eliminação do tenant.
6. Estados em inglês, `text` + `CHECK`, alinhados às state machines do PRD 4. Desvios estão marcados.

## Convenções deste schema

Complementam as [convenções gerais](dados-e-tenancy.md#convenções-prd-51).

| Item | Regra |
|---|---|
| Schema | `autosales` |
| Colunas padrão de tabela de tenant | `tenant_id uuid NOT NULL`, `id uuid NOT NULL`, `created_at timestamptz NOT NULL DEFAULT now()`, `updated_at timestamptz NOT NULL DEFAULT now()` (trigger `set_updated_at`). Omitidas nas tabelas abaixo. Tabela append-only não tem `updated_at` |
| PK | `PRIMARY KEY (tenant_id, id)`. `id` é UUIDv7 gerado na aplicação, sem default no banco. A PK composta é o alvo das FKs compostas, sem índice extra. Onde há busca por `id` sem tenant (resolução de webhook), há também `UNIQUE (id)`, indicado na tabela |
| FK | Notação `→ tabela`: FK composta `(tenant_id, coluna) REFERENCES tabela (tenant_id, id)`. Referência a outro tenant falha no banco. `ON DELETE` padrão (`NO ACTION`); a eliminação do tenant apaga em ordem de dependência |
| FK e retenção | Proibida FK para linha que pode ser apagada fisicamente enquanto quem aponta ainda existe, salvo `ON DELETE SET NULL (coluna)` (PG16: a lista de colunas evita anular `tenant_id`). Sem isso, a coluna guarda só o ID, sem FK, e a nota diz "Sem FK". Senão o expurgo falha na FK. Quais expurgos apagam linha com o tenant ativo: [Dados e tenancy, retenção](dados-e-tenancy.md#retenção). A eliminação do tenant apaga as tabelas em ordem de dependência e não conta para esta regra; `clinical_notes`, `patient_documents` e `procedure_consents` ficam fora até JUR-24, JUR-25 e JUR-22 fixarem a guarda (prontuário tem mínimo de 20 anos) |
| Coluna para tabela de outro milestone | Dois casos (decidido em 25/11/2026). (1) Destino criado em milestone posterior: a tabela nasce no milestone que a cria sem as colunas que apontam para tabela criada depois. O milestone que cria a tabela de destino acrescenta a coluna, a FK composta (`ADD CONSTRAINT ... NOT VALID` e depois `VALIDATE CONSTRAINT`) e os índices que citam a coluna. Valor de enum (`CHECK`) ou `kind` entra no milestone que o produz, pela troca de `CHECK` em duas etapas ([deploy](../04-infra/ambientes-e-deploy.md#migrações)). Casos hoje: `scheduled_jobs` (MS-06), `work_items` (MS-14), `opportunities.current_appointment_id` e `origin_touch_id` (MS-14; [`opportunities`](modelo-de-dados/crm.md#opportunities)), `config_releases.eval_run_id` (MS-16) e `kill_switches.campaign_id` (MS-53). (2) Milestones sem ordem entre si, ligados por `soft_depends_on`: a coluna nasce anulável com a tabela, e a FK é criada por quem fechar por último entre os dois, como no `validate_refs` da [validação da configuração](configuracoes/validacao-segredos-e-auditoria.md#validação); até lá a coluna fica nula. Casos hoje: colunas do MS-12 e do MS-14 que apontam para tabelas do MS-10 (ex.: `conversations.pinned_release_id` → `config_releases`), `work_items.channel_account_id` (MS-11) e `work_items.calendar_connection_id` (MS-20) |
| FK para `users` | `→ users` é FK simples para `users(id)` (tabela global) |
| Lista de IDs (`uuid[]`) | Sem FK por elemento. Só onde a referência é revalidada na hora do uso ou faz parte de linha imutável. A nota da coluna diz quem valida, o que acontece com ID que deixou de valer e o índice GIN, se há busca pelo elemento. Fora desses casos, tabela de junção com FK composta |
| Tabela global | Sem `tenant_id`. PK `id`. Indicada no título |
| Enum | `text` + `CHECK (col IN (...))`. Valores listados em [Estados e enums](modelo-de-dados/estados-e-enums.md) |
| Ator | Coluna `<prefixo>_type` com subconjunto de [`actor_type`](modelo-de-dados/estados-e-enums.md#atores) + `<prefixo>_user_id` → `users`, preenchido quando o ator é `staff` ou `platform_user`. Coluna que só aceita pessoa do console tem só `<prefixo>_user_id` |
| Dinheiro | `bigint` em unidade menor (`*_minor`) + `currency char(3)`. Custo de LLM em `*_micros` (milionésimos da unidade) + moeda, porque um turno custa fração de centavo |
| Percentual sobre valor monetário | `int` em basis points (`*_bps`, 100 = 1%), com `CHECK` entre 0 e 10000. Não vale para `config_deployments.canary_percent`, que é percentual inteiro de tráfego (proposta, [ADR 0030](../adr/0030-precificacao-por-procedimento.md), ACE-30) |
| Hash de busca | `bytea`, HMAC-SHA256 com chave do ambiente sobre o valor normalizado ([Dados e tenancy](dados-e-tenancy.md#convenções-prd-51)) |
| Valor cifrado | `bytea`, envelope com a chave `pii-fields` ([Segurança](seguranca-e-lgpd.md#segredos-e-credenciais)) |
| Concorrência otimista | `version int NOT NULL DEFAULT 1` onde indicado. `UPDATE ... WHERE version = :v` |
| Cópia de coluna do pai | Coluna que repete um valor do pai (para índice ou unique) entra na FK composta: `(tenant_id, pai_id, coluna) REFERENCES pai (tenant_id, id, coluna)`, com `UNIQUE (tenant_id, id, coluna)` no pai como alvo. O banco impede a divergência; não há checagem no caso de uso. Sem índice ou unique que precise dela, a coluna não é criada e a leitura faz o join. Fora da regra: tabela com vários sujeitos opcionais (`work_items`, `scheduled_jobs`), foto do momento (`patient_documents.service_id`, `appointments.timezone`) e tabela proposta que fecha no desenho do milestone |

**Classificação de dados** (coluna "Dados" de cada tabela):

| Código | Significado | Consequência |
|---|---|---|
| — | Sem dado pessoal | |
| PII | Dado pessoal: nome, telefone, e-mail, identificador pseudônimo (hash, click id) | Fora de log e trace. Exportado e eliminado no pedido do titular |
| SAÚDE | Texto livre de paciente ou equipe, que pode conter dado de saúde | Tudo de PII + fora de prompt de marketing, CAPI e integrações. Retenção de conteúdo |
| BIOMETRIA | Amostra de voz ou referência a modelo de voz de pessoa identificada (clone, proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) | Tudo de PII + consentimento específico do titular (JUR-26); nunca em sandbox, eval ou log; apagado na revogação |
| SEGREDO-REF | Guarda `credential_ref` para `integration_credentials` | Nunca guarda o segredo |
| SEGREDO | Ciphertext de credencial | Só `integration_credentials`. Nunca sai da API |

**Classe de retenção** (coluna "Retenção"; prazos e mecanismos em [Dados e tenancy, retenção](dados-e-tenancy.md#retenção)): `CONTEÚDO`, `MÍDIA`, `TRANSACIONAL`, `LEGAL`, `JOURNAL`, `PROJEÇÃO`, `OPERACIONAL`, `HORAS`, `SANDBOX`, `CREDENCIAL`, `BIOMETRIA`.

## Mapa de contextos

| Contexto | Módulo dono | Tabelas |
|---|---|---|
| [Identity e tenancy](modelo-de-dados/identity-e-tenancy.md) | `identity` | `tenants`, `users`, `memberships`, `invitations`, `platform_roles`, `support_grants`, `user_preferences`, `product_feedback` |
| [Configuração da clínica](modelo-de-dados/configuracao-da-clinica.md) | `clinic_config`, `policy`, `core` | `locations`, `professionals`, `services`, `notification_recipients`, `availability_exceptions`, `notification_rules`, `kpi_alert_rules`, `config_drafts`, `config_releases`, `config_deployments`, `config_deployment_log`, `kill_switches`, `test_allowlist_entries`, `feature_flags`, `feature_flag_targets`, `voice_clones` (proposta) |
| [Canais e conversas](modelo-de-dados/canais-e-conversas.md) | `channels`, `conversations` | `channel_accounts`, `channel_sessions`, `message_templates`, `provider_event_dedup`, `inbound_events`, `pending_delivery_status`, `media_objects`, `whatsapp_rate_cards`, `conversations`, `messages`, `message_contents`, `conversation_read_cursors`, `handoffs`, `call_sessions` (proposta), `call_permissions` (PROJ-6, proposta) |
| [Agente](modelo-de-dados/agente.md) | `conversations` | `agent_memory`, `agent_turns`, `tool_calls`, `reply_suggestions`, `sandbox_sessions`, `sandbox_messages`, `eval_runs` |
| [Agenda](modelo-de-dados/agenda.md) | `scheduling` | `calendar_mappings`, `calendar_busy_blocks`, `verified_slots`, `appointment_intents`, `appointments` |
| [CRM](modelo-de-dados/crm.md) | `crm` | `contacts`, `contact_channel_identities`, `tags`, `contact_tags`, `funnels`, `funnel_stages`, `opportunities`, `opportunity_state_history`, `notes`, `work_items`, `survey_responses` |
| [Automação](modelo-de-dados/automacao.md) | `messaging_automation` | `scheduled_jobs`, `notification_deliveries` |
| [Marketing](modelo-de-dados/marketing.md) | `marketing` | `marketing_goals`, `campaign_briefs`, `campaign_brief_revisions`, `campaign_assets`, `campaign_approvals`, `campaigns`, `campaign_budget_changes`, `campaign_metric_snapshots`, `optimization_proposals`, `budget_cap_reductions`, `conversion_events` |
| [Conteúdo (P3, proposta)](modelo-de-dados/marketing.md#conteúdo-p3-proposta) | `content`, `marketing`, `policy`, `integrations` | `content_assets`, `avatar_profiles`, `content_items`, `content_item_revisions`, `content_approvals`, `content_publications`, `content_metric_snapshots`, `generation_jobs`, `generation_steps`, `generation_attempts`, `strategy_runs`, `likeness_consents`, `social_account_connections` |
| [Analytics e projeções](modelo-de-dados/analytics-e-projecoes.md) | `analytics` | `attribution_touches`, `projection_checkpoints`, `appointment_funnel_daily`, `appointment_volume_daily`, `staff_performance_daily`, `channel_metrics_daily`, `campaign_attribution_daily` |
| [Billing](modelo-de-dados/billing.md) | `billing` | `plans`, `plan_entitlements`, `entitlement_overrides`, `billing_customers`, `subscriptions`, `subscription_payments`, `usage_records`, `referral_codes`, `tenant_referrals` |
| [Precificação (P1, proposta)](modelo-de-dados/billing.md#precificação-p1-proposta) | `payments` | `service_costs`, `pricing_defaults` |
| [DRE gerencial (P1, proposta)](modelo-de-dados/billing.md#dre-gerencial-p1-proposta) | `payments` | `income_statement_entries`; coluna `refunded_at` em `patient_charges` |
| [Documentos e prontuário](modelo-de-dados/documentos-e-prontuario.md) | `records` | `patient_documents`, `clinical_notes` (P1), `clinical_note_addenda` (P1) |
| [Privacidade](modelo-de-dados/privacidade.md) | `policy` | `consent_records`, `contact_consents`, `procedure_consents`, `data_subject_requests`, `retention_runs`, `voice_clone_consents` (proposta) |
| [Integrações](modelo-de-dados/integracoes.md) | `integrations` | `integration_credentials`, `calendar_connections`, `ad_account_connections`, `conversion_api_connections`, `oauth_states` |
| [Auditoria, eventos e entrega](modelo-de-dados/auditoria-eventos-e-entrega.md) | `core`, `policy` | `outbox`, `consumer_dedup`, `idempotency_keys`, `cron_runs` (proposta), `domain_events`, `audit_logs` |

Valores de `CHECK` e state machines de todos os contextos: [Estados e enums](modelo-de-dados/estados-e-enums.md).

```mermaid
flowchart LR
  ID[identity] --> CFG[clinic_config]
  CFG --> SCH[scheduling]
  CFG --> CONV[conversations]
  CH[channels] --> CONV
  CRM[crm] --> CONV
  CRM --> SCH
  CONV --> AG[agente]
  SCH --> CRM
  INT[integrations] --> CH
  INT --> SCH
  INT --> MKT[marketing]
  AUT[messaging_automation] --> CH
  ANL[analytics] -.projeta.-> CRM
  ANL -.projeta.-> SCH
  BIL[billing] --> ID
  POL[policy] -.checa.-> CH
  SCH --> REC[records]
  CORE[core: outbox, eventos, auditoria] -.-> ID
```

As setas indicam FK predominante, não dependência de código. A dependência de código está em [Backend e módulos](backend-e-modulos.md#regras-de-dependência).

## Volume, particionamento e expurgo

No volume do P0, nenhuma tabela precisa de partição. O desenho deixa a partição possível sem reescrever dados.

| Tabela | Crescimento | Plano |
|---|---|---|
| `messages` | Maior tabela. Linear em conversas | Sem partição no P0. Gatilho para particionar: 50 milhões de linhas ou índice de inbox acima de 10% da RAM da instância. Partição por `RANGE (id)`: UUIDv7 é ordenado por tempo, então o limite de cada mês é um UUID com o timestamp do dia 1 e o resto zerado. A PK `(tenant_id, id)` já inclui a chave de partição. As uniques sem `id` (`provider_message_id`, `outbound_key`) não valem em tabela particionada: passam para uma tabela de chaves `message_keys` (não particionada, só chave → `id`) na mesma transação |
| `message_contents` | Igual a `messages`, mas expurgada | Expurgo por `DELETE ... WHERE tenant_id = :t AND occurred_at < :cutoff` em lotes de 5 mil, com `messages.content_purged_at` na mesma transação do lote. Se particionada junto com `messages`, o expurgo de um tenant continua por `DELETE` (a partição é por tempo, não por tenant) |
| `domain_events` | Um evento por mudança selecionada | Sem partição no P0. Mesmo esquema de `RANGE (id)` por mês. Retenção JOURNAL: partição inteira sai com `DETACH` + `DROP`, sem `DELETE` linha a linha. Antes de descartar, as projeções precisam estar reconstruídas além da janela |
| `agent_turns`, `tool_calls` | Um turno por resposta | Sem partição. Expurgo de `arguments` e `result` por `UPDATE` em lote |
| `audit_logs` | Moderado | Sem partição. Exportação anual para GCS antes do expurgo legal (destino e prazo no JUR-12). Nenhuma FK aponta para ela |
| `usage_records` | Uma linha por evento cobrável e medidor, menos que `messages` | Sem partição no P0. LEGAL (fiscal): sem expurgo enquanto a clínica está ativa. Se passar do gatilho de `messages`, mesmo esquema de `RANGE (id)`; a unique `(tenant_id, meter, source_event_id)` não tem `id` e passa para uma tabela de chaves. Acompanhada no VAL-24 |
| `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys`, `inbound_events`, `pending_delivery_status`, `verified_slots`, `oauth_states` | Alto giro | `dedup-cleanup` e `retention-purge` em lotes. `autovacuum` agressivo por tabela (`autovacuum_vacuum_scale_factor = 0.02`) |

Regra para toda nova unique em tabela candidata a partição: ou inclui `id`, ou nasce numa tabela de chaves.

## Diferenças para a versão anterior de Dados e tenancy

[Dados e tenancy](dados-e-tenancy.md) listava as entidades. A lista saiu de lá; este documento passa a ser a fonte das tabelas. Diferenças:

| Antes | Agora | Motivo |
|---|---|---|
| Linhas migradas mantêm UUID da v0; derivadas em UUIDv5 | UUIDv7 gerado na aplicação para tudo | Não há importação da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Ordem por tempo e partição por `id` sem exceção |
| PK `id` + FK composta `(tenant_id, id)` sem regra de índice | PK `(tenant_id, id)`; `UNIQUE (id)` só onde há busca sem tenant | Alvo de FK composta sem índice extra |
| `tenants.plan_id`, `plan_status` | `subscriptions.plan_id`, `subscriptions.status`; `tenants.status` é estado de acesso | Tier, cobrança e acesso são fatos diferentes |
| `conversations.assumed_by`, `assumed_at`, `tags` | `handoffs` (ciclos) + `conversations.assignee_user_id` (projeção); etiquetas em `contact_tags` | Histórico append-only; etiqueta é da pessoa |
| `conversation_reads` | `conversation_read_cursors` | Nome novo |
| Tabela `conversation_state` (memória curta) | `agent_memory`, coluna `memory` | O nome colidia com o enum de estado da conversa |
| `messages.content` | `message_contents` (tabela própria) | Expurgo por `DELETE`, acesso a conteúdo separado |
| `staff_tasks` | `work_items` | Fila de trabalho unificada (F-ATD-16), não tarefa D-1 |
| `pipelines`, `pipeline_stages` | `funnels`, `funnel_stages` com `canonical_state` | Já estava em [Configurações](configuracoes.md); consolidado |
| `lead_sources` | Enum `touch_source` em `attribution_touches`; `opportunities.origin_touch_id` | Catálogo fixo não precisa de tabela |
| `opportunities.state` com `needs_human` | Sem `needs_human`; com `qualified` e `won`; `attendance_confirmed` = presença confirmada | [Oportunidade](modelo-de-dados/estados-e-enums.md#oportunidade) |
| Notas de contato (`patients.notes`) | `notes` com sujeito contato, agendamento ou oportunidade | Uma tabela de texto livre com uma retenção |
| `calendar_connections.watch_*` | Watch e `sync_token` em `calendar_mappings` | O watch é por agenda, não por conta |
| Relacionamento (`nps_responses`, `referrals`, `suggestions`) "se mantidos" | `survey_responses`, `referral_codes` + `tenant_referrals`, `product_feedback` | Features F-AUT-09, F-COB-06, F-BAS-03 |
| — | `verified_slots`, `contact_consents`, `data_subject_requests`, `retention_runs`, `notification_rules`, `notification_deliveries`, `kpi_alert_rules`, `test_allowlist_entries`, `reply_suggestions`, `sandbox_*`, `eval_runs`, `subscription_payments`, `whatsapp_rate_cards`, `projection_checkpoints`, `appointment_volume_daily`, `staff_performance_daily`, `oauth_states`, `campaign_brief_revisions`, `campaign_budget_changes`, `conversion_events` | Features do catálogo sem tabela antes |
| PRD 5.2 `clinics`, `service_professionals`, `availability_policies`, `budget_policies` | Não existem. Perfil, vínculos, grade e verba no release | [Configurações](configuracoes.md#documentos-afetados) |

Documentos alinhados a este modelo nesta rodada: [Glossário](../00-visao/glossario.md).

## Em aberto

Status consolidado em [Pendências](../pendencias/README.md).

| Tema | Dependência |
|---|---|
| Bases legais aceitas e registro do contato ativo (JUR-10) | Revisão jurídica |
| Prazos das classes de retenção e guarda da prova `LEGAL` depois da eliminação do tenant (JUR-12) | [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) |
| `EXCLUDE` de sobreposição em `appointments` com encaixe intencional (VER-13) | Validar com as clínicas (MS-90). Se confirmado, ADR escrito no MS-94 |
| Retenção de `procedure_consents` e do PDF assinado (DEC-37, DEC-51) | JUR-22: base legal, classe SAÚDE e retenção. Feature no PROJ-4 |
| Base legal e retenção de `patient_documents` e do PDF (DEC-52) | JUR-25. Feature no PROJ-4 |
| Guarda, acesso e autoria de `clinical_notes` (DEC-38) | JUR-24. Feature no P1 |
| Prazo de guarda da prova de consentimento do clone (`voice_clone_consents`) | JUR-12 |
| Tabelas, colunas e enums de voz (proposta) | ACE-28 |
| Tabelas e enums do Estúdio de conteúdo (P3, proposta) | ACE-29; biometria do avatar em JUR-30 |
| `edit_plan` em `content_item_revisions` e valores novos de `origin`, `kind` e `step` da edição de vídeo (P3, proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)) | ACE-32; tabela global de trilhas só se o DEC-70 aprovar o catálogo |
| Tabelas `service_costs` e `pricing_defaults`, enum `commission_kind` e convenção `*_bps` da precificação (P1, proposta) | ACE-30; fase e plano em DEC-67 |
| Tabela `income_statement_entries`, enums dos lançamentos e coluna `refunded_at` de `patient_charges` da DRE gerencial (P1, proposta) | ACE-31; fase e plano em DEC-68. Estorno parcial (`refunded_amount_minor`) fecha no MS-56; snapshot diário e gasto por conta de anúncio fecham no MS-54 |
| Guarda da DEK por tenant da chave `pii-fields` (tabela ou coluna) e DEK de `users.phone_ciphertext`, que fica em tabela global ([Segurança](seguranca-e-lgpd.md#segredos-e-credenciais)) | VAL-62 |
