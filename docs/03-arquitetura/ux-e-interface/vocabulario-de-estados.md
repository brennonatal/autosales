# Vocabulário de estados

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

Um estado aparece sempre com texto e ícone; a cor reforça, não substitui. A coluna de estado técnico usa os nomes do PRD 4.x como referência; os enums vigentes são os do [Modelo de dados](../modelo-de-dados.md), que prevalece em caso de diferença. Este doc é dono só do rótulo e do tom.

## Agendamento

| Estado (PRD 4.3) | Rótulo | Tom | Detalhe exibido |
|---|---|---|---|
| `requested`, `pending_provider` | Verificando na agenda | info | Horário pedido. Ainda não dizer "agendado" |
| `confirmed` | Confirmado pelo calendário | success | "Verificado às HH:MM" (`last_verified_at`) |
| `reschedule_pending` | Remarcação em verificação | info | "Horário anterior mantido até a confirmação" |
| `cancel_pending` | Cancelamento em verificação | info | Motivo informado |
| `needs_reconciliation` | Precisa de conferência | warning | O que divergiu e ação sugerida. Vai para a fila de Hoje |
| `failed` | Não agendado | danger | Motivo (horário ocupado, agenda desconectada, erro do provedor) |
| `cancelled` | Cancelado | neutral | Quem, quando e motivo |
| `attended` | Compareceu | success | Fonte do registro |
| `no_show` | Faltou | neutral | Fonte do registro |

Confirmação de presença (F-AGN-05) é um selo separado: "Presença confirmada" ou "Sem confirmação". Não muda o estado da reserva.

## Conversa e mensagem

| Situação | Estado técnico (`ai_mode`; PRD 4.1; handoff) | Rótulo | Tom |
|---|---|---|---|
| Agente atendendo | `auto`; `open` a `active` | Agente | ai |
| Handoff aberto, ninguém assumiu | `handoff`; `waiting_human`; handoff sem responsável | Aguardando equipe | warning |
| Assumida | `handoff`; `waiting_human`; handoff com `assigned_user_id` | Com {nome} | neutral |
| Agente pausado na conversa, canal ou clínica | `paused`, ou kill switch de canal ou clínica | Agente pausado | warning |
| Loop com robô detectado (lição L14) | `handoff`; `waiting_human`; `reason_code = automated_sender_loop` | Aguardando equipe: possível robô | warning |
| Falha segura do agente | `handoff`; `waiting_human`; `reason_code = safe_failure` (`failed_safe` é transitório) | Agente parou: precisa de humano | danger |
| Opt-out | `suspended_opt_out` | Não recebe automações | neutral |
| Mensagem enviando (otimista) | — (antes do status do provedor) | Enviando | neutral |
| Enviada, entregue, lida | Status do provedor | Ícones de 1, 2 e 2 marcados, com texto acessível | neutral |
| Falhou | Status do provedor com código | Não enviada: {motivo} | danger |
| Agente em ligação (proposta) | `call_sessions.status = in_progress` | Em ligação com o agente | ai |
| Ligação encerrada (proposta) | `completed` | Ligação · {duração} | neutral |
| Ligação não atendida pelo agente (proposta) | `rejected` ou `failed` | Ligação não atendida: {motivo} | warning |

## Configuração, conexões e campanhas

| Objeto | Estados exibidos |
|---|---|
| Configuração do agente | Publicada vN · Rascunho com N mudanças (há X dias) · Verificações rodando / passaram / falharam · Em teste em parte das conversas novas (canary) |
| Conexão | Conectada · Precisa de atenção (ex.: permissão faltando) · Quebrada (ex.: token revogado) · Não conectada |
| Template | Em análise · Aprovado · Recusado: {motivo} · Pausado pela Meta. Sempre com hora da última sincronização |
| Campanha (P1) | Rascunho · Aguardando aprovação · Aprovada (revisão N) · Aprovação invalidada por edição · Publicando · Ativa no provedor · Pausada · Recusada pelo provedor |
| Item de conteúdo (P3, proposta) | Rascunho · Gerando (etapa N de M) · Precisa de revisão · Aguardando aprovação · Aguardando aceite de {nome} · Aprovado (revisão N) · Aprovação invalidada por edição · Agendado para DD/MM HH:MM · Publicando · Publicado · Recusado pelo provedor |
| Edição de vídeo (P3, proposta, ADR 0032) | Transcrevendo · Renderizando prévia · Prévia pronta (não publicável) · Renderizando (etapa N de M) · Exportado · Falhou na etapa {etapa}: {motivo} · Trilha sem declaração de direitos · Corte bloqueado: fala do avatar. Depois de salvar, o item volta a "Aprovação invalidada por edição" e, com avatar, a "Aguardando aceite de {nome}" |
| Avatar (P3, proposta) | Processando · Precisa de verificação · Pronto · Falhou: {motivo} · Revogado |
