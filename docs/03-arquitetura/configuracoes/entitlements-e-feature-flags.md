# Entitlements e feature flags

Parte do [Catálogo de configurações](../configuracoes.md#catálogo-de-configurações), que traz a legenda de escopo e os tipos compartilhados (`WeeklySchedule`, `Money`, `Ref<X>`).

## Entitlements por plano

Chaves propostas. Nomes e preços dos planos novos estão em aberto (F-COB-02); os valores por plano saem dessa decisão. Checados no backend (F-COB-03) e expostos ao `web` em `GET /api/v1/me` ([Frontend](../frontend.md)), junto com RBAC e flags.

| Chave | Tipo | Efeito |
|---|---|---|
| `module.marketing` | bool | Libera `marketing.*` |
| `module.relationship` | bool | Aniversário e pesquisa de satisfação |
| `module.advanced_analytics` | bool | Relatórios por atendente e por origem |
| `module.payments` | bool | Pagamento do paciente pelo chat (`services[].payment`, F-FIN-01 a F-FIN-05; P1) |
| `module.invoicing` | bool | Nota fiscal ao paciente (`payments.invoice_mode`, F-FIN-08; P1). Em que plano entra: DEC-50 |
| `module.consent_terms` | bool | Termo de consentimento assinado no Autentique (`consent_terms[]`, F-PRV-07; M4). Custo por documento (VER-58) entra no preço do plano (DEC-19) |
| `module.patient_documents` | bool | Modelos de documento e envio após o atendimento (`document_templates[]`, `services[].post_care_document`, F-DOC-01 a F-DOC-04; M4) |
| `module.clinical_records` | bool | Evolução clínica e modelo `generated` (F-DOC-05, F-DOC-06; P1). Exige JUR-24 fechado |
| `module.financial` | bool | Gestão financeira (F-FIN-06; P1), precificação por procedimento (F-FIN-09; P1, proposta, DEC-67) e DRE gerencial (F-FIN-10; P1, proposta, DEC-68), as duas últimas sem entitlement próprio. A linha de marketing da DRE fica vazia sem `module.marketing`. Em que plano entra: DEC-50 |
| `module.voice` | bool | Nota de voz com voz pronta (F-IAG-15, F-CFG-14; proposta, DEC-58) |
| `module.voice_clone` | bool | Clone de voz da equipe (F-CFG-15; proposta) |
| `module.voice_calls` | bool | Ligações pelo WhatsApp (F-IAG-16, F-IAG-17; proposta) |
| `module.content` | bool | Biblioteca, kit de marca, geração de imagem, geração e edição de vídeo, posts orgânicos e estrategista (F-CNT-01 a F-CNT-09, F-MKT-14; P3, proposta, DEC-65) |
| `module.content_avatar` | bool | Avatar do profissional (F-CNT-05; P3, proposta) |
| `seats.max` | int | Membros ativos (F-EQP-03) |
| `channel_accounts.max` | int | Números de WhatsApp |
| `locations.max` | int | Unidades ativas (F-CFG-13) |
| `professionals.max` | int | Profissionais ativos |
| `quota.conversations_month` | int | Franquia medida (F-COB-04). Acima dela, cobrança de excedente por conversa (DEC-33, 10/11/2026). O que é "conversa não faturada" segue em DEC-36. Créditos pré-pagos no lugar do excedente: DEC-48 (aberto) |
| `limit.llm_cost_daily_micros` | int, micros de USD | Teto de `agent.policy.daily_llm_cost_cap_micros` |
| `limit.sandbox_llm_cost_daily_micros` | int, micros de USD | Teto diário do Simulador (`agent_turns.kind = sandbox`), fora do teto de produção (proposta, ACE-45, [budgets](../agent-runtime.md#budgets-e-limites)) |
| `limit.concurrent_agent_turns` | int | Turnos do agente simultâneos por clínica (DEC-61, 11/11/2026). Acima disso o turno espera ([Agent runtime](../agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)). Mesmo valor em todos os planos no início (proposta 5, VAL-48) |
| `quota.call_minutes_month` | int | Franquia de minutos de ligação (proposta, DEC-58) |
| `limit.voice_clones` | int | Clones ativos por clínica; proposta 1 |
| `limit.concurrent_calls` | int | Ligações simultâneas por clínica; proposta 2. Acima disso, `call_unavailable` |
| `limit.voice_cost_daily_micros` | int, micros de USD | Teto de `agent.policy.daily_voice_cost_cap_micros` |
| `quota.generated_images_month` | int | Franquia de imagens geradas (P3, proposta, DEC-65) |
| `quota.generated_video_seconds_month` | int | Franquia de segundos de vídeo gerado (P3, proposta) |
| `limit.avatars` | int | Avatares ativos por clínica; proposta 1 |
| `limit.content_video_max_seconds` | int | Duração máxima do vídeo editado (F-CNT-04); proposta 90. Acima disso o pedido de prévia ou de exportação é recusado (P3, proposta, [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32) |
| `limit.content_cost_daily_micros` | int, micros de USD | Teto de `content.daily_generation_cost_cap_micros` |
| `marketing.max_autonomy_level` | enum | Teto de `marketing.autonomy_level` |
| `agent.model_profiles` | lista | Perfis de modelo permitidos |

Rebaixar de plano não apaga configuração: a seção sem entitlement fica inerte e marcada na interface.

## Feature flags

- Servem para rollout e desligamento de código novo. Não servem para recurso comercial (isso é entitlement), comportamento da clínica (configuração) nem kill switch (controle operacional, [Agent runtime](../agent-runtime.md#controles-de-ativação)).
- Tabela `feature_flags` (`key` no formato `area.nome`, `description`, `owner`, `default`, `remove_by`) e `feature_flag_targets` por tenant. Sem fornecedor externo.
- `remove_by` é obrigatório. Flag vencida falha um teste no CI até ser removida.
- Só a operação edita, com auditoria. A clínica não vê flags.
