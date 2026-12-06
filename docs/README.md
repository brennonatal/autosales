# autosales: documentação

Plataforma SaaS para clínicas de estética. Um agente de IA atende o paciente no WhatsApp, qualifica, tira dúvidas e agenda com confirmação na agenda real. A equipe acompanha conversas, agenda, CRM e marketing em um console. `autosales` é o codinome técnico ([ADR-0005](adr/0005-codinome-neutro.md)). **Glow Hub** é a marca da v0; a marca do produto novo está em aberto.

**Estado atual vs. alvo.** O Glow Hub é a v0: roda com 2 clínicas em produção sobre painel Lovable (TanStack Start), Supabase (Postgres, Auth, edge functions, Realtime) e um workflow n8n por clínica ([arquitetura atual](01-estado-atual/arquitetura-atual.md)). O alvo é uma plataforma nova feita do zero neste monorepo: domínio, modelo de dados, interface, configuração e agente desenhados sem herdar nomes, schema ou telas da v0 ([ADR 0020](adr/0020-plataforma-do-zero-com-piso-de-features.md)). A v0 é referência: capacidades, comportamento e lições informam o catálogo e o desenho, sem piso nem paridade ([ADR 0021](adr/0021-sem-migracao-da-v0.md)). Stack: backend Python/FastAPI em monolito modular com workers, frontend Next.js e infra 100% GCP (Cloud Run, Cloud SQL, Cloud Tasks, Identity Platform) em `southamerica-east1`. Não há migração de dados da v0: a clínica piloto (estética) entra por onboarding normal, e as clínicas da v0 entram pelo mesmo onboarding, como qualquer cliente ([ADR 0021](adr/0021-sem-migracao-da-v0.md)). Estado desta documentação: **11/11/2026**. Nenhum código foi escrito ainda.

> **Decisões, aceites e verificações em aberto estão num lugar só: [Pendências](pendencias/README.md).** O que cada uma trava está no frontmatter dos milestones (`blocked_by`). Item novo entra lá primeiro.

## Por onde começar

| Quero entender... | Leia |
|---|---|
| Todos os componentes numa página só (visual) | [Mapa do sistema](mapa-do-sistema.html). Resumo dos docs abaixo; ao mudar o plano, atualize o mapa junto |
| O que preciso decidir ou verificar | [Pendências](pendencias/README.md) |
| O que já foi decidido (e onde está registrado) | `pendencias/resolvidas/`, um arquivo por tipo ([Pendências](pendencias/README.md)) |
| O que é a plataforma e para onde vai | [Visão da plataforma](00-visao/visao-da-plataforma.md) e [Escopo e fases](00-visao/escopo-e-fases.md) |
| Por que a plataforma é feita do zero e qual o papel do Glow Hub | [ADR 0020](adr/0020-plataforma-do-zero-com-piso-de-features.md) |
| O que o produto novo faz, por ator e fase | [Catálogo de features](02-requisitos/catalogo-de-features.md) |
| Como o Glow Hub (v0) funciona hoje, como referência | [Arquitetura atual](01-estado-atual/arquitetura-atual.md) e [Funcionalidades atuais](01-estado-atual/funcionalidades-atuais.md) |
| O comportamento esperado do sistema | [System PRD](02-requisitos/system-prd.md) |
| Como o sistema novo se organiza | [Arquitetura alvo](03-arquitetura/visao-geral.md) e [Backend e módulos](03-arquitetura/backend-e-modulos.md) |
| Tabelas, colunas e estados do sistema novo | [Modelo de dados](03-arquitetura/modelo-de-dados.md) |
| O que a clínica configura e como versiona | [Configurações](03-arquitetura/configuracoes.md) |
| Telas, navegação, fluxos e design system | [UX e interface](03-arquitetura/ux-e-interface.md) |
| Como o agente roda sem n8n | [Agent runtime](03-arquitetura/agent-runtime.md) |
| O que sobe no GCP e quanto custa | [Topologia no GCP](04-infra/gcp-topologia.md) e [Custos](04-infra/custos.md) |
| Como o repositório e o deploy funcionam | [Monorepo](04-infra/monorepo.md) e [Ambientes e deploy](04-infra/ambientes-e-deploy.md) |
| O que a v0 ensinou e como o desenho evita | [Operação e lições](01-estado-atual/operacao-e-licoes.md) e [Dívidas e riscos](01-estado-atual/dividas-e-riscos.md) |
| O que vem primeiro | [Roadmap](05-planejamento/roadmap.md) e [Planejamento](05-planejamento/README.md) (iniciativas, projetos `PROJ-*` e milestones `MS-*`; cada milestone tem um arquivo na pasta do projeto) |
| Como o trabalho é operado no Linear | [Linear](05-planejamento/linear.md) (proposta) |
| Por que algo foi decidido | [ADRs](adr/README.md) |
| Levantamentos datados (preços, fornecedores, alternativas, síntese da discovery) | [Pesquisas](pesquisa/README.md) |

## Índice

