---
id: MS-44
kind: milestone
title: Recursos da v0 no P0 lançamento
status: planned
project: PROJ-4b
initiative: INI-4
depends_on:
  - MS-30
  - MS-33
  - MS-10
  - MS-21
  - MS-24
  - MS-23  # regras comuns das automações (elegibilidade, exclusões, opt-out e limites) usadas por aniversário e pesquisa de satisfação; a tabela scheduled_jobs é do MS-06
  - MS-31  # lista de conversas e painel do contato, que recebem a ordenação por prioridade e as ações restantes
  - MS-32  # telas de Agenda, Contatos, Automações, Resultados e Configurações, que recebem as partes deste milestone
  - MS-38  # rotina de anonimização do contato e handler retention-purge, que recebem os passos de survey_responses
soft_depends_on:
  - MS-39  # cron automation-planner, que cria o job birthday
  - MS-42  # receita e parcela de mensagens do custo por agendamento; só o painel da plataforma (F-OPS-06) espera
blocked_by:
  - ACE-34  # itens 3 e 5: lote de aniversários e da pesquisa de satisfação
  - VER-55  # define se F-AGN-10 fica aqui
  - VER-67  # limites de envio Meta nos aniversários e na pesquisa de satisfação
  - DEC-89  # sinais e pesos do score de prioridade
  - DEC-90  # captura da resposta da pesquisa de satisfação
  - DEC-92  # caminho do override para o tenant de staging receber module.relationship
---

# MS-44 Recursos da v0 no P0 lançamento

