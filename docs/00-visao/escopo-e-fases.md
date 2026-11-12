# Escopo e fases

O que entra em cada fase da plataforma nova e o que fica fora. Ajusta as fases do [PRD](../02-requisitos/system-prd.md) (seções 1.2, 14 e 17) ao fato de a v0 já operar no WhatsApp e de a clínica piloto entrar por ele.

Datas, épicos e sequência estão em [Roadmap](../05-planejamento/roadmap.md) e [Épicos](../05-planejamento/epicos.md). Este documento define só o escopo. A correspondência entre estas fases e os milestones M0 a M7 está no [Roadmap](../05-planejamento/roadmap.md). Os rótulos PRD-Mx abaixo seguem a numeração do PRD v1.0; o PRD v1.1 adota a do roadmap.

## O ajuste principal

O PRD foi escrito como produto novo: chat web e sandbox primeiro, WhatsApp só no lançamento público. A realidade é outra:

- As clínicas da v0 já usam o agente no WhatsApp todos os dias, com agendamento direto no Google Agenda, lembretes de reengajamento de lead, follow-ups por template, handoff e CRM automático.
- A equipe já usa o painel (conversas, agenda, CRM, templates, relatórios).
- Não há migração de dados da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). A clínica piloto (estética) entra por onboarding normal, configurada do zero no console. Clínicas da v0 entram depois pelo mesmo onboarding.

Critério de fase (DEC-46, 10/11/2026): o P0 técnico é o mínimo para a clínica piloto operar (canal, agente, agenda, CRM básico, inbox, configuração mínima). Por isso o WhatsApp vem para o P0 técnico. Ser da v0 não dá precedência: o que o piloto não precisa vai para o P0 lançamento ou depois.

A v0 é **referência** ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md), [ADR 0021](../adr/0021-sem-migracao-da-v0.md)): capacidades, comportamento e lições informam o catálogo e o desenho, sem piso nem gate. Tela, rota, nome, dado e comportamento são redesenhados. Não se replica tela, menu ou schema da v0. As capacidades da v0 estão em [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md); as features novas, no [Catálogo de features](../02-requisitos/catalogo-de-features.md).

## Fases

```mermaid
flowchart LR
  F[Fundação<br/>M0d design + M0] --> P0T[P0 técnico<br/>mínimo para o piloto]
  P0T --> PIL[Piloto<br/>clínica piloto]
  PIL --> P0L[P0 lançamento<br/>novas clínicas]
  P0L --> P1[P1<br/>Meta Ads supervisionado]
  P1 --> P2[P2<br/>otimização limitada]
  P1 --> P3[P3<br/>estúdio de conteúdo<br/>proposta]
```

### Fundação (roadmap M0d e M0; PRD-M0)

