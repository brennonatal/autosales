# 1. Fronteiras, atores e escopo de versões

Seção 1 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 0. Decisões e invariantes](../system-prd.md) · [2. Contextos de domínio e responsabilidades →](02-contextos-de-dominio.md)

## 1.1 Atores

- `clinic_owner`: administra organização, faturamento, conexões, políticas e aprovações.
- `clinic_staff`: responde handoffs, visualiza agenda e atualiza comparecimento com permissões delimitadas.
- `patient_contact`: pessoa externa conversando para obter informação administrativa e agendamento.
- `sales_agent`: ator lógico que sugere respostas, ações e transições de oportunidade. Também fala: nota de voz e ligação (seção 3.13, proposta).
- `marketing_agent`: ator lógico que propõe campanhas, criativos e otimizações. No P3 (proposta), roda como estrategista em lote e rascunha conteúdo (seção 3.14).
- `system_worker`: executa webhooks, mensagens, integrações, reconciliação e jobs.
- `platform_operator`: operação de suporte da plataforma, sem acesso irrestrito a conteúdo de saúde. Na área admin vê e gerencia clínicas (estado, plano, uso, conta cortesia), usuários e convites, conexões assistidas de WhatsApp e agenda, checklist de onboarding e pagamentos. Todo acesso a uma clínica é escopado (escopo e prazo) e auditado; conteúdo de conversa só com escopo explícito e trilha (10.1). Papéis em 10.1.

## 1.2 Escopo por estágio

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
| Precificação por procedimento: custo, margem atual e preço sugerido (proposta, ADR 0030, DEC-67) |  |  | ✅ |  |
| DRE gerencial por mês: receita, custo dos procedimentos, despesas fixas, marketing e resultado; sem conciliação bancária nem contas a pagar (proposta, ADR 0031, DEC-68) |  |  | ✅ |  |
| Prontuário mínimo (evolução por atendimento) e documento redigido por IA com aprovação do profissional (DEC-38, DEC-52) |  |  | ✅ |  |
| Clone de voz da equipe com consentimento; agente atende ligação no WhatsApp (proposta, DEC-55) |  |  | ✅ |  |
| Google Ads + autonomia limitada de otimização |  |  |  | ✅ |
| Widget de chat web para sites |  |  |  | Sob demanda |
| Múltiplas unidades como produto: configuração e relatórios por unidade |  |  |  | ✅ |
| Integração com ERPs clínicos |  |  |  | Sob demanda |
| Agente liga para o paciente, só transacional e com permissão; telefone comum sob demanda (proposta, DEC-55) |  |  |  | ✅ |

**P3 (proposta, DEC-62; fora da tabela acima):** Estúdio de conteúdo e agente estrategista de campanhas: biblioteca de mídia própria, geração de imagem e de vídeo, edição de vídeo, avatar do profissional com consentimento, posts orgânicos em Instagram e Facebook e plano de campanhas proposto pela IA a partir das métricas (seção 3.14; [ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../../adr/0029-geracao-de-midia-por-api-de-fornecedor.md), [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md)).

**Critério de fase (DEC-46, 10/11/2026):** P0 técnico é o mínimo para a clínica piloto operar (canal, agente, agenda, CRM básico, inbox, configuração mínima). O resto do P0 vai para o P0 lançamento (PROJ-4). A v0 é referência de capacidades, sem precedência nem bloqueio por paridade ([ADR 0021](../../adr/0021-sem-migracao-da-v0.md)). Fase de cada feature no [Catálogo de features](../catalogo-de-features.md).

**Excluído de todas as fases iniciais:** prontuário além da evolução por atendimento (que entra no P1, DEC-38, [ADR 0024](../../adr/0024-documentos-do-paciente-e-prontuario.md)), anamnese estruturada, avaliação ou orientação clínica individual feita pelo agente ou pelo sistema (documento escrito ou aprovado pelo profissional é ato do profissional), diagnóstico, prescrição, triagem médica, convênios, retargeting com dados sensíveis, compra de listas de pacientes, automações publicitárias irrestritas, importação de dados do site como rascunho de configuração (DEC-34, 10/11/2026) e busca por texto de mensagem (DEC-40, 10/11/2026); clone de voz de paciente, de terceiro ou de figura pública; ligação ativa de marketing ou em massa; voz do agente que se passa por pessoa sem declarar que é IA.

**No escopo:** agendar avaliação online por vídeo (com link de vídeo) é ato administrativo, como o agendamento presencial.

## 1.3 Fronteira administrativa vs. clínica

O sistema pode identificar intenção administrativa (informações, serviço, preço cadastrado, horário, cancelamento, suporte). Deve detectar perguntas que exijam julgamento médico, encaminhar para pessoa habilitada, evitar coleta desnecessária e não armazenar dados clínicos estruturados. A exceção é a evolução clínica do P1 (3.12): escrita só pelo profissional, guardada no módulo `records` e fora do contexto do agente de conversa. Texto livre pode conter dados de saúde espontâneos: tratá-lo como conteúdo potencialmente sensível, com política específica de processamento, retenção e acesso.
