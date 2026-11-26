# Dívidas e riscos do sistema atual

**Referência da v0, não base do desenho.** Descreve o Glow Hub (v0) como está em produção. Serve de referência de capacidades e comportamento e de fonte de lições. Não há migração de dados da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Modelo de dados, interface e configuração da plataforma nova são feitos do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). O que daqui vira requisito está no [Catálogo de features](../02-requisitos/catalogo-de-features.md) e na [arquitetura alvo](../03-arquitetura/visao-geral.md).

Problemas conhecidos do Glow Hub em produção, com severidade e destino no alvo. Riscos do projeto ficam em [05-planejamento/riscos.md](../05-planejamento/riscos.md).

Fontes: `glow-hub-docs/SECURITY.md`, `docs/02-arquitetura/*`, `docs/03-operacao/*` e leitura do frontend (`glow-hub-frontend/src`). Nenhum valor de segredo é reproduzido aqui.

Severidade: **Alta** (exposição de dados, perda de atendimento ou de agendamento), **Média** (erro operacional provável), **Baixa** (débito de manutenção).

## Segurança

| # | Item | Severidade | Fonte | Destino no alvo |
|---|---|---|---|---|
| S1 | Credenciais que passaram por chat ainda sem rotação confirmada: chave da OpenAI, token da Marketing API da Meta e App Secret do app Meta de uma clínica | Alta | `SECURITY.md`, pendência 1 | Rotacionar já, na v0, sem esperar o sistema novo. No alvo, segredos só no Secret Manager ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |
| S2 | Senhas iniciais de contas criadas à mão para clientes e equipe não trocadas | Média | `SECURITY.md`, pendência 2 | Trocar já, na v0; MFA para owner no Identity Platform ([ADR 0009](../adr/0009-identity-platform.md)) |
| S3 | Tokens em texto puro no banco, protegidos só por RLS. Inventário em [dados-atuais.md](dados-atuais.md#onde-ficam-segredos-ligados-a-dados) | Alta | `SECURITY.md`, pendência 3 | Cifrados com KMS (envelope), referenciados por `credential_ref` |
| S4 | `meta_capi_token` é carregado inteiro no navegador na tela Meu Agente (`select('*')` em `agent_configs`) e mantido no estado da tela, em campo de senha. Está na resposta de rede | Alta | `configurar-agente.tsx` | API nunca devolve segredo; campo só de escrita, com indicação "configurado" |
| S5 | Autorização fixa em nós HTTP do n8n (espelhamento de mensagens, status, digitando) | Alta | `SECURITY.md`, pendência 4 | n8n desligado. Chamadas internas entre serviços com identidade de service account ([ADR 0018](../adr/0018-substituicao-do-n8n.md)) |
| S6 | Painel chama 5 webhooks públicos do n8n direto do navegador, sem autenticação, passando `clinic_id` no corpo (`gerar_prompt`, `testar_agente`, `stripe-checkout`, `onboarding_criar_instancia`, `sugestao-recebida`). Qualquer pessoa com o `clinic_id` pode acionar | Alta | `src/routes/_app/*.tsx` | Tudo pela `api` autenticada; tenant vem do token, nunca do corpo |
| S7 | Card "Conectar WhatsApp" do fluxo legado Evolution chama API externa do navegador com chave placeholder no código | Média | `configurar-agente.tsx` | Não portar. Remover do painel atual se possível |
| S8 | Edge functions de rotina autenticadas por uma chave compartilhada (`x-cron-key`) guardada em `app_config` | Média | `edge-functions.md`, `SECURITY.md` | Cloud Scheduler chama o `worker` com OIDC de service account |
| S9 | Escritas sensíveis feitas direto da tela com JWT do usuário: handoff (`ai_paused`), status de agendamento, CRM, configuração do agente. Regras só na RLS, sem validação de domínio nem trilha de auditoria | Média | `conversas.tsx`, `agenda.tsx`, `crm.tsx` | Comandos pela `api`, com validação e audit log ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md)) |
| S10 | Sem RBAC efetivo: `profiles.role` não restringe telas; todo membro vê CPF, conversas e configuração | Média | `src/` (nenhum uso de `role`) | Papéis `owner`, `staff`, `read_only`, `platform_support_scoped` aplicados na API |
| S11 | Bloqueio por plano só visual: o card aparece, mas as telas continuam acessíveis; sem evidência de checagem no servidor | Baixa | `DashboardLayout.tsx`, `PlanBlocker.tsx` | Estado da assinatura verificado na API |
| S12 | Anexos de sugestões: acesso do bucket a confirmar. Se público, os anexos ficam expostos; se privado, os links salvos por `getPublicUrl` não abrem | Baixa | `sugestoes.tsx` | Bucket privado com URL assinada |
| S13 | Admin de plataforma com acesso amplo via `is_admin()` | Média | `banco-de-dados.md` | `platform_support_scoped` com acesso a conteúdo de saúde só por concessão e com auditoria |
| S14 | Botão de teste de KPI chama `kpi-alert-check` do navegador com `clinic_id` e `force: true` no corpo. A função é sem JWT, autenticada por `x-cron-key`, que o navegador não envia. A confirmar no código: se aceita chamada sem a chave, qualquer pessoa pode disparar templates (cobrados) para o `handoff_notify_phone` de qualquer clínica | Alta, se confirmado | `configurar-agente.tsx`, `edge-functions.md` | Ação de teste pela `api` autenticada, tenant do token, com rate limit |

