# 0019. Retenção e dados sensíveis

- **Status:** Em aberto (CPF, RG e endereço: decidido em 10/11/2026, JUR-05)
- **Data:** 08/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0007](0007-cloud-sql-postgres-e-rls.md), [0011](0011-segredos-kms-e-secret-manager.md), [0012](0012-provider-de-llm.md), PRD seções 1.3, 5.1, 10.2, ADR-009 e ADR-014

## Contexto

As-is (glow-hub-docs, `SECURITY.md`, `banco-de-dados.md`, `relatorio-semanal.md`):

- `patients` guarda CPF e RG. Uma tabela legada de leads, fora do fluxo atual, tem coluna de CPF.
- Pendência registrada: "Definir política de retenção conforme a LGPD". Não há política documentada para mensagens, mídia ou cadastro.
- Mídia do WhatsApp no bucket privado `wa-media`, por clínica.
- Relatórios compartilhados só com números e trechos anonimizados.
- Conversas podem conter dados de saúde espontâneos (procedimentos, condições, fotos).

PRD: coleta mínima, evitar CPF e histórico clínico no MVP, retenção configurável por tipo de dado, pedidos do titular com auditoria, logs sem PII, DPA com provedores de modelo (5.1, 10.2). ADR-014 do PRD propõe "política por tipo de dado e finalidade"; ADR-009 (bases legais) depende de revisão jurídica.

## Decisão

Prazos e bases legais estão **em aberto** até parecer jurídico. Fica decidido o mecanismo técnico, que precisa existir desde o P0:

1. **Classes de dado com retenção configurável** (valores abaixo são proposta para discussão, não decisão):

