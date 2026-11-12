# Inventário de telas

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

Dados e ações principais. A coluna Features liga ao [catálogo](../../02-requisitos/catalogo-de-features.md).

## Operar

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Hoje | Saber o que fazer agora | Fila de trabalho por tipo (handoff aberto, agendamento em conferência, confirmação de amanhã, conversa sem resposta, conexão quebrada); agenda de hoje por estado da reserva e por confirmação de presença; estado do agente e das conexões; checklist se a ativação não terminou. Ordem da fila: urgência do tipo (conexão quebrada, handoff aberto e conferência de agenda primeiro), depois idade, mais antigo no alto. Item vencido leva selo "Atrasado há N h" ou "há N d": tom warning, danger acima de 24h (ACE-07) | Abrir item, abrir a conversa, ligar (`tel:` do contato, no celular), marcar feito com resultado, abrir o link de vídeo | F-ANL-01, F-ATD-16, F-ONB-02, F-AGN-09 |
| Conversas: lista | Achar a conversa certa | Nome, prévia, hora, não lida por usuário, estado (agente, aguardando equipe, com Fulana, pausada, opt-out, possível robô), etapa e estado da oportunidade, etiquetas, prioridade | Buscar, filtrar por atenção (precisa de humano, não lidas, minhas), por desfecho (estado da oportunidade ou etapa) e por etiqueta ou responsável; ordenar por prioridade, marcar como lida (uma ou todas), iniciar conversa | F-ATD-01, F-ATD-02, F-ATD-03, F-ATD-10, F-ATD-15 |
| Conversa | Atender | Mensagens com separador de dia e autor (paciente, agente com marca de IA, pessoa da equipe); status de entrega com motivo da falha; mídia com transcrição ou descrição; cartão de handoff com motivo e resumo; tempo restante da janela de 24h; nota de voz do agente com texto falado; cartão de ligação com duração, resumo, transcrito e motivo do handoff (proposta) | Assumir, devolver ao agente com nota, pausar o agente nesta conversa, responder, gravar áudio, anexar, enviar template, pedir sugestão de resposta, etiquetar | F-ATD-04 a F-ATD-08, F-ATD-10 a F-ATD-12, F-IAG-07, F-IAG-12 |
| Painel do contato (na conversa) | Agir sem sair da conversa | P0 técnico: contato, próximos agendamentos e seus estados. P0 lançamento: oportunidade e etapa, origem, consentimento e opt-out | P0 técnico: atalho Agendar (abre Agendar com o contato preenchido). P0 lançamento: remarcar, mudar etapa, etiquetar e registrar opt-out no painel (F-ATD-13 no [catálogo](../../02-requisitos/catalogo-de-features.md)) | F-ATD-13, F-CRM-07, F-PRV-02 |
| Iniciar conversa | Contato ativo | Número ou contato, templates aprovados, variáveis, prévia, base legal | Escolher template, preencher, registrar base legal, enviar; se a conversa existe, abre a existente | F-ATD-09, F-ATD-08, F-PRV-03 |
| Agenda | Ver e organizar o tempo | Grade dia/semana/mês ou lista; estado de cada agendamento (U3); confirmação de presença; filtro por profissional e unidade; bloqueios externos do Google como "Ocupado" sem detalhe | Ir para hoje, trocar visão, agendar, abrir agendamento | F-AGN-01, F-AGN-10 |
| Agendar | Reservar com verificação | Serviço, profissional, unidade, horários verificados com hora da consulta, contato (busca ou cadastro rápido) | Escolher horário, reservar; acompanhar "Verificando na agenda" até confirmar | F-AGN-02, F-AGN-08 |
| Agendamento | Cuidar de uma reserva | Contato, serviço, profissional, horário no fuso do agendamento, estado e "verificado às HH:MM", confirmação de presença, link de vídeo, histórico de consultas, resumo da conversa de origem, linha do tempo de estados | Remarcar, cancelar com motivo, editar observações, registrar confirmação de presença, compareceu/faltou, conferir de novo no calendário (em conferência). P0 lançamento: documentos do agendamento com estado, baixar e reenviar. P1: escrever e assinar a evolução, adendo, revisar e aprovar o rascunho redigido por IA (só profissional vinculado e dono) | F-AGN-03 a F-AGN-07, F-AGN-09, F-DOC-03, F-DOC-05, F-DOC-06 |
| Funil | Ver oportunidades por etapa | Colunas do funil escolhido, cartões com contato, serviço, valor estimado, origem, tempo na etapa | Mover entre etapas por arraste ou menu; etapas ligadas à agenda abrem a ação na agenda; no menu do cartão, abrir conversa ou "Iniciar conversa (template)" | F-CRM-04, F-ATD-09 |
| Oportunidade | Detalhe comercial | Serviço, valor estimado, objeção, data prevista, notas, origem, linha do tempo de etapas com ator, hora e causa | Editar campos, mover etapa, abrir conversa. Sem conversa ou com a janela fechada: "Iniciar conversa (template)", que abre `/inbox/new` com contato e oportunidade preenchidos (3.3.7) e exige a base legal (D3) | F-CRM-05, F-CRM-06, F-CRM-07, F-ATD-09 |
| Contatos | Base de pessoas | Lista com busca; segmentos salvos: aniversariantes, para reativar, com opt-out | Criar, abrir, iniciar conversa, enviar parabéns por template | F-CRM-01, F-AUT-07, F-AUT-08 |
| Contato | Tudo sobre uma pessoa | Dados mínimos, conversas, agendamentos, oportunidades, linha do tempo, consentimento por finalidade, opt-out | Editar, registrar consentimento ou opt-out, iniciar pedido do titular (exportar, corrigir, excluir). P0 lançamento: documentos enviados, baixar e reenviar | F-CRM-01, F-CRM-02, F-PRV-02, F-PRV-03, F-PRV-05, F-DOC-03 |

