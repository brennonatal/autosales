# Operação e lições

**Referência da v0, não base do desenho.** Descreve o Glow Hub (v0) como está em produção. Serve de piso de features, fonte de lições e fonte de dados da importação. Modelo de dados, interface e configuração da plataforma nova são feitos do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). As lições entram no alvo como requisito: [Catálogo de features](../02-requisitos/catalogo-de-features.md) e [UX e interface, lições](../03-arquitetura/ux-e-interface.md#lições-da-v0-aplicadas).

Como o Glow Hub é operado hoje e o que deu errado. Cada lição termina com como o sistema alvo evita o problema por desenho, não por disciplina. Itens marcados como risco conhecido vêm de regras de edição (`n8n.md`), sem incidente registrado.

Fontes: `glow-hub-docs/docs/03-operacao/*`, `docs/02-arquitetura/n8n.md`, `whatsapp-cloud-api.md`, `CHANGELOG.md`.

## Deploy atual

| O que muda | Onde | Como publica | Revisão ou teste |
|---|---|---|---|
| Telas | Lovable | Editor, chat ou MCP do Lovable. Vai direto para produção | Conferir `get_diff`. Sem testes automatizados |
| Banco | Supabase | Migration | Testar com papel `authenticated`, porque o service role ignora RLS |
| Edge function | Supabase | Deploy, vale na hora para todas as clínicas | `?dry=1` em duas rotinas |
| Prompt e fluxo do agente | n8n | Salvar **e** publicar, por clínica | Conversa de teste com número fora da base |

Não há staging, CI, versionamento de prompt nem rollback padronizado. O código do frontend que roda está no Lovable; cópias locais antigas divergem (`docs/02-arquitetura/frontend.md`).

Mudanças temporárias (ex.: campanha de um mês no prompt e nos textos de lembrete) são revertidas à mão em vários pontos, com data anotada.

## Onboarding de clínica

Fonte: `docs/03-operacao/onboarding-clinica.md`. Processo manual; a etapa da Meta já levou 6 semanas por erro de ordem (L20).

| Passo | O que acontece | Manual? |
|---|---|---|
| 1. Briefing | Coleta se o agente agenda ou só qualifica, identidade como IA, procedimentos, preços, avaliação, horários, quem recebe avisos, regras de handoff, conselho profissional | Sim |
| 2. Conta | Cadastro cria clínica pelo trigger. Membros de equipe: religar `profiles.clinic_id` e apagar a clínica vazia criada. Definir `plan` e cortesia. Criar funil padrão | Sim, por SQL |
| 3. WhatsApp | Verificar empresa na Meta, **depois** criar WABA, registrar número, gerar token de System User, preencher `whatsapp_instances`, cadastrar pagamento na WABA. O número sai do app WhatsApp Business | Sim |
| 4. Templates | Criar e aprovar handoff e follow-up. Configurar `handoff_notify_phone` e `followup_template_name`. Sincronizar status | Parcial |
| 5. Agente | Duplicar workflow de outra clínica, trocar `clinic_id`, nomes, prompt, credenciais, tabela e chave de memória em **todos** os nós. Ajustar ferramentas. Publicar | Sim |
| 6. Agenda | Credencial Google e webhook de sync com ação `busy` no n8n. `business_hours` e `ai_booking_hours`. Verificar `google_calendar_checked: true` | Sim |
| 7. Teste | Saudação, preço, horário, agendamento, handoff, áudio, vídeo. Conferir conversa, funil, etiqueta, evento e aviso. Limpar dados de teste. Agendamento de teste grava na agenda real da profissional | Sim |

No alvo, os passos 2, 5 e 6 viram configuração no console e no admin da plataforma, sem clonar fluxo. O passo 3 continua manual até o Tech Provider com Embedded Signup ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)).

## Rotinas

