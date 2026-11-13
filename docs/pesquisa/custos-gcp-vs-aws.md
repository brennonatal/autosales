# Custos GCP × AWS para o autosales

- **Tipo:** pesquisa (registro datado; não decide nada)
- **Data:** 13/11/2026
- **Resultado:** manter o GCP ([ADR 0001](../adr/0001-migracao-total-para-gcp.md)). Os números do GCP corrigidos estão em [custos.md](../04-infra/custos.md); validação pendente na VER-75
- **Método:** um agente por categoria levantou os preços nas páginas oficiais e na Price List API da AWS; um segundo agente, independente, buscou de novo os itens de maior peso e refez as contas. Prevalece o número do verificador

Pesquisa feita em 13/11/2026. Compara `southamerica-east1` com `sa-east-1` usando o quantitativo do plano (staging, prod com 2 clínicas e prod com cerca de 50 clínicas). Todos os valores estão em US$ por mês, a preço de tabela, sem impostos e sem descontos de compromisso, com free tiers aplicados.

## 1. Resposta curta

**Trocar não vale a pena por custo.** Na fase que importa agora (staging + prod com 2 clínicas), a AWS sai cerca de **US$ 260 a 580 por mês mais cara**, ou US$ 3 a 7 mil por ano, mesmo no desenho mais barato (sem NAT). Com sub-rede privada e NAT a diferença passa disso. Com cerca de 50 clínicas há empate técnico.

Créditos de startup e impostos não mudam a conta:
- **Créditos:** os programas se equivalem, de US$ 1 a 5 mil sem investidor. A elegibilidade não está confirmada em nenhum dos dois.
- **Impostos:** 14% no GCP contra 12,15% a 13,8% na AWS.

A troca exigiria de 21 a 30 pessoa-dias de replanejamento e reabriria 9 ADRs aceitas. Não há economia para pagar esse trabalho.

O LLM provavelmente é o maior custo variável e não depende da nuvem:
- o preço por token é o mesmo nas duas;
- nenhuma das duas serve Claude ou Gemini dentro do Brasil.

As vantagens reais da AWS são pontuais:
- transcrição de áudio (STT) mais barata e processada no Brasil;
- Cognito regional;
- LLM open-weight rodando na própria região.

Elas não justificam migrar a plataforma.

## 2. Total por cenário (US$/mês)

Esta tabela soma as 7 categorias de infraestrutura: banco, computação, borda, rede, filas/cron/segredos/KMS, observabilidade e identidade.

**Fora do total:**
- armazenamento de objetos, que nenhuma categoria cotou;
- LLM;
- TTS/STT (seção 5);
- suporte e impostos (seção 6).

Os números são os verificados. Onde o verificador corrigiu o pesquisador de preços, vale o número dele.

| Cenário | GCP | AWS, sub-rede pública, sem NAT | AWS, sub-rede privada com NAT | Diferença AWS − GCP (sem NAT) |
|---|---|---|---|---|
| Staging | 37 – 71 | 110 – 350 | 180 – 409 | +73 a +279 |
| Prod-2 | 350 – 466 | 538 – 765 | 598 – 901 | +188 a +299 (até ~+435 com NAT em 2 AZs) |
| Prod-50 | 1.087 – 1.926 | 1.044 – 2.151 | 1.108 – 2.295 | −43 a +225 |

### Como os totais foram montados

As categorias foram cotadas separadamente e se sobrepõem. Antes de somar, tirei as duplicidades:

- **IPv4 do ALB:** fica só em borda (saiu de rede).
- **IPv4 das tasks:** fica só em computação (saiu de rede).
- **Coluna "sub-rede pública":** de rede entram só o tráfego entre AZs e o egress. Esse é o desenho que bate com o "sem NAT" do quantitativo.
- **Coluna "com NAT":**
  - Somei as horas e os GB do NAT e tirei o IPv4 das tasks.
  - Usei 1 NAT no limite baixo e 2 NATs (HA) no alto.
  - NAT em sa-east-1 custa US$ 0,093/h, ou seja, US$ 67,89/mês mais US$ 3,65 do EIP. Isso dá US$ 71,54 por AZ.
- **Interface endpoints:** o verificador de filas somou US$ 46 a 92/mês, mas eles só fazem sentido com sub-rede privada **sem** NAT. Esse desenho é inviável, porque o worker precisa chamar WhatsApp, LLM e Asaas. Tirei dos totais. Se a segurança exigir que KMS e Secrets não passem pela internet, eles voltam como custo opcional de US$ 61 a 92/mês.
- **Outras sobreposições:**
  - O CAPTCHA do WAF aparecia em borda e em identidade; contei uma vez.
  - A Lambda "ponte" do limite alto de filas contradiz o worker Fargate sempre ligado da computação; ficou de fora.
  - O DNS já está em borda.

