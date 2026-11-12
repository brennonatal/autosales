# 14. Decomposição técnica para desenvolvimento

Seção 14 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 13. Testes de aceitação e gates de release](13-testes-de-aceitacao.md) · [15. Decisões em aberto / ADR backlog →](15-decisoes-em-aberto.md)

Milestones conforme o [Roadmap](../../05-planejamento/roadmap.md), que é a referência de escopo, épicos e critérios de pronto. Resumo:

## Milestone M0d — Design do produto

**Épicos:** EP-90 a EP-95: discovery, marca, produto e UX, design system, modelo de dados e de configuração, desenhados do zero ([ADR 0020](../../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Antes e em paralelo ao M0.  
**Done:** catálogo, modelo de dados, configurações e UX aceitos; design system com tema neutro provisório, só claro (DEC-39).

## Milestone M0 — Foundation

**Épicos:** monorepo, CI/CD, IaC, auth/RBAC, tenants, PostgreSQL migrations, event outbox, tracing, secrets, feature flags.  
**Done:** ambiente staging reproduzível, testes cross-tenant, audit log e pipeline de deploy com rollback.

## Milestone M1 — Core + agente

**Épicos:** configuração, catálogo aprovado, versionamento de policies, WhatsApp Cloud API, conversation store e buffer, agent runtime, sandbox (chat web interno), inbound dedup, evals.  
**Done:** agente responde no WhatsApp de teste; FAQ apenas de fonte aprovada; eval por persona passa o gate (zero falsa reserva, zero vazamento) e escolhe o provider de LLM (DEC-29); kill switch funcionando; zero efeitos de produção no sandbox. Pedidos de Tech Provider (DEC-31) e de verificação do OAuth do Google iniciados.

## Milestone M2 — Scheduling + CRM

**Épicos:** Calendar OAuth, ocupado por `events.list`, booking intents, state machine, locks, rechecks, reconciliação, CRM e funis, automações, handoff.  
**Done:** agendar/remarcar/cancelar com testes concorrentes e recoveries; funil derivado de eventos. Lembrete de consulta não entra (DEC-17).

## Milestone M3 — Console novo + piloto

**Épicos:** M3a console Next.js com o design system novo, inbox, telas do P0 técnico e admin; M3b piloto: onboarding assistido, configuração do zero, prontidão operacional e jurídica, go-live da clínica piloto.  
**Done:** clínica piloto opera canal real, registra consultas verificadas e lida com exceções escaladas. RPO/RTO testados (DEC-28).

## Milestone M4 — Lançamento público

**Épicos:** onboarding self-service sem trial, Embedded Signup, billing e checkout de assinatura (Asaas, DEC-47), excedente por conversa, LGPD pré-lançamento, features P0 lançamento (lembrete, NPS, termo de consentimento, documentos do paciente, Meta CAPI, copilot, alertas de KPI, reativação e gating por plano (DEC-46), unidades salvo VER-55). Proposta: nota de voz com voz pronta (EP-47, DEC-55).  
**Done:** clínica nova entra sozinha, paga e conecta o número.

## Milestone M5 — Marketing Autopilot P1

**Épicos:** marketing goals/briefs (SYS-MKT-01, SYS-MKT-02), creative review, Meta OAuth, approvals, budget guard, campaign executor, ads sync, attribution e dashboard. Fora do marketing: pagamento do paciente, gestão financeira e prontuário mínimo com documento redigido por IA (3.12). Proposta: clone de voz e ligações recebidas no WhatsApp (EP-59, DEC-55); precificação por procedimento (EP-96, DEC-67); DRE gerencial (EP-97, DEC-68).  
**Done:** clínica aprova e publica uma campanha na própria conta; pode pausar; gasto relatado separado de resultados internos.

## Milestone M6 — Optimization P2

**Épicos:** Google Ads adapter, bounded optimization, evidência de mudança, experimentos, governança por versão, widget de chat web. Proposta: ligação feita pelo agente (EP-65).  
**Done:** políticas limitam alterações financeiras, todas reversíveis quando provider suporta, e não há exportação de dados sensíveis.

## Milestone M7 — Estúdio de conteúdo P3 (proposta)

**Épicos:** biblioteca de mídia e kit de marca, pipeline de geração e imagem, vídeo curto e montagem, avatar do profissional, posts orgânicos, agente estrategista (EP-70 a EP-75; DEC-62); editor de vídeo (EP-76; [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32).  
**Done:** a clínica aceita um item do plano do estrategista, gera o criativo com a própria mídia, aprova a revisão e publica; nada sai sem aprovação e nenhum dado de paciente chega a fornecedor de geração.

**Não criar serviços separados ou event sourcing completo por antecipação.** Dividir por limites de domínio claros, contrair interfaces e extrair somente diante de necessidade demonstrada.
