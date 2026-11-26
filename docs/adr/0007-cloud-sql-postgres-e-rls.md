# 0007. Cloud SQL for PostgreSQL e RLS por tenant

- **Status:** Aceita (10/11/2026, ACE-02)
- **Data:** 08/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0003](0003-modular-monolith-fastapi.md), [0010](0010-realtime-sse-listen-notify.md), PRD seções 5 e 10.1, NFR-06, NFR-09

## Contexto

O as-is usa Supabase Postgres com RLS em todas as tabelas públicas (glow-hub-docs, `docs/02-arquitetura/banco-de-dados.md`):

- Isolamento por `clinic_id` via `get_my_clinic_id()`; admin da plataforma via `is_admin()`.
- O navegador consulta tabelas direto, então a RLS é a única barreira de autorização.
- Edge functions e n8n usam a service role, que ignora RLS.
- `upsert` sem índice único fez "Meu Agente" não salvar por mais de 2 meses (corrigido em 24/08/2026).
- O checklist de migration manda testar com o papel `authenticated`, porque o papel de serviço esconde erros de RLS.

O PRD pede `tenant_id` em toda entidade de negócio, RLS quando aplicável, validação também no backend e testes de IDOR (seção 10.1, NFR-06, AT-01).

## Decisão

- **Cloud SQL for PostgreSQL 16**, `southamerica-east1`, IP privado, sem IP público.
- **Prod:** sem HA e na menor instância até perto do go-live da clínica piloto; HA regional a partir do go-live (DEC-05, 10/11/2026). Backups automáticos com local `southamerica-east1`, PITR habilitado. **RPO 5 min (PITR) e RTO 1 h** (DEC-28, 10/11/2026; fecha RPO e RTO do PRD ADR-010; faixa de SLA não decidida). **Staging:** instância zonal menor, sem HA.
- **Migrações:** Alembic, executadas por Cloud Run Job antes do deploy, no padrão expand/contract para permitir rollback de código.
- **Papéis do banco:**

| Papel | Uso | RLS |
|---|---|---|
| `autosales_migrator` | Dono do schema e das funções cross-tenant, só migrações | Não usado em runtime |
| `autosales_app` | `api`, `worker` | Sujeito a RLS, sem `BYPASSRLS`. `EXECUTE` nas funções de sweeper e de plataforma |
| `autosales_ingress` | `webhooks` | Sujeito a RLS. Só `INSERT` em `provider_event_dedup`, `inbound_events` e `outbox`, e `EXECUTE` nas funções de resolução de tenant (que devolvem o material de verificação) e em `mark_outbox_enqueued` |
| `autosales_readonly` | Suporte e análise | Sujeito a RLS, somente leitura |

- **Operações cross-tenant** (resolução de tenant no webhook, claim de `outbox` e `scheduled_jobs`, enumeração de tenants pelos crons, login, memberships do usuário e aceite de convite antes de haver tenant, metadados de plataforma): funções `SECURITY DEFINER` pertencentes ao `autosales_migrator`, com `search_path` fixo, assinatura estreita e `EXECUTE` só para o papel que usa. Nenhum papel tem `BYPASSRLS` (Cloud SQL não dá superuser). Cada serviço tem uma service account, ou seja, um único usuário IAM no banco, então não há `SET ROLE` em runtime. Lista de funções em [dados e tenancy](../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant).
- **Tenancy em duas camadas:**
  1. Backend: todo repositório recebe `tenant_id` do contexto autenticado e filtra explicitamente.
  2. Banco: cada transação começa com `SELECT set_config('app.tenant_id', :tenant_id, true)`, com parâmetro de bind e escopo de transação. `SET LOCAL` montado por interpolação de string é proibido. Políticas `USING (tenant_id = current_setting('app.tenant_id')::uuid)`. Sem `app.tenant_id` definido, a consulta falha com erro em vez de vazar. Sem `FORCE ROW LEVEL SECURITY`: o dono das tabelas (`autosales_migrator`) precisa ler entre tenants dentro das funções `SECURITY DEFINER`, e um teste no CI garante que nenhum papel de runtime é dono de tabela ou função.
- FKs compostas `(tenant_id, id)` entre entidades de negócio, como pede o PRD (5.1).
- Autenticação no banco por IAM database authentication das service accounts, sem senha estática.
- Pool de conexões por instância limitado e `max-instances` dos serviços dimensionado contra `max_connections`.
- Testes de isolamento (AT-01, IDOR) rodam no CI contra Postgres real com o papel `autosales_app`.

Detalhes em [dados e tenancy](../03-arquitetura/dados-e-tenancy.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| AlloyDB | Desempenho e custo acima da necessidade atual |
| Schema ou banco por tenant | Migrações N vezes e operação mais pesada. Com poucas dezenas de clínicas previstas, RLS + filtro resolve |
| Só filtro no backend, sem RLS | Um `WHERE` esquecido vaza dados. RLS é a segunda barreira |
| Só RLS, sem filtro no backend | Repete o modelo atual, em que a RLS é a única barreira |
| Manter Supabase Postgres | Contraria [0001](0001-migracao-total-para-gcp.md) |
| Neon ou outro Postgres serverless | Fora do GCP, com outro contrato de dados |

## Consequências

**Positivas**
- Isolamento por tenant testável e com defesa em profundidade.
- PITR e HA gerenciados. `set_config(..., true)` vale só na transação e funciona com pool.
- Sem service role que ignore tudo: rotinas cross-tenant passam por funções estreitas e auditadas.

**Negativas**
- Toda sessão precisa abrir transação e definir o tenant. Um helper único no backend evita esquecimento.
- HA regional dobra o custo da instância de prod.
- Conexões limitadas: Cloud Run escalando sem controle pode esgotar o banco.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Tamanho de instância e edição (Enterprise vs Enterprise Plus) após medir volume.
- [ ] Necessidade de pooler (pooling gerenciado do Cloud SQL ou PgBouncer) quando o número de instâncias crescer. A conexão de `LISTEN` do realtime ([0010](0010-realtime-sse-listen-notify.md)) fica fora do pooler em modo transação.
- [ ] Papéis `autosales_app` e `autosales_ingress` e funções `SECURITY DEFINER` testados numa instância Cloud SQL real, com usuário IAM por serviço.
- [ ] Particionamento de `messages` e `domain_events` (PRD 5.3) só com volume real.
- [ ] Teste de restore dentro do RPO/RTO antes do go-live da clínica piloto (MS-38, NFR-09).

## Complemento de 12/11/2026

Revisão de infraestrutura, proposta (ACE-39). Não muda RPO, RTO nem a decisão. Detalha como o restore cumpre o RTO sem duplicar efeitos externos:

- Restore sempre num clone, com filas e Scheduler congelados, preferindo corrigir para frente só o que foi afetado. Passos e reconciliação no [runbook de restore](../04-infra/observabilidade.md#restore-do-cloud-sql).
- Nome da instância como variável única do Terraform, backups retidos após a exclusão da instância e export lógico diário ([gcp-topologia](../04-infra/gcp-topologia.md#cloud-sql)).
- O teste de restore vira drill semestral em staging, com tempo medido por passo e restore também a partir do export (VAL-57).