### Leitura

- **Staging:** quase toda a diferença vem da escala a zero. O Cloud Run custa de US$ 0 a 6. Na AWS, o piso é US$ 46 (uma EC2 t4g.medium) e chega a US$ 214 com Fargate sempre ligado. Com desligamento agendado fica em torno de US$ 57.
- **Prod-2:**
  - Banco: o Cloud SQL HA custa US$ 200 a 209, contra US$ 245 a 373 do RDS Multi-AZ.
  - Computação: o Cloud Run sai mais barato (US$ 110 a 195 contra 214 a 263). O Fargate exige 2 GB por vCPU e não escala a zero.
  - Custos fixos de borda e filas que só existem na AWS somam outros US$ 20 a 60.
- **Prod-50:**
  - O Fargate ARM sai 10% a 20% mais barato que o Cloud Run Tier 2.
  - Isso compensa a desvantagem da AWS em observabilidade e rede.
- **Comparação equivalente no prod-50:** os dois lados com métricas por amostra (OTLP/GMP no GCP, AMP na AWS) e computação realista no GCP (US$ 540 a 600).
  - GCP: US$ 1.087 a 1.578.
  - AWS sem NAT: US$ 1.044 a 1.590.
  - Resultado: empate.
- **O que abre as faixas do prod-50 é desenho, não incerteza de preço.** As métricas com rótulo de tenant pelo caminho clássico (custom metrics) custam US$ 297 no GCP e US$ 447 na AWS. Pelo caminho por amostras custam US$ 11 a 13.

### Achado à parte: a estimativa interna do GCP está baixa

O `docs/04-infra/custos.md` estima:
- staging: US$ 50 a 105;
- prod-2: US$ 230 a 400;
- prod-50: US$ 600 a 1.350.

Os números verificados dão:
- staging: US$ 37 a 71;
- prod-2: US$ 350 a 466;
- prod-50: US$ 1.087 a 1.926 (ou 1.087 a 1.578 com métricas OTLP).

Causas:
- **Cloud SQL HA com 100 GB:** o piso real é cerca de US$ 199. O custos.md usa US$ 150.
- **Cloud Run:** em São Paulo cobra a tabela Tier 2 e mantém instâncias mínimas 24/7. Dá US$ 110 a 195 no prod-2 (contra 40 a 100 no custos.md) e US$ 540 a 661 no prod-50 (contra 150 a 400).
- **Cloud Armor:** só a tarifa de US$ 0,75 por milhão de requisições dá US$ 30 no prod-50.

Isso vale com ou sem troca de nuvem. O [custos.md](../04-infra/custos.md) foi corrigido em 13/11/2026 com estes números.

### Exemplo com suporte e impostos (prod-2)

Conta ilustrativa:
- **GCP:** (US$ 350 a 466 + Standard de US$ 29) × 1,14 ≈ **US$ 432 a 564**.
- **AWS:** (US$ 538 a 765 + Business Support+ de 9%, US$ 48 a 69) × 1,1215 a 1,138 ≈ **US$ 657 a 949**.

## 3. Por categoria e cenário (US$/mês, verificado)

As linhas têm sobreposições; os detalhes estão na seção 2. Não some as colunas desta tabela.

| Categoria | Staging GCP | Staging AWS | Prod-2 GCP | Prod-2 AWS | Prod-50 GCP | Prod-50 AWS |
|---|---|---|---|---|---|---|
| Banco (Cloud SQL × RDS) | 17 – 42 | 23 – 56 | 200 – 209 | 245 – 373 | 404 – 754 | 411 – 780 |
| Computação (Cloud Run × Fargate/EC2) + registro | 0,45 – 5,6 | 46 – 214 | 110 – 195 | 214 – 263 | 540 – 661 | 437 – 539 |
| Borda (LB, WAF, certificados, DNS) | 18,26 – 18,54 | 32,28 – 36,87 | 33,86 – 43,59 | 47,58 – 59,71 | 63,65 – 104,05 | 72,03 – 92,34 |
| Rede (NAT, IPv4, endpoints, egress, entre AZs) | 0,2 – 1,5 | 7,5 – 81 | 3,85 – 13 | 19 – 159 | 38,5 – 57 | 54 – 206 |
| Filas, cron, segredos, KMS | 1,41 – 3,03 | 6,4 – 59,1 | 2,08 – 3,82 | 7,71 – 106,8 | 12,66 – 15,1 | 19,41 – 140,17 |
| Observabilidade | 0 – 0,5 | 2,5 – 24 | 0,25 – 1,35 | 24 – 55 | 28 – 327 | 88 – 680 |
| Identidade e captcha | 0 | 0 – 6,65 | 0 | 0 – 2,2 | 0 – 8 | 0 – 19 |
| Armazenamento de objetos | não cotado | não cotado | não cotado | não cotado | não cotado | não cotado |

