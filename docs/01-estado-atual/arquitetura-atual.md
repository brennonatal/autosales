# Arquitetura atual (as-is)

**Referência da v0, não base do desenho.** Descreve o Glow Hub (v0) como está em produção. Serve de piso de features, fonte de lições e fonte de dados da importação. Modelo de dados, interface e configuração da plataforma nova são feitos do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Alvo: [Visão geral da arquitetura](../03-arquitetura/visao-geral.md).

Como o Glow Hub roda em produção em 08/11/2026.

Fontes: repositório privado `glow-hub-docs` (`docs/02-arquitetura/*`, `docs/03-operacao/*`) e código do frontend `glow-hub-frontend` (`src/`).

## Componentes

| Camada | Tecnologia | Papel | Fonte |
|---|---|---|---|
| Painel da clínica | Lovable, TanStack Start, React 19, Tailwind v4, shadcn/ui, framer-motion. Build Nitro com alvo Cloudflare | Interface da equipe da clínica | `package.json`, `vite.config.ts`, `src/lib/config.server.ts` |
| Painel admin | Projeto Lovable separado | Gestão da plataforma (clínicas, pagamentos, conexões) | `glow-hub-docs/docs/01-produto/funcionalidades.md`. Código não incluído nas fontes |
| Banco | Supabase Postgres, região `sa-east-1`, RLS em todas as tabelas públicas | Fonte de verdade | `docs/02-arquitetura/banco-de-dados.md` |
| Auth | Supabase Auth (e-mail e senha) | Login, cadastro, reset | `src/contexts/AuthContext.tsx`, `src/routes/login.tsx` |
| Arquivos | Supabase Storage | Mídia do WhatsApp (`wa-media`, privado) e anexos de sugestões (`suggestion-attachments`) | `src/routes/_app/conversas.tsx`, `sugestoes.tsx` |
| Tempo real | Supabase Realtime (`postgres_changes`) | Atualiza inbox, agenda, CRM e dashboard | `src/routes/_app/*.tsx` |
| Lógica de backend | 24 Supabase Edge Functions (Deno) | Envio WhatsApp, agenda, CRM, rotinas, marketing | `docs/02-arquitetura/edge-functions.md` |
| Rotinas | pg_cron (5 jobs, UTC) | Lembretes, follow-ups, tarefas D-1, alertas, perda por inatividade | `docs/03-operacao/rotinas-automaticas.md` |
| Orquestração do agente | n8n em Railway, instância compartilhada com outros clientes, com Redis (buffer) e Postgres (memória) | Recebe webhook do WhatsApp, roda a IA, chama ferramentas | `docs/02-arquitetura/n8n.md` |
| IA | OpenAI | Conversa do agente (gpt-4o-mini na clínica A, gpt-4.1-mini na clínica B), transcrição, descrição de imagem, copilot | `docs/04-agentes/clinicas.md`, `docs/02-arquitetura/integracoes.md` |
| Canal | WhatsApp Cloud API oficial. App Meta, WABA e System User por clínica | Mensagens e templates | `docs/02-arquitetura/whatsapp-cloud-api.md` |
| Agenda | Google Calendar, acessado só pelo n8n (OAuth por clínica): sub-workflow `[GLOW] Agendar Avaliação (Meet)` do agente e workflow de sync chamado pelas edge functions | Horários ocupados, eventos, Meet | `docs/02-arquitetura/integracoes.md` |
| Marketing | Meta CAPI (pronta), Meta Marketing API (incompleta) | Conversões e Gestão de Tráfego | idem |
| Cobrança | Stripe via webhook do n8n (`stripe-checkout`) | Checkout de plano | `src/routes/_app/planos.tsx`. Estado a confirmar |
| E-mail | Resend previsto | Não confirmado em uso | `docs/02-arquitetura/integracoes.md` |

## Diagrama

```mermaid
flowchart LR
  P[Paciente no WhatsApp] <--> M[WhatsApp Cloud API]
  M -->|webhook por clínica| N[n8n: workflow SDR da clínica]
  N <-->|buffer| R[(Redis)]
  N <-->|memória do agente| NP[(Postgres do n8n)]
  N -->|LLM, transcrição, visão| O[OpenAI]
  N -->|envio| M
  N -->|espelha mensagens, chama ferramentas| E[Edge Functions]
  E <--> DB[(Supabase Postgres + RLS)]
  N -->|sub-workflow Agendar Avaliação: evento + Meet| G
  E -->|ações de agenda| NC[n8n: sync calendar da clínica]
  NC <--> G[Google Calendar]
  F[Painel da clínica] <-->|supabase-js + Realtime| DB
  F -->|functions.invoke| E
  F -->|fetch sem auth| NW[n8n: webhooks do painel]
  A[Painel admin] <--> DB
  C[pg_cron] -->|x-cron-key| E
  E -->|templates, envio do painel| M
  E -->|CAPI| META[Meta]
```

## Caminho de uma mensagem recebida

Fonte: `docs/02-arquitetura/visao-geral.md` e `n8n.md`.

