# UX e interface

Interface do produto novo desenhada do zero: princípios, personas, arquitetura de informação, rotas, telas, fluxos críticos, padrões de estado, design system, acessibilidade e i18n.

Estado: **aceito** como base oficial em ACE-06 e ACE-07 (10/11/2026); o dono ajusta tela a tela no PROJ-0d e no PROJ-3a sem novo aceite formal. O desenho das telas do PROJ-4 em diante é fechado pelo milestone que as constrói, e tela marcada como proposta depende do aceite próprio dela ([roadmap, PROJ-0d](../05-planejamento/roadmap.md#proj-0d-design-do-produto)) (decidido em 25/11/2026). Base: [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md) e [ADR 0021](../adr/0021-sem-migracao-da-v0.md). O que cada tela precisa entregar vem do [Catálogo de features](../02-requisitos/catalogo-de-features.md) (IDs `F-*`). A v0 (Glow Hub) entra como referência de capacidade e fonte de lições, nunca como referência de tela, rota, menu, token ou componente.

Fronteiras com outros docs:

| Assunto | Dono |
|---|---|
| Stack, organização do código, auth, cliente de API, SSE, mídia, widget (técnico) | [Frontend](frontend.md) |
| O que é configurável, o que versiona e o que entra numa publicação | [Configurações](configuracoes.md) |
| Nomes de entidades e estados | [Modelo de dados](modelo-de-dados.md). Onde este doc cita um nome técnico, o do Modelo de dados prevalece |
| Permissões por papel | [Segurança e LGPD, RBAC](seguranca-e-lgpd.md#rbac) e [MFA](seguranca-e-lgpd.md#mfa) |
| Comportamento do agente, sandbox, evals e canary | [Agent runtime](agent-runtime.md) |

## Princípios de UX

| # | Princípio | Na prática |
|---|---|---|
| U1 | Tarefas da recepção primeiro | A tela inicial é uma fila do que precisa de ação humana agora. Indicadores ficam em Resultados |
| U2 | Mobile-first no atendimento | Hoje, Conversas e Agenda são desenhadas a partir de 360px e depois ampliadas. Configuração, Resultados e o admin da plataforma (`/admin/*`) são desktop-first e funcionam no celular (admin decidido em 25/11/2026) |
| U3 | Estado de verificação explícito | Agendamento mostra a fonte do estado: "Confirmado pelo calendário" só com verificação do provedor; antes disso, "Verificando na agenda"; divergência vira "Precisa de conferência". Nunca verde antes de confirmado (PRD invariante 1) |
| U4 | IA sempre identificável | Mensagem do agente, sugestão de resposta e texto de marketing gerado levam marca de IA. A persona não oferece opção abaixo do piso de declaração de IA (`when_asked`, DEC-15, decisão do Dono sujeita a aval jurídico, JUR-35). No widget, a identificação aparece quando a policy exige. A nota de voz do agente leva marca de IA e mostra o texto falado; na ligação, a primeira fala declara IA (proposta, DEC-57). |
| U5 | Dado defasado é marcado | Toda projeção e todo número externo mostram "Atualizado às HH:MM", a partir de `data_freshness_at` (PRD 5.4). O limite de defasagem é de cada projeção e vem da `api` junto com o dado (`stale_after_s`, ACE-07); a UI compara e marca. Sem origem é "Desconhecido", não zero (AT-17) |
| U6 | Um lugar para cada fato | Horário de funcionamento, disponibilidade e serviços são editados em um lugar só. O editor do agente linka para eles; não existe campo de texto livre para horário (lição L10) |
| U7 | Bloqueio com motivo | Toda ação negada diz por quê (papel, plano, janela de 24h, opt-out, consentimento) e o que fazer. O motivo vem do `error.code` da `api` |
| U8 | Efeito externo pede confirmação proporcional | Desfazer (toast) para ação reversível e local. Diálogo de confirmação para efeito no paciente, na agenda ou no gasto. Step-up de MFA nas ações listadas em [MFA](seguranca-e-lgpd.md#mfa): publicar configuração quando o [gate da seção](configuracoes/ciclo-de-vida.md) pede, marketing com gasto e toda troca de conexão (conectar, reconectar, desconectar, ligar o envio de conversões). Habilitar ligações num número e consentir o clone pedem step-up (proposta); no P3, consentir e criar o próprio avatar também (SYS-CNT-05, proposta). |
| U9 | Rascunho nunca fica esquecido | Configuração com mudanças não publicadas mostra uma barra persistente com idade do rascunho (lição L1) |
| U10 | Falha silenciosa é bug | Salvar mostra "Salvo" ou erro. Conexão quebrada e agente parado aparecem no topo, não só no admin (lições L7, L11, L16) |
| U11 | Simulação nunca toca dado real | Simulador e prévias usam adapters simulados e são rotulados "Simulação" (lição L19) |

## Personas e jobs

O papel técnico de cada persona está em [Visão, Para quem](../00-visao/visao-da-plataforma.md#para-quem).

| Persona | Papel | Onde usa | Jobs principais | Áreas |
|---|---|---|---|---|
| Recepção / atendente | `staff` | Celular e desktop, o dia todo, com interrupções | Responder quem o agente passou para a equipe. Confirmar a agenda de amanhã. Resolver agendamento que não verificou. Agendar ou remarcar a pedido de alguém no balcão ou telefone. Registrar comparecimento | Hoje, Conversas, Agenda, Contatos, Funil |
| Dono da clínica | `owner` | Desktop para configurar, celular para acompanhar | Ligar o agente e mantê-lo dizendo o certo. Saber quantos leads viraram consulta e de onde vieram. Controlar equipe, plano e conexões. Aprovar campanha e verba (P1) | Tudo; foco em Agente, Resultados, Configurações, Marketing |
| Profissional | `staff` ou `read_only` com vínculo a profissional, sem papel próprio (DEC-08, 10/11/2026) | Celular, entre atendimentos | Ver quem vem hoje, a que horas e por qual serviço. Ler o resumo da conversa antes da avaliação. Marcar compareceu ou faltou, se tiver `staff` | Agenda (filtro "Minha agenda"), Contatos |
| Operador da plataforma | `platform_support_scoped` e papéis de plataforma | Desktop; celular para o urgente (pausar o agente de uma clínica, passo 1 do runbook R4; ver a saúde operacional) | Colocar uma clínica no ar (onboarding assistido, conexões). Achar clínica com agente silencioso, conexão quebrada ou fila presa. Atender suporte com acesso escopado | Admin |

"Minha agenda" usa o vínculo usuário-profissional (`professionals.user_id`, [Modelo de dados](modelo-de-dados.md)). Sem esse vínculo, o profissional filtra a agenda por nome.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [Arquitetura de informação](ux-e-interface/arquitetura-de-informacao.md) | Áreas do console, navegação por tamanho de tela, cadeado por entitlement, estado do agente na barra superior e visibilidade por papel |
| [Mapa de rotas](ux-e-interface/mapa-de-rotas.md) | Rotas por área (pública, ativação, console, admin, widget), com tela, features e fase |
| [Inventário de telas](ux-e-interface/inventario-de-telas.md) | O que cada tela mostra e faz (Operar, Gerir, Configurações e conta, Admin) e onde cada configuração é editada |
| [Vocabulário de estados](ux-e-interface/vocabulario-de-estados.md) | Rótulos de UI para estados de agendamento, conversa, mensagem, configuração, conexões e campanhas |
| [Fluxos críticos](ux-e-interface/fluxos-criticos.md) | Fluxos passo a passo: cadastro até o Simulador, handoff, agendar e remarcar, publicar configuração, campanha, clone de voz, conteúdo, edição de vídeo; formato e critério do teste dos protótipos com as clínicas |
| [Padrões de estado](ux-e-interface/padroes-de-estado.md) | Carregando, vazio, erro, defasado, sem permissão, fora do plano, conta em ativação ou inativa, simulação, offline |
| [Design system](ux-e-interface/design-system.md) | Identidade visual (marca em aberto), fundações (tokens, tipografia, cor, tabela de pares de contraste) e base técnica, com a ficha de cada componente |
| [Acessibilidade e i18n](ux-e-interface/acessibilidade-e-i18n.md) | Critérios WCAG 2.2 AA e testes; i18n, formatos e glossário de interface |

## Lições da v0 aplicadas

| Lição | Origem | Onde no desenho |
|---|---|---|
| Correção esquecida em rascunho | L1 | U9, `DraftBar`, fluxo 4 |
| OAuth da agenda expirou sem aviso | L7 | Estado do agente na barra superior, item em Hoje, Conexões |
| Horários em três lugares | L10 | U6: funcionamento só na Unidade, grade e janela do agente só em Disponibilidade |
| Tela salvava nada sem avisar | L11 | U10, "Salvo" por seção |
| Status de template parado | L12 | Hora da sincronização em Templates |
| Loop com robô invisível no painel | L14 | Estado "Aguardando equipe: possível robô" |
| Agente silencioso por dois dias | L16 | Estado do agente no topo; Saúde operacional no admin |
| Teste gravava na agenda real | L19 | U11, faixa de Simulação |
| WABA criada antes da verificação do negócio ficou 6 semanas pendente | L20 | `/setup/whatsapp` e checklist com a verificação do negócio como pré-requisito bloqueante e a ordem das etapas |
| Pendências da auditoria de UX da v0: agendar sem sair da conversa, âncora de novas mensagens, envio otimista | glow-hub-docs `docs/05-ux/auditoria-e-roadmap.md` | Painel do contato, fluxo 2 passo 9, estado "Enviando" |
| Conversas no modelo mental do WhatsApp (lista e conversa separadas no celular, separador de dia, status de entrega, composer acima do teclado) | Idem | Conversa, mantido como requisito de comportamento, com tela nova |

Fontes das lições: [Operação e lições](../01-estado-atual/operacao-e-licoes.md).

## Em aberto

Status consolidado em [Pendências](../pendencias/README.md).

| Tema | Decisão pendente |
|---|---|
| Marca (DEC-03) | Nome, logotipo, cor, tipografia e tom de voz do produto novo (dono). Prazo: início do piloto em staging (PROJ-3b). Até lá, tema neutro provisório |
| Voz e ligações (DEC-55, DEC-57) | Fase da voz e das ligações (DEC-55); declaração de IA na voz (DEC-57) (dono) |
| Estúdio de conteúdo (DEC-62, DEC-66) | Fase e escopo do P3 e autonomia do estrategista (dono). Telas acima são proposta (ACE-29) |
| Edição de vídeo (DEC-70) | Origem da trilha sonora (dono); parecer de direitos autorais no JUR-33. Editor de vídeo é proposta (ADR 0032, ACE-32) |
| Precificação (DEC-67) | Fase e plano da tela `/finance/pricing` (dono). Tela é proposta (ACE-30) |
| DRE gerencial (DEC-68) | Fase e plano da tela `/finance/income-statement` (dono). Tela é proposta (ACE-31), e o nome na tela ("DRE gerencial" ou "Resultado do mês") fecha no ACE-31 |

Itens resolvidos: arquivos de resolvidas de [Pendências](../pendencias/README.md) (`pendencias/resolvidas/`).
