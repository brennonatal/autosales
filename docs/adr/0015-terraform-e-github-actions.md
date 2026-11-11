# 0015. Terraform e GitHub Actions

- **Status:** Aceita (10/11/2026, ACE-02)
- **Data:** 08/11/2026
- **Relacionadas:** [0005](0005-codinome-neutro.md), [0006](0006-cloud-run-como-compute.md), [0016](0016-monorepo-uv-pnpm.md), PRD seção 12.1, NFR-14, NFR-15

## Contexto

No as-is não há infra como código nem pipeline. Cada camada publica de um jeito (glow-hub-docs, `docs/03-operacao/deploy-e-mudancas.md`): editor do Lovable, deploy de edge function que vale na hora, migration no Supabase, salvar e publicar no n8n. Uma correção ficou 2 semanas em rascunho no n8n sem ninguém notar.

O PRD pede IaC, migrações versionadas, ambientes separados, feature flags e rollback (NFR-14, NFR-15). M0 inclui CI/CD e deploy com rollback.

## Decisão

**Infra como código: Terraform**, em `infra/terraform/`:

```text
infra/terraform/
  modules/        cloud-run-service, cloud-sql, tasks-queue, kms, ...
  ops/            projeto autosales-ops: bucket de state, Artifact Registry, WIF
  envs/staging/   projeto autosales-staging
  envs/prod/      projeto autosales-prod
```

- State remoto em bucket GCS no `autosales-ops`, com versionamento e um prefixo por ambiente.
- Terraform gerencia configuração dos serviços (env, secrets montados, scaling, service account), mas **não a imagem em execução nem o tráfego**: `lifecycle.ignore_changes = [template[0].containers[0].image, traffic, client, client_version]`, mais as anotações de deploy, como em [ambientes e deploy](../04-infra/ambientes-e-deploy.md#divisão-terraform--ci). Imagem e traffic split são do pipeline.
- Mudança de env ou secret pelo Terraform cria revisão nova, que recebe tráfego conforme a configuração vigente. Por isso `apply` em prod não roda no meio de um canary.
- Nenhum valor de segredo no Terraform: ele cria o secret no Secret Manager; a versão com o valor é criada fora dele.

**CI/CD: GitHub Actions + Workload Identity Federation**, sem chave JSON de service account.

| Gatilho | Passos |
|---|---|
| Pull request | `ruff`, testes Python (com Postgres), lint e testes TS, build, `terraform plan` de staging comentado no PR |
| Merge em `main` | Build das imagens, push no Artifact Registry (`autosales-ops`, `southamerica-east1`), Cloud Run Job de migração em staging, deploy em staging, smoke tests |
| Promoção para prod (aprovação manual em GitHub Environment) | Mesma imagem (por digest), migração, nova revisão sem tráfego com tag, canary com fração do tráfego, promoção para 100% |
| Rollback | Mover tráfego para a revisão anterior. Migrações expand/contract permitem voltar código sem voltar schema |

- `terraform apply` só pelo pipeline, com aprovação para prod.
- Uma service account de deploy por ambiente; a de staging não tem permissão em prod.
- `terraform plan` de prod só em `main` ou no GitHub Environment `production` com aprovação, nunca em PR. O state guarda valores sensíveis, e um PR pode alterar o workflow. A WIF tem `attribute_condition` limitada ao repositório e, para prod, ao environment protegido.
- Path filters: mudança só em `apps/web` não reconstrói o backend, e vice-versa.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Pulumi | Válido, mas Terraform tem mais módulos e exemplos para GCP e é mais conhecido |
| OpenTofu | Compatível com Terraform. Pode substituir se a licença do Terraform virar problema; trocar depois é barato |
| Cloud Build + Cloud Deploy | Funciona, mas o código e as revisões já estão no GitHub. Cloud Deploy pode entrar depois para canary gerenciado |
| Console e `gcloud` manual | Repete o problema do as-is: estado real diferente do documentado |
| Terraform controlando também a imagem | Cada deploy viraria `terraform apply` com o state inteiro; conflito entre pipeline e IaC |

## Consequências

**Positivas**
- Staging e prod reproduzíveis a partir do repositório.
- O que está em produção é uma revisão identificável, com rollback em segundos.
- Sem chaves de longa duração no GitHub.

**Negativas**
- Mudança manual no console gera drift; precisa de disciplina e `plan` periódico.
- Migração de schema incompatível bloqueia rollback simples; exige revisão de PR atenta ao padrão expand/contract.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Versão de Terraform e provider `google` fixadas.
- [ ] Gestão de feature flags (tabela no Postgres por tenant ou serviço externo). Começar por tabela.
- [ ] Canary automático por métrica de erro ou manual no início.
