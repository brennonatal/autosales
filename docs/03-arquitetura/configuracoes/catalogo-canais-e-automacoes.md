# Catálogo: canais, automações, CRM, privacidade e notificações

Parte do [Catálogo de configurações](../configuracoes.md#catálogo-de-configurações), que traz a legenda de escopo e os tipos compartilhados (`WeeklySchedule`, `Money`, `Ref<X>`).

## Canais e templates (`channels`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `channels.template_bindings.<purpose>` | `Ref<message_templates>` | null | T, C (`override`) | Sim | Template por finalidade: `team_handoff_alert`, `reengagement_after_window`, `appointment_reminder`, `birthday`, `satisfaction_survey`, `reactivation`, `kpi_alert`, `conversation_start`, `post_care_document` (template com cabeçalho de documento para a janela fechada, VER-59; PROJ-4), `call_permission_request` (pedido de permissão para ligar, PROJ-6, proposta, [ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). Obrigatório quando a feature está ligada ([Validação](validacao-segredos-e-auditoria.md#validação)) |
| `channels.read_receipts_and_typing` | bool | true | T, C (`override`) | Sim | Marca como lida e mostra "digitando" (F-ATD-14) |
| `channels.overrides.<channel_account_id>.default_location_id` | `Ref<locations>` | null | C | Sim | Unidade presumida para o número |
| `channels.overrides.<channel_account_id>.*` | subconjunto tipado (ver [Modos de combinação](escopos-e-precedencia.md#modos-de-combinação)) | {} | C | Sim | Saudação, vínculos de template, recibos e funil de entrada do número |
| (fixo) texto livre só com janela aberta | — | — | G | Bundle | Elegibilidade de envio (F-PRV-01) |

Templates e contas de canal são registro: o status vem da Meta, sincronizado sozinho, sem publicação. A validação checa `approved` na publicação e de novo no envio.

O release não liga nem desliga o agente num número. Isso é só o kill switch do agente por canal, controle operacional e imediato ([Agent runtime](../agent-runtime.md#controles-de-ativação)). A tela do canal mostra esse switch e mais nada sobre ativação; não há segundo estado a combinar (lição L13 da v0, [Operação e lições](../../01-estado-atual/operacao-e-licoes.md)).

## Automações (`automations`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `automations.enabled` | bool | true | T | Sim | Liga o conjunto. A pausa operacional é separada e vale na hora |
| `automations.quiet_hours` | `{start: HH:MM, end: HH:MM}` | 21:00 a 08:00 | T, U (`override`) | Sim | Nenhum envio automático no intervalo; job é adiado |
| `automations.max_per_contact_per_day` | int 1..5 | 2 | G, T (`clamp`) | Sim | Teto de mensagens automáticas por contato |
| `automations.exclusions.tag_ids` | `Ref<tags>[]` | [] | T (`restrict`) | Sim | Etiquetas que nunca recebem automação (F-AUT-05) |
| `automations.exclusions.non_patients` | bool | true | T (`restrict`) | Sim | Contato classificado como não-paciente fica de fora |
| (fixo) exclusões | conversa em handoff ou pausada, opt-out, kill switch, consentimento ausente | — | G | Bundle | Checadas no envio |
| `automations.reengagement_in_window` | `{enabled, steps[≤3]: {id, after_min, text ≤ 500}}` | ligado; passos 60 e 300 min (v0) | T | Sim | Retoma lead calado com janela aberta. `after_min` é cumulativo: conta da última mensagem do agente antes do primeiro passo, não do passo anterior. Último passo ≤ 1380 min. Para em resposta, agendamento, handoff ou opt-out (F-AUT-01). Prazos a validar pela taxa de resposta por atraso |
| `automations.reengagement_after_window` | `{enabled, steps[≤3]: {id, after_days 1..30, template_purpose}}` | desligado até haver template aprovado; 1 passo, 2 dias (v0) | T | Sim | Retoma por template depois da janela (F-AUT-02). Prazo a validar pela taxa de resposta por atraso |
| `automations.inactivity_close` | `{enabled, after_days 1..60}` | ligado, 5 dias (v0) | T | Sim | Oportunidade sem resposta vira perdida (F-AUT-04). Prazo a validar pela distribuição de tempo até resposta tardia |
| `automations.appointment_reminder` | `{enabled, offsets_min[≤3]}` | desligado, [1440] (DEC-17) | T | Sim | Lembrete no fuso do agendamento (F-AUT-03). Entra até o PROJ-4, depois do go-live da clínica piloto (DEC-17, 10/11/2026). O template vinculado leva os botões "Confirmo presença" (grava a presença confirmada, F-AGN-05) e "Preciso remarcar" (DEC-76, decidido em 25/11/2026) |
| `automations.birthday` | `{enabled, send_at_local}` | desligado, 09:00 (DEC-10) | T, gate `module.relationship` | Sim | Parabéns por template (F-AUT-07). `send_at_local` é o início do envio: os parabéns do dia saem espalhados nas 2 h seguintes (proposta, [crons](../../04-infra/gcp-topologia.md#cloud-scheduler)) |
| `automations.satisfaction_survey` | `{enabled, after_attended_h}` | desligado, 24 (DEC-23) | T, gate `module.relationship` | Sim | Pesquisa após consulta (F-AUT-09) |
| `automations.reactivation` | `{enabled, after_days_since_last_visit 30..730, require_no_future_appointment: true, template_purpose: reactivation}` | desligado | T, gate `module.relationship`, finalidade `relationship` | Sim | Reativação automática (F-AUT-08). A ação manual pela lista de reativação existe sem esta chave |

## CRM (`crm`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `crm.intake_funnel_id` | `Ref<funnels>` | funil padrão criado com o tenant | T, C (`override`) | Sim | Funil que recebe leads novos (F-CRM-03) |

Funis, etapas e o mapeamento etapa → estado canônico são registro ([Modelo de dados](../modelo-de-dados.md)).

## Consentimento e privacidade (`privacy`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `privacy.purposes_enabled` | subconjunto de `service`, `relationship`, `marketing` | [`service`] | T | Sim | Finalidades que a clínica usa; automação de outra finalidade não sai (F-PRV-03) |
| `privacy.outbound_start_bases` | subconjunto de bases aceitas para iniciar conversa | definido em JUR-10 | G, T (`restrict`) | Sim | O que a equipe precisa registrar para contato ativo (F-ATD-09) |
| `privacy.opt_out.keywords` | strings | lista G + extras do tenant (`restrict`) | G, T | Sim | Além do classificador de intenção (F-PRV-02) |
| `privacy.opt_out.confirmation_text` | texto ≤ 300 | texto do template de sistema | T | Sim | Resposta ao opt-out |
| `privacy.retention.message_content_days` | int | teto G ([ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md)) | G, T (`clamp`) | Sim | Prazo do conteúdo de mensagem |
| `privacy.retention.media_days` | int ≤ `message_content_days` | teto G | G, T (`clamp`) | Sim | Prazo de mídia |
| `privacy.contact_optional_fields` | subconjunto de `birth_date`, `email`, `city` | [] | T | Sim | Campos extras do contato, só com base legal (DEC-10, F-CRM-02) |

## Notificações da equipe (`notifications`)

Controle operacional: tabela tipada, vale na hora, auditada. Troca de plantão não espera publicação.

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `notifications.rules[]` | `{event, channels: [browser\|whatsapp_template\|email], recipients: {roles[], user_ids[], on_call: bool}}` | `handoff_opened` → navegador + WhatsApp ao plantão; `contact_message_unassigned` → navegador a `staff`; `work_item_created` → navegador; `connection_broken` → e-mail + navegador ao `owner` | T | Não | Quem é avisado de quê (F-BAS-02) |
| `notifications.on_call_recipient_ids` | `Ref<notification_recipients>[]` | [destinatário ligado ao dono] | T | Não | Recebe o aviso por WhatsApp. Gravado como `notification_recipients.is_on_call` ([Modelo de dados](../modelo-de-dados/configuracao-da-clinica.md#notification_recipients)) |
| `notifications.kpi_alerts[]` | `{metric, comparator, threshold, window_days, min_sample, schedule_local: {days[], time}, recipients, enabled}`; `metric` em enum fechado (ex.: `confirmation_rate`); `recipients` com a mesma forma de `rules[].recipients` | [] ; ao criar: `window_days` 7, `min_sample` 3 agendamentos, `days` seg a sex, `recipients.on_call` true (v0) | T | Não | Alerta de indicador com botão de teste (F-ANL-07). Abaixo de `min_sample`, não envia e o teste diz por quê |

Regra sem destinatário: no envio, os destinatários são resolvidos de novo (papéis e usuários com membership `active`, mais o plantão ativo). Se o conjunto fica vazio (membro removido ou suspenso, papel trocado, papel sem ninguém, plantão arquivado), o aviso vai aos `owner` ativos por navegador e e-mail, qualquer que seja o canal da regra, dizendo que a regra está sem destinatário. Vale também para `kpi_alerts[]`. Sempre há um `owner` ativo ([`memberships`](../modelo-de-dados/identity-e-tenancy.md#memberships)).

Quem publica cada evento de `notifications.rules[].event` (decidido em 25/11/2026). O consumidor do `messaging_automation` lê a regra, resolve os destinatários e grava cada aviso em [`notification_deliveries`](../modelo-de-dados/automacao.md#notification_deliveries). No canal navegador, ele emite na mesma transação o aviso SSE `notification.created`, que o console mostra ([Frontend, SSE](../frontend.md#inbox-em-tempo-real-sse)). Nenhum outro aviso SSE dispara notificação do navegador.

- `handoff_opened`: o `conversations`, ao abrir o ciclo em `handoffs`.
- `contact_message_unassigned`: `conversations.public.record_inbound()`, na transação da mensagem, quando ela chega do contato com `conversations.ai_mode` em `paused` ou `handoff` e `conversations.assignee_user_id` nulo. Mensagem sem responsável é isso: o agente não responde e ninguém da equipe assumiu a conversa. Sai um aviso por mensagem. O item `unanswered_conversation` da fila é outra coisa, com prazo na DEC-74 ([decidida em 25/11/2026](../../pendencias/resolvidas/decisoes.md): `handoff.unanswered_after_min`, cron `unanswered-sweep`).
- `work_item_created`: o caso de uso de abrir item de `crm.public`, na mesma transação, para qualquer `kind` de `work_items`, com o `kind` no evento. Os itens `handoff_open` e `connection_broken` não geram este aviso, porque o fato já avisa pela regra própria (`handoff_opened`, `connection_broken`).
- `connection_broken`: a conexão que passa a `broken` ([integrações](../integracoes.md#google-calendar)).

`notification_recipients` (registro de `clinic_config`) é quem recebe aviso por WhatsApp: `{id, display_name, phone_e164, user_id?, legal_basis, status}`. Pode ser um usuário (telefone do perfil) ou um contato só de aviso, sem acesso ao console. Contato só de aviso não conta em `seats.max`. Telefone da equipe é dado pessoal do titular: base legal registrada, fora do release, editável e removível pelo `owner`.
