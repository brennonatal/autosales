# Agenda (AGN)

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

Agenda da clínica, ligada ao Google Calendar. Resolve PB-2 e PB-3.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-AGN-01 | Ver agenda | Ver dia, semana e mês, filtrar por profissional e unidade, ir para hoje. Atualiza em tempo real | Dono, Equipe, Leitura | P0 técnico | — | Sim |
| F-AGN-02 | Agendar manualmente | Escolher serviço, profissional e horário verificado; buscar ou cadastrar o contato na hora. A reserva passa pelas mesmas regras do agente | Dono, Equipe | P0 técnico | SYS-SCH-01 a SYS-SCH-04, SYS-SCH-10 | Sim |
| F-AGN-03 | Remarcar e cancelar | Remarcar sem perder o horário antigo se o novo falhar. Cancelar com motivo. Não existe exclusão: cancelamento fica auditado | Dono, Equipe | P0 técnico | SYS-SCH-05, SYS-SCH-06, SYS-SCH-10 | Sim |
| F-AGN-04 | Editar agendamento | Editar observações e campos sem efeito na agenda. Mudar profissional, duração ou unidade passa pelo fluxo de remarcação ([F-AGN-03](#agenda-agn)), com nova verificação de disponibilidade | Dono, Equipe | P0 técnico | SYS-SCH-02, SYS-SCH-05, SYS-SCH-10, PRD 4.5 | Sim |
| F-AGN-05 | Confirmação de presença | Registrar que o paciente confirmou que vem, separado do estado da reserva. No P0 técnico quem registra é a equipe; o registro a partir da resposta do paciente entra no P0 lançamento, junto do lembrete de consulta ([F-AUT-03](crm-e-automacoes.md#automações-e-relacionamento-aut)), pelo botão "Confirmo presença" do lembrete (DEC-76, decidido em 25/11/2026) | Dono, Equipe, Sistema | P0 técnico | SYS-SCH-11 | Sim |
| F-AGN-06 | Comparecimento | Marcar compareceu ou faltou e corrigir a marcação, com motivo, até 7 dias depois do horário (DEC-77, decidido em 25/11/2026). Só fonte confiável gera comparecimento; confirmação por mensagem não gera | Dono, Equipe | P0 técnico | SYS-SCH-08 | Sim |
| F-AGN-07 | Detalhe do agendamento | Ver contato, histórico de consultas, primeiro contato e resumo da conversa que originou o agendamento | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03 | Sim |
| F-AGN-08 | Google Calendar | Conectar a agenda de cada profissional. Eventos criados, alterados e cancelados no Google, com link de vídeo para avaliação online. Ocupação externa respeitada na disponibilidade: evento de dia inteiro ou bloqueio conta como ocupado, lido por `events.list` filtrado (DEC-18, VAL-21, 10/11/2026; [ADR 0014](../../adr/0014-calendar-provider-google.md)) | Dono, Sistema | P0 técnico | SYS-SCH-01, SYS-SCH-02, SYS-SCH-07 | Sim |
| F-AGN-09 | Reconciliação | Mudanças feitas direto no Google entram na plataforma. Divergência ou timeout ambíguo vira pendência na fila de trabalho, com ação sugerida | Sistema, Dono, Equipe | P0 técnico | SYS-SCH-03, SYS-SCH-07, SYS-SCH-09 | Novo |
| F-AGN-10 | Unidades | Atender em mais de um endereço: profissional e agendamento ligados a uma unidade, usada pelo agente ao oferecer horário | Dono, Equipe, Sistema | P0 lançamento (DEC-46); P0 técnico se a clínica piloto tiver mais de uma unidade (VER-55) | SYS-CFG-10, PRD 2 (locais) | Sim |
| F-AGN-11 | Outros provedores de agenda | Usar ERP ou sistema clínico como fonte de agenda no lugar do Google | Dono | P2 (sob demanda) | PRD 1.2 | Novo |
