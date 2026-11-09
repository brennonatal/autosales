# Estratégia de migração

Como sair do Glow Hub (v0: Supabase + n8n + painel Lovable) e levar cada clínica para a plataforma nova no GCP sem parar o atendimento. Decisão registrada em [ADR-0017](../adr/0017-migracao-por-clinica-sem-dual-write.md), [ADR-0018](../adr/0018-substituicao-do-n8n.md) e [ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md). O passo a passo da virada está em [cutover-por-clinica.md](cutover-por-clinica.md) e a transformação dos dados em [mapeamento-de-dados.md](mapeamento-de-dados.md).

A plataforma nova é feita do zero: modelo de dados, interface, configuração e agente ([ADR-0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Por isso a migração é uma **importação**, não um porte:

| A v0 serve como | Na migração |
|---|---|
| Piso de features | Toda capacidade que a clínica usa hoje existe no novo, redesenhada. A [checagem de paridade](#checagem-de-paridade) compara resultado, não tela |
| Fonte de dados | O ETL lê a v0 e escreve no [Modelo de dados](../03-arquitetura/modelo-de-dados.md) novo. O modelo não ganha coluna nem estado para a v0. O que não tem destino vira [perda documentada](mapeamento-de-dados.md#perdas-da-importação), aceita pela clínica |
| Lições | Incidentes e armadilhas viram casos de eval e itens de checagem ([Operação e lições](../01-estado-atual/operacao-e-licoes.md)) |

A equipe de cada clínica passa a usar uma interface nova, com outra navegação, outros nomes e outras telas ([UX e interface](../03-arquitetura/ux-e-interface.md)). Treinamento e adaptação fazem parte da migração ([Mudança para as equipes](#mudança-para-as-equipes-das-clínicas)).

Tudo neste documento é **proposta**, exceto o que vem marcado como estado atual (fonte: repositório privado glow-hub-docs).

## Ponto de partida

| Item | Estado atual | Fonte |
|---|---|---|
| Clínicas em produção | 2 (desde 07/07/2026 e 27/10/2026), cada uma com agente próprio | `docs/04-agentes/clinicas.md` |
| Canal | WhatsApp Cloud API. App da Meta, WABA e System User próprios por clínica. Webhook aponta para o WhatsApp Trigger do workflow da clínica no n8n | `docs/02-arquitetura/whatsapp-cloud-api.md` |
| Agente | Um workflow n8n por clínica (OpenAI, buffer Redis, memória Postgres), numa instância n8n compartilhada com outros clientes | `docs/02-arquitetura/n8n.md` |
| Dados | Supabase Postgres `sa-east-1`, RLS por `clinic_id`, bucket privado `wa-media` | `docs/02-arquitetura/banco-de-dados.md` |
| Rotinas | pg_cron chamando edge functions. Só `send-nudges` e `send-followups` enviam WhatsApp ao paciente (ver [guarda](#f0-preparação)) | `docs/03-operacao/rotinas-automaticas.md` |
| Agenda | Google Calendar acessado pelo n8n, com credencial OAuth por clínica. Workflow de sync por clínica recebe mudanças do Google Agenda e grava no Supabase | `docs/02-arquitetura/integracoes.md`, `docs/02-arquitetura/n8n.md` |

Detalhes do as-is: [arquitetura-atual.md](../01-estado-atual/arquitetura-atual.md) e [dados-atuais.md](../01-estado-atual/dados-atuais.md).

## Princípios

1. **Construção em paralelo.** A plataforma nova nasce ao lado da atual, em projetos GCP próprios. Nada do sistema atual é reaproveitado em runtime.
2. **Sem dual-write.** Em cada instante, uma clínica é atendida por um único sistema.
3. **Virada por clínica.** O webhook é configurado no app da Meta de cada clínica. Trocar a URL desse app move só aquela clínica.
4. **Rollback barato.** Voltar é republicar a versão anterior do workflow da clínica, que recria a assinatura de webhook apontando para o n8n. O sistema atual fica intacto até o desligamento.
5. **Dados por importação, não por sincronização.** Snapshot completo antes, recarga do tenant na janela, conferência por contagem.
6. **O ETL se adapta ao modelo novo.** Nenhuma tabela, coluna, status ou nome da v0 entra no modelo para facilitar a carga. Perdas são registradas em `migration.losses` e aceitas pela clínica antes do cutover.
7. **IDs novos e determinísticos.** Nenhum UUID da v0 é reaproveitado. Toda linha importada recebe UUIDv7 determinístico (tempo do `created_at` de origem), e `migration.id_map` liga origem e destino. O ETL fica idempotente e a conferência continua direta ([regras do ETL](mapeamento-de-dados.md#regras-gerais-do-etl)).
8. **Paridade de capacidade.** A clínica faz no novo tudo o que faz hoje, por outro caminho. Tela, rota, nome e fluxo podem mudar ([checagem de paridade](#checagem-de-paridade)).

## Por que sem dual-write

| Motivo | Detalhe |
|---|---|
| Um número só pode ter um atendente automático | Dois agentes no mesmo número responderiam em duplicidade. O webhook da Meta aponta para uma URL por app |
| Modelos de dados diferentes | O modelo novo foi desenhado do zero, com as state machines do PRD. Escrever nos dois exigiria tradução bidirecional sem equivalência exata e sem destino para parte dos campos (ver [mapeamento-de-dados.md](mapeamento-de-dados.md)) |
| Conflitos sem dono | Edição no painel antigo e no novo ao mesmo tempo não tem regra de resolução |
| Volume pequeno | Duas clínicas. Uma janela curta por clínica custa menos do que manter sincronização |
| Fonte comum já existe | O Google Agenda é compartilhado pelos dois sistemas. Agendamentos sobrevivem a um rollback mesmo sem cópia reversa |

## Fases

```mermaid
flowchart LR
  F0[F0 Preparação] --> F1[F1 Construção em paralelo]
  F1 --> F2[F2 Piloto em staging]
  F2 --> F3a[F3 Cutover clínica 1]
  F3a --> F3b[F3 Cutover clínica 2]
  F3b --> F4[F4 Observação]
  F4 --> F5[F5 Desligamento]
  F3a -. rollback .-> F2
  F3b -. rollback .-> F3a
```

Datas e dependências de épicos ficam em [roadmap.md](../06-planejamento/roadmap.md) e [epicos.md](../06-planejamento/epicos.md).

### F0. Preparação

Objetivo: saber exatamente o que existe e preparar o sistema atual para a virada.

| Atividade | Saída |
|---|---|
| Inventário do schema real (dump de estrutura do Supabase), comparado com `banco-de-dados.md` | Lista de colunas por tabela anexada ao [mapeamento-de-dados.md](mapeamento-de-dados.md) |
| Valores distintos de campos de status, papéis, planos e etiquetas (`conversations.status`, `tags`, `appointments.status`, `profiles.role`, `opportunities.status`, `clinics.plan`, estágios de funil por clínica) | Tabelas de conversão sem lacunas |
| Itens bloqueantes do mapeamento: `wamid` em `messages`, marcadores de lembrete e follow-up, critério de autoria das mensagens de rotina, implementação de `mark-lost-inactive` | Respostas registradas no mapeamento |
| Contagem de linhas por clínica e tamanho do bucket `wa-media` | Base para estimar a janela e validar o ETL |
| Fechar os itens "a decidir" do mapeamento que bloqueiam o ETL (CPF/RG, campos de cadastro, estágios customizados, de-para de plano, `appointments.service_id`, base legal dos contatos importados pela D3) | Decisões em [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) e no mapeamento |
| Levantar com cada clínica quais capacidades da v0 ela usa de fato (IDs da [matriz de paridade](../02-requisitos/matriz-de-paridade.md)) | Perfil de uso da clínica, base da [checagem de paridade](#checagem-de-paridade) e do treinamento |
| Montar a [lista de perdas](mapeamento-de-dados.md#perdas-da-importação) de cada clínica com as contagens reais | Lista para aceite da clínica |
| Preparação do legado: guarda "clínica migrada" (ver abaixo) e bloqueio do painel antigo por clínica | Deploy no Supabase e procedimento testado |
| Confirmar, no código do nó na versão do n8n em uso, como o WhatsApp Trigger usa o App Secret | Registro no glow-hub-docs |
| Rotacionar o App Secret já exposto ([rotação de credenciais](#rotação-de-credenciais)) | Pendência 1 do `SECURITY.md` fechada para esse segredo |
| Comunicar a regra de [congelamento](#congelamento-de-mudanças-no-n8n), que vale a partir da saída da F0 | Regra registrada no glow-hub-docs |

Critério de saída: inventário completo, mapeamento sem "a decidir" bloqueante, perfil de uso e lista de perdas de cada clínica montados, guarda em produção e desligada para as duas clínicas.

**Guarda "clínica migrada".** As rotinas do pg_cron rodam para todas as clínicas. Congelar o workflow do n8n não as interrompe. Proposta: uma coluna ou entrada de configuração (`migrated_at`) que faz cada uma pular a clínica e registrar no log que pulou.

| Rotina | Efeito hoje | Por que precisa da guarda | Teste |
|---|---|---|---|
| `send-nudges` | Envia lembrete em texto ao paciente, na janela de 24h | Lembrete duplicado | `?dry=1` |
| `send-followups` | Envia follow-up por template ao paciente | Follow-up duplicado | `?dry=1` |
| `create-reminder-tasks` | Cria tarefas do painel D-1, sem envio | Tarefas no painel antigo sem uso | Log de clínicas puladas |
| `kpi-alert-check` | Alerta de taxa de confirmação para a equipe da clínica (`handoff_notify_phone`, [dados-atuais.md](../01-estado-atual/dados-atuais.md)) | Alerta calculado sobre dados parados | Log de clínicas puladas |
| `mark-lost-inactive` | Marca conversa como perdida após 5 dias sem resposta ao follow-up, sem envio. Aparece só como job do pg_cron; implementação a confirmar na F0 | Altera status no Supabase, o que afeta um rollback | Log de clínicas puladas |

Fonte: `rotinas-automaticas.md` e `edge-functions.md`. Só `send-nudges` e `send-followups` aceitam `?dry=1`.

### F1. Construção em paralelo com paridade

Objetivo: a plataforma nova cobre toda capacidade que as clínicas usam hoje, com o desenho novo e os controles do PRD.

| Atividade | Referência |
|---|---|
| Foundation, core da clínica, agenda e CRM, WhatsApp, console | Milestones M0d a M3a do [roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-milestones-e-migração) e [epicos.md](../06-planejamento/epicos.md) |
| Features do catálogo que cobrem os itens com fase alvo "Paridade" | [Checagem de piso](../02-requisitos/catalogo-de-features.md#checagem-de-piso) e [matriz-de-paridade.md](../02-requisitos/matriz-de-paridade.md) |
| Preparação do M3b, antes da F2 ([roadmap](../06-planejamento/roadmap.md#visão-geral)): tela de importação na área da operação (F-OPS-08) e job de ETL | [UX e interface](../03-arquitetura/ux-e-interface.md), [catálogo](../02-requisitos/catalogo-de-features.md#administração-da-plataforma-ops) |
| Rascunho de configuração de cada clínica importado pelo modo `config` em produção e reescrito (persona, policy, `knowledge`, `handoff`), depois da preparação do M3b e antes do T-7 | [Configurações, importação da v0](../03-arquitetura/configuracoes.md#importação-da-v0), [modos](mapeamento-de-dados.md#modos). Conteúdo dos prompts: repositório privado glow-hub-docs (`docs/04-agentes/`) |
| Material de treinamento por papel e guia "onde ficou cada coisa" | [Mudança para as equipes](#mudança-para-as-equipes-das-clínicas) |
| Controles do cutover: kill switch, pausa de automações por tenant, allowlist de teste | [agent-runtime.md](../03-arquitetura/agent-runtime.md#controles-de-ativação) |
| Job de ETL (Cloud Run Job) com o passo global `platform_users` e os modos `config`, `full`, `reload` e `recovery` (preparação do M3b) | [mapeamento-de-dados.md](mapeamento-de-dados.md#modos) |
| Pedido de verificação do app OAuth do Google para os escopos de Calendar, submetido no M1 com nome do app e domínio decididos ou domínio provisório congelado ([R-24](../06-planejamento/riscos.md)); pode levar semanas | [ADR-0014](../adr/0014-calendar-provider-google.md) |
| Suíte de eval do agente com diálogos anonimizados das duas clínicas e os casos de [armadilhas](../01-estado-atual/operacao-e-licoes.md) | `evals/`, [ADR-0012](../adr/0012-provider-de-llm.md) |
| Alertas de agente silencioso, backlog e `needs_reconciliation` | [observabilidade.md](../04-infra/observabilidade.md) |

Critério de saída:
- Toda feature que cobre item "Paridade" da matriz entregue em staging, e o roteiro da [checagem de paridade](#checagem-de-paridade) aprovado para o perfil de uso de cada clínica.
- Preparação do M3b: ETL completo ensaiado contra uma cópia dos dados de produção em banco descartável no projeto `autosales-prod` (dados reais não vão para staging), com contagens batendo.
- Eval de cada persona igual ou melhor que a linha de base do agente atual nos cenários obrigatórios. Zero falha em afirmação falsa de agendamento e em vazamento entre tenants.

### F2. Piloto em staging com número de teste

Objetivo: operar a plataforma nova de ponta a ponta com WhatsApp real, sem paciente real.

- App da Meta, WABA e número de teste da própria plataforma, conectados ao `webhooks` de staging.
- Google Agenda de teste com OAuth pelo fluxo novo, conectado também com uma conta Google externa. Conferir que o token continua válido depois de mais de 7 dias.
- Equipe interna conversa com o agente usando as personas das clínicas sobre dados sintéticos. O ETL do piloto roda sobre dados sintéticos.
- Equipe interna opera o console como a clínica operaria, pelo roteiro da [checagem de paridade](#checagem-de-paridade), cronometrando as tarefas do dia a dia.
- Uma pessoa de cada clínica testa o console num tenant de demonstração em staging (dados sintéticos). Dificuldades viram ajuste de interface ou item do material de treinamento.
- Ensaio completo do [cutover](cutover-por-clinica.md) no ambiente de staging, incluindo o rollback.
- Confirmar o comportamento do WhatsApp Trigger do n8n numa cópia do workflow ligada ao app de teste: validação de assinatura, o que publicar, ativar e desativar fazem com a assinatura de webhook do app.
- Avaliar o override de callback no nível da WABA (`POST /{WABA_ID}/subscribed_apps` com `override_callback_uri`) para o sistema novo. Se funcionar, ida e volta viram uma chamada da Graph API, sem depender do n8n. Confirmar se a remoção da assinatura do app pelo n8n afeta o override.
- Confirmar o que o workflow de sync de agenda faz com eventos criados por outro sistema (`create`, `create_meet`, `busy`).

Critério de saída:
- Pelo menos 2 semanas de piloto sem incidente de severidade alta aberto.
- Runbook de cutover ensaiado uma vez inteiro, com tempos medidos por passo.
- Alertas testados por injeção de falha (webhook parado, provider de LLM fora, token de agenda revogado).
- Import de usuários testado com hashes de contas de teste (import real no projeto de staging).
- Material de treinamento revisado depois do teste com as clínicas.

### F3. Cutover clínica a clínica

Objetivo: mover cada clínica com janela curta e rollback pronto. Runbook em [cutover-por-clinica.md](cutover-por-clinica.md).

Ordem proposta: primeiro a clínica com menor volume e menor impacto comercial; depois a outra, só após a primeira passar pelo período de estabilização (T+7 sem rollback). A escolha final é feita na F0 com as contagens.

Restrições de agenda:
- Não virar uma clínica com campanha temporária ativa no prompt. Campanhas temporárias têm data de reversão registrada (ver glow-hub-docs, `docs/03-operacao/deploy-e-mudancas.md`).
- Janela em horário de baixo movimento, combinada com a clínica, com alguém que tenha acesso à conta Google da agenda.

Critério de saída por clínica: verificação T+1 aprovada, 7 dias sem rollback e equipe executando sozinha as tarefas do roteiro de aceite ([T+7](cutover-por-clinica.md#t7)).

### F4. Observação

Objetivo: confirmar estabilidade com as duas clínicas no sistema novo antes de destruir o caminho de volta.

- Duração proposta: 30 dias após o cutover da última clínica.
- Sistema atual em espera: workflows de SDR do n8n intactos, sem ativar, desativar ou publicar até a F5 (ver [riscos](#riscos-e-rollback)). Sync de agenda desativado desde o T0. Supabase acessível só para a equipe da plataforma. Guarda "clínica migrada" ligada.
- Relatório semanal das clínicas gerado no sistema novo. A projeção é conferida contra `vw_lead_marcos` só para períodos anteriores ao cutover, porque o Supabase deixa de receber dados no T0.
- Fim do período de adaptação das equipes ([Mudança para as equipes](#mudança-para-as-equipes-das-clínicas)).

Critério de saída: nenhum rollback, nenhum incidente de perda de dados além da lista aceita, relatórios semanais consistentes, adaptação encerrada sem pendência de uso aberta, ADR-0019 com política de retenção do backup final aprovada.

### F5. Desligamento

Ordem proposta:

1. Gerar backup final do Supabase (dump lógico + objetos do `wa-media`), cifrado, em bucket do `autosales-prod` em `southamerica-east1`, com retenção definida no ADR-0019.
2. No n8n (instância compartilhada com outros clientes): apagar primeiro as credenciais da Meta usadas pelo WhatsApp Trigger, depois os workflows do Glow Hub, as execuções e as credenciais de Google, Redis, Postgres, OpenAI e a chave service role do Supabase. Conferir no app da Meta de cada clínica que a assinatura de webhook continua apontando para o `webhooks`. A instância n8n e o Railway não são desligados: atendem outros clientes. O workflow `stripe-checkout` (chamado por `planos.tsx`) só sai depois que o checkout estiver no backend novo, se estiver em uso ([EP-37](../06-planejamento/epicos.md)).
3. Descartar o Redis do buffer e as tabelas de memória do agente do Glow Hub.
4. Revogar o que só o legado usa: tokens de System User antigos, `WHATSAPP_TOKEN`, `OPENAI_API_KEY`, chave OpenAI do agente no n8n, `META_ADS_TOKEN` e token de conversões antigo. Inclui as pendências do `SECURITY.md` do glow-hub-docs. Inventário em [mapeamento-de-dados.md](mapeamento-de-dados.md#credenciais).
5. Rotacionar o que o sistema novo usa e passou pelo legado: App Secrets das clínicas e, se o fallback do T0 passo 10 foi usado, o token de System User. Ordem em [rotação de credenciais](#rotação-de-credenciais).
6. Desligar edge functions e pg_cron e excluir o projeto Supabase. Arquivar o projeto Lovable do painel e o projeto Lovable do admin da plataforma (mesmo verbo do EP-37). O código fica como registro do piso de features e das lições, não como referência de porte.
7. Apagar o schema `migration` e o job de ETL, depois do backup final ([Modelo de dados, importação](../03-arquitetura/modelo-de-dados.md#importação-da-v0)).
8. Registrar o desligamento no CHANGELOG.

## Rotação de credenciais

Credenciais da Meta são compartilhadas entre o legado e o sistema novo durante a migração. Toda rotação atualiza no mesmo passo cada consumidor ativo e é testada em cada um. Inventário completo em [mapeamento-de-dados.md](mapeamento-de-dados.md#credenciais).

| Credencial | Consumidores | Quando | Como |
|---|---|---|---|
| App Secret já exposto (uma clínica) | n8n: o WhatsApp Trigger valida `X-Hub-Signature-256` com o segredo da credencial e descarta sem erro o evento cuja assinatura não bate; o mesmo segredo monta o app token que cria a assinatura de webhook (código do nó, `n8n-io/n8n`, a confirmar na F0). Edge functions: a confirmar na F0 | F0, antes de cadastrar no sistema novo | Resetar na Meta e atualizar a credencial do n8n no mesmo passo. Mensagem de teste confirma que o agente responde. Exceção registrada ao congelamento |
| App Secret de cada clínica | Sistema novo (`webhooks`, desde o T-7) e n8n até a F5 | F5, depois de apagar a credencial no n8n | Resetar na Meta e cadastrar o novo em `integration_credentials` (`channel_accounts.app_secret_ref`) logo em seguida. Entre um e outro, o `webhooks` responde erro à assinatura inválida (nunca 200) e a Meta reenvia a entrega. Validar uma assinatura com mensagem de teste |
| Token de System User | Antigo: n8n e edge functions. Novo: sistema novo, desde o T0 | F5 | Antigo revogado. Se o fallback foi usado: gerar novo, cadastrar cifrado, testar envio de template, revogar o antigo |

Enquanto houver rollback possível (até o fim da F4), nenhuma credencial da Meta é rotacionada sem atualizar o n8n e o sistema novo juntos.

## Congelamento de mudanças no n8n

Vale da saída da F0 até o desligamento.

| Permitido | Proibido |
|---|---|
| Correção de incidente que afeta paciente | Funcionalidade nova no fluxo do agente |
| Reversão de campanha temporária na data marcada | Clonar workflow para clínica nova |
| Ajuste de prompt pedido pela clínica, se não puder esperar o cutover | Refatoração de nós ou troca de modelo |
| Rotação de credencial prevista em [rotação de credenciais](#rotação-de-credenciais) | |

Regras:
- Toda mudança permitida entra, no mesmo dia, no rascunho de configuração da clínica no sistema novo e vira caso no dataset de eval (`evals/`). Sem isso a paridade se perde.
- Continua valendo o checklist atual: salvar **e** publicar, conferir `versionId` igual a `activeVersionId` (fonte: `docs/02-arquitetura/n8n.md`).
- Configuração editada pela clínica no painel (horários, lembretes, templates) não é congelada. A diferença contra o rascunho importado é conferida no T-1 e aplicada antes da publicação.
- Clínica nova contratada durante a migração entra direto na plataforma nova, depois da F2. Se isso não for possível, a decisão é registrada como exceção.

O mesmo vale para edge functions e schema do Supabase: só correções e a preparação do legado da F0.

## O que acontece com cada tipo de dado

| Dado | Destino | Como |
|---|---|---|
| Cadastros, conversas, mensagens, agendamentos, funil | Cloud SQL, [modelo novo](../03-arquitetura/modelo-de-dados.md) | Importados com conversão de estrutura e de estados. Modo `config` antes do T-7, ETL `full` em T-1, `reload` e `recovery` em T0. Ver [mapeamento-de-dados.md](mapeamento-de-dados.md#modos) |
| Histórico completo de mensagens | Importado | É a base do histórico nas conversas do console novo e do contexto do agente |
| Configuração da clínica (`agent_configs`, horários, durações, funis, tetos de anúncio) | Rascunho de configuração e registro | Modo `config`, antes do T-7. Vira `config_drafts`, nunca release. Publicado pelo ciclo normal depois da revisão ([Configurações, importação da v0](../03-arquitetura/configuracoes.md#importação-da-v0)) |
| Mídia do bucket `wa-media` | Cloud Storage privado, caminho por tenant | Cópia objeto a objeto com conferência de quantidade e hash calculado no download. Referências em `media_objects` |
| Memória do agente no n8n (Postgres) | Não migrada (proposta) | O runtime novo monta o contexto a partir de `messages` e do estado estruturado da conversa. Conferir na F0 o que a memória guarda além de `messages` (buffer unido, chamadas de ferramenta) antes de descartar |
| Buffer do Redis | Descartado | Efêmero. Esvaziado no congelamento da janela |
| Execuções do n8n | Descartadas no desligamento | Contêm conteúdo de conversa. Não têm valor de produto |
| Usuários (`auth.users`) | Identity Platform + `users`, `memberships` | Import com hash bcrypt, sem reset de senha. [ADR-0009](../adr/0009-identity-platform.md) |
| Tokens por clínica em texto puro | Cifrados com Cloud KMS | Preferência por gerar token novo na janela. [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md) |
| Credencial Google OAuth (no n8n) | Nova conexão | Reconexão pelo fluxo OAuth do sistema novo. Tokens do n8n não são extraídos |
| CPF, RG e tabela legada de leads de uma clínica (`leads_<clinica>`) | Não migrados (proposta) | [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md). Permanecem só no backup final até o fim da retenção |
| Prompts e regras comerciais | Seções `agent.persona`, `agent.policy`, `knowledge`, `handoff` do rascunho | Reescritos pela operação, sem conversão automática, revisados e aprovados pela clínica. Conteúdo fica no repositório privado |
| Campos sem destino no modelo novo | Nenhum | Descartados com regra em `migration.losses` ou em decisão aberta. [Lista de perdas](mapeamento-de-dados.md#perdas-da-importação) |

## Checagem de paridade

Paridade é de capacidade: a clínica consegue fazer no novo o que faz hoje, com resultado igual ou melhor. Tela, rota, nome, número de cliques e fluxo podem mudar. A fonte é a [checagem de piso do catálogo](../02-requisitos/catalogo-de-features.md#checagem-de-piso), que liga cada ID da [matriz de paridade](../02-requisitos/matriz-de-paridade.md) à feature nova que o cobre.

Proposta de execução, por clínica:

| Passo | Quando | Saída |
|---|---|---|
| Perfil de uso: IDs da matriz que a clínica usa de fato | F0 | Lista por clínica |
| Roteiro de aceite: para cada ID usado, a tarefa na v0, a feature nova (`F-*`), o caminho no console novo e o resultado esperado | F1 | Roteiro por clínica, derivado da checagem de piso |
| Execução em staging pela equipe interna | F1, F2 | Cada linha aprovada ou com defeito aberto |
| Execução pela clínica no tenant de demonstração | F2 | Retorno de uso, ajustes no material de treinamento |
| Execução por amostra em produção | T0 passo 15 e T+1 | Registro no runbook |

Casos fixos do roteiro, para toda clínica que usa o funil (FUN-01, FUN-02, D9 da [revisão](../02-requisitos/revisao-do-prd.md#decisões-pendentes-do-dono-do-produto)):

| Caso | Resultado esperado no novo |
|---|---|
| Funil: arrastar card para etapa de estado de agenda | Abre a ação na agenda; o card só muda com a reserva verificada |
| Funil: marcar ganho antes do comparecimento | Recusado com motivo |
| Funil: criar funil sem uma etapa obrigatória | Recusado com a etapa que falta |
| Funil: segunda oportunidade aberta do mesmo contato em outro funil | Recusada; aponta a oportunidade aberta |
| Funil importado: contato com várias oportunidades abertas na v0 | Uma sobrevivente; as demais em notas (`open_opportunity_merge`) |
| Funil importado: funil customizado sem etapa obrigatória | Etapa acrescentada com o nome combinado com a clínica |
| Reativação importada (REL-03, F-AUT-08): contatos com avaliação passada e sem agendamento futuro na v0 | Mesma lista no novo, pela regra de [histórico e reativação](mapeamento-de-dados.md#appointmentsstatus) |

Critério: toda linha do perfil de uso aprovada. Item "Descontinuado" na checagem de piso aparece no roteiro com o motivo, para a clínica saber antes. Feature do catálogo em fase posterior ao cutover que cobre capacidade usada pela clínica bloqueia o cutover dela, salvo aceite registrado.

## Mudança para as equipes das clínicas

A equipe muda de console no T0. Navegação, nomes, telas, estados e fluxos são novos ([UX e interface](../03-arquitetura/ux-e-interface.md)). O paciente não vê diferença de canal: mesmo número, mesma persona, mesmos templates aprovados.

Tudo nesta seção é **proposta**.

**Material**

| Material | Conteúdo | Base |
|---|---|---|
| Guia "onde ficou cada coisa" | Para cada tarefa que a clínica faz hoje, onde ela fica no console novo e o que mudou no resultado. Inclui o vocabulário novo (estados de conversa, agendamento e oportunidade) | Roteiro de aceite, [glossário](../00-visao/glossario.md), [vocabulário de estados](../03-arquitetura/ux-e-interface.md#vocabulário-de-estados) |
| Roteiros por papel | Dono: Agente, Configurações, Resultados, publicação de configuração. Equipe: Hoje, Conversas, Agenda, Contatos, Funil, handoff e devolução ao agente | [Fluxos críticos](../03-arquitetura/ux-e-interface.md#fluxos-críticos) |
| Vídeos curtos por tarefa | Gravados no tenant de demonstração, sem dado real | — |
| Lista de perdas e mudanças de comportamento | O que não veio da v0 e o que funciona diferente (ex.: tarefa D-1 vira item na fila Hoje; etiqueta de status vira estado) | [Perdas da importação](mapeamento-de-dados.md#perdas-da-importação) |

**Treinamento**

| Quando | O quê | Quem |
|---|---|---|
| F2 | Uma pessoa de cada clínica usa o tenant de demonstração e devolve dificuldades | Contato da plataforma com a clínica |
| T-7 a T-1 | Sessão ao vivo por papel no tenant de demonstração, com o roteiro de aceite. Entrega do guia e dos vídeos | Responsável pelo treinamento |
| T0 passo 6 | Login de cada pessoa no console novo da clínica | Equipe da clínica |
| T0 a T+2 | Acompanhamento em tempo real no canal da janela | Executor e responsável pelo treinamento |

**Período de adaptação**

- Do T0 até 30 dias depois (coincide com a F4 para a última clínica).
- Suporte reforçado: canal direto com resposta no horário de atendimento da clínica, checagem diária até T+7 e semanal depois.
- Indicadores acompanhados contra a linha de base da v0, quando houver: tempo até a primeira resposta humana em handoff, handoffs sem responsável, itens vencidos na fila Hoje, agendamentos manuais com erro corrigido depois.
- Dificuldade de uso sem impacto em paciente é corrigida para frente (ajuste de interface ou de material), sem rollback ([critérios](cutover-por-clinica.md#critérios)).
- Retorno das equipes alimenta o backlog de UX.

## Riscos e rollback

Lista consolidada de riscos do projeto: [riscos.md](../06-planejamento/riscos.md). Os específicos da migração:

| Risco | Efeito | Mitigação |
|---|---|---|
| Rotinas antigas continuam rodando para a clínica migrada | Lembrete ou follow-up duplicado ao paciente | Guarda "clínica migrada" (F0). Checagem no T+1 |
| WhatsApp Trigger do n8n regrava a assinatura de webhook ao ativar ou publicar o workflow, ou a remove ao desativar | Mensagens voltam para o n8n ou param de chegar | Depois da troca de URL, não ativar, publicar ou desativar o workflow de SDR da clínica fora do runbook. Apagar a credencial da Meta no n8n antes de desativar. Comportamento confirmado na F2 |
| Rotação de App Secret sem atualizar um dos consumidores | Trigger do n8n descarta eventos sem erro, ou o `webhooks` recusa tudo | [Rotação de credenciais](#rotação-de-credenciais): todos os consumidores no mesmo passo |
| Equipe usa o painel antigo depois da troca | Mensagem ou agendamento só no Supabase | Painel antigo bloqueado no T0 passo 13. `recovery` final no passo 17 |
| Mensagem chega entre o fim do ETL e a troca de URL | Mensagem fora do sistema novo | `recovery` só de inserção depois da troca. Dedup por `provider_message_id` (bloqueante da F0) torna a repetição inofensiva |
| Diferença de comportamento do agente | Resposta errada, agendamento indevido | Eval antes, teste com mensagem real na janela, kill switch do agente (SYS-CFG-05), monitoramento reforçado nas primeiras 48 h |
| Reconexão do Google falha na janela, ou token expira depois | Agente sem agenda | App OAuth verificado e "In production" antes do T-7. Pessoa com acesso à conta Google presente. Sem conexão, abortar antes de trocar a URL |
| Follow-up já enviado no sistema antigo é reenviado pelo novo | Mensagem duplicada | Jobs gerados no fim da janela (T0 passo 18) com os marcadores mais recentes. Handler confere as condições ao executar |
| Agente parado sem ninguém perceber | Leads sem resposta. Já aconteceu de 24 a 26/10/2026 | Alerta de agente silencioso ativo antes do primeiro cutover |
| Dados de paciente em staging | Exposição desnecessária | Ensaios de ETL com dados reais só em banco descartável no projeto de produção. Staging usa dados sintéticos |
| Equipe não se adapta à interface nova | Handoff sem resposta, agendamento manual errado, item da fila esquecido | Treinamento antes do T0, guia "onde ficou cada coisa", fila Hoje e notificações, suporte reforçado no [período de adaptação](#mudança-para-as-equipes-das-clínicas) |
| Capacidade usada pela clínica sem equivalente no novo | Clínica perde um fluxo de trabalho no T0 | [Checagem de paridade](#checagem-de-paridade) pelo perfil de uso da clínica, como pré-requisito do cutover |
| Perda de dado não combinada | Clínica descobre depois que um campo não veio | [Lista de perdas](mapeamento-de-dados.md#perdas-da-importação) aceita antes do T-7. Validação recusa descarte fora da lista |

**Rollback.** Até T+2, rollback técnico, decidido pelo executor. De T+2 até o fim da F4, só rollback excepcional, com aprovação do dono do produto. Em ambos, a clínica volta republicando a versão de rollback do workflow, que recria a assinatura de webhook para o n8n. Passo a passo em [cutover-por-clinica.md](cutover-por-clinica.md#rollback), inclusive desbloqueio do painel antigo e reativação do sync de agenda. Não existe cópia reversa automática de dados: o que foi criado no sistema novo depois da virada é reconciliado no Supabase antes de desligar a guarda. O Google Agenda serve de referência para agendamentos. Por isso a decisão de rollback deve ser tomada cedo, de preferência ainda dentro da janela ou até T+2.
