# Entitlements e feature flags

Parte do [Catálogo de configurações](../configuracoes.md#catálogo-de-configurações), que traz a legenda de escopo e os tipos compartilhados (`WeeklySchedule`, `Money`, `Ref<X>`).

## Entitlements por plano

Chaves propostas. Nomes e preços dos planos novos estão em aberto (F-COB-02); os valores por plano saem dessa decisão. Antes dela vale o [plano interno](#plano-interno-antes-da-dec-19). Checados no backend (F-COB-03) e expostos ao `web` em `GET /api/v1/me` ([Frontend](../frontend.md)), junto com RBAC e flags.

| Chave | Tipo | Efeito |
|---|---|---|
| `module.marketing` | bool | Libera `marketing.*` |
| `module.relationship` | bool | Aniversário, pesquisa de satisfação e reativação automática (F-AUT-07, F-AUT-09, F-AUT-08; gate das chaves em [automações](catalogo-canais-e-automacoes.md)) |
| `module.advanced_analytics` | bool | Relatórios por atendente e por origem |
| `module.payments` | bool | Pagamento do paciente pelo chat (`services[].payment`, F-FIN-01 a F-FIN-05; P1) |
| `module.invoicing` | bool | Nota fiscal ao paciente (`payments.invoice_mode`, F-FIN-08; P1). Em que plano entra: DEC-50 |
| `module.consent_terms` | bool | Termo de consentimento assinado no Autentique (`consent_terms[]`, F-PRV-07; PROJ-4). Custo por documento (VER-58) entra no preço do plano (DEC-19) |
| `module.patient_documents` | bool | Modelos de documento e envio após o atendimento (`document_templates[]`, `services[].post_care_document`, F-DOC-01 a F-DOC-04; PROJ-4) |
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
| `limit.sandbox_llm_cost_daily_micros` | int, micros de USD | Teto diário do Simulador (`agent_turns.kind = sandbox`), fora do teto de produção (proposta, ACE-45, [budgets](../agent-runtime.md#budgets-e-limites)). Valor a fixar pelo eval de custo no PROJ-1 (VAL-63) |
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

### Plano interno (antes da DEC-19)

Decidido em 25/11/2026 (DEC-75, VAL-65). Até os planos comerciais da DEC-19, o tenant demo de local e staging e a clínica piloto usam um plano interno, fora da tabela comercial.

- Linha de `plans` com `code = 'internal'`, `is_internal = true`, `price_minor = 0` e `interval = 'month'`, criada por migração no [MS-10](../../05-planejamento/iniciativas/2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md) como dado de referência, em todos os ambientes ([Seeds](../../04-infra/ambientes-e-deploy.md#seeds)). O checkout e a tabela comercial do MS-42 não listam plano interno.
- Apontam para ele o tenant demo, pelo `seed` do MS-10, e toda assinatura cortesia marcada na área admin (MS-33). Depois da DEC-19 ele continua valendo para o tenant demo e para a cortesia mantida nele; levar a clínica piloto a um plano comercial é troca de plano, no MS-42.
- Exceção por tenant continua em `entitlement_overrides`.

| Chave | Valor no plano interno |
|---|---|
| `module.advanced_analytics` | `true` (aba Origem, F-ANL-05, do P0 técnico; permite conferir o critério do PROJ-2 no tenant de staging e na clínica piloto; decidido em 25/11/2026) |
| Demais `module.*` | `false` (os recursos chegam do PROJ-4 em diante, com os planos da DEC-19) |
| `seats.max` | 20 |
| `channel_accounts.max` | 2 |
| `locations.max` | 5 |
| `professionals.max` | 30 |
| `limit.concurrent_agent_turns` | 5 (valor inicial do DEC-61, ajustado pela VAL-48) |
| `limit.llm_cost_daily_micros` | Medido na VAL-66 (MS-16). Até lá, valor provisório da migração, só em local e staging |
| `limit.sandbox_llm_cost_daily_micros` | O da VAL-63 (MS-16), se o ACE-45 for aceito. Até lá, valor provisório da migração |
| `agent.model_profiles` | Todos os perfis do `platform_bundle` |

Os tetos de contagem (`seats.max` e os `*.max`) são escolha de desenho deste plano, com folga para a clínica piloto; a checagem deles entra com o MS-42, e exceção vai em `entitlement_overrides`. As chaves `quota.*` e as dos módulos desligados ficam sem valor: a assinatura cortesia não fatura excedente, e a medição de uso é do MS-42.

## Feature flags

- Servem para rollout e desligamento de código novo. Não servem para recurso comercial (isso é entitlement), comportamento da clínica (configuração) nem kill switch (controle operacional, [Agent runtime](../agent-runtime.md#controles-de-ativação)).
- Tabela `feature_flags` (`key` no formato `area.nome`, `description`, `owner`, `default`, `remove_by`) e `feature_flag_targets` por tenant. Sem fornecedor externo.
- `remove_by` é obrigatório. Flag vencida falha um teste no CI até ser removida.
- Só a operação edita, com auditoria. A clínica não vê flags.
