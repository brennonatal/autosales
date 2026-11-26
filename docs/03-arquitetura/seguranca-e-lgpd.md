# Segurança e LGPD

Controles de segurança e privacidade da arquitetura alvo. Base: PRD seção 10, features PRV e EQP do [catálogo](../02-requisitos/catalogo-de-features.md) e, como lições, as pendências do `SECURITY.md` do glow-hub-docs e as [dívidas da v0](../01-estado-atual/dividas-e-riscos.md#segurança). Riscos de projeto ficam em [riscos](../05-planejamento/riscos.md).

Este documento descreve arquitetura. Não substitui a avaliação jurídica de bases legais, papéis de controlador/operador e regras de publicidade por profissão.

## RBAC

Papéis do PRD 10.1, guardados em `memberships` (tenant) e `platform_roles` (plataforma) no Postgres. A checagem é feita na `api` por rota, com dependência FastAPI `require(capability)`.

| Capacidade | `owner` | `staff` | `read_only` | `platform_support_scoped` |
|---|:---:|:---:|:---:|:---:|
| Ver inbox e conversas | ✅ | ✅ | ✅ | Concessão `content_read` |
| Responder, assumir e devolver conversa | ✅ | ✅ | | |
| Agenda: criar, remarcar, cancelar, registrar e corrigir comparecimento; exceções de agenda | ✅ | ✅ | | |
| Contatos e CRM | ✅ | ✅ | leitura | Concessão `content_read` |
| Resultados: Resumo, Funil, Agendamentos e Origem (F-ANL-02, F-ANL-03, F-ANL-05; Origem também pede `module.advanced_analytics`; decidido em 25/11/2026) | ✅ | | ✅ | |
| Resultados: Equipe, Mensagens, Satisfação e Metas (F-ANL-04, F-ANL-06, F-AUT-09, F-ANL-07; Equipe também pede `module.advanced_analytics`; decidido em 25/11/2026) | ✅ | | | |
| Documentos do paciente: ver, baixar e reenviar (PROJ-4) | ✅ | ✅ | | Concessão `content_read` com `include_health_content` |
| Evolução clínica: escrever, assinar, adendo; aprovar rascunho redigido por IA (P1) | Só se ligado ao profissional do agendamento | Só se ligado ao profissional do agendamento | | |
| Evolução clínica: ler (P1) | ✅ | Só se ligado a um profissional | | Nunca, nem com concessão (JUR-24) |
| Rascunho de `agent.*`, `knowledge`, `handoff`, `automations`, `professionals`, `services`, `scheduling` | ✅ | ✅ | | Concessão `config` |
| Rascunho de `clinic`, `locations`, `channels`, `crm`, `privacy`, `marketing` | ✅ | | | Concessão `config` |
| Rascunho de `consent_terms`, `document_templates` (PROJ-4) e `payments` (P1) (proposta, DEC-53) | ✅ | | | Concessão `config` |
| Precificação: ver e editar custos por serviço e padrões da clínica (P1, proposta, ADR 0030, ACE-30) | ✅ | | | |
| DRE gerencial: ver a DRE e criar, editar e arquivar lançamentos manuais (P1, proposta, ADR 0031, ACE-31). A descrição do lançamento é PII: fora de log e trace | ✅ | | | |
| Publicar release e rollback | ✅ | | | Concessão `config`, com registro |
| `agent.policy.model_profile`, canary | | | | ✅ |
| Conexões (WhatsApp, Google, Meta) | ✅ | | | ✅ |
| Notificações, plantão, destinatários de aviso | ✅ | | | |
| Usuários e convites | ✅ | | | |
| Resetar o MFA de um usuário da clínica (decidido em 25/11/2026) | ✅ + MFA (step-up), só `staff` e `read_only` | | | ✅, inclusive `owner`, pelo procedimento de [MFA](#mfa) |
| Plano e pagamento | ✅ | | | Leitura |
| Criar clínica (área admin) | | | | ✅ (também `platform_admin`) |
| Marcar conta cortesia (área admin) | | | | Não; só `platform_billing` e `platform_admin` |
| Marketing com gasto (P1) | ✅ + MFA | | | |
| Kill switch do agente (tenant e canal) | ✅ | | | ✅ |
| Pausar automações e bloquear outbound do tenant (`kill_switches` `automations`, `all_outbound`) | ✅ | | | ✅ |
| Habilitar ou pausar ligações num número; kill switches `voice` e `calls` (proposta, ADR 0027) | ✅ + MFA | | | ✅ |
| Conteúdo: biblioteca, kit de marca, gerar mídia, editar e exportar vídeo (ADR 0032), criar, aprovar e publicar post, aceitar item do plano do estrategista, conectar Instagram e Página (P3, proposta, ADR 0028 e 0032) | ✅ | | | |
| Criar o próprio avatar e dar o aceite em vídeo com ele; revogar (P3, proposta) | ✅ + MFA, só o próprio | ✅ + MFA, só o próprio | | |
| Clone de voz: gravar amostras e consentir, só a própria voz (proposta, ADR 0026) | ✅ | ✅ | | |
| Revogar clone de voz | ✅ | Só o próprio | | |
| Transcrito e resumo de ligação (proposta) | ✅ | ✅ | ✅ | Concessão `content_read` com `include_health_content` |
| Metadados operacionais (filas, erros, status de integração) e auditoria do tenant sem motivo nem diff (aba Auditoria do admin; DEC-81) | | | | ✅ |
| Detalhe do rastro de decisões do agente em `/admin/evals` (F-IAG-11; DEC-81) | | | | Concessão `content_read`, sem `include_health_content` |
| Replay de `dead` da `outbox`, por item e em lote por tipo, clínica e intervalo (lote proposto, ACE-33; decidido em 25/11/2026). Sem concessão, porque a `outbox` não guarda conteúdo | | | | ✅ |

Edição por seção da configuração segue [Configurações, quem edita](configuracoes/ciclo-de-vida.md#quem-edita); o `PATCH` do rascunho recusa com 403 a seção que o papel não edita. Os papéis de plataforma `platform_billing` e `platform_admin` (ACE-10, 10/11/2026) cuidam de cobrança e de planos e entitlements, inclusive a marcação de cortesia (decidido em 25/11/2026), também sem acesso a conteúdo ([Modelo de dados](modelo-de-dados/identity-e-tenancy.md#platform_roles-global)). Suspender e reativar a conta de uma clínica (tela Clínica do admin) é só do `platform_admin`, com motivo, step-up e `audit_logs` (MS-33; DEC-80, decidido em 25/11/2026). Encerrar o contrato de uma clínica (levá-la a `closed`) é só do `platform_admin`, com step-up, motivo e `audit_logs` (MS-43). Executar a anonimização de um contato num pedido de eliminação é só do `platform_admin`, com step-up e `audit_logs` (MS-38) (decidido em 25/11/2026). O primeiro `platform_admin` de cada ambiente nasce pelo job `bootstrap-platform-admin` ([Seeds](../04-infra/ambientes-e-deploy.md#seeds); decidido em 25/11/2026).

- Não existe papel com acesso irrestrito a conteúdo (requisito da S13 da v0, admin com acesso amplo).
- Conteúdo de conversa e dados de contato de um tenant exigem `support_grants`: escopo (`config` ou `content_read`; nenhum escopo dá escrita em conversa ou contato), motivo, quem aprovou (sempre um `platform_admin`, nunca o solicitante; decidido em 25/11/2026), expiração curta. Conteúdo de saúde (notas, texto de mensagem) só com `include_health_content`. Todo acesso com concessão gera `audit_logs`.
- Papel do agente (`sales_agent`) e do worker (`system_worker`) não são usuários: são atores de auditoria (`actor_type` `agent` e `system`, [Estados e enums](modelo-de-dados/estados-e-enums.md#atores)) com permissões fixas no código das tools. O agente fica restrito ao contato da conversa (SYS-AI-15, AT-23).
- 404 para recurso de outro tenant, para não revelar existência.

## MFA

| Quem | MFA |
|---|---|
| `owner` | Obrigatório (TOTP no Identity Platform). Exigido de novo (step-up) para marketing com gasto, troca de conexões, rollback e publicação de release quando o gate da seção pede ([gates por seção](configuracoes/ciclo-de-vida.md)) |
| `platform_support_scoped` | Obrigatório |
| `staff` | Obrigatório (TOTP no Identity Platform; [ADR 0034](../adr/0034-mfa-obrigatorio-para-staff.md), DEC-72, decidido em 25/11/2026) |
| `read_only` | Opcional: cadastro voluntário de cada pessoa em Meu perfil, sem controle do owner (DEC-78, decidido em 25/11/2026) |

Step-up também para habilitar ligações num número e, para o locutor, para consentir o clone (proposta). No P3, para a pessoa retratada, ao consentir e criar o próprio avatar (SYS-CNT-05, MS-73; proposta, ADR 0029).

O Identity Platform não obriga MFA por papel. A imposição é da `api`:

- **Obrigatoriedade:** para `owner`, `staff` e todo `platform_role` (`platform_support_scoped`, `platform_billing`, `platform_admin`), como decidem o [ADR 0009](../adr/0009-identity-platform.md) e o [ADR 0034](../adr/0034-mfa-obrigatorio-para-staff.md), a criação da sessão exige o claim `firebase.sign_in_second_factor` no ID token. Sem ele, a `api` não cria o cookie e o `web` leva ao cadastro do segundo fator.
- **Step-up:** o session cookie guarda o `auth_time` do login original, então não serve para provar autenticação recente. Nas operações sensíveis, o cliente reautentica com segundo fator, envia o ID token fresco junto da chamada e a `api` valida `auth_time` recente (≤ 5 min, ACE-17, 10/11/2026) e o claim de segundo fator na própria operação.
- **Sessão e revogação:** cookie com validade definida (5 dias para console, 8 h para papel de plataforma; ACE-17). A `api` verifica com `verify_session_cookie(check_revoked=True)`, com cache curto (60 s, ACE-17) para não consultar a revogação em toda request. Logout e troca de senha revogam os refresh tokens; a revogação vale no fim do cache. Identity Platform fora do ar (proposta da revisão de infraestrutura de 12/11/2026, ACE-43): a `api` separa "revogado" de "IdP indisponível". No segundo caso, aceita o cookie com assinatura e validade conferidas localmente (chaves públicas em cache) e mantém a última resposta de revogação conhecida, para que uma falha do IdP não derrube console, inbox e handoff de todas as clínicas. Login e criação de sessão param até o IdP voltar. Alerta em [observabilidade.md](../04-infra/observabilidade.md#alertas).
- **Reset do segundo fator** (decidido em 25/11/2026): o `owner` reseta o de `staff` e `read_only` da própria clínica, com step-up e `audit_logs`. A operação reseta o de qualquer usuário só a pedido do `owner` da clínica pelo canal cadastrado (e-mail da conta), depois de confirmar com o próprio usuário por e-mail no endereço da conta dele, e grava `audit_logs`. O reset do próprio `owner` exige o pedido de outro `owner` da clínica ou, se ele for o único, do contato contratual da clínica. Procedimento no runbook do MS-38.

## RLS e isolamento entre tenants

- RLS com `set_config('app.tenant_id', :tenant_id, true)` em toda transação, mais filtro no repositório ([dados](dados-e-tenancy.md#rls)). Nunca `SET LOCAL` montado por interpolação.
- `tenant_id` nunca vem do corpo da request: sessão (api), função de resolução da conta de canal (webhooks) ou payload gerado pelo sistema (worker), conferido contra a linha de `outbox` da task, com o produtor da task conferido por rota (proposta, ACE-43, [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks)).
- FKs compostas com `tenant_id`.
- Testes cross-tenant e IDOR por rota no CI bloqueiam merge (NFR-06, AT-01, AT-09).
- Contexto do LLM é montado só com dados do tenant da conversa; tools recebem tenant injetado.
- Logs e métricas usam `tenant_hash`, não nome de clínica.
- Acesso da operação da plataforma entre tenants: [dados](dados-e-tenancy.md#acesso-de-plataforma).

## Webhooks isolados

- Serviço `webhooks` separado da `api`: outro host no Load Balancer, outra service account, sem rota de usuário.
- O `webhooks` grava só `provider_event_dedup`, `inbound_events` (evento normalizado) e `outbox`, cria a task `inbound-process` (ou `delivery-status`, para status de entrega) e marca a linha `enqueued` por `mark_outbox_enqueued`. Contato, conversa, janela e origem são resolvidos no `worker` ([backend](backend-e-modulos.md#regras-de-dependência)).
- A restrição vale no banco: o `webhooks` usa o papel `autosales_ingress`, com `INSERT` só nessas tabelas e `EXECUTE` só nas funções de resolução de tenant e em `mark_outbox_enqueued` ([dados](dados-e-tenancy.md#operações-cross-tenant)). Não faz `SELECT` em tabela nenhuma.
- O material de verificação vem da própria função de resolução: `resolve_channel_account` devolve o App Secret cifrado do `app_secret_ref` (`ciphertext`, `wrapped_dek`, `kms_key_version`) e o `verify_token_hash`; `resolve_watch_channel` devolve o `watch_token_hash`. Token recebido é comparado por hash, em tempo constante. Segredos do modo `tech_provider` e do Asaas (conta da plataforma) vêm do Secret Manager. No IAM, o `webhooks` decifra só esse App Secret (`tenant-credentials`) e não tem acesso a LLM nem a Google.
- Verificação de assinatura antes de qualquer parse de negócio (Meta `X-Hub-Signature-256`, Google `X-Goog-Channel-Token`). Falha = 401 sem efeito colateral (SYS-CH-01).
- Rotação sem janela de 401 (proposta da revisão de infraestrutura de 12/11/2026, ACE-43). Quando a clínica troca o App Secret do modo `own_app` no console, o anterior continua aceito por 24 h depois de `rotated_at`: `resolve_channel_account` devolve os dois (`app_secret_ref` e `previous_app_secret_ref`; regra em [rotação e revogação](modelo-de-dados/integracoes.md#rotação-e-revogação)) e a assinatura vale com qualquer um, com métrica de qual aceitou. Segredos da plataforma seguem a rotação de [gcp-topologia.md](../04-infra/gcp-topologia.md#secret-manager).
- Asaas não assina o corpo: manda um token fixo no cabeçalho `asaas-access-token`, comparado em tempo constante. Por isso nenhum evento do Asaas tem efeito sem o `worker` reconsultar a cobrança na API ([ADR 0022](../adr/0022-asaas-como-provider-de-pagamentos.md), VER-56).
- Replay: dedup por ID de evento do provider.
- Corpo máximo limitado.
- Cloud Armor no host de webhooks: **sem** regras OWASP CRS de inspeção de corpo (texto de paciente dentro do JSON gera falso positivo de SQLi/XSS) e sem rate limit por IP; na borda ficam só limite de corpo, método e caminho ([gcp-topologia](../04-infra/gcp-topologia.md#load-balancer-e-cloud-armor)). A Meta entrega de poucos IPs e em rajadas; um 403 vira atraso, reentrega e, se persistir, desativação do webhook pela Meta. A defesa principal é a assinatura validada no app. 403/429 do Cloud Armor nesse host geram alerta P1 (proposta, ACE-42, [observabilidade](../04-infra/observabilidade.md#alertas)).
- `worker` não é público: só Cloud Tasks e Cloud Scheduler invocam, com OIDC e IAM. Uma SA invocadora por produtor, e o `worker` confere qual produtor pode chamar cada rota: o `webhooks` comprometido não cria task fora dos seus kinds nem chama `/cron/*` (proposta, ACE-43, [gcp-topologia](../04-infra/gcp-topologia.md#cloud-tasks)).
- Webhook pós-chamada do provider de voz (proposta, ADR 0027): HMAC verificado antes do parse em `/webhooks/voice/elevenlabs`. O serviço `voice` só aceita request com token por agente no header `Authorization`, comparado por hash em tempo constante; o token não fica no banco nem na URL. O `voice` usa o papel `autosales_app` e não decifra `tenant-credentials`.

## Segredos e credenciais

Decisão em [ADR-0011](../adr/0011-segredos-kms-e-secret-manager.md).

| Tipo | Onde | Exemplo |
|---|---|---|
| Segredo da plataforma | Secret Manager, injetado como variável no Cloud Run | Chave de LLM, chave e token de webhook do Asaas, segredo do Identity Platform |
| Credencial por tenant | Tabela `integration_credentials`, cifrada com envelope KMS; referida por `credential_ref` | Token WhatsApp, App Secret do app Meta da clínica, refresh token Google, token CAPI |
| Senha de banco | Não existe: IAM database auth | |

Envelope por credencial:

- DEK aleatória (AES-256-GCM) cifra o segredo; a DEK é cifrada pela KEK no Cloud KMS (chave por ambiente, rotação automática).
- **AAD** = `tenant_id` + tipo da credencial + `credential_id`. Um blob copiado para outro tenant não decifra.
- Credencial decifrada vive só na memória da chamada e nunca vai para log, trace ou mensagem de erro. Exceção (proposta, ACE-43): o App Secret do modo `own_app` fica em cache de 5 min na memória da instância do `webhooks`, para que webhook com assinatura falsa não custe banco nem KMS ([integrações](integracoes.md#webhooks)).

Duas chaves KMS por ambiente, com papéis diferentes:

| Chave | Protege | `api` | `webhooks` | `worker` |
|---|---|---|---|---|
| `tenant-credentials` | Tokens WhatsApp, App Secret, refresh token Google, token CAPI, token de anúncios | Só cifra (grava credencial nova) | Decifra (só para obter o segredo de verificação) | Cifra e decifra |
| `pii-fields` | Colunas `*_ciphertext`: `contact_channel_identities.external_id_ciphertext`, `users.phone_ciphertext`, `notification_recipients.phone_ciphertext` | Cifra e decifra (o console exibe o telefone) | Nenhum | Cifra e decifra (cria contato no `inbound-process`) |

- Modelo escolhido: a `api` nunca decifra credencial de integração. Disponibilidade no console lê a projeção `calendar_busy_blocks`; reservar, remarcar e cancelar pelo console fazem na `api` só as checagens de banco e a reserva provisória (409 ou 422 na hora) e viram task no `worker`, com resposta 202 e resultado por SSE ([integrações](integracoes.md#regras-comuns), [PRD 6.3](../02-requisitos/system-prd/06-apis-e-tools.md)).
- `pii-fields`: DEK por tenant, cifrada pela chave KMS, decifrada uma vez e mantida em cache curto na memória da instância. Não há chamada ao KMS por linha. Onde a DEK cifrada de cada tenant fica guardada, qual DEK cifra `users.phone_ciphertext` (`users` é tabela global) e o tempo do cache estão a definir (VAL-62).
- IAM refletido em [gcp-topologia](../04-infra/gcp-topologia.md#service-accounts): `sa-api` com `cryptoKeyEncrypter` em `tenant-credentials` e `cryptoKeyEncrypterDecrypter` em `pii-fields`; `sa-webhooks` só `cryptoKeyDecrypter` em `tenant-credentials` e `sa-worker` com `cryptoKeyEncrypterDecrypter` nas duas.

Lição da v0 (S3): tokens de WhatsApp, de conversões da Meta e o segredo de sincronização de agenda ficavam em texto puro, protegidos só por RLS, e um deles chegava ao navegador. Por design, o schema de configuração não tem campo de segredo e a API nunca devolve credencial ([Configurações, segredos](configuracoes/validacao-segredos-e-auditoria.md#segredos)). Nenhuma credencial da v0 é reaproveitada: a clínica conecta WhatsApp, Google e Meta no onboarding, com token novo.

Voz (proposta, ADR 0026): o Google Cloud TTS (PROJ-4) é chamado pela identidade do `worker`, sem chave. A chave da ElevenLabs (PROJ-5) fica no Secret Manager, usada só pelo `worker`. Nenhuma chave de voz por tenant.

## Logs sem PII

- Logs JSON com campos fixos: `trace_id`, `tenant_hash`, `module`, `event`, `code`, IDs internos.
- Proibido em log, trace e atributo de span: texto de mensagem, transcrição, telefone, e-mail, nome, CPF, token, payload bruto de webhook.
- Um filtro de redação no logger remove padrões de telefone, e-mail e CPF como segunda barreira. Teste unitário com exemplos.
- Payload de webhook para depuração só em fixture anonimizada, nunca em log de produção.
- Mensagem de exceção conta como log: erro de banco e de validação vai só com tipo, SQLSTATE e nome da constraint, sem os valores (proposta, ACE-42, regras em [observabilidade](../04-infra/observabilidade.md#logs)).
- Exceção (proposta, ACE-42): registros de acesso à aplicação (IP, data e hora) por 6 meses, exigidos pelo Marco Civil da Internet (art. 15), num bucket de logs separado, com acesso restrito ([observabilidade](../04-infra/observabilidade.md#logs)). Prazo no JUR-12. Esses logs guardam a URL inteira: PII e token não vão em query string.
- Prompt montado e saída bruta do LLM não são guardados nem logados. O turno é reconstruível por `agent_turns` (`config_release_id`, `platform_bundle_version`, `effective_hash`, modelo) e pelas mensagens referenciadas. Argumentos e resultados de tools ficam em `tool_calls`, com a retenção do conteúdo de mensagem ([dados](dados-e-tenancy.md#retenção)). Traces carregam só IDs e contagens de tokens.
- Também proibidos (proposta): transcrito e áudio de ligação, amostra de voz e `provider_voice_ref` junto do nome da pessoa.
- Detalhes de stack e alertas em [observabilidade](../04-infra/observabilidade.md).

## CPF, RG e dados de cadastro

Requisito: coleta mínima (PRD 10.2, DEC-10, 10/11/2026). `contacts` não tem CPF, RG, endereço nem campo clínico estruturado; campos extras só por tenant em `privacy.contact_optional_fields`, com base legal ([Modelo de dados, `contacts`](modelo-de-dados/crm.md#contacts)).

Na v0, o cadastro de pacientes guarda CPF, RG, data de nascimento e observações em texto livre. Tratamento no modelo novo (DEC-10 e JUR-05, 10/11/2026; fecha esse ponto do [ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)):

| Dado da v0 | No modelo novo |
|---|---|
| CPF, RG, endereço | Não existem (JUR-05). Se uma clínica pedir o recurso depois, entra por ADR próprio com finalidade e campo cifrado (`pii-fields`), exibição mascarada e fora de busca, export, prompt e integrações |
| Observações do paciente | `notes` com `contact_id`. Classe SAÚDE: retenção de conteúdo, fora de log, de prompt de marketing, de CAPI e de qualquer integração |
| Data de nascimento | `contacts.birth_date`, só se a clínica ligar `birth_date` em `privacy.contact_optional_fields` com base legal (DEC-10). Usada por F-AUT-07 |

## LGPD (PRD 10.2)

| Exigência do PRD | Como a arquitetura atende | Pendente fora da engenharia |
|---|---|---|
| Papéis de controlador e operador | Dados segregados por tenant; plataforma não usa dado de um tenant para outro nem para treinar modelo | Contrato e DPA com cada clínica |
| Dados de saúde são sensíveis | Texto livre tratado como potencialmente sensível: retenção própria, sem log, sem envio a ads; nenhum campo clínico estruturado | Bases legais por finalidade |
| Coleta mínima | Agente coleta nome, canal e interesse; sem CPF, anamnese ou histórico no P0 | |
| Retenção, exportação, eliminação | Política por tipo ([dados](dados-e-tenancy.md#retenção)); jobs de expurgo; exportação por contato e por tenant | Prazos finais |
| Direitos do titular | `data_subject_requests` (acesso, correção, exportação, eliminação, oposição) e anonimização do contato (F-PRV-05), com `audit_logs` | Canal de atendimento ao titular |
| Subprocessadores e transferência internacional | Dados e compute em `southamerica-east1`; provider de LLM avaliado por residência e retenção ([ADR-0002](../adr/0002-regiao-e-residencia-de-dados.md), [ADR-0012](../adr/0012-provider-de-llm.md)) | Lista de subprocessadores (JUR-15; a parte do adendo da clínica piloto fecha antes do go-live, no MS-38), avaliação de transferência (JUR-13) |
| Incidentes | Auditoria, logs sem PII, runbook "isolamento entre tenants / vazamento" | Responsável, notificação à ANPD |
| Publicidade de profissão regulamentada | Policy pack por conselho e aprovação humana de criativo | Revisão por profissional responsável |
| Voz usada para clone é dado biométrico (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) | Só a própria voz, consentimento do locutor separado do contrato de trabalho, gravação do consentimento, revogação imediata. Bucket só de voz: lifecycle de 7 dias nas amostras, soft delete desligado, Data Access audit logs. Gravação do consentimento apagada com a voz, prova por hash. Voz apagada no provider, mais o cron `voice-orphan-sweep`. Classe BIOMETRIA (JUR-26, decidido em 11/11/2026) | Texto do termo do locutor (JUR-18) |
| Transcrito de ligação (proposta, [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md) item 8) | Aviso de transcrição na primeira fala, composta por código; só transcrito, recebido pelo webhook; nenhum áudio, nem no provider (ZRM); classe CONTEÚDO (JUR-28, decidido em 11/11/2026) | Base legal do atendimento (JUR-01) |
| Provider de voz fora do Brasil (proposta, [ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10) | Só provider que não guarda e não treina: Google Cloud TTS (PROJ-4) e ElevenLabs Enterprise com ZRM (PROJ-5). DPA com as cláusulas da ANPD, acordo para dado de saúde, exclusão a pedido. Provider recebe só o texto a falar e IDs opacos (JUR-27, decidido em 11/11/2026) | Lista de subprocessadores (JUR-15) |
| Rosto e voz usados em avatar são dado biométrico (P3, proposta, [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md) item 9) | Só a própria pessoa, termo separado do contrato de trabalho, gravação do consentimento, aceite dela em cada vídeo, revogação imediata. Gravação de cadastro no bucket de biometria, apagada em até 7 dias. Avatar apagado no fornecedor na revogação, com evidência; cron de órfãos | Termo do retratado, conteúdo já publicado na revogação e guarda da gravação (JUR-30) |
| Conteúdo gerado e fornecedores de geração (P3, proposta, [ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md)) | Nenhum dado de paciente no prompt nem na biblioteca; só fatos aprovados; policy pack antes de gerar; marca de IA; conta da plataforma com opt-out de treino; resultado copiado para o nosso bucket | Regras do conselho e rótulo de IA (JUR-31); transferência, treino e termos dos fornecedores (JUR-32) |
| Vídeo próprio e áudio enviado à transcrição (P3, proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md) item 9) | Vídeo próprio segue a regra da biblioteca: sem imagem nem voz de paciente; pessoa identificável só da equipe, com consentimento. O provider de transcrição recebe só a faixa de áudio, com IDs opacos, chamado só pelo `worker`; preferência por serviço do Google, sem subprocessador novo. Legenda é texto publicado: policy pack e lint de PII. Prévias e intermediários no bucket `assets`, com lifecycle próprio | Cobertura de DPA do provider de transcrição (VER-66, JUR-32) |
| Trilha sonora de vídeo (P3, proposta, [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md) item 5) | Só áudio com direito de uso comprovado: enviado pela clínica com declaração de direitos gravada no asset ou, se o DEC-70 aprovar, catálogo licenciado pela plataforma. Sem declaração, o render é recusado por código (SYS-CNT-11). Sem biblioteca de música da Meta | Direitos autorais e responsabilidade por declaração falsa (JUR-33); origem da trilha (DEC-70) |

Consentimento: `consent_records` (eventos, append-only) e `contact_consents` (estado atual por finalidade), finalidades em `privacy.purposes_enabled`; checagem no instante do envio (invariante 8). Opt-out (`privacy.opt_out.keywords` e classificador de intenção) é regra do router, não decisão do modelo: revoga as finalidades para envio automático e cancela jobs futuros (AT-07).

Termo de consentimento do procedimento: entra no produto até o PROJ-4 (DEC-37, 10/11/2026), assinado no Autentique ([ADR 0023](../adr/0023-autentique-para-termo-de-consentimento.md), DEC-51). O Autentique vira suboperador com dado de saúde; o PDF assinado é classe SAÚDE no bucket `autosales-{env}-documents`. Base legal, retenção e DPA estão pendentes em JUR-22, que bloqueia a feature.

Documentos do paciente e evolução clínica ([ADR 0024](../adr/0024-documentos-do-paciente-e-prontuario.md)): o documento enviado é classe SAÚDE, vai pelo WhatsApp e seu texto entra no contexto do agente; base legal e retenção em JUR-25 (PROJ-4). A evolução clínica é escrita só por quem atendeu, não entra no contexto do agente de conversa e tem guarda mínima de 20 anos (Lei 13.787/2018); regras em JUR-24 (P1).

## Modelo de ameaças (PRD 10.3)

| Ameaça | Controle | Teste que bloqueia release |
|---|---|---|
| Vazamento cross-tenant | RLS + filtro + tenant injetado + FKs compostas | Suite cross-tenant/IDOR por rota |
| Webhook forjado | Assinatura por conta, verificação antes do parse, serviço isolado | Fixture com assinatura inválida não gera efeito |
| SSRF no download de mídia | Fetch só no worker, allowlist de esquema e porta, bloqueio de IP privado e metadata, sem seguir redirect para rede interna, limite de tamanho. A importação de URL do site saiu do escopo (SYS-CFG-03 retirado, DEC-34, 10/11/2026) | Teste com URL interna e redirect |
| Prompt injection | Conteúdo externo como dado; tools allowlisted; policy fora do modelo; validador de saída | Suite adversarial do eval (AT-09, AT-10) |
| Abuso de cadastro (trial não existe, mas cadastro é aberto) | `signUp` pelo cliente desligado no Identity Platform e reCAPTCHA Enterprise no cadastro, validado pela `api` (`createAssessment`), já que o usuário é criado pelo Admin SDK; rate limit do Cloud Armor em `POST /api/v1/tenants`; verificação de e-mail; tenant em `onboarding` sem canal até a ativação (proposta de reforço, ACE-43) | Teste de limite |
| Abuso do Simulador com a conta em `onboarding` (liberado sem trial, DEC-07) | Teto próprio de custo do Simulador por tenant, `limit.sandbox_llm_cost_daily_micros`, fora do teto de produção; acima dele a sessão para com aviso (proposta, ACE-45, [budgets](agent-runtime.md#budgets-e-limites)). Sandbox sem envio nem reserva real (SYS-ID-03) | Teste do teto de custo do Simulador; teste de volume irregular com a conta em `onboarding` (PRD 13.2) |
| Tentativa de senha em massa (credential stuffing) contra conta sem MFA (proposta, ACE-43) | O login vai do navegador direto ao Identity Platform, fora do Cloud Armor. Controles no Identity Platform: reCAPTCHA Enterprise no login por senha, proteção contra enumeração de e-mail, chave de API restrita por referrer ([gcp-topologia](../04-infra/gcp-topologia.md#identity-platform)); MFA obrigatório para `owner` | Teste de login sem token do reCAPTCHA recusado em staging |
| Manipulação de orçamento (P1) | Aprovação de revisão com hash, `BudgetGuard`, MFA step-up | AT-11, AT-12, AT-13 |
| Replay de tool call | `appointment_intents.idempotency_key`, `agent_turns.trigger_key` e `Idempotency-Key` | AT-02, AT-04 |
| Roubo de credencial | Envelope KMS com AAD; `tenant-credentials` decifrada só por `worker` e `webhooks`; rotação; nada em log; decrypt registrado nos Data Access logs do KMS; chaves do Asaas presas ao IP de saída do `worker`, se o Asaas permitir (proposta, ACE-43) | Teste de que a `api` não decifra `tenant-credentials` (IAM e caminho de código) |
| Alteração maliciosa de agenda | Verificação do contato para remarcar/cancelar (PRD 4.5, SYS-SCH-05), auditoria | AT novo, aceito em ACE-16 (10/11/2026): remarcar ou cancelar sem verificação do contato é negado |
| Exposição em agenda compartilhada | Título neutro, mínimo de dado no evento | Revisão de payload do adapter |
| Mensagem sem permissão | Checagem de janela, template, consentimento e opt-out no envio (SYS-CH-04) | AT-07 |
| Exfiltração para ads | Allowlist de payload CAPI; marketing só com agregados | Teste de contrato do adapter |
| Acesso indevido da operação | `support_grants` com expiração e auditoria | Teste de rota admin sem concessão (espera 403 `SUPPORT_GRANT_REQUIRED`; DEC-79) |
| Clone não autorizado ou deepfake da equipe (proposta) | Só o próprio usuário grava, step-up, termo e gravação de consentimento, voz nunca sai do tenant, declaração de IA na ligação | AT-28 |
| Request forjada ao `voice` (proposta) | Token por agente no header, hash em tempo constante, limite de corpo no Cloud Armor | Fixture com token inválido não gera efeito |
| Abuso de ligação ativa: custo e restrição da Meta (PROJ-6, proposta) | Permissão vigente, finalidade transacional, suspensão depois de 2 não atendidas, teto diário | AT-29 |
| Instrução falada na ligação (proposta) | Transcrito é dado; histórico vem do nosso log | Suíte adversarial em texto pelo `call_turn` |
| Dado de paciente ou conteúdo proibido em geração de mídia (P3, proposta) | Lint de PII e policy pack antes da chamada ao fornecedor; biblioteca sem imagem de paciente; entradas do estrategista só com agregados | AT-32 |
| Avatar usado sem consentimento ou depois da revogação (P3, proposta) | Só o próprio usuário cria, step-up, aceite da pessoa em cada vídeo, revogação bloqueia geração na hora e apaga no fornecedor | AT-31 |
| Instrução embutida em texto vindo do provider de anúncios (P3, proposta) | O estrategista trata nome de anúncio e texto de post como dado e não tem tool de publicar, gastar ou gerar | AT-33 |
| Trilha sem direito de uso ou legenda automática errada em vídeo publicado (P3, proposta, R-38) | Declaração de direitos obrigatória no áudio, checada no render (SYS-CNT-11); legenda editável, com policy pack e lint de PII; toda mudança no plano de edição invalida a aprovação | AT-36 |
| Edição que muda a fala do avatar (P3, proposta, R-33) | Em vídeo com avatar, a ordem das cenas com fala é fixa e o corte só é permitido nos limites de cena; reordenar cenas ou cortar dentro da fala é bloqueado por código; vídeo editado pede de novo o aceite da pessoa retratada | AT-36 |
| Request forjada ao webhook de geração (P3, proposta) | Assinatura do fornecedor verificada antes do parse; dedup; resultado conferido por `get_job` | Fixture com assinatura inválida não gera efeito |

Critério de liberação do PRD 13.1: "nenhum bug P0 aberto de segurança, perda de dados, cobrança incorreta ou ação externa não autorizada; cenários de falha parcial demonstrados em staging; runbooks acessíveis; política de privacidade, integrações e consentimento revisados."
