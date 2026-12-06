---
id: MS-45
kind: milestone
title: Termo de consentimento do procedimento
status: planned
project: PROJ-4b
initiative: INI-4
depends_on:
  - MS-22
  - MS-43  # job de eliminação do tenant encerrado, que recebe a exceção de procedure_consents
  - MS-06  # scheduled_jobs e sweep do consent_term_check (ACE-26); o kind entra no CHECK de job_kind aqui (decidido em 25/11/2026)
  - MS-21  # evento appointment.booked, cancelamento e remarcação do agendamento; scheduling.public
  - MS-13  # registro de tools e PolicyDecisionService, que recebem a tool do termo
  - MS-11  # envio do link pelo WhatsApp, com a elegibilidade de envio
  - MS-32  # telas Hoje, Serviços e Agendamento, que recebem a parte deste milestone
  - MS-14  # work_items e crm.public; o kind consent_term_pending entra no CHECK aqui
  - MS-10  # release publicado (consent_terms[]) e leitura de entitlements (module.consent_terms)
  - MS-08  # montagem dos segredos do Autentique (redundante: o MS-11 já espera o MS-08)
soft_depends_on:
  - MS-42  # só a releitura dos termos pendentes pelo billing-reconcile (ACE-36)
  - MS-46  # só o renderizador de PDF, o pool de processos e o bucket documents, criados lá (VAL-43 respondida lá)
blocked_by:
  - DEC-53  # quem edita e publica consent_terms[]
  - ACE-25  # tool do agente para o termo
  - ACE-26  # fila de termo não assinado
  - ACE-36  # reconciliação de termos no Autentique
  - JUR-22  # base legal e retenção do termo
  - VER-58  # API do Autentique e conta de teste de staging e local
  - VAL-43  # renderizador de PDF
  - VER-69  # pausa de webhook e pendentes no Autentique
  - ACE-43  # item h: duas versões de autentique-webhook-secret no webhook durante a rotação
  - ACE-33  # item 9: render de PDF no pool de processos, fora do event loop
  - DEC-91  # envio com a janela fechada ou bloqueado pela elegibilidade
  - DEC-92  # caminho do override para o tenant de staging receber module.consent_terms
---

# MS-45 Termo de consentimento do procedimento

