# Mapa de rotas

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

Aceito em ACE-06 (10/11/2026). Slugs em inglês: são identificadores, estáveis e independentes do rótulo e do idioma. Rótulos em pt-BR. Filtros, visões e abas secundárias ficam em query string para que o link compartilhado abra no mesmo estado. Detalhes que precisam de URL própria (conversa, agendamento, contato, oportunidade) têm rota; em telas largas abrem em painel sobre a lista.

O tenant ativo vem da sessão (`GET /api/v1/me`), não da URL. Link de outra clínica responde 404 da `api` e a UI oferece trocar de clínica quando o usuário tem acesso a ela.

A coluna Fase vem do [catálogo](../../02-requisitos/catalogo-de-features.md). Rota sem fase própria entra com a fase da feature principal; partes que chegam depois estão entre parênteses.

## Área pública

| Rota | Tela | Features | Fase |
|---|---|---|---|
| `/login` | Entrar | F-EQP-01 | P0 técnico |
| `/signup` | Criar conta (antes do P0 lançamento a operação cria a clínica) | F-ONB-01, F-COB-06 | P0 lançamento |
| `/forgot-password` | Pedir redefinição de senha | F-EQP-01 | P0 técnico |
| `/auth/action` | Ação de e-mail do Identity Platform (redefinir senha, verificar e-mail) | F-EQP-01 | P0 técnico |
| `/invite/[token]` | Aceitar convite e criar senha | F-EQP-03 | P0 técnico |
| `/mfa` | Cadastrar ou verificar segundo fator | F-EQP-01 | P0 técnico |

## Ativação

Conta autenticada que ainda não foi ao ar. As etapas reutilizam os formulários de Configurações e Agente; a ativação é um roteiro sobre eles, não uma cópia.

| Rota | Etapa | Features | Fase |
|---|---|---|---|
| `/setup` | Checklist de ativação com progresso e bloqueios | F-ONB-02, F-COB-01 | P0 técnico |
| `/setup/clinic` | Dados da clínica e unidade principal (endereço, fuso, horário de funcionamento). O horário é gravado na unidade; com uma unidade só, é editado aqui sem abrir Unidades | F-CFG-01, F-AGN-10 | P0 técnico, só a unidade principal (unidades F-AGN-10: P0 lançamento, ou P0 técnico se VER-55; DEC-46) |
| `/setup/services` | Serviços | F-CFG-02 | P0 técnico |
| `/setup/professionals` | Profissionais e agenda de cada um | F-CFG-03, F-CFG-04, F-AGN-08 | P0 técnico |
| `/setup/agent` | Persona e regras de ação a partir de um ponto de partida | F-CFG-05, F-CFG-07, F-CFG-09 | P0 técnico |
| `/setup/try` | Primeira conversa no Simulador | F-IAG-09 | P0 técnico |
| `/setup/whatsapp` | Conectar número. Pré-requisito bloqueante: negócio verificado na Meta antes de criar ou conectar a WABA (lição L20). A etapa mostra a ordem: verificar o negócio, depois criar a WABA, depois o número. Conexão assistida pela operação ou Embedded Signup | F-ONB-04, F-CFG-11 | P0 técnico (Embedded Signup: P0 lançamento) |
| `/setup/templates` | Templates obrigatórios e status na Meta | F-CFG-12 | P0 técnico |
| `/setup/plan` | Plano e pagamento | F-COB-02, F-COB-05 | P0 lançamento (DEC-46) |
| `/setup/go-live` | Revisão final e publicação; agente liga | F-CFG-10, F-COB-01 | P0 técnico |

Depois do go-live, `/setup` redireciona para `/today`. Itens que ficarem pendentes (ex.: template recusado) aparecem em Hoje.

## Console da clínica

