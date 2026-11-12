# Plataforma e console

A área da operação da plataforma e as capacidades que atravessam todas as áreas do console.

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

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
| F-OPS-07 | Saúde operacional | Ver por clínica: agente silencioso, filas e DLQ (com replay por item e, em proposta, em lote por tipo, clínica e intervalo; ACE-33), conexões quebradas, reconciliações abertas, templates presos. Alertas ligados ([Observabilidade](../../04-infra/observabilidade.md)) | Operação | P0 técnico | NFR-08, NFR-11, PRD 12.2 | Sim |

## Base do console (BAS)

Capacidades que atravessam todas as áreas.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-BAS-01 | Console acessível | Usar o console em celular e desktop, por teclado, com estados acessíveis (WCAG 2.2 AA nas telas principais). A tradução automática do navegador não quebra a página | Dono, Equipe, Leitura | P0 técnico | NFR-13 | Sim |
| F-BAS-02 | Notificações da equipe | Receber notificação do navegador (mensagem do paciente, handoff, item novo na fila) e aviso por WhatsApp no contato de plantão quando houver handoff, por template aprovado ([F-CFG-12](configuracao-da-clinica.md#configuração-da-clínica-cfg)), que funciona fora da janela de 24h. Escolher quem recebe | Dono, Equipe | P0 técnico | SYS-AI-06 | Sim |
| F-BAS-03 | Sugestões para a plataforma | Enviar sugestão com texto e imagens e acompanhar o status. A operação faz a triagem | Dono, Equipe, Operação | P0 lançamento | — | Sim |
