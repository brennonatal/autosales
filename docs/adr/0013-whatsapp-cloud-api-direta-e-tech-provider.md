# 0013. WhatsApp Cloud API direta e Tech Provider

- **Status:** Aceita (10/11/2026; parte 1 por ACE-19, parte 2 por DEC-31)
- **Data:** 08/11/2026
- **Relacionadas:** [0006](0006-cloud-run-como-compute.md), [0011](0011-segredos-kms-e-secret-manager.md), PRD seções 3.2, 10.1 e ADR-006

## Contexto

Modelo atual (glow-hub-docs, `docs/02-arquitetura/whatsapp-cloud-api.md`, `docs/01-produto/decisoes.md`, `docs/03-operacao/onboarding-clinica.md`):

- Só WhatsApp Cloud API oficial, sem QR code (`decisoes.md`).
- Cada clínica tem **app da Meta, WABA e System User próprios**. Token em `whatsapp_instances.access_token`.
- O webhook de cada app aponta para o WhatsApp Trigger do workflow n8n da clínica.
- Conexão manual. Por isso não há trial: a ativação depende de configuração feita pela equipe.
- Lições: criar a WABA só depois da verificação da empresa (uma ficou 6 semanas pendente); envio iniciado pela empresa exige forma de pagamento na WABA.
- "Tech Provider com Embedded Signup" está em "Para avaliar" e é o objetivo declarado.

O PRD deixa em aberto Cloud API direta vs BSP (ADR-006) e pede webhook isolado, validação de assinatura, replay e dedup (10.1, AT-02).

## Decisão

### Parte 1: app por clínica

Aceita em 10/11/2026 (ACE-19). Modelo da clínica piloto (DEC-31).

- Manter Cloud API direta com o app de cada clínica.
- O serviço `webhooks` recebe em `/webhooks/whatsapp/{channel_account_id}`, com ID opaco por conta de canal. O ID no caminho seleciona o app secret da clínica para validar `X-Hub-Signature-256` **antes** de interpretar o corpo, e o verify token do desafio `GET`.
- Depois de validar: dedup por `(provider, channel_account_id, provider_event_id)` em [`provider_event_dedup`](../03-arquitetura/modelo-de-dados/canais-e-conversas.md#provider_event_dedup) (`{wamid}` para mensagem, `{wamid}:{status}` para status), persistência, enqueue e resposta 200.
- O Channel Gateway modela `channel_accounts` com `onboarding_mode` (`own_app`, `tech_provider`) e `credential_ref`, para suportar os dois modelos.

### Parte 2: modelo para novas clínicas

Decidida em 10/11/2026 (DEC-31; registro em [decisões resolvidas](../pendencias/resolvidas/decisoes.md)).

| Opção | Como funciona | Prós | Contras |
|---|---|---|---|
| A. App por clínica (atual) | Cada clínica cria app, WABA e System User com ajuda da equipe | Já funciona; isolamento total entre clínicas | Onboarding manual de dias a semanas; impede trial e self-service |
| B. Tech Provider com Embedded Signup | Um app da plataforma; a clínica conecta a própria WABA por fluxo da Meta no console | Self-service; um webhook; clínica continua dona da WABA e paga a Meta direto | Exige verificação da empresa da plataforma, revisão do app e permissões; dependência de um app único |
| C. BSP (revenda via parceiro) | Parceiro hospeda o acesso e repassa a API | Onboarding pronto | Markup por mensagem, mais um subprocessador de conteúdo, intermediário extra entre a clínica e a Meta |
| D. Solution Partner | Nível de parceiro da Meta com linha de crédito própria | Controle de faturamento | Requisitos e volume muito acima da fase atual |

Critérios: tempo de onboarding, viabilidade de self-service e trial (PRD 17, item 1), custo por mensagem, subprocessadores com acesso a conteúdo, prazo e requisitos da Meta, passagem de clínicas do modelo A para o B.

**Decisão (DEC-31, 10/11/2026):** B para clínicas novas, com o pedido de Tech Provider já no PROJ-1, porque depende de prazo externo da Meta (a validar). O as-is registra 6 semanas de WABA pendente quando criada antes da verificação da empresa. A clínica piloto entra no modelo A. Sem aprovação a tempo, conexão assistida. Clínicas em A continuam em A até haver motivo para passar ao B. C e D descartados nesta fase.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Webhook único com roteamento pelo `phone_number_id` do corpo | Com app por clínica, o secret de assinatura depende do app; é preciso saber o app antes de confiar no corpo |
| API não oficial (QR code) | Decisão de produto do as-is: só API oficial |

## Consequências

**Positivas**
- Onboarding com app por clínica sem depender de aprovação da Meta.
- Código pronto para os dois modelos sem reescrever o gateway.

**Negativas**
- Enquanto houver app por clínica, cada app tem secret, token e URL próprios para administrar.
- Tech Provider cria dependência de um app único da plataforma: suspensão do app afeta todas as clínicas conectadas por ele.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Requisitos e prazo vigentes do programa Tech Provider e do Embedded Signup para WhatsApp.
- [ ] Permissões e revisão de app necessárias (gestão e mensagens do WhatsApp Business).
- [ ] Cobrança por mensagem de template e forma de pagamento da WABA no modelo B (VER-46).
- [ ] Conformidade com a política de IA dos termos da WhatsApp Business Solution (restrição a provedores de IA de propósito geral desde 15/01/2026). Descrever o uso como atendimento e agendamento da própria clínica na submissão do app Tech Provider.
- [ ] Se uma clínica do modelo A pode passar ao B sem trocar número nem perder templates aprovados.
- [ ] Ligações (WhatsApp Calling) no modelo A e no B: permissões de calling no Embedded Signup, limite de 2.000 destinatários por dia, SIP por número e efeito da troca A → B nas configurações de calling (proposta, [ADR 0027](0027-ligacoes-do-agente-pelo-whatsapp.md), VER-60). A política de IA dos termos também vale para chamadas (JUR-29).
