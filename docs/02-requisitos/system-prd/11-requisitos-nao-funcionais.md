# 11. Requisitos não funcionais (NFRs)

Seção 11 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 10. Segurança, privacidade e compliance](10-seguranca-e-compliance.md) · [12. Operação, deployment e observabilidade →](12-operacao-e-observabilidade.md)

Metas abaixo são **targets iniciais de engenharia**, sujeitas a piloto e orçamento, não SLAs contratados.

| ID | Categoria | Target e teste |
|---|---|---|
| NFR-01 | Disponibilidade | API/dashboard >=99,5% mensal no beta, medido por SLI objetivo |
| NFR-02 | Inbound | Ack de webhook p95 <2s após validação/persistência, excluindo indisponibilidade de DB |
| NFR-03 | Primeira resposta | p95 <15s em condições nominais para interações simples, com fallback se LLM expirar. Medido a partir do fechamento do buffer (SYS-CH-11); o tempo de buffer e a medida ponta a ponta (da primeira mensagem inbound do lote até a primeira resposta) são acompanhados à parte ([Observabilidade](../../04-infra/observabilidade.md)) |
| NFR-04 | Idempotência | Duplicações/retries não geram segunda reserva, campanha ou mensagem cobrável |
| NFR-05 | Integridade | Zero duplicidades internas em testes de concorrência; conflito externo detectável e reconciliável |
| NFR-06 | Isolamento | 100% das rotas críticas passam nos testes de cross-tenant/IDOR |
| NFR-07 | Auditabilidade | 100% das mutações de agenda, consentimento e campanhas com actor, correlation ID e policy version |
| NFR-08 | Resiliência | Retries exponenciais com jitter, DLQ, replay controlado, circuit breakers e fallback |
| NFR-09 | Recuperação | Backups automáticos e restore testado; RPO 5 min (PITR) e RTO 1 h (DEC-28, 10/11/2026; [ADR 0007](../../adr/0007-cloud-sql-postgres-e-rls.md)). Escopo: erro lógico e perda da instância dentro de `southamerica-east1`. Falha de zona é coberta pelo HA, com parada de minutos. Perda da região toda fica sem compromisso até a reavaliação do PROJ-4 (DEC-35) |
| NFR-10 | Escalabilidade | Escalar workers independentemente da API, com limites por tenant/canal/modelo. Limite por tenant: turnos simultâneos do agente pelo entitlement `limit.concurrent_agent_turns` (DEC-61, [Agent runtime](../../03-arquitetura/agent-runtime.md#limite-de-turnos-simultâneos-por-clínica)), com turno acima do limite estacionado sem gastar a fila compartilhada, e lote de jobs agendados com teto por tenant ([backend](../../03-arquitetura/backend-e-modulos.md#outbox-e-filas)). Limite por canal: orçamento diário por número conforme o tier da Meta ([integrações](../../03-arquitetura/integracoes.md#limites-de-envio-da-meta)). Limite por modelo: cota da chave da plataforma, com lote fora da cota do turno ([agent runtime](../../03-arquitetura/agent-runtime.md#provider-de-llm-indisponível)). Mecanismos de canal, modelo e lote em proposta (ACE-34) |
| NFR-11 | Observabilidade | Traces agregando `tenant_hash`, event IDs, request IDs; alertas de backlog, sync, gastos e falhas |
| NFR-12 | Custo | Instrumentar custo por conversa, agendamento e tenant; limites automáticos de uso. Custo por agendamento: custo de LLM mais custo das mensagens da Meta do tenant no período, dividido pelos agendamentos criados pelo agente no período ([cálculo](../../04-infra/observabilidade.md#custo-por-agendamento-nfr-12); decidido em 25/11/2026) |
| NFR-13 | Acessibilidade | UI com navegação por teclado e estados acessíveis, alvo WCAG 2.2 AA nas telas principais. Referência de interface: [UX e interface](../../03-arquitetura/ux-e-interface.md). Princípios de tela: estado de verificação explícito (invariante 1), dado defasado marcado (5.4), bloqueio com motivo, simulação nunca toca dado real |
| NFR-14 | Reprodutibilidade | Infra por IaC, migrações versionadas, seeds e ambientes separados |
| NFR-15 | Versionamento | Contract tests dos providers, schemas de evento versionados, feature flags e rollback |
| NFR-16 | Agente silencioso | Alerta quando inbound elegível fica sem resposta além de um limiar |
| NFR-17 | Resposta na ligação | Proposta (ADR 0027): do fim da fala do paciente ao início da fala do agente, p95 ≤ 2,5 s em fala sem tool; com tool, frase de espera em até 1,5 s. Medido no VAL-46 a partir de `southamerica-east1` |
| NFR-18 | Nota de voz | Proposta (ADR 0026): o render acrescenta no máximo 5 s ao p95 do NFR-03; acima de 8 s, o texto sai sem áudio |

**RTO/RPO (DEC-28, 10/11/2026):** RPO 5 min (PITR) e RTO 1 h, registrados no [ADR 0007](../../adr/0007-cloud-sql-postgres-e-rls.md). O DEC-28 não fixou SLA. Restore testado antes do go-live da clínica piloto. Prod começa sem HA e na menor instância do Cloud SQL; HA regional a partir do go-live da clínica piloto (DEC-05, 10/11/2026). Backup só em `southamerica-east1` até o PROJ-4; reavaliar no PROJ-4 (DEC-35, 10/11/2026).
