# UX e interface

Interface do produto novo desenhada do zero: princípios, personas, arquitetura de informação, rotas, telas, fluxos críticos, padrões de estado, design system, acessibilidade e i18n.

Estado: **aceito** como base oficial em ACE-06 e ACE-07 (10/11/2026); o dono ajusta tela a tela no M0d e no M3a sem novo aceite formal. Base: [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md) e [ADR 0021](../adr/0021-sem-migracao-da-v0.md). O que cada tela precisa entregar vem do [Catálogo de features](../02-requisitos/catalogo-de-features.md) (IDs `F-*`). A v0 (Glow Hub) entra como referência de capacidade e fonte de lições, nunca como referência de tela, rota, menu, token ou componente.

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
| U2 | Mobile-first no atendimento | Hoje, Conversas e Agenda são desenhadas a partir de 360px e depois ampliadas. Configuração e Resultados são desktop-first e funcionam no celular |
| U3 | Estado de verificação explícito | Agendamento mostra a fonte do estado: "Confirmado pelo calendário" só com verificação do provedor; antes disso, "Verificando na agenda"; divergência vira "Precisa de conferência". Nunca verde antes de confirmado (PRD invariante 1) |
| U4 | IA sempre identificável | Mensagem do agente, sugestão de resposta e texto de marketing gerado levam marca de IA. A persona não oferece opção abaixo do piso de declaração de IA (`when_asked`, DEC-15, decisão do Dono sujeita a aval jurídico). No widget, a identificação aparece quando a policy exige. A nota de voz do agente leva marca de IA e mostra o texto falado; na ligação, a primeira fala declara IA (proposta, DEC-57). |
| U5 | Dado defasado é marcado | Toda projeção e todo número externo mostram "Atualizado às HH:MM", a partir de `data_freshness_at` (PRD 5.4). O limite de defasagem é de cada projeção e vem da `api` junto com o dado (`stale_after_s`, ACE-07); a UI compara e marca. Sem origem é "Desconhecido", não zero (AT-17) |
| U6 | Um lugar para cada fato | Horário de funcionamento, disponibilidade e serviços são editados em um lugar só. O editor do agente linka para eles; não existe campo de texto livre para horário (lição L10) |
| U7 | Bloqueio com motivo | Toda ação negada diz por quê (papel, plano, janela de 24h, opt-out, consentimento) e o que fazer. O motivo vem do `error.code` da `api` |
| U8 | Efeito externo pede confirmação proporcional | Desfazer (toast) para ação reversível e local. Diálogo de confirmação para efeito no paciente, na agenda ou no gasto. Step-up de MFA nas ações listadas em [MFA](seguranca-e-lgpd.md#mfa): publicar configuração quando o [gate da seção](configuracoes/ciclo-de-vida.md) pede, marketing com gasto e toda troca de conexão (conectar, reconectar, desconectar, ligar o envio de conversões). Habilitar ligações num número e consentir o clone pedem step-up (proposta). |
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
| Operador da plataforma | `platform_support_scoped` e papéis de plataforma | Desktop | Colocar uma clínica no ar (onboarding assistido, conexões). Achar clínica com agente silencioso, conexão quebrada ou fila presa. Atender suporte com acesso escopado | Admin |

"Minha agenda" usa o vínculo usuário-profissional (`professionals.user_id`, [Modelo de dados](modelo-de-dados.md)). Sem esse vínculo, o profissional filtra a agenda por nome.

## Arquitetura de informação

Organizada pelo trabalho, em três camadas: operar o dia, acompanhar resultados, configurar. A v0 tinha 14 itens em 5 grupos; aqui são 5 itens de operação e 4 de gestão, sem grupos nomeados.

```mermaid
flowchart TB
  subgraph Público
    LOGIN[Entrar / Criar conta / Convite]
  end
  subgraph Ativação
    SETUP[Ativação: checklist até o go-live]
  end
  subgraph Console da clínica
    direction TB
    subgraph Operar
      TODAY[Hoje]
      INBOX[Conversas]
      CAL[Agenda]
      PIPE[Funil]
      CONT[Contatos]
    end
    subgraph Gerir
      INS[Resultados]
      MKT[Marketing P1<br/>Conteúdo P3, proposta]
      AGT[Agente]
      SET[Configurações]
    end
  end
  subgraph Plataforma
    ADM[Admin da plataforma]
  end
  WID[Widget no site da clínica P2]
  LOGIN --> SETUP --> TODAY
  LOGIN --> TODAY
  LOGIN --> ADM
```

### Navegação

| Contexto | Desktop (≥1024px) | Tablet (768 a 1023px) | Celular (<768px) |
|---|---|---|---|
| Navegação principal | Barra lateral com ícone e rótulo, recolhível. Operar no alto; Resultados, Marketing, Agente e Configurações abaixo de um divisor | Barra lateral recolhida, só ícones, rótulo em tooltip; expande sobre o conteúdo | Barra inferior: Hoje, Conversas, Agenda, Contatos, Menu. Menu abre folha com Funil e as áreas de gestão |
| Lista e detalhe | Lista e detalhe lado a lado; painel do contato como terceira coluna | Lista e detalhe em duas colunas; painel do contato abre em gaveta | Lista e detalhe em telas separadas |
| Barra superior | Clínica ativa (no P0, uma clínica por usuário, DEC-09; seletor só quando houver mais de uma), busca global, estado do agente, estado da conexão em tempo real, notificações, menu do usuário | Igual ao desktop, busca como ícone | Título da tela, busca, estado do agente |
| Contadores | Hoje: itens da fila. Conversas: não lidas e "precisa de humano" | Iguais, nos ícones | Iguais, na barra inferior |
| Busca global | `Ctrl/⌘ K`: contato por nome ou telefone, conversa, agendamento, tela de configuração | Igual | Ícone de busca abre a mesma busca em tela cheia |
| Item fora do plano | Aparece com cadeado. Dono vê o que libera e como assinar; demais papéis veem "Disponível em outro plano, fale com o dono" | Igual | Igual |
| Item sem permissão | Não aparece no menu. Acesso direto por URL mostra o estado "Sem permissão" | Igual | Igual |

Cadeado por entitlement (chaves em [Configurações, entitlements por plano](configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano), checadas no backend, F-COB-03). Que plano libera cada chave está em aberto (F-COB-02).

| Entitlement | Onde aparece o cadeado |
|---|---|
| `module.marketing` | Área Marketing inteira; envio de conversões em Conexões |
| `module.relationship` | Automações de aniversário e pesquisa de satisfação; aba Satisfação de Resultados; segmento "Aniversariantes" |
| `module.advanced_analytics` | Abas Equipe e Origem de Resultados |
| `module.voice`, `module.voice_clone`, `module.voice_calls` (proposta) | Voz do agente: modo de resposta por voz, Clone de voz e bloco de ligações; ligações por número em Conexões |
| `module.content`, `module.content_avatar` (P3, proposta) | Conteúdo, Biblioteca, Plano da IA e Avatar em Marketing; Instagram e Página em Conexões |
| `seats.max`, `locations.max`, `professionals.max`, `channel_accounts.max` | Botão de criar ou convidar, com "Limite do plano: N". A tela continua acessível |

Estado do agente na barra superior: "Agente ativo", "Agente pausado" (kill switch ou canal), "Agente sem WhatsApp", "Agenda desconectada: agente não agenda", "Voz indisponível" (kill switch `voice` ou provider fora) e "Ligações pausadas" (kill switch `calls`) (proposta). Clicar leva à causa.

### Visibilidade por papel

Referência para o menu. Quem aplica é a `api` ([RBAC](seguranca-e-lgpd.md#rbac)).

| Área | `owner` | `staff` | `read_only` |
|---|---|---|---|
| Hoje, Conversas, Agenda, Funil, Contatos | Usa | Usa | Vê |
| Resultados | Todas as abas | — | Resumo, Funil, Agendamentos, Origem (F-ANL-02, F-ANL-03, F-ANL-05). Equipe, Mensagens, Satisfação e Metas são só do dono (F-ANL-04, F-ANL-06, F-AUT-09, F-ANL-07) |
| Marketing (P1) | Usa | — | — |
| Marketing: Avatar (P3, proposta) | Usa, para o próprio avatar | Usa, para o próprio avatar e para dar o aceite em vídeo | — |
| Agente | Edita rascunho e publica | Edita rascunho e usa o Simulador | — |
| Configurações | Tudo | Edita rascunho de Serviços, Profissionais e Disponibilidade (seções `services`, `professionals`, `scheduling`; [Quem edita](configuracoes/ciclo-de-vida.md#quem-edita)). Cria e remove exceções de agenda (bloqueio, férias, feriado), que valem na hora. Templates, Funis e etiquetas em leitura. Notificações: só as preferências próprias | — |

Documentos do paciente (P0 lançamento) não aparecem para `read_only`. Evolução clínica (P1) aparece só para o profissional vinculado ao agendamento e para o `owner` (JUR-24).

Publicar, Conexões, Equipe, Plano, Privacidade e Auditoria ficam com `owner` ([RBAC](seguranca-e-lgpd.md#rbac)). O texto do termo de consentimento e os modelos de documento (M4) e Pagamentos (P1) também: só o `owner` edita e publica; `staff` vê em leitura (proposta, DEC-53; [Quem edita](configuracoes/ciclo-de-vida.md#quem-edita)).

## Mapa de rotas

Aceito em ACE-06 (10/11/2026). Slugs em inglês: são identificadores, estáveis e independentes do rótulo e do idioma. Rótulos em pt-BR. Filtros, visões e abas secundárias ficam em query string para que o link compartilhado abra no mesmo estado. Detalhes que precisam de URL própria (conversa, agendamento, contato, oportunidade) têm rota; em telas largas abrem em painel sobre a lista.

O tenant ativo vem da sessão (`GET /api/v1/me`), não da URL. Link de outra clínica responde 404 da `api` e a UI oferece trocar de clínica quando o usuário tem acesso a ela.

A coluna Fase vem do [catálogo](../02-requisitos/catalogo-de-features.md). Rota sem fase própria entra com a fase da feature principal; partes que chegam depois estão entre parênteses.

### Área pública

| Rota | Tela | Features | Fase |
|---|---|---|---|
| `/login` | Entrar | F-EQP-01 | P0 técnico |
| `/signup` | Criar conta (antes do P0 lançamento a operação cria a clínica) | F-ONB-01, F-COB-06 | P0 lançamento |
| `/forgot-password` | Pedir redefinição de senha | F-EQP-01 | P0 técnico |
| `/auth/action` | Ação de e-mail do Identity Platform (redefinir senha, verificar e-mail) | F-EQP-01 | P0 técnico |
| `/invite/[token]` | Aceitar convite e criar senha | F-EQP-03 | P0 técnico |
| `/mfa` | Cadastrar ou verificar segundo fator | F-EQP-01 | P0 técnico |

### Ativação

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

### Console da clínica

| Rota | Tela | Features | Fase |
|---|---|---|---|
| `/today` | Hoje | F-ANL-01, F-ATD-16, F-ONB-02 | P0 técnico |
| `/inbox` | Conversas: lista. Atenção: `?view=waiting_human\|unread\|mine\|all`. Desfecho: `?opportunity_state=` (estados da oportunidade, PRD 4.2, ex.: `booked`, `lost`) e `?stage=` (etapa do funil). Também `?tag=`, `?assignee=`, `?sort=priority` | F-ATD-01, F-ATD-02, F-ATD-03, F-ATD-10, F-ATD-15 | P0 técnico (`?sort=priority`: P0 lançamento) |
| `/inbox/new` | Iniciar conversa por template. `?contact=` e `?opportunity=` preenchem o destino | F-ATD-09, F-PRV-03 | P0 técnico (D3) |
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
| `/marketing/suggestions` | Sugestões e histórico de decisões | F-MKT-04, F-MKT-13 | P1 (histórico: P2) |
| `/marketing/guardrails` | Limites de verba (rascunho da seção `marketing`) e kill switch | F-MKT-03 | P1 |
| `/marketing/strategy` | Plano da IA: itens propostos pelo estrategista, com justificativa e evidência; aceitar, editar, recusar | F-MKT-14 | P3 (proposta, DEC-62) |
| `/marketing/content` | Conteúdo: calendário e lista de posts e criativos, com estado | F-CNT-06, F-CNT-09 | P3 (proposta) |
| `/marketing/content/[itemId]` | Item: texto, mídia, roteiro, geração por etapa, revisão, aprovação, publicação, métricas | F-CNT-03, F-CNT-04, F-CNT-07, F-CNT-09 | P3 (proposta) |
| `/marketing/library` | Biblioteca de mídia e kit de marca (rascunho da seção `content`) | F-CNT-01, F-CNT-02 | P3 (proposta) |
| `/marketing/avatar` | Avatar: criar o próprio, estado, revogar; aceites pendentes de vídeo | F-CNT-05, F-PRV-09 | P3 (proposta) |
| `/agent` | Agente: estado, versão publicada, rascunho, pausa do agente e das automações, allowlist de teste | F-IAG-12, F-IAG-14, F-CFG-10 | P0 técnico |
| `/agent/persona` | Persona | F-CFG-05 | P0 técnico (DEC-15) |
| `/agent/knowledge` | Conhecimento aprovado (FAQ e instruções) | F-CFG-06 | P0 técnico |
| `/agent/rules` | Regras de ação e handoff | F-CFG-07, F-IAG-07 | P0 técnico |
| `/agent/temporary-content` | Conteúdo com vigência | F-CFG-08 | P0 técnico |
| `/agent/compliance` | Regras do conselho profissional | F-CFG-09 | P0 técnico |
| `/agent/voice` | Voz do agente: vozes prontas e clones prontos com prévia, velocidade, modo de resposta; no P1, ligações (saudação, duração máxima) | F-CFG-14, F-IAG-15, F-IAG-16 | P0 lançamento (proposta, DEC-55; ligações: P1) |
| `/agent/voice/clone` | Assistente de clone: termo, frase de consentimento, amostras, estado, revogar | F-CFG-15, F-PRV-08 | P1 (proposta, DEC-55) |
| `/agent/automations` | Automações: lista, estado, exclusões, limites globais | F-AUT-01 a F-AUT-05, F-AUT-07, F-AUT-09 | P0 técnico (lembrete de consulta, aniversário e satisfação: P0 lançamento; DEC-17, DEC-23) |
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
| `/settings/connections` | Conexões e ajustes por número; por número: ligações habilitadas e estado na Meta (P1, proposta) | F-CFG-11, F-AGN-08, F-AGN-11, F-ATD-14, F-MKT-01, F-MKT-11, F-MKT-12, F-IAG-16 | P0 técnico (envio de conversões F-MKT-11: P0 lançamento, DEC-13; Meta Ads: P1; Google Ads e F-AGN-11: P2) |
| `/settings/templates` | Templates | F-CFG-12 | P0 técnico |
| `/settings/pipelines` | Funis e etapas | F-CRM-03 | P0 técnico |
| `/settings/tags` | Etiquetas | F-ATD-10 | P0 técnico |
| `/settings/team` | Equipe e convites | F-EQP-03, F-EQP-04 | P0 técnico |
| `/settings/notifications` | Notificações e plantão | F-BAS-02 | P0 técnico |
| `/settings/billing` | Plano, assinatura, faturas | F-COB-01, F-COB-02, F-COB-03, F-COB-05 | P0 técnico (estado da conta, F-COB-01) / P0 lançamento (plano, checkout e gating por plano; DEC-46) |
| `/settings/payments` | Conta de recebimento (subconta Asaas) e estado da aprovação; dados fiscais e modo de emissão da nota. A cobrança por serviço é editada em Serviços | F-FIN-01, F-FIN-02 | P1 |
| `/finance` | Gestão financeira: recebido, a receber, estornos, saldo, só do que passa pela plataforma (ADR 0025), com atalho para configurar a cobrança por serviço. Só com `module.financial` | F-FIN-06 | P1 |
| `/finance/charges` | Cobranças: estado, reenviar link, cancelar, estornar, confirmar pagamento feito fora do link, emitir e baixar nota fiscal. Também no painel do contato na conversa | F-FIN-03, F-FIN-05, F-FIN-07, F-FIN-08 | P1 |
| `/settings/usage` | Uso e franquia | F-COB-04 | P0 lançamento |
| `/settings/referrals` | Indicações | F-COB-06 | P0 lançamento |
| `/settings/privacy` | Finalidades, bases de contato ativo, opt-out, retenção, campos opcionais do contato, pedidos do titular | F-PRV-02, F-PRV-03, F-PRV-05, F-PRV-06, F-CRM-02 | P0 lançamento (mínimo no P0 técnico) |
| `/settings/audit` | Auditoria | F-PRV-04, F-OPS-04 | P0 técnico |
| `/account` | Meu perfil e segurança (senha, MFA) | F-EQP-01, F-EQP-02 | P0 técnico |
| `/feedback` | Sugestões para a plataforma | F-BAS-03 | P0 lançamento |

`/settings` sem sufixo abre um índice das seções. As seções versionadas de `/settings` e as guardrails de `/marketing` alimentam o mesmo rascunho que Agente; a publicação de todas acontece em `/agent/review`, por seção ([Configurações](configuracoes/ciclo-de-vida.md)). Automações ficam em Agente porque mudam o que sai em nome da clínica.

### Admin da plataforma

| Rota | Tela | Features | Fase |
|---|---|---|---|
| `/admin` | Painel da plataforma | F-OPS-06 | P0 lançamento |
| `/admin/tenants` | Clínicas | F-OPS-01 | P0 técnico |
| `/admin/tenants/new` | Criar clínica | F-OPS-01 | P0 técnico |
| `/admin/tenants/[tenantId]` | Clínica. `?tab=overview\|setup\|connections\|agent\|members\|health\|privacy\|audit`; estado da voz e do clone, sem áudio; ligações com falha (P1, proposta) | F-OPS-01 a F-OPS-03, F-OPS-07, F-PRV-05 | P0 técnico |
| `/admin/health` | Saúde operacional entre clínicas; estado da voz e do clone, sem áudio; ligações com falha (P1, proposta) | F-OPS-07, F-AGN-09 | P0 técnico |
| `/admin/access` | Concessões de acesso de suporte | F-OPS-04 | P0 técnico |
| `/admin/billing` | Recebimentos, inadimplência, simulador de preço | F-OPS-05 | P0 lançamento |
| `/admin/evals` | Datasets, execuções e gate de publicação | F-IAG-10, F-IAG-11 | P0 técnico |
| `/admin/feedback` | Triagem de sugestões | F-BAS-03 | P0 lançamento |

Quem vê cada rota. Papéis de plataforma (`platform_roles`) aceitos em ACE-10 (10/11/2026):

| Rotas | Quem | Observação |
|---|---|---|
| `/admin/tenants*`, `/admin/health`, `/admin/evals`, `/admin/feedback` | `platform_support_scoped` | Só metadados. Conteúdo só em modo suporte, com concessão |
| `/admin/access` | Pedir: `platform_support_scoped`. Aprovar: `platform_admin`, nunca o próprio solicitante | |
| `/admin`, `/admin/billing` | `platform_billing` ou `platform_admin` | Receita e inadimplência não aparecem para suporte |

**Modo suporte.** Para configurar ou publicar em nome de uma clínica (F-CFG-*, F-OPS-04), o operador entra no console da clínica pelas mesmas rotas, com uma concessão ativa. Uma faixa fixa no topo mostra clínica, escopo, motivo e expiração, com botão "Sair do modo suporte". Telas fora do escopo da concessão mostram "Sem permissão".

### Widget (P2)

Bundle separado, sem rotas no `web` ([Frontend, widget](frontend.md#widget-de-chat-web)). Estados de tela: abertura com identificação do assistente quando a policy exige (U4) e link para a política de privacidade da clínica; conversa; "digitando"; passagem para a equipe ("Uma pessoa da equipe vai responder"); fora do horário; erro de conexão com nova tentativa. Feature F-IAG-13.

## Inventário de telas

Dados e ações principais. A coluna Features liga ao [catálogo](../02-requisitos/catalogo-de-features.md).

### Operar

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Hoje | Saber o que fazer agora | Fila de trabalho por tipo (handoff aberto, agendamento em conferência, confirmação de amanhã, conversa sem resposta, conexão quebrada); agenda de hoje por estado da reserva e por confirmação de presença; estado do agente e das conexões; checklist se a ativação não terminou. Ordem da fila: urgência do tipo (conexão quebrada, handoff aberto e conferência de agenda primeiro), depois idade, mais antigo no alto. Item vencido leva selo "Atrasado há N h" ou "há N d": tom warning, danger acima de 24h (ACE-07) | Abrir item, abrir a conversa, ligar (`tel:` do contato, no celular), marcar feito com resultado, abrir o link de vídeo | F-ANL-01, F-ATD-16, F-ONB-02, F-AGN-09 |
| Conversas: lista | Achar a conversa certa | Nome, prévia, hora, não lida por usuário, estado (agente, aguardando equipe, com Fulana, pausada, opt-out, possível robô), etapa e estado da oportunidade, etiquetas, prioridade | Buscar, filtrar por atenção (precisa de humano, não lidas, minhas), por desfecho (estado da oportunidade ou etapa) e por etiqueta ou responsável; ordenar por prioridade, marcar como lida (uma ou todas), iniciar conversa | F-ATD-01, F-ATD-02, F-ATD-03, F-ATD-10, F-ATD-15 |
| Conversa | Atender | Mensagens com separador de dia e autor (paciente, agente com marca de IA, pessoa da equipe); status de entrega com motivo da falha; mídia com transcrição ou descrição; cartão de handoff com motivo e resumo; tempo restante da janela de 24h; nota de voz do agente com texto falado; cartão de ligação com duração, resumo, transcrito e motivo do handoff (proposta) | Assumir, devolver ao agente com nota, pausar o agente nesta conversa, responder, gravar áudio, anexar, enviar template, pedir sugestão de resposta, etiquetar | F-ATD-04 a F-ATD-08, F-ATD-10 a F-ATD-12, F-IAG-07, F-IAG-12 |
| Painel do contato (na conversa) | Agir sem sair da conversa | P0 técnico: contato, próximos agendamentos e seus estados. P0 lançamento: oportunidade e etapa, origem, consentimento e opt-out | P0 técnico: atalho Agendar (abre Agendar com o contato preenchido). P0 lançamento: remarcar, mudar etapa, etiquetar e registrar opt-out no painel (F-ATD-13 no [catálogo](../02-requisitos/catalogo-de-features.md)) | F-ATD-13, F-CRM-07, F-PRV-02 |
| Iniciar conversa | Contato ativo | Número ou contato, templates aprovados, variáveis, prévia, base legal | Escolher template, preencher, registrar base legal, enviar; se a conversa existe, abre a existente | F-ATD-09, F-ATD-08, F-PRV-03 |
| Agenda | Ver e organizar o tempo | Grade dia/semana/mês ou lista; estado de cada agendamento (U3); confirmação de presença; filtro por profissional e unidade; bloqueios externos do Google como "Ocupado" sem detalhe | Ir para hoje, trocar visão, agendar, abrir agendamento | F-AGN-01, F-AGN-10 |
| Agendar | Reservar com verificação | Serviço, profissional, unidade, horários verificados com hora da consulta, contato (busca ou cadastro rápido) | Escolher horário, reservar; acompanhar "Verificando na agenda" até confirmar | F-AGN-02, F-AGN-08 |
| Agendamento | Cuidar de uma reserva | Contato, serviço, profissional, horário no fuso do agendamento, estado e "verificado às HH:MM", confirmação de presença, link de vídeo, histórico de consultas, resumo da conversa de origem, linha do tempo de estados | Remarcar, cancelar com motivo, editar observações, registrar confirmação de presença, compareceu/faltou, conferir de novo no calendário (em conferência). P0 lançamento: documentos do agendamento com estado, baixar e reenviar. P1: escrever e assinar a evolução, adendo, revisar e aprovar o rascunho redigido por IA (só profissional vinculado e dono) | F-AGN-03 a F-AGN-07, F-AGN-09, F-DOC-03, F-DOC-05, F-DOC-06 |
| Funil | Ver oportunidades por etapa | Colunas do funil escolhido, cartões com contato, serviço, valor estimado, origem, tempo na etapa | Mover entre etapas por arraste ou menu; etapas ligadas à agenda abrem a ação na agenda; no menu do cartão, abrir conversa ou "Iniciar conversa (template)" | F-CRM-04, F-ATD-09 |
| Oportunidade | Detalhe comercial | Serviço, valor estimado, objeção, data prevista, notas, origem, linha do tempo de etapas com ator, hora e causa | Editar campos, mover etapa, abrir conversa. Sem conversa ou com a janela fechada: "Iniciar conversa (template)", que abre `/inbox/new` com contato e oportunidade preenchidos (3.3.7) e exige a base legal (D3) | F-CRM-05, F-CRM-06, F-CRM-07, F-ATD-09 |
| Contatos | Base de pessoas | Lista com busca; segmentos salvos: aniversariantes, para reativar, com opt-out | Criar, abrir, iniciar conversa, enviar parabéns por template | F-CRM-01, F-AUT-07, F-AUT-08 |
| Contato | Tudo sobre uma pessoa | Dados mínimos, conversas, agendamentos, oportunidades, linha do tempo, consentimento por finalidade, opt-out | Editar, registrar consentimento ou opt-out, iniciar pedido do titular (exportar, corrigir, excluir). P0 lançamento: documentos enviados, baixar e reenviar | F-CRM-01, F-CRM-02, F-PRV-02, F-PRV-03, F-PRV-05, F-DOC-03 |

### Gerir

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Resultados (abas) | Decidir com números | Funil do primeiro contato ao comparecimento; agendamentos por dia, dia da semana e profissional, e lista de agendamentos recentes; desempenho por atendente; origem e marcos por semana; custo de mensagens por período e template; NPS (DEC-23, desligada por padrão). Cada bloco com "Atualizado às". Abas por papel na [visibilidade](#visibilidade-por-papel) | Escolher período, filtrar, ver tabela por trás de cada gráfico | F-ANL-02 a F-ANL-06, F-AUT-09 |
| Metas e alertas | Ser avisado quando um número sai do esperado | Metas, limites, destinatários, último disparo | Criar, editar, testar alerta | F-ANL-07 |
| Marketing: visão | Gasto contra resultado (P1) | Gasto, conversas, custo por aquisição, anúncios ativos, agendamentos e comparecimentos internos em medidas separadas; última sincronização | Filtrar período e campanha | F-MKT-02, F-MKT-09 |
| Briefing | Pedir campanha sem gastar | Objetivo, região, serviço elegível, teto, capacidade livre de agenda por serviço | Salvar briefing, pedir textos | F-MKT-05, F-MKT-10 |
| Campanha | Aprovar e acompanhar | Revisão atual dos textos e da verba, alertas de regra do conselho, estado no provedor, métricas | Editar, gerar variantes, aprovar a revisão (step-up), publicar, pausar | F-MKT-06, F-MKT-07, F-MKT-08 |
| Sugestões | Ver o que a IA propõe | Sugestões com evidência e risco, decisões anteriores | Aceitar, recusar com motivo | F-MKT-04, F-MKT-13 |
| Limites de verba | Controlar gasto | Custo alvo, custo de alerta, tetos mensal, diário e por campanha, variação máxima, nível de autonomia, região e serviços anunciáveis (seção `marketing`) | Editar no rascunho ("Entra na próxima publicação"); publicar segue o fluxo 4 com `BudgetGuard`, step-up e confirmação explícita de aumento de teto com valor anterior e novo. Kill switch de marketing vale na hora | F-MKT-03 |
| Plano da IA (P3, proposta) | Decidir o que produzir e anunciar | Plano do período: campanhas, criativos e posts propostos, cada um com justificativa, evidência (métricas da Meta, atribuição interna, capacidade livre) e custo estimado de geração; hora da última sincronização das métricas | Aceitar, editar ou recusar item; pedir novo plano | F-MKT-14 |
| Conteúdo (P3, proposta) | Ver o que vai sair e quando | Calendário e lista de itens com estado, destino, data e marca de IA | Criar post, mover, duplicar, filtrar | F-CNT-06 |
| Item de conteúdo (P3, proposta) | Produzir, aprovar e publicar | Texto, mídia, roteiro e etapas da geração com custo; alertas de regra do conselho; revisão atual; aceite da pessoa retratada; estado no provedor; alcance e engajamento | Gerar e refazer etapa, editar, aprovar a revisão, publicar ou agendar, apagar o post | F-CNT-03, F-CNT-04, F-CNT-07, F-CNT-09 |
| Biblioteca (P3, proposta) | Guardar a mídia própria | Arquivos enviados e gerados, quem aparece, direitos declarados; kit de marca | Enviar com declaração, arquivar, editar o kit no rascunho | F-CNT-01, F-CNT-02 |
| Avatar (P3, proposta) | Ceder e controlar a própria imagem | Estado do avatar, termo aceito, vídeos aguardando o aceite | Criar com termo e gravação, aceitar ou recusar vídeo, revogar | F-CNT-05, F-PRV-09 |
| Agente: visão | Saber o que está no ar | Versão publicada e data, rascunho com número de mudanças e idade, resultado das verificações, canary em curso (iniciado pela operação, só leitura para a clínica), estado por canal | Pausar ou retomar (clínica, canal), abrir Simulador, revisar e publicar | F-IAG-12, F-CFG-10 |
| Persona | Como o agente fala | Nome, tom, idioma, saudação, estilo e quebra de mensagens, resposta a "você é robô?" limitada pelo piso `when_asked` (DEC-15); prévia | Editar rascunho, ver prévia | F-CFG-05, F-IAG-04 |
| Conhecimento | O que o agente pode afirmar | FAQs e instruções aprovadas | Criar, editar, arquivar | F-CFG-06 |
| Regras de ação e handoff | O que o agente faz sozinho e quando passa para a equipe | Ações liberadas, campos coletados, número de horários oferecidos, tratamento de não-paciente. Bloco Handoff: gatilhos (reclamação, negociação de preço, tentativas sem progresso), assuntos que a clínica sempre atende, horário da equipe, mensagem ao paciente na transferência e fora do horário da equipe, volta automática ao agente | Editar rascunho | F-CFG-07, F-IAG-07 |
| Conteúdo com vigência | Condição temporária | Texto, início, fim, estado (agendado, ativo, expirado) | Criar, encerrar antes do fim | F-CFG-08 |
| Regras do conselho | Restrições de publicidade em saúde | Pacote escolhido e o que ele restringe | Escolher pacote | F-CFG-09 |
| Voz do agente (proposta) | Escolher como o agente soa | Vozes prontas e clones prontos com player, velocidade, modo de resposta (Nunca / Quando o paciente mandar áudio); no P1, saudação e duração da ligação e estado das ligações por número | Ouvir prévia (frase fixa, sem dado pessoal), editar rascunho, criar clone, revogar clone | F-CFG-14, F-CFG-15, F-IAG-15, F-IAG-16 |
| Automações | Mensagens que saem sozinhas | No topo, limites globais: horário de silêncio e teto de mensagens automáticas por contato por dia. Cada automação com estado, gatilho, passos, exclusões, próximos envios | Ligar, desligar, editar passos e limites no rascunho, simular destinatários e textos; pausa operacional vale na hora | F-AUT-01 a F-AUT-07, F-AUT-09, F-PRV-01 |
| Simulador | Testar antes de publicar | Chat com o agente usando rascunho ou publicada; ferramentas que ele chamaria e resultados simulados | Trocar versão, reiniciar conversa, salvar conversa como caso de teste (ACE-07) | F-IAG-09 |
| Revisar e publicar | Publicar com segurança | Diff por seção contra a publicada, verificações automáticas, conversas de Simulador feitas sobre este rascunho ou candidato, gates que se aplicam ao diff ([gates por seção](configuracoes/ciclo-de-vida.md)) | Publicar com nota (step-up quando o gate da seção pede), descartar rascunho. Publicar fica desabilitado, com o motivo, se uma verificação falhou ou se o gate "Teste no Simulador obrigatório" se aplica (primeira publicação, ou mudança em persona ou policy) e não há conversa de Simulador sobre este rascunho ou candidato | F-CFG-10 |
| Versões | Histórico e volta | Lista de versões com autor, nota, data; diff | Voltar para uma versão (republica) | F-CFG-10 |
| Rastro de decisões | Por que o agente fez isso | Por resposta: versão da configuração, ferramentas usadas, resultado; sem PII nos traces | Abrir a conversa | F-IAG-11 |

### Configurações e conta

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Dados da clínica | Identidade | Nome exibido, cidade, fuso padrão, site | Editar | F-CFG-01 |
| Serviços | Catálogo | Descrição, preço informativo, duração, intervalos, modalidade, se o agente agenda, antecedência e horizonte próprios do serviço | Criar e arquivar (vale na hora no cadastro; o agente só oferece o serviço depois da publicação, e a tela diz isso no serviço novo). Editar campos no rascunho | F-CFG-02 |
| Modelos de documento | O que o paciente recebe depois do atendimento | Modelos com título, texto e variáveis; serviços que usam cada um; no P1, modo gerado e instruções para a IA | Criar, editar com prévia do PDF, arquivar ("Entra na próxima publicação") | F-DOC-01, F-DOC-06 |
| Profissionais | Quem atende | Especialidade, serviços, unidade, agenda conectada, ativo | Criar e desativar (cadastro, vale na hora; o agente só usa depois da publicação). Editar campos no rascunho. Conectar agenda | F-CFG-03, F-AGN-08 |
| Disponibilidade | Quando atende e regras de agendamento | Bloco "Grade": semanal por profissional, janela de agendamento do agente, horários online. Bloco "Regras": antecedência mínima, horizonte, se o agente remarca e cancela, aviso mínimo para mudança, título do evento no calendário, link de vídeo, quando a confirmação de presença entra em Hoje. Bloco "Exceções": bloqueios, férias e feriados | Grade e Regras: editar rascunho. Exceções: criar e remover, vale na hora | F-CFG-04 |
| Unidades | Onde atende e em que horário | Nome, endereço, fuso (herda o da clínica), horário de funcionamento por dia, instruções de chegada, profissionais. O horário da unidade é o teto de toda disponibilidade | Criar (cadastro), editar no rascunho, copiar horário entre dias | F-CFG-01, F-AGN-10, F-CFG-13 |
| Conexões | Integrações | WhatsApp, Google por profissional, Meta Ads, envio de conversões; estado, conta, último erro. Por número de WhatsApp: agente ligado, unidade padrão, confirmação de leitura e "digitando" | Conectar, reconectar, desconectar e ligar o envio de conversões, todas com step-up. Ajustes por número no rascunho | F-CFG-11, F-AGN-08, F-AGN-11, F-ATD-14, F-MKT-01, F-MKT-11, F-ONB-04 |
| Templates | Modelos aprovados pela Meta | Nome, categoria, finalidade, status sincronizado e hora da sincronização, motivo de recusa | Criar, enviar para análise, indicar finalidade | F-CFG-12 |
| Funis e etiquetas | Estrutura do CRM | Funis, etapas e estado canônico de cada etapa, funil de entrada; etiquetas e quais excluem automação | Criar, ordenar, mapear, escolher funil de entrada | F-CRM-03, F-ATD-10, F-AUT-05 |
| Equipe | Quem acessa | Membros, papel, convites pendentes, limite do plano | Convidar, reenviar, revogar, remover, mudar papel | F-EQP-03, F-EQP-04 |
| Notificações | Ser avisado | Regras da clínica (`notifications.rules`): evento × canal (navegador, WhatsApp por template, e-mail) × destinatários (papéis ou usuários). Ex.: handoff aberto, mensagem sem responsável, item novo na fila, conexão quebrada. Plantão por WhatsApp. Por usuário: permissão e som do navegador | Dono: editar regras e plantão (vale na hora). Cada usuário: ativar a notificação do navegador | F-BAS-02 |
| Plano | Conta e cobrança | Estado da conta e o que falta para ativar, plano, próxima cobrança, faturas | Assinar, trocar plano, cupom, atualizar pagamento (página hospedada do Asaas, ADR 0022) | F-COB-01, F-COB-02, F-COB-03, F-COB-05 |
| Uso | Consumo contra franquia | Conversas e mensagens no ciclo | — | F-COB-04 |
| Indicações | Programa de indicação | Código, indicações, recompensas | Copiar e compartilhar código | F-COB-06 |
| Privacidade | Regras de dado | Finalidades usadas, bases aceitas para contato ativo (D3), palavras extras de opt-out e texto de confirmação, prazos de retenção com o teto da plataforma, campos opcionais do contato (DEC-10; deles dependem aniversários e F-AUT-07), pedidos do titular e seus estados | Editar no rascunho ("Entra na próxima publicação"; retenção só abaixo do teto). Abrir e acompanhar pedido | F-PRV-02, F-PRV-03, F-PRV-05, F-PRV-06, F-CRM-02 |
| Auditoria | Quem fez o quê | Eventos de agenda, consentimento, configuração, papéis e acesso de suporte | Filtrar por tipo, pessoa e período; exportar | F-PRV-04, F-OPS-04 |
| Meu perfil | Conta pessoal | Nome, telefone, segurança | Editar, trocar senha, gerenciar MFA | F-EQP-01, F-EQP-02 |
| Sugestões para a plataforma | Falar com o produto | Sugestões enviadas e status | Enviar texto e imagens | F-BAS-03 |

### Admin

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Painel | Saúde do negócio | Clínicas ativas, receita, uso e custo agregados | Filtrar período | F-OPS-06 |
| Clínicas | Carteira | Estado da conta, plano, cortesia, canal, agenda, alerta aberto | Criar clínica, marcar cortesia, abrir | F-OPS-01 |
| Clínica | Uma clínica, só metadados | Abas: visão, ativação, conexões, agente (release ativo, rascunho pendente e idade, pausas e kill switches, canary; sem conteúdo da configuração), membros, saúde, privacidade, auditoria | Conexão assistida (credencial em campo só de escrita), reenviar convite, reset de MFA, kill switch, canary (iniciar, promover com step-up, abortar), pedir concessão, entrar em modo suporte | F-OPS-01 a F-OPS-04, F-OPS-07, F-PRV-05 |
| Saúde operacional | Achar problema antes da clínica | Por clínica: agente silencioso, filas e DLQ, conexões quebradas, conferências de agenda abertas, templates presos | Replay de DLQ, abrir clínica | F-OPS-07, F-AGN-09 |
| Acessos de suporte | Concessões | Clínica, escopo, motivo, aprovador, expiração | Pedir, aprovar, revogar | F-OPS-04 |
| Pagamentos | Receita | Recebimentos, inadimplência | Simular preço | F-OPS-05 |
| Evals | Gate do agente | Datasets por clínica, execuções, falhas por suíte, detalhe de trace com acesso escopado | Rodar suíte, bloquear ou liberar publicação | F-IAG-10, F-IAG-11 |
| Sugestões | Triagem | Sugestões das clínicas | Mudar status, responder | F-BAS-03 |

Features sem tela própria, visíveis só pelos efeitos acima: F-IAG-01 a F-IAG-03, F-IAG-05, F-IAG-06, F-IAG-08, F-CRM-06, F-PRV-01.

### Onde cada configuração é editada

Uma linha por seção de [Configurações](configuracoes.md#catálogo-de-configurações). O selo é por bloco de tela, não por tela inteira, conforme a [classe do dado](configuracoes/classes-de-dado-e-armazenamento.md#três-classes-de-dado):

- "Entra na próxima publicação": campo de configuração versionada. Grava no rascunho e só vale depois do fluxo 4.
- "Vale agora": registro (criar, arquivar) e controle operacional. Para registro que o agente usa, a tela avisa "O agente passa a usar depois da próxima publicação".

| Seção | Tela | Selo |
|---|---|---|
| `clinic` | Dados da clínica; `policy_pack` em Regras do conselho | Próxima publicação |
| `locations[]` | Unidades; unidade principal também em `/setup/clinic` | Próxima publicação. Criar unidade: vale agora |
| `professionals[]` | Profissionais; grade em Disponibilidade | Próxima publicação. Criar e desativar: vale agora |
| `services[]` | Serviços | Próxima publicação. Criar e arquivar: vale agora |
| `consent_terms[]` | Serviços (texto do termo) | Próxima publicação |
| `document_templates[]` | Modelos de documento | Próxima publicação |
| `scheduling` | Disponibilidade, blocos Grade e Regras | Próxima publicação |
| Exceções de agenda | Disponibilidade, bloco Exceções; também pela Agenda | Vale agora |
| `agent.persona` | Persona | Próxima publicação |
| `agent.policy` | Regras de ação e handoff (`model_profile` só pela operação) | Próxima publicação |
| `agent.voice` (proposta) | Voz do agente | Próxima publicação. Criar e revogar clone: vale agora |
| Ligações por número e kill switches `voice` e `calls` (proposta) | Conexões (por número); Agente: visão | Vale agora |
| `knowledge` | Conhecimento; avisos com vigência em Conteúdo com vigência | Próxima publicação |
| `handoff` | Regras de ação e handoff, bloco Handoff | Próxima publicação |
| `channels.template_bindings` | Templates (finalidade de cada template) | Próxima publicação. Criar template e enviar para análise: vale agora |
| `channels.read_receipts_and_typing`, `channels.overrides` | Conexões, ajustes por número | Próxima publicação |
| `automations` | Automações (limites globais no topo da lista) | Próxima publicação. Pausa: vale agora |
| `crm.intake_funnel_id` | Funis e etiquetas | Próxima publicação. Funis, etapas e etiquetas: vale agora |
| `privacy` | Privacidade | Próxima publicação |
| `notifications` | Notificações | Vale agora |
| `marketing` | Limites de verba; `conversions_api` em Conexões | Próxima publicação. Kill switch: vale agora |
| `payments` (P1) | Pagamentos (`/settings/payments`); a cobrança por serviço (`services[].payment`) entra na linha `services[]` | Próxima publicação. Conta de recebimento (`payment_accounts`, subconta Asaas): vale agora |
| Kill switch e pausa do agente | Agente: visão | Vale agora |
| Entitlements | Plano (leitura) | Definido pelo plano |

## Vocabulário de estados

Um estado aparece sempre com texto e ícone; a cor reforça, não substitui. A coluna de estado técnico usa os nomes do PRD 4.x como referência; os enums vigentes são os do [Modelo de dados](modelo-de-dados.md), que prevalece em caso de diferença. Este doc é dono só do rótulo e do tom.

### Agendamento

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

### Conversa e mensagem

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

### Configuração, conexões e campanhas

| Objeto | Estados exibidos |
|---|---|
| Configuração do agente | Publicada vN · Rascunho com N mudanças (há X dias) · Verificações rodando / passaram / falharam · Em teste em parte das conversas novas (canary) |
| Conexão | Conectada · Precisa de atenção (ex.: permissão faltando) · Quebrada (ex.: token revogado) · Não conectada |
| Template | Em análise · Aprovado · Recusado: {motivo} · Pausado pela Meta. Sempre com hora da última sincronização |
| Campanha (P1) | Rascunho · Aguardando aprovação · Aprovada (revisão N) · Aprovação invalidada por edição · Publicando · Ativa no provedor · Pausada · Recusada pelo provedor |
| Item de conteúdo (P3, proposta) | Rascunho · Gerando (etapa N de M) · Precisa de revisão · Aguardando aprovação · Aguardando aceite de {nome} · Aprovado (revisão N) · Aprovação invalidada por edição · Agendado para DD/MM HH:MM · Publicando · Publicado · Recusado pelo provedor |
| Avatar (P3, proposta) | Processando · Precisa de verificação · Pronto · Falhou: {motivo} · Revogado |

## Fluxos críticos

### 1. Cadastro self-service até a primeira conversa no Simulador

Meta: o dono conversa com o próprio agente antes de pagar ou conectar o WhatsApp. O Simulador funciona com a conta ainda inativa porque não envia mensagem nem reserva horário. Não é trial: não há trial nem estado `trialing`, e o tenant vai a `active` só com WhatsApp conectado e pagamento (DEC-07, 10/11/2026; F-COB-01).

```mermaid
flowchart LR
  A[/signup/] --> B[Verificar e-mail]
  B --> C[Dados da clínica]
  C --> D[Serviços]
  D --> E[Profissionais e disponibilidade]
  E --> F[Persona e regras<br/>a partir de um ponto de partida]
  F --> G[Simulador com o rascunho]
  G --> H{Gostou?}
  H -- ajustar --> F
  H -- sim --> I[WhatsApp, agenda Google, templates, plano]
  I --> J[Revisar e publicar]
  J --> K[Go-live: agente ativo]
```

1. `/signup`: nome, e-mail, senha, nome da clínica, código de indicação opcional. Cria clínica e dono (F-ONB-01).
2. Verificação de e-mail pelo `/auth/action`. Dono cadastra MFA no primeiro acesso ao console (F-EQP-01).
3. `/setup/clinic`: cidade, fuso (sugerido pela cidade), endereço e horário de funcionamento da unidade principal (gravados na unidade, U6).
4. `/setup/services`: pelo menos um serviço. Importar dados do site como rascunho de configuração fica fora (DEC-34, 10/11/2026).
5. `/setup/professionals`: pelo menos um profissional com grade. Conectar o Google é opcional neste ponto; sem agenda conectada o checklist avisa que o agente não agenda sozinho (F-ONB-02).
6. `/setup/agent`: escolher ponto de partida (ex.: "agenda avaliações", "só qualifica"), nome e tom. O formulário mostra o piso de declaração de IA (`when_asked`, DEC-15).
7. `/setup/try`: Simulador abre com a mensagem "Oi, quanto custa?" sugerida. Rótulo "Simulação: nada é enviado nem reservado". Ferramentas chamadas aparecem ao lado.
8. O checklist mostra o restante: WhatsApp (com a verificação do negócio na Meta antes, L20), Google por profissional, templates obrigatórios, plano. Cada item diz se bloqueia o go-live e de qual item depende.
9. `/setup/go-live`: revisão, publicação (step-up) e ativação. Se faltar pagamento ou WhatsApp, o botão fica desabilitado com o motivo (F-COB-01).

Até o P0 lançamento, os passos 1 e 2 são da operação (`/admin/tenants/new`) e o dono entra por convite. Os passos 3 em diante são iguais, feitos pelo dono ou pela operação em modo suporte.

### 2. Atendimento com handoff e devolução ao agente

```mermaid
sequenceDiagram
  participant P as Paciente
  participant AG as Agente
  participant UI as Console
  participant R as Recepção
  P->>AG: pergunta clínica
  AG->>UI: handoff (motivo, resumo)
  UI-->>R: notificação + item em Hoje + filtro "Aguardando equipe"
  R->>UI: abre a conversa, lê o cartão de handoff
  R->>UI: Assumir
  UI-->>R: "Com você", agente não responde nesta conversa
  R->>P: resposta (texto na janela ou template fora dela)
  R->>UI: agenda pelo painel do contato
  R->>UI: Devolver ao agente (nota opcional)
  UI-->>AG: conversa volta ao agente com a nota como contexto
```

1. O agente transfere e registra motivo e resumo (F-IAG-07). A conversa vai para "Aguardando equipe".
2. Avisos: notificação do navegador para quem está online, WhatsApp para o contato de plantão, item em Hoje, contador em Conversas (F-BAS-02, F-ATD-16).
3. A recepção abre a conversa. O cartão de handoff no topo mostra motivo, resumo e há quanto tempo espera.
4. "Assumir" grava quem e quando. Se outra pessoa assumiu antes, a `api` recusa e a UI mostra "Assumida por {nome} às HH:MM" sem perder o texto digitado.
5. O composer mostra o tempo restante da janela de 24h. Fora da janela, o campo de texto vira seletor de template com prévia (F-ATD-05, F-ATD-08). Mensagem enviada aparece como "Enviando" e só depois ganha o status do provedor.
6. "Sugerir resposta" preenche o composer com um rascunho marcado "Sugestão da IA"; nada sai sem a pessoa enviar (F-ATD-12).
7. Ações no painel do contato (agendar, remarcar, mudar etapa) seguem o fluxo 3 sem sair da conversa.
8. "Devolver ao agente" pede nota opcional, que vai como contexto. O histórico de handoffs é append-only e aparece na linha do tempo (F-ATD-04).
9. Mensagens novas chegam por SSE. Com a conversa rolada para cima, aparece a âncora "N novas mensagens" em vez de pular a rolagem.

### 3. Agendar, remarcar e cancelar

Mutações respondem 202 e o resultado chega por SSE ([Frontend](frontend.md#inbox-em-tempo-real-sse)).

**Agendar**

1. Escolher serviço; a lista de profissionais e unidades filtra pelo serviço.
2. Horários vêm da disponibilidade verificada, com "Disponibilidade de HH:MM". Horário escrito à mão não existe.
3. Buscar contato por nome ou telefone, ou cadastrar com o mínimo (F-CRM-02).
4. "Reservar" gera `Idempotency-Key`. O cartão vira "Verificando na agenda".
5. Resultado:
   - `confirmed`: "Confirmado pelo calendário · verificado às HH:MM". Só aqui a UI oferece "Enviar confirmação ao paciente".
   - Horário tomado na revalidação: "Esse horário acabou de ser ocupado", com a grade atualizada.
   - `failed`: motivo e o que fazer (ex.: "Agenda de {profissional} desconectada. Reconectar").
   - `needs_reconciliation`: "Precisa de conferência", item em Hoje, ações "Conferir de novo no calendário" e "Abrir no Google Calendar". A UI não sugere reservar de novo, para não duplicar evento.

**Remarcar**

1. No agendamento, "Remarcar" abre a mesma escolha de horário.
2. Durante `reschedule_pending`, o cartão mostra os dois horários: o antigo como "Mantido até a confirmação", o novo como "Verificando".
3. Confirmado: o antigo some e a linha do tempo registra a troca. Falhou: "Remarcação não feita. O horário anterior continua valendo". Ambíguo: `needs_reconciliation` como acima.

**Cancelar**

1. "Cancelar" pede motivo (obrigatório) e confirmação. Não existe "excluir".
2. `cancel_pending` até o provedor confirmar; depois "Cancelado". Lembretes futuros do agendamento somem da lista de próximos envios.

Mudar profissional, duração ou unidade passa por Remarcar (F-AGN-04).

### 4. Editar e publicar a configuração do agente

Estados e papéis seguem o [ciclo de vida](configuracoes/ciclo-de-vida.md): `draft`, `candidate`, `approved` e `rejected` são do release; ativo, canary e substituído vêm de `config_deployments`.

```mermaid
flowchart LR
  D[draft<br/>salva por seção] --> S[Simulador com rascunho]
  S --> CA[candidate<br/>Revisar e publicar:<br/>diff + verificações]
  D --> CA
  CA -->|validação ou eval falhou| RJ[rejected<br/>volta a editar o draft]
  CA -->|validação + eval ok| AP[approved]
  AP -->|owner publica, step-up se o gate pede| AC[active vN]
  AP -->|operação inicia canary, opcional| CN[canary<br/>parte das conversas novas]
  CN -->|operação promove, step-up| AC
  CN -->|operação aborta| SU[superseded]
  AC -->|voltar versão, step-up| RB[active vN-1]
```

1. Toda tela com campo versionado (ver [Onde cada configuração é editada](#onde-cada-configuração-é-editada)) edita o rascunho único da clínica. O salvamento é por seção: ao sair de um campo, a seção inteira é enviada com a versão da seção que a tela leu. A tela mostra "Salvo" ou o erro (U10). Os blocos versionados levam o selo "Entra na próxima publicação".
2. Com rascunho aberto, uma barra fixa no rodapé do console mostra "N mudanças não publicadas · há X dias · Testar · Revisar e publicar" para quem pode editar (U9).
3. Duas pessoas no mesmo rascunho: edição em seções diferentes não conflita. Se a mesma seção mudou desde a leitura, a `api` responde 409 com o valor atual e o autor da mudança; a UI mostra os dois lados e pede escolha, sem perder o que foi digitado.
4. Simulador com "Rascunho" selecionado. Trocar para "Publicada" compara comportamento.
5. `/agent/review` gera o candidato a partir das seções do diff que quem publica escolhe ([Candidato](configuracoes/ciclo-de-vida.md)); as demais ficam no rascunho. A tela mostra diff por seção, resultado das verificações automáticas ([evals](agent-runtime.md#evals-e-promotion-gates)) e lista das conversas de Simulador feitas sobre este rascunho ou candidato. Verificação reprovada bloqueia publicar e mostra o caso que falhou. Quando o gate de Simulador se aplica (primeira publicação, mudança em `agent.persona` ou `agent.policy`), Publicar fica desabilitado até existir uma conversa de Simulador sobre este rascunho ou candidato.
6. Publicar pede nota e, quando o gate da seção pede, step-up de MFA (`owner`, ou operação com concessão).
7. Canary é decisão da operação, a partir de um candidato aprovado e antes de publicar. Durante o canary, `/agent` mostra "Em teste em parte das conversas novas" com handoff e erros comparados, só leitura para a clínica. Promover (com step-up) e abortar ficam na aba Agente do admin. O kill switch da clínica continua valendo.
8. Versões: cada uma com autor, nota e diff. "Voltar para esta versão" pede step-up; a `api` revalida as referências e pode recusar com o motivo (profissional arquivado, template reprovado). O rascunho não muda e a tela avisa que ele parte de outra versão.

### 5. Aprovar campanha (P1)

1. `/marketing/campaigns/new`: objetivo, região, serviço elegível, teto. Ao lado, capacidade livre de agenda do serviço, agregada (F-MKT-10). Salvar não gasta nada.
2. "Gerar textos": variantes marcadas "Rascunho gerado por IA", só com fatos aprovados. Termos barrados pelo pacote do conselho aparecem sublinhados com a regra (F-MKT-06, F-CFG-09).
3. Revisão: prévia do anúncio, verba e envelope de gasto, checagem de limites (F-MKT-03). Problema de limite bloqueia aprovar e diz qual limite.
4. "Aprovar revisão N" com step-up. A aprovação fica ligada a essa revisão exata (F-MKT-07).
5. Editar texto, verba, região ou público depois de aprovar invalida a aprovação: selo "Aprovação invalidada por edição" e volta ao passo 3.
6. "Publicar": estado "Publicando" até o provedor responder. Falha de conta, permissão ou política não publica e mostra o motivo (fail closed).
7. Ativa: métricas com "Sincronizado às HH:MM" e marca de defasado; agendamentos e comparecimentos internos em coluna separada do reportado pela Meta (F-MKT-09).
8. "Pausar" na campanha e kill switch geral em Limites de verba.

### 6. Criar clone de voz com consentimento (P1, proposta)

1. `/agent/voice/clone`, com o próprio login de quem cede a voz (maior de 18 anos). O `owner` não grava pela pessoa.
2. Termo de consentimento separado do contrato de trabalho, com finalidade, revogação sem prejuízo, provider nos EUA e aviso de que o agente sempre se declara IA (JUR-26; texto final no JUR-18). Aceite com step-up.
3. Gravar a frase de consentimento (nome, data e finalidade) e depois 1 a 2 minutos de roteiro com números, preços e nomes de procedimento.
4. Estado "Processando" até o provider responder; "Precisa de verificação" ou "Falhou" mostram o motivo.
5. Pronto: prévia em Voz do agente. O `owner` escolhe o clone e publica (step-up).
6. Revogar (a pessoa ou o `owner`), ou a saída da pessoa da equipe: a voz pronta padrão vale na hora e a tela pede para escolher outra voz.

### 7. Do plano da IA ao post publicado (P3, proposta)

1. `/marketing/strategy`: o plano do período, com a hora da última sincronização das métricas. Cada item mostra por que foi proposto e com que números. Com métrica defasada, o plano avisa e não traz aumento de verba.
2. "Aceitar" num item de post abre o rascunho em `/marketing/content/[itemId]`; num item de campanha, abre o briefing do fluxo 5. Recusar pede motivo.
3. Texto e roteiro marcados "Rascunho gerado por IA", só com fatos aprovados. Termo barrado pelo conselho aparece sublinhado com a regra e bloqueia gerar.
4. "Gerar imagem" ou "Gerar vídeo": escolher mídia da biblioteca como referência. A tela mostra o custo estimado e o saldo da franquia antes de confirmar. Estado "Gerando (etapa N de M)".
5. Revisão: prévia no formato do destino. "Refazer" age só na cena ou na legenda escolhida.
6. "Aprovar revisão N". Com avatar, a pessoa retratada recebe o pedido de aceite em `/marketing/avatar`; sem o aceite, o item fica "Aguardando aceite de {nome}".
7. Editar texto, mídia ou destino depois de aprovar invalida a aprovação e volta ao passo 5.
8. "Publicar agora" ou "Agendar". Falha de conta, permissão ou política não publica e mostra o motivo.
9. Publicado: alcance e engajamento com "Sincronizado às HH:MM". "Apagar post" remove no provedor.

## Padrões de estado

| Estado | Quando | Como aparece |
|---|---|---|
| Carregando | Primeira carga de lista ou tela | Skeleton com o formato do conteúdo. Nada aparece antes de 300ms para evitar piscar. Botão em ação mostra progresso e fica desabilitado |
| Pendente assíncrono | Mutação aceita com 202 | Estado "Verificando…"/"Enviando…" no próprio objeto, não spinner de tela. Resultado chega por SSE |
| Vazio de primeiro uso | Nada criado ainda | Uma frase do que a tela faz e a ação para começar (ex.: "Cadastre o primeiro serviço") |
| Vazio por filtro | Filtro sem resultado | "Nada com esses filtros" e "Limpar filtros" |
| Erro | Falha da `api` ou de rede | O que aconteceu, o que fazer, botão de tentar de novo. Mensagem pelo `error.code`, nunca pelo texto da `api`. Erro inesperado mostra o ID da requisição para o suporte. Formulário mantém o que foi digitado |
| Defasado | `data_freshness_at` mais antigo que o limite da projeção (U5) ou provedor sem sincronizar | Selo "Atualizado às HH:MM" sempre; "Desatualizado" em tom warning acima do limite. Origem ausente é "Desconhecido" |
| Tempo real desconectado | `EventSource` caiu | Aviso discreto na barra superior "Reconectando… a tela pode estar desatualizada". Ao voltar, recarrega o que está visível |
| Sem permissão | 403 por papel | "Você não tem acesso a esta área. Fale com {dono}". Sem dados parciais |
| Fora do plano | `PLAN_FEATURE_LOCKED` | O que a função faz, em qual plano está e, para o dono, botão de assinar |
| Conta em ativação | Conta ainda não ativada (`tenants.status = 'onboarding'`, [Modelo de dados](modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)) | Aceito em ACE-07 (10/11/2026). Liberado: `/setup/*`, `/agent/*` (rascunho e Simulador), telas de catálogo em `/settings/*`, `/settings/billing`, `/account`. Hoje, Conversas e Agenda redirecionam para `/setup`. O agente não atende e nada é enviado nem reservado. A `api` não responde `PLAN_INACTIVE` nessas rotas |
| Conta inativa | `PLAN_INACTIVE`: pagamento falhou, conta cancelada ou expirada | Decidido em DEC-32 (10/11/2026; F-COB-01). Tela cheia com o motivo e o próximo passo. Liberado só `/settings/billing`, `/account` e sair |
| Envio bloqueado | Regra de elegibilidade (F-PRV-01) | No composer ou na automação: motivo legível (janela fechada, opt-out, sem consentimento, agendamento cancelado) e alternativa quando existir (usar template) |
| Modo suporte | Operador com concessão | Faixa fixa no topo com escopo e expiração |
| Simulação | Simulador e prévias | Faixa "Simulação: nada é enviado nem reservado" |
| Offline | Navegador sem rede | Faixa "Sem conexão". Composer guarda o texto e não envia |

Regras gerais: confirmação em ação destrutiva ou com efeito externo; toast de desfazer para ação local reversível (marcar como lida, etiqueta); nenhum modal sobre modal; foco volta ao gatilho ao fechar diálogo.

## Design system

Novo. Nenhum token, cor, fonte ou componente da v0 é portado. A paleta e as fontes da v0 (glow-hub-docs `docs/05-ux/paleta.md`) são uma opção a avaliar na definição da marca, não o padrão.

### Identidade visual

A marca do produto novo está em aberto (DEC-03). Glow Hub, marca da v0, não é reusado ([ADR 0005](../adr/0005-codinome-neutro.md)). A marca definitiva tem prazo no início do piloto em staging (M3b). O console é construído com um tema neutro provisório e a marca entra por um arquivo de tema, sem mexer em componente. A decisão de marca precisa entregar:

| Item | Requisito |
|---|---|
| Nome e logotipo | SVG, versão monocromática, versão reduzida para ícone de 32px |
| Cor primária | Escala de 50 a 950 em que o tom de ação passe AA sobre o fundo claro (4.5:1 para texto do botão) |
| Tipografia | Família para a interface (ver abaixo) e, se quiser, uma de display só para site e materiais |
| Tom de voz | Base para os textos de interface e para os pontos de partida da persona |

### Fundações

Três camadas de token, em CSS custom properties expostas ao Tailwind v4 por `@theme`:

| Camada | Exemplo | Quem usa |
|---|---|---|
| Primitivo | `--brand-600`, `--gray-100`, `--amber-700` | Só o arquivo de tema |
| Semântico | `--color-surface`, `--color-text-muted`, `--color-action`, `--color-tone-warning-fg` | Componentes |
| Componente | `--sidebar-width`, `--composer-max-height` | Só quando um componente precisa de valor próprio |

Tokens semânticos mínimos:

| Grupo | Tokens |
|---|---|
| Superfície | `bg`, `surface`, `surface-raised`, `surface-sunken`, `overlay` |
| Texto | `text`, `text-muted`, `text-inverse`, `text-link` |
| Borda e foco | `border`, `border-strong`, `focus-ring` |
| Ação | `action`, `action-hover`, `action-text`, `action-secondary`, `action-danger` |
| Tons de estado | `tone-{neutral,info,success,warning,danger,ai}-{bg,fg,border}` |
| Dados | `chart-1` a `chart-6`, `chart-grid` |

O tom `ai` marca conteúdo e estado da IA (U4) e é distinto de `info`.

**Cor e contraste (AA).** Texto normal ≥ 4.5:1, texto grande ≥ 3:1, borda de campo, ícone informativo e anel de foco ≥ 3:1 contra o vizinho. Cada par `tone-*-fg`/`tone-*-bg` e cada texto sobre cada superfície é verificado por um script no CI que lê o arquivo de tema e falha abaixo do limite. Hex fora do arquivo de tema é barrado por lint.

**Tipografia.** Uma família sans para a interface, com números tabulares e boa cobertura de acentos, auto-hospedada por `next/font` (candidatas a decidir com a marca). Corpo com peso mínimo 400. Base 16px; campos de formulário em 16px no celular para evitar zoom no iOS.

| Token | Tamanho / altura de linha | Uso |
|---|---|---|
| `text-xs` | 12 / 16 | Selos, metadados. Nunca texto corrido |
| `text-sm` | 14 / 20 | Tabelas, listas densas |
| `text-base` | 16 / 24 | Corpo, campos |
| `text-lg` | 18 / 28 | Títulos de seção |
| `text-xl` | 20 / 28 | Título de tela no celular |
| `text-2xl` | 24 / 32 | Título de tela |
| `text-3xl` | 30 / 36 | Números de destaque |

**Espaçamento e forma.** Escala de 4px (4, 8, 12, 16, 24, 32, 48, 64). Margem lateral de 16px no celular. Raio: `sm` 4px, `md` 8px, `lg` 12px, `full`. Três níveis de elevação (raised, overlay, modal).

**Movimento.** Transições CSS de 150 a 250ms. `prefers-reduced-motion` desliga deslocamentos. Sem biblioteca de animação até um caso exigir.

**Dark mode (opcional).** Os tokens semânticos têm variante escura desde o início (`[data-theme="dark"]`), para não acoplar componente a cor clara. Decidido em DEC-39 (10/11/2026): lançar só o tema claro; o escuro entra depois da marca definida e os pares passarem no mesmo script de contraste.

**Ícones.** lucide. Ícone sozinho só com `aria-label` e tooltip.

### Base técnica

| Item | Escolha | Observação |
|---|---|---|
| Estilo | Tailwind v4 com tokens em CSS | Configuração no CSS, sem `tailwind.config` |
| Primitivas | Radix, via shadcn/ui gerado no repositório | Código nosso, gerado do zero pelo CLI e ajustado aos tokens. Nenhum componente vem da v0 |
| Toast | sonner (padrão do shadcn) | |
| Busca global | `cmdk` (componente Command do shadcn) | |
| Gráficos | recharts, com tabela alternativa | |
| Datas | `Intl` e date-fns | Seletor de data nativo onde servir |

Componentes de domínio, compostos sobre a base:

| Componente | Uso |
|---|---|
| `StatusBadge` | Todo estado do [vocabulário](#vocabulário-de-estados): texto, ícone e tom |
| `FreshnessStamp` | "Atualizado às HH:MM" e marca de defasado (U5) |
| `WindowTimer` | Tempo restante da janela de 24h no composer |
| `HandoffCard` | Motivo, resumo, espera, ações Assumir e Devolver |
| `SlotPicker` | Horários verificados, com hora da disponibilidade |
| `AppointmentCard` | Estado da reserva, confirmação de presença, horário antigo em remarcação |
| `DraftBar` | Barra de rascunho não publicado (U9) |
| `PlanGate` | Estados fora do plano e conta inativa |
| `StepUpDialog` | Reautenticação com segundo fator |
| `EmptyState`, `ErrorState` | Padrões de estado |
| `AiMark` | Marca de conteúdo gerado ou enviado pela IA |

Documentação viva dos componentes: proposta de Storybook ou página interna `/_ui` só em ambiente local e staging; escolher no EP-30.

## Acessibilidade

Alvo WCAG 2.2 AA nas telas principais (NFR-13, F-BAS-01). Telas principais: login, ativação, Hoje, Conversas e Conversa, Agenda e Agendar, Agendamento, Contato, Funil, editor do Agente, Simulador, Revisar e publicar, Plano.

| Critério | Como cumprir |
|---|---|
| Teclado (2.1.1) e foco visível (2.4.7, 2.4.11) | Toda ação por teclado; anel de foco por token, nunca escondido por barra fixa (a barra de rascunho e a barra inferior reservam espaço) |
| Alvo de toque (2.5.8) | Mínimo 24px pela norma; 44px para ações primárias no celular (ACE-07) |
| Arraste (2.5.7) | Funil: "Mover para etapa" por menu. Agenda: remarcar por formulário |
| Mensagens de status (4.1.3) | Nova mensagem na conversa aberta anunciada em região `polite`; resultado de agendar e publicar anunciado; contadores da lista não são anunciados a cada mudança |
| Cor (1.4.1) | Estado sempre com texto e ícone |
| Conteúdo não textual (1.1.1) | Áudio com transcrição; imagem do paciente com a descrição gerada como texto alternativo, marcada como gerada por IA; nota de voz do agente mostra o texto falado; ligação mostra o transcrito (proposta) |
| Gráficos | Tabela com os mesmos números, acessível por botão |
| Autenticação acessível (3.3.8) | Colar senha e gerenciador de senhas liberados; sem quebra-cabeça |
| Entrada redundante (3.3.7) | Dado já informado é preenchido (ex.: contato da conversa no Agendar) |
| Formulários (3.3.1, 3.3.3) | Rótulo visível, erro ligado ao campo por `aria-describedby`, resumo de erros no envio |
| Grade da agenda | Visão "Lista" equivalente para leitor de tela e celular |
| Tempo (2.2.1) | O contador da janela de 24h é informativo; sessão não expira no meio de uma digitação sem aviso |

Testes: axe nos testes de ponta a ponta das telas principais no CI; checagem manual com teclado e com leitor de tela (VoiceOver no iOS, NVDA no Windows) antes de cada milestone com tela nova.

Convenções técnicas que evitam quebra (tradução automática do navegador, `min-w-0`) ficam em [Frontend](frontend.md#convenções).

## i18n e textos

- pt-BR primeiro e único no lançamento. Todo texto de interface sai de um catálogo de mensagens desde o primeiro commit, com formato ICU (plurais e variáveis). Proposta de biblioteca: `next-intl`. Outro idioma só sob demanda.
- Sem concatenar frase com variável; sem texto em imagem.
- Data `dd/MM/yyyy`, hora 24h, via `Intl`. Tempo relativo ("há 5 min") sempre com a data e hora absolutas em `title`.
- Horário de agendamento exibido no fuso do agendamento (F-AUT-03). Se o navegador estiver em outro fuso, o horário leva a sigla do fuso.
- Moeda em `Intl.NumberFormat('pt-BR', { currency: 'BRL' })`. Telefone guardado em E.164 e exibido no formato nacional.
- Texto de erro: o que aconteceu, por quê, o que fazer. Sem jargão técnico e sem culpar o usuário.

Glossário de interface (aceito em ACE-06; o nome técnico é do [Modelo de dados](modelo-de-dados.md)):

| Conceito | Rótulo na UI | Evitar |
|---|---|---|
| Pessoa que conversa com a clínica | Contato (paciente, quando já é) | Lead, cliente, misturados na mesma tela |
| Oportunidade | Oportunidade | Card, negócio |
| Handoff | Atendimento pela equipe; ações "Assumir" e "Devolver ao agente" | Transbordo |
| Template | Modelo de mensagem (template) | |
| Janela de 24h | Janela de resposta | |
| Sandbox | Simulador | Playground |
| Policy, persona, catálogo | Configuração do agente | Prompt |
| `needs_reconciliation` | Precisa de conferência | Erro |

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
| Marca (DEC-03) | Nome, logotipo, cor, tipografia e tom de voz do produto novo (dono). Prazo: início do piloto em staging (M3b). Até lá, tema neutro provisório |
| Voz e ligações (DEC-55, DEC-57) | Fase da voz e das ligações (DEC-55); declaração de IA na voz (DEC-57) (dono) |
| Estúdio de conteúdo (DEC-62, DEC-66) | Fase e escopo do P3 e autonomia do estrategista (dono). Telas acima são proposta (ACE-29) |

Itens resolvidos: seções Resolvidas de [Pendências](../pendencias/README.md).
