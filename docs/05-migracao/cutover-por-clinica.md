# Cutover por clínica

Runbook para mover uma clínica do sistema atual (n8n + Supabase) para a plataforma nova. Executado uma vez por clínica, primeiro em ensaio no piloto de staging. Contexto em [estrategia.md](estrategia.md); transformação dos dados em [mapeamento-de-dados.md](mapeamento-de-dados.md).

Todos os passos são **proposta** até o ensaio da F2. Tempos medidos no ensaio substituem as estimativas.

## Papéis

| Papel | Responsabilidade |
|---|---|
| Executor | Roda o ETL, troca a URL do webhook, decide o rollback técnico |
| Revisor | Confere cada passo do checklist e as contagens. Não é a mesma pessoa do executor |
| Contato da plataforma com a clínica | Comunicação antes, durante e depois |
| Pessoa da clínica | Acesso à conta Google da agenda e, se necessário, ao Business Manager da Meta. Presente no T0 |

Canal único de coordenação durante a janela, com registro de horário de cada passo.

## Controles usados

| Controle | Efeito | Onde |
|---|---|---|
| Kill switch do agente | Agente não responde. Inbound vira handoff | SYS-CFG-05, [agent-runtime.md](../03-arquitetura/agent-runtime.md#controles-de-ativação) |
| Pausa de automações do tenant | `scheduled_jobs` do tenant não executam | [agent-runtime.md](../03-arquitetura/agent-runtime.md#controles-de-ativação) |
| Kill switch do tenant | Bloqueia agente e todo outbound automático, inclusive `scheduled_jobs` | SYS-CFG-05 |
| Allowlist de teste | Com o kill switch do agente ligado, só as identidades listadas passam pelo agente | [agent-runtime.md](../03-arquitetura/agent-runtime.md#controles-de-ativação) |
| Guarda "clínica migrada" | Rotinas do pg_cron pulam a clínica | [estrategia.md](estrategia.md#f0-preparação) |
| Bloqueio do painel antigo | Usuários da clínica banidos no Supabase Auth. Invalida refresh tokens; access tokens em uso expiram em até 1 h | Supabase Auth |

**Tenant inativo** (do T-7 ao passo 11): canal sem webhook, kill switch do agente ligado, automações pausadas. A partir do passo 6 o console fica liberado para a equipe da clínica.

## Pré-requisitos

Não iniciar o T-7 sem todos marcados.

- [ ] F2 concluída: piloto em staging aprovado e runbook ensaiado com rollback ([estrategia.md](estrategia.md#f2-piloto-em-staging-com-número-de-teste)).
- [ ] Itens com fase alvo "Paridade" na [matriz de paridade](../02-requisitos/matriz-de-paridade.md) em produção.
- [ ] Mapeamento da clínica sem "a decidir" bloqueante, incluindo estágios customizados do funil, `wamid` em `messages`, marcadores de lembrete e follow-up e valores de `clinics.plan`.
- [ ] Guarda "clínica migrada" em produção. `send-nudges` e `send-followups` verificadas com `?dry=1`; as demais rotinas, pelo log de clínicas puladas.
- [ ] Controles da tabela acima disponíveis em produção, incluindo a allowlist de teste e a pausa de automações.
- [ ] Cliente OAuth do Google de produção com tela de consentimento em status "In production" e verificação dos escopos sensíveis de Calendar concluída. Em "Testing", o refresh token expira em 7 dias e o agendamento pararia por volta do T+7. Teste na F2 com conta Google externa, incluindo token ainda válido depois de mais de 7 dias.
- [ ] Alertas ativos em produção: agente silencioso, backlog de filas, falha de assinatura no `webhooks`, `needs_reconciliation`, erro de provider ([observabilidade.md](../04-infra/observabilidade.md)).
- [ ] Persona e policy da clínica escritas, avaliadas na suíte de eval e aprovadas pela clínica.
- [ ] Nenhuma campanha temporária no prompt atual com data de término dentro de T-7 a T+7.
- [ ] Nenhuma outra clínica em período de estabilização (T+7).

## T-7

**Comunicação**
- [ ] Combinar data e horário da janela com a clínica (baixo movimento, fora do horário de atendimento do agente quando possível).
- [ ] Confirmar quem estará presente com acesso à conta Google da agenda.
- [ ] Confirmar se a conta Google da agenda é Google Workspace. Se for, confirmar com o administrador que o app OAuth da plataforma é permitido.
- [ ] Explicar o que muda para a equipe: endereço do console novo, login com a mesma senha, inbox e agenda novos, painel antigo bloqueado a partir do T0.
- [ ] Explicar o que não muda para o paciente: mesmo número, mesmo agente, mesmos templates.

**Preparação técnica**
- [ ] Criar o tenant da clínica em produção com o mesmo UUID (`tenant_id = clinic_id`), inativo.
- [ ] Cadastrar `channel_accounts` com `phone_number_id` e WABA. Gerar o verify token do webhook.
- [ ] Cadastrar cifrado o App Secret atual do app da Meta da clínica (`webhook_secret_ref`). Não rotacionar aqui: o segredo exposto foi rotacionado na F0 ([rotação de credenciais](estrategia.md#rotação-de-credenciais)).
- [ ] Ensaio do ETL `full` da clínica em banco descartável no projeto `autosales-prod`. Guardar o relatório e os tempos. Descartar o banco.
- [ ] Preparar no n8n, como rascunho, a versão "somente espelho" do workflow da clínica: mantém `wa-status` e `espelha a recebida` (`inbox-ingest`), desconecta o ramo do AI Agent. Não publicar.
- [ ] Registrar o `versionId` publicado atual do workflow da clínica (versão de rollback) e o id do nó WhatsApp Trigger, que o n8n usa como verify token do webhook.
- [ ] Listar contas de usuário da clínica e marcar as que precisam trocar senha inicial.

## T-1

- [ ] Confirmar a janela com a clínica.
- [ ] ETL `full` da clínica no banco de produção. Tenant segue inativo.
- [ ] Cópia completa da mídia do tenant para o Cloud Storage, com conferência de quantidade e hash calculado no download.
- [ ] Rodar a [validação](mapeamento-de-dados.md#validação) e registrar a marca d'água do ETL.
- [ ] Validar o arquivo de import de usuários com o script próprio. O `importUsers` não tem modo de teste; o import real só foi ensaiado em staging.
- [ ] Revisar no relatório: agendamentos futuros (todos em `needs_reconciliation`), divergências de precedência do funil, pacientes unidos e uniões pelo nono dígito.
- [ ] Conferir a versão publicada da persona/policy da clínica no sistema novo.
- [ ] Checklist de rollback impresso no canal da janela.

## T0: janela

Estimativa inicial: 60 a 90 minutos. A ordem importa: a troca de URL é o último passo irreversível dentro da janela e só acontece com tudo validado.

| # | Passo | Verificação | Se falhar |
|---|---|---|---|
| 1 | Avisar a clínica do início. Equipe responde manualmente no painel antigo se precisar | Confirmação recebida | — |
| 2 | **Congelar o n8n da clínica**: publicar a versão "somente espelho" | `versionId` = `activeVersionId`. Mensagem de teste aparece no painel antigo sem resposta do agente | Republicar a versão de rollback e adiar |
| 3 | Ligar a guarda "clínica migrada" para a clínica | `send-nudges` e `send-followups` com `?dry=1` não listam a clínica. Demais rotinas: clínica no log de puladas na próxima execução | Desligar a guarda, adiar |
| 4 | **ETL `reload`** da clínica (dados e mídia) | Relatório sem rejeições. Nova marca d'água registrada | Corrigir e repetir. O ETL é idempotente |
| 5 | **Validação de contagens** | Todos os critérios de [validação](mapeamento-de-dados.md#validação). Sem checagem contra o Google aqui | Abortar |
| 6 | **Import de usuários** no Identity Platform. Console liberado para a equipe da clínica | Login de um owner e de um staff da clínica no console novo | Abortar |
| 7 | **Reconexão do Google OAuth** pela pessoa da clínica, no console novo | `calendar_connections` ativa, mapeamento de calendário por profissional, consulta de disponibilidade retorna horários e considera ocupados da agenda | Abortar. Sem agenda o agente não opera |
| 8 | **Reconciliar agendamentos futuros** com o Google: ler cada evento pelo `provider_event_id` ([conversão](mapeamento-de-dados.md#appointmentsstatus)) | Nenhum futuro em `needs_reconciliation` sem dono. `last_verified_at` preenchido nos `confirmed` | Resolver manualmente ou abortar |
| 9 | **Persona e policy**: ativar a versão aprovada | Simulação no sandbox responde com a persona correta e sem efeitos externos | Corrigir ou abortar |
| 10 | Cadastrar token de System User novo da clínica, cifrado. Token antigo segue válido até a F5 | Envio de template de teste para número interno | Usar o token atual cifrado como fallback e registrar para rotação na F5 |
| 11 | Ativar o canal do tenant. Kill switch do agente segue ligado e automações seguem pausadas | Inbox abre no console novo com o histórico | Abortar |
| 12 | **Troca do webhook** no app da Meta da clínica: callback URL do serviço `webhooks` e verify token novo (ou override na WABA, se adotado na F2). Não mexer no workflow de SDR do n8n depois deste passo | Verificação da Meta aceita. Mensagem de número interno chega ao inbox novo e não aparece no painel antigo | [Rollback](#rollback) |
| 13 | **Bloquear o painel antigo**: banir os usuários da clínica no Supabase Auth e avisar a equipe para responder só pelo console novo. Desativar o workflow de sync de agenda da clínica no n8n (Webhook comum, sem WhatsApp Trigger) | Login no painel antigo recusado. Sync de agenda inativo | Repetir. Não seguir com a equipe usando o painel antigo |
| 14 | ETL `recovery` desde a marca d'água do passo 4 | Mensagens recebidas no intervalo presentes uma única vez | Repetir. Conflito conta como "já recebida" |
| 15 | **Teste com mensagem real** de número interno da plataforma, incluído na allowlist de teste | Saudação, pergunta de preço, pedido de horário, agendamento de teste, handoff, áudio e vídeo. Conferir conversa, oportunidade, evento no Google, aviso à equipe | Rollback ou corrigir com agente desligado |
| 16 | Cancelar o agendamento de teste pelo console | Evento removido do Google | Remover manualmente |
| 17 | ETL `recovery` final | Nenhuma mensagem enviada pelo painel antigo depois deste `recovery` (consulta no Supabase) | Repetir |
| 18 | Gerar os `scheduled_jobs` da clínica com o T0 real ([jobs agendados](mapeamento-de-dados.md#jobs-agendados)) | Nenhum `due_at` no passado. Nenhum lembrete já enviado repetido | Corrigir e gerar de novo |
| 19 | Desligar o kill switch do agente, esvaziar a allowlist e retirar a pausa de automações. Conversas com mensagem sem resposta desde o passo 2 ficam com a equipe (handoff aberto); o agente não responde retroativamente | Policy ativa registrada, lista de pendências entregue à equipe | — |
| 20 | Avisar a clínica do fim da janela | Confirmação recebida | — |

Pontos de abortar (passos 1 a 11): a clínica continua no sistema antigo. Desfazer na ordem inversa: guarda desligada, versão de rollback do workflow publicada. Dados gravados no sistema novo ficam no tenant inativo e são removidos pelo `reload` da próxima tentativa.

## Monitoramento

| Período | O que acompanhar | Quem |
|---|---|---|
| T0 até T0 + 4 h | Cada conversa nova no inbox, logs do `webhooks` e do `worker`, tempo de primeira resposta, falhas de tool | Executor, em tempo real |
| Até T+2 | Alertas, `needs_reconciliation`, handoffs abertos sem resposta, mensagens com `failed` | Executor e revisor, duas checagens por dia |
| Até T+7 | Alertas e retorno da clínica | Plantão normal |

Sinais de alerta específicos do cutover:
- Mensagem nova aparecendo no painel antigo: a Meta voltou a entregar para o n8n.
- Lembrete ou follow-up enviado pelas rotinas antigas para a clínica.
- Agente respondendo com dados de outra persona.

## Rollback

### Critérios

| Situação | Ação |
|---|---|
| Vazamento de dado entre tenants, ou agente respondendo com persona de outra clínica | Rollback imediato |
| Webhook sem receber ou com falha de assinatura por mais de 10 min | Rollback imediato |
| Agente sem responder por mais de 15 min em horário de atendimento, sem causa corrigível na hora | Rollback |
| Agendamento confirmado ao paciente sem evento no Google | Desligar o agente (kill switch). Rollback se a causa não for corrigida em 1 h |
| Falhas de envio acima do normal da clínica, sem causa clara | Desligar o agente, avaliar |
| Problema de usabilidade do console sem impacto em paciente | Corrigir para frente, sem rollback |

**Janela.** Até T+2, rollback técnico, decidido pelo executor. De T+2 até o fim da F4, só rollback excepcional, com aprovação do dono do produto, porque a reconciliação manual cresce. Depois da F4 não há rollback. Mesma regra em [estrategia.md](estrategia.md#riscos-e-rollback).

### Passo a passo

1. No sistema novo: ligar o kill switch do tenant (bloqueia agente e todo outbound automático), cancelar os `scheduled_jobs` pendentes da clínica e desativar o tenant (somente leitura para a equipe da plataforma).
2. Publicar no n8n a versão de rollback do workflow de SDR (registrada no T-7). A publicação desativa e recria a assinatura de webhook do app pela Graph API, apontando para o n8n: é este o mecanismo de volta. Conferir `versionId` = `activeVersionId` e, no app da Meta, a callback URL do n8n. Se a F2 adotou o override na WABA, remover o override (uma chamada da Graph API) em vez de republicar. Comportamento confirmado no ensaio da F2.
3. Só se a assinatura não voltar no passo 2: trocar a callback URL à mão no app da Meta, com o id do nó WhatsApp Trigger registrado no T-7 como verify token.
4. Reativar o workflow de sync de agenda da clínica no n8n.
5. Desbloquear o painel antigo: retirar o ban dos usuários da clínica no Supabase Auth.
6. Mandar mensagem de número interno e confirmar resposta do agente antigo e registro no painel antigo.
7. Reconciliar no Supabase o que aconteceu no sistema novo depois do passo 12, ainda com a guarda "clínica migrada" ligada:
   - Conversas com atividade: atualizar `last_message_at` e `status` no Supabase (script mínimo) e listar para a equipe retomar no painel antigo.
   - Agendamentos criados ou alterados: o evento já está no Google, mas não chegou ao Supabase porque o sync de agenda estava desativado. Registrar no painel antigo sem criar evento novo (a decidir: script mínimo ou cadastro manual).
   - Usuários: contas antigas liberadas no passo 5. Senha trocada no console novo não volta; quem trocou usa "esqueci minha senha" no painel antigo.
8. Rodar `send-nudges` e `send-followups` com `?dry=1` e conferir a lista da clínica. Só então desligar a guarda "clínica migrada".
9. Avisar a clínica: voltar ao painel antigo.
10. Registrar o incidente e a causa antes de remarcar a janela. A próxima tentativa começa do `full` sobre o tenant apagado ([modos do ETL](mapeamento-de-dados.md#modos)).

## Pós-cutover

### T+1

- [ ] Nenhuma mensagem nova no painel antigo desde a troca.
- [ ] Nenhum envio das rotinas antigas para a clínica (logs das edge functions).
- [ ] Lembretes e follow-ups do sistema novo saíram no horário e sem duplicidade.
- [ ] Tarefas do painel D-1 equivalentes geradas para os agendamentos do dia seguinte.
- [ ] Agendamentos feitos pelo agente com evento no Google e `last_verified_at` preenchido.
- [ ] Nenhum `needs_reconciliation` aberto.
- [ ] Funil por origem de uma semana anterior ao cutover igual ao de `vw_lead_marcos` no mesmo período.
- [ ] Meta CAPI: conversão de teste aceita, só se a D2 liberou a CAPI para a clínica (opt-in) e ela tem Pixel configurado ([escopo](../00-visao/escopo-e-fases.md#p0-técnico-núcleo--paridade)). Caso contrário, CAPI desligada.
- [ ] Retorno da clínica coletado.

### T+7

- [ ] Sem rollback e sem incidente de severidade alta.
- [ ] Workflow de SDR da clínica no n8n intacto, sem ativar, desativar ou publicar até a F5. É o caminho de rollback, e qualquer dessas ações pode alterar a assinatura de webhook do app (ver [estrategia.md](estrategia.md#riscos-e-rollback)). O sync de agenda segue desativado desde o T0.
- [ ] Atualizar o status da clínica em [roadmap.md](../06-planejamento/roadmap.md).
- [ ] Liberar o cutover da próxima clínica.
