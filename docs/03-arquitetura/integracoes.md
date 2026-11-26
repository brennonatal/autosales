# Integrações

Cada provider externo no alvo: contrato do adapter, como entra e sai do sistema e quais lições da v0 o desenho trata. Adapters vivem em `autosales.modules.integrations` (ou no módulo dono, quando só ele usa) e mapeiam erros para códigos estáveis ([backend](backend-e-modulos.md#convenção-de-erros)). Conexões, credenciais e estados estão no [Modelo de dados](modelo-de-dados/integracoes.md); o que a configuração aponta, em [Configurações, integrações](configuracoes/catalogo-integracoes-e-pagamentos.md#integrações).

Como a v0 integra hoje está em [arquitetura atual](../01-estado-atual/arquitetura-atual.md); serve de lição, não de desenho ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)).

## Regras comuns

- Credencial por tenant cifrada com KMS e referenciada por `credential_ref` ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)). Nunca em log.
- Toda chamada a provider de integração sai do `worker`. Exceção: a troca do código no callback OAuth, feita pela `api`, que só cifra e grava a credencial ([ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md)). Só o `worker` decifra credencial de integração ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)); o `webhooks` decifra apenas o App Secret de verificação, que recebe da função de resolução ([dados](dados-e-tenancy.md#operações-cross-tenant)). Ações de agenda do console passam primeiro pelas checagens de banco na `api`, que respondem 409 ou 422 na hora, e depois viram task no `worker` (202 + resultado por SSE; [PRD 6.3](../02-requisitos/system-prd/06-apis-e-tools.md)).
- Timeout explícito, retry com backoff e jitter só em erro retryable, circuit breaker por escopo de falha.
- **Uma camada de retry por tipo de erro** (proposta da revisão de infraestrutura de 12/11/2026, ACE-33). O backoff do Cloud Tasks não tem jitter, e retry no adapter somado ao da fila multiplica as chamadas. Dentro do handler, no máximo 1 retry rápido, só para erro de rede. Rate limit (429, 503 com `Retry-After`, códigos de limite da Meta em VER-67): o handler não devolve 5xx; volta a linha da outbox a `pending` com `schedule_at = agora + Retry-After + jitter` e nova geração, e responde 2xx. O resto é retry da fila.
- **Chave do breaker** (proposta da revisão de infraestrutura de 12/11/2026, ACE-34). Um breaker só por provider deixaria a falha de uma clínica derrubar a integração de todas. A chave segue quem causou o erro:
  - erro da credencial ou da cota de um tenant (401/403, `invalid_grant`, 429 de cota por usuário do Google, erro de conta ou pagamento da WABA): breaker da conexão (`calendar_connection`, `channel_account`, `ad_account_connection`, `conversion_api_connection`). Não conta para o breaker do provider;
  - 5xx ou timeout em conexões de vários tenants: breaker do provider (e do endpoint, quando o provider tem cotas por endpoint);
  - LLM: por provider e modelo, com a chave da plataforma ([provider indisponível](agent-runtime.md#provider-de-llm-indisponível)).
  - O estado fica em memória em cada instância do `worker`, como no LLM ([ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md)). Limiares (erros para abrir, janela, meia-abertura) medidos no teste de carga do go-live, junto do VAL-48 (VAL-54). Credencial revogada continua com o tratamento próprio da conexão (`status = broken`, abaixo).
- Webhook de entrada chega no serviço `webhooks`, é verificado antes de qualquer parse de negócio, deduplicado e enfileirado.
- Fixtures versionadas de payload real (anonimizado) para teste de contrato de cada adapter (PRD 13.2).
- Sandbox usa adapter simulado, nunca a credencial de produção.

## WhatsApp Cloud API

Decisão sobre API direta e Tech Provider em [ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md). Clínicas novas usam o modelo B (Tech Provider + Embedded Signup, `tech_provider`), com pedido à Meta já no PROJ-1; a clínica piloto usa o modelo A (`own_app`). Sem aprovação a tempo, conexão assistida (DEC-31, 10/11/2026).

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

Ligações (proposta, ADR 0027): `update_call_settings(phone_number_id, calling, sip)`, `get_call_settings(phone_number_id)`; `request_call_permission` por template `call_permission_request` (PROJ-6).

### Webhooks

- A resolução do tenant depende do `channel_accounts.onboarding_mode` ([Modelo de dados](modelo-de-dados/canais-e-conversas.md#channel_accounts), [ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)):
  - `own_app` (app Meta da clínica): `POST /webhooks/whatsapp/{channel_account_id}`, com `GET` para o desafio (`hub.verify_token`). O ID na URL diz qual App Secret usar **antes** de interpretar o corpo; `X-Hub-Signature-256` é validado sobre o corpo bruto.
    - Cache da resolução (proposta da revisão de infraestrutura de 12/11/2026, ACE-43). Resolver a conta e decifrar o App Secret é uma consulta ao banco e um `Decrypt` no KMS antes da assinatura. Sem cache, um flood com assinatura falsa num `channel_account_id` conhecido ocuparia as 8 conexões do `webhooks` em prod, atrasando os webhooks legítimos (NFR-02), e gastaria a cota do KMS, dividida com o `worker`. Por isso cada instância guarda em memória o resultado de `resolve_channel_account` com o App Secret decifrado, por 5 min, e também o resultado negativo (ID inexistente ou inativo). Falha de assinatura com entrada de cache mais velha que 1 min força uma nova resolução, para pegar a rotação do App Secret. Falta de cache tem limite por instância (20 por segundo, a calibrar); acima dele, 429. O ID legítimo fica em cache, então o limite só pega ID novo ou inventado. O cenário de flood entra no teste de carga (VAL-60, junto da cota do KMS do VAL-13).
  - `tech_provider` (app da plataforma): uma URL e um App Secret da plataforma. Depois da assinatura, cada `change` é roteado por `metadata.phone_number_id`.
- Requisito (lição L4): o tenant vem só dessa resolução, nunca de valor configurado em fluxo.
- Eventos tratados: mensagem recebida, status de entrega, atualização de status de template e atualização de qualidade e limite do número (proposta, [limites da Meta](#limites-de-envio-da-meta)).
- O `webhooks` só grava o evento bruto e enfileira `inbound-process` (mensagem, fila `inbound`) ou `delivery-status` (status de entrega, status de template e atualização de qualidade e limite do número, fila `delivery-status`; proposta da revisão de infraestrutura de 12/11/2026, ACE-33, [topologia](../04-infra/gcp-topologia.md#cloud-tasks)); contato, conversa e mensagem são resolvidos no `worker` ([backend](backend-e-modulos.md#regras-de-dependência)). O handler `delivery-status` aplica o status de template em `message_templates` e a atualização de conta (`inbound_events.kind = account_update`) em `channel_accounts`, pelos casos de uso de `channels.public` (decidido em 25/11/2026).
- `delivery_state` é monotônico: `accepted` < `sent` < `delivered` < `read`; transição para trás é ignorada; `failed` só a partir de `accepted` ou `sent`, com o código Meta mapeado em `delivery_error_code` ([Modelo de dados](modelo-de-dados/estados-e-enums.md#canais-e-mensagens)).
- Status pode chegar antes de o `wamid` ser gravado. Status com `wamid` desconhecido vai para `pending_delivery_status` e é aplicado quando o envio gravar o `wamid`.
- O status traz o objeto `pricing`. O handler `delivery-status` passa o `pricing`, inclusive o guardado em `pending_delivery_status`, a `conversations.public.apply_delivery_status()`, que grava `messages.pricing_category` e `messages.pricing_billable` desde o PROJ-1, para que a categoria das mensagens do piloto não se perca. O custo e a projeção a partir deles são do billing (F-ANL-06) (decidido em 25/11/2026).

### Envio sem idempotência no provider

A Cloud API não aceita chave de idempotência. Se a Meta aceitar o envio e o worker cair antes de gravar o `wamid`, um retry mandaria a mensagem de novo. O `message-send` grava `send_state = sending` antes da chamada; em retry, `sending` sem `wamid` e com a lease do envio vencida vira `ambiguous` e não é reenviado sozinho; `wamid` que chega depois volta a linha para `sent` (proposta, ACE-35; regra em [backend](backend-e-modulos.md#idempotência)).

### Conexão quebrada

Decidido em 25/11/2026, como na [agenda](#comportamento) (lição L7). Erro de autenticação da Cloud API num envio (token inválido, expirado ou revogado) e evento de conta da Meta que desativa o número ou a WABA levam `channel_accounts.status` a `broken`, com `status_reason` (ex.: `PROVIDER_AUTH_REVOKED`). Com isso, abre-se item `connection_broken` em `work_items`, a equipe é avisada pela regra `connection_broken` de `notification_rules` (por padrão, e-mail e navegador ao `owner`, porque o WhatsApp está fora) e a operação é alertada ("WhatsApp desconectado", [observabilidade](../04-infra/observabilidade.md#alertas)). A conta volta a `connected` quando a credencial é recadastrada (F-OPS-02) ou o dono reconecta pelo Embedded Signup em `/settings/connections` (F-ONB-04, conta `tech_provider`) e um envio passa; o item fecha quando a causa some. Quais códigos de erro e eventos da Meta entram nessa regra, e como se classifica o 141006 (WABA sem forma de pagamento): VER-77.

### Janela de 24h

| Situação | Permitido |
|---|---|
| Até 24h após a última mensagem do cliente | Texto livre e mídia |
| Depois disso, ou número novo | Só template aprovado |

- `channel_sessions.window_expires_at` (módulo `channels`) atualizado a cada inbound pelo `inbound-process`.
- A checagem acontece no `message-send`, no momento do envio. Fora da janela, texto livre retorna `WINDOW_EXPIRED` e o console oferece template.
- Opt-out, consentimento e kill switch também são checados ali, por `policy.public` (`CHANNEL_POLICY_BLOCKED`). Mensagem do agente também exige `ai_mode = auto` no instante do envio; a checagem é composta no handler ([backend](backend-e-modulos.md#regras-de-dependência)).

### Templates

- Criação, submissão e acompanhamento pelo console (F-CFG-12). `message_templates` é registro sincronizado da Meta.
- Status sincronizado pelo webhook de template e pelo cron `templates-sync`. A tela mostra `last_synced_at`. Requisito da lição L12 (template aprovado aparecendo como pendente).
- Envio iniciado pela empresa sem forma de pagamento na WABA (erro Meta 141006) vira `CHANNEL_BILLING_MISSING`, mapeado no adapter e gravado em `delivery_error_code`, com aviso na saúde operacional do admin (F-OPS-07) e no alerta "Falha de envio WhatsApp" ([observabilidade](../04-infra/observabilidade.md#alertas)). O código da Meta está por confirmar na VER-77 (decidido em 25/11/2026).
- Templates usados pelo sistema são escolhidos por finalidade no release (`channels.template_bindings.<purpose>`), nunca por nome em código. Finalidade ligada sem template `approved` bloqueia a publicação ([Configurações, validação](configuracoes/validacao-segredos-e-auditoria.md#validação)).

### Limites de envio da Meta

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-34). A Meta limita, por número, os destinatários únicos de conversa iniciada pela empresa em 24 h (o tier), rebaixa o número com qualidade ruim e limita a taxa de envio por conta e por destinatário. Uma clínica nova, com tier baixo, que liga a reativação sobre uma base grande estouraria o tier, e o lembrete de amanhã ficaria sem sair. Códigos de erro, valores dos tiers e o limite por destinatário estão **a confirmar** na doc vigente da Meta (VER-67).

- **Estado do número.** `channel_accounts.quality_rating` e `messaging_limit_tier` são relidos da Graph API no `templates-sync`, a cada hora, e atualizados pelo webhook de mudança de qualidade ou limite quando ele chegar (gravado como `inbound_events.kind = account_update`). Qual campo de webhook traz essa mudança está a confirmar no mesmo VER.
- **Orçamento diário por número.** O `message-send-bulk` conta os destinatários únicos de template nas últimas 24 h do `channel_account`. Automação de lote (reativação, aniversário, pesquisa, reengajamento por template) para em 80% do tier; os 20% restantes ficam para lembretes e confirmações. Job barrado pelo orçamento volta a `pending` com `due_at` no dia seguinte, sem falha.
- **Qualidade.** `quality_rating` amarelo: o teto de lote cai pela metade. Vermelho: lote pausado no número até voltar ao verde, com aviso ao admin e à clínica. Lembrete e confirmação seguem.
- **Erros.** O `message-send` classifica o erro da Meta e grava `delivery_error_code`. Limite de taxa da conta ou por destinatário (blocos seguidos de `block_index` ao mesmo paciente, por exemplo) é retentável, com espera. Limite de tier, teto de frequência de marketing por usuário e número inválido são terminais: não são retentados e não queimam tentativas.
- Alertas de qualidade, tier e erro de limite em [observabilidade](../04-infra/observabilidade.md#alertas).

### Mídia e voz

- Inbound: `fetch_media` na task `media-prepare` do worker, grava no Cloud Storage em `tenants/{tenant_id}/media/{uuid}.{ext}` e registra `media_objects`.
- Outbound: upload pela Graph API a partir do objeto no GCS.
- Áudio como mensagem de voz (F-ATD-06): ogg/opus com `voice: true`. Sem isso o WhatsApp entrega como arquivo.
- Nota de voz do agente (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)): mesmo `send_media(..., voice=True)`, com o áudio renderizado no `worker` pelo provider de voz. Formato (`opus_48000_*` em Ogg ou remux com ffmpeg) e limites em VAL-45.

### Origem de anúncio

Em Click-to-WhatsApp, `messages[0].referral` (`ctwa_clid`, `source_id`, `headline`, `body`) vira `attribution_touches` com `capture_method=ctwa_referral`. Sem referral, origem é `unknown` (SYS-MKT-03). Origem declarada pelo contato na conversa é observação: a tool `update_opportunity`, com `stated_origin` do enum `touch_source` sem `unknown`, publica `contact.origin_stated` e o `analytics` grava o toque com `capture_method = message_text` e `confidence = low` ([agent runtime](agent-runtime.md#tools-tipadas)). Nada é inferido. Site e orgânico (decidido em 25/11/2026): no P0, só como origem declarada na conversa; a captura por UTM (`capture_method = utm`) chega com o widget de chat web (P2, MS-64). Contato ativo (decidido em 25/11/2026): a nova conversa pela equipe grava o toque `outbound` com `capture_method = staff_action` e `confidence = high`, na transação da base legal, só se o contato ainda não tem toque ([composições](backend-e-modulos.md#regras-de-dependência)).

### Lições da v0 aplicadas

| Lição | Requisito |
|---|---|
| L4: mensagem caiu em outra clínica | Tenant resolvido pela conta de canal, antes do parse de negócio |
| S3: token em texto puro no banco | `credential_ref` para `integration_credentials`, cifrado com KMS ([segurança](seguranca-e-lgpd.md#segredos-e-credenciais)) |
| L20: conexão manual com pré-requisitos fora de ordem | Checklist de ativação com pré-requisitos bloqueantes (F-ONB-02); Embedded Signup como objetivo (F-ONB-04) |
| L22: assinatura de webhook gerida por efeito colateral | Assinatura do app gerida explicitamente pela plataforma (Graph API ou runbook; VAL-28, respondida no MS-11) |

### Ligações (WhatsApp Calling, proposta)

Proposta em [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md). Fonte: documentação da Meta sobre calling, SIP, permissões e preço, lida em 11/11/2026; último changelog na página: 23/03/2026.

- Calling vem desligado por número. Exige número na Cloud API e limite de pelo menos 2.000 destinatários por dia (negócio verificado).
- Ligação iniciada pelo usuário: grátis. Iniciada pela empresa: permitida para número brasileiro, cobrada por minuto em pulsos de 6 s; valor em BRL não confirmado (VER-60).
- Permissão para a empresa ligar: temporária (7 dias) ou permanente.
  - Pedido: no máximo 1 a cada 24 h e 2 a cada 7 dias.
  - Retornar ligação do usuário concede permissão temporária (`callback_permission_status`).
  - 4 não atendidas seguidas revogam a permissão.
  - Restrição por baixa taxa de atendimento (desde 05/09/2025) e por feedback (desde 27/01/2026).
  - Limite por usuário em 24 h em conflito na doc (100 ou 5): VAL-47.
- Modo usado: SIP. `POST /<PHONE_NUMBER_ID>/settings` com `calling.status = enabled` e `calling.sip` apontando para o SIP trunk do provider de voz (TLS, digest, SRTP-SDES, G.711). Um servidor SIP por número. Com SIP ligado, os endpoints de calling da Graph deixam de valer; o ciclo da chamada vem do webhook pós-chamada do provider.
- Termos: nenhuma perna da chamada pode passar por PSTN. Sem transferência para fixo ou celular.
- Correio de voz do usuário chega como mensagem de áudio com o WACID e é tratado como áudio comum (VER-60).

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

- **OAuth por tenant** direto com o Google, pelo client OAuth da plataforma em produção (lição L7). Escopos mínimos para eventos e free/busy das agendas mapeadas. Refresh token cifrado.
- **Ocupado:** a fonte é `events.list` filtrado, porque `freeBusy` não distingue dia inteiro (VAL-21, 10/11/2026; [ADR-0014](../adr/0014-calendar-provider-google.md)). Evento de dia inteiro e bloqueio contam como ocupado: férias e bloqueios são eventos na agenda Google, sem tela de bloqueios no console (DEC-18, 10/11/2026). Evento cancelado ou `transparent` não ocupa.
- **Projeção de ocupado:** o sync incremental e a reconciliação mantêm `calendar_busy_blocks`. O console lê disponibilidade dali, com `data_freshness_at`. O agente consulta o provider no `worker` e a reserva sempre revalida no provider.
- **Reserva:** fluxo do PRD 8.2. Idempotência no provider: `events.insert` com `id` de evento definido pelo cliente (base32hex derivado do intent); duplicata retorna 409, tratada como "já criado" e resolvida com `get_event`. `correlation_id` também vai em `extendedProperties.private`, como apoio para `find_by_correlation`.
- **Link de vídeo:** quando `appointments.mode = online` e `scheduling.create_video_link_online`, `conferenceData.createRequest` com `requestId = correlation_id` e o parâmetro `conferenceDataVersion=1` na chamada. A conferência pode voltar com status `pending` e sem link; nesse caso o worker relê o evento antes de enviar o link ao paciente. Link em `appointments.meeting_url`.
- **Título neutro** (`scheduling.calendar_event_title`, PRD 8.3), sem nome de procedimento nem de pessoa.
- **Sync incremental:** `syncToken` por agenda em `calendar_mappings.sync_token`. Resposta `410` dispara full sync seguro, que não apaga estado de negócio (AT-15). Um sync por agenda de cada vez (proposta da revisão de infraestrutura de 12/11/2026, ACE-44): a task de sync tem `dedup_key = calendar-sync:{mapping_id}:{minuto}`, que junta a rajada de notificações do watch, e grava as mudanças e o token novo na mesma transação, com compare-and-set sobre o token lido (`WHERE sync_token IS NOT DISTINCT FROM :lido`). Se outro sync já avançou o token, a transação é desfeita e a task termina sem efeito. Assim, watch e `calendar-reconcile` concorrentes não regridem o token nem gravam versão antiga do evento.
- **Mudança externa no evento** (SYS-SCH-07; decidido em 25/11/2026). O sync lê a mudança e atualiza `calendar_busy_blocks`; o efeito no agendamento é do `scheduling`. Quando o evento de um agendamento `confirmed` é cancelado ou apagado direto no Google, o agendamento vai a `cancelled`, com `cancelled_by_type = external_calendar`. Sai `appointment.cancelled`, que cancela os jobs do agendamento, e a equipe vê a mudança pelo `appointment.updated`. Quando o evento muda de horário ou de agenda, o agendamento não muda e abre item `appointment_reconciliation`, como no conflito externo ([ADR-0014](../adr/0014-calendar-provider-google.md)).
- **Watch:** `events.watch` aponta para `POST /webhooks/google/calendar`. O `webhooks` resolve a agenda por `resolve_watch_channel`, valida `X-Goog-Channel-Token` contra o `watch_token_hash` que a função devolve e enfileira um sync daquela agenda. Canais renovados por cron antes de expirar, com folga para mais de uma execução ([crons](../04-infra/gcp-topologia.md#cloud-scheduler)); depois de gravar o canal novo, o `worker` chama `channels.stop` no antigo. Notificação de canal desconhecido (antigo, ainda não parado) recebe 2xx e é descartada; não conta em `webhook_rejected_total` (proposta da revisão de infraestrutura de 12/11/2026, ACE-33). Watch acelera, mas não substitui a reconciliação periódica.
- **Token revogado ou expirado** (lição L7: credencial expirada parou todos os agendamentos sem aviso): `calendar_connections.status = broken` com `status_reason = PROVIDER_AUTH_REVOKED`, `work_items` do tipo `connection_broken`, aviso pela regra `connection_broken` de `notification_rules` e alerta para a operação. O agente para de oferecer horário daquele profissional e faz handoff.
- **Sem leitura, sem oferta** (lição L8): sem leitura bem-sucedida do provider, `get_availability` falha com `PROVIDER_UNAVAILABLE` em vez de oferecer horário não verificado.

## Meta Conversions API

- P0 lançamento (PROJ-4), opt-in por tenant, desligada por padrão (F-MKT-11, `marketing.conversions_api`; DEC-13, 10/11/2026). Depende do parecer JUR-11. Consumidor, no módulo `marketing`, do evento `appointment.booked`; adapter em `integrations`. Cada envio grava `conversion_events` com `event_id` determinístico e só os nomes dos campos enviados. Pixel e token em `conversion_api_connections`, com `credential_ref`.
- Na v0, o evento sai quando a equipe confirma o agendamento na véspera, o que não prova comparecimento (invariante 7). Por isso o nome do evento é genérico e não afirma comparecimento.
- Hash dos identificadores enviados: SHA-256 sem chave, formato exigido pela Meta. É o único lugar onde esse hash é usado ([dados](dados-e-tenancy.md#convenções-prd-51)).
- Payload por allowlist: nome de evento genérico, `event_id` para dedup, identificadores em hash permitidos pela política, origem. **Nunca** nome de serviço, procedimento ou qualquer dado de saúde (invariante 3, PRD 9.3).
- Envio só se o tenant tiver habilitado e a base legal/consentimento do contato permitir ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)).

## Meta Marketing API (P1)

- Alvo: `AdPlatformAdapter` do PRD 9.1 com operações `draft`, `create_paused`, `activate`, `update`, `pause`, `get_metrics`, sem decisão de LLM no adapter.
- Por design, conta de anúncios e credencial por tenant (`ad_account_connections`, OAuth da clínica); nunca token global (lição da v0, que usava um token único para todas as clínicas).
- Execução só com aprovação da revisão imutável (`campaign_approvals`) e `BudgetGuard`; mudança de verba em `campaign_budget_changes`. Pausa tem prioridade sobre qualquer outra mutação.
- Sync de métricas por cron, respeitando quota; métricas exibidas como "reportado pelo provider" com timestamp.
- A linha de marketing da DRE gerencial (F-FIN-10, proposta, [ADR 0031](../adr/0031-dre-gerencial.md)) reusa o gasto que esse sync já gravou, lido por `marketing.public`. Não há chamada nova à Meta na leitura. A validar no desenho do MS-54 (ACE-31): o `ads-sync` trazer também o gasto no nível da conta de anúncio, para cobrir campanha criada fora da plataforma; snapshot diário nos dois casos.
- Até o PROJ-5 só existe captura de origem. Briefs e rascunhos entram junto com a Marketing API no PROJ-5 ([roadmap](../05-planejamento/roadmap.md#mudanças-em-relação-ao-prd)).

## Asaas

Provider único de pagamentos ([ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md), DEC-47, 10/11/2026). Substitui o Stripe do plano anterior. Detalhes da API a confirmar em VER-56.

### Assinatura da plataforma (PROJ-4)

- Planos e preços do produto novo estão em aberto (F-COB-02, DEC-19). Referência da v0: Start R$ 449, Pro R$ 647, Clínica R$ 997, Enterprise sob consulta, sem trial.
- Alvo: módulo `billing` ([Modelo de dados, billing](modelo-de-dados/billing.md)).
  - Assinatura recorrente na conta Asaas da plataforma. Cliente Asaas em `billing_customers`. Assinar, trocar plano e ver faturas em `/settings/billing`, tela própria; o pagamento acontece na página hospedada do Asaas (Pix, boleto ou cartão). NFS-e da assinatura emitida pela conta da plataforma a cada cobrança paga (VER-57).
  - Webhook em `POST /webhooks/asaas`, autenticado pelo token do cabeçalho `asaas-access-token` (comparação em tempo constante) e deduplicado pelo ID do evento em `provider_event_dedup`. O token não protege contra replay: antes de qualquer efeito, o `worker` reconsulta a cobrança na API.
  - `subscriptions.status` vem dos eventos de cobrança e de assinatura. `tenants.status` sai de `onboarding` para `active` com WhatsApp conectado e pagamento, pelo consumidor dos eventos `subscription.status_changed` e `channel_account.connected` ([composições](backend-e-modulos.md#regras-de-dependência)); não há trial (DEC-07, 10/11/2026); `past_due` leva a `restricted` ([estados](modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)), depois de reconsultar o Asaas ([reconciliação](#webhook-parado-e-reconciliação-proj-4), proposta).
  - Cortesia é `subscriptions.billing_mode = courtesy`, fora do Asaas e das métricas de receita. Por não depender do Asaas, é entregue antes do PROJ-4, no [MS-33](../05-planejamento/iniciativas/2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md), e é o que dá assinatura `active` a uma clínica antes do checkout, caso da clínica piloto (atribuído na revisão de 24/11/2026).
- Uso medido (`usage_records`) fica pronto para franquias. Acima de `quota.conversations_month`, cobrança de excedente por conversa (DEC-33, 10/11/2026); a definição de conversa não faturada segue em DEC-36. Créditos pré-pagos no lugar do excedente estão em DEC-48.

### Pagamento do paciente (P1)

- Cada clínica tem uma subconta Asaas criada pela plataforma (`payment_accounts`). A chave da subconta é credencial do tenant (`credential_ref`).
- Contrato do adapter `PaymentProvider` no módulo `integrations`, chamado só no `worker`: `create_account`, `create_charge` (devolve o link da página hospedada), `get_charge`, `refund_charge`. Toda chamada leva chave de idempotência derivada do ID da cobrança interna, se a API aceitar (a confirmar em VER-56). Se não aceitar (proposta da revisão de infraestrutura de 12/11/2026): a criação manda `externalReference` = ID da cobrança interna e, em retry, o adapter procura a cobrança por `externalReference` antes de criar outra, para a resposta perdida não virar cobrança duplicada.
- O paciente informa os dados de pagador na página do Asaas. CPF não passa pela plataforma (JUR-05).
- Webhook da subconta na mesma rota, com token próprio; o tenant é resolvido por `resolve_payment_account`. Evento de pagamento confirmado atualiza `patient_charges` e publica `payment.confirmed` na outbox; `scheduling` confirma a reserva que esperava o sinal.
- Sem evento não há "pago": o agente não confirma pagamento por comprovante enviado na conversa. A tool `get_payment_status` lê `patient_charges`; se a cobrança está pendente há mais que o atraso normal do webhook, o `worker` reconsulta o Asaas (`get_charge`) antes de responder.
- Nota fiscal (F-FIN-08, VER-57): `PaymentProvider.issue_invoice` e `cancel_invoice`, chamados pelo `worker` depois de `payment.confirmed` quando `payments.invoice_mode = on_payment`, ou por ação da equipe. A subconta da clínica é a emitente; os dados do tomador ficam no Asaas.
- **Chave vazada não movimenta dinheiro** (proposta da revisão de infraestrutura de 12/11/2026, ACE-43). A chave da plataforma administra as subcontas, e a de cada subconta faz transferência e Pix de saída. A cifra por envelope protege a chave em repouso, mas não depois de um SSRF ou RCE no `worker`, que a decifra. Se o Asaas oferecer allowlist de IP por chave e autorização de saque por webhook (VER-74, complementa a VER-56), antes do pagamento do paciente: o `worker` sai por IP estático ([Cloud NAT](../04-infra/gcp-topologia.md#rede)), todas as chaves ficam presas a esse IP e todo saque ou transferência pede autorização a um webhook nosso, que só aprova o que tem origem registrada antes (pedido da clínica pelo console ou da plataforma). Como a clínica saca o saldo da subconta é desenho do MS-56.

### Webhook parado e reconciliação (PROJ-4)

Proposta da revisão de infraestrutura de 12/11/2026 (ACE-36). Webhook sozinho não basta. Pela documentação do Asaas, toda resposta fora de 2xx, timeout ou erro de conexão conta como falha; depois de 15 falhas seguidas o Asaas interrompe a fila de webhooks da conta, e evento parado há mais de 14 dias é apagado (números a confirmar em VER-69, complementa a VER-56). Um deploy sem o segredo, um token rotacionado de um lado só ou uma queda do Cloud SQL bastam para parar a fila. Daí em diante nada chega: a assinatura fica no último estado, a reserva com sinal (P1) não é confirmada e o termo do Autentique aparece como pendente. Por isso:

- **Cron `billing-reconcile`** de hora em hora ([crons](../04-infra/gcp-topologia.md#cloud-scheduler)). Lista as cobranças e assinaturas alteradas na conta da plataforma desde o início da última execução bem-sucedida em `cron_runs`, com margem, e, a partir do P1, as das subcontas em `payment_accounts`. Lista também os documentos de `procedure_consents` ainda pendentes no Autentique. Cada mudança passa pelo mesmo handler do webhook, com o mesmo dedup, então evento que chega depois não tem efeito duplicado.
- **Resposta do `webhooks`.** Não-2xx só quando a autenticação falha (token ou assinatura). Evento autenticado cujo tenant ou objeto não foi resolvido é gravado, responde 2xx e conta em `webhook_unresolved_total`; o `billing-reconcile` acerta depois. Assim um bug de resolução não derruba a fila inteira no Asaas.
- **Restrição só com reconsulta.** O `worker` reconsulta a assinatura no Asaas no momento de levar o tenant de `active` para `restricted`; se a API mostra a cobrança paga, aplica o pagamento em vez de restringir.
- **Divergência é sinal de fila parada.** Mudança achada pelo `billing-reconcile` sem evento correspondente conta em `billing_reconcile_drift_total` e tem alerta e runbook em [observabilidade](../04-infra/observabilidade.md#alertas). Reativar a fila no painel do Asaas faz parte do runbook.

## Autentique (PROJ-4)

Assinatura eletrônica do termo de consentimento do procedimento (F-PRV-07, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md), DEC-51). Detalhes da API a confirmar em VER-58.

- Conta da plataforma; token em `autentique-api-token`. Nenhuma credencial por tenant.
- Adapter `SignatureProvider` no módulo `integrations`, chamado só no `worker`: `create_document` (devolve o link de assinatura), `get_document`, `cancel_document`, `download_signed`. Chave de idempotência derivada de `procedure_consents.id`, se a API aceitar (a confirmar em VER-58). Se não aceitar (proposta da revisão de infraestrutura de 12/11/2026): o ID interno vai como referência externa do documento e, em retry, o adapter procura o documento por ela antes de criar outro.
- `appointment.booked` de serviço com `services[].consent_term` → task `consent-term-send`: grava `procedure_consents`, gera o PDF do texto publicado, cria o documento e envia o link pelo WhatsApp, com a elegibilidade de envio de sempre (SYS-CH-04). Signatário por nome e telefone; sem CPF no nosso banco (JUR-05).
- Webhook em `POST /webhooks/autentique`, autenticado conforme VER-58 e deduplicado em `provider_event_dedup`. O `worker` (task `consent-term-sync`) reconsulta o documento antes de mudar o estado e guarda o PDF assinado em `autosales-{env}-documents`. Documento pendente também é relido pelo `billing-reconcile`, com a mesma regra de resposta do webhook ([reconciliação](#webhook-parado-e-reconciliação-proj-4), proposta, ACE-36); se o Autentique também pausa a entrega depois de falhas, fica em VER-69.
- O agente lê o estado e reenvia o link (tool `get_consent_term_status`, proposta, ACE-25; [tools tipadas](agent-runtime.md#tools-tipadas)); não marca termo como assinado. Na véspera, termo não assinado abre item na fila de trabalho (job `consent_term_check` → item `consent_term_pending`, proposta, ACE-26; [modelo](modelo-de-dados/estados-e-enums.md#crm)).
- Tenant do webhook resolvido por `provider_document_id` em `procedure_consents` (`UNIQUE (provider, provider_document_id)`). A função de resolução ([operações cross-tenant](dados-e-tenancy.md#operações-cross-tenant)) é definida depois que VER-58 confirmar o formato do evento.

## E-mail transacional

- Adapter `EmailSender.send(template_id, to, params)` no módulo `integrations`, chamado no `worker`: task `invitation-send` (convites gravados por `identity`) e `messaging_automation` (`notification_deliveries` com canal `email`). Um provider, a escolher (Resend é candidato). Templates no repo.
- E-mails de autenticação (verificação, redefinição de senha) saem pelo Identity Platform com templates customizados e link para `/auth/action` do `web`.
- Domínio de envio com SPF, DKIM e DMARC. Conteúdo sem dado de saúde.

## LLM

Interface, roteamento por capacidade, budgets e evals em [agent runtime](agent-runtime.md#interface-de-llm-provider). Seleção em [ADR-0012](../adr/0012-provider-de-llm.md).

- Chave da plataforma no Secret Manager; nenhuma chave de LLM por tenant.
- `agent.policy.model_profile` no release, escolhido por eval. Provider do go-live escolhido por eval comparativo no PROJ-1 entre OpenAI, Claude e Gemini via Vertex (DEC-29, 10/11/2026); JUR-13 é eliminatório.
- Secundário de provider independente, breaker por instância, modo degradado e quota separada do copilot: [provider indisponível](agent-runtime.md#provider-de-llm-indisponível) (proposta, [ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md)).
- Transcrição e descrição de imagem pela mesma interface (`transcribe`, `describe_image`); voz (TTS, clone e ligação) é outra interface, `SpeechProvider` ([provider de voz](#provider-de-voz-elevenlabs-proposta)). A transcrição para legenda de vídeo (P3, proposta) tem interface própria, `TranscriptionProvider`, porque devolve segmentos com marcação de tempo ([transcrição para legenda](#transcrição-para-legenda-de-vídeo-p3-proposta)).
- Tokens e custo por turno em `agent_turns`, base de NFR-12 e `usage_records`.

## Nota de voz no PROJ-4 (Google Cloud TTS, proposta)

Decidido no DEC-56 (11/11/2026), [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md). Itens não confirmados em VER-63.

- **Conta:** API do Cloud TTS ligada no projeto do ambiente, chamada pela identidade do `worker`. Sem segredo. Endpoint regional (`us` ou `eu`), nunca `global`.
- **TTS:** vozes Chirp 3 HD `pt-BR` do `platform_bundle`, saída `OGG_OPUS` (VAL-45).
- **Sem clone nem ligação:** isso é da ElevenLabs, a partir do PROJ-5.

## Provider de voz (ElevenLabs, proposta)

Proposta em [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) e [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md); escolha final em DEC-56. Fonte: elevenlabs.io/docs e elevenlabs.io/pricing, lidos em 11/11/2026. Itens não confirmados em VER-61.

- **Conta (PROJ-5):** um workspace Enterprise da plataforma, com Zero Retention Mode imposto no workspace e opt-out de treino ligados antes do primeiro uso (DEC-56, JUR-27). Segredo `elevenlabs-api-key` (só `worker`) e `elevenlabs-webhook-secret` (só `webhooks`). Nenhuma chave por tenant.
- **TTS:** `eleven_v4_turbo` (ou `eleven_flash_v2_5`) por padrão; `eleven_v4` se o eval pedir. `language_code=pt`, saída `opus_48000_64`, `voice_settings.speed` de `agent.voice.speed`.
- **Vozes prontas:** equivalentes às do Google, criadas por Voice Design no workspace da plataforma. Voz da Voice Library só com aviso prévio de remoção de pelo menos 1 ano; `disable_at_unix` e o webhook de remoção abrem alerta.
- **Clone:** IVC com `remove_background_noise`, 1 a 2 min de áudio. `requires_verification = true` → `needs_verification`. Delete da voz com evidência gravada em `voice_clones`. Teto de vozes do plano (Pro: 160) com alerta em 80%.
- **Ligações:**
  - Um agente por número (`voice_agent_ref`), em Custom LLM apontando para `https://voice.<dominio>/v1/llm/chat/completions`; o token vai como chave do LLM (enviada como `Authorization: Bearer`, VER-61).
  - Número no SIP trunk `sip.rtc.elevenlabs.io` (porta 5061, TLS).
  - Soft timeout de 1,5 s com frase fixa; `max_duration` do release.
  - Análise e avaliação do provider desligadas; com ZRM, o provider não guarda áudio nem transcrito.
  - Webhook pós-chamada com HMAC em `/webhooks/voice/elevenlabs`; depois do `call-ended`, a conversa é apagada no provider.
- **Concorrência:** por plano (Pro: 20 simultâneas; acima disso, burst até 3× a US$ 0,16/min), controlada por `limit.concurrent_calls`.
- **Não usar:**
  - integração WhatsApp nativa (importa a WABA; conflita com o [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md));
  - server tools, LLM, base de conhecimento e workflows do agente da ElevenLabs (invariantes 1 e 2);
  - modelos Realtime.

## Geração de mídia (P3, proposta)

Proposta em [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md); fornecedor por tipo de mídia em DEC-63, depois do piloto VAL-49. Itens não confirmados em VER-64.

- **Contrato:** `MediaGenerationProvider` com `generate_image`, `generate_video`, `create_avatar`, `generate_avatar_video`, `get_job` e `delete_avatar`. Sem decisão no adapter: ele recebe roteiro, áudio e referências já aprovados.
- **Candidatos:** HeyGen Digital Twin para avatar falante; modelos da Vertex AI ou Higgsfield para imagem e cena sem pessoa identificável. Backend experimental self-hosted (Qwen3-TTS e MuseTalk em GPU) atrás da mesma interface.
- **Conta:** uma conta da plataforma por fornecedor, com opt-out de treino ligado antes do primeiro uso. Segredos `<fornecedor>-api-key` (só `worker`) e `<fornecedor>-webhook-secret` (só `webhooks`). Nenhuma chave por tenant. A Vertex AI, se escolhida, usa a identidade do `worker`, sem segredo.
- **Fluxo:** a tentativa é gravada em `generation_attempts` antes do envio; a chave de idempotência do fornecedor é usada quando existir; envio incerto é reconciliado por `get_job` antes de reenviar. O resultado chega por `/webhooks/media/{provider}`, com assinatura verificada, e por consulta de status (job `generation_poll`) como recuperação.
- **Storage:** o resultado é copiado para o bucket `assets`. Nada é servido pela URL do fornecedor.
- **O que o fornecedor recebe:** roteiro, áudio e mídia da biblioteca, com IDs opacos. Nunca dado de paciente (lint de PII antes do envio, AT-32).
- **Avatar:** `delete_avatar` na revogação, com a resposta guardada em `avatar_profiles`; cron de órfãos apaga avatar sem perfil ativo no banco.
- **Sandbox:** adapter simulado devolve mídia de exemplo, sem custo.
- **Montagem e edição:** não são integração. O FFmpeg roda no `worker-media`, sem fornecedor ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)).

## Transcrição para legenda de vídeo (P3, proposta)

Proposta em [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md) item 4 (ACE-32). Provider, preço e DPA em VER-66; qualidade em pt-BR com termos de estética em VAL-51.

- **Contrato:** `TranscriptionProvider.transcribe()` recebe o áudio do vídeo e devolve segmentos com texto e marcação de tempo. Adapter fake para teste e sandbox, sem custo.
- **Quando é chamado:** só para vídeo enviado ou com fala gravada. Vídeo gerado a partir de roteiro tira a legenda do roteiro aprovado, sem transcrição.
- **Quem chama:** só o `worker`, pela fila `content` (etapa `transcribe` do job `video_edit`). A `api` grava o plano e enfileira.
- **Provider:** a capacidade "transcrição" já está no roteamento do provider de LLM (VAL-14, [ADR-0012](../adr/0012-provider-de-llm.md)). Preferência por serviço do Google, que não cria subprocessador novo e usa a identidade do `worker`, sem segredo. Se for outro: conta da plataforma, segredo só no `worker`, nenhuma chave por tenant.
- **O que o provider recebe:** só a faixa de áudio, com IDs opacos. Pode ter voz da equipe; nunca dado de paciente ([segurança](seguranca-e-lgpd.md#lgpd-prd-102)).
- **Resultado:** os segmentos são gravados no nosso banco e editáveis. O texto passa pelo policy pack do conselho e pelo lint de PII (SYS-CNT-03) antes do render.
- **Reaproveitamento e custo:** etapa com o mesmo `input_hash` não é transcrita de novo. Segundos medidos em `usage_records` (`transcribed_seconds`).

## Publicação orgânica na Meta (P3, proposta)

Proposta em [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md). Permissões, formatos, limites e rótulo de IA em VER-65.

- **Contrato:** `SocialPublisher` com `publish`, `delete` e `get_metrics`, para Instagram e Página do Facebook.
- Conta e credencial por tenant (`social_account_connections`, OAuth da clínica), como em `ad_account_connections`; nunca token global.
- Publicação só com aprovação da revisão exata (`content_approvals`) e, quando há avatar, com o aceite da pessoa retratada. Idempotente por `correlation_key`. Conta, permissão ou política inválida: não publica.
- Agendamento em `scheduled_jobs` (`content_publish`), não no agendador do provider: cancelar ou mover é um `UPDATE` nosso.
- Conteúdo gerado sai com o rótulo de feito com IA quando a API permitir.
- Vídeo editado ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)): capa de Reels, proporções e durações aceitas por formato em VER-66. Trilha da biblioteca de música da Meta não é usada.
- Métricas de post por cron, respeitando quota; exibidas como "reportado pelo provider", com timestamp.
- Comentários e mensagens diretas ficam fora: não são lidos nem respondidos.
