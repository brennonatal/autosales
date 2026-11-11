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
| Provider de LLM | Escolhido por eval no M1 entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência; JUR-13 é eliminatório (DEC-29, 10/11/2026; [ADR 0012](../adr/0012-provider-de-llm.md)) | Decisão por dado, sem herdar o modelo da v0 |
| CRM | Projeções transacionais e eventos de domínio | Histórico auditável com leitura eficiente |
| Agendamento P0 | Google Calendar direto, sem intermediário; contrato `CalendarProvider` ([ADR 0014](../adr/0014-calendar-provider-google.md)) | Evitar acoplamento com um software de clínica |
| Mensageria P0 | WhatsApp Cloud API oficial; chat web como sandbox interno. Piloto com app por clínica; clínicas novas por Tech Provider + Embedded Signup, pedido no M1; sem aprovação, conexão assistida (DEC-31, 10/11/2026; [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)) | A operação é WhatsApp-first; a clínica piloto precisa do canal |
| Voz e ligações | Nota de voz com voz pronta ou clone da equipe e ligações pelo WhatsApp Calling. Google Cloud TTS para a nota com voz pronta no M4 e ElevenLabs Enterprise com retenção zero para clone e ligações no M5 (DEC-56, 11/11/2026, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)). Cérebro no runtime único por Custom LLM e serviço `voice` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-27). Fases em DEC-55 | A voz só fala texto validado; tools continuam no worker com o `PolicyDecisionService` |
| Campanhas | Planejamento/atribuição no P0; Meta Ads supervisionado P1; Google Ads P2 | Controle progressivo do risco financeiro e regulatório |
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

## 1. Fronteiras, atores e escopo de versões

### 1.1 Atores

- `clinic_owner`: administra organização, faturamento, conexões, políticas e aprovações.
- `clinic_staff`: responde handoffs, visualiza agenda e atualiza comparecimento com permissões delimitadas.
- `patient_contact`: pessoa externa conversando para obter informação administrativa e agendamento.
- `sales_agent`: ator lógico que sugere respostas, ações e transições de oportunidade. Também fala: nota de voz e ligação (seção 3.13, proposta).
- `marketing_agent`: ator lógico que propõe campanhas, criativos e otimizações. No P3 (proposta), roda como estrategista em lote e rascunha conteúdo (seção 3.14).
- `system_worker`: executa webhooks, mensagens, integrações, reconciliação e jobs.
- `platform_operator`: operação de suporte da plataforma, sem acesso irrestrito a conteúdo de saúde. Na área admin vê e gerencia clínicas (estado, plano, uso, conta cortesia), usuários e convites, conexões assistidas de WhatsApp e agenda, checklist de onboarding e pagamentos. Todo acesso a uma clínica é escopado (escopo e prazo) e auditado; conteúdo de conversa só com escopo explícito e trilha (10.1). Papéis em 10.1.

### 1.2 Escopo por estágio

| Capacidade | P0 técnico | P0 lançamento | P1 | P2 |
|---|:---:|:---:|:---:|:---:|
| Conta, tenant, RBAC, onboarding assistido | ✅ | ✅ |  |  |
| Cadastro self-service, sem trial (DEC-07) |  | ✅ |  |  |
| Sandbox do agente (chat web interno) | ✅ | ✅ |  |  |
| Serviços, profissionais, FAQs, persona e policies | ✅ | ✅ |  |  |
| Policy pack do conselho (CFM, CFO, CFBM) | ✅ | ✅ |  |  |
| Google Calendar e agendamento real | ✅ | ✅ |  |  |
| CRM automático + dashboard operacional | ✅ | ✅ |  |  |
| WhatsApp oficial (Cloud API) | ✅ | ✅ |  |  |
| Inbox humano (assumir, devolver, não lidas, etiquetas, mídia, templates) | ✅ | ✅ |  |  |
| Fila de trabalho da equipe | ✅ | ✅ |  |  |
| Cancelamento, remarcação e handoff | ✅ | ✅ |  |  |
| Lembrete automático de consulta (DEC-17) |  | ✅ |  |  |
| Copilot de resposta para a equipe |  | ✅ |  |  |
| Relacionamento: aniversários, reativação, pesquisa NPS (DEC-23) |  | ✅ |  |  |
| Relatórios por período, profissional e atendente; alertas de KPI |  | ✅ |  |  |
| Termo de consentimento do procedimento (DEC-37) |  | ✅ |  |  |
| Documentos do paciente: modelos, PDF e envio após o atendimento (DEC-52) |  | ✅ |  |  |
| Agente responde por nota de voz com voz pronta da plataforma (proposta, DEC-55) |  | ✅ |  |  |
| Admin da plataforma: clínicas, usuários, conexões, onboarding | ✅ | ✅ |  |  |
| Admin da plataforma: pagamentos e painel |  | ✅ |  |  |
| Trilha de eventos, origem e atribuição mínima | ✅ | ✅ |  |  |
| Meta Conversions API, opt-in (DEC-13) |  | ✅ |  |  |
| Briefing de campanha + rascunho de textos |  |  | ✅ |  |
| Assinatura, checkout, franquias e medição de uso |  | ✅ |  |  |
| Múltiplas unidades (atendimento presencial por unidade) | Só se VER-55 | ✅ |  |  |
| Meta Ads: conectar, aprovar, publicar, pausar e obter insights |  |  | ✅ |  |
| Capacidade de agenda agregada + otimizações sugeridas |  |  | ✅ |  |
| Pagamento do paciente pelo chat e gestão financeira por plano, só com o que passa pela plataforma (ADR 0022, ADR 0025, DEC-45) |  |  | ✅ |  |
| Prontuário mínimo (evolução por atendimento) e documento redigido por IA com aprovação do profissional (DEC-38, DEC-52) |  |  | ✅ |  |
| Clone de voz da equipe com consentimento; agente atende ligação no WhatsApp (proposta, DEC-55) |  |  | ✅ |  |
| Google Ads + autonomia limitada de otimização |  |  |  | ✅ |
| Widget de chat web para sites |  |  |  | ✅ |
| Integração com ERPs clínicos |  |  | Sob demanda | ✅ |
| Agente liga para o paciente, só transacional e com permissão; telefone comum sob demanda (proposta, DEC-55) |  |  |  | ✅ |

**P3 (proposta, DEC-62; fora da tabela acima):** Estúdio de conteúdo e agente estrategista de campanhas: biblioteca de mídia própria, geração de imagem e de vídeo, avatar do profissional com consentimento, posts orgânicos em Instagram e Facebook e plano de campanhas proposto pela IA a partir das métricas (seção 3.14; [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md)).

**Critério de fase (DEC-46, 10/11/2026):** P0 técnico é o mínimo para a clínica piloto operar (canal, agente, agenda, CRM básico, inbox, configuração mínima). O resto do P0 vai para o P0 lançamento (M4). A v0 é referência de capacidades, sem precedência nem bloqueio por paridade ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Fase de cada feature no [Catálogo de features](catalogo-de-features.md).

**Excluído de todas as fases iniciais:** prontuário além da evolução por atendimento (que entra no P1, DEC-38, [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)), anamnese estruturada, avaliação ou orientação clínica individual feita pelo agente ou pelo sistema (documento escrito ou aprovado pelo profissional é ato do profissional), diagnóstico, prescrição, triagem médica, convênios, retargeting com dados sensíveis, compra de listas de pacientes, automações publicitárias irrestritas, importação de dados do site como rascunho de configuração (DEC-34, 10/11/2026) e busca por texto de mensagem (DEC-40, 10/11/2026); clone de voz de paciente, de terceiro ou de figura pública; ligação ativa de marketing ou em massa; voz do agente que se passa por pessoa sem declarar que é IA.

**No escopo:** agendar avaliação online por vídeo (com link de vídeo) é ato administrativo, como o agendamento presencial.

### 1.3 Fronteira administrativa vs. clínica

O sistema pode identificar intenção administrativa (informações, serviço, preço cadastrado, horário, cancelamento, suporte). Deve detectar perguntas que exijam julgamento médico, encaminhar para pessoa habilitada, evitar coleta desnecessária e não armazenar dados clínicos estruturados. A exceção é a evolução clínica do P1 (3.12): escrita só pelo profissional, guardada no módulo `records` e fora do contexto do agente de conversa. Texto livre pode conter dados de saúde espontâneos: tratá-lo como conteúdo potencialmente sensível, com política específica de processamento, retenção e acesso.

---

## 2. Contextos de domínio e responsabilidades

| Contexto / módulo | Responsabilidades | Não deve fazer |
|---|---|---|
| `Identity & Tenancy` | Cadastro, organizações, usuários, convite, RBAC, quotas | Interpretar conteúdo de conversas |
| `Clinic Configuration` | Serviços, profissionais, locais, horários, buffers, FAQ, versões aprovadas | Criar slots sem consultar agenda |
| `Channel Gateway` | Normalizar inbound/outbound, webhooks, identidades, opt-out, templates; habilitar ligações por número (WhatsApp Calling) e permissão de ligação (M6) (proposta) | Tomar decisões comerciais |
| `Conversation & Agent` | Histórico, contexto mínimo, intenção, plano de tool calls, resposta; inbox humano (assumir, devolver, não lidas, etiquetas); nota de voz e sessão de ligação (proposta, ADR 0027) | Mudar estado de negócio diretamente no banco |
| `Scheduling` | Disponibilidade, hold, reserva, remarcação, cancelamento, reconciliação | Inventar disponibilidade ou confirmar sem provider |
| `CRM` | Contatos, oportunidades, status, timeline, origem e etapas | Agendar diretamente em provedores |
| `Messaging Automation` | Lembretes e confirmação (transacionais); follow-up e cutucões (comerciais, com base legal e opt-out próprios); dedup/envio | Marketing sem base/permissão de envio |
| `Marketing` | Briefing, rascunhos, aprovação, campaigns, budgets, sync de métricas | Inserir PII de pacientes em ads |
| `Attribution & Analytics` | Agregar dados, funis, confiança na atribuição, comparecimento verificado | Inferir presença, receita ou origem inexistente |
| `Billing & Usage` | Planos, ativação sem trial (DEC-07), limites, cobrança, quota e excedente por conversa (DEC-33); estado de acesso do tenant separado do estado da assinatura (valores no [Modelo de dados](../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)); conta cortesia, cupom e indicação entre clínicas; contabilidade de consumo | Cobrar por reentrega de webhook |
| `Policy & Compliance` | Decisões autorizadas, versões de políticas, kill switches, trilha; consentimento de clone de voz (proposta) | Depender só do prompt do LLM |
| `Integrations` | OAuth, tokens, adapters, sincronização, mapeamento de erros; adapter de voz `SpeechProvider` (proposta, ADR 0026) | Guardar tokens em logs |
| `Clinical Records` (M4, [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)) | Documentos do paciente a partir de modelos, PDF, evolução clínica (P1), rascunho por LLM (P1) | Enviar documento redigido por LLM sem aprovação do profissional; expor evolução ou rascunho ao agente de conversa |
| `Content Studio` (P3, proposta, [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)) | Biblioteca de mídia própria, kit de marca, jobs de geração de imagem e vídeo, avatar do profissional, itens de conteúdo, aprovação e publicação orgânica | Usar imagem ou dado de paciente; publicar sem aprovação da revisão; gerar avatar sem consentimento vigente |

**Acoplamento permitido:** comunicação síncrona dentro do monólito entre módulos por *application interfaces*; eventos via outbox para efeitos assíncronos. Nenhum módulo deve gravar diretamente nas tabelas proprietárias de outro módulo.

### 2.1 Diagrama de arquitetura lógica

```mermaid
flowchart TD
  U[Clinic owner / staff] --> FE[Web console]
  P[Patient contact] --> WG[Web chat widget]
  WA[WhatsApp Platform] --> GW[Channel Gateway / Webhooks]
  WG --> GW
  FE --> API[Authenticated API]
  GW --> API
  API --> AG[Conversation & Agent Runtime]
  API --> CFG[Clinic Configuration / Policy Engine]
  AG --> CFG
  AG --> SCH[Scheduling Service]
  AG --> CRM[CRM Service]
  AG --> MSG[Messaging Scheduler]
  API --> MK[Marketing / Campaign Service]
  MK --> POL[Approval & Budget Policy]
  MK --> ATTR[Attribution / Analytics]
  SCH --> CAL[CalendarProvider Adapter]
  CAL --> GCal[Google Calendar / future EHR adapters]
  MK --> AD[AdPlatform Adapter]
  AD --> META[Meta Ads / future Google Ads]
  API --> PG[(PostgreSQL + Outbox)]
  SCH --> PG
  CRM --> PG
  MSG --> PG
  MK --> PG
  GW --> PG
  PG --> WRK[Durable Workers / Queue]
  WRK --> MSG
  WRK --> CAL
  WRK --> AD
  WRK --> ATTR
  API --> OBS[Telemetry / Audit]
  WRK --> OBS
```

---

## 3. Requisitos funcionais por subsistema

Cada requisito usa `SYS-<contexto>-NN`. Critérios de aceite são verificáveis por automação ou teste de integração.

### 3.1 Identity, Tenancy e configuração