| Classe | Classe no modelo ([dados e tenancy](../03-arquitetura/dados-e-tenancy.md#retenção)) | Exemplos | Proposta inicial |
|---|---|---|---|
| Conteúdo de mensagem | `CONTEÚDO` | Texto, transcrição, descrição de imagem | Configurável por tenant; propor 24 meses após a última interação |
| Mídia | `MÍDIA` | Áudio, imagem, PDF | Mais curto que texto; propor 12 meses |
| Voz para clone | `BIOMETRIA` | Amostras de voz e o modelo de voz no provider (proposta, [0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md)) | Amostras: lifecycle de 7 dias no bucket de voz e delete quando o clone fica pronto. Gravação do consentimento e modelo no provider: apagados na revogação, na saída da pessoa ou no fim do contrato; a prova fica em `voice_clone_consents` (JUR-26, decidido em 11/11/2026) |
| Transcrito de ligação | `CONTEÚDO` | Transcrito e resumo da ligação atendida pelo agente (proposta, [0027](0027-ligacoes-do-agente-pelo-whatsapp.md)) | Igual ao conteúdo de mensagem. Áudio da ligação não é gravado (JUR-28, decidido em 11/11/2026) |
| Cadastro e CRM | `TRANSACIONAL` | Nome, telefone, status, oportunidade | Enquanto houver relação com a clínica + prazo legal |
| Agenda | `TRANSACIONAL` | Agendamentos, comparecimento | Enquanto houver relação + prazo legal |
| Auditoria | `LEGAL` | `audit_logs`, decisões de policy | Prazo fixo da plataforma; sem conteúdo de mensagem. No banco, sai na eliminação do tenant; guarda depois disso em JUR-12 |
| Logs e traces | Fora do banco | Cloud Logging, Cloud Trace | Curto (ex.: 30 dias); sem PII por regra |
| Registros de acesso (proposta da revisão de infraestrutura de 12/11/2026, ACE-42) | Fora do banco | Bucket de logs `autosales-access-logs`: request logs do LB e de `web`/`api` e eventos de login, sem corpo. A URL vai inteira, então a `api` não aceita PII nem token em query string | 6 meses (Marco Civil da Internet, art. 15); tem IP, com acesso restrito ([observabilidade](../04-infra/observabilidade.md#logs)) |
| Backups | Fora do banco | Cloud SQL, exports | Retenção do backup; exclusões propagam ao expirar |
| Datasets de eval | Fora do banco (`SANDBOX` para conversas simuladas) | Conversas anonimizadas | Só após anonimização revisada |

As classes técnicas `JOURNAL`, `PROJEÇÃO`, `OPERACIONAL`, `HORAS` e `CREDENCIAL` não guardam conteúdo de titular além do que as classes acima cobrem; prazos em [dados e tenancy](../03-arquitetura/dados-e-tenancy.md#retenção).

2. **Job de expurgo** por classe e tenant (Cloud Scheduler + worker), auditado.
3. **Pedido do titular** (acesso, correção, exclusão): fluxo no console da clínica e no admin, com registro em auditoria. Exclusão apaga conteúdo e mídia e anonimiza agregados.
4. **CPF, RG e endereço ficam fora do schema** (JUR-05, 10/11/2026). Entram só por ADR própria, com finalidade documentada e campo cifrado ([modelo de dados](../03-arquitetura/modelo-de-dados/crm.md#contacts)).
5. **Identificadores de contato** (telefone) com hash para busca e dedup ([`contact_channel_identities.external_id_hash`](../03-arquitetura/modelo-de-dados/crm.md#contact_channel_identities), HMAC; `external_user_id_hash` no PRD 5.2); valor em claro só onde o envio exige.
6. **Logs sem PII:** sem conteúdo de mensagem, telefone, e-mail ou token. `tenant_hash` e IDs para correlação.
7. **Provider de LLM:** preferir opções sem retenção e sem uso para treino; isso entra nos critérios de [0012](0012-provider-de-llm.md). Para o provider de voz a regra é obrigatória: só provider que não guarda e não treina ([0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10, JUR-27, decidido em 11/11/2026).

### Critérios

| Critério | Pergunta |
|---|---|
| Base legal | Qual hipótese da LGPD cobre cada finalidade e por quanto tempo (PRD ADR-009) |
| Obrigação de guarda das clínicas | Prazo legal ou de conselho profissional para registros de atendimento e agenda |
| Custo | Armazenamento de mensagens, mídia e backups por prazo |
| Impacto no eval e no agente | Histórico disponível para contexto e para datasets anonimizados |

### Recomendação

Implementar o mecanismo (itens 1 a 7) no P0, com prazos configuráveis e as propostas da tabela como default provisório. Fixar os prazos com o parecer jurídico antes do go-live da clínica piloto (PROJ-3b). Até lá, o job de expurgo roda sem apagar nada (só relatório).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Guardar tudo indefinidamente (como hoje) | Contraria minimização da LGPD e aumenta o impacto de um vazamento |
| Fixar prazos agora, sem jurídico | Prazos dependem de base legal e de obrigações das clínicas que ainda não foram analisadas |
| Criptografia por coluna de todo conteúdo de mensagem | Busca e inbox ficam caras. Isolamento por RLS, acesso por papel e criptografia at-rest cobrem o P0; reavaliar com o jurídico |
| Manter CPF/RG como na v0 | Sem finalidade documentada; o PRD pede evitar CPF no MVP |

## Consequências

**Positivas**
- Mecanismo pronto quando os prazos forem definidos; só configuração muda.
- Menos dados sensíveis armazenados.

**Negativas**
- Clínicas que usam CPF no cadastro perdem o campo até haver ADR própria (JUR-05).
- Expurgo de mídia e conteúdo reduz histórico disponível para o agente e para eval.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Papéis controlador/operador entre plataforma e clínica, e cláusulas no contrato.
- [ ] Bases legais por finalidade (atendimento, agendamento, marketing) (PRD ADR-009).
- [ ] Prazos de retenção por classe, inclusive a guarda da prova `LEGAL` depois da eliminação do tenant (JUR-12).
- [ ] Se alguma clínica usa CPF/RG hoje e para quê (VER-12; insumo de uma eventual ADR própria).
- [ ] Registro de operações de tratamento e lista de subprocessadores (Google Cloud, provider de LLM, provider de voz, Meta; fornecedores de geração de mídia no P3, proposta, [0029](0029-geracao-de-midia-por-api-de-fornecedor.md)).
- [x] Base legal e prazos da classe `BIOMETRIA` (JUR-26) e do transcrito de ligação (JUR-28): decididos em 11/11/2026. O prazo de guarda da prova de consentimento segue no JUR-12.
