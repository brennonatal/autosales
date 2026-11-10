# 0005. Codinome neutro `autosales`

- **Status:** Aceita (revista em parte por [0020](0020-plataforma-do-zero-com-piso-de-features.md))
- **Data:** 08/11/2026
- **Relacionadas:** [0015](0015-terraform-e-github-actions.md), [0016](0016-monorepo-uv-pnpm.md), [0020](0020-plataforma-do-zero-com-piso-de-features.md)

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
- **Marca comercial** aparece só em UI, e-mails, templates de mensagem e docs de produto. Vem de configuração e de um arquivo de tema (nome, logo, cores), não de código.
- **"Glow Hub"** é a marca da v0 e não é reusada (DEC-03, 10/11/2026). A marca do produto novo (nome, logotipo, cor, tipografia, tom de voz) segue em aberto, decisão do dono (DEC-03), com prazo no início do piloto em staging (M3b). Até lá, o console usa tema neutro provisório e os docs falam em "plataforma nova" ou `autosales`.
- **Domínio:** provisório e neutro, congelado até depois do M3 (DEC-04, 10/11/2026). O nome do domínio está em VER-54.
- **"Clinic Autopilot"** é o nome antigo do documento de PRD. Não é usado em código nem em docs novos.
- Nomes de clínicas, profissionais e agentes nunca entram em identificadores. São dados de tenant.
- O schema novo é desenhado do zero com os termos do domínio do PRD (`contacts`, `professionals`, `services`), sem nomes herdados da v0 (`patients`, `doctors`). Fonte: [modelo de dados](../03-arquitetura/modelo-de-dados.md).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| `glowhub` em código e infra | Prende a infra à marca da v0, que pode não ser a do produto novo. Uma troca de marca exigiria recriar projetos e buckets |
| `clinic-autopilot` | Título de trabalho, também com cara de marca, e limita a vertical a clínicas |
| Motor white-label multi-marca | Não há segunda marca à vista. Configuração de nome e tema basta |

## Consequências

**Positivas**
- Troca de marca vira mudança de configuração e conteúdo.
- Sem vazamento de nome de cliente em logs, métricas e nomes de recurso.

**Negativas**
- Dois nomes convivem: quem lê o código vê `autosales`, quem usa vê a marca comercial (hoje "Glow Hub" na v0; a do produto novo em aberto). O [glossário](../00-visao/glossario.md) registra a equivalência.

## Pontos a validar

Status consolidado em [Pendências](../pendencias.md).

- [ ] Disponibilidade dos IDs de projeto `autosales-*` no GCP (IDs são globais). Se ocupados, usar sufixo curto e registrar aqui.
- [x] Domínio: provisório neutro, congelado até depois do M3 (DEC-04, 10/11/2026).
- [ ] Nome do domínio provisório neutro (VER-54).
- [ ] Marca do produto novo (nome, logotipo, cor, tipografia, tom de voz), com prazo no início do piloto em staging (M3b). Decisão do dono (DEC-03).