## LGPD e dados sensíveis

| # | Item | Severidade | Destino |
|---|---|---|---|
| D1 | `patients` guarda CPF e RG sem política de retenção. A tela de clientes exibe os dois para qualquer membro | Alta | Não vem para o alvo (sem migração). Decidido (JUR-05, 10/11/2026): CPF, RG e endereço ficam fora do schema; entram só por ADR próprio com finalidade e campo cifrado ([ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) |
| D2 | Tabela legada `leads_<clínica>` com coluna de CPF, fora do fluxo | Alta | Não vem para o alvo (sem migração). O destino dos dados da v0 fica fora do plano da plataforma nova ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| D3 | Conversas, mídia e memória do agente sem prazo de retenção, em três lugares (Supabase, Postgres do n8n, Redis) | Alta | Retenção por tipo de dado. No alvo, o histórico é `messages` |
| D4 | Instância n8n compartilhada com outros clientes processa conversas de pacientes | Alta | O alvo não usa n8n ([ADR 0018](../adr/0018-substituicao-do-n8n.md)). O desligamento da v0 e o destino dos dados dela ficam fora do plano da plataforma nova ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)) |
| D5 | Conversas e mídia enviadas à OpenAI sem avaliação documentada de residência e DPA | Média | Escolha de provider com análise de DPA e residência ([ADR 0012](../adr/0012-provider-de-llm.md)) |

## Arquitetura e operação

| # | Item | Severidade | Fonte | Destino |
|---|---|---|---|---|
| A1 | Um workflow n8n por clínica, clonado. Correções replicadas à mão; já houve mensagem em clínica errada | Alta | `decisoes.md`, `armadilhas-e-incidentes.md` | Runtime único, diferenças por configuração versionada ([ADR 0018](../adr/0018-substituicao-do-n8n.md)) |
| A2 | Sem alertas. Silêncio do agente de 24 a 26/10/2026 não foi detectado | Alta | `armadilhas-e-incidentes.md` | Alertas de agente silencioso, backlog, sync de agenda e erro de provider ([observabilidade](../04-infra/observabilidade.md)) |
| A3 | Agendamento sem lock e sem idempotência no painel: insere em `appointments` direto, com slots calculados no navegador e colisão checada só por início idêntico ([funcionalidades](funcionalidades-atuais.md#operação)). No agente (sub-workflow + `book-evaluation`), sem lock nem idempotência documentados; confirmar no código de `book-evaluation` | Alta | `agenda.tsx`, `integracoes.md`, `n8n.md` | Reserva por `appointment_intent` idempotente, `EXCLUDE USING gist` (com `btree_gist`) por profissional e intervalo bloqueado entre reservas vivas ([modelo-de-dados.md](../03-arquitetura/modelo-de-dados/agenda.md#appointments)), revalidação no provider e reconciliação ([ADR 0014](../adr/0014-calendar-provider-google.md)). Sem advisory lock de agenda |
| A4 | Criação no banco e no Google em passos separados, sem compensação. Falha no Google só gera aviso na tela | Média | `agenda.tsx` (`calendar_synced === false`) | Outbox + estado `needs_reconciliation` + job de reconciliação ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| A5 | Horário do agendamento manual montado no fuso do navegador | Média | `agenda.tsx` | Fuso da clínica no servidor; API recebe instantes com offset |
| A6 | OAuth do Google por clínica guardado no n8n; expiração para todos os agendamentos sem aviso | Alta | `n8n.md` | Tokens no banco cifrados, refresh e alerta ([ADR 0014](../adr/0014-calendar-provider-google.md)). Client OAuth do projeto `autosales` em status "In production" com verificação do Google para os escopos sensíveis (mínimo: `calendar.events` + `calendar.freebusy` ou `calendar.readonly`); app em "Testing" expira refresh token em 7 dias. `invalid_grant` marca a conexão como quebrada e alerta. A clínica conecta o Google pelo OAuth do alvo no onboarding |
| A7 | Dois caminhos de envio para o WhatsApp (n8n para o agente, edge functions para humanos e rotinas) | Média | `visao-geral.md` | Um módulo de canal com envio único e registro de entrega |
| A8 | Estado do agente em três lugares (Supabase, Postgres do n8n, Redis) | Média | `n8n.md` | Estado só no Postgres |
| A9 | Regra de negócio espalhada entre triggers, edge functions, telas e workflows | Média | `banco-de-dados.md`, `src/` | Módulos de domínio no monolito ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md)) |
| A10 | Prompt de produção desacoplado da tela "Meu Agente". A clínica edita campos que o agente não usa | Média | `como-funcionam.md` | Persona e policy versionadas, lidas pelo runtime |
| A11 | Sem staging e sem CI. Teste real grava na agenda da profissional | Média | `deploy-e-mudancas.md` | Ambientes local, staging e production ([ambientes-e-deploy.md](../04-infra/ambientes-e-deploy.md)) |
| A12 | Fonte do código do frontend é o Lovable; cópias locais divergem | Baixa | `frontend.md` | Monorepo como fonte única ([ADR 0016](../adr/0016-monorepo-uv-pnpm.md)) |
| A13 | Inbox carrega todas as conversas sem paginação e refaz a consulta a cada evento Realtime | Média | `conversas.tsx` | Paginação por cursor e eventos incrementais por SSE |
| A14 | Status de template só sincroniza ao abrir a tela | Baixa | `whatsapp-cloud-api.md` | Webhook de status + reconciliação |
| A15 | Rotinas agendadas em UTC no pg_cron, ligadas ao banco | Baixa | `rotinas-automaticas.md` | Cloud Scheduler + `scheduled_jobs` |
| A16 | Dependência de clique humano para registrar comparecimento; "compareceu" fica zerado | Média | `backlog.md`, `relatorio-semanal.md` | Fluxo de comparecimento no console (PRD, invariante 7) |
| A17 | Sem histórico de handoff: devolver ao agente zera `assumed_by`/`assumed_at`. O relatório por atendente perde as conversas devolvidas | Média | `conversas.tsx`, `relatorios.tsx` | Handoffs como registros com trilha (abertura, responsável, devolução) em `handoffs` e audit log ([backend-e-modulos.md](../03-arquitetura/backend-e-modulos.md)) |