## Gerir

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Resultados (abas) | Decidir com números | Funil do primeiro contato ao comparecimento; agendamentos por dia, dia da semana e profissional, e lista de agendamentos recentes; desempenho por atendente; origem e marcos por semana; custo de mensagens por período e template; NPS (DEC-23, desligada por padrão). Cada bloco com "Atualizado às". Abas por papel na [visibilidade](arquitetura-de-informacao.md#visibilidade-por-papel) | Escolher período, filtrar, ver tabela por trás de cada gráfico | F-ANL-02 a F-ANL-06, F-AUT-09 |
| Metas e alertas | Ser avisado quando um número sai do esperado | Metas, limites, destinatários, último disparo | Criar, editar, testar alerta | F-ANL-07 |
| Marketing: visão | Gasto contra resultado (P1) | Gasto, conversas, custo por aquisição, anúncios ativos, agendamentos e comparecimentos internos em medidas separadas; última sincronização | Filtrar período e campanha | F-MKT-02, F-MKT-09 |
| Briefing | Pedir campanha sem gastar | Objetivo, região, serviço elegível, teto, capacidade livre de agenda por serviço | Salvar briefing, pedir textos | F-MKT-05, F-MKT-10 |
| Campanha | Aprovar e acompanhar | Revisão atual dos textos e da verba, alertas de regra do conselho, estado no provedor, métricas | Editar, gerar variantes, aprovar a revisão (step-up), publicar, pausar | F-MKT-06, F-MKT-07, F-MKT-08 |
| Sugestões | Ver o que a IA propõe | Sugestões com evidência e risco, decisões anteriores | Aceitar, recusar com motivo | F-MKT-04, F-MKT-13 |
| Limites de verba | Controlar gasto | Custo alvo, custo de alerta, tetos mensal, diário e por campanha, variação máxima, nível de autonomia, região e serviços anunciáveis (seção `marketing`) | Editar no rascunho ("Entra na próxima publicação"); publicar segue o fluxo 4 com `BudgetGuard`, step-up e confirmação explícita de aumento de teto com valor anterior e novo. Kill switch de marketing vale na hora | F-MKT-03 |
| Plano da IA (P3, proposta) | Decidir o que produzir e anunciar | Plano do período: campanhas, criativos e posts propostos, cada um com justificativa, evidência (métricas da Meta, atribuição interna, capacidade livre) e custo estimado de geração; hora da última sincronização das métricas | Aceitar, editar ou recusar item; pedir novo plano | F-MKT-14 |
| Conteúdo (P3, proposta) | Ver o que vai sair e quando | Calendário e lista de itens com estado, destino, data e marca de IA | Criar post, mover, duplicar, filtrar | F-CNT-06 |
| Item de conteúdo (P3, proposta) | Produzir, aprovar e publicar | Texto, mídia, roteiro e etapas da geração com custo; alertas de regra do conselho; revisão atual; aceite da pessoa retratada; estado no provedor; alcance e engajamento | Gerar e refazer etapa, editar, aprovar a revisão, publicar ou agendar, apagar o post | F-CNT-03, F-CNT-04, F-CNT-07, F-CNT-09 |
| Biblioteca (P3, proposta) | Guardar a mídia própria | Arquivos enviados e gerados, quem aparece, direitos declarados; kit de marca | Enviar com declaração, arquivar, editar o kit no rascunho | F-CNT-01, F-CNT-02 |
| Avatar (P3, proposta) | Ceder e controlar a própria imagem | Estado do avatar, termo aceito, vídeos aguardando o aceite | Criar com termo e gravação, aceitar ou recusar vídeo, revogar | F-CNT-05, F-PRV-09 |
| Agente: visão | Saber o que está no ar | Versão publicada e data, rascunho com número de mudanças e idade, resultado das verificações, canary em curso (iniciado pela operação, só leitura para a clínica), estado por canal | Pausar ou retomar (clínica, canal), abrir Simulador, revisar e publicar | F-IAG-12, F-CFG-10 |
| Persona | Como o agente fala | Nome, tom, idioma, saudação, estilo e quebra de mensagens, resposta a "você é robô?" limitada pelo piso `when_asked` (DEC-15); prévia | Editar rascunho, ver prévia | F-CFG-05, F-IAG-04 |
| Conhecimento | O que o agente pode afirmar | FAQs e instruções aprovadas | Criar, editar, arquivar | F-CFG-06 |
| Regras de ação e handoff | O que o agente faz sozinho e quando passa para a equipe | Ações liberadas, campos coletados, número de horários oferecidos, tratamento de não-paciente. Bloco Handoff: gatilhos (reclamação, negociação de preço, tentativas sem progresso), assuntos que a clínica sempre atende, horário da equipe, mensagem ao paciente na transferência e fora do horário da equipe, volta automática ao agente | Editar rascunho | F-CFG-07, F-IAG-07 |
| Conteúdo com vigência | Condição temporária | Texto, início, fim, estado (agendado, ativo, expirado) | Criar, encerrar antes do fim | F-CFG-08 |
| Regras do conselho | Restrições de publicidade em saúde | Pacote escolhido e o que ele restringe | Escolher pacote | F-CFG-09 |
| Voz do agente (proposta) | Escolher como o agente soa | Vozes prontas e clones prontos com player, velocidade, modo de resposta (Nunca / Quando o paciente mandar áudio); no P1, saudação e duração da ligação e estado das ligações por número | Ouvir prévia (frase fixa, sem dado pessoal), editar rascunho, criar clone, revogar clone | F-CFG-14, F-CFG-15, F-IAG-15, F-IAG-16 |
| Automações | Mensagens que saem sozinhas | No topo, limites globais: horário de silêncio e teto de mensagens automáticas por contato por dia. Cada automação com estado, gatilho, passos, exclusões, próximos envios | Ligar, desligar, editar passos e limites no rascunho, simular destinatários e textos; pausa operacional vale na hora | F-AUT-01 a F-AUT-07, F-AUT-09, F-PRV-01 |
| Simulador | Testar antes de publicar | Chat com o agente usando rascunho ou publicada; ferramentas que ele chamaria e resultados simulados | Trocar versão, reiniciar conversa, salvar conversa como caso de teste (ACE-07) | F-IAG-09 |
| Revisar e publicar | Publicar com segurança | Diff por seção contra a publicada, verificações automáticas, conversas de Simulador feitas sobre este rascunho ou candidato, gates que se aplicam ao diff ([gates por seção](../configuracoes/ciclo-de-vida.md)) | Publicar com nota (step-up quando o gate da seção pede), descartar rascunho. Publicar fica desabilitado, com o motivo, se uma verificação falhou ou se o gate "Teste no Simulador obrigatório" se aplica (primeira publicação, ou mudança em persona ou policy) e não há conversa de Simulador sobre este rascunho ou candidato | F-CFG-10 |
| Versões | Histórico e volta | Lista de versões com autor, nota, data; diff | Voltar para uma versão (republica) | F-CFG-10 |
| Rastro de decisões | Por que o agente fez isso | Por resposta: versão da configuração, ferramentas usadas, resultado; sem PII nos traces | Abrir a conversa | F-IAG-11 |

## Configurações e conta

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Dados da clínica | Identidade | Nome exibido, cidade, fuso padrão, site | Editar | F-CFG-01 |
| Serviços | Catálogo | Descrição, preço informativo, duração, intervalos, modalidade, se o agente agenda, antecedência e horizonte próprios do serviço | Criar e arquivar (vale na hora no cadastro; o agente só oferece o serviço depois da publicação, e a tela diz isso no serviço novo). Editar campos no rascunho | F-CFG-02 |
| Modelos de documento | O que o paciente recebe depois do atendimento | Modelos com título, texto e variáveis; serviços que usam cada um; no P1, modo gerado e instruções para a IA | Criar, editar com prévia do PDF, arquivar ("Entra na próxima publicação") | F-DOC-01, F-DOC-06 |
| Profissionais | Quem atende | Especialidade, serviços, unidade, agenda conectada, ativo | Criar e desativar (cadastro, vale na hora; o agente só usa depois da publicação). Editar campos no rascunho. Conectar agenda | F-CFG-03, F-AGN-08 |
| Disponibilidade | Quando atende e regras de agendamento | Bloco "Grade": semanal por profissional, janela de agendamento do agente, horários online. Bloco "Regras": antecedência mínima, horizonte, se o agente remarca e cancela, aviso mínimo para mudança, título do evento no calendário, link de vídeo, quando a confirmação de presença entra em Hoje. Bloco "Exceções": feriados e fechamentos da clínica ou de uma unidade (férias e bloqueios de profissional são eventos na agenda Google, DEC-18) | Grade e Regras: editar rascunho. Exceções: criar e remover, vale na hora | F-CFG-04 |
| Unidades | Onde atende e em que horário | Nome, endereço, fuso (herda o da clínica), horário de funcionamento por dia, instruções de chegada, profissionais. O horário da unidade é o teto de toda disponibilidade | Criar (cadastro), editar no rascunho, copiar horário entre dias | F-CFG-01, F-AGN-10, F-CFG-13 |
| Conexões | Integrações | WhatsApp, Google por profissional, Meta Ads, envio de conversões; estado, conta, último erro. Por número de WhatsApp: agente ligado, unidade padrão, confirmação de leitura e "digitando" | Conectar, reconectar, desconectar e ligar o envio de conversões, todas com step-up. Ajustes por número no rascunho | F-CFG-11, F-AGN-08, F-AGN-11, F-ATD-14, F-MKT-01, F-MKT-11, F-ONB-04 |
| Templates | Modelos aprovados pela Meta | Nome, categoria, finalidade, status sincronizado e hora da sincronização, motivo de recusa | Criar, enviar para análise, indicar finalidade | F-CFG-12 |
| Funis e etiquetas | Estrutura do CRM | Funis, etapas e estado canônico de cada etapa, funil de entrada; etiquetas e quais excluem automação | Criar, ordenar, mapear, escolher funil de entrada | F-CRM-03, F-ATD-10, F-AUT-05 |
| Equipe | Quem acessa | Membros, papel, convites pendentes, limite do plano | Convidar, reenviar, revogar, remover, mudar papel | F-EQP-03, F-EQP-04 |
| Notificações | Ser avisado | Regras da clínica (`notifications.rules`): evento × canal (navegador, WhatsApp por template, e-mail) × destinatários (papéis ou usuários). Ex.: handoff aberto, mensagem sem responsável, item novo na fila, conexão quebrada. Plantão por WhatsApp. Regra que ficou sem destinatário aparece marcada; enquanto isso, o aviso vai aos donos. Por usuário: permissão e som do navegador | Dono: editar regras e plantão (vale na hora). Cada usuário: ativar a notificação do navegador | F-BAS-02 |
| Plano | Conta e cobrança | Estado da conta e o que falta para ativar, plano, próxima cobrança, faturas | Assinar, trocar plano, cupom, atualizar pagamento (página hospedada do Asaas, ADR 0022) | F-COB-01, F-COB-02, F-COB-03, F-COB-05 |
| Precificação (P1, proposta) | Saber se cada procedimento dá margem e quanto cobrar | Por serviço da configuração publicada: preço atual e duração, custo direto (insumos, tempo do profissional, comissão fixa), percentuais (comissão, taxa de cartão, imposto), custo total ao preço atual, margem atual e preço sugerido para a margem alvo; padrões da clínica (taxa de cartão, imposto, margem alvo). Aviso fixo de que é estimativa a partir do que a clínica informou e não entra nos números de `/finance`. Serviço sem parâmetros ou com custo direto zero: "Sem custo informado". Sem margem alvo: pede para definir. Percentuais mais margem alvo a partir de 100%: sem preço sugerido, com o motivo. Preço "a partir de" leva a marca; faixa mostra custo total e margem nas duas pontas; sob consulta, gratuito ou sem valor ficam sem custo total nem margem atual. Fórmula e regras no ADR 0030 | Dono: editar os parâmetros do serviço e os padrões da clínica (vale na hora, auditado); "Editar preço" abre o serviço no rascunho ("Entra na próxima publicação"). O preço sugerido não muda o preço. Só o dono vê a tela | F-FIN-09 |
| DRE gerencial (P1, proposta) | Saber se o mês deu resultado, com custo fixo e marketing | Seletor de mês até o mês corrente, que leva a marca "parcial, até hoje". Linhas, cada uma com a procedência: receita da plataforma (validado no provider, com a hora da atualização), receita manual (digitado pela clínica), custo dos procedimentos (estimativa da precificação, com a hora da projeção de comparecimentos), despesas fixas por categoria (digitado pela clínica), marketing (número externo do Meta Ads, com a última sincronização, o alcance do número e o fuso da conta de anúncio) e resultado, em valor e em percentual da receita. Lista dos lançamentos do mês. Aviso fixo: visão gerencial, mistura caixa e competência, não é demonstração contábil nem fiscal e não entra nos números de `/finance`. Linha vazia, não zero: marketing sem conta Meta conectada ou sem `module.marketing` (convite para conectar em `/settings/connections`; resultado marcado "sem marketing"); custo em mês sem presença registrada (resultado marcado "sem custo dos procedimentos"). Avisos: comparecimentos de serviço sem custo informado ou fora da configuração atual somam 0, com a contagem e atalho para `/finance/pricing`; atendimento sem presença registrada não entra no custo; mês com comparecimento e sem receita manual ("a receita pode estar incompleta"); total das cobranças confirmadas à mão, não somado; sincronização atrasada mostra o último número com a marca; conta de anúncio em outra moeda mostra o valor e fica fora do resultado. Sem lançamentos: receita manual e despesas fixas em zero, com convite para lançar. Regras e exemplo no ADR 0031 | Dono: lançar receita por fora (mês, valor, descrição opcional) e despesa fixa (categoria, descrição opcional, mês inicial, mês final, valor); o mês final vem igual ao inicial e vazio repete sem data para acabar. Moeda da clínica. Editar ou arquivar vale para todos os meses do lançamento, com aviso antes; "Mudar valor a partir de um mês" encerra o lançamento e cria outro. Lançamento não é apagado. Vale na hora, auditado. A categoria de pessoal avisa que quem atende já está no custo dos procedimentos. Só o dono vê a tela | F-FIN-10 |
| Uso | Consumo contra franquia | Conversas e mensagens no ciclo | — | F-COB-04 |
| Indicações | Programa de indicação | Código, indicações, recompensas | Copiar e compartilhar código | F-COB-06 |
| Privacidade | Regras de dado | Finalidades usadas, bases aceitas para contato ativo (D3), palavras extras de opt-out e texto de confirmação, prazos de retenção com o teto da plataforma, campos opcionais do contato (DEC-10; deles dependem aniversários e F-AUT-07), pedidos do titular e seus estados | Editar no rascunho ("Entra na próxima publicação"; retenção só abaixo do teto). Abrir e acompanhar pedido | F-PRV-02, F-PRV-03, F-PRV-05, F-PRV-06, F-CRM-02 |
| Auditoria | Quem fez o quê | Eventos de agenda, consentimento, configuração, papéis e acesso de suporte | Filtrar por tipo, pessoa e período; exportar | F-PRV-04, F-OPS-04 |
| Meu perfil | Conta pessoal | Nome, telefone, segurança | Editar, trocar senha, gerenciar MFA | F-EQP-01, F-EQP-02 |
| Sugestões para a plataforma | Falar com o produto | Sugestões enviadas e status | Enviar texto e imagens | F-BAS-03 |

## Admin

| Tela | Propósito | Dados principais | Ações | Features |
|---|---|---|---|---|
| Painel | Saúde do negócio | Clínicas ativas, receita, uso e custo agregados | Filtrar período | F-OPS-06 |
| Clínicas | Carteira | Estado da conta, plano, cortesia, canal, agenda, alerta aberto | Criar clínica, marcar cortesia, abrir | F-OPS-01 |
| Clínica | Uma clínica, só metadados | Abas: visão, ativação, conexões, agente (release ativo, rascunho pendente e idade, pausas e kill switches, canary; sem conteúdo da configuração), membros, saúde, privacidade, auditoria | Conexão assistida (credencial em campo só de escrita), reenviar convite, reset de MFA, kill switch, canary (iniciar, promover com step-up, abortar), pedir concessão, entrar em modo suporte | F-OPS-01 a F-OPS-04, F-OPS-07, F-PRV-05 |
| Saúde operacional | Achar problema antes da clínica | Por clínica: agente silencioso, filas e DLQ, conexões quebradas, conferências de agenda abertas, templates presos | Replay de DLQ, abrir clínica | F-OPS-07, F-AGN-09 |
| Acessos de suporte | Concessões | Clínica, escopo, motivo, aprovador, expiração | Pedir, aprovar, revogar | F-OPS-04 |
| Pagamentos | Receita | Recebimentos, inadimplência | Simular preço | F-OPS-05 |
| Evals | Gate do agente | Datasets por clínica, execuções, falhas por suíte, detalhe de trace com acesso escopado | Rodar suíte, bloquear ou liberar publicação | F-IAG-10, F-IAG-11 |
| Sugestões | Triagem | Sugestões das clínicas | Mudar status, responder | F-BAS-03 |

Features sem tela própria, visíveis só pelos efeitos acima: F-IAG-01 a F-IAG-03, F-IAG-05, F-IAG-06, F-IAG-08, F-CRM-06, F-PRV-01.

## Onde cada configuração é editada

Uma linha por seção de [Configurações](../configuracoes.md#catálogo-de-configurações). O selo é por bloco de tela, não por tela inteira, conforme a [classe do dado](../configuracoes/classes-de-dado-e-armazenamento.md#três-classes-de-dado):

- "Entra na próxima publicação": campo de configuração versionada. Grava no rascunho e só vale depois do fluxo 4.
- "Vale agora": registro (criar, arquivar) e controle operacional. Para registro que o agente usa, a tela avisa "O agente passa a usar depois da próxima publicação".

| Seção | Tela | Selo |
|---|---|---|
| `clinic` | Dados da clínica; `policy_pack` em Regras do conselho | Próxima publicação |
| `locations[]` | Unidades; unidade principal também em `/setup/clinic` | Próxima publicação. Criar unidade: vale agora |
| `professionals[]` | Profissionais; grade em Disponibilidade | Próxima publicação. Criar e desativar: vale agora |
| `services[]` | Serviços | Próxima publicação. Criar e arquivar: vale agora |
| `consent_terms[]` | Serviços (texto do termo) | Próxima publicação |
| `document_templates[]` | Modelos de documento | Próxima publicação |
| `scheduling` | Disponibilidade, blocos Grade e Regras | Próxima publicação |
| Exceções de agenda | Disponibilidade, bloco Exceções | Vale agora |
| `agent.persona` | Persona | Próxima publicação |
| `agent.policy` | Regras de ação e handoff (`model_profile` só pela operação) | Próxima publicação |
| `agent.voice` (proposta) | Voz do agente | Próxima publicação. Criar e revogar clone: vale agora |
| Ligações por número e kill switches `voice` e `calls` (proposta) | Conexões (por número); Agente: visão | Vale agora |
| `knowledge` | Conhecimento; avisos com vigência em Conteúdo com vigência | Próxima publicação |
| `handoff` | Regras de ação e handoff, bloco Handoff | Próxima publicação |
| `channels.template_bindings` | Templates (finalidade de cada template) | Próxima publicação. Criar template e enviar para análise: vale agora |
| `channels.read_receipts_and_typing`, `channels.overrides` | Conexões, ajustes por número | Próxima publicação |
| `automations` | Automações (limites globais no topo da lista) | Próxima publicação. Pausa: vale agora |
| `crm.intake_funnel_id` | Funis e etiquetas | Próxima publicação. Funis, etapas e etiquetas: vale agora |
| `privacy` | Privacidade | Próxima publicação |
| `notifications` | Notificações | Vale agora |
| `marketing` | Limites de verba; `conversions_api` em Conexões | Próxima publicação. Kill switch: vale agora |
| `payments` (P1) | Pagamentos (`/settings/payments`); a cobrança por serviço (`services[].payment`) entra na linha `services[]` | Próxima publicação. Conta de recebimento (`payment_accounts`, subconta Asaas): vale agora |
| Kill switch e pausa do agente | Agente: visão | Vale agora |
| Entitlements | Plano (leitura) | Definido pelo plano |
