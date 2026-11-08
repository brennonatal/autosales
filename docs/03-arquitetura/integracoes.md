# Integrações

Cada provider externo no alvo: contrato do adapter, como entra e sai do sistema e o que muda em relação a hoje. Adapters vivem em `autosales.modules.integrations` (ou no módulo dono, quando só ele usa) e mapeiam erros para códigos estáveis ([backend](backend-e-modulos.md#convenção-de-erros)).

Estado atual das integrações em [arquitetura atual](../01-estado-atual/arquitetura-atual.md).

## Regras comuns

- Credencial por tenant cifrada com KMS e referenciada por `credential_ref` ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)). Nunca em log.
- Toda chamada a provider de integração sai do `worker`. Exceção: a troca do código no callback OAuth, feita pela `api`, que só cifra e grava a credencial ([ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md)). Só o `worker` decifra credencial de integração ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)); o `webhooks` decifra apenas o segredo de verificação de assinatura. Ações de agenda do console viram task no `worker` (202 + resultado por SSE).
- Timeout explícito, retry com backoff e jitter só em erro retryable, circuit breaker por provider.
- Webhook de entrada chega no serviço `webhooks`, é verificado antes de qualquer parse de negócio, deduplicado e enfileirado.
- Fixtures versionadas de payload real (anonimizado) para teste de contrato de cada adapter (PRD 13.2).
- Sandbox usa adapter simulado, nunca a credencial de produção.

## WhatsApp Cloud API

Decisão sobre API direta e Tech Provider em [ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md).

### Contrato

```python
class ChannelAdapter(Protocol):
    def verify_webhook(self, headers: Mapping[str, str], raw_body: bytes, secret: str) -> None: ...
    def parse_webhook(self, raw_body: bytes) -> list[InboundEvent]: ...   # mensagens, status, template status
    async def send_text(self, to: ChannelIdentity, text: str, ctx: SendContext) -> SendResult: ...
    async def send_media(self, to: ChannelIdentity, media: MediaRef, ctx: SendContext, voice: bool = False) -> SendResult: ...
    async def send_template(self, to: ChannelIdentity, template: TemplateRef, params: list[str], ctx: SendContext) -> SendResult: ...
    async def mark_read_and_typing(self, message_id: str, ctx: SendContext) -> None: ...
    async def fetch_media(self, media_id: str, ctx: SendContext) -> bytes: ...
```

`ctx` carrega a conta de canal e a credencial já decifrada para aquela chamada.

### Webhooks

