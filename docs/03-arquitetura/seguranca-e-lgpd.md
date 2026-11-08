# Segurança e LGPD

Controles de segurança e privacidade da arquitetura alvo. Base: PRD seção 10 e pendências do `SECURITY.md` do glow-hub-docs. Riscos de projeto ficam em [riscos](../06-planejamento/riscos.md); dívidas atuais em [dívidas e riscos](../01-estado-atual/dividas-e-riscos.md).

Este documento descreve arquitetura. Não substitui a avaliação jurídica de bases legais, papéis de controlador/operador e regras de publicidade por profissão.

## RBAC

Papéis do PRD 10.1, guardados em `memberships` (tenant) e `platform_roles` (plataforma) no Postgres. A checagem é feita na `api` por rota, com dependência FastAPI `require(capability)`.

| Capacidade | `owner` | `staff` | `read_only` | `platform_support_scoped` |
|---|:---:|:---:|:---:|:---:|
| Ver inbox e conversas | ✅ | ✅ | ✅ | Só com concessão |
| Responder, assumir e devolver conversa | ✅ | ✅ | | |
| Agenda: criar, remarcar, cancelar, registrar comparecimento | ✅ | ✅ | | |
| CRM e clientes | ✅ | ✅ | leitura | Só com concessão |
| Persona, policy, catálogo: editar rascunho | ✅ | ✅ | | ✅ (suporte de onboarding) |
| Persona, policy, catálogo: publicar | ✅ | | | Com concessão e registro |
| Conexões (WhatsApp, Google, Meta) | ✅ | | | ✅ |
| Usuários e convites | ✅ | | | Reset de MFA |
| Plano e pagamento | ✅ | | | Leitura |
| Marketing com gasto (P1) | ✅ + MFA | | | |
| Kill switch do tenant | ✅ | | | ✅ |
| Metadados operacionais (filas, erros, status de integração) | | | | ✅ |

- `platform_support_scoped` substitui o `is_admin()` atual. Não existe papel com acesso irrestrito a conteúdo.
- Conteúdo de conversa e dados de cliente de um tenant exigem `support_grants`: tenant, motivo, quem aprovou, expiração curta. Todo acesso com concessão gera `audit_logs`.
- Papel do agente (`sales_agent`) e do worker (`system_worker`) não são usuários: são atores de auditoria com permissões fixas no código das tools.
- 404 para recurso de outro tenant, para não revelar existência.

## MFA

| Quem | MFA |
|---|---|
| `owner` | Obrigatório (TOTP no Identity Platform). Exigido de novo (step-up) para marketing com gasto, troca de conexões e publicação de policy |
| `platform_support_scoped` | Obrigatório |
| `staff`, `read_only` | Opcional, configurável pelo owner |

O Identity Platform não obriga MFA por papel. A imposição é da `api`:

- **Obrigatoriedade:** para `owner` e `platform_support_scoped`, a criação da sessão exige o claim `firebase.sign_in_second_factor` no ID token. Sem ele, a `api` não cria o cookie e o `web` leva ao cadastro do segundo fator.
- **Step-up:** o session cookie guarda o `auth_time` do login original, então não serve para provar autenticação recente. Nas operações sensíveis, o cliente reautentica com segundo fator, envia o ID token fresco junto da chamada e a `api` valida `auth_time` recente (proposta: 5 min) e o claim de segundo fator na própria operação.
- **Sessão e revogação:** cookie com validade definida (proposta: 5 dias para console, 8 h para papel de plataforma). A `api` verifica com `verify_session_cookie(check_revoked=True)`, com cache curto (proposta: 60 s) para não consultar a revogação em toda request. Logout e troca de senha revogam os refresh tokens; a revogação vale no fim do cache.

Usuários migrados do Supabase Auth entram com o hash bcrypt importado, sem reset de senha, e cadastram MFA no primeiro login se forem owner ([ADR-0009](../adr/0009-identity-platform.md)).

Exceção (proposta): contas com senha inicial criada manualmente e nunca trocada (pendência atual). A lista sai do repositório privado glow-hub-docs e do checklist do [cutover](../05-migracao/cutover-por-clinica.md); não é inferida pelo ETL. O Identity Platform não tem flag nativa de "trocar no próximo login", então:

1. O ETL grava `users.must_change_password = true` para as contas da lista e um custom claim equivalente no Identity Platform.
2. A `api` cria a sessão, mas só libera a rota de troca de senha enquanto a flag estiver ativa.
3. A troca de senha zera a flag e o claim e revoga as sessões anteriores.

Alternativa: enviar e-mail de redefinição a essas contas antes do cutover. Todas as outras contas seguem a decisão: import sem reset.

## RLS e isolamento entre tenants

- RLS com `set_config('app.tenant_id', :tenant_id, true)` em toda transação, mais filtro no repositório ([dados](dados-e-tenancy.md#rls)). Nunca `SET LOCAL` montado por interpolação.
- `tenant_id` nunca vem do corpo da request: sessão (api), função de resolução da conta de canal (webhooks) ou payload gerado pelo sistema (worker).
- FKs compostas com `tenant_id`.
- Testes cross-tenant e IDOR por rota no CI bloqueiam merge (NFR-06, AT-01, AT-09).
- Contexto do LLM é montado só com dados do tenant da conversa; tools recebem tenant injetado.
- Logs e métricas usam `tenant_hash`, não nome de clínica.
- Acesso da operação da plataforma entre tenants: [dados](dados-e-tenancy.md#acesso-de-plataforma).

## Webhooks isolados

- Serviço `webhooks` separado da `api`: outro host no Load Balancer, outra service account, sem rota de usuário.
- O `webhooks` grava só `provider_event_dedup`, `inbound_events` (evento normalizado) e `outbox`, e cria a task `inbound-process`. Contato, conversa, janela e origem são resolvidos no `worker` ([backend](backend-e-modulos.md#regras-de-dependência)).
- A restrição vale no banco: o `webhooks` usa o papel `autosales_ingress`, com `INSERT` só nessas tabelas e `EXECUTE` só nas funções de resolução de tenant ([dados](dados-e-tenancy.md#rls)). Não lê conversas. No IAM, decifra só para obter o segredo de verificação e não tem acesso a LLM nem a Google.
- Verificação de assinatura antes de qualquer parse de negócio (Meta `X-Hub-Signature-256`, Stripe `Stripe-Signature`, Google `X-Goog-Channel-Token`). Falha = 401 sem efeito colateral (SYS-CH-01).
- Replay: dedup por ID de evento do provider; Stripe também por janela de timestamp.
- Corpo máximo limitado.
- Cloud Armor no host de webhooks: **sem** regras OWASP CRS de inspeção de corpo (texto de paciente dentro do JSON gera falso positivo de SQLi/XSS) e rate limit alto por path, só contra abuso. A Meta entrega de poucos IPs e em rajadas; um 403 vira atraso, reentrega e, se persistir, desativação do webhook pela Meta. A defesa principal é a assinatura validada no app. 403/429 do Cloud Armor nesse host geram alerta ([observabilidade](../04-infra/observabilidade.md)).
- `worker` não é público: só Cloud Tasks e Cloud Scheduler invocam, com OIDC e IAM.

## Segredos e credenciais

Decisão em [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md).

| Tipo | Onde | Exemplo |
|---|---|---|
| Segredo da plataforma | Secret Manager, injetado como variável no Cloud Run | Chave de LLM, chave Stripe, segredo do Identity Platform |
| Credencial por tenant | Tabela `integration_credentials`, cifrada com envelope KMS; referida por `credential_ref` | Token WhatsApp, App Secret do app Meta da clínica, refresh token Google, token CAPI |
| Senha de banco | Não existe: IAM database auth | |

Envelope por credencial:

- DEK aleatória (AES-256-GCM) cifra o segredo; a DEK é cifrada pela KEK no Cloud KMS (chave por ambiente, rotação automática).
- **AAD** = `tenant_id` + tipo da credencial + `credential_id`. Um blob copiado para outro tenant não decifra.
- Credencial decifrada vive só na memória da chamada e nunca vai para log, trace ou mensagem de erro.

Duas chaves KMS por ambiente, com papéis diferentes:

| Chave | Protege | `api` | `webhooks` | `worker` |
|---|---|---|---|---|
| `tenant-credentials` | Tokens WhatsApp, App Secret, refresh token Google, token CAPI, token de anúncios | Só cifra (grava credencial nova) | Decifra (só para obter o segredo de verificação) | Cifra e decifra |
| `pii-fields` | Valor cifrado de telefone e e-mail em `contact_channel_identities` e campos de cadastro que migrarem cifrados | Cifra e decifra (o console exibe o telefone) | Nenhum | Cifra e decifra (cria contato no `inbound-process`) |

- Modelo escolhido: a `api` nunca decifra credencial de integração. Disponibilidade no console lê a projeção `calendar_busy_blocks`; reservar, remarcar e cancelar pelo console viram task no `worker` com resposta 202 e resultado por SSE ([integrações](integracoes.md#regras-comuns)).
- `pii-fields`: DEK por tenant, cifrada pela chave KMS, decifrada uma vez e mantida em cache curto na memória da instância. Não há chamada ao KMS por linha.
- IAM refletido em [gcp-topologia](../04-infra/gcp-topologia.md#service-accounts): `sa-api` com `cryptoKeyEncrypter` em `tenant-credentials` e `cryptoKeyEncrypterDecrypter` em `pii-fields`; `sa-webhooks` só `cryptoKeyDecrypter` em `tenant-credentials`; `sa-worker` com `cryptoKeyEncrypterDecrypter` nas duas; `sa-etl` com `cryptoKeyEncrypter` nas duas.

Mudança em relação a hoje: `whatsapp_instances.access_token`, `agent_configs.meta_capi_token` e `agent_configs.calendar_sync_secret` estão em texto puro, protegidos só por RLS. Na migração **nenhuma credencial é copiada como está**: tokens são reemitidos ou re-cifrados no ETL. O App Secret já exposto é rotacionado na F0; os demais segredos compartilhados com o legado, na F5 ([rotação de credenciais](../05-migracao/estrategia.md#rotação-de-credenciais)). A lista de rotações pendentes fica no `SECURITY.md` do repositório privado glow-hub-docs. A autorização fixa em nós HTTP do n8n desaparece com o n8n.

## Logs sem PII

- Logs JSON com campos fixos: `trace_id`, `tenant_hash`, `module`, `event`, `code`, IDs internos.
- Proibido em log, trace e atributo de span: texto de mensagem, transcrição, telefone, e-mail, nome, CPF, token, payload bruto de webhook.
- Um filtro de redação no logger remove padrões de telefone, e-mail e CPF como segunda barreira. Teste unitário com exemplos.
- Payload de webhook para depuração só em fixture anonimizada, nunca em log de produção.
- Prompt montado e saída bruta do LLM não são guardados nem logados. O turno é reconstruível por `agent_turns` (versões de template, policy, persona, catálogo e modelo) e pelas mensagens referenciadas. Argumentos e resultados de tools ficam em `tool_calls`, com a retenção do conteúdo de mensagem ([dados](dados-e-tenancy.md#retenção)). Traces carregam só IDs e contagens de tokens.
- Detalhes de stack e alertas em [observabilidade](../04-infra/observabilidade.md).

## CPF, RG e dados de cadastro

Hoje a tabela `patients` guarda CPF, RG, data de nascimento e notas em texto livre (campos editáveis na tela de clientes), e uma tabela legada de leads de uma clínica tem coluna de CPF. O PRD (10.2) pede evitar CPF no MVP.

Proposta, alinhada ao [mapeamento de dados](../05-migracao/mapeamento-de-dados.md#patients) e a fechar no [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md):

| Dado | Destino |
|---|---|
| CPF, RG | Descartados no ETL. Não existem no cadastro alvo. Se uma clínica pedir o recurso depois, entra por ADR próprio com campo cifrado (`pii-fields`), exibição mascarada e fora de busca, export, prompt e integrações |
| Notas do contato (`patients.notes`) | Migram como nota do contato. Texto livre que pode ter dado de saúde: retenção do conteúdo de mensagem, fora de log, de prompt do LLM, de CAPI e de qualquer integração |
| Data de nascimento | Dado pessoal comum, usado em aniversários na tela Relacionamento. Migra só se o recurso ficar na [matriz de paridade](../02-requisitos/matriz-de-paridade.md) |
| Tabela legada de leads | Não migra. Fica só no backup final do Supabase até o fim da retenção ([mapeamento](../05-migracao/mapeamento-de-dados.md#legado)) |

## LGPD (PRD 10.2)

| Exigência do PRD | Como a arquitetura atende | Pendente fora da engenharia |
|---|---|---|
| Papéis de controlador e operador | Dados segregados por tenant; plataforma não usa dado de um tenant para outro nem para treinar modelo | Contrato e DPA com cada clínica |
| Dados de saúde são sensíveis | Texto livre tratado como potencialmente sensível: retenção própria, sem log, sem envio a ads; nenhum campo clínico estruturado | Bases legais por finalidade |
| Coleta mínima | Agente coleta nome, canal e interesse; sem CPF, anamnese ou histórico no P0 | |
| Retenção, exportação, eliminação | Política por tipo ([dados](dados-e-tenancy.md#retenção)); jobs de expurgo; exportação por contato e por tenant | Prazos finais |
| Direitos do titular | Fluxo no console para acesso, correção, exclusão de um contato, com `audit_logs` | Canal de atendimento ao titular |
| Subprocessadores e transferência internacional | Dados e compute em `southamerica-east1`; provider de LLM avaliado por residência e retenção ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md), [ADR-0012](../adr/0012-provider-de-llm.md)) | Lista de subprocessadores, avaliação de transferência |
| Incidentes | Auditoria, logs sem PII, runbook "isolamento entre tenants / vazamento" | Responsável, notificação à ANPD |
| Publicidade de profissão regulamentada | Policy pack por conselho e aprovação humana de criativo | Revisão por profissional responsável |

Consentimento: `consent_records` por finalidade e canal; checagem no instante do envio (invariante 8). Opt-out ("pare" e equivalentes) é regra do router, não decisão do modelo, e cancela jobs futuros (AT-07).

## Modelo de ameaças (PRD 10.3)

| Ameaça | Controle | Teste que bloqueia release |
|---|---|---|
| Vazamento cross-tenant | RLS + filtro + tenant injetado + FKs compostas | Suite cross-tenant/IDOR por rota |
| Webhook forjado | Assinatura por conta, verificação antes do parse, serviço isolado | Fixture com assinatura inválida não gera efeito |
| SSRF ao importar URL (SYS-CFG-03) | Fetch só no worker, allowlist de esquema e porta, bloqueio de IP privado e metadata, sem seguir redirect para rede interna, limite de tamanho | Teste com URL interna e redirect |
| Prompt injection | Conteúdo externo como dado; tools allowlisted; policy fora do modelo; validador de saída | Suite adversarial do eval (AT-09, AT-10) |
| Abuso de cadastro (trial não existe, mas cadastro é aberto) | Rate limit no Cloud Armor, verificação de e-mail, tenant `pending` sem canal até ativação | Teste de limite |
| Manipulação de orçamento (P1) | Aprovação de revisão com hash, `BudgetGuard`, MFA step-up | AT-11, AT-12, AT-13 |
| Replay de tool call | `intent_id` e `Idempotency-Key` | AT-02, AT-04 |
| Roubo de credencial | Envelope KMS com AAD; `tenant-credentials` decifrada só por `worker` e `webhooks`; rotação; nada em log | Teste de que a `api` não decifra `tenant-credentials` (IAM e caminho de código) |
| Alteração maliciosa de agenda | Verificação do contato para remarcar/cancelar (PRD 4.5, SYS-SCH-05), auditoria | Teste novo (o PRD não tem AT para isso): remarcar ou cancelar sem verificação do contato é negado |
| Exposição em agenda compartilhada | Título neutro, mínimo de dado no evento | Revisão de payload do adapter |
| Mensagem sem permissão | Checagem de janela, template, consentimento e opt-out no envio (SYS-CH-04) | AT-07 |
| Exfiltração para ads | Allowlist de payload CAPI; marketing só com agregados | Teste de contrato do adapter |
| Acesso indevido da operação | `support_grants` com expiração e auditoria | Teste de rota admin sem concessão |

Critério de liberação do PRD 13.1: "nenhum bug P0 aberto de segurança, perda de dados, cobrança incorreta ou ação externa não autorizada; cenários de falha parcial demonstrados em staging; runbooks acessíveis; política de privacidade, integrações e consentimento revisados."
