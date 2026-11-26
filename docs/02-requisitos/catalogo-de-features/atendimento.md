# Atendimento (ATD)

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

Onde a equipe acompanha e assume conversas. Resolve PB-1 e PB-3.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ATD-01 | Caixa de entrada | Ver todas as conversas da clínica, buscar por nome ou telefone (busca por texto de mensagem fora do P0, DEC-40, 10/11/2026), filtrar por estado, responsável, etiqueta, não lidas e "precisa de humano". Abrir o histórico com separação por dia | Dono, Equipe, Leitura | P0 técnico | SYS-INB-01, PRD 6.2 | Sim |
| F-ATD-02 | Não lidas por pessoa | Cada usuário vê o que ainda não leu. Marca uma conversa ou todas como lidas | Dono, Equipe | P0 técnico | SYS-INB-02 | Sim |
| F-ATD-03 | Tempo real | Lista e conversa aberta atualizam sozinhas quando chega mensagem, muda status ou alguém assume | Dono, Equipe, Leitura | P0 técnico | SYS-INB-03 | Sim |
| F-ATD-04 | Assumir e devolver | Assumir a conversa (o agente para de responder nela) e devolver ao agente. Ver quem assumiu, quando, por quê e o contexto deixado pelo agente. O histórico de handoffs é preservado | Dono, Equipe | P0 técnico | SYS-AI-06, SYS-CH-05, SYS-INB-04, SYS-INB-05 | Sim |
| F-ATD-05 | Responder dentro da janela | Escrever texto livre enquanto a janela de 24h está aberta. Ver quanto tempo falta. Fora da janela, a interface oferece só templates | Dono, Equipe | P0 técnico | SYS-CH-04 | Sim |
| F-ATD-06 | Enviar mídia | Gravar e enviar áudio como mensagem de voz, enviar imagem e documento com legenda. Tipo e tamanho validados antes do envio, com erro claro | Dono, Equipe | P0 técnico | SYS-CH-09 | Sim |
| F-ATD-07 | Ver mídia recebida | Ouvir, ver e baixar áudio, imagem, vídeo e documento do paciente. Ver a transcrição ou descrição usada pelo agente | Dono, Equipe, Leitura | P0 técnico | SYS-CH-08, PRD 5.1 | Sim |
| F-ATD-08 | Enviar template | Escolher um template aprovado, preencher variáveis, ver a prévia e enviar | Dono, Equipe | P0 técnico | SYS-CH-04 | Sim |
| F-ATD-09 | Iniciar conversa | Começar conversa com número novo, com contato existente ou a partir de uma oportunidade, por template. Exige registrar a base legal do contato ativo (JUR-10). Se a conversa já existe, abre a existente | Dono, Equipe | P0 técnico (JUR-10) | SYS-CH-04, SYS-CH-14 | Sim |
| F-ATD-10 | Etiquetas | Aplicar e remover etiquetas livres da clínica e filtrar por elas. Etiqueta livre é separada da classificação de desfecho feita pelo agente | Dono, Equipe | P0 técnico | SYS-INB-06 | Sim |
| F-ATD-11 | Status de entrega | Ver por mensagem se foi enviada, entregue, lida ou falhou, com o motivo da falha. O status nunca regride | Dono, Equipe, Leitura | P0 técnico | SYS-CH-07 | Sim |
| F-ATD-12 | Sugestão de resposta | Pedir à IA um rascunho de resposta com base na conversa e na configuração publicada. Nada é enviado sem a pessoa | Dono, Equipe | P0 lançamento (DEC-46) | SYS-AI-14 | Sim |
| F-ATD-13 | Painel do contato na conversa | Ao lado da conversa: dados do contato, oportunidade, consultas e ações rápidas (agendar, remarcar, mudar etapa, etiquetar) sem sair da conversa. No P0 técnico: dados do contato, próximos agendamentos e atalho Agendar. Remarcar, mudar etapa, etiquetar e opt-out no painel: P0 lançamento ([UX](../../03-arquitetura/ux-e-interface.md)). Motivo da divisão (DEC-46): a equipe assume conversas no piloto e precisa ver quem é o contato e agendar sem sair da conversa; o restante tem caminho em outras telas | Dono, Equipe | P0 técnico (contato, agendamentos, atalho Agendar); P0 lançamento (restante) | SYS-CRM-03 | Sim |
| F-ATD-14 | Lido e "digitando" | O paciente vê a mensagem como lida e o indicador de digitação enquanto o agente ou a equipe prepara a resposta | Sistema | P0 técnico | SYS-CH-13 | Sim |
| F-ATD-15 | Prioridade do lead | Ver e ordenar conversas pela chance de conversão do lead, calculada no servidor com regra documentada | Dono, Equipe | P0 lançamento | SYS-CRM-06 | Sim |
| F-ATD-16 | Fila de trabalho | Uma lista única do que precisa de ação humana: confirmações do dia seguinte (com link de vídeo e atalho para a conversa), handoffs abertos, agendamentos em reconciliação, conversas sem resposta. Marcar como feito e registrar o resultado. Substitui o painel D-1 da v0 | Dono, Equipe | P0 técnico | SYS-SCH-07, SYS-SCH-09, SYS-SCH-12, SYS-AI-06 | Sim |
| F-ATD-17 | Voz e ligações na conversa | Ver na conversa as notas de voz do agente, com o texto falado, e as ligações atendidas pelo agente, com duração, resumo, transcrito e motivo do handoff. Ver no topo quando as ligações estão pausadas | Dono, Equipe, Leitura | P0 lançamento para notas; P1 para ligações (proposta, DEC-55) | SYS-VOZ-02, SYS-VOZ-08 | Novo |
