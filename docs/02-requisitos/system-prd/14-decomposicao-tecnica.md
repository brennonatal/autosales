# 14. Decomposição técnica para desenvolvimento

Seção 14 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 13. Testes de aceitação e gates de release](13-testes-de-aceitacao.md) · [15. Decisões em aberto / ADR backlog →](15-decisoes-em-aberto.md)

Projetos conforme o [Roadmap](../../05-planejamento/roadmap.md), dono da sequência e do critério de pronto. O escopo de cada fase está em [Escopo e fases](../../00-visao/escopo-e-fases.md); os milestones e as dependências, em [Planejamento](../../05-planejamento/README.md). Esta seção é resumo: o **Done** de cada projeto resume o critério de pronto do roadmap, que vale em caso de divergência.

## Projeto PROJ-0d — Design do produto

**Milestones:** MS-90 a MS-95: discovery, marca, produto e UX, design system, modelo de dados e de configuração, desenhados do zero ([ADR 0020](../../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Antes e em paralelo ao PROJ-0.  
**Done:** catálogo, modelo de dados, configurações e UX aceitos; design system com tema neutro provisório, só claro (DEC-39).

## Projeto PROJ-0 — Foundation

**Milestones:** monorepo, CI/CD, IaC, auth/RBAC, tenants, PostgreSQL migrations, event outbox, tracing, secrets, feature flags.  
**Done:** ambiente staging reproduzível, testes cross-tenant, audit log e pipeline de deploy com rollback.

## Projeto PROJ-1 — Core + agente

**Milestones:** configuração, catálogo aprovado, versionamento de policies, WhatsApp Cloud API, conversation store e buffer, agent runtime com handoff, sandbox (chat web interno), inbound dedup, evals.  
**Done:** agente responde no WhatsApp de teste; FAQ apenas de fonte aprovada; eval por persona passa o gate (zero falsa reserva, zero vazamento) e escolhe o provider de LLM (DEC-29); kill switch funcionando; zero efeitos de produção no sandbox. Pedidos de Tech Provider (DEC-31) e de verificação do OAuth do Google iniciados.

## Projeto PROJ-2 — Agenda + CRM

**Milestones:** Calendar OAuth, ocupado por `events.list`, booking intents, state machine, barreira de exclusividade (`EXCLUDE`), rechecks, reconciliação, CRM e funis, automações, comparecimento e métricas.  
**Done:** agendar/remarcar/cancelar com testes concorrentes e recoveries; funil derivado de eventos. Lembrete de consulta não entra (DEC-17).

## Grupo PROJ-3 — Console novo + piloto

**Projetos:** PROJ-3a console Next.js com o design system novo, inbox, telas do P0 técnico e admin; PROJ-3b piloto: onboarding assistido, configuração do zero, prontidão operacional e jurídica, go-live da clínica piloto.  
**Done:** um por projeto (decisão do dono, 21/11/2026). PROJ-3a, que fecha o P0 técnico: features P0 técnico no console novo, inbox em tempo real e estado do tenant aplicado. PROJ-3b, que fecha o PROJ-3 e o Piloto: clínica piloto opera canal real, registra consultas verificadas e lida com exceções escaladas; RPO/RTO testados (DEC-28).

## Grupo PROJ-4 — Lançamento público

**Milestones:** onboarding self-service sem trial, Embedded Signup, billing e checkout de assinatura (Asaas, DEC-47), excedente por conversa, LGPD pré-lançamento, features P0 lançamento (lembrete, NPS, termo de consentimento, documentos do paciente, Meta CAPI, copilot, alertas de KPI, reativação e gating por plano (DEC-46), unidades salvo VER-55). Proposta: nota de voz com voz pronta (MS-47, DEC-55).  
**Done:** clínica nova entra sozinha, paga e conecta o número.

## Grupo PROJ-5 — Marketing P1

**Milestones:** marketing goals/briefs (SYS-MKT-01, SYS-MKT-02), creative review, Meta OAuth, approvals, budget guard, campaign executor, ads sync, attribution e dashboard. Fora do marketing: pagamento do paciente, gestão financeira e prontuário mínimo com documento redigido por IA (3.12). Proposta: clone de voz e ligações recebidas no WhatsApp (MS-59, DEC-55); precificação por procedimento (MS-96, DEC-67); DRE gerencial (MS-97, DEC-68).  
**Done:** clínica aprova e publica uma campanha na própria conta; pode pausar; gasto relatado separado de resultados internos. Paciente paga pelo link do agente e, com sinal obrigatório, o horário só confirma com o evento do Asaas; a clínica vê recebimentos e emite nota fiscal; o documento do prontuário só sai com a aprovação do profissional. Propostas (voz, precificação, DRE) com critério próprio no roadmap.

## Projeto PROJ-6 — Otimização e integrações

**Milestones:** MS-60 a MS-66: Google Ads, otimização dentro de envelope, integrações clínicas (sob demanda), extração de workers, widget de chat web (sob demanda), multiunidade (MS-66). Proposta: ligação feita pelo agente e telefone comum (MS-65; só o telefone comum é sob demanda). Sob demanda = só com cliente pedindo ([escopo e fases](../../00-visao/escopo-e-fases.md#p2-otimização-limitada-roadmap-proj-6--prd-m5)).  
**Done:** políticas limitam alterações financeiras, todas reversíveis quando provider suporta, e não há exportação de dados sensíveis.

## Projeto PROJ-7 — Estúdio de conteúdo P3 (proposta)

**Milestones:** biblioteca de mídia e kit de marca, pipeline de geração e imagem, vídeo curto e montagem, avatar do profissional, posts orgânicos, agente estrategista (MS-70 a MS-75; DEC-62); editor de vídeo (MS-76; [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32).  
**Done:** a clínica aceita um item do plano do estrategista, gera o criativo com a própria mídia, aprova a revisão e publica; nada sai sem aprovação e nenhum dado de paciente chega a fornecedor de geração.

**Não criar serviços separados ou event sourcing completo por antecipação.** Dividir por limites de domínio claros, contrair interfaces e extrair somente diante de necessidade demonstrada.
