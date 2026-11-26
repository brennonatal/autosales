# Catálogo de features

Catálogo funcional da plataforma nova (`autosales`). Diz o que cada ator consegue fazer, em que fase, quais requisitos do [System PRD](system-prd.md) a feature cobre e se a v0 (Glow Hub), usada como referência, já tem a capacidade.

Estado: **oficial** (ACE-08, 10/11/2026), com as fases ajustadas pelo DEC-46 ([decisões resolvidas](../pendencias/resolvidas/decisoes.md)). Base: [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md) e [ADR 0021](../adr/0021-sem-migracao-da-v0.md).

## Como ler

O produto é desenhado do zero a partir dos problemas das clínicas ([Visão](../00-visao/visao-da-plataforma.md), [PRD](system-prd.md)). As telas, rotas, nomes e tabelas da v0 não são referência de desenho. A v0 entra de duas formas:

| Papel da v0 | Onde aparece aqui |
|---|---|
| Referência de features | Coluna "v0" e a [referência da v0](#referência-da-v0). As capacidades da v0 são insumo do catálogo, não piso nem gate. Tela, nome e schema da v0 não são copiados |
| Lições | Requisitos embutidos nas features (ex.: teto no buffer, histórico de handoff append-only, sync de templates). Fonte: [Operação e lições](../01-estado-atual/operacao-e-licoes.md) |

Onde cada feature vive:

| Assunto | Documento |
|---|---|
| Telas, navegação e fluxos | [UX e interface](../03-arquitetura/ux-e-interface.md) |
| O que é configurável e como versiona | [Configurações](../03-arquitetura/configuracoes.md) |
| Entidades e estados | [Modelo de dados](../03-arquitetura/modelo-de-dados.md) |
| Comportamento do agente | [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Ordem e esforço | [Roadmap](../05-planejamento/roadmap.md) e [Planejamento](../05-planejamento/README.md) |

### Legenda

**ID:** `F-<DOM>-NN`. Os códigos de domínio não repetem os do PRD com `SYS-`.

**Ator**

| Valor | Quem | Papel no alvo |
|---|---|---|
| Dono | Dono da clínica | `owner` |
| Equipe | Equipe da clínica | `staff` |
| Leitura | Membro só leitura | `read_only` |
| Paciente | Contato externo, sem login | — |
| Operação | Operação da plataforma | `platform_support_scoped` e papéis de plataforma |
| Sistema | Agente ou worker agindo sozinho | `sales_agent`, `marketing_agent`, `system_worker` (PRD 1.1) |

**Fase** (alinhada a [Escopo e fases](../00-visao/escopo-e-fases.md) e ao [Roadmap](../05-planejamento/roadmap.md)). Cada fase é uma iniciativa do [Planejamento](../05-planejamento/README.md#iniciativas-projetos-e-milestones), com o mesmo nome.

| Valor | Iniciativa | Projetos |
|---|---|---|
| Fundação | `INI-1` | PROJ-0d (design) e PROJ-0 |
| P0 técnico | `INI-2` | PROJ-1, PROJ-2, PROJ-3a |
| Piloto | `INI-3` | PROJ-3b |
| P0 lançamento | `INI-4` | PROJ-4 |
| P1 | `INI-5` | PROJ-5 |
| P2 | `INI-6` | PROJ-6 |
| P3 | `INI-7` | PROJ-7 (proposta, DEC-62) |

Critério de fase (DEC-46, 10/11/2026): P0 técnico é o mínimo para a clínica piloto operar (canal, agente, agenda, CRM básico, inbox, configuração mínima). Piloto tem só o que se usa no onboarding e go-live da clínica piloto: controles de ativação e prontidão operacional e jurídica. O resto vai para P0 lançamento ou depois. Ter a capacidade na v0 não define fase nem bloqueia o go-live. O marcador `*` (uso a confirmar na v0, VER-06) deixou de ser usado: esses itens foram para P0 lançamento. Os IDs `DEC-*`, `ACE-*`, `JUR-*`, `VER-*` e `VAL-*` estão em [Pendências](../pendencias/README.md), que vale para o status.

**PRD:** IDs `SYS-*`, `NFR-*` ou seção. "—" quando o PRD não cobre.

**v0:** "Sim" quando a v0 tem a capacidade, "Parcial" quando tem em parte, "Novo" quando não tem. É só referência: não é gate de paridade nem bloqueia o go-live (DEC-46). Descrição em [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md).

## Problemas que o produto resolve

Ponto de partida do desenho. Derivado da [Visão](../00-visao/visao-da-plataforma.md#problema) e das seções 1 e 3 do PRD.

| # | Problema da clínica | Domínios |
|---|---|---|
| PB-1 | Lead espera resposta e esfria, inclusive fora do horário | Agente de IA, Atendimento |
| PB-2 | Conversa não vira consulta marcada na agenda real | Agente de IA, Agenda |
| PB-3 | Paciente marcado falta | Agenda, Automações, Pagamentos e financeiro |
| PB-4 | Lead some por falta de acompanhamento | Automações, Contatos e CRM |
| PB-5 | A clínica não sabe de onde vêm os pacientes nem o que converte | Analytics, Marketing |
| PB-6 | A clínica precisa controlar o que a IA diz e faz, com segurança jurídica | Configuração, Agente de IA, Privacidade |
| PB-7 | Anúncio gasta verba sem controle e pode expor dado de paciente | Marketing |
| PB-8 | A plataforma precisa operar e cobrar muitas clínicas com pouca gente | Onboarding, Conta e cobrança, Administração |
| PB-9 | Depois do procedimento, o paciente não recebe a orientação no tempo certo e a equipe responde as mesmas dúvidas toda vez | Documentos e prontuário, Agente de IA |
| PB-10 | A clínica não tem tempo nem equipe para produzir conteúdo e campanha com regularidade, e depende de agência | Conteúdo, Marketing |

## Mapa de domínios

```mermaid
flowchart LR
  P[Paciente] --> IAG[Agente de IA]
  IAG --> ATD[Atendimento]
  IAG --> AGN[Agenda]
  IAG --> CRM[Contatos e CRM]
  AUT[Automações] --> P
  CFG[Configuração da clínica] --> IAG
  CFG --> AUT
  AGN --> ANL[Analytics]
  CRM --> ANL
  MKT[Marketing] --> CRM
  CNT[Conteúdo] --> MKT
  PRV[Privacidade e compliance] -.checa.-> AUT
  PRV -.checa.-> ATD
  ONB[Onboarding] --> CFG
  OPS[Administração da plataforma] --> ONB
  COB[Conta e cobrança] -.libera.-> CFG
  IAG --> FIN[Pagamentos e financeiro]
  FIN --> AGN
  AGN --> DOC[Documentos e prontuário]
  DOC --> P
  IAG -.lê enviados.-> DOC
  EQP[Equipe e acesso] -.autoriza.-> ATD
```

## Domínios

Um arquivo por domínio ou por par de domínios vizinhos. Os IDs `F-*` não mudam de arquivo para arquivo: o código do domínio diz onde a feature está.

| Domínio | Arquivo | Features | Problemas |
|---|---|---|---|
| [Atendimento](catalogo-de-features/atendimento.md#atendimento-atd) (`ATD`) | `atendimento.md` | 17 | PB-1, PB-3 |
| [Agente de IA](catalogo-de-features/agente-de-ia.md#agente-de-ia-iag) (`IAG`) | `agente-de-ia.md` | 17 | PB-1, PB-2 |
| [Agenda](catalogo-de-features/agenda.md#agenda-agn) (`AGN`) | `agenda.md` | 11 | PB-2, PB-3 |
| [Contatos e CRM](catalogo-de-features/crm-e-automacoes.md#contatos-e-crm-crm) (`CRM`) | `crm-e-automacoes.md` | 7 | PB-4, PB-5 |
| [Automações e relacionamento](catalogo-de-features/crm-e-automacoes.md#automações-e-relacionamento-aut) (`AUT`) | `crm-e-automacoes.md` | 9 | PB-3, PB-4 |
| [Marketing](catalogo-de-features/marketing-e-conteudo.md#marketing-mkt) (`MKT`) | `marketing-e-conteudo.md` | 14 | PB-5, PB-7 |
| [Conteúdo](catalogo-de-features/marketing-e-conteudo.md#conteúdo-cnt) (`CNT`) | `marketing-e-conteudo.md` | 9 | PB-10 |
| [Analytics](catalogo-de-features/analytics.md#analytics-anl) (`ANL`) | `analytics.md` | 8 | PB-5 |
| [Configuração da clínica](catalogo-de-features/configuracao-da-clinica.md#configuração-da-clínica-cfg) (`CFG`) | `configuracao-da-clinica.md` | 15 | PB-6 |
| [Pagamentos e financeiro](catalogo-de-features/pagamentos-e-documentos.md#pagamentos-e-financeiro-fin) (`FIN`) | `pagamentos-e-documentos.md` | 10 | PB-3 |
| [Documentos e prontuário](catalogo-de-features/pagamentos-e-documentos.md#documentos-e-prontuário-doc) (`DOC`) | `pagamentos-e-documentos.md` | 6 | PB-9 |
| [Onboarding](catalogo-de-features/conta-equipe-e-onboarding.md#onboarding-onb) (`ONB`) | `conta-equipe-e-onboarding.md` | 4 | PB-8 |
| [Equipe e acesso](catalogo-de-features/conta-equipe-e-onboarding.md#equipe-e-acesso-eqp) (`EQP`) | `conta-equipe-e-onboarding.md` | 4 | — |
| [Conta e cobrança](catalogo-de-features/conta-equipe-e-onboarding.md#conta-e-cobrança-cob) (`COB`) | `conta-equipe-e-onboarding.md` | 6 | PB-8 |
| [Privacidade e compliance](catalogo-de-features/privacidade-e-compliance.md#privacidade-e-compliance-prv) (`PRV`) | `privacidade-e-compliance.md` | 9 | PB-6 |
| [Administração da plataforma](catalogo-de-features/plataforma-e-console.md#administração-da-plataforma-ops) (`OPS`) | `plataforma-e-console.md` | 7 | PB-8 |
| [Base do console](catalogo-de-features/plataforma-e-console.md#base-do-console-bas) (`BAS`) | `plataforma-e-console.md` | 3 | — |

A [cobertura do PRD](catalogo-de-features/cobertura-do-prd.md) liga cada requisito `SYS-*` às features que o atendem.

## Referência da v0

As capacidades da v0 estão em [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md). Servem de insumo para este catálogo, sem piso nem gate ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Capacidades da v0 sem feature aqui: desenho de agente no n8n e infraestrutura Supabase, sem capacidade própria para o usuário ([ADR 0018](../adr/0018-substituicao-do-n8n.md), [ADR 0001](../adr/0001-migracao-total-para-gcp.md)); WhatsApp por QR code, que contradiz "só API oficial" ([Visão, princípios](../00-visao/visao-da-plataforma.md#princípios-de-produto)). O simulador financeiro da v0 ficou fora ([F-ANL-08](catalogo-de-features/analytics.md#analytics-anl), DEC-54). A geração de prompt da v0 é coberta pela publicação ([F-CFG-10](catalogo-de-features/configuracao-da-clinica.md#configuração-da-clínica-cfg)) e o painel D-1 pela fila de trabalho ([F-ATD-16](catalogo-de-features/atendimento.md#atendimento-atd)). CPF, RG e endereço ficam fora do schema (JUR-05, [F-CRM-02](catalogo-de-features/crm-e-automacoes.md#contatos-e-crm-crm)). A v0 não tem resposta por voz do agente, clone de voz nem ligação.
