# 0018. Substituição do n8n pelo agent runtime

- **Status:** Aceita (revista em parte por [0020](0020-plataforma-do-zero-com-piso-de-features.md) e [0021](0021-sem-migracao-da-v0.md))
- **Data:** 08/11/2026
- **Relacionadas:** [0001](0001-migracao-total-para-gcp.md), [0003](0003-modular-monolith-fastapi.md), [0008](0008-filas-outbox-cloud-tasks.md), [0012](0012-provider-de-llm.md), [0014](0014-calendar-provider-google.md), [0020](0020-plataforma-do-zero-com-piso-de-features.md), [0021](0021-sem-migracao-da-v0.md), PRD seções 7 e ADR-007

## Contexto

O agente roda no n8n (glow-hub-docs, `docs/02-arquitetura/n8n.md`, `docs/04-agentes/como-funcionam.md`, `armadilhas-e-incidentes.md`):

- Instância compartilhada com outros clientes, hospedada em Railway.
- **Um workflow por clínica**, clonado de outro e evoluído separadamente. O desenho com Dispatcher/Wrapper/Core existe, mas não é usado em produção.
- Fluxo: WhatsApp Trigger → `inbox-ingest` → checa pausa e reação → transcreve áudio, descreve imagem → buffer no Redis → espera (15 s ou 5 s) → AI Agent com memória no Postgres → envia em partes → espelha no banco.
- Ferramentas do agente: `consultar_horarios`, `passar_humano`, `mover_pipeline`, `classificar_conversa` e `salvar_nome` chamam edge functions por HTTP. O agendamento é o sub-workflow n8n `Agendar Avaliação (Meet)`, que cria evento e Meet e grava o agendamento.
- Prompt no nó do agente. As instruções da tela "Meu Agente" não alimentam esse prompt.

Problemas registrados:

| Problema | Causa ligada ao n8n |
|---|---|
| Correção sem efeito por 2 semanas | Salvar não publica |
| `mover_pipeline` e `classificar_conversa` falhando desde o início | `=` literal em expressão de corpo HTTP |
| Mensagem caindo em outra clínica | `clinic_id` antigo em nó de workflow clonado |
| Bot preso desligado | Pausa no Redis divergente do banco |
| Agente silencioso de 24 a 26/10/2026 | Sem alerta sobre execuções |
| Correções replicadas à mão | Workflow por clínica |
| Credenciais em nós HTTP e exports | Autorização fixa nos nós |

## Decisão

O n8n é substituído pelo módulo `conversations` (agent runtime) do backend, seguindo o pipeline do PRD 7.1. A plataforma nova não usa n8n. O desligamento dos workflows da v0 no n8n fica fora do plano da plataforma nova ([0021](0021-sem-migracao-da-v0.md)).

| No n8n | No sistema novo |
|---|---|
| WhatsApp Trigger por workflow | Serviço `webhooks`, rota por conta de canal ([0013](0013-whatsapp-cloud-api-direta-e-tech-provider.md)) |
| `inbox-ingest` (dedup, mídia, origem, anti-loop) | Channel Gateway: dedup por ID do provider, mídia no Cloud Storage, `referral`, detector de loop |
| Buffer Redis + Wait | Task com `scheduleTime` e checagem da última mensagem ([0008](0008-filas-outbox-cloud-tasks.md)) |
| Memória Postgres do n8n | `messages` da conversa + estado estruturado com proveniência (PRD 7.3) |
| Transcrição e descrição de imagem | Capacidades da interface de provider ([0012](0012-provider-de-llm.md)) |
| AI Agent com prompt no nó | Runtime único: router, planner, policy engine, tool executor, composer |
| Ferramentas HTTP para edge functions e sub-workflow de agendamento | Funções Python tipadas chamando módulos (`scheduling`, `crm`, `conversations` para handoff) |
| Workflows de sync do Google | Módulo `scheduling` ([0014](0014-calendar-provider-google.md)) |
| Um workflow por clínica | **Um código para todas**. Diferenças por clínica são dados |

**Persona e policy por clínica como configuração versionada** (revisto por [0020](0020-plataforma-do-zero-com-piso-de-features.md); modelo em [Configurações](../03-arquitetura/configuracoes.md)):

- Persona e policy são as seções `agent.persona` e `agent.policy` de um release imutável em `config_releases`, com autor e data. O release passa por eval antes de ser ativado ([ciclo de vida](../03-arquitetura/configuracoes/ciclo-de-vida.md)).
- A versão usada é gravada por turno e por decisão (`config_release_id`, `platform_bundle_version` e `effective_hash` em `agent_turns`; `config_release_id` em `appointment_intents` e mensagens de saída; `tool_calls` usa o do turno), conforme [policy_version em cada decisão](../03-arquitetura/configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão). A conversa só guarda `pinned_release_id` durante canary.
- A clínica edita persona e policy no console, substituindo a tela "Meu Agente" que hoje não alimenta o prompt. `agent.policy.model_profile` (provider, modelo e parâmetros) só a operação edita ([quem edita](../03-arquitetura/configuracoes/ciclo-de-vida.md#quem-edita)).
- Regras críticas no as-is estão parte no prompt, parte em `available-slots` e `agent_configs` (janela `ai_booking_hours`/`business_hours`, teto de 3 horários por chamada). Exemplos só no prompt: preço, campanhas ativas com data de fim, casos de handoff (`docs/04-agentes/como-funcionam.md`). No modelo novo elas se dividem entre `agent.policy`, `services[]` (preço informativo), `handoff` e `knowledge`, aplicadas no servidor.
- Cada clínica cria o primeiro release no onboarding ([0021](0021-sem-migracao-da-v0.md)). Os prompts da v0 são referência para o desenho de persona e policy. Ficam no repositório privado glow-hub-docs (`docs/04-agentes/`) e não são copiados para este repositório.

Detalhes em [agent runtime](../03-arquitetura/agent-runtime.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| n8n self-hosted no GCP | Resolve hospedagem compartilhada, não resolve workflow por clínica, publicação manual e falta de testes |
| n8n com Dispatcher/Wrapper/Core | Já existe e não foi adotado. Continua sem tipagem, testes e versionamento por código |
| Cloud Workflows | Orquestração entre APIs, não runtime conversacional com policies |
| Vertex AI Agent Engine ou produto de agente gerenciado | Prende o runtime a um provider, contra [0012](0012-provider-de-llm.md); policies e idempotência do PRD ficariam fora do nosso código |
| LangGraph ou framework similar | O pipeline do PRD é linear com validadores determinísticos. Um framework adiciona abstração sem ganho agora |

## Consequências

**Positivas**
- Correção feita uma vez vale para todas as clínicas, com teste e revisão.
- Regras críticas no servidor, como a doc do as-is já recomendava.
- Eval antes de mudar persona ou modelo; histórico de versões.

**Negativas**
- Perde-se a edição visual de fluxo. Mudança de comportamento que não seja persona/policy exige desenvolvimento.
- Validar as personas novas por eval com critérios de resultado (agendamento correto, handoff, regras da clínica), usando conversas reais anonimizadas como casos. Diferença de estilo em relação à v0 não é regressão.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Em qual seção do release (`agent.policy`, `services[]`, `handoff`, `knowledge` ou `agent.persona`) cabe cada tipo de regra dos prompts da v0, como referência do modelo de configuração (levantamento no repositório privado).
- [ ] Detector de loop com outros robôs equivalente ao freio atual da `inbox-ingest`.
- [ ] Quebra da resposta em várias mensagens como uma das opções de persona.
