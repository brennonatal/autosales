# Visão da plataforma

O que a plataforma faz, para quem, com quais princípios e em que ponto estamos. Ponto de entrada para quem chega ao projeto.

A plataforma nova (`autosales`) é feita do zero: domínio, modelo de dados, interface, configuração e agente. O Glow Hub é a v0. Ele serve de referência de capacidades e ensina pelos incidentes. Não há migração de dados da v0 ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md)).

## Problema

Clínicas de estética recebem leads pelo WhatsApp, muitos vindos de anúncios, e perdem boa parte deles por demora na resposta ou por falta de acompanhamento (repositório privado `glow-hub-docs`, `docs/01-produto/visao-geral.md`).

A equipe da clínica também não tem uma visão única do caminho do lead: conversa, agenda, funil e origem ficam em ferramentas soltas.

## Solução

A v0 já tem agente no WhatsApp que atende, qualifica e agenda, CRM automático e painel da equipe. Marketing está parcial. Situação de cada parte em [Superfícies](#superfícies).

Alvo da plataforma (PRD): um SaaS multi-tenant que cobre a jornada externa da clínica, do primeiro contato ao comparecimento:

- Um agente de IA atende o paciente em segundos, tira dúvidas administrativas, qualifica e agenda. Só confirma depois da verificação na agenda real (alvo, PRD invariante 1).
- Um CRM se atualiza sozinho a partir das conversas e dos agendamentos.
- A equipe assume conversas quando precisa e acompanha agenda, funil e resultados em um console.
- Marketing supervisionado: a IA propõe, a clínica aprova, a plataforma executa só o que foi aprovado (alvo, PRD seção 9).

A operação clínica interna (anamnese estruturada, prontuário além da evolução por atendimento, estoque) fica fora; a evolução clínica mínima entra no P1 (DEC-38). Ver [Escopo e fases](escopo-e-fases.md#fora-de-escopo).

O que cada ator consegue fazer, por fase, está no [Catálogo de features](../02-requisitos/catalogo-de-features.md).

## Papel da v0

| Papel | O que significa | Onde está |
|---|---|---|
| Referência de features | As capacidades que as clínicas usam hoje são insumo do catálogo, não gate. Vale a capacidade, não tela, rota, nome, schema ou comportamento | [Catálogo de features](../02-requisitos/catalogo-de-features.md), [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md) |
| Lições | Incidentes e armadilhas viram requisito ou regra de desenho | [Operação e lições](../01-estado-atual/operacao-e-licoes.md), [Dívidas e riscos](../01-estado-atual/dividas-e-riscos.md) |

Não entram no desenho por "ser como hoje": nomes de tabela, coluna ou status da v0, tokens, cores, fontes, componentes, rotas, slugs e o menu atual. A pasta [01-estado-atual](../01-estado-atual/arquitetura-atual.md) descreve a v0 como referência, não como base do desenho.

## Para quem

Clínicas de estética no Brasil que captam pacientes pelo WhatsApp e por anúncios.

| Ator (PRD 1.1) | Papel | Superfície | Acesso no alvo |
|---|---|---|---|
| Dono da clínica (`clinic_owner`) | Configura clínica, agente, conexões, planos e aprova campanhas | Console | membership `owner` |
| Equipe da clínica (`clinic_staff`) | Assume conversas, cuida da agenda, registra comparecimento | Console | membership `staff` ou `read_only` |
| Paciente (`patient_contact`) | Pede informação, agenda, remarca, cancela | WhatsApp, chat web | sem login |
| Operação da plataforma (`platform_operator`) | Onboarding, suporte, conexões, pagamentos. Sem acesso irrestrito a conteúdo de saúde | Admin da plataforma | `platform_roles` + `support_grants` por tenant (papel `platform_support_scoped` do PRD 10.1) |

Atores lógicos do sistema (`sales_agent`, `marketing_agent`, `system_worker`) estão no [PRD, seção 1.1](../02-requisitos/system-prd/01-fronteiras-e-atores.md#11-atores). Modelo de acesso: [Dados e tenancy](../03-arquitetura/dados-e-tenancy.md#acesso-de-plataforma) e [Segurança e LGPD](../03-arquitetura/seguranca-e-lgpd.md).

## Princípios de produto

Vêm das invariantes do PRD (seção 0) e das decisões de produto já tomadas na v0 (repositório privado `glow-hub-docs`, `docs/01-produto/decisoes.md`). As decisões da v0 valem como decisão de produto, não como forma de implementar.

| Princípio | Origem |
|---|---|
| O agente só diz "agendado" depois que a agenda confirmou | PRD, invariante 1. No Glow Hub: datas e horários só vêm das ferramentas |
| A IA propõe; efeitos (agenda, contato, anúncio, consentimento) passam por tools tipadas e políticas determinísticas | PRD, invariantes 2 e 6 |
| Fronteira administrativa: sem diagnóstico, prescrição ou triagem. Pergunta clínica vai para uma pessoa habilitada | PRD, seção 1.3 |
| Nada de saúde vinculado a pessoa sai para plataformas de anúncio | PRD, invariante 3 |
| Isolamento por tenant em toda leitura e escrita; acesso cruzado falha por padrão | PRD, invariante 4. No Glow Hub: RLS por `clinic_id` |
| Todo evento externo e toda mutação crítica são idempotentes | PRD, invariante 5 |
| Consentimento, opt-out e janela de 24h são checados no envio, fora do modelo | PRD, invariante 8 |
| Comparecimento só com fonte confiável | PRD, invariante 7 |
| Só WhatsApp Cloud API oficial, sem QR code | Glow Hub |
| Publicidade em saúde: sem promessa de resultado, sem "promoção", "desconto" ou "oferta", sem antes e depois por IA. Vale para todo conteúdo gerado no P3, que também não usa imagem de paciente | Glow Hub, regras dos conselhos profissionais |
| Declarar-se assistente virtual quando perguntado: piso global `when_asked`, em modo restrict (a clínica só aperta). Decisão do dono sujeita a aval jurídico (DEC-15, 10/11/2026; aval na JUR-35) | Glow Hub (decisão vale para uma das clínicas; a outra tem configuração diferente). DEC-15 |
| Marketing com autonomia progressiva: começa em L0, só sugestões (`marketing.autonomy_level`), e sobe até L3 por política. L4 proibido | Glow Hub e PRD, seção 9.2 |
| Instruções do agente sob controle direto, sem base de conhecimento por upload | Glow Hub |
| Web responsiva, sem app nativo. Assinatura pela web | Glow Hub |
| Vender por fases, uma coisa de cada vez | Glow Hub, benchmarks |

Os conflitos entre o PRD v1.0 e as decisões do Glow Hub foram resolvidos no PRD v1.1 (ACE-01); a origem de cada um está na coluna Ref. de [Pendências](../pendencias/README.md).

## Superfícies

```mermaid
flowchart LR
  P[Paciente] --> WA[Agente no WhatsApp]
  P --> CW[Chat web / widget]
  WA --> CORE[Plataforma autosales]
  CW --> CORE
  E[Equipe da clínica] --> CON[Console da clínica]
  CON --> CORE
  O[Operação da plataforma] --> ADM[Admin da plataforma]
  ADM --> CORE
  CON --> MKT[Marketing supervisionado]
  MKT --> CORE
  CORE --> GC[Google Calendar]
  CORE --> META[Meta: WhatsApp, Ads, CAPI]
```

| Superfície | O que é | Situação |
|---|---|---|
| Agente no WhatsApp | Atendimento, qualificação, agendamento, handoff, reengajamento de lead e follow-ups. Texto, áudio, imagem e PDF. Proposta: responde por nota de voz e atende ligações (fases em DEC-55; [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)) | v0 em produção: conversa e ferramentas no n8n; reengajamento, follow-ups e aviso de handoff em edge functions + pg_cron. Novo: desenhado do zero no backend. Ver [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Chat web | Sandbox para a clínica testar o agente e, depois, widget para o site da clínica | Não existe hoje. Proposta no PRD |
| Console da clínica | Operar: Hoje, Conversas, Agenda, Funil, Contatos. Gerir: Resultados, Marketing, Agente, Configurações | v0 em produção (Lovable), com outra organização de telas. Novo: arquitetura de informação e design system do zero em Next.js. Ver [UX e interface](../03-arquitetura/ux-e-interface.md) e [Frontend](../03-arquitetura/frontend.md) |
| Admin da plataforma | Clínicas, saúde operacional, acessos de suporte, pagamentos, evals | v0 em produção (projeto Lovable separado). Novo: área do mesmo app `web` |
| Marketing supervisionado | Métricas de anúncios, sugestões, briefing, aprovação e publicação com teto de verba | Parcial: Gestão de Tráfego existe, sem sync agendado. Ver [Escopo e fases](escopo-e-fases.md) |
| Estúdio de conteúdo (P3, proposta) | Agente estrategista que propõe campanhas a partir das métricas, geração de imagem e de vídeo com a mídia própria da clínica, edição de vídeo (corte, legenda, trilha, proporções, capa e kit de marca), avatar do profissional com consentimento e posts em Instagram e Facebook, sempre com aprovação | Não existe na v0. [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md), [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md); fase em DEC-62 |

Telas do produto novo: [UX e interface](../03-arquitetura/ux-e-interface/inventario-de-telas.md). Telas e funções da v0, só como referência: [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md).

## Marca e codinome

| Nome | Onde aparece | Observação |
|---|---|---|
| Marca do produto novo | UI, site, contratos | Em aberto (DEC-03). Prazo: início do piloto em staging (PROJ-3b); até lá, tema neutro provisório. Domínio provisório neutro, congelado até depois do PROJ-3 (DEC-04, 10/11/2026; nome em VER-54). O design system recebe a marca por um arquivo de tema ([UX e interface](../03-arquitetura/ux-e-interface/design-system.md#identidade-visual)) |
| Glow Hub | UI, site e contratos da v0 | Marca da v0. Nasceu como white-label da Clara Atende; por isso a v0 usa `patients` e `doctors`. Não é reusado na marca nova (DEC-03, 10/11/2026) |
| `autosales` | Código, pacotes, serviços, recursos GCP | Codinome neutro, independente da marca. Ver [ADR 0005](../adr/0005-codinome-neutro.md) |
| Clinic Autopilot | Título do rascunho do PRD | Nome antigo do documento. Não usar |

O nome e a personalidade do agente são escolhidos por cada clínica.

## Onde estamos e para onde vamos

Em 08/11/2026 a v0 (Glow Hub) tem 2 clínicas em produção (desde 07/07/2026 e 27/10/2026), com o agente rodando em um workflow n8n por clínica, dados e lógica no Supabase e painel no Lovable ([Arquitetura atual](../01-estado-atual/arquitetura-atual.md)). Funciona, mas cada correção precisa ser replicada por workflow, tokens ficam em texto puro no banco e uma queda do agente de 24 a 26/10/2026 passou sem alerta ([Dívidas e riscos](../01-estado-atual/dividas-e-riscos.md)).

O alvo é uma plataforma nova, construída do zero neste monorepo sobre GCP: modelo de dados próprio ([Modelo de dados](../03-arquitetura/modelo-de-dados.md)), configuração versionada em releases ([Configurações](../03-arquitetura/configuracoes.md)), interface nova ([UX e interface](../03-arquitetura/ux-e-interface.md)), backend Python/FastAPI em monólito modular e console em Next.js ([Visão geral da arquitetura](../03-arquitetura/visao-geral.md), [ADR 0001](../adr/0001-migracao-total-para-gcp.md)). Não há migração de dados da v0: a clínica piloto (estética) entra por onboarding normal, e as clínicas da v0 entram depois pelo mesmo caminho ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). O P0 técnico é o mínimo para a clínica piloto operar; o resto vem no lançamento público ou depois (DEC-46, 10/11/2026; [Catálogo de features](../02-requisitos/catalogo-de-features.md), [Roadmap](../05-planejamento/roadmap.md)).
