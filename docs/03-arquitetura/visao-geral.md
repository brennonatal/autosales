# Arquitetura alvo: visão geral

Como a plataforma `autosales` se organiza no GCP. Os ADRs da fundação foram aceitos em ACE-02 (10/11/2026); as VAL-* seguem abertas e podem reabrir um ADR ([Pendências](../pendencias/README.md)). A plataforma é desenhada do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md)): o Glow Hub (v0) entra como referência de capacidades e fonte de lições, sem prender schema, nome, tela ou fluxo. Não há migração de dados da v0. O que a v0 faz hoje está em [01-estado-atual](../01-estado-atual/arquitetura-atual.md).

Os requisitos vêm do [System PRD](../02-requisitos/system-prd.md) e do [Catálogo de features](../02-requisitos/catalogo-de-features.md).

## Documentos deste grupo

| Documento | Conteúdo |
|---|---|
| [backend-e-modulos.md](backend-e-modulos.md) | Pacote Python `autosales`, módulos, camadas, entrypoints, outbox, idempotência, erros |
| [agent-runtime.md](agent-runtime.md) | Pipeline do agente, tools, uso da configuração publicada, evals |
| [modelo-de-dados.md](modelo-de-dados.md) | Fonte de verdade de tabelas, colunas, estados e índices |
| [dados-e-tenancy.md](dados-e-tenancy.md) | Convenções de dados, RLS, papéis de banco, projeções, realtime, retenção |
| [configuracoes.md](configuracoes.md) | Modelo de configuração: escopos, release, publicação, `policy_version` |
| [ux-e-interface.md](ux-e-interface.md) | Arquitetura de informação, telas, fluxos, design system |
| [frontend.md](frontend.md) | Next.js, auth, SSE, área admin, widget |
| [integracoes.md](integracoes.md) | WhatsApp, Google Calendar, Meta, Asaas, Autentique (PROJ-4), e-mail, LLM, provider de voz (proposta), geração de mídia e publicação orgânica (P3, proposta) |
| [seguranca-e-lgpd.md](seguranca-e-lgpd.md) | RBAC, MFA, KMS, LGPD, modelo de ameaças |

Infra (projetos, rede, deploy, custos) fica em [04-infra](../04-infra/gcp-topologia.md).

## Contexto (C4 nível 1)

```mermaid
flowchart LR
  subgraph Pessoas
    OW[Dono da clínica<br/>owner]
    ST[Equipe da clínica<br/>staff]
    PA[Paciente / contato]
    OP[Operação da plataforma]
  end
  AS[[autosales<br/>SaaS multi-tenant]]
  WA[WhatsApp Cloud API<br/>app Meta por clínica]
  GC[Google Calendar<br/>OAuth por clínica]
  META[Meta CAPI e<br/>Marketing API]
  LLM[Provider de LLM<br/>OpenAI / Vertex AI / Anthropic]
  STR[Asaas]
  AUT[Autentique<br/>PROJ-4]
  EM[E-mail transacional]
  VOZ[Provider de voz<br/>Google TTS e ElevenLabs, proposta]
  GEN[Fornecedores de geração de mídia<br/>P3, proposta]
  IDP[Identity Platform]

  OW -->|console| AS
  ST -->|console| AS
  OP -->|área admin| AS
  PA <-->|mensagens| WA
  PA -.->|widget web, PROJ-6| AS
  WA <-->|webhooks / envio| AS
  AS <-->|free/busy, eventos, watch| GC
  AS -->|conversões, campanhas P1,<br/>posts orgânicos P3| META
  AS <-->|imagem, vídeo, avatar,<br/>webhooks| GEN
  AS -->|geração, transcrição, visão| LLM
  AS <-->|assinatura, webhooks| STR
  AS <-->|termo de consentimento, webhooks| AUT
  AS -->|convites, avisos| EM
  AS <-->|login, MFA| IDP
  AS -->|nota de voz, clone| VOZ
  PA <-->|ligação WhatsApp, P1| WA
  WA -->|SIP das ligações| VOZ
  VOZ -->|Custom LLM por fala| AS
```

## Containers (C4 nível 2)

