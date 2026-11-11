# Catálogo de features

Catálogo funcional da plataforma nova (`autosales`). Diz o que cada ator consegue fazer, em que fase, quais requisitos do [System PRD](system-prd.md) a feature cobre e se a v0 (Glow Hub), usada como referência, já tem a capacidade.

Estado: **oficial** (ACE-08, 10/11/2026), com as fases ajustadas pelo DEC-46 ([decisões resolvidas](../pendencias/decisoes.md#resolvidas)). Base: [ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md) e [ADR 0021](../adr/0021-sem-migracao-da-v0.md).

## Como ler

O produto é desenhado do zero a partir dos problemas das clínicas ([Visão](../00-visao/visao-da-plataforma.md), [PRD](system-prd.md)). As telas, rotas, nomes e tabelas da v0 não são referência de desenho. A v0 entra de duas formas:

| Papel da v0 | Onde aparece aqui |
|---|---|
| Referência de features | Coluna "v0" e a [referência da v0](#referência-da-v0). As capacidades da v0 são insumo do catálogo, não piso nem gate. Tela, nome e schema da v0 não são copiados |
| Lições | Requisitos embutidos nas features (ex.: teto no buffer, histórico de handoff append-only, sync de templates). Fonte: [Operação e lições](../01-estado-atual/operacao-e-licoes.md) |

Onde cada feature vive:

| Assunto | Documento |
|---|---|
| Telas, navegação e fluxos | [UX e interface](../03-arquitetura/ux-e-interface.md) |
| O que é configurável e como versiona | [Configurações](../03-arquitetura/configuracoes.md) |
| Entidades e estados | [Modelo de dados](../03-arquitetura/modelo-de-dados.md) |
| Comportamento do agente | [Agent runtime](../03-arquitetura/agent-runtime.md) |
| Ordem e esforço | [Roadmap](../05-planejamento/roadmap.md) e [Épicos](../05-planejamento/epicos.md) |

### Legenda

**ID:** `F-<DOM>-NN`. Os códigos de domínio não repetem os do PRD com `SYS-`.

**Ator**

| Valor | Quem | Papel no alvo |
|---|---|---|
| Dono | Dono da clínica | `owner` |
| Equipe | Equipe da clínica | `staff` |
| Leitura | Membro só leitura | `read_only` |
| Paciente | Contato externo, sem login | — |
| Operação | Operação da plataforma | `platform_support_scoped` e papéis de plataforma |
| Sistema | Agente ou worker agindo sozinho | `sales_agent`, `marketing_agent`, `system_worker` (PRD 1.1) |

**Fase** (alinhada a [Escopo e fases](../00-visao/escopo-e-fases.md) e ao [Roadmap](../05-planejamento/roadmap.md))

| Valor | Milestone |
|---|---|
| Fundação | M0d (design) e M0 |
| P0 técnico | M1, M2, M3a |
| P0 lançamento | M4 |
| P1 | M5 |
| P2 | M6 |
| P3 | M7 (proposta, DEC-62) |

Critério de fase (DEC-46, 10/11/2026): P0 técnico é o mínimo para a clínica piloto operar (canal, agente, agenda, CRM básico, inbox, configuração mínima). O resto vai para P0 lançamento ou depois. Ter a capacidade na v0 não define fase nem bloqueia o go-live. O marcador `*` (uso a confirmar na v0, VER-06) deixou de ser usado: esses itens foram para P0 lançamento. Os IDs `DEC-*`, `ACE-*`, `JUR-*`, `VER-*` e `VAL-*` estão em [Pendências](../pendencias/README.md), que vale para o status.

**PRD:** IDs `SYS-*`, `NFR-*` ou seção. "—" quando o PRD não cobre.

**v0:** "Sim" quando a v0 tem a capacidade, "Parcial" quando tem em parte, "Novo" quando não tem. É só referência: não é gate de paridade nem bloqueia o go-live (DEC-46). Descrição em [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md).

## Problemas que o produto resolve

Ponto de partida do desenho. Derivado da [Visão](../00-visao/visao-da-plataforma.md#problema) e das seções 1 e 3 do PRD.

| # | Problema da clínica | Domínios |
|---|---|---|
| PB-1 | Lead espera resposta e esfria, inclusive fora do horário | Agente de IA, Atendimento |
| PB-2 | Conversa não vira consulta marcada na agenda real | Agente de IA, Agenda |
| PB-3 | Paciente marcado falta | Agenda, Automações, Pagamentos e financeiro |
| PB-4 | Lead some por falta de acompanhamento | Automações, Contatos e CRM |
| PB-5 | A clínica não sabe de onde vêm os pacientes nem o que converte | Analytics, Marketing |
| PB-6 | A clínica precisa controlar o que a IA diz e faz, com segurança jurídica | Configuração, Agente de IA, Privacidade |
| PB-7 | Anúncio gasta verba sem controle e pode expor dado de paciente | Marketing |
| PB-8 | A plataforma precisa operar e cobrar muitas clínicas com pouca gente | Onboarding, Conta e cobrança, Administração |
| PB-9 | Depois do procedimento, o paciente não recebe a orientação no tempo certo e a equipe responde as mesmas dúvidas toda vez | Documentos e prontuário, Agente de IA |
| PB-10 | A clínica não tem tempo nem equipe para produzir conteúdo e campanha com regularidade, e depende de agência | Conteúdo, Marketing |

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
  CNT[Conteúdo] --> MKT
  PRV[Privacidade e compliance] -.checa.-> AUT
  PRV -.checa.-> ATD
  ONB[Onboarding] --> CFG
  OPS[Administração da plataforma] --> ONB
  COB[Conta e cobrança] -.libera.-> CFG
  IAG --> FIN[Pagamentos e financeiro]
  FIN --> AGN
  AGN --> DOC[Documentos e prontuário]
  DOC --> P
  IAG -.lê enviados.-> DOC
  EQP[Equipe e acesso] -.autoriza.-> ATD
```

## Atendimento (ATD)

Onde a equipe acompanha e assume conversas. Resolve PB-1 e PB-3.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ATD-01 | Caixa de entrada | Ver todas as conversas da clínica, buscar por nome ou telefone (busca por texto de mensagem fora do P0, DEC-40, 10/11/2026), filtrar por estado, responsável, etiqueta, não lidas e "precisa de humano". Abrir o histórico com separação por dia | Dono, Equipe, Leitura | P0 técnico | PRD 6.2 | Sim |
| F-ATD-02 | Não lidas por pessoa | Cada usuário vê o que ainda não leu. Marca uma conversa ou todas como lidas | Dono, Equipe | P0 técnico | — | Sim |
| F-ATD-03 | Tempo real | Lista e conversa aberta atualizam sozinhas quando chega mensagem, muda status ou alguém assume | Dono, Equipe, Leitura | P0 técnico | — | Sim |
| F-ATD-04 | Assumir e devolver | Assumir a conversa (o agente para de responder nela) e devolver ao agente. Ver quem assumiu, quando, por quê e o contexto deixado pelo agente. O histórico de handoffs é preservado | Dono, Equipe | P0 técnico | SYS-AI-06, SYS-CH-05 | Sim |
| F-ATD-05 | Responder dentro da janela | Escrever texto livre enquanto a janela de 24h está aberta. Ver quanto tempo falta. Fora da janela, a interface oferece só templates | Dono, Equipe | P0 técnico | SYS-CH-04 | Sim |
| F-ATD-06 | Enviar mídia | Gravar e enviar áudio como mensagem de voz, enviar imagem e documento com legenda. Tipo e tamanho validados antes do envio, com erro claro | Dono, Equipe | P0 técnico | — | Sim |
| F-ATD-07 | Ver mídia recebida | Ouvir, ver e baixar áudio, imagem, vídeo e documento do paciente. Ver a transcrição ou descrição usada pelo agente | Dono, Equipe, Leitura | P0 técnico | PRD 5.1 | Sim |
| F-ATD-08 | Enviar template | Escolher um template aprovado, preencher variáveis, ver a prévia e enviar | Dono, Equipe | P0 técnico | SYS-CH-04 | Sim |
| F-ATD-09 | Iniciar conversa | Começar conversa com número novo, com contato existente ou a partir de uma oportunidade, por template. Exige registrar a base legal do contato ativo (JUR-10). Se a conversa já existe, abre a existente | Dono, Equipe | P0 técnico (JUR-10) | SYS-CH-04 | Sim |
| F-ATD-10 | Etiquetas | Aplicar e remover etiquetas livres da clínica e filtrar por elas. Etiqueta livre é separada da classificação de desfecho feita pelo agente | Dono, Equipe | P0 técnico | — | Sim |
| F-ATD-11 | Status de entrega | Ver por mensagem se foi enviada, entregue, lida ou falhou, com o motivo da falha. O status nunca regride | Dono, Equipe, Leitura | P0 técnico | SYS-CH-07 | Sim |
| F-ATD-12 | Sugestão de resposta | Pedir à IA um rascunho de resposta com base na conversa e na configuração publicada. Nada é enviado sem a pessoa | Dono, Equipe | P0 lançamento (DEC-46) | SYS-AI-14 | Sim |
| F-ATD-13 | Painel do contato na conversa | Ao lado da conversa: dados do contato, oportunidade, consultas e ações rápidas (agendar, remarcar, mudar etapa, etiquetar) sem sair da conversa. No P0 técnico: dados do contato, próximos agendamentos e atalho Agendar. Remarcar, mudar etapa, etiquetar e opt-out no painel: P0 lançamento ([UX](../03-arquitetura/ux-e-interface.md)). Motivo da divisão (DEC-46): a equipe assume conversas no piloto e precisa ver quem é o contato e agendar sem sair da conversa; o restante tem caminho em outras telas | Dono, Equipe | P0 técnico (contato, agendamentos, atalho Agendar); P0 lançamento (restante) | SYS-CRM-03 | Sim |
| F-ATD-14 | Lido e "digitando" | O paciente vê a mensagem como lida e o indicador de digitação enquanto o agente ou a equipe prepara a resposta | Sistema | P0 técnico | — | Sim |
| F-ATD-15 | Prioridade do lead | Ver e ordenar conversas pela chance de conversão do lead, calculada no servidor com regra documentada | Dono, Equipe | P0 lançamento | — | Sim |
| F-ATD-16 | Fila de trabalho | Uma lista única do que precisa de ação humana: confirmações do dia seguinte (com link de vídeo e atalho para a conversa), handoffs abertos, agendamentos em reconciliação, conversas sem resposta. Marcar como feito e registrar o resultado. Substitui o painel D-1 da v0 | Dono, Equipe | P0 técnico | SYS-SCH-07, SYS-AI-06 | Sim |
| F-ATD-17 | Voz e ligações na conversa | Ver na conversa as notas de voz do agente, com o texto falado, e as ligações atendidas pelo agente, com duração, resumo, transcrito e motivo do handoff. Ver no topo quando as ligações estão pausadas | Dono, Equipe, Leitura | P0 lançamento para notas; P1 para ligações (proposta, DEC-55) | SYS-VOZ-02, SYS-VOZ-08 | Novo |

## Agente de IA (IAG)

O agente que atende o paciente no WhatsApp. Resolve PB-1 e PB-2. Desenho em [Agent runtime](../03-arquitetura/agent-runtime.md).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-IAG-01 | Atendimento no WhatsApp | O paciente conversa a qualquer hora. O agente entende a intenção e responde só com fatos da configuração publicada e resultados de ferramentas. Um runtime para todas as clínicas | Paciente, Sistema | P0 técnico | SYS-AI-01, SYS-AI-02, SYS-AI-03, SYS-AI-05, SYS-AI-15, SYS-CH-01, SYS-CH-02, SYS-CH-03, NFR-03 | Sim |
| F-IAG-02 | Entender mídia | O paciente manda áudio, imagem ou PDF e o agente responde ao conteúdo (transcrição, descrição, leitura). Vídeo e tipos não suportados têm resposta definida | Paciente, Sistema | P0 técnico | SYS-AI-01 | Sim |
| F-IAG-03 | Mensagens em sequência | O paciente manda várias mensagens seguidas e recebe uma resposta ao conjunto. A espera tem teto desde a primeira mensagem do lote. Reações de emoji não disparam resposta | Paciente, Sistema | P0 técnico | NFR-03 | Sim |
| F-IAG-04 | Resposta em partes | Respostas longas saem em várias mensagens curtas, conforme a persona | Sistema | P0 técnico | — | Sim |
| F-IAG-05 | Agendar pela conversa | O paciente pede horário, recebe opções verificadas na agenda real (quantidade definida em policy), escolhe, e só ouve "agendado" depois da confirmação. Também remarca e cancela pela conversa | Paciente, Sistema | P0 técnico | SYS-SCH-01 a SYS-SCH-06, SYS-AI-04 | Sim |
| F-IAG-06 | Registrar o lead | O agente grava nome (recusa o que não parece nome), serviço de interesse, desfecho, classificação de não-paciente, etapa do funil e campanha de origem, por ferramentas tipadas | Sistema | P0 técnico | SYS-CRM-01, SYS-AI-01, SYS-AI-04 | Sim |
| F-IAG-07 | Passar para humano | O agente transfere quando o paciente pede, quando a pergunta é clínica ou sensível e quando não consegue seguir. Deixa motivo e resumo. A equipe é avisada ([F-BAS-02](#base-do-console-bas)) | Paciente, Sistema | P0 técnico | SYS-AI-06, SYS-CH-05, PRD 1.3 | Sim |
| F-IAG-08 | Proteções do agente | Freio contra loop com outros robôs, limites por conversa (tokens, chamadas, tempo) e resposta segura quando modelo ou canal falham. Nunca confirma algo que não aconteceu | Sistema | P0 técnico | SYS-AI-08, SYS-CH-06 | Sim |
| F-IAG-09 | Simulador | Conversar com o agente num chat web usando a configuração em rascunho ou a publicada, sem enviar mensagens nem reservar horários reais. Ver as ferramentas que ele chamaria | Dono, Equipe, Operação | P0 técnico | SYS-ID-03 | Sim |
| F-IAG-10 | Avaliações e gate | Dataset versionado de conversas por clínica. Mudança de modelo, prompt base ou policy só é publicada se passar nas suítes de regressão e segurança | Operação | P0 técnico | PRD 7.4 | Novo |
| F-IAG-11 | Rastro de decisões | Para cada resposta e ação, ver a versão da configuração, o modelo e as ferramentas usadas, sem PII nos traces. A clínica vê um resumo; a operação vê o detalhe sob acesso escopado | Dono, Operação | P0 técnico | SYS-AI-07, SYS-CFG-04 | Novo |
| F-IAG-12 | Pausar o agente | Pausar o agente numa conversa, num canal ou na clínica inteira (kill switch). Inbound novo vira handoff | Dono, Operação | P0 técnico | SYS-CFG-05 | Parcial |
| F-IAG-14 | Controles de ativação | Pausar todas as automações da clínica sem pausar o agente. Restringir o agente a uma lista de números de teste (allowlist) antes de abrir para todos os pacientes | Dono, Operação | P0 técnico (DEC-46) | SYS-CFG-05 | Novo |
| F-IAG-13 | Chat web no site da clínica | O paciente conversa com o agente num widget no site da clínica, com as mesmas regras do WhatsApp | Paciente, Sistema | P2 (sob demanda) | PRD 1.2, PRD 12.1 | Novo |
| F-IAG-15 | Responder por voz | O paciente que manda áudio recebe a resposta em nota de voz, na voz escolhida pela clínica. Horários, valores, endereço e links também vão em texto. Se a voz falhar, a resposta sai em texto | Paciente, Sistema | P0 lançamento (proposta, DEC-55) | SYS-VOZ-02 a SYS-VOZ-04 | Novo |
| F-IAG-16 | Atender ligação no WhatsApp | O paciente liga pelo WhatsApp e o agente atende com a voz da clínica: diz que é assistente virtual e que a ligação é transcrita, tira dúvidas, oferece horários verificados e agenda. A confirmação chega também por mensagem. Pedido de humano encerra a ligação e abre handoff | Paciente, Sistema | P1 (proposta, DEC-55) | SYS-VOZ-06 a SYS-VOZ-09 | Novo |
| F-IAG-17 | Ligar para o paciente | O agente liga para confirmar ou remarcar um agendamento, ou para retornar uma ligação pedida, só com permissão de ligação vigente do paciente. Nunca para marketing | Paciente, Sistema | P2 (proposta, DEC-55) | SYS-VOZ-10 | Novo |

## Agenda (AGN)

Agenda da clínica, ligada ao Google Calendar. Resolve PB-2 e PB-3.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-AGN-01 | Ver agenda | Ver dia, semana e mês, filtrar por profissional e unidade, ir para hoje. Atualiza em tempo real | Dono, Equipe, Leitura | P0 técnico | — | Sim |
| F-AGN-02 | Agendar manualmente | Escolher serviço, profissional e horário verificado; buscar ou cadastrar o contato na hora. A reserva passa pelas mesmas regras do agente | Dono, Equipe | P0 técnico | SYS-SCH-01 a SYS-SCH-04 | Sim |
| F-AGN-03 | Remarcar e cancelar | Remarcar sem perder o horário antigo se o novo falhar. Cancelar com motivo. Não existe exclusão: cancelamento fica auditado | Dono, Equipe | P0 técnico | SYS-SCH-05, SYS-SCH-06 | Sim |
| F-AGN-04 | Editar agendamento | Editar observações e campos sem efeito na agenda. Mudar profissional, duração ou unidade passa pelo fluxo de remarcação ([F-AGN-03](#agenda-agn)), com nova verificação de disponibilidade | Dono, Equipe | P0 técnico | SYS-SCH-02, SYS-SCH-05, PRD 4.5 | Sim |
| F-AGN-05 | Confirmação de presença | Registrar que o paciente confirmou que vem, separado do estado da reserva | Dono, Equipe, Sistema | P0 técnico | SYS-SCH-11 | Sim |
| F-AGN-06 | Comparecimento | Marcar compareceu ou faltou. Só fonte confiável gera comparecimento; confirmação por mensagem não gera | Dono, Equipe | P0 técnico | SYS-SCH-08 | Sim |
| F-AGN-07 | Detalhe do agendamento | Ver contato, histórico de consultas, primeiro contato e resumo da conversa que originou o agendamento | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03 | Sim |
| F-AGN-08 | Google Calendar | Conectar a agenda de cada profissional. Eventos criados, alterados e cancelados no Google, com link de vídeo para avaliação online. Ocupação externa respeitada na disponibilidade: evento de dia inteiro ou bloqueio conta como ocupado, lido por `events.list` filtrado (DEC-18, VAL-21, 10/11/2026; [ADR 0014](../adr/0014-calendar-provider-google.md)) | Dono, Sistema | P0 técnico | SYS-SCH-01, SYS-SCH-02, SYS-SCH-07 | Sim |
| F-AGN-09 | Reconciliação | Mudanças feitas direto no Google entram na plataforma. Divergência ou timeout ambíguo vira pendência na fila de trabalho, com ação sugerida | Sistema, Dono, Equipe | P0 técnico | SYS-SCH-03, SYS-SCH-07, SYS-SCH-09 | Novo |
| F-AGN-10 | Unidades | Atender em mais de um endereço: profissional e agendamento ligados a uma unidade, usada pelo agente ao oferecer horário | Dono, Equipe, Sistema | P0 lançamento (DEC-46); P0 técnico se a clínica piloto tiver mais de uma unidade (VER-55) | PRD 2 (locais) | Sim |
| F-AGN-11 | Outros provedores de agenda | Usar ERP ou sistema clínico como fonte de agenda no lugar do Google | Dono | P2 | PRD 1.2 | Novo |

## Contatos e CRM (CRM)

Pessoas, oportunidades e funil, atualizados por eventos. Resolve PB-4 e PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CRM-01 | Contatos | Listar, buscar, criar e editar contatos. Ver no detalhe conversas, agendamentos, oportunidades e linha do tempo | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03, SYS-CH-03 | Sim |
| F-CRM-02 | Dados do contato | Guardar o mínimo necessário (nome de preferência, canal, interesse). Campo extra (ex.: data de nascimento, usada por [F-AUT-07](#automações-e-relacionamento-aut)) só por clínica, em `privacy.contact_optional_fields`, com base legal. Observações viram `notes` (classe SAÚDE). CPF, RG e endereço ficam fora do schema; só entram por ADR próprio com finalidade e campo cifrado (DEC-10, JUR-05, 10/11/2026; [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md)) | Dono, Equipe | P0 técnico | PRD 10.2 | Sim |
| F-CRM-03 | Funis configuráveis | Criar funis com etapas próprias. Cada etapa mapeia para um estado canônico de oportunidade. A clínica nasce com um funil padrão e escolhe qual funil recebe os leads novos | Dono | P0 técnico | SYS-CRM-01 | Sim |
| F-CRM-04 | Quadro de oportunidades | Ver oportunidades por etapa, com atualização em tempo real, arrastar entre etapas, filtrar por responsável, origem e serviço. Etapas mapeadas para estados que vêm da agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) não aceitam arraste manual: o arraste abre a ação na agenda ([F-AGN-02](#agenda-agn), [F-AGN-06](#agenda-agn)). A oportunidade não é fonte de verdade da agenda (PRD 4.2, invariante 7). Restrições do funil aceitas: estado canônico fixo com etapas de exibição configuráveis, uma oportunidade aberta por contato, `won` só após comparecimento (DEC-06, 10/11/2026) | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-02 | Sim |
| F-CRM-05 | Ficha da oportunidade | Registrar serviço, valor estimado, objeção, data prevista e notas. Ver a linha do tempo de etapas com ator, horário e causa | Dono, Equipe | P0 técnico | SYS-CRM-02 | Sim |
| F-CRM-06 | CRM automático | Contato novo gera oportunidade. Resposta, agendamento, comparecimento, desfecho e etiquetas movem a oportunidade sem ação manual | Sistema | P0 técnico | SYS-CRM-01, SYS-CRM-02 | Sim |
| F-CRM-07 | Origem do lead | Ver de onde veio cada lead (anúncio Meta com click id, site, orgânico, contato ativo). Gravada uma vez; sem origem fica `unknown`, nada é inferido | Dono, Equipe, Sistema | P0 técnico | SYS-MKT-03 | Sim |

## Automações e relacionamento (AUT)

Mensagens que a plataforma envia sozinha. Resolve PB-3 e PB-4. Toda automação passa pela elegibilidade de [F-PRV-01](#privacidade-e-compliance-prv).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-AUT-01 | Reengajamento na janela | Retomar o lead que parou de responder enquanto a janela de 24h está aberta, com mensagens de reengajamento em sequência configurável (passos, atraso, texto, condições de parada). Parâmetros em [Configurações](../03-arquitetura/configuracoes.md) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 | Sim |
| F-AUT-02 | Reengajamento fora da janela | Retomar o lead inativo depois que a janela fechou, por template aprovado, em sequência configurável (passos, atraso, template, condições de parada) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 | Sim |
| F-AUT-03 | Lembrete de consulta | O paciente recebe lembrete automático antes da consulta, no fuso do agendamento. Cancelado se a consulta for cancelada. Desligado por padrão; quando ligado, 1 lembrete 24 h antes | Paciente, Sistema | P0 lançamento, depois do go-live da clínica piloto (DEC-17, 10/11/2026) | SYS-AUT-01, SYS-AUT-02, SYS-SCH-06 | Novo |
| F-AUT-04 | Encerrar por inatividade | Oportunidade sem resposta após prazo configurável é marcada como perdida | Dono, Sistema | P0 técnico | SYS-CRM-02 | Sim |
| F-AUT-05 | Exclusões | Definir o que nunca recebe automação: conversa assumida ou pausada, etiquetas de exclusão escolhidas pela clínica, não-pacientes | Dono | P0 técnico | SYS-AUT-02 | Sim |
| F-AUT-06 | Simular automação | Ver quem receberia cada automação e com qual texto, sem enviar | Dono, Operação | P0 técnico | SYS-ID-03 | Sim |
| F-AUT-07 | Aniversários | Ver aniversariantes e enviar parabéns por template pelo número oficial, manual ou automático. Depende de a clínica ligar o campo de data de nascimento em `privacy.contact_optional_fields` (DEC-10, [F-CRM-02](#contatos-e-crm-crm)) e de base legal de relacionamento ([F-PRV-03](#privacidade-e-compliance-prv)). Todo envio passa por F-PRV-01 | Dono, Equipe, Sistema | P0 lançamento | — | Sim |
| F-AUT-08 | Reativação | Ver quem já passou por avaliação e não tem consulta futura e iniciar conversa ou automação | Dono, Equipe | P0 lançamento (DEC-46) | — | Sim |
| F-AUT-09 | Pesquisa de satisfação | Enviar pesquisa após a consulta e ver média, promotores e NPS. Desligada por padrão | Dono | P0 lançamento (DEC-23, 10/11/2026) | SYS-REL-03 | Sim |

## Marketing (MKT)

Marketing supervisionado: a IA propõe, a clínica aprova, a plataforma executa só o aprovado. Resolve PB-5 e PB-7. Política de autonomia no PRD 9.2.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-MKT-01 | Conectar Meta Ads | Conectar a conta de anúncios da clínica e revogar o acesso | Dono | P1 | SYS-MKT-04 | Novo |
| F-MKT-02 | Visão de mídia | Ver gasto, conversas geradas, custo por aquisição e anúncios ativos, marcados como número externo com horário da última sincronização | Dono | P1 | SYS-MKT-08 | Sim |
| F-MKT-03 | Limites de verba | Definir custo alvo, custo de alerta, teto diário e por campanha. Receber alertas e parar tudo com um kill switch | Dono | P1 | SYS-MKT-07 | Sim |
| F-MKT-04 | Sugestões | Receber sugestões de otimização (nível L0) e ver o registro do que foi aceito ou recusado | Dono, Sistema | P1 | PRD 9.2, SYS-MKT-08 | Sim |
| F-MKT-05 | Briefing | Definir objetivo, região, serviço elegível e teto financeiro de uma campanha, sem gastar | Dono | P1 | SYS-MKT-01 | Novo |
| F-MKT-06 | Rascunho de textos | Gerar textos e variantes só com fatos aprovados e regras do conselho profissional | Dono, Sistema | P1 | SYS-MKT-02 | Novo |
| F-MKT-07 | Aprovação | Aprovar a revisão exata do criativo e da verba. Edição material invalida a aprovação | Dono | P1 | SYS-MKT-05 | Novo |
| F-MKT-08 | Publicar e pausar | Publicar e pausar a campanha aprovada, com status refletindo o provedor | Dono, Sistema | P1 | SYS-MKT-06 | Novo |
| F-MKT-09 | Atribuição | Comparar gasto reportado com agendamentos e comparecimentos internos, em medidas separadas | Dono | P1 | SYS-MKT-09 | Novo |
| F-MKT-10 | Planejar por capacidade | Ver capacidade livre de agenda por serviço e período, sem identificar pacientes, como base de campanha | Dono, Sistema | P1 | SYS-MKT-10 | Novo |
| F-MKT-11 | Conversões para a Meta | Opt-in por clínica, desligado por padrão, para enviar evento de conversão à Meta. Gatilho `appointment.booked`, lista fechada de campos, sem procedimento nem dado de saúde, dados pessoais por hash, outbox com `event_id` determinístico (DEC-13, 10/11/2026). Depende do parecer JUR-11 | Dono, Sistema | P0 lançamento (DEC-13, DEC-46) | PRD invariante 3 | Sim |
| F-MKT-12 | Google Ads | Mesmo ciclo de F-MKT-01 a F-MKT-09 para Google Ads | Dono | P2 | PRD 1.2 | Novo |
| F-MKT-13 | Otimização dentro de envelope | Testes com amostra mínima e ajustes automáticos só dentro de envelope aprovado (L3) | Dono, Sistema | P2 | SYS-MKT-11, SYS-MKT-12 | Novo |
| F-MKT-14 | Estrategista de campanhas | Receber, por período ou a pedido, um plano proposto pela IA com campanhas, criativos e posts, cada item com a justificativa e a evidência usada (métricas da Meta, atribuição interna, capacidade livre agregada). Aceitar, editar ou recusar item a item. Item aceito vira briefing ou rascunho de post; nada publica nem gasta sem a aprovação de F-MKT-07 ou F-CNT-07 | Dono, Sistema | P3 (proposta, DEC-62) | SYS-MKT-14 | Novo |

## Conteúdo (CNT)

Estúdio de conteúdo: a clínica produz imagem, vídeo e post com a própria mídia, aprova e publica. Proposta ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md)); fase em DEC-62. Resolve PB-10. Segue a mesma política de autonomia do marketing (PRD 9.2): a IA propõe e rascunha, a clínica aprova, a plataforma publica só o aprovado.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CNT-01 | Biblioteca de mídia | Enviar fotos e vídeos próprios da clínica (espaço, equipe, equipamento, identidade visual), declarar os direitos e quem aparece, organizar e arquivar. Imagem de paciente não entra | Dono | P3 (proposta, DEC-62) | SYS-CNT-01 | Novo |
| F-CNT-02 | Kit de marca | Definir logo, cores, fontes, tom e o que evitar. Vale para toda geração e entra por publicação, como o resto da configuração | Dono | P3 (proposta) | SYS-CNT-02 | Novo |
| F-CNT-03 | Gerar imagem | Pedir uma imagem a partir de um briefing ou de um item do plano, usando a mídia própria como referência e o kit de marca. Ver variantes, com termos barrados pelo conselho apontados antes de gerar | Dono, Sistema | P3 (proposta) | SYS-CNT-03, SYS-CNT-04 | Novo |
| F-CNT-04 | Gerar vídeo curto | Aprovar o roteiro, gerar as cenas e receber o vídeo montado com legenda. Refazer só a cena ou a legenda que não ficou boa, sem pagar o vídeo inteiro de novo | Dono, Sistema | P3 (proposta) | SYS-CNT-03, SYS-CNT-04 | Novo |
| F-CNT-05 | Avatar do profissional | Uma pessoa da equipe, maior de 18 anos, com o próprio login, aceita o termo, grava o consentimento e o vídeo de cadastro e cria o próprio avatar. Depois, gera vídeo em que o avatar fala um roteiro aprovado. Ela ou o dono revogam a qualquer momento | Dono, Equipe | P3 (proposta) | SYS-CNT-05 | Novo |
| F-CNT-06 | Posts e calendário | Criar post com texto e mídia para Instagram e Facebook, ver o calendário da semana e do mês, mover e duplicar | Dono | P3 (proposta) | SYS-CNT-07 | Novo |
| F-CNT-07 | Aprovar e publicar | Aprovar a revisão exata do post ou do criativo. Edição material invalida a aprovação. Vídeo com avatar pede também o aceite da pessoa retratada. Publicar na hora ou agendar; conteúdo gerado sai marcado como feito com IA | Dono, Equipe, Sistema | P3 (proposta) | SYS-CNT-06, SYS-CNT-07, SYS-CNT-08 | Novo |
| F-CNT-08 | Conectar Instagram e Facebook | Conectar a conta do Instagram e a Página da clínica e revogar o acesso, em Conexões | Dono | P3 (proposta) | SYS-CNT-07 | Novo |
| F-CNT-09 | Desempenho e uso do conteúdo | Ver alcance e engajamento de cada post e criativo, como número externo com horário da sincronização, e o consumo de geração contra a franquia e o teto diário | Dono | P3 (proposta) | SYS-CNT-09 | Novo |

## Analytics (ANL)

Números para decidir. Toda projeção mostra a hora da última atualização. Resolve PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ANL-01 | Hoje | Ao entrar: agenda de hoje separada por estado da reserva e por confirmação de presença, itens da fila de trabalho e estado do agente e das conexões | Dono, Equipe, Leitura | P0 técnico | PRD 1.2 | Sim |
| F-ANL-02 | Funil | Ver conversão do primeiro contato ao comparecimento por período, atualizada em tempo real no painel do dia | Dono, Leitura | P0 técnico | SYS-AUT-03 | Sim |
| F-ANL-03 | Agendamentos | Ver agendamentos por dia, dia da semana, profissional e lista recente, por período. Fase (DEC-46): o piloto opera pela agenda e pelo painel Hoje; o relatório não é preciso para operar | Dono, Leitura | P0 lançamento | SYS-AUT-03 | Sim |
| F-ANL-04 | Desempenho da equipe | Ver por atendente as conversas assumidas e quantas viraram agendamento e comparecimento, a partir do histórico de handoff. Fase (DEC-46): não é preciso para o piloto operar | Dono | P0 lançamento | — | Sim |
| F-ANL-05 | Origem e marcos | Ver por origem e por semana quantos leads foram qualificados, agendados, compareceram ou eram não-pacientes, sem SQL manual | Dono, Leitura | P0 técnico | SYS-MKT-03, SYS-AUT-03 | Sim |
| F-ANL-06 | Custo de mensagens | Ver custo de envio por período e por template, calculado por mensagem a partir da categoria e da cobrança informadas pela Meta no status (objeto `pricing`) e da tabela de preço vigente, conciliado com a pricing analytics da WABA. Estimativa antes de enviar | Dono, Operação | P0 lançamento | NFR-12 | Sim |
| F-ANL-08 | Gestão Financeira (simulador) | Simular receita e lucro com parâmetros digitados, como na v0. Fora do escopo (DEC-54, 10/11/2026, [ADR 0025](../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)): a gestão financeira é só [F-FIN-06](#pagamentos-e-financeiro-fin), com dado real | Dono | Fora (DEC-54) | SYS-ANL-03 | Sim |
| F-ANL-07 | Alertas de indicador | Definir meta (ex.: taxa de confirmação) e receber alerta quando o número sair da meta. Botão de teste | Dono | P0 lançamento (DEC-46) | SYS-AUT-05 | Sim |

## Configuração da clínica (CFG)

Tudo o que o agente e as automações usam. Rascunho, publicação e versão valem para o conjunto ([F-CFG-10](#configuração-da-clínica-cfg)). Modelo em [Configurações](../03-arquitetura/configuracoes.md). Resolve PB-6. No onboarding assistido, a operação edita e publica em nome da clínica, com acesso escopado e auditado ([F-OPS-04](#administração-da-plataforma-ops)).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CFG-01 | Dados da clínica | Definir nome exibido, cidade, fuso e horário de funcionamento por dia (com cópia entre dias) | Dono, Operação | P0 técnico | SYS-CFG-01 | Sim |
| F-CFG-02 | Serviços | Cadastrar serviços com descrição, preço informativo, duração, intervalos, modalidade (presencial, online) e se o agente pode agendá-los | Dono, Operação | P0 técnico | SYS-CFG-01 | Sim |
| F-CFG-03 | Profissionais | Cadastrar profissionais com especialidade, serviços, unidade e agenda conectada. Desativar sem perder agendamentos futuros | Dono, Operação | P0 técnico | SYS-CFG-02 | Sim |
| F-CFG-04 | Disponibilidade | Definir grade semanal por profissional, a janela em que o agente pode agendar e os horários de atendimento online. Férias e bloqueios são eventos na agenda Google, sem tela no console (DEC-18, 10/11/2026) | Dono, Operação | P0 técnico | SYS-SCH-01 | Sim |
| F-CFG-05 | Persona | Definir nome, tom, idioma, saudação, estilo das mensagens e como o agente responde se perguntarem se é IA. Piso global `when_asked`, modo restrict: a clínica só aperta (DEC-15, 10/11/2026, decisão do Dono sujeita a aval jurídico). Ver prévia | Dono, Operação | P0 técnico | PRD 7.2 | Sim |
| F-CFG-06 | Conhecimento aprovado | Escrever FAQs e instruções que o agente pode usar como fato | Dono, Operação | P0 técnico | SYS-CFG-04, SYS-AI-02 | Sim |
| F-CFG-07 | Regras de ação | Definir o que o agente faz sozinho (agendar ou só qualificar), o que coleta (limitado à coleta mínima), quantos horários oferece e quando transfere | Dono, Operação | P0 técnico | SYS-CFG-04, SYS-AI-04, PRD 7.2 | Sim |
| F-CFG-08 | Conteúdo com vigência | Cadastrar condição ou texto de campanha com início e fim. Expira sozinho | Dono, Operação | P0 técnico | SYS-CFG-04 | Sim |
| F-CFG-09 | Regras do conselho | Escolher o pacote de regras do conselho profissional da clínica: CFM, CFO ou CFBM, os três no P0 técnico (DEC-14, 10/11/2026). Vale para o agente e para os textos de marketing. Revisão jurídica dos três antes do piloto e quem aprova material publicitário: JUR-07 | Dono, Operação | P0 técnico | PRD 9.1, 10.2 | Sim |
| F-CFG-10 | Publicar e versionar | Editar em rascunho, testar no sandbox, publicar, ver versões e voltar a uma anterior. Cada resposta registra a versão usada. Substitui a geração de prompt da v0 | Dono, Operação | P0 técnico | SYS-CFG-04 | Sim |
| F-CFG-11 | Conexões | Ver e gerenciar WhatsApp, Google Calendar e Meta: estado, conta, reconexão, desconexão. Credenciais cifradas. Conexão quebrada gera alerta | Dono, Operação | P0 técnico | SYS-CFG-02, SYS-MKT-04, PRD 10.1 | Sim |
| F-CFG-12 | Templates | Criar template, enviar para análise da Meta, acompanhar status sincronizado sozinho e indicar a finalidade de cada um (handoff, follow-up, lembrete, aniversário) | Dono | P0 técnico | SYS-CH-04 | Sim |
| F-CFG-13 | Várias unidades | Gerir várias unidades como produto: configuração e relatórios por unidade | Dono | P2 | PRD 1.2 | Novo |
| F-CFG-14 | Voz do agente | Escolher uma voz pronta da plataforma ou um clone pronto da equipe, ouvir a prévia, ajustar a velocidade e definir quando o agente responde por voz. Com ligações, editar a saudação e a duração máxima | Dono, Equipe, Operação | P0 lançamento (proposta, DEC-55; ligações no P1) | SYS-VOZ-01, SYS-VOZ-04 | Novo |
| F-CFG-15 | Clone de voz da equipe | Uma pessoa da equipe, maior de 18 anos, com o próprio login, aceita o termo, grava a frase de consentimento e as amostras e cria o clone da própria voz. Ela ou o dono revogam a qualquer momento; a voz pronta volta na hora | Dono, Equipe | P1 (proposta, DEC-55) | SYS-VOZ-05 | Novo |

## Equipe e acesso (EQP)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-EQP-01 | Entrar | Entrar com e-mail e senha, recuperar senha. MFA obrigatório para dono e operação, nova verificação (step-up) em ações sensíveis, opcional para equipe e leitura ([MFA](../03-arquitetura/seguranca-e-lgpd.md#mfa)) | Dono, Equipe, Leitura, Operação | P0 técnico (mecanismo no M0, EP-04) | SYS-ID-02, PRD 10.1 | Sim |
| F-EQP-02 | Meu perfil | Editar nome e telefone, trocar senha | Dono, Equipe, Leitura | P0 técnico | — | Sim |
| F-EQP-03 | Convites | Convidar por e-mail, reenviar, revogar e remover membros, dentro do limite do plano | Dono | P0 técnico | SYS-ID-01, SYS-ID-02 | Sim |
| F-EQP-04 | Papéis | Atribuir dono, equipe ou leitura. Permissões aplicadas na API | Dono | P0 técnico (mecanismo no M0, EP-04) | SYS-ID-02 | Sim |

## Conta e cobrança (COB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-COB-01 | Estado da conta | Ver o estado da conta e o que fazer para regularizar. A API aplica o bloqueio; a interface explica o motivo. Sem trial: o Simulador fica liberado em `onboarding` sem ser trial, e a conta vai a `active` depois de WhatsApp conectado e pagamento; não há estado `trialing` (DEC-07, 10/11/2026). Conta inativa vê só `/settings/billing`, `/account` e sair (DEC-32, 10/11/2026). Estados no [Modelo de dados](../03-arquitetura/modelo-de-dados.md). Retenção dos dados conforme [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Dono | P0 técnico | PRD 2 (Billing) | Sim |
| F-COB-02 | Plano e assinatura | Ver planos, assinar, trocar de plano, ver faturas e notas fiscais da assinatura (VER-57) e atualizar pagamento. Planos na v0: Start R$ 449, Pro R$ 647, Clínica R$ 997, Enterprise sob consulta; valores e nomes do produto novo em DEC-19. Checkout no M4 (DEC-46), pelo Asaas ([ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md), DEC-47) | Dono | P0 lançamento (DEC-46) | PRD 2 (Billing) | Sim |
| F-COB-03 | Direitos por plano | Módulos, assentos e franquias liberados pelo plano, checados no backend | Sistema | P0 lançamento (DEC-46) | PRD 1.2, PRD 2 | Sim |
| F-COB-04 | Medição de uso | Ver consumo de conversas e mensagens contra a franquia. Acima de `quota.conversations_month`, o excedente é cobrado por conversa (DEC-33, 10/11/2026); o que é "conversa não faturada" é DEC-36. Créditos pré-pagos com recarga no lugar do excedente: DEC-48 (aberto) | Dono, Operação | P0 lançamento | PRD 1.2, NFR-12 | Novo |
| F-COB-05 | Cupom | Aplicar cupom no checkout | Dono | P0 lançamento | — | Sim |
| F-COB-06 | Indicação | Ter código próprio, compartilhar, acompanhar indicações e recompensas | Dono | P0 lançamento | — | Sim |

## Pagamentos e financeiro (FIN)

O paciente paga a clínica pelo chat e a clínica acompanha o dinheiro. Resolve PB-3 (o sinal reduz a falta). Decisão em [ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md) (DEC-45, DEC-47, 10/11/2026). Não confundir com [Conta e cobrança](#conta-e-cobrança-cob), que é a clínica pagando a plataforma.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-FIN-01 | Conta de recebimento | Ativar o recebimento: a plataforma cria a subconta Asaas da clínica a partir dos dados cadastrais. Ver o estado da aprovação e o que falta | Dono, Operação | P1 | SYS-PAY-01 | Novo |
| F-FIN-02 | Cobrança por serviço | Definir por serviço: sem cobrança, sinal obrigatório (valor e prazo para pagar) ou cobrança que não bloqueia a agenda. Vale só depois de publicado | Dono, Operação | P1 | SYS-PAY-02 | Novo |
| F-FIN-03 | Link de pagamento pelo chat | O agente envia o link de pagamento na conversa, com o valor da configuração publicada. A equipe também envia pela conversa. Pix, boleto ou cartão na página do Asaas; a plataforma não guarda CPF nem cartão | Paciente, Sistema, Dono, Equipe | P1 | SYS-PAY-03 | Novo |
| F-FIN-04 | Reserva condicionada ao sinal | Com sinal obrigatório, o horário fica reservado pelo prazo e o paciente só ouve "confirmado" depois do pagamento. Sem pagar, a reserva expira, o horário é liberado e o paciente é avisado. Pagamento que chega depois da expiração vira item da fila de trabalho | Paciente, Sistema | P1 | SYS-PAY-04 | Novo |
| F-FIN-05 | Cobranças | Ver cobranças por contato e agendamento com estado (pendente, paga, expirada, estornada); paga por confirmação manual (fora do link) aparece marcada e não entra nos números de F-FIN-06 ([ADR 0025](../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)). Também reenviar o link, cancelar e estornar | Dono, Equipe | P1 | SYS-PAY-05 | Novo |
| F-FIN-06 | Gestão financeira | Ver recebido, a receber, estornos e saldo da subconta, por período, serviço e profissional. Só o que passa pela plataforma: pagamento fora do link, mesmo confirmado à mão, fica fora dos números. A tela diz isso e convida a configurar a cobrança por serviço (F-FIN-02), com atalho. Sem contas a pagar, fluxo de caixa, comissão nem lançamento manual ([ADR 0025](../adr/0025-gestao-financeira-so-com-o-que-passa-pela-plataforma.md)). Liberada por plano (`module.financial`; em que plano: DEC-50) | Dono | P1 | SYS-PAY-06 | Novo |
| F-FIN-07 | Validação de pagamento | O sistema valida cada pagamento contra o Asaas (evento do provider mais reconsulta da cobrança) e só então muda o estado da cobrança e da reserva. O agente de conversa não valida nada: quando o paciente diz que pagou ou manda comprovante, ele só lê esse estado e responde. Comprovante não confirma pagamento. Pagamento feito fora do link vira item da fila de trabalho; a equipe confere e registra a confirmação manual, auditada | Sistema, Dono, Equipe | P1 | SYS-PAY-07 | Novo |
| F-FIN-08 | Nota fiscal ao paciente | Emitir NFS-e da cobrança paga pela subconta da clínica: desligada, manual ou automática ao confirmar o pagamento. Quem emite é o sistema (no pagamento validado) ou a equipe pelo console; o agente de conversa não emite nota nem tem tool para isso. Ver estado, baixar, reenviar ao paciente e cancelar. A clínica é a emitente e cadastra os dados fiscais. Depende de VER-57 e JUR-23 | Dono, Equipe, Sistema | P1 | SYS-PAY-08 | Novo |

## Documentos e prontuário (DOC)

A clínica escreve modelos de documento, o sistema gera o PDF e envia ao paciente pelo chat, e o agente responde dúvidas com o que já foi enviado. Resolve PB-9. Decisão em [ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md) (DEC-52, DEC-38, 10/11/2026). No M4 o documento só preenche variáveis; no P1 entra a evolução clínica e o rascunho redigido por IA, sempre aprovado por quem atendeu. Anamnese estruturada segue fora.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-DOC-01 | Modelos de documento | Escrever modelos (ex.: orientações de pós-procedimento) com variáveis de uma lista fechada (nome do paciente, serviço, data, profissional, clínica) e ligar um modelo a cada serviço, com o atraso de envio. Vale depois de publicado; editar não muda documento já gerado | Dono | P0 lançamento (DEC-52) | SYS-DOC-01 | Novo |
| F-DOC-02 | Envio após o atendimento | Quando o agendamento vira "compareceu", o sistema gera o PDF do modelo do serviço e envia ao paciente pelo WhatsApp no atraso configurado. Com a janela fechada, vai por template com documento (VER-59). Envio bloqueado vira item na fila de trabalho | Paciente, Sistema | P0 lançamento (DEC-52; depende de JUR-25) | SYS-DOC-02 | Novo |
| F-DOC-03 | Documentos do paciente | Ver no contato e no agendamento os documentos gerados e o estado de cada um (agendado, enviado, bloqueado, cancelado), baixar o PDF e reenviar | Dono, Equipe | P0 lançamento (DEC-52) | SYS-DOC-03 | Novo |
| F-DOC-04 | Agente consulta documentos enviados | O agente responde dúvidas do paciente com base nos documentos já enviados a ele. Rascunho e prontuário não chegam ao agente. O que o documento não cobre, ou pede julgamento clínico, vira handoff | Paciente, Sistema | P0 lançamento (DEC-52) | SYS-DOC-04 | Novo |
| F-DOC-05 | Evolução clínica (prontuário) | Quem atendeu registra a evolução do atendimento na tela do agendamento, durante ou depois da consulta. Assinada não muda; correção por adendo. Leem os profissionais vinculados e o dono | Dono, Equipe (profissional vinculado) | P1 (DEC-38; depende de JUR-24) | SYS-DOC-05 | Novo |
| F-DOC-06 | Documento redigido por IA | Modelo do tipo "gerado": a IA redige o documento a partir do modelo e da evolução; quem atendeu revisa, edita e aprova. Sem aprovação, nada é enviado | Dono, Equipe (profissional vinculado), Sistema | P1 (DEC-52; depende de JUR-24) | SYS-DOC-06 | Novo |

## Onboarding (ONB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ONB-01 | Cadastro self-service | Criar a clínica e o primeiro dono, com código de indicação opcional | Dono | P0 lançamento | SYS-ID-01 | Sim |
| F-ONB-02 | Checklist de ativação | Ver o que falta para ligar o agente (serviços, profissionais, agenda conectada, WhatsApp, templates obrigatórios, persona, teste no sandbox). Sem agenda conectada, o agente não agenda sozinho. Fase (DEC-46): é o gate que impede ligar o agente do piloto sem agenda, WhatsApp e teste, usado pela operação no onboarding assistido | Dono, Operação | P0 técnico | SYS-CFG-02, PRD 17 | Sim |
| F-ONB-03 | Importar do site | Trazer dados públicos do site como rascunho, que só valem depois de aprovados. Fora do escopo (DEC-34, 10/11/2026) | Dono | Fora (DEC-34) | SYS-CFG-03 | Novo |
| F-ONB-04 | Conectar WhatsApp sozinho | Conectar o número pelo Embedded Signup. Modelo B (Tech Provider + Embedded Signup) para clínicas novas, pedido no M1; o piloto usa o modelo A, app por clínica (DEC-31, 10/11/2026, [ADR 0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)). Sem aprovação a tempo, conexão assistida ([F-OPS-02](#administração-da-plataforma-ops)) | Dono | P0 lançamento | SYS-CH-01, PRD 1.2 | Novo |

## Privacidade e compliance (PRV)

Regras que valem para todo envio e todo dado. Resolve PB-6. Detalhe em [Segurança e LGPD](../03-arquitetura/seguranca-e-lgpd.md).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-PRV-01 | Elegibilidade de envio | Todo envio (agente, equipe, automação) é checado no instante do envio: janela, template, opt-out, consentimento, estado do agendamento. Bloqueio vem com motivo legível | Sistema | P0 técnico | SYS-CH-04, SYS-AUT-02, PRD invariante 8 | Novo |
| F-PRV-02 | Opt-out | O paciente pede para parar e para de receber automações; a equipe também registra. Jobs futuros são cancelados. O contato mostra o estado | Paciente, Dono, Equipe | P0 técnico | SYS-CH-05 | Novo |
| F-PRV-03 | Consentimento por finalidade | Registrar e consultar base legal por finalidade (atendimento, relacionamento, marketing), com origem e data. Inclui o contato ativo (JUR-10) | Dono, Equipe, Sistema | P0 lançamento (mínimo no P0 técnico) | SYS-CH-04, PRD 10.2 | Parcial |
| F-PRV-04 | Auditoria | Consultar quem fez o quê em agenda, consentimento, configuração, papéis e acesso de suporte, com horário e motivo | Dono, Operação | P0 técnico (mecanismo no M0, EP-05) | NFR-07, SYS-ID-02 | Novo |
| F-PRV-05 | Pedidos do titular | Atender pedido de acesso, correção, exportação e exclusão de um contato, com registro | Dono, Operação | P0 técnico (mínimo pela operação) / P0 lançamento (fluxo no console) | PRD 10.2 | Novo |
| F-PRV-06 | Retenção | Dados apagados ou anonimizados por tipo e prazo, inclusive após o fim do contrato | Sistema | P0 técnico (mecanismo; expurgo só em relatório até os prazos, fixados antes do go-live da clínica piloto, ADR 0019) | PRD 10.2, [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) | Novo |
| F-PRV-07 | Termo de consentimento do procedimento | Contrato prévio clínica ↔ paciente: ao agendar serviço com termo, o paciente recebe pelo WhatsApp o link de assinatura eletrônica (Autentique, DEC-51, [ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md)); a equipe vê o estado no agendamento e o PDF assinado. Base legal, classe de dado (saúde) e retenção em JUR-22 | Dono, Equipe, Paciente | P0 lançamento (DEC-37, 10/11/2026; depende de JUR-22) | SYS-REL-04 | Novo |
| F-PRV-08 | Consentimento de voz e aviso de transcrição | Registrar o termo e a gravação de consentimento de quem cede a voz, com revogação e apagamento no provider. Avisar o paciente, no início da ligação, que fala com assistente virtual e que a ligação é transcrita | Dono, Equipe, Paciente, Sistema | P1 (proposta, DEC-55) | SYS-VOZ-05, SYS-VOZ-06 | Novo |
| F-PRV-09 | Consentimento de imagem e voz para avatar | Registrar o termo e a gravação de consentimento de quem cede rosto e voz, com revogação que bloqueia nova geração na hora, apaga o avatar no fornecedor e abre tarefa sobre o que já foi publicado | Dono, Equipe, Sistema | P3 (proposta, DEC-62) | SYS-CNT-05 | Novo |

## Administração da plataforma (OPS)

Área da operação, no mesmo app web. Acesso a conteúdo de conversa só escopado e auditado. Resolve PB-8.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-OPS-01 | Clínicas | Listar e criar clínicas, ver estado, plano e uso, marcar conta cortesia (fora das métricas de receita) | Operação | P0 técnico | PRD 1.1 | Sim |
| F-OPS-02 | Conexões assistidas | Conectar o WhatsApp e acompanhar a conexão de agenda de uma clínica, com credencial cifrada | Operação | P0 técnico | PRD 6.2, PRD 10.1 | Sim |
| F-OPS-03 | Usuários e onboarding | Ver usuários de uma clínica, reenviar convite, acompanhar o checklist de ativação | Operação | P0 técnico | PRD 1.1 | Sim |
| F-OPS-04 | Acesso de suporte | Pedir acesso a uma clínica com escopo e prazo. Sem conteúdo de saúde por padrão. Tudo vai para a auditoria | Operação, Dono | P0 técnico | PRD 10.1 | Sim |
| F-OPS-05 | Pagamentos | Ver recebimentos, inadimplência e simular preço | Operação | P0 lançamento | — | Sim |
| F-OPS-06 | Painel da plataforma | Ver clínicas ativas, receita, uso e custo agregados | Operação | P0 lançamento | NFR-12 | Sim |
| F-OPS-07 | Saúde operacional | Ver por clínica: agente silencioso, filas e DLQ (com replay), conexões quebradas, reconciliações abertas, templates presos. Alertas ligados ([Observabilidade](../04-infra/observabilidade.md)) | Operação | P0 técnico | NFR-08, NFR-11, PRD 12.2 | Sim |

## Base do console (BAS)

Capacidades que atravessam todas as áreas.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-BAS-01 | Console acessível | Usar o console em celular e desktop, por teclado, com estados acessíveis (WCAG 2.2 AA nas telas principais). A tradução automática do navegador não quebra a página | Dono, Equipe, Leitura | P0 técnico | NFR-13 | Sim |
| F-BAS-02 | Notificações da equipe | Receber notificação do navegador (mensagem do paciente, handoff, item novo na fila) e aviso por WhatsApp no contato de plantão quando houver handoff, por template aprovado ([F-CFG-12](#configuração-da-clínica-cfg)), que funciona fora da janela de 24h. Escolher quem recebe | Dono, Equipe | P0 técnico | SYS-AI-06 | Sim |
| F-BAS-03 | Sugestões para a plataforma | Enviar sugestão com texto e imagens e acompanhar o status. A operação faz a triagem | Dono, Equipe, Operação | P0 lançamento | — | Sim |

## Cobertura do PRD

Requisitos funcionais da seção 3 do PRD e onde estão.

| Requisito | Features |
|---|---|
| SYS-ID-01 | F-ONB-01, F-EQP-03 |
| SYS-ID-02 | F-EQP-01, F-EQP-04, F-PRV-04 |
| SYS-ID-03 | F-IAG-09, F-AUT-06 |
| SYS-CFG-01, SYS-CFG-02 | F-CFG-01 a F-CFG-04, F-CFG-11, F-ONB-02 |
| SYS-CFG-03 | F-ONB-03 (fora, DEC-34) |
| SYS-CFG-04 | F-CFG-06 a F-CFG-08, F-CFG-10, F-IAG-11 |
| SYS-CFG-05 | F-IAG-12, F-IAG-14 |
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
| SYS-MKT-01, SYS-MKT-02 | F-MKT-05, F-MKT-06 (P1, ver [Roadmap](../05-planejamento/roadmap.md#mudanças-em-relação-ao-prd)) |
| SYS-MKT-03 | F-CRM-07, F-ANL-05 |
| SYS-MKT-04 a SYS-MKT-10 | F-MKT-01 a F-MKT-10 |
| SYS-MKT-11, SYS-MKT-12 | F-MKT-13 |
| SYS-ID-04 | F-COB-01 |
| SYS-ID-05 | F-EQP-01 |
| SYS-CFG-06 | F-CFG-05 |
| SYS-CFG-07, SYS-CFG-08 | F-CFG-02, F-CFG-04 |
| SYS-CFG-09 | F-CFG-08 |
| SYS-CFG-10 | F-AGN-10 |
| SYS-CFG-11 | F-CFG-09 |
| SYS-CH-08, SYS-CH-09 | F-ATD-06, F-ATD-07, F-IAG-02 |
| SYS-CH-10 | F-CFG-12, F-ANL-06 |
| SYS-CH-11, SYS-CH-12 | F-IAG-03, F-IAG-08 |
| SYS-CH-13 | F-ATD-14 |
| SYS-CH-14 | F-ATD-09 |
| SYS-AI-09 | F-IAG-02 |
| SYS-AI-10 | F-IAG-04 |
| SYS-AI-11, SYS-AI-12 | F-IAG-06 |
| SYS-AI-13 | F-BAS-02 |
| SYS-AI-14 | F-ATD-12 |
| SYS-AI-15 | F-IAG-01 |
| SYS-SCH-10 | F-AGN-02 a F-AGN-04 |
| SYS-SCH-11 | F-AGN-05 |
| SYS-SCH-12 | F-ATD-16 |
| SYS-SCH-13 | F-IAG-05 |
| SYS-CRM-04 a SYS-CRM-07 | F-CRM-03 a F-CRM-05, F-ATD-15, F-AUT-04 |
| SYS-AUT-04 | F-AUT-03, F-PRV-03 |
| SYS-AUT-05 | F-ANL-07 |
| SYS-MKT-13 | F-MKT-11 |
| SYS-INB-01 a SYS-INB-06 | F-ATD-01 a F-ATD-04, F-ATD-10 |
| SYS-REL-01 a SYS-REL-04 | F-AUT-07 a F-AUT-09, F-PRV-07 |
| SYS-ANL-01 | F-ANL-03, F-ANL-04 |
| SYS-ANL-02 | F-ANL-05 |
| SYS-ANL-03 | F-ANL-08 (fora, DEC-54) |
| SYS-OPS-01 a SYS-OPS-03 | F-OPS-01 a F-OPS-06 |
| SYS-DOC-01 a SYS-DOC-06 | F-DOC-01 a F-DOC-06 |
| SYS-PAY-01 a SYS-PAY-08 | F-FIN-01 a F-FIN-08 (um para um) |
| SYS-VOZ-01 a SYS-VOZ-10 | F-IAG-15 a F-IAG-17, F-CFG-14, F-CFG-15, F-ATD-17, F-PRV-08 |
| SYS-MKT-14 | F-MKT-14 |
| SYS-CNT-01 a SYS-CNT-09 | F-CNT-01 a F-CNT-09, F-PRV-09 |

Widget de chat web para o site da clínica (PRD 1.2 e 12.1): F-IAG-13, P2 sob demanda ([Escopo e fases](../00-visao/escopo-e-fases.md#p2-otimização-limitada-roadmap-m6--prd-m5), EP-64). Itens do backlog da v0 fora do PRD (tempo médio de resposta humana, alerta de lead quente e outros) estão em [Escopo e fases, backlog](../00-visao/escopo-e-fases.md#backlog-do-glow-hub) e entram aqui quando priorizados. O consumo de voz (caracteres de TTS e minutos de ligação) entra na medição de uso (F-COB-04) e no custo de mensagens (F-ANL-06), sem feature própria (proposta, DEC-58).

## Referência da v0

As capacidades da v0 estão em [Funcionalidades atuais](../01-estado-atual/funcionalidades-atuais.md). Servem de insumo para este catálogo, sem piso nem gate ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)). Capacidades da v0 sem feature aqui: desenho de agente no n8n e infraestrutura Supabase, sem capacidade própria para o usuário ([ADR 0018](../adr/0018-substituicao-do-n8n.md), [ADR 0001](../adr/0001-migracao-total-para-gcp.md)); WhatsApp por QR code, que contradiz "só API oficial" ([Visão, princípios](../00-visao/visao-da-plataforma.md#princípios-de-produto)). O simulador financeiro da v0 ficou fora ([F-ANL-08](#analytics-anl), DEC-54). A geração de prompt da v0 é coberta pela publicação ([F-CFG-10](#configuração-da-clínica-cfg)) e o painel D-1 pela fila de trabalho ([F-ATD-16](#atendimento-atd)). CPF, RG e endereço ficam fora do schema (JUR-05, [F-CRM-02](#contatos-e-crm-crm)). A v0 não tem resposta por voz do agente, clone de voz nem ligação.
