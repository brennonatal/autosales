# 0005. Codinome neutro `autosales`

- **Status:** Aceita
- **Data:** 08/11/2026
- **Relacionadas:** [0015](0015-terraform-e-github-actions.md), [0016](0016-monorepo-uv-pnpm.md)

## Contexto

- O Glow Hub nasceu como versão white-label de outro produto. Tabelas e identificadores mantêm os nomes de origem (`patients`, `doctors`) enquanto a interface fala em "Cliente" e "Especialista" (glow-hub-docs, `docs/01-produto/visao-geral.md`).
- No as-is há identificadores com nome de cliente: workflows n8n por nome de profissional e uma tabela legada de leads com o nome de uma clínica.
- O PRD usava o título de trabalho "Clinic Autopilot", que não é marca comercial.
- Nomes de marca em recurso de infra (projeto GCP, bucket, service account) não podem ser renomeados sem recriar o recurso.

## Decisão

- Codinome técnico **`autosales`** em código e infra:
  - Projetos GCP: `autosales-staging`, `autosales-prod`, `autosales-ops`.
  - Pacote Python `autosales`; pacotes TS com escopo `@autosales/*`.
  - Prefixo de recursos: serviços Cloud Run, buckets, service accounts, filas, chaves KMS, imagens.
- **"Glow Hub"** aparece só em UI, e-mails, templates de mensagem e docs de produto. Vem de configuração (nome, logo, tokens de cor), não de código.
- **"Clinic Autopilot"** é o nome antigo do documento de PRD. Não é usado em código nem em docs novos.
- Nomes de clínicas, profissionais e agentes nunca entram em identificadores. São dados de tenant.
- O schema novo usa os termos do domínio do PRD (`contacts`, `professionals`, `services`), não os herdados (`patients`, `doctors`). O mapeamento fica em [mapeamento de dados](../05-migracao/mapeamento-de-dados.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| `glowhub` em código e infra | Prende a infra à marca atual. Uma troca de marca exigiria recriar projetos e buckets |
| `clinic-autopilot` | Título de trabalho, também com cara de marca, e limita a vertical a clínicas |
| Motor white-label multi-marca | Não há segunda marca à vista. Configuração de nome e tema basta |

## Consequências

**Positivas**
- Troca de marca vira mudança de configuração e conteúdo.
- Sem vazamento de nome de cliente em logs, métricas e nomes de recurso.

**Negativas**
- Dois nomes convivem: quem lê o código vê `autosales`, quem usa vê "Glow Hub". O [glossário](../00-visao/glossario.md) registra a equivalência.

## Pontos a validar

- [ ] Disponibilidade dos IDs de projeto `autosales-*` no GCP (IDs são globais). Se ocupados, usar sufixo curto e registrar aqui.
- [ ] Domínios do produto (ainda ligados à marca) ficam fora desta regra.
