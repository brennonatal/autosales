---
id: MS-30
kind: milestone
title: Console Next.js base
status: planned
project: PROJ-3a
initiative: INI-2
depends_on:
  - MS-03
  - MS-04
  - MS-08  # telefone do perfil cifrado (pii-fields)
  - MS-92  # navegação
  - MS-93  # fundações e componentes base
blocked_by: []
resolves:
  - VAL-11  # ferramentas de frontend escolhidas neste milestone
---

# MS-30 Console Next.js base

Milestone do projeto [PROJ-3a Console novo](README.md), iniciativa [P0 técnico](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | F-BAS-01, F-EQP-01, F-EQP-02 |
| Requisitos | NFR-13 |

## Objetivo

Quando o MS-30 termina, uma pessoa da clínica entra no console novo, vê a navegação da sua área e edita o próprio perfil, em celular e desktop, sobre o design system novo já em código. É a base do app `web` que os outros milestones do PROJ-3a usam: login e guarda de sessão, shell com navegação, componentes, cliente de API e convenções de acessibilidade. Vem primeiro no projeto porque MS-31, MS-32 e MS-33 dependem dele, e só começa depois do deploy (MS-03), do login no backend (MS-04), do desenho da navegação (MS-92) e das fundações e componentes base do design system (MS-93).

O app é escrito do zero ([ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md)): não porta tokens, telas, menu, rotas nem componentes da v0. O desenho vem de [UX e interface](../../../../03-arquitetura/ux-e-interface.md) e a parte técnica de [frontend.md](../../../../03-arquitetura/frontend.md) ([ADR-0004](../../../../adr/0004-frontend-nextjs.md)).

## Entregas

- App `web` em Next.js com App Router e TypeScript, organizado em route groups por área (`(public)`, `(setup)`, `(console)`, `admin`), sobre o esqueleto criado no [MS-01](../../1-fundacao/proj-0-foundation/ms-01-monorepo.md). Stack e organização em [frontend.md](../../../../03-arquitetura/frontend.md#stack). Toda mutação passa pela `api`; o `web` não guarda segredo de negócio nem acessa o banco.
- Login com Identity Platform (F-EQP-01, em [Equipe e acesso](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md#equipe-e-acesso-eqp)): telas de entrar, pedir redefinição de senha, ação de e-mail e segundo fator (`/login`, `/forgot-password`, `/auth/action`, `/mfa`, na [área pública](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#área-pública)). O navegador troca o ID token pelo cookie de sessão na `api`, o proxy do Next.js só checa a presença do cookie e redireciona para `/login`, e o logout revoga a sessão. Fluxo em [Auth com Identity Platform](../../../../03-arquitetura/frontend.md#auth-com-identity-platform) ([ADR-0009](../../../../adr/0009-identity-platform.md)); o mecanismo no backend é do [MS-04](../../1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md). A tela `/mfa` cadastra ou verifica o segundo fator de qualquer papel de que a `api` o exija: `owner`, `staff` e papéis de plataforma (DEC-72, decidido em 25/11/2026) ([segurança, MFA](../../../../03-arquitetura/seguranca-e-lgpd.md#mfa)). O fluxo é o mesmo para todo papel, porque a regra de qual papel exige fica na `api` (atribuído na revisão de 24/11/2026).
- Meu perfil (F-EQP-02): tela `/account`, para editar nome e telefone, trocar a senha e gerenciar o MFA ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)). O telefone é gravado cifrado em [`users.phone_ciphertext`](../../../../03-arquitetura/modelo-de-dados/identity-e-tenancy.md#users-global), com a cifra de campo do [MS-08](../../1-fundacao/proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md) (atribuído na revisão de 24/11/2026). O gerenciamento do MFA é a parte de F-EQP-01 nesta tela, e atende aos dois casos de [segurança, MFA](../../../../03-arquitetura/seguranca-e-lgpd.md#mfa): obrigatório (`owner` e `staff`) e opcional (`read_only`, que cadastra o segundo fator por aqui se quiser; DEC-72 e DEC-78, decididas em 25/11/2026) (atribuído na revisão de 24/11/2026).
- Shell e navegação novos: barra lateral no desktop, recolhida no tablet e barra inferior no celular, com a barra superior: estrutura, clínica ativa, menu do usuário e busca global (`Ctrl/⌘ K`) só sobre as telas de configuração e as áreas do menu, sem chamada à `api` (decidido em 25/11/2026), item sem permissão fora do menu e item fora do plano com cadeado. Regras em [Navegação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação) e [Visibilidade por papel](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#visibilidade-por-papel). Membership, papel e entitlements vêm de `GET /api/v1/me`; quem aplica permissão e plano é a `api`. No P0 há uma clínica por usuário, com o tenant vindo da sessão (DEC-09, 10/11/2026); o seletor de clínica só aparece quando houver mais de uma. As telas de cada área entram nos milestones seguintes.
- Design system em código, a partir da especificação do [MS-93](../../1-fundacao/proj-0d-design-do-produto/ms-93-design-system-e-identidade-visual.md): tokens em CSS (`tokens.css`) com o tema neutro provisório em arquivo de tema trocável (`theme.css`), primitivas Radix via shadcn/ui geradas do zero e os componentes base. Detalhe em [Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações) e [Base técnica](../../../../03-arquitetura/ux-e-interface/design-system.md#base-técnica). A implementação em código do design system é esforço deste milestone ([premissas do roadmap](../../../roadmap.md#premissas-do-plano)).
- Padrões de estado comuns a todas as telas (carregando, vazio, erro pelo `error.code`, sem permissão, fora do plano, offline), conforme [Padrões de estado](../../../../03-arquitetura/ux-e-interface/padroes-de-estado.md).
- Cliente de API do app: o `web` fala com a `api` só pelo cliente TypeScript gerado do OpenAPI, em `packages/api-client` (pacote criado no [MS-01](../../1-fundacao/proj-0-foundation/ms-01-monorepo.md)). Aqui entram os hooks de TanStack Query por recurso, a chave de query com o tenant, o `Idempotency-Key` em mutação crítica e o cabeçalho `X-Requested-With` em toda mutação, contra CSRF. Detalhe em [Cliente de API](../../../../03-arquitetura/frontend.md#cliente-de-api), [Auth com Identity Platform](../../../../03-arquitetura/frontend.md#auth-com-identity-platform) e [OpenAPI e cliente TypeScript](../../../../03-arquitetura/backend-e-modulos.md#openapi-e-cliente-typescript).
- Console acessível (F-BAS-01, em [Base do console](../../../../02-requisitos/catalogo-de-features/plataforma-e-console.md#base-do-console-bas); NFR-13, em [requisitos não funcionais](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)): as [convenções](../../../../03-arquitetura/frontend.md#convenções) do app valem desde a base. Layout raiz com `lang="pt-BR"` e `translate="no"`, para a tradução automática do navegador não quebrar a página; cor só por token, com lint de cor literal e script de contraste no CI; fontes auto-hospedadas; axe nos testes de ponta a ponta das telas principais. Critérios em [Acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade). O lint de cor literal, o script de contraste e os testes com axe são criados aqui e ligados ao pipeline do [MS-03](../../1-fundacao/proj-0-foundation/ms-03-ci-cd.md), que não os traz (fronteira fixada na revisão de 24/11/2026).
- Textos de interface em catálogo de mensagens ICU desde o primeiro commit, só em pt-BR ([i18n e textos](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#i18n-e-textos)).
- Ferramentas de frontend escolhidas (VAL-11, em [validações](../../../../pendencias/validacoes.md)): biblioteca do catálogo de mensagens (proposta: `next-intl`), documentação viva dos componentes (proposta: Storybook ou página interna `/_ui`, só em local e staging), biblioteca de gravação ogg/opus e admin no mesmo host, em `/admin`. Entram também a ferramenta dos testes de ponta a ponta com axe e o ponto do pipeline em que eles rodam (acrescentado à VAL-11 na revisão de 24/11/2026).

## Pronto quando

Detalha a parte deste milestone no critério de pronto do [roadmap, PROJ-3a](../../../roadmap.md#proj-3-console-novo--piloto), que prevalece em divergência. O critério do projeto pede toda feature P0 técnico funcionando no console novo, em desktop e celular; aqui entram F-EQP-01, F-EQP-02 e F-BAS-01.

- Em staging, uma pessoa entra com e-mail e senha, passa pelo segundo fator quando o papel exige, redefine a senha por e-mail e sai. Sem cookie de sessão, toda rota do console redireciona para `/login`.
- Na tela Meu perfil, a pessoa edita nome e telefone e troca a senha. Uma pessoa com MFA opcional (`read_only`) cadastra o segundo fator a partir de Meu perfil e, no login seguinte, passa por `/mfa` (atribuído na revisão de 24/11/2026).
- O shell mostra a navegação nos três tamanhos de tela de [Navegação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação), e o menu segue o papel da membership.
- O login, o shell e Meu perfil são usados só pelo teclado, com foco visível (NFR-13). O login, que está na lista de telas principais de [Acessibilidade](../../../../03-arquitetura/ux-e-interface/acessibilidade-e-i18n.md#acessibilidade), passa no axe dos testes de ponta a ponta. A checagem manual com teclado e leitor de tela, prevista no mesmo doc, foi feita nas telas deste milestone. O script de contraste dos pares de token passa no CI. O lint barra no CI cor literal fora de `styles/tokens.css` ([convenções](../../../../03-arquitetura/frontend.md#convenções)).
- Com a tradução automática do navegador ligada, a página não quebra (F-BAS-01).
- O app chama a `api` só pelo cliente gerado do `openapi.json`, sem cliente escrito à mão.
- Nenhum token, tela, menu, rota ou componente vem da v0.
- VAL-11 respondida por este milestone (campo `resolves`), com as ferramentas escolhidas registradas ([pendências](../../../../pendencias/README.md)).

## Fora do escopo

- Mecanismo de login, sessão, MFA, RBAC e convites no backend, com a regra de qual papel exige segundo fator (obrigatório para `staff`, [ADR 0034](../../../../adr/0034-mfa-obrigatorio-para-staff.md)): [MS-04](../../1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md). Cadastro do segundo fator pela equipe da clínica piloto antes do go-live: [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md). Reset de MFA pela operação: MS-04 (mecanismo) e [MS-33](ms-33-admin-da-plataforma-e-estado-do-tenant.md) (ação na área admin).
- Especificação do design system (fundações, tema neutro, tema da marca, componentes base e de domínio): [MS-93](../../1-fundacao/proj-0d-design-do-produto/ms-93-design-system-e-identidade-visual.md). Aplicar o tema da marca no `theme.css`: [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md) (atribuído na revisão de 24/11/2026); aqui o arquivo nasce com o tema neutro e trocável. Desenho da navegação, das telas e dos estados: [MS-92](../../1-fundacao/proj-0d-design-do-produto/ms-92-produto-e-ux.md). Tema escuro: depois da marca (DEC-39, 10/11/2026), no [PROJ-6](../../6-p2/proj-6-otimizacao-e-integracoes/README.md), sob demanda e sem milestone próprio (atribuído na revisão de 24/11/2026). Aqui o `theme.css` só tem o tema claro.
- Esqueleto do `apps/web` com Dockerfile e pacote `packages/api-client` com o gerador: [MS-01](../../1-fundacao/proj-0-foundation/ms-01-monorepo.md). Pipeline de build e deploy do `web` e o check de PR que falha quando o cliente OpenAPI está desatualizado: [MS-03](../../1-fundacao/proj-0-foundation/ms-03-ci-cd.md). Os checks de acessibilidade (lint de cor literal, script de contraste e axe) não vêm de lá: são criados aqui.
- Conversas, realtime por SSE, notificações do navegador (F-BAS-02), exibição, upload e gravação de mídia na conversa: [MS-31](ms-31-inbox-com-realtime.md). O armazenamento da mídia, o endpoint `GET /api/v1/media/{id}`, a URL assinada de upload e o cache da URL de mídia (ACE-43 item j) são do [MS-11](../proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) (atribuído na revisão de 24/11/2026).
- Itens da barra superior que dependem do backend: estado do agente e da conexão, aviso de tempo real, notificações e busca de conversas no [MS-31](ms-31-inbox-com-realtime.md); busca de contato e de agendamento no [MS-32](ms-32-telas-das-features-p0-tecnico.md) ([Navegação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação); decidido em 25/11/2026).
- Telas das demais features P0 técnico, entre elas equipe, convites e papéis (F-EQP-03, F-EQP-04), com a tela de aceitar convite em `/invite/[token]`: [MS-32](ms-32-telas-das-features-p0-tecnico.md).
- Área admin da plataforma, checklist e etapas de ativação (`/setup` e `/setup/*`; aqui nasce só o route group `(setup)`), estado do tenant e bloqueio de conta em ativação ou inativa (F-COB-01): [MS-33](ms-33-admin-da-plataforma-e-estado-do-tenant.md) (atribuído na revisão de 24/11/2026).
- Direitos por plano (F-COB-03), que decidem na `api` quais itens do menu levam cadeado: [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md), no P0 lançamento (DEC-46, 10/11/2026). Aqui o shell só mostra o que `GET /api/v1/me` devolve. A leitura de entitlements no backend vem do [MS-10](../proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md) (atribuído na revisão de 24/11/2026).
- Cadastro self-service (`/signup`, F-ONB-01): P0 lançamento. Antes disso a operação cria a clínica.
- Widget de chat web: PROJ-6 (MS-64), sob demanda.
- Tratamento da `Idempotency-Key` no backend (tabela `idempotency_keys` e 409 `IDEMPOTENCY_CONFLICT`): [MS-06](../../1-fundacao/proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md) (atribuído na revisão de 24/11/2026). Aqui o cliente só gera a chave e a reaproveita no retry.
