# Frontend

Console da clínica e área admin da plataforma em Next.js, reescritos a partir do painel atual em TanStack Start (Lovable). Decisão em [ADR-0004](../adr/0004-frontend-nextjs.md).

O painel atual é **referência funcional e visual**: telas, fluxos, tokens e componentes shadcn/ui podem ser portados; o código não é importado. Inventário atual em [funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md). O que entra em cada fase está na [matriz de paridade](../02-requisitos/matriz-de-paridade.md).

## Stack

| Item | Escolha | Hoje |
|---|---|---|
| Framework | Next.js (App Router), TypeScript | TanStack Start |
| Build | `output: "standalone"`, imagem no Cloud Run (serviço `web`) | Hospedado no Lovable |
| Estilo | Tailwind v4 com tokens em CSS, shadcn/ui (Radix) | Igual |
| Dados no cliente | TanStack Query sobre cliente gerado do OpenAPI | `supabase-js` direto nas tabelas, em `useEffect`; TanStack Query instalado sem uso (só o `QueryClient`) |
| Formulários | react-hook-form + zod | Estado local nas telas; react-hook-form disponível via shadcn (`components/ui/form.tsx`), sem uso |
| Gráficos | recharts | Igual |
| Animação | framer-motion (`PageTransition`, `Pressable`, `Stagger` portáveis) | Igual |
| Datas | date-fns | Igual |
| Gerenciador | pnpm workspaces | bun |

## Organização

```text
apps/web/src/
  app/
    (public)/login  cadastro  esqueci-senha  redefinir-senha  auth/action
    (console)/layout.tsx        # sidebar, header, guarda de sessão
    (console)/dashboard  conversas  agenda  crm  clientes  especialistas
    (console)/agente  templates  relatorios  trafego  financeiro
    (console)/relacionamento  indicacoes  sugestoes  planos  perfil  usuarios
    admin/layout.tsx            # guarda de papel de plataforma
    admin/...
  components/   # portados de src/components (AppSidebar, AppHeader, UserMenu, PlanBlocker...)
  components/ui/  # shadcn/ui
  lib/          # api (cliente gerado), auth, sse, lead-score
  styles/globals.css
```

- Telas do console são majoritariamente client components (dados atrás de login, sem SEO). Server components cuidam de layout, guarda de sessão e primeira carga quando valer a pena.
- Server Actions não são usadas para regra de negócio: toda mutação passa pela `api`, onde ficam RBAC, idempotência e auditoria.
- `web` não guarda segredo de negócio nem acessa o banco.

## Rotas

Slugs em pt-BR, como hoje (a UI é em português). Dois slugs mudam para bater com o rótulo do menu atual; os antigos redirecionam.