```mermaid
flowchart TB
  subgraph Borda
    LB[HTTPS Load Balancer<br/>+ Cloud Armor]
  end
  subgraph CloudRun[Cloud Run, southamerica-east1]
    WEB[web<br/>Next.js standalone<br/>console + admin]
    API[api<br/>FastAPI autenticada<br/>SSE do inbox]
    WH[webhooks<br/>mesma imagem do backend<br/>verifica, persiste, enfileira]
    WK[worker<br/>mesma imagem<br/>recebe Cloud Tasks]
    VC[voice<br/>mesma imagem<br/>agente em ligação, proposta]
    JOB[Cloud Run Jobs<br/>migrações Alembic]
  end
  subgraph Async
    CT[Cloud Tasks<br/>filas por classe de latência]
    SCH[Cloud Scheduler<br/>sweeper, reconciliação, sync]
  end
  subgraph Dados
    SQL[(Cloud SQL PostgreSQL 16<br/>RLS por tenant, outbox,<br/>scheduled_jobs)]
    GCS[(Cloud Storage<br/>mídia e assets, privado)]
    SM[Secret Manager]
    KMS[Cloud KMS]
  end
  IDP[Identity Platform]
  OBS[Cloud Logging / Trace /<br/>Monitoring / Error Reporting]

  Browser((Navegador)) --> LB
  Meta((Meta)) --> LB
  Google((Google)) --> LB
  Asaas((Asaas)) --> LB
  Autentique((Autentique<br/>PROJ-4)) --> LB
  LB -->|app.dominio /*| WEB
  LB -->|app.dominio /api/*| API
  LB -->|hooks.dominio| WH
  WEB -->|SSR com cookie,<br/>via domínio do LB| LB
  API --> SQL
  WH --> SQL
  WK --> SQL
  JOB --> SQL
  API -->|após commit,<br/>antes da resposta| CT
  WH -->|após commit,<br/>antes da resposta| CT
  WK -->|após commit,<br/>antes da resposta| CT
  CT -->|HTTP + OIDC| WK
  SCH -->|HTTP + OIDC| WK
  API --> GCS
  WK --> GCS
  API --> IDP
  API -->|cifra credencial;<br/>chave pii-fields| KMS
  WK --> KMS
  WH --> KMS
  API --> SM
  WK --> SM
  CloudRun --> OBS
  SQL -.->|LISTEN/NOTIFY| API
  Voz((Provider de voz<br/>proposta)) --> LB
  LB -->|voice.dominio| VC
  VC --> SQL
  VC -->|call-tool| CT
  SQL -.->|LISTEN/NOTIFY| VC
```

