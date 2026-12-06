---
id: PROJ-1
kind: project
title: Core + agente
status: planned
initiative: INI-2
milestones:
  - MS-10
  - MS-11
  - MS-12
  - MS-13
  - MS-14
  - MS-15
  - MS-16
depends_on:
  - PROJ-0
  - MS-94  # modelo de dados aprovado
  - MS-95  # modelo de configuração aprovado
blocked_by:
  - JUR-08  # submissão do app Tech Provider
  - VER-04  # acesso às fontes e prompts da v0
  - VER-54  # domínio para submeter o app Google
  - VAL-20  # scopes para submeter o app Google
  - JUR-36  # política de privacidade mínima para submeter o app Google
---

# PROJ-1 Core + agente

Iniciativa: [P0 técnico](../README.md).

Parte de [Planejamento](../../../README.md), que traz a hierarquia, as [convenções](../../../README.md#convenções) (ID, tipo, features, requisitos, dependências) e a [cobertura do PRD](../../../README.md#cobertura-do-prd). Sequência e estimativas em [roadmap.md](../../../roadmap.md).

Um arquivo por milestone, com tipo, features e requisitos na tabela de campos e as seções objetivo, entregas, pronto quando e fora do escopo ([seções do milestone](../../../README.md#seções-do-milestone)). As dependências ficam no frontmatter.

| ID | Milestone |
|---|---|
| [MS-10](ms-10-configuracao-e-catalogo-versionado.md) | Configuração e catálogo versionado |
| [MS-11](ms-11-channel-gateway-whatsapp.md) | Channel gateway WhatsApp |
| [MS-12](ms-12-conversation-store-e-buffer.md) | Conversation store e buffer |
| [MS-13](ms-13-agent-runtime.md) | Agent runtime |
| [MS-14](ms-14-crm-base.md) | CRM base |
| [MS-15](ms-15-sandbox.md) | Sandbox |
| [MS-16](ms-16-evals-do-agente.md) | Evals do agente |

## Critério de pronto sem milestone

O item "Ações externas iniciadas" do critério de pronto do [PROJ-1 no roadmap](../../../roadmap.md#proj-1-core--agente) fica no projeto, sem milestone (atribuído na revisão de 24/11/2026). São dois pedidos a terceiro, e o critério pede o pedido feito, não a resposta. Por isso não entram no "Pronto quando" de nenhum milestone nem no `resolves` ([frontmatter](../../../README.md#frontmatter)). Na proposta do [linear.md](../../../linear.md#issue-sem-milestone), cada pedido é uma issue no projeto, sem milestone e com data.

| Pedido | Decisão e risco | Pendência do pedido (aberta) | Quem espera a resposta |
|---|---|---|---|
| Submissão da verificação do app OAuth do Google, para os escopos de Calendar | [ADR 0014](../../../../adr/0014-calendar-provider-google.md), [R-20](../../../riscos.md#registro) | VER-17 | [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md): a verificação concluída é gate do go-live da clínica piloto |
| Pedido de Tech Provider à Meta, modelo B para clínicas novas | DEC-31 (10/11/2026), [ADR 0013](../../../../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md), [R-03](../../../riscos.md#registro) | VER-18 | [MS-41](../../4-p0-lancamento/proj-4a-self-service/ms-41-embedded-signup-e-tech-provider.md): sem aprovação a tempo, conexão assistida |

O que precisa estar pronto para submeter ao Google está no item do roadmap (nome do app, domínio provisório neutro de prod e política de privacidade); o registro do domínio é do [MS-02](../../1-fundacao/proj-0-foundation/ms-02-infra-gcp-com-terraform.md). O vídeo do fluxo de conexão é gravado em staging com o OAuth do [MS-20](../proj-2-agenda-e-crm/ms-20-google-calendar-provider.md), que depende do MS-06, do MS-08 e do MS-10 e por isso começa durante este projeto, depois do MS-10. A política de privacidade é uma política mínima da plataforma, separada da JUR-18 (JUR-36) (decidido em 25/11/2026). Requisitos e prazo de cada pedido seguem em aberto nas [verificações](../../../../pendencias/verificacoes.md) VER-17 e VER-18. As pendências que travam cada pedido estão no `blocked_by` deste projeto; a de cada resposta, no `blocked_by` de quem a espera.

O código que usa as respostas não faz parte deste item: o provider do Google Calendar e o fluxo de conexão são do [MS-20](../proj-2-agenda-e-crm/ms-20-google-calendar-provider.md) (PROJ-2), e o Embedded Signup é do MS-41.
