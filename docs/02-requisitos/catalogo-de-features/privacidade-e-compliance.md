# Privacidade e compliance (PRV)

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

Regras que valem para todo envio e todo dado. Resolve PB-6. Detalhe em [Segurança e LGPD](../../03-arquitetura/seguranca-e-lgpd.md).

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-PRV-01 | Elegibilidade de envio | Todo envio (agente, equipe, automação) é checado no instante do envio: janela, template, opt-out, consentimento, estado do agendamento. Bloqueio vem com motivo legível | Sistema | P0 técnico | SYS-CH-04, SYS-AUT-02, PRD invariante 8 | Novo |
| F-PRV-02 | Opt-out | O paciente pede para parar e para de receber automações; a equipe também registra. Jobs futuros são cancelados. O contato mostra o estado | Paciente, Dono, Equipe | P0 técnico | SYS-CH-05 | Novo |
| F-PRV-03 | Consentimento por finalidade | Registrar e consultar base legal por finalidade (atendimento, relacionamento, marketing), com origem e data. Inclui o contato ativo (JUR-10) | Dono, Equipe, Sistema | P0 lançamento (mínimo no P0 técnico) | SYS-CH-04, PRD 10.2 | Parcial |
| F-PRV-04 | Auditoria | Consultar quem fez o quê em agenda, consentimento, configuração, papéis e acesso de suporte, com horário e motivo | Dono, Operação | P0 técnico (mecanismo no M0, EP-05) | NFR-07, SYS-ID-02 | Novo |
| F-PRV-05 | Pedidos do titular | Atender pedido de acesso, correção, exportação e exclusão de um contato, com registro | Dono, Operação | P0 técnico (mínimo pela operação) / P0 lançamento (fluxo no console) | PRD 10.2 | Novo |
| F-PRV-06 | Retenção | Dados apagados ou anonimizados por tipo e prazo, inclusive após o fim do contrato | Sistema | P0 técnico (mecanismo; expurgo só em relatório até os prazos, fixados antes do go-live da clínica piloto, ADR 0019) | PRD 10.2, [ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md) | Novo |
| F-PRV-07 | Termo de consentimento do procedimento | Contrato prévio clínica ↔ paciente: ao agendar serviço com termo, o paciente recebe pelo WhatsApp o link de assinatura eletrônica (Autentique, DEC-51, [ADR 0023](../../adr/0023-autentique-para-termo-de-consentimento.md)); a equipe vê o estado no agendamento e o PDF assinado. Base legal, classe de dado (saúde) e retenção em JUR-22 | Dono, Equipe, Paciente | P0 lançamento (DEC-37, 10/11/2026; depende de JUR-22) | SYS-REL-04 | Novo |
| F-PRV-08 | Consentimento de voz e aviso de transcrição | Registrar o termo e a gravação de consentimento de quem cede a voz, com revogação e apagamento no provider. Avisar o paciente, no início da ligação, que fala com assistente virtual e que a ligação é transcrita | Dono, Equipe, Paciente, Sistema | P1 (proposta, DEC-55) | SYS-VOZ-05, SYS-VOZ-06 | Novo |
| F-PRV-09 | Consentimento de imagem e voz para avatar | Registrar o termo e a gravação de consentimento de quem cede rosto e voz, com revogação que bloqueia nova geração na hora, apaga o avatar no fornecedor e abre tarefa sobre o que já foi publicado | Dono, Equipe, Sistema | P3 (proposta, DEC-62) | SYS-CNT-05 | Novo |