Milestone do projeto [PROJ-4b Recursos de lançamento](README.md), iniciativa [P0 lançamento](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Novo |
| Features | F-PRV-07 |
| Requisitos | SYS-REL-04, NFR-15 (contract tests) |

## Objetivo

Quando o MS-45 termina, a clínica escreve o termo de consentimento de cada serviço, o paciente que agenda um serviço com termo recebe pelo WhatsApp o link para assiná-lo no Autentique, e a equipe vê o estado no agendamento, baixa o PDF assinado e é avisada na véspera se o termo não foi assinado. O termo entra até o lançamento público (DEC-37, 10/11/2026; [escopo, P0 lançamento](../../../../00-visao/escopo-e-fases.md#p0-lançamento-novas-clínicas-roadmap-proj-4--prd-m3-ajustado)), com assinatura por provider e trilha de auditoria de terceiro (DEC-51, [ADR 0023](../../../../adr/0023-autentique-para-termo-de-consentimento.md)). Vem depois do P0 técnico e do Piloto porque usa a agenda, o canal, o agente, a configuração publicada e a fila de trabalho já prontos, e só liga depois do parecer da [JUR-22](../../../../pendencias/juridico.md).

## Entregas

A capacidade é nova: a v0 não tem termo de consentimento ([catálogo, F-PRV-07](../../../../02-requisitos/catalogo-de-features/privacidade-e-compliance.md#privacidade-e-compliance-prv), coluna v0 "Novo"). O desenho está na [ADR 0023](../../../../adr/0023-autentique-para-termo-de-consentimento.md) e em [integrações, Autentique](../../../../03-arquitetura/integracoes.md#autentique-proj-4); o requisito é o SYS-REL-04 ([PRD 3.8](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#38-relacionamento)).

Configuração:

- Seção `consent_terms[]` (`key`, `title`, `body`) e campo `services[].consent_term` no release de configuração, com o texto do termo por serviço ([catálogo de configurações, serviços](../../../../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md#serviços-e-preços-informativos-services); ADR 0023, item 3). Só o texto publicado tem efeito.
- Entitlement `module.consent_terms`: `consent_terms[]` exige o entitlement e a JUR-22 fechada ([catálogo de configurações, serviços](../../../../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md#serviços-e-preços-informativos-services); [entitlements por plano](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)). A checagem contra o plano é da camada Limites da [validação](../../../../03-arquitetura/configuracoes/validacao-segredos-e-auditoria.md#validação), e a leitura de entitlements é do [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md). A chave tem modo `gate` ([modos de combinação](../../../../03-arquitetura/configuracoes/escopos-e-precedencia.md#modos-de-combinação)): sem o entitlement a seção fica inerte, e a validação recusa publicar com ela ligada. A feature não liga antes da JUR-22 (aceite do SYS-REL-04): o módulo vale `false` no plano interno, e o código novo fica atrás de feature flag ([feature flags](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#feature-flags)) até o parecer. No plano interno o módulo fica desligado; a exceção por tenant é `entitlement_overrides` ([plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19)). Qual milestone entrega o caminho de escrita do override está em aberto na DEC-92.
- Quem edita e quem publica `consent_terms[]`: `x-edit-roles` da seção conforme a [DEC-53](../../../../pendencias/decisoes.md) (proposta: só o `owner` edita e publica; `staff` e `read_only` leem; [quem edita](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md#quem-edita), [RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac)).
- Ação `send_consent_term` em `agent.policy.enabled_actions`, que exige `module.consent_terms` ([policy do agente](../../../../03-arquitetura/configuracoes/catalogo-agente.md#policy-do-agente-agentpolicy); proposta, ACE-25).

Dados e armazenamento:

- Tabela [`procedure_consents`](../../../../03-arquitetura/modelo-de-dados/privacidade.md#procedure_consents), do módulo `policy` (ADR 0023, item 8), com RLS por tenant, os estados `pending`, `sent`, `signed`, `refused`, `cancelled` e `failed`, o hash do texto enviado (`term_sha256`) e o release de origem (`release_id`), `UNIQUE (tenant_id, appointment_id, term_key)` para a idempotência do envio e `UNIQUE (provider, provider_document_id)`. Dado de classe SAÚDE. As colunas de retenção fecham com a JUR-22.
- Bucket `autosales-{env}-documents`, em staging e prod, para o PDF assinado (`procedure_consents.signed_object_path`), com exclusão conforme a retenção da JUR-22 ([Cloud Storage](../../../../04-infra/gcp-topologia.md#cloud-storage)). O bucket é do PROJ-4 ("criar no PROJ-4") e é compartilhado com os documentos do paciente do [MS-46](ms-46-documentos-do-paciente.md), que também o lista nas Entregas. O bucket é criado no MS-46 (campo `soft_depends_on`); aqui ele é usado e conferido. Papéis: `storage.objectAdmin` para o `sa-worker` e `storage.objectViewer` para o `sa-api`, que assina a URL de download ([service accounts](../../../../04-infra/gcp-topologia.md#service-accounts)).
- Renderizador de PDF (HTML para PDF) de `autosales.core`, rodando no `worker`, usado aqui para gerar o PDF do texto publicado. É compartilhado com o MS-46 ([ADR 0024](../../../../adr/0024-documentos-do-paciente-e-prontuario.md), item 5; [módulos](../../../../03-arquitetura/backend-e-modulos.md#módulos)). Biblioteca, fontes, tempo e memória por documento na [VAL-43](../../../../pendencias/validacoes.md). O render roda fora do event loop, no pool de processos do `core`, com no máximo 1 processo por instância (proposta, ACE-33 item 9; [Cloud Run, serviços](../../../../04-infra/gcp-topologia.md#cloud-run-serviços)). O renderizador e o pool são construídos no MS-46, que responde a VAL-43; aqui são reaproveitados.

Integração com o Autentique:

- Adapter `SignatureProvider` no módulo `integrations`, com `create_document` (devolve o link de assinatura), `get_document`, `cancel_document` e `download_signed`, chamado só pelo `worker`. Conta da plataforma, sem credencial por tenant. A idempotência de `create_document` usa chave derivada de `procedure_consents.id`, se a API aceitar; se não aceitar, o ID interno vai como referência externa e o adapter procura o documento por ela antes de criar outro ([integrações, Autentique](../../../../03-arquitetura/integracoes.md#autentique-proj-4)). Os detalhes da API dependem da [VER-58](../../../../pendencias/verificacoes.md).
- Fixtures versionadas das respostas da API e dos eventos de webhook do Autentique e teste de contrato do `SignatureProvider`, só com dado sintético ou anonimizado, rodando no check de `pytest` do [MS-03](../../1-fundacao/proj-0-foundation/ms-03-ci-cd.md) (NFR-15; [regras comuns](../../../../03-arquitetura/integracoes.md#regras-comuns), [PRD 13.2](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#132-qualidade-de-integrações), [cobertura do PRD](../../../README.md#cobertura-do-prd)).
- Valores de `autentique-api-token` (lido pelo `worker`) e `autentique-webhook-secret` (lido pelo `webhooks`) no Secret Manager, com o acesso de cada service account ([Secret Manager](../../../../04-infra/gcp-topologia.md#secret-manager), [service accounts](../../../../04-infra/gcp-topologia.md#service-accounts)). O mecanismo de montagem é do [MS-08](../../1-fundacao/proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md); o valor entra aqui.
- Rotação do `autentique-webhook-secret`: o `webhooks` monta a versão anterior e a nova e aceita as duas, com métrica por versão aceita, até a anterior parar de ser usada ([Secret Manager](../../../../04-infra/gcp-topologia.md#secret-manager); proposta, ainda sem aceite: ACE-43 item h; atribuída a este milestone em 25/11/2026).

Fluxo do termo:

- Envio. O evento `appointment.booked` de serviço com `services[].consent_term` cria a task `consent-term-send` no `worker`, que grava `procedure_consents` (`pending`), gera o PDF do texto publicado, cria o documento no Autentique e envia o link de assinatura ao paciente pelo WhatsApp, com a elegibilidade de todo envio (SYS-CH-04). O signatário é identificado por nome e telefone; não há CPF no nosso banco (JUR-05; se o Autentique exigir, a coleta é na tela dele, VER-58). A task compõe `scheduling`, `clinic_config`, `policy`, `integrations` e `channels` no entrypoint; o grafo síncrono entre módulos não muda (ADR 0023, itens 4, 7 e 8). O agendamento não espera o termo: a reserva segue o fluxo normal com o termo pendente (ADR 0023, item 6).
- Envio com a janela de 24 h fechada ou bloqueado pela elegibilidade: a definir. Os docs donos não têm finalidade do termo em `channels.template_bindings` ([canais e templates](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#canais-e-templates-channels); fora da janela só sai template, [janela de 24h](../../../../03-arquitetura/integracoes.md#janela-de-24h)) nem dizem que transição leva o termo a `failed` ou como a equipe é avisada. A pendência é a DEC-91; este milestone não define a regra.
- Webhook. Rota `POST /webhooks/autentique` no serviço `webhooks` ([entrypoints](../../../../03-arquitetura/backend-e-modulos.md#entrypoints)): autentica o evento conforme a VER-58, deduplica em [`provider_event_dedup`](../../../../03-arquitetura/modelo-de-dados/canais-e-conversas.md#provider_event_dedup) (`provider = autentique`) e enfileira a task `consent-term-sync`. O kind entra na lista de kinds do ingress ([Cloud Tasks](../../../../04-infra/gcp-topologia.md#cloud-tasks)).
- Resolução do tenant no webhook por `provider_document_id` em `procedure_consents`, com a função `SECURITY DEFINER` de resolução, definida depois que a VER-58 confirmar o formato do evento ([integrações, Autentique](../../../../03-arquitetura/integracoes.md#autentique-proj-4), [operações cross-tenant](../../../../03-arquitetura/dados-e-tenancy.md#operações-cross-tenant)).
- Sincronização. A task `consent-term-sync` reconsulta o documento na API antes de mudar o estado para `signed` ou `refused`, baixa o PDF assinado com a trilha de auditoria e o guarda no bucket `documents`. `signed` só é gravado pelo `worker` depois da reconsulta (SYS-REL-04).
- Remarcação e cancelamento. A remarcação mantém a linha e o termo. O cancelamento do agendamento leva o termo `pending` ou `sent` a `cancelled` e cancela o documento no Autentique (ADR 0023, item 4; [`procedure_consents`](../../../../03-arquitetura/modelo-de-dados/privacidade.md#procedure_consents)).
- Resposta do `webhooks` e reconciliação (proposta, ACE-36): só a falha de autenticação responde fora de 2xx; o evento autenticado cujo tenant ou documento não foi resolvido é gravado, responde 2xx e conta em `webhook_unresolved_total`. A parte de termos do `billing-reconcile` lista os documentos de `procedure_consents` ainda pendentes no Autentique e aplica o mesmo handler do webhook, com o mesmo dedup; a mudança achada sem evento recebido conta em `billing_reconcile_drift_total`, métrica do MS-42 ([Métricas](../../../../04-infra/observabilidade.md#métricas)) ([webhook parado e reconciliação](../../../../03-arquitetura/integracoes.md#webhook-parado-e-reconciliação-proj-4)). O cron é do [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md); por isso só essa releitura espera o MS-42 (`soft_depends_on`). Se o Autentique pausa ou descarta webhooks depois de falhas e como listar os pendentes: [VER-69](../../../../pendencias/verificacoes.md).

Agente:

- Tool `get_consent_term_status(appointment_id)`, do módulo `policy`, atrás da ação `send_consent_term`: lê o estado do termo do agendamento do contato da conversa e, se pendente, enfileira pelo `worker` o reenvio do link. Nunca marca o termo como assinado; print ou foto do termo na conversa não vale como assinatura ([tools tipadas](../../../../03-arquitetura/agent-runtime.md#tools-tipadas), [PRD 6](../../../../02-requisitos/system-prd/06-apis-e-tools.md); ADR 0023, item 5; proposta, ACE-25). O registro de tools e o `PolicyDecisionService` são do [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md), que deixou esta tool para cá.

Aviso à equipe na véspera ([ADR 0023](../../../../adr/0023-autentique-para-termo-de-consentimento.md), item 6; nomes em proposta, ACE-26):

- `job_kind` `consent_term_check`, job do módulo `messaging_automation` ([módulos](../../../../03-arquitetura/backend-e-modulos.md#módulos)): o valor entra aqui no CHECK de `job_kind` de [`scheduled_jobs`](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs) (mecanismo e sweep do [MS-06](../../1-fundacao/proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md); decidido em 25/11/2026). O job tem `dedup_key` `{kind}:{appointment_id}`, vence na véspera do agendamento e é varrido pelo cron `scheduled-jobs-sweep` ([Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler)). A remarcação cancela o job e cria outro. O job é criado por `messaging_automation.public.schedule()` na reação a `appointment.booked`, a mesma que dispara o `consent-term-send` (ADR 0023, item 4), pelo padrão das [composições no entrypoint](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência), e a véspera é contada no fuso da clínica ou da unidade ([PRD 5](../../../../02-requisitos/system-prd/05-dados-e-contratos.md)). A hora da véspera e o caso do agendamento para o mesmo dia completam a proposta da ACE-26.
- Handler do job, composto no entrypoint do `worker`: `scheduling.public` relê o agendamento (ainda ativo), `policy.public` lê o estado em `procedure_consents` e, se o termo não está assinado, `crm.public` abre o item `consent_term_pending` ([composições no entrypoint](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)).
- `work_item_kind` `consent_term_pending`, com `dedup_key` `consent_term_pending:{appointment_id}`: o valor entra aqui no CHECK de `kind` de [`work_items`](../../../../03-arquitetura/modelo-de-dados/crm.md#work_items) ([enum](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#crm)). A tabela e os casos de uso que abrem e fecham item são do [MS-14](../../2-p0-tecnico/proj-1-core-e-agente/ms-14-crm-base.md); a tela Hoje com os tipos do P0 técnico é do [MS-32](../../2-p0-tecnico/proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md), e o tipo novo na tela entra aqui (em Telas).

Telas (a parte P0 lançamento de telas que já existem desde o MS-32; a partir do Piloto, o milestone entrega o comportamento e a própria tela, [convenções](../../../README.md#convenções)):

- `/settings/services` (Serviços): texto do termo de consentimento e termo por serviço, editados no rascunho e valendo na próxima publicação ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [onde cada configuração é editada](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#onde-cada-configuração-é-editada)).
- `/calendar/[appointmentId]` (Agendamento): estado do termo e acesso ao PDF assinado ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica); [catálogo, F-PRV-07](../../../../02-requisitos/catalogo-de-features/privacidade-e-compliance.md#privacidade-e-compliance-prv)). O download usa URL assinada gerada pela `api`. O termo ainda não está na linha Agendamento do [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar), e a tabela de [RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac) não tem linha para ver o estado do termo e baixar o PDF assinado (dado SAÚDE): os papéis ficam a definir, junto da DEC-53 (acréscimo de 25/11/2026).
- `/today` (Hoje): o tipo `consent_term_pending` na fila de trabalho, abrindo o agendamento. O milestone acrescenta o tipo à linha Hoje do [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar), com o rótulo; a posição segue a regra geral da fila (urgência do tipo, depois idade).

Observabilidade:

- Série `provider=autentique` de `webhook_unresolved_total`, emitida pelo handler de `/webhooks/autentique` (grupo Pagamentos e termo de [Métricas](../../../../04-infra/observabilidade.md#métricas); proposta, ACE-36). É a parte deste milestone na [cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade) (atribuído na revisão de 24/11/2026). O alerta "Pagamento ou termo sem webhook", que lê a série, e o runbook R10 são do MS-42 ([Alertas](../../../../04-infra/observabilidade.md#alertas), [Runbooks](../../../../04-infra/observabilidade.md#runbooks)). Com o MS-42 pronto, este milestone confere em staging que a policy recebe a série. Se o item h do ACE-43 for aceito, também é deste milestone a métrica por versão aceita de `autentique-webhook-secret` ([Secret Manager](../../../../04-infra/gcp-topologia.md#secret-manager)); o milestone dá o nome dela e acrescenta a linha em observabilidade.md e na cobertura.

Jurídico:

- Parecer da [JUR-22](../../../../pendencias/juridico.md) aplicado: base legal, classe de dado, retenção do termo e do PDF assinado, Autentique como suboperador (DPA) e validade da assinatura eletrônica escolhida ([LGPD na arquitetura](../../../../03-arquitetura/seguranca-e-lgpd.md#lgpd-prd-102)). A retenção definida entra nas colunas de `procedure_consents` e na regra de exclusão do bucket.
- Exceção no job de eliminação do tenant encerrado do [MS-43](../proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md): `procedure_consents` e o PDF assinado no bucket `documents` ficam fora da eliminação até a JUR-22 fixar a guarda ([retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção), linha "Tenant encerrado"). A tabela entra na lista de exceção do job neste milestone, que é quando ela nasce.

## Pronto quando

Detalha a parte deste milestone no critério de pronto do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público) ("Termo de consentimento (F-PRV-07, MS-45) assinado no Autentique (DEC-51), com JUR-22 fechado (DEC-37)"), que prevalece em divergência. As demonstrações em staging pedem uma conta de teste do Autentique que as [contas de teste dos providers](../../../../04-infra/ambientes-e-deploy.md#contas-de-teste-dos-providers) ainda não listam (VER-58).

- A JUR-22 está fechada e a feature só liga depois dela (aceite do SYS-REL-04).
- Em staging, num tenant com `module.consent_terms` ligado por `entitlement_overrides` ou por plano da DEC-19 (no [plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19) o módulo fica desligado), o dono escreve o texto de um termo em `/settings/services`, liga o termo a um serviço e publica.
- Num tenant sem `module.consent_terms`, `consent_terms[]` não tem efeito: nenhum termo é enviado (exigência do [catálogo de configurações](../../../../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md#serviços-e-preços-informativos-services)). Com a seção ligada, a validação recusa publicar (modo `gate`).
- Um usuário com papel fora do `x-edit-roles` da seção (DEC-53) recebe 403 no `PATCH` do rascunho de `consent_terms[]` ([quem edita](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md#quem-edita)).
- Um agendamento de serviço com termo, reservado pelo agente ou pelo console com a janela de 24 h do contato aberta, gera uma linha em `procedure_consents` e um documento no Autentique, e o paciente recebe o link de assinatura pelo WhatsApp. A task `consent-term-send` repetida não cria segundo documento nem segunda linha. O caso da janela fechada e do envio bloqueado pela elegibilidade ainda não tem regra em doc dono (DEC-91) e não é conferido aqui até ela existir.
- Publicar um texto novo do termo não muda o documento já enviado: a linha mantém o `term_sha256` e o `release_id` do envio (ADR 0023, item 3).
- Depois que o paciente assina no Autentique, o agendamento mostra o termo como assinado em `/calendar/[appointmentId]`, a equipe baixa o PDF assinado com a trilha de auditoria e o arquivo está no bucket `documents`. O estado `signed` só aparece depois de o `worker` reconsultar o documento na API: um evento de webhook que a API não confirma não muda o estado (aceite do SYS-REL-04).
- Quando o paciente recusa no Autentique, o agendamento mostra o termo como recusado (`refused`), depois da reconsulta do `worker`.
- Um evento do Autentique muda só o termo do tenant dono do documento, e um usuário de outro tenant não vê o termo (RLS em `procedure_consents`).
- O mesmo evento de webhook entregue duas vezes tem efeito uma vez só. Um evento com autenticação inválida é recusado.
- Um print ou foto do termo enviado na conversa não muda o estado (aceite do SYS-REL-04).
- Cancelar o agendamento com termo pendente leva o termo a `cancelled` e cancela o documento no Autentique (aceite do SYS-REL-04). Remarcar mantém o termo.
- O termo pendente não bloqueia a agenda: o agendamento segue o fluxo normal com o termo ainda não assinado (ADR 0023, item 6).
- Na conversa, o agente informa o estado do termo e, com o termo pendente, o link é reenviado ao paciente. Nenhuma chamada do agente leva o termo a `signed`. Com `send_consent_term` fora de `enabled_actions`, a tool não é oferecida (proposta, ACE-25).
- Na véspera de um agendamento com termo não assinado, o item `consent_term_pending` aparece na fila de trabalho da equipe, em `/today`, um só por agendamento, e abre o agendamento. Com o termo assinado, o job não abre item. A remarcação move o aviso para a véspera da nova data (ADR 0023, item 6; nomes em proposta, ACE-26).
- Um evento autenticado do Autentique cujo documento não é resolvido responde 2xx e aparece na série `provider=autentique` de `webhook_unresolved_total`. Com o MS-42 pronto, a policy do alerta "Pagamento ou termo sem webhook" recebe a série em staging, e um termo assinado cujo webhook não chegou passa a `signed` na rodada seguinte do `billing-reconcile`, com a mudança contada em `billing_reconcile_drift_total` (proposta, ACE-36).
- Com duas versões de `autentique-webhook-secret` montadas, o `webhooks` aceita evento autenticado por qualquer uma das duas e a métrica mostra a versão aceita (proposta, ACE-43 item h).
- O teste de contrato do `SignatureProvider` passa no CI sobre as fixtures versionadas (NFR-15).
- Nenhuma tabela guarda CPF do signatário (JUR-05; ADR 0023, item 7).
- Em staging, um tenant de teste com termo assinado e `erasure_due_at` vencido é eliminado pelo job do MS-43, e as linhas de `procedure_consents` e os PDFs assinados dele no bucket `documents` ficam intactos ([retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção)).
- As pendências do campo `blocked_by` estão resolvidas (DEC-53, ACE-25, ACE-26, ACE-36, JUR-22, VER-58, VAL-43, VER-69, ACE-43 item h, ACE-33 item 9, DEC-91, DEC-92) e o que foi decidido está entregue como descrito nos docs de arquitetura. Status em [pendências](../../../../pendencias/README.md).

## Fora do escopo

- Bloqueio automático da agenda ou do atendimento por termo pendente: não entra; fica para quando uma clínica pedir (ADR 0023, item 6).
- Contrato da plataforma com a clínica e termos e privacidade para clientes novos (JUR-14, JUR-18): fora da ADR 0023 (item 2); os termos de clientes novos são do [MS-43](../proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md).
- Consentimento por finalidade (`consent_records`) e pedido do titular pelo console: [MS-43](../proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md). O job de eliminação do tenant encerrado também é do MS-43; daqui sai só a exceção de `procedure_consents` (Entregas).
- Documento de pós-procedimento, módulo `records` e documentos do paciente no contato e no agendamento (F-DOC-01 a F-DOC-04): [MS-46](ms-46-documentos-do-paciente.md). Evolução clínica: P1.
- Cron `billing-reconcile`, alerta "Pagamento ou termo sem webhook", runbook R10 e as demais métricas do grupo Pagamentos e termo: [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md).
- Em que plano entra `module.consent_terms` e o custo por documento no preço dos planos: DEC-19, com o seed dos planos no [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md). No plano interno o módulo fica desligado ([plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19)); a prova em staging usa `entitlement_overrides`, pelo caminho que a DEC-92 fixar.
- Conta do Autentique por clínica, com credencial por tenant: alternativa descartada na ADR 0023.
- Termo de consentimento do clone de voz (`voice_clone_consents`): P1, [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md) (proposta).
- Mecanismos que este milestone só usa: montagem de segredos (MS-08), `scheduled_jobs` e sweep (MS-06), tabela `work_items` e casos de uso da fila (MS-14), tela Hoje com os tipos do P0 técnico, tela Serviços e tela Agendamento na parte P0 técnico (MS-32), leitura de entitlements (MS-10), evento `appointment.booked`, cancelamento e remarcação (MS-21), adapter do WhatsApp e elegibilidade no envio (MS-11), registro de tools e `PolicyDecisionService` (MS-13), métrica `billing_reconcile_drift_total` (MS-42).