| Rota | Tela | Features | Fase |
|---|---|---|---|
| `/today` | Hoje | F-ANL-01, F-ATD-16, F-ONB-02 | P0 técnico |
| `/inbox` | Conversas: lista. Atenção: `?view=waiting_human\|unread\|mine\|all`. Desfecho: `?opportunity_state=` (estados da oportunidade, PRD 4.2, ex.: `booked`, `lost`) e `?stage=` (etapa do funil). Também `?tag=`, `?assignee=`, `?sort=priority` | F-ATD-01, F-ATD-02, F-ATD-03, F-ATD-10, F-ATD-15 | P0 técnico (`?sort=priority`: P0 lançamento) |
| `/inbox/new` | Iniciar conversa por template. `?contact=` e `?opportunity=` preenchem o destino | F-ATD-09, F-PRV-03 | P0 técnico (JUR-10) |
| `/inbox/[conversationId]` | Conversa | F-ATD-04 a F-ATD-08, F-ATD-11 a F-ATD-13, F-ATD-17, F-IAG-07, F-IAG-12 | P0 técnico (sugestão de resposta F-ATD-12 e, no painel do contato, remarcar, mudar etapa, etiquetar e opt-out: P0 lançamento, DEC-46); nota de voz do agente e cartão de ligação: F-ATD-17 (proposta) |
| `/calendar` | Agenda. `?view=day\|week\|month\|list`, `?date=`, `?professional=`, `?location=` | F-AGN-01, F-AGN-10 | P0 técnico (filtro `?location=`: P0 lançamento, salvo VER-55) |
| `/calendar/new` | Agendar | F-AGN-02 | P0 técnico |
| `/calendar/[appointmentId]` | Agendamento. Documentos do agendamento; no P1, evolução clínica e aprovação do rascunho, só para o profissional vinculado e o dono | F-AGN-03 a F-AGN-07, F-AGN-09, F-PRV-07, F-DOC-03, F-DOC-05, F-DOC-06 | P0 técnico (termo de consentimento e documentos: P0 lançamento; evolução e rascunho: P1) |
| `/pipeline` | Funil. `?pipeline=`, `?owner=`, `?source=`, `?service=` | F-CRM-04 | P0 técnico |
| `/pipeline/[opportunityId]` | Oportunidade | F-CRM-05, F-CRM-07, F-ATD-09 | P0 técnico |
| `/contacts` | Contatos. `?segment=birthdays\|reactivation\|opted_out` | F-CRM-01, F-AUT-07, F-AUT-08 | P0 técnico (`birthdays`: P0 lançamento, DEC-10; `reactivation`: P0 lançamento, DEC-46) |
| `/contacts/new` | Novo contato | F-CRM-01, F-CRM-02 | P0 técnico (DEC-10) |
| `/contacts/[contactId]` | Contato | F-CRM-01, F-CRM-02, F-CRM-07, F-PRV-02, F-PRV-03, F-PRV-05, F-DOC-03 | P0 técnico (consentimento por finalidade, pedido do titular no console e documentos do paciente: P0 lançamento) |
| `/insights` | Resultados: resumo | F-ANL-02 | P0 técnico |
| `/insights/funnel` | Funil de conversão | F-ANL-02 | P0 técnico |
| `/insights/appointments` | Agendamentos | F-ANL-03 | P0 lançamento (DEC-46) |
| `/insights/team` | Equipe | F-ANL-04 | P0 lançamento (DEC-46) |
| `/insights/sources` | Origem e marcos | F-ANL-05, F-CRM-07 | P0 técnico |
| `/insights/messaging` | Custo de mensagens | F-ANL-06 | P0 lançamento |
| `/insights/satisfaction` | Pesquisa de satisfação | F-AUT-09 | P0 lançamento (DEC-23) |
| `/insights/alerts` | Metas e alertas | F-ANL-07 | P0 lançamento (DEC-46) |
| `/marketing` | Marketing: visão de mídia | F-MKT-02, F-MKT-09 | P1 |
| `/marketing/campaigns` | Campanhas (Meta no P1, Google Ads no P2) | F-MKT-08, F-MKT-12 | P1 (Google Ads: P2) |
| `/marketing/campaigns/new` | Briefing | F-MKT-05, F-MKT-10 | P1 |
| `/marketing/campaigns/[campaignId]` | Campanha: textos, revisão, aprovação, publicação, métricas | F-MKT-06, F-MKT-07, F-MKT-08, F-MKT-09 | P1 |
| `/marketing/suggestions` | Sugestões e histórico de decisões | F-MKT-04, F-MKT-13 | P1 (otimização dentro de envelope F-MKT-13: P2) |
| `/marketing/guardrails` | Limites de verba (rascunho da seção `marketing`) e kill switch | F-MKT-03 | P1 |
| `/marketing/strategy` | Plano da IA: itens propostos pelo estrategista, com justificativa e evidência; aceitar, editar, recusar | F-MKT-14 | P3 (proposta, DEC-62) |
| `/marketing/content` | Conteúdo: calendário e lista de posts e criativos, com estado | F-CNT-06, F-CNT-09 | P3 (proposta) |
| `/marketing/content/[itemId]` | Item: texto, mídia, roteiro, geração por etapa, entrada para o editor de vídeo, revisão, aprovação, publicação, métricas | F-CNT-03, F-CNT-04, F-CNT-07, F-CNT-09 | P3 (proposta) |
| `/marketing/content/[itemId]/edit` | Editor de vídeo, etapa do item: clipes, corte, transições, legenda, trilha, proporções, capa, prévia e exportação | F-CNT-04 | P3 (proposta, ADR 0032, ACE-32) |
| `/marketing/library` | Biblioteca de mídia (imagem, vídeo e áudio de trilha) e kit de marca (rascunho da seção `content`) | F-CNT-01, F-CNT-02 | P3 (proposta) |
| `/marketing/avatar` | Avatar: criar o próprio, estado, revogar; aceites pendentes de vídeo | F-CNT-05, F-PRV-09 | P3 (proposta) |
| `/agent` | Agente: estado, versão publicada, rascunho, pausa do agente e das automações, bloqueio de todo o envio automático, allowlist de teste | F-IAG-12, F-IAG-14, F-CFG-10 | P0 técnico (pausa de automações e allowlist de teste, F-IAG-14: Piloto; DEC-46) |
| `/agent/persona` | Persona | F-CFG-05 | P0 técnico (DEC-15) |
| `/agent/knowledge` | Conhecimento aprovado (FAQ e instruções) | F-CFG-06 | P0 técnico |
| `/agent/rules` | Regras de ação e handoff | F-CFG-07, F-IAG-07 | P0 técnico |
| `/agent/temporary-content` | Conteúdo com vigência | F-CFG-08 | P0 técnico |
| `/agent/compliance` | Regras do conselho profissional | F-CFG-09 | P0 técnico |
| `/agent/voice` | Voz do agente: vozes prontas e clones prontos com prévia, velocidade, modo de resposta; no P1, ligações (saudação, duração máxima); no P2, finalidades da ligação feita pelo agente | F-CFG-14, F-IAG-15, F-IAG-16, F-IAG-17 | P0 lançamento (proposta, DEC-55; ligações: P1; ligação feita pelo agente: P2) |
| `/agent/voice/clone` | Assistente de clone: termo, frase de consentimento, amostras, estado, revogar | F-CFG-15, F-PRV-08 | P1 (proposta, DEC-55) |
| `/agent/automations` | Automações: lista, estado, exclusões, limites globais | F-AUT-01 a F-AUT-05, F-AUT-07 a F-AUT-09 | P0 técnico (lembrete de consulta, aniversário, satisfação e reativação automática: P0 lançamento; DEC-17, DEC-23, DEC-46) |
| `/agent/automations/[automationKey]` | Automação: passos, atrasos, textos, simulação | F-AUT-01 a F-AUT-04, F-AUT-06 | P0 técnico |
| `/agent/simulator` | Simulador (sandbox) | F-IAG-09 | P0 técnico |
| `/agent/review` | Revisar e publicar | F-CFG-10 | P0 técnico |
| `/agent/versions` | Versões | F-CFG-10 | P0 técnico |
| `/agent/versions/[versionId]` | Versão: diff e rollback | F-CFG-10 | P0 técnico |
| `/agent/activity` | Rastro de decisões (resumo) | F-IAG-11 | P0 técnico |
| `/settings/clinic` | Dados da clínica | F-CFG-01 | P0 técnico |
| `/settings/services` | Serviços. Texto do termo de consentimento e termo por serviço; modelo de documento e atraso de envio por serviço (P0 lançamento) | F-CFG-02, F-PRV-07, F-DOC-01 | P0 técnico |
| `/settings/documents` | Modelos de documento: texto, variáveis, prévia do PDF; o modelo de cada serviço e o atraso são editados em Serviços. Modo gerado e instruções no P1 | F-DOC-01, F-DOC-06 | P0 lançamento (modo gerado: P1) |
| `/settings/professionals` | Profissionais | F-CFG-03 | P0 técnico |
| `/settings/availability` | Disponibilidade e regras de agendamento | F-CFG-04 | P0 técnico |
| `/settings/locations` | Unidades: endereço, fuso, horário de funcionamento | F-CFG-01, F-AGN-10, F-CFG-13 | P0 lançamento, ou P0 técnico se VER-55 (DEC-46); gestão de várias unidades (F-CFG-13): P2 |
| `/settings/connections` | Conexões e ajustes por número; por número: ligações habilitadas e estado na Meta (P1, proposta); Instagram e Página da clínica para posts orgânicos (P3, proposta) | F-CFG-11, F-AGN-08, F-AGN-11, F-ATD-14, F-MKT-01, F-MKT-11, F-MKT-12, F-IAG-16, F-ONB-04, F-CNT-08 | P0 técnico (conectar e reconectar o WhatsApp pelo Embedded Signup F-ONB-04: P0 lançamento, DEC-31; envio de conversões F-MKT-11: P0 lançamento, DEC-13; Meta Ads: P1; Google Ads e F-AGN-11: P2; Instagram e Página F-CNT-08: P3, proposta, ADR 0028) |
| `/settings/templates` | Templates | F-CFG-12 | P0 técnico |
| `/settings/pipelines` | Funis e etapas | F-CRM-03 | P0 técnico |
| `/settings/tags` | Etiquetas | F-ATD-10 | P0 técnico |
| `/settings/team` | Equipe e convites | F-EQP-03, F-EQP-04 | P0 técnico |
| `/settings/notifications` | Notificações e plantão | F-BAS-02 | P0 técnico |
| `/settings/billing` | Plano, assinatura, faturas | F-COB-01, F-COB-02, F-COB-03, F-COB-05 | P0 técnico (estado da conta, F-COB-01) / P0 lançamento (plano, checkout e gating por plano; DEC-46) |
| `/settings/payments` | Conta de recebimento (subconta Asaas) e estado da aprovação; dados fiscais e modo de emissão da nota. A cobrança por serviço é editada em Serviços | F-FIN-01, F-FIN-02 | P1 |
| `/finance` | Gestão financeira: recebido, a receber, estornos, saldo, só do que passa pela plataforma (ADR 0025), com atalho para configurar a cobrança por serviço. Só com `module.financial` | F-FIN-06 | P1 |
| `/finance/charges` | Cobranças: estado, reenviar link, cancelar, estornar, confirmar pagamento feito fora do link, emitir e baixar nota fiscal. Também no painel do contato na conversa | F-FIN-03, F-FIN-05, F-FIN-07, F-FIN-08 | P1 |
| `/finance/pricing` | Precificação: custo, margem atual e preço sugerido por serviço, a partir dos parâmetros de custo que a clínica informa (ADR 0030). Estimativa: não entra nos números de `/finance`. Só com `module.financial` | F-FIN-09 | P1 (proposta, DEC-67) |
| `/finance/income-statement` | DRE gerencial: receita, custo dos procedimentos, despesas fixas, marketing e resultado por mês, com a procedência de cada linha, e os lançamentos manuais de receita por fora e de despesa fixa (ADR 0031). Visão gerencial: não entra nos números de `/finance`. Só com `module.financial` | F-FIN-10 | P1 (proposta, DEC-68) |
| `/settings/usage` | Uso e franquia | F-COB-04 | P0 lançamento |
| `/settings/referrals` | Indicações | F-COB-06 | P0 lançamento |
| `/settings/privacy` | Finalidades, bases de contato ativo, opt-out, retenção, campos opcionais do contato, pedidos do titular | F-PRV-02, F-PRV-03, F-PRV-05, F-PRV-06, F-CRM-02 | P0 lançamento (mínimo no P0 técnico: opt-out, campos opcionais do contato e bases de contato ativo) |
| `/settings/audit` | Auditoria | F-PRV-04, F-OPS-04 | P0 técnico |
| `/account` | Meu perfil e segurança (senha, MFA) | F-EQP-01, F-EQP-02 | P0 técnico |
| `/feedback` | Sugestões para a plataforma | F-BAS-03 | P0 lançamento |