| Container | Papel | Exposição |
|---|---|---|
| `web` | Console da clínica e área admin da plataforma. Sem segredos de negócio | Público via LB |
| `api` | API `/api/v1` autenticada (sessão Identity Platform), RBAC, SSE do inbox. Não chama provider externo, exceto a troca do código OAuth no callback. E-mail de convite sai pela outbox (`invitation-send`, no `worker`) | Público via LB, só path `/api/*` |
| `webhooks` | Ingress de WhatsApp, Google, Meta, Asaas e Autentique (PROJ-4). Valida assinatura, deduplica, grava o evento bruto e enfileira. Não lê conversa, não chama LLM | Público via LB, host separado |
| `worker` | Turnos do agente, envio de mensagens, agenda, lembretes, sync, reconciliação | Privado. Só Cloud Tasks e Cloud Scheduler invocam (IAM) |
| `voice` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), PROJ-5) | Endpoint do agente em ligação: recebe cada fala do provider de voz (Custom LLM), chama o LLM, enfileira as tools para o `worker` e devolve a resposta validada. Não chama Google, Meta nem provider de voz; não decifra credencial | Público via LB, host `voice.<dominio>`; token por agente |
| Cloud Run Jobs | `alembic upgrade`; `db-export`, export lógico diário do banco de prod (proposta, ACE-39, [topologia](../04-infra/gcp-topologia.md#cloud-run-jobs)) | Execução manual ou pelo pipeline; `db-export` pelo Cloud Scheduler |

`api`, `webhooks` e `worker` são **a mesma imagem** (o `voice` proposto também) com entrypoints diferentes ([backend-e-modulos.md](backend-e-modulos.md#entrypoints)). A separação em `worker-inbound`, `worker-scheduling` e `worker-marketing` (PRD 12.1) só acontece quando a escala pedir; as filas já nascem separadas, então a divisão é configuração de destino da fila. Decisão em [ADR-0006](../adr/0006-cloud-run-como-compute.md).

## Fluxo de uma mensagem do WhatsApp até a resposta

Equivale ao "Fluxo A" do PRD (4.4) e ao pipeline 7.1. Detalhes do agente em [agent-runtime.md](agent-runtime.md).

```mermaid
sequenceDiagram
  autonumber
  participant P as Paciente
  participant M as WhatsApp Cloud API
  participant H as webhooks
  participant DB as Cloud SQL
  participant Q as Cloud Tasks
  participant W as worker
  participant L as LLM provider
  participant G as Google Calendar
  participant A as api (SSE)

  P->>M: mensagem
  M->>H: POST /webhooks/whatsapp/{channel_account_id}
  H->>H: valida X-Hub-Signature-256 com o App Secret da conta
  H->>DB: tx: provider_event_dedup, inbound_events, outbox
  H->>Q: task inbound-process (nome = hash de dedup_key:geração)
  H-->>M: 200 (alvo p95 < 2s)
  Q->>W: POST /tasks/inbound-process
  W->>DB: tx: contato (e oportunidade, se não há aberta), conversa, janela 24h, origem, mensagem,<br/>outbox (agent-turn, media-prepare se houver), NOTIFY
  W->>Q: task agent-turn (schedule = agora + debounce)<br/>e media-prepare
  DB-->>A: NOTIFY (ids) → SSE para o inbox
  Note over Q: novas mensagens no intervalo geram nova task;<br/>a anterior vira no-op
  Q->>W: POST /tasks/media-prepare (em paralelo ao debounce)
  W->>L: transcrição / descrição
  Q->>W: POST /tasks/agent-turn
  W->>DB: tx curta: lease da conversa, confere se é a última mensagem,<br/>kill switch, ai_mode, handoff, anti-loop
  Note over W: mídia ainda não pronta: reagenda, até 3 vezes
  W->>L: plano estruturado (tools tipadas), fora de transação
  W->>W: PolicyDecisionService autoriza ou nega
  W->>DB: tx: appointment_intents pending + appointments pending_provider (PRD 8.2)
  W->>G: get_availability / book_appointment (via Scheduling), fora de transação
  W->>DB: tx: resultado da reserva
  W->>W: compõe a resposta e roda o validador de saída
  W->>DB: tx final: estado, mensagens de saída, outbox, libera lease
  Q->>W: POST /tasks/message-send
  W->>W: elegibilidade de canal (ai_mode, janela, template, consentimento)
  W->>M: envio (blocos em ordem, "digitando" entre eles)
  M-->>H: status sent/delivered/read
  H->>DB: provider_event_dedup, inbound_events, outbox
  Q->>W: POST /tasks/delivery-status (fila própria)
  W->>DB: delivery_state sem rebaixar
```

Lições da v0 que este fluxo trata por design ([Operação e lições](../01-estado-atual/operacao-e-licoes.md)):

| Lição | Requisito de desenho | Mecanismo |
|---|---|---|
| L4: mensagem caiu em outra clínica | O tenant é resolvido antes de qualquer leitura de negócio e nunca vem de valor copiado em fluxo | `webhooks` resolve a conta de canal por função estreita e valida a assinatura com o segredo dela ([Modelo de dados](modelo-de-dados/canais-e-conversas.md#channel_accounts)) |
| L3: resposta só à última mensagem, uma resposta por vídeo | Um turno responde ao lote inteiro de mensagens pendentes | Debounce com task agendada e lease por conversa; o turno marca `messages.turn_id` ([agent runtime](agent-runtime.md#debounce-de-mensagens)) |
| L5, L6: correção que não chega a todas as clínicas; histórico preso a chave de sessão | Um runtime para todos os tenants; histórico é dado da conversa | Configuração por release ([Configurações](configuracoes.md)); contexto lido de `messages` e `conversation_state` |
| L21: o modelo nem sempre obedece ao prompt | Regra crítica fica fora do modelo | Tools tipadas, `PolicyDecisionService` e validador de saída. Cada fase em transação curta; chamada externa fora de transação ([agent runtime](agent-runtime.md#transações-do-turno)) |
| L13: pausa divergente entre dois armazenamentos | Uma fonte para quem responde a conversa | `conversations.ai_mode` |
| L16: agente em silêncio por dias sem alerta | Silêncio do agente é detectado pela plataforma | Alerta de "agente silencioso" e backlog de filas ([observabilidade](../04-infra/observabilidade.md)) |

## Princípios

### Invariantes do PRD (seção 0) e onde cada um é garantido

| # | Invariante | Mecanismo alvo |
|---|---|---|
| 1 | Agente não afirma agendamento sem confirmação verificada | Resposta composta a partir de `AppointmentActionResult.status`; validador pós-LLM bloqueia texto que afirma reserva sem `confirmed` no turno ([agent-runtime](agent-runtime.md#composição-da-resposta)); na voz, o áudio só renderiza o texto validado; na ligação, "agendado" só com `confirmed` e confirmação por texto depois (proposta, ADR 0026, ADR 0027) |
| 2 | LLM só muta estado por tools tipadas e políticas determinísticas | Tools com schema Pydantic; `PolicyDecisionService` antes de cada execução. O LLM não tem acesso ao banco; só o tool executor muta estado, via casos de uso; na ligação, as tools executam no `worker` (proposta) |
| 3 | Nenhuma informação de saúde vinculada a pessoa vai para ads | Adapter de CAPI só aceita payload de allowlist; marketing recebe agregados ([integrações](integracoes.md#meta-conversions-api)) |
| 4 | Tudo pertence a exatamente um `tenant_id` | RLS com `set_config('app.tenant_id', :tenant_id, true)` por transação + filtro no repositório + testes cross-tenant ([dados](dados-e-tenancy.md#rls)) |
| 5 | Dedup e idempotência em evento externo e mutação crítica | `provider_event_dedup`, `Idempotency-Key`, `consumer_dedup` por consumidor, `agent_turns.trigger_key` por turno; nome de task só no curto prazo ([backend](backend-e-modulos.md#idempotência)); evento pós-chamada deduplicado por `(provider, provider_call_id, event)` (proposta) |
| 6 | Marketing propõe, mas não publica ou gasta fora da política | Aprovação de revisão imutável com hash; `BudgetGuard` no executor (P1) |
| 7 | `appointment.confirmed` não prova comparecimento | `attended`/`no_show` exigem `attendance_source` confiável |
| 8 | Consentimento e elegibilidade validados antes do envio | Checagem no `message-send`, no instante do envio, não no momento do agendamento do job; ligação: elegibilidade checada a cada fala e, na ligação ativa (PROJ-6), permissão de ligação vigente |

### Princípios de construção

- **Do zero, com a v0 como referência.** Modelo, nomes, estados e telas nascem do PRD e do [catálogo](../02-requisitos/catalogo-de-features.md). Capacidades da v0 são insumo do catálogo, não piso. Sem migração de dados ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md)).
- **Estúdio de conteúdo (P3, proposta).** Módulo `content`, estrategista como job do `marketing`, fornecedores de geração atrás de adapter e montagem de vídeo num deploy do `worker` com mais recurso (`worker-media`). A edição de vídeo é um plano de edição declarativo gravado pela `api` e renderizado com FFmpeg no mesmo `worker-media`; a transcrição da legenda é chamada só pelo `worker`. Nenhuma exceção nova à regra do `worker` ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md), [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)).
- **Monolito modular primeiro.** Um pacote Python, módulos por contexto do PRD, sem chamadas de rede entre módulos ([ADR-0003](../adr/0003-modular-monolith-fastapi.md)).
- **Postgres é a fonte de verdade.** Fila, cache e provider externo nunca são o único registro de estado crítico. Redis não entra no P0.
- **Efeito externo só pelo worker.** `api` e `webhooks` gravam e enfileiram. Quem fala com Google, Meta, Asaas, Autentique e LLM é o `worker`. Única exceção aceita: a `api` troca o código do callback OAuth (Google, Meta) por tokens e grava a credencial cifrada, sem decifrar nenhuma ([ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md)). Segunda exceção, proposta ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-27): o serviço `voice` chama o LLM de forma síncrona durante uma ligação e grava o estado da chamada; as tools continuam no `worker`. O copilot também roda no `worker`, como task, com resultado por SSE. No console, disponibilidade lê a projeção `calendar_busy_blocks`; reservar, remarcar e cancelar viram task com resposta 202 e resultado por SSE. Por isso a `api` não decifra credencial de integração ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)).
- **At least once + idempotência.** Nenhuma etapa depende de entrega única de webhook ou de fila.
- **Regra crítica no servidor, não no prompt.** Lição L21 de [operação e lições](../01-estado-atual/operacao-e-licoes.md).
- **Configuração por tenant, código único.** Nada de um fluxo por clínica. Diferenças entre clínicas são releases de configuração publicados ([Configurações](configuracoes.md)).
- **Sem PII em logs e traces.** `tenant_hash`, IDs e códigos; conteúdo de mensagem nunca.
- **Extrair só com necessidade medida.** Novo serviço, Pub/Sub, Redis ou Temporal entram por ADR quando houver evidência ([ADR-0008](../adr/0008-filas-outbox-cloud-tasks.md)).
