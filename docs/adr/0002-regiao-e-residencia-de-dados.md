# 0002. Região e residência de dados

- **Status:** Aceita (10/11/2026, ACE-02; cópia de backup fora da região: opção A até o PROJ-4, DEC-35)
- **Data:** 08/11/2026
- **Relacionadas:** [0001](0001-migracao-total-para-gcp.md), [0007](0007-cloud-sql-postgres-e-rls.md), [0011](0011-segredos-kms-e-secret-manager.md), [0012](0012-provider-de-llm.md), [0019](0019-retencao-e-dados-sensiveis.md), PRD ADR-001 e ADR-010

## Contexto

- O Supabase atual está em `sa-east-1` (glow-hub-docs, `docs/02-arquitetura/banco-de-dados.md`). Os dados de pacientes já ficam no Brasil hoje.
- Conversas podem conter dados de saúde espontâneos. O PRD trata esse conteúdo como sensível (seções 1.3 e 10.2) e pede avaliação de processamento internacional.
- A LGPD só permite transferência internacional nas hipóteses do art. 33. O regulamento da ANPD sobre o tema (Resolução CD/ANPD nº 19/2024) define cláusulas-padrão contratuais.
- Alguns serviços do GCP gravam fora da região por padrão:
  - Cloud SQL: sem local de backup configurado, o Google escolhe o local, possivelmente uma multirregião (`us`, `eu`, `asia`). Não existe multirregião da América do Sul. A documentação não é explícita para `southamerica-east1` (ver Pontos a validar), por isso o local é sempre configurado.
  - Secret Manager: replicação automática pode guardar em qualquer região.
  - Cloud Logging: o bucket `_Default` fica em `global` se nada for configurado, e o local de um bucket já criado não muda. O bucket `_Required` (audit logs de Admin Activity) não aceita mudança de local nem de sink.
  - Identity Platform é serviço global.

## Decisão

1. **Região primária:** `southamerica-east1` (São Paulo) para dados e compute: Cloud SQL, Cloud Run, Cloud Tasks, Cloud Scheduler, Cloud Storage, Artifact Registry, Cloud KMS.
2. **Local explícito em todo recurso que aceitar:**
   - Cloud SQL com backup location customizado `southamerica-east1`.
   - Secret Manager com replicação gerenciada pelo usuário em `southamerica-east1`.
   - Logs: storage location padrão do Cloud Logging em `southamerica-east1`, definido na Organization. Em projeto criado antes dessa configuração, criar bucket de log regional e redirecionar o sink `_Default` para ele. Exceção: `_Required` não muda de local e fica fora do controle de região.
   - Buckets do Cloud Storage regionais, sem dual-region.
   - Política de organização `constraints/gcp.resourceLocations` restringindo a `southamerica-east1`, com exceções nomeadas para serviços globais.
   - **Ordem (passo 0 do Terraform em `ops`):** Organization ativa (Cloud Identity ou Workspace), local padrão do Logging na org, org policy de localização e só então criação dos projetos `autosales-*`. O local padrão da org vale só para projetos criados depois.
   - **Sem Organization:** org policy e local padrão não existem. Local explícito em todo recurso do Terraform e check no CI que rejeita recurso sem local ou fora de `southamerica-east1`.
3. **Alta disponibilidade:** dentro da região, via HA regional do Cloud SQL (duas zonas, a partir do go-live da clínica piloto, DEC-05) e Cloud Run regional.
4. **Cópia fora da região:** opção A, só `southamerica-east1`, até o PROJ-4 (DEC-35, 10/11/2026). Ver abaixo.

### Cópia de backup fora da região

Decidido no DEC-35 (10/11/2026): opção A até o PROJ-4 (ver **Decisão** abaixo; histórico em [decisões resolvidas](../pendencias/resolvidas/decisoes.md)). A tabela fica como base da reavaliação no PROJ-4.

| Opção | Protege contra | Transferência internacional | Custo/complexidade |
|---|---|---|---|
| A. Só `southamerica-east1`, backups automáticos + PITR + export lógico diário para bucket de backup com retenção travada (destino abaixo) | Erro humano, exclusão de projeto, corrupção lógica | Não | Baixo |
| B. A + cópia em `southamerica-west1` (Santiago) | Perda total da região de São Paulo | Sim (Chile) | Médio |
| C. A + cópia em multirregião `us` | Idem B | Sim (EUA) | Médio |

