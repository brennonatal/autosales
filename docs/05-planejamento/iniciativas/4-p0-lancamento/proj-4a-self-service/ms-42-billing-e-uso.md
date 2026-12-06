---
id: MS-42
kind: milestone
title: Billing e uso
status: planned
project: PROJ-4a
initiative: INI-4
depends_on:
  - MS-40  # cadastro self-service
  - MS-33  # estado do tenant, consumidor de ativação, modo courtesy, roteiro de /setup/* e área admin
  - MS-10  # tabelas plans, plan_entitlements, entitlement_overrides e subscriptions; leitura de entitlements; plano interno
  - MS-24  # cron projections-rebuild e projection_checkpoints (channel_metrics_daily)
  - MS-12  # messages.pricing_category e pricing_billable, gravados por apply_delivery_status()
  - MS-30  # shell do console que recebe as telas novas; item de menu com cadeado e estado "fora do plano"
  - MS-08  # variável enable_asaas e montagem dos segredos
  - MS-04  # emissão de convite, onde entra seats.max
  - MS-32  # telas de equipe e de Resultados, que recebem a parte deste milestone
blocked_by:
  - DEC-19  # nomes, preços e entitlements dos planos; prazo: início do PROJ-4
  - VAL-48  # valor de limit.concurrent_agent_turns no seed de plans, igual em todos os planos (DEC-61)
  - DEC-36  # "conversa não faturada" para o excedente
  - DEC-48  # créditos pré-pagos no desenho de billing
  - DEC-58  # plano dos módulos e limites de voz
  - ACE-36  # reconciliação do Asaas (billing-reconcile)
  - VER-45  # conta Asaas da plataforma
  - VER-56  # API do Asaas validada
  - VER-57  # NFS-e da assinatura pelo Asaas
  - VER-69  # fila de webhooks do Asaas
  - VER-46  # quem paga a Meta e templates que pesam no custo
  - ACE-43  # item h: duas versões de asaas-webhook-token no webhook durante a rotação
  - JUR-18  # prazo contratual entre o encerramento e a eliminação (tenants.erasure_due_at), gravado na transição para closed
  - VER-36  # regra de recompensa das indicações
  - DEC-86  # cupom, caminho até cancelled e cobrança do excedente
  - DEC-87  # modo manual_invoice e simulador de preço
  - VAL-68  # conciliação com a pricing analytics da WABA e moeda em whatsapp_rate_cards
---

# MS-42 Billing e uso