**00 Visão**
- [Visão da plataforma](00-visao/visao-da-plataforma.md)
- [Glossário](00-visao/glossario.md)
- [Escopo e fases](00-visao/escopo-e-fases.md)

**01 Estado atual (Glow Hub, v0: referência, não base do desenho)**
- [Arquitetura atual](01-estado-atual/arquitetura-atual.md)
- [Funcionalidades atuais](01-estado-atual/funcionalidades-atuais.md)
- [Dados atuais](01-estado-atual/dados-atuais.md)
- [Operação e lições](01-estado-atual/operacao-e-licoes.md)
- [Dívidas e riscos](01-estado-atual/dividas-e-riscos.md)

**02 Requisitos**
- [System PRD](02-requisitos/system-prd.md), um arquivo por seção em [`system-prd/`](02-requisitos/system-prd/) (documento vivo: é corrigido conforme o escopo é acertado; v1.0 tinha o título de trabalho "Clinic Autopilot")
- [Catálogo de features](02-requisitos/catalogo-de-features.md), features por domínio e cobertura do PRD em [`catalogo-de-features/`](02-requisitos/catalogo-de-features/)

**03 Arquitetura alvo**
- [Visão geral](03-arquitetura/visao-geral.md)
- [Backend e módulos](03-arquitetura/backend-e-modulos.md)
- [Agent runtime](03-arquitetura/agent-runtime.md)
- [Dados e tenancy](03-arquitetura/dados-e-tenancy.md)
- [Frontend](03-arquitetura/frontend.md)
- [Integrações](03-arquitetura/integracoes.md)
- [Segurança e LGPD](03-arquitetura/seguranca-e-lgpd.md)
- [Modelo de dados](03-arquitetura/modelo-de-dados.md)
  - Tabelas por contexto e [Estados e enums](03-arquitetura/modelo-de-dados/estados-e-enums.md) em `03-arquitetura/modelo-de-dados/`
- [Configurações](03-arquitetura/configuracoes.md)
  - Escopos, armazenamento, [ciclo de vida](03-arquitetura/configuracoes/ciclo-de-vida.md), validação e catálogo por seção em `03-arquitetura/configuracoes/`
- [UX e interface](03-arquitetura/ux-e-interface.md)
  - Arquitetura de informação, [mapa de rotas](03-arquitetura/ux-e-interface/mapa-de-rotas.md), telas, estados, fluxos, design system e acessibilidade em `03-arquitetura/ux-e-interface/`

**04 Infra**
- [Topologia no GCP](04-infra/gcp-topologia.md)
- [Monorepo](04-infra/monorepo.md)
- [Ambientes e deploy](04-infra/ambientes-e-deploy.md)
- [Observabilidade](04-infra/observabilidade.md)
- [Custos](04-infra/custos.md)

**05 Planejamento**
- [Planejamento](05-planejamento/README.md): índice da pasta, que usa os termos do Linear, os mesmos de todos os docs (iniciativa, também chamada de fase; projeto `PROJ-*`; milestone `MS-*`)
  - Uma pasta por iniciativa e uma por projeto em `05-planejamento/iniciativas/`, cada uma com `README.md`, e um arquivo por `MS-*` na pasta do projeto
- [Roadmap](05-planejamento/roadmap.md)
- [Riscos](05-planejamento/riscos.md)
- [Linear](05-planejamento/linear.md): regras de operação (proposta)

**Pesquisas** ([índice e regras](pesquisa/README.md))
- [Custos GCP × AWS](pesquisa/custos-gcp-vs-aws.md) (13/11/2026)

