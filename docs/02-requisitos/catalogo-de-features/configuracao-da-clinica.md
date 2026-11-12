# Configuração da clínica (CFG)

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

Tudo o que o agente e as automações usam. Rascunho, publicação e versão valem para o conjunto ([F-CFG-10](#configuração-da-clínica-cfg)). Modelo em [Configurações](../../03-arquitetura/configuracoes.md). Resolve PB-6. No onboarding assistido, a operação edita e publica em nome da clínica, com acesso escopado e auditado ([F-OPS-04](plataforma-e-console.md#administração-da-plataforma-ops)).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CFG-01 | Dados da clínica | Definir nome exibido, cidade, fuso e horário de funcionamento por dia (com cópia entre dias) | Dono, Operação | P0 técnico | SYS-CFG-01 | Sim |
| F-CFG-02 | Serviços | Cadastrar serviços com descrição, preço informativo, duração, intervalos, modalidade (presencial, online) e se o agente pode agendá-los | Dono, Operação | P0 técnico | SYS-CFG-01 | Sim |
| F-CFG-03 | Profissionais | Cadastrar profissionais com especialidade, serviços, unidade e agenda conectada. Desativar sem perder agendamentos futuros | Dono, Operação | P0 técnico | SYS-CFG-02 | Sim |
| F-CFG-04 | Disponibilidade | Definir grade semanal por profissional, a janela em que o agente pode agendar e os horários de atendimento online. Férias e bloqueios são eventos na agenda Google, sem tela no console (DEC-18, 10/11/2026). Feriados e fechamentos da clínica ou de uma unidade são exceções de agenda, criadas no console e valendo na hora | Dono, Operação | P0 técnico | SYS-SCH-01 | Sim |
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