**Destino do export lógico (opção A):** bucket `autosales-prod-db-backup` no projeto de prod, regional, com retention policy travada (Bucket Lock). Escrita só pela identidade do export; leitura só por grupo de break-glass. Nenhuma identidade de CI (WIF, deployer do Terraform) recebe leitura de objetos. Fica fora do `autosales-ops`, que concentra o acesso do CI ([0015](0015-terraform-e-github-actions.md)). Bucket, job `db-export`, cron, SA e alerta desenhados em [gcp-topologia](../04-infra/gcp-topologia.md#cloud-storage) como proposta da revisão de infraestrutura de 12/11/2026 (ACE-39), com retenção de 30 dias, backups retidos após a exclusão da instância, lien no projeto e proteção contra destruição das chaves KMS ([ADR 0011](0011-segredos-kms-e-secret-manager.md)).

Critérios: RPO/RTO acordados (RPO 5 min, RTO 1 h, DEC-28, em [0007](0007-cloud-sql-postgres-e-rls.md)), parecer jurídico sobre art. 33 e cláusulas-padrão com o Google, custo, histórico de indisponibilidade regional.

**Decisão (DEC-35, 10/11/2026):** opção A no P0 e até o lançamento público (PROJ-4 do [roadmap](../05-planejamento/roadmap.md) e do PRD v1.1). Reavaliar B no PROJ-4, com o parecer jurídico (JUR-13). Perda total de uma região é improvável perto dos riscos já observados no as-is (erro de configuração, credencial expirada).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| `us-central1` ou `us-east1` | Mais barato e com mais modelos de IA, mas toda a base passa a ser transferência internacional. Latência maior para usuários no Brasil |
| Multirregião (Spanner, buckets dual-region) | Custo e complexidade sem requisito que justifique |
| Manter defaults dos serviços | Backups e logs sairiam do Brasil sem decisão explícita |

## Consequências

**Positivas**
- Mantém a residência que o as-is já tem.
- Dados de pacientes no Brasil por padrão, o que simplifica o registro de operações de tratamento.

**Negativas**
- `southamerica-east1` custa mais que regiões dos EUA para a maioria dos serviços.
- Nem todos os modelos de IA têm endpoint regional em São Paulo. O processamento de LLM pode ser a principal transferência internacional ([0012](0012-provider-de-llm.md)).
- Serviços globais (Identity Platform, Cloud Load Balancing, Cloud Armor) processam fora da região. Precisam constar no registro de subprocessadores.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Default atual de backup do Cloud SQL para instâncias em `southamerica-east1` (a documentação não é explícita; configurar o local de qualquer forma).
- [ ] Onde o Identity Platform armazena dados de usuários (e-mail, hash de senha, fatores de MFA).
- [ ] Lista de serviços que a org policy de localização precisa liberar.
- [ ] Existe Organization GCP (Cloud Identity ou Workspace) para aplicar org policies e local padrão de logs. Sem ela, vale o fallback da Decisão.
- [ ] Bucket Lock no bucket de backup impede apagar o projeto de prod enquanto houver objeto retido (lien).
- [ ] Parecer jurídico sobre transferência internacional para backup e para LLM.
- [ ] Reavaliar a cópia fora da região (opção B) no PROJ-4 (DEC-35; reavaliação no DEC-73, MS-43). Uma cópia de backup sozinha não sobe em Santiago. Pré-requisitos a avaliar junto (proposta da revisão de infraestrutura de 12/11/2026, ACE-39): chave KMS para `pii-fields` e `tenant-credentials` acessível fora de São Paulo, réplica do Artifact Registry, tfstate fora da região e Terraform parametrizado por região.
- [ ] Fornecedores de geração de mídia do P3 (proposta) processam fora do Brasil roteiro, mídia da clínica e rosto e voz da equipe, sem dado de paciente: exceção a aceitar com as salvaguardas da [ADR 0029](0029-geracao-de-midia-por-api-de-fornecedor.md) item 9 (JUR-30, JUR-32).
- [x] Provider de voz processa fora do Brasil: exceção aceita com salvaguardas, sem retenção e sem treino (Google Cloud TTS em endpoint regional no PROJ-4; ElevenLabs nos EUA com ZRM e DPA no PROJ-5) ([ADR 0026](0026-voz-do-agente-provider-nota-de-voz-e-clone.md) item 10, JUR-27, 11/11/2026).
