# Contatos, CRM e automações

Pessoas, oportunidades e funil, e as mensagens que a plataforma envia sozinha para levar o lead até a consulta.

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

## Contatos e CRM (CRM)

Pessoas, oportunidades e funil, atualizados por eventos. Resolve PB-4 e PB-5.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CRM-01 | Contatos | Listar, buscar, criar e editar contatos. Ver no detalhe conversas, agendamentos, oportunidades e linha do tempo | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-03, SYS-CH-03 | Sim |
| F-CRM-02 | Dados do contato | Guardar o mínimo necessário (nome de preferência, canal, interesse). Campo extra (ex.: data de nascimento, usada por [F-AUT-07](#automações-e-relacionamento-aut)) só por clínica, em `privacy.contact_optional_fields`, com base legal. Observações viram `notes` (classe SAÚDE). CPF, RG e endereço ficam fora do schema; só entram por ADR próprio com finalidade e campo cifrado (DEC-10, JUR-05, 10/11/2026; [ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md)) | Dono, Equipe | P0 técnico | PRD 10.2 | Sim |
| F-CRM-03 | Funis configuráveis | Criar funis com etapas próprias. Cada etapa mapeia para um estado canônico de oportunidade. A clínica nasce com um funil padrão e escolhe qual funil recebe os leads novos | Dono | P0 técnico | SYS-CRM-01, SYS-CRM-04 | Sim |
| F-CRM-04 | Quadro de oportunidades | Ver oportunidades por etapa, com atualização em tempo real, arrastar entre etapas, filtrar por responsável, origem e serviço. Etapas mapeadas para estados que vêm da agenda (`booked`, `attendance_confirmed`, `attended`, `no_show`, `cancelled`) não aceitam arraste manual: o arraste abre a ação na agenda ([F-AGN-02](agenda.md#agenda-agn), [F-AGN-06](agenda.md#agenda-agn)). A oportunidade não é fonte de verdade da agenda (PRD 4.2, invariante 7). Restrições do funil aceitas: estado canônico fixo com etapas de exibição configuráveis, uma oportunidade aberta por contato, `won` só após comparecimento (DEC-06, 10/11/2026) | Dono, Equipe, Leitura | P0 técnico | SYS-CRM-02, SYS-CRM-04 | Sim |
| F-CRM-05 | Ficha da oportunidade | Registrar serviço, valor estimado, objeção, data prevista e notas. Ver a linha do tempo de etapas com ator, horário e causa | Dono, Equipe | P0 técnico | SYS-CRM-02, SYS-CRM-05 | Sim |
| F-CRM-06 | CRM automático | Contato novo gera oportunidade. Resposta, agendamento, comparecimento e desfecho movem a oportunidade sem ação manual. Etiqueta não move a oportunidade (decidido em 25/11/2026) | Sistema | P0 técnico | SYS-CRM-01, SYS-CRM-02 | Sim |
| F-CRM-07 | Origem do lead | Ver de onde veio cada lead (anúncio Meta com click id, site, orgânico, contato ativo). Gravada uma vez; sem origem fica `unknown`, nada é inferido. Site e orgânico no P0 só como origem declarada na conversa; UTM com o widget (P2, MS-64) (decidido em 25/11/2026) | Dono, Equipe, Sistema | P0 técnico | SYS-MKT-03 | Sim |

## Automações e relacionamento (AUT)

Mensagens que a plataforma envia sozinha. Resolve PB-3 e PB-4. Toda automação passa pela elegibilidade de [F-PRV-01](privacidade-e-compliance.md#privacidade-e-compliance-prv).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-AUT-01 | Reengajamento na janela | Retomar o lead que parou de responder enquanto a janela de 24h está aberta, com mensagens de reengajamento em sequência configurável (passos, atraso, texto, condições de parada). Parâmetros em [Configurações](../../03-arquitetura/configuracoes.md) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 | Sim |
| F-AUT-02 | Reengajamento fora da janela | Retomar o lead inativo depois que a janela fechou, por template aprovado, em sequência configurável (passos, atraso, template, condições de parada) | Dono, Sistema | P0 técnico | SYS-AUT-01, SYS-AUT-02 | Sim |
| F-AUT-03 | Lembrete de consulta | O paciente recebe lembrete automático antes da consulta, no fuso do agendamento. Cancelado se a consulta for cancelada. Desligado por padrão; quando ligado, 1 lembrete 24 h antes. O lembrete traz os botões "Confirmo presença" e "Preciso remarcar"; a confirmação grava a presença confirmada (F-AGN-05), e "Preciso remarcar" segue para o agente ou a equipe (DEC-76, decidido em 25/11/2026) | Paciente, Sistema | P0 lançamento, depois do go-live da clínica piloto (DEC-17, 10/11/2026) | SYS-AUT-01, SYS-AUT-02, SYS-AUT-04, SYS-SCH-06 | Novo |
| F-AUT-04 | Encerrar por inatividade | Oportunidade sem resposta após prazo configurável é marcada como perdida | Dono, Sistema | P0 técnico | SYS-CRM-02, SYS-CRM-07 | Sim |
| F-AUT-05 | Exclusões | Definir o que nunca recebe automação: conversa assumida ou pausada, etiquetas de exclusão escolhidas pela clínica, não-pacientes | Dono | P0 técnico | SYS-AUT-02 | Sim |
| F-AUT-06 | Simular automação | Ver quem receberia cada automação e com qual texto, sem enviar | Dono, Operação | P0 técnico | SYS-ID-03 | Sim |
| F-AUT-07 | Aniversários | Ver aniversariantes e enviar parabéns por template pelo número oficial, manual ou automático. Depende de a clínica ligar o campo de data de nascimento em `privacy.contact_optional_fields` (DEC-10, [F-CRM-02](#contatos-e-crm-crm)) e de base legal de relacionamento ([F-PRV-03](privacidade-e-compliance.md#privacidade-e-compliance-prv)). Todo envio passa por F-PRV-01 | Dono, Equipe, Sistema | P0 lançamento | SYS-REL-01 | Sim |
| F-AUT-08 | Reativação | Ver quem já passou por avaliação e não tem consulta futura e iniciar conversa ou automação | Dono, Equipe | P0 lançamento (DEC-46) | SYS-REL-02 | Sim |
| F-AUT-09 | Pesquisa de satisfação | Enviar pesquisa após a consulta e ver média, promotores e NPS. Desligada por padrão | Dono | P0 lançamento (DEC-23, 10/11/2026) | SYS-REL-03 | Sim |
