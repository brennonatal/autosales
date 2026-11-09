# 0011. Segredos: Secret Manager e envelope com Cloud KMS

- **Status:** Proposta
- **Data:** 08/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md), [0014](0014-calendar-provider-google.md), [0017](0017-migracao-por-clinica-sem-dual-write.md), PRD seções 5.2 (`credential_ref`) e 10.1

## Contexto

Situação atual (glow-hub-docs, `SECURITY.md`):

| Segredo | Onde está |
|---|---|
| Service role do Supabase | Edge Secrets e credenciais do n8n |
| Chaves de OpenAI, WhatsApp, Meta Ads | Edge Secrets |
| Token da Meta por clínica | `whatsapp_instances.access_token`, texto puro |
| Token de conversões da Meta | `agent_configs.meta_capi_token`, texto puro |
| Secret do webhook de agenda | `agent_configs.calendar_sync_secret`, texto puro, e nó do n8n |
| Chave das rotinas | `app_config.cron_key` |
| Google Calendar, Postgres, Redis, OpenAI do agente | Credenciais do n8n |

Pendências registradas: rotacionar credenciais que passaram por chat, autorização fixa em nós HTTP do n8n, tokens em texto puro protegidos só por RLS.

O PRD pede tokens de integração criptografados, acesso por serviço, rotação e scopes mínimos (10.1), e referencia credenciais por `credential_ref`.

## Decisão

**Segredos da plataforma** (chaves de API da plataforma, chave de LLM, client secret do OAuth do Google, app secret do futuro app Tech Provider da plataforma):
- Secret Manager, replicação gerenciada pelo usuário em `southamerica-east1`.
- Acesso por service account de cada serviço Cloud Run, com papel `secretAccessor` só nos segredos que usa.
- Montados como variável ou volume na revisão do Cloud Run; nunca no repositório nem em `.env` versionado.

**Credenciais por tenant** (token de System User do WhatsApp, app secret e verify token do app Meta de cada clínica no modelo `own_app`, refresh token do Google, token CAPI/Marketing da Meta):
- Tabela `integration_credentials` (`id`, `tenant_id`, `provider`, `kind`, `ciphertext`, `wrapped_dek`, `kms_key_version`, `created_at`, `rotated_at`, `revoked_at`; colunas exatas em [modelo de dados](../03-arquitetura/modelo-de-dados.md#integrações)). Entidades de integração guardam só `credential_ref`.
- Criptografia envelope: DEK aleatória por credencial, AES-256-GCM local, DEK cifrada pela chave KMS `tenant-credentials` do keyring `autosales` (`southamerica-east1`, rotação automática; ver [gcp-topologia](../04-infra/gcp-topologia.md#cloud-kms)).
- AAD = `tenant_id` + `kind` + `credential_id`, para que um ciphertext copiado para outro tenant não decifre.
- Separação de papéis: `api` tem só `encrypter` (grava token no callback OAuth). `webhooks` tem `decrypter` porque decifra o app secret da clínica para validar `X-Hub-Signature-256` e o verify token do desafio. `worker` tem `decrypter` para chamar providers. Cada decrypt fica nos Data Access logs do KMS.
- Segunda chave no mesmo keyring, `pii-fields`, para campos pessoais cifrados (telefone e e-mail de contato), com DEK por tenant em cache curto. Papéis por serviço em [segurança e LGPD](../03-arquitetura/seguranca-e-lgpd.md#segredos-e-credenciais).
- **Regra:** toda chamada a provider com credencial de tenant passa pelo `worker` (outbox/task, resposta assíncrona ou polling). Vale para ações do console: listar agendas após o OAuth, testar conexão, ler Meta Marketing, enviar mensagem manual do inbox. A `api` não recebe `decrypter`; exceção exige ADR e, de preferência, chave KMS por provider.

**Autenticação entre serviços:** Cloud Scheduler e Cloud Tasks chamam o `worker` com token OIDC da service account. Some a `cron_key` compartilhada.

**Na migração:** nenhum segredo do as-is é copiado em texto puro. O Google é reconectado por OAuth ([0017](0017-migracao-por-clinica-sem-dual-write.md)). Os dois segredos da Meta têm tratamento diferente:

| Segredo | Na janela | Na F5 |
|---|---|---|
| Token de System User | Novo token gerado e cadastrado cifrado. Gerar token novo não revoga o antigo, que segue válido para o n8n. Se a geração falhar, o token atual entra cifrado como fallback ([cutover](../05-migracao/cutover-por-clinica.md), passo 10) | Token antigo revogado |
| App Secret do app da clínica | **Não é resetado.** Na Meta, o reset invalida o secret anterior na hora, e o app é o mesmo que o WhatsApp Trigger do n8n usa. Resetar quebraria o rollback ([0017](0017-migracao-por-clinica-sem-dual-write.md)). O secret atual é cadastrado cifrado | Reset, depois do período de observação e do desligamento do n8n; novo valor cadastrado cifrado |

As rotações pendentes do as-is fecham na F5.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Um segredo do Secret Manager por tenant e provider | Viável em escala pequena, mas custo e cota por segredo/versão crescem com tenants e o controle de acesso fica por segredo. Envelope no banco escala sem novos recursos |
| `pgcrypto` com chave em variável de ambiente | Chave junto da aplicação, sem trilha de uso nem rotação gerenciada |
| Só criptografia at-rest do Cloud SQL | Protege disco, não protege contra leitura por quem acessa o banco ou um dump |
| Cloud KMS direto em cada token (sem DEK) | Funciona para tokens pequenos, mas cada leitura e escrita vira chamada KMS. Envelope permite cache controlado da DEK se necessário |

## Consequências

**Positivas**
- Token vazado de backup ou dump não é utilizável sem acesso à chave KMS.
- Trilha de auditoria de quem decifrou o quê.
- Fim de segredos em código e nós de fluxo.

**Negativas**
- Toda leitura de credencial chama o KMS (latência de rede, cota). Volume atual é baixo.
- Perder a chave KMS torna as credenciais irrecuperáveis. Destruição de versão de chave exige aprovação e tem período de espera.

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Cotas de requests do Cloud KMS para o volume de envios de WhatsApp (cada envio decifra o token, ou cache curto em memória).
- [ ] Biblioteca: Tink (com KMS) ou `cryptography` + cliente KMS.
- [ ] Inventário completo de segredos do as-is antes do cutover, sem copiar valores para docs.
- [ ] Se a credencial do WhatsApp Trigger no n8n depende do App Secret atual até a F5, e a data do reset por clínica.