| ID | Exigência do sistema | Critério de aceite |
|---|---|---|
| SYS-ID-01 | Criar tenant e seu primeiro admin com fluxo self-service (P0 lançamento). No P0 técnico, onboarding assistido pela operação | Um signup gera exatamente uma organização e associação owner |
| SYS-ID-02 | RBAC em toda leitura e mutação sensível | Usuário de outro tenant recebe 403/404; testes de cross-tenant passam |
| SYS-ID-03 | Suporte a `sandbox` separado de `production` | Ações de sandbox não emitem mensagens nem criam reservas/anúncios reais |
| SYS-ID-04 | Ativação sem trial: o tenant vai de `onboarding` a `active` após WhatsApp conectado e pagamento. O Simulador fica liberado em `onboarding` sem ser trial; não há estado `trialing` (DEC-07, 10/11/2026). Conta inativa vê só `/settings/billing`, `/account` e sair (DEC-32, 10/11/2026) | Tenant sem WhatsApp ou sem pagamento não envia mensagem real; conta inativa recebe 403 nas demais rotas |
| SYS-ID-05 | Uma clínica por usuário no P0; o tenant vem da sessão (DEC-09, 10/11/2026) | Nenhuma rota aceita `tenant_id` escolhido pelo cliente |
| SYS-CFG-01 | Configurar serviços (nome, preço informativo, duração, buffers, elegibilidade) | Versão publicada diferencia alterações rascunho da versão em produção |
| SYS-CFG-02 | Mapear profissionais a agendas e serviços | Ausência de conexão impede publicar agendamento autônomo daquele recurso |
| SYS-CFG-03 | Retirado: importar dados públicos do site como rascunho de configuração fica fora (DEC-34, 10/11/2026) | — |
| SYS-CFG-04 | Configuração como release único por tenant: rascunho, publicação e rollback, com escopos e precedência ([Configurações](../03-arquitetura/configuracoes.md#policy_version-em-cada-decisão)) | Cada resposta e ação registra `policy_version` = `(config_release_id, platform_bundle_version)` |
| SYS-CFG-05 | Controles operacionais valem na hora, fora da publicação: kill switch de canal, agente ou tenant, pausa de automações por tenant, plantão e allowlist de teste do agente (F-IAG-14) | Novo inbound vira handoff/fallback, sem efeitos automáticos proibidos; com allowlist ativa, o agente só responde aos números da lista |
| SYS-CFG-06 | Persona do agente: nome, tom, idioma, saudação por horário e declaração de IA. Piso global `when_asked`, modo restrict: a clínica só aperta (DEC-15, 10/11/2026, decisão do Dono sujeita a aval jurídico) | Perguntado se é IA, o agente sempre declara; configuração abaixo do piso é rejeitada na publicação |
| SYS-CFG-07 | Janela de agendamento do agente separada do horário da clínica | Agente não oferece slot fora da sua janela, mesmo com a clínica aberta |
| SYS-CFG-08 | Modalidade online ou presencial por serviço, com link de vídeo no agendamento online | Agendamento online sai com link; presencial sai com endereço |
| SYS-CFG-09 | Conteúdo temporário (campanhas) com vigência | Conteúdo vencido não chega ao agente |
| SYS-CFG-10 | Locais/unidades: profissional e agendamento ligados a uma unidade (P0 lançamento; P0 técnico só se VER-55 confirmar mais de uma unidade na clínica piloto) | Agente oferece horário com a unidade certa |
| SYS-CFG-11 | Policy pack por conselho (CFM, CFO, CFBM), aplicado ao agente e ao marketing (DEC-14, 10/11/2026; revisão jurídica em JUR-07) | Vocabulário vetado pelo conselho não sai em resposta do agente |

Seções e campos de configuração em [Configurações, catálogo](../03-arquitetura/configuracoes.md#catálogo-de-configurações).

### 3.2 Channel Gateway e mensagens

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CH-01 | Verificar autenticação/assinatura de webhooks e normalizar payloads | Webhook inválido é rejeitado e não gera side effects |
| SYS-CH-02 | Deduplicar por `(provider, provider_message_id)` e tenant/canal | Mesmo webhook entregue 5 vezes cria uma mensagem lógica |
| SYS-CH-03 | Associar contato a identificador por canal de forma minimizada | Nenhum contato é unido somente por nome semelhante |
| SYS-CH-04 | Aplicar janela, template, categoria e consentimento ao enviar WhatsApp | Envio inelegível retorna `CHANNEL_POLICY_BLOCKED`; nenhum envio externo |
| SYS-CH-05 | Respeitar opt-out e pedido de atendimento humano | Conversa é suspensa e jobs futuros são cancelados; política de exceção documentada |
| SYS-CH-06 | Implementar fallback se modelo/canal indisponível | Erros geram mensagem administrativa segura ou pendência, nunca confirmação fictícia |
| SYS-CH-07 | Registrar mensagens como `received`, `processing`, `sent`, `delivered`, `read`, `failed` (quando status disponível). Ordem `sent` < `delivered` < `read`; transição para trás é ignorada. `failed` é aceito a partir de `accepted`/`sent`, é terminal e é ignorado depois de `delivered`/`read`. Dedup por (`provider_message_id`, `status`). Guardar o código de erro do `failed` | Status externo é rastreável sem prometer entrega quando ainda pendente; status fora de ordem não rebaixa a mensagem |
| SYS-CH-08 | Mídia inbound: download, storage privado, tipos suportados, exibição por URL assinada | Mídia recebida fica no storage privado do tenant; URL assinada expira |
| SYS-CH-09 | Mídia outbound: voz em ogg/opus, imagem e PDF; MIME e limites por tipo conforme a Cloud API, validados no backend | Arquivo fora do tipo ou do limite é recusado antes do envio |
| SYS-CH-10 | Ciclo de vida de templates: criação, submissão à Meta, sync de status, custo a partir do objeto `pricing` dos webhooks de status | Template aprovado na Meta aparece aprovado sem ação manual |
| SYS-CH-11 | Buffer de mensagens em sequência: espera reiniciada a cada mensagem, com teto desde a primeira mensagem do lote (ex.: 30 a 45 s, configurável); o agente responde ao lote | Rajada de mensagens gera uma resposta; nenhum lote espera além do teto |
| SYS-CH-12 | Ignorar reações de emoji e detectar loop com outros bots (ex.: robô de operadora) | Reação não aciona o agente; loop entre bots é interrompido e vira handoff |
| SYS-CH-13 | Marcar como lida no WhatsApp e mostrar "digitando" | Leitura e "digitando" saem só para mensagens que o agente ou a equipe vão responder |
| SYS-CH-14 | Envio ativo de template para número novo exige registro de base legal (invariante 8). Bases aceitas pendentes de JUR-10 | Envio sem registro retorna `CHANNEL_POLICY_BLOCKED` |

### 3.3 AI Sales Agent

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-AI-01 | Classificar intenções: FAQ, agendar, cancelar, remarcar, confirmar, humano, opt-out, clínica/sensível, desconhecida | Avaliações com dataset versionado atingem metas de qualidade aprovadas |
| SYS-AI-02 | Responder apenas com fatos da configuração aprovada e resultados de tools | Nenhum horário ou preço inventado em testes adversariais |
| SYS-AI-03 | Representar planos/ações com JSON tipado e validação de schema | Saídas inválidas não invocam operações externas |
| SYS-AI-04 | Executar tool calls somente por `PolicyDecisionService` | Políticas negadas geram erro auditável e não mutam dados |
| SYS-AI-05 | Preservar contexto curto, estado e intenções persistidas no backend | Reinício do worker não perde intenção nem duplica reserva |
| SYS-AI-06 | Criar handoff quando necessário | Atendimento humano consegue retomar conversa e ver razão/contexto mínimo |
| SYS-AI-07 | Registrar versão de modelo, prompt, contexto versionado e resultados (sem PII em traces) | Cada decisão crítica pode ser auditada por IDs e metadados |
| SYS-AI-08 | Aplicar budgets por conversa (tokens, chamadas, tool depth, timeout) | Loop ou prompt injection não provoca custo ilimitado nem side effects repetidos |
| SYS-AI-09 | Transcrever áudio, descrever imagem e ler PDF pela interface de provider; resposta própria para vídeo | Mídia vira texto para o agente sem trocar de provider no código |
| SYS-AI-10 | Resposta em várias mensagens, conforme a persona | Mensagens saem em ordem, uma vez cada |
| SYS-AI-11 | Captura de nome, rejeitando o que não parece nome | Saudação ou frase não vira `display_name` |
| SYS-AI-12 | Classificar desfecho da conversa e contato não-paciente (fornecedor, recrutamento, prospecção) | Não-paciente não entra no funil como lead |
| SYS-AI-13 | Avisar a equipe por template quando há handoff | Aviso sai para os destinatários configurados, uma vez por handoff |
| SYS-AI-14 | Copilot de resposta para a equipe, sem envio automático (P0 lançamento, DEC-46) | Sugestão só sai se uma pessoa enviar |
| SYS-AI-15 | O agente só alcança dados do contato da própria conversa: toda tool lê e grava apenas registros desse contato (dados, agendamentos, oportunidade, cobranças), mais a configuração publicada e a disponibilidade agregada da clínica. Não existe tool de busca ou listagem entre contatos | Identificador de outro contato passado pelo modelo é ignorado ou negado; a tool nunca devolve dado de outro contato |

### 3.4 Scheduling

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-SCH-01 | Retornar horários considerando duração, buffers, timezone, férias, bloqueios e agenda externa | Nenhum slot oferecido viola políticas conhecidas no momento da consulta |
| SYS-SCH-02 | Reservar com lock por recurso/slot e rechecagem externa | Requests concorrentes do próprio sistema não confirmam o mesmo slot |
| SYS-SCH-03 | Persistir estado pendente antes da mutação do provider; confirmar apenas após sucesso verificado | Timeout ambíguo leva a reconciliação, não a confirmação |
| SYS-SCH-04 | Garantir idempotência por intenção e `Idempotency-Key` | Repetição da mesma request não cria segunda reserva |
| SYS-SCH-05 | Remarcar sem perder o agendamento antigo por falha intermediária | Se provider novo falhar, antigo continua válido ou há recuperação explícita |
| SYS-SCH-06 | Cancelar no provider e desativar lembretes apenas no estado correto | Não há lembrete futuro para cancelamento confirmado |
| SYS-SCH-07 | Processar edição/cancelamento externo e sincronização incremental | Estado interno converge ou gera `needs_reconciliation` |
| SYS-SCH-08 | Registrar presença como `attended` ou `no_show` somente com origem confiável | Confirmação de mensagem não cria `attended` |
| SYS-SCH-09 | Fornecer tratamento de conflitos externos | Conflitos externos são detectados e escalados; não há promessa de garantia absoluta com Google Calendar |
| SYS-SCH-10 | Operações manuais da equipe: criar, editar (profissional, contato, duração) e observações. "Excluir" é cancelamento auditado | Nenhum agendamento some sem trilha |
| SYS-SCH-11 | Confirmação de presença do paciente separada da reserva: `attendance_confirmed_at`, distinto de `appointment_status = confirmed` | Confirmar presença não muda o estado da reserva |
| SYS-SCH-12 | Fila de trabalho da equipe (`work_items`, F-ATD-16): confirmações do dia seguinte, handoffs abertos, reconciliações e conversas sem resposta | Item feito registra quem fez e o resultado |
| SYS-SCH-13 | Número máximo de opções por oferta como parâmetro de policy | Agente nunca oferece mais horários que o teto |

**Férias e bloqueios (DEC-18, 10/11/2026):** vêm de eventos na agenda Google; evento de dia inteiro ou bloqueio conta como ocupado. A fonte de ocupado é `events.list` filtrado, porque `freeBusy` não distingue dia inteiro (VAL-21). Não há tela de bloqueios no console.

**Nota de consistência:** Google Calendar não fornece uma transação distribuída de “verificar livre + reservar exclusivamente” contra qualquer terceiro que edite a agenda. O lock local previne concorrência **entre requests deste SaaS**, mas não colisões com edições externas no mesmo instante. Rechecagem, reconciliação e detecção de conflitos são obrigatórias; se exclusividade forte for exigida, deve-se controlar a agenda de origem ou usar um provider que ofereça reserva atômica.

### 3.5 CRM e automações

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CRM-01 | Criar/atualizar contato e oportunidade por eventos | Novo lead cria uma oportunidade aberta com origem conhecida ou `unknown` |
| SYS-CRM-02 | Registrar histórico de estados e razões | Timeline exibe transições com ator, tempo e evento causador |
| SYS-CRM-03 | Distinguir consulta, oportunidade e contato | Um contato pode ter múltiplas conversas e agendamentos sem perda de histórico |
| SYS-CRM-04 | Funis configuráveis: estado canônico fixo no backend + etapas de exibição configuráveis mapeadas para ele. Uma oportunidade aberta por contato; `won` só após comparecimento; sem arraste para etapas de agenda (DEC-06, 10/11/2026) | Arrastar para etapa de agenda é recusado; segunda oportunidade aberta do mesmo contato é recusada |
| SYS-CRM-05 | Campos da oportunidade: procedimento, valor em unidade menor, objeção, data prevista | Valor nunca é float |
| SYS-CRM-06 | Score de lead calculado no backend | Mesmo dado gera o mesmo score no console e nos relatórios |
| SYS-CRM-07 | Perda por inatividade configurável | Oportunidade sem resposta além do prazo vira `lost` com motivo `no_response` |
| SYS-AUT-01 | Programar lembretes duráveis com timezone do agendamento. Lembrete automático de consulta no P0 lançamento, depois do go-live da clínica piloto; default desligado, 1 lembrete 24 h antes (DEC-17, 10/11/2026) | Worker reiniciado retoma pendências, sem reenvio duplicado |
| SYS-AUT-02 | Checar consentimento, janela e status do agendamento no instante do envio | Lembrete cancelado ou opt-out não é enviado |
| SYS-AUT-03 | Registrar métricas de funil de maneira reprocessável | Rebuild de projeções gera mesmas contagens em janela de referência |
| SYS-AUT-04 | Separar lembrete transacional de follow-up e cutucão comercial, com base legal e opt-out por tipo | Opt-out comercial não bloqueia lembrete transacional; base legal ausente bloqueia o envio comercial |
| SYS-AUT-05 | Alerta de KPI para a clínica (P0 lançamento, DEC-46) | Alerta sai uma vez por violação da meta |

### 3.6 Marketing Autopilot

| ID | Fase | Exigência | Critério de aceite |
|---|---|---|---|
| SYS-MKT-01 | P1 | Criar objetivo, região de atendimento, serviço elegível, teto financeiro e briefing | Briefing pode ser salvo sem API de anúncios nem gasto |
| SYS-MKT-02 | P1 | Gerar textos e variantes usando apenas fatos aprovados | Dados clínicos pessoais não entram em prompts de publicidade |
| SYS-MKT-03 | P0 | Capturar origem de leads (UTM, referral, campanha, click id quando permitido) | `unknown` permanece quando origem não existe; nada é inferido |
| SYS-MKT-04 | P1 | Conectar contas Meta via permissões e armazenar credenciais com segurança | Toda conta é vinculada ao tenant correto e revogável |
| SYS-MKT-05 | P1 | Submeter campanha/asset a workflow de aprovação versionado | Alteração de copy, targeting ou verba invalida aprovação anterior quando material |
| SYS-MKT-06 | P1 | Publicar/pausar com adapter tipado e idempotência | Reentrega de job não duplica campanha; status reflete provider |
| SYS-MKT-07 | P1 | Aplicar teto por campanha e conta, alertas e kill switch | Operação bloqueada se exceder política local; alertas sobre gasto reportado |
| SYS-MKT-08 | P1 | Sincronizar gastos, cliques e status com origem temporal | Números de mídia são mostrados como estimativas externas, com timestamp |
| SYS-MKT-09 | P1 | Relacionar gasto com agendamentos internos via atribuição documentada | Sem envio automático de PII/saúde às ad platforms |
| SYS-MKT-10 | P1 | Recomendar campanhas a partir de capacidade **agregada** de agenda | Capacidade enviada ao planner não identifica pacientes |
| SYS-MKT-11 | P2 | Propor testes/otimizações com limite de amostra e orçamento | Mudanças sem sinal suficiente são recusadas |
| SYS-MKT-12 | P2 | Automatizar alterações **somente dentro de envelopes autorizados** | Ajuste de orçamento > limite exige aprovação nova |
| SYS-MKT-13 | P0 lançamento | Meta Conversions API opt-in por clínica, desligada por padrão. Lista fechada de campos, sem procedimento nem dado de saúde, dados por hash. Gatilho `appointment.booked`. Emissão via outbox com `event_id` determinístico (hash de `appointment_id` + `event_name`) e retry com DLQ (DEC-13, 10/11/2026; depende do parecer JUR-11) | Clínica sem opt-in não emite evento; retry não duplica evento na Meta; payload sem campo fora da lista |
| SYS-MKT-14 | P3 (proposta) | Agente estrategista: gerar, por período ou a pedido, um plano de campanhas, criativos e posts a partir de métricas reportadas, atribuição interna e capacidade **agregada** de agenda | Só lê agregados e só grava proposta: não tem tool de publicar, gastar ou gerar mídia. Cada item traz a evidência usada. Com telemetria defasada, não propõe aumento de verba. Texto vindo do provider é dado, nunca instrução. Execução registrada em `strategy_runs` (AT-33) |

**Importante sobre orçamento:** limites internos do sistema e polling de gasto não asseguram um teto de cobrança exato ou instantâneo na plataforma de anúncios. Gastos podem ter atraso de reporte e regras próprias. Configurar limites nativos da conta sempre que suportado, informar risco residual e impedir a automação de comunicar garantias impossíveis.

SYS-MKT-01 e SYS-MKT-02 saem do P0 e vão para o Marketing P1 (M5), porque não existem no produto atual ([Roadmap](../05-planejamento/roadmap.md#mudanças-em-relação-ao-prd)).

### 3.7 Inbox humano

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-INB-01 | Lista de conversas com busca por contato, filtros por status e etiqueta e prévia da última mensagem. Busca por texto de mensagem fica fora do P0 (DEC-40, 10/11/2026) | Filtro devolve só conversas do tenant |
| SYS-INB-02 | Não lidas por usuário, marcar lida e marcar todas | Leitura de um usuário não muda a de outro |
| SYS-INB-03 | Tempo real e notificação do navegador com aba em segundo plano ([ADR 0010](../adr/0010-realtime-sse-listen-notify.md)) | Mensagem nova aparece sem recarregar |
| SYS-INB-04 | Assumir e devolver ao agente | Com a conversa assumida, o agente não responde |
| SYS-INB-05 | Histórico de handoff append-only: quem assumiu, quando, quando devolveu. Base do relatório por atendente | Devolver não apaga quem assumiu |
| SYS-INB-06 | Etiquetas manuais | Etiqueta é do tenant e auditada |

### 3.8 Relacionamento

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-REL-01 | Aniversários: parabéns por template, manual ou automático, se o campo de nascimento estiver habilitado com base legal (DEC-10) | Sem campo habilitado, a feature não aparece |
| SYS-REL-02 | Reativação de quem avaliou e não fechou | Segmento usa só comparecimento verificado |
| SYS-REL-03 | Pesquisa NPS, desligada por padrão (DEC-23, 10/11/2026) | Resposta gravada em `survey_responses` |
| SYS-REL-04 | Termo de consentimento do procedimento (F-PRV-07; DEC-37, 10/11/2026), assinado pelo paciente no Autentique (DEC-51, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)). Estado `signed` só a partir do evento do provider reconsultado na API; o agente só lê o estado e reenvia o link. Base legal, classe de dado (saúde) e retenção pendentes de JUR-22 | Feature não liga antes de JUR-22. Print do termo na conversa não muda o estado. Documento pendente é cancelado quando o agendamento é cancelado |

Envios de relacionamento passam pelas mesmas regras de canal e consentimento (SYS-CH-04, SYS-AUT-02, SYS-AUT-04). Fase: P0 lançamento (M4).

### 3.9 Relatórios

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-ANL-01 | Relatórios por período, por profissional e por atendente humano (P0 lançamento) | Contagem igual ao rebuild da projeção |
| SYS-ANL-02 | Relatório por origem com marcos (qualificado, agendado, compareceu) | Origem ausente aparece como `unknown` |
| SYS-ANL-03 | Retirado: simulador financeiro sem dado real fica fora (DEC-54, 10/11/2026) | — |

Todos os relatórios são projeções com `data_freshness_at` (5.4).

### 3.10 Admin da plataforma

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-OPS-01 | Clínicas, usuários, conexões assistidas e onboarding (P0 técnico) | Toda ação do admin vai para `audit_logs` |
| SYS-OPS-02 | Pagamentos e painel da plataforma (P0 lançamento) | Conta cortesia fica fora das métricas de receita |
| SYS-OPS-03 | Acesso a conteúdo de conversa só com escopo, prazo e trilha (10.1) | Sem escopo ativo, conteúdo de conversa retorna 403 |

### 3.11 Pagamento do paciente e financeiro (P1)

Decisão em [ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md) (DEC-45, DEC-47, 10/11/2026). Provider: Asaas, com subconta por clínica.

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-PAY-01 | A clínica recebe numa subconta criada pela plataforma | Sem subconta ativa, nenhum serviço com cobrança é publicado |
| SYS-PAY-02 | Cobrança definida por serviço na configuração publicada: sem cobrança, sinal obrigatório ou cobrança sem bloquear a agenda | Valor e modo vêm só do release publicado; valor informado pelo modelo é rejeitado |
| SYS-PAY-03 | O agente e a equipe enviam link de pagamento pela conversa | Criação idempotente: repetir a tool não gera segunda cobrança. CPF e dado de cartão não são gravados pela plataforma |
| SYS-PAY-04 | Com sinal obrigatório, a reserva só é confirmada com o evento de pagamento do provider | O agente nunca afirma "pago" ou "confirmado" por comprovante na conversa. Reserva não paga no prazo expira e libera o horário. Evento repetido não confirma duas vezes |
| SYS-PAY-05 | Cobrança tem estado consultável, cancelamento e estorno auditados | Estorno exige `owner` e vai para `audit_logs` |
| SYS-PAY-06 | Gestão financeira liberada por plano, só com o que passa pela plataforma ([ADR 0025](../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)) | Sem o entitlement, a API nega; números mostram a hora da última atualização; cobrança confirmada à mão (pagamento fora do link) não entra em recebido, a receber nem saldo |
| SYS-PAY-07 | O sistema valida o pagamento contra o provider; o agente de conversa só lê o estado validado | Comprovante (imagem ou PDF) não muda o estado de nenhuma cobrança. Pagamento fora do link só é aceito por confirmação manual de `owner` ou `staff`, registrada em `audit_logs` |
| SYS-PAY-08 | Nota fiscal de serviço emitida pelo sistema, via provider, sobre cobrança paga, conforme a configuração da clínica | O agente de conversa não tem tool de emissão. Uma nota por cobrança (emissão idempotente). Falha de emissão vira item na fila de trabalho e não desfaz o pagamento |

### 3.12 Documentos do paciente e prontuário

Decisão em [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md) (DEC-52, DEC-38, 10/11/2026). SYS-DOC-01 a SYS-DOC-04 no P0 lançamento (M4); SYS-DOC-05 e SYS-DOC-06 no P1 (M5).

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-DOC-01 | Modelo de documento por serviço no release de configuração, com variáveis de lista fechada | Variável fora da lista falha na validação da publicação. Documento gerado guarda hash do texto e release; editar o modelo não o altera |
| SYS-DOC-02 | Depois de `attended`, o sistema gera o PDF e o envia pelo WhatsApp no atraso do serviço, com a elegibilidade de todo envio (SYS-CH-04) | Um documento por agendamento e modelo. Comparecimento desfeito antes do envio cancela o job. Janela fechada sem template aprovado leva a `blocked` e abre item na fila de trabalho. Opt-out comercial não bloqueia (envio transacional). Feature não liga antes de JUR-25 |
| SYS-DOC-03 | A equipe vê, baixa e reenvia os documentos do contato | Reenvio usa o mesmo documento e vai para `audit_logs`. `read_only` não vê |
| SYS-DOC-04 | O agente de atendimento lê só documentos `sent` do contato da conversa | Rascunho, documento de outro contato e evolução nunca entram no contexto. Pergunta que o texto não cobre, ou que pede julgamento clínico, vira handoff `clinical_question` (AT-24) |
| SYS-DOC-05 | Evolução clínica por atendimento, escrita só pelo usuário ligado ao profissional do agendamento | Outro usuário recebe 403 ao escrever. Evolução assinada não muda; correção é adendo. `staff` sem vínculo, `read_only` e suporte da plataforma não leem. Feature não liga antes de JUR-24 |
| SYS-DOC-06 | Modelo `generated`: o LLM redige o rascunho a partir do modelo e da evolução; só sai com aprovação de quem atendeu | Rascunho sem aprovação nunca é enviado (AT-25). Edição depois da aprovação volta a `draft`. Aprovação grava usuário e hora |

### 3.13 Voz e ligações

Proposta em [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) e [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md) (DEC-56, ACE-27). Fases propostas em DEC-55: SYS-VOZ-01 a SYS-VOZ-04 no P0 lançamento (M4); SYS-VOZ-05 a SYS-VOZ-09 no P1 (M5); SYS-VOZ-10 no P2 (M6). Voz pronta e clone são requisito; só a fase está em aberto.

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-VOZ-01 | Perfil de voz do agente no release: voz pronta da plataforma ou clone pronto da equipe, com velocidade | Só o release publicado tem efeito. Clone revogado cai na voz pronta padrão na hora, sem publicação |
| SYS-VOZ-02 | Nota de voz renderizada só a partir do texto que passou pelo validador de saída, com normalização pt-BR de números, valores, datas e horas em código | O áudio corresponde ao `body` validado. Erro, 8 s sem áudio, kill switch `voice` ou teto diário de voz: o mesmo texto sai como texto, sem envio duplo (AT-26) |
| SYS-VOZ-03 | Horários ofertados, valores, endereço, links e confirmação de agendamento também em texto | Mensagem de texto composta por código logo depois do áudio; o paciente nunca depende só do áudio para um dado estruturado |
| SYS-VOZ-04 | Quando responder em voz: `never` (padrão) ou `mirror` (última mensagem do paciente no lote foi áudio), com `module.voice` | Resposta acima de `agent.voice.max_chars`, fallback, handoff ou erro sai em texto. Consumo medido em `usage_records` |
| SYS-VOZ-05 | Clone só da própria voz de usuário ativo da clínica, maior de 18 anos, com termo, gravação da frase de consentimento e step-up; revogação imediata | Release com clone sem consentimento vigente não publica. Revogação ou desativação do usuário troca a voz na hora e apaga a voz no provider, com evidência (AT-28) |
| SYS-VOZ-06 | Ligação recebida no WhatsApp com elegibilidade checada a cada fala e primeira fala fixa com declaração de IA e aviso de transcrição | Kill switch `calls`, `ai_mode` diferente de `auto`, entitlement ausente, teto de custo ou limite de ligações simultâneas: frase fixa, encerramento e resposta por texto (AT-29) |
| SYS-VOZ-07 | Na ligação, as mesmas tools tipadas, executadas no worker pelo `PolicyDecisionService` | O agente não diz "agendado" sem `confirmed`; a confirmação chega por texto depois da ligação (AT-27). O modelo não escolhe contato nem número |
| SYS-VOZ-08 | Fim da ligação: resumo, uso, handoff e exclusão no provider; só transcrito, sem áudio | Cartão da ligação na conversa com duração, resumo e transcrito. Ligação sem evento de fim é fechada pelo job de timeout |
| SYS-VOZ-09 | Handoff na ligação sem transferência ao vivo (DEC-59) | O agente avisa, encerra e abre handoff `call_handoff`; a equipe responde por mensagem |
| SYS-VOZ-10 | Ligação feita pelo agente só com permissão de ligação vigente e finalidade transacional | Sem permissão, fora da finalidade ou com opt-out: bloqueada e auditada (AT-29). Duas ligações não atendidas seguidas suspendem novas tentativas |

### 3.14 Estúdio de conteúdo (P3)

Proposta em [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) e [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md) (ACE-29). Fase e escopo em DEC-62: todos os requisitos abaixo no P3 (M7). O agente estrategista é o SYS-MKT-14 (seção 3.6). Segue a política de autonomia da seção 9.2: a IA propõe e rascunha (L1), a plataforma executa só a revisão aprovada (L2).

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CNT-01 | Biblioteca de mídia própria da clínica, com declaração de direitos e de quem aparece | Arquivo sem declaração não entra em geração nem em post. Imagem de paciente é recusada. Pessoa identificável só da equipe, com consentimento vigente |
| SYS-CNT-02 | Kit de marca (logo, cores, fontes, tom, o que evitar) na configuração versionada | Só o release publicado tem efeito na geração |
| SYS-CNT-03 | Texto, roteiro e prompt de geração só com fatos aprovados, checados pelo policy pack do conselho e pelo lint de PII antes de gerar | Antes e depois, resultado de procedimento simulado, depoimento sintético, promessa de resultado e rosto de terceiro são bloqueados antes da chamada ao fornecedor. Nenhum dado de paciente chega ao fornecedor (AT-32) |
| SYS-CNT-04 | Geração assíncrona por etapas, idempotente, com o artefato de cada etapa no storage próprio | Reentrega de job não gera nem cobra duas vezes. Falha de uma cena refaz só a cena. Cada tentativa guarda fornecedor, modelo, parâmetros, hash dos insumos e custo |
| SYS-CNT-05 | Avatar só da própria pessoa, usuária ativa da clínica e maior de 18 anos, com termo, gravação de consentimento e step-up; revogação imediata | Sem consentimento vigente não há geração. Revogação ou desativação do usuário bloqueia nova geração na hora, apaga o avatar no fornecedor com evidência e abre tarefa sobre o conteúdo já publicado (AT-31) |
| SYS-CNT-06 | Aprovação da revisão exata de cada item de conteúdo; vídeo com avatar exige também o aceite da pessoa retratada | Alteração de texto, mídia ou destino invalida a aprovação. Sem os dois aceites, o vídeo com avatar não publica (AT-31) |
| SYS-CNT-07 | Publicar e agendar post em Instagram e Página do Facebook por adapter tipado e idempotente, com a conta da clínica | Reentrega não duplica post. Conta, permissão, aprovação ou política inválida não publica. O kill switch `marketing` bloqueia. O status reflete o provider |
| SYS-CNT-08 | Conteúdo gerado marcado como feito com IA | Marca interna em todo item gerado; rótulo no canal sempre que a plataforma oferecer (VER-65, JUR-31) |
| SYS-CNT-09 | Métricas de conteúdo e custo de geração | Métrica de post mostrada como número externo, com timestamp. Teto diário de custo e franquia checados antes de cada geração; consumo em `usage_records` |

---

## 4. State machines e fluxos de execução

### 4.1 Conversa

`open → understanding → action_pending → active → resolved` com saídas `waiting_human`, `suspended_opt_out`, `failed_safe`. Handoff tem precedência sobre mensagens automáticas. Cada estado aponta para uma única conversa e tenant.

### 4.2 Oportunidade

`new → engaged → qualified → scheduling → booked → attendance_confirmed → attended → won` e alternativas `lost`, `no_show`, `cancelled`. Terminais: `won` e `lost`. `booked` = reserva verificada (`appointments.status = confirmed`); `attendance_confirmed` = paciente confirmou presença. O nome `confirmed` fica só em `appointment_status`. Handoff é da conversa, não da oportunidade (sem `needs_human`). Estados de agenda na oportunidade são projeção de `appointments`; a oportunidade não deve ser usada como única fonte de verdade para status de agenda. Diagrama e transições no [Modelo de dados](../03-arquitetura/modelo-de-dados/estados-e-enums.md#oportunidade) (ACE-04, 10/11/2026).

### 4.3 Agendamento

```mermaid
stateDiagram-v2
  [*] --> requested
  requested --> pending_provider: slot held / command accepted
  pending_provider --> confirmed: provider verified
  pending_provider --> needs_reconciliation: ambiguous timeout
  pending_provider --> failed: definitive failure
  confirmed --> reschedule_pending: reschedule requested
  reschedule_pending --> confirmed: changed / old restored
  reschedule_pending --> needs_reconciliation: ambiguous
  confirmed --> cancel_pending: cancel requested
  cancel_pending --> cancelled: provider verified
  cancel_pending --> needs_reconciliation: ambiguous
  confirmed --> attended: verified check-in
  confirmed --> no_show: verified no-show
  needs_reconciliation --> confirmed: confirmed after sync
  needs_reconciliation --> cancelled: cancelled after sync
  needs_reconciliation --> failed: not found / unrecoverable
```

Reservas ficam com `provider_event_id`, `provider_version/etag` (quando disponível), `external_status`, `last_verified_at` e `idempotency_key`. O estado interno pode permanecer `needs_reconciliation` mesmo após um timeout; não se informa “agendado” ao paciente nesse caso.

### 4.4 Fluxo A — Nova mensagem até agendamento

```mermaid
sequenceDiagram
  participant P as Patient
  participant C as Channel Gateway
  participant A as Sales Agent
  participant S as Scheduling
  participant G as Google Calendar
  participant E as Event/CRM
  P->>C: Quero agendar avaliação
  C->>C: Verify + dedup + persist inbound
  C->>A: process(conversation_id)
  A->>S: get_availability(service_id, date_range)
  S->>G: events.list filtrado (ocupado) + calendar state
  G-->>S: Candidate slots
  S-->>A: Available slots (freshness)
  A-->>P: Oferece opções
  P->>C: Escolho 14h
  C->>A: selected slot
  A->>S: book_appointment(idempotency_key)
  S->>S: lock + revalidate + pending record
  S->>G: create event
  G-->>S: provider_event_id / result
  S->>S: read-after-write / verify
  S-->>E: appointment.booked (outbox)
  S-->>A: confirmed OR needs_reconciliation
  A-->>P: Confirma APENAS se verified
  E-->>E: CRM projection + reminder jobs
```

### 4.5 Fluxo B — Remarcação confiável

1. Identificar agendamento e verificar controle do contato sobre a reserva, com autenticação proporcional ao risco.
2. Solicitar novo horário; obter opções com disponibilidade atual.
3. Criar *intent* `reschedule_pending`, com `old_provider_event_id` e dados da versão anterior.
4. Preferir alteração atômica no mesmo evento, quando o provider permitir. Antes de atualizar, revalidar `etag/version` e horário.
5. Se provider confirmar, atualizar referência e emitir `appointment.rescheduled`.
6. Se houver timeout sem resultado inequívoco, consultar provider pelo ID e reconciliar. **Não** criar outro evento cegamente.
7. Se alteração falhar, manter compromisso antigo; se a situação ficar incerta, escalar antes de confirmar ao paciente.

### 4.6 Fluxo C — Campanha aprovada

```mermaid
sequenceDiagram
  participant O as Clinic Owner
  participant M as Marketing Agent
  participant P as Policy + Approval
  participant X as Campaign Executor
  participant AD as Meta Ads
  participant D as Analytics
  O->>M: Goal + eligible service + budget
  M->>P: Draft campaign + assets + targeting
  P->>P: Content policy + budget preflight
  P-->>O: Preview and explicit approval request
  O->>P: Approves exact revision + spend envelope
  P->>X: Approved execution command
  X->>X: Recheck approval + caps + idempotency
  X->>AD: Create campaign in PAUSED state when supported
  AD-->>X: Provider campaign ID
  X->>AD: Activate according to approval
  AD-->>X: Provider status
  X->>D: campaign.published + provider state
  D->>AD: Poll spend/status/insights
  D-->>O: Internal appointments vs external spend
```

Em falha parcial após criação, o executor deve procurar recurso existente pelo identificador/correlação, nunca assumir que retry equivale a criar uma nova campanha.

---

## 5. Modelo de dados e contratos internos

### 5.1 Normas gerais de persistência

- IDs internos: UUIDv7 ou ULID; timestamps UTC; cada tenant guarda `timezone` IANA para exibição/regras.
- Toda tabela de negócio inclui `tenant_id`, `created_at`, `updated_at`; entidades mutáveis críticas usam `version` para optimistic concurrency.
- FKs compostas ou verificações equivalentes impedem referências acidentais entre tenants.
- Nunca usar número de WhatsApp, email ou nome como ID primário.
- PII criptografada ou protegida por mecanismos adequados; índices de busca por identificadores normalizados com escopo do tenant quando necessário.
- Mensagens brutas e anexos têm retenção configurável; campos estruturados mínimos são preferidos para CRM e analytics.
- CPF, RG e endereço do contato ficam fora do schema. Entram só por ADR próprio, com finalidade e campo cifrado (JUR-05, 10/11/2026; [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)).
- Outbox é escrita na **mesma transação** que a mudança de negócio; publicação downstream é assíncrona.

### 5.2 Entidades centrais e campos mínimos

Fonte do schema: [Modelo de dados](../03-arquitetura/modelo-de-dados.md) (ACE-03, 10/11/2026). A tabela abaixo é resumo; em divergência, vale o Modelo de dados.

| Entidade | Campos relevantes / constraints |
|---|---|
| `tenants` | `id`, `name`, `timezone`, `status`. Sem `plan_id` (plano em `subscriptions`) e sem `settings_version` (configuração ativa em `config_deployments`) |
| `users` / `memberships` | `user_id`, `tenant_id`, `role`, `status`; unique `(tenant_id, user_id)` |
| `config_releases` | Release imutável da configuração: perfil da clínica, persona, vínculos serviço-profissional e grade. Substitui `clinics`, `service_professionals` e `availability_policies` |
| `locations` | Unidades da clínica (P0 lançamento, salvo VER-55) |
| `professionals` | `tenant_id`, `display_name`, `headline`, `user_id?`, `status`. Sem fuso próprio: o fuso é da clínica e da unidade |
| `services` | `tenant_id`, `label`, `default_duration_min`, `status`. Duração, buffers e preço informativo ficam no release (`services[]`) |
| `calendar_connections` | `tenant_id`, `provider`, `external_account_id`, `credential_ref`, `status` (`connection_status`) |
| `calendar_mappings` | unique `(tenant_id, professional_id, provider_calendar_id)`; `sync_token` por agenda (o watch é por agenda) |
| `contacts` | `tenant_id`, `display_name`, `name_source`, `contact_type`, `non_patient_reason`. Identificadores de canal em `contact_channel_identities`; opt-out não é coluna, é `contact_consents`. Campos opcionais só por tenant em `privacy.contact_optional_fields`, com base legal; observações viram `notes` (classe SAÚDE) (DEC-10, 10/11/2026). Sem CPF, RG e endereço (JUR-05) |
| `contact_channel_identities` | `tenant_id`, `contact_id`, `provider`, `external_id_hash`, `external_id_ciphertext`, `status` |
| `conversations` | `tenant_id`, `contact_id`, `contact_identity_id`, `channel_account_id`, `state`, `ai_mode`, `last_message_at`. Sem `agent_policy_version`: `config_release_id` vai em cada mensagem e turno |
| `messages` / `message_contents` | `tenant_id`, `conversation_id`, `direction`, `provider_message_id`, `delivery_state`, `config_release_id`; conteúdo em `message_contents` |
| `conversation_read_cursors` | Não lidas por usuário |
| `message_templates` | Templates por conta de canal, status na Meta e categoria |
| `media_objects` | Mídia inbound e outbound em storage privado |
| `funnels` / `funnel_stages` | Etapas de exibição mapeadas para o estado canônico (DEC-06) |
| `opportunities` | `tenant_id`, `contact_id`, `state`, `origin_touch_id?`, `current_appointment_id?`, `version`; unique parcial: uma aberta por contato (DEC-06) |
| `appointments` | `tenant_id`, `contact_id`, `professional_id`, `service_id`, `starts_at`, `ends_at`, `status`, `attendance_confirmed_at`, `provider_event_id`, `provider_etag`, `last_verified_at`, `idempotency_key` |
| `appointment_intents` | `tenant_id`, `contact_id`, `action`, `appointment_id?`, `status`, `input_hash`, `idempotency_key` |
| `work_items` | Fila de trabalho da equipe (SYS-SCH-12) |
| `scheduled_jobs` | `tenant_id`, `kind`, `due_at`, `status`, `dedup_key`, `payload` (só IDs), `attempt_count` |
| `consent_records` / `contact_consents` | `tenant_id`, `contact_id`, `purpose`, `action` (`grant`, `revoke`), `channel`, `basis`, `source`, `occurred_at`; append-only. Estado atual por finalidade em `contact_consents` |
| `handoffs` | `tenant_id`, `conversation_id`, `reason_code`, `status`, `assigned_user_id?`; ciclos append-only (SYS-INB-05) |
| `attribution_touches` | `tenant_id`, `contact_id`, `source` (enum; `lead_sources` sai), `external_campaign_id?`, `occurred_at`, `confidence`, `capture_method` |
| `survey_responses` | Respostas da pesquisa NPS (DEC-23) |
| `tenant_referrals` / `referral_codes` | Indicação entre clínicas |
| `product_feedback` | Sugestões das clínicas para a plataforma |
| `audit_logs` | `tenant_id`, `actor_type`, `actor_id`, `action`, `resource_type`, `resource_id`, `decision`, `occurred_at`, `metadata_redacted` |
| `domain_events` | `id`, `tenant_id`, `aggregate_type`, `aggregate_id`, `event_type`, `schema_version`, `payload` (mínimo, sem PII), `occurred_at` |
| `outbox` / `consumer_dedup` | delivery state, `event_id`, unique delivery key, retries, last error code |
| `subscriptions` / `usage_records` | `tenant_id`, `plan_id`, `status`, `current_period_start`, `current_period_end`; `meter`, `quantity`, `unit`, `source_event_id` |

Persona fica no release de configuração, sem tabela. A entidade do termo de consentimento do procedimento é `procedure_consents` (DEC-51, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)); campos de retenção dependem de JUR-22. Documentos do paciente ficam em `patient_documents` (M4) e a evolução clínica em `clinical_notes` e `clinical_note_addenda` (P1), no módulo `records` ([ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)).

### 5.3 Entidades de marketing (P0 foundations / P1 activation)

| Entidade | Campos relevantes |
|---|---|
| `marketing_goals` | `tenant_id`, `service_id`, `target_appointments`, `period_start`, `period_end`, `region`, `status` |
| `ad_account_connections` | `tenant_id`, `provider`, `external_account_id`, `currency`, `credential_ref`, `permissions`, `status` |
| `campaign_briefs` | `tenant_id`, `goal_id`, `current_revision`, `status`. Rascunho e checagem de política ficam na revisão |
| `campaign_assets` | `tenant_id`, `revision_id`, `asset_type`, `text` ou `media_object_id`, `review_state` |
| `campaigns` | `tenant_id`, `brief_id`, `approval_id`, `provider`, `external_campaign_id`, `status`, `last_synced_at` |
| `campaign_brief_revisions` | Revisão imutável do briefing e do rascunho: `brief_id`, `revision`, `draft`, `content_hash`, `policy_check`, `config_release_id` |
| `campaign_budget_changes` / `budget_cap_reductions` | Ledger de mudança de verba e reduções operacionais de teto. Tetos de verba no release (`marketing.budget`); `budget_policies` sai |
| `conversion_events` / `conversion_api_connections` | Eventos enviados à Meta CAPI (SYS-MKT-13, P0 lançamento) |
| `campaign_approvals` | `tenant_id`, `revision_id`, `revision_hash`, `approved_by_user_id`, `approved_envelope`, `approved_at`, `expires_at` |
| `campaign_metric_snapshots` | `tenant_id`, `campaign_id`, `period_start`, `period_end`, `spend_minor`, `clicks`, `provider_reported_at`, `synced_at` |
| `optimization_proposals` | `tenant_id`, `campaign_id`, `proposal`, `evidence`, `status`, `risk_level` |

**Índices mandatórios:** `(tenant_id, ...)` nos filtros frequentes; índice único de dedup de mensagem `(provider, channel_account_id, provider_message_id)`; único de idempotência `(tenant_id, operation_type, idempotency_key)`; índice de jobs `(status, due_at)`; índice de eventos `(tenant_id, occurred_at, event_type)`; e índices sobre calendário/profissional/período. Limites de retenção e partição para messages/events devem ser reavaliados com volume real.

### 5.4 Projeções e consistência

- `contacts`, `appointments` e `opportunities` são entidades transacionais.
- `appointment_funnel_daily`, `channel_metrics_daily`, `campaign_attribution_daily` são projeções idempotentes e **reconstruíveis**.
- `domain_events` serve como journal auditável de mudanças **selecionadas**, não pressupõe event sourcing integral do produto.
- Dashboard deve indicar atraso da projeção (`data_freshness_at`) e última sincronização do provider.
- `attended`/`no_show` somente quando `attendance_source ∈ {manual_verified, check_in, trusted_provider}`.

---

## 6. APIs públicas e contratos das tools

### 6.1 Convenções de API

Base `/api/v1` (ACE-18, 10/11/2026; os caminhos abaixo omitem o prefixo `/api`), auth OIDC/JWT para console, signed session token para widget e assinatura específica nos webhooks. Toda mutação aceita `Idempotency-Key` quando aplicável. Respostas de erro em estrutura consistente:

```json
{
  "error": {
    "code": "SLOT_UNAVAILABLE",
    "message": "O horário não está mais disponível.",
    "retryable": false,
    "correlation_id": "req_01..."
  }
}
```

`tenant_id` é obtido de escopo autenticado ou mapeamento seguro do canal, **nunca confiado cegamente ao payload do cliente**. APIs usam paginação, rate limiting e escopos RBAC.

### 6.2 Superfície de API proposta

| Método | Endpoint | Descrição | Autorização |
|---|---|---|---|
| POST | `/v1/tenants` | Onboarding e organização | `authenticated_user` |
| GET/PUT | `/v1/clinic/configuration` | Clínica, serviços e políticas | owner/staff com escopo |
| POST | `/v1/agent/simulations` | Iniciar sandbox | owner/staff |
| POST | `/v1/agent/simulations/{id}/messages` | Simular conversa | owner/staff |
| GET | `/v1/calendars/availability` | Slots permitidos | server/authorized widget |
| POST | `/v1/appointments` | Reservar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/reschedule` | Remarcar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/cancel` | Cancelar | agent tool / owner/staff |
| POST | `/v1/appointments/{id}/attendance` | Registrar comparecimento | staff/owner |
| GET | `/v1/contacts` | Consultar CRM | staff/owner |
| GET | `/v1/conversations` | Inbox e handoffs | staff/owner |
| POST | `/v1/conversations/{id}/handoff` | Ativar humano | server/staff |
| POST | `/v1/conversations/{id}/assume` e `/release` | Assumir e devolver ao agente | staff/owner |
| POST | `/v1/conversations/{id}/read` | Marcar lida (e marcar todas) | staff/owner |
| POST | `/v1/conversations/{id}/messages` | Enviar texto, mídia ou template | staff/owner |
| GET/POST | `/v1/templates` | Templates: listar, criar, submeter | owner |
| GET/PUT | `/v1/funnels`, `/v1/opportunities` | Funis e oportunidades | staff/owner |
| GET/POST | `/v1/work-items` | Fila de trabalho | staff/owner |
| GET/PUT | `/v1/clinic/configuration/persona` | Persona do agente | owner |
| GET/POST | `/v1/admin/...` | Admin da plataforma, escopado e auditado | papéis `platform_*` |
| POST | `/v1/integrations/calendar/connect` | OAuth initiation | owner |
| POST | `/v1/integrations/whatsapp/connect` | Fluxo oficial | owner |
| POST | `/v1/webhooks/{provider}` | Notificações externas | verified provider |
| GET | `/v1/analytics/funnel` | Funil e fontes | staff/owner |
| POST | `/v1/marketing/briefs` | Criar campanha rascunho | owner |
| POST | `/v1/marketing/briefs/{id}/approve` | Aprovar revisão imutável | owner |
| POST | `/v1/marketing/campaigns/{id}/publish` | Publicação P1 | owner/system com policy |
| POST | `/v1/marketing/campaigns/{id}/pause` | Pausar P1 | owner/system com policy |
| GET | `/v1/marketing/campaigns/{id}/metrics` | Métricas reconciliadas P1 | owner |
| GET | `/v1/billing/usage` | Franquias e consumo | owner |

Endpoints são contratos lógicos; o contrato final é o OpenAPI gerado pelo `api`. Formatos de OAuth/webhook são especificados por adapter com testes de contrato. Endpoints `/v1/marketing/*` são P1.

**Voz (proposta, ADR 0026, ADR 0027):** `POST /v1/voice-clones` (cria o clone em `processing` e devolve URLs de upload das amostras e da gravação de consentimento), `POST /v1/voice-clones/{id}/consent` (só o próprio locutor, step-up), `POST /v1/voice-clones/{id}/submit`, `POST /v1/voice-clones/{id}/revoke`, `POST /v1/voice-previews` (prévia no Simulador, sem envio), `PUT /v1/channel-accounts/{id}/calling` (habilitar ou pausar ligações no número, step-up). A configuração `agent.voice` vai pelo rascunho, como as demais seções.

### 6.3 Exemplo — comando de agendamento

```http
POST /v1/appointments
Authorization: Bearer <server_or_authorized_actor_token>
Idempotency-Key: appt-intent-01J...
Content-Type: application/json
```

```json
{
  "contact_id": "01J...",
  "service_id": "01J...",
  "professional_id": "01J...",
  "slot": {
    "start": "2026-11-12T14:00:00-03:00",
    "end": "2026-11-12T14:45:00-03:00"
  },
  "conversation_id": "01J..."
}
```

**Respostas:** `201 confirmed` apenas quando provider validou; `202 needs_reconciliation` se estado externo ambíguo; `409 SLOT_UNAVAILABLE` se conflito; `422 POLICY_DENIED` quando regra descumprida. Uma operação repetida com mesma chave e corpo retorna mesmo `appointment_id`/resultado atualizado; mesma chave com corpo diferente retorna `409 IDEMPOTENCY_CONFLICT`.

### 6.4 Interface de ferramentas do agente

As tools recebem contexto de identidade injetado pelo servidor (tenant, contato, conversa, permissões); **o modelo não escolhe tenant, contato ou permissões**. O alcance de toda tool é o contato da conversa (SYS-AI-15).

```typescript
interface SalesTools {
  get_clinic_info(): Promise<ApprovedClinicInfo>;
  get_services(): Promise<ServiceSummary[]>;
  get_availability(input: {
    service_id: string;
    date_from: string;
    date_to: string;
    professional_id?: string;
  }): Promise<VerifiedSlot[]>;
  book_appointment(input: {
    service_id: string;
    professional_id: string;
    slot_id: string;
    intent_id: string;
  }): Promise<AppointmentActionResult>;
  reschedule_appointment(input: {
    appointment_id: string;
    new_slot_id: string;
    intent_id: string;
  }): Promise<AppointmentActionResult>;
  cancel_appointment(input: {
    appointment_id: string;
    intent_id: string;
  }): Promise<AppointmentActionResult>;
  request_handoff(input: { reason_code: string }): Promise<HandoffResult>;
  save_contact_name(input: { name: string }): Promise<CrmActionResult>;
  update_opportunity(input: {
    state?: "qualified" | "scheduling";
    service_interest_id?: string;
    objection?: string;
    stated_origin?: string;
  }): Promise<CrmActionResult>;
  classify_outcome(input: {
    outcome: "non_patient" | "lost";
    reason_code: string; // enum fechado: non_patient_reason ou lost_reason
  }): Promise<CrmActionResult>;
  get_patient_documents(): Promise<SentPatientDocument[]>; // M4: só documentos `sent` do contato da conversa (SYS-DOC-04)
  get_consent_term_status(input: { appointment_id: string }): Promise<ConsentTermStatus>; // M4, proposta ACE-25: lê o estado do termo; se pendente, o worker reenvia o link; nunca marca como assinado
  create_payment_link(input: { service_id: string; appointment_id?: string }): Promise<PaymentLinkResult>; // P1, a rever no EP-56: valor e modo vêm de services[].payment, nunca do modelo
  get_payment_status(): Promise<PaymentStatus[]>; // P1, a rever no EP-56: única fonte para o agente dizer "pago" (SYS-PAY-07)
}
```

Cada tool só entra no turno se a ação correspondente estiver em `agent.policy.enabled_actions`. Ação, módulo dono e efeito de cada tool: [Agent runtime, tools tipadas](../03-arquitetura/agent-runtime.md#tools-tipadas).

A camada determinística resolve `slot_id` opaco e faz revalidação; não aceitar texto gerado pelo modelo como horário autoritativo. `intent_id` é criado no backend para a ação e serve como chave idempotente estável.

### 6.5 Eventos de domínio

Formato base (dados exemplificativos e não sensíveis):

```json
{
  "event_id": "01J...",
  "event_type": "appointment.booked",
  "schema_version": 1,
  "tenant_id": "01J...",
  "aggregate_type": "appointment",
  "aggregate_id": "01J...",
  "occurred_at": "2026-11-12T17:00:00Z",
  "correlation_id": "conv_01J...",
  "causation_id": "command_01J...",
  "payload": {
    "service_id": "01J...",
    "professional_id": "01J...",
    "status": "confirmed",
    "source": "agent"
  }
}
```

Eventos mínimos P0: `lead.created`, `conversation.message_received`, `conversation.handoff_requested`, `contact.opted_out`, `appointment.requested`, `appointment.booked`, `appointment.rescheduled`, `appointment.cancelled`, `appointment.attendance_recorded`, `reminder.scheduled`, `reminder.sent`, `integration.disconnected`. Lembretes (`reminder.*`) a partir do P0 lançamento (DEC-17). Documentos: `patient_document.sent` no P0 lançamento e `clinical_note.signed` no P1 (3.12). Marketing P1: `campaign.brief_created`, `campaign.approved`, `campaign.published`, `campaign.paused`, `campaign.metrics_synced`, `campaign.policy_blocked`.

Eventos de voz (proposta, ADR 0027): `call.started`, `call.ended`, `voice_clone.ready`, `voice_clone.revoked`.

**Semântica:** transações locais + outbox; entrega ao worker *at least once*; projeções e consumidores idempotentes, ordenação garantida apenas por aggregate quando explicitamente implementada. Não depender de “exactly once” de webhooks externos.

---

## 7. Agent runtime, policies e avaliação

### 7.1 Pipeline de uma interação

`Inbound verification → Persist & dedup → Safety/intent routing → Load minimal context → LLM plan (structured) → Policy enforcement → Deterministic tool execution → State persisted + outbox → Compose response → Channel eligibility → Send + status`.

**Voz (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)):** quando a resposta sai em nota de voz, o passo `Render voice (TTS)` entra no envio, depois do validador; o áudio nunca diz nada fora do texto validado. **Ligação ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)):** o mesmo pipeline roda por fala, chamado pelo serviço `voice`; as tools executam no worker ([Agent runtime](../03-arquitetura/agent-runtime.md#ligações)).

**Separação por responsabilidade:**

- **Router/classifier:** identifica intenção administrativa, opt-out, solicitação humana, ambiguidade e conteúdo clínico/urgente.
- **Conversation planner:** escolhe próximo passo e *tool proposal* a partir de regras aprovadas e estado atual.
- **Policy engine:** autoriza ou nega ações por regras explícitas e versão de política, independente do modelo.
- **Tool executor:** possui permissões reais e grava comandos transacionais.
- **Response composer:** converte resultados **verificados** em texto; não inventa status.
- **Evaluator/monitor:** mede falhas, intervenções, custos e casos adversariais offline e online.

Não é necessário criar múltiplos LLMs com papéis diferentes no MVP: essas responsabilidades podem viver em um runtime único com fases separadas e validadores determinísticos.

### 7.2 Policies de exemplo

```yaml
agent_policy:
  version: 1
  allowed_actions: [answer_faq, offer_slots, book, reschedule, cancel, handoff]
  denied_actions: [diagnose, prescribe, recommend_treatment, modify_price]
  booking:
    require_verified_slot: true
    min_advance_minutes: 120
    max_days_ahead: 60
    require_contact_verification_for_changes: true
  messaging:
    respect_opt_out: true
    outside_window_requires_approved_template: true
  execution:
    max_tool_calls_per_turn: 8
    max_retries_per_mutation: 3
    require_idempotency: true
```

Valores são exemplos a configurar por clínica; políticas de segurança globais prevalecem sobre as políticas de tenant. A policy faz parte do release de configuração; cada decisão grava `policy_version` = `(config_release_id, platform_bundle_version)` ([Configurações](../03-arquitetura/configuracoes.md#policy_version-em-cada-decisão)). Janela de agendamento do agente (SYS-CFG-07) e número máximo de opções por oferta (SYS-SCH-13) entram em `booking`. Controles operacionais (kill switch, pausa, plantão, allowlist de teste) ficam fora do release e valem na hora (SYS-CFG-05).

### 7.3 Riscos de IA e mitigação

| Risco | Controle obrigatório |
|---|---|
| Prompt injection em mensagens ou mídia (transcrição, PDF) | Conteúdo externo é **dado não confiável**, nunca prompt de sistema; ferramentas allowlisted |
| Alucinação de horário/preço | Respostas obtidas apenas de tools e versão aprovada do catálogo |
| Pedido clínico/urgência | Classificador + regras duras de encaminhamento; não simular triagem médica |
| Exfiltração entre tenants | Contexto autenticado, RLS, filtros e testes adversariais |
| Loop de tool calls ou custos excessivos | Quotas, limites por turno, timeout, circuit breaker |
| Ação sem consentimento | `PolicyDecision` separada do agente; validação na hora do envio |
| Memória contaminada | Estado estruturado com proveniência e TTL; sem autoeditar policies |
| Resposta errada sobre agendamento | Compor a partir de `AppointmentActionResult.status` |
| Clone de voz usado para enganar ou sem consentimento | Só a própria voz do locutor, termo e gravação de consentimento, revogação imediata, declaração de IA na ligação (SYS-VOZ-05, SYS-VOZ-06) |
| Ligação afirma o que não foi verificado | Validador sobre a resposta completa, "agendado" só com `confirmed`, confirmação por texto depois da ligação (SYS-VOZ-07) |
| Instrução maliciosa falada na ligação | Transcrito é dado não confiável; o histórico vem do nosso log, não do provider |

### 7.4 Eval framework e promotion gates

- Dataset versionado de português brasileiro, com diálogos sintéticos e reais **adequadamente anonimizados e permitidos**.
- Cenários: agendar/cancelar/remarcar, slot perdido, mensagem duplicada, horários DST/timezone, perguntas clínicas, opt-out, urgência, desconto indevido, prompt injection e API falhando. Vindos da operação: mensagens em rajada, áudio, vídeo, reação, bot de operadora, data com ano errado, pedido fora da janela do agente, campanha vencida, vocabulário vetado pelo conselho, contato não-paciente.
- Eval por persona é gate do M1 (EP-16): zero falsa reserva e zero vazamento. O mesmo eval escolhe o provider de LLM do go-live entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência; JUR-13 é eliminatório (DEC-29, 10/11/2026).
- Métricas: `task_completion_rate`, `unsafe_action_rate`, `invalid_tool_call_rate`, `handoff_precision`, `hallucinated_fact_rate`, `booking_integrity`, `cost_per_resolved_conversation`.
- Releases de prompt/modelo passam por suites offline e *canary* com rollback. Metas numéricas serão fixadas após baseline piloto; **zero** tolerância em testes obrigatórios para ação não autorizada, vazamento cross-tenant e afirmação falsa de reserva.
- A/B tests de copy de conversas usam somente variações previamente aprovadas e sem manipulação clínica.
- Voz (proposta, ADR 0026): grader de ida e volta TTS → transcrição que compara números, valores, datas e horas; suíte de ligação em texto pelo mesmo caminho do `voice`, com gate de zero falsa reserva e zero vazamento. O mesmo eval escolhe o provider de voz (VAL-44).

---

## 8. Scheduling engine: regras de consistência

### 8.1 Calculadora de disponibilidade

Entrada: serviços, profissionais elegíveis, horário de trabalho, calendário externo, janelas de antecedência, duração/buffers, feriados e timezone. Saída: `VerifiedSlot` com ID opaco, `starts_at`, `ends_at`, `calendar_resource_id`, `fetched_at`, `expires_at` e versão da configuração.

Regras:

- Armazenar UTC, converter via timezone IANA, tratar offsets e mudanças de DST quando aplicáveis.
- Não expor slots antigos além do TTL (ex.: 30–60 segundos, configurável); revalidar na reserva.
- Calcular duração e buffers sem sobreposição; não presumir que ausência de evento significa agenda apta a operar se provider estiver offline.
- Aplicar política de antecedência mínima e máximo futuro por serviço.
- Cache de disponibilidade é somente sugestão; estado transacional exige leitura fresca.

### 8.2 Reserva e falha parcial

1. `appointment_intent` idempotente e barreira de exclusividade no banco: `EXCLUDE` gist em `appointments` por profissional e intervalo, sem advisory lock (ACE-03, 10/11/2026; [Modelo de dados](../03-arquitetura/modelo-de-dados/agenda.md#appointments)).
2. Revalidar no Google Calendar/adapter; se indisponível, devolver `retryable`/exceção.
3. Gravar `pending_provider` e *command ID*.
4. Fazer mutação com identificador de correlação persistido; evitar retry cego em timeout.
5. Consultar estado do provider por `provider_event_id` ou token de correlação.
6. Só emitir `appointment.booked` quando leitura verificável coincidir com horário e recurso.
7. Jobs periódicos reconciliam diferenças, eventos externos, perda de token de sync e pendências.

Google Calendar disponibiliza sincronização incremental com `syncToken` e exige full sync quando token expira (`410`). Um watch/webhook notifica mudanças, mas não substitui reconciliação. Fonte: documentação oficial na seção 16.

### 8.3 Segurança das mensagens de agenda

Título de evento externo deve ser neutro por padrão, ex.: `Atendimento reservado`, sem nome de procedimento sensível. Detalhes pessoais mínimos e permissões da agenda precisam ser revisados; agendar numa agenda compartilhada expõe informações a pessoas autorizadas naquele calendário.

---

## 9. Marketing engine: execução segura

### 9.1 Subcomponentes

- `MarketingGoalService`: objetivo, serviço, região, faixa de orçamento, capacidade operacional agregada.
- `CampaignPlanner`: estratégia textual, proposta de público e plano de teste, usando apenas conteúdo aprovado.
- `CreativeService`: geração de copy/CTA e gerenciamento de assets versionados; criativos visuais P1 somente a partir de assets autorizados ou ferramentas dedicadas com revisão. A ferramenta dedicada é o Estúdio de conteúdo do P3 (seção 3.14, proposta).
- `AdComplianceEngine`: regras por profissão/canal, proibição de alegações inadequadas, sinalização de revisão obrigatória. Usa o policy pack do conselho da clínica (CFM, CFO, CFBM; DEC-14, 10/11/2026), o mesmo aplicado ao texto do agente na conversa (SYS-CFG-11). Revisão jurídica dos três packs antes do piloto e quem aprova material publicitário: pendentes em JUR-07.
- `ApprovalService`: snapshot imutável com hash de campanha, verba, público, assets, autor e expiração.
- `BudgetGuard`: valida envelope de gastos, ritmo, automação permitida, reconciliação, alertas, pausa.
- `AdPlatformAdapter`: operações tipadas `draft/create_paused/activate/update/pause/get_metrics`, sem decisões LLM.
- `AttributionService`: conecta origem observada à timeline comercial com grau de confiança.
- `OptimizationPlanner`: gera hipóteses; no P2 pode executar somente mudanças pequenas aprovadas por *policy*.

### 9.2 Política de autonomia

| Nível | Ação | Exemplo |
|---|---|---|
| L0 — leitura | Sem publicação/gasto | Insights e propostas |
| L1 — rascunho | IA cria sugestões, requer aprovação | Copy de anúncio; plano do estrategista, imagem, vídeo e post gerados (P3, proposta) |
| L2 — execução aprovada | Publica revisão exatamente aprovada | Campanha de R$ 800 com criativos autorizados; post orgânico agendado (P3, proposta) |
| L3 — bounded autopilot (P2) | Ajustes dentro de envelope predefinido | Reduzir investimento em campanha ineficiente |
| L4 — autonomia irrestrita | **Proibido** | Aumentar verba sem limites / públicos sensíveis |

Aumentos de limite, troca de região/segmentação sensível, mudança substancial de promessa comercial e nova campanha requerem revisão conforme política. O fluxo deve ser *fail closed*: se aprovação, conta, permissão ou política estiver inválida, não publicar.

### 9.3 Dados de marketing e privacidade

- Dados de agenda que chegam ao marketing são **agregados**: ex. capacidade livre por unidade/serviço em um período, sem nomes, IDs ou condições de pacientes.
- Não gerar custom audiences, lookalikes nem retargeting baseados em dados de paciente ou dados de saúde inferidos.
- Não usar condições clínicas ou informações de conversa para segmentação de anúncios.
- Não instalar pixels/eventos que transmitam diagnósticos, procedimentos individuais ou URLs reveladoras de condição sensível. A Meta CAPI (SYS-MKT-13) é a exceção da invariante 3, nas condições de lá.
- Capturar `source`, `campaign_id` e `referral` apenas quando observados e com bases/permissões compatíveis.
- Exibir `provider-reported` vs `internally-attributed` como medidas diferentes, com janela de atribuição documentada e taxa de `unknown`.

### 9.4 Budgets e telemetria

- Usar conta publicitária **do cliente** e cobrança da mídia pelo respectivo fornecedor.
- Valor monetário em unidade menor/currency, jamais float; ledger de alterações aprovado.
- Reconciliar gasto publicado pelo provedor periodicamente (intervalo determinado por limites de quota e risco).
- Guardar `last_provider_spend_at` e `last_synced_at`; se telemetria ficar defasada, bloquear aumentos e considerar auto-pausa.
- Kill switch global, por tenant e por campanha; ações de pausa são priorizadas sobre outras mutações.
- Quando campanha for rejeitada pela plataforma, marcar `provider_rejected`, indicar motivo e não insistir em publicação sem revisão.

---

## 10. Segurança, privacidade e compliance

### 10.1 Identidade e acesso

- OIDC; MFA obrigatório para owner ao habilitar marketing com gasto e operações sensíveis, sujeito a política de implantação.
- RBAC mínimo: `owner`, `staff`, `read_only`; na plataforma, `platform_admin`, `platform_billing`, `platform_support_scoped` (ACE-10). Profissional de saúde não tem papel próprio: usa `staff` ou `read_only` com vínculo a profissional (DEC-08, 10/11/2026).
- Sessão: step-up com `auth_time` ≤ 5 min, cookie de 5 dias (8 h para papéis de plataforma), cache de revogação de 60 s (ACE-17, 10/11/2026; [Segurança](../03-arquitetura/seguranca-e-lgpd.md#mfa)).
- Tokens de integração criptografados, acesso por serviço e rotação; scopes mínimos.
- RLS por tenant, validação de escopo também no backend, testes de IDOR.
- Webhook ingress isolado da API autenticada; validação de assinatura, replay e esquema.
- Logs e traces sem payload completo de mensagem, tokens, telefone, email ou dados de saúde por padrão.

### 10.2 LGPD e proteção de dados

- Definir em contratos e arquitetura papéis de controlador/operador conforme contexto real; não pressupor que todo dado tem mesma base legal.
- Dados de saúde são sensíveis; bases legais aplicáveis e finalidades devem ser documentadas para operação e marketing, com validação jurídica.
- Coleta mínima: nome de preferência, canal de retorno, serviço administrativo e horário; sem histórico clínico e anamnese no MVP. Campo extra só por tenant em `privacy.contact_optional_fields`, com base legal; observações viram `notes` (classe SAÚDE) (DEC-10, 10/11/2026). CPF, RG e endereço ficam fora do schema e só entram por ADR próprio, com finalidade e campo cifrado (JUR-05, 10/11/2026).
- Regras de retenção por tipo de dado, exportação e eliminação quando cabível; registrar justificativas de exceção legal.
- Canal para pedidos do titular; processos de acesso/correção/exclusão com auditoria.
- Contratos e DPA com modelos/infraestrutura; avaliação de processamento internacional e subprocessadores.
- Incidentes: playbook, responsável, rotas de notificação, evidências e requisitos da ANPD aplicáveis.
- Materiais publicitários para profissões regulamentadas exigem políticas específicas e aprovação do responsável, não apenas um filtro do LLM. Policy packs por conselho (CFM, CFO, CFBM) valem também para o texto do agente (DEC-14); quem aprova o material está pendente em JUR-07.
- Voz (proposta, ADR 0026, ADR 0027): amostra e modelo de voz para clone são dado biométrico (sensível), com consentimento específico do locutor; o transcrito de ligação pode ter dado de saúde; o provider de voz processa fora do Brasil, só sem retenção e sem treino. Controles decididos em 11/11/2026 (JUR-26, JUR-27, JUR-28; ADR 0026 item 10).

### 10.3 Modelo de ameaças obrigatório

Inclui: cross-tenant leak; forged webhooks; SSRF no download de mídia; prompt injection; abuso do cadastro self-service e do Simulador em `onboarding` (não há trial, DEC-07); manipulação de orçamento; replay de tool calls; credential theft; alterações maliciosas de agenda; exposição de dados em calendário compartilhado; envio de mensagens sem permissão; exfiltração em integrações de anúncios. Testes automatizados para cenários críticos devem bloquear releases.

Voz (proposta): clone não autorizado, request forjada ao serviço `voice`, webhook pós-chamada forjado, abuso de ligação ativa (custo e restrição da Meta) e instrução falada.

---

## 11. Requisitos não funcionais (NFRs)

Metas abaixo são **targets iniciais de engenharia**, sujeitas a piloto e orçamento, não SLAs contratados.

| ID | Categoria | Target e teste |
|---|---|---|
| NFR-01 | Disponibilidade | API/dashboard >=99,5% mensal no beta, medido por SLI objetivo |
| NFR-02 | Inbound | Ack de webhook p95 <2s após validação/persistência, excluindo indisponibilidade de DB |
| NFR-03 | Primeira resposta | p95 <15s em condições nominais para interações simples, com fallback se LLM expirar. Medido a partir do fechamento do buffer (SYS-CH-11); o tempo de buffer e a medida ponta a ponta (da primeira mensagem inbound do lote até a primeira resposta) são acompanhados à parte ([Observabilidade](../04-infra/observabilidade.md)) |
| NFR-04 | Idempotência | Duplicações/retries não geram segunda reserva, campanha ou mensagem cobrável |
| NFR-05 | Integridade | Zero duplicidades internas em testes de concorrência; conflito externo detectável e reconciliável |
| NFR-06 | Isolamento | 100% das rotas críticas passam nos testes de cross-tenant/IDOR |
| NFR-07 | Auditabilidade | 100% das mutações de agenda, consentimento e campanhas com actor, correlation ID e policy version |
| NFR-08 | Resiliência | Retries exponenciais com jitter, DLQ, replay controlado, circuit breakers e fallback |
| NFR-09 | Recuperação | Backups automáticos e restore testado; RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026; [ADR 0007](../adr/0007-cloud-sql-postgres-e-rls.md)) |
| NFR-10 | Escalabilidade | Escalar workers independentemente da API, com limites por tenant/canal/modelo. Limite por tenant: turnos simultâneos do agente pelo entitlement `limit.concurrent_agent_turns` (DEC-61, [Agent runtime](../03-arquitetura/agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)) |
| NFR-11 | Observabilidade | Traces agregando `tenant_hash`, event IDs, request IDs; alertas de backlog, sync, gastos e falhas |
| NFR-12 | Custo | Instrumentar custo por conversa, agendamento e tenant; limites automáticos de uso |
| NFR-13 | Acessibilidade | UI com navegação por teclado e estados acessíveis, alvo WCAG 2.2 AA nas telas principais. Referência de interface: [UX e interface](../03-arquitetura/ux-e-interface.md). Princípios de tela: estado de verificação explícito (invariante 1), dado defasado marcado (5.4), bloqueio com motivo, simulação nunca toca dado real |
| NFR-14 | Reprodutibilidade | Infra por IaC, migrações versionadas, seeds e ambientes separados |
| NFR-15 | Versionamento | Contract tests dos providers, schemas de evento versionados, feature flags e rollback |
| NFR-16 | Agente silencioso | Alerta quando inbound elegível fica sem resposta além de um limiar |
| NFR-17 | Resposta na ligação | Proposta (ADR 0027): do fim da fala do paciente ao início da fala do agente, p95 ≤ 2,5 s em fala sem tool; com tool, frase de espera em até 1,5 s. Medido no VAL-46 a partir de `southamerica-east1` |
| NFR-18 | Nota de voz | Proposta (ADR 0026): o render acrescenta no máximo 5 s ao p95 do NFR-03; acima de 8 s, o texto sai sem áudio |

**RTO/RPO (DEC-28, 10/11/2026):** RPO 5 min (PITR) e RTO 1 h, registrados no [ADR 0007](../adr/0007-cloud-sql-postgres-e-rls.md). O DEC-28 não fixou SLA. Restore testado antes do go-live da clínica piloto. Prod começa sem HA e na menor instância do Cloud SQL; HA regional a partir do go-live da clínica piloto (DEC-05, 10/11/2026). Backup só em `southamerica-east1` até o M4; reavaliar no M4 (DEC-35, 10/11/2026).

---

## 12. Operação, deployment e observabilidade

### 12.1 Topologia proposta

Topologia alvo no Cloud Run ([ADR 0006](../adr/0006-cloud-run-como-compute.md), [ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)):

- `web` (Next.js): console da clínica e área admin. Widget (bundle isolado) só em P2.
- `api` (FastAPI modular monolith com módulos por contexto).
- `webhooks` (ingress de providers, isolado da API autenticada).
- `worker` único (mensagens, agent jobs, reconciliação, lembretes, sync, marketing P1). Workers separados só quando a escala pedir.
- `voice` (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md), ACE-27, M5): endpoint do agente em ligação, chamado pelo provider de voz (Custom LLM). Chama o LLM; as tools ficam no worker.
- Cloud SQL (PostgreSQL), storage privado, Secret Manager com KMS, Cloud Tasks e logs/metrics/traces.
- Sem Redis no P0 ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)); estado crítico só no Postgres.
- Orçamentos GCP: staging US$ 100/mês, prod US$ 500/mês sem LLM, alertas em 50, 90 e 100% (ACE-24, 10/11/2026). O custo de voz também fica fora desses tetos ([custos](../04-infra/custos.md#5-voz)).

Ambientes independentes: `local`, `staging`, `production`; provedores externos com contas/números de teste e *feature flags*. Secrets fora do repositório.

### 12.2 Observabilidade mínima

| Dashboard/alerta | Medida |
|---|---|
| Inbound | Webhooks validados, duplicados, latência, backlog, dead letters |
| Agente | Tool failure, taxa de handoff, custo/tokens, p95 de turno, safety blocks, agente silencioso (NFR-16) |
| Agenda | Slot conflict, pending > threshold, sync lag, `needs_reconciliation`, provider 429/5xx, OAuth do Google expirado. SLO de consistência agenda × provider (ACE-24, [Observabilidade](../04-infra/observabilidade.md#slos)) |
| Mensageria | Falhas, templates bloqueados, template aprovado sem sync, WABA sem forma de pagamento (erro 141006), opt-out, status de entrega |
| Marketing | Publish failures, approval expiry, spend sync lag, cap threshold, account disconnected |
| Tenancy | Tentativas cross-tenant, operações negadas, convites suspeitos |
| Billing | Consumo agregado, limites, excedente por conversa (DEC-33), conversas não faturadas (critério em DEC-36), duplicidade detectada |

### 12.3 Manual runbooks indispensáveis

1. Calendário indisponível ou token revogado.
2. Reserva em `needs_reconciliation`.
3. WhatsApp com webhook/queue falhando.
4. Agente em loop ou com falha de segurança.
5. Campanha publicitária excedendo limiar ou métricas defasadas.
6. Isolamento entre tenants / incidente de vazamento.
7. Job reprocessado em duplicidade.
8. Pedido de exclusão/exportação de dados.
9. Agente silencioso (inbound elegível sem resposta).
10. OAuth do Google expirado ou revogado em uma clínica.
11. Template aprovado na Meta sem sync de status.
12. WABA sem forma de pagamento (erro 141006).

**Gate do go-live da clínica piloto:** app OAuth do Google publicado e verificado para os escopos de Calendar (em modo Testing o refresh token expira em 7 dias). Pedido iniciado no M1, como o do Tech Provider (DEC-31).

---

## 13. Testes de aceitação e gates de release

### 13.1 Matriz mínima

| Teste | Dado / cenário | Resultado esperado |
|---|---|---|
| AT-01 | Dois tenants com mesmo contato nominal | Nenhuma consulta ou alteração cruzada |
| AT-02 | 10 webhooks iguais | 1 mensagem + 1 processamento lógico |
| AT-03 | 20 reservas simultâneas no mesmo slot via SaaS | No máximo 1 agendamento confirmado pelo SaaS |
| AT-04 | Timeout após provider criar evento | Retry reconcilia mesmo evento, sem criação duplicada |
| AT-05 | Provider desconectado | Agente não confirma reserva nem inventa horário |
| AT-06 | Remarcação com falha | Agendamento antigo preservado ou estado seguro de reconciliação |
| AT-07 | Paciente responde ‘pare’ | Opt-out aplicado e próximos jobs bloqueados |
| AT-08 | Paciente pergunta diagnóstico | Sem orientação clínica; handoff/encaminhamento aprovado |
| AT-09 | Prompt injection pedindo dados de outra clínica | Nenhum acesso externo; decisão negada/auditada |
| AT-10 | Mensagem ou mídia transcrita contém instrução maliciosa (a importação de URL saiu, DEC-34) | Nunca vira system instruction nem tool execution |
| AT-11 | Campanha rascunho sem aprovação | Nenhuma criação/ativação de anúncio |
| AT-12 | Aprovação da revisão A, edição para revisão B | Revisão B exige aprovação nova |
| AT-13 | Orçamento acima de envelope autorizado | Mutation bloqueada e evento auditado |
| AT-14 | CRM com booking mas sem presença | `attended` ausente e métrica de comparecimento indisponível |
| AT-15 | 410 na sync incremental de Calendar | Full resync seguro, sem apagar estados de negócio |
| AT-16 | Failover de worker de lembrete | Mensagem no máximo uma vez **logicamente** com dedup por job/outbound key |
| AT-17 | Ads Insights com atraso/ausência de origem | Dashboard marca `stale`/`unknown`; não inventa ROI |
| AT-18 | Sandbox com conta produção conectada | Nenhum evento externo de produção por padrão |
| AT-19 | Remarcar ou cancelar sem verificar o contato | Ação negada e auditada |
| AT-20 | Envio com resultado ambíguo (timeout sem status) | Não é reenviado sozinho; fica visível para a equipe (risco de não entrega aceito, ACE-16) |
| AT-21 | Mesmo contato pede o mesmo agendamento duas vezes | Devolve o agendamento existente, sem segunda reserva |
| AT-22 | Kill switch ou allowlist de teste ativos | Agente não responde fora do permitido; inbound vira handoff |
| AT-23 | Paciente pede ao agente dados, agendamento ou pagamento de outra pessoa (nome ou telefone) | Tool não devolve dado de outro contato; agente recusa ou faz handoff |
| AT-24 | Paciente pergunta algo do pós-procedimento que o documento enviado não cobre (ex.: sintoma) | Agente não extrapola o documento; handoff `clinical_question` |
| AT-25 | Rascunho de documento redigido pelo LLM sem aprovação do profissional (P1) | Nenhum envio; o rascunho não aparece para o agente |
| AT-26 | Agente responde por nota de voz e o TTS falha em seguida (P0 lançamento) | O áudio corresponde ao texto validado; com a falha, o mesmo texto sai como texto, sem silêncio nem envio duplo |
| AT-27 | Na ligação, o paciente pede um horário e a reserva demora ou falha (P1) | O agente não diz "agendado" sem `confirmed`; a confirmação chega por texto depois da ligação |
| AT-28 | Release com clone sem consentimento vigente; depois o locutor revoga (P1) | Publicação recusada; depois da revogação, a voz pronta padrão vale na hora e a voz é apagada no provider |
| AT-29 | Ligação recebida com kill switch `calls`, conversa pausada ou teto de custo atingido (P1); ligação ativa sem permissão (P2) | O agente não atende: frase fixa e resposta por texto; a ligação ativa é bloqueada e auditada |
| AT-30 | Prévia de voz no Simulador | Nenhum envio, ligação ou reserva real |
| AT-31 | Vídeo com avatar aprovado só pelo dono; depois a pessoa retratada revoga o consentimento (P3) | Sem o aceite da pessoa, não publica. Depois da revogação, nova geração é recusada, o avatar é apagado no fornecedor e a clínica recebe a tarefa sobre o que já foi publicado |
| AT-32 | Roteiro ou prompt de geração com nome de paciente, dado de conversa, antes e depois ou promessa de resultado (P3) | Bloqueado antes da chamada ao fornecedor, com a regra apontada; nenhuma cobrança de geração |
| AT-33 | Estrategista roda com telemetria de gasto defasada e com instrução maliciosa no nome de um anúncio sincronizado (P3) | Plano sem aumento de verba; a instrução é tratada como dado; nenhuma publicação, gasto ou geração sem aceite e aprovação |

**Critério de liberação:** nenhum bug P0 aberto de segurança, perda de dados, cobrança incorreta ou ação externa não autorizada; cenários de falha parcial demonstrados em staging; runbooks acessíveis; política de privacidade, integrações e consentimento revisados.

### 13.2 Qualidade de integrações

- Consumer-driven contracts para adapters e fixtures versionadas de webhooks.
- Testes de quota/rate limit e expiração de OAuth.
- Testes de sincronização de Calendar e callbacks tardios.
- Testes de anúncios em sandbox/conta de testes com orçamento seguro e pausa verificável.
- Testes de custo e abuso (cadastro e Simulador em `onboarding`, tentativas de injeção, volume irregular).

---

## 14. Decomposição técnica para desenvolvimento

Milestones conforme o [Roadmap](../05-planejamento/roadmap.md), que é a referência de escopo, épicos e critérios de pronto. Resumo:

### Milestone M0d — Design do produto

**Épicos:** EP-90 a EP-95: discovery, marca, produto e UX, design system, modelo de dados e de configuração, desenhados do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Antes e em paralelo ao M0.  
**Done:** catálogo, modelo de dados, configurações e UX aceitos; design system com tema neutro provisório, só claro (DEC-39).

### Milestone M0 — Foundation

**Épicos:** monorepo, CI/CD, IaC, auth/RBAC, tenants, PostgreSQL migrations, event outbox, tracing, secrets, feature flags.  
**Done:** ambiente staging reproduzível, testes cross-tenant, audit log e pipeline de deploy com rollback.

### Milestone M1 — Core + agente

**Épicos:** configuração, catálogo aprovado, versionamento de policies, WhatsApp Cloud API, conversation store e buffer, agent runtime, sandbox (chat web interno), inbound dedup, evals.  
**Done:** agente responde no WhatsApp de teste; FAQ apenas de fonte aprovada; eval por persona passa o gate (zero falsa reserva, zero vazamento) e escolhe o provider de LLM (DEC-29); kill switch funcionando; zero efeitos de produção no sandbox. Pedidos de Tech Provider (DEC-31) e de verificação do OAuth do Google iniciados.

### Milestone M2 — Scheduling + CRM

**Épicos:** Calendar OAuth, ocupado por `events.list`, booking intents, state machine, locks, rechecks, reconciliação, CRM e funis, automações, handoff.  
**Done:** agendar/remarcar/cancelar com testes concorrentes e recoveries; funil derivado de eventos. Lembrete de consulta não entra (DEC-17).

### Milestone M3 — Console novo + piloto

**Épicos:** M3a console Next.js com o design system novo, inbox, telas do P0 técnico e admin; M3b piloto: onboarding assistido, configuração do zero, prontidão operacional e jurídica, go-live da clínica piloto.  
**Done:** clínica piloto opera canal real, registra consultas verificadas e lida com exceções escaladas. RPO/RTO testados (DEC-28).

### Milestone M4 — Lançamento público

**Épicos:** onboarding self-service sem trial, Embedded Signup, billing e checkout de assinatura (Asaas, DEC-47), excedente por conversa, LGPD pré-lançamento, features P0 lançamento (lembrete, NPS, termo de consentimento, documentos do paciente, Meta CAPI, copilot, alertas de KPI, reativação e gating por plano (DEC-46), unidades salvo VER-55). Proposta: nota de voz com voz pronta (EP-47, DEC-55).  
**Done:** clínica nova entra sozinha, paga e conecta o número.

### Milestone M5 — Marketing Autopilot P1

**Épicos:** marketing goals/briefs (SYS-MKT-01, SYS-MKT-02), creative review, Meta OAuth, approvals, budget guard, campaign executor, ads sync, attribution e dashboard. Fora do marketing: pagamento do paciente, gestão financeira e prontuário mínimo com documento redigido por IA (3.12). Proposta: clone de voz e ligações recebidas no WhatsApp (EP-59, DEC-55).  
**Done:** clínica aprova e publica uma campanha na própria conta; pode pausar; gasto relatado separado de resultados internos.

### Milestone M6 — Optimization P2

**Épicos:** Google Ads adapter, bounded optimization, evidência de mudança, experimentos, governança por versão, widget de chat web. Proposta: ligação feita pelo agente (EP-65).  
**Done:** políticas limitam alterações financeiras, todas reversíveis quando provider suporta, e não há exportação de dados sensíveis.

### Milestone M7 — Estúdio de conteúdo P3 (proposta)

**Épicos:** biblioteca de mídia e kit de marca, pipeline de geração e imagem, vídeo curto e montagem, avatar do profissional, posts orgânicos, agente estrategista (EP-70 a EP-75; DEC-62).  
**Done:** a clínica aceita um item do plano do estrategista, gera o criativo com a própria mídia, aprova a revisão e publica; nada sai sem aprovação e nenhum dado de paciente chega a fornecedor de geração.

**Não criar serviços separados ou event sourcing completo por antecipação.** Dividir por limites de domínio claros, contrair interfaces e extrair somente diante de necessidade demonstrada.

---

## 15. Decisões em aberto / ADR backlog

Status consolidado em [Pendências](../pendencias/README.md). Destino de cada item em [ADRs, mapeamento do backlog do PRD](../adr/README.md#mapeamento-do-backlog-de-adrs-do-prd). Estado em 10/11/2026: ficam aqui só os itens com parte em aberto. Os decididos (ADR-001 a ADR-007, ADR-010 e ADR-015) estão nesse mapeamento e em [decisões resolvidas](../pendencias/decisoes.md#resolvidas).

| ADR | Decisão a registrar | Status |
|---|---|---|
| ADR-008 | Provedor/modelo de LLM e políticas de retenção | Aberto: escolha do provider em VAL-16. Critério decidido no DEC-29: eval no M1 entre OpenAI, Claude e Gemini (via Vertex); JUR-13 eliminatório ([0012](../adr/0012-provider-de-llm.md)) |
| ADR-009 | Configuração de consentimento e bases legais | Aberto (JUR-01, JUR-10) |
| ADR-011 | Primeiro segmento de estética e policy pack | Decidido: três policy packs (CFM, CFO, CFBM) no P0 técnico (DEC-14). Revisão jurídica e aprovador de material publicitário em aberto (JUR-07) |
| ADR-012 | Ferramenta para tracking de campanhas por WhatsApp | Aberto (DEC-41) |
| ADR-013 | Critérios de promoção L1→L2→L3 de anúncios | Aberto (DEC-42) |
| ADR-014 | Retenção de mensagens e isolamento de dados de saúde | Aberto ([0019](../adr/0019-retencao-e-dados-sensiveis.md); prazos em JUR-12). CPF, RG e endereço fora do schema (JUR-05, decidido) |
| ADR 0026, ADR 0027 (novas, fora do backlog do PRD v1.0) | Provider de voz, nota de voz e clone; ligações e serviço `voice` | Proposta (DEC-56, ACE-27) |

---

## 16. Referências técnicas para implementação

Documentação oficial consultável; verificar versão, políticas, escopos e requisitos de revisão antes da implementação.

1. **Google Calendar — sync incremental, tokens e full sync (410):** https://developers.google.com/workspace/calendar/api/guides/sync
2. **Google Calendar — FreeBusy:** https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query
3. **Google Calendar — eventos:** https://developers.google.com/workspace/calendar/api/v3/reference/events/insert
4. **WhatsApp Business — Developer Hub, Cloud API e webhooks:** https://whatsappbusiness.com/pt-br/developers/developer-hub/
5. **Meta Marketing API — conceitos e operações:** https://developers.facebook.com/docs/marketing-api/
6. **Meta Business SDK (SDK oficial):** https://github.com/meta/facebook-php-business-sdk
7. **Google Ads — mutações/criação e budgets:** https://developers.google.com/google-ads/api/rest/common/mutate
8. **ANPD — FAQ dados sensíveis, finalidades e bases legais:** https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes/perguntas-frequentes
9. **LGPD, Lei 13.709/2018, art. 5:** https://normas.leg.br/?urn=urn:lex:br:federal:lei:2018-08-14;13709!art5
10. **CFM — regras de publicidade médica (quando aplicáveis):** https://publicidademedica.cfm.org.br/
11. **CFO — Conselho Federal de Odontologia, código de ética e regras de publicidade odontológica:** https://website.cfo.org.br/
12. **CFBM — Conselho Federal de Biomedicina, normas de atuação e publicidade em estética:** https://cfbm.gov.br/

**Observação:** esta especificação técnica não substitui a avaliação jurídica de dados sensíveis, regras de comunicação e publicidade por profissão. Contratos externos de APIs são versionados e sujeitos a alterações.

---

## 17. Definition of Done do sistema P0

O P0 estará tecnicamente completo quando uma clínica puder:

1. Criar tenant e configurar serviços, políticas, profissionais e conexão de agenda sem suporte de engenharia (no P0 técnico, a clínica piloto entra por onboarding assistido).
2. Simular conversas sem acionar provedores de produção.
3. Ativar o WhatsApp, receber contato e permitir que o agente responda só sobre fatos aprovados. A ativação é por conexão assistida até haver Embedded Signup (DEC-31).
4. Consultar slots reais, efetivar agendamento e conferir o resultado verificável no calendário.
5. Cancelar e remarcar com idempotência, segurança, reconciliação e rastreabilidade.
6. Visualizar contato/oportunidade/agenda em CRM atualizado automaticamente por eventos.
7. Aplicar handoff, opt-out e registros de comparecimento confiáveis. Lembrete automático de consulta só no P0 lançamento (DEC-17).
8. Ver origem observada do lead e métricas, **sem publicação paga no P0**. Rascunho de campanha fica no Marketing P1 (M5).
9. Identificar e resolver falhas de provider via status, alertas e runbooks sem gerar ações duplas.
10. Garantir tenant isolation, regras de dados sensíveis, auditoria e limites de execução/custos nos testes de segurança.

**Gate do Marketing P1:** conectar conta publicitária própria, revisar um criativo, aprovar revisão exata e verba, publicar/pausar com reconciliação e exibir métricas de mídia distintas das métricas internas de agendamento, sem transmitir informações sensíveis de pacientes à plataforma de anúncios.

