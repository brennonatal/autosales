# Segurança e LGPD

Controles de segurança e privacidade da arquitetura alvo. Base: PRD seção 10, features PRV e EQP do [catálogo](../02-requisitos/catalogo-de-features.md) e, como lições, as pendências do `SECURITY.md` do glow-hub-docs e as [dívidas da v0](../01-estado-atual/dividas-e-riscos.md#segurança). Riscos de projeto ficam em [riscos](../06-planejamento/riscos.md).

Este documento descreve arquitetura. Não substitui a avaliação jurídica de bases legais, papéis de controlador/operador e regras de publicidade por profissão.

## RBAC

Papéis do PRD 10.1, guardados em `memberships` (tenant) e `platform_roles` (plataforma) no Postgres. A checagem é feita na `api` por rota, com dependência FastAPI `require(capability)`.

| Capacidade | `owner` | `staff` | `read_only` | `platform_support_scoped` |
|---|:---:|:---:|:---:|:---:|
| Ver inbox e conversas | ✅ | ✅ | ✅ | Concessão `content_read` |
| Responder, assumir e devolver conversa | ✅ | ✅ | | |
| Agenda: criar, remarcar, cancelar, registrar comparecimento; exceções de agenda | ✅ | ✅ | | |
| Contatos e CRM | ✅ | ✅ | leitura | Concessão `content_read` |
| Rascunho de `agent.*`, `knowledge`, `handoff`, `automations`, `professionals`, `services`, `scheduling` | ✅ | ✅ | | Concessão `config` |
| Rascunho de `clinic`, `locations`, `channels`, `crm`, `privacy`, `marketing` | ✅ | | | Concessão `config` |
| Publicar release e rollback | ✅ | | | Concessão `config`, com registro |
| `agent.policy.model_profile`, canary | | | | ✅ |
| Conexões (WhatsApp, Google, Meta) | ✅ | | | ✅ |
| Notificações, plantão, destinatários de aviso | ✅ | | | |
| Usuários e convites | ✅ | | | Reset de MFA |
| Plano e pagamento | ✅ | | | Leitura |
| Marketing com gasto (P1) | ✅ + MFA | | | |
| Kill switch do agente (tenant e canal) | ✅ | | | ✅ |
| Pausar automações e bloquear outbound do tenant (`kill_switches` `automations`, `all_outbound`) | ✅ | | | ✅ |
| Metadados operacionais (filas, erros, status de integração) | | | | ✅ |

Edição por seção da configuração segue [Configurações, quem edita](configuracoes.md#quem-edita); o `PATCH` do rascunho recusa com 403 a seção que o papel não edita. Os papéis de plataforma `platform_billing` e `platform_admin` (proposta) cuidam de cobrança e de planos e entitlements, também sem acesso a conteúdo ([Modelo de dados](modelo-de-dados.md#platform_roles-global)).

- Não existe papel com acesso irrestrito a conteúdo (requisito da S13 da v0, admin com acesso amplo).
- Conteúdo de conversa e dados de contato de um tenant exigem `support_grants`: escopo (`config`, `content_read`, `content_write`), motivo, quem aprovou, expiração curta. Conteúdo de saúde (notas, texto de mensagem) só com `include_health_content`. Todo acesso com concessão gera `audit_logs`.
- Papel do agente (`sales_agent`) e do worker (`system_worker`) não são usuários: são atores de auditoria com permissões fixas no código das tools.
- 404 para recurso de outro tenant, para não revelar existência.

## MFA

| Quem | MFA |
|---|---|
| `owner` | Obrigatório (TOTP no Identity Platform). Exigido de novo (step-up) para marketing com gasto, troca de conexões, rollback e publicação de release quando o gate da seção pede ([gates por seção](configuracoes.md#ciclo-de-vida)) |
| `platform_support_scoped` | Obrigatório |
| `staff`, `read_only` | Opcional, configurável pelo owner |

O Identity Platform não obriga MFA por papel. A imposição é da `api`:

- **Obrigatoriedade:** para `owner` e todo `platform_role` (`platform_support_scoped`, `platform_billing`, `platform_admin`), como decide o [ADR 0009](../adr/0009-identity-platform.md), a criação da sessão exige o claim `firebase.sign_in_second_factor` no ID token. Sem ele, a `api` não cria o cookie e o `web` leva ao cadastro do segundo fator.
- **Step-up:** o session cookie guarda o `auth_time` do login original, então não serve para provar autenticação recente. Nas operações sensíveis, o cliente reautentica com segundo fator, envia o ID token fresco junto da chamada e a `api` valida `auth_time` recente (proposta: 5 min) e o claim de segundo fator na própria operação.
- **Sessão e revogação:** cookie com validade definida (proposta: 5 dias para console, 8 h para papel de plataforma). A `api` verifica com `verify_session_cookie(check_revoked=True)`, com cache curto (proposta: 60 s) para não consultar a revogação em toda request. Logout e troca de senha revogam os refresh tokens; a revogação vale no fim do cache.

Usuários migrados do Supabase Auth entram com o hash bcrypt importado, sem reset de senha, e cadastram MFA no primeiro login se forem owner ([ADR-0009](../adr/0009-identity-platform.md)).

Exceção (proposta): contas da v0 com senha inicial criada manualmente e nunca trocada. A lista sai do repositório privado glow-hub-docs e do checklist do [cutover](../05-migracao/cutover-por-clinica.md); não é inferida pelo ETL. Essas contas são importadas sem hash de senha e recebem o link de redefinição do Identity Platform antes do cutover. O modelo não tem coluna para isso: `users.must_change_password` foi descartado, porque existiria só para a importação ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Troca forçada de senha como recurso geral, se for pedida, entra como requisito próprio da plataforma. Todas as outras contas seguem a decisão: import sem reset.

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
- O `webhooks` grava só `provider_event_dedup`, `inbound_events` (evento normalizado) e `outbox`, cria a task `inbound-process` e marca a linha `enqueued` por `mark_outbox_enqueued`. Contato, conversa, janela e origem são resolvidos no `worker` ([backend](backend-e-modulos.md#regras-de-dependência)).
- A restrição vale no banco: o `webhooks` usa o papel `autosales_ingress`, com `INSERT` só nessas tabelas e `EXECUTE` só nas funções de resolução de tenant e em `mark_outbox_enqueued` ([dados](dados-e-tenancy.md#operações-cross-tenant)). Não faz `SELECT` em tabela nenhuma.
- O material de verificação vem da própria função de resolução: `resolve_channel_account` devolve o App Secret cifrado do `app_secret_ref` (`ciphertext`, `wrapped_dek`, `kms_key_version`) e o `verify_token_hash`; `resolve_watch_channel` devolve o `watch_token_hash`. Token recebido é comparado por hash, em tempo constante. Segredos do modo `tech_provider` e do Stripe vêm do Secret Manager. No IAM, o `webhooks` decifra só esse App Secret (`tenant-credentials`) e não tem acesso a LLM nem a Google.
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
| `pii-fields` | Colunas `*_ciphertext`: `contact_channel_identities.external_id_ciphertext`, `users.phone_ciphertext`, `notification_recipients.phone_ciphertext` | Cifra e decifra (o console exibe o telefone) | Nenhum | Cifra e decifra (cria contato no `inbound-process`) |

- Modelo escolhido: a `api` nunca decifra credencial de integração. Disponibilidade no console lê a projeção `calendar_busy_blocks`; reservar, remarcar e cancelar pelo console viram task no `worker` com resposta 202 e resultado por SSE ([integrações](integracoes.md#regras-comuns)).
- `pii-fields`: DEK por tenant, cifrada pela chave KMS, decifrada uma vez e mantida em cache curto na memória da instância. Não há chamada ao KMS por linha. O ETL cifra com a DEK que o tenant já tiver (ou cria a primeira), por isso `sa-etl` também decifra `pii-fields` enquanto durar a migração.
- IAM refletido em [gcp-topologia](../04-infra/gcp-topologia.md#service-accounts): `sa-api` com `cryptoKeyEncrypter` em `tenant-credentials` e `cryptoKeyEncrypterDecrypter` em `pii-fields`; `sa-webhooks` só `cryptoKeyDecrypter` em `tenant-credentials`; `sa-worker` com `cryptoKeyEncrypterDecrypter` nas duas; `sa-etl` com `cryptoKeyEncrypter` em `tenant-credentials` e `cryptoKeyEncrypterDecrypter` em `pii-fields`, apagada na F5.

Lição da v0 (S3): tokens de WhatsApp, de conversões da Meta e o segredo de sincronização de agenda ficavam em texto puro, protegidos só por RLS, e um deles chegava ao navegador. Por design, o schema de configuração não tem campo de segredo e a API nunca devolve credencial ([Configurações, segredos](configuracoes.md#segredos)). Na importação **nenhuma credencial é copiada como está**: o padrão é token novo na janela de cutover; cópia cifrada só como fallback documentado ([mapeamento](../05-migracao/mapeamento-de-dados.md)). O App Secret já exposto é rotacionado na F0; os demais segredos compartilhados com o legado, na F5 ([rotação de credenciais](../05-migracao/estrategia.md#rotação-de-credenciais)). A lista de rotações pendentes fica no `SECURITY.md` do repositório privado glow-hub-docs. A autorização fixa em nós HTTP do n8n desaparece com o n8n.

## Logs sem PII

- Logs JSON com campos fixos: `trace_id`, `tenant_hash`, `module`, `event`, `code`, IDs internos.
- Proibido em log, trace e atributo de span: texto de mensagem, transcrição, telefone, e-mail, nome, CPF, token, payload bruto de webhook.
- Um filtro de redação no logger remove padrões de telefone, e-mail e CPF como segunda barreira. Teste unitário com exemplos.
- Payload de webhook para depuração só em fixture anonimizada, nunca em log de produção.
- Prompt montado e saída bruta do LLM não são guardados nem logados. O turno é reconstruível por `agent_turns` (`config_release_id`, `platform_bundle_version`, `effective_hash`, modelo) e pelas mensagens referenciadas. Argumentos e resultados de tools ficam em `tool_calls`, com a retenção do conteúdo de mensagem ([dados](dados-e-tenancy.md#retenção)). Traces carregam só IDs e contagens de tokens.
- Detalhes de stack e alertas em [observabilidade](../04-infra/observabilidade.md).

## CPF, RG e dados de cadastro

Requisito: coleta mínima (PRD 10.2). `contacts` não tem CPF, RG nem campo clínico estruturado; campos extras só com base legal ([Modelo de dados, `contacts`](modelo-de-dados.md#contacts)).

Na v0, o cadastro de pacientes guarda CPF, RG, data de nascimento e observações em texto livre, e uma tabela legada de leads de uma clínica tem coluna de CPF. Destino na importação (proposta, alinhada ao [mapeamento de dados](../05-migracao/mapeamento-de-dados.md#patients) e a fechar no [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)):

| Dado da v0 | Destino |
|---|---|
| CPF, RG | Descartados no ETL. Se uma clínica pedir o recurso depois, entra por ADR próprio com campo cifrado (`pii-fields`), exibição mascarada e fora de busca, export, prompt e integrações |
| Observações do paciente | `notes` com `contact_id` e `author_type = import`. Classe SAÚDE: retenção de conteúdo, fora de log, de prompt de marketing, de CAPI e de qualquer integração |
| Data de nascimento | `contacts.birth_date`, só se a clínica ligar `birth_date` em `privacy.contact_optional_fields` com base legal (D1). Usada por F-AUT-07 |
| Tabela legada de leads | Não migra. Fica só no backup final do Supabase até o fim da retenção ([mapeamento](../05-migracao/mapeamento-de-dados.md#legado)) |

## LGPD (PRD 10.2)

| Exigência do PRD | Como a arquitetura atende | Pendente fora da engenharia |
|---|---|---|
| Papéis de controlador e operador | Dados segregados por tenant; plataforma não usa dado de um tenant para outro nem para treinar modelo | Contrato e DPA com cada clínica |
| Dados de saúde são sensíveis | Texto livre tratado como potencialmente sensível: retenção própria, sem log, sem envio a ads; nenhum campo clínico estruturado | Bases legais por finalidade |
| Coleta mínima | Agente coleta nome, canal e interesse; sem CPF, anamnese ou histórico no P0 | |
| Retenção, exportação, eliminação | Política por tipo ([dados](dados-e-tenancy.md#retenção)); jobs de expurgo; exportação por contato e por tenant | Prazos finais |
| Direitos do titular | `data_subject_requests` (acesso, correção, exportação, eliminação, oposição) e anonimização do contato (F-PRV-05), com `audit_logs` | Canal de atendimento ao titular |
| Subprocessadores e transferência internacional | Dados e compute em `southamerica-east1`; provider de LLM avaliado por residência e retenção ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md), [ADR-0012](../adr/0012-provider-de-llm.md)) | Lista de subprocessadores, avaliação de transferência |
| Incidentes | Auditoria, logs sem PII, runbook "isolamento entre tenants / vazamento" | Responsável, notificação à ANPD |
| Publicidade de profissão regulamentada | Policy pack por conselho e aprovação humana de criativo | Revisão por profissional responsável |

Consentimento: `consent_records` (eventos, append-only) e `contact_consents` (estado atual por finalidade), finalidades em `privacy.purposes_enabled`; checagem no instante do envio (invariante 8). Opt-out (`privacy.opt_out.keywords` e classificador de intenção) é regra do router, não decisão do modelo: revoga as finalidades para envio automático e cancela jobs futuros (AT-07).

## Modelo de ameaças (PRD 10.3)

| Ameaça | Controle | Teste que bloqueia release |
|---|---|---|
| Vazamento cross-tenant | RLS + filtro + tenant injetado + FKs compostas | Suite cross-tenant/IDOR por rota |
| Webhook forjado | Assinatura por conta, verificação antes do parse, serviço isolado | Fixture com assinatura inválida não gera efeito |
| SSRF ao importar URL (SYS-CFG-03) | Fetch só no worker, allowlist de esquema e porta, bloqueio de IP privado e metadata, sem seguir redirect para rede interna, limite de tamanho | Teste com URL interna e redirect |
| Prompt injection | Conteúdo externo como dado; tools allowlisted; policy fora do modelo; validador de saída | Suite adversarial do eval (AT-09, AT-10) |
| Abuso de cadastro (trial não existe, mas cadastro é aberto) | Rate limit no Cloud Armor, verificação de e-mail, tenant em `onboarding` sem canal até a ativação | Teste de limite |
| Manipulação de orçamento (P1) | Aprovação de revisão com hash, `BudgetGuard`, MFA step-up | AT-11, AT-12, AT-13 |
| Replay de tool call | `appointment_intents.idempotency_key`, `agent_turns.trigger_key` e `Idempotency-Key` | AT-02, AT-04 |
| Roubo de credencial | Envelope KMS com AAD; `tenant-credentials` decifrada só por `worker` e `webhooks`; rotação; nada em log | Teste de que a `api` não decifra `tenant-credentials` (IAM e caminho de código) |
| Alteração maliciosa de agenda | Verificação do contato para remarcar/cancelar (PRD 4.5, SYS-SCH-05), auditoria | Teste novo (o PRD não tem AT para isso): remarcar ou cancelar sem verificação do contato é negado |
| Exposição em agenda compartilhada | Título neutro, mínimo de dado no evento | Revisão de payload do adapter |
| Mensagem sem permissão | Checagem de janela, template, consentimento e opt-out no envio (SYS-CH-04) | AT-07 |
| Exfiltração para ads | Allowlist de payload CAPI; marketing só com agregados | Teste de contrato do adapter |
| Acesso indevido da operação | `support_grants` com expiração e auditoria | Teste de rota admin sem concessão |

Critério de liberação do PRD 13.1: "nenhum bug P0 aberto de segurança, perda de dados, cobrança incorreta ou ação externa não autorizada; cenários de falha parcial demonstrados em staging; runbooks acessíveis; política de privacidade, integrações e consentimento revisados."
