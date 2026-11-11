# Escopos e precedência

Parte de [Configurações](../configuracoes.md), que traz princípios, mapa dos arquivos e pendências.

| Nível | Define | Onde vive | Quem edita | Versionado |
|---|---|---|---|---|
| Plataforma global | Defaults, tetos e pisos de segurança, ações proibidas ao agente, template de sistema, policy packs por conselho, perfis de modelo | Código e arquivos no monorepo (`platform_bundle`) | Engenharia, por PR + eval de todos os tenants no CI | Sim, `platform_bundle_version` (Git) |
| Plano | Entitlements: módulos, assentos, franquias, tetos comerciais | Tabelas `plans`, `plan_entitlements` | Papel de plataforma com permissão de planos, por função `platform_*` auditada (o `autosales_app` só lê, [Dados e tenancy](../dados-e-tenancy.md#tabelas-sem-tenant)) | Sim, `plan_entitlements.version` |
| Tenant (override de plano) | Exceção comercial ou cortesia | `entitlement_overrides` com motivo e expiração | Papel de plataforma, auditado | Não (append-only) |
| Tenant | Perfil, persona, policy, conhecimento, handoff, automações, privacidade, marketing, vínculos de templates | Release de configuração (JSONB) | Por seção, ver [Quem edita](ciclo-de-vida.md#quem-edita); `owner` publica; operação com `support_grants` | Sim, `config_releases` |
| Unidade | Endereço, fuso, horário de funcionamento e os overrides de `locations[].overrides` (quiet hours, janela do agente, antecedência, horário da equipe) | Seção `locations[]` do release | Idem tenant | Sim |
| Profissional | Unidades, serviços, grade semanal, se o agente agenda. Nenhuma chave em modo `override` | Seção `professionals[]` do release | Idem tenant | Sim |
| Serviço | Duração, buffers, modalidade, preço informativo, modo de agendamento, antecedência | Seção `services[]` do release | Idem tenant | Sim |
| Canal | Unidade padrão e os overrides de `channels.overrides.<id>` (saudação, vínculos de template, funil de entrada) | Seção `channels.overrides` do release | Idem tenant | Sim |
| Conversa | `ai_mode` (`auto`, `paused`, `handoff`), automações suspensas, release fixado para canary | Colunas da conversa (estado de runtime) | `owner`, `staff`, sistema | Não. Auditado |
| Usuário | Preferências pessoais (notificação no navegador, som) | `user_preferences` | O próprio usuário | Não |

Controles operacionais (fora da hierarquia, valem na hora): kill switches, inclusive o do agente por canal, pausa de automações, allowlist de teste ([Agent runtime](../agent-runtime.md#controles-de-ativação)), exceções de agenda (bloqueio, férias, feriado), notificações e plantão, redução de teto de verba, conexões, feature flags.

```mermaid
flowchart TB
  G[Plataforma global<br/>platform_bundle] --> P[Plano<br/>entitlements]
  P --> T[Tenant<br/>release publicado]
  T --> U[Unidade]
  U --> PR[Profissional]
  U --> S[Serviço]
  T --> C[Canal]
  C --> CV[Conversa<br/>ai_mode, pin]
  KS[Kill switches e pausas<br/>qualquer escopo] -. vence tudo .-> CV
  G -. tetos e pisos .-> T
  P -. tetos comerciais .-> T
```

## Modos de combinação

Cada chave declara, no schema, um modo. Não existe "o mais específico vence" sem qualificação.

| Modo | Regra | Exemplos |
|---|---|---|
| `override` | O escopo mais específico com valor definido vence. Ordem: canal > serviço > unidade > tenant > plano > global. Profissional e conversa não têm chave neste modo, então serviço e profissional nunca disputam a mesma chave | `min_lead_time_min`, `agent_booking_hours`, saudação, vínculo de template |
| `clamp` | O valor efetivo é limitado pelos tetos e pisos dos níveis acima. O nível de baixo só restringe | `max_tool_calls_per_turn` (teto global 8), `daily_llm_cost_cap_micros` (teto do plano), retenção (teto global), `autonomy_level` (teto do plano) |
| `restrict` | Restrições se somam; nenhuma camada remove a de cima | Ações proibidas ao agente, palavras de opt-out, exclusões de automação, `require_contact_verification_for_changes` |
| `gate` | Sem o entitlement, a seção fica inerte. A validação bloqueia publicar com a seção ligada | `marketing.*` sem `module.marketing`, `automations.birthday` sem `module.relationship` |

Kill switch ativo em qualquer escopo vence qualquer configuração ([Agent runtime](../agent-runtime.md#controles-de-ativação)).

Overrides por escopo têm lugar fixo no documento: `locations[].overrides` e `channels.overrides.<channel_account_id>`. Cada bloco é um subconjunto tipado das chaves que o schema marca como `override` naquele escopo, gerado a partir do schema. A validação estrutural recusa chave fora do subconjunto.

| Bloco | Chaves aceitas |
|---|---|
| `locations[].overrides` | `scheduling.min_lead_time_min`, `scheduling.agent_booking_hours`, `scheduling.online_hours`, `handoff.team_hours`, `automations.quiet_hours` |
| `channels.overrides.<id>` | `agent.persona.greeting`, `channels.template_bindings.<purpose>`, `channels.read_receipts_and_typing`, `crm.intake_funnel_id` |
| `services[]` | `scheduling.min_lead_time_min`, `scheduling.max_days_ahead` (campos do próprio serviço) |

Quando a conversa tem canal, unidade e serviço conhecidos, a chave sai do canal se ele a define; senão do serviço; senão da unidade; senão do tenant.

## Resolução

`clinic_config.public.resolve(tenant_id, scope, at)` devolve um `EffectiveConfig` (Pydantic, imutável) com:

- valor efetivo de cada chave e a camada de origem (para a interface mostrar "herdado da unidade", "limitado pelo plano");
- `config_release_id`, `platform_bundle_version`, `entitlements_hash` e `effective_hash` (SHA-256 do JSON canônico do resultado).

`scope` traz o que se conhece no momento: unidade, profissional, serviço, canal, conversa. `at` filtra conteúdo com vigência (`valid_from`, `valid_until`) sem republicar.

Cache:

- A cada resolução, o resolvedor lê `config_deployments` do tenant (lookup por PK). O release ativo nunca vem de cache.
- Em memória por processo fica só o que é imutável: o documento por `config_release_id` e o resultado resolvido por `(config_release_id, platform_bundle_version, entitlements_hash, scope)`.
- `entitlements_hash` cobre `plan_entitlements.version` e os `entitlement_overrides` vigentes. Os entitlements do tenant ficam em cache com TTL de 30 s, como as flags, porque um override expira sem evento.
- `pg_notify('autosales_config', tenant_id::text)` na publicação é otimização para descartar entradas cedo. NOTIFY perdido não deixa release velho no ar, porque o ponteiro é lido sempre.

O turno do agente resolve uma vez e usa o mesmo resultado até o fim, mesmo que outro release seja publicado no meio.
