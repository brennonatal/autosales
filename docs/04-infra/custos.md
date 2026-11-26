# Custos

Estimativa mensal da infra GCP em três colunas: staging, prod com 2 clínicas e prod com ~50 clínicas. **Preços de tabela de `southamerica-east1` conferidos em 13/11/2026** nas páginas oficiais, com uma segunda leitura independente dos itens de maior peso ([pesquisa de custos GCP × AWS](../pesquisa/custos-gcp-vs-aws.md)). Os números que mais pesam ainda passam pela [calculadora do GCP](https://cloud.google.com/products/calculator) ou pelo Cloud Billing Catalog até o fim do PROJ-0 (VER-75, VAL-02). São Paulo é mais cara que `us-central1`: o Cloud Run cobra a tabela Tier 2. Recursos em [gcp-topologia.md](gcp-topologia.md).

## Premissas

- Valores em USD, sem impostos e sem descontos de uso comprometido. A contratação local do GCP no Brasil acrescenta 14% de tributo na fatura em BRL ([pesquisa](../pesquisa/custos-gcp-vs-aws.md#6-termos-comerciais)).
- Configuração de [gcp-topologia.md](gcp-topologia.md): Cloud SQL de prod zonal e na menor instância até perto do go-live da clínica piloto, HA regional a partir do go-live (DEC-05, 10/11/2026); zonal em staging; load balancer nos dois ambientes, Cloud Armor só em prod; `web`, `api` e `webhooks` com 1 instância mínima em prod.
- Quantidades usadas (hipótese): prod com 2 clínicas tem cerca de 3 M requests, 100 mil tasks, 15 GB de logs e 20 GB de egress por mês. Com ~50 clínicas: 40 M requests, 3 M tasks, 80 GB de logs, 200 GB de egress, banco HA de 2 a 4 vCPU com 200 GB e cerca de 2 instâncias médias por serviço. Quantitativo completo na [pesquisa](../pesquisa/custos-gcp-vs-aws.md).
- Volume de conversas: **hipótese de 300 a 1.000 conversas por clínica por mês**. O número real deve ser medido no banco atual antes de fechar a estimativa ([dados-atuais.md](../01-estado-atual/dados-atuais.md)).
- Free tiers aplicados onde existem (Cloud Run, Cloud Tasks, Secret Manager, Identity Platform, reCAPTCHA, Logging, Trace). Os free tiers são por conta de faturamento: staging e prod dividem a mesma franquia.

## Estimativa por serviço

| Serviço | Staging | Prod, 2 clínicas | Prod, ~50 clínicas | Observação |
|---|---|---|---|---|
| Cloud SQL | 17–42 | 200–210 | 405–755 | Staging `db-g1-small` zonal (US$ 0,0525/h): ~US$ 14 se desligado fora do horário, ~US$ 38 ligado o mês todo, mais disco. Prod `db-custom-1-3840` com HA (US$ 148 de instância) e 100 GB de SSD HA (US$ 0,51/GB, US$ 51) a partir do go-live (DEC-05; disco por IOPS, proposta, ACE-37). Antes do go-live, zonal com 20 GB: cerca de US$ 80. ~50 clínicas: 2 vCPU HA (US$ 296) a 4 vCPU HA (US$ 592) com 200 GB. Backups a US$ 0,12/GB-mês, sem franquia. Cobrança dos logs de PITR (estimados em US$ 2 a 6) **a verificar** (VER-75) |
| Cloud Run | 0–6 | 110–195 | 540–660 | Instâncias mínimas 24/7 dominam: em prod, `api` ~US$ 63, `web` ~US$ 26 e `webhooks` ~US$ 22 por mês. Tier 2 em São Paulo: US$ 0,0000216 por vCPU-s e US$ 0,0000024 por GiB-s no modo instance-based; o free tier é calculado a preço Tier 1 e rende menos aqui. Staging escala a zero e fica no free tier se prod não o consumir antes. Com ~50 clínicas a faixa realista é US$ 540 a 600; 660 supõe tudo instance-based 24/7. Inclui Artifact Registry |
| Load balancer e DNS | 18–19 | 18–19 | 20–22 | Duas forwarding rules (HTTPS e redirect) a US$ 0,025/h: US$ 18,25. Dados processados a US$ 0,012/GiB em São Paulo. Cloud DNS e certificados gerenciados: centavos. Se a terminação TLS tiver de ficar no Brasil, o LB regional externo custa ~US$ 28 por proxy (**a verificar**, VER-75) |
| Cloud Armor (Standard) | 0 | 15–25 | 43–82 | US$ 5 por política, US$ 1 por regra e US$ 0,75 por milhão de requests. O limite alto soma o add-on de managed rules (+US$ 0,75 por milhão); se ele se aplica às regras OWASP pré-configuradas: **a verificar** (VER-75). Com ~50 clínicas a tarifa por request domina |
| Cloud Tasks, Cloud Scheduler | 1–1,5 | 1–1,5 | 3–4 | Primeiro milhão de operações do Tasks gratuito por conta de faturamento, depois US$ 0,40 por milhão. Scheduler a US$ 0,10 por job, 3 grátis |
| Cloud Storage | 0–1 | 1–3 | 10–25 | Não cotado na pesquisa de 13/11/2026 (**a verificar**, VER-75). Mídia do WhatsApp domina; retenção limita o crescimento. Export lógico diário do banco com 30 dias travados em `autosales-prod-db-backup` (proposta, ACE-39): cerca de 30 cópias comprimidas do banco, pequeno no porte do piloto |
| Secret Manager, KMS | 0,5–2 | 1–2,5 | 10–12 | US$ 0,06 por versão ativa de segredo (6 grátis) e por versão de chave; US$ 0,03 por 10 mil operações. Com ~50 clínicas, ~3 M operações de KMS (US$ 9) dominam; cache de chave decifrada em memória reduz |
| Logging, Monitoring, Trace, Error Reporting | 0–0,5 | 0–1,5 | 28–330 | Logs a US$ 0,50/GiB acima de 50 GiB grátis por projeto; retenção além de 30 dias cobrada à parte. Logging do LB a 100% e bucket de registros de acesso com 6 meses (proposta, ACE-42): centavos no porte do piloto. **Métricas com rótulo de tenant decidem a faixa de ~50 clínicas:** por amostra (Managed Prometheus ou OTLP, US$ 0,06 por milhão de amostras) ficam em ~US$ 11 e o total em US$ 28 a 40; como custom metrics cobradas por bytes (US$ 0,258/MiB) passam de US$ 290. Alertas passam a ser cobrados a partir de 01/09/2027 (US$ 0,35 por condição mais execuções): ~US$ 10 no prod com 2 clínicas e ~US$ 31 com ~50. Serviço de paging e monitor externo: plano gratuito ou de poucos dólares, escolha no DEC-71. Data Access logs do KMS e do Secret Manager e pgAudit só de acesso humano (proposta, ACE-43): pequenos no porte do piloto |
| Identity Platform, reCAPTCHA | 0 | 0 | 0–8 | E-mail e senha grátis até 50 mil MAU. MFA por TOTP sem custo por uso; SMS teria (US$ 0,02 por SMS no Brasil). reCAPTCHA Enterprise no login e no cadastro (proposta, ACE-43): 10 mil avaliações grátis por mês por organização; acima, taxa fixa de US$ 8 até 100 mil |
| Rede (egress) | 0–1,5 | 4–13 | 38–57 | Egress Premium de São Paulo a US$ 0,19/GiB, sem faixa grátis útil; tráfego entre zonas a US$ 0,01/GiB. O limite alto inclui Cloud NAT com IP estático para o `worker`, só se o Asaas tiver allowlist de IP (P1, proposta, ACE-43, VER-74): ~US$ 0,0014 por hora por instância, US$ 3,65 do IP e US$ 0,045/GiB processado, cerca de US$ 8 a 16 por mês |
| **Subtotal infra** | **≈ 40–75** | **≈ 350–470** | **≈ 1.100–1.950** | Com ~50 clínicas e métricas por amostra: ≈ 1.100–1.670 |
| `autosales-ops` (Artifact Registry, state) | | 1–3 | 2–5 | Compartilhado. US$ 0,10/GiB-mês acima de 0,5 GiB |
| Suporte do GCP | 0 | 0–29 | 0–40 | Básico gratuito. Standard: maior entre US$ 29 e 3% do gasto. Enhanced: maior entre US$ 100 e 10% |
| LLM | 5–20 | ver abaixo | ver abaixo | Chaves separadas por ambiente |
| WhatsApp | 0 | ver abaixo | ver abaixo | Premissa: pago pela clínica, na WABA dela |
| Voz (provider de voz, proposta) | 0–5 | ver abaixo | ver abaixo | Plano do provider + uso; fora dos tetos da ACE-24 |

No porte de ~50 clínicas a infra fica na faixa de US$ 22 a 39 por clínica por mês (US$ 22 a 33 com métricas por amostra), antes do tributo de 14%. Esse valor entra na conta de margem do plano Start (R$ 449). Em 2 clínicas o custo fixo de prod domina: Cloud SQL HA e as três instâncias mínimas do Cloud Run são cerca de 85% do total.

Os orçamentos aceitos (ACE-24) seguem válidos para o piloto: prod com 2 clínicas fica entre US$ 350 e 470, abaixo dos US$ 500, mas o alerta de 90% pode disparar. Com mais clínicas o teto de prod precisa subir junto (R-17).

A estimativa anterior deste documento (até 12/11/2026) dava US$ 230 a 400 para prod com 2 clínicas e US$ 600 a 1.350 para ~50. Estava baixa no Cloud Run (tabela Tier 2 e instâncias mínimas 24/7), no piso do Cloud SQL HA com 100 GB e na tarifa por request do Cloud Armor ([pesquisa](../pesquisa/custos-gcp-vs-aws.md#achado-à-parte-a-estimativa-interna-do-gcp-está-baixa)).

Ao passar de `quota.conversations_month`, a clínica paga excedente por conversa (DEC-33, 10/11/2026). O critério de "conversa não faturada" segue em aberto em DEC-36 e precisa fechar antes do PROJ-4 ([Pendências](../pendencias/decisoes.md)).

## Maiores direcionadores

### 1. Cloud SQL HA

Maior item fixo: cerca de US$ 200 por mês no prod com 2 clínicas (1 vCPU HA mais 100 GB de SSD HA). HA regional mantém uma instância standby do mesmo tamanho, então custa cerca do dobro da zonal, na instância e no disco. É a escolha certa para prod (NFR-01, NFR-09) a partir do go-live da clínica piloto; até perto dele, prod roda zonal e na menor instância (DEC-05, 10/11/2026). O tamanho começa no mínimo e cresce com métricas. Shared core não tem SLA e não serve para prod.

### 2. Instâncias mínimas do Cloud Run

Segundo maior item fixo: `web`, `api` e `webhooks` com 1 instância mínima em prod somam cerca de US$ 110 por mês na tabela Tier 2 de São Paulo, antes de qualquer tráfego. O `worker` escala a zero e quase não pesa no porte do piloto.

### 3. Load balancer e Cloud Armor

Custo fixo de cerca de US$ 33 a 40 por mês em prod só para existir (forwarding rules, política e regras). Em troca: domínio próprio, certificado gerenciado, WAF e rate limit na borda. Com volume, a tarifa do Cloud Armor por milhão de requests passa a dominar. Staging tem só o LB (~US$ 18), sem Cloud Armor.

### 4. LLM

Tende a ser o maior custo variável em escala. O provider do go-live sai de eval no PROJ-1 entre OpenAI, Claude e Gemini (via Vertex), por qualidade, custo e residência (DEC-29, 10/11/2026); a tabela abaixo é só ordem de grandeza por classe de modelo. Estimativa por conversa:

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
- Secundário de outro provider (proposta, [ADR 0033](../adr/0033-fallback-de-llm-e-modo-degradado.md), ACE-41): custa só quando assume com o breaker aberto, mais o eval do PROJ-1. Se o endpoint regional exigir capacidade reservada (provisioned throughput) para a quota do pico, vira custo fixo (VAL-59).
- Transcrição de áudio e descrição de imagem somam pouco por mensagem, mas devem entrar na métrica `agent_llm_cost_usd` e no teto diário do tenant ([budgets](../03-arquitetura/agent-runtime.md#budgets-e-limites), proposta).

### 5. WhatsApp

Desde 01/07/2025 a Meta cobra por mensagem de template entregue, não por conversa:

| Tipo | Cobrança |
|---|---|
| Resposta dentro da janela de 24 h (o agente respondendo) | Sem custo |
| Template de utilidade dentro da janela aberta | Sem custo |
| Template de utilidade ou autenticação fora da janela | Cobrado, valor baixo por mensagem |
| Template de marketing | Cobrado, o mais caro. No Brasil, ordem de alguns centavos de dólar por mensagem |

Contas de WhatsApp brasileiras podem ser faturadas em BRL desde 07/2026. WABAs existentes precisam migrar para BRL até 30/06/2027, e pela documentação da Meta a moeda de uma WABA existente não muda; pode ser preciso criar WABA nova. Isso afeta clínicas que entram com WABA já existente: risco R-39 em [riscos.md](../05-planejamento/riscos.md), confirmação na VER-43. Tabela oficial: [preços da WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/pricing).

Hoje o onboarding cadastra forma de pagamento na WABA de cada clínica, e envio iniciado pela empresa exige essa forma de pagamento (repositório privado glow-hub-docs: `docs/03-operacao/onboarding-clinica.md`, item 4, e `docs/02-arquitetura/whatsapp-cloud-api.md`). **Premissa a confirmar com o dono do produto ou nas faturas das WABAs:** o custo da Meta é pago pela clínica e não passa pela plataforma, e os templates de follow-up e de reativação são os que mais pesam. Se o modelo de Tech Provider mudar quem paga, revisar aqui ([ADR-0013](../adr/0013-whatsapp-cloud-api-direta-e-tech-provider.md)).

### 6. Voz

Proposta ([ADR 0026](../adr/0026-voz-do-agente-provider-nota-de-voz-e-clone.md), [ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)). Provider por fase no DEC-56: Google Cloud TTS no PROJ-4, ElevenLabs Enterprise no PROJ-5. Preços públicos lidos em 11/11/2026 (elevenlabs.io/pricing, elevenlabs.io/pricing/api e a doc do Chirp 3 HD, sem data na página). Estimativas por nota, minuto e clínica são cálculo nosso.

| Item | Preço | Estimativa |
|---|---|---|
| TTS Google Chirp 3 HD (PROJ-4) | ~US$ 30 por milhão de caracteres (VER-63) | Nota de ~300 caracteres: US$ 0,009 |
| TTS `eleven_v4_turbo` ou Flash | US$ 0,04 por mil caracteres | Nota de ~300 caracteres: US$ 0,012 |
| TTS `eleven_v4` ou Multilingual v2 | US$ 0,08 por mil caracteres | Nota de ~300 caracteres: US$ 0,024 |
| Clone IVC | Incluído no plano; ocupa 1 slot de voz | — |
| Agente em ligação | US$ 0,08 por minuto; acima da concorrência do plano, US$ 0,16 | Com o nosso LLM (~US$ 0,01 a 0,03/min, hipótese): ~US$ 0,10/min |
| WhatsApp Calling | Ligação do usuário grátis; ligação da empresa por minuto em pulsos de 6 s | +55: ~US$ 0,013/min segundo terceiro, não confirmado (VER-60) |
| Plano do provider (PROJ-5) | Enterprise, exigido pelo Zero Retention Mode (DEC-56). Preço sob contrato, não público (VER-61). Referência dos planos públicos: Pro US$ 99/mês, Scale US$ 299, Business US$ 990 | Custo fixo que entra antes da receita de clone e ligações |

Exemplo (hipótese): clínica com 300 notas por mês no Google (PROJ-4): ~US$ 2,70. A mesma clínica no PROJ-5, com clone e 100 ligações de 3 min por mês: US$ 3,60 a 7,20 de notas + ~US$ 30 de ligações ≈ US$ 34 a 37 por mês, mais a parte dela no contrato Enterprise. Entra no preço do plano e na franquia (DEC-58).

Gatilho: acima de ~4.000 a 5.000 min/mês na plataforma, um media plane próprio pode custar cerca de metade do variável, sem contar operação (estimativa; VM em São Paulo não cotada) ([ADR 0027](../adr/0027-ligacoes-do-agente-pelo-whatsapp.md)).

### 7. Conteúdo gerado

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
| Prod sem HA e na menor instância até perto do go-live da clínica piloto (DEC-05, decidido em 10/11/2026; [R-05](../05-planejamento/riscos.md)) | Metade do Cloud SQL de prod durante PROJ-0 a PROJ-3a | Até o go-live da clínica piloto (PROJ-3b) |
| Serviços de prod com 0 instâncias mínimas até o go-live da clínica piloto (decidido em 25/11/2026; [MS-38](../05-planejamento/iniciativas/3-piloto/proj-3b-piloto/ms-38-prontidao-operacional-e-juridica.md)) | ~US$ 110 por mês durante PROJ-0 a PROJ-3a | Até o go-live da clínica piloto (PROJ-3b) |
| Desconto de uso comprometido de 1 ano no Cloud SQL | ~25% sobre vCPU e memória (52% em 3 anos); não cobre disco nem shared-core | Após 3 meses estáveis em prod |
| Desconto de uso comprometido flexível no Cloud Run | 28% em 1 ano e 46% em 3 anos no modo instance-based; 17% no request-based. Taxa em São Paulo **a verificar** (VER-75) | Após 3 meses estáveis em prod |
| Métricas com rótulo de tenant por amostra (Managed Prometheus ou OTLP), não como custom metrics cobradas por bytes | Até ~US$ 290 por mês com ~50 clínicas (VER-75) | Desde o PROJ-0, na instrumentação |
| Parar o Cloud SQL de staging fora do horário (política de ativação via Scheduler) | ~50% do banco de staging | Desde o início |
| `web` com 0 instâncias mínimas em prod | ~US$ 20–26 | Se o cold start do Next.js for aceitável |
| Exclusão de logs de request de health check e de nível DEBUG | Parte do Logging | Desde o início |
| Cache de prompt e modelo menor para roteamento | Maior parte do custo de LLM | Na escolha do provider |
| Retenção de mídia ([ADR-0019](../adr/0019-retencao-e-dados-sensiveis.md)) | Storage | Desde o início |
| Modo `mirror` em vez de responder tudo por voz; modelo Turbo ou Flash; teto diário de voz | Maior parte do custo de TTS | Desde o PROJ-4 (proposta) |
| Duração máxima curta e respostas de até 2 frases na ligação | Minutos de ligação | Desde o PROJ-5 (proposta) |

Orçamentos com alerta em 50%, 90% e 100% por projeto ([observabilidade.md](observabilidade.md#alertas)). Valores aceitos (ACE-24, 10/11/2026): staging US$ 100 por mês, prod US$ 500 por mês sem LLM. O custo de voz também fica fora desses valores. Como o LLM não entra no orçamento GCP, o gasto de LLM tem barreiras próprias: teto diário por tenant ([agent runtime](../03-arquitetura/agent-runtime.md#budgets-e-limites)), alerta absoluto da plataforma ([observabilidade.md](observabilidade.md#alertas)) e limite de gasto mensal no próprio provider também em prod, acima da soma dos tetos (proposta, ACE-42).
