# Exemplo de release publicado

Parte de [Configurações](../configuracoes.md), que traz princípios, mapa dos arquivos e pendências.

Placeholders entre `<>`. Nada aqui é de clínica real.

```yaml
release:
  id: <uuid_v7>
  tenant_id: <tenant_id>
  number: 12                      # exibido como R-12
  schema_version: 1
  parent_release_id: <release_r11>   # ativo quando o candidato foi criado
  sections: [knowledge, automations]
  status: approved                   # se está no ar sai de config_deployments
  content_hash: sha256:<hash>
  eval_run_id: <eval_run_id>
  published_by_user_id: <user_id>
  published_at: "2026-11-08T13:00:00Z"
  change_summary: "Novo aviso de recesso e lembrete de consulta ligado"
  # platform_bundle_version não é do release: vai na tupla gravada em cada decisão

document:
  clinic:
    display_name: "Clínica Exemplo"
    timezone: America/Sao_Paulo
    locale: pt-BR
    currency: BRL
    policy_pack: <pack_do_conselho>
    website_url: https://<dominio-da-clinica>

  locations:
    - id: <location_id_1>
      name: "Unidade Centro"
      address: { street: "<rua>", number: "<n>", district: "<bairro>", city: "<cidade>", state: "<UF>", postal_code: "<cep>", maps_url: null }
      opening_hours:
        mon: [["09:00", "12:00"], ["13:00", "19:00"]]
        tue: [["09:00", "12:00"], ["13:00", "19:00"]]
        wed: [["09:00", "12:00"], ["13:00", "19:00"]]
        thu: [["09:00", "12:00"], ["13:00", "19:00"]]
        fri: [["09:00", "12:00"], ["13:00", "18:00"]]
        sat: [["09:00", "13:00"]]
        sun: []
      arrival_notes: "<instruções de chegada>"
      overrides:
        automations.quiet_hours: { start: "20:00", end: "08:00" }

  professionals:
    - id: <professional_id_1>      # nome e especialidade vêm do registro
      location_ids: [<location_id_1>]
      service_ids: [<service_id_avaliacao>, <service_id_procedimento>]
      weekly_availability:
        <location_id_1>:
          mon: [["09:00", "12:00"], ["14:00", "19:00"]]
          wed: [["09:00", "12:00"], ["14:00", "19:00"]]
          fri: [["09:00", "12:00"]]
      agent_bookable: true

  services:
    - id: <service_id_avaliacao>
      name: "Avaliação"
      description: "<descrição aprovada>"
      duration_min: 45
      buffer_before_min: 0
      buffer_after_min: 15
      modalities: [in_person, online]
      price_info: { kind: fixed, amount_minor: <centavos> }
      agent_booking: book
    - id: <service_id_procedimento>
      name: "<procedimento>"
      duration_min: 60
      modalities: [in_person]
      price_info: { kind: on_request }
      agent_booking: qualify_only
      min_lead_time_min: 1440

  scheduling:
    min_lead_time_min: 120
    max_days_ahead: 60
    slot_step_min: 30
    slots_per_offer: 3
    agent_booking_hours:
      mon: [["09:00", "12:00"], ["13:00", "18:00"]]
      wed: [["09:00", "12:00"], ["13:00", "18:00"]]
      fri: [["09:00", "12:00"]]
    online_hours:
      wed: [["18:00", "19:00"]]
    agent_can_reschedule: true
    agent_can_cancel: true
    change_min_notice_min: 120
    require_contact_verification_for_changes: true
    calendar_event_title: "Atendimento reservado"
    create_video_link_online: true
    confirmation_lead_h: 24

  agent:
    persona:
      name: "<nome do agente>"
      tone: warm
      style_notes: "<orientação de estilo>"
      greeting: "{salutation_by_time}! Aqui é <nome do agente>, da {clinic.display_name}. Como posso ajudar?"
      time_of_day_salutation: true
      reply_language: { mode: match_contact, default: pt-BR, allowed: [pt-BR, es] }
      message_style: { max_chars_per_message: 300, split_into_blocks: true, emoji: light }
      ai_disclosure: when_asked
      examples:
        - situation: "Paciente pergunta o valor de um procedimento"
          good: "<resposta que remete à avaliação, com placeholder {service.name}>"
          avoid: "<resposta que inventa preço>"
    policy:
      enabled_actions: [answer_faq, offer_slots, book, reschedule, cancel, save_contact_name, update_opportunity, classify_outcome, handoff]  # P0; send_consent_term (PROJ-4) e request_payment (P1) entram na fase deles
      collect_fields: [name, service_interest]
      non_patient_handling: classify_and_stop
      inbound_debounce_s: 10
      debounce_max_wait_s: 30
      context_messages: 30
      max_tool_calls_per_turn: 8
      max_turns_per_conversation_hour: 20
      daily_llm_cost_cap_micros: <micros de USD>
      model_profile: <model_profile_id>
    voice:                          # proposta: ADR 0026 (PROJ-4) e ADR 0027 (ligações, P1)
      voice_ref: "preset:<key>"
      speed: 1.0
      reply_mode: mirror
      max_chars: 400
      calls:
        enabled: false
        greeting: "{salutation_by_time}! {ai_disclosure} {transcription_notice} Como posso ajudar?"
        max_duration_s: 300
        outbound_purposes: []

  knowledge:
    entries:
      - id: <uuid>
        kind: faq
        question: "Vocês atendem aos sábados?"
        answer: "Sim, das 9h às 13h na Unidade Centro."
        origin: manual
      - id: <uuid>
        kind: notice
        answer: "<aviso de recesso>"
        valid_from: "2026-12-20T00:00:00-03:00"
        valid_until: "2027-01-05T00:00:00-03:00"
        origin: manual

  handoff:
    on_complaint: true
    on_price_negotiation: true
    after_failed_attempts: 2
    custom_topics: ["<assunto que a equipe quer atender>"]
    contact_message: "Vou chamar alguém da equipe para continuar com você."
    outside_team_hours_message: "A equipe responde a partir das 9h."
    auto_return_after_h: null

  channels:
    template_bindings:
      team_handoff_alert: <template_id>
      reengagement_after_window: <template_id>
      appointment_reminder: <template_id>
      kpi_alert: <template_id>
    read_receipts_and_typing: true
    overrides:
      <channel_account_id>:
        default_location_id: <location_id_1>
        crm.intake_funnel_id: <funnel_id_campanha>

  automations:
    enabled: true
    quiet_hours: { start: "21:00", end: "08:00" }
    max_per_contact_per_day: 2
    exclusions:
      tag_ids: [<tag_id_fornecedor>, <tag_id_teste>]
      non_patients: true
    reengagement_in_window:
      enabled: true
      steps:
        - { id: rw1, after_min: 60, text: "<texto do primeiro lembrete>" }
        - { id: rw2, after_min: 300, text: "<texto do segundo lembrete>" }   # 5 h desde a última mensagem do agente
    reengagement_after_window:
      enabled: true
      steps:
        - { id: ra1, after_days: 2, template_purpose: reengagement_after_window }
    inactivity_close: { enabled: true, after_days: 5 }
    appointment_reminder: { enabled: true, offsets_min: [1440] }
    birthday: { enabled: false }
    satisfaction_survey: { enabled: false }
    reactivation: { enabled: false }

  crm:
    intake_funnel_id: <funnel_id>

  privacy:
    purposes_enabled: [service, relationship]
    outbound_start_bases: [<base_definida_em_D3>]
    opt_out:
      keywords: ["<palavra extra>"]
      confirmation_text: "Pronto, você não vai mais receber mensagens automáticas."
    retention:
      message_content_days: <dias>
      media_days: <dias>
    contact_optional_fields: []

  marketing:
    autonomy_level: L0
    budget:
      monthly_cap_minor: null
      campaign_cap_minor: null
      daily_cap_minor: null
      max_change_pct: 20
      target_cpa_minor: null
      alert_cpa_minor: null
      telemetry_stale_after_h: 6
    service_area: null
    eligible_service_ids: []
    conversions_api: { enabled: false }
```
