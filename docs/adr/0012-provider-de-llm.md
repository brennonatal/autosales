# 0012. Provider de LLM

- **Status:** Proposta (OpenAI no piloto atrás da interface; troca por eval após o lançamento)
- **Data:** 08/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0018](0018-substituicao-do-n8n.md), [0019](0019-retencao-e-dados-sensiveis.md), [0021](0021-sem-migracao-da-v0.md), PRD seções 7 e ADR-008, NFR-03, NFR-12

## Contexto

Uso atual de IA (glow-hub-docs, `docs/02-arquitetura/visao-geral.md`, `integracoes.md`, `docs/04-agentes/clinicas.md`):

| Uso | Onde | Modelo |
|---|---|---|
| Agente da clínica A | n8n, nó AI Agent | `gpt-4o-mini` |
| Agente da clínica B | n8n, nó AI Agent | `gpt-4.1-mini` |
| Transcrição de áudio e descrição de imagem | n8n | OpenAI |
| Copilot da equipe | edge function `suggest-reply` | OpenAI |

Problemas registrados: data e ano alucinados, agente negando dia disponível sem consultar a ferramenta, regras do prompt ignoradas. A doc conclui que regras críticas precisam estar na ferramenta ou no servidor.

O PRD pede structured outputs, tools com schema, policy engine fora do modelo, eval com promotion gates e custo por conversa (7.1 a 7.4, NFR-12). A escolha do modelo fica para avaliação e termos de dados (ADR-008).

O conteúdo enviado ao LLM inclui mensagens de pacientes, que podem ter dados de saúde. Onde o modelo processa é a principal questão de transferência internacional ([0002](0002-regiao-e-residencia-de-dados.md)).

## Decisão

1. **Interface de provider agnóstica** no agent runtime, com quatro capacidades: geração com structured output, tool calling, transcrição de áudio, descrição de imagem/PDF. Cada capacidade pode usar um provider diferente.
2. **Escolha por eval**, não por preferência. A suíte em `evals/` (PRD 7.4) roda os mesmos cenários contra cada candidato.
3. **Modelo e provider fazem parte da versão da policy/persona** ([0018](0018-substituicao-do-n8n.md)). Trocar de modelo passa pelo mesmo gate de promoção que trocar o prompt.
4. A escolha final está **em aberto**. Abaixo, opções, critérios e recomendação.

### Opções

| Candidato | Acesso | Residência (a confirmar) | Observação |
|---|---|---|---|
| OpenAI (`gpt-4o-mini`, `gpt-4.1-mini` e sucessores) | API OpenAI | Processamento fora do Brasil; verificar opções de residência e retenção zero | É o que roda hoje. Base para comparação |
| Claude (`claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5`) | Vertex AI | Vertex oferece endpoint regional, global e multirregional (US, EU). Endpoint regional em `southamerica-east1` não confirmado na doc consultada; o global pode processar em qualquer região | Mesmo contrato e faturamento do GCP |
| Claude | API Anthropic | Processamento fora do Brasil | Recursos novos chegam primeiro aqui |
| Gemini | Vertex AI | Versões Gemini 2.5 listadas em São Paulo, algumas só com provisioned throughput; confirmar a versão atual | Único com chance clara de processamento no Brasil |

### Critérios

| Critério | Medida |
|---|---|
| Integridade de agenda | `booking_integrity`, zero afirmação falsa de reserva (gate obrigatório) |
| Segurança | `unsafe_action_rate`, `hallucinated_fact_rate`, respostas a perguntas clínicas e prompt injection |
| Tools | `invalid_tool_call_rate`, aderência ao schema |
| Qualidade em pt-BR | Tom por persona, avaliação humana em amostra |
| Latência | p95 de turno dentro de NFR-03 (< 15 s) |
| Custo | `cost_per_resolved_conversation` |
| Dados | Local de processamento, retenção pelo provider, uso para treino, DPA, cláusulas de transferência |
| Operação | Disponibilidade, limites de taxa, faturamento |

### Recomendação

Duas decisões, em momentos diferentes:

| Decisão | Quando | Conteúdo |
|---|---|---|
| 1. Provider no piloto | Antes do M4a ([0021](0021-sem-migracao-da-v0.md)) | OpenAI atrás da interface de provider, com perfil do bundle. Pré-requisito: parecer de transferência internacional e DPA (JUR-13). O eval comparativo não bloqueia o piloto |
| 2. Troca de provider | Depois do lançamento (VAL-16) | Via eval e canary. Se um candidato via Vertex empatar, preferir o que processa mais perto |

- **Depois do lançamento (VAL-16):** rodar a suíte de eval com Claude Haiku/Sonnet via Vertex e Gemini via Vertex, usando dataset sintético (JUR-06).
- Transcrição e visão podem ficar em provider diferente do agente; avaliar separado.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Fixar um provider agora | Sem baseline de eval. O as-is mostra que os problemas vêm mais de arquitetura (regra no prompt) do que do modelo |
| Gateway de terceiros (OpenRouter e similares) | Mais um subprocessador com acesso a conteúdo de pacientes |
| Modelo open-weight hospedado no GCP | Custo de GPU e operação sem time de ML |
| Biblioteca de orquestração pesada (LangChain/LangGraph) | O pipeline do PRD é linear com fases determinísticas. Um cliente fino por provider basta |

## Consequências

**Positivas**
- Troca de modelo vira mudança de configuração versionada, com eval e canary.
- Comparação objetiva de custo e qualidade.

**Negativas**
- Manter adaptadores para mais de um provider (diferenças de tool calling e structured output).
- Datasets de eval com conversas reais exigem anonimização e base legal ([0019](0019-retencao-e-dados-sensiveis.md)).

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Disponibilidade regional de Claude no Vertex AI em `southamerica-east1`.
- [ ] Versões Gemini disponíveis em `southamerica-east1` e se exigem provisioned throughput.
- [ ] Termos de retenção, treino e DPA de cada provider.
- [ ] Provider de transcrição de áudio em pt-BR (qualidade em áudio de WhatsApp).
- [ ] Parecer jurídico sobre envio de conteúdo de conversa para processamento fora do Brasil.