### Onde o verificador corrigiu o pesquisador de preços

| Categoria e cenário | Antes | Depois | Motivo |
|---|---|---|---|
| Computação AWS staging (piso) | 26,75 | 46 | A t4g.small tem 2 GiB, mas os contêineres somam 2,5 GiB. |
| Computação AWS prod-2 (piso) | 160 | 213,5 | O worker em Lambda precisaria de NAT, porque o Postgres só tem IP privado. |
| Rede AWS (pisos prod-2 / prod-50) | 82 / 118 | 19 / 54 | O pesquisador usou NAT; o verificador usou sub-rede pública. As duas faixas cobrem os dois desenhos. |
| Filas AWS (limite alto) | 11 / 13 / 46 | 59 / 107 / 140 | Entraram os interface endpoints e o teto de 3 versões por chave KMS. Nos totais da seção 2 os endpoints saem. |
| Observabilidade AWS (pisos) | 0,2 / 8 / 57 | 2,5 / 24 / 88 | O free tier vale por Organization, não por conta, e faltava o coletor ADOT. |
| Borda AWS (limite alto) | 59,17 e 92,44 | 59,71 e 92,34 | Erros de soma. Também não dá para ter 2 web ACLs num mesmo ALB. |
| Computação GCP prod-2 (piso) | 115 | 110 | O free tier do modo request-based não tinha sido descontado. |

## 4. Custos escondidos

### Na AWS (o mapeamento direto esquece)

- **NAT Gateway:** US$ 71,54/mês por AZ com o EIP, ou US$ 143 em HA. É mais que o dobro de us-east-1. Mais US$ 0,093/GB processado, somado ao egress normal.
  - O NAT é inevitável se as tasks ficarem em sub-rede privada, porque PrivateLink não alcança Meta, Google, LLM nem Asaas.
  - No GCP o custo fixo equivalente é zero.
  - A nota de custo de troca citava US$ 30 a 45 por AZ; o valor verificado é US$ 71,54.
- **IPv4 público:** US$ 0,005/h por endereço, ou US$ 3,65/mês.
  - Cobrado em cada nó do ALB (mínimo de 2), no EIP do NAT e em cada task com IP público.
  - O número de IPs do ALB cresce quando ele escala.
  - No GCP, IP em forwarding rule é grátis.
- **Interface endpoints:** US$ 15,33/mês por endpoint por AZ. Só tiram do NAT o tráfego para serviços AWS e não substituem o NAT. O endpoint de gateway do S3 é grátis e vale ativar.
- **Fargate:**
  - Não escala a zero: um serviço com desiredCount ≥ 1 é cobrado 24/7.
  - Com 1 vCPU, a memória mínima é 2 GB.
  - Igualar a resiliência multizona do Cloud Run pede 2 tasks por serviço, cerca de US$ 49,60/mês a mais por serviço (ARM).
- **App Runner:** fechado para clientes novos e inexistente em sa-east-1. A data de 30/04/2026 não foi reconfirmada.
- **ALB:** US$ 24,82/mês por ALB, mais LCU. Sobe o piso de borda em cerca de US$ 14 por ambiente em relação à forwarding rule do GCP.
- **Sem equivalente ao Cloud Tasks:**
  - O SQS é pull. O worker fica sempre ligado fazendo polling, ou entra uma Lambda ponte com ALB interno (+US$ 24,82/mês e LCU).
  - O atraso por mensagem vai só até 15 minutos.
  - Não há deduplicação por nome nem limite de despacho por segundo.
  - O backoff passa a ser feito no código.
  - Os 2 crons por minuto já impedem a escala a zero do worker.
- **Secrets e KMS:**
  - Secrets Manager: US$ 0,40 por segredo/mês, contra US$ 0,06 por versão no GCP.
  - KMS: US$ 1 por versão de chave, com teto de US$ 3 por chave após 2 rotações. No GCP, US$ 0,06.
  - Em valor absoluto é pouco.
- **CloudWatch:**
  - Custom metrics a US$ 0,30 por combinação de dimensões. Com rótulo de tenant, chega a US$ 447/mês no prod-50.
  - Alarmes por tenant custam cerca de US$ 68/mês no prod-50.
  - O AMP exige um coletor ADOT sempre ligado (US$ 15,50 a 31/mês).
  - O Amazon Managed Grafana não existe em sa-east-1: ou se hospeda o Grafana (cerca de US$ 31) ou se consultam os dados fora do Brasil.
  - Não há equivalente ao Error Reporting gratuito.
  - O dashboard pago a US$ 3 continua **não confirmado**.
