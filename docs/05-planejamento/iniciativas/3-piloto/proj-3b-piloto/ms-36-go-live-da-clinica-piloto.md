---
id: MS-36
kind: milestone
title: Go-live da clínica piloto
status: planned
project: PROJ-3b
initiative: INI-3
depends_on:
  - MS-16
  - MS-20
  - MS-24
  - MS-31
  - MS-32
  - MS-33
  - MS-38
soft_depends_on:
  - MS-91  # tema da marca no piloto em staging; sem a decisão, tema neutro
blocked_by:
  - ACE-23  # configuração da clínica piloto aprovada
  - JUR-21  # aviso a destinatário fora da equipe
  - VER-05  # agenda da clínica para demo e treino
  - JUR-06  # conversas reais anonimizadas no eval da clínica piloto
  - VER-17  # verificação do app OAuth do Google
  - VER-19  # número e app Meta de teste
  - VER-40  # conta Google da clínica e quem autoriza
  - VER-41  # acesso admin ao app Meta e WABA
  - VER-42  # permissões das agendas Google
  - VER-43  # WABA existente e faturamento em BRL
  - VAL-66  # teto de custo diário de LLM do plano interno
  - VAL-32  # restore PITR testado antes do go-live
  - VAL-38  # capacidade e custos calibrados antes do go-live
  - VAL-52  # parada em manutenção e failover do Cloud SQL
  - VAL-53  # carga das filas por classe (etapa do go-live)
  - VAL-54  # p95 das outras clínicas na rajada (a, c, d)
  - VAL-55  # I/O do disco, commit com NOTIFY e lock de migração
  - VAL-57  # drill de restore contra RTO
  - VAL-58  # failover com inbox aberto
  - VAL-60  # carga e borda do webhook e console
resolves:
  - VAL-31  # ensaio em staging com número de teste
  - DEC-16  # baseline do eval medido no piloto em staging
---

# MS-36 Go-live da clínica piloto

