# 0013. WhatsApp Cloud API direta e Tech Provider

- **Status:** Em aberto (Cloud API direta com app por clínica, durante a migração: Proposta)
- **Data:** 08/11/2026
- **Relacionadas:** [0006](0006-cloud-run-como-compute.md), [0011](0011-segredos-kms-e-secret-manager.md), [0017](0017-migracao-por-clinica-sem-dual-write.md), PRD seções 3.2, 10.1 e ADR-006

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

### Parte 1: durante a migração (Proposta)

- Manter Cloud API direta com o app de cada clínica.
- O serviço `webhooks` recebe em `/webhooks/whatsapp/{channel_account_id}`, com ID opaco por conta de canal. O ID no caminho seleciona o app secret da clínica para validar `X-Hub-Signature-256` **antes** de interpretar o corpo, e o verify token do desafio `GET`.
- Depois de validar: dedup por `(provider, channel_account_id, provider_event_id)` em [`provider_event_dedup`](../03-arquitetura/modelo-de-dados.md#provider_event_dedup) (`{wamid}` para mensagem, `{wamid}:{status}` para status), persistência, enqueue e resposta 200.
- O cutover de uma clínica é trocar a URL de callback no app dela. O rollback é voltar a URL para o n8n e republicar o workflow de rollback, conforme o runbook ([0017](0017-migracao-por-clinica-sem-dual-write.md), [cutover](../05-migracao/cutover-por-clinica.md#rollback)).
- O Channel Gateway modela `channel_accounts` com `onboarding_mode` (`own_app`, `tech_provider`) e `credential_ref`, para suportar os dois modelos.

### Parte 2: modelo para novas clínicas (Em aberto)

Status consolidado em [Pendências](../pendencias.md) (DEC-31).

| Opção | Como funciona | Prós | Contras |
|---|---|---|---|
| A. App por clínica (atual) | Cada clínica cria app, WABA e System User com ajuda da equipe | Já funciona; isolamento total entre clínicas | Onboarding manual de dias a semanas; impede trial e self-service |
| B. Tech Provider com Embedded Signup | Um app da plataforma; a clínica conecta a própria WABA por fluxo da Meta no console | Self-service; um webhook; clínica continua dona da WABA e paga a Meta direto | Exige verificação da empresa da plataforma, revisão do app e permissões; dependência de um app único |
| C. BSP (revenda via parceiro) | Parceiro hospeda o acesso e repassa a API | Onboarding pronto | Markup por mensagem, mais um subprocessador de conteúdo, intermediário extra entre a clínica e a Meta |
| D. Solution Partner | Nível de parceiro da Meta com linha de crédito própria | Controle de faturamento | Requisitos e volume muito acima da fase atual |

Critérios: tempo de onboarding, viabilidade de self-service e trial (PRD 17, item 1), custo por mensagem, subprocessadores com acesso a conteúdo, prazo e requisitos da Meta, migração das clínicas existentes.

**Recomendação:** B para clínicas novas. Iniciar já o processo de Tech Provider, porque depende de prazo externo da Meta (a validar). O as-is registra 6 semanas de WABA pendente quando criada antes da verificação da empresa. Clínicas atuais continuam em A até haver motivo para migrar. Descartar C e D nesta fase.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Migrar as clínicas atuais para Tech Provider junto com o cutover | Duas mudanças externas na mesma janela; rollback fica mais complexo |
| Webhook único com roteamento pelo `phone_number_id` do corpo | Com app por clínica, o secret de assinatura depende do app; é preciso saber o app antes de confiar no corpo |
| API não oficial (QR code) | Decisão de produto do as-is: só API oficial |

## Consequências

**Positivas**
- Migração sem depender de aprovação da Meta.
- Código pronto para os dois modelos sem reescrever o gateway.

**Negativas**
- Enquanto houver app por clínica, cada app tem secret, token e URL próprios para administrar.
- No as-is, o n8n gerencia a inscrição de webhook do app da clínica (WhatsApp Trigger). Ativar, publicar ou desativar o workflow pode alterar a inscrição. Os workflows da clínica não podem ser tocados até a F5, e editar a URL não basta como rollback: ele precisa ser ensaiado em staging.
- Tech Provider cria dependência de um app único da plataforma: suspensão do app afeta todas as clínicas conectadas por ele.

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Requisitos e prazo vigentes do programa Tech Provider e do Embedded Signup para WhatsApp.
- [ ] Permissões e revisão de app necessárias (gestão e mensagens do WhatsApp Business).
- [ ] Cobrança por mensagem de template e forma de pagamento da WABA no modelo B.
- [ ] Conformidade com a política de IA dos termos da WhatsApp Business Solution (restrição a provedores de IA de propósito geral desde 15/01/2026). Descrever o uso como atendimento e agendamento da própria clínica na submissão do app Tech Provider.
- [ ] Rollback ensaiado em staging com o WhatsApp Trigger do n8n: troca de URL e republicação do workflow restauram a entrega.
- [ ] Se uma clínica do modelo A pode passar ao B sem trocar número nem perder templates aprovados.