- **Free tier por Organization:** staging e prod em contas separadas dividem a mesma franquia.
- **Tráfego entre AZs:** US$ 0,01/GB em cada sentido (app↔RDS, task↔NAT).
- **Export lógico do banco:** o Snapshot Export do RDS gera Parquet, não um dump restaurável. É preciso uma task agendada de `pg_dump` com S3 Object Lock. O custo é pequeno, mas é trabalho de engenharia.
- **RDS t4g em produção:** é burstable, com linha de base de 20% por vCPU. Carga sustentada gera US$ 40 a 220/mês em créditos de CPU, o que encosta no preço da m7g.large. O piso de US$ 245 do prod-2 não é robusto.
- **RDS Proxy:** a nota de custo de troca o sugeria, mas **não é recomendado**, porque LISTEN/NOTIFY prende a sessão e o SSE depende disso.
- **Suporte:** o Business Support+ é cobrado por conta.

### No GCP

- **Cloud SQL HA:** dobra a vCPU e o storage (US$ 0,51/GB). Todo GB de backup é cobrado (US$ 0,12/GB-mês), sem franquia. A cobrança dos logs de PITR é **não confirmada** (estimativa de US$ 2 a 6).
- **IP ocioso do Cloud SQL:** US$ 0,0154/h (o pesquisador citou 0,015). Não se aplica com IP só privado.
- **Cloud Run em São Paulo:** é Tier 2. O free tier é por billing account e, por ser aplicado a preço Tier 1, cobre menos segundos aqui.
- **Egress Premium:** US$ 0,19/GiB a partir de São Paulo, sem faixa grátis útil. A AWS cobra US$ 0,15/GB com 100 GB grátis.
- **Cloud Armor:**
  - US$ 0,75 por milhão de requisições.
  - O add-on de managed rules (mais US$ 0,75/M) passa a ser cobrado no GA. Se ele abrange as regras OWASP pré-configuradas é **não confirmado**.
- **Alertas do Cloud Monitoring:** passam a ser cobrados a partir de 01/09/2027. Cerca de US$ 9 a 10/mês no prod-2 e US$ 31 no prod-50.
- **Métricas por bytes (`custom.googleapis.com`):** US$ 0,258/MiB. O mesmo risco de cardinalidade da AWS.
- **TLS no Brasil:** se for exigido, troca-se o LB global pelo regional externo em São Paulo (US$ 0,038/h por proxy, cerca de US$ 27,74/mês). O número mínimo de proxies não foi verificado.
- **IP estático para allowlist de fornecedor:** exige Cloud NAT, cerca de US$ 8 a 16/mês. Na AWS o EIP já vem no NAT.
- **Residência (não muda preço, mas é requisito):**
  - O backup do Cloud SQL vai por padrão para a multirregião, que tende a ficar fora do Brasil. O DEC-35 já trata disso.
  - Os buckets `_Default` e `_Required` do Cloud Logging são globais por padrão. A VAL-03 já trata disso.
- **Identity Platform:** é global e não apareceria na lista de residência de dados do Google. Essa afirmação **não foi reverificada**.
- **Custo próprio do Direct VPC egress:** que ele não tem cobrança própria é provável, mas **não confirmado**.

## 5. IA e serviços ligados à nuvem

### LLM

O LLM ficou fora dos totais porque o quantitativo não tem volume de tokens. Provavelmente é o maior custo variável.

- **Claude:** mesmo preço no endpoint global das duas nuvens.
  - Sonnet 5.5: US$ 2/10 por milhão de tokens (entrada/saída).
  - Haiku 4.5: US$ 1/5.
  - O endpoint regional (us/eu) do Vertex custa 10% a mais.
- **Residência:** nenhuma das duas serve Claude no Brasil.
  - No Bedrock em sa-east-1, os Claude 4.x e 5.x só existem como perfil Global, que pode ser roteado para qualquer região.
  - No Vertex, Claude roda em us, eu e global.
- **Gemini:** não tem modelo atual em São Paulo. O Gemini 2.5 Flash era o único e foi aposentado em 20/10/2026. Gemini não existe na AWS.
- **Única opção de LLM no Brasil:** Bedrock sa-east-1 com modelos open-weight, por exemplo gpt-oss-120b a US$ 0,18/0,73 por milhão. A qualidade do agente com tools em pt-BR precisa ser validada.
- **Ciclo de vida:** o Claude Haiku 4.5 no Bedrock tem fim de vida "não antes de 16/10/2026". Os preços dos modelos 5.x mudam com frequência.

### TTS e STT

Valores em US$/mês, sem LLM, para notas de voz do WhatsApp em batch.

| Cenário | GCP | AWS |
|---|---|---|
| Staging | 0 – 2 | 0 – 1 |
| Prod-2 | 16 – 23 | 6 – 12 |
| Prod-50 | 505 – 704 | 150 – 285 |

