# 0010. Realtime com SSE e LISTEN/NOTIFY

- **Status:** Aceita (10/11/2026, ACE-02)
- **Data:** 08/11/2026
- **Relacionadas:** [0004](0004-frontend-nextjs.md), [0006](0006-cloud-run-como-compute.md), [0007](0007-cloud-sql-postgres-e-rls.md)

## Contexto

O painel atual usa Supabase Realtime (`postgres_changes`) em quatro telas (glow-hub-frontend, `src/routes/_app/`):

| Tela | Tabelas observadas | O que faz ao receber |
|---|---|---|
| Conversas | `conversations`, `messages` | Recarrega lista, conversa aberta e notificação global |
| Agenda | `appointments`, `operator_tasks` | Recarrega agendamentos e tarefas D-1 |
| CRM | `opportunities` | Recarrega o quadro |
| Dashboard | `appointments`, `conversations` | Recarrega indicadores |

O padrão é "evento avisa, cliente busca de novo". O conteúdo do evento quase não é usado.

Restrições do alvo:
- O frontend não acessa o banco ([0004](0004-frontend-nextjs.md)).
- Cloud Run limita cada request a 60 min, inclusive streaming. A documentação recomenda clientes que reconectam e um mecanismo externo para sincronizar instâncias.

## Decisão

- **SSE** na `api`: `GET /api/v1/stream` (mesmo caminho no navegador e na `api`, ver [0004](0004-frontend-nextjs.md)), autenticado, escopo de um tenant.
- **LISTEN/NOTIFY** no Postgres como barramento entre instâncias:
  - Cada instância da `api` mantém uma conexão dedicada com `LISTEN autosales_events`, direta ao Cloud SQL e fora do pool. LISTEN/NOTIFY não funciona através de pooler em modo transação. Se entrar pooler ([0007](0007-cloud-sql-postgres-e-rls.md)), ele atende só o tráfego transacional e esta conexão continua direta (ou em session mode).
  - Mudanças relevantes emitem `NOTIFY` dentro da transação de negócio (entregue só no commit), com payload mínimo: `tenant_id`, `kind` (ex.: `message.created`, `conversation.updated`), `id`. Sem PII e bem abaixo do limite de 8.000 bytes do NOTIFY.
  - A instância repassa o evento aos clientes conectados daquele tenant, conferindo papel e escopo.
- O evento só avisa. O cliente busca o recurso pela API REST.
- Reconexão: o cliente reconecta ao cair (timeout de 60 min, deploy, rede) e refaz as consultas da tela. Não há replay de eventos perdidos; o refetch cobre a lacuna.
- Autenticação do stream pelo cookie de sessão HttpOnly, com `web` e `api` na mesma origem ([0004](0004-frontend-nextjs.md), [frontend](../03-arquitetura/frontend.md#auth-com-identity-platform)). `EventSource` nativo envia o cookie; header `Authorization` não é necessário.
- Polling com intervalo longo como fallback quando o stream falhar.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Firestore com listeners em tempo real | Segundo banco, escrita duplicada e regras de segurança paralelas à RLS. Considerar se LISTEN/NOTIFY não escalar |
| WebSocket | Comunicação é só servidor → cliente. SSE é HTTP simples e passa por Load Balancer e proxies sem configuração extra |
| Pub/Sub com assinatura por instância | Assinaturas efêmeras por instância são trabalhosas. O Postgres já está na transação |
| Serviço de terceiros (Ably, Pusher) | Mais um subprocessador. Ganho pequeno para payload só com IDs |
| Só polling | Inbox de WhatsApp precisa de atualização em segundos. Polling curto custa mais requests e banco |
| Manter Supabase Realtime | Contraria [0001](0001-migracao-total-para-gcp.md) |

## Consequências

**Positivas**
- Sem infraestrutura nova: usa Postgres e `api` já existentes.
- Evento emitido só após commit, coerente com o que o cliente vai ler.
- Payload sem dado pessoal.

**Negativas**
- Uma conexão de banco a mais por instância da `api`, além das conexões SSE abertas mantendo instâncias vivas.
- NOTIFY não é durável. Instância desconectada perde eventos até reconectar; o refetch cobre.
- Volume alto de NOTIFY pesa no Postgres. Para dezenas de clínicas não é problema; revisar com métricas.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Timeout do backend no HTTPS Load Balancer para conexões SSE longas com Cloud Run.
- [ ] Comportamento de buffering de proxies (desligar compressão e buffering na rota de stream).
- [ ] Custo de manter conexões abertas na `api` (cobrança por request vs por instância).

## Complemento de 12/11/2026

Da revisão de infraestrutura de 12/11/2026, aceito em 25/11/2026 (ACE-40). Detalha a reconexão sem mudar a decisão.

A decisão cobre a queda do stream do navegador, mas não a queda da conexão `LISTEN` da instância. Num failover do HA, numa manutenção do Cloud SQL ou num reset de TCP, o `LISTEN` cai e o stream SSE do navegador continua aberto. Os `NOTIFY` emitidos até o `LISTEN` voltar se perdem, e nenhum cliente refaz consulta. A consequência negativa "o refetch cobre" só vale com estas regras:

- Ao recriar o `LISTEN`, a instância manda o evento `resync` a todos os seus streams SSE. O cliente trata `resync` como uma reconexão e refaz as consultas da tela.
- A conexão `LISTEN` tem keepalive TCP e um teste periódico, para a queda silenciosa ser detectada em segundos.
- O stream manda heartbeat, e uma mutação pendente (202) não depende só do SSE.

Detalhe em [Dados e tenancy, Realtime](../03-arquitetura/dados-e-tenancy.md#realtime) e [Frontend](../03-arquitetura/frontend.md#inbox-em-tempo-real-sse).

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-37): a consequência "volume alto de NOTIFY pesa no Postgres; revisar com métricas" ganha métrica e limite: status de entrega não emite NOTIFY por mensagem, o uso da fila de notificações tem alerta, e o teste de carga mede a espera de commit com rajada de status. Se ela pesar, tirar o NOTIFY da transação de negócio pede nova ADR. Detalhe em [Dados e tenancy, Realtime](../03-arquitetura/dados-e-tenancy.md#realtime).
