# Catálogo de features

Catálogo funcional da plataforma nova (`autosales`). Diz o que cada ator consegue fazer, em que fase, quais requisitos do [System PRD](system-prd.md) a feature cobre e quais capacidades da v0 (Glow Hub) ela substitui.

Estado: **proposta**, 08/11/2026. Base: [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md).

## Como ler

O produto é desenhado do zero a partir dos problemas das clínicas ([Visão](../00-visao/visao-da-plataforma.md), [PRD](system-prd.md)). As telas, rotas, nomes e tabelas da v0 não são referência de desenho. A v0 entra de três formas:

| Papel da v0 | Onde aparece aqui |
|---|---|
| Piso de features | Coluna "v0" e a [checagem de piso](#checagem-de-piso). Toda capacidade da [matriz de paridade](matriz-de-paridade.md) tem destino. Paridade é de capacidade, não de tela, nome, schema ou comportamento |
| Lições | Requisitos embutidos nas features (ex.: teto no buffer, histórico de handoff append-only, sync de templates). Fonte: [Operação e lições](../01-estado-atual/operacao-e-licoes.md) e [Revisão do PRD](revisao-do-prd.md) |
| Fonte de dados | [F-OPS-08](#administração-da-plataforma-ops) e [Mapeamento de dados](../05-migracao/mapeamento-de-dados.md). O ETL se adapta ao modelo novo |

A coluna "Coberta por" da matriz aponta a feature `F-*` ou a descontinuação ([legenda](matriz-de-paridade.md#legenda)).

Onde cada feature vive:

| Assunto | Documento |
|---|---|
| Telas, navegação e fluxos | [UX e interface](../03-arquitetura/ux-e-interface.md) |
| O que é configurável e como versiona | [Configurações](../03-arquitetura/configuracoes.md) |
| Entidades e estados | [Modelo de dados](../03-arquitetura/modelo-de-dados.md) |
| Comportamento do agente | [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Ordem e esforço | [Roadmap](../06-planejamento/roadmap.md) e [Épicos](../06-planejamento/epicos.md) |

### Legenda

**ID:** `F-<DOM>-NN`. Os códigos de domínio não repetem os prefixos da matriz (`INB`, `AGT`...) nem os do PRD com `SYS-`.

**Ator**

| Valor | Quem | Papel no alvo |
|---|---|---|
| Dono | Dono da clínica | `owner` |
| Equipe | Equipe da clínica | `staff` |
| Leitura | Membro só leitura | `read_only` |
| Paciente | Contato externo, sem login | — |
| Operação | Operação da plataforma | `platform_support_scoped` e papéis de plataforma |
| Sistema | Agente ou worker agindo sozinho | `sales_agent`, `marketing_agent`, `system_worker` (PRD 1.1) |

**Fase** (alinhada a [Escopo e fases](../00-visao/escopo-e-fases.md) e ao [Roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-milestones-e-migração))

| Valor | Milestone | Equivale na matriz |
|---|---|---|
| Fundação | M0d (design) e M0 | Paridade |
| P0 técnico | M1, M2, M3a | Paridade |
| Cutover | M3b, M3c | — |
| P0 lançamento | M4 | Pós-cutover |
| P1 | M5 | P1 |
| P2 | M6 | P2 |

`*` na fase: depende de confirmar uso real com as clínicas ou de decisão pendente, com a mesma regra da [matriz](matriz-de-paridade.md#legenda). `Dn` aponta a decisão em [Decisões pendentes](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto).

**PRD:** IDs `SYS-*`, `NFR-*` ou seção. "—" quando o PRD não cobre (lacuna registrada na [revisão](revisao-do-prd.md#edições-recomendadas-ao-prd)).

**v0:** IDs da [matriz de paridade](matriz-de-paridade.md). "Novo" quando a v0 não tem a capacidade.

## Problemas que o produto resolve

Ponto de partida do desenho. Derivado da [Visão](../00-visao/visao-da-plataforma.md#problema) e das seções 1 e 3 do PRD.

| # | Problema da clínica | Domínios |
|---|---|---|
| PB-1 | Lead espera resposta e esfria, inclusive fora do horário | Agente de IA, Atendimento |
| PB-2 | Conversa não vira consulta marcada na agenda real | Agente de IA, Agenda |
| PB-3 | Paciente marcado falta | Agenda, Automações |
| PB-4 | Lead some por falta de acompanhamento | Automações, Contatos e CRM |
| PB-5 | A clínica não sabe de onde vêm os pacientes nem o que converte | Analytics, Marketing |
| PB-6 | A clínica precisa controlar o que a IA diz e faz, com segurança jurídica | Configuração, Agente de IA, Privacidade |
| PB-7 | Anúncio gasta verba sem controle e pode expor dado de paciente | Marketing |
| PB-8 | A plataforma precisa operar e cobrar muitas clínicas com pouca gente | Onboarding, Conta e cobrança, Administração |

## Mapa de domínios

```mermaid
flowchart LR
  P[Paciente] --> IAG[Agente de IA]
  IAG --> ATD[Atendimento]
  IAG --> AGN[Agenda]
  IAG --> CRM[Contatos e CRM]
  AUT[Automações] --> P
  CFG[Configuração da clínica] --> IAG
  CFG --> AUT
  AGN --> ANL[Analytics]
  CRM --> ANL
  MKT[Marketing] --> CRM
  PRV[Privacidade e compliance] -.checa.-> AUT
  PRV -.checa.-> ATD
  ONB[Onboarding] --> CFG
  OPS[Administração da plataforma] --> ONB
  COB[Conta e cobrança] -.libera.-> CFG
  EQP[Equipe e acesso] -.autoriza.-> ATD
```

## Atendimento (ATD)

Onde a equipe acompanha e assume conversas. Resolve PB-1 e PB-3.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ATD-01 | Caixa de entrada | Ver todas as conversas da clínica, buscar por nome ou telefone, filtrar por estado, responsável, etiqueta, não lidas e "precisa de humano". Abrir o histórico com separação por dia | Dono, Equipe, Leitura | P0 técnico | PRD 6.2 | INB-01 |
| F-ATD-02 | Não lidas por pessoa | Cada usuário vê o que ainda não leu. Marca uma conversa ou todas como lidas | Dono, Equipe | P0 técnico | — | INB-02 |
| F-ATD-03 | Tempo real | Lista e conversa aberta atualizam sozinhas quando chega mensagem, muda status ou alguém assume | Dono, Equipe, Leitura | P0 técnico | — | INB-03 |
| F-ATD-04 | Assumir e devolver | Assumir a conversa (o agente para de responder nela) e devolver ao agente. Ver quem assumiu, quando, por quê e o contexto deixado pelo agente. O histórico de handoffs é preservado | Dono, Equipe | P0 técnico | SYS-AI-06, SYS-CH-05 | INB-05 |
| F-ATD-05 | Responder dentro da janela | Escrever texto livre enquanto a janela de 24h está aberta. Ver quanto tempo falta. Fora da janela, a interface oferece só templates | Dono, Equipe | P0 técnico | SYS-CH-04 | INB-06, INB-14 |
| F-ATD-06 | Enviar mídia | Gravar e enviar áudio como mensagem de voz, enviar imagem e documento com legenda. Tipo e tamanho validados antes do envio, com erro claro | Dono, Equipe | P0 técnico | — | INB-07, INB-08 |
| F-ATD-07 | Ver mídia recebida | Ouvir, ver e baixar áudio, imagem, vídeo e documento do paciente. Ver a transcrição ou descrição usada pelo agente | Dono, Equipe, Leitura | P0 técnico | PRD 5.1 | INB-09 |
| F-ATD-08 | Enviar template | Escolher um template aprovado, preencher variáveis, ver a prévia e enviar | Dono, Equipe | P0 técnico | SYS-CH-04 | INB-10 |
| F-ATD-09 | Iniciar conversa | Começar conversa com número novo, com contato existente ou a partir de uma oportunidade, por template. Exige registrar a base legal do contato ativo (D3). Se a conversa já existe, abre a existente | Dono, Equipe | P0 técnico (D3) | SYS-CH-04 | INB-11, FUN-06 |
| F-ATD-10 | Etiquetas | Aplicar e remover etiquetas livres da clínica e filtrar por elas. Etiqueta livre é separada da classificação de desfecho feita pelo agente | Dono, Equipe | P0 técnico | — | INB-12 |
| F-ATD-11 | Status de entrega | Ver por mensagem se foi enviada, entregue, lida ou falhou, com o motivo da falha. O status nunca regride | Dono, Equipe, Leitura | P0 técnico | SYS-CH-07 (estende com `read`, E10 da revisão) | INB-13, AGT-04 |
| F-ATD-12 | Sugestão de resposta | Pedir à IA um rascunho de resposta com base na conversa e na configuração publicada. Nada é enviado sem a pessoa | Dono, Equipe | P0 técnico* | — | INB-15 |
| F-ATD-13 | Painel do contato na conversa | Ao lado da conversa: dados do contato, oportunidade, consultas e ações rápidas (agendar, remarcar, mudar etapa, etiquetar) sem sair da conversa. Gate de paridade: dados do contato, próximos agendamentos e atalho Agendar. Remarcar, mudar etapa, etiquetar e opt-out no painel: P0 lançamento ([UX](../03-arquitetura/ux-e-interface.md)) | Dono, Equipe | P0 técnico (gate: contato, agendamentos, atalho Agendar); P0 lançamento (restante) | SYS-CRM-03 | INB-17 |
| F-ATD-14 | Lido e "digitando" | O paciente vê a mensagem como lida e o indicador de digitação enquanto o agente ou a equipe prepara a resposta | Sistema | P0 técnico | — | INB-18 |
| F-ATD-15 | Prioridade do lead | Ver e ordenar conversas pela chance de conversão do lead, calculada no servidor com regra documentada | Dono, Equipe | P0 lançamento | — | INB-16 |
| F-ATD-16 | Fila de trabalho | Uma lista única do que precisa de ação humana: confirmações do dia seguinte (com link de vídeo e atalho para a conversa), handoffs abertos, agendamentos em reconciliação, conversas sem resposta. Marcar como feito e registrar o resultado. Proposta: substitui o painel D-1 da v0 | Dono, Equipe | P0 técnico | SYS-SCH-07, SYS-AI-06 | AGD-10, ROT-03 |

## Agente de IA (IAG)

O agente que atende o paciente no WhatsApp. Resolve PB-1 e PB-2. Desenho em [Agent runtime](../03-arquitetura/agent-runtime.md).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-IAG-01 | Atendimento no WhatsApp | O paciente conversa a qualquer hora. O agente entende a intenção e responde só com fatos da configuração publicada e resultados de ferramentas. Um runtime para todas as clínicas | Paciente, Sistema | P0 técnico | SYS-AI-01, SYS-AI-02, SYS-AI-03, SYS-AI-05, SYS-CH-01, SYS-CH-02, SYS-CH-03, NFR-03 | AGT-01, AGT-02, AGT-11, PLT-01 |
| F-IAG-02 | Entender mídia | O paciente manda áudio, imagem ou PDF e o agente responde ao conteúdo (transcrição, descrição, leitura). Vídeo e tipos não suportados têm resposta definida | Paciente, Sistema | P0 técnico | SYS-AI-01 | AGT-08, AGT-09, AGT-10 |
| F-IAG-03 | Mensagens em sequência | O paciente manda várias mensagens seguidas e recebe uma resposta ao conjunto. A espera tem teto desde a primeira mensagem do lote. Reações de emoji não disparam resposta | Paciente, Sistema | P0 técnico | NFR-03 | AGT-05, AGT-07 |
| F-IAG-04 | Resposta em partes | Respostas longas saem em várias mensagens curtas, conforme a persona | Sistema | P0 técnico | — | AGT-12 |
| F-IAG-05 | Agendar pela conversa | O paciente pede horário, recebe opções verificadas na agenda real (quantidade definida em policy), escolhe, e só ouve "agendado" depois da confirmação. Também remarca e cancela pela conversa | Paciente, Sistema | P0 técnico | SYS-SCH-01 a SYS-SCH-06, SYS-AI-04 | AGT-13, AGT-14 |
| F-IAG-06 | Registrar o lead | O agente grava nome (recusa o que não parece nome), serviço de interesse, desfecho, classificação de não-paciente, etapa do funil e campanha de origem, por ferramentas tipadas | Sistema | P0 técnico | SYS-CRM-01, SYS-AI-01, SYS-AI-04 | AGT-15, AGT-16, AGT-17, MAR-06 |
| F-IAG-07 | Passar para humano | O agente transfere quando o paciente pede, quando a pergunta é clínica ou sensível e quando não consegue seguir. Deixa motivo e resumo. A equipe é avisada ([F-BAS-02](#base-do-console-bas)) | Paciente, Sistema | P0 técnico | SYS-AI-06, SYS-CH-05, PRD 1.3 | AGT-18 |
| F-IAG-08 | Proteções do agente | Freio contra loop com outros robôs, limites por conversa (tokens, chamadas, tempo) e resposta segura quando modelo ou canal falham. Nunca confirma algo que não aconteceu | Sistema | P0 técnico | SYS-AI-08, SYS-CH-06 | AGT-06 |
| F-IAG-09 | Simulador | Conversar com o agente num chat web usando a configuração em rascunho ou a publicada, sem enviar mensagens nem reservar horários reais. Ver as ferramentas que ele chamaria | Dono, Equipe, Operação | P0 técnico | SYS-ID-03 | AGC-08 |
| F-IAG-10 | Avaliações e gate | Dataset versionado de conversas por clínica. Mudança de modelo, prompt base ou policy só é publicada se passar nas suítes de paridade e segurança | Operação | P0 técnico | PRD 7.4 | Novo |
| F-IAG-11 | Rastro de decisões | Para cada resposta e ação, ver a versão da configuração, o modelo e as ferramentas usadas, sem PII nos traces. A clínica vê um resumo; a operação vê o detalhe sob acesso escopado | Dono, Operação | P0 técnico | SYS-AI-07, SYS-CFG-04 | Novo |
| F-IAG-12 | Pausar o agente | Pausar o agente numa conversa, num canal ou na clínica inteira (kill switch). Inbound novo vira handoff | Dono, Operação | P0 técnico | SYS-CFG-05 | INB-05 (parcial) |
| F-IAG-13 | Chat web no site da clínica | O paciente conversa com o agente num widget no site da clínica, com as mesmas regras do WhatsApp | Paciente, Sistema | P2 (sob demanda) | PRD 1.2, PRD 12.1 | Novo |

## Agenda (AGN)

Agenda da clínica, ligada ao Google Calendar. Resolve PB-2 e PB-3.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-AGN-01 | Ver agenda | Ver dia, semana e mês, filtrar por profissional e unidade, ir para hoje. Atualiza em tempo real | Dono, Equipe, Leitura | P0 técnico | — | AGD-01 |
| F-AGN-02 | Agendar manualmente | Escolher serviço, profissional e horário verificado; buscar ou cadastrar o contato na hora. A reserva passa pelas mesmas regras do agente | Dono, Equipe | P0 técnico | SYS-SCH-01 a SYS-SCH-04 | AGD-02 |
| F-AGN-03 | Remarcar e cancelar | Remarcar sem perder o horário antigo se o novo falhar. Cancelar com motivo. Não existe exclusão: cancelamento fica auditado | Dono, Equipe | P0 técnico | SYS-SCH-05, SYS-SCH-06 | AGD-03, AGD-04, AGD-06 |
| F-AGN-04 | Editar agendamento | Editar observações e campos sem efeito na agenda. Mudar profissional, duração ou unidade passa pelo fluxo de remarcação ([F-AGN-03](#agenda-agn)), com nova verificação de disponibilidade | Dono, Equipe | P0 técnico | SYS-SCH-02, SYS-SCH-05, PRD 4.5 | AGD-05 |
| F-AGN-05 | Confirmação de presença | Registrar que o paciente confirmou que vem, separado do estado da reserva | Dono, Equipe, Sistema | P0 técnico | — (C3 da revisão; conflito com PRD 4.3) | AGD-07 |
| F-AGN-06 | Comparecimento | Marcar compareceu ou faltou. Só fonte confiável gera comparecimento; confirmação por mensagem não gera | Dono, Equipe | P0 técnico | SYS-SCH-08 | AGD-08 |
| F-AGN-07 | Detalhe do agendamento | Ver contato, histórico de consultas, primeiro contato e resumo da conversa que originou o agendamento | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03 | AGD-09 |
| F-AGN-08 | Google Calendar | Conectar a agenda de cada profissional. Eventos criados, alterados e cancelados no Google, com link de vídeo para avaliação online. Ocupação externa respeitada na disponibilidade (regra de evento de dia inteiro em [ADR 0014](../adr/0014-calendar-provider-google.md)) | Dono, Sistema | P0 técnico | SYS-SCH-01, SYS-SCH-02, SYS-SCH-07 | AGD-11, AGD-12, AGD-13, AGT-14 |
| F-AGN-09 | Reconciliação | Mudanças feitas direto no Google entram na plataforma. Divergência ou timeout ambíguo vira pendência na fila de trabalho, com ação sugerida | Sistema, Dono, Equipe | P0 técnico | SYS-SCH-03, SYS-SCH-07, SYS-SCH-09 | Novo |
| F-AGN-10 | Unidades | Atender em mais de um endereço: profissional e agendamento ligados a uma unidade, usada pelo agente ao oferecer horário | Dono, Equipe, Sistema | P0 técnico | PRD 2 (locais) | AGD-15 |
| F-AGN-11 | Outros provedores de agenda | Usar ERP ou sistema clínico como fonte de agenda no lugar do Google | Dono | P2 | PRD 1.2 | Novo |

## Contatos e CRM (CRM)

Pessoas, oportunidades e funil, atualizados por eventos. Resolve PB-4 e PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CRM-01 | Contatos | Listar, buscar, criar e editar contatos. Ver no detalhe conversas, agendamentos, oportunidades e linha do tempo | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03, SYS-CH-03 | CLI-01 |
| F-CRM-02 | Dados do contato | Guardar o mínimo necessário (nome de preferência, canal, interesse). Campos extras (candidato: data de nascimento, usada por [F-AUT-07](#automações-e-relacionamento-aut)) só com base legal e conforme D1 e [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Dono, Equipe | P0 técnico (D1) | PRD 10.2 | CLI-02 |
| F-CRM-03 | Funis configuráveis | Criar funis com etapas próprias. Cada etapa mapeia para um estado canônico de oportunidade. A clínica nasce com um funil padrão e escolhe qual funil recebe os leads novos | Dono | P0 técnico | SYS-CRM-01 | FUN-02, FUN-03 |
| F-CRM-04 | Quadro de oportunidades | Ver oportunidades por etapa, com atualização em tempo real, arrastar entre etapas, filtrar por responsável, origem e serviço. Etapas mapeadas para estados que vêm da agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) não aceitam arraste manual: o arraste abre a ação na agenda ([F-AGN-02](#agenda-agn), [F-AGN-06](#agenda-agn)). A oportunidade não é fonte de verdade da agenda (PRD 4.2, invariante 7). Restrições em relação à v0 aguardam D9 | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-02 | FUN-01 |
| F-CRM-05 | Ficha da oportunidade | Registrar serviço, valor estimado, objeção, data prevista e notas. Ver a linha do tempo de etapas com ator, horário e causa | Dono, Equipe | P0 técnico | SYS-CRM-02 | FUN-05 |
| F-CRM-06 | CRM automático | Contato novo gera oportunidade. Resposta, agendamento, comparecimento, desfecho e etiquetas movem a oportunidade sem ação manual | Sistema | P0 técnico | SYS-CRM-01, SYS-CRM-02 | FUN-04, FUN-07 |
| F-CRM-07 | Origem do lead | Ver de onde veio cada lead (anúncio Meta com click id, site, orgânico, contato ativo). Gravada uma vez; sem origem fica `unknown`, nada é inferido | Dono, Equipe, Sistema | P0 técnico | SYS-MKT-03 | AGT-03, MAR-06 |

## Automações e relacionamento (AUT)

Mensagens que a plataforma envia sozinha. Resolve PB-3 e PB-4. Toda automação passa pela elegibilidade de [F-PRV-01](#privacidade-e-compliance-prv).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-AUT-01 | Reengajamento na janela | Retomar o lead que parou de responder enquanto a janela de 24h está aberta, com mensagens de reengajamento em sequência configurável (passos, atraso, texto, condições de parada). Parâmetros em [Configurações](../03-arquitetura/configuracoes.md) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 | ROT-01, AGC-10 |
| F-AUT-02 | Reengajamento fora da janela | Retomar o lead inativo depois que a janela fechou, por template aprovado, em sequência configurável (passos, atraso, template, condições de parada) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 | ROT-02, AGC-09 |
| F-AUT-03 | Lembrete de consulta | O paciente recebe lembrete automático antes da consulta, no fuso do agendamento. Cancelado se a consulta for cancelada | Paciente, Sistema | P0 técnico ou P0 lançamento (D6) | SYS-AUT-01, SYS-AUT-02, SYS-SCH-06 | Novo |
| F-AUT-04 | Encerrar por inatividade | Oportunidade sem resposta após prazo configurável é marcada como perdida | Dono, Sistema | P0 técnico | SYS-CRM-02 | ROT-05 |
| F-AUT-05 | Exclusões | Definir o que nunca recebe automação: conversa assumida ou pausada, etiquetas de exclusão escolhidas pela clínica, não-pacientes | Dono | P0 técnico | SYS-AUT-02 | ROT-06 |
| F-AUT-06 | Simular automação | Ver quem receberia cada automação e com qual texto, sem enviar | Dono, Operação | P0 técnico | SYS-ID-03 | ROT-07 |
| F-AUT-07 | Aniversários | Ver aniversariantes e enviar parabéns por template pelo número oficial, manual ou automático. Depende de o campo de data de nascimento existir pela D1 ([F-CRM-02](#contatos-e-crm-crm)) e de base legal de relacionamento ([F-PRV-03](#privacidade-e-compliance-prv)). Todo envio passa por F-PRV-01 | Dono, Equipe, Sistema | P0 lançamento (D1) | — | REL-01 |
| F-AUT-08 | Reativação | Ver quem já passou por avaliação e não tem consulta futura e iniciar conversa ou automação | Dono, Equipe | P0 técnico* | — | REL-03 |
| F-AUT-09 | Pesquisa de satisfação | Enviar pesquisa após a consulta e ver média, promotores e NPS | Dono | P0 lançamento (D5) | — | REL-02 |

## Marketing (MKT)

Marketing supervisionado: a IA propõe, a clínica aprova, a plataforma executa só o aprovado. Resolve PB-5 e PB-7. Política de autonomia no PRD 9.2.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-MKT-01 | Conectar Meta Ads | Conectar a conta de anúncios da clínica e revogar o acesso | Dono | P1 | SYS-MKT-04 | Novo |
| F-MKT-02 | Visão de mídia | Ver gasto, conversas geradas, custo por aquisição e anúncios ativos, marcados como número externo com horário da última sincronização | Dono | P1 | SYS-MKT-08 | MAR-01, MAR-03 |
| F-MKT-03 | Limites de verba | Definir custo alvo, custo de alerta, teto diário e por campanha. Receber alertas e parar tudo com um kill switch | Dono | P1 | SYS-MKT-07 | MAR-02 |
| F-MKT-04 | Sugestões | Receber sugestões de otimização (nível L0) e ver o registro do que foi aceito ou recusado | Dono, Sistema | P1 | PRD 9.2, SYS-MKT-08 | MAR-04 |
| F-MKT-05 | Briefing | Definir objetivo, região, serviço elegível e teto financeiro de uma campanha, sem gastar | Dono | P1 | SYS-MKT-01 | Novo |
| F-MKT-06 | Rascunho de textos | Gerar textos e variantes só com fatos aprovados e regras do conselho profissional | Dono, Sistema | P1 | SYS-MKT-02 | Novo |
| F-MKT-07 | Aprovação | Aprovar a revisão exata do criativo e da verba. Edição material invalida a aprovação | Dono | P1 | SYS-MKT-05 | Novo |
| F-MKT-08 | Publicar e pausar | Publicar e pausar a campanha aprovada, com status refletindo o provedor | Dono, Sistema | P1 | SYS-MKT-06 | Novo |
| F-MKT-09 | Atribuição | Comparar gasto reportado com agendamentos e comparecimentos internos, em medidas separadas | Dono | P1 | SYS-MKT-09 | Novo |
| F-MKT-10 | Planejar por capacidade | Ver capacidade livre de agenda por serviço e período, sem identificar pacientes, como base de campanha | Dono, Sistema | P1 | SYS-MKT-10 | Novo |
| F-MKT-11 | Conversões para a Meta | Opt-in por clínica para enviar evento de conversão à Meta, com lista fechada de campos, sem procedimento nem dado de saúde, gatilho definido em D2 | Dono, Sistema | P0 técnico* (D2) | PRD invariante 3 | MAR-05, AGC-11 |
| F-MKT-12 | Google Ads | Mesmo ciclo de F-MKT-01 a F-MKT-09 para Google Ads | Dono | P2 | PRD 1.2 | Novo |
| F-MKT-13 | Otimização dentro de envelope | Testes com amostra mínima e ajustes automáticos só dentro de envelope aprovado (L3) | Dono, Sistema | P2 | SYS-MKT-11, SYS-MKT-12 | Novo |

## Analytics (ANL)

Números para decidir. Toda projeção mostra a hora da última atualização. Resolve PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ANL-01 | Hoje | Ao entrar: agenda de hoje separada por estado da reserva e por confirmação de presença, itens da fila de trabalho e estado do agente e das conexões | Dono, Equipe, Leitura | P0 técnico | PRD 1.2 | DSH-01, DSH-03 |
| F-ANL-02 | Funil | Ver conversão do primeiro contato ao comparecimento por período, atualizada em tempo real no painel do dia | Dono, Leitura | P0 técnico | SYS-AUT-03 | DSH-02, RPT-01 |
| F-ANL-03 | Agendamentos | Ver agendamentos por dia, dia da semana, profissional e lista recente, por período | Dono, Leitura | P0 técnico | SYS-AUT-03 | RPT-01, RPT-02, RPT-03, RPT-05, CLI-06 |
| F-ANL-04 | Desempenho da equipe | Ver por atendente as conversas assumidas e quantas viraram agendamento e comparecimento, a partir do histórico de handoff | Dono | P0 técnico | — | RPT-04 |
| F-ANL-05 | Origem e marcos | Ver por origem e por semana quantos leads foram qualificados, agendados, compareceram ou eram não-pacientes, sem SQL manual | Dono, Leitura | P0 técnico | SYS-MKT-03, SYS-AUT-03 | RPT-06 |
| F-ANL-06 | Custo de mensagens | Ver custo de envio por período e por template, calculado por mensagem a partir da categoria e da cobrança informadas pela Meta no status (objeto `pricing`) e da tabela de preço vigente, conciliado com a pricing analytics da WABA. Estimativa antes de enviar | Dono, Operação | P0 lançamento | NFR-12 | TPL-05 |
| F-ANL-07 | Alertas de indicador | Definir meta (ex.: taxa de confirmação) e receber alerta quando o número sair da meta. Botão de teste | Dono | P0 técnico* | — | AGC-12, ROT-04 |

## Configuração da clínica (CFG)

Tudo o que o agente e as automações usam. Rascunho, publicação e versão valem para o conjunto ([F-CFG-10](#configuração-da-clínica-cfg)). Modelo em [Configurações](../03-arquitetura/configuracoes.md). Resolve PB-6. No onboarding assistido, a operação edita e publica em nome da clínica, com acesso escopado e auditado ([F-OPS-04](#administração-da-plataforma-ops)). É assim que as clínicas importadas da v0 ganham persona e policy.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CFG-01 | Dados da clínica | Definir nome exibido, cidade, fuso e horário de funcionamento por dia (com cópia entre dias) | Dono, Operação | P0 técnico | SYS-CFG-01 | AGC-03, ACC-05 |
| F-CFG-02 | Serviços | Cadastrar serviços com descrição, preço informativo, duração, intervalos, modalidade (presencial, online) e se o agente pode agendá-los | Dono, Operação | P0 técnico | SYS-CFG-01 | AGC-02, CLI-05 |
| F-CFG-03 | Profissionais | Cadastrar profissionais com especialidade, serviços, unidade e agenda conectada. Desativar sem perder agendamentos futuros | Dono, Operação | P0 técnico | SYS-CFG-02 | CLI-03, AGD-15 |
| F-CFG-04 | Disponibilidade | Definir grade semanal por profissional, bloqueios e férias, a janela em que o agente pode agendar e os horários de atendimento online | Dono, Operação | P0 técnico | SYS-SCH-01 | CLI-04, AGD-14 |
| F-CFG-05 | Persona | Definir nome, tom, idioma, saudação, estilo das mensagens e como o agente responde se perguntarem se é IA (piso em D4). Ver prévia | Dono, Operação | P0 técnico (D4) | PRD 7.2 | AGC-01, AGT-19 |
| F-CFG-06 | Conhecimento aprovado | Escrever FAQs e instruções que o agente pode usar como fato | Dono, Operação | P0 técnico | SYS-CFG-04, SYS-AI-02 | AGC-05 |
| F-CFG-07 | Regras de ação | Definir o que o agente faz sozinho (agendar ou só qualificar), o que coleta (limitado à coleta mínima), quantos horários oferece e quando transfere | Dono, Operação | P0 técnico | SYS-CFG-04, SYS-AI-04, PRD 7.2 | AGT-22, AGC-04 |
| F-CFG-08 | Conteúdo com vigência | Cadastrar condição ou texto de campanha com início e fim. Expira sozinho | Dono, Operação | P0 técnico | SYS-CFG-04 | AGT-20 |
| F-CFG-09 | Regras do conselho | Escolher o pacote de regras do conselho profissional da clínica. Vale para o agente e para os textos de marketing | Dono, Operação | P0 técnico | PRD 9.1, 10.2 | AGT-21 |
| F-CFG-10 | Publicar e versionar | Editar em rascunho, testar no sandbox, publicar, ver versões e voltar a uma anterior. Cada resposta registra a versão usada. Proposta: substitui a geração de prompt da v0 | Dono, Operação | P0 técnico | SYS-CFG-04 | AGC-07 |
| F-CFG-11 | Conexões | Ver e gerenciar WhatsApp, Google Calendar e Meta: estado, conta, reconexão, desconexão. Credenciais cifradas. Conexão quebrada gera alerta | Dono, Operação | P0 técnico | SYS-CFG-02, SYS-MKT-04, PRD 10.1 | AGC-14, PLT-02, AGC-11 |
| F-CFG-12 | Templates | Criar template, enviar para análise da Meta, acompanhar status sincronizado sozinho e indicar a finalidade de cada um (handoff, follow-up, lembrete, aniversário) | Dono | P0 técnico | SYS-CH-04 | TPL-01, TPL-02, TPL-03, TPL-06 |
| F-CFG-13 | Várias unidades | Gerir várias unidades como produto: configuração e relatórios por unidade | Dono | P2 | PRD 1.2 | Novo |

## Equipe e acesso (EQP)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-EQP-01 | Entrar | Entrar com e-mail e senha, recuperar senha. MFA obrigatório para dono e operação, nova verificação (step-up) em ações sensíveis, opcional para equipe e leitura ([MFA](../03-arquitetura/seguranca-e-lgpd.md#mfa)) | Dono, Equipe, Leitura, Operação | P0 técnico (mecanismo no M0, EP-04) | SYS-ID-02, PRD 10.1 | ACC-01, ACC-02 |
| F-EQP-02 | Meu perfil | Editar nome e telefone, trocar senha | Dono, Equipe, Leitura | P0 técnico | — | ACC-05 |
| F-EQP-03 | Convites | Convidar por e-mail, reenviar, revogar e remover membros, dentro do limite do plano | Dono | P0 técnico | SYS-ID-01, SYS-ID-02 | ACC-06 |
| F-EQP-04 | Papéis | Atribuir dono, equipe ou leitura. Permissões aplicadas na API | Dono | P0 técnico (mecanismo no M0, EP-04) | SYS-ID-02 | ACC-07 |

## Conta e cobrança (COB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-COB-01 | Estado da conta | Ver o estado da conta e o que fazer para regularizar. A API aplica o bloqueio; a interface explica o motivo. A conta só entra em operação depois de cumprir os requisitos de ativação; quais são e se há trial é a D10 ([revisão](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto), C2). Estados no [Modelo de dados](../03-arquitetura/modelo-de-dados.md). Retenção dos dados conforme [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Dono | P0 técnico | PRD 2 (Billing) | ACC-04, BIL-02 |
| F-COB-02 | Plano e assinatura | Ver planos, assinar, trocar de plano, ver faturas e atualizar pagamento. Planos na v0: Start R$ 449, Pro R$ 647, Clínica R$ 997, Enterprise sob consulta; valores e nomes do produto novo em aberto | Dono | P0 técnico* / P0 lançamento | PRD 2 (Billing) | BIL-01 |
| F-COB-03 | Direitos por plano | Módulos, assentos e franquias liberados pelo plano, checados no backend | Sistema | P0 técnico* | PRD 1.2, PRD 2 | BIL-03 |
| F-COB-04 | Medição de uso | Ver consumo de conversas e mensagens contra a franquia | Dono, Operação | P0 lançamento | PRD 1.2, NFR-12 | Novo |
| F-COB-05 | Cupom | Aplicar cupom no checkout | Dono | P0 lançamento | — | BIL-05 |
| F-COB-06 | Indicação | Ter código próprio, compartilhar, acompanhar indicações e recompensas | Dono | P0 lançamento | — | BIL-06 |

## Onboarding (ONB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ONB-01 | Cadastro self-service | Criar a clínica e o primeiro dono, com código de indicação opcional | Dono | P0 lançamento | SYS-ID-01 | ACC-03, BIL-06 |
| F-ONB-02 | Checklist de ativação | Ver o que falta para ligar o agente (serviços, profissionais, agenda conectada, WhatsApp, templates obrigatórios, persona, teste no sandbox). Sem agenda conectada, o agente não agenda sozinho | Dono, Operação | P0 técnico | SYS-CFG-02, PRD 17 | AGC-06, DSH-03, TPL-06 |
| F-ONB-03 | Importar do site | Trazer dados públicos do site como rascunho, que só valem depois de aprovados. Em aberto: conflita com "sem base de conhecimento por upload" ([Escopo, em aberto](../00-visao/escopo-e-fases.md#em-aberto)) | Dono | P0 lançamento | SYS-CFG-03 | Novo |
| F-ONB-04 | Conectar WhatsApp sozinho | Conectar o número pelo Embedded Signup. Depende da aprovação como Tech Provider ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)); sem ela, conexão assistida ([F-OPS-02](#administração-da-plataforma-ops)) | Dono | P0 lançamento | SYS-CH-01, PRD 1.2 | Novo |

## Privacidade e compliance (PRV)

Regras que valem para todo envio e todo dado. Resolve PB-6. Detalhe em [Segurança e LGPD](../03-arquitetura/seguranca-e-lgpd.md).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-PRV-01 | Elegibilidade de envio | Todo envio (agente, equipe, automação) é checado no instante do envio: janela, template, opt-out, consentimento, estado do agendamento. Bloqueio vem com motivo legível | Sistema | P0 técnico | SYS-CH-04, SYS-AUT-02, PRD invariante 8 | Novo |
| F-PRV-02 | Opt-out | O paciente pede para parar e para de receber automações; a equipe também registra. Jobs futuros são cancelados. O contato mostra o estado | Paciente, Dono, Equipe | P0 técnico | SYS-CH-05 | Novo |
| F-PRV-03 | Consentimento por finalidade | Registrar e consultar base legal por finalidade (atendimento, relacionamento, marketing), com origem e data. Inclui o contato ativo (D3) | Dono, Equipe, Sistema | P0 lançamento (mínimo no P0 técnico) | SYS-CH-04, PRD 10.2 | INB-11 (parcial) |
| F-PRV-04 | Auditoria | Consultar quem fez o quê em agenda, consentimento, configuração, papéis e acesso de suporte, com horário e motivo | Dono, Operação | P0 técnico (mecanismo no M0, EP-05) | NFR-07, SYS-ID-02 | Novo |
| F-PRV-05 | Pedidos do titular | Atender pedido de acesso, correção, exportação e exclusão de um contato, com registro | Dono, Operação | P0 técnico (mínimo pela operação) / P0 lançamento (fluxo no console) | PRD 10.2 | Novo |
| F-PRV-06 | Retenção | Dados apagados ou anonimizados por tipo e prazo, inclusive após o fim do contrato | Sistema | P0 técnico (mecanismo; expurgo só em relatório até os prazos, fixados antes do cutover, ADR 0019) | PRD 10.2, [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Novo |

## Administração da plataforma (OPS)

Área da operação, no mesmo app web. Acesso a conteúdo de conversa só escopado e auditado. Resolve PB-8.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-OPS-01 | Clínicas | Listar e criar clínicas, ver estado, plano e uso, marcar conta cortesia (fora das métricas de receita) | Operação | P0 técnico | PRD 1.1 | ADM-01, BIL-04, ACC-03 |
| F-OPS-02 | Conexões assistidas | Conectar o WhatsApp e acompanhar a conexão de agenda de uma clínica, com credencial cifrada | Operação | P0 técnico | PRD 6.2, PRD 10.1 | ADM-02, AGC-14, PLT-02 |
| F-OPS-03 | Usuários e onboarding | Ver usuários de uma clínica, reenviar convite, acompanhar o checklist de ativação | Operação | P0 técnico | PRD 1.1 | ADM-03 |
| F-OPS-04 | Acesso de suporte | Pedir acesso a uma clínica com escopo e prazo. Sem conteúdo de saúde por padrão. Tudo vai para a auditoria | Operação, Dono | P0 técnico | PRD 10.1 | ADM-03, ACC-07 |
| F-OPS-05 | Pagamentos | Ver recebimentos, inadimplência e simular preço | Operação | P0 lançamento | — | ADM-04 |
| F-OPS-06 | Painel da plataforma | Ver clínicas ativas, receita, uso e custo agregados | Operação | P0 lançamento | NFR-12 | ADM-05 |
| F-OPS-07 | Saúde operacional | Ver por clínica: agente silencioso, filas e DLQ (com replay), conexões quebradas, reconciliações abertas, templates presos. Alertas ligados ([Observabilidade](../04-infra/observabilidade.md)) | Operação | P0 técnico | NFR-08, NFR-11, PRD 12.2 | PLT-05 |
| F-OPS-08 | Importar clínica da v0 | Importar os dados de uma clínica do Glow Hub para o modelo novo, com relatório de perdas e validação. Pausar automações e restringir o agente a números de teste até liberar ([Cutover](../05-migracao/cutover-por-clinica.md)) | Operação | Cutover | — | Novo |

## Base do console (BAS)

Capacidades que atravessam todas as áreas.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-BAS-01 | Console acessível | Usar o console em celular e desktop, por teclado, com estados acessíveis (WCAG 2.2 AA nas telas principais). A tradução automática do navegador não quebra a página | Dono, Equipe, Leitura | P0 técnico | NFR-13 | ACC-08 |
| F-BAS-02 | Notificações da equipe | Receber notificação do navegador (mensagem do paciente, handoff, item novo na fila) e aviso por WhatsApp no contato de plantão quando houver handoff, por template aprovado ([F-CFG-12](#configuração-da-clínica-cfg)), que funciona fora da janela de 24h. Escolher quem recebe | Dono, Equipe | P0 técnico | SYS-AI-06 | INB-04, AGD-10, AGT-18, TPL-04 |
| F-BAS-03 | Sugestões para a plataforma | Enviar sugestão com texto e imagens e acompanhar o status. A operação faz a triagem | Dono, Equipe, Operação | P0 lançamento | — | FDB-01 |

## Cobertura do PRD

Requisitos funcionais da seção 3 do PRD e onde estão.

| Requisito | Features |
|---|---|
| SYS-ID-01 | F-ONB-01, F-EQP-03 |
| SYS-ID-02 | F-EQP-01, F-EQP-04, F-PRV-04 |
| SYS-ID-03 | F-IAG-09, F-AUT-06 |
| SYS-CFG-01, SYS-CFG-02 | F-CFG-01 a F-CFG-04, F-CFG-11, F-ONB-02 |
| SYS-CFG-03 | F-ONB-03 |
| SYS-CFG-04 | F-CFG-06 a F-CFG-08, F-CFG-10, F-IAG-11 |
| SYS-CFG-05 | F-IAG-12 |
| SYS-CH-01 a SYS-CH-03 | F-IAG-01, F-IAG-13, F-CRM-01 |
| SYS-CH-04 | F-ATD-05, F-ATD-08, F-ATD-09, F-PRV-01, F-PRV-03 |
| SYS-CH-05 | F-ATD-04, F-IAG-07, F-PRV-02 |
| SYS-CH-06 | F-IAG-08 |
| SYS-CH-07 | F-ATD-11 |
| SYS-AI-01 a SYS-AI-05 | F-IAG-01, F-IAG-02, F-IAG-05, F-IAG-06 |
| SYS-AI-06 | F-ATD-04, F-IAG-07, F-BAS-02 |
| SYS-AI-07 | F-IAG-11 |
| SYS-AI-08 | F-IAG-08 |
| SYS-SCH-01 a SYS-SCH-06 | F-IAG-05, F-AGN-02, F-AGN-03, F-AGN-08, F-CFG-04 |
| SYS-SCH-07, SYS-SCH-09 | F-AGN-08, F-AGN-09, F-ATD-16 |
| SYS-SCH-08 | F-AGN-06 |
| SYS-CRM-01 a SYS-CRM-03 | F-CRM-01 a F-CRM-06 |
| SYS-AUT-01, SYS-AUT-02 | F-AUT-01 a F-AUT-03, F-PRV-01 |
| SYS-AUT-03 | F-ANL-02, F-ANL-03, F-ANL-05 |
| SYS-MKT-01, SYS-MKT-02 | F-MKT-05, F-MKT-06 (P1, ver [Roadmap](../06-planejamento/roadmap.md#mudanças-em-relação-ao-prd)) |
| SYS-MKT-03 | F-CRM-07, F-ANL-05 |
| SYS-MKT-04 a SYS-MKT-10 | F-MKT-01 a F-MKT-10 |
| SYS-MKT-11, SYS-MKT-12 | F-MKT-13 |

Widget de chat web para o site da clínica (PRD 1.2 e 12.1): F-IAG-13, P2 sob demanda ([Escopo e fases](../00-visao/escopo-e-fases.md#p2-otimização-limitada-roadmap-m6--prd-m5), EP-64). Itens do backlog da v0 fora do PRD (tempo médio de resposta humana, alerta de lead quente e outros) estão em [Escopo e fases, backlog](../00-visao/escopo-e-fases.md#backlog-do-glow-hub) e entram aqui quando priorizados.

## Checagem de piso

Status consolidado em [Pendências](../pendencias.md) (DEC-12).

Todo ID da [matriz de paridade](matriz-de-paridade.md) e a feature nova que o cobre. "Descontinuado" diz por quê e onde está a decisão.

| v0 | Feature nova | Nota |
|---|---|---|
| ACC-01 | F-EQP-01 | |
| ACC-02 | F-EQP-01 | |
| ACC-03 | F-ONB-01, F-OPS-01 | Até o P0 lançamento, clínica nova é criada pela operação |
| ACC-04 | F-COB-01 | |
| ACC-05 | F-EQP-02, F-CFG-01 | Dados pessoais no perfil; nome e cidade da clínica na configuração |
| ACC-06 | F-EQP-03 | |
| ACC-07 | F-EQP-04, F-OPS-04 | |
| ACC-08 | F-BAS-01 | |
| DSH-01 | F-ANL-01 | |
| DSH-02 | F-ANL-02 | |
| DSH-03 | F-ANL-01, F-ONB-02 | |
| INB-01 | F-ATD-01 | |
| INB-02 | F-ATD-02 | |
| INB-03 | F-ATD-03 | |
| INB-04 | F-BAS-02 | |
| INB-05 | F-ATD-04, F-IAG-12 | |
| INB-06 | F-ATD-05 | |
| INB-07 | F-ATD-06 | |
| INB-08 | F-ATD-06 | |
| INB-09 | F-ATD-07 | |
| INB-10 | F-ATD-08 | |
| INB-11 | F-ATD-09, F-PRV-03 | D3 (JUR-10). Do F-PRV-03, só o mínimo entra no gate |
| INB-12 | F-ATD-10 | |
| INB-13 | F-ATD-11 | |
| INB-14 | F-ATD-05 | |
| INB-15 | F-ATD-12 | Paridade* |
| INB-16 | F-ATD-15 | |
| INB-17 | F-ATD-13 | No gate entra só a parte P0 técnico do F-ATD-13 (contato, agendamentos, atalho Agendar). O painel completo (remarcar, mudar etapa, etiquetar) é P0 lançamento ([backlog pós-paridade](../00-visao/escopo-e-fases.md#backlog-do-glow-hub)) |
| INB-18 | F-ATD-14 | |
| AGT-01 | F-IAG-01 | |
| AGT-02 | F-IAG-01 | |
| AGT-03 | F-CRM-07 | |
| AGT-04 | F-ATD-11 | |
| AGT-05 | F-IAG-03 | |
| AGT-06 | F-IAG-08 | |
| AGT-07 | F-IAG-03 | |
| AGT-08 | F-IAG-02 | |
| AGT-09 | F-IAG-02 | |
| AGT-10 | F-IAG-02 | |
| AGT-11 | F-IAG-01 | |
| AGT-12 | F-IAG-04 | |
| AGT-13 | F-IAG-05 | |
| AGT-14 | F-IAG-05, F-AGN-08 | |
| AGT-15 | F-IAG-06 | |
| AGT-16 | F-IAG-06 | |
| AGT-17 | F-IAG-06 | |
| AGT-18 | F-IAG-07, F-BAS-02 | |
| AGT-19 | F-CFG-05 | |
| AGT-20 | F-CFG-08 | |
| AGT-21 | F-CFG-09 | |
| AGT-22 | F-CFG-07 | |
| AGT-23 | — | Descontinuado (a decidir, [D7](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto), DEC-11): desenho n8n fora de uso, sem capacidade para o usuário |
| AGD-01 | F-AGN-01 | |
| AGD-02 | F-AGN-02 | |
| AGD-03 | F-AGN-03 | |
| AGD-04 | F-AGN-03 | |
| AGD-05 | F-AGN-04 | |
| AGD-06 | F-AGN-03 | Excluir vira cancelamento auditado |
| AGD-07 | F-AGN-05 | |
| AGD-08 | F-AGN-06 | |
| AGD-09 | F-AGN-07 | |
| AGD-10 | F-ATD-16, F-BAS-02 | No gate basta o item de confirmação do dia seguinte |
| AGD-11 | F-AGN-08 | |
| AGD-12 | F-AGN-08 | |
| AGD-13 | F-AGN-08 | |
| AGD-14 | F-CFG-04 | |
| AGD-15 | F-AGN-10, F-CFG-03 | |
| AGD-16 | — | Descontinuado (a decidir, [D7](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto), DEC-11): tabela legada sem uso; não é importada ([mapeamento](../05-migracao/mapeamento-de-dados.md)) |
| FUN-01 | F-CRM-04 | Restrições do quadro em D9 |
| FUN-02 | F-CRM-03 | Inclui escolher o funil que recebe leads novos. Restrições do funil em D9 |
| FUN-03 | F-CRM-03 | |
| FUN-04 | F-CRM-06 | |
| FUN-05 | F-CRM-05 | |
| FUN-06 | F-ATD-09 | D3 |
| FUN-07 | F-CRM-06 | Estados da conversa redesenhados no [Modelo de dados](../03-arquitetura/modelo-de-dados.md) |
| CLI-01 | F-CRM-01 | |
| CLI-02 | F-CRM-02 | D1 |
| CLI-03 | F-CFG-03 | |
| CLI-04 | F-CFG-04 | |
| CLI-05 | F-CFG-02 | |
| CLI-06 | F-ANL-03 | Paridade: F-ANL-03 já está no gate por RPT-01 a RPT-05 |
| AGC-01 | F-CFG-05 | |
| AGC-02 | F-CFG-02 | |
| AGC-03 | F-CFG-01 | |
| AGC-04 | F-CFG-07 | |
| AGC-05 | F-CFG-06 | |
| AGC-06 | F-ONB-02 | Paridade: F-ONB-02 já está no gate por DSH-03 e TPL-06 |
| AGC-07 | F-CFG-10 | Descontinuado (a decidir, [D7](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto), DEC-11) como mecanismo; a necessidade (configuração vira comportamento do agente) é coberta pela publicação |
| AGC-08 | F-IAG-09 | |
| AGC-09 | F-AUT-02 | |
| AGC-10 | F-AUT-01 | |
| AGC-11 | F-MKT-11, F-CFG-11 | D2 |
| AGC-12 | F-ANL-07 | Paridade* |
| AGC-13 | — | Descontinuado (a decidir, [D7](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto), DEC-11): WhatsApp por QR code contradiz "só API oficial" ([Visão, princípios](../00-visao/visao-da-plataforma.md#princípios-de-produto)). Conexão coberta por F-CFG-11, F-OPS-02 e F-ONB-04 |
| AGC-14 | F-CFG-11, F-OPS-02 | |
| TPL-01 | F-CFG-12 | |
| TPL-02 | F-CFG-12 | |
| TPL-03 | F-CFG-12 | |
| TPL-04 | F-BAS-02 | |
| TPL-05 | F-ANL-06 | |
| TPL-06 | F-CFG-12, F-ONB-02 | |
| ROT-01 | F-AUT-01 | |
| ROT-02 | F-AUT-02 | |
| ROT-03 | F-ATD-16 | |
| ROT-04 | F-ANL-07 | Paridade* |
| ROT-05 | F-AUT-04 | |
| ROT-06 | F-AUT-05 | |
| ROT-07 | F-AUT-06 | |
| ROT-08 | — | Descontinuado (decidido): autenticação interna de rotinas, sem capacidade para o usuário. Substituída por identidade de serviço ([ADR 0008](../adr/0008-filas-outbox-cloud-tasks.md)) |
| REL-01 | F-AUT-07 | D1 (depende do campo de data de nascimento) |
| REL-02 | F-AUT-09 | D5 |
| REL-03 | F-AUT-08 | Paridade* |
| RPT-01 | F-ANL-02, F-ANL-03 | |
| RPT-02 | F-ANL-03 | |
| RPT-03 | F-ANL-03 | |
| RPT-04 | F-ANL-04 | Histórico anterior ao cutover parcial ([matriz](matriz-de-paridade.md#relatórios)) |
| RPT-05 | F-ANL-03 | |
| RPT-06 | F-ANL-05 | |
| MAR-01 | F-MKT-02 | |
| MAR-02 | F-MKT-03 | |
| MAR-03 | F-MKT-02 | |
| MAR-04 | F-MKT-04 | |
| MAR-05 | F-MKT-11 | D2 |
| MAR-06 | F-IAG-06, F-CRM-07 | |
| MAR-07 | — | Descontinuado (a decidir): simulador financeiro sem dados reais, D5, DEC-23 ([revisão](revisao-do-prd.md#decisões-pendentes-do-dono-do-produto)) |
| BIL-01 | F-COB-02 | |
| BIL-02 | F-COB-01 | |
| BIL-03 | F-COB-03 | |
| BIL-04 | F-OPS-01 | |
| BIL-05 | F-COB-05 | |
| BIL-06 | F-COB-06, F-ONB-01 | |
| FDB-01 | F-BAS-03 | |
| ADM-01 | F-OPS-01 | |
| ADM-02 | F-OPS-02 | |
| ADM-03 | F-OPS-03, F-OPS-04, F-CFG-01 a F-CFG-12 | Agentes e ações: a operação configura e publica pela clínica, com acesso escopado e auditado |
| ADM-04 | F-OPS-05 | |
| ADM-05 | F-OPS-06 | |
| PLT-01 | F-IAG-01 | Descontinuado (decidido) como mecanismo ([ADR 0018](../adr/0018-substituicao-do-n8n.md)); um runtime para todas as clínicas |
| PLT-02 | F-CFG-11, F-OPS-02 | Credenciais cifradas ([ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md)) |
| PLT-03 | — | Descontinuado (decidido): infraestrutura Supabase, sem capacidade própria. As capacidades que ela sustentava estão nas linhas acima ([ADR 0001](../adr/0001-migracao-total-para-gcp.md)) |
| PLT-04 | — | Descontinuado (a decidir, D1, JUR-05): não migra, fica só no backup final ([mapeamento](../05-migracao/mapeamento-de-dados.md#legado), [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) |
| PLT-05 | F-OPS-07 | Descontinuado (decidido) como mecanismo; erros vão para a observabilidade do GCP |
