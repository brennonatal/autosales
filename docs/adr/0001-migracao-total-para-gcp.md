# 0001. Migração total para GCP

- **Status:** Aceita (revista em parte por [0021](0021-sem-migracao-da-v0.md))
- **Data:** 08/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0006](0006-cloud-run-como-compute.md), [0021](0021-sem-migracao-da-v0.md), [0018](0018-substituicao-do-n8n.md), PRD ADR-001

## Contexto

O produto em produção (Glow Hub) roda em quatro plataformas, cada uma com seu jeito de publicar (glow-hub-docs, `docs/03-operacao/deploy-e-mudancas.md`):

| Camada | Plataforma | Publicação |
|---|---|---|
| Painel da clínica e admin | Lovable (TanStack Start) | Editor, chat ou MCP do Lovable |
| Banco, Auth, Storage, Realtime, 24 edge functions, pg_cron | Supabase (`sa-east-1`) | Migration e deploy de função, imediato |
| Agente, buffer, memória, Google Calendar | n8n em Railway, instância compartilhada com outros clientes | Salvar **e** publicar no editor |
| IA | OpenAI | Chave em Edge Secrets e credencial do n8n |

Problemas observados nessa divisão (glow-hub-docs, `docs/03-operacao/armadilhas-e-incidentes.md`, `CHANGELOG.md`):

- Correção salva no n8n e não publicada ficou 2 semanas sem efeito.
- Erro de expressão nas ferramentas HTTP do n8n fez `mover_pipeline` e `classificar_conversa` falharem desde o início, corrigido em 03/11/2026.
- Queda do agente de 24 a 26/10/2026 sem alerta.
- Segredos espalhados em Edge Secrets, credenciais do n8n, nós HTTP com autorização fixa e colunas em texto puro (`SECURITY.md`).
- Os docs não descrevem IaC, ambiente de staging nem testes automatizados. Testes de agendamento gravam na agenda real da profissional.

O PRD deixou a nuvem em aberto (ADR-001, seção 15) e pede IaC, ambientes separados e observabilidade (NFR-11, NFR-14).

## Decisão

Toda a plataforma nova roda no Google Cloud. O desligamento da v0 (Supabase, n8n e Lovable) fica fora do plano da plataforma nova ([0021](0021-sem-migracao-da-v0.md)).

Fica fora do GCP só o que é provedor externo por natureza: WhatsApp Cloud API e Meta Marketing/Conversions API, Google Calendar API, provider de LLM quando não for Vertex AI ([0012](0012-provider-de-llm.md)), Stripe (trocado por Asaas no [ADR 0022](0022-asaas-como-provider-de-pagamentos.md)) e Resend (previstos no as-is, estado a confirmar).

Mapa de substituição:

| As-is | Alvo GCP |
|---|---|
| Supabase Postgres | Cloud SQL for PostgreSQL ([0007](0007-cloud-sql-postgres-e-rls.md)) |
| Supabase Auth | Identity Platform ([0009](0009-identity-platform.md)) |
| Supabase Storage (`wa-media`) | Cloud Storage privado |
| Supabase Realtime | SSE no `api` com LISTEN/NOTIFY ([0010](0010-realtime-sse-listen-notify.md)) |
| Edge functions (Deno) | Módulos do backend Python ([0003](0003-modular-monolith-fastapi.md)) |
| pg_cron | Cloud Scheduler + `scheduled_jobs` ([0008](0008-filas-outbox-cloud-tasks.md)) |
| n8n + Redis | Agent runtime no backend + Cloud Tasks ([0018](0018-substituicao-do-n8n.md)) |
| Lovable | Next.js em Cloud Run ([0004](0004-frontend-nextjs.md), [0006](0006-cloud-run-como-compute.md)) |
| Edge Secrets, colunas em texto puro | Secret Manager e Cloud KMS ([0011](0011-segredos-kms-e-secret-manager.md)) |

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter Supabase como banco/auth e trocar só n8n e frontend | Continua com duas plataformas, dois modelos de permissão e Realtime acoplado ao schema. O PRD pede worker durável, fila gerenciada e IaC que o Supabase cobre só em parte |
| AWS | Sem vantagem técnica para o caso. No GCP, o OAuth do Google Calendar e o Vertex AI (Gemini e Claude) ficam na mesma conta e no mesmo IAM. Reavaliada por custo em 13/11/2026: a AWS sai mais cara em staging e no prod com 2 clínicas e empata com ~50 clínicas ([pesquisa](../pesquisa/custos-gcp-vs-aws.md)) |
| Vercel (frontend) + GCP (backend) | Mais um fornecedor e mais uma superfície de segredos. Next.js standalone roda em Cloud Run |
| n8n self-hosted no GCP | Mantém o modelo de um workflow por clínica e a duplicação de correções. Ver [0018](0018-substituicao-do-n8n.md) |

## Consequências

**Positivas**
- Um provedor de nuvem, um IAM, uma trilha de auditoria (Cloud Audit Logs), um lugar para segredos.
- Infra reproduzível por Terraform ([0015](0015-terraform-e-github-actions.md)) com staging separado.
- Logs, traces e alertas centralizados ([observabilidade](../04-infra/observabilidade.md)).

**Negativas**
- Reescrita de backend e frontend. Funcionalidades que hoje vêm prontas do Supabase (Auth, Realtime, Storage com RLS) precisam ser construídas ou configuradas.
- Custo fixo maior que o plano atual do Supabase no início (Cloud SQL HA, Load Balancer, instâncias mínimas). Ver [custos](../04-infra/custos.md).

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Elegibilidade a créditos do Google for Startups Cloud Program.
- [ ] Aceite do Cloud Data Processing Addendum do Google Cloud na conta de faturamento.
- [ ] Estado real do Resend no as-is, como referência para a escolha do provider de e-mail (VAL-34) (Stripe saiu do plano: [ADR 0022](0022-asaas-como-provider-de-pagamentos.md); a parte de Stripe do VER-22 é só referência da v0).
