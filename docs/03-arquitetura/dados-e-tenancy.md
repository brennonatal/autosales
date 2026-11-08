# Dados e tenancy

Modelo de dados alvo no Cloud SQL for PostgreSQL 16 e o isolamento por tenant. Base: PRD 5.1 a 5.4. Decisões em [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md) e [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md).

O schema atual (Supabase) está em [dados atuais](../01-estado-atual/dados-atuais.md). A correspondência tabela a tabela fica em [mapeamento de dados](../05-migracao/mapeamento-de-dados.md).

## Convenções (PRD 5.1)

| Regra | Aplicação |
|---|---|
| IDs | UUIDv7, gerados na aplicação (`core/ids.py`). Ordenáveis por tempo, bons para índice. Exceção: linhas migradas mantêm o UUID do Supabase (aleatório, não ordenável) e linhas derivadas no ETL usam UUIDv5 ([mapeamento](../05-migracao/mapeamento-de-dados.md#regras-gerais-do-etl)). Nenhum código ordena ou pagina por `id`; ordem é por `created_at` (ou `(created_at, id)` como desempate) |
| Tempo | `timestamptz` em UTC. Cada tenant guarda `timezone` IANA; conversão só na borda e nas regras de agenda |
| Colunas obrigatórias | `tenant_id`, `created_at`, `updated_at` em toda tabela de negócio |
| Concorrência | `version int` em entidades mutáveis críticas (`appointments`, `opportunities`, `agent_policies`, `budget_policies`). `UPDATE ... WHERE version = :v` |
| Referência entre tenants | FKs compostas `(tenant_id, id)`: a tabela filha referencia `(tenant_id, parent_id)`. Referência cruzada falha no banco |
| Chave natural | Telefone, e-mail e nome nunca são chave primária |
| Dinheiro | Inteiro em centavos + `currency`. Nunca float |
| Enums | `text` + `CHECK`, para migrar sem `ALTER TYPE` |
| Nomes | Tabelas e colunas em inglês, `snake_case`, plural |
| Outbox | Gravada na mesma transação da mudança de negócio |

## RLS

Duas barreiras: o repositório filtra por `tenant_id` e o Postgres aplica RLS.

```sql
ALTER TABLE appointments ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON appointments
  USING (tenant_id = current_setting('app.tenant_id')::uuid)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
```

Cada transação começa com `SELECT set_config('app.tenant_id', :tenant_id, true)`. O terceiro argumento `true` limita o valor à transação, como `SET LOCAL`, e aceita parâmetro de bind. `SET LOCAL` não aceita bind; montar o comando por interpolação de string fica proibido (lint no repositório). Conexão reaproveitada pelo pool não carrega tenant de outra request. Sem a variável, `current_setting` falha (ou devolve vazio, e o cast para `uuid` falha): a query dá erro em vez de vazar. O padrão é negar.

Papéis de banco (proposta, a validar em staging antes de fechar o [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md)):

| Papel | Quem usa | Privilégios |
|---|---|---|
| `autosales_migrator` | Job de migração (`sa-migrator`) | Dono do schema e das funções cross-tenant abaixo. Não usado por serviço em runtime |
| `autosales_app` | `api`, `worker` | Sujeito a RLS. `EXECUTE` nas funções cross-tenant de sweeper e de plataforma |
| `autosales_ingress` | `webhooks` | Sujeito a RLS. Só `INSERT` em `provider_event_dedup`, `inbound_events` e `outbox`. `EXECUTE` nas funções de resolução de tenant. Não lê conversa, contato nem mensagem |
| `autosales_readonly` | Consultas de operação e ETL de verificação | Sujeito a RLS, só leitura |

Nenhum papel tem `BYPASSRLS`. No Cloud SQL não há superuser, e `cloudsqlsuperuser` não concede esse atributo. Cada serviço Cloud Run tem uma service account, ou seja, um único usuário IAM no banco ([gcp-topologia](../04-infra/gcp-topologia.md)); por isso não há `SET ROLE` em runtime.

### Operações cross-tenant

O que precisa enxergar mais de um tenant vira função `SECURITY DEFINER` pertencente ao `autosales_migrator`, com `SET search_path = autosales, pg_temp`, assinatura estreita e `EXECUTE` concedido só ao papel que usa:

| Função | Papel | Devolve |
|---|---|---|
| `resolve_channel_account(channel_account_id)` | `autosales_ingress` | `tenant_id`, `credential_ref` do App Secret |
| `resolve_watch_channel(watch_channel_id)` | `autosales_ingress` | `tenant_id`, `calendar_connection_id` |
| `resolve_stripe_customer(customer_id)` | `autosales_ingress` | `tenant_id` |
| `claim_pending_outbox(limit)`, `claim_stale_enqueued(limit)` | `autosales_app` (worker) | IDs, `tenant_id`, `kind`, `dedup_key`. Usa `FOR UPDATE SKIP LOCKED` |
| `claim_due_jobs(limit)` | `autosales_app` (worker) | Idem para `scheduled_jobs` |
| `platform_*` (ver abaixo) | `autosales_app` (api) | Só metadados |

As tabelas não usam `FORCE ROW LEVEL SECURITY`: o dono (`autosales_migrator`) precisa ler entre tenants dentro dessas funções. Um teste no CI garante que nenhum papel de runtime é dono de tabela ou função. Alternativa registrada: deixar `outbox` e `scheduled_jobs` sem RLS (não guardam conteúdo) com `GRANT` restrito.

### Acesso de plataforma

A área admin ([frontend](frontend.md#área-admin)) lê dados de vários tenants por dois caminhos:

| Caminho | Como | Controle |
|---|---|---|
| Metadados entre tenants | Funções `platform_*` (`SECURITY DEFINER`) que devolvem views sem conteúdo: tenant, plano, status de canal e agenda, contagem de `outbox` `dead`, `needs_reconciliation`, saúde por tenant | A `api` só chama a partir de rotas `/api/v1/admin/*` com papel de plataforma. Cada chamada grava `audit_logs` |
| Conteúdo de um tenant | A `api` valida um `support_grants` ativo (tenant, motivo, aprovador, expiração), fixa `app.tenant_id` com o tenant da concessão e grava `audit_logs` na mesma transação | RLS normal. Sem concessão ativa, 404 |

A barreira de quem pode chamar as funções `platform_*` é o RBAC da `api` mais a auditoria. O banco limita o que elas devolvem a metadados.

### Tabelas sem tenant

- `plans` e catálogo de policy packs: só leitura para `autosales_app`.
- `users`: RLS própria. Leitura do próprio usuário (`app.user_id`) e de membros do tenant da transação. `INSERT` e `UPDATE` só pelos casos de uso de `identity` (cadastro, aceite de convite, perfil), com `app.user_id` fixado. Um bug numa rota de tenant não lista e-mail de usuário de outro tenant.

**Testes obrigatórios (NFR-06):** para cada rota e cada repositório, um teste com dois tenants que tenta ler e mutar o recurso do outro e espera 404/zero linhas. Roda no CI contra Postgres real.

### Diferença para o Supabase atual

| Hoje | Alvo |
|---|---|
| RLS via `get_my_clinic_id()` lendo o JWT do usuário | RLS via `app.tenant_id` definido pelo backend |
| Frontend acessa tabelas direto com a chave anon + RLS | Frontend só fala com a `api`; banco não é exposto |
| Edge functions e n8n com service role ignoram RLS | Nenhum papel com `BYPASSRLS`. Cross-tenant só por funções `SECURITY DEFINER` estreitas |
| `is_admin()` para admin da plataforma | Papéis de plataforma no backend, com acesso a conteúdo só por concessão ([segurança](seguranca-e-lgpd.md#rbac)) |

## Entidades

As entidades centrais e de marketing seguem PRD 5.2 e 5.3. Abaixo, agrupadas por módulo dono, com o que foi acrescentado para paridade com o produto atual ([matriz de paridade](../02-requisitos/matriz-de-paridade.md)).

### Identity, configuração e políticas

| Tabela | Notas |
|---|---|
| `tenants` | PRD. + `plan_id` e `plan_status` (`pending`, `active`, `payment_failed`, `cancelled`, `expired`; E7 da [revisão do PRD](../02-requisitos/revisao-do-prd.md)). Hoje `clinics.plan` mistura tier e status (`start`, `pro`, `clinica`, `enterprise`, `active`, `pending`, `expired`...; `PlanBlocker.tsx`, `TrialBanner.tsx`); o alvo separa os dois. Cortesia (`is_courtesy`, `courtesy_reason`) vai para `subscriptions`, como no [mapeamento](../05-migracao/mapeamento-de-dados.md#clinics) |
| `users` | Global. `idp_uid` (Identity Platform), e-mail normalizado. Sem `tenant_id` |
| `memberships` | PRD. Único `(tenant_id, user_id)`. Papel: `owner`, `staff`, `read_only` |
| `platform_roles`, `support_grants` | Acesso da operação da plataforma. Concessão por tenant com motivo e expiração |
| `invites` | Hoje `clinic_invites` |
| `clinics`, `professionals`, `services`, `service_professionals`, `availability_policies` | PRD. `availability_policies.rules_json` absorve `business_hours`, `ai_booking_hours`, `online_hours` e `schedules`. `procedure_durations` vai para `services.duration_min` e buffers (PRD 5.2, [mapeamento](../05-migracao/mapeamento-de-dados.md)) |
| `faq_entries`, `config_versions` | Catálogo aprovado com rascunho e publicado (SYS-CFG-01/04) |
| `agent_personas`, `agent_policies` | Ver [agent runtime](agent-runtime.md#persona-e-policy-versionadas). `status` `draft`/`published`/`archived`, `version`, `published_by` |
| `kill_switches` | Escopo global, tenant, canal, agente, campanha |
| `consent_records`, `audit_logs` | PRD |

### Canal e conversa

| Tabela | Notas |
|---|---|
| `channel_accounts` | Hoje `whatsapp_instances`. `provider`, `onboarding_mode` (`own_app`, `tech_provider`; [ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)), `phone_number_id`, `waba_id`, `credential_ref` (token cifrado fora da linha), `webhook_secret_ref` |
| `channel_sessions` | Janela de 24h por contato e conta: `window_expires_at`, atualizada a cada inbound. Dona: `channels` |
| `message_templates` | Nome, idioma, categoria, status Meta, `last_synced_at` |
| `provider_event_dedup` | Único `(provider, channel_account_id, provider_event_id)`. Gravada pelo `webhooks` |
| `inbound_events` | Evento normalizado recebido pelo `webhooks`, antes de virar contato, conversa e mensagem. Payload apagado depois do processamento |
| `pending_delivery_status` | Status de entrega cujo `wamid` ainda não foi gravado. Aplicado quando o `wamid` aparece; expira em horas |
| `contacts`, `contact_channel_identities` | PRD. Telefone em `contact_channel_identities`: `external_user_id_hash` (HMAC, ver abaixo) para busca e valor cifrado com a chave `pii-fields` ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)) |
| `conversations` | PRD + `ai_mode` (`auto`, `paused`, `handoff`), `assumed_by`, `assumed_at`, `tags`, `turn_lease_until`, `turn_owner` ([agent runtime](agent-runtime.md#debounce-de-mensagens)). Na migração, `ai_paused = true` vira `ai_mode = handoff` com handoff aberto ([mapeamento](../05-migracao/mapeamento-de-dados.md#conversations)) |
| `messages` | PRD + `turn_id`, `media_object_id`, `transcript_ref`, ordem de bloco, `send_state` (`queued`, `sending`, `sent`, `ambiguous`, `failed`; [backend](backend-e-modulos.md#idempotência)). `content` com retenção |
| `media_objects` | Caminho no GCS, tipo, tamanho, hash, `retention_until` |
| `conversation_state` | Estado curto estruturado do agente |
| `conversation_reads` | Última leitura por usuário (não lidas por usuário, como hoje) |
| `handoffs` | PRD |
| `agent_turns`, `tool_calls` | Auditoria do agente: versões, modelo, tokens, custo, decisão de policy, fase do turno. `agent_turns.id` derivado da task (único). `tool_calls` único por `(turn_id, seq)`, com argumentos e resultado. Prompt montado e saída bruta do LLM não são guardados; o turno é reconstruível pelas versões e pelas mensagens referenciadas |

### Agenda e CRM

| Tabela | Notas |
|---|---|
| `calendar_connections`, `calendar_mappings` | PRD. + `watch_channel_id`, `watch_expires_at` |
| `calendar_busy_blocks` | Projeção dos intervalos ocupados das agendas mapeadas, mantida pelo sync incremental e pela reconciliação. Leitura de disponibilidade no console sem chamar o Google. Tem `data_freshness_at` |
| `appointments` | PRD + `meeting_url` (Meet), `attendance_source`, `mode` (`online`, `in_person`) |
| `appointment_intents` | PRD |
| `opportunities` | PRD. `state` segue a state machine do PRD 4.2 (dona do sistema) |
| `pipelines`, `pipeline_stages` | Funis configuráveis da clínica (hoje até 3). Cada estágio mapeia para um ou mais `opportunities.state`. O kanban mostra estágios; regras usam `state` |
| `staff_tasks` | Hoje `operator_tasks` (painel D-1) |
| `lead_sources`, `attribution_touches` | PRD. Absorve `conversations.lead_source` e campos de referral CTWA |

### Automação, plataforma e marketing

| Tabela | Notas |
|---|---|
| `scheduled_jobs` | PRD. Índice `(status, due_at)` |
| `outbox`, `consumer_dedup`, `idempotency_keys` | Ver [backend](backend-e-modulos.md#outbox-e-filas). `consumer_dedup` é o `inbox_dedup` do PRD 5.3, renomeado para não confundir com `provider_event_dedup` |
| `domain_events` | Journal de eventos selecionados (PRD 5.4), não event sourcing |
| `subscriptions`, `usage_records` | PRD. Ligados a Stripe |
| Tabelas de marketing do PRD 5.3 | Todas no M5 (o PRD põe `marketing_goals`, `campaign_briefs` e `campaign_assets` no P0; ver [roadmap](../06-planejamento/roadmap.md#mudanças-em-relação-ao-prd)). Absorvem `ads_accounts`, `ads_metrics_daily`, `ads_config`, `ads_suggestions`, `ads_decisions_log` |

Relacionamento (`nps_responses`, `referrals`, `suggestions`) e o simulador financeiro dependem da decisão de paridade em [matriz de paridade](../02-requisitos/matriz-de-paridade.md). Se mantidos, entram como tabelas simples do módulo `crm`.

## Índices obrigatórios (PRD 5.3)

| Índice | Tipo |
|---|---|
| `(tenant_id, ...)` nos filtros frequentes de cada tabela | B-tree |
| `provider_event_dedup (provider, channel_account_id, provider_event_id)` | Único |
| `consumer_dedup (consumer, event_id)` | Único |
| `idempotency_keys (tenant_id, operation_type, idempotency_key)` | Único |
| `outbox (dedup_key)` | Único |
| `outbox (status, created_at) WHERE status = 'pending'` | Parcial |
| `scheduled_jobs (status, due_at)` | B-tree, parcial em `pending` |
| `scheduled_jobs (tenant_id, dedup_key)` | Único |
| `domain_events (tenant_id, occurred_at, event_type)` | B-tree |
| `appointments (tenant_id, professional_id, starts_at)` | B-tree, para disponibilidade e conflito |
| `calendar_mappings (tenant_id, professional_id, provider_calendar_id)` | Único |
| `messages (tenant_id, conversation_id, created_at)` | B-tree, inbox |
| `conversations (tenant_id, last_message_at DESC)` | B-tree, lista do inbox |
| `contact_channel_identities (tenant_id, provider, external_user_id_hash)` | Único |
| `memberships (tenant_id, user_id)` | Único |

`external_user_id_hash` e qualquer hash usado para buscar telefone ou e-mail é **HMAC-SHA256** com chave por ambiente (Secret Manager), sobre o valor normalizado (E.164 para telefone). SHA-256 sem chave de telefone brasileiro se reverte por força bruta. SHA-256 sem chave fica restrito ao payload da Meta CAPI, que exige esse formato.

Lição registrada hoje: `upsert` com `ON CONFLICT` exige índice único. Toda migração com upsert traz o índice junto, e o teste de integração cobre o upsert.

Particionamento de `messages` e `domain_events` por mês só quando o volume justificar. Com duas clínicas, não.

## Projeções (PRD 5.4)

| Projeção | Fonte | Substitui |
|---|---|---|
| `appointment_funnel_daily` | Eventos de conversa, oportunidade e agendamento | `vw_lead_marcos` e o relatório semanal manual |
| `channel_metrics_daily` | Mensagens, status, templates | KPIs do dashboard |
| `campaign_attribution_daily` (P1) | `attribution_touches` + `campaign_metric_snapshots` | Gestão de Tráfego |

- Idempotentes e reconstruíveis por janela (`projections-rebuild`). Rebuild gera as mesmas contagens (SYS-AUT-03).
- Toda projeção tem `data_freshness_at`; o dashboard mostra o atraso.
- "Compareceu" só conta com `attendance_source` confiável. Hoje depende de a equipe marcar como concluída; o alvo mantém a marcação manual como fonte `manual_verified` e mostra métrica indisponível quando não há registro (AT-14).

## Realtime

O inbox recebe atualizações por SSE servido pela `api`, alimentado por `LISTEN/NOTIFY` ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).

- Quem grava chama `pg_notify('autosales_events', '{"t":"<tenant_id>","k":"message","id":"<uuid>"}')` dentro da transação. O Postgres só entrega no commit.
- Payload só com IDs e tipo. O limite de 8000 bytes do NOTIFY não importa, e nada sensível passa pelo canal.
- Cada instância da `api` mantém **uma** conexão dedicada com `LISTEN` e distribui para as conexões SSE do mesmo tenant cujo usuário tem permissão.
- O cliente recebe o aviso e busca o dado pela API, onde RLS e RBAC se aplicam.
- Perda de notificação (instância reiniciou, reconexão) é coberta por refetch ao reconectar. Não há replay de eventos ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).
- Quem emite: a `api` (ações do console) e o `worker` (inbound processado, turno, status). O `webhooks` não emite, porque não grava conversa nem mensagem.

## Retenção

Política por tipo de dado. Prazos finais dependem de validação jurídica ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md), PRD 10.2).

| Dado | Retenção proposta | Mecanismo |
|---|---|---|
| Conteúdo de mensagem (texto, transcrição, descrição) | Configurável por tenant, com teto da plataforma | Job apaga `content` e mantém metadados |
| Mídia (GCS) | Configurável, menor que texto | Lifecycle do bucket + `media_objects.retention_until` |
| Metadados de mensagem e conversa | Enquanto o tenant estiver ativo | |
| `agent_turns` | Prazo de auditoria definido no ADR | Sem conteúdo de mensagem |
| `tool_calls.arguments` e `result` | Mesma retenção do conteúdo de mensagem: têm PII (ex.: nome em `save_contact_name`) | Job apaga argumentos e resultado e mantém tool, status e decisão de policy |
| `inbound_events.payload` | Horas, após processado | `retention-purge` |
| Notas de contato (`patients.notes` hoje) | Mesma do conteúdo de mensagem | Texto livre, pode ter dado de saúde ([segurança](seguranca-e-lgpd.md#cpf-rg-e-dados-de-cadastro)) |
| `audit_logs`, `consent_records` | Prazo legal | Append-only |
| `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys`, `pending_delivery_status` | Dias | Limpeza por cron (`dedup-cleanup`, [gcp-topologia](../04-infra/gcp-topologia.md#cloud-scheduler)) |
| CPF, RG, data de nascimento | Ver [segurança](seguranca-e-lgpd.md#cpf-rg-e-dados-de-cadastro) | |
| Tenant cancelado | Exportação + eliminação após prazo contratual | Job de eliminação com auditoria |

Backups do Cloud SQL (PITR) seguem a política do [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md). Eliminação de titular precisa considerar que o dado sobrevive em backup até o vencimento; isso entra no texto da política de privacidade.