| Hoje | Alvo | Módulo / API | Observação |
|---|---|---|---|
| `/login` | `/login` | Identity Platform | |
| `/cadastro` | `/cadastro` | `POST /api/v1/tenants` | Tenant nasce com `plan_status=pending`, como hoje. Sem trial |
| `/forgot-password`, `/reset-password` | `/esqueci-senha`, `/redefinir-senha` | Identity Platform | Link de e-mail aponta para `/auth/action` |
| `/dashboard` | `/dashboard` | `analytics` | Mostra `data_freshness_at` |
| `/conversas` | `/conversas` | `conversations`, `channels` | SSE. Ver abaixo |
| `/agenda` | `/agenda` | `scheduling` | Painel "Próximas 24 horas" via `staff_tasks`. Disponibilidade lida da projeção; criar, remarcar e cancelar respondem 202 e o resultado chega por SSE |
| `/crm` | `/crm` | `crm` | Kanban por `pipeline_stages`; "Iniciar conversa" com template |
| `/pacientes` | `/clientes` | `crm` | Rótulo atual já é "Clientes" |
| `/medicos` | `/especialistas` | `clinic_config` | Rótulo atual já é "Especialistas" |
| `/configurar-agente` | `/agente` | `policy`, `clinic_config` | Edita persona, policy e catálogo com rascunho, eval, sandbox e publicação |
| `/templates` | `/templates` | `channels` | Status sincronizado por cron e webhook |
| `/relatorios` | `/relatorios` | `analytics` | |
| `/gestao-trafego` | `/trafego` | `marketing` | Até o M5: origem do lead e métricas lidas. M5: briefs, aprovação e Meta Ads ([roadmap](../06-planejamento/roadmap.md)) |
| `/gestao-financeira` | `/financeiro` | Nenhum (simulador) | Conforme matriz de paridade |
| `/relacionamento`, `/indicacoes`, `/sugestoes` | Iguais | `crm` | Conforme matriz de paridade |
| `/planos` | `/planos` | `billing` | Stripe Checkout e Customer Portal |
| `/perfil`, `/usuarios` | Iguais | `identity` | Convites e papéis |
| Painel admin (projeto Lovable separado) | `/admin/*` | Vários | Ver [Área admin](#área-admin) |

Menu em 5 grupos (Operação, Clientes e Equipe, Agente IA, Gestão, Mais), como no `AppSidebar` atual.

## Auth com Identity Platform

Decisão em [ADR-0009](../adr/0009-identity-platform.md).

```mermaid
sequenceDiagram
  participant B as Navegador
  participant IDP as Identity Platform
  participant API as api
  B->>IDP: login e-mail/senha (+ MFA se owner)
  IDP-->>B: ID token
  B->>API: POST /api/v1/auth/session (ID token)
  API->>IDP: verifica token, cria session cookie
  API-->>B: Set-Cookie __session (HttpOnly, Secure, SameSite=Lax)
  B->>API: chamadas /api/v1/* e SSE com cookie
```

- O navegador sempre fala com uma origem só. Em prod, o Load Balancer manda `app.<domínio>/api/*` para a `api`, sem reescrever caminho, e o resto para o `web` ([gcp-topologia](../04-infra/gcp-topologia.md)). Sem CORS e com cookie HttpOnly, que o `EventSource` envia sem cabeçalho extra.
- Staging tem o mesmo Load Balancer, com host próprio (`app-staging.<domínio>`), e as URLs `run.app` não aceitam tráfego direto ([gcp-topologia](../04-infra/gcp-topologia.md#cloud-run-serviços)). Em local, o `next.config` reescreve `/api/:path*` para `${API_ORIGIN}/api/:path*` (`api` local). A `api` monta as rotas em `/api/v1` nos três ambientes ([backend](backend-e-modulos.md#entrypoints)), então o caminho é o mesmo em todo lugar.
- SSR: o `web` chama a `api` por `API_ORIGIN`, repassando o cookie. Em prod, `API_ORIGIN` é o domínio público do Load Balancer (`https://app.<domínio>`), porque a `api` tem ingress `internal-and-cloud-load-balancing` e o `web` tem egress `private-ranges-only`: a URL `run.app` seria recusada. Em staging, `https://app-staging.<domínio>`; em local, `localhost`.
- O middleware do Next.js só checa presença do cookie e redireciona para `/login`. Quem valida a sessão é a `api`.
- Mutação exige cabeçalho `X-Requested-With` além do cookie `SameSite=Lax` (proteção contra CSRF).
- Membership ativa, papel e entitlements do plano vêm de `GET /api/v1/me`. O seletor de clínica fica pronto para usuário com mais de um tenant, mas o P0 assume uma.
- Logout revoga os refresh tokens no Identity Platform e apaga o cookie.

## Plano e bloqueio

Hoje o bloqueio é feito no cliente: `relatorios` exige plano `pro`, `clinica` ou `enterprise`; `relacionamento` (NPS) também; `sugestoes` exige qualquer plano pago. `PlanBlocker` cobre o app quando o plano está expirado, cancelado ou com pagamento falho. Tudo lido de `clinics.plan`, que mistura tier e status.

No alvo:

- Entitlements por tenant vêm do módulo `billing`, a partir de `tenants.plan_id` e `plan_status` ([dados](dados-e-tenancy.md#identity-configuração-e-políticas)), e chegam ao `web` em `GET /api/v1/me`.
- A `api` aplica o bloqueio: rota de recurso fora do plano responde 403 com código estável (`PLAN_FEATURE_LOCKED`, `PLAN_INACTIVE`).
- A UI só mostra: item de menu com cadeado, tela de upgrade e `PlanBlocker` portado. Esconder na UI não é controle de acesso.
- Quais telas entram e em que tier: [matriz de paridade](../02-requisitos/matriz-de-paridade.md).

## Cliente de API

- `packages/api-client`: tipos gerados por `openapi-typescript` a partir do `openapi.json` da `api` e cliente `openapi-fetch` ([backend](backend-e-modulos.md#openapi-e-cliente-typescript)).
- Hooks de TanStack Query por recurso em `apps/web/src/lib/api/`. Chave de query inclui o tenant.
- Erros tratados pelo `error.code` do envelope, nunca pelo texto.
- Mutação crítica (agendar, cancelar, enviar mensagem) gera `Idempotency-Key` no cliente e reaproveita em retry.

## Inbox em tempo real (SSE)

Substitui as assinaturas de `postgres_changes` do Supabase Realtime usadas hoje em conversas, agenda, CRM e dashboard.

- `GET /api/v1/stream` abre um `EventSource`. Eventos: `conversation.updated`, `message.created`, `message.status`, `opportunity.updated`, `appointment.updated`, sempre só com IDs.
- O cliente invalida a query correspondente do TanStack Query. O dado vem da API, com RBAC.
- Reconexão automática do `EventSource`; após reconectar, refetch da lista visível. Não há replay de eventos ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)); o servidor não usa `Last-Event-ID`.
- Uma conexão SSE por aba, compartilhada por todas as telas.

Envio otimista e âncora de novas mensagens (pendências da auditoria de UX) entram na reescrita da tela de conversas.

## Mídia no console

- Exibição: `GET /api/v1/media/{id}` responde com redirect para URL assinada do Cloud Storage, curta (hoje 1h no `wa-media`).
- Upload (imagem, PDF, áudio gravado): a `api` devolve URL assinada de upload; o navegador envia direto ao bucket; depois chama o envio da mensagem com o `media_object_id`.
- Gravação de voz continua em ogg/opus no navegador (`opus-recorder` hoje), para chegar como mensagem de voz no WhatsApp.

## Design system portado do Glow Hub

| Item | Origem | Alvo |
|---|---|---|
| Tokens de cor | `src/styles.css`: triplas HSL em `:root`, expostas por `@theme inline` | Mesmo arquivo de tokens, copiado para `styles/globals.css` |
| Paleta | Royal Blue `#112250`, Sapphire `#3C507D`, Quicksand `#E0C58F`, Swan Wing `#F5F0E9`, Shellstone `#D9CBC2` (glow-hub-docs `docs/05-ux/paleta.md`) | Igual, sempre via token |
| Raio | `--radius: 1rem` | Igual |
| Sidebar | Tokens `--sidebar-*` (navy escuro, acento dourado) | Igual |
| Sombras | `--shadow-sm/md/lg` | Igual |
| Fontes | Google Fonts por `<link>`: Cormorant Garamond (300-600, itálico) e DM Sans (300-700) | `next/font/google`: auto-hospedadas, sem requisição externa em runtime |
| Tipografia base | Corpo DM Sans peso 300; `h1-h3` Cormorant Garamond itálico 300 | Igual |
| Componentes | shadcn/ui + Radix | Portar os usados; regenerar pelo CLI do shadcn quando possível |
| Marca na UI | "Glow Hub" e logo | Só em UI e textos de produto; código usa `autosales` ([ADR-0005](../adr/0005-codinome-neutro.md)) |

Os tokens são a fonte única de cor. A marca fica isolada em um arquivo de tema, para que trocar marca não mexa em componente.

## Convenções que valem manter

Vindas de [operação e lições](../01-estado-atual/operacao-e-licoes.md) e da auditoria de UX do Glow Hub:

- `<html lang="pt-BR" translate="no">` e `<meta name="google" content="notranslate">` no layout raiz. O Google Tradutor reescreve o DOM e derruba o React.
- `min-w-0` em filhos de layouts flex com conteúdo largo. Sem isso a tela estoura na horizontal no celular.
- Cor sempre por token, nunca hex no componente. Lint de CSS barra hex fora do arquivo de tokens.
- Confirmação em ação destrutiva.
- Alvos de toque de no mínimo 40px; contraste de placeholder.
- Conversas espelham o WhatsApp: lista e conversa separadas no celular, composer acima do teclado, separadores de dia, status de entrega, troca para template fora da janela de 24h.
- Acessibilidade alvo WCAG 2.2 AA nas telas principais (NFR-13): navegação por teclado e estados anunciados.

## Área admin

Hoje é um projeto Lovable separado com dashboard, clínicas, pagamentos, calculadora, usuários, agentes, onboarding, conexões e ações. No alvo vira `/admin/*` no mesmo app, protegido por papel de plataforma.

| Seção | Função alvo |
|---|---|
| Clínicas | Lista de tenants, plano, cortesia, status de canal e agenda, kill switch por tenant |
| Onboarding | Checklist por clínica (empresa verificada, WABA, número, templates, agenda, persona publicada, teste) |
| Conexões | Conectar WhatsApp (manual hoje; Embedded Signup depois), estado do OAuth Google |
| Agentes | Versões de persona/policy por tenant, resultados de eval, canary, publicação e rollback |
| Usuários | Usuários e memberships, reenvio de convite, reset de MFA |
| Pagamentos | Assinaturas e faturas (leitura do Stripe) |
| Operação | Outbox `dead` com replay, `needs_reconciliation`, filas, saúde por tenant |
| Calculadora | Conforme matriz de paridade |

Operação da plataforma vê metadados. Conteúdo de conversa de um tenant só com concessão explícita, com motivo e prazo, registrada em auditoria ([segurança](seguranca-e-lgpd.md#rbac)).

## Widget de chat web

Previsto no PRD (P0, canal de teste antes do WhatsApp). Não existe hoje. No plano ficou para o M6 (EP-64), sob demanda; o teste do agente no P0 é o sandbox interno ([escopo e fases](../00-visao/escopo-e-fases.md)).

- Bundle separado do console (proposta: `apps/widget`, ver [monorepo](../04-infra/monorepo.md)), sem React do console nem dependência do Next.js.
- Script de embed servido como estático (Cloud Storage atrás do Load Balancer), versionado por caminho.
- Renderiza em Shadow DOM para não herdar nem vazar CSS do site da clínica.
- Fala com `POST /api/v1/widget/sessions` e `/api/v1/widget/messages` usando token de sessão assinado e vinculado ao tenant e à origem permitida. Respostas por SSE ou polling curto.
- Entra no mesmo pipeline do agente como canal `web_chat` em `channels`.