Milestone do projeto [PROJ-3b Piloto](README.md), iniciativa [Piloto](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Base |
| Features | F-IAG-14 |
| Requisitos | SYS-CFG-05 (pausa de automações e allowlist), AT-22 (allowlist) |

## Objetivo

Colocar a clínica piloto no ar na plataforma nova, atendendo pacientes reais pelo console e pelo agente. Ela entra como qualquer cliente, pelo onboarding assistido pela operação e com a configuração feita do zero, sem migração de dados da v0 ([ADR 0021](../../../../adr/0021-sem-migracao-da-v0.md)). É o último passo do PROJ-3 e da iniciativa Piloto: vem depois do agente, da agenda, do console e do admin prontos (P0 técnico), e a prontidão operacional e jurídica do [MS-38](ms-38-prontidao-operacional-e-juridica.md) vem antes do go-live ([escopo, Piloto](../../../../00-visao/escopo-e-fases.md#piloto-roadmap-proj-3b)).

## Entregas

- Controles de ativação no sistema novo (F-IAG-14, [catálogo](../../../../02-requisitos/catalogo-de-features/agente-de-ia.md); SYS-CFG-05, [PRD 3.1](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#31-identity-tenancy-e-configuração)): pausa de automações por tenant e allowlist de teste do agente. Têm feature própria no catálogo, na fase Piloto (DEC-46, 10/11/2026), e foram aceitos em ACE-16 (10/11/2026). São controles operacionais: valem na hora, fora da publicação. Detalhe em [agent-runtime, controles de ativação](../../../../03-arquitetura/agent-runtime.md#controles-de-ativação).
  - Pausa de automações: `kill_switches` com `target = automations` e escopo `tenant`. Os `scheduled_jobs` não executam e o agente não é afetado ([modelo de dados](../../../../03-arquitetura/modelo-de-dados/configuracao-da-clinica.md#kill_switches)).
  - Allowlist de teste: tabela [`test_allowlist_entries`](../../../../03-arquitetura/modelo-de-dados/configuracao-da-clinica.md#test_allowlist_entries), com as identidades que passam pelo agente quando o kill switch do agente está ligado no tenant ou no canal. Só vale com pelo menos uma entrada sem `removed_at`, não tem estado próprio, o kill switch `global` sempre vence, e `all_outbound`, `automations` e `ai_mode = paused` não são afetados (decidido em 25/11/2026). Vazia por padrão; toda alteração grava `audit_logs`. Serve para restringir o agente a números de teste antes de abrir para todos os pacientes. Como a tabela nasce depois da rotina de anonimização do contato do [MS-38](ms-38-prontidao-operacional-e-juridica.md), este milestone acrescenta à rotina o passo que apaga as entradas das identidades do contato ([`contacts`](../../../../03-arquitetura/modelo-de-dados/crm.md#contacts); atribuído na revisão de 24/11/2026).
  - Checagem: os controles são conferidos na pré-checagem do turno do agente (passo 4 do pipeline), no handler de `scheduled_jobs` e no `message-send` ([agent-runtime](../../../../03-arquitetura/agent-runtime.md#controles-de-ativação)).
  - Tela: os dois aparecem na rota `/agent` do console, junto da pausa do agente por clínica e por canal, que é do MS-32 (atribuído na revisão de 24/11/2026) ([mapa de rotas](../../../../03-arquitetura/ux-e-interface/mapa-de-rotas.md#console-da-clínica)). A parte do F-IAG-14 nessa tela é deste milestone; o [MS-32](../../2-p0-tecnico/proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md) a deixa fora do escopo dele.
- Onboarding da clínica piloto pelo fluxo assistido do MS-33, com o checklist e as etapas de ativação em `/setup/*` (F-ONB-02, [catálogo](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md#onboarding-onb)), que impede ligar o agente sem agenda, WhatsApp e teste:
  - Cadastro da clínica pela operação.
  - Assinatura da clínica piloto ativada sem checkout: a operação marca a conta como cortesia na área admin do MS-33 (F-OPS-01), único modo de assinatura fora do Asaas entregue antes do P0 lançamento. Com o WhatsApp conectado, é o que leva o tenant a `active` (SYS-ID-04, DEC-07; [estados](../../../../03-arquitetura/modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma)), porque o checkout só chega no [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md) (atribuído na revisão de 24/11/2026).
  - Configuração do zero no console, publicada e aprovada pela clínica (ACE-23): persona e policy, serviços e durações, `service_ids` por profissional, IDs de agenda, endereço e unidades, etapas do funil. A operação edita e publica em nome da clínica, com acesso escopado e auditado (F-OPS-04, [catálogo](../../../../02-requisitos/catalogo-de-features/configuracao-da-clinica.md)); etapas de rascunho, candidato e publicação em [ciclo de vida](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md). Destinatário de aviso que não é usuário da equipe (plantão ou terceiro) depende da base legal da JUR-21 ([pendências jurídicas](../../../../pendencias/juridico.md)).
  - Conexão do WhatsApp. A clínica piloto fica no modelo A, app por clínica (DEC-31, 10/11/2026; [ADR 0013](../../../../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md#parte-2-modelo-para-novas-clínicas)). Exige acesso admin ao app Meta e à WABA da clínica piloto (dependência do roadmap; VER-41 em [verificações](../../../../pendencias/verificacoes.md)).
  - OAuth do Google feito por alguém da clínica, com data e pessoa combinadas antes ([R-18](../../../riscos.md#registro); quem autoriza: VER-40). Sem conexão, o agente não agenda e o go-live é adiado, não feito pela metade. O app OAuth do Google publicado e verificado para os escopos de Calendar é gate do go-live ([PRD 12.3](../../../../02-requisitos/system-prd/12-operacao-e-observabilidade.md#123-manual-runbooks-indispensáveis); VER-17, [R-20](../../../riscos.md#registro)).
- Eval da clínica piloto rodado antes de ligar o agente, com a suíte e o gate do [MS-16](../../2-p0-tecnico/proj-1-core-e-agente/ms-16-evals-do-agente.md) ([evals e promotion gates](../../../../03-arquitetura/agent-runtime.md#evals-e-promotion-gates)). O gate é o do MS-16. O dataset deste eval inclui os casos reais anonimizados e autorizados (JUR-06, em [jurídico](../../../../pendencias/juridico.md)), que não são condição do MS-16 (decidido em 25/11/2026).
- Tema da marca aplicado no console antes do início do piloto em staging, se a marca estiver decidida até lá (DEC-03, [MS-91](../../1-fundacao/proj-0d-design-do-produto/ms-91-decisao-de-marca.md)) (atribuído na revisão de 24/11/2026). É trabalho de dev no app `web`, sem alterar componente: os valores do arquivo de tema (`theme.css`, criado no [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md) com o tema neutro) passam a ser os do tema da marca especificado no [MS-93](../../1-fundacao/proj-0d-design-do-produto/ms-93-design-system-e-identidade-visual.md), e nome e logotipo entram pela configuração e pelo arquivo de tema ([identidade visual](../../../../03-arquitetura/ux-e-interface/design-system.md#identidade-visual), [ADR 0005](../../../../adr/0005-codinome-neutro.md)). O script de contraste do CI roda sobre o tema novo ([Fundações](../../../../03-arquitetura/ux-e-interface/design-system.md#fundações)). Sem a decisão, o piloto e o go-live seguem com o tema neutro ([R-24](../../../riscos.md#registro)).
- Piloto em staging com número de teste, antes do go-live (VAL-31): login, conversa, agendamento, handoff e injeção de falhas: no mínimo Google Calendar fora, LLM primário fora, webhook atrasado e worker reiniciado, conferidos contra os runbooks do [MS-38](ms-38-prontidao-operacional-e-juridica.md) (decidido em 25/11/2026). Duração mínima e critério de saída ainda a definir (VAL-41). Inclui conferir, com conta externa, que o token do Google segue válido depois de 7 dias (VER-17). Contas de teste em [ambientes e deploy](../../../../04-infra/ambientes-e-deploy.md#contas-de-teste-dos-providers).
- Baseline das métricas de eval medido no piloto em staging. Dele saem as metas numéricas e a margem de regressão do gate de promoção, que a engenharia propõe e o dono aceita (DEC-16; [PRD 7.4](../../../../02-requisitos/system-prd/07-agent-runtime.md#74-eval-framework-e-promotion-gates)).
- Teste do tenant de demonstração por uma pessoa da clínica piloto, antes do go-live. O tenant de demonstração é próprio, em staging: a operação o cria na área admin do [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md), configura como a clínica piloto, com contatos e dados fictícios, a agenda Google de teste e o número de teste do WhatsApp, e convida a pessoa da clínica. É separado do tenant demo do seed, que não toca nele, e é o mesmo do ensaio em staging (VAL-31) e do treino por papel ([Seeds](../../../../04-infra/ambientes-e-deploy.md#seeds); decidido em 25/11/2026). Ela executa as tarefas do dia a dia, e as dificuldades viram ajuste de UX e de material ([R-22 e R-23](../../../riscos.md#registro)).
- Treino da equipe da clínica piloto por papel, antes do go-live (decidido em 25/11/2026): roteiro por papel (`owner`, `staff`) escrito a partir dos [fluxos críticos](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md) e da lista de tarefas feitas sem ajuda do [roadmap](../../../roadmap.md#proj-3-console-novo--piloto), ministrado pela operação no [tenant de demonstração](../../../../04-infra/ambientes-e-deploy.md#seeds) e ajustado pelo teste da pessoa da clínica ([R-22 e R-23](../../../riscos.md#registro)). O roteiro é genérico, sem dado da clínica, e serve às clínicas seguintes.
- MFA da equipe no go-live (DEC-72, decidido em 25/11/2026; [segurança, MFA](../../../../03-arquitetura/seguranca-e-lgpd.md#mfa)): cada pessoa da clínica piloto com papel `staff` cadastra o segundo fator (TOTP) antes do go-live e entra com ele desde o primeiro dia em produção. O `owner` também cadastra o segundo fator no primeiro acesso ([fluxo 1](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#1-cadastro-self-service-até-a-primeira-conversa-no-simulador)). É entrega operacional, sem código: a regra na `api` é do [MS-04](../../1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md) e as telas, do [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md) (atribuído na revisão de 24/11/2026).
- Go-live: clínica piloto no ar na plataforma nova, em data combinada com ela (dependência do roadmap), com os controles de ativação usados para ligar o agente.
- Suporte reforçado nos 7 dias seguintes ao go-live, pela operação: canal direto com a equipe da clínica e acompanhamento diário do dashboard "Por clínica" do [MS-38](ms-38-prontidao-operacional-e-juridica.md) (mitigação do [R-22](../../../riscos.md#registro); decidido em 25/11/2026). É entrega operacional, sem item no Pronto quando.

## Pronto quando

Parte do MS-36 no critério "PROJ-3b pronto" do [roadmap](../../../roadmap.md#proj-3-console-novo--piloto), que fecha o PROJ-3 e a iniciativa Piloto. Em divergência, vale o roadmap.

- Com o kill switch do agente ligado no tenant ou no canal e a allowlist de teste com pelo menos uma entrada ativa, o agente só responde aos números da lista, e o inbound dos demais vira handoff; com o kill switch global ligado, nem os números da lista são atendidos (AT-22, parte da allowlist, [PRD 13.1](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#131-matriz-mínima); SYS-CFG-05).
- Com a pausa de automações ligada no tenant, os `scheduled_jobs` não executam e o agente segue respondendo (F-IAG-14, [agent-runtime](../../../../03-arquitetura/agent-runtime.md#controles-de-ativação)).
- Toda alteração da allowlist de teste aparece em `audit_logs`.
- O piloto em staging com número de teste rodou login, conversa, agendamento, handoff e injeção de falhas (Google Calendar fora, LLM primário fora, webhook atrasado, worker reiniciado), e a VAL-31 está respondida.
- Se a marca estava decidida no início do piloto em staging (DEC-03), o console em staging usa o tema da marca e o script de contraste dos pares de token passa no CI com ele; se não, o piloto e o go-live seguiram com o tema neutro (critério "PROJ-3b pronto" e critério de pronto b do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto)).
- O baseline das métricas de eval foi medido no piloto em staging e a proposta de metas numéricas e de margem foi entregue ao dono (DEC-16). O go-live não espera as metas.
- A configuração da clínica piloto está publicada e aprovada por ela, e o eval foi rodado antes de ligar o agente, com os casos reais anonimizados e autorizados no dataset (ACE-23, JUR-06).
- WhatsApp conectado e agenda Google conectada por alguém da clínica, com a verificação do app OAuth do Google concluída (dependência do roadmap).
- Com o número real da clínica piloto, o app Meta dela está inscrito no webhook da WABA pelo procedimento do [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md) (L22), e o `webhooks` resolve a conta `own_app` dela e valida a assinatura (decidido em 25/11/2026).
- Antes do go-live, uma pessoa da clínica piloto testou o tenant de demonstração e a equipe foi treinada por papel com o roteiro.
- Toda pessoa com papel `staff` na clínica piloto tem o segundo fator cadastrado antes do go-live (DEC-72) (atribuído na revisão de 24/11/2026).
- O tenant da clínica piloto tem a assinatura cortesia no [plano interno](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#plano-interno-antes-da-dec-19) (DEC-75, decidida em 25/11/2026), e a VAL-66 está respondida, com o valor de `limit.llm_cost_daily_micros` registrado (atribuído na revisão de 24/11/2026).
- O tenant da clínica piloto está em `active`, com WhatsApp conectado e assinatura cortesia marcada pela operação, e a marcação aparece em `audit_logs` (SYS-ID-04; detalha "Clínica piloto no ar" do roadmap; atribuído na revisão de 24/11/2026).
- A clínica piloto está no ar na plataforma nova.
- Depois do go-live, a equipe faz sem ajuda: atender, assumir e devolver, agendar e remarcar, mover no funil e confirmar presença.

## Fora do escopo

- Migração de dados da v0: não existe ([ADR 0021](../../../../adr/0021-sem-migracao-da-v0.md)). O desligamento da v0 fica fora deste plano, e as clínicas da v0 entram depois pelo mesmo onboarding ([escopo](../../../../00-visao/escopo-e-fases.md#piloto-roadmap-proj-3b)).
- Runbooks, alertas de produção, dashboard "Por clínica", restore testado, HA regional do Cloud SQL, testes de carga e de failover, revisão dos policy packs, retenção e DPAs: [MS-38](ms-38-prontidao-operacional-e-juridica.md). O go-live espera por eles (dependências no frontmatter).
- Kill switch do agente por tenant e por canal, com a parte do kill switch do AT-22 (F-IAG-12), e o bloqueio de todo outbound (`all_outbound`) com o escopo `global`: [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md). A tela de pausa por clínica e por canal em `/agent` é do [MS-32](../../2-p0-tecnico/proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md) e o kill switch na aba Agente do admin, do [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md) (atribuído na revisão de 24/11/2026); o bloqueio de todo o envio automático do tenant fica nas mesmas duas telas, e o escopo `global` é ligado pela função `platform_set_global_kill_switch()` do MS-10 (decidido em 25/11/2026). Pausa do agente por conversa: [MS-12](../../2-p0-tecnico/proj-1-core-e-agente/ms-12-conversation-store-e-buffer.md).
- Suíte de eval e gate de promoção: [MS-16](../../2-p0-tecnico/proj-1-core-e-agente/ms-16-evals-do-agente.md). Aqui a suíte é usada.
- Área admin, fluxo de onboarding assistido, checklist e etapas de ativação (`/setup/*`), estado do tenant, regra de ativação e assinatura cortesia: [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md).
- Checkout e cobrança da assinatura pelo Asaas: [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md), no P0 lançamento (DEC-46). Até lá a conta da clínica piloto fica marcada como cortesia (atribuído na revisão de 24/11/2026).
- Provider do Google Calendar e fluxo de conexão: [MS-20](../../2-p0-tecnico/proj-2-agenda-e-crm/ms-20-google-calendar-provider.md). A submissão da verificação do app OAuth é feita no PROJ-1, no projeto, sem milestone ([PROJ-1](../../2-p0-tecnico/proj-1-core-e-agente/README.md#critério-de-pronto-sem-milestone)); aqui a verificação concluída é gate do go-live (Entregas).
- Onboarding self-service ([MS-40](../../4-p0-lancamento/proj-4a-self-service/ms-40-onboarding-self-service.md)) e conexão por Embedded Signup, modelo B ([MS-41](../../4-p0-lancamento/proj-4a-self-service/ms-41-embedded-signup-e-tech-provider.md)): P0 lançamento.
- Decisão de marca: [MS-91](../../1-fundacao/proj-0d-design-do-produto/ms-91-decisao-de-marca.md), com prazo no início do piloto em staging (DEC-03, em aberto). Sem ela, o piloto e o go-live seguem com o tema neutro ([R-24](../../../riscos.md#registro)). Especificação do tema da marca (valores do tema, pares AA): [MS-93](../../1-fundacao/proj-0d-design-do-produto/ms-93-design-system-e-identidade-visual.md). Aqui entra só a aplicação no console. Se a DEC-03 fechar depois do início do piloto em staging, a aplicação passa para o [MS-40](../../4-p0-lancamento/proj-4a-self-service/ms-40-onboarding-self-service.md), antes da abertura ao público (atribuído na revisão de 24/11/2026).
- Regra de MFA por papel na `api` (obrigatório para `owner` e `staff`) e mecanismo do reset de MFA pela operação: [MS-04](../../1-fundacao/proj-0-foundation/ms-04-auth-e-rbac.md). Telas `/mfa` e Meu perfil: [MS-30](../../2-p0-tecnico/proj-3a-console-novo/ms-30-console-next-js-base.md). Reset de MFA na área admin: [MS-33](../../2-p0-tecnico/proj-3a-console-novo/ms-33-admin-da-plataforma-e-estado-do-tenant.md) (atribuído na revisão de 24/11/2026).
