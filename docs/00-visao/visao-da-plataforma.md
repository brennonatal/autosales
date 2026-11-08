# Visão da plataforma

O que a plataforma faz, para quem, com quais princípios e em que ponto estamos. Ponto de entrada para quem chega ao projeto.

## Problema

Clínicas de estética recebem leads pelo WhatsApp, muitos vindos de anúncios, e perdem boa parte deles por demora na resposta ou por falta de acompanhamento (repositório privado `glow-hub-docs`, `docs/01-produto/visao-geral.md`).

A equipe da clínica também não tem uma visão única do caminho do lead: conversa, agenda, funil e origem ficam em ferramentas soltas.

## Solução

Hoje o Glow Hub já tem agente no WhatsApp que atende, qualifica e agenda, CRM automático e painel da equipe. Marketing está parcial. Situação de cada parte em [Superfícies](#superfícies).

Alvo da plataforma (PRD): um SaaS multi-tenant que cobre a jornada externa da clínica, do primeiro contato ao comparecimento:

- Um agente de IA atende o paciente em segundos, tira dúvidas administrativas, qualifica e agenda. Só confirma depois da verificação na agenda real (alvo, PRD invariante 1).
- Um CRM se atualiza sozinho a partir das conversas e dos agendamentos.
- A equipe assume conversas quando precisa e acompanha agenda, funil e resultados em um console.
- Marketing supervisionado: a IA propõe, a clínica aprova, a plataforma executa só o que foi aprovado (alvo, PRD seção 9).

A operação clínica interna (prontuário, anamnese, estoque) fica fora. Ver [Escopo e fases](escopo-e-fases.md#fora-de-escopo).

## Para quem

Clínicas de estética no Brasil que captam pacientes pelo WhatsApp e por anúncios.

| Ator (PRD 1.1) | Papel | Superfície | Acesso no alvo |
|---|---|---|---|
| Dono da clínica (`clinic_owner`) | Configura clínica, agente, conexões, planos e aprova campanhas | Console | membership `owner` |
| Equipe da clínica (`clinic_staff`) | Assume conversas, cuida da agenda, registra comparecimento | Console | membership `staff` ou `read_only` |
| Paciente (`patient_contact`) | Pede informação, agenda, remarca, cancela | WhatsApp, chat web | sem login |
| Operação da plataforma (`platform_operator`) | Onboarding, suporte, conexões, pagamentos. Sem acesso irrestrito a conteúdo de saúde | Admin da plataforma | `platform_roles` + `support_grants` por tenant (papel `platform_support_scoped` do PRD 10.1) |

Atores lógicos do sistema (`sales_agent`, `marketing_agent`, `system_worker`) estão no [PRD, seção 1.1](../02-requisitos/system-prd.md). Modelo de acesso: [Dados e tenancy](../03-arquitetura/dados-e-tenancy.md#identity-configuração-e-políticas) e [Segurança e LGPD](../03-arquitetura/seguranca-e-lgpd.md).

## Princípios de produto

Vêm das invariantes do PRD (seção 0) e das decisões já tomadas no Glow Hub (repositório privado `glow-hub-docs`, `docs/01-produto/decisoes.md`).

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
| Publicidade em saúde: sem promessa de resultado, sem "promoção", "desconto" ou "oferta", sem antes e depois por IA | Glow Hub, regras dos conselhos profissionais |
| Declarar-se assistente virtual quando perguntado é configuração da persona por clínica. Proposta: padrão é declarar. Piso global em aberto | Glow Hub (decisão vale para uma das clínicas; a outra tem configuração diferente). D4 da [Revisão do PRD](../02-requisitos/revisao-do-prd.md#decisões-pendentes-do-dono-do-produto) |
| Marketing com autonomia progressiva: a Gestão de Tráfego começa só com sugestões (`autopilot_enabled=false`) e sobe de nível L0 a L3 por política. L4 proibido | Glow Hub e PRD, seção 9.2 |
| Instruções do agente sob controle direto, sem base de conhecimento por upload | Glow Hub |
| Web responsiva, sem app nativo. Assinatura pela web | Glow Hub |
| Vender por fases, uma coisa de cada vez | Glow Hub, benchmarks |

Conflitos entre o PRD e as decisões do Glow Hub estão listados em [Revisão do PRD](../02-requisitos/revisao-do-prd.md).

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
| Agente no WhatsApp | Atendimento, qualificação, agendamento, handoff, reengajamento de lead e follow-ups. Texto, áudio, imagem e PDF | Em produção: conversa e ferramentas no n8n; reengajamento, follow-ups e aviso de handoff em edge functions + pg_cron. Será reescrito no backend. Ver [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Chat web | Sandbox para a clínica testar o agente e, depois, widget para o site da clínica | Não existe hoje. Proposta no PRD |
| Console da clínica | Conversas, agenda, CRM, clientes, especialistas, Meu Agente, templates, relatórios | Em produção (Lovable). Será reescrito em Next.js. Ver [Frontend](../03-arquitetura/frontend.md) |
| Admin da plataforma | Clínicas, pagamentos, usuários, agentes, onboarding, conexões | Em produção (projeto Lovable separado). Passa a ser uma área do mesmo app `web` |
| Marketing supervisionado | Métricas de anúncios, sugestões, briefing, aprovação e publicação com teto de verba | Parcial: Gestão de Tráfego existe, sem sync agendado. Ver [Escopo e fases](escopo-e-fases.md) |

Lista de telas e funções atuais: [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md).

## Marca e codinome

| Nome | Onde aparece | Observação |
|---|---|---|
| Glow Hub | UI, site, contratos, docs de produto | Marca comercial atual. Nasceu como white-label da Clara Atende; por isso as tabelas legadas usam `patients` e `doctors` |
| `autosales` | Código, pacotes, serviços, recursos GCP | Codinome neutro. Ver [ADR 0005](../adr/0005-codinome-neutro.md) |
| Clinic Autopilot | Título do rascunho do PRD | Nome antigo do documento. Não usar |

O nome e a personalidade do agente são escolhidos por cada clínica.

## Onde estamos e para onde vamos

Em 08/11/2026 o Glow Hub tem 2 clínicas em produção (desde 07/07/2026 e 27/10/2026), com o agente rodando em um workflow n8n por clínica, dados e lógica no Supabase e painel no Lovable ([Arquitetura atual](../01-estado-atual/arquitetura-atual.md)). Funciona, mas cada correção precisa ser replicada por workflow, tokens ficam em texto puro no banco e uma queda do agente de 24 a 26/10/2026 passou sem alerta ([Dívidas e riscos](../01-estado-atual/dividas-e-riscos.md)). O alvo é a plataforma do PRD construída do zero neste monorepo, sobre GCP: backend Python/FastAPI em monólito modular, console em Next.js, agente configurável por política e persona versionadas em vez de um workflow por clínica ([Visão geral da arquitetura](../03-arquitetura/visao-geral.md), [ADR 0001](../adr/0001-migracao-total-para-gcp.md)). A migração é por clínica, sem dual-write, e Supabase e n8n são desligados ao fim ([Estratégia de migração](../05-migracao/estrategia.md)). Antes de qualquer funcionalidade nova, a plataforma precisa cobrir o que as clínicas já usam ([Matriz de paridade](../02-requisitos/matriz-de-paridade.md), [Roadmap](../06-planejamento/roadmap.md)).