1. A Meta entrega o webhook no **WhatsApp Trigger do workflow da clínica** no n8n. Cada clínica tem o próprio app Meta apontando para o próprio workflow. A assinatura de webhook do app é criada pelo próprio nó WhatsApp Trigger ao ativar o workflow e removida ao desativar; a remoção é por tipo de objeto (`whatsapp_business_account`), não por URL, e o app aceita uma assinatura só. Comportamento do nó do n8n, a confirmar na versão em uso. Impacto no cutover e no rollback em [operacao-e-licoes.md](operacao-e-licoes.md#operação) (L22).
2. Evento de status (entregue, lido, falhou) vai para a edge function `wa-status` e termina.
3. Mensagem vai para `inbox-ingest`: grava em `messages`, baixa mídia para `wa-media`, deduplica, grava a origem do lead (`lead_source`, campos de anúncio CTWA) na primeira mensagem, aplica o freio anti-loop e devolve se a IA está pausada (`conversations.ai_paused`).
4. Se a IA está pausada, o fluxo termina. Na clínica A, reações de emoji também terminam aqui.
5. Um switch por tipo trata texto, áudio (transcrito), imagem (descrita), PDF e outros (marcador). O resultado entra num buffer no Redis.
6. O fluxo espera (15 s na clínica A, 5 s na clínica B). Se chegou mensagem nova no buffer, esta execução para e a próxima assume. A comparação é por quantidade de mensagens.
7. O nó AI Agent recebe o buffer unido, com memória de conversa no Postgres do n8n, e chama ferramentas HTTP que apontam para edge functions: `consultar_horarios` (`available-slots`), `Agendar Avaliação (Meet)` (sub-workflow que cria evento e Meet no Google e só depois grava via `book-evaluation`), `passar_humano` (`request-human`), `mover_pipeline` (`crm-move`), `classificar_conversa` (`classify-conversation`), `salvar_nome` (`save-lead-name`).
8. A resposta é quebrada em partes, enviada pela Graph API direto do n8n e espelhada no banco (`inbox-ingest` como "espelha a enviada"). O "digitando" usa `wa-typing`.
9. Triggers no banco atualizam último contato, janela de 24h, oportunidade no CRM e etiquetas. O painel recebe a mudança por Realtime.

Pontos do desenho que importam para a migração:

- O envio do agente sai do n8n; o envio humano sai das edge functions (`whatsapp-send*`). Dois caminhos de envio para o mesmo canal.
- O estado do agente fica dividido: conversa e status no Supabase, memória do LLM no Postgres do n8n, buffer no Redis.
- O prompt de produção vive no nó `AI Agent1` de cada workflow. As instruções da tela "Meu Agente" não alimentam esse prompt automaticamente (`docs/04-agentes/como-funcionam.md`).

## Caminho de uma ação do painel

O painel fala com o backend de quatro formas:

| Forma | Uso | Exemplos |
|---|---|---|
| Acesso direto a tabelas (`supabase.from`) com JWT do usuário e RLS | Leituras de todas as telas e boa parte das escritas: cadastro de clientes, especialistas, horários, handoff (`ai_paused`), etiquetas, status de agendamento, CRM, configuração do agente | `conversas.tsx`, `agenda.tsx`, `crm.tsx`, `configurar-agente.tsx` |
| RPC | Não lidas por usuário | `mark_conversation_read`, `mark_all_conversations_read` |
| Edge functions (`functions.invoke`) | Ações com efeito externo: 9 funções | `whatsapp-send`, `whatsapp-send-media`, `whatsapp-send-template`, `suggest-reply`, `manage-appointment`, `send-meta-conversion`, `kpi-alert-check`, `submit-template`, `refresh-templates` |
| Webhooks do n8n chamados direto do navegador | 5 webhooks, sem autenticação no request | `stripe-checkout`, `gerar_prompt`, `testar_agente`, `onboarding_criar_instancia`, `sugestao-recebida` |

Não há API própria entre o painel e o banco. A regra de negócio está espalhada entre telas, triggers, edge functions e workflows.

## Multi-clínica

- Isolamento por `clinic_id` com RLS. As políticas usam `get_my_clinic_id()`; o admin de plataforma é identificado por `is_admin()`.
- O painel muitas vezes consulta sem filtrar `clinic_id` e confia só na RLS (ex.: lista de conversas, agenda, especialistas, assinaturas Realtime sem filtro).
- O agente roda em **um workflow n8n por clínica**, clonado de outro. Um desenho com Dispatcher, Wrapper e Core existe no n8n, mas não é usado em produção.
- Cada clínica tem app Meta, WABA, token e webhook próprios. Isso permite cutover por clínica (ver [05-migracao/estrategia.md](../05-migracao/estrategia.md)).
- `profiles.role` existe, mas o painel não restringe telas por papel. Todo usuário da clínica vê tudo da clínica.

## Ambientes

Não há staging. Mudanças em telas, edge functions e workflows entram direto em produção. Detalhes em [operacao-e-licoes.md](operacao-e-licoes.md).

## Ver também

- [Funcionalidades atuais](funcionalidades-atuais.md)
- [Dados atuais](dados-atuais.md)
- [Dívidas e riscos](dividas-e-riscos.md)