`/settings` sem sufixo abre um índice das seções. As seções versionadas de `/settings` e as guardrails de `/marketing` alimentam o mesmo rascunho que Agente; a publicação de todas acontece em `/agent/review`, por seção ([Configurações](../configuracoes/ciclo-de-vida.md)). Automações ficam em Agente porque mudam o que sai em nome da clínica.

## Admin da plataforma

| Rota | Tela | Features | Fase |
|---|---|---|---|
| `/admin` | Painel da plataforma | F-OPS-06 | P0 lançamento |
| `/admin/tenants` | Clínicas | F-OPS-01 | P0 técnico |
| `/admin/tenants/new` | Criar clínica | F-OPS-01 | P0 técnico |
| `/admin/tenants/[tenantId]` | Clínica. `?tab=overview\|setup\|connections\|agent\|members\|health\|privacy\|audit`; estado da voz e do clone, sem áudio; ligações com falha (P1, proposta) | F-OPS-01 a F-OPS-03, F-OPS-07, F-IAG-12, F-PRV-04 (aba `audit`, só metadados), F-PRV-05 | P0 técnico (aba `privacy`, pedido do titular pela operação: Piloto) |
| `/admin/health` | Saúde operacional entre clínicas; estado da voz e do clone, sem áudio; ligações com falha (P1, proposta) | F-OPS-07, F-AGN-09 | P0 técnico |
| `/admin/access` | Concessões de acesso de suporte | F-OPS-04 | P0 técnico |
| `/admin/billing` | Recebimentos, inadimplência, simulador de preço | F-OPS-05 | P0 lançamento |
| `/admin/evals` | Datasets, execuções e gate de publicação | F-IAG-10, F-IAG-11 | P0 técnico |
| `/admin/feedback` | Triagem de sugestões | F-BAS-03 | P0 lançamento |

