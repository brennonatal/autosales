---
id: MS-31
kind: milestone
title: Inbox com realtime
status: planned
project: PROJ-3a
initiative: INI-2
depends_on:
  - MS-30
  - MS-10  # configuração publicada, kill switch, estado do agente na barra superior e regras de notificação (notification_rules, notification_recipients)
  - MS-11  # envio, mídia, templates, status de entrega e estado da conexão na barra superior
  - MS-12  # conversas, mensagens e pausa por conversa
  - MS-14  # contato, oportunidade e tabelas de etiquetas (tags, contact_tags)
  - MS-13  # assumir e devolver ao agente (handoff)
  - MS-21  # atalho Agendar no painel do contato
  - MS-92  # fluxo 2
  - MS-93  # componentes de domínio da inbox; fundações e componentes base vêm pelo MS-30
soft_depends_on:
  - MS-23  # só o registro de base legal em /inbox/new: tabelas consent_records e contact_consents
  - MS-22  # só a origem do contato ativo: analytics.public.record_touch() na nova conversa
blocked_by:
  - JUR-10  # base legal do envio ativo
  - VAL-05  # SSE e cookie no LB
  - VER-11  # fluxo 2 testado antes da inbox
---

# MS-31 Inbox com realtime

Milestone do projeto [PROJ-3a Console novo](README.md), iniciativa [P0 técnico](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | v0 (referência) + Novo |
| Features | F-ATD-01 a F-ATD-11, F-ATD-13 (parte P0 técnico), F-IAG-12 (pausa na conversa), F-BAS-02, F-PRV-03 (mínimo) |
| Requisitos | SYS-AI-06, SYS-CH-04, SYS-CH-07, SYS-CH-09 (tela), SYS-CH-14, SYS-CRM-03 (tela), SYS-INB-01 a SYS-INB-06, AT-20 (envio ambíguo visível para a equipe), NFR-13 (telas deste milestone) |

## Objetivo

Quando este milestone termina, a equipe da clínica atende pelo console novo: vê as conversas do WhatsApp, assume a conversa do agente, responde e devolve, e a tela se atualiza sozinha quando chega mensagem, muda um status ou alguém assume. É a tela do [fluxo crítico 2](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#2-atendimento-com-handoff-e-devolução-ao-agente) (atendimento com handoff e devolução ao agente) e a primeira área de trabalho sobre o console base do MS-30.

O comportamento já existe no backend: envio, mídia, templates e status de entrega no MS-11; conversas, mensagens e pausa por conversa no MS-12; handoff no MS-13; configuração publicada no MS-10; tabelas de etiquetas no MS-14; agendamento no MS-21. Este milestone entrega as telas, o canal de tempo real e o registro de base legal do envio ativo (SYS-CH-14). A parte que existe na v0 serve só de referência (ver a nota das Entregas): telas, rotas e componentes são novos ([UX e interface](../../../../03-arquitetura/ux-e-interface.md)). O protótipo do fluxo 2 é testado com as equipes das clínicas antes de a inbox ser construída (VER-11, [roadmap](../../../roadmap.md#proj-0d-design-do-produto)).

## Entregas

O tipo é "v0 (referência) + Novo" (decidido em 25/11/2026). Vêm da v0, como referência, a inbox, o atendimento e as notificações (F-ATD-01 a F-ATD-11, F-ATD-13, F-BAS-02). São novos, por existirem só em parte na v0, a pausa do agente na conversa (F-IAG-12) e o registro mínimo de base legal (F-PRV-03).

Telas ([inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar), [mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica)):

- Lista de conversas em `/inbox` (F-ATD-01, SYS-INB-01). Mostra nome, prévia da última mensagem, hora, estado e etiquetas. Busca por nome ou telefone do contato; a busca por texto de mensagem fica fora do P0 (DEC-40, 10/11/2026). Filtros por estado, responsável, etiqueta, não lidas e "precisa de humano". O filtro devolve só conversas do tenant. Rótulos de estado no [vocabulário de estados](../../../../03-arquitetura/ux-e-interface/vocabulario-de-estados.md#conversa-e-mensagem).
- Não lidas por usuário (F-ATD-02, SYS-INB-02). Cada pessoa vê o que ainda não leu e marca uma conversa ou todas como lidas. A leitura de um usuário não muda a de outro ([`conversation_read_cursors`](../../../../03-arquitetura/modelo-de-dados/canais-e-conversas.md#conversation_read_cursors)).
- Conversa em `/inbox/[conversationId]`. Histórico com separador de dia e autor da mensagem (paciente, agente com marca de IA, pessoa da equipe).
- Assumir e devolver ao agente (F-ATD-04, SYS-INB-04, SYS-INB-05, SYS-AI-06). O cartão de handoff mostra motivo, resumo e há quanto tempo a conversa espera. "Assumir" grava quem e quando; com a conversa assumida, o agente não responde. Se outra pessoa assumiu antes, a `api` recusa e a tela mostra quem assumiu, sem perder o texto digitado. "Devolver ao agente" aceita nota opcional, que vai como contexto. O histórico de handoffs é append-only e aparece na linha do tempo: devolver não apaga quem assumiu ([fluxo 2](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#2-atendimento-com-handoff-e-devolução-ao-agente), [`handoffs`](../../../../03-arquitetura/modelo-de-dados/canais-e-conversas.md#handoffs), [handoff no agent runtime](../../../../03-arquitetura/agent-runtime.md#handoff)).
- Pausar o agente na conversa (F-IAG-12), ação da tela Conversa. A pausa é `conversations.ai_mode = paused` ([`conversations`](../../../../03-arquitetura/modelo-de-dados/canais-e-conversas.md#conversations)).
- Responder dentro da janela de 24h (F-ATD-05, SYS-CH-04). O composer mostra o tempo que falta. Fora da janela, o campo de texto vira seletor de template com prévia. A mensagem enviada aparece como "Enviando" e só depois ganha o status do provedor.
- Enviar template (F-ATD-08, SYS-CH-04): escolher um template aprovado, preencher variáveis, ver a prévia e enviar.
- Mídia (F-ATD-06, F-ATD-07). Enviar: gravar áudio como mensagem de voz, imagem e documento com legenda, com tipo e tamanho validados antes do envio e erro claro. Receber: ouvir, ver e baixar áudio, imagem, vídeo e documento, com a transcrição ou descrição usada pelo agente. Upload e exibição por URL assinada ([mídia no console](../../../../03-arquitetura/frontend.md#mídia-no-console)): a tela usa `GET /api/v1/media/{id}` e a URL assinada de upload da `api`, entregues no [MS-11](../proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) (atribuído na revisão de 24/11/2026).
- Status de entrega por mensagem (F-ATD-11, SYS-CH-07): enviada, entregue, lida ou falhou, com o motivo da falha. O status nunca regride.
- Envio ambíguo (AT-20; atribuído na revisão de 24/11/2026): a mensagem com `send_state = ambiguous` aparece no console com a opção de reenviar, que usa o reenvio manual do [MS-12](../proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md) (decidido em 25/11/2026) (passo 4 de [idempotência](../../../../03-arquitetura/backend-e-modulos.md#idempotência)). Nada é reenviado sem a ação da equipe. Fica neste milestone porque ele entrega o status por mensagem e o envio pela equipe. O rótulo do estado e o lugar da opção ainda não estão no vocabulário de estados nem no inventário de telas: o desenho é do [MS-92](../../1-fundacao/proj-0d-design-do-produto/ms-92-produto-e-ux.md).
- Etiquetas (F-ATD-10, SYS-INB-06): aplicar e remover etiquetas livres da clínica e filtrar por elas. A etiqueta é do tenant e auditada, e é separada da classificação de desfecho feita pelo agente. As etiquetas da clínica são criadas na tela Etiquetas (`/settings/tags`; [inventário, Funis e etiquetas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)). As tabelas [`tags` e `contact_tags`](../../../../03-arquitetura/modelo-de-dados/crm.md#tags-e-contact_tags) vêm do MS-14.
- Nova conversa em `/inbox/new` (F-ATD-09, SYS-CH-04, SYS-CH-14). Começa conversa por template com número novo, com contato existente ou a partir de uma oportunidade (`?contact=` e `?opportunity=` preenchem o destino). Exige registrar a base legal do contato ativo; sem registro, o envio retorna `CHANNEL_POLICY_BLOCKED`. Se a conversa já existe, abre a existente. As bases aceitas (enum `legal_basis`, chave `privacy.outbound_start_bases`) dependem do jurídico: JUR-10 ([pendências](../../../../pendencias/juridico.md), [enums de privacidade](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#privacidade), [configurações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#consentimento-e-privacidade-privacy)). Na transação que registra a base legal, a rota grava a origem `outbound` (`staff_action`, `high`) por `analytics.public.record_touch()`, do [MS-22](../proj-2-agenda-e-crm/ms-22-crm-completo.md), só se o contato ainda não tem origem ([composições](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência); decidido em 25/11/2026).
- Registro mínimo de base legal (F-PRV-03, mínimo no P0 técnico): o registro feito ao iniciar conversa, gravado como evento em [`consent_records`](../../../../03-arquitetura/modelo-de-dados/privacidade.md#consent_records). As tabelas `consent_records` e `contact_consents` são criadas no [MS-23](../proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md) (atribuído na revisão de 24/11/2026); só este registro espera por ele (campo `soft_depends_on`). No P0 técnico, o mínimo da F-PRV-03 é este registro. A edição das bases aceitas na tela Privacidade é do [MS-32](ms-32-telas-das-features-p0-tecnico.md), e a consulta e o registro por finalidade são do MS-43.
- Painel do contato na conversa (F-ATD-13, parte P0 técnico): dados do contato, próximos agendamentos e seus estados, e o atalho Agendar, que abre Agendar com o contato preenchido (backend no MS-21).
- Notificação do navegador (F-BAS-02, SYS-INB-03, SYS-AI-06): aviso de mensagem do paciente, handoff e item novo na fila, também com a aba em segundo plano, conforme as regras de [notificações da equipe](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#notificações-da-equipe-notifications). Na tela Notificações (`/settings/notifications`), o dono edita as regras e o plantão, que valem na hora, e cada usuário ativa a notificação do navegador ([inventário, Configurações e conta](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)). As regras, os destinatários e o plantão são as tabelas `notification_rules` e `notification_recipients` do [MS-10](../proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md); o envio dos avisos por WhatsApp e e-mail e o registro em `notification_deliveries` são do [MS-13](../proj-1-core-e-agente/ms-13-agent-runtime.md). Aqui entram o canal navegador e a tela (atribuído na revisão de 24/11/2026). O canal navegador recebe o aviso SSE `notification.created`, emitido quando o MS-13 grava o aviso `browser` em `notification_deliveries` ([Frontend, SSE](../../../../03-arquitetura/frontend.md#inbox-em-tempo-real-sse); decidido em 25/11/2026). A preferência de cada usuário (notificação do navegador, som) fica na tabela [`user_preferences`](../../../../03-arquitetura/modelo-de-dados/identity-e-tenancy.md#user_preferences-global), do módulo `identity`, criada aqui (atribuído na revisão de 24/11/2026).
- Barra superior, itens com backend (decidido em 25/11/2026): estado do agente ("Agente ativo", "Agente pausado", "Agente sem WhatsApp", "Agenda desconectada: agente não agenda") pelos eventos `agent_status.updated` e `connection.updated` (MS-10, MS-11 e MS-20), aviso "Tempo real desconectado", notificações e a parte de conversas da busca global, que reusa a busca da lista de `/inbox`, sobre a estrutura do [MS-30](ms-30-console-next-js-base.md) ([Navegação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação)).
- Em todas as telas: os [padrões de estado](../../../../03-arquitetura/ux-e-interface/padroes-de-estado.md), entre eles "Tempo real desconectado", "Envio bloqueado" e "Offline", e os critérios de [acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade), que lista Conversas e Conversa entre as telas principais: mensagem nova na conversa aberta é anunciada em região `polite`, áudio tem transcrição e imagem do paciente tem a descrição gerada como texto alternativo.

Tempo real (F-ATD-03, SYS-INB-03):

- Stream SSE servido pela `api` e alimentado por `LISTEN/NOTIFY` do Postgres ([ADR 0010](../../../../adr/0010-realtime-sse-listen-notify.md), [dados e tenancy](../../../../03-arquitetura/dados-e-tenancy.md#realtime)). `GET /api/v1/stream` abre um `EventSource`, uma conexão por aba. Os eventos levam só IDs; o cliente invalida a consulta correspondente e busca o dado pela API, onde RLS e RBAC se aplicam ([frontend.md](../../../../03-arquitetura/frontend.md), seção [inbox em tempo real](../../../../03-arquitetura/frontend.md#inbox-em-tempo-real-sse)).
- Reconexão automática com refetch da lista visível; não há replay de eventos. Com a conversa rolada para cima, mensagem nova mostra a âncora "N novas mensagens" em vez de pular a rolagem.
- Recuperação quando só o `LISTEN` da `api` cai (ACE-40, aceito em 25/11/2026, [complemento do ADR 0010](../../../../adr/0010-realtime-sse-listen-notify.md#complemento-de-12112026)): evento `resync` a todos os streams da instância, e o cliente refaz as consultas da tela; heartbeat SSE; polling de reserva para mutação 202 pendente. Com a métrica `realtime_listen_reconnect_total` ([Métricas](../../../../04-infra/observabilidade.md#métricas)) (atribuído na revisão de 24/11/2026).
- Ensaio de failover do Cloud SQL em staging, com o inbox aberto (VAL-58, [validações](../../../../pendencias/validacoes.md)). Mede o efeito real da recuperação: quanto tempo leva para detectar a queda do `LISTEN`, se o `resync` chega aos streams e se o pool se recupera sem erro visível. A VAL-58 prevê este ensaio durante o PROJ-3a e a repetição em prod com HA antes do go-live da clínica piloto.
- Espalhamento de carga (ACE-40): `retry` e encerramento do stream em tempos aleatórios, invalidações agrupadas por consulta em 500 ms e `message.status` invalidando só a conversa aberta, não a lista nem os contadores. Se o ACE-37 for aceito, o status de entrega chega como `conversation.updated` agrupado por conversa, emitido pelo MS-12, e não há `message.status` ([Realtime](../../../../03-arquitetura/dados-e-tenancy.md#realtime); decidido em 25/11/2026).
- Limite de streams (ACE-34 item 7, aceito em 25/11/2026): a `api` aceita até 5 streams SSE por sessão em cada instância; o sexto fecha o mais antigo.
- Sessão por cookie, SSE e rewrite de `/api` no load balancer já validados em ambiente real pela VAL-05, que o [MS-04](../../1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md) responde com um ensaio em staging antes deste milestone ([pontos a validar do ADR 0010](../../../../adr/0010-realtime-sse-listen-notify.md#pontos-a-validar), [topologia](../../../../04-infra/gcp-topologia.md#cloud-run-serviços)). Aqui o stream do produto usa o resultado (atribuído na revisão de 24/11/2026).

Features no catálogo: [atendimento](../../../../02-requisitos/catalogo-de-features/atendimento.md#atendimento-atd), [agente de IA](../../../../02-requisitos/catalogo-de-features/agente-de-ia.md#agente-de-ia-iag) (F-IAG-12), [base do console](../../../../02-requisitos/catalogo-de-features/plataforma-e-console.md#base-do-console-bas) (F-BAS-02) e [privacidade](../../../../02-requisitos/catalogo-de-features/privacidade-e-compliance.md#privacidade-e-compliance-prv) (F-PRV-03). Requisitos no PRD: [3.2](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#32-channel-gateway-e-mensagens), [3.3](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#33-ai-sales-agent) e [3.7](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#37-inbox-humano).

## Pronto quando

Detalha a parte deste milestone no critério de pronto do [PROJ-3a no roadmap](../../../roadmap.md#proj-3-console-novo--piloto): as features de atendimento do P0 técnico funcionam no console novo, no desktop e no celular (tamanhos de tela de [Navegação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação); Conversas a partir de 360px, princípio U2 de [UX e interface](../../../../03-arquitetura/ux-e-interface.md#princípios-de-ux)), e a inbox atualiza em tempo real via SSE. O teste de aceite compara o resultado da tarefa, não a tela.

- Uma mensagem nova aparece na lista e na conversa aberta sem recarregar a página (SYS-INB-03).
- Os filtros e a busca devolvem só conversas do tenant (SYS-INB-01).
- Marcar como lida num usuário não muda as não lidas de outro (SYS-INB-02).
- Com a conversa assumida, o agente não responde; depois de devolver, o histórico ainda mostra quem assumiu, quando e quando devolveu (SYS-INB-04, SYS-INB-05). Quem assume vê o motivo e o contexto deixados pelo agente (SYS-AI-06).
- Fora da janela de 24h, a tela oferece só templates. Texto livre fora da janela retorna `WINDOW_EXPIRED`, e o envio inelegível por outro motivo retorna `CHANNEL_POLICY_BLOCKED`; em nenhum dos dois casos há envio externo (SYS-CH-04).
- O status de cada mensagem aparece e não regride; a falha mostra o motivo (SYS-CH-07).
- Uma mensagem com envio ambíguo aparece no console com a opção de reenviar e só é reenviada pela ação da equipe (AT-20; atribuído na revisão de 24/11/2026).
- Na conversa, uma mídia recebida abre e pode ser baixada, e uma imagem, um documento ou um áudio gravado pela equipe é enviado; arquivo fora do tipo ou do tamanho aceito mostra erro claro antes do envio (F-ATD-06, F-ATD-07, SYS-CH-09). Os endpoints de mídia da `api` são do MS-11 (atribuído na revisão de 24/11/2026).
- No painel do contato, um contato com mais de uma conversa mostra os agendamentos de todas elas (SYS-CRM-03, tela).
- Pausar o agente ou desconectar a agenda muda o estado na barra superior sem recarregar, e a busca global acha uma conversa pelo nome ou telefone do contato, só do tenant.
- Uma etiqueta aplicada fica no tenant e a ação é auditada (SYS-INB-06).
- Na tela Notificações, trocar o plantão ou uma regra vale na hora, e um handoff aberto dispara a notificação do navegador para quem a regra indica, também com a aba em segundo plano (F-BAS-02, SYS-INB-03; atribuído na revisão de 24/11/2026).
- Iniciar conversa com número novo sem registro de base legal é recusado com `CHANNEL_POLICY_BLOCKED`; com o registro, o template sai (SYS-CH-14). A JUR-10 está decidida e a lista de bases aceitas está aplicada.
- A VER-11 está respondida para o fluxo 2: o protótipo foi testado com as equipes antes da construção da inbox.
- A VAL-05 está respondida pelo MS-04, e o stream `GET /api/v1/stream` funciona atrás do load balancer com o cookie de sessão.
- A recuperação do realtime (ACE-40) e o limite de streams (ACE-34, item 7), aceitos em 25/11/2026, estão aplicados: `resync`, heartbeat, polling de reserva e limite de 5 streams por sessão.
- O ensaio de failover da VAL-58 foi feito em staging, com o inbox aberto. A pendência só fecha com a repetição em prod, no MS-38.
- Conversas e Conversa passam no axe dos testes de ponta a ponta, e a checagem manual com teclado e leitor de tela foi feita (NFR-13; [acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade)).

## Fora do escopo

- Console base: login, shell, navegação, design system e cliente de API gerado: [MS-30](ms-30-console-next-js-base.md).
- Comportamento de backend das telas: envio, mídia (inclusive o endpoint `GET /api/v1/media/{id}`, a URL assinada de upload e o cache da URL de mídia, ACE-43 item j), templates, status de entrega e lido e "digitando" no WhatsApp (MS-11; F-ATD-14); conversas, mensagens, pausa por conversa, rota de envio pela equipe (`POST /v1/conversations/{id}/messages`) e reenvio do envio ambíguo (MS-12; decidido em 25/11/2026); abertura do handoff e aviso à equipe por template de WhatsApp (MS-13); configuração publicada e kill switch por tenant e por canal (MS-10); contato, oportunidade e tabelas de etiquetas (MS-14); motor de agendamento (MS-21).
- Fila de trabalho em Hoje (F-ATD-16), regras de handoff (F-IAG-07), opt-out no contato (F-PRV-02), templates (F-CFG-12), Conexões (F-CFG-11), com o ajuste por número de lido e "digitando" (F-ATD-14; decidido em 25/11/2026), e as demais telas do P0 técnico: [MS-32](ms-32-telas-das-features-p0-tecnico.md).
- Pausa do agente por clínica e por canal, na tela `/agent` (F-IAG-12): [MS-32](ms-32-telas-das-features-p0-tecnico.md) (atribuído na revisão de 24/11/2026).
- Sugestão de resposta da IA (F-ATD-12): MS-39, no P0 lançamento (DEC-46).
- Prioridade do lead e ordenação `?sort=priority` (F-ATD-15) e o restante do painel do contato (remarcar, mudar etapa, etiquetar e opt-out no painel; F-ATD-13): MS-44, no P0 lançamento (DEC-46).
- Consentimento por finalidade completo (F-PRV-03): MS-43, no P0 lançamento.
- Nota de voz do agente e cartão de ligação na conversa (F-ATD-17, proposta): MS-47 e MS-59.
- Repetição do ensaio de failover em prod com HA (VAL-58) e teste de carga: antes do go-live da clínica piloto, no [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md), do PROJ-3b ([roadmap](../../../roadmap.md#proj-3-console-novo--piloto)).
