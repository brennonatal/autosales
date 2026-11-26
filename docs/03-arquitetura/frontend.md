# Frontend

Doc técnico do app `web` em Next.js: console da clínica, ativação e área admin da plataforma. Decisão em [ADR-0004](../adr/0004-frontend-nextjs.md).

O app é escrito do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Nada da v0 é portado: telas, rotas, menu, tokens e componentes. Arquitetura de informação, mapa de rotas, telas, fluxos, padrões de estado e design system estão em [UX e interface](ux-e-interface.md). Features em [Catálogo de features](../02-requisitos/catalogo-de-features.md).

## Stack

| Item | Escolha |
|---|---|
| Framework | Next.js 16 (App Router), TypeScript. Versão exata no lockfile |
| Build | `output: "standalone"`, imagem no Cloud Run (serviço `web`) |
| Estilo | Tailwind v4 com tokens em CSS; primitivas Radix via shadcn/ui gerado no repositório ([design system](ux-e-interface/design-system.md)) |
| Dados no cliente | TanStack Query sobre cliente gerado do OpenAPI |
| Formulários | react-hook-form + zod |
| Textos | Catálogo de mensagens ICU (proposta: `next-intl`), ver [i18n](ux-e-interface/acessibilidade-e-i18n.md#i18n-e-textos) |
| Gráficos | recharts |
| Animação | Transições CSS; biblioteca só se um caso exigir |
| Datas | `Intl` e date-fns |
| Gerenciador | pnpm workspaces |

## Organização

Rotas e slugs em [UX e interface, mapa de rotas](ux-e-interface/mapa-de-rotas.md). Cada área é um route group:

```text
apps/web/src/
  app/
    (public)/       # login, signup, forgot-password, auth/action, invite, mfa
    (setup)/        # ativação: /setup/*
    (console)/      # layout com navegação e guarda de sessão
                    # today, inbox, calendar, pipeline, contacts,
                    # insights, marketing, agent, settings, account, feedback
    admin/          # layout com guarda de papel de plataforma
  components/
    ui/             # primitivas geradas pelo shadcn/ui, ajustadas aos tokens
    domain/         # StatusBadge, FreshnessStamp, SlotPicker, DraftBar...
  lib/              # api (cliente gerado), auth, sse, i18n
  styles/
    tokens.css      # primitivos e semânticos; único lugar com cor literal
    theme.css       # marca (trocável sem mexer em componente)
```

- Telas do console são majoritariamente client components (dados atrás de login, sem SEO). Server components cuidam de layout, guarda de sessão e primeira carga quando valer a pena.
- Server Actions não são usadas para regra de negócio: toda mutação passa pela `api`, onde ficam RBAC, idempotência e auditoria.
- `web` não guarda segredo de negócio nem acessa o banco.
- Cadastro (`/signup`) chama `POST /api/v1/tenants`. Estados da conta no [Modelo de dados](modelo-de-dados.md).

## Auth com Identity Platform

Decisão em [ADR-0009](../adr/0009-identity-platform.md) e, para o MFA de `staff`, em [ADR-0034](../adr/0034-mfa-obrigatorio-para-staff.md).

```mermaid
sequenceDiagram
  participant B as Navegador
  participant IDP as Identity Platform
  participant API as api
  B->>IDP: login e-mail/senha (+ MFA se owner, staff ou papel de plataforma)
  IDP-->>B: ID token
  B->>API: POST /api/v1/auth/session (ID token)
  API->>IDP: verifica token, cria session cookie
  API-->>B: Set-Cookie __session (HttpOnly, Secure, SameSite=Lax)
  B->>API: chamadas /api/v1/* e SSE com cookie
```

- O navegador sempre fala com uma origem só. Em prod, o Load Balancer manda `app.<domínio>/api/*` para a `api`, sem reescrever caminho, e o resto para o `web` ([gcp-topologia](../04-infra/gcp-topologia.md)). Sem CORS e com cookie HttpOnly, que o `EventSource` envia sem cabeçalho extra. A única exceção é o [widget de chat web](#widget-de-chat-web) (P2, proposta).
- Staging tem o mesmo Load Balancer, com host próprio (`app-staging.<domínio>`), e as URLs `run.app` não aceitam tráfego direto ([gcp-topologia](../04-infra/gcp-topologia.md#cloud-run-serviços)). Em local, o `next.config` reescreve `/api/:path*` para `${API_ORIGIN}/api/:path*` (`api` local). A `api` monta as rotas em `/api/v1` nos três ambientes ([backend](backend-e-modulos.md#entrypoints)), então o caminho é o mesmo em todo lugar.
- SSR: o `web` chama a `api` por `API_ORIGIN`, repassando o cookie. Em prod, `API_ORIGIN` é o domínio público do Load Balancer (`https://app.<domínio>`), porque a `api` tem ingress `internal-and-cloud-load-balancing` e o `web` tem egress `private-ranges-only`: a URL `run.app` seria recusada. Em staging, `https://app-staging.<domínio>`; em local, `localhost`. Por isso o SSR passa pelo Cloud Armor; o rate limit é por cookie de sessão, não por IP, para que o SSR de todas as clínicas não divida um limite só (proposta, ACE-43, [gcp-topologia](../04-infra/gcp-topologia.md#load-balancer-e-cloud-armor)).
- O login por senha não passa pelo Load Balancer: as proteções contra tentativa em massa ficam no Identity Platform ([gcp-topologia](../04-infra/gcp-topologia.md#identity-platform), proposta, ACE-43).
- O proxy do Next.js (`proxy.ts`, antigo middleware) só checa presença do cookie e redireciona para `/login`. Quem valida a sessão é a `api`.
- Mutação exige cabeçalho `X-Requested-With` além do cookie `SameSite=Lax` (proteção contra CSRF).
- Membership ativa, papel e entitlements do plano vêm de `GET /api/v1/me`. O seletor de clínica fica pronto para usuário com mais de um tenant, mas o P0 tem uma clínica por usuário, com o tenant vindo da sessão (DEC-09, 10/11/2026).
- Logout revoga os refresh tokens no Identity Platform e apaga o cookie.

## Plano e bloqueio

Lição da v0: o bloqueio por plano era feito no cliente, lendo um campo que misturava tier e status ([funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md)).

No alvo:

- Entitlements por tenant vêm do módulo `billing` (plano e estado da conta separados, nomes no [Modelo de dados](modelo-de-dados.md)) e chegam ao `web` em `GET /api/v1/me`.
- A `api` aplica o bloqueio: rota de recurso fora do plano responde 403 com código estável (`PLAN_FEATURE_LOCKED`, `PLAN_INACTIVE`).
- A UI só mostra o estado: item de menu com cadeado, tela de upgrade e bloqueio de conta inativa ([padrões de estado](ux-e-interface/padroes-de-estado.md)). Esconder na UI não é controle de acesso.
- Chaves de entitlement em [Configurações, entitlements por plano](configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano) (F-COB-03 no [catálogo](../02-requisitos/catalogo-de-features.md)); que área cada chave tranca em [UX, navegação](ux-e-interface/arquitetura-de-informacao.md#navegação). Valores por plano em aberto (F-COB-02).
- Estados da conta e rotas liberadas em cada um: [padrões de estado](ux-e-interface/padroes-de-estado.md).

Com voz (proposta), `GET /api/v1/me` também expõe `module.voice`, `module.voice_clone` e `module.voice_calls`.

## Cliente de API

- `packages/api-client`: tipos gerados por `openapi-typescript` a partir do `openapi.json` da `api` e cliente `openapi-fetch` ([backend](backend-e-modulos.md#openapi-e-cliente-typescript)).
- Hooks de TanStack Query por recurso em `apps/web/src/lib/api/`. Chave de query inclui o tenant.
- Erros tratados pelo `error.code` do envelope, nunca pelo texto.
- Mutação crítica (agendar, cancelar, enviar mensagem) gera `Idempotency-Key` no cliente e reaproveita em retry.

## Inbox em tempo real (SSE)

Atualização em tempo real de Hoje, Conversas, Agenda, Funil, barra superior e barra de rascunho.

- `GET /api/v1/stream` abre um `EventSource`. Eventos, sempre só com IDs (nomes de entidade finais no [Modelo de dados](modelo-de-dados.md)):

| Evento | Quem consome |
|---|---|
| `conversation.updated`, `message.created`, `message.status` (na proposta do ACE-37, o status de entrega não emite aviso por mensagem e vira `conversation.updated` agrupado por conversa; [Realtime](dados-e-tenancy.md#realtime)) | Conversas, contadores |
| `opportunity.updated` | Funil, painel do contato |
| `appointment.updated` | Agenda, Agendamento, Hoje |
| `work_item.created`, `work_item.updated` | Fila e contador de Hoje |
| `notification.created` | Notificação do navegador (F-BAS-02): aviso com `channel = browser` gravado em `notification_deliveries` pelo `messaging_automation`. Só a sessão do destinatário (`recipient_user_id`) a exibe ([notificações da equipe](configuracoes/catalogo-canais-e-automacoes.md#notificações-da-equipe-notifications); decidido em 25/11/2026) |
| `connection.updated` | Barra superior ("Agenda desconectada", "Agente sem WhatsApp"), Conexões |
| `agent_status.updated` | Barra superior (kill switch, pausa por canal; voz e ligações pausadas, proposta), Agente |
| `config_draft.updated`, `config_deployment.updated` | Barra de rascunho, Agente (publicação, canary, rollback) |
| `message_template.updated` | Templates (status sincronizado da Meta) |
| `campaign.updated` (P1) | Campanha |
| `call.updated` (proposta, P1) | Conversa, Hoje |
| `voice_clone.updated` (proposta, P1) | Voz do agente |

- Métricas de Resultados e Uso não usam SSE: refetch ao abrir a tela e ao voltar o foco da aba.
- O cliente invalida a query correspondente do TanStack Query. O dado vem da API, com RBAC. As invalidações são agrupadas por query key numa janela de 500 ms, e `message.status` invalida só a conversa aberta, não a lista nem os contadores, para uma rajada de status de lembretes ou campanha não virar um refetch por evento em cada aba (revisão de infraestrutura de 12/11/2026, aceito em 25/11/2026, ACE-40).
- Reconexão automática do `EventSource`; após reconectar, refetch da lista visível. Não há replay de eventos ([ADR-0010](../adr/0010-realtime-sse-listen-notify.md)); o servidor não usa `Last-Event-ID`.
- Evento `resync`: a instância recriou a conexão `LISTEN` e pode ter perdido avisos ([Dados e tenancy](dados-e-tenancy.md#realtime)). O cliente faz o mesmo refetch da reconexão. Aceito em 25/11/2026 (ACE-40), assim como os dois itens abaixo.
- O servidor manda um comentário SSE (`: ping`) a cada 20 s e `retry:` no início do stream. O ping mantém proxies e o load balancer sem cortar a conexão ociosa. O `retry:` tem valor aleatório (1 a 30 s), e o servidor encerra cada stream num tempo aleatório entre 45 e 55 min, antes do timeout de 3600 s, para os clientes de uma instância que cai ou é reciclada não reconectarem e refazerem as consultas todos juntos.
- Mutação pendente (202) não depende só do SSE: enquanto o objeto está pendente, o cliente consulta o recurso a cada 5 s, passa a 30 s depois de 1 min e para quando o estado muda. Assim o cartão "Verificando na agenda" não fica parado se um aviso se perder.
- Uma conexão SSE por aba, compartilhada por todas as telas. A `api` aceita até 5 streams por sessão em cada instância; o sexto fecha o mais antigo, para uma clínica com muitas abas não ocupar os slots que as outras dividem ([topologia](../04-infra/gcp-topologia.md#cloud-run-serviços)). Aceito em 25/11/2026 (ACE-34, item 7); teto por clínica só se a ocupação medida no VAL-38 mostrar uma clínica dominando.

Envio otimista e âncora de novas mensagens: [fluxo de atendimento](ux-e-interface/fluxos-criticos.md#2-atendimento-com-handoff-e-devolução-ao-agente).

## Mídia no console

- Exibição: `GET /api/v1/media/{id}` responde com redirect para URL assinada do Cloud Storage, curta (1 h, ACE-18, 10/11/2026; o bastante para uma sessão de atendimento e curta o suficiente para limitar o dano de um link vazado; o console pede uma nova ao expirar). O redirect vai com `Cache-Control: private, max-age=1800`, e a `api` reaproveita a mesma URL por objeto nesse período, para o navegador não baixar de novo a mídia a cada refetch do SSE (proposta, ACE-43; [assinatura](../04-infra/gcp-topologia.md#cloud-storage)).
- Upload (imagem, PDF, áudio gravado): a `api` devolve URL assinada de upload e um `upload_id`; o navegador envia direto ao bucket (CORS só da origem do console, [Cloud Storage](../04-infra/gcp-topologia.md#cloud-storage)); depois chama o envio da mensagem com o `upload_id`. A `api` confere o objeto, calcula o `sha256` e valida tipo e tamanho antes da transação, e cria o `media_objects` na transação da mensagem. Upload não enviado é apagado pelo lifecycle em 1 dia (decidido em 25/11/2026).
- Gravação de voz em ogg/opus no navegador, para chegar como mensagem de voz no WhatsApp. Biblioteca a escolher no MS-30 (a v0 usa `opus-recorder`).
- Nota de voz do agente (proposta): player pelo mesmo `GET /api/v1/media/{id}`, com o texto falado ao lado.
- Clone (P1, proposta): a mesma biblioteca de gravação grava a frase de consentimento e as amostras; o upload vai por URL assinada de escrita para os prefixos `consent/` e `samples/` do bucket `autosales-{env}-voice` ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10).

## Convenções

Regras técnicas vindas de [operação e lições](../01-estado-atual/operacao-e-licoes.md) (L15):

- `<html lang="pt-BR" translate="no">` e `<meta name="google" content="notranslate">` no layout raiz. O Google Tradutor reescreve o DOM e derruba o React.
- `min-w-0` em filhos de layouts flex com conteúdo largo. Sem isso a tela estoura na horizontal no celular.
- Cor sempre por token. Lint de CSS barra cor literal fora de `styles/tokens.css`; um script no CI verifica o contraste dos pares de token ([fundações](ux-e-interface/design-system.md#fundações)).
- Fontes por `next/font`, auto-hospedadas, sem requisição externa em runtime.
- axe nos testes de ponta a ponta das telas principais ([acessibilidade](ux-e-interface/acessibilidade-e-i18n.md#acessibilidade)).

## Área admin

`/admin/*` no mesmo app, protegido por papel de plataforma. Telas e rotas em [UX e interface, admin](ux-e-interface/mapa-de-rotas.md#admin-da-plataforma).

Operação da plataforma vê metadados. Conteúdo de conversa de um tenant só com concessão explícita, com motivo e prazo, registrada em auditoria ([segurança](seguranca-e-lgpd.md#rbac)). Com concessão, o operador usa as rotas do console em modo suporte; a `api` aplica o escopo ([dados e tenancy](dados-e-tenancy.md#acesso-de-plataforma)).

## Widget de chat web

Previsto no PRD v1.0 (P0, canal de teste antes do WhatsApp). Não existe hoje. No plano ficou para o PROJ-6 (MS-64), sob demanda; o teste do agente no P0 é o sandbox interno ([escopo e fases](../00-visao/escopo-e-fases.md)).

- Bundle separado do console (proposta: `apps/widget`, ver [monorepo](../04-infra/monorepo.md)), sem React do console nem dependência do Next.js.
- Script de embed servido como estático (bucket `autosales-{env}-widget` atrás do Load Balancer, em host próprio, a única exceção à regra de bucket privado; [gcp-topologia](../04-infra/gcp-topologia.md#cloud-storage), proposta), versionado por caminho.
- Renderiza em Shadow DOM para não herdar nem vazar CSS do site da clínica.
- Fala com `POST /api/v1/widget/sessions` e `/api/v1/widget/messages` usando token de sessão assinado e vinculado ao tenant e à origem permitida. Essas rotas são as únicas da `api` com CORS, limitado às origens permitidas do tenant ([gcp-topologia](../04-infra/gcp-topologia.md#load-balancer-e-cloud-armor)). Respostas por SSE ou polling curto.
- Entra no mesmo pipeline do agente como canal `web_chat` em `channels`.
