# Catálogo: clínica e agenda

Parte do [Catálogo de configurações](../configuracoes.md#catálogo-de-configurações), que traz a legenda de escopo e os tipos compartilhados (`WeeklySchedule`, `Money`, `Ref<X>`).

## Perfil da clínica (`clinic`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `clinic.display_name` | string 1..80 | obrigatório | T | Sim | Nome usado pelo agente, templates e console |
| `clinic.timezone` | IANA | `America/Sao_Paulo` | T | Sim | Fuso de unidade sem fuso próprio e de jobs sem unidade. Projetado em `tenants.timezone` |
| `clinic.locale` | enum `pt-BR` | `pt-BR` | T | Sim | Idioma da interface, de templates de sistema e formatos de data e moeda. Não define o idioma de resposta do agente |
| `clinic.currency` | ISO 4217 | `BRL` | T | Sim | Moeda de preços e verbas |
| `clinic.policy_pack` | enum de packs da plataforma: CFM, CFO e CFBM no P0 técnico (DEC-14) | obrigatório | T | Sim | Regras do conselho profissional para agente e marketing (F-CFG-09). Revisão jurídica dos três packs em JUR-07 |
| `clinic.website_url` | URL https | null | T | Sim | Agente pode citar |

## Unidades e horários (`locations[]`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `locations[].id` | `Ref<locations>` | obrigatório | U | Sim | Liga ao registro |
| `locations[].name` | string 1..60 | obrigatório | U | Sim | Como o agente e a agenda chamam a unidade |
| `locations[].address` | objeto (logradouro, número, bairro, cidade, UF, CEP, `maps_url`) | null; obrigatório se algum serviço é presencial | U | Sim | Agente informa endereço |
| `locations[].timezone` | IANA | herda `clinic.timezone` | U | Sim | Fuso da unidade |
| `locations[].opening_hours` | `WeeklySchedule` | obrigatório | U | Sim | Funcionamento; teto de toda disponibilidade |
| `locations[].arrival_notes` | texto ≤ 500 | null | U | Sim | Enviado na confirmação do agendamento |
| `locations[].overrides` | subconjunto tipado (ver [Modos de combinação](escopos-e-precedencia.md#modos-de-combinação)) | {} | U | Sim | Antecedência, janela do agente, horário online, horário da equipe e quiet hours da unidade |

Feriados e fechamentos da clínica ou de uma unidade são **exceções de agenda** (`availability_exceptions`: clínica inteira ou unidade, início, fim, motivo). Controle operacional: valem na hora, editáveis por `owner` e `staff`, auditados. Férias e bloqueios de profissional são eventos na agenda Google dele (DEC-18).

## Profissionais (`professionals[]`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `professionals[].id` | `Ref<professionals>` | obrigatório | PR | Sim | Liga ao registro |
| `professionals[].location_ids` | `Ref<locations>[]` ≥ 1 | obrigatório | PR | Sim | Onde atende |
| `professionals[].service_ids` | `Ref<services>[]` | [] | PR | Sim | O que atende |
| `professionals[].weekly_availability` | mapa `location_id → WeeklySchedule` | obrigatório | PR | Sim | Grade; contida em `opening_hours` |
| `professionals[].agent_bookable` | bool | false | PR | Sim | Agente pode reservar na agenda dele. Exige agenda conectada e mapeada (SYS-CFG-02) |

Nome e especialidade exibível (`display_name`, `headline`) ficam no registro `professionals`, não no release. O resolvedor junta o valor vigente do registro. Assim a correção ou anonimização do nome (LGPD) não toca documento imutável. A ligação com a agenda externa (`calendar_mappings`) também é registro: muda com a conexão, sem publicar.

Desativar um profissional (F-CFG-03) é arquivá-lo no registro: `status = archived`, sem exclusão física ([três classes de dado](classes-de-dado-e-armazenamento.md#três-classes-de-dado)). Os agendamentos futuros dele continuam na agenda e no provider, sem efeito automático, e a ligação com a agenda (`calendar_mappings`) não muda. Remarcar ou cancelar fica com a equipe, pela agenda. O rollback para um release que ainda o cita é recusado com o motivo ([Ciclo de vida](ciclo-de-vida.md)) (decidido em 25/11/2026).

## Serviços e preços informativos (`services[]`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `services[].id` | `Ref<services>` | obrigatório | S | Sim | Liga ao registro |
| `services[].name` | string 1..80 | obrigatório | S | Sim | Nome para agente e agenda |
| `services[].description` | texto ≤ 1000 | null | S | Sim | Fato que o agente pode usar |
| `services[].duration_min` | int 5..480, múltiplo de 5 | obrigatório | S | Sim | Duração do slot |
| `services[].buffer_before_min`, `buffer_after_min` | int 0..120 | 0 | S | Sim | Intervalo antes e depois |
| `services[].modalities` | subconjunto de `in_person`, `online` | [`in_person`] | S | Sim | Online gera link de vídeo; usa `scheduling.online_hours` |
| `services[].price_info` | `{kind: fixed\|from\|range\|on_request\|free, amount_minor?, max_amount_minor?}` | `on_request` | S | Sim | Única fonte de preço para o agente; o validador de saída bloqueia preço fora daqui |
| `services[].payment` | `{mode: none\|deposit_required\|charge_non_blocking, amount_minor?, hold_minutes?}` | `{mode: none}` | S | Sim | P1 ([ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md), F-FIN-02). `deposit_required`: o horário fica reservado por `hold_minutes` e só confirma com o pagamento. Única fonte de valor para o link que o agente envia. Exige `payment_accounts` ativa e `module.payments` |
| `services[].consent_term` | `Ref<consent_terms>` ou null | null | S | Sim | PROJ-4 (F-PRV-07, [ADR 0023](../../adr/0023-autentique-para-termo-de-consentimento.md)). Termo que o paciente assina no Autentique ao agendar este serviço. Pendente não bloqueia a agenda |
| `consent_terms[]` | `{key, title ≤ 120, body ≤ 20000}` | [] | T, gate `module.consent_terms` | Sim | Texto do termo (contrato prévio clínica ↔ paciente). O envio guarda o hash do texto; editar não muda documento já enviado. Exige `module.consent_terms` e JUR-22 fechado |
| `services[].post_care_document` | `{template_key: Ref<document_templates>, send_delay_min 0..10080}` ou null | null | S, gate `module.patient_documents` | Sim | PROJ-4 (F-DOC-01, F-DOC-02, [ADR 0024](../../adr/0024-documentos-do-paciente-e-prontuario.md)). Documento enviado ao paciente depois que o agendamento vira `attended`, no atraso dado, respeitando `automations.quiet_hours`. Exige `module.patient_documents` |
| `document_templates[]` | `{key, title ≤ 120, kind: post_care, mode: fixed\|generated, body ≤ 20000, generation_instructions ≤ 4000?}` | [] | T, gate `module.patient_documents` | Sim | Texto do modelo com variáveis da lista fechada (`{{contact.name}}`, `{{service.name}}`, `{{appointment.date}}`, `{{professional.name}}`, `{{clinic.name}}`); variável fora da lista falha na validação. `fixed` no PROJ-4. `generated` no P1, com `module.clinical_records`: o LLM redige a partir da evolução e de `generation_instructions`, e quem atendeu aprova antes do envio. O documento guarda hash e release; editar não muda documento já gerado. Exige JUR-25 fechado |
| `services[].agent_booking` | enum `book`, `qualify_only`, `not_offered` | `qualify_only` | S | Sim | O agente agenda, só qualifica e passa, ou não oferece |
| `services[].min_lead_time_min`, `max_days_ahead` | int | herda `scheduling` | S (`override`) | Sim | Antecedência por serviço (PRD 8.1) |
| `services[].preparation_notes` | texto ≤ 500 | null | S | Sim | Enviado na confirmação |

## Disponibilidade e antecedência (`scheduling`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `scheduling.min_lead_time_min` | int 0..10080 | 120 (PRD 7.2) | T, U, S (`override`) | Sim | Antecedência mínima |
| `scheduling.max_days_ahead` | int 1..365 | 60 (PRD 7.2) | T, S (`override`) | Sim | Horizonte de oferta |
| `scheduling.slot_step_min` | enum 5, 10, 15, 30, 60 | 30 | T | Sim | Grade de início dos slots |
| `scheduling.slots_per_offer` | int 1..5 | 3 (v0) | T | Sim | Quantos horários o agente oferece por vez. A validar no eval: taxa de escolha na primeira oferta |
| `scheduling.slot_ttl_s` | int 30..60 | 60 (PRD 8.1) | G | Bundle | Validade de um `VerifiedSlot` |
| `scheduling.agent_booking_hours` | `WeeklySchedule` | igual a `opening_hours` da unidade | T, U (`override`) | Sim | Janela em que o agente pode oferecer serviço presencial. Contida em `opening_hours` |
| `scheduling.online_hours` | `WeeklySchedule` | igual a `agent_booking_hours` | T, U (`override`) | Sim | Janela para serviços online. Contida em `opening_hours`, independente de `agent_booking_hours` |
| `scheduling.agent_can_reschedule`, `agent_can_cancel` | bool | true | T | Sim | Agente remarca e cancela pela conversa |
| `scheduling.change_min_notice_min` | int 0..2880 | 120 | T | Sim | Abaixo disso, remarcar e cancelar vira handoff |
| `scheduling.require_contact_verification_for_changes` | bool | true (piso G, `restrict`) | G, T | Sim | Verificação do contato antes de mudar agendamento (PRD 4.5) |
| `scheduling.calendar_event_title` | string ≤ 60, sem variável de pessoa | `Atendimento reservado` (PRD 8.3) | T | Sim | Título do evento externo |
| `scheduling.create_video_link_online` | bool | true | T | Sim | Link de vídeo para modalidade online |
| `scheduling.confirmation_lead_h` | int 1..72 | 24 (v0 usa 25 h) | T | Sim | Quando a confirmação de presença entra na fila de trabalho (F-ATD-16). A validar pela taxa de confirmação por antecedência |
