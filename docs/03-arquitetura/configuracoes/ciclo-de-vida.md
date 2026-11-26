# Ciclo de vida

Parte de [Configurações](../configuracoes.md), que traz princípios, mapa dos arquivos e pendências.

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
| Candidato | Quem publica escolhe as seções do diff que vão agora. O candidato é o release ativo com essas seções trocadas pelas do rascunho; `sections` grava quais foram. As demais seções ficam no rascunho, sem depender do eval desta. Roda a validação completa ([Validação](validacao-segredos-e-auditoria.md#validação)) | Sistema, ao pedir "revisar para publicar" |
| Sandbox | O sandbox (F-IAG-09) conversa com o candidato ou com o rascunho, sem envio nem reserva real ([Agent runtime](../agent-runtime.md#sandbox)). A tela mostra as tools que seriam chamadas. A simulação de automação (F-AUT-06) mostra quem receberia o quê, pelo caso de uso de leitura `simulate()` do `messaging_automation` (`POST /v1/automations/simulations`, [composições](../backend-e-modulos.md#regras-de-dependência); decidido em 25/11/2026) | Quem edita |
| Eval | Só quando a tabela de gates exige. Suíte do tenant e suíte de segurança global contra o candidato, comparadas ao release ativo ([Agent runtime](../agent-runtime.md#evals-e-promotion-gates)). Tolerância zero em ação não autorizada, vazamento entre tenants e afirmação falsa de reserva | Sistema (task no `worker`) |
| Publicação | Exige `candidate.parent_release_id = config_deployments.active_release_id`. Se outro release foi publicado no meio, recusa com 409 e oferece rebase (abaixo). Diff por seção contra o ativo, resumo da mudança obrigatório, step-up de MFA quando o gate pede ([Segurança](../seguranca-e-lgpd.md#mfa)). `config_deployments.active_release_id` muda numa transação com `audit_logs`, `config_deployment_log`, a projeção `tenants.timezone` e NOTIFY | `owner`; operação com `support_grants` |
| Canary | Fração das conversas **novas** usa o candidato (sorteio fixo por `conversation_id`; a conversa grava `pinned_release_id`). Promover ou abortar. Até a DEC-16 fixar o limiar, promover ou abortar é decisão manual da operação, com as métricas do candidato e do ativo lado a lado (decidido em 25/11/2026). Promover segue a mesma regra de base e o mesmo step-up da publicação. A clínica vê o canary em curso, só leitura | Operação |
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
| `platform_bundle` (Git) | CI | Suíte de todos os tenants | Não | Merge com revisão. Canary do deploy, por request e de todos os tenants juntos, não por tenant ([traffic split](../../04-infra/ambientes-e-deploy.md#deploy-por-revisão-e-traffic-split); proposta da revisão de infraestrutura de 12/11/2026, ACE-38) | Engenharia |

Um candidato com seções de mais de uma linha segue o gate mais forte entre elas.

Exceção do seed: em local e staging, o job `seed` grava o release v1 do tenant demo já publicado, sem os gates ([Seeds](../../04-infra/ambientes-e-deploy.md#seeds); decidido em 25/11/2026). Em produção não há exceção.

`agent.voice` (proposta) segue a linha de `agent.*`. O sandbox é obrigatório na primeira publicação com voz.

Redução de teto de verba não espera release (PRD 9.4): é controle operacional (`budget_cap_reductions`, módulo `marketing`), vale na hora e o `BudgetGuard` aplica o menor entre o release e a redução vigente. A redução fica registrada até um release publicar teto igual ou menor. Aumento só por release.

Jobs agendados (`scheduled_jobs`) leem o release ativo (ou o pin de canary válido) **na hora de executar**, não na hora de agendar. Cada passo de automação tem `id` estável; se o passo sumiu ou a automação foi desligada, o job é cancelado com motivo.

Lição da v0 que este ciclo resolve: correção salva e não publicada ficou duas semanas sem efeito, e a clínica não sabia ([Operação e lições](../../01-estado-atual/operacao-e-licoes.md), L1). Por isso o console mostra sempre o release ativo, a data e o autor, e um aviso enquanto houver rascunho não publicado.

## Quem edita

Cada seção declara `x-edit-roles` no schema. O `PATCH` do rascunho recusa com 403 a seção que o papel não edita. Alinhado ao [RBAC](../seguranca-e-lgpd.md#rbac) e à [visibilidade por papel](../ux-e-interface/arquitetura-de-informacao.md#visibilidade-por-papel).

| Seção | Edita rascunho | Publica | Tela |
|---|---|---|---|
| `agent.persona`, `agent.policy` (exceto `model_profile`), `knowledge`, `handoff`, `automations` | `owner`, `staff` | `owner` | Agente |
| `agent.policy.model_profile` | Só operação | Operação | Admin |
| `agent.voice` (proposta, [ADR 0026](../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) | `owner`, `staff` | `owner` | Agente › Voz |
| `professionals`, `services`, `scheduling` | `owner`, `staff` | `owner` | Configurações (catálogo do RBAC) |
| `clinic`, `locations`, `channels`, `crm` | `owner` | `owner` | Configurações |
| `privacy` (inclui `retention.*`, só para menos) | `owner` | `owner` | Configurações › Privacidade |
| `marketing` | `owner` | `owner` | Marketing › Guardrails |
| `consent_terms[]` (PROJ-4) | `owner` (proposta, DEC-53) | `owner` (proposta, DEC-53) | Configurações › Serviços |
| `document_templates[]` (PROJ-4) | `owner` (proposta, DEC-53) | `owner` (proposta, DEC-53) | Configurações › Modelos de documento |
| `payments` (P1) | `owner` (proposta, DEC-53) | `owner` (proposta, DEC-53) | Configurações › Pagamentos |

Nas três últimas linhas, `staff` só lê: o texto do termo e dos modelos tem efeito jurídico e `payments` é dado financeiro (DEC-53).

Todas as seções alimentam o mesmo rascunho. A publicação acontece numa tela só, a de revisão do rascunho (diff por seção), aberta a partir de qualquer tela que editou.

| Controle operacional | Quem altera |
|---|---|
| Exceções de agenda (feriado, fechamento) | `owner`, `staff` |
| Kill switch do agente por canal e do tenant | `owner`, operação |
| Pausa de automações e bloqueio de outbound do tenant (`automations`, `all_outbound`) | `owner`, operação ([RBAC](../seguranca-e-lgpd.md#rbac)) |
| Notificações, plantão, destinatários de aviso | `owner` |
| Redução de teto de verba | `owner`, operação |
| Ligações por número (`channel_accounts.calling_status`) e kill switches `voice` e `calls` (proposta) | `owner` com step-up, operação |
| Criar clone da própria voz e revogar consentimento (proposta) | Criar: só o próprio locutor. Revogar: o locutor ou o `owner` |

## `policy_version` em cada decisão

A versão gravada é a tupla `(config_release_id, platform_bundle_version)`, mais `effective_hash`. Na interface aparece como `R-12 · plataforma 2026.11.3`.

| Onde | O que grava |
|---|---|
| `agent_turns` | Tupla, `effective_hash`, perfil de modelo, `canary` (bool) |
| `tool_calls` e decisão do `PolicyDecisionService` | A regra que autorizou ou negou; o `config_release_id` é o do turno |
| Mensagem de saída (agente, automação, equipe) | `config_release_id` usado na checagem de elegibilidade |
| `VerifiedSlot` e `appointment_intents` | `config_release_id` (PRD 8.1: slot carrega a versão da configuração) |
| Execução de `scheduled_jobs` | `config_release_id` no momento do envio |
| Aprovação de campanha (P1) | `config_release_id` da política de verba vigente |
| Mutação de consentimento (`consent_records`) | `config_release_id` vigente na gravação (decidido em 25/11/2026) |
| Sugestão de resposta (copilot) | Igual a `agent_turns` |

A policy version do NFR-07 é esta, gravada no registro mutado. `audit_logs` não tem coluna de versão e chega ao registro por `resource_type` e `resource_id` (decidido em 25/11/2026).

Com a tupla, um turno é reconstruível: o release dá o documento, o bundle dá template, policy pack e tetos.
