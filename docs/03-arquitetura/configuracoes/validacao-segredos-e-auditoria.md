# Validação, segredos e auditoria

Parte de [Configurações](../configuracoes.md), que traz princípios, mapa dos arquivos e pendências.

## Validação

Fonte da verdade: modelos Pydantic v2 em `clinic_config/domain/config_schema/`. O JSON Schema é exportado no build (`model_json_schema()`), versionado no repositório e usado pelo `web` para formulários e validação no cliente. Teste no CI falha se o JSON Schema commitado divergir do exportado.

| Camada | Checa | Quando | Severidade |
|---|---|---|---|
| Estrutural | Tipos, enums fechados, faixas, tamanhos, formatos (`HH:MM`, IANA, ISO 4217), intervalos sem sobreposição | Cada salvamento de rascunho | Erro |
| Referencial | IDs existem no registro, são do tenant e estão ativos | Candidato e rollback | Erro |
| Semântica | Grade do profissional dentro do horário da unidade; `agent_booking_hours` e `online_hours` dentro de `opening_hours` (os dois são independentes entre si: serviço online usa `online_hours`, presencial usa `agent_booking_hours`); serviço com `agent_booking = book` precisa de profissional com `agent_bookable` e agenda conectada (SYS-CFG-02); vínculo de template aponta para template `approved` com categoria e idioma compatíveis com a finalidade; o último passo de `reengagement_in_window` tem `after_min` ≤ 1380 (23 h, dentro da janela de 24 h); `agent.policy.collect_fields` só contém campo opcional que esteja em `privacy.contact_optional_fields`; templates obrigatórios (abaixo) | Candidato | Erro |
| Limites | `clamp` e `gate` contra plataforma e plano | Candidato | Erro |
| Lint de conteúdo | Termos proibidos pelo policy pack; padrões de dado pessoal (telefone, e-mail, CPF) em persona, exemplos e conhecimento; preço citado em texto que não bate com `services[].price_info`; padrões de segredo | Cada salvamento | Erro para segredo e dado pessoal; aviso para o resto |

Aviso exige confirmação na publicação e fica no `validation_report`.

Voz (proposta, ADR 0026): Referencial: `clone:<id>` exige `voice_clones.status = ready`, consentimento vigente em `voice_clone_consents` e locutor com membership ativa. A checagem é composta no entrypoint, porque `clinic_config` não chama `policy`. Limites: `reply_mode ≠ never` exige `module.voice`; `calls.enabled` exige `module.voice_calls`; `outbound_purposes` não vazio exige `module.voice_calls` (PROJ-6). Lint: `calls.greeting` precisa conter `{ai_disclosure}` e `{transcription_notice}`.

Edição de vídeo (P3, proposta, ADR 0032): Estrutural: `content.video.default_aspect_ratios` só aceita `9:16`, `1:1` e `16:9`, sem repetição e com ao menos um valor; `content.brand.watermark.position` e `content.video.captions.style` em lista fechada; `content.brand.fonts[]` só aceita fonte da lista fechada do render (ADR 0032 item 1, a fechar no ACE-32). Referencial: `watermark.enabled` exige `content.brand.logo_asset_id` apontando para `content_assets` ativo, de imagem, com declaração de direitos; a checagem é composta no entrypoint, porque `clinic_config` não chama `content`. Limites: as chaves `content.video.*` exigem `module.content`. `limit.content_video_max_seconds` não tem chave no release: é checado pela `api` no pedido de prévia ou de exportação.

Templates obrigatórios: com a feature ligada, o vínculo da finalidade precisa existir e estar `approved`. A mesma lista alimenta o checklist de ativação (F-ONB-02).

| Ligado no release ou no controle operacional | Vínculo exigido |
|---|---|
| Regra de `notifications.rules` com canal `whatsapp_template` para `handoff_opened` | `team_handoff_alert` |
| `automations.reengagement_after_window.enabled` | `template_purpose` de cada passo |
| `automations.appointment_reminder.enabled` | `appointment_reminder`, com os botões de resposta rápida "Confirmo presença" e "Preciso remarcar" (DEC-76) |
| `automations.birthday.enabled` | `birthday` |
| `automations.satisfaction_survey.enabled` | `satisfaction_survey` |
| `automations.reactivation.enabled` | `reactivation` |
| `notifications.kpi_alerts[]` com `enabled` | `kpi_alert` |
| Algum `services[].post_care_document` não nulo | `post_care_document` |
| `agent.voice.calls.outbound_purposes` não vazio (PROJ-6, proposta) | `call_permission_request` |

Como `notifications` é controle operacional, ligar uma regra ou um alerta que exige template sem vínculo aprovado no release ativo é recusado na hora, com o mesmo motivo.

## Segredos

- O schema não tem campo para segredo. Toda integração é referenciada por `connection_id` do registro (`channel_accounts`, `calendar_connections`, `ad_account_connections`, `conversion_api_connections`), e a conexão guarda `credential_ref` para `integration_credentials` ([ADR 0011](../../adr/0011-segredos-kms-e-secret-manager.md)).
- O lint rejeita no salvamento strings com forma de token (prefixos conhecidos de Meta e Google, JWT, sequência de alta entropia acima de 32 caracteres).
- Token colado pela operação vai para campo só de escrita da conexão, cifrado ao salvar e nunca devolvido pela API.
- Lição da v0: o token de conversões da Meta ficava em texto puro na tabela de configuração do agente e chegava inteiro ao navegador ([Dados atuais](../../01-estado-atual/dados-atuais.md#agent_configs)).

## Auditoria

| Evento | Registro |
|---|---|
| Salvamento de rascunho | `audit_logs` com ator, seção e JSON Patch (RFC 6902) da mudança. Cabe guardar o patch porque o documento não tem campo de pessoa (nomes de profissionais e destinatários ficam no registro) e o lint barra dado pessoal em texto livre |
| Candidato e eval | `audit_logs`, com ID do release e `eval_run_id`; o resultado fica em `config_releases.status` |
| Publicação, canary, rollback | `audit_logs` + `config_deployment_log`, com IDs de release, `eval_run_id`, motivo e se houve step-up |
| Ação da operação em nome da clínica | Igual, mais o `support_grant_id` |
| Kill switch, pausa, allowlist, plantão, notificações | `audit_logs` com valor anterior e novo |
| Override de entitlement e de feature flag | `audit_logs` com motivo e expiração |

A clínica vê o histórico de releases e o diff entre quaisquer dois (F-PRV-04). A operação vê também os eventos de plataforma.