**STT:**
- O Amazon Transcribe batch custa US$ 0,006/min e roda em sa-east-1 com pt-BR.
- O Google Speech-to-Text V2 custa US$ 0,016/min. O V1 sem data logging custa US$ 0,024/min.
- No GCP, que o STT rode em `southamerica-east1` é **não confirmado** (o Chirp 3 está documentado em us e eu).
- O STT V1 "com data logging" (US$ 0,016/min) autoriza o Google a usar o áudio. Não serve para áudio de paciente.
- **Diferença no prod-50:** a AWS sai US$ 220 a 420/mês mais barata, e é a maior vantagem dela no estudo.

**TTS:**
- Voz premium custa US$ 30 por milhão de caracteres nas duas (Chirp 3 HD e Polly Generative).
- O Google dá 1 milhão de caracteres grátis por mês sem prazo. O Polly Generative dá 100 mil por 12 meses, e pode nem valer para conta nova.
- Em sa-east-1 o Polly só tem a voz Standard, de qualidade claramente inferior. Neural e Generative não existem lá.
- Para voz boa, as duas nuvens mandam o texto para fora do Brasil.

**Fluxo:** o Transcribe batch é assíncrono (S3, depois job, depois polling ou EventBridge). Muda o fluxo do worker, mas cabe no modelo outbox + fila.

**Streaming:** só entra com o canal `voice` (ADR 0027). Custa US$ 0,01/min na AWS e US$ 0,016/min no GCP.

### Google Calendar e OAuth

Custo zero nas duas nuvens. Na AWS continua sendo preciso um projeto GCP (tela de consentimento, client OAuth, cotas). A cobrança futura acima de 1 milhão de requisições por dia ("later in 2026") **não foi reverificada**.

### Usar serviços da AWS sem migrar

Transcribe e Bedrock open-weight podem ser chamados a partir do GCP como fornecedores pontuais. O custo disso é uma credencial a mais, um subprocessador a mais e um DPA a mais (JUR).

## 6. Termos comerciais

### Créditos

| | GCP | AWS |
|---|---|---|
| Sem investidor | Start: US$ 2 mil (empresa com até 2 anos, MVP pronto, plano de captar VC) | Activate Founders: US$ 1 mil, até US$ 5 mil para alguns |
| Trial / cadastro | US$ 300 em 90 dias | US$ 100 no cadastro + até US$ 100 por atividades. O plano Free encerra a conta em 6 meses e não convive com o Activate, que exige plano pago. |
| Com VC ou aceleradora | Scale: US$ 200 a 350 mil em 2 anos | Portfolio: até US$ 200 mil |

- Com o gasto de staging + prod-2, US$ 2.300 do GCP cobrem cerca de 4,5 a 8 meses. Na AWS, US$ 1.200 cobrem cerca de 2,4 a 4,3 meses; se o Founders sair a US$ 5 mil, chegam a 10 a 18 meses.
- A elegibilidade é **não confirmada** nos dois. A ADR 0001 ainda tem esse item como pendente.
- A validade dos créditos Activate não aparece na página.
- Créditos em geral não cobrem Marketplace e podem não cobrir suporte.

### Descontos de compromisso

Eles ficaram fora das estimativas. Só fazem sentido depois do piloto, com o tamanho de instância estável.

- **Cloud SQL CUD:**
  - 25% em 1 ano e 52% em 3 anos, só sobre vCPU e RAM.
  - Não cobre shared-core (staging sem desconto) nem storage.
- **RDS Reserved Instance, 1 ano No Upfront:**
  - t4g.medium Multi-AZ: 38% (economia de US$ 76,36/mês).
  - m6g.large: 39,7%.
  - m7g: só 23%.
- **Database Savings Plans:** 20% no m7g.large Multi-AZ em sa-east-1. Não cobre t4g nem m6g (só geração 7 ou mais nova).
- **Cloud Run flexible CUD:**
  - 28% em 1 ano e 46% em 3 anos no modo instance-based; 17% no request-based.
  - A taxa em São Paulo é **não confirmada**: só a tabela padrão estava legível.
- **Fargate Compute Savings Plan:** 15% em 1 ano e 32% em 3 anos. O Graviton (ARM) já tira cerca de 20% sem compromisso.

### Faturamento no Brasil e impostos

- **GCP:** contratação local com "14% VAT", em BRL, com câmbio fixado no início de cada mês. Aceita boleto e Pix.
- **AWS:** a AWS Serviços Brasil emite NFS-e em BRL com PIS/COFINS de 9,25% e ISS de 2,9%. São 12,15% nominais, ou cerca de 13,8% se o cálculo for por dentro (a página não diz qual).
- **Diferença:** no máximo 2 pontos percentuais, cerca de US$ 10/mês no prod-2.
- **A validar com o contador:**
  - retenções na fonte (CSRF, IRRF);
  - créditos de PIS/COFINS e, a partir da reforma, de CBS/IBS conforme o regime;
  - spread cambial.