**ADRs** ([índice, template e mapeamento dos ADRs do PRD](adr/README.md))
- [0001. Migração total para GCP](adr/0001-migracao-total-para-gcp.md)
- [0002. Região e residência de dados](adr/0002-regiao-e-residencia-de-dados.md)
- [0003. Modular monolith em Python/FastAPI](adr/0003-modular-monolith-fastapi.md)
- [0004. Frontend reescrito em Next.js](adr/0004-frontend-nextjs.md)
- [0005. Codinome neutro `autosales`](adr/0005-codinome-neutro.md)
- [0006. Cloud Run como compute](adr/0006-cloud-run-como-compute.md)
- [0007. Cloud SQL for PostgreSQL e RLS por tenant](adr/0007-cloud-sql-postgres-e-rls.md)
- [0008. Outbox no Postgres e Cloud Tasks](adr/0008-filas-outbox-cloud-tasks.md)
- [0009. Identity Platform como provedor de identidade](adr/0009-identity-platform.md) (revista em parte pela 0034)
- [0010. Realtime com SSE e LISTEN/NOTIFY](adr/0010-realtime-sse-listen-notify.md)
- [0011. Segredos: Secret Manager e envelope com Cloud KMS](adr/0011-segredos-kms-e-secret-manager.md)
- [0012. Provider de LLM](adr/0012-provider-de-llm.md)
- [0013. WhatsApp Cloud API direta e Tech Provider](adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)
- [0014. CalendarProvider com Google Calendar](adr/0014-calendar-provider-google.md)
- [0015. Terraform e GitHub Actions](adr/0015-terraform-e-github-actions.md)
- [0016. Monorepo com uv e pnpm workspaces](adr/0016-monorepo-uv-pnpm.md)
- [0017. Migração por clínica, sem dual-write](adr/0017-migracao-por-clinica-sem-dual-write.md) (substituída por 0021)
- [0018. Substituição do n8n pelo agent runtime](adr/0018-substituicao-do-n8n.md)
- [0019. Retenção e dados sensíveis](adr/0019-retencao-e-dados-sensiveis.md)
- [0020. Plataforma do zero com piso de features](adr/0020-plataforma-do-zero-com-piso-de-features.md) (revista em parte por 0021 e 0025: piso vira referência; simulador financeiro retirado)
- [0021. Sem migração da v0](adr/0021-sem-migracao-da-v0.md)
- [0022. Asaas como provider de pagamentos](adr/0022-asaas-como-provider-de-pagamentos.md) (gestão financeira revista em parte por 0025)
- [0023. Autentique para assinatura do termo de consentimento](adr/0023-autentique-para-termo-de-consentimento.md)
- [0024. Documentos do paciente e prontuário](adr/0024-documentos-do-paciente-e-prontuario.md)
- [0025. Gestão financeira só com o que passa pela plataforma](adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)
- [0026. Voz do agente: provider, nota de voz, vozes prontas e clone](adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) (proposta)
- [0027. Ligações do agente pelo WhatsApp e serviço `voice`](adr/0027-ligacoes-do-agente-pelo-whatsapp.md) (proposta)
- [0028. Estúdio de conteúdo e agente estrategista de campanhas](adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) (proposta, P3)
- [0029. Geração de imagem, vídeo e avatar por API de fornecedor, atrás de adapter](adr/0029-geracao-de-midia-por-api-de-fornecedor.md) (proposta, P3)
- [0030. Precificação por procedimento](adr/0030-precificacao-por-procedimento.md) (proposta, P1; revê em parte a 0025 se aceita)
- [0031. DRE gerencial](adr/0031-dre-gerencial.md) (proposta, P1; revê em parte a 0025 se aceita)
- [0032. Edição de vídeo por plano de edição, renderizada com FFmpeg](adr/0032-edicao-de-video-por-plano-de-edicao.md) (proposta, P3; amplia F-CNT-04)
- [0033. Fallback de LLM e modo degradado](adr/0033-fallback-de-llm-e-modo-degradado.md) (proposta; revê em parte a 0012 se aceita)
- [0034. MFA obrigatório para staff](adr/0034-mfa-obrigatorio-para-staff.md) (revê em parte a 0009)

## Regras deste repositório de docs

Este repositório pode ser compartilhado. Nunca entra aqui:

- Segredos, chaves, tokens, IDs ou URLs de projetos (Supabase, Meta, Google, GCP com credenciais).
- Dados de pacientes ou de clínicas: nomes, telefones, e-mails, conversas, prints com dados reais.
- Prompts e personas das clínicas, preços e regras comerciais de clientes. Ficam no repositório privado `glow-hub-docs` (`docs/04-agentes/`). Aqui as clínicas aparecem como "clínica A" e "clínica B".

Outras convenções:

- Português do Brasil; identificadores de código em inglês.
- Tudo que descreve o sistema atual cita a fonte (glow-hub-docs ou glow-hub-frontend). Tudo que é alvo está marcado como proposta ou como aceito, com o ID em [Pendências](pendencias/README.md).
- O alvo não herda nomes, schema, rotas ou telas da v0 ([ADR 0020](adr/0020-plataforma-do-zero-com-piso-de-features.md)). Nome igual ao da v0 só quando vem do PRD ou do provider.
- Um assunto, um dono: em vez de repetir conteúdo de outro doc, link para ele.

## Como propor mudanças

| Mudança | Onde |
|---|---|
| Decisão de arquitetura, infra ou processo | Novo ADR em [adr/](adr/README.md), com o template. Para mudar uma decisão aceita, crie um ADR que a substitui |
| Comportamento do sistema (requisito, regra, fluxo) | O [System PRD](02-requisitos/system-prd.md) é a especificação de comportamento. Mudança de requisito é editada direto no PRD; o que ainda depende de decisão vira item em [Pendências](pendencias/README.md) |
| Escopo de uma fase | [Escopo e fases](00-visao/escopo-e-fases.md) |
| Ordem, gates, critério de pronto ou estimativa | [Roadmap](05-planejamento/roadmap.md) |
| Milestone, status ou dependência entre itens do plano | Arquivo `ms-NN-<nome>.md` ou `README.md` do projeto em [Planejamento](05-planejamento/README.md); o status e as dependências ficam no frontmatter ([convenções](05-planejamento/README.md#frontmatter)) |
| Novo risco | [Riscos](05-planejamento/riscos.md) |
| Como o trabalho é acompanhado no Linear (labels, regras de issue) | [Linear](05-planejamento/linear.md) (proposta). O plano em si continua nos docs acima |