Quem vê cada rota. Papéis de plataforma (`platform_roles`) aceitos em ACE-10 (10/11/2026):

| Rotas | Quem | Observação |
|---|---|---|
| `/admin/health`, `/admin/evals`, `/admin/feedback` | `platform_support_scoped` | Só metadados. Conteúdo só em modo suporte, com concessão. Detalhe do rastro em `/admin/evals`: concessão `content_read` sem conteúdo de saúde; sem ela, 403 `SUPPORT_GRANT_REQUIRED` (DEC-79, DEC-81) |
| `/admin/tenants*` | `platform_support_scoped`, `platform_billing`, `platform_admin` | Só metadados. Criar clínica: `platform_support_scoped` e `platform_admin`. Marcar cortesia: só `platform_billing` e `platform_admin`; o suporte recebe 403 (decidido em 25/11/2026). Suspender e reativar conta na tela Clínica: só `platform_admin`, com step-up (DEC-80). Aba `audit`: só metadados, sem motivo nem diff (DEC-81) |
| `/admin/access` | Pedir: `platform_support_scoped`. Aprovar: `platform_admin`, nunca o próprio solicitante | |
| `/admin`, `/admin/billing` | `platform_billing` ou `platform_admin` | Receita e inadimplência não aparecem para suporte |

**Modo suporte.** Para configurar ou publicar em nome de uma clínica (F-CFG-*, F-OPS-04), o operador entra no console da clínica pelas mesmas rotas, com uma concessão ativa. Uma faixa fixa no topo mostra clínica, escopo, motivo e expiração, com botão "Sair do modo suporte". Telas fora do escopo da concessão mostram "Sem permissão".

## Widget (P2)

Bundle separado, sem rotas no `web` ([Frontend, widget](../frontend.md#widget-de-chat-web)). Estados de tela: abertura com identificação do assistente quando a policy exige (U4) e link para a política de privacidade da clínica; conversa; "digitando"; passagem para a equipe ("Uma pessoa da equipe vai responder"); fora do horário; erro de conexão com nova tentativa. Feature F-IAG-13.
