# Verificações e levantamentos (`VER-*`) resolvidas

Pendências já resolvidas ou obsoletas deste tipo. As em aberto ficam em [verificacoes.md](../verificacoes.md); as regras, no [README](../README.md).

| ID | Ref. | Item | Resolução | Status | Onde |
|---|---|---|---|---|---|
| VER-09 | MS-90 | O que cada clínica aceita perder e precisa manter na importação | Sem efeito: não há importação da v0, nem lista de perdas (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-21 | — | Inventário de segredos do as-is (Edge Secrets, n8n, App Secret, tokens de System User) | Sem efeito: não há migração da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-23 | — | Schema real do Supabase e colunas a confirmar (Stripe, WABA, evento Google, horários) | Sem efeito: o alvo não herda o schema da v0 e não há migração (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-24 | F10 | Valores distintos dos enums e status das tabelas da v0 para o ETL | Sem efeito: não há ETL da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-25 | — | `messages` da v0 guarda o wamid? | Sem efeito: não há importação de mensagens da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-26 | — | Onde a v0 marca lembrete e follow-up já enviados | Sem efeito: não há migração da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-28 | — | Autoria e conteúdo de `messages` da v0 para separar rotina, agente e equipe | Sem efeito: não há importação de mensagens da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-29 | — | Onde e como `mark-lost-inactive` é implementada na v0 | Sem efeito: não há migração nem rollback para o n8n (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-30 | INB-14 | O trigger da janela de 24 h da v0 também roda em outbound? | Sem efeito: não há ETL da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-31 | — | Existem agendamentos presenciais na v0? | Sem efeito: não há importação de agendamentos da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-32 | — | Regra da v0 para detectar `site_google` e mapear `capture_method` | Sem efeito: não há migração da v0 (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-33 | — | Mapear estágios customizados de cada clínica para `canonical_state` no ETL | Sem efeito: não há ETL da v0; a clínica configura do zero no onboarding (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-37 | S2 | Contas que ainda tiverem senha inicial no import | Sem efeito: não há importação de contas da v0; a clínica entra por onboarding normal (ADR 0021). | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
| VER-39 | — | O que a memória do agente no n8n guarda além de `messages`; precisa migrar? | Não migra: não há migração de dados da v0 (ADR 0021), então a pergunta ficou obsoleta. | Obsoleto (10/11/2026) | [ADR 0021](../../adr/0021-sem-migracao-da-v0.md) |
