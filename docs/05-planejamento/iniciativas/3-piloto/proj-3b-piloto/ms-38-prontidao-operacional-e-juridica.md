---
id: MS-38
kind: milestone
title: Prontidão operacional e jurídica
status: planned
project: PROJ-3b
initiative: INI-3
depends_on:
  - MS-07
  - MS-02
soft_depends_on:
  - MS-06  # handler retention-purge (fan-out dos crons e cron_runs), outbox e fila da task contact-anonymize; replay em lote e sweeper nos passos do R3 e do R11
  - MS-10  # policy packs que a JUR-07 revisa; kill switch global usado no drill de restore
  - MS-11  # anonimização de channel_sessions e media_objects; limites de envio da Meta; passo "número WhatsApp em risco" do R3 e alertas do canal em prod; webhook na carga da VAL-60
  - MS-13  # retenção e anonimização (conversas, mensagens, turnos e handoffs); fallback de LLM, passo do LLM secundário no R4 e alertas do agente em prod; carga das VAL-48, VAL-53 e VAL-54
  - MS-14  # só a anonimização (contatos, identidades por canal, oportunidades e work_items) e a retenção de opportunities.objection e work_items.resolution_note
  - MS-15  # só a retenção da classe SANDBOX: sandbox_sessions e sandbox_messages
  - MS-16  # só a conferência da VAL-59 contra o pico, medida lá
  - MS-20  # alertas da agenda em prod (R1); limiares do circuit breaker na VAL-54 (d)
  - MS-21  # alertas de reserva e reconciliação em prod (R2)
  - MS-22  # só a retenção e a anonimização: notas (notes)
  - MS-23  # rajada de envio em lote por template (F-AUT-02) na VAL-53
  - MS-31  # inbox aberto na VAL-58 e console na carga da VAL-60
  - MS-33  # só a aba Privacidade da tela Clínica do admin
blocked_by:
  - DEC-69  # fim de vida de users no pedido do titular
  - DEC-71  # ferramenta de paging do P1
  - ACE-33  # passos novos dos runbooks de filas; deny period do Cloud SQL (item 7)
  - ACE-34  # justiça entre clínicas no teste de carga
  - ACE-37  # disco de prod e alertas do Postgres
  - ACE-39  # export lógico e runbook de restore
  - ACE-41  # fallback de LLM e runbook do secundário
  - ACE-42  # paging, registros de acesso e runbook R11
  - ACE-43  # itens d e g: rate limit do Cloud Armor em prod (sessão, convite e cadastro; política app por cookie de sessão) e alerta "Borda limitando o console"
  - JUR-01  # bases legais por finalidade
  - JUR-03  # DPA do GCP
  - JUR-07  # revisão dos três policy packs
  - JUR-35  # aval do piso when_asked da declaração de IA (DEC-15)
  - JUR-12  # prazos de retenção por classe
  - JUR-13  # transferência internacional e DPA do LLM
  - JUR-14  # contrato e adendo de suboperadores
  - JUR-15  # só a parte da lista de subprocessadores do adendo da piloto
  - JUR-16  # playbook de incidentes e ANPD
  - JUR-20  # atendimento mínimo de pedido do titular
  - VER-70  # IOPS por GB do disco de prod
  - VAL-59  # tier ou capacidade reservada de LLM
resolves:
  - VAL-32  # restore PITR testado
  - VAL-38  # capacidade e custos no teste de carga
  - VAL-48  # limite de turnos no teste de carga em staging
  - VAL-52  # parada em manutenção e failover
  - VAL-53  # carga das filas por classe (etapa do go-live)
  - VAL-54  # p95 das outras clínicas na rajada (a, c, d)
  - VAL-55  # I/O do disco, espera de commit e lock de migração
  - VAL-57  # drill de restore contra RTO
  - VAL-58  # failover com inbox aberto
  - VAL-60  # carga e borda do webhook e console
---

# MS-38 Prontidão operacional e jurídica