M0d: discovery, produto e UX, design system, marca, modelo de dados e modelo de configuração ([roadmap](../05-planejamento/roadmap.md#m0d-design-do-produto)). M0: monorepo, CI/CD, Terraform, projetos GCP, Cloud SQL, auth e RBAC, tenants, migrações, outbox, tracing, segredos, feature flags.

Pronto quando: staging reproduzível, testes cross-tenant, audit log, deploy com rollback. Detalhe em [04-infra](../04-infra/gcp-topologia.md).

### P0 técnico: núcleo + capacidades da v0

Roadmap M1, M2 e M3a (PRD-M1 e PRD-M2). Traz o WhatsApp para cá.

| Capacidade | Origem | Nota |
|---|---|---|
| Tenant, usuários, RBAC, convites | PRD | Onboarding assistido pela operação até o P0 lançamento |
| Serviços, profissionais, disponibilidade, conhecimento e policy em release versionado | PRD | Modelo novo em [Configurações](../03-arquitetura/configuracoes.md). A clínica configura do zero no console. Unidades vão para o P0 lançamento, salvo se a clínica piloto tiver mais de uma (VER-55; DEC-46) |
| Policy packs CFM, CFO e CFBM | PRD ADR-011 | Os três no P0 técnico (DEC-14, 10/11/2026). Revisão jurídica dos três antes do piloto (JUR-07, [R-26](../05-planejamento/riscos.md#registro)) |
| Persona por clínica como configuração versionada | Novo (ACE-09) | A persona é escrita nas seções do release; prompts da v0 são só referência, não convertidos. Ver [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Sandbox do agente (chat web interno) | PRD | Usado para validar cada clínica antes do go-live |
| **WhatsApp Cloud API** (inbound, outbound, mídia, templates, status, janela de 24h) | PRD P0 lançamento → **P0 técnico** | A clínica piloto opera no WhatsApp |
| Áudio transcrito, imagem descrita, PDF | v0 (referência) | Já em produção na v0 |
| Buffer de mensagens em sequência, anti-loop com outros robôs | v0 (referência) | Já em produção na v0 |
| Google Calendar: disponibilidade, reservar, remarcar, cancelar, link do Meet, reconciliação | PRD + v0 (referência) | `needs_reconciliation` é novo |
| Handoff, opt-out, kill switch | PRD | Hoje o handoff é `ai_paused` |
| Controles de ativação: pausa de automações por tenant, allowlist de teste do agente (F-IAG-14) | Novo | Usados no go-live da clínica piloto (DEC-46) |
| Checagem de elegibilidade no envio (janela, template, opt-out, consentimento mínimo) | PRD invariante 8, SYS-CH-04, SYS-AUT-02 | Vale desde a clínica piloto, porque o sistema envia follow-ups e templates por conta própria. Consentimento por finalidade completo fica no P0 lançamento |
| Reengajamento na janela e fora da janela (F-AUT-01, F-AUT-02) | v0 (referência) | Na v0: nudges e follow-ups (`send-nudges`, `send-followups`, pg_cron). No novo: `scheduled_jobs` |
| Registro de comparecimento (`attended`/`no_show`, `attendance_source=manual_verified`) pela equipe | PRD invariante 7, SYS-SCH-08 + v0 (referência) | EP-24. Base dos indicadores de comparecimento e de origem (F-ANL-02, F-ANL-05). Na v0: marco de `vw_lead_marcos` e relatório semanal em SQL manual |
| CRM automático (contato, oportunidade, funil) | PRD + v0 (referência) | Funis configuráveis; cada etapa mapeia para um estado canônico de oportunidade (F-CRM-03, C5) |
| Origem do lead (incluindo `ctwa_clid`) | PRD + v0 (referência) | Na v0 desde 06/11/2026 |
| Console da clínica com o que o piloto precisa: atendimento, agenda, funil, contatos, configuração do agente, templates, indicadores | v0 (referência) | Interface nova em Next.js, sem replicar telas nem menu da v0. Ver [UX e interface](../03-arquitetura/ux-e-interface.md) e [Frontend](../03-arquitetura/frontend.md) |
| Admin da plataforma: clínicas, usuários, conexões, onboarding | v0 (referência) | Área do mesmo app `web` |
| Alerta de agente silencioso, backlog de filas, sync de agenda | Lição operacional | Ver [Observabilidade](../04-infra/observabilidade.md) |
| Evals do agente com dataset versionado | PRD 7.4 | Gate do M1 por segurança (zero falsa reserva, zero vazamento) e pela escolha do provider de LLM (DEC-29, DEC-46). Gate antes de ligar o agente em cada clínica |

Os itens `*` do catálogo (copilot, alertas de KPI, reativação, gating por plano), o checkout, a Meta CAPI e o lembrete de consulta saíram do P0 técnico (DEC-13, DEC-17, DEC-46, 10/11/2026). Ver P0 lançamento.

Pronto quando:

- a clínica de teste em staging opera ponta a ponta no WhatsApp;
- as features P0 técnico do [catálogo](../02-requisitos/catalogo-de-features.md) estão entregues. O teste compara resultado, não tela;
- o app OAuth do Google está publicado em produção (não Testing) e a verificação dos scopes de Calendar foi iniciada ou concluída ([ADR 0014](../adr/0014-calendar-provider-google.md)). Em Testing, o refresh token expira em 7 dias.

### Piloto (roadmap M3b)

Onboarding e go-live da clínica piloto (estética), como qualquer cliente: cadastro assistido pela operação, configuração do zero no console, conexão do WhatsApp, OAuth do Google feito pela clínica e eval antes de ligar o agente. Sem migração de dados da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). A prontidão operacional e jurídica (runbooks, restore testado, RPO e RTO, retenção, DPAs) vem antes do go-live; ver [Roadmap](../05-planejamento/roadmap.md). Clínicas da v0 entram depois pelo mesmo onboarding. O desligamento da v0 fica fora deste plano.

### P0 lançamento: novas clínicas (roadmap M4 = PRD-M3, ajustado)

Abrir a plataforma para clínicas novas.

| Capacidade | Nota |
|---|---|
| Cobrança self-service e medição de uso para clínicas novas | Checkout de assinatura (Asaas, DEC-47), plano e gating por plano (F-COB-02, F-COB-03) entram aqui (DEC-46, 10/11/2026). Sem trial (DEC-07, 10/11/2026). Excedente de `quota.conversations_month` cobrado por conversa (DEC-33, 10/11/2026), com DEC-36 fechado antes |
| Onboarding self-service (SYS-ID-01) com Embedded Signup | Modelo B (Tech Provider + Embedded Signup) para clínicas novas, pedido no M1; a clínica piloto fica no modelo A (DEC-31, 10/11/2026; [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)). Sem aprovação a tempo, conexão assistida (DEC-31) |
| Consentimento por finalidade (EP-43) e revisão jurídica das bases legais | Antes de abrir (PRD ADR-009). A checagem de elegibilidade no envio já vem do P0 técnico |
| Runbooks e testes de segurança | PRD 12.3 e 13 |
| Itens que saíram do P0 técnico: copilot (F-ATD-12), alertas de KPI (F-ANL-07), reativação (F-AUT-08), unidades (F-AGN-10, salvo VER-55), agendamentos por especialista (F-ANL-03), desempenho da equipe (F-ANL-04), restante do painel do contato (F-ATD-13) | DEC-46, 10/11/2026: o piloto opera sem eles |
| Meta CAPI (F-MKT-11) | Opt-in por clínica, desligada por padrão, sem procedimento nem dado de saúde, dados por hash, gatilho `appointment.booked`, outbox com `event_id` determinístico (DEC-13, 10/11/2026). Depende do parecer JUR-11 |
| Lembrete automático de consulta (F-AUT-03, SYS-AUT-01/02) | Depois do go-live da clínica piloto, até o lançamento. Desligado por padrão, 1 lembrete 24 h antes (DEC-17, 10/11/2026) |
| Pesquisa NPS (F-AUT-09) | DEC-23, 10/11/2026. Desligada por padrão. O simulador financeiro da v0 (F-ANL-08) saiu do plano (DEC-54) |
| Termo de consentimento do procedimento (F-PRV-07) | DEC-37, 10/11/2026. Assinatura pelo Autentique (DEC-51, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)). Base legal, classe de dado (saúde) e retenção em JUR-22, que bloqueia a feature |
| Documentos do paciente (F-DOC-01 a F-DOC-04) | DEC-52, 10/11/2026, [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md). Modelos por serviço só com variáveis, PDF enviado pelo WhatsApp depois de `attended`, reenvio pela equipe, agente lê só os documentos enviados. Base legal e retenção em JUR-25 |
| Nota de voz do agente com voz pronta (F-IAG-15, F-CFG-14) | Proposta (DEC-55, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)). Desligada por padrão (`agent.voice.reply_mode = never`). Google Cloud TTS com vozes Chirp 3 HD (DEC-56, 11/11/2026) |

Dois itens P0 do PRD saem desta fase (mantido no DEC-46, 10/11/2026): briefing de campanha e rascunho de textos (SYS-MKT-01, SYS-MKT-02) vão para o P1, e o widget de chat web para o site da clínica vai para o P2, sob demanda. Ver [Roadmap](../05-planejamento/roadmap.md#mudanças-em-relação-ao-prd).

Entram aqui também capacidades da v0 que o [catálogo](../02-requisitos/catalogo-de-features.md) põe no P0 lançamento: cadastro self-service, score de lead, custo de envio por template, aniversários e NPS, cupom, indicações, sugestões, pagamentos e calculadora e dashboard da plataforma. O checklist de ativação (F-ONB-02) fica no P0 técnico, porque é o gate que impede ligar o agente do piloto sem agenda, WhatsApp e teste (DEC-46). A importação do site como rascunho saiu (DEC-34).

Pronto quando: itens 1 a 10 da Definition of Done do PRD (seção 17), exceto a parte de campanha do item 8, que vai para o P1. Ver [Roadmap, M4](../05-planejamento/roadmap.md#m4-lançamento-público-self-service).

### P1: marketing supervisionado e capacidade (roadmap M5 = PRD-M4)

| Capacidade | Nota |
|---|---|
| Briefing de campanha e rascunho de textos | PRD P0, movido para cá. Copy só com fatos aprovados |
| Meta Ads: conectar conta, aprovar revisão exata e verba, publicar, pausar, sincronizar métricas | PRD-M4. A Gestão de Tráfego atual só lê métricas e sugere, e o sync nunca foi agendado |
| Teto de verba, alertas e kill switch de campanha | PRD SYS-MKT-07 |
| Capacidade de agenda agregada para planejar campanhas | Sem identificar pacientes |
| Atribuição: gasto da plataforma vs agendamentos internos | Medidas separadas |
| Pagamento do paciente pelo chat (F-FIN-01 a F-FIN-05) | O agente envia link de pagamento (Asaas, subconta da clínica). Por serviço: sem cobrança, sinal obrigatório ou cobrança sem bloquear a agenda ([ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md); DEC-45, DEC-47, 10/11/2026) |
| Validação de pagamento pelo sistema (F-FIN-07) | O sistema valida contra o Asaas; o agente só lê o estado. Comprovante não confirma; pagamento fora do link vai para a equipe |
| Prontuário mínimo e documento redigido por IA (F-DOC-05, F-DOC-06) | DEC-38 e DEC-52, 10/11/2026, [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md). Evolução clínica por atendimento, escrita por quem atendeu; o LLM redige o documento a partir dela e o profissional aprova antes do envio. O agente de conversa não lê a evolução. Regras legais em JUR-24 |
| Gestão financeira (F-FIN-06) e nota fiscal ao paciente (F-FIN-08) | Recebimentos, a receber, estornos e saldo, só do que passa pela plataforma ([ADR 0025](../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)), liberada por plano (DEC-50). NFS-e pela subconta da clínica (VER-57) |
| Precificação por procedimento (F-FIN-09) | Proposta ([ADR 0030](../adr/0030-precificacao-por-procedimento.md), ACE-30; fase e plano em DEC-67). Custo por procedimento a partir de parâmetros que a clínica informa (insumos, tempo do profissional, comissão, taxa de cartão, imposto), margem atual e preço sugerido por margem alvo. É estimativa: não entra nos números da gestão financeira e não muda preço sozinha |
| DRE gerencial (F-FIN-10) | Proposta ([ADR 0031](../adr/0031-dre-gerencial.md), ACE-31; fase e plano em DEC-68). Resultado do mês em quatro linhas: receita (a da plataforma mais lançamento manual), custo dos procedimentos (da precificação), despesas fixas (lançamento manual) e marketing (gasto sincronizado do Meta Ads). É visão gerencial, não contábil nem fiscal; não muda os números da gestão financeira. Sem conciliação bancária nem contas a pagar |
| Clone de voz da equipe e ligações recebidas no WhatsApp (F-CFG-15, F-IAG-16, F-ATD-17, F-PRV-08) | Proposta (DEC-55, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). WhatsApp Calling com mídia na ElevenLabs Enterprise, com retenção zero (DEC-56), e cérebro no runtime único; sem transferência ao vivo (DEC-59); só transcrito |

Pronto quando: gate do Marketing P1 do PRD (seção 17).

### P2: otimização limitada (roadmap M6 = PRD-M5)

| Capacidade | Nota |
|---|---|
| Google Ads | PRD-M5 |
| Ajustes automáticos dentro de envelope aprovado (L3) | L4 proibido |
| Múltiplas unidades por tenant | PRD. O atendimento presencial por unidade fica no P0 lançamento, salvo VER-55 (DEC-46, 10/11/2026); P2 é a gestão de várias unidades |
| Integração com ERPs clínicos | Sob demanda |
| Widget de chat web para o site da clínica | PRD P0, movido para cá. Sob demanda |
| Ligação feita pelo agente (F-IAG-17) e telefone comum | Proposta (DEC-55). Só transacional, com permissão de ligação. Telefone comum (PSTN) sob demanda (VER-62) |

### P3: estúdio de conteúdo e estrategista (roadmap M7, proposta)

Proposta em [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md) e [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md) (edição de vídeo, ACE-32); fase e escopo em DEC-62. Não existe no PRD v1.0. Depende do P1 (conexão Meta, aprovação, métricas), não do P2: a ordem entre P2 e P3 é decisão do dono.

| Capacidade | Nota |
|---|---|
| Biblioteca de mídia própria e kit de marca (F-CNT-01, F-CNT-02) | Fotos e vídeos da clínica, com declaração de direitos. Sem imagem de paciente |
| Geração de imagem; geração e edição de vídeo curto (F-CNT-03, F-CNT-04) | Só com fatos aprovados, mídia própria e regras do conselho. API de fornecedor atrás de adapter; fornecedor em DEC-63, depois do piloto VAL-49. Edição de vídeo gerado ou próprio: cortar, juntar, transições, legenda automática, trilha, exportação em 9:16, 1:1 e 16:9, capa e kit de marca ([ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)). Trilha só com direito de uso comprovado (DEC-70, JUR-33) |
| Avatar do profissional (F-CNT-05, F-PRV-09) | Só a própria pessoa, com termo e gravação de consentimento; cada vídeo exige o aceite dela. Rosto e voz são biometria (JUR-30) |
| Posts orgânicos em Instagram e Facebook (F-CNT-06 a F-CNT-09) | Calendário, aprovação da revisão exata, publicação na hora ou agendada, métricas. Depende das permissões da Meta (VER-65) |
| Agente estrategista de campanhas (F-MKT-14) | Lê métricas da Meta, atribuição interna e capacidade agregada; propõe plano de campanhas, criativos e posts. Não publica nem gasta: cada item passa pela aprovação do P1 (DEC-66) |

Pronto quando: a clínica recebe um plano do estrategista, aceita um item, gera o criativo com a própria mídia, aprova a revisão e vê o post publicado e medido; AT-31 a AT-33 passam. Edição de vídeo: AT-36 passa.

### Backlog do Glow Hub

Itens do backlog atual (repositório privado `glow-hub-docs`, `docs/01-produto/backlog.md`) que não estão no PRD. Ficam para depois do P0 técnico e são priorizados em [Épicos](../05-planejamento/epicos.md):

- Tempo médio de resposta humana por atendente.
- Alerta de lead quente.
- Copilot com contexto de reativação.
- Painel do contato completo na conversa: remarcar, mudar etapa, etiquetar (F-ATD-13, parte P0 lançamento). Dados do contato, próximos agendamentos e o atalho de agendar a partir da conversa estão no P0 técnico.
- Alerta de margem no orçamento.
- Ignorar agradecimentos repetidos depois de encerrada a conversa.
- Score de lead com refinamento por IA. O score da v0 vai para o backend no P0 lançamento.
- Modo em que a IA observa o humano antes de assumir (grande escopo). P2, sob demanda.

"Ativar Gestão de Tráfego" (alta prioridade no backlog) é coberto pelo P1. Termo de consentimento entra no P0 lançamento (DEC-37). Evolução clínica (prontuário mínimo) entra no P1 (DEC-38); anamnese e vertical cirúrgico seguem fora.

## Fora de escopo

União do PRD (seção 1.2) com o fora de escopo e as decisões de produto tomadas na v0 (coluna Fonte: "Glow Hub").

| Item | Fonte |
|---|---|
| Diagnóstico, prescrição, triagem médica, avaliação ou orientação clínica individual pelo agente ou pelo sistema | PRD. Documento aprovado pelo profissional é ato dele (F-DOC-06) |
| Prontuário clínico além da evolução por atendimento | PRD. Estava em "grande escopo" no backlog do Glow Hub. A evolução entra no P1 (DEC-38, 10/11/2026) |
| Anamnese estruturada | PRD. Estava em média prioridade no backlog do Glow Hub |
| Convênios | PRD |
| Retargeting, custom audiences ou lookalikes com dados de pacientes ou de saúde | PRD |
| Compra de listas de pacientes | PRD |
| Automação publicitária irrestrita (L4) | PRD |
| Base de conhecimento por upload | Glow Hub |
| Antes e depois por IA | Glow Hub (risco jurídico). Vale também para o Estúdio de conteúdo do P3, junto com resultado de procedimento simulado, depoimento sintético e imagem de paciente ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)) |
| Monitoramento de reputação, radar de tendências | Glow Hub |
| Estoque, conciliação bancária, contabilidade, contas a pagar, fluxo de caixa e comissão | Glow Hub; [ADR 0025](../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md). A gestão financeira registra só os recebimentos feitos pela plataforma (F-FIN-06, P1). Lançamento manual pode entrar depois, se for preciso. Proposta: a DRE gerencial (F-FIN-10, [ADR 0031](../adr/0031-dre-gerencial.md)) traz lançamento manual de receita por fora e de despesa fixa, só para a DRE; conciliação bancária, contabilidade, contas a pagar e fluxo de caixa seguem fora. Proposta: a precificação (F-FIN-09, [ADR 0030](../adr/0030-precificacao-por-procedimento.md)) usa custo de insumo e percentual de comissão como parâmetros de cálculo, sem controlar estoque nem calcular ou pagar comissão |
| Simulador financeiro sem dado real (F-ANL-08) | DEC-54, 10/11/2026 |
| App nativo, assinatura pela App Store | Glow Hub |
| Trial | DEC-07, 10/11/2026: sem trial nem estado `trialing`. Simulador liberado em onboarding não é trial |
| Importar dados públicos do site como rascunho de configuração (SYS-CFG-03, F-ONB-03) | DEC-34, 10/11/2026 |
| WhatsApp não oficial (QR code) | Glow Hub |
| Transcrição de consulta, automação em máquina virtual, base multimodal | Glow Hub, descartados em benchmarks. Transcrição da ligação atendida pelo agente é outra coisa (F-IAG-16) |
| Serviços separados ou event sourcing completo por antecipação | PRD, seção 14 |
| Temporal ou engine de workflow dedicada no P0 | PRD ADR-007 |
| Clone de voz de paciente, de terceiro ou de figura pública; clone da voz de outra pessoa da equipe | [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) |
| Ligação ativa de marketing ou discagem em massa | [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md) |
| Transferir a ligação do WhatsApp para telefone fixo ou celular | Termos da Meta (nenhuma perna em PSTN); [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md) |
| Gravação do áudio da ligação | Fora; exige ADR nova (JUR-28) |
| Responder comentário ou mensagem direta do Instagram; publicar em outras redes; post automático sem aprovação | [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) |
| Avatar ou voz sintética de paciente, de terceiro ou de figura pública | [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) |
| Editor de vídeo livre: timeline com várias faixas, efeitos, filtros de rosto ou de corpo, keyframes, edição colaborativa em tempo real, reenquadramento automático por IA | [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md). A edição do P3 fica nas oito operações fechadas |
| Trilha da biblioteca de música da Meta ou áudio de terceiros sem direito de uso; arquivo de legenda separado (SRT) | [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md) |

## Em aberto

Status consolidado em [Pendências](../pendencias/README.md).

Fases propostas da voz e das ligações: DEC-55. Fase e escopo do Estúdio de conteúdo (P3): DEC-62. Edição de vídeo: ACE-32; origem da trilha sonora: DEC-70. Itens resolvidos: seções Resolvidas de [Pendências](../pendencias/README.md).
