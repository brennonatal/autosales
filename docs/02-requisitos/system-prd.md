# SYSTEM PRD — `autosales`

**Technical Product Requirements / System Requirements Specification**  
**Produto:** nome pendente (DEC-03, em [Pendências](../pendencias/README.md)). Codinome `autosales` para código e infra ([ADR 0005](../adr/0005-codinome-neutro.md)). Glow Hub é a marca da v0 e não é reusada  
**Versão:** 1.1 (v1.0 de 07/11/2026; edições da revisão do PRD aplicadas em 10/11/2026, ACE-01)  
**Data:** 10/11/2026  
**Status:** Draft técnico, documento vivo. Desenho do zero com a v0 como referência ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md))  
**Idioma:** Português (identificadores de código em inglês)  
**Escopo:** plataforma SaaS multi-tenant de atendimento comercial por IA, CRM automático, agendamentos e automação supervisionada de marketing para clínicas de estética no Brasil.

> **Natureza deste documento:** esta é a especificação de comportamento e construção **do sistema**, não um PRD de posicionamento, mercado ou precificação. Define contextos de domínio, contratos, estados, invariantes, fluxos, componentes, requisitos funcionais e não funcionais, critérios de aceite e plano de implementação. As tecnologias propostas são decisões iniciais sujeitas a ADRs.

---

## 0. Decisões arquiteturais (resumo executivo)

| Tema | Decisão para a primeira implementação | Justificativa |
|---|---|---|
| Forma de implantação | **Modular monolith + async workers**, evoluindo serviços apenas quando necessário | Menos overhead, transações e debugging mais simples |
| Backend | Python 3.12+, FastAPI, Pydantic; camadas separadas por contexto | Tipagem, integração com modelos e velocidade de desenvolvimento |
| Frontend | Next.js + TypeScript: um app `web` com console da clínica e área admin; widget web isolado em P2. Interface em [UX e interface](../03-arquitetura/ux-e-interface.md) | Console self-service; widget só sob demanda |
| Infra | GCP em `southamerica-east1`: Cloud Run, Cloud SQL, Cloud Tasks, Identity Platform, SSE, segredos com KMS e Secret Manager ([0001](../adr/0001-migracao-total-para-gcp.md), [0002](../adr/0002-regiao-e-residencia-de-dados.md), [0006](../adr/0006-cloud-run-como-compute.md) a [0011](../adr/0011-segredos-kms-e-secret-manager.md); aceitos em ACE-02, 10/11/2026) | Serviços gerenciados para equipe de um dev |
| Estado transacional | PostgreSQL; `tenant_id` em todas as entidades de negócio; RLS quando aplicável | Consistência e isolamento |
| Execução assíncrona | Outbox no PostgreSQL + worker durável e fila gerenciada | Entrega *at least once*, com retries e deduplicação |
| Agent runtime | Orquestrador de conversas stateful, LLM com structured outputs e tools com schemas | IA decide intenção, **não** executa efeitos sem políticas |
| Provider de LLM | Escolhido por eval no PROJ-1 entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência; JUR-13 é eliminatório (DEC-29, 10/11/2026; [ADR 0012](../adr/0012-provider-de-llm.md)) | Decisão por dado, sem herdar o modelo da v0 |
| CRM | Projeções transacionais e eventos de domínio | Histórico auditável com leitura eficiente |
| Agendamento P0 | Google Calendar direto, sem intermediário; contrato `CalendarProvider` ([ADR 0014](../adr/0014-calendar-provider-google.md)) | Evitar acoplamento com um software de clínica |
| Mensageria P0 | WhatsApp Cloud API oficial; chat web como sandbox interno. Piloto com app por clínica; clínicas novas por Tech Provider + Embedded Signup, pedido no PROJ-1; sem aprovação, conexão assistida (DEC-31, 10/11/2026; [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) | A operação é WhatsApp-first; a clínica piloto precisa do canal |
| Voz e ligações | Nota de voz com voz pronta ou clone da equipe e ligações pelo WhatsApp Calling. Google Cloud TTS para a nota com voz pronta no PROJ-4 e ElevenLabs Enterprise com retenção zero para clone e ligações no PROJ-5 (DEC-56, 11/11/2026, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)). Cérebro no runtime único por Custom LLM e serviço `voice` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-27). Fases em DEC-55 | A voz só fala texto validado; tools continuam no worker com o `PolicyDecisionService` |
| Campanhas | Origem do lead no P0 técnico; Meta CAPI no P0 lançamento; briefing, Meta Ads supervisionado e atribuição no P1; Google Ads P2 | Controle progressivo do risco financeiro e regulatório |
| Arquivos e assets | Object storage privado, URLs assinadas e versionamento de criativos | Segurança e rastreabilidade |
| Auth | OIDC compatível + sessões curtas e RBAC | Self-service sem reinventar identidade |
| Observabilidade | OpenTelemetry + logs estruturados sem PII + métricas e alertas | Debug de eventos, modelos e integrações |

**Invariantes globais:**

