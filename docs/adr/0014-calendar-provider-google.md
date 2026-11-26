# 0014. CalendarProvider com Google Calendar

- **Status:** Aceita (10/11/2026, ACE-19; nomes e estados alinhados ao [modelo de dados](../03-arquitetura/modelo-de-dados.md) por [0020](0020-plataforma-do-zero-com-piso-de-features.md))
- **Data:** 08/11/2026
- **Relacionadas:** [0008](0008-filas-outbox-cloud-tasks.md), [0011](0011-segredos-kms-e-secret-manager.md), [0018](0018-substituicao-do-n8n.md), [0020](0020-plataforma-do-zero-com-piso-de-features.md), PRD seções 3.4, 4.3, 8 e ADR-004, ADR-005, AT-03 a AT-06, AT-15

## Contexto

Agenda atual (glow-hub-docs, `docs/02-arquitetura/integracoes.md`, `n8n.md`, `edge-functions.md`, `armadilhas-e-incidentes.md`):

- Google Calendar acessado pelo n8n, com credencial OAuth por clínica guardada no n8n.
- Workflows de sync por clínica com ações `busy`, `create`, `update`, `cancel` e `create_meet` (evento com link do Meet).
- `available-slots` cruza janela do agente (`ai_booking_hours` ou `business_hours`), agendamentos e ocupados do Google; devolve no máximo 3 horários e `google_calendar_checked`.
- Incidentes: OAuth expirado fez nenhum agendamento concluir; fluxo sem `busy` ofereceu horário de compromisso pessoal; agente usou ano errado e negou dia livre sem consultar a ferramenta.
- Testes de agendamento gravam na agenda real da profissional.

O PRD define contrato `CalendarProvider`, Google no P0, best effort + reconciliação para exclusividade (ADR-005), revalidação na reserva e sync incremental com tratamento de `410`.

## Decisão

- Interface `CalendarProvider` com o adapter no módulo `integrations`, chamada por `scheduling` ([grafo de módulos](../03-arquitetura/backend-e-modulos.md#regras-de-dependência), ACE-18), com operações de leitura de ocupado (`busy_intervals`), criação, atualização, cancelamento e leitura de evento, busca por ID de correlação, mudanças incrementais (`list_changes`) e watch. O contrato exato está em [integrações](../03-arquitetura/integracoes.md#google-calendar), que prevalece sobre os nomes citados aqui. P0: só `GoogleCalendarProvider`. A interface existe porque o PRD prevê adapters de software de clínica; não criar outros antes de demanda.
- **OAuth** com cliente OAuth da plataforma (projeto `autosales-prod`), consentimento pela clínica no console, refresh token cifrado ([0011](0011-segredos-kms-e-secret-manager.md)). Scopes mínimos de Calendar.
- **Disponibilidade:** ocupado lido por `events.list` filtrado na agenda do profissional, não por `freeBusy`, que não distingue evento de dia inteiro (VAL-21, 10/11/2026), + regras da clínica (janela do agente, duração, buffers, antecedência).
- **Férias e bloqueios:** por evento na agenda Google. Evento de dia inteiro ou bloqueio conta como ocupado. Sem tela de bloqueios no console (DEC-18, 10/11/2026). `VerifiedSlot` com TTL curto (PRD 8.1). Se o Google não responder, o agente não oferece horário (AT-05).
- **Reserva** pelo fluxo do PRD 8.2, com um desvio: a exclusividade interna vem de constraint no banco, não de advisory lock por calendário e intervalo (intervalos sobrepostos diferentes geram chaves diferentes e não se excluem). `appointments` tem `EXCLUDE USING gist` por profissional e intervalo bloqueado, só entre reservas vivas, com a extensão `btree_gist`. Colunas, estados e constraint exatos no [modelo de dados](../03-arquitetura/modelo-de-dados/agenda.md#appointments), que prevalece sobre nomes citados aqui. Sequência:
  1. `appointment_intent` idempotente.
  2. Transação curta: revalida o `slot_id` (TTL e regras da clínica) e grava `pending_provider` (a constraint rejeita sobreposição). Commit.
  3. Fora de transação, no `worker`: revalidação do ocupado no Google, criação do evento com ID de correlação e leitura de confirmação.
  4. Transação curta: marca `confirmed` e só então emite `appointment.booked`.
  Link do Meet via `conferenceData` quando o serviço for online.
- **Exclusividade (PRD ADR-005):** garantida só entre reservas feitas pelo SaaS. Conflitos criados direto no Google são detectados na reconciliação. O agendamento fica `confirmed` (o PRD 4.3 não tem `confirmed → needs_reconciliation`, e o [modelo de dados](../03-arquitetura/modelo-de-dados/agenda.md#appointments) segue o PRD sem desvio) e a reconciliação abre um `work_items` de kind `appointment_reconciliation` para a equipe decidir. `needs_reconciliation` fica para resposta ambígua do provider numa mutação nossa.
- **Sync:** watch channel do Google apontando para o serviço `webhooks` + sync incremental por `syncToken`; `410` dispara full sync sem apagar estado de negócio (AT-15). Reconciliação periódica por Cloud Scheduler, porque o watch não é garantia.
- **Saúde da conexão:** refresh falhando ou token revogado marca a conexão como `broken` (`calendar_connections.status`, enum `connection_status`), alerta a equipe da clínica e a operação, e bloqueia oferta de horários.
- **Verificação do app OAuth** (tela de consentimento em produção, domínio verificado, política de privacidade, justificativa de scopes) é pré-requisito bloqueante do go-live da clínica piloto (PROJ-3b). A submissão é feita no PROJ-1 (VER-17), como o Tech Provider em [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md).
- Títulos de evento neutros por padrão (PRD 8.3).
- Staging usa contas e agendas Google de teste, nunca a agenda real de profissional.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter a integração no n8n | A plataforma nova não usa n8n ([0018](0018-substituicao-do-n8n.md)) |
| Agenda própria como fonte de verdade, Google só espelho | As clínicas usam o Google como agenda real, com compromissos pessoais |
| CalDAV genérico | Sem demanda; Google cobre as clínicas atuais |
| Service account com delegação de domínio | Só funciona para Google Workspace administrado pela clínica; contas pessoais exigem OAuth |
| Lock forte na agenda externa | Google Calendar não oferece reserva atômica; o PRD aceita best effort + reconciliação |

## Consequências

**Positivas**
- Credencial expirada vira alerta e estado visível, não falha silenciosa.
- Regra de horário e ano no servidor; o modelo só escolhe entre slots verificados.
- Um código de agenda para todas as clínicas.

**Negativas**
- Cada clínica conecta o Google por OAuth no onboarding.
- Scopes de Calendar são sensíveis e a verificação do Google pode levar semanas. Com o app em status Testing, refresh tokens expiram em 7 dias e o limite é de 100 usuários de teste: a agenda pararia uma semana após o go-live, o mesmo sintoma do incidente de OAuth expirado do as-is (R-04 em [riscos](../05-planejamento/riscos.md)).
- Watch channels expiram e precisam de renovação agendada.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Prazo e requisitos da verificação do app OAuth para scopes de Calendar (VER-17).
- [ ] Scope mínimo que permite ler eventos (`events.list`), criar eventos e criar Meet (VAL-20).
- [ ] Verificação de domínio para o endpoint de watch no serviço `webhooks` (VAL-20).
- [ ] Limite de 3 horários por oferta e janela do agente como configuração da policy da clínica. As chaves existem (`scheduling.slots_per_offer`, `scheduling.agent_booking_hours`), e o default é fixado pelo eval (VAL-17).