- **IOF de 3,5% em cartão internacional:** **não confirmado**. Só importa se alguma delas cobrar em USD do exterior, o que não é o caso para CNPJ brasileiro.

### Suporte

| Plano | Regra | Prod-2 | Prod-50 |
|---|---|---|---|
| GCP Standard | mínimo US$ 29 ou 3% | US$ 29 | US$ 29 a 40 |
| GCP Enhanced | mínimo US$ 100 ou 10% | US$ 100 | US$ 100 a 135 |
| AWS Business Support+ | mínimo US$ 29 por conta ou 9% | US$ 29 a 59 | US$ 81 a 153 |

- Valores da AWS recalculados sobre o gasto AWS real, não sobre o gasto do GCP usado pelo pesquisador.
- A página atual da AWS não lista mais Developer Support.
- O suporte básico é gratuito nas duas. O staging pode ficar sem plano pago.

## 7. Custo de troca e o que muda no desenho

### Tamanho da mudança

Hoje não existe código nem Terraform, então não há migração de runtime. O custo é de replanejamento.

- **Docs:** 69 arquivos citam GCP (68 dos 141 `.md` e o `mapa-do-sistema.html`), em cerca de 575 linhas. 27 das 33 ADRs citam GCP.
- **ADRs aceitas a substituir por ADR nova:** 0001, 0002, 0006, 0007, 0008, 0009, 0011, 0012 e 0015. A 0010 precisa só de ajuste de texto.
- **ADRs em proposta a rever:** 0026, 0027, 0029, 0032 e 0033.
- **Pendências resolvidas que reabrem:** ACE-02, ACE-24, DEC-05, DEC-29, DEC-35 e DEC-56.
- **Pacotes em proposta a refazer:** ACE-27, ACE-33, ACE-37, ACE-39, ACE-40, ACE-42, ACE-43 e DEC-71.
- **Itens que mudam de alvo ou caem:**
  - validações: VAL-01, VAL-03 a VAL-05, VAL-08, VAL-09, VAL-13, VAL-16, VAL-44, VAL-46, VAL-50, VAL-52, VAL-55, VAL-56, VAL-58 e VAL-60;
  - verificações: VER-01, VER-02, VER-52, VER-63 e VER-70 a VER-73.
- **Jurídico:**
  - JUR-03: o DPA do Google vira o DPA da AWS.
  - JUR-27: o Google TTS precisa ser revisto como subprocessador.
- **Esforço:** cerca de **21 a 30 pessoa-dias** (4 a 6 semanas de uma pessoa), mais a rodada de reaceite com o dono.

### O que pede redesenho

| GCP hoje | Na AWS | Efeito |
|---|---|---|
| Cloud Tasks push com OIDC (ADR 0008, ACE-33, ACE-43) | SQS é pull: worker sempre ligado em long poll, ou Lambda com event source mapping. Atraso de no máximo 15 min, sem dedup por nome nem limite por segundo. Retry por visibility timeout e DLQ. | Agendamentos acima de 15 min ficam em `scheduled_jobs`. A conferência do produtor vira IAM `sqs:SendMessage` por fila. |
| Cloud Scheduler HTTP com OIDC | EventBridge Scheduler com alvo SQS ou RunTask | Sai a rota `/cron/*` com invocador; ganha um salto a mais. |
| Cloud Run com escala a zero, ingress interno e `run.invoker` | ECS Fargate atrás de ALB. O idle timeout vai até 4.000 s, o que comporta SSE de 1 h. | Custo fixo maior no staging. Mais ALB e IPv4. |
| Direct VPC egress sem NAT | Tasks em sub-rede pública com IPv4, ou sub-rede privada com NAT | Decisão de postura de segurança explícita. |
| Cloud SQL Python Connector com usuário IAM | Token IAM do RDS (15 min) gerado no pool, sem connector. RDS Proxy não, por causa do LISTEN/NOTIFY. | A discussão do `lazy` (ACE-37) cai. RLS e papéis ficam iguais. |
| Cookie de sessão do Identity Platform | O Cognito não tem API de session cookie. | Sessão própria emitida pela `api`. Reescreve ADR 0009, a seção de auth do frontend, ACE-17 e VAL-08. |
| Bucket Lock, lien, export via Admin API | S3 Object Lock (exige versionamento), deletion protection, SCP e `pg_dump` em task | ACE-39 e VAL-03 refeitos. |
| `signBlob` para URL assinada | Presign local SigV4 | Fica mais simples. |
| Google TTS pela identidade do worker | Polly Standard em sa-east-1 (voz pior) ou Generative em us-east-1 | Reabre DEC-56, VER-63 e JUR-27. |
| Vertex (Claude e Gemini sob um contrato) | Bedrock tem Claude (só Global a partir de sa-east-1), sem Gemini. | O eval do DEC-29 passa a ter Gemini como fornecedor externo. |