Milestone do projeto [PROJ-3b Piloto](README.md), iniciativa [Piloto](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | F-PRV-05 (mínimo), F-PRV-06 (mecanismo e expurgo por prazo; sem a eliminação do tenant encerrado) |
| Requisitos | NFR-01 (HA regional do banco de prod), NFR-09, PRD 12.3, PRD 10.2 |

## Objetivo

Quando este milestone termina, a plataforma está pronta para receber dados reais de pacientes: a operação tem runbooks, alertas e paging, o banco de produção tem alta disponibilidade e restore ensaiado dentro do RPO e do RTO, a capacidade foi medida sob carga, e a parte jurídica (policy packs, retenção, pedido do titular, DPAs, contrato com a clínica) está fechada. Serve à operação, à engenharia e ao jurídico. Vem antes do go-live da clínica piloto ([MS-36](ms-36-go-live-da-clinica-piloto.md), que depende dele), porque é nesse go-live que os primeiros dados reais entram ([JUR-16](../../../../pendencias/juridico.md)).

Parte das entregas é proposta da revisão de infraestrutura de 12/11/2026 e só vale depois do aceite das pendências do campo `blocked_by` ([aceites](../../../../pendencias/aceites.md)).

## Entregas

Runbooks e alertas:

- Runbooks do Piloto escritos, um arquivo por runbook em `docs/runbooks/`: R1 a R4 e R6 a R8, que cobrem onze dos doze itens do [PRD 12.3](../../../../02-requisitos/system-prd/12-operacao-e-observabilidade.md#123-manual-runbooks-indispensáveis) (os itens 9 a 12 do PRD ficam em R4, R1 e R3). Numeração, alertas ligados e primeiros passos de cada um em [Runbooks](../../../../04-infra/observabilidade.md#runbooks). O item 5 do PRD (R5, campanha) não entra: cada runbook vira arquivo quando o serviço correspondente existe, e campanha só existe no P1 (ver Fora do escopo). O R8 descreve aqui o atendimento mínimo de pedido do titular pela operação (F-PRV-05 mínimo); o [MS-43](../../4-p0-lancamento/proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md) o atualiza para o fluxo do console. Lista fixada na revisão de 24/11/2026.
- Passos novos dos runbooks R3, R4, R6 e R7 (proposta da revisão de infraestrutura de 12/11/2026; ACE-33, ACE-41, ACE-42): replay em lote dos `dead` no R3 ([outbox e filas](../../../../03-arquitetura/backend-e-modulos.md#outbox-e-filas)), LLM no secundário no R4 ([ADR 0033](../../../../adr/0033-fallback-de-llm-e-modo-degradado.md), [agent runtime](../../../../03-arquitetura/agent-runtime.md#provider-de-llm-indisponível)), preservação de logs no R6 e cron parado no R7.
- Procedimento de reset de MFA pela operação, em `docs/runbooks/` (decidido em 25/11/2026): pedido do `owner` pelo canal cadastrado, confirmação com o próprio usuário por e-mail no endereço da conta, reset na tela Clínica e `audit_logs`. O reset do próprio `owner` exige outro `owner` ou o contato contratual ([MFA](../../../../03-arquitetura/seguranca-e-lgpd.md#mfa)).
- Passo "número WhatsApp em risco" do R3 (proposta, ACE-34 item 5). Os limites de envio e o alerta "Número WhatsApp em risco" são entregues no MS-11 ([limites de envio da Meta](../../../../03-arquitetura/integracoes.md#limites-de-envio-da-meta)); aqui o alerta é aplicado em prod (atribuído na revisão de 24/11/2026).
- Runbook R11, sweeper parado ou banco indisponível (proposta, extra ao PRD 12.3, ACE-42), com os alertas ligados a ele ([Runbooks](../../../../04-infra/observabilidade.md#runbooks)).
- Alertas de produção (atribuído na revisão de 24/11/2026). As alert policies criadas pelo MS-07 e pelos milestones de módulo do P0 técnico (lista em [cobertura da observabilidade](../../../README.md#cobertura-da-observabilidade)) são aplicadas em prod e revistas uma a uma contra [Alertas](../../../../04-infra/observabilidade.md#alertas): condição, canal da severidade e runbook. Os alertas marcados "só prod" ("Borda bloqueando webhooks" e "Borda limitando o console", policies do MS-07) passam a valer com o Cloud Armor deste milestone.
- Teste mensal do paging do P1: um alerta P1 sintético até o ack (proposta, ACE-42). A ferramenta de paging é a [DEC-71](../../../../pendencias/decisoes.md). A primeira prova, em staging, é do [MS-07](../../1-fundacao/proj-0-foundation/ms-07-observabilidade-base.md); aqui ficam o teste mensal e a conferência em prod (decidido em 25/11/2026).
- Dashboard "Por clínica": os indicadores dos outros dashboards filtrados por `tenant_hash`, usado no go-live de cada clínica, a começar pela piloto no [MS-36](ms-36-go-live-da-clinica-piloto.md) ([Dashboards](../../../../04-infra/observabilidade.md#dashboards)) (atribuído na revisão de 24/11/2026).

Banco de produção e recuperação:

- HA regional do Cloud SQL de prod ligada no go-live (DEC-05, 10/11/2026; [Cloud SQL](../../../../04-infra/gcp-topologia.md#cloud-sql)). Até perto do go-live, prod roda zonal. A HA é a escolha de prod para o NFR-01 e o NFR-09 ([custos](../../../../04-infra/custos.md#1-cloud-sql-ha)); a meta de disponibilidade do NFR-01 e o SLI que a mede estão em [SLOs](../../../../04-infra/observabilidade.md#slos).
- Aumento do disco de prod de 20 GB para 100 GB a partir do go-live, dimensionado por IOPS e não por espaço (proposta, ACE-37; [gcp-topologia.md](../../../../04-infra/gcp-topologia.md#cloud-sql)). O tamanho final depende dos IOPS por GB confirmados na [VER-70](../../../../pendencias/verificacoes.md).
- Deny period de manutenção do Cloud SQL de prod na semana do go-live da clínica piloto, na data combinada com ela (proposta, ACE-33 item 7; [Cloud SQL](../../../../04-infra/gcp-topologia.md#cloud-sql)). Nas clínicas seguintes com go-live assistido, a operação aplica o mesmo deny period pela regra da topologia (decidido em 25/11/2026).
- Restore do Cloud SQL testado contra RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026; [ADR-0007](../../../../adr/0007-cloud-sql-postgres-e-rls.md); NFR-09 em [PRD 11](../../../../02-requisitos/system-prd/11-requisitos-nao-funcionais.md)), e documentado (VAL-32).
- [Runbook de restore](../../../../04-infra/observabilidade.md#restore-do-cloud-sql) (proposta, ACE-39): congelar filas e crons, restaurar num clone, corrigir para frente ou fazer cutover, reconciliar os efeitos externos e despausar. O primeiro drill preenche o tempo alvo de cada passo.
- Export lógico diário do banco de prod em uso, pelo job `db-export` (proposta, ACE-39; [Cloud SQL](../../../../04-infra/gcp-topologia.md#cloud-sql)). É a cópia que sobrevive à exclusão da instância, e o drill testa o restore a partir dela. Com o alerta "Export do banco ausente" ativo ([Alertas](../../../../04-infra/observabilidade.md#alertas)), sobre a métrica `db_export_last_success_age_s`, que o job grava ao concluir (atribuído na revisão de 24/11/2026).

Borda de produção:

- Cloud Armor em prod, com as políticas de [Load balancer e Cloud Armor](../../../../04-infra/gcp-topologia.md#load-balancer-e-cloud-armor), criadas inteiras aqui, no módulo `edge` do Terraform (decidido em 25/11/2026). Staging não tem Cloud Armor. As regras de rate limit da política `app` são proposta (ACE-43, itens d e g, em [aceites](../../../../pendencias/aceites.md)). Há o limite por IP nas rotas de sessão, convite e cadastro, que nascem no [MS-04](../../1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md) e no MS-40, e o limite por cookie de sessão no resto, com valores conferidos na VAL-60. A política é aplicada em prod pelo menos 2 semanas antes do go-live, para as regras OWASP cumprirem o modo preview antes do enforce.
- Domínio de prod: hosts de prod no Load Balancer, com certificado gerenciado ([Load balancer e Cloud Armor](../../../../04-infra/gcp-topologia.md#load-balancer-e-cloud-armor)).
- Instâncias mínimas de prod (decidido em 25/11/2026): `web`, `api` e `webhooks` passam de 0 aos mínimos da coluna Prod de [serviços](../../../../04-infra/gcp-topologia.md#cloud-run-serviços) antes do go-live. Até aqui ficam em 0, como o Cloud SQL na menor instância (DEC-05).

Medições de go-live (texto de cada uma em [validações](../../../../pendencias/validacoes.md)). As VAL-52 a VAL-55 e VAL-57 a VAL-60 são proposta da revisão de infraestrutura de 12/11/2026. Este milestone faz todas as da lista, menos a VAL-59:

- VAL-52: tempo de parada do Cloud SQL numa manutenção (em staging) e num failover forçado (em prod com HA), sem fila esgotar tentativas.
- VAL-53, etapa do go-live: carga das filas por classe de latência, com rajada de envio em lote e áudios em transcrição, medindo a idade do inbound e do turno de outra clínica.
- VAL-54, itens (a), (c) e (d): p95 da primeira resposta das outras clínicas enquanto uma está em rajada, duração das tasks por tenant dos crons e limiares do circuit breaker das integrações. Mede a justiça entre clínicas do pacote ACE-34.
- VAL-55: I/O do disco contra o teto do disco de 100 GB, espera de commit com rajada de status de entrega e tempo de lock das migrações.
- VAL-57: primeiro drill de restore em staging, com tempo medido por passo do runbook contra o RTO de 1 h. Amplia o VAL-32.
- VAL-58: failover do Cloud SQL com o inbox aberto, repetido em prod com HA.
- VAL-59: quota e throughput de LLM do primário e do secundário, com a carga do piloto. A medição é feita no PROJ-1, pelo [MS-16](../../2-p0-tecnico/proj-1-core-e-agente/ms-16-evals-do-agente.md), junto com o VAL-16. Aqui a pendência está no campo `blocked_by`: o milestone só confere, antes do go-live, que a quota medida é compatível com o pico.
- VAL-60: carga e borda do webhook e do console, para calibrar os limites do Cloud Armor e do `webhooks`.
- VAL-38 e VAL-48, no mesmo teste de carga em staging: capacidade e custos de execução por serviço, e o valor do limite de turnos simultâneos por clínica.

Privacidade (features da fase Piloto no [catálogo](../../../../02-requisitos/catalogo-de-features/privacidade-e-compliance.md#privacidade-e-compliance-prv)):

- Mecanismo de retenção com expurgo em modo relatório (F-PRV-06 mecanismo, [ADR-0019](../../../../adr/0019-retencao-e-dados-sensiveis.md)). Este milestone constrói o handler `/cron/retention-purge`, no `worker`, e a tabela [`retention_runs`](../../../../03-arquitetura/modelo-de-dados/privacidade.md#retention_runs), do módulo `policy` (atribuído na revisão de 24/11/2026). O handler usa o fan-out e o `cron_runs` do [MS-06](../../1-fundacao/proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md): uma task por tenant, em lotes ([Cloud Scheduler](../../../../04-infra/gcp-topologia.md#cloud-scheduler)). O job do Scheduler já vem do [MS-02](../../1-fundacao/proj-0-foundation/ms-02-infra-gcp-com-terraform.md). O expurgo roda por classe de dado e por tenant sem apagar nada, e registra cada execução em `retention_runs` com `mode = report_only`, com o corte e a contagem do que seria afetado. Cobre as classes que a tabela de [Retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção) atribui ao `retention-purge`, inclusive `SANDBOX` (conversas do Simulador, do [MS-15](../../2-p0-tecnico/proj-1-core-e-agente/ms-15-sandbox.md); 30 dias, proposta, JUR-12) e `MÍDIA` (objetos com [`media_objects.retention_until`](../../../../03-arquitetura/modelo-de-dados/canais-e-conversas.md#media_objects) vencido: apaga o objeto e grava `purged_at`, contados em `retention_runs.objects_affected`). Cada módulo apaga ou anula as próprias tabelas pelo seu `public.py` (composição do `/cron/retention-purge` em [composições](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência)). Até a JUR-12, valem os prazos propostos no ADR-0019.
- Virada do expurgo para `mode = purge` (atribuído na revisão de 24/11/2026). Com os prazos por classe fixados na JUR-12, antes do go-live, eles são aplicados: tetos da plataforma em [`privacy.retention.*`](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md#consentimento-e-privacidade-privacy) para conteúdo e mídia, e os prazos das demais classes em [Retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção). O job passa então a apagar ou anular, classe a classe. Segue a [recomendação do ADR-0019](../../../../adr/0019-retencao-e-dados-sensiveis.md#recomendação): com o mecanismo pronto, só a configuração muda. Enquanto a JUR-12 não for decidida, o job fica em `report_only`.
- Atendimento mínimo de pedido do titular pela operação (F-PRV-05 mínimo, [ADR-0019](../../../../adr/0019-retencao-e-dados-sensiveis.md)): canal, prazo e registro definidos antes de entrarem dados reais ([JUR-20](../../../../pendencias/juridico.md)). O pedido de titular que é membro da equipe depende do fim de vida de `users` (DEC-69, em [decisões](../../../../pendencias/decisoes.md)).
- Registro do pedido do titular (F-PRV-05 mínimo; atribuído na revisão de 24/11/2026): tabela [`data_subject_requests`](../../../../03-arquitetura/modelo-de-dados/privacidade.md#data_subject_requests), do módulo `policy`, com tipo, estado, canal de entrada e prazo. A operação registra e acompanha o pedido na aba Privacidade da tela Clínica do admin (`/admin/tenants/[tenantId]?tab=privacy`; [mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#admin-da-plataforma), [inventário](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#admin)), só com metadados, e cada ação grava `audit_logs`. A aba lista os pedidos da clínica (tipo, estado, canal de entrada, prazo; sem conteúdo), registra pedido novo e muda o estado (decidido em 25/11/2026). É o registro pedido pela JUR-20; canal e prazo continuam com ela. A tela Clínica vem do [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md).
- Anonimização do contato para o pedido de eliminação (F-PRV-05 mínimo; atribuído na revisão de 24/11/2026): rotina que executa, numa transação por contato, os passos descritos em [`contacts`](../../../../03-arquitetura/modelo-de-dados/crm.md#contacts), disparada pela ação "executar anonimização" do pedido de eliminação na aba Privacidade, só `platform_admin`, com step-up, e gravada em `audit_logs` (decidido em 25/11/2026). A mídia das conversas do contato sai pelo `retention-purge`: a anonimização marca `media_objects.retention_until = now()`, e o expurgo apaga o objeto em até 24 h (decidido em 25/11/2026; o prazo é conferido na JUR-20). Como nenhum módulo grava em tabela de outro, a rotina é composta no entrypoint e cada módulo dono de tabela tocada expõe a sua parte pelo `public.py`. Ela roda na task `contact-anonymize` do `worker` (fila `default`), que a `api` grava na outbox junto com o pedido: um contato com muitas mensagens não cabe no tempo de uma request, e a task tem retry e `dead` ([composições](../../../../03-arquitetura/backend-e-modulos.md#regras-de-dependência); decidido em 25/11/2026). O passo de uma tabela que ainda não existe entra no milestone que a cria: `test_allowlist_entries` no [MS-36](ms-36-go-live-da-clinica-piloto.md); `reply_suggestions` (sugestão de resposta, F-ATD-12) no [MS-39](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-39-recursos-da-v0-fora-do-prd.md) e `survey_responses` (pesquisa de satisfação, F-AUT-09) no [MS-44](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-44-recursos-da-v0-no-p0-lancamento.md), no P0 lançamento. Acesso, correção e exportação seguem o item abaixo, e a oposição segue o procedimento da JUR-20; nenhum deles tem rotina própria aqui.
- Acesso, correção e exportação no piloto (decidido em 25/11/2026), pelo runbook R8. Para acesso e exportação, a operação pede concessão de suporte `content_read` (com `include_health_content` quando o pedido inclui conteúdo de saúde), monta o arquivo pelo console em modo suporte e o entrega ao titular pelo canal da JUR-20. A correção é feita pela própria clínica no console, porque nenhuma concessão dá escrita em contato ([RBAC](../../../../03-arquitetura/seguranca-e-lgpd.md#rbac)). O arquivo de exportação gerado pelo sistema é do MS-43.

Cada entrega que usa um módulo espera só o milestone dele, citado no comentário do campo `soft_depends_on`: retenção, pedido do titular, anonimização e aba Privacidade (atribuído na revisão de 24/11/2026), passos de runbook, alertas de domínio em prod e medições de carga e failover (decidido em 25/11/2026). Jurídico, HA, disco, restore, export, Cloud Armor e domínio esperam só o MS-02 e o MS-07, e o milestone começa durante o P0 técnico.

Jurídico do go-live ([PRD 10.2](../../../../02-requisitos/system-prd/10-seguranca-e-compliance.md#102-lgpd-e-proteção-de-dados), [LGPD na arquitetura](../../../../03-arquitetura/seguranca-e-lgpd.md#lgpd-prd-102), [pendências jurídicas](../../../../pendencias/juridico.md)):

- Revisão jurídica dos três policy packs (CFM, CFO, CFBM) antes do piloto, uma por pack (JUR-07, DEC-14; [R-26](../../../riscos.md#registro)).
- Aval jurídico do piso `when_asked` da declaração de IA, que o Dono decidiu sujeito a aval (JUR-35, DEC-15; [persona do agente](../../../../03-arquitetura/configuracoes/catalogo-agente.md#persona-do-agente-agentpersona)) (decidido em 25/11/2026).
- DPA do GCP: aceite do Cloud Data Processing Addendum na conta de faturamento do GCP (JUR-03).
- DPA do provider de LLM e análise de transferência internacional (JUR-13; [ADR-0002](../../../../adr/0002-regiao-e-residencia-de-dados.md), [ADR-0012](../../../../adr/0012-provider-de-llm.md)). O mínimo é a checagem do envio de conversas ao provider antes do go-live. Vale também para o provider do modelo secundário (proposta, [ADR 0033](../../../../adr/0033-fallback-de-llm-e-modo-degradado.md), ACE-41).
- Adendo de suboperadores no contrato com cada clínica, com os papéis de controlador e operador (JUR-14) e a lista de subprocessadores que entra nele (parte da JUR-15; o registro de operações de tratamento fica no MS-43; decidido em 25/11/2026).
- Prazos de retenção por classe e bases legais por finalidade (JUR-12, JUR-01), que fecham a política de retenção do [ADR-0019](../../../../adr/0019-retencao-e-dados-sensiveis.md).
- Playbook de incidentes, responsável e notificação à ANPD (JUR-16).

## Pronto quando

Detalha a parte do MS-38 no critério "PROJ-3b pronto" do [roadmap](../../../roadmap.md#proj-3-console-novo--piloto). Tudo abaixo vale antes do go-live da clínica piloto.

- Os runbooks R1 a R4 e R6 a R8 estão escritos em `docs/runbooks/` ([Runbooks](../../../../04-infra/observabilidade.md#runbooks)). É a parte do PRD 12.3 que tem serviço no Piloto; o R5 (campanha) é do P1 ([MS-54](../../5-p1/proj-5a-campanhas-meta/ms-54-insights-e-atribuicao.md)). O R11 também está escrito, se o ACE-42 for aceito.
- O procedimento de reset de MFA pela operação está escrito em `docs/runbooks/`.
- O restore do Cloud SQL foi testado contra RPO 5 min (PITR) e RTO 1 h e está documentado (NFR-09, VAL-32).
- O runbook de restore foi ensaiado com tempo por passo, e a soma dos tempos cabe no RTO de 1 h (VAL-57).
- A HA regional do Cloud SQL de prod está ligada a partir do go-live (DEC-05; NFR-01, NFR-09). A meta de disponibilidade do NFR-01 é medida em produção, em janela de 30 dias, pelo SLO declarado no MS-07 ([SLOs](../../../../04-infra/observabilidade.md#slos)), e não entra neste critério.
- Se o ACE-33 for aceito, o deny period de manutenção do Cloud SQL de prod cobre a semana do go-live da clínica piloto, na data combinada com ela (decidido em 25/11/2026).
- O failover foi medido sem perda de task nem de realtime (VAL-52, VAL-58).
- O teste de carga cobriu as filas e a justiça entre clínicas (etapa do go-live do VAL-53; VAL-54 a, c e d). O p95 da primeira resposta das clínicas fora da rajada continua abaixo de 15 s (critério do VAL-54).
- I/O do disco, espera de commit e lock de migração foram medidos (VAL-55).
- A quota de LLM do primário e do secundário é compatível com o pico (VAL-59, medida no MS-16).
- O paging do P1 funciona em prod, com ack (DEC-71).
- As demais medições do campo `resolves` estão registradas em [validações](../../../../pendencias/validacoes.md): VAL-38, VAL-48 e VAL-60.
- A revisão jurídica dos três policy packs (CFM, CFO, CFBM) está concluída (JUR-07, DEC-14).
- O piso `when_asked` tem aval jurídico, ou o piso de `agent.persona.ai_disclosure` foi ajustado conforme o parecer (JUR-35, DEC-15).
- A política de retenção está decidida antes do go-live da clínica piloto com dados reais ([ADR-0019](../../../../adr/0019-retencao-e-dados-sensiveis.md); prazos por classe na JUR-12).
- O job de expurgo rodou em modo relatório e gravou linhas em `retention_runs` com `mode = report_only`, sem apagar dado, inclusive para as classes `SANDBOX` e `MÍDIA` (F-PRV-06, mecanismo).
- Com a JUR-12 decidida, os prazos por classe estão aplicados e o expurgo passou a `mode = purge`: uma execução em staging gravou linha em `retention_runs` com `mode = purge` (atribuído na revisão de 24/11/2026).
- Canal, prazo e registro do atendimento de pedido do titular pela operação estão definidos (F-PRV-05 mínimo, JUR-20).
- Em staging, um pedido de eliminação de um contato de teste foi registrado em `data_subject_requests` pela aba Privacidade do admin e a anonimização rodou pela ação da aba, com step-up: o contato ficou com `anonymized_at`, sem nome, sem conteúdo de mensagem e sem notas e, depois da execução seguinte do `retention-purge` em `mode = purge`, sem mídia (objeto apagado do bucket e `purged_at` gravado), e uma mensagem nova do mesmo número criou identidade e contato novos ([`contacts`](../../../../03-arquitetura/modelo-de-dados/crm.md#contacts)). O pedido e a ação estão em `audit_logs` (atribuído na revisão de 24/11/2026).
- DPA do GCP e do provider de LLM, adendo de suboperadores com a clínica piloto, com a lista de subprocessadores (parte da JUR-15), e análise de transferência internacional estão fechados.
- Os hosts de prod respondem no domínio, com certificado gerenciado, e o Cloud Armor está aplicado em prod (decidido em 25/11/2026). As regras OWASP estão em enforce depois de 2 semanas em preview, e o rate limit de sessão e de convite responde 429 acima do limite num teste em prod antes dos dados reais.
- Os serviços de prod têm os mínimos de instância da tabela de [serviços](../../../../04-infra/gcp-topologia.md#cloud-run-serviços) (decidido em 25/11/2026).
- As alert policies do P0 técnico estão aplicadas em prod, cada uma com canal e runbook conferidos, o alerta "Export do banco ausente" está ativo e o dashboard "Por clínica" existe em prod e filtra os indicadores por `tenant_hash`, pronto para o go-live da clínica piloto no [MS-36](ms-36-go-live-da-clinica-piloto.md) (atribuído na revisão de 24/11/2026).
- As pendências do campo `blocked_by` estão resolvidas, e as propostas aceitas estão entregues como descritas nos docs donos.

## Fora do escopo

- Onboarding, piloto em staging com número de teste, controles de ativação (F-IAG-14), treino da equipe e go-live da clínica piloto: [MS-36](ms-36-go-live-da-clinica-piloto.md).
- Fluxo de pedidos do titular no console da clínica (tela Contato, tela Privacidade e item `data_subject_request` da fila de trabalho) e arquivo de exportação por contato gerado pelo sistema, com auditoria (JUR-17), consentimento por finalidade para marketing, testes do modelo de ameaças no CI e termos para clientes novos: [MS-43](../../4-p0-lancamento/proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md), no P0 lançamento.
- Cópia de backup fora da região: reavaliada no PROJ-4 (DEC-73, [MS-43](../../4-p0-lancamento/proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md)). Até lá, o backup fica só em `southamerica-east1` (DEC-35), e a perda da região toda fica sem compromisso de RPO e RTO (NFR-09).
- Runbook R5, campanha excedendo limiar ou métricas defasadas (item 5 do PRD 12.3): o serviço de campanhas só existe no P1; o runbook é escrito no [MS-54](../../5-p1/proj-5a-campanhas-meta/ms-54-insights-e-atribuicao.md), com o sync de gasto e o alerta "Gasto de anúncios" (atribuído na revisão de 24/11/2026).
- Runbook R10, webhook de pagamento ou de termo parado: [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md), no P0 lançamento ([escopo](../../../../00-visao/escopo-e-fases.md)). Runbook R9, voz e ligações (proposta, extra ao PRD 12.3, [Runbooks](../../../../04-infra/observabilidade.md#runbooks); DEC-55, em aberto): a parte de nota de voz é do [MS-47](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-47-nota-de-voz-e-vozes-prontas.md), no P0 lançamento, e a de ligações e clone, do [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md), no P1 (atribuído na revisão de 24/11/2026).
- Runbooks extras da infra que não são o de restore ([Runbooks](../../../../04-infra/observabilidade.md#runbooks)): o de rollback de revisão do Cloud Run é do [MS-03](../../1-fundacao/proj-0-foundation/ms-03-ci-cd.md), e o de rotação de chave KMS e de segredos, do [MS-08](../../1-fundacao/proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md) (atribuído na revisão de 24/11/2026). Aqui entra só o runbook de restore.
- Medição de quota e throughput de LLM (VAL-59): [MS-16](../../2-p0-tecnico/proj-1-core-e-agente/ms-16-evals-do-agente.md), no PROJ-1. Aqui só se confere o resultado contra o pico.
- Etapas seguintes das medições: VAL-53 com render de PDF no [MS-46](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-46-documentos-do-paciente.md) (P0 lançamento) e com ligações no [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md) (P1); VAL-54 item (b) no PROJ-4b, sem milestone. Cada um tem a VAL no `resolves`, e o ID só fecha na última etapa ([validações](../../../../pendencias/validacoes.md); decidido em 25/11/2026).
- Ensaio do VAL-58 em staging: durante o PROJ-3a. Aqui entra a repetição em prod com HA.
- Criação das alert policies de plataforma, das rotas por severidade e do monitor externo: [MS-07](../../1-fundacao/proj-0-foundation/ms-07-observabilidade-base.md). Alert policies de domínio: o milestone de cada módulo (MS-11, MS-13, MS-20, MS-21). Aqui entram a aplicação em prod, a revisão e o alerta do export. Recalibração dos limiares: depois de 30 dias de produção, fora deste milestone.
- Job, cron e bucket do export lógico, backups automáticos, PITR e registro do domínio provisório: [MS-02](../../1-fundacao/proj-0-foundation/ms-02-infra-gcp-com-terraform.md).
- Sweeper, DLQ e replay: [MS-06](../../1-fundacao/proj-0-foundation/ms-06-outbox-filas-e-jobs-agendados.md). Limites de envio da Meta: [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md).
- Escrita dos três policy packs: [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md). Aqui entra só a revisão jurídica.
- Eliminação do tenant encerrado (`tenants.erasure_due_at`: exportação e apagamento em ordem de dependência, [Retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção)): [MS-43](../../4-p0-lancamento/proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md), no P0 lançamento (atribuído na revisão de 24/11/2026). O expurgo que apaga (`mode = purge`) é ligado neste milestone, depois de a JUR-12 fixar os prazos (ver Entregas).
- Kill switch `global` de `agent` e de `all_outbound`, usado no passo "Reconciliar antes de despausar" do [runbook de restore](../../../../04-infra/observabilidade.md#restore-do-cloud-sql): mecanismo e função `platform_set_global_kill_switch()` no [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md) (atribuído na revisão de 24/11/2026). Aqui ele é usado no drill.
