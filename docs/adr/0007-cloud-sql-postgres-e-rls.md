# 0007. Cloud SQL for PostgreSQL e RLS por tenant

- **Status:** Proposta
- **Data:** 08/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0003](0003-modular-monolith-fastapi.md), [0010](0010-realtime-sse-listen-notify.md), [0017](0017-migracao-por-clinica-sem-dual-write.md), PRD seções 5 e 10.1, NFR-06, NFR-09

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
- **Prod:** HA regional, backups automáticos com local `southamerica-east1`, PITR habilitado. **RPO 5 min (PITR) e RTO 1 h**, proposta até o PRD ADR-010 ser fechado. **Staging:** instância zonal menor, sem HA.
- **Migrações:** Alembic, executadas por Cloud Run Job antes do deploy, no padrão expand/contract para permitir rollback de código.
- **Papéis do banco:**

| Papel | Uso | RLS |
|---|---|---|
| `autosales_migrator` | Dono do schema, só migrações | Não se aplica |
| `autosales_app` | `api`, `webhooks`, `worker` | Sujeito a RLS, sem `BYPASSRLS` |
| `autosales_system` | Rotinas cross-tenant (sweepers, resolução de tenant no webhook) | Sem `BYPASSRLS` (Cloud SQL não dá superuser). Políticas `TO autosales_system USING (true) WITH CHECK (true)` só nas tabelas de roteamento e filas (`outbox`, `scheduled_jobs`, roteamento de canal), com `GRANT` restrito ([dados e tenancy](../03-arquitetura/dados-e-tenancy.md#rls)) |
| `autosales_readonly` | Suporte e análise | Somente leitura |

- **Troca de papel:** o usuário IAM de cada serviço herda `autosales_app`. Em `webhooks` e `worker` ele também é membro `NOINHERIT` de `autosales_system` (`GRANT ... WITH INHERIT FALSE`). Só um helper de sistema executa `SET LOCAL ROLE autosales_system`, em transação própria; o resto do código roda como `autosales_app`. Se a separação precisar ser por identidade, as rotinas de sistema vão para serviço com SA própria.
- **Tenancy em duas camadas:**
  1. Backend: todo repositório recebe `tenant_id` do contexto autenticado e filtra explicitamente.
  2. Banco: cada transação começa com `SET LOCAL app.tenant_id = '<uuid>'`; políticas `USING (tenant_id = current_setting('app.tenant_id')::uuid)` com `FORCE ROW LEVEL SECURITY`. Sem `app.tenant_id` definido, a consulta falha com erro em vez de vazar.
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
- PITR e HA gerenciados. `SET LOCAL` vale só na transação e funciona com pool.
- Sem service role que ignore tudo: rotinas cross-tenant usam papel próprio e auditado.

**Negativas**
- Toda sessão precisa abrir transação e definir o tenant. Um helper único no backend evita esquecimento.
- HA regional dobra o custo da instância de prod.
- Conexões limitadas: Cloud Run escalando sem controle pode esgotar o banco.

## Pontos a validar

- [ ] Tamanho de instância e edição (Enterprise vs Enterprise Plus) após medir volume.
- [ ] Necessidade de pooler (pooling gerenciado do Cloud SQL ou PgBouncer) quando o número de instâncias crescer. A conexão de `LISTEN` do realtime ([0010](0010-realtime-sse-listen-notify.md)) fica fora do pooler em modo transação.
- [ ] Papel `autosales_system` e políticas `TO` testados numa instância Cloud SQL real, com `SET LOCAL ROLE` a partir de usuário IAM.
- [ ] Particionamento de `messages` e `domain_events` (PRD 5.3) só com volume real.
- [ ] Aceite do RPO/RTO propostos (PRD ADR-010) e teste de restore antes do primeiro cutover com dados reais (EP-38, NFR-09).
