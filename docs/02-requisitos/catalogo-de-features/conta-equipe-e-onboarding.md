# Conta, equipe e onboarding

Como a clínica entra na plataforma, quem acessa o console e como a clínica paga a plataforma.

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

## Onboarding (ONB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-ONB-01 | Cadastro self-service | Criar a clínica e o primeiro dono, com código de indicação opcional | Dono | P0 lançamento | SYS-ID-01 | Sim |
| F-ONB-02 | Checklist de ativação | Ver o que falta para ligar o agente (serviços, profissionais, agenda conectada, WhatsApp, templates obrigatórios, persona, teste no sandbox). Sem agenda conectada, o agente não agenda sozinho. Fase (DEC-46): é o gate que impede ligar o agente do piloto sem agenda, WhatsApp e teste, usado pela operação no onboarding assistido | Dono, Operação | P0 técnico | SYS-CFG-02, PRD 17 | Sim |
| F-ONB-03 | Importar do site | Trazer dados públicos do site como rascunho, que só valem depois de aprovados. Fora do escopo (DEC-34, 10/11/2026) | Dono | Fora (DEC-34) | SYS-CFG-03 | Novo |
| F-ONB-04 | Conectar WhatsApp sozinho | Conectar o número pelo Embedded Signup. Modelo B (Tech Provider + Embedded Signup) para clínicas novas, pedido no PROJ-1; o piloto usa o modelo A, app por clínica (DEC-31, 10/11/2026, [ADR 0013](../../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)). Sem aprovação a tempo, conexão assistida ([F-OPS-02](plataforma-e-console.md#administração-da-plataforma-ops)) | Dono | P0 lançamento | PRD 0 (Mensageria P0), PRD 1.2 | Novo |

## Equipe e acesso (EQP)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-EQP-01 | Entrar | Entrar com e-mail e senha, recuperar senha. MFA obrigatório para dono, equipe e operação (DEC-72, decidido em 25/11/2026), nova verificação (step-up) em ações sensíveis, opcional para leitura ([MFA](../../03-arquitetura/seguranca-e-lgpd.md#mfa)) | Dono, Equipe, Leitura, Operação | P0 técnico (mecanismo no PROJ-0, MS-04) | SYS-ID-02, SYS-ID-05, PRD 10.1 | Sim |
| F-EQP-02 | Meu perfil | Editar nome e telefone, trocar senha | Dono, Equipe, Leitura | P0 técnico | — | Sim |
| F-EQP-03 | Convites | Convidar por e-mail, reenviar, revogar e remover membros, dentro do limite do plano; resetar o MFA de `staff` e `read_only`, com step-up ([MFA](../../03-arquitetura/seguranca-e-lgpd.md#mfa); decidido em 25/11/2026) | Dono | P0 técnico (mecanismo no PROJ-0, MS-04) | SYS-ID-01, SYS-ID-02 | Parcial |
| F-EQP-04 | Papéis | Atribuir dono, equipe ou leitura. Permissões aplicadas na API | Dono | P0 técnico (mecanismo no PROJ-0, MS-04) | SYS-ID-02 | Novo |

## Conta e cobrança (COB)

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-COB-01 | Estado da conta | Ver o estado da conta e o que fazer para regularizar. A API aplica o bloqueio; a interface explica o motivo. Sem trial: o Simulador fica liberado em `onboarding` sem ser trial, e a conta vai a `active` depois de WhatsApp conectado e pagamento; não há estado `trialing` (DEC-07, 10/11/2026). Conta inativa vê só `/settings/billing`, `/account` e sair (DEC-32, 10/11/2026). Estados no [Modelo de dados](../../03-arquitetura/modelo-de-dados.md). Retenção dos dados conforme [ADR 0019](../../adr/0019-retencao-e-dados-sensiveis.md) | Dono | P0 técnico | SYS-ID-04, PRD 2 (Billing) | Sim |
| F-COB-02 | Plano e assinatura | Ver planos, assinar, trocar de plano, ver faturas e notas fiscais da assinatura (VER-57) e atualizar pagamento. Planos na v0: Start R$ 449, Pro R$ 647, Clínica R$ 997, Enterprise sob consulta; valores e nomes do produto novo em DEC-19. Checkout no PROJ-4 (DEC-46), pelo Asaas ([ADR 0022](../../adr/0022-asaas-como-provider-de-pagamentos.md), DEC-47) | Dono | P0 lançamento (DEC-46) | PRD 2 (Billing) | Sim |
| F-COB-03 | Direitos por plano | Módulos, assentos e franquias liberados pelo plano, checados no backend | Sistema | P0 lançamento (DEC-46; mecanismo de leitura no PROJ-1, MS-10) | PRD 1.2, PRD 2 | Sim |
| F-COB-04 | Medição de uso | Ver consumo de conversas e mensagens contra a franquia. Acima de `quota.conversations_month`, o excedente é cobrado por conversa (DEC-33, 10/11/2026); o que é "conversa não faturada" é DEC-36. Créditos pré-pagos com recarga no lugar do excedente: DEC-48 (aberto) | Dono, Operação | P0 lançamento | PRD 1.2, NFR-12 | Novo |
| F-COB-05 | Cupom | Aplicar cupom no checkout | Dono | P0 lançamento | — | Sim |
| F-COB-06 | Indicação | Ter código próprio, compartilhar, acompanhar indicações e recompensas | Dono | P0 lançamento | — | Sim |
