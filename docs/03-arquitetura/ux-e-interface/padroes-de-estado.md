# Padrões de estado

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

| Estado | Quando | Como aparece |
|---|---|---|
| Carregando | Primeira carga de lista ou tela | Skeleton com o formato do conteúdo. Nada aparece antes de 300ms para evitar piscar. Botão em ação mostra progresso e fica desabilitado |
| Pendente assíncrono | Mutação aceita com 202 | Estado "Verificando…"/"Enviando…" no próprio objeto, não spinner de tela. Resultado chega por SSE, com polling de reserva enquanto pendente ([Frontend](../frontend.md#inbox-em-tempo-real-sse)) |
| Vazio de primeiro uso | Nada criado ainda | Uma frase do que a tela faz e a ação para começar (ex.: "Cadastre o primeiro serviço") |
| Vazio por filtro | Filtro sem resultado | "Nada com esses filtros" e "Limpar filtros" |
| Erro | Falha da `api` ou de rede | O que aconteceu, o que fazer, botão de tentar de novo. Mensagem pelo `error.code`, nunca pelo texto da `api`. Erro inesperado mostra o ID da requisição para o suporte. Formulário mantém o que foi digitado |
| Defasado | `data_freshness_at` mais antigo que o limite da projeção (U5) ou provedor sem sincronizar | Selo "Atualizado às HH:MM" sempre; "Desatualizado" em tom warning acima do limite. Origem ausente é "Desconhecido" |
| Tempo real desconectado | `EventSource` caiu | Aviso discreto na barra superior "Reconectando… a tela pode estar desatualizada". Ao voltar, recarrega o que está visível |
| Sem permissão | 403 por papel, ou `SUPPORT_GRANT_REQUIRED` para operador sem concessão ativa | "Você não tem acesso a esta área. Fale com {dono}". Sem dados parciais. Para o operador sem concessão, o atalho "Pedir concessão" leva a `/admin/access` (DEC-79) |
| Fora do plano | `PLAN_FEATURE_LOCKED` | O que a função faz, em qual plano está e, para o dono, botão de assinar |
| Conta em ativação | Conta ainda não ativada (`tenants.status = 'onboarding'`, [Modelo de dados](../modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)) | Aceito em ACE-07 (10/11/2026). Liberado: `/setup/*`, `/agent/*` (rascunho e Simulador), telas de catálogo em `/settings/*`, `/settings/team` (convite de equipe com a conta em ativação, MS-40; 25/11/2026), `/settings/billing`, `/account`. Hoje, Conversas e Agenda redirecionam para `/setup`. O agente não atende e nada é enviado nem reservado. A `api` não responde `PLAN_INACTIVE` nessas rotas |
| Conta inativa | `PLAN_INACTIVE`: pagamento falhou (`restricted`), conta suspensa pela operação (`suspended`) ou encerrada (`closed`) ([estados](../modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma); DEC-80, 25/11/2026) | Decidido em DEC-32 (10/11/2026; F-COB-01). Tela cheia com o motivo e o próximo passo. Liberado só `/settings/billing`, `/account` e sair |
| Envio bloqueado | Regra de elegibilidade (F-PRV-01) | No composer ou na automação: motivo legível (janela fechada, opt-out, sem consentimento, agendamento cancelado) e alternativa quando existir (usar template) |
| Modo suporte | Operador com concessão | Faixa fixa no topo com escopo e expiração |
| Simulação | Simulador e prévias | Faixa "Simulação: nada é enviado nem reservado" |
| Offline | Navegador sem rede | Faixa "Sem conexão". Composer guarda o texto e não envia |

Regras gerais: confirmação em ação destrutiva ou com efeito externo; toast de desfazer para ação local reversível (marcar como lida, etiqueta); nenhum modal sobre modal; foco volta ao gatilho ao fechar diálogo.