Cinco jobs no pg_cron (lembretes, tarefas D-1, alerta de KPI, follow-up, perda por inatividade), autenticados por `x-cron-key`. Lista completa em [funcionalidades-atuais.md](funcionalidades-atuais.md#automações-e-rotinas). Sync e análise de anúncios não estão agendados.

O relatório semanal por clínica é uma consulta SQL manual na visão `vw_lead_marcos`, compartilhada com números anonimizados (`docs/03-operacao/relatorio-semanal.md`).

## Lições

Fonte principal: `docs/03-operacao/armadilhas-e-incidentes.md` e `CHANGELOG.md`.

### Mudança de agente

| # | O que aconteceu | Causa | Como o alvo evita |
|---|---|---|---|
| L1 | Correção ficou 2 semanas só em rascunho | n8n separa salvar de publicar | Persona e policy versionadas no banco, publicadas por ação explícita com versão ativa visível; código do runtime só muda por deploy de CI. Ver [agent-runtime.md](../03-arquitetura/agent-runtime.md) |
| L2 | `mover_pipeline` e `classificar_conversa` falhavam desde o início; etiquetas e nomes salvos com `=` na frente | `=` literal em expressão de corpo HTTP do n8n | Ferramentas são funções Python com schema Pydantic; argumento inválido falha na validação e gera erro observável. Testes de contrato das tools no CI |
| L3 | Agente respondia só à última mensagem; áudio sem resposta; uma resposta por vídeo | Entrada lendo o nó errado; expressão apontando para nó não executado; buffer comparando texto | Agregação de mensagens (debounce) é código do runtime, igual para todos os tenants, com testes. Suite de evals cobre rajadas e mídia ([evals](../03-arquitetura/agent-runtime.md)) |
| L4 | Mensagem caiu em outra clínica | `clinic_id` antigo esquecido em nó de workflow clonado | Não há workflow por clínica. O `webhooks` resolve o tenant por um segmento da URL (ID da conta) numa tabela de mapeamento fora da RLS (ou função `SECURITY DEFINER`), valida `X-Hub-Signature-256` com o App Secret daquele tenant (KMS, `credential_ref`) e só então aplica `set_config('app.tenant_id', :tenant_id, true)` + RLS ([dados-e-tenancy.md](../03-arquitetura/dados-e-tenancy.md#rls)) ([integracoes.md](../03-arquitetura/integracoes.md), [ADR 0018](../adr/0018-substituicao-do-n8n.md), [ADR 0007](../adr/0007-cloud-sql-postgres-e-rls.md)) |
| L5 | Correção feita para uma clínica não chegou à outra | Um workflow por clínica, evolução separada | Um runtime, diferenças por policy e persona (ex.: `enabled_actions`, janelas). Ver [agent-runtime.md](../03-arquitetura/agent-runtime.md#persona-e-policy-versionadas) e [ADR 0018](../adr/0018-substituicao-do-n8n.md) |
| L6 | Risco conhecido: trocar a chave de sessão apaga o histórico de todos; histórico antigo influencia o tom em testes (regra em `n8n.md`) | Memória do agente em tabela do n8n, chaveada por string | Histórico é a própria tabela de mensagens, por conversa e tenant. Testes rodam em tenant de sandbox com conversa limpa |

### Agenda

| # | O que aconteceu | Causa | Como o alvo evita |
|---|---|---|---|
| L7 | Nenhum agendamento concluía | OAuth do Google expirou no n8n, sem aviso. Causa exata não registrada; causas comuns de refresh token inválido: app OAuth em "Testing" (expira em 7 dias), revogação, troca de senha | Client OAuth do projeto `autosales` em "In production" com verificação do Google para os escopos sensíveis (mínimo: `calendar.events` + `calendar.freebusy` ou `calendar.readonly`). Tokens por tenant cifrados com KMS no banco, refresh pelo backend. `invalid_grant` marca a conexão como quebrada, aparece no console e gera alerta. Tokens do n8n não migram (presos ao client OAuth antigo): reconexão obrigatória no cutover ([ADR 0014](../adr/0014-calendar-provider-google.md), [observabilidade](../04-infra/observabilidade.md)) |
| L8 | Agente ofereceu horário em compromisso pessoal | Fluxo de agenda da clínica sem a ação `busy` | Disponibilidade calculada sempre pelo mesmo serviço, que consulta free/busy do provider; resposta sem checagem do calendário é erro, não `false` silencioso |
| L9 | Agente usou ano errado e negou dia disponível | Alucinação de data; resposta sem consultar ferramenta | Invariante do PRD: agente não afirma agendamento sem confirmação do serviço de agenda. Datas só saem de tools; policy bloqueia resposta com horário não retornado pela tool |
| L10 | Regras do prompt conflitavam com a agenda real | Horários em três lugares: prompt, `ai_booking_hours`, Google | Janela de agendamento é dado estruturado, única fonte. Prompt não carrega horários |

### Dados e painel

| # | O que aconteceu | Causa | Como o alvo evita |
|---|---|---|---|
| L11 | "Meu Agente" não salvou nada por mais de 2 meses | `upsert` com `onConflict` sem índice único (erro `42P10`), sem ninguém perceber | Escritas passam pela API com testes de integração contra Postgres real; constraints nas migrations Alembic; erros 5xx vão para Error Reporting |
| L12 | Template aprovado aparecia "pendente" | Status só sincroniza ao abrir a tela ou por botão | Webhook de status de template da Meta processado pelo serviço `webhooks` + reconciliação agendada |
| L13 | Bot ficou preso desligado | Pausa no Redis divergente do banco | Um único estado de handoff na conversa, no Postgres |
| L14 | Ping-pong com robô de operadora | Dois sistemas automáticos conversando | Detecção de loop no runtime, com estado exibido no inbox (hoje `bot_loop_detected` não aparece no painel) |
| L15 | Crash ao trocar de aba; tela estourando no celular | Google Tradutor alterando o DOM; flex sem `min-w-0` | Manter `notranslate` e as convenções de layout no frontend novo ([frontend.md](../03-arquitetura/frontend.md)) |

### Operação

| # | O que aconteceu | Causa | Como o alvo evita |
|---|---|---|---|
| L16 | Agente ficou em silêncio de 24 a 26/10/2026 sem ninguém perceber | Sem alerta. Detecção dependia de olhar execuções no n8n | Alerta "agente silencioso": mensagens de entrada sem resposta do agente nem handoff em N minutos, por tenant. Mais alertas de backlog de fila e erro de provider ([observabilidade](../04-infra/observabilidade.md)) |
| L17 | Risco conhecido: o MCP do n8n pode retornar 500 e ter salvo (regra em `n8n.md`) | Ferramenta de edição não confiável | Mudanças por PR e deploy de CI, com revisão e rollback por revisão do Cloud Run |
| L18 | Credenciais passaram por chat | Configuração manual com cópia de valores | Terraform cria só o contêiner do segredo e o IAM; o valor entra fora do Terraform (gcloud ou console, por operador autorizado) ou vem de fluxo OAuth/Embedded Signup, para não ficar em texto puro no state. Tokens por tenant colados no admin vão para campo só de escrita, cifrados com KMS ao salvar, nunca exibidos de novo e auditados ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |
| L19 | Teste de agendamento gravava na agenda real | Sem ambiente separado | Staging com número de teste, agenda de teste e tenant sandbox ([ambientes-e-deploy.md](../04-infra/ambientes-e-deploy.md)) |
| L20 | WABA criada antes da verificação ficou 6 semanas pendente (erro 141008) | Ordem errada no onboarding | Checklist de onboarding no admin com pré-requisitos bloqueantes. Continua sendo processo Meta |
| L21 | O modelo nem sempre obedece ao prompt | Regras críticas só no texto | Regras críticas em policy determinística e nas tools, não só no prompt (PRD, invariante 2) |
| L22 | Risco conhecido no cutover: ativar o workflow cria a assinatura de webhook do app Meta; desativar remove a assinatura `whatsapp_business_account`, qualquer que seja a URL. Desativar o n8n depois de apontar o app para o `webhooks` deixa o agente mudo; reativar o n8n com outra URL registrada falha | O nó WhatsApp Trigger do n8n é dono da assinatura ([arquitetura-atual.md](arquitetura-atual.md#caminho-de-uma-mensagem-recebida)) | Assinatura gerida explicitamente pelo alvo (Graph API ou runbook), não por efeito colateral. Ordem fixa no runbook: trocar a URL, verificar entrega, e só então mexer no workflow do n8n, sabendo que desativá-lo remove a assinatura (alternativa: apagar a credencial da Meta ou o nó trigger antes). Ver [cutover-por-clinica.md](../05-migracao/cutover-por-clinica.md) e [estratégia](../05-migracao/estrategia.md#riscos-e-rollback) |

## Ver também

- [Dívidas e riscos](dividas-e-riscos.md)
- [Cutover por clínica](../05-migracao/cutover-por-clinica.md)
