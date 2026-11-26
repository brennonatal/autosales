# Identity e tenancy

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

```mermaid
erDiagram
  tenants ||--o{ memberships : "tem"
  users ||--o{ memberships : "participa"
  tenants ||--o{ invitations : "emite"
  users ||--o{ platform_roles : "recebe"
  tenants ||--o{ support_grants : "concede acesso"
  users ||--o{ support_grants : "beneficiário"
  users ||--o| user_preferences : "tem"
  tenants ||--o{ product_feedback : "envia"
```

## `tenants`

A clínica como cliente da plataforma. Um tenant pode ter várias unidades (`locations`). Não existe tabela `clinics` separada: perfil exibido está no release ([Configurações](../configuracoes/catalogo-clinica-e-agenda.md#perfil-da-clínica-clinic)).

Módulo `identity` · Dados — · Retenção TRANSACIONAL · PK `id` (é o próprio tenant; RLS por `id = app.tenant_id`)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | UUIDv7 |
| `name` | text | N | | Nome interno, para a operação |
| `legal_name` | text | S | | Razão social, para cobrança |
| `tax_id` | text | S | | CNPJ. Dado de empresa |
| `status` | text | N | `'onboarding'` | [`tenant_status`](estados-e-enums.md#identity-billing-e-plataforma) |
| `status_reason` | text | S | | Código do motivo |
| `timezone` | text | N | `'America/Sao_Paulo'` | Projeção de `clinic.timezone` do release ativo, gravada na publicação ([Configurações](../configuracoes/classes-de-dado-e-armazenamento.md#armazenamento)) |
| `activated_at`, `closed_at` | timestamptz | S | | |
| `erasure_due_at` | timestamptz | S | | Prazo contratual após `closed`. Gravado pelo `identity` na transição para `closed`: data do encerramento + prazo contratual (JUR-18) ([`tenant_status`](estados-e-enums.md#identity-billing-e-plataforma); decidido em 25/11/2026) |
| `version` | int | N | 1 | |
| `created_at`, `updated_at` | timestamptz | N | now() | |

Desvio do PRD 5.2: `plan_id` e `settings_version` não ficam aqui. Plano está em `subscriptions`; configuração ativa em `config_deployments`.

## `users` (global)

Pessoa que entra no console. Uma pessoa, vários tenants.

Módulo `identity` · Dados PII · Retenção TRANSACIONAL (enquanto houver membership ativa ou papel de plataforma) · RLS própria ([Dados e tenancy](../dados-e-tenancy.md#tabelas-sem-tenant))

Proposta (DEC-69): a linha nunca é apagada. Tabelas `LEGAL` e `TRANSACIONAL` apontam para ela com FK `NOT NULL` (`support_grants`, `voice_clone_consents`, autoria em várias tabelas). No fim da retenção, ou no pedido do titular, é anonimizada como `contacts`: `display_name` trocado por "Usuário removido", `phone_ciphertext` nulo, `email` e `idp_uid` trocados por valor aleatório, `status = 'disabled'`. A conta no Identity Platform é apagada.

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | PK |
| `idp_uid` | text | N | | UID do Identity Platform. `UNIQUE` |
| `email` | citext | N | | `UNIQUE`. Normalizado em minúsculas |
| `display_name` | text | N | | |
| `phone_ciphertext` | bytea | S | | Telefone do perfil, cifrado |
| `status` | text | N | `'active'` | `active`, `disabled` |
| `mfa_enrolled_at`, `last_login_at` | timestamptz | S | | |
| `created_at`, `updated_at` | timestamptz | N | now() | |

## `memberships`

Vínculo de usuário com tenant e papel.

Módulo `identity` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `user_id` | uuid | N | | → `users` |
| `role` | text | N | | `owner`, `staff`, `read_only` |
| `status` | text | N | `'active'` | `active`, `suspended`, `removed` |
| `invited_by_user_id` | uuid | S | | → `users` |
| `joined_at`, `removed_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, user_id)`. Índice `(user_id)` para listar tenants do usuário. No P0, uma clínica por usuário: o tenant vem da sessão (DEC-09, 10/11/2026); o schema já admite várias. Pelo menos um `owner` ativo por tenant: checado no caso de uso, com `SELECT ... FOR UPDATE` nas memberships do tenant.

## `invitations`

Convite por e-mail (F-EQP-03).

Módulo `identity` · Dados PII · Retenção OPERACIONAL (90 dias após aceite, revogação ou expiração)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `email` | citext | N | | |
| `role` | text | N | | Mesmo enum de `memberships.role` |
| `token_hash` | bytea | N | | SHA-256 do token do link. `UNIQUE` |
| `status` | text | N | `'pending'` | `pending`, `accepted`, `revoked`, `expired` |
| `expires_at` | timestamptz | N | | Emissão + 7 dias. O reenvio gera token novo (troca `token_hash`) e renova o prazo (decidido em 25/11/2026) |
| `invited_by_user_id` | uuid | N | | → `users` |
| `accepted_user_id` | uuid | S | | → `users` |
| `accepted_at`, `revoked_at` | timestamptz | S | | |

Constraints: `UNIQUE (tenant_id, email) WHERE status = 'pending'`.

Token de uso único: o link deixa de valer no aceite, na revogação, no reenvio e depois de `expires_at`. Convite `pending` com `expires_at` vencido conta como `expired`. O caso de uso grava o status quando encontra o convite (aceite, reenvio, listagem ou novo convite para o mesmo e-mail), e o `dedup-cleanup` trata o que ninguém tocou como terminal, contando a retenção a partir de `expires_at` (decidido em 25/11/2026).

## `platform_roles` (global)

Papéis da operação da plataforma ([Segurança](../seguranca-e-lgpd.md#rbac)).

Módulo `identity` · Dados — · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `id` | uuid | N | | PK |
| `user_id` | uuid | N | | → `users` |
| `role` | text | N | | `platform_support_scoped`, `platform_billing`, `platform_admin` (ACE-10, 10/11/2026) |
| `granted_by_user_id` | uuid | N | | → `users`. No primeiro `platform_admin` do ambiente, criado pelo job `bootstrap-platform-admin` ([Seeds](../../04-infra/ambientes-e-deploy.md#seeds)), é o próprio `user_id` (decidido em 25/11/2026) |
| `granted_at` | timestamptz | N | now() | |
| `revoked_at` | timestamptz | S | | |

Constraints: `UNIQUE (user_id, role) WHERE revoked_at IS NULL`. Nenhum papel dá acesso a conteúdo sem `support_grants`.

## `support_grants`

Concessão de acesso da operação a um tenant (F-OPS-04).

Módulo `identity` · Dados — · Retenção LEGAL · Append-only, exceto `revoked_at`

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `grantee_user_id` | uuid | N | | → `users`, com papel de plataforma |
| `scope` | text | N | | `config` (configurar e publicar), `content_read` (conversas e contatos). Não há escopo de escrita em conteúdo: o suporte não responde conversa nem edita contato |
| `include_health_content` | boolean | N | false | Sem isso, notas e conteúdo de mensagem ficam ocultos |
| `reason` | text | N | | |
| `approved_by_user_id` | uuid | N | | → `users` com papel `platform_admin`, diferente de `grantee_user_id`, em qualquer escopo (decidido em 25/11/2026). O dono vê a concessão na auditoria (F-PRV-04) |
| `starts_at`, `expires_at` | timestamptz | N | | Expiração curta |
| `revoked_at` | timestamptz | S | | |

Índice `(tenant_id, grantee_user_id, expires_at)`. Concessão ativa: `now() BETWEEN starts_at AND expires_at AND revoked_at IS NULL`. `CHECK (approved_by_user_id <> grantee_user_id)`; o papel do aprovador é conferido pela `api`.

## `user_preferences` (global)

Preferências pessoais (notificação do navegador, som). PK `user_id` → `users`. Coluna `preferences jsonb NOT NULL DEFAULT '{}'`, validada por Pydantic. Módulo `identity` · Dados — · Retenção TRANSACIONAL.

## `product_feedback`

Sugestão da clínica para a plataforma (F-BAS-03).

Módulo `identity` · Dados PII (pode citar pessoas) · Retenção TRANSACIONAL

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `author_user_id` | uuid | N | | → `users` |
| `body` | text | N | | |
| `attachment_paths` | text[] | N | `'{}'` | Caminhos no GCS, `tenants/{tenant_id}/feedback/` |
| `status` | text | N | `'received'` | `received`, `under_review`, `planned`, `done`, `declined` |
| `platform_reply` | text | S | | |
