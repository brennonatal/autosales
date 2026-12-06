---
id: MS-15
kind: milestone
title: Sandbox
status: planned
project: PROJ-1
initiative: INI-2
depends_on:
  - MS-10  # gate do Simulador na publicação
  - MS-13
blocked_by:
  - ACE-45  # teto próprio de custo do sandbox
---

# MS-15 Sandbox

Milestone do projeto [PROJ-1 Core + agente](README.md), iniciativa [P0 técnico](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | v0 (referência) + Novo |
| Features | F-IAG-09 |
| Requisitos | SYS-ID-03, AT-18 |

## Objetivo

A equipe da clínica e a operação passam a poder conversar com o agente sem nenhum efeito real: nada é enviado ao paciente e nenhum horário é reservado. A simulação roda o mesmo runtime do atendimento (MS-13), com a configuração em rascunho ou a publicada, e mostra as tools que o agente chamaria. Vem depois do MS-13 porque reusa o runtime, e antes do MS-16 porque os evals usam o mesmo caminho.

## Entregas

v0 (referência): conversar com o agente antes de ligá-lo ("Testar meu agente", na v0 pelo webhook `testar_agente` do n8n, chamado direto do navegador e sem autenticação; [arquitetura atual](../../../../01-estado-atual/arquitetura-atual.md), [dívidas](../../../../01-estado-atual/dividas-e-riscos.md) S6). Na v0 o teste de agendamento gravava na agenda real (lição L19, [operação e lições](../../../../01-estado-atual/operacao-e-licoes.md#lições)). O alvo cobre a mesma capacidade com desenho próprio.

Novo:

- Modo `sandbox` separado de `production`, sem efeitos externos (SYS-ID-03, [PRD 3.1](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#31-identity-tenancy-e-configuração)). É um modo dentro de cada ambiente, não um ambiente ([ambientes e deploy](../../../../04-infra/ambientes-e-deploy.md)).
- Turno simulado no runtime: mesmo pipeline do MS-13, com `agent_turns.kind = sandbox` e adapters simulados: o `FakeChannel` e, nas tools de agenda, a implementação simulada da porta `scheduling.public` sobre o `FakeCalendar`. O `FakeChannel` vem do [MS-11](ms-11-channel-gateway-whatsapp.md), e a implementação simulada e o `FakeCalendar` vêm do [MS-13](ms-13-agent-runtime.md) (atribuído na revisão de 24/11/2026). Aqui eles só são ligados ao modo `sandbox`, que continua com a implementação simulada depois do MS-21 (decidido em 25/11/2026). Nunca usa credencial de produção do tenant ([agent runtime, Sandbox](../../../../03-arquitetura/agent-runtime.md#sandbox); [integrações, regras comuns](../../../../03-arquitetura/integracoes.md#regras-comuns)).
- Cobertura de tools (atribuído na revisão de 24/11/2026): o turno simulado passa por todas as tools tipadas que o [MS-13](ms-13-agent-runtime.md) registra e que estão habilitadas em `agent.policy.enabled_actions` na configuração escolhida, e cada chamada aparece no `tool_trace` com resultado simulado ([tools tipadas](../../../../03-arquitetura/agent-runtime.md#tools-tipadas); [inventário, Gerir](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#gerir)). As de leitura (`get_clinic_info`, `get_services`) leem a configuração escolhida na sessão. As de agenda (`get_availability`, `book_appointment`, `reschedule_appointment`, `cancel_appointment`) rodam pela implementação simulada da porta `scheduling.public`, sobre o `FakeCalendar`, que não grava agendamento; no PROJ-1 as tools de agenda já usam um `CalendarProvider` falso ([roadmap](../../../roadmap.md#proj-1-core--agente)). As de conversa (`save_contact_name`, `update_opportunity`, `classify_outcome`, `request_handoff`) passam pela validação de schema e pela policy e devolvem resultado simulado pelo executor, sem chamar `crm.public` nem `conversations` (decidido em 25/11/2026); aparecem no trace e não tocam dado real da clínica: a sessão simulada nunca vira `conversations` (princípio U11, em [UX e interface](../../../../03-arquitetura/ux-e-interface.md); [Sandbox](../../../../03-arquitetura/agent-runtime.md#sandbox)).
- Simulação de conversa pela API: `POST /v1/agent/simulations` inicia a sessão e `POST /v1/agent/simulations/{id}/messages` envia uma mensagem simulada, para owner e staff ([PRD 6.2](../../../../02-requisitos/system-prd/06-apis-e-tools.md#62-superfície-de-api-proposta)). O PRD escreve `/v1/...`; na `api` o caminho completo é `/api/v1/...` (ACE-18, 10/11/2026; [entrypoints](../../../../03-arquitetura/backend-e-modulos.md#entrypoints)).
- Escolha da configuração: a sessão conversa com o rascunho ou com a publicada (F-IAG-09, [catálogo](../../../../02-requisitos/catalogo-de-features/agente-de-ia.md#agente-de-ia-iag)). No modelo de dados a origem é `sandbox_sessions.config_source`, com três valores: `draft` (rascunho), `candidate` (candidato a publicação) e `active` (release publicado) ([agent runtime, Sandbox](../../../../03-arquitetura/agent-runtime.md#sandbox); [ciclo de vida da configuração](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md)).
- Tabelas `sandbox_sessions` e `sandbox_messages`, no módulo `conversations`. A conversa simulada nunca vira `conversations`, para não entrar em métrica. Cada resposta guarda as tools que seriam chamadas (`tool_trace`) ([modelo de dados, agente](../../../../03-arquitetura/modelo-de-dados/agente.md#sandbox_sessions-e-sandbox_messages)). As duas têm retenção `SANDBOX` (30 dias, proposta, JUR-12), e `agent_turns.sandbox_session_id` não tem FK, para o expurgo poder apagar a sessão ([retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção); [`agent_turns`](../../../../03-arquitetura/modelo-de-dados/agente.md#agent_turns)).
- Teto próprio de custo do Simulador, `limit.sandbox_llm_cost_daily_micros`, por tenant e fora do teto de produção: turnos `sandbox` não somam no teto diário de LLM, e acima do teto próprio a sessão para com aviso. Proposta, ACE-45 ([aceites](../../../../pendencias/aceites.md); [budgets e limites](../../../../03-arquitetura/agent-runtime.md#budgets-e-limites); [entitlements](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano)). Aqui entra o mecanismo, com o teto lido do entitlement; o valor é fixado no [MS-16](ms-16-evals-do-agente.md), junto do eval de custo (VAL-63, em [validações](../../../../pendencias/validacoes.md); atribuído na revisão de 24/11/2026).
- Gate "Teste no Simulador obrigatório" na publicação: quando o gate da seção se aplica (primeira publicação do tenant, ou mudança em `agent.persona` ou `agent.policy`), a publicação não é aceita enquanto não existir uma conversa de Simulador sobre este rascunho ou candidato (`sandbox_sessions.config_source` `draft` ou `candidate`). A `api` devolve as conversas de Simulador do rascunho ou candidato para a tela Revisar e publicar. Regra na coluna Sandbox dos [gates por seção](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md) e no [fluxo 4](../../../../03-arquitetura/ux-e-interface/fluxos-criticos.md#4-editar-e-publicar-a-configuração-do-agente), passo 5. A máquina de publicação é do [MS-10](ms-10-configuracao-e-catalogo-versionado.md) (atribuído na revisão de 24/11/2026).

## Pronto quando

- AT-18 passa: sandbox com conta de produção conectada não gera nenhum evento externo de produção por padrão ([PRD 13.1](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#131-matriz-mínima)). É a parte deste milestone no critério de pronto do [PROJ-1](../../../roadmap.md#proj-1-core--agente): "Sandbox não gera envio real nem mutação externa".
- SYS-ID-03 atendido: ações de sandbox não emitem mensagens nem criam reservas reais.
- Demonstração em staging: uma sessão aberta por `/v1/agent/simulations` conversa com o agente sobre o rascunho e sobre a publicada, e a resposta traz as tools que seriam chamadas. A demonstração cobre as tools de leitura, as de agenda (pela implementação simulada, sobre o `FakeCalendar`) e as de conversa, sem criar contato, oportunidade, handoff nem reserva reais (atribuído na revisão de 24/11/2026).
- A conversa simulada não aparece em `conversations` nem nas métricas.
- ACE-45 decidido. Se aceito como proposto: o custo dos turnos `sandbox` fica fora do teto de produção e a sessão para com aviso ao passar de `limit.sandbox_llm_cost_daily_micros`. Um teste automatizado cobre os dois casos. É a parte de custo do Simulador nos "testes de custo e abuso" do [PRD 13.2](../../../../02-requisitos/system-prd/13-testes-de-aceitacao.md#132-qualidade-de-integrações) (atribuído na revisão de 24/11/2026).
- Na primeira publicação do tenant, ou com mudança em `agent.persona` ou `agent.policy`, publicar sem conversa de Simulador sobre o rascunho ou candidato não é aceito; depois de uma conversa, a publicação segue ([gates por seção](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md)) (atribuído na revisão de 24/11/2026).

## Fora do escopo

- Tela do Simulador no console (`/agent/simulator`, faixa "Simulação", troca de versão): MS-32, no PROJ-3a ([inventário de telas](../../../../03-arquitetura/ux-e-interface/inventario-de-telas.md#gerir)). A lista de conversas de Simulador e o botão Publicar desabilitado em `/agent/review` também são do MS-32.
- Teste do agente no checklist de ativação e Simulador liberado com a conta em `onboarding` (DEC-07): MS-33.
- Teste de abuso do Simulador com a conta em `onboarding` (volume irregular, junto do abuso do cadastro self-service; [PRD 10.3](../../../../02-requisitos/system-prd/10-seguranca-e-compliance.md), [modelo de ameaças](../../../../03-arquitetura/seguranca-e-lgpd.md#modelo-de-ameaças-prd-103)): [MS-43](../../4-p0-lancamento/proj-4a-self-service/ms-43-lgpd-e-seguranca-pre-lancamento.md), no P0 lançamento, quando o cadastro self-service abre (MS-40). Aqui fica o teste do teto de custo (atribuído na revisão de 24/11/2026).
- Simulação de automação (F-AUT-06, quem receberia o quê): MS-23, no PROJ-2.
- Datasets, suítes de eval e gate de promoção, que usam o mesmo caminho do sandbox: MS-16. O gate de eval na publicação é de lá; o do Simulador é daqui. Também é de lá o backend de "salvar conversa do Simulador como caso de teste" (ACE-07, VAL-64): [MS-16](ms-16-evals-do-agente.md); a ação na tela é do MS-32 (atribuído na revisão de 24/11/2026).
- Prévia de voz no Simulador (AT-30, proposta): MS-47, no PROJ-4b.
- Chat web como widget no site da clínica: MS-64, no PROJ-6. No P0 o chat web é só o sandbox interno ([escopo e fases](../../../../00-visao/escopo-e-fases.md)).
- Valor de `limit.sandbox_llm_cost_daily_micros`: fixado pelo eval de custo no [MS-16](ms-16-evals-do-agente.md) (VAL-63; atribuído na revisão de 24/11/2026). Aqui o teto funciona com valor configurável.
- Casos de uso de CRM que gravam contato e oportunidade (salvar nome, mover funil, classificar): [MS-14](ms-14-crm-base.md). O sandbox não depende deles: a tool em si (schema, policy e execução) é do MS-13, e as suítes do [MS-16](ms-16-evals-do-agente.md) conferem a chamada proposta das tools de CRM, não o efeito (decidido em 25/11/2026) (atribuído na revisão de 24/11/2026).
- Google Calendar real e scheduling engine por trás das tools de agenda: MS-20 e MS-21, no PROJ-2. O sandbox segue com a implementação simulada da porta `scheduling.public`, sobre o `FakeCalendar`, e nunca usa a credencial de produção do tenant ([integrações, regras comuns](../../../../03-arquitetura/integracoes.md#regras-comuns)).
- Expurgo das conversas simuladas (classe `SANDBOX`, 30 dias, proposta, JUR-12): é feito pelo cron `retention-purge`, entregue em modo relatório no [MS-38](../../3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md), no Piloto ([retenção](../../../../03-arquitetura/dados-e-tenancy.md#retenção); atribuído na revisão de 24/11/2026). Aqui ficam só as tabelas.
