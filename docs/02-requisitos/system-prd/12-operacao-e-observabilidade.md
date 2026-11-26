# 12. Operação, deployment e observabilidade

Seção 12 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 11. Requisitos não funcionais (NFRs)](11-requisitos-nao-funcionais.md) · [13. Testes de aceitação e gates de release →](13-testes-de-aceitacao.md)

## 12.1 Topologia proposta

Topologia alvo no Cloud Run ([ADR 0006](../../adr/0006-cloud-run-como-compute.md), [ADR 0008](../../adr/0008-filas-outbox-cloud-tasks.md)):

- `web` (Next.js): console da clínica e área admin. Widget (bundle isolado) só em P2.
- `api` (FastAPI modular monolith com módulos por contexto).
- `webhooks` (ingress de providers, isolado da API autenticada).
- `worker` único (mensagens, agent jobs, reconciliação, lembretes, sync, marketing P1). Workers separados só quando a escala pedir.
- `voice` (proposta, [ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-27, PROJ-5): endpoint do agente em ligação, chamado pelo provider de voz (Custom LLM). Chama o LLM; as tools ficam no worker.
- Cloud SQL (PostgreSQL), storage privado, Secret Manager com KMS, Cloud Tasks e logs/metrics/traces.
- Sem Redis no P0 ([ADR 0008](../../adr/0008-filas-outbox-cloud-tasks.md)); estado crítico só no Postgres.
- Orçamentos GCP: staging US$ 100/mês, prod US$ 500/mês sem LLM, alertas em 50, 90 e 100% (ACE-24, 10/11/2026). O custo de voz também fica fora desses tetos ([custos](../../04-infra/custos.md#6-voz)).

Ambientes independentes: `local`, `staging`, `production`; provedores externos com contas/números de teste e *feature flags*. Secrets fora do repositório.

## 12.2 Observabilidade mínima

| Dashboard/alerta | Medida |
|---|---|
| Inbound | Webhooks validados, duplicados, latência, backlog, dead letters |
| Agente | Tool failure, taxa de handoff, custo/tokens, p95 de turno, safety blocks, agente silencioso (NFR-16) |
| Agenda | Slot conflict, pending > threshold, sync lag, `needs_reconciliation`, provider 429/5xx, OAuth do Google expirado. SLO de consistência agenda × provider (ACE-24, [Observabilidade](../../04-infra/observabilidade.md#slos)) |
| Mensageria | Falhas, templates bloqueados, template aprovado sem sync, WABA sem forma de pagamento (erro 141006), opt-out, status de entrega |
| Marketing | Publish failures, approval expiry, spend sync lag, cap threshold, account disconnected |
| Tenancy | Tentativas cross-tenant, operações negadas, convites suspeitos |
| Billing | Consumo agregado, limites, excedente por conversa (DEC-33), conversas não faturadas (critério em DEC-36), duplicidade detectada |

## 12.3 Manual runbooks indispensáveis

1. Calendário indisponível ou token revogado.
2. Reserva em `needs_reconciliation`.
3. WhatsApp com webhook/queue falhando.
4. Agente em loop ou com falha de segurança.
5. Campanha publicitária excedendo limiar ou métricas defasadas.
6. Isolamento entre tenants / incidente de vazamento.
7. Job reprocessado em duplicidade.
8. Pedido de exclusão/exportação de dados.
9. Agente silencioso (inbound elegível sem resposta).
10. OAuth do Google expirado ou revogado em uma clínica.
11. Template aprovado na Meta sem sync de status.
12. WABA sem forma de pagamento (erro 141006).

**Gate do go-live da clínica piloto:** app OAuth do Google publicado e verificado para os escopos de Calendar (em modo Testing o refresh token expira em 7 dias). Pedido iniciado no PROJ-1, como o do Tech Provider (DEC-31).
