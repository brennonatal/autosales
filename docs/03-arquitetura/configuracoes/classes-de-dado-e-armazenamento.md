# Classes de dado e armazenamento

Parte de [Configurações](../configuracoes.md), que traz princípios, mapa dos arquivos e pendências.

## Três classes de dado

| Classe | O que é | Armazenamento | Efeito de uma mudança |
|---|---|---|---|
| Registro | Identidade das coisas que dados transacionais referenciam: unidades, profissionais (com nome e especialidade), serviços, etiquetas, funis e etapas, contas de canal, templates, conexões, destinatários de aviso | Tabelas tipadas, RLS, FK composta `(tenant_id, id)`. Nunca há exclusão física: só `status = archived` | Imediato. Criar um serviço no registro não o oferece ao agente; ele só existe para o agente quando entra num release. A agenda manual da equipe usa o registro (ver [Agenda manual](#agenda-manual)) |
| Configuração versionada | Tudo que muda o que o agente diz ou faz, o que a agenda oferece ao agente e o que as automações enviam | Documento JSONB em `config_releases` | Só após publicação |
| Controle operacional | Kill switches (inclusive agente por canal), pausa, allowlist de teste, exceções de agenda, notificações e plantão, redução de teto de verba, feature flags, overrides de entitlement; ligações por número e revogação de consentimento de clone (proposta, ADR 0026, ADR 0027) | Tabelas tipadas | Imediato, auditado |

Funis e etapas ficam no registro: o quadro do CRM reflete a mudança na hora, como a equipe espera. A escolha do funil que recebe leads novos é configuração versionada (`crm.intake_funnel_id`).

Os parâmetros de custo da precificação (`service_costs` e `pricing_defaults`, módulo `payments`; P1, proposta, [ADR 0030](../../adr/0030-precificacao-por-procedimento.md)) não são configuração versionada: não mudam o que o agente diz nem o que a agenda oferece, valem na hora e são auditados. O preço do serviço continua em `services[].price_info` e só muda por publicação.

Os lançamentos manuais da DRE gerencial (`income_statement_entries`, módulo `payments`; P1, proposta, [ADR 0031](../../adr/0031-dre-gerencial.md)) também não: são dado operacional, valem na hora e são auditados. A DRE lê do release publicado só o preço e a duração do serviço e `clinic.currency`.

Dono de cada tabela de registro (o módulo que já é dono do domínio):

| Módulo | Tabelas de registro |
|---|---|
| `clinic_config` | `locations`, `professionals`, `services`, `notification_recipients`, `voice_clones` (proposta) |
| `crm` | `tags`, `funnels`, `funnel_stages` |
| `channels` | `channel_accounts`, `message_templates` |
| `scheduling` | `calendar_mappings` |
| `integrations` | `calendar_connections`, `ad_account_connections`, `conversion_api_connections` |

Nomes: `funnels` segue o termo da interface (Funil), não o `pipelines` da v0. `message_templates` é o termo da API da Meta para o objeto que a tabela espelha. Nomes finais em [Modelo de dados](../modelo-de-dados.md).

### Agenda manual

A equipe agenda pela agenda do console usando o registro: profissional e serviço ativos, duração e buffers do serviço no release ativo (ou duração informada pela equipe se o serviço ainda não foi publicado), conflito com agendamentos, com a ocupação da agenda Google (`calendar_busy_blocks`, onde estão férias e bloqueios, DEC-18) e com exceções de agenda (feriados e fechamentos). A grade semanal do release só limita o que o agente e a oferta automática mostram. Fora da grade, a agenda manual avisa e deixa confirmar. Um profissional recém-cadastrado já recebe agendamento manual no mesmo minuto.

## Armazenamento

**Decisão: híbrido (opção C). Registro em tabelas tipadas; configuração versionada como documento JSONB imutável por release, validado por Pydantic.** Decidido em ACE-05 e VAL-40 (10/11/2026). O registro é este documento, sem ADR próprio.

| Opção | Prós | Contras |
|---|---|---|
| A. Tudo em tabelas tipadas com `version` por linha (como `agent_personas`, `agent_policies`, `faq_entries` separados) | FK e `CHECK` no banco; consulta SQL direta | Um "release" vira N versões em N tabelas. Snapshot coerente exige tabela de junção por release. Rollback e diff são caros. Cada chave nova é migração de schema |
| B. Tudo em um documento JSONB, inclusive identidades | Snapshot e rollback triviais | Agendamento, mensagem e oportunidade não têm FK para profissional ou serviço. RLS e integridade perdem força |
| **C. Híbrido** | Um ID por snapshot coerente (é o `policy_version`). Diff, rollback, eval e sandbox operam sobre um objeto. Chave nova é mudança de modelo Pydantic, sem migração. Entidades referenciadas continuam com FK | Referências dentro do JSON não têm FK. Mitigação: validador referencial na publicação e registro sem exclusão física, então release antigo sempre resolve |

Por que o documento serve: o resolvedor lê a configuração inteira de uma vez, o tamanho é pequeno (dezenas de KB) e quase não há consulta analítica sobre configuração. Onde houver (ex.: "quais tenants têm lembrete ligado"), um índice de expressão ou consulta pontual basta.

Tabelas do módulo `clinic_config` (só as deste módulo; nomes finais em [Modelo de dados](../modelo-de-dados.md)):

| Tabela | Colunas principais | Regras |
|---|---|---|
| `config_drafts` | `tenant_id` (PK), `base_release_id`, `schema_version`, `document jsonb`, `section_versions jsonb` (seção → `{version, updated_by, updated_at}`), `updated_by`, `updated_at` | Um rascunho por tenant. Edição por seção com a `version` daquela seção no corpo, como o resto da API ([Backend](../backend-e-modulos.md)); o servidor grava só a seção. Conflito só quando a mesma seção mudou: 409 com o valor atual e o autor |
| `config_releases` | `id` (UUIDv7), `tenant_id`, `number int` (sequencial por tenant, exibido como `R-12`), `schema_version`, `document jsonb`, `content_hash`, `parent_release_id`, `sections text[]`, `status`, `validation_report jsonb`, `eval_run_id`, `change_summary`, `created_by_user_id`, `published_by_user_id`, `published_at` | `document` imutável depois de criado (trigger rejeita `UPDATE` na coluna). `status` guarda só o ciclo de validação: `candidate`, `approved`, `rejected`. Único `(tenant_id, number)`. Teto de 512 KB por documento. `created_by_user_id`, `published_by_user_id` e `eval_run_id` só ficam nulos no release v1 do tenant demo, publicado pelo seed com ator `system` ([Seeds](../../04-infra/ambientes-e-deploy.md#seeds); decidido em 25/11/2026) |
| `config_deployments` | `tenant_id` (PK), `active_release_id`, `canary_release_id`, `canary_percent`, `version`, `updated_at` | Única fonte do que está no ar. `active`, `canary` e `superseded` são derivados daqui e de `config_deployment_log`. Publicar e voltar mudam só esta linha, com `UPDATE ... WHERE version = :v` |
| `config_deployment_log` | `tenant_id`, `from_release_id`, `to_release_id`, `action` (`publish`, `rollback`, `canary_start`, `canary_promote`, `canary_abort`), `actor_type` ([`actor_type`](../modelo-de-dados/estados-e-enums.md#atores): `staff`, `platform_user`, `system`), `actor_user_id`, `reason`, `created_at` | Append-only |

Donos em outros módulos: `plans`, `plan_entitlements` e `entitlement_overrides` são do `billing` ([Modelo de dados, Billing](../modelo-de-dados/billing.md); uso em [Entitlements por plano](entitlements-e-feature-flags.md#entitlements-por-plano)); `feature_flags` e `feature_flag_targets` são do `core` ([Modelo de dados](../modelo-de-dados/configuracao-da-clinica.md#feature_flags-global-e-feature_flag_targets); uso em [Feature flags](entitlements-e-feature-flags.md#feature-flags)).

`schema_version` é inteiro. Mudança incompatível no modelo traz uma função de upgrade pura (`upgrade_v3_to_v4(doc) -> doc`) com teste. Release antigo é lido pelo upgrade em memória; o documento gravado nunca é reescrito.

O upgrade só anda para cima: o código não lê documento de versão maior que a sua. Por isso a versão nova segue o [formato em duas fases](../../04-infra/ambientes-e-deploy.md#formato-novo-em-duas-fases) (proposta da revisão de infraestrutura de 12/11/2026, ACE-38): um deploy aprende a ler a v4 e continua gravando v3 em rascunho e release; o deploy seguinte grava v4 atrás de flag. Assim nem o canary nem um rollback de código deixam um tenant com release ativo ou rascunho que a revisão no ar não lê. Se mesmo assim o resolvedor encontrar versão desconhecida, ele falha de forma explícita, com erro próprio, a métrica `config_schema_version_unknown_total` e o alerta "Configuração ilegível" ([alertas](../../04-infra/observabilidade.md#alertas); proposta, ACE-38), sem cair num padrão silencioso.

Desvio do PRD 5.2: `tenants.settings_version` vira `config_deployments.active_release_id`. `tenants.timezone` continua como coluna, mas é projeção de `clinic.timezone` do release ativo, gravada na mesma transação da publicação e do rollback; serve a jobs sem unidade. Ninguém escreve nela por outro caminho.

Dono: o módulo `clinic_config` guarda rascunho, releases, o registro de unidades, profissionais, serviços e destinatários, e o resolvedor. As demais tabelas de registro ficam com seus donos (tabela acima). `policy` consome `EffectiveConfig` e mantém kill switches e o `PolicyDecisionService`. `billing` é dono de planos e entitlements.

Dependências entre módulos ([Backend e módulos](../backend-e-modulos.md#módulos)):

- `clinic_config` chama `core` e `billing` (entitlements no resolvedor). `policy` chama `core` e `clinic_config`. Grafo: `channels` → `policy` → `clinic_config` → `billing` → `core`, sem ciclo.
- O validador referencial precisa de `crm`, `channels`, `scheduling`, `integrations` e `identity`. Ele não mora em `clinic_config`: o caso de uso "validar candidato" e "publicar" é composto no entrypoint, que chama `clinic_config.public.build_candidate`, depois `validate_refs` do `public.py` de cada módulo dono, e por fim `clinic_config.public.publish`.
