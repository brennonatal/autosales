# Configurações

Modelo de configuração da plataforma `autosales`: o que é configurável, em que escopo, quem edita, como valida, versiona, publica e volta atrás, e como cada decisão registra a versão usada. Desenhado do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). A configuração da v0 entra só pela [importação](#importação-da-v0), como mapeamento.

Estado: **proposta**, 08/11/2026. Requisitos: PRD 3.1 (SYS-CFG-01 a 05, SYS-ID-03), 7.2, 7.4, 8.1, 9.2 e 9.4. Features: domínio CFG do [catálogo](../02-requisitos/catalogo-de-features.md#configuração-da-clínica-cfg), mais F-AUT-01 a F-AUT-09, F-BAS-02, F-COB-03, F-IAG-09, F-IAG-11 e F-IAG-12.

Documentos vizinhos: entidades e tabelas em [Modelo de dados](modelo-de-dados.md), telas de edição em [UX e interface](ux-e-interface.md), uso pelo agente em [Agent runtime](agent-runtime.md), credenciais em [ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md), papéis em [Segurança e LGPD](seguranca-e-lgpd.md#rbac).

## Princípios

1. O agente, o motor de agenda e as automações só leem configuração **publicada**. Rascunho não tem efeito, salvo no sandbox.
2. Uma publicação é um snapshot imutável com um ID. Esse ID é o `policy_version` do PRD (SYS-CFG-04) e vai para toda decisão.
3. Regra de segurança da plataforma não é configurável pela clínica. A clínica só aperta limites; nunca afrouxa.
4. Segredo nunca entra em configuração. Configuração aponta para uma conexão, que aponta para `credential_ref`.
5. Configuração não guarda dado pessoal. Pessoas entram por referência (`user_id`, `professional_id`, `notification_recipient_id`), nunca por nome, telefone ou e-mail. O nome do profissional vive no registro.
6. Controle operacional (kill switch, pausa, exceção de agenda, plantão, redução de teto de verba) vale na hora e não passa por publicação.

## Escopos e precedência

| Nível | Define | Onde vive | Quem edita | Versionado |
|---|---|---|---|---|
| Plataforma global | Defaults, tetos e pisos de segurança, ações proibidas ao agente, template de sistema, policy packs por conselho, perfis de modelo | Código e arquivos no monorepo (`platform_bundle`) | Engenharia, por PR + eval de todos os tenants no CI | Sim, `platform_bundle_version` (Git) |
| Plano | Entitlements: módulos, assentos, franquias, tetos comerciais | Tabelas `plans`, `plan_entitlements` | Papel de plataforma com permissão de planos, por função `platform_*` auditada (o `autosales_app` só lê, [Dados e tenancy](dados-e-tenancy.md#tabelas-sem-tenant)) | Sim, `plan_entitlements.version` |
| Tenant (override de plano) | Exceção comercial ou cortesia | `entitlement_overrides` com motivo e expiração | Papel de plataforma, auditado | Não (append-only) |
| Tenant | Perfil, persona, policy, conhecimento, handoff, automações, privacidade, marketing, vínculos de templates | Release de configuração (JSONB) | Por seção, ver [Quem edita](#quem-edita); `owner` publica; operação com `support_grants` | Sim, `config_releases` |
| Unidade | Endereço, fuso, horário de funcionamento e os overrides de `locations[].overrides` (quiet hours, janela do agente, antecedência, horário da equipe) | Seção `locations[]` do release | Idem tenant | Sim |
| Profissional | Unidades, serviços, grade semanal, se o agente agenda. Nenhuma chave em modo `override` | Seção `professionals[]` do release | Idem tenant | Sim |
| Serviço | Duração, buffers, modalidade, preço informativo, modo de agendamento, antecedência | Seção `services[]` do release | Idem tenant | Sim |
| Canal | Unidade padrão e os overrides de `channels.overrides.<id>` (saudação, vínculos de template, funil de entrada) | Seção `channels.overrides` do release | Idem tenant | Sim |
| Conversa | `ai_mode` (`auto`, `paused`, `handoff`), automações suspensas, release fixado para canary | Colunas da conversa (estado de runtime) | `owner`, `staff`, sistema | Não. Auditado |
| Usuário | Preferências pessoais (notificação no navegador, som) | `user_preferences` | O próprio usuário | Não |

Controles operacionais (fora da hierarquia, valem na hora): kill switches, inclusive o do agente por canal, pausa de automações, allowlist de teste ([Agent runtime](agent-runtime.md#controles-de-ativação)), exceções de agenda (bloqueio, férias, feriado), notificações e plantão, redução de teto de verba, conexões, feature flags.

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

### Modos de combinação

Cada chave declara, no schema, um modo. Não existe "o mais específico vence" sem qualificação.

| Modo | Regra | Exemplos |
|---|---|---|
| `override` | O escopo mais específico com valor definido vence. Ordem: canal > serviço > unidade > tenant > plano > global. Profissional e conversa não têm chave neste modo, então serviço e profissional nunca disputam a mesma chave | `min_lead_time_min`, `agent_booking_hours`, saudação, vínculo de template |
| `clamp` | O valor efetivo é limitado pelos tetos e pisos dos níveis acima. O nível de baixo só restringe | `max_tool_calls_per_turn` (teto global 8), `daily_llm_cost_cap_micros` (teto do plano), retenção (teto global), `autonomy_level` (teto do plano) |
| `restrict` | Restrições se somam; nenhuma camada remove a de cima | Ações proibidas ao agente, palavras de opt-out, exclusões de automação, `require_contact_verification_for_changes` |
| `gate` | Sem o entitlement, a seção fica inerte. A validação bloqueia publicar com a seção ligada | `marketing.*` sem `module.marketing`, `automations.birthday` sem `module.relationship` |

Kill switch ativo em qualquer escopo vence qualquer configuração ([Agent runtime](agent-runtime.md#controles-de-ativação)).

Overrides por escopo têm lugar fixo no documento: `locations[].overrides` e `channels.overrides.<channel_account_id>`. Cada bloco é um subconjunto tipado das chaves que o schema marca como `override` naquele escopo, gerado a partir do schema. A validação estrutural recusa chave fora do subconjunto.

| Bloco | Chaves aceitas |
|---|---|
| `locations[].overrides` | `scheduling.min_lead_time_min`, `scheduling.agent_booking_hours`, `scheduling.online_hours`, `handoff.team_hours`, `automations.quiet_hours` |
| `channels.overrides.<id>` | `agent.persona.greeting`, `channels.template_bindings.<purpose>`, `channels.read_receipts_and_typing`, `crm.intake_funnel_id` |
| `services[]` | `scheduling.min_lead_time_min`, `scheduling.max_days_ahead` (campos do próprio serviço) |

Quando a conversa tem canal, unidade e serviço conhecidos, a chave sai do canal se ele a define; senão do serviço; senão da unidade; senão do tenant.

### Resolução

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

## Três classes de dado

| Classe | O que é | Armazenamento | Efeito de uma mudança |
|---|---|---|---|
| Registro | Identidade das coisas que dados transacionais referenciam: unidades, profissionais (com nome e especialidade), serviços, etiquetas, funis e etapas, contas de canal, templates, conexões, destinatários de aviso | Tabelas tipadas, RLS, FK composta `(tenant_id, id)`. Nunca há exclusão física: só `status = archived` | Imediato. Criar um serviço no registro não o oferece ao agente; ele só existe para o agente quando entra num release. A agenda manual da equipe usa o registro (ver [Agenda manual](#agenda-manual)) |
| Configuração versionada | Tudo que muda o que o agente diz ou faz, o que a agenda oferece ao agente e o que as automações enviam | Documento JSONB em `config_releases` | Só após publicação |
| Controle operacional | Kill switches (inclusive agente por canal), pausa, allowlist de teste, exceções de agenda, notificações e plantão, redução de teto de verba, feature flags, overrides de entitlement | Tabelas tipadas | Imediato, auditado |

Funis e etapas ficam no registro: o quadro do CRM reflete a mudança na hora, como a equipe espera. A escolha do funil que recebe leads novos é configuração versionada (`crm.intake_funnel_id`).

Dono de cada tabela de registro (o módulo que já é dono do domínio):

| Módulo | Tabelas de registro |
|---|---|
| `clinic_config` | `locations`, `professionals`, `services`, `notification_recipients` |
| `crm` | `tags`, `funnels`, `funnel_stages` |
| `channels` | `channel_accounts`, `message_templates` |
| `scheduling` | `calendar_mappings` |
| `integrations` | `calendar_connections`, `ad_account_connections`, `conversion_api_connections` |

Nomes: `funnels` segue o termo da interface (Funil), não o `pipelines` da v0. `message_templates` é o termo da API da Meta para o objeto que a tabela espelha. Nomes finais em [Modelo de dados](modelo-de-dados.md).

### Agenda manual

A equipe agenda pela agenda do console usando o registro: profissional e serviço ativos, duração e buffers do serviço no release ativo (ou duração informada pela equipe se o serviço ainda não foi publicado), conflito com agendamentos e exceções de agenda. A grade semanal do release só limita o que o agente e a oferta automática mostram. Fora da grade, a agenda manual avisa e deixa confirmar. Um profissional recém-cadastrado já recebe agendamento manual no mesmo minuto.

## Armazenamento

**Decisão (proposta): híbrido. Registro em tabelas tipadas; configuração versionada como documento JSONB imutável por release, validado por Pydantic.**

| Opção | Prós | Contras |
|---|---|---|
| A. Tudo em tabelas tipadas com `version` por linha (como `agent_personas`, `agent_policies`, `faq_entries` separados) | FK e `CHECK` no banco; consulta SQL direta | Um "release" vira N versões em N tabelas. Snapshot coerente exige tabela de junção por release. Rollback e diff são caros. Cada chave nova é migração de schema |
| B. Tudo em um documento JSONB, inclusive identidades | Snapshot e rollback triviais | Agendamento, mensagem e oportunidade não têm FK para profissional ou serviço. RLS e integridade perdem força |
| **C. Híbrido** | Um ID por snapshot coerente (é o `policy_version`). Diff, rollback, eval e sandbox operam sobre um objeto. Chave nova é mudança de modelo Pydantic, sem migração. Entidades referenciadas continuam com FK | Referências dentro do JSON não têm FK. Mitigação: validador referencial na publicação e registro sem exclusão física, então release antigo sempre resolve |

Por que o documento serve: o resolvedor lê a configuração inteira de uma vez, o tamanho é pequeno (dezenas de KB) e quase não há consulta analítica sobre configuração. Onde houver (ex.: "quais tenants têm lembrete ligado"), um índice de expressão ou consulta pontual basta.

Tabelas do módulo `clinic_config` (nomes finais em [Modelo de dados](modelo-de-dados.md)):

| Tabela | Colunas principais | Regras |
|---|---|---|
| `config_drafts` | `tenant_id` (PK), `base_release_id`, `schema_version`, `document jsonb`, `section_versions jsonb` (seção → `{version, updated_by, updated_at}`), `updated_by`, `updated_at` | Um rascunho por tenant. Edição por seção com a `version` daquela seção no corpo, como o resto da API ([Backend](backend-e-modulos.md)); o servidor grava só a seção. Conflito só quando a mesma seção mudou: 409 com o valor atual e o autor |
| `config_releases` | `id` (UUIDv7), `tenant_id`, `number int` (sequencial por tenant, exibido como `R-12`), `schema_version`, `document jsonb`, `content_hash`, `parent_release_id`, `sections text[]`, `status`, `validation_report jsonb`, `eval_run_id`, `change_summary`, `created_by`, `published_by`, `published_at` | `document` imutável depois de criado (trigger rejeita `UPDATE` na coluna). `status` guarda só o ciclo de validação: `candidate`, `approved`, `rejected`. Único `(tenant_id, number)`. Teto de 512 KB por documento |
| `config_deployments` | `tenant_id` (PK), `active_release_id`, `canary_release_id`, `canary_percent`, `version`, `updated_at` | Única fonte do que está no ar. `active`, `canary` e `superseded` são derivados daqui e de `config_deployment_log`. Publicar e voltar mudam só esta linha, com `UPDATE ... WHERE version = :v` |
| `config_deployment_log` | `tenant_id`, `from_release_id`, `to_release_id`, `action` (`publish`, `rollback`, `canary_start`, `canary_promote`, `canary_abort`), `actor`, `reason`, `at` | Append-only |
| `plans`, `plan_entitlements` | `plan_id`, `key`, `value jsonb`, `version` | Sem `tenant_id` |
| `entitlement_overrides` | `tenant_id`, `key`, `value`, `reason`, `granted_by`, `expires_at` | Append-only; vale o mais recente não expirado |
| `feature_flags`, `feature_flag_targets` | `key`, `description`, `owner`, `default`, `remove_by`; `key`, `tenant_id`, `value` | Ver [Feature flags](#feature-flags) |

`schema_version` é inteiro. Mudança incompatível no modelo traz uma função de upgrade pura (`upgrade_v3_to_v4(doc) -> doc`) com teste. Release antigo é lido pelo upgrade em memória; o documento gravado nunca é reescrito.

Desvio do PRD 5.2: `tenants.settings_version` vira `config_deployments.active_release_id`. `tenants.timezone` continua como coluna, mas é projeção de `clinic.timezone` do release ativo, gravada na mesma transação da publicação e do rollback; serve a jobs sem unidade. Ninguém escreve nela por outro caminho.

Dono: o módulo `clinic_config` guarda rascunho, releases, o registro de unidades, profissionais, serviços e destinatários, e o resolvedor. As demais tabelas de registro ficam com seus donos (tabela acima). `policy` consome `EffectiveConfig` e mantém kill switches e o `PolicyDecisionService`. `billing` é dono de planos e entitlements.

Dependências entre módulos ([Backend e módulos](backend-e-modulos.md#módulos)):

- `clinic_config` chama `core` e `billing` (entitlements no resolvedor). `policy` chama `core` e `clinic_config`. Grafo: `channels` → `policy` → `clinic_config` → `billing` → `core`, sem ciclo.
- O validador referencial precisa de `crm`, `channels`, `scheduling`, `integrations` e `identity`. Ele não mora em `clinic_config`: o caso de uso "validar candidato" e "publicar" é composto no entrypoint, que chama `clinic_config.public.build_candidate`, depois `validate_refs` do `public.py` de cada módulo dono, e por fim `clinic_config.public.publish`.

## Ciclo de vida

```mermaid
stateDiagram-v2
  [*] --> draft: editar
  draft --> candidate: "revisar para publicar" (seções escolhidas)
  candidate --> rejected: erro de validação ou eval reprovado
  candidate --> approved: validação ok + eval ok (quando exigido)
  approved --> [*]: publicado, canary ou descartado
  rejected --> [*]
```

`config_releases.status` cobre só o diagrama acima. Se um release está ativo, em canary ou substituído sai de `config_deployments` e `config_deployment_log`.

| Etapa | O que acontece | Quem |
|---|---|---|
| Rascunho | Edição por seção. Cada salvamento roda validação estrutural e mostra erros no campo. O rascunho guarda `base_release_id` | Por seção ([Quem edita](#quem-edita)); operação com concessão |
| Candidato | Quem publica escolhe as seções do diff que vão agora. O candidato é o release ativo com essas seções trocadas pelas do rascunho; `sections` grava quais foram. As demais seções ficam no rascunho, sem depender do eval desta. Roda a validação completa ([Validação](#validação)) | Sistema, ao pedir "revisar para publicar" |
| Sandbox | O sandbox (F-IAG-09) conversa com o candidato ou com o rascunho, sem envio nem reserva real ([Agent runtime](agent-runtime.md#sandbox)). A tela mostra as tools que seriam chamadas. A simulação de automação (F-AUT-06) mostra quem receberia o quê | Quem edita |
| Eval | Só quando a tabela de gates exige. Suíte do tenant e suíte de segurança global contra o candidato, comparadas ao release ativo ([Agent runtime](agent-runtime.md#evals-e-promotion-gates)). Tolerância zero em ação não autorizada, vazamento entre tenants e afirmação falsa de reserva | Sistema (task no `worker`) |
| Publicação | Exige `candidate.parent_release_id = config_deployments.active_release_id`. Se outro release foi publicado no meio, recusa com 409 e oferece rebase (abaixo). Diff por seção contra o ativo, resumo da mudança obrigatório, step-up de MFA quando o gate pede ([Segurança](seguranca-e-lgpd.md#mfa)). `config_deployments.active_release_id` muda numa transação com `audit_logs`, `config_deployment_log`, a projeção `tenants.timezone` e NOTIFY | `owner`; operação com `support_grants` |
| Canary | Fração das conversas **novas** usa o candidato (sorteio fixo por `conversation_id`; a conversa grava `pinned_release_id`). Promover ou abortar. Promover segue a mesma regra de base e o mesmo step-up da publicação. A clínica vê o canary em curso, só leitura | Operação |
| Rollback | Aponta `active_release_id` para um release anterior, com as checagens abaixo. O rascunho não muda; a tela avisa que ele parte de outro release | `owner` + step-up; operação |

Rebase: o sistema faz merge de três vias por seção entre a base comum (`parent_release_id`), o ativo atual e o candidato. Seção alterada só de um lado entra sem conflito; seção alterada dos dois lados vai para resolução manual na tela de diff. O resultado é um candidato novo, com validação e eval de novo.

Pin de canary: vale só enquanto `conversation.pinned_release_id = config_deployments.canary_release_id`. Depois de promover ou abortar, o resolvedor ignora o pin e a conversa usa o ativo; não é preciso limpar a coluna. Jobs agendados de uma conversa em canary seguem a mesma regra: usam o pin enquanto ele vale, senão o ativo.

Rollback roda as camadas Referencial, Limites e `BudgetGuard` contra o estado atual:

- Profissional arquivado ou template reprovado bloqueia com o motivo.
- Seção `gate` sem entitlement (rebaixamento de plano) não bloqueia: fica inerte, como em qualquer release ativo, e a tela avisa.
- Se o diff contra o ativo aumenta teto de verba ou reduz prazo de retenção, o rollback pede a mesma confirmação explícita da publicação, com valores anterior e novo. Redução de retenção avisa que dispara expurgo irreversível.
- O release antigo nunca foi avaliado com o `platform_bundle_version` atual. O rollback é aceito sem esperar (é ação de contenção) e dispara a suíte de segurança em segundo plano; reprovação abre alerta para a operação.

Gates por seção alterada:

| Seções no diff | Validação | Eval de LLM | Sandbox | Step-up | Quem publica |
|---|---|---|---|---|---|
| Agenda estrutural: `locations[].opening_hours`, `locations[].timezone`, `locations[].overrides`, `professionals[]` (unidades, serviços, grade, `agent_bookable`), `services[]` (duração, buffers, modalidades, antecedência), `scheduling` | Sim + suíte de regressão do motor de slots (determinística) | Não | Não | Não | `owner`, sem step-up |
| `agent.*`, `knowledge`, `handoff`, `clinic`, textos de `locations[]` e `services[]` (nome, descrição, endereço, `price_info`, `agent_booking`, notas) | Sim | Obrigatório | Obrigatório na primeira publicação do tenant e quando `agent.persona` ou `agent.policy` mudam; recomendado nos demais | Sim | `owner` |
| `automations`, `channels`, `privacy`, `crm` | Sim | Não | Simulação de automação mostrada no diff | Sim | `owner` |
| `marketing` | Sim, com `BudgetGuard` | Não | Não | Sim. Aumento de teto pede confirmação explícita com o valor anterior e o novo (PRD 9.2) | `owner` |
| `platform_bundle` (Git) | CI | Suíte de todos os tenants | Não | Merge com revisão. Canary por tenant | Engenharia |

Um candidato com seções de mais de uma linha segue o gate mais forte entre elas.

Redução de teto de verba não espera release (PRD 9.4): é controle operacional (`budget_cap_reductions`, módulo `marketing`), vale na hora e o `BudgetGuard` aplica o menor entre o release e a redução vigente. A redução fica registrada até um release publicar teto igual ou menor. Aumento só por release.

Jobs agendados (`scheduled_jobs`) leem o release ativo (ou o pin de canary válido) **na hora de executar**, não na hora de agendar. Cada passo de automação tem `id` estável; se o passo sumiu ou a automação foi desligada, o job é cancelado com motivo.

Lição da v0 que este ciclo resolve: correção salva e não publicada ficou duas semanas sem efeito, e a clínica não sabia ([Operação e lições](../01-estado-atual/operacao-e-licoes.md), L1). Por isso o console mostra sempre o release ativo, a data e o autor, e um aviso enquanto houver rascunho não publicado.

### Quem edita

Cada seção declara `x-edit-roles` no schema. O `PATCH` do rascunho recusa com 403 a seção que o papel não edita. Alinhado ao [RBAC](seguranca-e-lgpd.md#rbac) e à [visibilidade por papel](ux-e-interface.md#visibilidade-por-papel).

| Seção | Edita rascunho | Publica | Tela |
|---|---|---|---|
| `agent.persona`, `agent.policy` (exceto `model_profile`), `knowledge`, `handoff`, `automations` | `owner`, `staff` | `owner` | Agente |
| `agent.policy.model_profile` | Só operação | Operação | Admin |
| `professionals`, `services`, `scheduling` | `owner`, `staff` | `owner` | Configurações (catálogo do RBAC) |
| `clinic`, `locations`, `channels`, `crm` | `owner` | `owner` | Configurações |
| `privacy` (inclui `retention.*`, só para menos) | `owner` | `owner` | Configurações › Privacidade |
| `marketing` | `owner` | `owner` | Marketing › Guardrails |

Todas as seções alimentam o mesmo rascunho. A publicação acontece numa tela só, a de revisão do rascunho (diff por seção), aberta a partir de qualquer tela que editou.

| Controle operacional | Quem altera |
|---|---|
| Exceções de agenda (bloqueio, férias, feriado) | `owner`, `staff` |
| Kill switch do agente por canal e do tenant | `owner`, operação |
| Pausa de automações e bloqueio de outbound do tenant (`automations`, `all_outbound`) | `owner`, operação ([RBAC](seguranca-e-lgpd.md#rbac)) |
| Notificações, plantão, destinatários de aviso | `owner` |
| Redução de teto de verba | `owner`, operação |

## `policy_version` em cada decisão

A versão gravada é a tupla `(config_release_id, platform_bundle_version)`, mais `effective_hash`. Na interface aparece como `R-12 · plataforma 2026.11.3`.

| Onde | O que grava |
|---|---|
| `agent_turns` | Tupla, `effective_hash`, perfil de modelo, `canary` (bool) |
| `tool_calls` e decisão do `PolicyDecisionService` | `config_release_id` e a regra que autorizou ou negou |
| Mensagem de saída (agente, automação, equipe) | `config_release_id` usado na checagem de elegibilidade |
| `VerifiedSlot` e `appointment_intents` | `config_release_id` (PRD 8.1: slot carrega a versão da configuração) |
| Execução de `scheduled_jobs` | `config_release_id` no momento do envio |
| Aprovação de campanha (P1) | `config_release_id` da política de verba vigente |
| Sugestão de resposta (copilot) | Igual a `agent_turns` |

Com a tupla, um turno é reconstruível: o release dá o documento, o bundle dá template, policy pack e tetos.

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

Templates obrigatórios: com a feature ligada, o vínculo da finalidade precisa existir e estar `approved`. A mesma lista alimenta o checklist de ativação (F-ONB-02).

| Ligado no release ou no controle operacional | Vínculo exigido |
|---|---|
| Regra de `notifications.rules` com canal `whatsapp_template` para `handoff_opened` | `team_handoff_alert` |
| `automations.reengagement_after_window.enabled` | `template_purpose` de cada passo |
| `automations.appointment_reminder.enabled` | `appointment_reminder` |
| `automations.birthday.enabled` | `birthday` |
| `automations.satisfaction_survey.enabled` | `satisfaction_survey` |
| `automations.reactivation.enabled` | `reactivation` |
| `notifications.kpi_alerts[]` com `enabled` | `kpi_alert` |

Como `notifications` é controle operacional, ligar uma regra ou um alerta que exige template sem vínculo aprovado no release ativo é recusado na hora, com o mesmo motivo.

## Segredos

- O schema não tem campo para segredo. Toda integração é referenciada por `connection_id` do registro (`channel_accounts`, `calendar_connections`, `ad_account_connections`, `conversion_api_connections`), e a conexão guarda `credential_ref` para `integration_credentials` ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)).
- O lint rejeita no salvamento strings com forma de token (prefixos conhecidos de Meta e Google, JWT, sequência de alta entropia acima de 32 caracteres).
- Token colado pela operação vai para campo só de escrita da conexão, cifrado ao salvar e nunca devolvido pela API.
- Lição da v0: o token de conversões da Meta ficava em texto puro na tabela de configuração do agente e chegava inteiro ao navegador ([Dados atuais](../01-estado-atual/dados-atuais.md#agent_configs)).

## Auditoria

| Evento | Registro |
|---|---|
| Salvamento de rascunho | `audit_logs` com ator, seção e JSON Patch (RFC 6902) da mudança. Cabe guardar o patch porque o documento não tem campo de pessoa (nomes de profissionais e destinatários ficam no registro) e o lint barra dado pessoal em texto livre |
| Candidato, eval, publicação, canary, rollback | `audit_logs` + `config_deployment_log`, com IDs de release, `eval_run_id`, motivo e se houve step-up |
| Ação da operação em nome da clínica | Igual, mais o `support_grant_id` |
| Kill switch, pausa, allowlist, plantão, notificações | `audit_logs` com valor anterior e novo |
| Override de entitlement e de feature flag | `audit_logs` com motivo e expiração |

A clínica vê o histórico de releases e o diff entre quaisquer dois (F-PRV-04). A operação vê também os eventos de plataforma.

## Catálogo de configurações

Legenda de escopo: G global, P plano, T tenant, U unidade (em `locations[]` e `locations[].overrides`), PR profissional (campos do próprio profissional, sem override), S serviço, C canal (em `channels.overrides.<id>`). "Versionada" sim = vive no release. Defaults são proposta. Onde aparece "v0", o valor da v0 é só o ponto de partida: vale até ser validado por dado ou eval, com o critério indicado na linha.

Tipos compartilhados:

- `WeeklySchedule`: `{mon..sun: [[start, end], ...]}` em `HH:MM` local, intervalos ordenados e sem sobreposição.
- `Money`: inteiro em centavos (`*_minor`), moeda de `clinic.currency`.
- `Ref<X>`: UUID de uma linha ativa do registro `X`.

### Perfil da clínica (`clinic`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `clinic.display_name` | string 1..80 | obrigatório | T | Sim | Nome usado pelo agente, templates e console |
| `clinic.timezone` | IANA | `America/Sao_Paulo` | T | Sim | Fuso de unidade sem fuso próprio e de jobs sem unidade. Projetado em `tenants.timezone` |
| `clinic.locale` | enum `pt-BR` | `pt-BR` | T | Sim | Idioma da interface, de templates de sistema e formatos de data e moeda. Não define o idioma de resposta do agente |
| `clinic.currency` | ISO 4217 | `BRL` | T | Sim | Moeda de preços e verbas |
| `clinic.policy_pack` | enum de packs da plataforma | obrigatório | T | Sim | Regras do conselho profissional para agente e marketing (F-CFG-09) |
| `clinic.website_url` | URL https | null | T | Sim | Agente pode citar; origem da importação do site (F-ONB-03) |

### Unidades e horários (`locations[]`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `locations[].id` | `Ref<locations>` | obrigatório | U | Sim | Liga ao registro |
| `locations[].name` | string 1..60 | obrigatório | U | Sim | Como o agente e a agenda chamam a unidade |
| `locations[].address` | objeto (logradouro, número, bairro, cidade, UF, CEP, `maps_url`) | null; obrigatório se algum serviço é presencial | U | Sim | Agente informa endereço |
| `locations[].timezone` | IANA | herda `clinic.timezone` | U | Sim | Fuso da unidade |
| `locations[].opening_hours` | `WeeklySchedule` | obrigatório | U | Sim | Funcionamento; teto de toda disponibilidade |
| `locations[].arrival_notes` | texto ≤ 500 | null | U | Sim | Enviado na confirmação do agendamento |
| `locations[].overrides` | subconjunto tipado (ver [Modos de combinação](#modos-de-combinação)) | {} | U | Sim | Antecedência, janela do agente, horário online, horário da equipe e quiet hours da unidade |

Feriados, fechamentos, bloqueios e férias são **exceções de agenda** (`availability_exceptions`: unidade ou profissional, início, fim, motivo). Controle operacional: valem na hora, editáveis por `owner` e `staff`, auditados.

### Profissionais (`professionals[]`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `professionals[].id` | `Ref<professionals>` | obrigatório | PR | Sim | Liga ao registro |
| `professionals[].location_ids` | `Ref<locations>[]` ≥ 1 | obrigatório | PR | Sim | Onde atende |
| `professionals[].service_ids` | `Ref<services>[]` | [] | PR | Sim | O que atende |
| `professionals[].weekly_availability` | mapa `location_id → WeeklySchedule` | obrigatório | PR | Sim | Grade; contida em `opening_hours` |
| `professionals[].agent_bookable` | bool | false | PR | Sim | Agente pode reservar na agenda dele. Exige agenda conectada e mapeada (SYS-CFG-02) |

Nome e especialidade exibível (`display_name`, `headline`) ficam no registro `professionals`, não no release. O resolvedor junta o valor vigente do registro. Assim a correção ou anonimização do nome (LGPD) não toca documento imutável. A ligação com a agenda externa (`calendar_mappings`) também é registro: muda com a conexão, sem publicar.

### Serviços e preços informativos (`services[]`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `services[].id` | `Ref<services>` | obrigatório | S | Sim | Liga ao registro |
| `services[].name` | string 1..80 | obrigatório | S | Sim | Nome para agente e agenda |
| `services[].description` | texto ≤ 1000 | null | S | Sim | Fato que o agente pode usar |
| `services[].duration_min` | int 5..480, múltiplo de 5 | obrigatório | S | Sim | Duração do slot |
| `services[].buffer_before_min`, `buffer_after_min` | int 0..120 | 0 | S | Sim | Intervalo antes e depois |
| `services[].modalities` | subconjunto de `in_person`, `online` | [`in_person`] | S | Sim | Online gera link de vídeo; usa `scheduling.online_hours` |
| `services[].price_info` | `{kind: fixed\|from\|range\|on_request\|free, amount_minor?, max_amount_minor?}` | `on_request` | S | Sim | Única fonte de preço para o agente; o validador de saída bloqueia preço fora daqui |
| `services[].agent_booking` | enum `book`, `qualify_only`, `not_offered` | `qualify_only` | S | Sim | O agente agenda, só qualifica e passa, ou não oferece |
| `services[].min_lead_time_min`, `max_days_ahead` | int | herda `scheduling` | S (`override`) | Sim | Antecedência por serviço (PRD 8.1) |
| `services[].preparation_notes` | texto ≤ 500 | null | S | Sim | Enviado na confirmação |

### Disponibilidade e antecedência (`scheduling`)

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
| `scheduling.confirmation_lead_h` | int 1..72 | 24 (v0 usa 25 h) | T | Sim | Quando a confirmação de presença entra na fila de trabalho (F-ATD-16). A validar pela taxa de confirmação por antecedência no histórico importado |

### Persona do agente (`agent.persona`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `agent.persona.name` | string 1..40 | obrigatório | T | Sim | Nome do agente |
| `agent.persona.tone` | enum `formal`, `neutral`, `warm` | `neutral` | T | Sim | Registro da linguagem |
| `agent.persona.style_notes` | texto ≤ 600 | null | T | Sim | Orientação livre de estilo, tratada como estilo e nunca como regra |
| `agent.persona.greeting` | texto ≤ 300 | null (texto do template de sistema) | T, C (`override`) | Sim | Primeira mensagem |
| `agent.persona.time_of_day_salutation` | bool | true | T | Sim | Abre a primeira mensagem com "Bom dia", "Boa tarde" ou "Boa noite" no fuso da unidade. Também disponível como placeholder `{salutation_by_time}` |
| `agent.persona.reply_language` | `{mode: fixed\|match_contact, default: pt-BR\|en\|es, allowed[]: pt-BR\|en\|es}` | `{fixed, pt-BR, [pt-BR]}` | T | Sim | Idioma das respostas do agente. `match_contact` responde no idioma do contato se estiver em `allowed`, senão em `default`. Independe de `clinic.locale` |
| `agent.persona.message_style` | `{max_chars_per_message: 80..1000, split_into_blocks: bool, emoji: none\|light\|moderate}` | `{300, true, light}` | T | Sim | Divisão em blocos (F-IAG-04) |
| `agent.persona.ai_disclosure` | enum `when_asked`, `first_message` | `when_asked`; piso G a definir em D4 | G, T (`restrict`) | Sim | Como o agente responde se perguntarem se é IA |
| `agent.persona.examples[]` | até 10 de `{situation, good, avoid}`, com placeholders | [] | T | Sim | Exemplos de tom; lint de dado pessoal |
| `agent.persona.fallback_replies` | `{video, unsupported_media, safe_failure}` | textos do template de sistema | T | Sim | Respostas padrão (F-IAG-02, F-IAG-08) |

### Policy do agente (`agent.policy`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `agent.policy.enabled_actions` | subconjunto de `answer_faq`, `offer_slots`, `book`, `reschedule`, `cancel`, `save_contact_name`, `update_opportunity`, `classify_outcome`, `handoff` | todas | G, T (`restrict`) | Sim | Tools liberadas. `handoff` não pode ser desligada |
| (fixo) ações proibidas | `diagnose`, `prescribe`, `recommend_treatment`, `modify_price`, `offer_discount` | — | G | Bundle | Negadas pelo `PolicyDecisionService` em qualquer tenant (PRD 7.2) |
| `agent.policy.collect_fields` | subconjunto de `name`, `service_interest`, `preferred_period`, `how_found_us`, mais os campos ligados em `privacy.contact_optional_fields` (`birth_date`, `city`) | [`name`, `service_interest`] | T | Sim | Coleta mínima. Campo opcional só é coletável se estiver ligado em `privacy`, que exige base legal |
| `agent.policy.non_patient_handling` | enum `classify_and_stop`, `classify_and_reply` | `classify_and_stop` | T | Sim | Fornecedor, vaga e similares: classifica e encerra ou responde uma vez |
| `agent.policy.inbound_debounce_s` | int 2..30 | 10 (proposta; v0: 15 e 5 por clínica; final pelo eval) | T | Sim | Espera por mensagens em sequência |
| `agent.policy.debounce_max_wait_s` | int 5..60 | 30 | G, T (`clamp`) | Sim | Teto desde a primeira mensagem do lote (F-IAG-03) |
| `agent.policy.context_messages` | int 10..60 | 30 | G, T (`clamp`) | Sim | Histórico no contexto |
| `agent.policy.max_tool_calls_per_turn` | int 1..8 | 8 (teto G, PRD 7.2) | G, T (`clamp`) | Sim | Limite do loop |
| `agent.policy.max_turns_per_conversation_hour` | int 1..60 | 20 | G, T (`clamp`) | Sim | Acima disso, handoff (anti-loop) |
| `agent.policy.daily_llm_cost_cap_micros` | int, micros de USD | do plano | P, T (`clamp`) | Sim | Mesma unidade de `agent_turns.cost_micros` (moeda dos providers), sem câmbio no corte. Acima disso, agente só faz handoff |
| `agent.policy.model_profile` | `Ref<model_profiles>` do bundle | default do bundle | G, P; T só pela operação | Sim | Provider, modelo e parâmetros ([ADR 0012](../adr/0012-provider-de-llm.md)) |

### Base de respostas aprovadas (`knowledge`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `knowledge.entries[].id` | UUID | gerado | T | Sim | Referência estável |
| `knowledge.entries[].kind` | enum `faq`, `fact`, `notice` | `faq` | T | Sim | `notice` é aviso temporário (campanha, recesso) |
| `knowledge.entries[].question` | texto ≤ 300 | obrigatório em `faq` | T | Sim | Pergunta típica |
| `knowledge.entries[].answer` | texto ≤ 1500 | obrigatório | T | Sim | Fato que o agente pode afirmar |
| `knowledge.entries[].service_ids` | `Ref<services>[]` | [] | T, S | Sim | Escopo do fato |
| `knowledge.entries[].valid_from`, `valid_until` | timestamp | null | T | Sim | Fora da vigência, sai do contexto sozinho (F-CFG-08) |
| `knowledge.entries[].origin` | enum `manual`, `site_import`, `v0_import` | `manual` | T | Sim | Item importado entra no rascunho e só vale depois de publicado (SYS-CFG-03) |

Limites propostos: 300 entradas e 60 mil caracteres no total por release.

### Handoff (`handoff`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| (fixo) pedido explícito, conteúdo clínico ou urgente | — | sempre | G | Bundle | Transfere sempre (PRD 1.3) |
| `handoff.on_complaint` | bool | true | T | Sim | Reclamação vai para humano |
| `handoff.on_price_negotiation` | bool | true | T | Sim | Pedido de desconto vai para humano |
| `handoff.after_failed_attempts` | int 1..5 | 2 | T | Sim | Agente sem progresso transfere |
| `handoff.custom_topics` | até 20 strings ≤ 120 | [] | T | Sim | Assuntos que a clínica sempre quer atender (entram no router) |
| `handoff.contact_message` | texto ≤ 300 | texto do template de sistema | T | Sim | O que o paciente ouve na transferência |
| `handoff.team_hours` | `WeeklySchedule` | igual a `opening_hours` da unidade | T, U (`override`) | Sim | Define "fora do horário da equipe" |
| `handoff.outside_team_hours_message` | texto ≤ 300 | null | T | Sim | Aviso quando ninguém da equipe está disponível |
| `handoff.auto_return_after_h` | int 1..168 ou null | null (nunca) | T | Sim | Conversa assumida volta ao agente sozinha |

### Canais e templates (`channels`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `channels.template_bindings.<purpose>` | `Ref<message_templates>` | null | T, C (`override`) | Sim | Template por finalidade: `team_handoff_alert`, `reengagement_after_window`, `appointment_reminder`, `birthday`, `satisfaction_survey`, `reactivation`, `kpi_alert`, `conversation_start`. Obrigatório quando a feature está ligada ([Validação](#validação)) |
| `channels.read_receipts_and_typing` | bool | true | T, C (`override`) | Sim | Marca como lida e mostra "digitando" (F-ATD-14) |
| `channels.overrides.<channel_account_id>.default_location_id` | `Ref<locations>` | null | C | Sim | Unidade presumida para o número |
| `channels.overrides.<channel_account_id>.*` | subconjunto tipado (ver [Modos de combinação](#modos-de-combinação)) | {} | C | Sim | Saudação, vínculos de template, recibos e funil de entrada do número |
| (fixo) texto livre só com janela aberta | — | — | G | Bundle | Elegibilidade de envio (F-PRV-01) |

Templates e contas de canal são registro: o status vem da Meta, sincronizado sozinho, sem publicação. A validação checa `approved` na publicação e de novo no envio.

O release não liga nem desliga o agente num número. Isso é só o kill switch do agente por canal, controle operacional e imediato ([Agent runtime](agent-runtime.md#controles-de-ativação)). A tela do canal mostra esse switch e mais nada sobre ativação; não há segundo estado a combinar (lição L13 da v0, [Operação e lições](../01-estado-atual/operacao-e-licoes.md)).

### Automações (`automations`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `automations.enabled` | bool | true | T | Sim | Liga o conjunto. A pausa operacional é separada e vale na hora |
| `automations.quiet_hours` | `{start: HH:MM, end: HH:MM}` | 21:00 a 08:00 | T, U (`override`) | Sim | Nenhum envio automático no intervalo; job é adiado |
| `automations.max_per_contact_per_day` | int 1..5 | 2 | G, T (`clamp`) | Sim | Teto de mensagens automáticas por contato |
| `automations.exclusions.tag_ids` | `Ref<tags>[]` | [] | T (`restrict`) | Sim | Etiquetas que nunca recebem automação (F-AUT-05) |
| `automations.exclusions.non_patients` | bool | true | T (`restrict`) | Sim | Contato classificado como não-paciente fica de fora |
| (fixo) exclusões | conversa em handoff ou pausada, opt-out, kill switch, consentimento ausente | — | G | Bundle | Checadas no envio |
| `automations.reengagement_in_window` | `{enabled, steps[≤3]: {id, after_min, text ≤ 500}}` | ligado; passos 60 e 300 min (v0) | T | Sim | Retoma lead calado com janela aberta. `after_min` é cumulativo: conta da última mensagem do agente antes do primeiro passo, não do passo anterior. Último passo ≤ 1380 min. Para em resposta, agendamento, handoff ou opt-out (F-AUT-01). Prazos a validar pela taxa de resposta por atraso no histórico importado |
| `automations.reengagement_after_window` | `{enabled, steps[≤3]: {id, after_days 1..30, template_purpose}}` | desligado até haver template aprovado; 1 passo, 2 dias (v0) | T | Sim | Retoma por template depois da janela (F-AUT-02). Prazo a validar pela taxa de resposta por atraso |
| `automations.inactivity_close` | `{enabled, after_days 1..60}` | ligado, 5 dias (v0) | T | Sim | Oportunidade sem resposta vira perdida (F-AUT-04). Prazo a validar pela distribuição de tempo até resposta tardia no histórico importado |
| `automations.appointment_reminder` | `{enabled, offsets_min[≤3]}` | desligado, [1440] (D6) | T | Sim | Lembrete no fuso do agendamento (F-AUT-03) |
| `automations.birthday` | `{enabled, send_at_local}` | desligado, 09:00 (D1) | T, gate `module.relationship` | Sim | Parabéns por template (F-AUT-07) |
| `automations.satisfaction_survey` | `{enabled, after_attended_h}` | desligado, 24 (D5) | T, gate `module.relationship` | Sim | Pesquisa após consulta (F-AUT-09) |
| `automations.reactivation` | `{enabled, after_days_since_last_visit 30..730, require_no_future_appointment: true, template_purpose: reactivation}` | desligado | T, gate `module.relationship`, finalidade `relationship` | Sim | Reativação automática (F-AUT-08). A ação manual pela lista de reativação existe sem esta chave |

### CRM (`crm`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `crm.intake_funnel_id` | `Ref<funnels>` | funil padrão criado com o tenant | T, C (`override`) | Sim | Funil que recebe leads novos (F-CRM-03) |

Funis, etapas e o mapeamento etapa → estado canônico são registro ([Modelo de dados](modelo-de-dados.md)).

### Consentimento e privacidade (`privacy`)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `privacy.purposes_enabled` | subconjunto de `service`, `relationship`, `marketing` | [`service`] | T | Sim | Finalidades que a clínica usa; automação de outra finalidade não sai (F-PRV-03) |
| `privacy.outbound_start_bases` | subconjunto de bases aceitas para iniciar conversa | definido em D3 | G, T (`restrict`) | Sim | O que a equipe precisa registrar para contato ativo (F-ATD-09) |
| `privacy.opt_out.keywords` | strings | lista G + extras do tenant (`restrict`) | G, T | Sim | Além do classificador de intenção (F-PRV-02) |
| `privacy.opt_out.confirmation_text` | texto ≤ 300 | texto do template de sistema | T | Sim | Resposta ao opt-out |
| `privacy.retention.message_content_days` | int | teto G ([ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) | G, T (`clamp`) | Sim | Prazo do conteúdo de mensagem |
| `privacy.retention.media_days` | int ≤ `message_content_days` | teto G | G, T (`clamp`) | Sim | Prazo de mídia |
| `privacy.contact_optional_fields` | subconjunto de `birth_date`, `email`, `city` | [] | T | Sim | Campos extras do contato, só com base legal (D1, F-CRM-02) |

### Notificações da equipe (`notifications`)

Controle operacional: tabela tipada, vale na hora, auditada. Troca de plantão não espera publicação.

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `notifications.rules[]` | `{event, channels: [browser\|whatsapp_template\|email], recipients: {roles[], user_ids[], on_call: bool}}` | `handoff_opened` → navegador + WhatsApp ao plantão; `contact_message_unassigned` → navegador a `staff`; `work_item_created` → navegador; `connection_broken` → e-mail + navegador ao `owner` | T | Não | Quem é avisado de quê (F-BAS-02) |
| `notifications.on_call_recipient_ids` | `Ref<notification_recipients>[]` | [destinatário ligado ao dono] | T | Não | Recebe o aviso por WhatsApp. Gravado como `notification_recipients.is_on_call` ([Modelo de dados](modelo-de-dados.md#notification_recipients)) |
| `notifications.kpi_alerts[]` | `{metric, comparator, threshold, window_days, min_sample, schedule_local: {days[], time}, recipients, enabled}`; `metric` em enum fechado (ex.: `confirmation_rate`); `recipients` com a mesma forma de `rules[].recipients` | [] ; ao criar: `window_days` 7, `min_sample` 3 agendamentos, `days` seg a sex, `recipients.on_call` true (v0) | T | Não | Alerta de indicador com botão de teste (F-ANL-07). Abaixo de `min_sample`, não envia e o teste diz por quê |

`notification_recipients` (registro de `clinic_config`) é quem recebe aviso por WhatsApp: `{id, display_name, phone_e164, user_id?, legal_basis, status}`. Pode ser um usuário (telefone do perfil) ou um contato só de aviso, sem acesso ao console. Contato só de aviso não conta em `seats.max`. Telefone da equipe é dado pessoal do titular: base legal registrada, fora do release, editável e removível pelo `owner`.

### Marketing e verba (`marketing`)

Gate `module.marketing`. P1, salvo F-MKT-11.

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `marketing.autonomy_level` | enum `L0`, `L1`, `L2`, `L3` (L4 não existe no schema) | `L0` | P, T (`clamp`) | Sim | Política de autonomia (PRD 9.2). `L3` só com entitlement P2 |
| `marketing.budget.monthly_cap_minor`, `campaign_cap_minor`, `daily_cap_minor` | `Money` | null (sem gasto) | T | Sim | Tetos aplicados pelo `BudgetGuard` |
| `marketing.budget.max_change_pct` | int 0..50 | 20 | T | Sim | Variação máxima sem nova aprovação |
| `marketing.budget.target_cpa_minor`, `alert_cpa_minor` | `Money` | null | T | Sim | Custo alvo e de alerta (F-MKT-03) |
| `marketing.budget.telemetry_stale_after_h` | int 1..48 | 6 | G, T (`clamp`) | Sim | Telemetria defasada bloqueia aumento (PRD 9.4) |
| `marketing.service_area` | `{cities[], radius_km}` | null | T | Sim | Região de campanha |
| `marketing.eligible_service_ids` | `Ref<services>[]` | [] | T | Sim | Serviços anunciáveis |
| `marketing.conversions_api` | `{enabled, connection_id, events[]}`; `events` em lista fechada sem procedimento nem dado de saúde | desligado (D2) | T | Sim | Envio de conversão à Meta (F-MKT-11) |

O kill switch de marketing (tenant e campanha) e a redução de teto de verba são controle operacional e valem na hora ([Ciclo de vida](#ciclo-de-vida)).

### Integrações

O release só aponta para conexões. Estado, conta e credencial ficam no registro:

| Registro | Configuração que aponta para ele | Credencial |
|---|---|---|
| `channel_accounts` (WhatsApp) | `channels.overrides.<id>`; ativação do agente no número é kill switch operacional | `credential_ref` do token e do App Secret |
| `calendar_connections`, `calendar_mappings` (Google) | `professionals[].agent_bookable` exige mapeamento ativo | `credential_ref` do OAuth |
| `ad_account_connections` (Meta Ads, P1) | `marketing.*` | `credential_ref` do OAuth |
| `conversion_api_connections` (Meta CAPI) | `marketing.conversions_api.connection_id` | `credential_ref` do token; o pixel ID fica na conexão |

Conexão quebrada não muda o release: a validação do próximo candidato falha, o checklist de ativação (F-ONB-02) mostra a pendência e o agente cai no comportamento seguro (ex.: não agenda naquela agenda, faz handoff).

### Entitlements por plano

Chaves propostas. Nomes e preços dos planos novos estão em aberto (F-COB-02); os valores por plano saem dessa decisão. Checados no backend (F-COB-03) e expostos ao `web` em `GET /api/v1/me` ([Frontend](frontend.md)), junto com RBAC e flags.

| Chave | Tipo | Efeito |
|---|---|---|
| `module.marketing` | bool | Libera `marketing.*` |
| `module.relationship` | bool | Aniversário e pesquisa de satisfação |
| `module.advanced_analytics` | bool | Relatórios por atendente e por origem |
| `seats.max` | int | Membros ativos (F-EQP-03) |
| `channel_accounts.max` | int | Números de WhatsApp |
| `locations.max` | int | Unidades ativas (F-CFG-13) |
| `professionals.max` | int | Profissionais ativos |
| `quota.conversations_month` | int | Franquia medida (F-COB-04); regra de excedente em aberto |
| `limit.llm_cost_daily_micros` | int, micros de USD | Teto de `agent.policy.daily_llm_cost_cap_micros` |
| `marketing.max_autonomy_level` | enum | Teto de `marketing.autonomy_level` |
| `agent.model_profiles` | lista | Perfis de modelo permitidos |

Rebaixar de plano não apaga configuração: a seção sem entitlement fica inerte e marcada na interface.

### Feature flags

- Servem para rollout e desligamento de código novo. Não servem para recurso comercial (isso é entitlement), comportamento da clínica (configuração) nem kill switch (controle operacional, [Agent runtime](agent-runtime.md#controles-de-ativação)).
- Tabela `feature_flags` (`key` no formato `area.nome`, `description`, `owner`, `default`, `remove_by`) e `feature_flag_targets` por tenant. Sem fornecedor externo.
- `remove_by` é obrigatório. Flag vencida falha um teste no CI até ser removida.
- Só a operação edita, com auditoria. A clínica não vê flags.

## Exemplo de release publicado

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
  published_by: <user_id>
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
      enabled_actions: [answer_faq, offer_slots, book, reschedule, cancel, save_contact_name, update_opportunity, classify_outcome, handoff]
      collect_fields: [name, service_interest]
      non_patient_handling: classify_and_stop
      inbound_debounce_s: 10
      debounce_max_wait_s: 30
      context_messages: 30
      max_tool_calls_per_turn: 8
      max_turns_per_conversation_hour: 20
      daily_llm_cost_cap_micros: <micros de USD>
      model_profile: <model_profile_id>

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

## Importação da v0

A configuração de cada clínica da v0 vira um **rascunho** no tenant novo, com `origin: v0_import` onde couber, durante a importação (F-OPS-08, [Cutover](../05-migracao/cutover-por-clinica.md)). Regras:

- O modelo acima não ganha campo para acomodar a v0. O que não tem destino entra no relatório de perdas.
- O rascunho importado passa pelo mesmo ciclo: validação, sandbox, eval e publicação pela operação com concessão. Nada é publicado direto pelo ETL.
- Os prompts dos workflows n8n não são convertidos por máquina. A operação reescreve o conteúdo nas seções `agent.persona`, `agent.policy`, `knowledge` e `handoff`. Rascunho assistido por LLM é aceitável, sempre revisado. O texto dos prompts não sai do repositório privado.
- Valores observados na v0 só servem de default para aquela clínica e de referência para o eval.
- Credencial exposta na v0 (token de conversões da Meta, token do WhatsApp) não é copiada. O padrão é token novo gerado na janela de cutover e o antigo revogado na F5. Cópia cifrada só como fallback documentado, com rotação na F5 ([Mapeamento de dados](../05-migracao/mapeamento-de-dados.md), tabela de segredos).
- Fonte única: esta tabela é o mapeamento campo a campo da **configuração** (`agent_configs`, `schedules`, `procedure_durations`, `ads_config` e parâmetros do workflow). [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md) cobre dados transacionais e credenciais e linka para cá.

Fontes: [Dados atuais](../01-estado-atual/dados-atuais.md) e o workflow n8n de cada clínica.

| Origem na v0 | Destino | Regra e perda |
|---|---|---|
| `agent_configs.clinic_display_name` | `clinic.display_name` | Direto |
| `clinics.city` | `locations[0].address.city` | Endereço completo é preenchido pela operação |
| `agent_configs.agent_name`, `agent_tone` | `agent.persona.name`, `tone` | Tom livre vira enum (com revisão) + `style_notes` |
| `agent_configs.language` | `agent.persona.reply_language` | `pt-BR`, `en`, `es` → `{fixed, <valor>, [<valor>]}`. `auto` → `{match_contact, pt-BR, [pt-BR, en, es]}`. `clinic.locale` fica `pt-BR`. Sem perda |
| `agent_configs.greeting_auto` | `agent.persona.time_of_day_salutation` | Direto (bool). `agent.persona.greeting` fica null (texto do template de sistema) |
| `agent_configs.services` + `procedure_durations` | Registro `services` (`label`, `default_duration_min`) + `services[].name`, `description`, `duration_min` | União por nome normalizado. Serviço sem duração: registro com `default_duration_min` nulo e `duration_min` pendente no rascunho (reprova a validação até a operação preencher). Duração sem serviço: serviço criado a partir de `procedure_name`. Os dois casos vão para o relatório |
| `procedure_durations.duration_minutes` | `services[].duration_min` | Arredondado ao múltiplo de 5 mais próximo dentro de 5..480. Valor alterado vai para o relatório e é confirmado com a clínica. Buffers não existem na v0: 0 |
| `agent_configs.info_to_collect` | `agent.policy.collect_fields` (+ `privacy.contact_optional_fields`) | `nome` → `name`, `interesse` → `service_interest`, `disponibilidade` → `preferred_period`, `origem` → `how_found_us`. `data_nascimento` → `birth_date` e `regiao` → `city` só se a base legal for registrada (D1); sem ela, ficam fora e entram no relatório. `telefone` não é campo: vem do canal |
| `agent_configs.additional_instructions` | `knowledge`, `handoff.custom_topics` ou `agent.persona.style_notes` | Triagem manual. Regra dura vira configuração tipada ou é descartada |
| `agent_configs.business_hours` | `locations[].opening_hours` | Uma unidade por padrão. A v0 não tem cadastro de unidades: na clínica B (presencial por unidade, AGD-15) a operação cadastra as unidades a partir do briefing e do prompt. `handoff.team_hours` fica no default (igual ao funcionamento) |
| `agent_configs.ai_booking_hours` | `scheduling.agent_booking_hours` | Nulo: fica no default. Intervalos fora do funcionamento são cortados e listados |
| `agent_configs.online_hours` | `scheduling.online_hours` | Intervalos fora do funcionamento são cortados e listados |
| `doctors` | Registro `professionals` (nome, especialidade) + `professionals[]` | `is_active = false` vira `archived`. E-mail e telefone não entram (nem no registro, salvo se o profissional virar usuário) |
| — (a v0 não liga profissional a serviço) | `professionals[].service_ids` | Preenchido pela operação com a clínica. Pendência no relatório; até lá, serviço com `agent_booking = book` reprova na validação |
| Calendário de cada clínica no workflow n8n | Nova `calendar_connections` (OAuth novo) + `calendar_mappings` | IDs de agenda lidos do workflow, mapeados por profissional e conferidos manualmente com a clínica. Pendência no relatório até conferir |
| `schedules` | `professionals[].weekly_availability` | `slot_duration_minutes` é descartado: duração vem do serviço e a grade de início vem de `scheduling.slot_step_min`. Diferença listada no relatório |
| `agent_configs.nudge_enabled`, `nudge_1h_body`, `nudge_5h_body`, `nudge_first_after_hours`, `nudge_second_after_hours` | `automations.reengagement_in_window` | Horas viram `after_min` cumulativo. Segundo passo com zero na v0 vira passo ausente |
| `agent_configs.followup_enabled`, `followup_days`, `followup_template_name` | `automations.reengagement_after_window`, `channels.template_bindings.reengagement_after_window` | Template casado por nome no registro sincronizado |
| Exclusões fixas da rotina de lembretes (etiquetas de teste, fornecedor e similares) | Registro `tags` + `automations.exclusions.tag_ids` | Etiquetas automáticas de status não viram etiqueta: são estado da conversa no modelo novo |
| Rotina de perdido por inatividade | `automations.inactivity_close` | Prazo da v0 |
| `agent_configs.handoff_notify_name`, `handoff_notify_phone` | Registro `notification_recipients` + plantão (`notification_recipients.is_on_call`) | Gravado pelo modo `config` do ETL, plantão ligado no T0 passo 19. Vira destinatário só de aviso, sem assento, com base legal registrada. Se a pessoa já é usuário, liga ao `user_id` |
| `agent_configs.kpi_alerts_enabled`, `kpi_confirm_rate_target`, `kpi_alert_template_name` | `notifications.kpi_alerts[]` (tabela `kpi_alert_rules`, gravada pelo modo `config` com `enabled = false` e ligada no T0 passo 19 se a v0 tinha alerta ligado) + `channels.template_bindings.kpi_alert` | Métrica `confirmation_rate`, `threshold` = meta, `window_days` 7, `min_sample` 3, dias úteis, `recipients.on_call` true (como a v0, que envia ao contato de handoff) |
| `agent_configs.meta_pixel_id` | `conversion_api_connections` | Só se D2 mantiver a CAPI |
| `agent_configs.meta_capi_token` | Não copiado | Token novo na conexão, antigo revogado na F5. Já foi exposto ao navegador na v0 |
| `agent_configs.meta_test_event_code` | Descartado | Recriado na conexão se necessário |
| `agent_configs.calendar_sync_webhook_url`, `calendar_sync_secret` | Descartado | Mecanismo n8n. Segredo não é copiado |
| `agent_configs.whatsapp_connected`, `whatsapp_instance_name`, `whatsapp_number`, `onboarding_status` | Descartado | Fluxo QR fora de uso (AGC-13) |
| `whatsapp_instances` | Registro `channel_accounts` | Token novo de System User; cópia cifrada só como fallback ([Mapeamento de dados](../05-migracao/mapeamento-de-dados.md#whatsapp_instances)) |
| `message_templates` | Registro `message_templates` | Importados pela sincronização com a Meta, não copiados linha a linha. Vínculos por finalidade casados por nome |
| `pipelines`, `pipeline_stages` | Registro `funnels`, `funnel_stages` + `crm.intake_funnel_id` | Cada etapa recebe um estado canônico na importação; sem correspondência clara: revisão manual. Etapas sem uso podem ser fundidas |
| `ads_config.target_cost_per_result`, `alert_cost_per_result`, `max_daily_spend` | `marketing.budget.target_cpa_minor`, `alert_cpa_minor`, `daily_cap_minor` | Valores convertidos para centavos |
| `ads_config.autopilot_enabled` | Descartado; `marketing.autonomy_level = L0` | Nada executava na v0 |
| Debounce do workflow (Redis + espera) | `agent.policy.inbound_debounce_s` | Valor da clínica |
| Modelo do workflow | `agent.policy.model_profile` | Perfil equivalente do bundle |
| Máximo de horários oferecidos | `scheduling.slots_per_offer` | Valor da clínica |
| `clinics.plan`, `is_courtesy` | Assinatura e `entitlement_overrides` | Não é configuração; ver [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md) |

## Em aberto

Status consolidado em [Pendências](../pendencias.md).

| Tema | Dependência |
|---|---|
| Piso de `agent.persona.ai_disclosure` (DEC-15) | D4 |
| Bases aceitas em `privacy.outbound_start_bases` (JUR-10) | D3 |
| Campos de `marketing.conversions_api.events` e se a seção existe (DEC-13) | D2 |
| `automations.appointment_reminder` antes ou depois do cutover (DEC-17) | D6 |
| Tetos globais de retenção (JUR-12) | [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) |
| Default de `inbound_debounce_s` para tenant novo (VAL-17) | Eval |
| Valores de entitlement por plano (DEC-19) | Decisão comercial (F-COB-02) |
| Se esta decisão de armazenamento vira ADR próprio (VAL-40) | Revisão de arquitetura |
| Defaults marcados "v0" (reengajamento, inatividade, `slots_per_offer`, `confirmation_lead_h`) (VER-44) | Dado do histórico importado e eval |

## Documentos afetados

Este modelo substitui as tabelas `agent_personas`, `agent_policies`, `faq_entries`, `config_versions`, `availability_policies`, `service_professionals`, `automation_rules` e `budget_policies`. Ajustados nesta rodada para apontar para `config_releases` e `EffectiveConfig`:

| Documento | O que mudou |
|---|---|
| [Backend e módulos](backend-e-modulos.md) | Tabelas de `clinic_config`, `policy`, `crm`, `messaging_automation`, `billing`, `integrations`; dependências de `clinic_config` e `policy` |
| [Dados e tenancy](dados-e-tenancy.md) | Convenção de tempo e `version`, tabelas de configuração, escrita de `plans`, policy packs no bundle |
| [Agent runtime](agent-runtime.md) | Camadas do prompt, `inbound_debounce_s`, ciclo de vida |
| [Glossário](../00-visao/glossario.md) | Linhas de Meu Agente, horário do agente, especialista, procedimento, tráfego |
| [ADR 0018](../adr/0018-substituicao-do-n8n.md) | Nota de nomes superados pelo ADR 0020 |
| [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md) | `agent_configs`, `schedules`, `ads_config` apontam para a [importação](#importação-da-v0) |
| [UX e interface](ux-e-interface.md) | Onde se publica cada seção; `crm.intake_funnel_id` |
| [Ambientes e deploy](../04-infra/ambientes-e-deploy.md) | Kill switch fora da tabela de flags |