- Um endpoint por conta de canal: `POST /webhooks/whatsapp/{channel_account_id}`, com `GET` para o desafio de verificação (`hub.verify_token`).
- Hoje cada clínica tem app Meta, WABA e System User próprios. Por isso o ID da conta vai na URL: o `webhooks` sabe qual App Secret usar **antes** de interpretar o corpo e valida `X-Hub-Signature-256` sobre o corpo bruto.
- Com Tech Provider (um app da plataforma), passa a haver um App Secret só, e o roteamento vai por `phone_number_id` dentro do payload.
- Eventos tratados: mensagem recebida, status de entrega, atualização de status de template.
- O `webhooks` só grava o evento bruto e enfileira `inbound-process`; contato, conversa e mensagem são resolvidos no `worker` ([backend](backend-e-modulos.md#regras-de-dependência)).
- Status aplicado de forma monotônica: `sent → delivered → read`, sem rebaixar (regra do `apply_message_status` atual). `failed` registra o código Meta mapeado.
- Status pode chegar antes de o `wamid` ser gravado. Status com `wamid` desconhecido vai para `pending_delivery_status` e é aplicado quando o envio gravar o `wamid`.

### Envio sem idempotência no provider

A Cloud API não aceita chave de idempotência. Se a Meta aceitar o envio e o worker cair antes de gravar o `wamid`, um retry mandaria a mensagem de novo. O `message-send` grava `send_state = sending` antes da chamada; em retry, `sending` sem `wamid` vira `ambiguous` e não é reenviado sozinho ([backend](backend-e-modulos.md#idempotência)).

### Janela de 24h

| Situação | Permitido |
|---|---|
| Até 24h após a última mensagem do cliente | Texto livre e mídia |
| Depois disso, ou número novo | Só template aprovado |

- `channel_sessions.window_expires_at` (módulo `channels`) atualizado a cada inbound pelo `inbound-process`.
- A checagem acontece no `message-send`, no momento do envio. Fora da janela, texto livre retorna `WINDOW_EXPIRED` (hoje `window_expired`) e o console oferece template.
- Opt-out, consentimento e kill switch também são checados ali (`CHANNEL_POLICY_BLOCKED`). Mensagem do agente também exige `ai_mode = auto` no instante do envio; a checagem é composta no handler ([backend](backend-e-modulos.md#regras-de-dependência)).

### Templates

- Criação e submissão pelo console (`/templates`), como hoje.
- Status sincronizado pelo webhook de template e por um cron horário. Corrige o caso atual de template aprovado que seguia "pendente".
- Envio iniciado pela empresa sem forma de pagamento na WABA (erro Meta 141006) vira `CHANNEL_BILLING_MISSING`, com aviso no admin.
- Templates usados pelo sistema (handoff, follow-up, lembrete) são referenciados por papel na policy, não por nome fixo em código.

### Mídia e voz

- Inbound: `fetch_media` na task `media-prepare` do worker, grava no Cloud Storage em `tenants/{tenant_id}/media/{uuid}.{ext}` (hoje `wa-media/{clinic_id}/{uuid}.{ext}`).
- Outbound: upload pela Graph API a partir do objeto no GCS.
- Áudio como mensagem de voz: ogg/opus com `voice: true`. Sem isso chega como arquivo (lição atual).

### Origem de anúncio

Em Click-to-WhatsApp, `messages[0].referral` (`ctwa_clid`, `source_id`, `headline`, `body`) vira `attribution_touches` com `capture_method=ctwa_referral`. Sem referral, origem é `unknown` (SYS-MKT-03), sem inferência por texto da mensagem. Hoje existe heurística por "mensagem padrão"; ela pode continuar como `confidence=low`, marcada como inferida.

### O que muda

| Hoje | Alvo |
|---|---|
| Webhook no WhatsApp Trigger do n8n de cada clínica | Endpoint do serviço `webhooks` por conta |
| Token em `whatsapp_instances.access_token` em texto puro | `credential_ref` cifrado com KMS |
| Envio por várias edge functions | Uma task `message-send` com checagens centralizadas |
| Conexão manual pelo admin | Manual no início; Embedded Signup como objetivo |

## Google Calendar

Decisão em [ADR-0014](../adr/0014-calendar-provider-google.md). Implementa o contrato `CalendarProvider` do PRD (seção 0 e 8).

### Contrato

```python
class CalendarProvider(Protocol):
    async def busy_intervals(self, calendars: list[str], start: datetime, end: datetime, ctx) -> BusyResult: ...
    async def create_event(self, cal: str, ev: EventDraft, correlation_id: str, ctx) -> ProviderEvent: ...
    async def get_event(self, cal: str, event_id: str, ctx) -> ProviderEvent | None: ...
    async def update_event(self, cal: str, event_id: str, ev: EventDraft, etag: str, ctx) -> ProviderEvent: ...
    async def cancel_event(self, cal: str, event_id: str, ctx) -> None: ...
    async def find_by_correlation(self, cal: str, correlation_id: str, ctx) -> ProviderEvent | None: ...
    async def list_changes(self, cal: str, sync_token: str | None, ctx) -> ChangesPage: ...   # 410 → FullSyncRequired
    async def watch(self, cal: str, address: str, token: str, ctx) -> WatchChannel: ...
```

### Comportamento

- **OAuth por tenant** direto com o Google, sem n8n no meio. Escopos mínimos para eventos e free/busy das agendas mapeadas. Refresh token cifrado.
- **Ocupado:** a fonte (`events.list` ou `freeBusy`) é decidida no [ADR-0014](../adr/0014-calendar-provider-google.md). Restrição para a decisão: a regra atual ignora eventos de dia inteiro, cancelados e marcados como livres, e `freeBusy` não distingue dia inteiro.
- **Projeção de ocupado:** o sync incremental e a reconciliação mantêm `calendar_busy_blocks`. O console lê disponibilidade dali, com `data_freshness_at`. O agente consulta o provider no `worker` e a reserva sempre revalida no provider.
- **Reserva:** fluxo do PRD 8.2. Idempotência no provider: `events.insert` com `id` de evento definido pelo cliente (base32hex derivado do intent); duplicata retorna 409, tratada como "já criado" e resolvida com `get_event`. `correlation_id` também vai em `extendedProperties.private`, como apoio para `find_by_correlation`.
- **Meet:** quando `appointments.mode = online`, `conferenceData.createRequest` com `requestId = correlation_id` e o parâmetro `conferenceDataVersion=1` na chamada (substitui `create_meet` do n8n). A conferência pode voltar com status `pending` e sem link; nesse caso o worker relê o evento antes de enviar o link ao paciente. Link em `appointments.meeting_url`.
- **Título neutro** por padrão (PRD 8.3), sem nome de procedimento.
- **Sync incremental:** `syncToken` por agenda em `calendar_connections.sync_cursor`. Resposta `410` dispara full sync seguro, que não apaga estado de negócio (AT-15).
- **Watch:** `events.watch` aponta para `POST /webhooks/google/calendar`. O `webhooks` valida `X-Goog-Channel-Token` e enfileira um sync daquela agenda. Canais renovados por cron antes de expirar. Watch acelera, mas não substitui a reconciliação periódica.
- **Token revogado ou expirado:** `PROVIDER_AUTH_REVOKED`, `calendar_connections.connection_status=revoked`, agente para de oferecer horário daquele profissional e faz handoff, alerta para o owner e para a operação. Hoje uma credencial expirada no n8n faz nenhum agendamento concluir sem aviso.
- `google_calendar_checked` (sinal atual de que a agenda foi consultada) vira regra: sem leitura bem-sucedida do provider, `get_availability` falha com `PROVIDER_UNAVAILABLE` em vez de retornar slots só da janela interna.

### O que muda

| Hoje | Alvo |
|---|---|
| Ações `busy/create/update/cancel/create_meet` via webhook de workflow n8n por clínica, com `calendar_sync_secret` | Chamadas diretas à API do Google pelo adapter |
| Credencial OAuth no n8n | Refresh token por tenant cifrado com KMS |
| Sem sync incremental nem watch | `syncToken`, watch e reconciliação |
| Sem estado `needs_reconciliation` | State machine do PRD 4.3 |

## Meta Conversions API

- Hoje: `send-meta-conversion` envia evento com dados em hash e `event_id` quando um agendamento é confirmado; sem Pixel e token configurados, retorna `skipped`.
- Hoje dispara quando a equipe confirma o agendamento (status `agendado` → `confirmado`) ao resolver a tarefa do painel D-1, com evento `Schedule` (`agenda.tsx`). Não é confirmação de presença (comparecimento, invariante 7).
- Alvo: consumidor, no módulo `marketing`, do evento definido em D2 (`appointment.booked`, `appointment.confirmed` ou `appointment.attended`); adapter em `integrations`. D2 da [revisão do PRD](../02-requisitos/revisao-do-prd.md#decisões-pendentes-do-dono-do-produto) decide se a CAPI continua e com quais dados; o momento do disparo precisa entrar na mesma decisão. Pixel e token por tenant em `credential_ref`.
- Hash dos identificadores enviados: SHA-256 sem chave, formato exigido pela Meta. É o único lugar onde esse hash é usado ([dados](dados-e-tenancy.md#índices-obrigatórios-prd-53)).
- Payload por allowlist: nome de evento genérico, `event_id` para dedup, identificadores em hash permitidos pela política, origem. **Nunca** nome de serviço, procedimento ou qualquer dado de saúde (invariante 3, PRD 9.3).
- Envio só se o tenant tiver habilitado e a base legal/consentimento do contato permitir ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)).

## Meta Marketing API (P1)

- Hoje: tela de Gestão de Tráfego, tabelas `ads_*`, funções `meta-ads-sync` e `meta-ads-analyze` sem agendamento e token global `META_ADS_TOKEN`.
- Alvo: `AdPlatformAdapter` do PRD 9.1 com operações `draft`, `create_paused`, `activate`, `update`, `pause`, `get_metrics`, sem decisão de LLM no adapter.
- Conta de anúncios **da clínica**, conectada por OAuth do tenant (`ad_account_connections`), não token global.
- Execução só com aprovação de revisão imutável e `BudgetGuard`. Pausa tem prioridade sobre qualquer outra mutação.
- Sync de métricas por cron, respeitando quota; métricas exibidas como "reportado pelo provider" com timestamp.
- Até o M5 só existe captura de origem. Briefs e rascunhos entram junto com a Marketing API no M5 ([roadmap](../06-planejamento/roadmap.md#mudanças-em-relação-ao-prd)).

## Stripe

- Hoje: previsto; estado de preços e checkout a confirmar. Planos da plataforma: Start R$ 449, Pro R$ 647, Clínica R$ 997, Enterprise personalizado. Sem trial.
- Alvo: módulo `billing`.
  - Checkout para assinar e Customer Portal para trocar plano e forma de pagamento.
  - Webhook em `POST /webhooks/stripe`, validado por `Stripe-Signature` (inclui timestamp, com tolerância contra replay) e deduplicado pelo `event.id`.
  - `tenants.plan_status` derivado dos eventos de assinatura. `pending` até WhatsApp configurado e pagamento confirmado, como hoje.
  - Contas cortesia (`is_courtesy`) ficam fora do Stripe e das métricas de receita.
- Uso medido (`usage_records`) fica pronto para franquias; cobrança por uso só quando houver plano que use.

## E-mail transacional

- Hoje: Resend previsto, sem uso confirmado.
- Alvo: adapter `EmailSender.send(template_id, to, params)` no módulo `integrations`, chamado por `identity` (convites) e `messaging_automation` (avisos). Um provider (Resend continua candidato). Templates no repo.
- E-mails de autenticação (verificação, redefinição de senha) saem pelo Identity Platform com templates customizados e link para `/auth/action` do `web`.
- Domínio de envio com SPF, DKIM e DMARC. Conteúdo sem dado de saúde.

## LLM

Interface, roteamento por capacidade, budgets e evals em [agent runtime](agent-runtime.md#interface-de-llm-provider). Seleção em [ADR-0012](../adr/0012-provider-de-llm.md).

| Hoje | Alvo |
|---|---|
| OpenAI no nó AI Agent do n8n e no `suggest-reply`, chave global | `LLMProvider` com adapters; chave da plataforma no Secret Manager |
| Modelo escolhido no workflow da clínica | `model_profile` na policy publicada, escolhido por eval |
| Transcrição e descrição de imagem dentro do workflow | `transcribe` e `describe_image` pela mesma interface |
| Sem medição de custo por conversa | Tokens e custo por turno em `agent_turns` |
