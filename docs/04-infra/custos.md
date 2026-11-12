# Custos

Estimativa mensal aproximada da infra GCP em dois portes: atual (2 clínicas) e ~50 clínicas. **Estimativas de ordem de grandeza, a validar na [calculadora do GCP](https://cloud.google.com/products/calculator) antes do M0.** Preços de `southamerica-east1` são mais altos que os de `us-central1` (Cloud Run em São Paulo é região tier 2). Recursos em [gcp-topologia.md](gcp-topologia.md).

## Premissas

- Valores em USD, sem impostos e sem descontos de uso comprometido.
- Configuração de [gcp-topologia.md](gcp-topologia.md): Cloud SQL de prod zonal e na menor instância até perto do go-live da clínica piloto, HA regional a partir do go-live (DEC-05, 10/11/2026); zonal em staging; load balancer nos dois ambientes, Cloud Armor só em prod; `web`, `api` e `webhooks` com 1 instância mínima em prod.
- Volume de conversas: **hipótese de 300 a 1.000 conversas por clínica por mês**. O número real deve ser medido no banco atual antes de fechar a estimativa ([dados-atuais.md](../01-estado-atual/dados-atuais.md)).
- Free tiers aplicados onde existem (Cloud Run, Cloud Tasks, Identity Platform, Logging, Trace).

## Estimativa por serviço

| Serviço | Staging | Prod, 2 clínicas | Prod, ~50 clínicas | Observação |
|---|---|---|---|---|
| Cloud SQL | 30–50 | 150–220 | 330–700 | Staging `db-g1-small` zonal. Prod `db-custom-1-3840` zonal até perto do go-live da clínica piloto, HA a partir dele (DEC-05), depois 2 a 4 vCPU. HA dobra o custo de instância e disco. Disco de 100 GB a partir do go-live, dimensionado por IOPS (proposta, ACE-37, [gcp-topologia.md](gcp-topologia.md#cloud-sql)): cerca de US$ 30 a 50 a mais com HA, dentro da faixa (**a verificar** na tabela de preços) |
| Cloud Run | 0–10 | 40–100 | 150–400 | Instâncias mínimas são a maior parte no porte atual |
| Load balancer | 20–30 | 20–30 | 30–50 | Regra de encaminhamento cobrada por hora, mais tráfego processado. Staging precisa do LB para ter a mesma origem `web`/`api` de prod ([gcp-topologia.md](gcp-topologia.md#cloud-run-serviços)) |
| Cloud Armor (Standard) | 0 | 15–25 | 20–40 | Por política, por regra e por milhão de requests |
| Cloud Tasks, Cloud Scheduler | 0–2 | 0–2 | 2–10 | Primeiro milhão de operações do Tasks gratuito; Scheduler por job |
| Cloud Storage | 0–1 | 1–3 | 10–25 | Mídia do WhatsApp domina; retenção limita o crescimento. Export lógico diário do banco com 30 dias travados em `autosales-prod-db-backup` (proposta, ACE-39): cerca de 30 cópias comprimidas do banco, pequeno no porte do piloto |
| Secret Manager, KMS | 1–3 | 2–5 | 5–15 | Cache de chave decifrada em memória reduz operações de KMS |
| Logging, Monitoring, Trace, Error Reporting | 0–5 | 0–15 | 30–100 | Cresce com logs verbosos. Ver alavancas. Logging do LB a 100% e bucket de registros de acesso com 6 meses (proposta, ACE-42) somam ingestão e retenção além de 30 dias, pequenas no porte do piloto (**a verificar**). Serviço de paging e monitor externo: plano gratuito ou de poucos dólares, escolha no DEC-71. Data Access logs do KMS e do Secret Manager e pgAudit só de acesso humano (proposta, ACE-43): um registro por decrypt de credencial, pequeno no porte do piloto |
| Identity Platform | 0 | 0 | 0 | Abaixo do limite gratuito de MAU para e-mail e senha. MFA por TOTP não tem custo por uso; SMS teria. reCAPTCHA Enterprise no login e no cadastro (proposta, ACE-43) fica na cota gratuita mensal de avaliações no porte previsto (**a verificar**) |
| Rede (egress) | 0–2 | 1–5 | 10–30 | Respostas a usuários e chamadas a providers. Cloud NAT com IP estático para o `worker`, só se o Asaas tiver allowlist de IP (P1, proposta, ACE-43): IP reservado e processamento por GB, poucos dólares por mês (**a verificar**) |
| **Subtotal infra** | **≈ 50–105** | **≈ 230–400** | **≈ 600–1.350** | |
| `autosales-ops` (Artifact Registry, state) | | 2–5 | 5–10 | Compartilhado |
| LLM | 5–20 | ver abaixo | ver abaixo | Chaves separadas por ambiente |
| WhatsApp | 0 | ver abaixo | ver abaixo | Premissa: pago pela clínica, na WABA dela |
| Voz (provider de voz, proposta) | 0–5 | ver abaixo | ver abaixo | Plano do provider + uso; fora dos tetos da ACE-24 |

No porte de ~50 clínicas a infra fica na faixa de US$ 12 a 27 por clínica por mês, pequena perto do plano Start (R$ 449). Em 2 clínicas o custo fixo de prod domina.

Ao passar de `quota.conversations_month`, a clínica paga excedente por conversa (DEC-33, 10/11/2026). O critério de "conversa não faturada" segue em aberto em DEC-36 e precisa fechar antes do M4 ([Pendências](../pendencias/decisoes.md)).

## Maiores direcionadores

### 1. Cloud SQL HA

Maior item fixo. HA regional mantém uma instância standby do mesmo tamanho, então custa cerca do dobro da zonal. É a escolha certa para prod (NFR-01, NFR-09) a partir do go-live da clínica piloto; até perto dele, prod roda zonal e na menor instância (DEC-05, 10/11/2026). O tamanho começa no mínimo e cresce com métricas. Shared core não tem SLA e não serve para prod.

### 2. Load balancer e Cloud Armor

Custo fixo de cerca de US$ 35 a 55 por mês em prod só para existir. Em troca: domínio próprio, certificado gerenciado, WAF e rate limit na borda. Staging tem só o LB (US$ 20 a 30), sem Cloud Armor.

### 3. LLM

Tende a ser o maior custo variável em escala. O provider do go-live sai de eval no M1 entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência (DEC-29, 10/11/2026); a tabela abaixo é só ordem de grandeza por classe de modelo. Estimativa por conversa:

`custo ≈ turnos × chamadas por turno × (tokens de entrada × preço de entrada + tokens de saída × preço de saída)`

Exemplo com hipóteses: 10 turnos, 1,7 chamada por turno (tools geram chamadas extras), 10 mil tokens de entrada por chamada (instruções da clínica, contexto e histórico curto), 200 de saída.

| Classe de modelo | Preço de referência (USD por milhão de tokens, entrada / saída) | Custo por conversa | 2 clínicas | ~50 clínicas |
|---|---|---|---|---|
| Pequeno (ex.: `gpt-4o-mini`, atual) | 0,15 / 0,60 | ≈ 0,03 | 18–60 | 450–1.500 |
| Pequeno recente (ex.: `gpt-4.1-mini`) | 0,40 / 1,60 | ≈ 0,07 | 40–140 | 1.000–3.500 |
| Médio | ~3 / ~15 | ≈ 0,55 | 330–1.100 | 8.000–27.000 |

Preços de referência a confirmar na tabela vigente de cada provider. O que muda o número:

- Cache de prompt: as instruções da clínica se repetem em toda chamada; cache reduz boa parte do custo de entrada.
- Modelo pequeno para classificação e roteamento, modelo maior só onde a avaliação mostrar ganho ([ADR-0012](../adr/0012-provider-de-llm.md)).
- Budgets por conversa (SYS-AI-08) limitam o pior caso.
- Secundário de outro provider (proposta, [ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md), ACE-41): custa só quando assume com o breaker aberto, mais o eval do M1. Se o endpoint regional exigir capacidade reservada (provisioned throughput) para a quota do pico, vira custo fixo (VAL-59).
- Transcrição de áudio e descrição de imagem somam pouco por mensagem, mas devem entrar na métrica `agent_llm_cost_usd` e no teto diário do tenant ([budgets](../03-arquitetura/agent-runtime.md#budgets-e-limites), proposta).

### 4. WhatsApp

Desde 01/07/2025 a Meta cobra por mensagem de template entregue, não por conversa:

| Tipo | Cobrança |
|---|---|
| Resposta dentro da janela de 24 h (o agente respondendo) | Sem custo |
| Template de utilidade dentro da janela aberta | Sem custo |
| Template de utilidade ou autenticação fora da janela | Cobrado, valor baixo por mensagem |
| Template de marketing | Cobrado, o mais caro. No Brasil, ordem de alguns centavos de dólar por mensagem |

Contas de WhatsApp brasileiras podem ser faturadas em BRL desde 07/2026. WABAs existentes precisam migrar para BRL até 30/06/2027, e pela documentação da Meta a moeda de uma WABA existente não muda; pode ser preciso criar WABA nova. Isso afeta clínicas que entram com WABA já existente; registrar como risco em [riscos.md](../05-planejamento/riscos.md). Tabela oficial: [preços da WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/pricing).

Hoje o onboarding cadastra forma de pagamento na WABA de cada clínica, e envio iniciado pela empresa exige essa forma de pagamento (repositório privado glow-hub-docs: `docs/03-operacao/onboarding-clinica.md`, item 4, e `docs/02-arquitetura/whatsapp-cloud-api.md`). **Premissa a confirmar com o dono do produto ou nas faturas das WABAs:** o custo da Meta é pago pela clínica e não passa pela plataforma, e os templates de follow-up e de reativação são os que mais pesam. Se o modelo de Tech Provider mudar quem paga, revisar aqui ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)).

### 5. Voz

Proposta ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). Provider por fase no DEC-56: Google Cloud TTS no M4, ElevenLabs Enterprise no M5. Preços públicos lidos em 11/11/2026 (elevenlabs.io/pricing, elevenlabs.io/pricing/api e a doc do Chirp 3 HD, sem data na página). Estimativas por nota, minuto e clínica são cálculo nosso.

| Item | Preço | Estimativa |
|---|---|---|
| TTS Google Chirp 3 HD (M4) | ~US$ 30 por milhão de caracteres (VER-63) | Nota de ~300 caracteres: US$ 0,009 |
| TTS `eleven_v4_turbo` ou Flash | US$ 0,04 por mil caracteres | Nota de ~300 caracteres: US$ 0,012 |
| TTS `eleven_v4` ou Multilingual v2 | US$ 0,08 por mil caracteres | Nota de ~300 caracteres: US$ 0,024 |
| Clone IVC | Incluído no plano; ocupa 1 slot de voz | — |
| Agente em ligação | US$ 0,08 por minuto; acima da concorrência do plano, US$ 0,16 | Com o nosso LLM (~US$ 0,01 a 0,03/min, hipótese): ~US$ 0,10/min |
| WhatsApp Calling | Ligação do usuário grátis; ligação da empresa por minuto em pulsos de 6 s | +55: ~US$ 0,013/min segundo terceiro, não confirmado (VER-60) |
| Plano do provider (M5) | Enterprise, exigido pelo Zero Retention Mode (DEC-56). Preço sob contrato, não público (VER-61). Referência dos planos públicos: Pro US$ 99/mês, Scale US$ 299, Business US$ 990 | Custo fixo que entra antes da receita de clone e ligações |

Exemplo (hipótese): clínica com 300 notas por mês no Google (M4): ~US$ 2,70. A mesma clínica no M5, com clone e 100 ligações de 3 min por mês: US$ 3,60 a 7,20 de notas + ~US$ 30 de ligações ≈ US$ 34 a 37 por mês, mais a parte dela no contrato Enterprise. Entra no preço do plano e na franquia (DEC-58).

Gatilho: acima de ~4.000 a 5.000 min/mês na plataforma, um media plane próprio pode custar cerca de metade do variável, sem contar operação (estimativa; VM em São Paulo não cotada) ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)).

### 6. Conteúdo gerado

Proposta ([ADR 0028](../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../adr/0029-geracao-de-midia-por-api-de-fornecedor.md), [ADR 0032](../adr/0032-edicao-de-video-por-plano-de-edicao.md)), P3. **Nenhum preço foi levantado ainda:** a pesquisa de 11/11/2026 compara arquiteturas, não preços (VER-64). Fica fora do orçamento GCP da ACE-24.

| Item | Como é cobrado | Situação |
|---|---|---|
| Imagem gerada | Por imagem ou por crédito do fornecedor | Preço em VER-64 |
| Vídeo e avatar | Por segundo ou minuto gerado, com plano mínimo em alguns fornecedores | Preço em VER-64 |
| LLM do estrategista, do roteiro e da legenda | Por token, no provider de LLM do plano | Uma execução por clínica por período; some no teto de LLM do item 3 |
| `worker-media` (FFmpeg) | CPU e memória do Cloud Run por segundo de montagem, escala a zero | A medir no VAL-50 |
| Render da edição de vídeo (ADR 0032) | Mesma CPU e memória do `worker-media`, por segundo de render; um render por proporção (até três) mais prévias. Medido em `usage_records` (`rendered_video_seconds`) | A medir no VAL-51 |
| Transcrição para legenda (ADR 0032) | Por segundo ou minuto de áudio, no provider de transcrição; só vídeo enviado ou com fala gravada. Medido em `usage_records` (`transcribed_seconds`) | Preço em VER-66 |
| Storage de mídia | GCS por GB, com lifecycle nas versões antigas e nas prévias e intermediários da edição | Pequeno frente à geração |
| GPU self-hosted (backend experimental) | Hora de GPU, inclusive ociosa e de inicialização | Só se o piloto justificar |

A métrica que decide é o **custo por minuto aprovado**: todo o custo (tentativas descartadas, GPU ociosa, CPU, storage e operação) dividido pelos minutos que a clínica aprovou. O mesmo vale por imagem aprovada. Sai do piloto VAL-49 e entra no preço do plano e na franquia (DEC-65). Controles: teto diário por clínica (`content.daily_generation_cost_cap_micros`, que também soma transcrição e render), franquia mensal, duração máxima do vídeo editado (`limit.content_video_max_seconds`) e reaproveitamento de etapa pronta.

## Comparação com o custo atual

Sem números do atual neste repositório. Comparação qualitativa:

| Aspecto | Atual (Supabase + n8n no Railway + OpenAI) | Alvo (GCP) |
|---|---|---|
| Custo fixo em prod | Baixo: plano do Supabase e uso no Railway | Maior: Cloud SQL HA, instâncias mínimas, load balancer |
| Staging | Não existe | Custo novo, pequeno |
| n8n | Instância compartilhada com outros clientes | Não existe |
| Redis | Usado pelo buffer do n8n | Não existe |
| LLM | OpenAI direto | Mesmo tipo de custo, agora medido por tenant e conversa |
| Custo de operar | Edição manual de workflow por clínica, sem staging, sem alertas | IaC, deploy com rollback, alertas. Menos horas de suporte por clínica |

Para o número do atual, levantar as faturas de Supabase, Railway e OpenAI dos últimos 3 meses e registrar em [riscos.md](../05-planejamento/riscos.md).

## Alavancas de redução

| Alavanca | Economia esperada | Quando |
|---|---|---|
| Prod sem HA e na menor instância até perto do go-live da clínica piloto (DEC-05, decidido em 10/11/2026; [R-05](../05-planejamento/riscos.md)) | Metade do Cloud SQL de prod durante M0 a M3a | Até o go-live da clínica piloto (M3b) |
| Desconto de uso comprometido de 1 ano no Cloud SQL | ~25% no item | Após 3 meses estáveis em prod |
| Parar o Cloud SQL de staging fora do horário (política de ativação via Scheduler) | ~50% do banco de staging | Desde o início |
| `web` com 0 instâncias mínimas em prod | ~US$ 10–20 | Se o cold start do Next.js for aceitável |
| Exclusão de logs de request de health check e de nível DEBUG | Parte do Logging | Desde o início |
| Cache de prompt e modelo menor para roteamento | Maior parte do custo de LLM | Na escolha do provider |
| Retenção de mídia ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) | Storage | Desde o início |
| Modo `mirror` em vez de responder tudo por voz; modelo Turbo ou Flash; teto diário de voz | Maior parte do custo de TTS | Desde o M4 (proposta) |
| Duração máxima curta e respostas de até 2 frases na ligação | Minutos de ligação | Desde o M5 (proposta) |

Orçamentos com alerta em 50%, 90% e 100% por projeto ([observabilidade.md](observabilidade.md#alertas)). Valores aceitos (ACE-24, 10/11/2026): staging US$ 100 por mês, prod US$ 500 por mês sem LLM. O custo de voz também fica fora desses valores. Como o LLM não entra no orçamento GCP, o gasto de LLM tem barreiras próprias: teto diário por tenant ([agent runtime](../03-arquitetura/agent-runtime.md#budgets-e-limites)), alerta absoluto da plataforma ([observabilidade.md](observabilidade.md#alertas)) e limite de gasto mensal no próprio provider também em prod, acima da soma dos tetos (proposta, ACE-42).