1. O agente **não pode afirmar que uma consulta foi agendada** sem confirmação verificada pelo serviço de agenda.
2. O LLM não pode executar mutações de agenda, contatos, orçamento, anúncios ou consentimento fora de tools tipadas e políticas determinísticas.
3. Nenhuma informação de saúde vinculada a pessoas pode sair para provedores de anúncios por padrão. Exceção única: Meta Conversions API, opt-in por clínica e desligada por padrão, sem procedimento nem dado de saúde, com dados por hash (SYS-MKT-13; DEC-13, 10/11/2026; depende do parecer JUR-11).
4. Todos os recursos e eventos pertencem a exatamente um `tenant_id`; acesso cruzado deve falhar por padrão.
5. Todo evento de origem externa e toda mutação crítica suporta deduplicação e idempotência.
6. Marketing pode **gerar** propostas sem autorização de gasto, mas não pode **publicar, aumentar orçamento ou segmentar** fora da política explicitamente aprovada.
7. Um evento `appointment.confirmed` não prova comparecimento; esse fato precisa ser registrado por uma fonte de presença.
8. Consentimento e elegibilidade de canal são validados **antes** do envio, não delegados ao modelo.

---

## Seções

O PRD é dividido em um arquivo por seção, em [`system-prd/`](system-prd/). A numeração das seções e dos subtítulos é a mesma do PRD v1.1, e as referências do tipo "PRD 4.3" continuam valendo. Esta página guarda o cabeçalho, as decisões arquiteturais e as invariantes globais (seção 0).

| Seção | Arquivo | Conteúdo |
|---|---|---|
| 1 | [Fronteiras, atores e escopo de versões](system-prd/01-fronteiras-e-atores.md) | 1.1 Atores; 1.2 Escopo por estágio; 1.3 Fronteira administrativa vs. clínica |
| 2 | [Contextos de domínio e responsabilidades](system-prd/02-contextos-de-dominio.md) | 2.1 Diagrama de arquitetura lógica |
| 3 | [Requisitos funcionais por subsistema](system-prd/03-requisitos-funcionais.md) | 3.1 Identity, Tenancy e configuração; 3.2 Channel Gateway e mensagens; 3.3 AI Sales Agent; 3.4 Scheduling; 3.5 CRM e automações; 3.6 Marketing Autopilot; 3.7 Inbox humano; 3.8 Relacionamento; 3.9 Relatórios; 3.10 Admin da plataforma; 3.11 Pagamento do paciente e financeiro (P1); 3.12 Documentos do paciente e prontuário; 3.13 Voz e ligações; 3.14 Estúdio de conteúdo (P3) |
| 4 | [State machines e fluxos de execução](system-prd/04-estados-e-fluxos.md) | 4.1 Conversa; 4.2 Oportunidade; 4.3 Agendamento; 4.4 Fluxo A — Nova mensagem até agendamento; 4.5 Fluxo B — Remarcação confiável; 4.6 Fluxo C — Campanha aprovada |
| 5 | [Modelo de dados e contratos internos](system-prd/05-dados-e-contratos.md) | 5.1 Normas gerais de persistência; 5.2 Entidades centrais e campos mínimos; 5.3 Entidades de marketing (Meta CAPI no P0 lançamento; resto no P1); 5.4 Projeções e consistência |
| 6 | [APIs públicas e contratos das tools](system-prd/06-apis-e-tools.md) | 6.1 Convenções de API; 6.2 Superfície de API proposta; 6.3 Exemplo — comando de agendamento; 6.4 Interface de ferramentas do agente; 6.5 Eventos de domínio |
| 7 | [Agent runtime, policies e avaliação](system-prd/07-agent-runtime.md) | 7.1 Pipeline de uma interação; 7.2 Policies de exemplo; 7.3 Riscos de IA e mitigação; 7.4 Eval framework e promotion gates |
| 8 | [Scheduling engine: regras de consistência](system-prd/08-scheduling-engine.md) | 8.1 Calculadora de disponibilidade; 8.2 Reserva e falha parcial; 8.3 Segurança das mensagens de agenda |
| 9 | [Marketing engine: execução segura](system-prd/09-marketing-engine.md) | 9.1 Subcomponentes; 9.2 Política de autonomia; 9.3 Dados de marketing e privacidade; 9.4 Budgets e telemetria |
| 10 | [Segurança, privacidade e compliance](system-prd/10-seguranca-e-compliance.md) | 10.1 Identidade e acesso; 10.2 LGPD e proteção de dados; 10.3 Modelo de ameaças obrigatório |
| 11 | [Requisitos não funcionais (NFRs)](system-prd/11-requisitos-nao-funcionais.md) | — |
| 12 | [Operação, deployment e observabilidade](system-prd/12-operacao-e-observabilidade.md) | 12.1 Topologia proposta; 12.2 Observabilidade mínima; 12.3 Manual runbooks indispensáveis |
| 13 | [Testes de aceitação e gates de release](system-prd/13-testes-de-aceitacao.md) | 13.1 Matriz mínima; 13.2 Qualidade de integrações |
| 14 | [Decomposição técnica para desenvolvimento](system-prd/14-decomposicao-tecnica.md) | Projetos PROJ-0d a PROJ-7 |
| 15 | [Decisões em aberto / ADR backlog](system-prd/15-decisoes-em-aberto.md) | — |
| 16 | [Referências técnicas para implementação](system-prd/16-referencias-tecnicas.md) | — |
| 17 | [Definition of Done do sistema P0](system-prd/17-definition-of-done.md) | — |
