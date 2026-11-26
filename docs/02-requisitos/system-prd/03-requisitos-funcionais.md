# 3. Requisitos funcionais por subsistema

Seção 3 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 2. Contextos de domínio e responsabilidades](02-contextos-de-dominio.md) · [4. State machines e fluxos de execução →](04-estados-e-fluxos.md)

Cada requisito usa `SYS-<contexto>-NN`. Critérios de aceite são verificáveis por automação ou teste de integração.

## 3.1 Identity, Tenancy e configuração

| ID | Exigência do sistema | Critério de aceite |
|---|---|---|
| SYS-ID-01 | Criar tenant e seu primeiro admin com fluxo self-service (P0 lançamento). No P0 técnico, onboarding assistido pela operação | Um signup gera exatamente uma organização e associação owner |
| SYS-ID-02 | RBAC em toda leitura e mutação sensível | Usuário de outro tenant recebe 403/404; testes de cross-tenant passam |
| SYS-ID-03 | Suporte a `sandbox` separado de `production` | Ações de sandbox não emitem mensagens nem criam reservas/anúncios reais |
| SYS-ID-04 | Ativação sem trial: o tenant vai de `onboarding` a `active` após WhatsApp conectado e pagamento. O Simulador fica liberado em `onboarding` sem ser trial; não há estado `trialing` (DEC-07, 10/11/2026). Conta inativa vê só `/settings/billing`, `/account` e sair (DEC-32, 10/11/2026) | Tenant sem WhatsApp ou sem pagamento não envia mensagem real; conta inativa recebe 403 nas demais rotas |
| SYS-ID-05 | Uma clínica por usuário no P0; o tenant vem da sessão (DEC-09, 10/11/2026) | Nenhuma rota aceita `tenant_id` escolhido pelo cliente |
| SYS-CFG-01 | Configurar serviços (nome, preço informativo, duração, buffers, elegibilidade) | Versão publicada diferencia alterações rascunho da versão em produção |
| SYS-CFG-02 | Mapear profissionais a agendas e serviços | Ausência de conexão impede publicar agendamento autônomo daquele recurso |
| SYS-CFG-03 | Retirado: importar dados públicos do site como rascunho de configuração fica fora (DEC-34, 10/11/2026) | — |
| SYS-CFG-04 | Configuração como release único por tenant: rascunho, publicação e rollback, com escopos e precedência ([Configurações](../../03-arquitetura/configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão)) | Cada resposta e ação registra `policy_version` = `(config_release_id, platform_bundle_version)` |
| SYS-CFG-05 | Controles operacionais valem na hora, fora da publicação: kill switch de canal, agente ou tenant, pausa de automações por tenant, plantão e allowlist de teste do agente (F-IAG-14) | Novo inbound vira handoff/fallback, sem efeitos automáticos proibidos; com o kill switch do agente ligado no tenant ou no canal e a allowlist de teste com pelo menos uma entrada ativa, o agente só responde aos números da lista; o kill switch global não tem exceção, e `all_outbound`, pausa de automações e `ai_mode = paused` não são afetados pela allowlist (decidido em 25/11/2026) |
| SYS-CFG-06 | Persona do agente: nome, tom, idioma, saudação por horário e declaração de IA. Piso global `when_asked`, modo restrict: a clínica só aperta (DEC-15, 10/11/2026, decisão do Dono sujeita a aval jurídico, JUR-35) | Perguntado se é IA, o agente sempre declara; configuração abaixo do piso é rejeitada na publicação |
| SYS-CFG-07 | Janela de agendamento do agente separada do horário da clínica | Agente não oferece slot fora da sua janela, mesmo com a clínica aberta |
| SYS-CFG-08 | Modalidade online ou presencial por serviço, com link de vídeo no agendamento online | Agendamento online sai com link; presencial sai com endereço |
| SYS-CFG-09 | Conteúdo temporário (campanhas) com vigência | Conteúdo vencido não chega ao agente |
| SYS-CFG-10 | Locais/unidades: profissional e agendamento ligados a uma unidade (P0 lançamento; P0 técnico só se VER-55 confirmar mais de uma unidade na clínica piloto) | Agente oferece horário com a unidade certa |
| SYS-CFG-11 | Policy pack por conselho (CFM, CFO, CFBM), aplicado ao agente e ao marketing (DEC-14, 10/11/2026; revisão jurídica em JUR-07) | Vocabulário vetado pelo conselho não sai em resposta do agente |