Mapeiam quase 1:1:
- Cloud Armor → WAF;
- Secret Manager → Secrets Manager;
- KMS → AWS KMS;
- Artifact Registry → ECR;
- Logging e Trace → CloudWatch e X-Ray;
- WIF → GitHub OIDC;
- Cloud Run Jobs → ECS RunTask.

Os planos B e C de voz da ADR 0027 (UDP) ficam mais fáceis na AWS.

### Argumentos da ADR 0001

Os argumentos de custo e desenho seguem a favor do GCP. Eles estão nas ADRs 0006, 0008 e 0026, não na 0001:
- escala a zero;
- push com OIDC;
- ausência de NAT;
- TTS sem segredo.

O argumento do OAuth do Calendar "no mesmo IAM" é fraco: o projeto GCP mínimo continuaria existindo na AWS.

## 8. Recomendação e próximos passos

**Recomendação:** manter o GCP (ADR 0001) e não abrir ADR de troca.
- Por custo, a AWS perde no staging e no prod-2 e empata no prod-50.
- A troca custa de 4 a 6 semanas de replanejamento e reabre o aceite de quase toda a infraestrutura.
- As vantagens pontuais da AWS (STT, Cognito regional, LLM open-weight no Brasil) podem ser avaliadas como fornecedores isolados, se a residência ou o volume de áudio justificarem.

**Próximos passos:**

1. ~~Corrigir `docs/04-infra/custos.md`~~ Feito em 13/11/2026 ([custos.md](../04-infra/custos.md)). Os orçamentos da ACE-24 cabem no piloto; revisar quando a base de clínicas crescer (R-17).
2. **Validar na calculadora** (registrado como VER-75) (GCP Pricing Calculator ou Cloud Billing Catalog API, que recusou com 403 nesta pesquisa; AWS Pricing Calculator) os números que mais pesam:
   - Cloud SQL `db-custom-1-3840` HA com 100 GB em São Paulo (cerca de US$ 199) e a configuração de 2 a 4 vCPU HA;
   - Cloud Run instance-based em São Paulo (US$ 0,0000216 por vCPU-s) e o CUD flexível nessa região;
   - processamento do LB em São Paulo (US$ 0,012/GiB) e o custo do LB regional externo, caso o TLS precise terminar no Brasil;
   - RDS t4g.medium e m7g.large Multi-AZ, Fargate ARM 1 vCPU/2 GB, NAT e IPv4 em sa-east-1.
3. **Fixar o caminho de métricas por tenant:** OTLP/GMP, ou tirar `tenant_id` dos rótulos. É a maior alavanca de custo do prod-50 nas duas nuvens.
4. **Confirmar a elegibilidade a créditos** (item aberto na ADR 0001). Créditos grandes (Scale ou Portfolio) só existem com VC ou aceleradora.
5. **Abrir verificações onde ainda não houver item:**
   - residência do Identity Platform (não reverificada);
   - STT V2 em `southamerica-east1`;
   - cobrança dos logs de PITR do Cloud SQL.

   Os itens de preço entraram na VER-75. A residência do Identity Platform já é a VER-52; o STT pertence à escolha do provider de transcrição (VER-66). Backup e logs na região já estão cobertos por DEC-35 e VAL-03.
6. **Gatilhos que reabririam a troca** (sem DEC aberta; se algum ocorrer, abrir uma decisão nova em `docs/pendencias/decisoes.md`):
   - créditos AWS grandes sem equivalente no GCP;
   - LGPD exigir LLM ou STT dentro do Brasil;
   - volume de áudio no nível do prod-50.

   Nesse caso, seguir o fluxo de pendências e criar ADR nova em vez de editar as aceitas.

## 9. Fontes (lidas em 13/11/2026)

Itens marcados "não confirmado" não foram verificados em fonte primária ou divergiram do valor citado.

### GCP