Milestone do projeto [PROJ-4b Recursos de lançamento](README.md), iniciativa [P0 lançamento](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | v0 (referência) |
| Features | F-ATD-15, F-AUT-07, F-AUT-09, F-BAS-03, F-OPS-06, F-ANL-03, F-ANL-04, F-ATD-13 (restante), F-AGN-10 (salvo VER-55) |
| Requisitos | SYS-CFG-10, SYS-CRM-03 (tela, restante do painel do contato), SYS-CRM-06, SYS-REL-01, SYS-REL-03, SYS-ANL-01, SYS-AUT-03 (projeções de agendamentos e de equipe; o rebuild é do MS-24), SYS-OPS-02 (painel da plataforma; a parte de pagamentos é do MS-42), NFR-12 (custo por agendamento, total exibido no painel da plataforma) |

## Objetivo

Entregar as features da fase P0 lançamento que têm referência na v0 e que o piloto não precisou para operar: prioridade do lead, aniversários, pesquisa de satisfação, sugestões para a plataforma, painel da plataforma, relatórios de agendamentos e de equipe, o restante do painel do contato e as unidades (salvo VER-55). Servem à equipe das clínicas novas e à operação da plataforma. Entram depois do go-live da clínica piloto e antes de abrir para clínicas novas, porque o critério de fase do DEC-46 (10/11/2026) deixou no P0 técnico só o mínimo para o piloto operar ([escopo, P0 lançamento](../../../../00-visao/escopo-e-fases.md#p0-lançamento-novas-clínicas-roadmap-proj-4--prd-m3-ajustado)). Quatro itens vieram do P0 técnico por essa decisão (F-ANL-03, F-ANL-04, o restante de F-ATD-13 e F-AGN-10); os demais já eram P0 lançamento no catálogo.

## Entregas

Todas as features têm "Sim" na coluna v0 do [catálogo](../../../../02-requisitos/catalogo-de-features.md): a capacidade existe na v0 e serve de referência, sem herdar tela, rota, nome nem schema ([funcionalidades da v0](../../../../01-estado-atual/funcionalidades-atuais.md), [ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md)). O milestone não entrega adapter de provider, então não há fixtures nem teste de contrato novos (NFR-15).

Atendimento:

- Prioridade do lead (F-ATD-15, [catálogo](../../../../02-requisitos/catalogo-de-features/atendimento.md); SYS-CRM-06, [PRD 3.5](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#35-crm-e-automações)): a chance de conversão do lead é calculada no servidor, por regra documentada, e gravada em `opportunities.priority_score` (0 a 100), com a versão da regra em `priority_rule_version` ([`opportunities`](../../../../03-arquitetura/modelo-de-dados/crm.md#opportunities)). Na v0 o score era calculado no navegador ([funcionalidades da v0](../../../../01-estado-atual/funcionalidades-atuais.md#operação)).
  - A nota vai de 0 a 100 ([CRM](../../../../03-arquitetura/modelo-de-dados/crm.md)) e parte do score da v0 ([escopo, backlog](../../../../00-visao/escopo-e-fases.md#backlog-do-glow-hub)). Quais sinais entram e com que peso está em aberto na DEC-89 ([decisões](../../../../pendencias/decisoes.md)). A versão inicial de `priority_rule_version`, o momento do recálculo e o registro da regra (PRD 3.5 ou modelo de CRM) são deste milestone.
  - Tela: a lista de conversas mostra a prioridade e ordena por ela em `/inbox?sort=priority` ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar)). A lista é do [MS-31](../../2-p0-tecnico/proj-3a-console-novo/ms-31-inbox-com-realtime.md), que deixa a ordenação fora do escopo dele.
- Restante do painel do contato na conversa (F-ATD-13, [catálogo](../../../../02-requisitos/catalogo-de-features/atendimento.md); SYS-CRM-03; veio do P0 técnico pelo DEC-46, 10/11/2026): o painel passa a mostrar oportunidade e etapa, origem, consentimento e opt-out, e a permitir remarcar, mudar etapa, etiquetar e registrar opt-out sem sair da conversa ([inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar)). A parte do P0 técnico (contato, próximos agendamentos e atalho Agendar) é do MS-31; os casos de uso de remarcar, funil, etiquetas e opt-out já existem desde o P0 técnico (MS-21, MS-22, MS-14 e MS-23).

Relacionamento (fase em [PRD 3.8](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#38-relacionamento); gate `module.relationship`, em [entitlements](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)):

- Aniversários por template (F-AUT-07, [catálogo](../../../../02-requisitos/catalogo-de-features/crm-e-automacoes.md#automações-e-relacionamento-aut); SYS-REL-01): ver aniversariantes e enviar parabéns por template pelo número oficial, manual ou automático.
  - Pré-condição: a clínica liga `birth_date` em `privacy.contact_optional_fields`, com base legal (DEC-10, 10/11/2026; [`contacts`](../../../../03-arquitetura/modelo-de-dados/crm.md#contacts), [segurança](../../../../03-arquitetura/seguranca-e-lgpd.md#cpf-rg-e-dados-de-cadastro)). Sem o campo habilitado, a feature não aparece.
  - Configuração: chave `automations.birthday` (`enabled`, `send_at_local`), desligada por padrão, e vínculo de template `birthday`, exigido aprovado quando a automação está ligada ([automações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#automações-automations), [validação](../../../../03-arquitetura/configuracoes/validacao-segredos-e-auditoria.md#validação)).
  - Envio automático: job `birthday` em [`scheduled_jobs`](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs), com `dedup_key` por contato e ano. Quem cria o job é o cron `automation-planner`, que o [MS-39](ms-39-recursos-da-v0-fora-do-prd.md) entrega; aqui entra só esse kind no planejador, com o `due_at` espalhado por hash do `contact_id` nas 2 h seguintes a `send_at_local` (proposta, ACE-34 item 3; [Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler)). Por isso só o envio automático espera o MS-39 (atribuído na revisão de 24/11/2026).
  - Lote: o `birthday` e o `satisfaction_survey` são jobs de lote, sujeitos ao teto por rodada e por clínica do `claim_due_jobs` ([outbox e filas](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas); proposta, ACE-34 item 3) e ao orçamento diário por número da Meta ([limites de envio](../../../../03-arquitetura/integracoes.md#limites-de-envio-da-meta); proposta, ACE-34 item 5, com valores a confirmar na VER-67). Os dois mecanismos vêm do MS-06 e do MS-11; aqui os dois kinds passam por eles.
  - Telas: segmento "Aniversariantes" em `/contacts?segment=birthdays`, com a ação de enviar parabéns por template, e a automação em `/agent/automations` ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#operar)).
- Pesquisa de satisfação, NPS (F-AUT-09, [catálogo](../../../../02-requisitos/catalogo-de-features/crm-e-automacoes.md#automações-e-relacionamento-aut); SYS-REL-03; DEC-23, 10/11/2026): enviar a pesquisa depois da consulta e ver média, promotores e NPS. Desligada por padrão.
  - Configuração: chave `automations.satisfaction_survey` (`enabled`, `after_attended_h`, padrão 24) e vínculo de template `satisfaction_survey` ([automações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#automações-automations), [validação](../../../../03-arquitetura/configuracoes/validacao-segredos-e-auditoria.md#validação)).
  - Envio: job `satisfaction_survey` em [`scheduled_jobs`](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs), um por agendamento (`dedup_key` pelo `appointment_id`), `after_attended_h` horas depois do comparecimento. É job de lote, sujeito ao mesmo teto e ao mesmo orçamento diário do item Lote dos aniversários (proposta, ACE-34 itens 3 e 5).
  - O job nasce do evento `appointment.attendance_recorded` com `attended`, no mesmo consumidor do `worker` que cria o `post_care_document`, para `after_attended_h` depois, com `dedup_key` `{kind}:{appointment_id}` ([composições no entrypoint](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência); [`scheduled_jobs`](../../../../03-arquitetura/modelo-de-dados/automacao.md#scheduled_jobs)). A correção para `no_show` cancela o job pendente, e a correção para `attended` o cria de novo; o handler relê o agendamento e só envia se ele ainda estiver `attended` (DEC-77). Como a resposta do paciente vira `score` e `comment` em `survey_responses` está em aberto na DEC-90; a VER-35 ([verificações](../../../../pendencias/verificacoes.md)) cobre só a coleta na v0.
  - Tabela [`survey_responses`](../../../../03-arquitetura/modelo-de-dados/crm.md#survey_responses), do módulo `crm`, criada aqui. O `messaging_automation` grava nela pelos casos de uso de `crm.public` ([regras de dependência](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)).
  - Anonimização: como a tabela nasce depois da rotina de anonimização do contato do [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md), este milestone acrescenta à rotina o passo que apaga as `survey_responses` dos agendamentos do contato ([`contacts`](../../../../03-arquitetura/modelo-de-dados/crm.md#contacts); atribuído na revisão de 24/11/2026).
  - Expurgo por prazo: `survey_responses.comment` é da classe `CONTEÚDO`; o `retention-purge` anula a coluna no prazo de conteúdo da clínica e mantém a linha, pela parte do módulo `crm` no handler do MS-38 ([retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção)).
  - Telas: aba Satisfação em `/insights/satisfaction`, só do dono, e a automação em `/agent/automations` ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [visibilidade por papel](../../../../03-arquitetura/ux-e-interface/arquitetura-de-informacao.md#visibilidade-por-papel)).
- Regras comuns: todo envio de aniversário e de pesquisa passa pela elegibilidade, pelas exclusões, pelo opt-out e pelos limites das automações do [MS-23](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md) (F-PRV-01; SYS-CH-04, SYS-AUT-02 e SYS-AUT-04, em PRD 3.8).

Relatórios (SYS-ANL-01, [PRD 3.9](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#39-relatórios); vindos do P0 técnico pelo DEC-46):

- Agendamentos (F-ANL-03, [catálogo](../../../../02-requisitos/catalogo-de-features/analytics.md)): agendamentos por dia, dia da semana e profissional e lista recente, por período, na aba `/insights/appointments`, visível para dono e leitura ([RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac)). Lê a projeção `appointment_volume_daily`.
- Desempenho da equipe (F-ANL-04): por atendente, conversas assumidas e quantas viraram agendamento e comparecimento, a partir do histórico de handoff, na aba `/insights/team`, só do dono e com o entitlement `module.advanced_analytics` (RBAC). Lê a projeção `staff_performance_daily`.
- Projeções `appointment_volume_daily` e `staff_performance_daily`, do módulo `analytics` (grão e medidas em [modelo de dados, projeções](../../../../03-arquitetura/modelo-de-dados/analytics-e-projecoes.md#projeções); fontes em [dados e tenancy](../../../../03-arquitetura/dados-e-tenancy.md#projeções-prd-54)). Entram no cron `projections-rebuild` e em `projection_checkpoints`, entregues no [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md) (revisão de 24/11/2026). Cada bloco das abas mostra "Atualizado às" ([inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#gerir)).

Unidades (só se a VER-55 não as levar ao P0 técnico):

- Unidades e atendimento presencial por unidade (F-AGN-10, [catálogo](../../../../02-requisitos/catalogo-de-features/agenda.md); SYS-CFG-10, [PRD 3.1](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#31-identity-tenancy-e-configuração)): a clínica atende em mais de um endereço, com profissional e agendamento ligados a uma unidade, usada pelo agente ao oferecer horário. Até aqui só existe a unidade principal, criada no [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md).
  - Configuração: mais de um registro em [`locations`](../../../../03-arquitetura/modelo-de-dados/configuracao-da-clinica.md#locations) e mais de uma entrada em `locations[]` do release, com `professionals[].location_ids` e a grade por unidade ([unidades e horários](../../../../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md#unidades-e-horários-locations)).
  - Telas: Unidades em `/settings/locations` e filtro `?location=` na Agenda (`/calendar`) ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)).
  - Condição: se a clínica piloto tiver mais de uma unidade (VER-55, em [verificações](../../../../pendencias/verificacoes.md)), F-AGN-10 volta ao MS-10 e ao [MS-21](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-21-scheduling-engine.md), no P0 técnico, e sai deste milestone (DEC-46).

Plataforma:

- Sugestões para a plataforma (F-BAS-03, [catálogo](../../../../02-requisitos/catalogo-de-features/plataforma-e-console.md#base-do-console-bas)): dono e equipe enviam sugestão com texto e imagens e acompanham o status; a operação faz a triagem.
  - Tabela [`product_feedback`](../../../../03-arquitetura/modelo-de-dados/identity-e-tenancy.md#product_feedback), do módulo `identity`, criada aqui (atribuído na revisão de 24/11/2026), com os anexos em `tenants/{tenant_id}/feedback/` no Cloud Storage.
  - Os anexos ficam no prefixo `tenants/{tenant_id}/feedback/`, com retenção `TRANSACIONAL` ([`product_feedback`](../../../../03-arquitetura/modelo-de-dados/identity-e-tenancy.md#product_feedback)), e o upload segue o caminho do navegador do bucket de mídia (`uploads/{tenant_id}/` e `register_upload()`, [Cloud Storage](../../../../04-infra/gcp-topologia.md#cloud-storage)); este milestone registra o bucket na tabela da topologia.
  - Telas: `/feedback` no console (enviar e ver o status; [mapa de rotas, console](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica), [inventário, Configurações e conta](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#configurações-e-conta)) e `/admin/feedback` na área admin (mudar status e responder; [mapa de rotas, admin](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#admin-da-plataforma), [inventário, Admin](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#admin)). O `platform_support_scoped` vê `/admin/feedback` só com metadados.
- Painel da plataforma (F-OPS-06, [catálogo](../../../../02-requisitos/catalogo-de-features/plataforma-e-console.md#administração-da-plataforma-ops); SYS-OPS-02, parte do painel, [PRD 3.10](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#310-admin-da-plataforma)): tela `/admin`, com clínicas ativas, receita, uso e custo agregados e filtro de período, visível só para `platform_billing` e `platform_admin` ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#admin-da-plataforma)). Clínicas ativas são os tenants em `active` ([estados](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)); a receita sai de `subscription_payments`, sem a cortesia ([billing](../../../../03-arquitetura/modelo-de-dados/billing.md)); o uso, de `usage_records` por `meter`; o custo agregado, das duas parcelas do [custo por agendamento](../../../../04-infra/observabilidade.md#custo-por-agendamento-nfr-12), somadas em BRL só na exibição. A escolha entre receita recebida e recorrente e a fonte da taxa de câmbio são deste milestone.
  - Receita sem cortesia: as contas cortesia (`subscriptions.billing_mode = 'courtesy'`, marcadas desde o [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md)) ficam fora da receita agregada, aceite do SYS-OPS-02 na parte do painel; a parte de pagamentos é conferida no MS-42 ([roadmap, PROJ-3](../../../roadmap.md#proj-3-console-novo--piloto); atribuído na revisão de 24/11/2026).
  - Custo por agendamento (NFR-12, [PRD 11](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)): o painel mostra o custo por agendamento de cada clínica no período, com as parcelas de LLM (MS-24) e de mensagens ([MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md)) somadas em BRL pela razão entre as somas ([cálculo](../../../../04-infra/observabilidade.md#custo-por-agendamento-nfr-12); decidido em 25/11/2026).

Observabilidade: este milestone não tem linha na tabela [Cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade): não cria dashboard, SLO, alerta nem métrica. As duas métricas do custo por agendamento são do MS-24 e do MS-42; aqui o total só é exibido no painel da plataforma. Os jobs `birthday` e `satisfaction_survey` ficam fora do SLO de entrega de lembretes, por serem de lote ([SLOs](../../../../04-infra/observabilidade.md#slos)).

## Pronto quando

Parte do MS-44 no critério de pronto do [PROJ-4 no roadmap](../../../roadmap.md#proj-4-lançamento-público): a parte dele no item das features P0 lançamento do catálogo entregues, com os itens `*` e as unidades (salvo VER-55) que saíram do P0 técnico (DEC-46), e a pesquisa NPS desligada por padrão (DEC-23). Em divergência, vale o roadmap.

- O mesmo dado gera o mesmo `priority_score`, com a mesma `priority_rule_version` (aceite do SYS-CRM-06: mesmo score no console e nos relatórios). A lista de conversas mostra a prioridade, e `/inbox?sort=priority` ordena pelo valor gravado no servidor.
- No painel do contato, a equipe vê oportunidade e etapa, origem, consentimento e opt-out, e remarca, muda a etapa, etiqueta e registra opt-out sem sair da conversa (F-ATD-13).
- Sem `birth_date` em `privacy.contact_optional_fields`, aniversários não aparecem no console (SYS-REL-01). Com o campo ligado, a equipe envia parabéns por template a partir do segmento "Aniversariantes".
- Com o MS-39 pronto (campo `soft_depends_on`) e `automations.birthday` ligada e publicada, o `automation-planner` cria um job `birthday` por aniversariante do dia, com o `due_at` espalhado nas 2 h seguintes a `send_at_local`, e uma segunda execução no mesmo ano não cria job repetido.
- Uma clínica nova tem `automations.birthday` e `automations.satisfaction_survey` desligadas (DEC-10, DEC-23). A publicação com uma delas ligada é recusada sem o entitlement `module.relationship` ou sem o template da finalidade aprovado. No plano interno o módulo vale `false` ([plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19)); qual milestone entrega o caminho do override que libera o módulo no tenant de staging, para esta condição e para as do aniversário, da pesquisa, da aba Satisfação e do segmento "Aniversariantes", está em aberto na DEC-92.
- Com a pesquisa ligada e publicada, o contato de um agendamento com comparecimento registrado recebe a pesquisa `after_attended_h` horas depois (padrão 24), no máximo uma por agendamento, e a resposta fica gravada em `survey_responses` (SYS-REL-03). A aba Satisfação mostra média, promotores e NPS.
- Contato com opt-out ou sem elegibilidade não recebe parabéns nem pesquisa: o job termina sem envio (regras comuns do MS-23).
- Jobs `birthday` e `satisfaction_survey` acima do teto por clínica ficam para a rodada seguinte, e um job barrado pelo orçamento diário do número volta a `pending` com `due_at` no dia seguinte, sem falha (proposta, ACE-34 itens 3 e 5).
- A anonimização de um contato apaga as `survey_responses` dos agendamentos dele. Depois do prazo de conteúdo da clínica, o `retention-purge` anula `survey_responses.comment` e mantém a linha.
- As contagens das abas Agendamentos e Equipe são iguais às do rebuild de `appointment_volume_daily` e de `staff_performance_daily` na mesma janela (SYS-ANL-01, SYS-AUT-03), e cada bloco mostra o frescor da projeção.
- A aba Agendamentos aparece para dono e leitura. As abas Equipe e Satisfação aparecem só para o dono; Equipe só com `module.advanced_analytics`, e Satisfação e o segmento "Aniversariantes" só com `module.relationship`.
- Com duas unidades publicadas, o agente oferece horário com a unidade certa (SYS-CFG-10), o agendamento presencial fica ligado à unidade e a Agenda filtra por `?location=`. Não se aplica se a VER-55 levar F-AGN-10 ao P0 técnico.
- Um usuário da clínica envia uma sugestão com texto e imagem em `/feedback` e vê o status; a operação muda o status e responde em `/admin/feedback`.
- Com o MS-42 pronto (campo `soft_depends_on`), em `/admin`, um `platform_billing` vê clínicas ativas, receita, uso e custo agregados e muda o período. Uma conta cortesia não entra na receita agregada (SYS-OPS-02, parte do painel), e o painel mostra o custo por agendamento de cada clínica no período, igual à razão entre as somas das duas parcelas (NFR-12). Um `platform_support_scoped` não vê a tela.
- As pendências do campo `blocked_by` estão resolvidas (ACE-34 itens 3 e 5, VER-55, VER-67, DEC-89, DEC-90, DEC-92), e o que foi decidido está entregue como descrito nos docs donos. Status em [pendências](../../../../pendencias/README.md).

## Fora do escopo

- Cron `automation-planner`, reativação (F-AUT-08), sugestão de resposta (F-ATD-12) e metas e alertas de indicador (F-ANL-07): [MS-39](ms-39-recursos-da-v0-fora-do-prd.md). Aqui entra só o kind `birthday` no planejador.
- Lembrete de consulta ao paciente (F-AUT-03): [MS-26](ms-26-lembrete-de-consulta-ao-paciente.md).
- Medição (b) da VAL-54, tetos do `claim_due_jobs` com lembrete, reativação e aniversário em rajada: fica no [PROJ-4b, sem milestone](README.md#critério-de-pronto-sem-milestone), e roda depois deste milestone.
- Tabela `scheduled_jobs`, `claim_due_jobs` e as duas classes de job: [MS-06](../../1-fundacao/proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md). Regras comuns das automações (elegibilidade, exclusões, opt-out, limites) e simulação de automação (F-AUT-06): [MS-23](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-23-automacoes-de-mensagens.md). Estado do número, orçamento diário por número e alerta "Número WhatsApp em risco": [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md).
- Custo de mensagens (F-ANL-06), a parcela de mensagens do custo por agendamento, indicações e pagamentos no admin (`/admin/billing`, F-OPS-05): [MS-42](../proj-4a-self-service/ms-42-billing-e-uso.md). A exclusão da cortesia das métricas de receita também é conferida lá, na parte de pagamentos. Gating por plano no checkout (F-COB-03), que aplica `module.relationship` e `module.advanced_analytics` aos planos pagos, também é do MS-42.
- Marcação de conta cortesia e demais telas da área admin: [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md).
- Cron `projections-rebuild`, `projection_checkpoints`, funil e origem (F-ANL-02, F-ANL-05) e a parcela de LLM do custo por agendamento: [MS-24](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-24-comparecimento-e-metricas.md).
- Parte do P0 técnico do painel do contato (contato, próximos agendamentos, atalho Agendar) e a lista de conversas: [MS-31](../../2-p0-tecnico/proj-3a-console-novo/ms-31-inbox-com-realtime.md).
- Unidade principal e exceções de agenda por unidade: [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md). Várias unidades como produto, com configuração e relatórios por unidade (F-CFG-13): [MS-66](../../6-p2/proj-6-otimizacao-e-integracoes/ms-66-multiunidade.md), no P2.
- Rotina de anonimização do contato e handler do `retention-purge`: [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md). Aqui entram só os passos de `survey_responses`.
- Consentimento por finalidade completo (F-PRV-03), que fecha a base legal de relacionamento de que os aniversários dependem (F-AUT-07), e pedido do titular pelo console: [MS-43](../proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md).
- Score de lead com refinamento por IA: [backlog do Glow Hub](../../../../00-visao/escopo-e-fases.md#backlog-do-glow-hub).
- Simulador financeiro da v0 (F-ANL-08): saiu do plano (DEC-54, 10/11/2026; [ADR 0025](../../../../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)).
