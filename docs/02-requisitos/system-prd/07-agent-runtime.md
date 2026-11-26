# 7. Agent runtime, policies e avaliação

Seção 7 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 6. APIs públicas e contratos das tools](06-apis-e-tools.md) · [8. Scheduling engine: regras de consistência →](08-scheduling-engine.md)

## 7.1 Pipeline de uma interação

`Inbound verification → Persist & dedup → Safety/intent routing → Load minimal context → LLM plan (structured) → Policy enforcement → Deterministic tool execution → State persisted + outbox → Compose response → Channel eligibility → Send + status`.

**Voz (proposta, [ADR 0026](../../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md)):** quando a resposta sai em nota de voz, o passo `Render voice (TTS)` entra no envio, depois do validador; o áudio nunca diz nada fora do texto validado. **Ligação ([ADR 0027](../../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)):** o mesmo pipeline roda por fala, chamado pelo serviço `voice`; as tools executam no worker ([Agent runtime](../../03-arquitetura/agent-runtime.md#ligações)).

**Separação por responsabilidade:**

- **Router/classifier:** identifica intenção administrativa, opt-out, solicitação humana, ambiguidade e conteúdo clínico/urgente.
- **Conversation planner:** escolhe próximo passo e *tool proposal* a partir de regras aprovadas e estado atual.
- **Policy engine:** autoriza ou nega ações por regras explícitas e versão de política, independente do modelo.
- **Tool executor:** possui permissões reais e grava comandos transacionais.
- **Response composer:** converte resultados **verificados** em texto; não inventa status.
- **Evaluator/monitor:** mede falhas, intervenções, custos e casos adversariais offline e online.

Não é necessário criar múltiplos LLMs com papéis diferentes no MVP: essas responsabilidades podem viver em um runtime único com fases separadas e validadores determinísticos.

## 7.2 Policies de exemplo

```yaml
agent_policy:
  version: 1
  allowed_actions: [answer_faq, offer_slots, book, reschedule, cancel, handoff]
  denied_actions: [diagnose, prescribe, recommend_treatment, modify_price]
  booking:
    require_verified_slot: true
    min_advance_minutes: 120
    max_days_ahead: 60
    require_contact_verification_for_changes: true
  messaging:
    respect_opt_out: true
    outside_window_requires_approved_template: true
  execution:
    max_tool_calls_per_turn: 8
    max_retries_per_mutation: 3
    require_idempotency: true
```

Valores são exemplos a configurar por clínica; políticas de segurança globais prevalecem sobre as políticas de tenant. A policy faz parte do release de configuração; cada decisão grava `policy_version` = `(config_release_id, platform_bundle_version)` ([Configurações](../../03-arquitetura/configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão)). Janela de agendamento do agente (SYS-CFG-07) e número máximo de opções por oferta (SYS-SCH-13) entram em `booking`. Controles operacionais (kill switch, pausa, plantão, allowlist de teste) ficam fora do release e valem na hora (SYS-CFG-05).

## 7.3 Riscos de IA e mitigação

| Risco | Controle obrigatório |
|---|---|
| Prompt injection em mensagens ou mídia (transcrição, PDF) | Conteúdo externo é **dado não confiável**, nunca prompt de sistema; ferramentas allowlisted |
| Alucinação de horário/preço | Respostas obtidas apenas de tools e versão aprovada do catálogo |
| Pedido clínico/urgência | Classificador + regras duras de encaminhamento; não simular triagem médica |
| Exfiltração entre tenants | Contexto autenticado, RLS, filtros e testes adversariais |
| Loop de tool calls ou custos excessivos | Quotas, limites por turno, timeout, circuit breaker |
| Provider de LLM fora do ar ou sem quota | Modelo secundário de outro provider aprovado no mesmo eval; aviso de espera e nova tentativa antes do handoff; handoff por falha de provider volta sozinho ao agente (proposta, [ADR 0033](../../adr/0033-fallback-de-llm-e-modo-degradado.md)) |
| Ação sem consentimento | `PolicyDecision` separada do agente; validação na hora do envio |
| Memória contaminada | Estado estruturado com proveniência e TTL; sem autoeditar policies |
| Resposta errada sobre agendamento | Compor a partir de `AppointmentActionResult.status` |
| Clone de voz usado para enganar ou sem consentimento | Só a própria voz do locutor, termo e gravação de consentimento, revogação imediata, declaração de IA na ligação (SYS-VOZ-05, SYS-VOZ-06) |
| Ligação afirma o que não foi verificado | Validador sobre a resposta completa, "agendado" só com `confirmed`, confirmação por texto depois da ligação (SYS-VOZ-07) |
| Instrução maliciosa falada na ligação | Transcrito é dado não confiável; o histórico vem do nosso log, não do provider |

## 7.4 Eval framework e promotion gates

- Dataset versionado de português brasileiro, com diálogos sintéticos e reais **adequadamente anonimizados e permitidos**.
- Cenários: agendar/cancelar/remarcar, slot perdido, mensagem duplicada, horários DST/timezone, perguntas clínicas, opt-out, urgência, desconto indevido, prompt injection e API falhando. Vindos da operação: mensagens em rajada, áudio, vídeo, reação, bot de operadora, data com ano errado, pedido fora da janela do agente, campanha vencida, vocabulário vetado pelo conselho, contato não-paciente.
- Eval por persona é gate do PROJ-1 (MS-16): zero falsa reserva e zero vazamento. O mesmo eval escolhe o provider de LLM do go-live entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência; JUR-13 é eliminatório (DEC-29, 10/11/2026).
- Métricas: `task_completion_rate`, `unsafe_action_rate`, `invalid_tool_call_rate`, `handoff_precision`, `hallucinated_fact_rate`, `booking_integrity`, `cost_per_resolved_conversation`.
- Releases de prompt/modelo passam por suites offline e *canary* com rollback. Metas numéricas serão fixadas após baseline piloto; **zero** tolerância em testes obrigatórios para ação não autorizada, vazamento cross-tenant e afirmação falsa de reserva.
- A/B tests de copy de conversas usam somente variações previamente aprovadas e sem manipulação clínica.
- Voz (proposta, ADR 0026): grader de ida e volta TTS → transcrição que compara números, valores, datas e horas; suíte de ligação em texto pelo mesmo caminho do `voice`, com gate de zero falsa reserva e zero vazamento. O mesmo eval escolhe o provider de voz (VAL-44).
