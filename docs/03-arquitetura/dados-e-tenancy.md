# Dados e tenancy

Convenções de persistência, isolamento por tenant (RLS e papéis de banco), projeções, realtime e retenção no Cloud SQL for PostgreSQL 16. Base: PRD 5.1 a 5.4. Decisões em [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md) e [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md).

Tabelas, colunas, estados e índices estão no [Modelo de dados](modelo-de-dados.md), que é a fonte de verdade do schema, desenhado do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). O schema da v0 está em [dados atuais](../01-estado-atual/dados-atuais.md) e serve só de referência: não há importação de dados da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)).

## Convenções (PRD 5.1)

| Regra | Aplicação |
|---|---|
| IDs | UUIDv7, gerados na aplicação (`core/ids.py`). Ordenáveis por tempo, bons para índice. Paginação usa `(created_at, id)` |
| Tempo | `timestamptz` em UTC. Fuso IANA por unidade no release de configuração; `tenants.timezone` é projeção do release ativo ([Configurações](configuracoes/classes-de-dado-e-armazenamento.md#armazenamento)). Conversão só na borda e nas regras de agenda |
| Colunas obrigatórias | `tenant_id`, `created_at`, `updated_at` em toda tabela de negócio |
| Concorrência | `version int` em entidades mutáveis críticas (`appointments`, `opportunities`, `conversations`, `contacts`, `config_deployments`; `config_drafts` por seção). `UPDATE ... WHERE version = :v` |
| Referência entre tenants | PK `(tenant_id, id)` e FKs compostas: a tabela filha referencia `(tenant_id, parent_id)`. Referência cruzada falha no banco |
| Chave natural | Telefone, e-mail e nome nunca são chave primária |
| Hash de busca | Hash usado para buscar telefone ou e-mail é **HMAC-SHA256** com chave por ambiente (Secret Manager), sobre o valor normalizado (E.164 para telefone). SHA-256 sem chave de telefone brasileiro se reverte por força bruta. SHA-256 sem chave só no payload da Meta CAPI, que exige esse formato |
| Upsert | `ON CONFLICT` exige índice único. Toda migração com upsert traz o índice junto, e o teste de integração cobre o upsert (lição L11: upsert sem índice único falhou por meses sem ninguém ver) |
| Dinheiro | Inteiro em centavos + `currency`. Nunca float |
| Enums | `text` + `CHECK`, para migrar sem `ALTER TYPE`. Troca de `CHECK` em duas etapas ([deploy](../04-infra/ambientes-e-deploy.md#migrações)) |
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

Papéis de banco ([ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md), aceito em ACE-02, 10/11/2026). A validação numa instância real segue em VAL-04 e pode reabrir o ADR:

| Papel | Quem usa | Privilégios |
|---|---|---|
| `autosales_migrator` | Job de migração (`sa-migrator`) | Dono do schema e das funções cross-tenant abaixo. Não usado por serviço em runtime |
| `autosales_app` | `api`, `worker`, `voice` (proposta, ADR 0027) | Sujeito a RLS. `EXECUTE` nas funções cross-tenant de sweeper e de plataforma |
| `autosales_ingress` | `webhooks` | Sujeito a RLS. Só `INSERT` em `provider_event_dedup`, `inbound_events` e `outbox`. `EXECUTE` nas funções de resolução (que devolvem também o material de verificação) e em `mark_outbox_enqueued`. Sem `SELECT` em tabela: não lê conversa, contato, mensagem, `channel_accounts` nem `integration_credentials`. Em `outbox`, só os `kind` que o `webhooks` cria: policy `AS RESTRICTIVE FOR INSERT TO autosales_ingress WITH CHECK (kind IN (...))`, com a mesma lista que o `worker` usa para conferir o produtor da task (proposta da revisão de infraestrutura de 12/11/2026, ACE-43, [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks)). Restritiva porque policies permissivas se somam por OU e não limitariam nada |
| `autosales_readonly` | Consultas de operação | Sujeito a RLS, só leitura |

Nenhum papel tem `BYPASSRLS`. No Cloud SQL não há superuser, e `cloudsqlsuperuser` não concede esse atributo. Cada serviço Cloud Run tem uma service account, ou seja, um único usuário IAM no banco ([gcp-topologia](../04-infra/gcp-topologia.md)); por isso não há `SET ROLE` em runtime.

### Timeouts por papel

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-37). A regra de não segurar conexão durante chamada externa ([orçamento de conexões](../04-infra/gcp-topologia.md#orçamento-de-conexões)) também vale no banco. Uma transação esquecida aberta prende conexão do pool e o `xmin`, e o autovacuum das tabelas de alto giro para de limpar. Uma query presa segura locks.

| Usuário de banco | `statement_timeout` | `idle_in_transaction_session_timeout` | `lock_timeout` |
|---|---|---|---|
| Serviços com `autosales_app` (`api`, `worker`, `voice`) | 15 s | 30 s | — |
| `webhooks` (`autosales_ingress`) | 5 s | 10 s | — |
| Consultas de operação (`autosales_readonly`, acesso humano) | 5 min | 5 min | 5 s |
| Job `migrate` (`autosales_migrator`) | Por migração | 60 s | 3 s, com retry ([deploy](../04-infra/ambientes-e-deploy.md#migrações)) |

- Nos serviços, o valor vai na abertura da conexão, pelo factory de engine do `core` (`server_settings` do asyncpg), com teste que falha se faltar. Não se usa `ALTER ROLE ... SET` no usuário IAM de cada serviço: configuração de papel não passa por herança de grupo, e a migração roda como `autosales_migrator`, que não tem `CREATEROLE` nem `ADMIN OPTION` sobre esses usuários (criados pela API do Cloud SQL). Dar `CREATEROLE` ao migrator seria escalada de privilégio.
- No `migrate`, o valor também vai na conexão (`server_settings` do connector, ou `SET` no `env.py` do Alembic), como nos serviços: o job entra como o usuário IAM de `sa-migrator` e só depois assume `autosales_migrator`.
- Nas pessoas, o Postgres só aplica o `ALTER ROLE ... SET` do usuário que fez o login, nunca o de um grupo (`autosales_readonly`, break-glass) nem o de um `SET ROLE`. Por isso o script de onboarding de acesso, rodado como `postgres` (`cloudsqlsuperuser`) fora do Alembic, grava os valores em cada usuário IAM humano (`ALTER ROLE "<usuario-iam>" SET ...`), junto com o `pgaudit.log` ([gcp-topologia](../04-infra/gcp-topologia.md#cloud-sql)). Confirmar o privilégio numa instância real entra no VAL-04.
- Cron de lote que precisa de mais tempo (`projections-rebuild`, `retention-purge`) faz `SET LOCAL statement_timeout` maior na própria transação, na task daquele tenant, junto com `SET LOCAL application_name = 'autosales-batch'`, que o `db_health_stats()` usa para tirar essa transação do alerta P1. Nunca desliga o limite.
- A conexão de `LISTEN` da `api` não abre transação e não é afetada.
- Alertas de transação longa, espera por lock e tuplas mortas em [observabilidade.md](../04-infra/observabilidade.md#alertas). O alerta P1 de transação longa olha só os usuários dos serviços; papéis humanos, `migrate` e as tasks de lote com timeout maior têm limiar próprio, no timeout do papel.

### Operações cross-tenant

O que precisa enxergar mais de um tenant vira função `SECURITY DEFINER` pertencente ao `autosales_migrator`, com `SET search_path = autosales, pg_temp`, assinatura estreita e `EXECUTE` concedido só ao papel que usa:

| Função | Papel | Devolve |
|---|---|---|
| `resolve_channel_account(channel_account_id)` | `autosales_ingress` | `tenant_id`, `verify_token_hash` e o App Secret cifrado do `app_secret_ref` (`ciphertext`, `wrapped_dek`, `kms_key_version` e o ID da credencial, para o AAD) e, na janela de rotação, o mesmo material do `previous_app_secret_ref` enquanto o `revoked_at` dele estiver no futuro (proposta, ACE-43 item h; [rotação e revogação](modelo-de-dados/integracoes.md#rotação-e-revogação)). Só contas `own_app` ativas |
| `resolve_whatsapp_number(phone_number_id)` | `autosales_ingress` | `tenant_id`, `channel_account_id`, `waba_id`. Só contas `tech_provider`, chamada depois de validar a assinatura com o app secret da plataforma ([Modelo de dados](modelo-de-dados/canais-e-conversas.md#channel_accounts)) |
| `resolve_watch_channel(watch_channel_id)` | `autosales_ingress` | `tenant_id`, `calendar_mapping_id`, `watch_token_hash` |
| `resolve_billing_customer(customer_id)` | `autosales_ingress` | `tenant_id`, por `billing_customers` |
| `resolve_payment_account(provider_account_id)` | `autosales_ingress` | `tenant_id` e o hash do token do webhook da subconta, por `payment_accounts`. Só contas `active` (P1, [Integrações](integracoes.md#asaas)) |
| `claim_pending_outbox(limit)`, `claim_stale_enqueued(limit)` | `autosales_app` (worker) | IDs, `tenant_id`, `kind`, `dedup_key`. Usa `FOR UPDATE SKIP LOCKED` |
| `claim_due_jobs(limit, bulk_limit, bulk_per_tenant)` | `autosales_app` (worker) | Idem para `scheduled_jobs`. Primeiro os kinds com hora marcada; depois os de lote, com teto por rodada e por tenant: subquery com `ROW_NUMBER()` escolhe os IDs e o `SELECT` externo faz o `FOR UPDATE SKIP LOCKED`, que não pode ficar no mesmo nível da window function (proposta, ACE-34; regra em [backend](backend-e-modulos.md#outbox-e-filas)) |
| `claim_waiting_turns(limit)` | `autosales_app` (worker) | `tenant_id` e `conversation_id` de turnos estacionados há mais de 60 s em tenant abaixo de `limit.concurrent_agent_turns`. Rede de segurança do `outbox-sweep` (proposta, [Agent runtime](agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)) |
| `mark_outbox_enqueued(ids)` | `autosales_ingress` | Nada. Só passa `pending` → `enqueued` com `enqueued_at` nas linhas indicadas |
| `list_tenants_for_job(job, limit)` | `autosales_app` (worker) | `tenant_id` com trabalho para o cron (`calendar-watch-renew` por `watch_expires_at`, `calendar-reconcile`, `templates-sync`, `projections-rebuild`, `retention-purge`, `dedup-cleanup`, `unanswered-sweep` (conversa fora de `auto` com `awaiting_reply_since` preenchido ou item `unanswered_conversation` aberto), `automation-planner` (PROJ-4); o job manual `kms-rewrap`, todos os tenants (decidido em 25/11/2026); `ads-sync` no P1 e `content-insights-sync` no P3, por conexão ativa). O `billing-reconcile` não usa: o fan-out dele é por conta Asaas. O cron cria uma task por tenant e cada task trata o seu tenant numa transação com o tenant fixado ([crons](../04-infra/gcp-topologia.md#cloud-scheduler), proposta) |
| `purge_platform_rows()` | `autosales_app` (worker) | Contagem apagada por tabela. Etapa global do `dedup-cleanup`, antes do fan-out: apaga as linhas vencidas sem tenant, que a RLS esconde das tasks por tenant: `cron_runs` com mais de 30 dias e `outbox` com `tenant_id` nulo em `done` há mais de 7 dias. Nunca apaga `dead`. Quem acrescentar ao cron uma tabela com linhas sem tenant estende a função (decidido em 25/11/2026) |
| `db_health_stats()` | `autosales_app` (worker) | Idade da transação aberta mais antiga e sessões esperando lock, por `usename`, sem texto de query; uso da fila de `NOTIFY`. Leitura de `pg_stat_activity` de outros usuários exige `pg_monitor`, que o dono da função recebe no bootstrap; o `worker` não. Chamada pelo `outbox-sweep` (proposta da revisão de infraestrutura de 12/11/2026, ACE-37, [métricas](../04-infra/observabilidade.md#métricas)) |
| `resolve_session_user(idp_uid)` | `autosales_app` (api) | `user_id`, `status`, `mfa_enrolled_at`. Login, antes de existir `app.user_id` |
| `list_user_memberships(user_id)` | `autosales_app` (api) | `tenant_id`, nome do tenant, `role` e `status` das memberships do usuário. `GET /me` e troca de clínica; a `api` passa só o `user_id` da sessão |
| `resolve_invitation(token_hash)` | `autosales_app` (api) | `invitation_id`, `tenant_id`, `email`, `role`, `status`, `expires_at`. Aceite de convite |
| `platform_bootstrap_admin(idp_uid, email)` | `autosales_app` (job `bootstrap-platform-admin`) | `user_id`. Cria o usuário se faltar e o primeiro `platform_admin` com `granted_by_user_id` igual ao próprio usuário, e grava `audit_logs`. Recusa se já houver `platform_admin` ativo ([Seeds](../04-infra/ambientes-e-deploy.md#seeds); decidido em 25/11/2026) |
| `resolve_voice_agent_token(token_hash)` | `autosales_app` (`voice`) | `tenant_id`, `channel_account_id`. Só contas com `calling_status = enabled` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)) |
| `resolve_voice_agent_ref(voice_agent_ref)` | `autosales_ingress` | `tenant_id`, `channel_account_id`, para o webhook pós-chamada, chamada depois de validar a assinatura (proposta) |
| `platform_replay_outbox(ids)`, `platform_replay_outbox_batch(kind, tenant_id, desde, até)` | `autosales_app` (api) | Nada. Só passam linhas `dead` a `pending` com `enqueue_generation` + 1, por item ou em lote por `kind`, clínica e intervalo. Com `tenant_id` nulo, o lote cobre todas as clínicas e a `outbox` de plataforma. Quem enfileira é o `outbox-sweep`, na rodada seguinte. A `api` só chama de rotas `/api/v1/admin/*` com papel de plataforma e grava `audit_logs` na mesma transação (lote proposto, ACE-33; decidido em 25/11/2026) |
| `platform_set_global_kill_switch(target, active, reason)` | Grupo break-glass (operação, no [runbook de restore](../04-infra/observabilidade.md#restore-do-cloud-sql)) | Nada. Liga ou desliga a linha `global` de `kill_switches` (`agent`, `all_outbound`) e grava `audit_logs` na mesma transação (decidido em 25/11/2026) |
| `platform_*` (ver abaixo) | `autosales_app` (api) | Só metadados |

O `webhooks` verifica assinatura e desafio só com o que a função de resolução devolve: decifra o App Secret com KMS (resultado em cache curto por instância, [integrações](integracoes.md#webhooks)) e compara o hash do token recebido (`hub.verify_token`, `X-Goog-Channel-Token`) em tempo constante. Segredos do modo `tech_provider` e do Asaas (`asaas-webhook-token`, quando o billing existir) vêm do Secret Manager. Depois do `create_task`, marca a linha por `mark_outbox_enqueued`.

As tabelas não usam `FORCE ROW LEVEL SECURITY`: o dono (`autosales_migrator`) precisa ler entre tenants dentro dessas funções. Um teste no CI garante que nenhum papel de runtime é dono de tabela ou função. Alternativa registrada: deixar `outbox` e `scheduled_jobs` sem RLS (não guardam conteúdo) com `GRANT` restrito.

### Acesso de plataforma

A área admin ([frontend](frontend.md#área-admin)) lê e grava por três caminhos:

| Caminho | Como | Controle |
|---|---|---|
| Metadados entre tenants | Funções `platform_*` (`SECURITY DEFINER`) que devolvem views sem conteúdo: tenant, plano, status de canal e agenda, contagem de `outbox` `dead`, `needs_reconciliation`, saúde por tenant | A `api` só chama a partir de rotas `/api/v1/admin/*` com papel de plataforma. Cada chamada grava `audit_logs` |
| Replay de `dead` da `outbox` | Funções `platform_replay_outbox` e `platform_replay_outbox_batch` (`SECURITY DEFINER`), que só mudam o estado da linha, sem ler conteúdo | Mesmo controle dos metadados: rotas `/api/v1/admin/*` com papel de plataforma e `audit_logs` (decidido em 25/11/2026) |
| Conteúdo de um tenant | A `api` valida um `support_grants` ativo (tenant, motivo, aprovador, expiração), fixa `app.tenant_id` com o tenant da concessão e grava `audit_logs` na mesma transação | RLS normal. Sem concessão ativa, 403 com código `SUPPORT_GRANT_REQUIRED`, como no aceite do SYS-OPS-03 (DEC-79, decidido em 25/11/2026). O 404 de recurso de outro tenant vale para as rotas de tenant |
| Metadados e ações administrativas num tenant, sem concessão | Em rota `/api/v1/admin/*` cuja capacidade no [RBAC](seguranca-e-lgpd.md#rbac) não pede concessão (kill switch, inclusive `all_outbound`, conexões, reset de MFA, reenvio de convite, cortesia, criar clínica; leitura de release ativo, rascunho pendente e idade, kill switches, canary, membros e checklist; auditoria do tenant para a aba Auditoria da tela Clínica, por caso de uso de leitura do `core` que devolve só data, ator, ação, recurso, decisão, `step_up` e concessão, sem `reason` nem `metadata_redacted`, DEC-81, decidido em 25/11/2026), a `api` fixa `app.tenant_id` com o tenant alvo (na criação, o tenant novo), chama o caso de uso do módulo dono pelo `public.py` e grava `audit_logs` na mesma transação (decidido em 25/11/2026) | RLS normal. O caso de uso devolve só metadados; conteúdo de configuração, conversa ou contato continua exigindo concessão |

A barreira de quem chama as funções `platform_*` e as rotas do terceiro caminho é o RBAC da `api` mais a auditoria. O banco limita o que as funções devolvem a metadados, e o que as de replay mudam, ao estado da linha; no terceiro caminho, a RLS limita ao tenant alvo. As funções `platform_*` ficam para as leituras entre tenants (listas e saúde), para o replay de `outbox` `dead` entre tenants e da plataforma (`platform_replay_outbox*`, MS-06) e para a escrita em [tabela sem tenant](#tabelas-sem-tenant).

### Tabelas sem tenant

- `plans`, `plan_entitlements`, `feature_flags`, `whatsapp_rate_cards`, `platform_roles`: só leitura para `autosales_app`; escrita por função `platform_*` auditada.
- `kill_switches`, `outbox` e `audit_logs` aceitam `tenant_id` nulo para escopo de plataforma. A policy de leitura de `kill_switches` inclui `tenant_id IS NULL`; linhas sem tenant só são escritas por função `platform_*` ([Modelo de dados](modelo-de-dados/configuracao-da-clinica.md#kill_switches)). Policy packs vivem no `platform_bundle` (Git), não no banco ([Configurações](configuracoes/escopos-e-precedencia.md)). As linhas de `outbox` sem tenant são lidas pelas funções do sweeper e apagadas por `purge_platform_rows`.
- `cron_runs` (proposta, ACE-42): sem RLS, porque não tem `tenant_id` nem conteúdo. O `autosales_app` tem `SELECT`, `INSERT` e `UPDATE`: o handler de cada `/cron/*` grava a execução, e o `outbox-sweep` e o `billing-reconcile` a leem. Não tem `DELETE`: a limpeza é feita por `purge_platform_rows`, na etapa global do `dedup-cleanup` (decidido em 25/11/2026).
- `users`: RLS própria. Leitura do próprio usuário (`app.user_id`) e de membros do tenant da transação. `INSERT` e `UPDATE` só pelos casos de uso de `identity` (cadastro, aceite de convite, perfil), com `app.user_id` fixado. Um bug numa rota de tenant não lista e-mail de usuário de outro tenant.
- `user_preferences`: mesma regra de `users`. Leitura e escrita só do próprio usuário (`app.user_id`), pelos casos de uso de `identity`.

**Testes obrigatórios (NFR-06):** para cada rota e cada repositório, um teste com dois tenants que tenta ler e mutar o recurso do outro e espera 404/zero linhas. Roda no CI contra Postgres real.

### Requisitos vindos da v0

| Lição da v0 ([dívidas e riscos](../01-estado-atual/dividas-e-riscos.md)) | Requisito de desenho |
|---|---|
| S9: o navegador escrevia direto nas tabelas, com regra só na RLS | O banco não é exposto. O `web` só fala com a `api` |
| Edge functions e workflows com chave de serviço ignoravam RLS | Nenhum papel com `BYPASSRLS`. Cross-tenant só por funções `SECURITY DEFINER` estreitas |
| S13: admin de plataforma com acesso amplo | Papéis de plataforma sem acesso a conteúdo; conteúdo só por concessão ([segurança](seguranca-e-lgpd.md#rbac)) |

## Tabelas e índices

Lista de tabelas, colunas, enums de estado, constraints, índices obrigatórios (PRD 5.3), módulo dono, classificação de dados e plano de particionamento: [Modelo de dados](modelo-de-dados.md). A seção [Diferenças](modelo-de-dados.md#diferenças-para-a-versão-anterior-de-dados-e-tenancy) registra o que mudou em relação à lista que ficava aqui.

## Projeções (PRD 5.4)

| Projeção | Fonte | Features |
|---|---|---|
| `appointment_funnel_daily` | `opportunity_state_history`, `opportunities`, `appointments`, `attribution_touches` | F-ANL-02, F-ANL-05 |
| `appointment_volume_daily` | `appointments` | F-ANL-03 |
| `staff_performance_daily` | `handoffs`, `messages`, `appointments` | F-ANL-04 |
| `channel_metrics_daily` | `messages`, `whatsapp_rate_cards` | F-ANL-06 |
| `campaign_attribution_daily` (P1) | `attribution_touches`, `campaign_metric_snapshots` | F-MKT-09 |

Grão e colunas em [Modelo de dados, projeções](modelo-de-dados/analytics-e-projecoes.md#projeções).

- Idempotentes e reconstruíveis por janela (`projections-rebuild`). Rebuild gera as mesmas contagens (SYS-AUT-03).
- Toda projeção tem `data_freshness_at` por tenant (`projection_checkpoints`); o dashboard mostra o atraso.
- "Compareceu" só conta com `appointments.attendance_source` preenchido (`manual_verified`, `check_in`, `trusted_provider`). Sem registro, a métrica aparece como indisponível, não como zero (AT-14).

## Realtime

O inbox recebe atualizações por SSE servido pela `api`, alimentado por `LISTEN/NOTIFY` ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).

- Quem grava chama `pg_notify('autosales_events', '{"t":"<tenant_id>","k":"message","id":"<uuid>"}')` dentro da transação. O Postgres só entrega no commit.
- Payload só com IDs e tipo. O limite de 8000 bytes do NOTIFY não importa, e nada sensível passa pelo canal.
- Cada instância da `api` mantém **uma** conexão dedicada com `LISTEN` e distribui para as conexões SSE do mesmo tenant cujo usuário tem permissão.
- O cliente recebe o aviso e busca o dado pela API, onde RLS e RBAC se aplicam.
- Perda de notificação (instância reiniciou, reconexão) é coberta por refetch ao reconectar. Não há replay de eventos ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)).
- Queda só do `LISTEN` (failover do HA, manutenção do Cloud SQL, reset de TCP), com os streams SSE ainda abertos (revisão de infraestrutura de 12/11/2026, aceito em 25/11/2026, ACE-40):
  - A conexão `LISTEN` liga keepalive TCP e roda `SELECT 1` a cada 30 s. Erro ou timeout derruba a conexão e dispara a reconexão.
  - Sem stream aberto a instância fica sem CPU e o teste periódico não roda. Por isso, ao aceitar o primeiro stream depois de um período sem nenhum, a instância testa o `LISTEN` antes de responder e o recria se falhar.
  - Ao recriar o `LISTEN`, a instância manda o evento `resync` a todos os seus streams SSE. O cliente refaz as consultas da tela, como numa reconexão ([Frontend](frontend.md#inbox-em-tempo-real-sse)).
  - Cada reconexão conta em `realtime_listen_reconnect_total` ([observabilidade](../04-infra/observabilidade.md#métricas)).
  - O efeito real é medido num ensaio de failover antes do go-live (VAL-58).
- Quem emite: a `api` (ações do console) e o `worker` (inbound processado, turno, status). O `webhooks` não emite, porque não grava conversa nem mensagem.
- Custo do NOTIFY (proposta da revisão de infraestrutura de 12/11/2026, ACE-37). No commit, toda transação que fez NOTIFY disputa um lock único do banco para escrever na fila de notificações, e só o solta no fim do commit. Uma rajada de status de entrega (lote de lembretes) serializa esses commits e pode atrasar a gravação do inbound. E se uma conexão `LISTEN` parar de consumir, a fila cresce; cheia, o NOTIFY falha e a transação de negócio sofre rollback. Por isso:
  - Status de entrega não emite NOTIFY por mensagem. O `worker` emite no máximo um `conversation.updated` por conversa a cada poucos segundos; o inbox busca os status no refetch.
  - O uso da fila (`pg_notification_queue_usage()`) tem alerta em [observabilidade.md](../04-infra/observabilidade.md#alertas). O runbook encerra a sessão `LISTEN` que parou de consumir; a instância reconecta pela regra acima.
  - O teste de carga do go-live mede a espera de commit com rajada de status (VAL-55). Se ela pesar, o NOTIFY sai da transação de negócio, o que pede nova ADR sobre a [ADR-0010](../adr/0010-realtime-sse-listen-notify.md).

## Retenção

Política por tipo de dado. Prazos finais dependem de validação jurídica ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md), PRD 10.2).

Cada tabela do [Modelo de dados](modelo-de-dados.md) declara uma classe:

| Classe | Dado | Retenção proposta | Mecanismo |
|---|---|---|---|
| `CONTEÚDO` | Texto de mensagem, transcrição e descrição (`message_contents`), notas, `agent_memory`, argumentos e resultados de tools (têm PII, ex.: nome em `save_contact_name`), sugestões de resposta, textos livres marcados nas tabelas | Configurável por tenant (`privacy.retention.message_content_days`), com teto da plataforma | `retention-purge`: `DELETE` em `message_contents` e `notes`, `UPDATE` para nulo nas colunas de conteúdo. Metadados ficam |
| `MÍDIA` | Arquivos no GCS (`media_objects`) | Configurável, menor ou igual ao conteúdo | `retention-purge` por `media_objects.retention_until`: apaga o objeto no GCS e grava `purged_at` (linha mantida). Mais lifecycle do bucket. A anonimização do contato antecipa `retention_until` para o momento da anonimização ([`contacts`](modelo-de-dados/crm.md#contacts)) |
| `BIOMETRIA` | Amostras de voz para clone (`media_objects.origin = voice_sample`), gravação da frase de consentimento (`voice_consent`) e o modelo de voz no provider (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) | Amostras: apagadas quando o clone fica `ready` ou `failed`, teto de 7 dias. Gravação do consentimento e modelo: apagados na revogação, na desativação do locutor ou no fim do contrato (JUR-26, decidido em 11/11/2026) | Bucket `autosales-{env}-voice` com lifecycle de 7 dias em `samples/` e soft delete desligado; task `voice-clone-delete` apaga a gravação e a voz no provider; cron `voice-orphan-sweep` apaga voz sem clone ativo |
| `BIOMETRIA` (avatar; P3, proposta) | Gravação de cadastro do avatar, gravação do consentimento de imagem e o modelo do avatar no fornecedor ([ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md) item 9) | Gravação de cadastro: apagada quando o avatar fica `ready` ou `failed`, teto de 7 dias. Consentimento e modelo: apagados na revogação, na desativação da pessoa ou no fim do contrato (JUR-30, aberto) | Mesmo bucket e mesmos controles da linha acima, prefixo `avatar/` |
| `TRANSACIONAL` | Metadados de conversa, mensagem, agenda, CRM, registro, configuração | Até a eliminação do tenant | Eliminação do tenant |
| `LEGAL` | `audit_logs`, `consent_records`, `agent_turns`, aprovações, dados fiscais | Prazo legal ou de auditoria (ADR-0019, JUR-12). No banco, nunca passa da eliminação do tenant | Append-only. Com o tenant ativo, só `audit_logs` tem expurgo de linha, com exportação para GCS antes; nas demais, o `retention-purge` só anula colunas de conteúdo. Na eliminação do tenant, sai com o resto. Guarda fora do banco depois disso: JUR-12 |
| `JOURNAL` | `domain_events` | 25 meses (proposta), cobrindo o rebuild de projeções | Descarte por partição quando particionada |
| `PROJEÇÃO` | Tabelas `*_daily`, `projection_checkpoints` | Enquanto o tenant estiver ativo | Reconstruível |
| `OPERACIONAL` | `outbox`, `provider_event_dedup`, `consumer_dedup`, `idempotency_keys`, `cron_runs` (proposta), `scheduled_jobs` terminais, convites (terminais ou `pending` vencidos, que contam como `expired` e saem 90 dias depois de `expires_at`; decidido em 25/11/2026) | Dias, por tabela | `dedup-cleanup` ([gcp-topologia](../04-infra/gcp-topologia.md#cloud-scheduler)) |
| `HORAS` | `inbound_events.payload`, `pending_delivery_status`, `verified_slots`, `oauth_states` | Horas | Por tabela (decidido em 25/11/2026): `dedup-cleanup` apaga as linhas de `pending_delivery_status`, `verified_slots` e `oauth_states`; `retention-purge` limpa `inbound_events.payload` |
| `SANDBOX` | Conversas simuladas | 30 dias (proposta) | `retention-purge` |
| `CREDENCIAL` | `integration_credentials` | Até revogação + 30 dias | Apagada 30 dias após `revoked_at`; a conexão fica sem referência ([rotação e revogação](modelo-de-dados/integracoes.md#rotação-e-revogação)) |

Apagam linha com o tenant ativo: o expurgo de `CONTEÚDO` em tabela própria (`message_contents`, `notes`), `SANDBOX`, `OPERACIONAL`, `HORAS`, `CREDENCIAL`, `JOURNAL` (por partição), a anonimização do contato ([`contacts`](modelo-de-dados/crm.md#contacts)) e o expurgo por idade de `audit_logs`. Os demais expurgos só anulam colunas e mantêm a linha. Nenhuma FK pode apontar para linha que um desses apaga, salvo `ON DELETE SET NULL` ([convenção](modelo-de-dados.md#convenções-deste-schema)).

Outros casos:

| Dado | Regra |
|---|---|
| CPF, RG | Não existem no modelo novo ([segurança](seguranca-e-lgpd.md#cpf-rg-e-dados-de-cadastro)) |
| Data de nascimento e cidade do contato | Só com base legal (DEC-10); retenção `TRANSACIONAL` |
| Pedido de eliminação do titular | Anonimização do contato ([Modelo de dados, `contacts`](modelo-de-dados/crm.md#contacts)) |
| Tenant encerrado | Exportação + eliminação após prazo contratual (`tenants.erasure_due_at`). O tenant chega a `closed` pela assinatura cancelada ou pelo encerramento do contrato pela operação, e o `identity` grava o prazo nessa transição ([`tenant_status`](modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma); decidido em 25/11/2026). O job apaga as tabelas do tenant em ordem de dependência, todas as classes, `LEGAL` inclusive. Exceção: `clinical_notes`, `patient_documents` e `procedure_consents` ficam fora até JUR-24, JUR-25 e JUR-22 fixarem a guarda (prontuário tem mínimo de 20 anos). Ficam a linha `tenants` com `status = erased` (alvo de `tenant_referrals.referred_tenant_id`, de outro tenant) e o `audit_logs` da eliminação, gravado no fim. Se a plataforma guarda prova `LEGAL` (auditoria, consentimento, fiscal) depois disso, onde e por quanto tempo: JUR-12 |
| Transcrito de ligação | `CONTEÚDO`, em `message_contents` da mensagem `call`. Áudio da ligação não é gravado, nem no provider (JUR-28, decidido em 11/11/2026) |
| Gravação da frase de consentimento do clone | `BIOMETRIA`, apagada junto com a voz. A prova que fica é `voice_clone_consents` (versão e hash do termo, SHA-256 da gravação) e `audit_logs`, classe `LEGAL` (prazo no JUR-12) |

Até os prazos do ADR-0019 serem fixados, o expurgo roda em modo relatório (`retention_runs.mode = report_only`).

Backups do Cloud SQL (PITR) seguem a política do [ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md). Produção: RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026, [ADR-0007](../adr/0007-cloud-sql-postgres-e-rls.md)). Backup só em `southamerica-east1` até o PROJ-4, com reavaliação no PROJ-4 (DEC-35, 10/11/2026). Eliminação de titular precisa considerar que o dado sobrevive em backup até o vencimento; isso entra no texto da política de privacidade.