- https://cloud.google.com/sql/pricing (tabela de São Paulo). O IPv4 ocioso é US$ 0,0154/h, não 0,015 como o pesquisador citou. A cobrança dos logs de PITR é não confirmada.
- https://docs.cloud.google.com/sql/docs/postgres/cud
- https://cloud.google.com/run/pricing (tabela de São Paulo, Tier 2). O custo próprio do Direct VPC egress é não confirmado.
- https://cloud.google.com/artifact-registry/pricing
- https://cloud.google.com/load-balancing/pricing (US$ 0,012/GiB em São Paulo, extraído do HTML; validar no Billing Catalog)
- https://cloud.google.com/armor/pricing (aplicação do add-on de managed rules à OWASP: não confirmado)
- https://cloud.google.com/certificate-manager/pricing
- https://cloud.google.com/dns/pricing
- https://cloud.google.com/vpc/network-pricing
- https://cloud.google.com/nat/pricing (contagem de instâncias do Cloud Run: não confirmado)
- https://cloud.google.com/tasks/pricing
- https://cloud.google.com/scheduler/pricing
- https://cloud.google.com/secret-manager/pricing
- https://cloud.google.com/kms/pricing
- https://cloud.google.com/stackdriver/pricing (preço único global; SKU de `southamerica-east1` não confirmado)
- https://cloud.google.com/identity-platform/pricing
- https://cloud.google.com/recaptcha/pricing
- https://cloud.google.com/terms/data-residency (não reverificado)
- https://cloud.google.com/model-garden/partner-models/pricing
- https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/haiku-4-5
- https://cloud.google.com/vertex-ai/generative-ai/pricing
- https://cloud.google.com/text-to-speech/pricing
- https://cloud.google.com/speech-to-text/pricing (disponibilidade em `southamerica-east1`: não confirmado)
- https://developers.google.com/workspace/calendar/api/guides/quota (cobrança futura: não reverificado)
- https://cloud.google.com/support/pricing
- https://docs.cloud.google.com/compute/docs/instances/committed-use-discounts-overview (taxa em São Paulo: não confirmado)
- https://cloud.google.com/startup/benefits
- https://docs.cloud.google.com/free/docs/free-cloud-features
- https://docs.cloud.google.com/billing/docs/resources/vat-overview

### AWS: Price List API, sa-east-1

As datas entre parênteses são as de publicação de cada arquivo.

- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRDS/current/sa-east-1/index.json (12/11/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonECS/current/sa-east-1/index.json (11/11/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonECR/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/sa-east-1/index.json (10/11/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonVPC/current/sa-east-1/index.json (05/11/2026). O SKU de VPC Lattice existe, mas sua aplicação à conexão privada do EventBridge é não confirmada (afeta só uma alternativa descartada).
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/sa-east-1/index.json (11/11/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSELB/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/awswaf/current/sa-east-1/index.json (14/09/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRoute53/current/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudFront/current/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSQueueService/current/sa-east-1/index.json (11/11/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSEvents/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSSecretsManager/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/awskms/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonSNS/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonStates/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/sa-east-1/index.json (04/11/2026). A semântica do SKU `CW:OTEL:Bytes` é não confirmada.
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonPrometheus/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSXRay/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSCloudTrail/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCognito/current/sa-east-1/index.json (20/10/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/current/sa-east-1/index.json (09/11/2026)
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonPolly/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/transcribe/current/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/savingsPlan/v1.0/aws/AWSComputeSavingsPlan/20261110215713/sa-east-1/index.json
- https://pricing.us-east-1.amazonaws.com/savingsPlan/v1.0/aws/AWSDatabaseSavingsPlans/current/region_index.json
- https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSAppRunner/current/region_index.json (sa-east-1 ausente)

### AWS: páginas e documentação

- https://aws.amazon.com/rds/postgresql/pricing/
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-tasks-services.html
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html (o limite de 25 serviços por ALB não foi encontrado: não confirmado)
- https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html (a data de 30/04/2026 não foi reconfirmada)
- https://aws.amazon.com/elasticloadbalancing/pricing/
- https://aws.amazon.com/waf/pricing/
- https://aws.amazon.com/certificate-manager/pricing/
- https://aws.amazon.com/vpc/pricing/
- https://aws.amazon.com/ec2/pricing/on-demand/
- https://aws.amazon.com/kms/pricing/
- https://aws.amazon.com/cloudwatch/pricing/ (dashboard pago a US$ 3: não confirmado)
- https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-4-5.html
- https://docs.aws.amazon.com/polly/latest/dg/generative-voices.html (US$ 30/M confirmado só em us-east-1)
- https://aws.amazon.com/premiumsupport/pricing/
- https://aws.amazon.com/about-aws/whats-new/2025/12/database-savings-plans-savings
- https://aws.amazon.com/startups/credits
- https://aws.amazon.com/free/
- https://aws.amazon.com/tax-help/Brazil/ (cálculo por dentro: não informado)

### Fonte secundária

- https://www.pwc.com.br/pt/consultoria-tributaria-societaria/thinking-about-taxes/tax-legis/2025/iof-alteracoes-decretos-federais-n-12466-e-n-12467-2025.html (IOF de 3,5%: não confirmado para 11/2026)

### Outros itens não confirmados

- Gratuidade do tráfego cross-zone do ALB e da replicação Multi-AZ do RDS (conhecimento prévio).
- Cobrança da fase INIT do Lambda.
- Número mínimo de proxies do LB regional externo do GCP.
- Cobrança do segredo gerenciado da senha master do RDS.

### Lacunas desta pesquisa

- Armazenamento de objetos não cotado em nenhuma das nuvens.
- LLM sem volume de tokens.
- Créditos sem elegibilidade confirmada.