## Funcionalidade incompleta

| # | Item | Fonte |
|---|---|---|
| F1 | Gestão de Tráfego: tela placeholder, sem cron nem token da Marketing API | `gestao-trafego.tsx`, `integracoes.md` |
| F2 | Recuperação de senha: `/forgot-password` e `/reset-password` são stub, mas o perfil envia link para `/reset-password` | `src/routes/` |
| F3 | Usuários e convites: tela mock, `clinic_invites` sem uso | `usuarios.tsx` |
| F4 | Gestão Financeira: simulador sem dado real | `gestao-financeira.tsx` |
| F5 | NPS: tela lê respostas, envio não aparece nas fontes | `relacionamento.tsx` |
| F6 | Stripe e Resend: estado a confirmar | `integracoes.md` |
| F7 | Meta CAPI: confirmar quais clínicas têm Pixel e token | `funcionalidades.md` |
| F8 | `bot_loop_detected` não aparece no painel | `auditoria-e-roadmap.md` |
| F9 | Custo de templates calculado com tabela de preço fixa no código | `templates.tsx` |
| F10 | `clinics.plan` com listas divergentes por componente: Enterprise vê banner de ativação; `start` e `active` bloqueados em Relatórios e NPS ([dados-atuais.md](dados-atuais.md#outros)) | `TrialBanner.tsx`, `relatorios.tsx`, `relacionamento.tsx` |

## O que fazer na v0 agora

Itens que não esperam o sistema novo:

1. Rotacionar as credenciais de S1.
2. Trocar as senhas iniciais (S2).
3. Desativar os webhooks públicos do n8n chamados pelo painel que não têm uso e exigir o JWT do Supabase nos demais, com a clínica tirada do token e não do corpo (S6; regra no [MS-00](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-00-higiene-do-legado.md), decidido em 25/11/2026).
4. Criar um alerta mínimo de agente silencioso no sistema atual (A2), já que a v0 segue rodando por meses enquanto o sistema novo é construído. Regras do alerta (onde roda, limiar e canal) no MS-00.
5. Confirmar se alguma clínica usa CPF e RG e para quê (D1), como insumo de um eventual ADR próprio (JUR-05, VER-12).
6. Confirmar no código se `kpi-alert-check` aceita chamada sem `x-cron-key` (S14). Se aceitar, exigir a chave ou tirar o botão de teste.

As ações e verificações na v0 são executadas no [MS-00](../05-planejamento/iniciativas/1-fundacao/proj-0-foundation/ms-00-higiene-do-legado.md), que traz a lista completa. O resultado de cada uma é escrito na linha do item, nas tabelas acima, com a data e a fonte (verificação na v0), e a pendência em [verificações](../pendencias/verificacoes.md) passa a apontar para a linha. A exceção é a causa do silêncio do agente de outubro de 2026 (VER-48), registrada em [observabilidade](../04-infra/observabilidade.md#alertas), como diz o MS-00. Valem as [regras deste repositório](../README.md#regras-deste-repositório-de-docs): nenhum valor de segredo, nome de clínica, preço ou regra comercial entra aqui.

## Ver também

- [Operação e lições](operacao-e-licoes.md)
- [Segurança e LGPD no alvo](../03-arquitetura/seguranca-e-lgpd.md)
