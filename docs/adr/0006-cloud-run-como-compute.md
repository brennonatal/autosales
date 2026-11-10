# 0006. Cloud Run como compute

- **Status:** Proposta
- **Data:** 08/11/2026
- **Relacionadas:** [0003](0003-modular-monolith-fastapi.md), [0004](0004-frontend-nextjs.md), [0008](0008-filas-outbox-cloud-tasks.md), [0010](0010-realtime-sse-listen-notify.md), PRD seção 12.1, NFR-02, NFR-03, NFR-10

## Contexto

- Carga atual pequena: 2 clínicas, tráfego de WhatsApp em rajadas no horário comercial e rotinas de cron (glow-hub-docs, `docs/03-operacao/rotinas-automaticas.md`).
- NFR-02 pede ack de webhook p95 < 2 s. NFR-03 pede primeira resposta do agente p95 < 15 s.
- NFR-10 pede escalar workers independentemente da API.
- Não há time de plataforma. Operar cluster Kubernetes não cabe agora.

## Decisão

Cloud Run (região `southamerica-east1`) para todo o compute:

| Serviço | Imagem | Ingress | Notas |
|---|---|---|---|
| `web` | Next.js standalone | Load Balancer | Console e admin |
| `api` | backend | Load Balancer | API `/api/v1` (ver [0004](0004-frontend-nextjs.md)) e SSE; timeout de request até 60 min para SSE ([0010](0010-realtime-sse-listen-notify.md)) |
| `webhooks` | backend | Load Balancer, rotas só de webhook | Valida assinatura, persiste, enfileira e responde. `min-instances=1` em prod para o ack (NFR-02) |
| `worker` | backend | Interno; só Cloud Tasks e Cloud Scheduler (OIDC) | Processa agente, agenda, mensagens. Timeout alinhado ao `dispatchDeadline` do Cloud Tasks |

- **Cloud Run Jobs:** migrações Alembic antes de cada deploy, ETL da migração ([0017](0017-migracao-por-clinica-sem-dual-write.md)), tarefas pontuais.
- **Cloud Scheduler:** crons (sweeper da outbox e de `scheduled_jobs`, reconciliação de agenda, sync de anúncios), chamando o `worker` com token OIDC.
- Acesso ao Cloud SQL por IP privado com Direct VPC egress.
- Cada serviço com service account própria e permissões mínimas.
- Separar `worker` em `worker-inbound`, `worker-scheduling` e `worker-marketing` (topologia do PRD) só quando métricas de fila ou isolamento de falha pedirem. A separação é de deploy, não de código.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| GKE Autopilot | Mais controle, mas exige operar manifests, upgrades e rede de cluster. Sem necessidade no volume atual |
| Compute Engine (VMs) | Patching, escala e deploy manuais |
| Cloud Functions | Uma função por endpoint reproduz a fragmentação das edge functions |
| App Engine | Menos flexível que Cloud Run e sem vantagem para containers |
| Worker em loop de polling (SKIP LOCKED) | Precisa de instância sempre ligada com CPU alocada. Cloud Tasks empurra o trabalho para o `worker` ([0008](0008-filas-outbox-cloud-tasks.md)) |

## Consequências

**Positivas**
- Sem servidores para gerenciar. Deploy por revisão com traffic split e rollback ([0015](0015-terraform-e-github-actions.md)).
- Escala por serviço: `worker` cresce sem afetar `api` e `webhooks`.
- Ingress isolado dos webhooks, como pede o PRD (10.1).

**Negativas**
- Cold start. Mitigado com `min-instances` nos serviços sensíveis a latência em prod, com custo fixo.
- Sem processamento em background fora de request no modo de cobrança por request. Todo trabalho assíncrono precisa chegar como request (Cloud Tasks/Scheduler).
- Conexões ao Postgres crescem com o número de instâncias. Limitar `max-instances` e o pool por instância ([0007](0007-cloud-sql-postgres-e-rls.md)).
- SSE limitado ao timeout máximo de 60 min por request; o cliente reconecta.

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] `min-instances` e concorrência de cada serviço, medidos em staging com carga simulada.
- [ ] Cobrança por instância (CPU sempre alocada) para a `api` se o custo das conexões SSE abertas for menor assim.
- [ ] Timeout de backend no Load Balancer para conexões SSE longas.
