# 10. Segurança, privacidade e compliance

Seção 10 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 9. Marketing engine: execução segura](09-marketing-engine.md) · [11. Requisitos não funcionais (NFRs) →](11-requisitos-nao-funcionais.md)

## 10.1 Identidade e acesso

- OIDC; MFA obrigatório para owner ao habilitar marketing com gasto e operações sensíveis, sujeito a política de implantação.
- RBAC mínimo: `owner`, `staff`, `read_only`; na plataforma, `platform_admin`, `platform_billing`, `platform_support_scoped` (ACE-10). Profissional de saúde não tem papel próprio: usa `staff` ou `read_only` com vínculo a profissional (DEC-08, 10/11/2026).
- Sessão: step-up com `auth_time` ≤ 5 min, cookie de 5 dias (8 h para papéis de plataforma), cache de revogação de 60 s (ACE-17, 10/11/2026; [Segurança](../../03-arquitetura/seguranca-e-lgpd.md#mfa)).
- Tokens de integração criptografados, acesso por serviço e rotação; scopes mínimos.
- RLS por tenant, validação de escopo também no backend, testes de IDOR.
- Webhook ingress isolado da API autenticada; validação de assinatura, replay e esquema.
- Logs e traces sem payload completo de mensagem, tokens, telefone, email ou dados de saúde por padrão.

## 10.2 LGPD e proteção de dados

- Definir em contratos e arquitetura papéis de controlador/operador conforme contexto real; não pressupor que todo dado tem mesma base legal.
- Dados de saúde são sensíveis; bases legais aplicáveis e finalidades devem ser documentadas para operação e marketing, com validação jurídica.
- Coleta mínima: nome de preferência, canal de retorno, serviço administrativo e horário; sem histórico clínico e anamnese no MVP. Campo extra só por tenant em `privacy.contact_optional_fields`, com base legal; observações viram `notes` (classe SAÚDE) (DEC-10, 10/11/2026). CPF, RG e endereço ficam fora do schema e só entram por ADR próprio, com finalidade e campo cifrado (JUR-05, 10/11/2026).
- Regras de retenção por tipo de dado, exportação e eliminação quando cabível; registrar justificativas de exceção legal.
- Canal para pedidos do titular; processos de acesso/correção/exclusão com auditoria.
- Contratos e DPA com modelos/infraestrutura; avaliação de processamento internacional e subprocessadores.
- Incidentes: playbook, responsável, rotas de notificação, evidências e requisitos da ANPD aplicáveis.
- Materiais publicitários para profissões regulamentadas exigem políticas específicas e aprovação do responsável, não apenas um filtro do LLM. Policy packs por conselho (CFM, CFO, CFBM) valem também para o texto do agente (DEC-14); quem aprova o material está pendente em JUR-07.
- Voz (proposta, ADR 0026, ADR 0027): amostra e modelo de voz para clone são dado biométrico (sensível), com consentimento específico do locutor; o transcrito de ligação pode ter dado de saúde; o provider de voz processa fora do Brasil, só sem retenção e sem treino. Controles decididos em 11/11/2026 (JUR-26, JUR-27, JUR-28; ADR 0026 item 10).

## 10.3 Modelo de ameaças obrigatório

Inclui: cross-tenant leak; forged webhooks; SSRF no download de mídia; prompt injection; abuso do cadastro self-service e do Simulador em `onboarding` (não há trial, DEC-07); manipulação de orçamento; replay de tool calls; credential theft; alterações maliciosas de agenda; exposição de dados em calendário compartilhado; envio de mensagens sem permissão; exfiltração em integrações de anúncios. Testes automatizados para cenários críticos devem bloquear releases.

Voz (proposta): clone não autorizado, request forjada ao serviço `voice`, webhook pós-chamada forjado, abuso de ligação ativa (custo e restrição da Meta) e instrução falada.
