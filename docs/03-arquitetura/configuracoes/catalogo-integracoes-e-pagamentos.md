# Catálogo: integrações e pagamentos

Parte do [Catálogo de configurações](../configuracoes.md#catálogo-de-configurações), que traz a legenda de escopo e os tipos compartilhados (`WeeklySchedule`, `Money`, `Ref<X>`).

## Integrações

O release só aponta para conexões. Estado, conta e credencial ficam no registro:

| Registro | Configuração que aponta para ele | Credencial |
|---|---|---|
| `channel_accounts` (WhatsApp) | `channels.overrides.<id>`; ativação do agente no número é kill switch operacional | `credential_ref` do token e do App Secret |
| `channel_accounts` (ligações, proposta) | `agent.voice.calls.*`; habilitar no número é controle operacional (`calling_status`) | Nenhuma credencial nossa: o agente do provider de voz guarda a configuração SIP; o `voice` compara o hash do token (`voice_agent_token_hash`) |
| `calendar_connections`, `calendar_mappings` (Google) | `professionals[].agent_bookable` exige mapeamento ativo | `credential_ref` do OAuth |
| `ad_account_connections` (Meta Ads, P1) | `marketing.*` | `credential_ref` do OAuth |
| `payment_accounts` (Asaas, P1) | `services[].payment` exige subconta ativa | `credential_ref` da chave da subconta |
| `conversion_api_connections` (Meta CAPI) | `marketing.conversions_api.connection_id` | `credential_ref` do token; o pixel ID fica na conexão |

Conexão quebrada não muda o release: a validação do próximo candidato falha, o checklist de ativação (F-ONB-02) mostra a pendência e o agente cai no comportamento seguro (ex.: não agenda naquela agenda, faz handoff).

## Pagamentos (`payments`, P1)

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `payments.invoice_mode` | enum `off`, `manual`, `on_payment` | `off` | T | Sim | Emissão de NFS-e da cobrança paga (F-FIN-08). Exige dados fiscais completos na subconta e `module.invoicing` |

A cobrança por serviço fica em [`services[].payment`](catalogo-clinica-e-agenda.md#serviços-e-preços-informativos-services). Custos e margem alvo da precificação (F-FIN-09, proposta) e lançamentos manuais da DRE gerencial (F-FIN-10, proposta) não são chaves do release: ficam em tabelas do `payments` ([Classes de dado](classes-de-dado-e-armazenamento.md#três-classes-de-dado)).