Milestone do projeto [PROJ-4a Self-service](README.md), iniciativa [P0 lançamento](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | v0 (referência) + Novo |
| Features | F-COB-02 a F-COB-06, F-ANL-06, F-OPS-05, F-OPS-01 (uso por clínica), F-EQP-03 (limite de assentos do plano) |
| Requisitos | SYS-ID-04 (ativação por pagamento), SYS-CH-10 (custo), SYS-OPS-02 (pagamentos), NFR-12, NFR-15 (contract tests), PRD 1.2 |

## Objetivo

Quando o MS-42 termina, uma clínica nova escolhe um plano, paga a assinatura pelo Asaas sem falar com a operação e, com o WhatsApp conectado, fica `active`. O backend passa a aplicar os direitos do plano, a medir o consumo contra a franquia e a calcular o custo das mensagens da Meta, e a operação vê recebimentos e inadimplência na área admin.

Vem neste ponto porque o checkout saiu do P0 técnico: a clínica piloto opera com assinatura cortesia, marcada pela operação (DEC-46, 10/11/2026; [escopo, P0 lançamento](../../../../00-visao/escopo-e-fases.md#p0-lançamento-novas-clínicas-roadmap-proj-4--prd-m3-ajustado)). Abrir o cadastro para clínicas novas ([MS-40](ms-40-onboarding-self-service.md)) exige cobrança self-service, e é o pagamento que completa a regra de ativação sem trial (SYS-ID-04, DEC-07).

## Entregas

O milestone completa o módulo `billing` ([backend, módulos](../../../../03-arquitetura/backend-e-modulos.md#módulos); [modelo de dados, billing](../../../../03-arquitetura/modelo-de-dados/billing.md)) sobre o que já existe: as tabelas `plans`, `plan_entitlements`, `entitlement_overrides` e `subscriptions`, com a leitura de entitlements, vêm do [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md); o modo `courtesy`, o estado do tenant e o consumidor que ativa o tenant vêm do [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md) (atribuído na revisão de 24/11/2026).

O tipo é "v0 (referência) + Novo". Vêm da v0, só como referência de capacidade ([funcionalidades da v0](../../../../01-estado-atual/funcionalidades-atuais.md), fonte `glow-hub-frontend`; telas, rotas e schema não são copiados): planos e checkout de assinatura, que na v0 passam pelo Stripe via n8n (F-COB-02), módulos e limites por plano (F-COB-03), cupom (F-COB-05), indicação (F-COB-06), custo estimado de envio de template (F-ANL-06) e pagamentos no admin (F-OPS-05). São novos: a medição de uso com franquia e excedente (F-COB-04, "Novo" no [catálogo](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md#conta-e-cobrança-cob)), o provider Asaas com webhook e reconciliação, o gating aplicado no backend (na v0 o bloqueio era feito no cliente, [frontend, plano e bloqueio](../../../../03-arquitetura/frontend.md#plano-e-bloqueio)), o custo calculado a partir do `pricing` da Meta, a nota fiscal da assinatura e o estado `closed`.

Planos, checkout e assinatura:

- Seed dos planos comerciais em `plans` e `plan_entitlements`, com nomes, preços e o valor de cada entitlement (DEC-19, em aberto; [entitlements por plano](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)). O valor de `limit.concurrent_agent_turns` é o mesmo em todos os planos (DEC-61; valor na VAL-48), e o plano dos módulos e limites de voz sai da DEC-58.
- Plano interno fora da venda (DEC-75, decidida em 25/11/2026): o checkout e a tabela comercial filtram `plans.is_internal = false`, e o plano interno nunca aparece para a clínica ([plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19)).
- Checkout de assinatura self-service pelo Asaas (F-COB-02; DEC-47, [ADR 0022](../../../../adr/0022-asaas-como-provider-de-pagamentos.md); veio do PROJ-3 pela DEC-46, 10/11/2026): assinatura recorrente na conta Asaas da plataforma (VER-45), com o modo `asaas` de `subscriptions.billing_mode`, o cliente em `billing_customers` e o pagamento na página hospedada do Asaas (Pix, boleto ou cartão). Sem trial (DEC-07). Detalhe em [integrações, assinatura da plataforma](../../../../03-arquitetura/integracoes.md#assinatura-da-plataforma-proj-4); API a confirmar na VER-56.
- Modo `manual_invoice` de `billing_mode` ([billing](../../../../03-arquitetura/modelo-de-dados/billing.md)): a assinatura com fatura manual conta como `active` ([`subscription_status`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)) e ativa o tenant pelo mesmo consumidor do MS-33. A marcação segue a da cortesia: na tela Clínica do admin, por `platform_billing` ou `platform_admin` ([RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac)), com `audit_logs` (SYS-OPS-01). Se o modo fica no P0 lançamento, como a fatura manual é paga e registrada e quem leva a assinatura manual a `past_due` e a `cancelled` estão em aberto na DEC-87.
- Etapa `/setup/plan` da ativação (plano e pagamento; F-COB-02 e F-COB-05; [mapa de rotas, ativação](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#ativação)), dentro do roteiro de `/setup/*` do MS-33 (atribuído na revisão de 24/11/2026). É o item "plano" dos passos 8 e 9 do [fluxo 1](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#1-cadastro-self-service-até-a-primeira-conversa-no-simulador).
- Parte P0 lançamento da tela Plano, em `/settings/billing` (F-COB-02, F-COB-03, F-COB-05; [mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)): plano, próxima cobrança e faturas; assinar, trocar de plano, aplicar cupom e atualizar pagamento. A tela é própria, porque o Asaas não tem portal do cliente (ADR 0022); a fatura abre na página hospedada. Só o `owner` ([RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac)). A parte de estado da conta da mesma tela (F-COB-01) já vem do MS-33.
- Cupom aplicado no checkout (F-COB-05), gravado em `subscriptions.promotion_code`. Assinatura com cupom no Asaas a confirmar na VER-56. O que o cupom concede, quem o cria e onde ele é cadastrado estão em aberto na DEC-86 (o [catálogo](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md#conta-e-cobrança-cob) diz só "aplicar cupom no checkout").
- Nota fiscal da assinatura (F-COB-02): NFS-e emitida pela conta da plataforma a cada cobrança paga, visível com as faturas (ADR 0022, item 9; VER-57).
- Troca de plano a partir do plano interno (DEC-75; VAL-65): uma assinatura cortesia no plano interno, caso da clínica piloto, passa a um plano comercial da DEC-19 por troca de plano, sem recriar a assinatura. O tenant demo e a cortesia mantida no plano interno continuam nele ([plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19)). A troca é ação do `owner` na tela Plano (F-COB-02, [catálogo](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md#conta-e-cobrança-cob)). Quando a clínica piloto passa a pagar é acordo comercial com o cliente, fora deste repositório, e não é critério do PROJ-4 ([roadmap](../../../roadmap.md#proj-4-lançamento-público)).

Asaas: adapter, webhook e reconciliação:

- Adapter do Asaas para a assinatura, chamado só no `worker` ([integrações, regras comuns](../../../../03-arquitetura/integracoes.md#regras-comuns); ADR 0022, item 7), com erros mapeados para códigos estáveis ([convenção de erros](../../../../03-arquitetura/backend-e-modulos.md#convenção-de-erros)). O adapter fica no módulo `billing`, o único que o usa ([integrações, assinatura da plataforma](../../../../03-arquitetura/integracoes.md#assinatura-da-plataforma-proj-4); regra do módulo dono em [integrações](../../../../03-arquitetura/integracoes.md)), sem aresta nova no grafo. O contrato do adapter é entrega deste milestone e fica registrado em integrações, como o dos demais adapters (o `PaymentProvider` descrito lá é o do pagamento do paciente, no P1). Por entregar adapter de provider, o milestone entrega as fixtures versionadas de payload (anonimizado) e o teste de contrato do adapter (NFR-15; [PRD 13.2](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#132-qualidade-de-integrações)). Staging e local usam o sandbox do Asaas ([contas de teste](../../../../04-infra/ambientes-e-deploy.md#contas-de-teste-dos-providers)).
- Webhook `POST /webhooks/asaas` no serviço `webhooks` ([entrypoints](../../../../03-arquitetura/backend-e-modulos.md#entrypoints)): autentica pelo token do cabeçalho `asaas-access-token`, em tempo constante, deduplica pelo ID do evento em `provider_event_dedup`, grava e enfileira. O token não protege contra replay: nenhum evento tem efeito antes de o `worker` reconsultar a cobrança na API ([segurança, webhooks isolados](../../../../03-arquitetura/seguranca-e-lgpd.md#webhooks-isolados)).
- Função `SECURITY DEFINER` `resolve_billing_customer`, que resolve o tenant no webhook a partir de `billing_customers` ([operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant); atribuído na revisão de 24/11/2026).
- Estados da assinatura que vêm de cobrança (`incomplete`, `active`, `past_due`, `cancelled`; [`subscription_status`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma); mapeamento exato dos eventos na VER-56) e a tabela `subscription_payments`, com as cobranças reportadas pelo Asaas.
- Evento `subscription.status_changed` gravado a cada mudança de status vinda do Asaas. O mesmo consumidor do MS-33 leva o tenant a `active` (WhatsApp conectado e assinatura `active`) ou, com `past_due`, a `restricted`, por `identity.public.evaluate_tenant_status()` ([composições](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência); decidido em 25/11/2026). Pagamento regularizado devolve o tenant a `active`. A reativação de uma conta suspensa pela operação (MS-33, DEC-80) passa a cair em `restricted` quando a assinatura está `past_due`.
- Transição do tenant para `closed` quando a assinatura vira `cancelled`, com `closed_at` e `erasure_due_at` gravados pelo `identity` (encerramento mais o prazo contratual da JUR-18; [`tenant_status`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma); decidido em 25/11/2026). Como é aqui que nasce o primeiro `closed`, o milestone confere de ponta a ponta a regra da DEC-80 (conta inativa na `api`, `PLAN_INACTIVE`), já entregue no MS-33. O MS-43 lista a mesma gravação: o primeiro dos dois a ser construído implementa a regra no `identity`, e o outro a usa e confere. Como a assinatura chega a `cancelled` está em aberto na DEC-86.
- Reconciliação do Asaas (proposta da revisão de infraestrutura de 12/11/2026, ACE-36; [webhook parado e reconciliação](../../../../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4); números do Asaas na VER-69):
  - Cron `billing-reconcile`, de hora em hora (`20 * * * *`, [Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler)), com uma task para a conta da plataforma na fila `default` ([Cloud Tasks](../../../../04-infra/gcp-topologia.md#cloud-tasks)). Relê as cobranças e assinaturas alteradas desde o início da última execução bem-sucedida em `cron_runs`, com margem, e passa cada mudança pelo mesmo handler do webhook, com o mesmo dedup.
  - Resposta do `webhooks`: não-2xx só quando a autenticação falha. Evento autenticado sem tenant ou objeto resolvido é gravado, responde 2xx e conta em `webhook_unresolved_total`.
  - `active` → `restricted` só depois de o `worker` reconsultar a assinatura no Asaas; se a cobrança aparece paga, aplica o pagamento em vez de restringir.
- Segredos `asaas-api-key` (lido pelo `worker`) e `asaas-webhook-token` (lido pelo `webhooks`): os valores entram aqui, com a variável `enable_asaas` e o mecanismo de montagem do [MS-08](../../1-fundacao/proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md) ([Secret Manager](../../../../04-infra/gcp-topologia.md#secret-manager)). Na rotação do `asaas-webhook-token`, o `webhooks` aceita a versão anterior e a nova, com métrica por versão aceita, até a anterior parar de ser usada (proposta, ainda sem aceite: ACE-43 item h; atribuída a este milestone em 25/11/2026). A métrica por versão aceita é deste milestone ([MS-08](../../1-fundacao/proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md)), que dá o nome dela e acrescenta a linha em observabilidade.md e na [cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade).

Direitos por plano (F-COB-03):

- Gating como recurso comercial, checado no backend (PRD 1.2; [frontend, plano e bloqueio](../../../../03-arquitetura/frontend.md#plano-e-bloqueio)): com os valores por plano do seed, a `api` responde 403 `PLAN_FEATURE_LOCKED` em rota de recurso fora do plano, e o console mostra o estado "Fora do plano" e o cadeado ([padrões de estado](../../../../03-arquitetura/ux-e-interface/padroes-de-estado.md); onde cada chave tranca, em [Navegação](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#navegação)). O mecanismo de leitura é do MS-10; o item de menu com cadeado e o estado "fora do plano" são do [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md) (componente `PlanGate`, no [design system](../../../../03-arquitetura/ux-e-interface/design-system.md)). Aqui eles passam a refletir os planos comerciais da DEC-19.
- Checagem dos tetos de contagem (`seats.max`, `channel_accounts.max`, `locations.max`, `professionals.max`), que entra com este milestone ([plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19)); exceção em `entitlement_overrides`. Inclui o limite de assentos na emissão de convite, a parte "dentro do limite do plano" de F-EQP-03, que o [MS-04](../../1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md) deixou para cá (decidido em 25/11/2026).

Medição de uso (F-COB-04):

- Tabela `usage_records` e registro do consumo por `billing.public`, com os medidores `conversations`, `business_initiated_messages` e `llm_cost_micros` ([`usage_meter`](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)). A reentrega do mesmo evento não gera segunda linha (`UNIQUE (tenant_id, meter, source_event_id)`): o contexto Billing não cobra por reentrega de webhook ([PRD 2](../../../../02-requisitos/system-prd/02-contextos-de-dominio.md)).
- Franquia e excedente: consumo comparado a `quota.conversations_month`; acima dela, cobrança de excedente por conversa (DEC-33, 10/11/2026). Exige a DEC-36 ("conversa não faturada") fechada, e a DEC-48 (créditos pré-pagos no lugar do excedente) decidida antes do desenho: se aceita, ela revê a DEC-33. A unidade do medidor `conversations` sai do critério da DEC-36; se a DEC-48 for rejeitada, como o excedente é cobrado no Asaas (na cobrança recorrente ou à parte) está em aberto na DEC-86.
- Tela Uso, em `/settings/usage`: conversas e mensagens no ciclo contra a franquia ([inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)).
- Uso por clínica na tela Clínicas do admin (F-OPS-01), a partir de `usage_records` ([inventário, admin](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#admin); decidido em 25/11/2026).

Custo de mensagens (F-ANL-06, SYS-CH-10, NFR-12):

- Projeção `channel_metrics_daily`, calculada por mensagem a partir de `messages.pricing_category` e `messages.pricing_billable` e da tabela de preço vigente, `whatsapp_rate_cards` ([projeções](../../../../03-arquitetura/dados-e-tenancy.md#projeções-prd-54); [grão e colunas](../../../../03-arquitetura/modelo-de-dados/analytics-e-projecoes.md#projeções); [`whatsapp_rate_cards`](../../../../03-arquitetura/modelo-de-dados/canais-e-conversas.md#whatsapp_rate_cards-global)). A categoria e a cobrança já são gravadas em `messages` desde o PROJ-1, pelo status de entrega do [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) e do [MS-12](../../2-p0-tecnico/proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md), para que as mensagens do piloto entrem na conta (decidido em 25/11/2026). A projeção entra no cron `projections-rebuild` e em `projection_checkpoints`, entregues no [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md) (revisão de 24/11/2026).
- Tabela `whatsapp_rate_cards` (módulo `channels`, global; preço da Meta por mercado e categoria; escrita só por função `platform_*` auditada, [RLS, tabelas globais](../../../../03-arquitetura/dados-e-tenancy.md#rls)), com os preços vigentes. Entra aqui porque existe só para o custo de mensagem (F-ANL-06) e nenhum outro milestone a entrega. Os preços entram por migração ou seed, pela função `platform_*` auditada; não há tela de admin para eles ([mapa de rotas, admin](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#admin-da-plataforma)). Como a tabela guarda o preço do mercado BR em BRL e em USD durante a migração de moeda das WABAs está em aberto na VAL-68.
- Aba Mensagens de Resultados, em `/insights/messaging`: custo de envio por período e por template, com "Atualizado às", conciliado com a pricing analytics da WABA (como a conciliação é feita está em aberto na VAL-68), e estimativa antes de enviar (F-ANL-06, [catálogo](../../../../02-requisitos/catalogo-de-features/analytics.md); [inventário, Gerir](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#gerir)). Só o `owner` ([RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac)). Quem paga a Meta e quais templates pesam no custo: VER-46.
- Parcela de mensagens do custo por agendamento: métrica `message_cost_per_booking`, calculada sobre `channel_metrics_daily` na task por tenant do `projections-rebuild` ([cálculo](../../../../04-infra/observabilidade.md#custo-por-agendamento-nfr-12); decidido em 25/11/2026). A parcela de LLM vem do MS-24.

Indicação (F-COB-06):

- Tabelas `referral_codes` e `tenant_referrals` ([billing](../../../../03-arquitetura/modelo-de-dados/billing.md)) e a tela Indicações, em `/settings/referrals`: código próprio, indicações e recompensas, copiar e compartilhar o código ([inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)). O indicado não lê a linha da indicação (RLS do indicador).
- Recompensa das indicações, que é do P0 lançamento (F-COB-06, "acompanhar indicações e recompensas", [catálogo](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md#conta-e-cobrança-cob)): quando a indicação passa a `qualified` e a `rewarded`, e o valor de `reward_minor`, seguem a regra da VER-36 (campo `blocked_by`; [verificações](../../../../pendencias/verificacoes.md)).
- Registro da indicação no cadastro: o [MS-40](ms-40-onboarding-self-service.md) entrega o campo de código do `/signup`, enviado no corpo de `POST /api/v1/tenants`. Este milestone valida o código contra `referral_codes` e grava a linha em `tenant_referrals` por `billing.public`, na composição do cadastro. Não há cadastro público antes do fim do PROJ-4, então nenhum código precisa ser guardado antes das tabelas.

Admin da plataforma:

- Pagamentos, em `/admin/billing` (F-OPS-05, SYS-OPS-02; [mapa de rotas, admin](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#admin-da-plataforma)): recebimentos, a partir de `subscription_payments`, inadimplência e simulador de preço. Só `platform_billing` e `platform_admin`; receita e inadimplência não aparecem para o suporte. A conta cortesia (`billing_mode = 'courtesy'`) fica fora das métricas de receita, e o aceite do SYS-OPS-02 é conferido aqui na parte de pagamentos; a parte do painel da plataforma é do [MS-44](../proj-4b-recursos-de-lancamento/ms-44-recursos-da-v0-no-p0-lancamento.md) ([roadmap](../../../roadmap.md#proj-3-console-novo--piloto)). O que o simulador de preço calcula não está em doc dono (o catálogo e o mapa de rotas só o nomeiam): é pergunta em aberto (DEC-87).

Observabilidade e operação ([cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade), linha MS-42; atribuído na revisão de 24/11/2026):

- Métricas do grupo Billing (`usage_recorded_total`, `usage_limit_reached_total`, `conversation_unbilled_total`, `usage_duplicate_detected_total`) e do grupo Pagamentos e termo (`billing_reconcile_drift_total` e `webhook_unresolved_total`, menos a série `provider=autentique`, que é do MS-45), além de `message_cost_per_booking` ([Métricas](../../../../04-infra/observabilidade.md#métricas)). `conversation_unbilled_total` depende do critério da DEC-36.
- Alertas: "Pagamento ou termo sem webhook" (P2, proposta, ACE-36) e a parte de uso de "Duplicidade detectada" (`usage_duplicate_detected_total`), com a policy em `modules/monitoring` e a conferência em staging de que ela recebe a métrica ([Alertas](../../../../04-infra/observabilidade.md#alertas)).
- Runbook R10, webhook de pagamento ou de assinatura eletrônica parado (proposta, extra ao PRD 12.3, ACE-36; [Runbooks](../../../../04-infra/observabilidade.md#runbooks); [escopo, P0 lançamento](../../../../00-visao/escopo-e-fases.md#p0-lançamento-novas-clínicas-roadmap-proj-4--prd-m3-ajustado)).

## Pronto quando

Parte do MS-42 no critério de pronto do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público): "Planos do produto novo [...] cobrados por checkout de assinatura [...] self-service, com cupom e quotas medidas", o excedente por conversa e a ativação por pagamento. Em divergência, vale o roadmap.

- Os planos da DEC-19 estão no seed de `plans` e `plan_entitlements`, e o checkout e a tabela comercial não listam o plano interno (DEC-75).
- Em staging, com o sandbox do Asaas, um dono com a conta em `onboarding` escolhe o plano em `/setup/plan`, paga na página hospedada e, sem ação da operação, a assinatura fica `active`. Com o WhatsApp conectado, o tenant vai a `active`; sem pagamento ou sem WhatsApp, fica em `onboarding` e não envia mensagem real (aceite do SYS-ID-04, parte de ativação por pagamento; DEC-07).
- Se a DEC-87 mantiver o modo `manual_invoice` no P0 lançamento: uma assinatura em `manual_invoice` conta como `active` e, com o WhatsApp conectado, leva o tenant a `active`.
- Um cupom aplicado no checkout fica gravado em `subscriptions.promotion_code` (F-COB-05; "com cupom" no critério do roadmap).
- Em `/settings/billing`, o dono vê o plano, a próxima cobrança e as faturas, troca de plano e atualiza o pagamento; a nota fiscal de uma cobrança paga aparece com a fatura (F-COB-02, VER-57).
- Evento do Asaas com token inválido recebe resposta fora de 2xx e não tem efeito. O mesmo evento entregue duas vezes não cria segunda linha em `subscription_payments` nem repete a mudança de estado. Nenhum evento muda a assinatura sem a reconsulta da cobrança na API.
- Com a assinatura em `past_due`, o tenant só vai a `restricted` depois da reconsulta ao Asaas; a `api` passa a responder `PLAN_INACTIVE` fora de `/settings/billing`, `/account` e sair, e o pagamento regularizado devolve o tenant a `active`. Reativar uma conta suspensa com assinatura `past_due` leva a `restricted`.
- Com a assinatura em `cancelled`, o tenant vai a `closed`, com `closed_at` e `erasure_due_at` preenchidos pelo prazo da JUR-18, e a conta vê só as rotas da conta inativa (DEC-80, conferida de ponta a ponta).
- O ACE-36 está decidido. Se aceito como proposto: com o webhook parado em staging, o `billing-reconcile` aplica a cobrança paga na execução seguinte, a mudança conta em `billing_reconcile_drift_total` e o alerta "Pagamento ou termo sem webhook" dispara; evento autenticado sem tenant resolvido responde 2xx e conta em `webhook_unresolved_total`. O runbook R10 está escrito em `docs/runbooks/`. Se a decisão for outra, estas condições e as entregas correspondentes são revistas por ela.
- O item h do ACE-43 está decidido. Se aceito: na rotação do `asaas-webhook-token`, o `webhooks` aceita a versão anterior e a nova, e a métrica por versão mostra qual foi usada. Se não for aceito, a condição sai, junto com a entrega correspondente.
- O teste de contrato do adapter do Asaas passa no CI com as fixtures versionadas (NFR-15).
- Rota de recurso fora do plano responde 403 `PLAN_FEATURE_LOCKED`, e o console mostra o estado "Fora do plano". Convite acima de `seats.max` é recusado, e o botão mostra "Limite do plano: N"; o mesmo vale para os demais tetos de contagem (F-COB-03).
- Em `/settings/usage`, o dono vê conversas e mensagens do ciclo contra a franquia. A reentrega do mesmo evento não gera segundo registro em `usage_records` (F-COB-04, quotas medidas).
- Com a DEC-36 fechada e a DEC-48 decidida: se o excedente da DEC-33 for mantido, uma clínica que passa de `quota.conversations_month` em staging tem o excedente do ciclo cobrado por conversa; se a DEC-48 for aceita, a condição é revista com ela. `conversation_unbilled_total` é emitida pelo critério decidido.
- Em `/insights/messaging`, o dono vê o custo de envio por período e por template, com "Atualizado às"; o rebuild da projeção gera os mesmos números. O custo de um período de staging confere com a pricing analytics da WABA de teste, e, antes de enviar um template, o dono vê a estimativa de custo (F-ANL-06, SYS-CH-10).
- A métrica `message_cost_per_booking` é gravada por tenant e por dia com agendamento do agente, e dia sem agendamento do agente não grava (NFR-12).
- Em `/settings/referrals`, o dono vê o código, copia e acompanha as indicações; o tenant indicado não lê a linha da indicação (F-COB-06). Um cadastro com código válido grava a indicação em `tenant_referrals`, e a indicação passa a `qualified` e a `rewarded` pela regra da VER-36, com a recompensa visível na tela.
- Em `/admin/billing`, um `platform_billing` vê recebimentos e inadimplência e usa o simulador de preço (F-OPS-05), e uma conta cortesia não entra nas métricas de receita (aceite do SYS-OPS-02, parte de pagamentos); um `platform_support_scoped` recebe 403. A tela Clínicas mostra o uso de cada clínica (F-OPS-01).
- Em staging, a policy do alerta "Duplicidade detectada" recebe `usage_duplicate_detected_total`, e `usage_recorded_total` e `usage_limit_reached_total` aparecem no Cloud Monitoring, com o rótulo `meter`, depois de um ciclo de uso de teste ([cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade)).
- Em staging, uma assinatura cortesia no plano interno passa a um plano comercial da DEC-19 por troca de plano, feita pelo `owner` na tela Plano, sem recriar a assinatura; o tenant demo segue no plano interno (DEC-75, VAL-65).
- As pendências do campo `blocked_by` estão resolvidas (DEC-19, VAL-48, DEC-36, DEC-48, DEC-58, ACE-36, VER-45, VER-56, VER-57, VER-69, VER-46, ACE-43 item h, JUR-18, VER-36, DEC-86, DEC-87, VAL-68), e o que foi decidido está entregue como descrito nos docs donos. Status em [pendências](../../../../pendencias/README.md).

## Fora do escopo

- Trial e estado `trialing`: não existem (DEC-07, 10/11/2026).
- Conexão do número do WhatsApp, a outra metade da ativação: conexão assistida no [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) e Embedded Signup no [MS-41](ms-41-embedded-signup-e-tech-provider.md). Aqui fica só o pagamento.
- Modo `courtesy` e marcação da cortesia, estado do tenant na `api`, consumidor de `subscription.status_changed` e `channel_account.connected`, regra da conta inativa (`PLAN_INACTIVE`, DEC-80), suspender e reativar, parte de estado da conta de `/settings/billing` (F-COB-01) e as demais etapas de `/setup/*`: [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md).
- Tabelas `plans`, `plan_entitlements`, `entitlement_overrides` e `subscriptions`, leitura de entitlements pelo resolvedor e pela camada Limites, e o plano interno: [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md).
- Gravação de `messages.pricing_category` e `messages.pricing_billable`: [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) e [MS-12](../../2-p0-tecnico/proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md). Handler do `projections-rebuild`, `projection_checkpoints` e parcela de LLM do custo por agendamento: [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md).
- Custo de LLM por turno e por conversa, teto diário e limites automáticos (NFR-12): [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md).
- Painel da plataforma (`/admin`, F-OPS-06), com receita, uso e custo agregados e o total do custo por agendamento: [MS-44](../proj-4b-recursos-de-lancamento/ms-44-recursos-da-v0-no-p0-lancamento.md), que também deixa a cortesia fora da receita agregada.
- Cadastro self-service com código de indicação opcional (`/signup`, F-ONB-01): [MS-40](ms-40-onboarding-self-service.md).
- Encerramento do contrato pela operação e eliminação do tenant encerrado depois de `erasure_due_at` (F-PRV-06): [MS-43](ms-43-lgpd-e-seguranca-pre-lancamento.md). Aqui fica só o caminho da assinatura `cancelled` até `closed`.
- Webhook `/webhooks/autentique`, série `provider=autentique` de `webhook_unresolved_total` e releitura dos termos pendentes pelo `billing-reconcile`: [MS-45](../proj-4b-recursos-de-lancamento/ms-45-termo-de-consentimento-do-procedimento.md).
- Medidores de voz em `usage_records`: `tts_characters` no [MS-47](../proj-4b-recursos-de-lancamento/ms-47-nota-de-voz-e-vozes-prontas.md) (proposta, DEC-55); `call_seconds` e `voice_cost_micros` no [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md). Medidores de conteúdo: P3.
- Pagamento do paciente pelo chat, subcontas Asaas, módulo `payments`, `resolve_payment_account`, fan-out do `billing-reconcile` por subconta e IP fixo de saída do `worker` (VER-74): [MS-56](../../5-p1/proj-5b-pagamento-e-financeiro/ms-56-pagamento-do-paciente-pelo-chat.md), no P1.
- Nota fiscal ao paciente em nome da clínica (F-FIN-08): [MS-57](../../5-p1/proj-5b-pagamento-e-financeiro/ms-57-gestao-financeira-e-nota-fiscal.md), no P1. Aqui entra só a NFS-e da assinatura da plataforma.
- Várias unidades como produto (F-CFG-13): [MS-66](../../6-p2/proj-6-otimizacao-e-integracoes/ms-66-multiunidade.md), no P2. Aqui entra só a checagem de `locations.max`.
- Créditos pré-pagos com recarga: em aberto na DEC-48; se aceitos, substituem o excedente da DEC-33.
- Migração efetiva da clínica piloto para um plano comercial: acordo comercial com o cliente, fora deste repositório; aqui entra só a troca de plano.
- Simulador financeiro da v0 (F-ANL-08): saiu do plano (DEC-54). Metas e alertas de indicador (F-ANL-07): [MS-39](../proj-4b-recursos-de-lancamento/ms-39-recursos-da-v0-fora-do-prd.md).