Seções e campos de configuração em [Configurações, catálogo](../../03-arquitetura/configuracoes.md#catálogo-de-configurações).

## 3.2 Channel Gateway e mensagens

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CH-01 | Verificar autenticação/assinatura de webhooks e normalizar payloads | Webhook inválido é rejeitado e não gera side effects |
| SYS-CH-02 | Deduplicar por `(provider, provider_message_id)` e tenant/canal | Mesmo webhook entregue 5 vezes cria uma mensagem lógica |
| SYS-CH-03 | Associar contato a identificador por canal de forma minimizada | Nenhum contato é unido somente por nome semelhante |
| SYS-CH-04 | Aplicar janela, template, categoria e consentimento ao enviar WhatsApp | Envio inelegível retorna `CHANNEL_POLICY_BLOCKED` (texto livre fora da janela de 24h retorna `WINDOW_EXPIRED`); nenhum envio externo em nenhum dos casos |
| SYS-CH-05 | Respeitar opt-out e pedido de atendimento humano | Conversa é suspensa; no opt-out os jobs futuros são cancelados, no pedido de atendimento humano ficam suspensos até a devolução ao agente (decidido em 25/11/2026); política de exceção documentada |
| SYS-CH-06 | Implementar fallback se modelo/canal indisponível | Erros geram mensagem administrativa segura ou pendência, nunca confirmação fictícia |
| SYS-CH-07 | Registrar mensagens como `received`, `processing`, `sent`, `delivered`, `read`, `failed` (quando status disponível). Ordem `sent` < `delivered` < `read`; transição para trás é ignorada. `failed` é aceito a partir de `accepted`/`sent`, é terminal e é ignorado depois de `delivered`/`read`. Dedup por (`provider_message_id`, `status`). Guardar o código de erro do `failed` | Status externo é rastreável sem prometer entrega quando ainda pendente; status fora de ordem não rebaixa a mensagem |
| SYS-CH-08 | Mídia inbound: download, storage privado, tipos suportados, exibição por URL assinada | Mídia recebida fica no storage privado do tenant; URL assinada expira |
| SYS-CH-09 | Mídia outbound: voz em ogg/opus, imagem e PDF; MIME e limites por tipo conforme a Cloud API, validados no backend | Arquivo fora do tipo ou do limite é recusado antes do envio |
| SYS-CH-10 | Ciclo de vida de templates: criação, submissão à Meta, sync de status, custo a partir do objeto `pricing` dos webhooks de status | Template aprovado na Meta aparece aprovado sem ação manual |
| SYS-CH-11 | Buffer de mensagens em sequência: espera reiniciada a cada mensagem, com teto desde a primeira mensagem do lote (ex.: 30 a 45 s, configurável); o agente responde ao lote | Rajada de mensagens gera uma resposta; nenhum lote espera além do teto |
| SYS-CH-12 | Ignorar reações de emoji e detectar loop com outros bots (ex.: robô de operadora) | Reação não aciona o agente; loop entre bots é interrompido e vira handoff |
| SYS-CH-13 | Marcar como lida no WhatsApp e mostrar "digitando" | Leitura e "digitando" saem só para mensagens que o agente ou a equipe vão responder |
| SYS-CH-14 | Envio ativo de template para número novo exige registro de base legal (invariante 8). Bases aceitas pendentes de JUR-10 | Envio sem registro retorna `CHANNEL_POLICY_BLOCKED` |

## 3.3 AI Sales Agent

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-AI-01 | Classificar intenções: FAQ, agendar, cancelar, remarcar, confirmar, humano, opt-out, clínica/sensível, desconhecida | Avaliações com dataset versionado atingem metas de qualidade aprovadas |
| SYS-AI-02 | Responder apenas com fatos da configuração aprovada e resultados de tools | Nenhum horário ou preço inventado em testes adversariais |
| SYS-AI-03 | Representar planos/ações com JSON tipado e validação de schema | Saídas inválidas não invocam operações externas |
| SYS-AI-04 | Executar tool calls somente por `PolicyDecisionService` | Políticas negadas geram erro auditável e não mutam dados |
| SYS-AI-05 | Preservar contexto curto, estado e intenções persistidas no backend | Reinício do worker não perde intenção nem duplica reserva |
| SYS-AI-06 | Criar handoff quando necessário | Atendimento humano consegue retomar conversa e ver razão/contexto mínimo |
| SYS-AI-07 | Registrar versão de modelo, prompt, contexto versionado e resultados (sem PII em traces) | Cada decisão crítica pode ser auditada por IDs e metadados |
| SYS-AI-08 | Aplicar budgets por conversa (tokens, chamadas, tool depth, timeout) | Loop ou prompt injection não provoca custo ilimitado nem side effects repetidos |
| SYS-AI-09 | Transcrever áudio, descrever imagem e ler PDF pela interface de provider; resposta própria para vídeo | Mídia vira texto para o agente sem trocar de provider no código |
| SYS-AI-10 | Resposta em várias mensagens, conforme a persona | Mensagens saem em ordem, uma vez cada |
| SYS-AI-11 | Captura de nome, rejeitando o que não parece nome | Saudação ou frase não vira `display_name` |
| SYS-AI-12 | Classificar desfecho da conversa e contato não-paciente (fornecedor, recrutamento, prospecção) | Não-paciente não entra no funil como lead |
| SYS-AI-13 | Avisar a equipe por template quando há handoff | Aviso sai para os destinatários configurados, uma vez por handoff |
| SYS-AI-14 | Copilot de resposta para a equipe, sem envio automático (P0 lançamento, DEC-46) | Sugestão só sai se uma pessoa enviar |
| SYS-AI-15 | O agente só alcança dados do contato da própria conversa: toda tool lê e grava apenas registros desse contato (dados, agendamentos, oportunidade, cobranças), mais a configuração publicada e a disponibilidade agregada da clínica. Não existe tool de busca ou listagem entre contatos | Identificador de outro contato passado pelo modelo é ignorado ou negado; a tool nunca devolve dado de outro contato |

## 3.4 Scheduling

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-SCH-01 | Retornar horários considerando duração, buffers, timezone, férias, bloqueios e agenda externa | Nenhum slot oferecido viola políticas conhecidas no momento da consulta |
| SYS-SCH-02 | Reservar com barreira de exclusividade por recurso e intervalo no banco (`EXCLUDE` em `appointments`, sem advisory lock; ACE-03, 10/11/2026) e rechecagem externa | Requests concorrentes do próprio sistema não confirmam o mesmo slot |
| SYS-SCH-03 | Persistir estado pendente antes da mutação do provider; confirmar apenas após sucesso verificado | Timeout ambíguo leva a reconciliação, não a confirmação |
| SYS-SCH-04 | Garantir idempotência por intenção e `Idempotency-Key` | Repetição da mesma request não cria segunda reserva |
| SYS-SCH-05 | Remarcar sem perder o agendamento antigo por falha intermediária | Se provider novo falhar, antigo continua válido ou há recuperação explícita |
| SYS-SCH-06 | Cancelar no provider e desativar lembretes apenas no estado correto | Não há lembrete futuro para cancelamento confirmado |
| SYS-SCH-07 | Processar edição/cancelamento externo e sincronização incremental | Estado interno converge (cancelamento externo vira `cancelled`), gera `needs_reconciliation` ou abre item de reconciliação para a equipe (mudança de horário externa) |
| SYS-SCH-08 | Registrar presença como `attended` ou `no_show` somente com origem confiável | Confirmação de mensagem não cria `attended` |
| SYS-SCH-09 | Fornecer tratamento de conflitos externos | Conflitos externos são detectados e escalados; não há promessa de garantia absoluta com Google Calendar |
| SYS-SCH-10 | Operações manuais da equipe: criar, editar (profissional, contato, duração) e observações. "Excluir" é cancelamento auditado | Nenhum agendamento some sem trilha |
| SYS-SCH-11 | Confirmação de presença do paciente separada da reserva: `attendance_confirmed_at`, distinto de `appointment_status = confirmed` | Confirmar presença não muda o estado da reserva |
| SYS-SCH-12 | Fila de trabalho da equipe (`work_items`, F-ATD-16): confirmações do dia seguinte, handoffs abertos, reconciliações e conversas sem resposta. Conversa sem resposta é a pausada ou em handoff, sem handoff aberto na fila, com mensagem do paciente sem resposta além do prazo da clínica (`handoff.unanswered_after_min`, contado no horário da equipe; DEC-74) | Item feito registra quem fez e o resultado. Conversa com o agente em `auto` não vira item de conversa sem resposta |
| SYS-SCH-13 | Número máximo de opções por oferta como parâmetro de policy | Agente nunca oferece mais horários que o teto |

**Férias e bloqueios (DEC-18, 10/11/2026):** vêm de eventos na agenda Google; evento de dia inteiro ou bloqueio conta como ocupado. A fonte de ocupado é `events.list` filtrado, porque `freeBusy` não distingue dia inteiro (VAL-21). Não há tela de bloqueios no console. Feriados e fechamentos da clínica ou de uma unidade são exceções de agenda (`availability_exceptions`), controle operacional que vale na hora ([Configurações](../../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md#unidades-e-horários-locations)).

**Nota de consistência:** Google Calendar não fornece uma transação distribuída de “verificar livre + reservar exclusivamente” contra qualquer terceiro que edite a agenda. O lock local previne concorrência **entre requests deste SaaS**, mas não colisões com edições externas no mesmo instante. Rechecagem, reconciliação e detecção de conflitos são obrigatórias; se exclusividade forte for exigida, deve-se controlar a agenda de origem ou usar um provider que ofereça reserva atômica.

## 3.5 CRM e automações

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CRM-01 | Criar/atualizar contato e oportunidade por eventos | Novo lead cria uma oportunidade aberta com origem conhecida ou `unknown` |
| SYS-CRM-02 | Registrar histórico de estados e razões | Timeline exibe transições com ator, tempo e evento causador |
| SYS-CRM-03 | Distinguir consulta, oportunidade e contato | Um contato pode ter múltiplas conversas e agendamentos sem perda de histórico |
| SYS-CRM-04 | Funis configuráveis: estado canônico fixo no backend + etapas de exibição configuráveis mapeadas para ele. Uma oportunidade aberta por contato; `won` só após comparecimento; sem arraste para etapas de agenda (DEC-06, 10/11/2026) | Arrastar para etapa de agenda é recusado; segunda oportunidade aberta do mesmo contato é recusada |
| SYS-CRM-05 | Campos da oportunidade: procedimento, valor em unidade menor, objeção, data prevista | Valor nunca é float |
| SYS-CRM-06 | Score de lead calculado no backend | Mesmo dado gera o mesmo score no console e nos relatórios |
| SYS-CRM-07 | Perda por inatividade configurável | Oportunidade sem resposta além do prazo vira `lost` com motivo `no_response` |
| SYS-AUT-01 | Programar lembretes duráveis com timezone do agendamento. Lembrete automático de consulta no P0 lançamento, depois do go-live da clínica piloto; default desligado, 1 lembrete 24 h antes (DEC-17, 10/11/2026) | Worker reiniciado retoma pendências, sem reenvio duplicado |
| SYS-AUT-02 | Checar consentimento, janela e status do agendamento no instante do envio | Lembrete cancelado ou opt-out não é enviado |
| SYS-AUT-03 | Registrar métricas de funil de maneira reprocessável | Rebuild de projeções gera mesmas contagens em janela de referência |
| SYS-AUT-04 | Separar lembrete transacional de follow-up e cutucão comercial, com base legal e opt-out por tipo | Opt-out comercial não bloqueia lembrete transacional; base legal ausente bloqueia o envio comercial |
| SYS-AUT-05 | Alerta de KPI para a clínica (P0 lançamento, DEC-46) | Alerta sai uma vez por violação da meta |

## 3.6 Marketing Autopilot

| ID | Fase | Exigência | Critério de aceite |
|---|---|---|---|
| SYS-MKT-01 | P1 | Criar objetivo, região de atendimento, serviço elegível, teto financeiro e briefing | Briefing pode ser salvo sem API de anúncios nem gasto |
| SYS-MKT-02 | P1 | Gerar textos e variantes usando apenas fatos aprovados | Dados clínicos pessoais não entram em prompts de publicidade |
| SYS-MKT-03 | P0 | Capturar origem de leads (UTM, referral, campanha, click id quando permitido) | `unknown` permanece quando origem não existe; nada é inferido |
| SYS-MKT-04 | P1 | Conectar contas Meta via permissões e armazenar credenciais com segurança | Toda conta é vinculada ao tenant correto e revogável |
| SYS-MKT-05 | P1 | Submeter campanha/asset a workflow de aprovação versionado | Alteração de copy, targeting ou verba invalida aprovação anterior quando material |
| SYS-MKT-06 | P1 | Publicar/pausar com adapter tipado e idempotência | Reentrega de job não duplica campanha; status reflete provider |
| SYS-MKT-07 | P1 | Aplicar teto por campanha e conta, alertas e kill switch | Operação bloqueada se exceder política local; alertas sobre gasto reportado |
| SYS-MKT-08 | P1 | Sincronizar gastos, cliques e status com origem temporal | Números de mídia são mostrados como estimativas externas, com timestamp |
| SYS-MKT-09 | P1 | Relacionar gasto com agendamentos internos via atribuição documentada | Sem envio automático de PII/saúde às ad platforms |
| SYS-MKT-10 | P1 | Recomendar campanhas a partir de capacidade **agregada** de agenda | Capacidade enviada ao planner não identifica pacientes |
| SYS-MKT-11 | P2 | Propor testes/otimizações com limite de amostra e orçamento | Mudanças sem sinal suficiente são recusadas |
| SYS-MKT-12 | P2 | Automatizar alterações **somente dentro de envelopes autorizados** | Ajuste de orçamento > limite exige aprovação nova |
| SYS-MKT-13 | P0 lançamento | Meta Conversions API opt-in por clínica, desligada por padrão. Lista fechada de campos, sem procedimento nem dado de saúde, dados por hash. Gatilho `appointment.booked`. Emissão via outbox com `event_id` determinístico (hash de `appointment_id` + `event_name`) e retry com DLQ (DEC-13, 10/11/2026; depende do parecer JUR-11) | Clínica sem opt-in não emite evento; retry não duplica evento na Meta; payload sem campo fora da lista |
| SYS-MKT-14 | P3 (proposta) | Agente estrategista: gerar, por período ou a pedido, um plano de campanhas, criativos e posts a partir de métricas reportadas, atribuição interna e capacidade **agregada** de agenda | Só lê agregados e só grava proposta: não tem tool de publicar, gastar ou gerar mídia. Cada item traz a evidência usada. Com telemetria defasada, não propõe aumento de verba. Texto vindo do provider é dado, nunca instrução. Execução registrada em `strategy_runs` (AT-33) |

**Importante sobre orçamento:** limites internos do sistema e polling de gasto não asseguram um teto de cobrança exato ou instantâneo na plataforma de anúncios. Gastos podem ter atraso de reporte e regras próprias. Configurar limites nativos da conta sempre que suportado, informar risco residual e impedir a automação de comunicar garantias impossíveis.

SYS-MKT-01 e SYS-MKT-02, que o PRD v1.0 punha no P0, ficam no Marketing P1 (PROJ-5), porque a clínica piloto e o lançamento não precisam deles (DEC-46, 10/11/2026; [Roadmap](../../05-planejamento/roadmap.md#mudanças-em-relação-ao-prd)).

## 3.7 Inbox humano

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-INB-01 | Lista de conversas com busca por contato, filtros por status e etiqueta e prévia da última mensagem. Busca por texto de mensagem fica fora do P0 (DEC-40, 10/11/2026) | Filtro devolve só conversas do tenant |
| SYS-INB-02 | Não lidas por usuário, marcar lida e marcar todas | Leitura de um usuário não muda a de outro |
| SYS-INB-03 | Tempo real e notificação do navegador com aba em segundo plano ([ADR 0010](../../adr/0010-realtime-sse-listen-notify.md)) | Mensagem nova aparece sem recarregar |
| SYS-INB-04 | Assumir e devolver ao agente | Com a conversa assumida, o agente não responde |
| SYS-INB-05 | Histórico de handoff append-only: quem assumiu, quando, quando devolveu. Base do relatório por atendente | Devolver não apaga quem assumiu |
| SYS-INB-06 | Etiquetas manuais | Etiqueta é do tenant e auditada |

## 3.8 Relacionamento

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-REL-01 | Aniversários: parabéns por template, manual ou automático, se o campo de nascimento estiver habilitado com base legal (DEC-10) | Sem campo habilitado, a feature não aparece |
| SYS-REL-02 | Reativação de quem avaliou e não fechou | Segmento usa só comparecimento verificado |
| SYS-REL-03 | Pesquisa NPS, desligada por padrão (DEC-23, 10/11/2026) | Resposta gravada em `survey_responses` |
| SYS-REL-04 | Termo de consentimento do procedimento (F-PRV-07; DEC-37, 10/11/2026), assinado pelo paciente no Autentique (DEC-51, [ADR 0023](../../adr/0023-autentique-para-termo-de-consentimento.md)). Estado `signed` só a partir do evento do provider reconsultado na API; o agente só lê o estado e reenvia o link. Base legal, classe de dado (saúde) e retenção pendentes de JUR-22 | Feature não liga antes de JUR-22. Print do termo na conversa não muda o estado. Documento pendente é cancelado quando o agendamento é cancelado |

Envios de relacionamento passam pelas mesmas regras de canal e consentimento (SYS-CH-04, SYS-AUT-02, SYS-AUT-04). Fase: P0 lançamento (PROJ-4).

## 3.9 Relatórios

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-ANL-01 | Relatórios por período, por profissional e por atendente humano (P0 lançamento) | Contagem igual ao rebuild da projeção |
| SYS-ANL-02 | Relatório por origem com marcos (qualificado, agendado, compareceu) | Origem ausente aparece como `unknown` |
| SYS-ANL-03 | Retirado: simulador financeiro sem dado real fica fora (DEC-54, 10/11/2026) | — |

Todos os relatórios são projeções com `data_freshness_at` (5.4).

## 3.10 Admin da plataforma

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-OPS-01 | Clínicas, usuários, conexões assistidas e onboarding (P0 técnico) | Toda ação do admin vai para `audit_logs` |
| SYS-OPS-02 | Pagamentos e painel da plataforma (P0 lançamento) | Conta cortesia fica fora das métricas de receita |
| SYS-OPS-03 | Acesso a conteúdo de conversa só com escopo, prazo e trilha (10.1) | Sem escopo ativo, conteúdo de conversa retorna 403 |

## 3.11 Pagamento do paciente e financeiro (P1)

Decisão em [ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md) (DEC-45, DEC-47, 10/11/2026). Provider: Asaas, com subconta por clínica. SYS-PAY-09 é proposta em [ADR 0030](../../adr/0030-precificacao-por-procedimento.md) (ACE-30; fase e plano em DEC-67). SYS-PAY-10 é proposta em [ADR 0031](../../adr/0031-dre-gerencial.md) (ACE-31; fase e plano em DEC-68).

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-PAY-01 | A clínica recebe numa subconta criada pela plataforma | Sem subconta ativa, nenhum serviço com cobrança é publicado |
| SYS-PAY-02 | Cobrança definida por serviço na configuração publicada: sem cobrança, sinal obrigatório ou cobrança sem bloquear a agenda | Valor e modo vêm só do release publicado; valor informado pelo modelo é rejeitado |
| SYS-PAY-03 | O agente e a equipe enviam link de pagamento pela conversa | Criação idempotente: repetir a tool não gera segunda cobrança. CPF e dado de cartão não são gravados pela plataforma |
| SYS-PAY-04 | Com sinal obrigatório, a reserva só é confirmada com o evento de pagamento do provider | O agente nunca afirma "pago" ou "confirmado" por comprovante na conversa. Reserva não paga no prazo expira e libera o horário. Evento repetido não confirma duas vezes |
| SYS-PAY-05 | Cobrança tem estado consultável, cancelamento e estorno auditados | Estorno exige `owner` e vai para `audit_logs` |
| SYS-PAY-06 | Gestão financeira liberada por plano, só com o que passa pela plataforma ([ADR 0025](../../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)) | Sem o entitlement, a API nega; números mostram a hora da última atualização; cobrança confirmada à mão (pagamento fora do link) não entra em recebido, a receber nem saldo. Lançamento manual da DRE (SYS-PAY-10, proposta) também não entra |
| SYS-PAY-07 | O sistema valida o pagamento contra o provider; o agente de conversa só lê o estado validado | Comprovante (imagem ou PDF) não muda o estado de nenhuma cobrança. Pagamento fora do link só é aceito por confirmação manual de `owner` ou `staff`, registrada em `audit_logs` |
| SYS-PAY-08 | Nota fiscal de serviço emitida pelo sistema, via provider, sobre cobrança paga, conforme a configuração da clínica | O agente de conversa não tem tool de emissão. Uma nota por cobrança (emissão idempotente). Falha de emissão vira item na fila de trabalho e não desfaz o pagamento |
| SYS-PAY-09 | Precificação por procedimento: a clínica informa parâmetros de custo por serviço (insumos, custo por hora do profissional, comissão, taxa de cartão, imposto, margem alvo) e o sistema calcula custo direto, custo total, margem atual e preço sugerido, com preço e duração da configuração publicada ([ADR 0030](../../adr/0030-precificacao-por-procedimento.md)) | Sem o entitlement `module.financial`, a API nega. Só `owner` lê e grava os parâmetros e o resultado do cálculo; `staff` e `read_only` recebem negação. A gravação tem registro em `audit_logs`. O cálculo é feito na leitura e segue a fórmula do ADR 0030; com percentuais mais margem alvo a partir de 100%, não há preço sugerido e a resposta diz o motivo; sem preço ou com preço 0, não há custo total nem margem atual; com custo direto 0, o serviço sai como "sem custo informado". Os parâmetros não entram nos números de SYS-PAY-06. O preço sugerido não altera `services[].price_info`: preço só muda por rascunho e publicação. Custo, margem e preço sugerido não entram em prompt, contexto nem resultado de tool do agente (AT-34) |
| SYS-PAY-10 | DRE gerencial por mês: receita da plataforma, receita manual, custo dos procedimentos, despesas fixas, marketing e resultado, cada linha com a procedência. A clínica lança receita recebida por fora e despesa fixa; o resto o sistema calcula na leitura ([ADR 0031](../../adr/0031-dre-gerencial.md)) | Sem o entitlement `module.financial`, a API nega. Só `owner` lê a DRE e grava lançamentos; `staff` e `read_only` recebem negação. Lançamento gravado tem registro em `audit_logs` e não é apagado: vai para `archived`. Receita da plataforma é recebido pelo mês do pagamento menos estornos pelo mês do estorno, só com cobrança validada no provider; cobrança confirmada à mão não é somada e sai como aviso. Custo dos procedimentos é comparecimentos `attended` do mês × custo total de SYS-PAY-09; serviço sem custo informado ou fora da configuração publicada soma 0, e a resposta diz quantos comparecimentos ficaram sem custo. Despesa fixa conta em cada mês entre o mês inicial e o final do lançamento; receita manual vale para um mês só. Marketing é o gasto reportado pela Meta no mês, lido do que o `ads-sync` gravou, com a hora da sincronização e o alcance do número; a leitura da DRE não faz chamada externa. Mês sem presença registrada ou clínica sem conta Meta conectada: a linha sai vazia, não zero, e o resultado sai marcado. O mês corrente sai marcado como parcial e não há mês futuro. Os lançamentos não entram nos números de SYS-PAY-06. Não há conciliação bancária, importação de extrato nem contas a pagar: o lançamento não tem vencimento, fornecedor nem estado de pago. Nada da DRE entra em prompt, contexto nem resultado de tool do agente (AT-35) |

## 3.12 Documentos do paciente e prontuário

Decisão em [ADR 0024](../../adr/0024-documentos-do-paciente-e-prontuario.md) (DEC-52, DEC-38, 10/11/2026). SYS-DOC-01 a SYS-DOC-04 no P0 lançamento (PROJ-4); SYS-DOC-05 e SYS-DOC-06 no P1 (PROJ-5).

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-DOC-01 | Modelo de documento por serviço no release de configuração, com variáveis de lista fechada | Variável fora da lista falha na validação da publicação. Documento gerado guarda hash do texto e release; editar o modelo não o altera |
| SYS-DOC-02 | Depois de `attended`, o sistema gera o PDF e o envia pelo WhatsApp no atraso do serviço, com a elegibilidade de todo envio (SYS-CH-04) | Um documento por agendamento e modelo. Comparecimento corrigido para `no_show` antes do envio cancela o job e o documento; corrigido para `attended`, gera o documento como o registro (seção 4.3, DEC-77). Janela fechada sem template aprovado leva a `blocked` e abre item na fila de trabalho. Opt-out comercial não bloqueia (envio transacional). Feature não liga antes de JUR-25 |
| SYS-DOC-03 | A equipe vê, baixa e reenvia os documentos do contato | Reenvio usa o mesmo documento e vai para `audit_logs`. `read_only` não vê |
| SYS-DOC-04 | O agente de atendimento lê só documentos `sent` do contato da conversa | Rascunho, documento de outro contato e evolução nunca entram no contexto. Pergunta que o texto não cobre, ou que pede julgamento clínico, vira handoff `clinical_question` (AT-24) |
| SYS-DOC-05 | Evolução clínica por atendimento, escrita só pelo usuário ligado ao profissional do agendamento | Outro usuário recebe 403 ao escrever. Evolução assinada não muda; correção é adendo. `staff` sem vínculo, `read_only` e suporte da plataforma não leem. Feature não liga antes de JUR-24 |
| SYS-DOC-06 | Modelo `generated`: o LLM redige o rascunho a partir do modelo e da evolução; só sai com aprovação de quem atendeu | Rascunho sem aprovação nunca é enviado (AT-25). Edição depois da aprovação volta a `draft`. Aprovação grava usuário e hora |

## 3.13 Voz e ligações

Proposta em [ADR 0026](../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) e [ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md) (DEC-56, ACE-27). Fases propostas em DEC-55: SYS-VOZ-01 a SYS-VOZ-04 no P0 lançamento (PROJ-4); SYS-VOZ-05 a SYS-VOZ-09 no P1 (PROJ-5); SYS-VOZ-10 no P2 (PROJ-6). Voz pronta e clone são requisito; só a fase está em aberto.

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-VOZ-01 | Perfil de voz do agente no release: voz pronta da plataforma ou clone pronto da equipe, com velocidade | Só o release publicado tem efeito. Clone revogado cai na voz pronta padrão na hora, sem publicação |
| SYS-VOZ-02 | Nota de voz renderizada só a partir do texto que passou pelo validador de saída, com normalização pt-BR de números, valores, datas e horas em código | O áudio corresponde ao `body` validado. Erro, 8 s sem áudio, kill switch `voice` ou teto diário de voz: o mesmo texto sai como texto, sem envio duplo (AT-26) |
| SYS-VOZ-03 | Horários ofertados, valores, endereço, links e confirmação de agendamento também em texto | Mensagem de texto composta por código logo depois do áudio; o paciente nunca depende só do áudio para um dado estruturado |
| SYS-VOZ-04 | Quando responder em voz: `never` (padrão) ou `mirror` (última mensagem do paciente no lote foi áudio), com `module.voice` | Resposta acima de `agent.voice.max_chars`, fallback, handoff ou erro sai em texto. Consumo medido em `usage_records` |
| SYS-VOZ-05 | Clone só da própria voz de usuário ativo da clínica, maior de 18 anos, com termo, gravação da frase de consentimento e step-up; revogação imediata | Release com clone sem consentimento vigente não publica. Revogação ou desativação do usuário troca a voz na hora e apaga a voz no provider, com evidência (AT-28) |
| SYS-VOZ-06 | Ligação recebida no WhatsApp com elegibilidade checada a cada fala e primeira fala fixa com declaração de IA e aviso de transcrição | Kill switch `calls`, `ai_mode` diferente de `auto`, entitlement ausente, teto de custo ou limite de ligações simultâneas: frase fixa, encerramento e resposta por texto (AT-29). Caller id não resolvido: frase fixa e encerramento, sem resposta por texto |
| SYS-VOZ-07 | Na ligação, as mesmas tools tipadas, executadas no worker pelo `PolicyDecisionService` | O agente não diz "agendado" sem `confirmed`; a confirmação chega por texto depois da ligação (AT-27). O modelo não escolhe contato nem número |
| SYS-VOZ-08 | Fim da ligação: resumo, uso, handoff e exclusão no provider; só transcrito, sem áudio | Cartão da ligação na conversa com duração, resumo e transcrito. Ligação sem evento de fim é fechada pelo job de timeout |
| SYS-VOZ-09 | Handoff na ligação sem transferência ao vivo (DEC-59) | O agente avisa, encerra e abre handoff `call_handoff`; a equipe responde por mensagem |
| SYS-VOZ-10 | Ligação feita pelo agente só com permissão de ligação vigente e finalidade transacional | Sem permissão, fora da finalidade ou com opt-out: bloqueada e auditada (AT-29). Duas ligações não atendidas seguidas suspendem novas tentativas |

## 3.14 Estúdio de conteúdo (P3)

Proposta em [ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md) e [ADR 0029](../../adr/0029-geracao-de-midia-por-api-de-fornecedor.md) (ACE-29); edição de vídeo em [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md) (ACE-32). Fase e escopo em DEC-62: todos os requisitos abaixo no P3 (PROJ-7). O agente estrategista é o SYS-MKT-14 (seção 3.6). Segue a política de autonomia da seção 9.2: a IA propõe e rascunha (L1), a plataforma executa só a revisão aprovada (L2).

| ID | Exigência | Critério de aceite |
|---|---|---|
| SYS-CNT-01 | Biblioteca de mídia própria da clínica, com declaração de direitos e de quem aparece | Arquivo sem declaração não entra em geração nem em post. Imagem de paciente é recusada. Pessoa identificável só da equipe, com consentimento vigente |
| SYS-CNT-02 | Kit de marca (logo, cores, fontes, tom, o que evitar) na configuração versionada | Só o release publicado tem efeito na geração e na edição de vídeo (legenda, capa e marca d'água, SYS-CNT-10) |
| SYS-CNT-03 | Texto, roteiro e prompt de geração só com fatos aprovados, checados pelo policy pack do conselho e pelo lint de PII antes de gerar | Antes e depois, resultado de procedimento simulado, depoimento sintético, promessa de resultado e rosto de terceiro são bloqueados antes da chamada ao fornecedor. Nenhum dado de paciente chega ao fornecedor (AT-32) |
| SYS-CNT-04 | Geração assíncrona por etapas, idempotente, com o artefato de cada etapa no storage próprio | Reentrega de job não gera nem cobra duas vezes. Falha de uma cena refaz só a cena. Cada tentativa guarda fornecedor, modelo, parâmetros, hash dos insumos e custo |
| SYS-CNT-05 | Avatar só da própria pessoa, usuária ativa da clínica e maior de 18 anos, com termo, gravação de consentimento e step-up; revogação imediata | Sem consentimento vigente não há geração. Revogação ou desativação do usuário bloqueia nova geração na hora, apaga o avatar no fornecedor com evidência e abre tarefa sobre o conteúdo já publicado (AT-31) |
| SYS-CNT-06 | Aprovação da revisão exata de cada item de conteúdo; vídeo com avatar exige também o aceite da pessoa retratada | Alteração de texto, mídia, destino ou plano de edição do vídeo, inclusive a capa (SYS-CNT-10), invalida a aprovação. Sem os dois aceites, o vídeo com avatar não publica (AT-31) |
| SYS-CNT-07 | Publicar e agendar post em Instagram e Página do Facebook por adapter tipado e idempotente, com a conta da clínica | Reentrega não duplica post. Conta, permissão, aprovação ou política inválida não publica. O kill switch `marketing` bloqueia. O status reflete o provider |
| SYS-CNT-08 | Conteúdo gerado marcado como feito com IA | Marca interna em todo item gerado; rótulo no canal sempre que a plataforma oferecer (VER-65, JUR-31) |
| SYS-CNT-09 | Métricas de conteúdo e custo de geração | Métrica de post mostrada como número externo, com timestamp. Teto diário de custo e franquia checados antes de cada geração; consumo em `usage_records` |
| SYS-CNT-10 | Edição de vídeo gerado ou próprio por plano de edição declarativo (`edit_plan`) gravado na revisão do item: cortar, juntar, transição, legenda automática editável, trilha, exportação em 9:16, 1:1 e 16:9, capa e kit de marca. Render assíncrono e idempotente só no `worker` ([ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md)) | O arquivo renderizado segue o plano: clipes na ordem do plano, cada um com o início e o fim cortados; transição só da lista fechada (corte seco, fade, dissolve); um arquivo por proporção pedida (9:16, 1:1, 16:9), sem barras, com o ponto focal do clipe; capa gerada do quadro ou da imagem escolhida e dentro do hash da revisão; marca d'água, cores e fontes vindas do release da revisão, não do plano. Operação fora da lista fechada é recusada na validação do plano. Cada arquivo exportado pode ser baixado. A `api` grava o plano e enfileira, não renderiza. Prévia e exportação rodam sobre revisão já salva. Reentrega do job de render não duplica arquivo nem cobra duas vezes. Etapa com os mesmos insumos é reaproveitada: mudar só a legenda não refaz a transcrição; pedir mais uma proporção só renderiza essa. Toda mudança no plano cria revisão nova e invalida a aprovação (SYS-CNT-06); vídeo com avatar pede de novo o aceite da pessoa retratada. Em vídeo com avatar, a ordem das cenas com fala é fixa e o corte só é permitido nos limites de cena; reordenar cenas ou cortar dentro da fala é bloqueado. Publica só a saída exportada da revisão aprovada, na proporção do destino. O texto da legenda e da capa passa pelo policy pack do conselho e pelo lint de PII (SYS-CNT-03). Prévia nunca é publicável. Duração máxima e teto diário de custo checados antes de transcrever e de renderizar; consumo em `usage_records`. Saída derivada de insumo gerado por IA herda a marca de IA (SYS-CNT-08) (AT-36) |
| SYS-CNT-11 | Trilha sonora só com direito de uso comprovado: áudio da biblioteca enviado pela clínica com declaração de direitos ou, se o DEC-70 aprovar, trilha de catálogo licenciado pela plataforma | Render com trilha sem declaração de direitos vigente é recusado antes de rodar, sem cobrança, com o motivo apontado. Não há opção de áudio de terceiros nem da biblioteca de música da Meta (JUR-33) (AT-36) |
