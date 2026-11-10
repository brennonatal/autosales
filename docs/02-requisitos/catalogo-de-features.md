# Catálogo de features

Catálogo funcional da plataforma nova (`autosales`). Diz o que cada ator consegue fazer, em que fase, quais requisitos do [System PRD](system-prd.md) a feature cobre.

Estado: **fonte oficial de escopo (ACE-08)**, 08/11/2026. Base: [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md) e [ADR 0021](../adr/0021-sem-migracao-da-v0.md).

## Como ler

O produto é desenhado do zero a partir dos problemas das clínicas ([Visão](../00-visao/visao-da-plataforma.md), [PRD](system-prd.md)). As telas, rotas, nomes e tabelas da v0 não são referência de desenho.

A v0 é só referência ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Lições viram requisito dentro das features (ex.: teto no buffer, handoff append-only, sync de templates); fonte em [Operação e lições](../01-estado-atual/operacao-e-licoes.md) e [Revisão do PRD](revisao-do-prd.md).

Onde cada feature vive:

| Assunto | Documento |
|---|---|
| Telas, navegação e fluxos | [UX e interface](../03-arquitetura/ux-e-interface.md) |
| O que é configurável e como versiona | [Configurações](../03-arquitetura/configuracoes.md) |
| Entidades e estados | [Modelo de dados](../03-arquitetura/modelo-de-dados.md) |
| Comportamento do agente | [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Ordem e esforço | [Roadmap](../06-planejamento/roadmap.md) e [Épicos](../06-planejamento/epicos.md) |

### Legenda

**ID:** `F-<DOM>-NN`. Os códigos de domínio não repetem os prefixos do PRD com `SYS-`.

**Ator**

| Valor | Quem | Papel no alvo |
|---|---|---|
| Dono | Dono da clínica | `owner` |
| Equipe | Equipe da clínica | `staff` |
| Leitura | Membro só leitura | `read_only` |
| Paciente | Contato externo, sem login | — |
| Operação | Operação da plataforma | `platform_support_scoped` e papéis de plataforma |
| Sistema | Agente ou worker agindo sozinho | `sales_agent`, `marketing_agent`, `system_worker` (PRD 1.1) |

**Fase** (alinhada a [Escopo e fases](../00-visao/escopo-e-fases.md) e ao [Roadmap](../06-planejamento/roadmap.md#correspondência-entre-fases-e-milestones))

| Valor | Milestone |
|---|---|
| Fundação | M0d (design) e M0 |
| P0 técnico | M1, M2, M3 (o que o piloto precisa) |
| Piloto | M4a (sem features próprias) |
| P0 lançamento | M4b |
| P1 | M5 |
| P2 | M6 |

Decisões citadas estão em [Pendências](../pendencias.md).

**PRD:** IDs `SYS-*`, `NFR-*` ou seção. "—" quando o PRD não cobre (lacuna registrada na [revisão](revisao-do-prd.md#edições-recomendadas-ao-prd)).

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

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-ATD-01 | Caixa de entrada | Ver todas as conversas da clínica, buscar por nome ou telefone, filtrar por estado, responsável, etiqueta, não lidas e "precisa de humano". Abrir o histórico com separação por dia | Dono, Equipe, Leitura | P0 técnico | PRD 6.2 |
| F-ATD-02 | Não lidas por pessoa | Cada usuário vê o que ainda não leu. Marca uma conversa ou todas como lidas | Dono, Equipe | P0 técnico | — |
| F-ATD-03 | Tempo real | Lista e conversa aberta atualizam sozinhas quando chega mensagem, muda status ou alguém assume | Dono, Equipe, Leitura | P0 técnico | — |
| F-ATD-04 | Assumir e devolver | Assumir a conversa (o agente para de responder nela) e devolver ao agente. Ver quem assumiu, quando, por quê e o contexto deixado pelo agente. O histórico de handoffs é preservado | Dono, Equipe | P0 técnico | SYS-AI-06, SYS-CH-05 |
| F-ATD-05 | Responder dentro da janela | Escrever texto livre enquanto a janela de 24h está aberta. Ver quanto tempo falta. Fora da janela, a interface oferece só templates | Dono, Equipe | P0 técnico | SYS-CH-04 |
| F-ATD-06 | Enviar mídia | Gravar e enviar áudio como mensagem de voz, enviar imagem e documento com legenda. Tipo e tamanho validados antes do envio, com erro claro | Dono, Equipe | P0 técnico | — |
| F-ATD-07 | Ver mídia recebida | Ouvir, ver e baixar áudio, imagem, vídeo e documento do paciente. Ver a transcrição ou descrição usada pelo agente | Dono, Equipe, Leitura | P0 técnico | PRD 5.1 |
| F-ATD-08 | Enviar template | Escolher um template aprovado, preencher variáveis, ver a prévia e enviar | Dono, Equipe | P0 técnico | SYS-CH-04 |
| F-ATD-09 | Iniciar conversa | Começar conversa com número novo, com contato existente ou a partir de uma oportunidade, por template. Exige registrar a base legal do contato ativo (JUR-10). Se a conversa já existe, abre a existente | Dono, Equipe | P0 técnico | SYS-CH-04 |
| F-ATD-10 | Etiquetas | Aplicar e remover etiquetas livres da clínica e filtrar por elas. Etiqueta livre é separada da classificação de desfecho feita pelo agente | Dono, Equipe | P0 técnico | — |
| F-ATD-11 | Status de entrega | Ver por mensagem se foi enviada, entregue, lida ou falhou, com o motivo da falha. O status nunca regride | Dono, Equipe, Leitura | P0 técnico | SYS-CH-07 (estende com `read`, E10 da revisão) |
| F-ATD-12 | Sugestão de resposta | Pedir à IA um rascunho de resposta com base na conversa e na configuração publicada. Nada é enviado sem a pessoa | Dono, Equipe | P1 | — |
| F-ATD-13 | Painel do contato na conversa | Ao lado da conversa: dados do contato, oportunidade, consultas e ações rápidas (agendar, remarcar, mudar etapa, etiquetar) sem sair da conversa. No P0 técnico: dados do contato, próximos agendamentos e atalho Agendar. Remarcar, mudar etapa, etiquetar e opt-out no painel: P0 lançamento ([UX](../03-arquitetura/ux-e-interface.md)) | Dono, Equipe | P0 técnico (contato, agendamentos, atalho Agendar); P0 lançamento (restante) | SYS-CRM-03 |
| F-ATD-14 | Lido e "digitando" | O paciente vê a mensagem como lida e o indicador de digitação enquanto o agente ou a equipe prepara a resposta | Sistema | P0 técnico | — |
| F-ATD-15 | Prioridade do lead | Ver e ordenar conversas pela chance de conversão do lead, calculada no servidor com regra documentada | Dono, Equipe | P1 | — |
| F-ATD-16 | Fila de trabalho | Uma lista única do que precisa de ação humana: confirmações do dia seguinte (com link de vídeo e atalho para a conversa), handoffs abertos, agendamentos em reconciliação, conversas sem resposta. Marcar como feito e registrar o resultado. Proposta: substitui o painel D-1 da v0 | Dono, Equipe | P0 técnico | SYS-SCH-07, SYS-AI-06 |

## Agente de IA (IAG)

O agente que atende o paciente no WhatsApp. Resolve PB-1 e PB-2. Desenho em [Agent runtime](../03-arquitetura/agent-runtime.md).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-IAG-01 | Atendimento no WhatsApp | O paciente conversa a qualquer hora. O agente entende a intenção e responde só com fatos da configuração publicada e resultados de ferramentas. Um runtime para todas as clínicas | Paciente, Sistema | P0 técnico | SYS-AI-01, SYS-AI-02, SYS-AI-03, SYS-AI-05, SYS-CH-01, SYS-CH-02, SYS-CH-03, NFR-03 |
| F-IAG-02 | Entender mídia | O paciente manda áudio, imagem ou PDF e o agente responde ao conteúdo (transcrição, descrição, leitura). Vídeo e tipos não suportados têm resposta definida | Paciente, Sistema | P0 técnico | SYS-AI-01 |
| F-IAG-03 | Mensagens em sequência | O paciente manda várias mensagens seguidas e recebe uma resposta ao conjunto. A espera tem teto desde a primeira mensagem do lote. Reações de emoji não disparam resposta | Paciente, Sistema | P0 técnico | NFR-03 |
| F-IAG-04 | Resposta em partes | Respostas longas saem em várias mensagens curtas, conforme a persona | Sistema | P0 técnico | — |
| F-IAG-05 | Agendar pela conversa | O paciente pede horário, recebe opções verificadas na agenda real (quantidade definida em policy), escolhe, e só ouve "agendado" depois da confirmação. Também remarca e cancela pela conversa | Paciente, Sistema | P0 técnico | SYS-SCH-01 a SYS-SCH-06, SYS-AI-04 |
| F-IAG-06 | Registrar o lead | O agente grava nome (recusa o que não parece nome), serviço de interesse, desfecho, classificação de não-paciente, etapa do funil e campanha de origem, por ferramentas tipadas | Sistema | P0 técnico | SYS-CRM-01, SYS-AI-01, SYS-AI-04 |
| F-IAG-07 | Passar para humano | O agente transfere quando o paciente pede, quando a pergunta é clínica ou sensível e quando não consegue seguir. Deixa motivo e resumo. A equipe é avisada ([F-BAS-02](#base-do-console-bas)) | Paciente, Sistema | P0 técnico | SYS-AI-06, SYS-CH-05, PRD 1.3 |
| F-IAG-08 | Proteções do agente | Freio contra loop com outros robôs, limites por conversa (tokens, chamadas, tempo) e resposta segura quando modelo ou canal falham. Nunca confirma algo que não aconteceu | Sistema | P0 técnico | SYS-AI-08, SYS-CH-06 |
| F-IAG-09 | Simulador | Conversar com o agente num chat web usando a configuração em rascunho ou a publicada, sem enviar mensagens nem reservar horários reais. Ver as ferramentas que ele chamaria | Dono, Equipe, Operação | P0 técnico | SYS-ID-03 |
| F-IAG-10 | Avaliações e gate | Dataset versionado de conversas por clínica. Mudança de modelo, prompt base ou policy só é publicada se passar nas suítes de regressão e segurança | Operação | P0 técnico | PRD 7.4 |
| F-IAG-11 | Rastro de decisões | Para cada resposta e ação, ver a versão da configuração, o modelo e as ferramentas usadas, sem PII nos traces. A clínica vê um resumo; a operação vê o detalhe sob acesso escopado | Dono, Operação | P0 técnico | SYS-AI-07, SYS-CFG-04 |
| F-IAG-12 | Pausar o agente | Pausar o agente numa conversa, num canal ou na clínica inteira (kill switch). Inbound novo vira handoff | Dono, Operação | P0 técnico | SYS-CFG-05 |
| F-IAG-13 | Chat web no site da clínica | O paciente conversa com o agente num widget no site da clínica, com as mesmas regras do WhatsApp | Paciente, Sistema | P2 (sob demanda) | PRD 1.2, PRD 12.1 |

## Agenda (AGN)

Agenda da clínica, ligada ao Google Calendar. Resolve PB-2 e PB-3.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-AGN-01 | Ver agenda | Ver dia, semana e mês, filtrar por profissional e unidade, ir para hoje. Atualiza em tempo real | Dono, Equipe, Leitura | P0 técnico | — |
| F-AGN-02 | Agendar manualmente | Escolher serviço, profissional e horário verificado; buscar ou cadastrar o contato na hora. A reserva passa pelas mesmas regras do agente | Dono, Equipe | P0 técnico | SYS-SCH-01 a SYS-SCH-04 |
| F-AGN-03 | Remarcar e cancelar | Remarcar sem perder o horário antigo se o novo falhar. Cancelar com motivo. Não existe exclusão: cancelamento fica auditado | Dono, Equipe | P0 técnico | SYS-SCH-05, SYS-SCH-06 |
| F-AGN-04 | Editar agendamento | Editar observações e campos sem efeito na agenda. Mudar profissional, duração ou unidade passa pelo fluxo de remarcação ([F-AGN-03](#agenda-agn)), com nova verificação de disponibilidade | Dono, Equipe | P0 técnico | SYS-SCH-02, SYS-SCH-05, PRD 4.5 |
| F-AGN-05 | Confirmação de presença | Registrar que o paciente confirmou que vem, separado do estado da reserva | Dono, Equipe, Sistema | P0 técnico | — (C3 da revisão; conflito com PRD 4.3) |
| F-AGN-06 | Comparecimento | Marcar compareceu ou faltou. Só fonte confiável gera comparecimento; confirmação por mensagem não gera | Dono, Equipe | P0 técnico | SYS-SCH-08 |
| F-AGN-07 | Detalhe do agendamento | Ver contato, histórico de consultas, primeiro contato e resumo da conversa que originou o agendamento | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03 |
| F-AGN-08 | Google Calendar | Conectar a agenda de cada profissional. Eventos criados, alterados e cancelados no Google, com link de vídeo para avaliação online. Ocupação externa respeitada na disponibilidade (regra de evento de dia inteiro em [ADR 0014](../adr/0014-calendar-provider-google.md)) | Dono, Sistema | P0 técnico | SYS-SCH-01, SYS-SCH-02, SYS-SCH-07 |
| F-AGN-09 | Reconciliação | Mudanças feitas direto no Google entram na plataforma. Divergência ou timeout ambíguo vira pendência na fila de trabalho, com ação sugerida | Sistema, Dono, Equipe | P0 técnico | SYS-SCH-03, SYS-SCH-07, SYS-SCH-09 |
| F-AGN-10 | Unidades | Atender em mais de um endereço: profissional e agendamento ligados a uma unidade, usada pelo agente ao oferecer horário | Dono, Equipe, Sistema | P0 técnico | PRD 2 (locais) |
| F-AGN-11 | Outros provedores de agenda | Usar ERP ou sistema clínico como fonte de agenda no lugar do Google | Dono | P2 | PRD 1.2 |

## Contatos e CRM (CRM)

Pessoas, oportunidades e funil, atualizados por eventos. Resolve PB-4 e PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-CRM-01 | Contatos | Listar, buscar, criar e editar contatos. Ver no detalhe conversas, agendamentos, oportunidades e linha do tempo | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03, SYS-CH-03 |
| F-CRM-02 | Dados do contato | Guardar o mínimo necessário (nome de preferência, canal, interesse). Campos extras (candidato: data de nascimento, usada por [F-AUT-07](#automações-e-relacionamento-aut)) só como campo ligado por tenant com base legal (DEC-10) e conforme [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Dono, Equipe | P0 técnico | PRD 10.2 |
| F-CRM-03 | Funis configuráveis | Criar funis com etapas próprias. Cada etapa mapeia para um estado canônico de oportunidade. A clínica nasce com um funil padrão e escolhe qual funil recebe os leads novos | Dono | P0 técnico | SYS-CRM-01 |
| F-CRM-04 | Quadro de oportunidades | Ver oportunidades por etapa, com atualização em tempo real, arrastar entre etapas, filtrar por responsável, origem e serviço. Etapas mapeadas para estados que vêm da agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) não aceitam arraste manual: o arraste abre a ação na agenda ([F-AGN-02](#agenda-agn), [F-AGN-06](#agenda-agn)). A oportunidade não é fonte de verdade da agenda (PRD 4.2, invariante 7). Regras do funil (DEC-06): estado canônico fixo com etapas obrigatórias (`new`, `engaged`, `booked`, `attended`, `lost`) e etapas de exibição configuráveis; uma oportunidade aberta por contato; `won` só após comparecimento | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-02 |
| F-CRM-05 | Ficha da oportunidade | Registrar serviço, valor estimado, objeção, data prevista e notas. Ver a linha do tempo de etapas com ator, horário e causa | Dono, Equipe | P0 técnico | SYS-CRM-02 |
| F-CRM-06 | CRM automático | Contato novo gera oportunidade. Resposta, agendamento, comparecimento, desfecho e etiquetas movem a oportunidade sem ação manual | Sistema | P0 técnico | SYS-CRM-01, SYS-CRM-02 |
| F-CRM-07 | Origem do lead | Ver de onde veio cada lead (anúncio Meta com click id, site, orgânico, contato ativo). Gravada uma vez; sem origem fica `unknown`, nada é inferido | Dono, Equipe, Sistema | P0 técnico | SYS-MKT-03 |

## Automações e relacionamento (AUT)

Mensagens que a plataforma envia sozinha. Resolve PB-3 e PB-4. Toda automação passa pela elegibilidade de [F-PRV-01](#privacidade-e-compliance-prv).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-AUT-01 | Reengajamento na janela | Retomar o lead que parou de responder enquanto a janela de 24h está aberta, com mensagens de reengajamento em sequência configurável (passos, atraso, texto, condições de parada). Parâmetros em [Configurações](../03-arquitetura/configuracoes.md) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 |
| F-AUT-02 | Reengajamento fora da janela | Retomar o lead inativo depois que a janela fechou, por template aprovado, em sequência configurável (passos, atraso, template, condições de parada) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 |
| F-AUT-03 | Lembrete de consulta | O paciente recebe lembrete automático antes da consulta, no fuso do agendamento. Cancelado se a consulta for cancelada | Paciente, Sistema | P0 lançamento (desligado por padrão, DEC-17) | SYS-AUT-01, SYS-AUT-02, SYS-SCH-06 |
| F-AUT-04 | Encerrar por inatividade | Oportunidade sem resposta após prazo configurável é marcada como perdida | Dono, Sistema | P0 técnico | SYS-CRM-02 |
| F-AUT-05 | Exclusões | Definir o que nunca recebe automação: conversa assumida ou pausada, etiquetas de exclusão escolhidas pela clínica, não-pacientes | Dono | P0 técnico | SYS-AUT-02 |
| F-AUT-06 | Simular automação | Ver quem receberia cada automação e com qual texto, sem enviar | Dono, Operação | P0 técnico | SYS-ID-03 |
| F-AUT-07 | Aniversários | Ver aniversariantes e enviar parabéns por template pelo número oficial, manual ou automático. Depende de o campo de data de nascimento existir como campo ligado por tenant com base legal (DEC-10) ([F-CRM-02](#contatos-e-crm-crm)) e de base legal de relacionamento ([F-PRV-03](#privacidade-e-compliance-prv)). Todo envio passa por F-PRV-01 | Dono, Equipe, Sistema | P1 | — |
| F-AUT-08 | Reativação | Ver quem já passou por avaliação e não tem consulta futura e iniciar conversa ou automação | Dono, Equipe | P1 | — |
| F-AUT-09 | Pesquisa de satisfação | Enviar pesquisa após a consulta e ver média, promotores e NPS | Dono | P1 | — |

## Marketing (MKT)

Marketing supervisionado: a IA propõe, a clínica aprova, a plataforma executa só o aprovado. Resolve PB-5 e PB-7. Política de autonomia no PRD 9.2.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-MKT-01 | Conectar Meta Ads | Conectar a conta de anúncios da clínica e revogar o acesso | Dono | P1 | SYS-MKT-04 |
| F-MKT-02 | Visão de mídia | Ver gasto, conversas geradas, custo por aquisição e anúncios ativos, marcados como número externo com horário da última sincronização | Dono | P1 | SYS-MKT-08 |
| F-MKT-03 | Limites de verba | Definir custo alvo, custo de alerta, teto diário e por campanha. Receber alertas e parar tudo com um kill switch | Dono | P1 | SYS-MKT-07 |
| F-MKT-04 | Sugestões | Receber sugestões de otimização (nível L0) e ver o registro do que foi aceito ou recusado | Dono, Sistema | P1 | PRD 9.2, SYS-MKT-08 |
| F-MKT-05 | Briefing | Definir objetivo, região, serviço elegível e teto financeiro de uma campanha, sem gastar | Dono | P1 | SYS-MKT-01 |
| F-MKT-06 | Rascunho de textos | Gerar textos e variantes só com fatos aprovados e regras do conselho profissional | Dono, Sistema | P1 | SYS-MKT-02 |
| F-MKT-07 | Aprovação | Aprovar a revisão exata do criativo e da verba. Edição material invalida a aprovação | Dono | P1 | SYS-MKT-05 |
| F-MKT-08 | Publicar e pausar | Publicar e pausar a campanha aprovada, com status refletindo o provedor | Dono, Sistema | P1 | SYS-MKT-06 |
| F-MKT-09 | Atribuição | Comparar gasto reportado com agendamentos e comparecimentos internos, em medidas separadas | Dono | P1 | SYS-MKT-09 |
| F-MKT-10 | Planejar por capacidade | Ver capacidade livre de agenda por serviço e período, sem identificar pacientes, como base de campanha | Dono, Sistema | P1 | SYS-MKT-10 |
| F-MKT-11 | Conversões para a Meta | Opt-in por clínica para enviar evento de conversão à Meta, com lista fechada de campos, sem procedimento nem dado de saúde, gatilho definido em DEC-13 | Dono, Sistema | P1 | PRD invariante 3 |
| F-MKT-12 | Google Ads | Mesmo ciclo de F-MKT-01 a F-MKT-09 para Google Ads | Dono | P2 | PRD 1.2 |
| F-MKT-13 | Otimização dentro de envelope | Testes com amostra mínima e ajustes automáticos só dentro de envelope aprovado (L3) | Dono, Sistema | P2 | SYS-MKT-11, SYS-MKT-12 |

## Analytics (ANL)

Números para decidir. Toda projeção mostra a hora da última atualização. Resolve PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-ANL-01 | Hoje | Ao entrar: agenda de hoje separada por estado da reserva e por confirmação de presença, itens da fila de trabalho e estado do agente e das conexões | Dono, Equipe, Leitura | P0 técnico | PRD 1.2 |
| F-ANL-02 | Funil | Ver conversão do primeiro contato ao comparecimento por período, atualizada em tempo real no painel do dia | Dono, Leitura | P0 técnico | SYS-AUT-03 |
| F-ANL-03 | Agendamentos | Ver agendamentos por dia, dia da semana, profissional e lista recente, por período | Dono, Leitura | P0 técnico | SYS-AUT-03 |
| F-ANL-04 | Desempenho da equipe | Ver por atendente as conversas assumidas e quantas viraram agendamento e comparecimento, a partir do histórico de handoff | Dono | P0 lançamento | — |
| F-ANL-05 | Origem e marcos | Ver por origem e por semana quantos leads foram qualificados, agendados, compareceram ou eram não-pacientes, sem SQL manual | Dono, Leitura | P0 lançamento | SYS-MKT-03, SYS-AUT-03 |
| F-ANL-06 | Custo de mensagens | Ver custo de envio por período e por template, calculado por mensagem a partir da categoria e da cobrança informadas pela Meta no status (objeto `pricing`) e da tabela de preço vigente, conciliado com a pricing analytics da WABA. Estimativa antes de enviar | Dono, Operação | P1 | NFR-12 |
| F-ANL-07 | Alertas de indicador | Definir meta (ex.: taxa de confirmação) e receber alerta quando o número sair da meta. Botão de teste | Dono | P1 | — |

## Configuração da clínica (CFG)

Tudo o que o agente e as automações usam. Rascunho, publicação e versão valem para o conjunto ([F-CFG-10](#configuração-da-clínica-cfg)). Modelo em [Configurações](../03-arquitetura/configuracoes.md). Resolve PB-6. No onboarding assistido, a operação edita e publica em nome da clínica, com acesso escopado e auditado ([F-OPS-04](#administração-da-plataforma-ops)).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-CFG-01 | Dados da clínica | Definir nome exibido, cidade, fuso e horário de funcionamento por dia (com cópia entre dias) | Dono, Operação | P0 técnico | SYS-CFG-01 |
| F-CFG-02 | Serviços | Cadastrar serviços com descrição, preço informativo, duração, intervalos, modalidade (presencial, online) e se o agente pode agendá-los | Dono, Operação | P0 técnico | SYS-CFG-01 |
| F-CFG-03 | Profissionais | Cadastrar profissionais com especialidade, serviços, unidade e agenda conectada. Desativar sem perder agendamentos futuros | Dono, Operação | P0 técnico | SYS-CFG-02 |
| F-CFG-04 | Disponibilidade | Definir grade semanal por profissional, bloqueios e férias, a janela em que o agente pode agendar e os horários de atendimento online | Dono, Operação | P0 técnico | SYS-SCH-01 |
| F-CFG-05 | Persona | Definir nome, tom, idioma, saudação, estilo das mensagens e como o agente responde se perguntarem se é IA (DEC-15, `when_asked`). Ver prévia | Dono, Operação | P0 técnico | PRD 7.2 |
| F-CFG-06 | Conhecimento aprovado | Escrever FAQs e instruções que o agente pode usar como fato | Dono, Operação | P0 técnico | SYS-CFG-04, SYS-AI-02 |
| F-CFG-07 | Regras de ação | Definir o que o agente faz sozinho (agendar ou só qualificar), o que coleta (limitado à coleta mínima), quantos horários oferece e quando transfere | Dono, Operação | P0 técnico | SYS-CFG-04, SYS-AI-04, PRD 7.2 |
| F-CFG-08 | Conteúdo com vigência | Cadastrar condição ou texto de campanha com início e fim. Expira sozinho | Dono, Operação | P1 | SYS-CFG-04 |
| F-CFG-09 | Regras do conselho | Escolher o pacote de regras do conselho profissional da clínica. Vale para o agente e para os textos de marketing | Dono, Operação | P0 técnico | PRD 9.1, 10.2 |
| F-CFG-10 | Publicar e versionar | Editar em rascunho, testar no sandbox, publicar, ver versões e voltar a uma anterior. Cada resposta registra a versão usada. Proposta: substitui a geração de prompt da v0 | Dono, Operação | P0 técnico | SYS-CFG-04 |
| F-CFG-11 | Conexões | Ver e gerenciar WhatsApp, Google Calendar e Meta: estado, conta, reconexão, desconexão. Credenciais cifradas. Conexão quebrada gera alerta | Dono, Operação | P0 técnico | SYS-CFG-02, SYS-MKT-04, PRD 10.1 |
| F-CFG-12 | Templates | Criar template, enviar para análise da Meta, acompanhar status sincronizado sozinho e indicar a finalidade de cada um (handoff, follow-up, lembrete, aniversário) | Dono | P0 técnico | SYS-CH-04 |
| F-CFG-13 | Várias unidades | Gerir várias unidades como produto: configuração e relatórios por unidade | Dono | P2 | PRD 1.2 |

## Equipe e acesso (EQP)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-EQP-01 | Entrar | Entrar com e-mail e senha, recuperar senha. MFA obrigatório para dono e operação, nova verificação (step-up) em ações sensíveis, opcional para equipe e leitura ([MFA](../03-arquitetura/seguranca-e-lgpd.md#mfa)) | Dono, Equipe, Leitura, Operação | P0 técnico (mecanismo no M0, EP-04) | SYS-ID-02, PRD 10.1 |
| F-EQP-02 | Meu perfil | Editar nome e telefone, trocar senha | Dono, Equipe, Leitura | P0 técnico | — |
| F-EQP-03 | Convites | Convidar por e-mail, reenviar, revogar e remover membros, dentro do limite do plano | Dono | P0 técnico | SYS-ID-01, SYS-ID-02 |
| F-EQP-04 | Papéis | Atribuir dono, equipe ou leitura. Permissões aplicadas na API | Dono | P0 técnico (mecanismo no M0, EP-04) | SYS-ID-02 |

## Conta e cobrança (COB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-COB-01 | Estado da conta | Ver o estado da conta e o que fazer para regularizar. A API aplica o bloqueio; a interface explica o motivo. A conta só entra em operação depois de cumprir os requisitos de ativação; sem trial (DEC-07 em [Pendências](../pendencias.md), C2). Estados no [Modelo de dados](../03-arquitetura/modelo-de-dados.md). Retenção dos dados conforme [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Dono | P0 técnico | PRD 2 (Billing) |
| F-COB-02 | Plano e assinatura | Ver planos, assinar, trocar de plano, ver faturas e atualizar pagamento. Nomes e valores em DEC-19 | Dono | P0 lançamento | PRD 2 (Billing) |
| F-COB-03 | Direitos por plano | Módulos, assentos e franquias liberados pelo plano, checados no backend | Sistema | P0 lançamento | PRD 1.2, PRD 2 |
| F-COB-04 | Medição de uso | Ver consumo de conversas e mensagens contra a franquia | Dono, Operação | P0 lançamento | PRD 1.2, NFR-12 |
| F-COB-05 | Cupom | Aplicar cupom no checkout | Dono | P0 lançamento | — |
| F-COB-06 | Indicação | Ter código próprio, compartilhar, acompanhar indicações e recompensas | Dono | P1 | — |

## Onboarding (ONB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-ONB-01 | Cadastro self-service | Criar a clínica e o primeiro dono | Dono | P0 lançamento | SYS-ID-01 |
| F-ONB-02 | Checklist de ativação | Ver o que falta para ligar o agente (serviços, profissionais, agenda conectada, WhatsApp, templates obrigatórios, persona, teste no sandbox). Sem agenda conectada, o agente não agenda sozinho | Dono, Operação | P0 técnico | SYS-CFG-02, PRD 17 |
| F-ONB-03 | Importar do site | Trazer dados públicos do site como rascunho, que só valem depois de aprovados | Dono | P1 (DEC-34) | SYS-CFG-03 |
| F-ONB-04 | Conectar WhatsApp sozinho | Conectar o número pelo Embedded Signup. Depende da aprovação como Tech Provider ([ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)); sem ela, conexão assistida ([F-OPS-02](#administração-da-plataforma-ops)) | Dono | P0 lançamento | SYS-CH-01, PRD 1.2 |

## Privacidade e compliance (PRV)

Regras que valem para todo envio e todo dado. Resolve PB-6. Detalhe em [Segurança e LGPD](../03-arquitetura/seguranca-e-lgpd.md).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-PRV-01 | Elegibilidade de envio | Todo envio (agente, equipe, automação) é checado no instante do envio: janela, template, opt-out, consentimento, estado do agendamento. Bloqueio vem com motivo legível | Sistema | P0 técnico | SYS-CH-04, SYS-AUT-02, PRD invariante 8 |
| F-PRV-02 | Opt-out | O paciente pede para parar e para de receber automações; a equipe também registra. Jobs futuros são cancelados. O contato mostra o estado | Paciente, Dono, Equipe | P0 técnico | SYS-CH-05 |
| F-PRV-03 | Consentimento por finalidade | Registrar e consultar base legal por finalidade (atendimento, relacionamento, marketing), com origem e data. Inclui o contato ativo (JUR-10) | Dono, Equipe, Sistema | P0 técnico (mínimo: atendimento e contato ativo) / P1 (relacionamento e marketing) | SYS-CH-04, PRD 10.2 |
| F-PRV-04 | Auditoria | Consultar quem fez o quê em agenda, consentimento, configuração, papéis e acesso de suporte, com horário e motivo | Dono, Operação | P0 técnico (mecanismo no M0, EP-05) | NFR-07, SYS-ID-02 |
| F-PRV-05 | Pedidos do titular | Atender pedido de acesso, correção, exportação e exclusão de um contato, com registro | Dono, Operação | P0 técnico (pela operação, JUR-20) / P1 (fluxo no console) | PRD 10.2 |
| F-PRV-06 | Retenção | Dados apagados ou anonimizados por tipo e prazo, inclusive após o fim do contrato | Sistema | P0 técnico (mecanismo; prazos default JUR-12; expurgo em report_only até JUR-01, ADR 0019) | PRD 10.2, [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) |

## Administração da plataforma (OPS)

Área da operação, no mesmo app web. Acesso a conteúdo de conversa só escopado e auditado. Resolve PB-8.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-OPS-01 | Clínicas | Listar e criar clínicas, ver estado, plano e uso, marcar conta cortesia (fora das métricas de receita) | Operação | P0 técnico | PRD 1.1 |
| F-OPS-02 | Conexões assistidas | Conectar o WhatsApp e acompanhar a conexão de agenda de uma clínica, com credencial cifrada | Operação | P0 técnico | PRD 6.2, PRD 10.1 |
| F-OPS-03 | Usuários e onboarding | Ver usuários de uma clínica, reenviar convite, acompanhar o checklist de ativação | Operação | P0 técnico | PRD 1.1 |
| F-OPS-04 | Acesso de suporte | Pedir acesso a uma clínica com escopo e prazo. Sem conteúdo de saúde por padrão. Tudo vai para a auditoria | Operação, Dono | P0 técnico | PRD 10.1 |
| F-OPS-05 | Pagamentos | Ver recebimentos, inadimplência e simular preço | Operação | P1 | — |
| F-OPS-06 | Painel da plataforma | Ver clínicas ativas, receita, uso e custo agregados | Operação | P1 | NFR-12 |
| F-OPS-07 | Saúde operacional | Ver por clínica: agente silencioso, filas e DLQ (com replay), conexões quebradas, reconciliações abertas, templates presos. Alertas ligados ([Observabilidade](../04-infra/observabilidade.md)) | Operação | P0 técnico | NFR-08, NFR-11, PRD 12.2 |

## Base do console (BAS)

Capacidades que atravessam todas as áreas.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD |
|---|---|---|---|---|---|
| F-BAS-01 | Console acessível | Usar o console em celular e desktop, por teclado, com estados acessíveis (WCAG 2.2 AA nas telas principais). A tradução automática do navegador não quebra a página | Dono, Equipe, Leitura | P0 técnico | NFR-13 |
| F-BAS-02 | Notificações da equipe | Receber notificação do navegador (mensagem do paciente, handoff, item novo na fila) e aviso por WhatsApp no contato de plantão quando houver handoff, por template aprovado ([F-CFG-12](#configuração-da-clínica-cfg)), que funciona fora da janela de 24h. Escolher quem recebe | Dono, Equipe | P0 técnico | SYS-AI-06 |
| F-BAS-03 | Sugestões para a plataforma | Enviar sugestão com texto e imagens e acompanhar o status. A operação faz a triagem | Dono, Equipe, Operação | P1 | — |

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

Widget de chat web para o site da clínica (PRD 1.2 e 12.1): F-IAG-13, P2 sob demanda ([Escopo e fases](../00-visao/escopo-e-fases.md#p2-otimização-limitada-roadmap-m6--prd-m5), EP-64). Itens do backlog da v0 fora do PRD (tempo médio de resposta humana, alerta de lead quente e outros) estão em [Escopo e fases, ideias da v0](../00-visao/escopo-e-fases.md#ideias-da-v0-fora-do-prd) e entram aqui quando priorizados. AT-10 (import de URL) vai com F-ONB-03 para o P1.

