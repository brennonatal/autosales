# Estratégia de migração

Como sair do Supabase + n8n e chegar à plataforma nova no GCP sem parar o atendimento das clínicas. Decisão registrada em [ADR-0017](../adr/0017-migracao-por-clinica-sem-dual-write.md) e [ADR-0018](../adr/0018-substituicao-do-n8n.md). O passo a passo da virada está em [cutover-por-clinica.md](cutover-por-clinica.md) e a correspondência de dados em [mapeamento-de-dados.md](mapeamento-de-dados.md).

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
5. **Dados por cópia, não por sincronização.** Snapshot completo antes, recarga do tenant na janela, conferência por contagem.
6. **Preservar identificadores.** UUIDs atuais são mantidos nas tabelas novas (`clinic_id` vira `tenant_id`), como exceção registrada à regra de UUIDv7. Linhas derivadas recebem UUIDv5 determinístico. O ETL fica idempotente e a conferência fica direta ([regras do ETL](mapeamento-de-dados.md#regras-gerais-do-etl)).

## Por que sem dual-write

| Motivo | Detalhe |
|---|---|
| Um número só pode ter um atendente automático | Dois agentes no mesmo número responderiam em duplicidade. O webhook da Meta aponta para uma URL por app |
| Modelos de dados diferentes | O schema novo usa as state machines do PRD. Escrever nos dois exigiria tradução bidirecional de status sem equivalência exata (ver [mapeamento-de-dados.md](mapeamento-de-dados.md)) |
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
| Itens bloqueantes do mapeamento: `wamid` em `messages`, marcadores de lembrete e follow-up, tabelas com trigger de `updated_at`, implementação de `mark-lost-inactive` | Respostas registradas no mapeamento |
| Contagem de linhas por clínica e tamanho do bucket `wa-media` | Base para estimar a janela e validar o ETL |
| Fechar os itens "a decidir" do mapeamento que bloqueiam o ETL (CPF/RG, campos de cadastro, estágios customizados) | Decisões em [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md) e no mapeamento |
| Preparação do legado: guarda "clínica migrada" (ver abaixo) e bloqueio do painel antigo por clínica | Deploy no Supabase e procedimento testado |
| Confirmar, no código do nó na versão do n8n em uso, como o WhatsApp Trigger usa o App Secret | Registro no glow-hub-docs |
| Rotacionar o App Secret já exposto ([rotação de credenciais](#rotação-de-credenciais)) | Pendência 1 do `SECURITY.md` fechada para esse segredo |
| Comunicar a regra de [congelamento](#congelamento-de-mudanças-no-n8n), que vale a partir da saída da F0 | Regra registrada no glow-hub-docs |

Critério de saída: inventário completo, mapeamento sem "a decidir" bloqueante, guarda em produção e desligada para as duas clínicas.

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

Objetivo: a plataforma nova faz tudo que as clínicas usam hoje, com os controles do PRD.

| Atividade | Referência |
|---|---|
| Foundation, core da clínica, agenda e CRM, WhatsApp, console | Milestones M0 a M3a do [roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-milestones-e-migração) e [epicos.md](../06-planejamento/epicos.md) |
| Itens com fase alvo "Paridade" | [matriz-de-paridade.md](../02-requisitos/matriz-de-paridade.md) |
| Persona e policy de cada clínica como configuração versionada | [agent-runtime.md](../03-arquitetura/agent-runtime.md). Conteúdo dos prompts: repositório privado glow-hub-docs (`docs/04-agentes/`) |
| Controles do cutover: kill switch, pausa de automações por tenant, allowlist de teste | [agent-runtime.md](../03-arquitetura/agent-runtime.md#controles-de-ativação) |
| Job de ETL (Cloud Run Job) com modos `full`, `reload` e `recovery` | [mapeamento-de-dados.md](mapeamento-de-dados.md#modos) |
| Pedido de verificação do app OAuth do Google para os escopos de Calendar, feito no início da F1 (pode levar semanas) | [ADR-0014](../adr/0014-calendar-provider-google.md) |
| Suíte de eval do agente com diálogos anonimizados das duas clínicas e os casos de [armadilhas](../01-estado-atual/operacao-e-licoes.md) | `evals/`, [ADR-0012](../adr/0012-provider-de-llm.md) |
| Alertas de agente silencioso, backlog e `needs_reconciliation` | [observabilidade.md](../04-infra/observabilidade.md) |

Critério de saída:
- Todos os itens com fase alvo "Paridade" da matriz de paridade entregues em staging.
- ETL completo ensaiado contra uma cópia dos dados de produção em banco descartável no projeto `autosales-prod` (dados reais não vão para staging), com contagens batendo.
- Eval de cada persona igual ou melhor que a linha de base do agente atual nos cenários obrigatórios. Zero falha em afirmação falsa de agendamento e em vazamento entre tenants.

### F2. Piloto em staging com número de teste

Objetivo: operar a plataforma nova de ponta a ponta com WhatsApp real, sem paciente real.

- App da Meta, WABA e número de teste da própria plataforma, conectados ao `webhooks` de staging.
- Google Agenda de teste com OAuth pelo fluxo novo, conectado também com uma conta Google externa. Conferir que o token continua válido depois de mais de 7 dias.
- Equipe interna conversa com o agente usando as personas das clínicas sobre dados sintéticos. O ETL do piloto roda sobre dados sintéticos.
- Ensaio completo do [cutover](cutover-por-clinica.md) no ambiente de staging, incluindo o rollback.
- Confirmar o comportamento do WhatsApp Trigger do n8n numa cópia do workflow ligada ao app de teste: validação de assinatura, o que publicar, ativar e desativar fazem com a assinatura de webhook do app.
- Avaliar o override de callback no nível da WABA (`POST /{WABA_ID}/subscribed_apps` com `override_callback_uri`) para o sistema novo. Se funcionar, ida e volta viram uma chamada da Graph API, sem depender do n8n. Confirmar se a remoção da assinatura do app pelo n8n afeta o override.
- Confirmar o que o workflow de sync de agenda faz com eventos criados por outro sistema (`create`, `create_meet`, `busy`).

Critério de saída:
- Pelo menos 2 semanas de piloto sem incidente de severidade alta aberto.
- Runbook de cutover ensaiado uma vez inteiro, com tempos medidos por passo.
- Alertas testados por injeção de falha (webhook parado, provider de LLM fora, token de agenda revogado).
- Import de usuários testado com hashes de contas de teste (import real no projeto de staging).

### F3. Cutover clínica a clínica

Objetivo: mover cada clínica com janela curta e rollback pronto. Runbook em [cutover-por-clinica.md](cutover-por-clinica.md).

Ordem proposta: primeiro a clínica com menor volume e menor impacto comercial; depois a outra, só após a primeira passar pelo período de estabilização (T+7 sem rollback). A escolha final é feita na F0 com as contagens.

Restrições de agenda:
- Não virar uma clínica com campanha temporária ativa no prompt. Campanhas temporárias têm data de reversão registrada (ver glow-hub-docs, `docs/03-operacao/deploy-e-mudancas.md`).
- Janela em horário de baixo movimento, combinada com a clínica, com alguém que tenha acesso à conta Google da agenda.

Critério de saída por clínica: verificação T+1 aprovada e 7 dias sem rollback.

### F4. Observação

Objetivo: confirmar estabilidade com as duas clínicas no sistema novo antes de destruir o caminho de volta.

- Duração proposta: 30 dias após o cutover da última clínica.
- Sistema atual em espera: workflows de SDR do n8n intactos, sem ativar, desativar ou publicar até a F5 (ver [riscos](#riscos-e-rollback)). Sync de agenda desativado desde o T0. Supabase acessível só para a equipe da plataforma. Guarda "clínica migrada" ligada.
- Relatório semanal das clínicas gerado no sistema novo. A projeção é conferida contra `vw_lead_marcos` só para períodos anteriores ao cutover, porque o Supabase deixa de receber dados no T0.

Critério de saída: nenhum rollback, nenhum incidente de perda de dados, relatórios semanais consistentes, ADR-0019 com política de retenção do backup final aprovada.

### F5. Desligamento

Ordem proposta:

1. Gerar backup final do Supabase (dump lógico + objetos do `wa-media`), cifrado, em bucket do `autosales-prod` em `southamerica-east1`, com retenção definida no ADR-0019.
2. No n8n (instância compartilhada com outros clientes): apagar primeiro as credenciais da Meta usadas pelo WhatsApp Trigger, depois os workflows do Glow Hub, as execuções e as credenciais de Google, Redis, Postgres, OpenAI e a chave service role do Supabase. Conferir no app da Meta de cada clínica que a assinatura de webhook continua apontando para o `webhooks`. A instância n8n e o Railway não são desligados: atendem outros clientes. O workflow `stripe-checkout` (chamado por `planos.tsx`) só sai depois que o checkout estiver no backend novo, se estiver em uso ([EP-37](../06-planejamento/epicos.md)).
3. Descartar o Redis do buffer e as tabelas de memória do agente do Glow Hub.
4. Revogar o que só o legado usa: tokens de System User antigos, `WHATSAPP_TOKEN`, `OPENAI_API_KEY`, chave OpenAI do agente no n8n, `META_ADS_TOKEN` e token de conversões antigo. Inclui as pendências do `SECURITY.md` do glow-hub-docs. Inventário em [mapeamento-de-dados.md](mapeamento-de-dados.md#credenciais).
5. Rotacionar o que o sistema novo usa e passou pelo legado: App Secrets das clínicas e, se o fallback do T0 passo 10 foi usado, o token de System User. Ordem em [rotação de credenciais](#rotação-de-credenciais).
6. Desligar edge functions e pg_cron e excluir o projeto Supabase. Arquivar o projeto Lovable do painel e o projeto Lovable do admin da plataforma (mesmo verbo do EP-37; o código segue como referência do port).
7. Registrar o desligamento no CHANGELOG.

## Rotação de credenciais

Credenciais da Meta são compartilhadas entre o legado e o sistema novo durante a migração. Toda rotação atualiza no mesmo passo cada consumidor ativo e é testada em cada um. Inventário completo em [mapeamento-de-dados.md](mapeamento-de-dados.md#credenciais).

| Credencial | Consumidores | Quando | Como |
|---|---|---|---|
| App Secret já exposto (uma clínica) | n8n: o WhatsApp Trigger valida `X-Hub-Signature-256` com o segredo da credencial e descarta sem erro o evento cuja assinatura não bate; o mesmo segredo monta o app token que cria a assinatura de webhook (código do nó, `n8n-io/n8n`, a confirmar na F0). Edge functions: a confirmar na F0 | F0, antes de cadastrar no sistema novo | Resetar na Meta e atualizar a credencial do n8n no mesmo passo. Mensagem de teste confirma que o agente responde. Exceção registrada ao congelamento |
| App Secret de cada clínica | Sistema novo (`webhooks`, desde o T-7) e n8n até a F5 | F5, depois de apagar a credencial no n8n | Resetar na Meta e cadastrar o novo em `webhook_secret_ref` logo em seguida. Entre um e outro, o `webhooks` responde erro à assinatura inválida (nunca 200) e a Meta reenvia a entrega. Validar uma assinatura com mensagem de teste |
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
- Toda mudança permitida entra, no mesmo dia, no backlog da persona/policy da clínica no sistema novo e vira caso no dataset de eval (`evals/`). Sem isso a paridade se perde.
- Continua valendo o checklist atual: salvar **e** publicar, conferir `versionId` igual a `activeVersionId` (fonte: `docs/02-arquitetura/n8n.md`).
- Configuração editada pela clínica no painel (horários, lembretes, templates) não é congelada: é dado e segue no ETL.
- Clínica nova contratada durante a migração entra direto na plataforma nova, depois da F2. Se isso não for possível, a decisão é registrada como exceção.

O mesmo vale para edge functions e schema do Supabase: só correções e a preparação do legado da F0.

## O que acontece com cada tipo de dado

| Dado | Destino | Como |
|---|---|---|
| Cadastros, conversas, mensagens, agendamentos, funil | Cloud SQL, schema novo | ETL `full` em T-1, `reload` e `recovery` em T0. Ver [mapeamento-de-dados.md](mapeamento-de-dados.md#modos) |
| Histórico completo de mensagens | Migrado | É a base do histórico no inbox novo e do contexto do agente |
| Mídia do bucket `wa-media` | Cloud Storage privado, caminho por tenant | Cópia objeto a objeto com conferência de quantidade e hash calculado no download. Referências em `media_objects` |
| Memória do agente no n8n (Postgres) | Não migrada (proposta) | O runtime novo monta o contexto a partir de `messages` e do estado estruturado da conversa. Conferir na F0 o que a memória guarda além de `messages` (buffer unido, chamadas de ferramenta) antes de descartar |
| Buffer do Redis | Descartado | Efêmero. Esvaziado no congelamento da janela |
| Execuções do n8n | Descartadas no desligamento | Contêm conteúdo de conversa. Não têm valor de produto |
| Usuários (`auth.users`) | Identity Platform | Import com hash bcrypt, sem reset de senha. [ADR-0009](../adr/0009-identity-platform.md) |
| Tokens por clínica em texto puro | Cifrados com Cloud KMS | Preferência por gerar token novo na janela. [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md) |
| Credencial Google OAuth (no n8n) | Nova conexão | Reconexão pelo fluxo OAuth do sistema novo. Tokens do n8n não são extraídos |
| CPF, RG e tabela legada de leads de uma clínica (`leads_<clinica>`) | Não migrados (proposta) | [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md). Permanecem só no backup final até o fim da retenção |
| Prompts e regras comerciais | Persona/policy versionada | Reescritos como configuração, revisados pela clínica. Conteúdo fica no repositório privado |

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

**Rollback.** Até T+2, rollback técnico, decidido pelo executor. De T+2 até o fim da F4, só rollback excepcional, com aprovação do dono do produto. Em ambos, a clínica volta republicando a versão de rollback do workflow, que recria a assinatura de webhook para o n8n. Passo a passo em [cutover-por-clinica.md](cutover-por-clinica.md#rollback), inclusive desbloqueio do painel antigo e reativação do sync de agenda. Não existe cópia reversa automática de dados: o que foi criado no sistema novo depois da virada é reconciliado no Supabase antes de desligar a guarda. O Google Agenda serve de referência para agendamentos. Por isso a decisão de rollback deve ser tomada cedo, de preferência ainda dentro da janela ou até T+2.
