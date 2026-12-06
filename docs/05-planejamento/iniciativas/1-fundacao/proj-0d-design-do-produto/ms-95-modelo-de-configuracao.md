---
id: MS-95
kind: milestone
title: Modelo de configuração
status: planned
project: PROJ-0d
initiative: INI-1
depends_on:
  - MS-94
blocked_by: []
---

# MS-95 Modelo de configuração

Milestone do projeto [PROJ-0d Design do produto](README.md), iniciativa [Fundação](../README.md). O significado de cada campo está nas [convenções](../../../README.md#convenções).

| Campo | Valor |
|---|---|
| Tipo | Design |
| Features | F-CFG-01 a F-CFG-12, F-COB-03 |
| Requisitos | SYS-CFG-01, SYS-CFG-02, SYS-CFG-04 a SYS-CFG-11 |

## Objetivo

Fechar o modelo de configuração da plataforma: o que a clínica configura, em que escopo, quem edita, como a mudança é validada, versionada, publicada e desfeita, e como cada decisão do sistema registra a versão usada. O resultado é o doc [Configurações](../../../../03-arquitetura/configuracoes.md) aprovado pelo dono, desenhado do zero ([ADR 0020](../../../../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Vem antes do PROJ-1 porque o MS-10 (configuração e catálogo versionado) e o MS-13 (agent runtime) implementam este modelo. Fecha no fim do PROJ-0, depois do modelo de dados (MS-94), que dá os nomes finais das tabelas de configuração ([sequência com 1 dev](../../../roadmap.md#sequência-com-1-dev)).

## Entregas

Milestone de design: a entrega é documentação aprovada, sem código. O modelo foi aceito em ACE-05 (10/11/2026, em [aceites resolvidos](../../../../pendencias/resolvidas/aceites.md)).

- Escopos e precedência: os níveis de configuração (plataforma global, plano, tenant, unidade, profissional, serviço, canal, conversa, usuário), os modos de combinação de cada chave (`override`, `clamp`, `restrict`, `gate`) e a resolução em um `EffectiveConfig`. Detalhe em [Escopos e precedência](../../../../03-arquitetura/configuracoes/escopos-e-precedencia.md).
- Três classes de dado: registro (tabelas tipadas, efeito imediato), configuração versionada (só vale depois de publicada) e controle operacional (vale na hora, auditado). Detalhe em [Três classes de dado](../../../../03-arquitetura/configuracoes/classes-de-dado-e-armazenamento.md#três-classes-de-dado).
- Armazenamento: registro em tabelas tipadas e configuração versionada como documento JSONB imutável por release (opção C, híbrido). Decidido em ACE-05 e VAL-40 (10/11/2026, em [aceites resolvidos](../../../../pendencias/resolvidas/aceites.md) e [validações resolvidas](../../../../pendencias/resolvidas/validacoes.md)), sem ADR próprio. Detalhe em [Armazenamento](../../../../03-arquitetura/configuracoes/classes-de-dado-e-armazenamento.md#armazenamento); nomes finais das tabelas em [Modelo de dados](../../../../03-arquitetura/modelo-de-dados/configuracao-da-clinica.md).
- Rascunho e release publicado: o ciclo rascunho, candidato, sandbox, eval, publicação, canary e rollback, os gates por seção alterada e quem edita e publica cada seção (SYS-CFG-04; F-CFG-10). Só o release publicado tem efeito. Detalhe em [Ciclo de vida](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md).
- `policy_version`: a tupla `(config_release_id, platform_bundle_version)` gravada em cada resposta e ação, e a lista de onde ela é gravada (SYS-CFG-04). Detalhe em [`policy_version` em cada decisão](../../../../03-arquitetura/configuracoes/ciclo-de-vida.md#policy_version-em-cada-decisão).
- Validação: as camadas estrutural, referencial, semântica, limites e lint de conteúdo, os templates obrigatórios por feature ligada, a regra de que segredo fica fora do schema e os eventos auditados. Detalhe em [Validação, segredos e auditoria](../../../../03-arquitetura/configuracoes/validacao-segredos-e-auditoria.md).
- Catálogo de configurações: as chaves de cada seção do release, com tipo, escopo e default, cobrindo as features F-CFG-01 a F-CFG-12 do [catálogo de features](../../../../02-requisitos/catalogo-de-features/configuracao-da-clinica.md#configuração-da-clínica-cfg) e os requisitos SYS-CFG-01, SYS-CFG-02 e SYS-CFG-04 a SYS-CFG-11 do [PRD 3.1](../../../../02-requisitos/system-prd/03-requisitos-funcionais.md#31-identity-tenancy-e-configuração). Índice em [Catálogo de configurações](../../../../03-arquitetura/configuracoes.md#catálogo-de-configurações):
  - [Clínica e agenda](../../../../03-arquitetura/configuracoes/catalogo-clinica-e-agenda.md): dados da clínica, policy pack do conselho, unidades, profissionais, serviços e disponibilidade (F-CFG-01 a F-CFG-04, F-CFG-09; SYS-CFG-01, SYS-CFG-02, SYS-CFG-07, SYS-CFG-08, SYS-CFG-10, SYS-CFG-11).
  - [Agente](../../../../03-arquitetura/configuracoes/catalogo-agente.md): persona, policy, base de respostas aprovadas, com conteúdo com vigência, e handoff (F-CFG-05 a F-CFG-08; SYS-CFG-06, SYS-CFG-09).
  - [Canais, automações, CRM, privacidade e notificações](../../../../03-arquitetura/configuracoes/catalogo-canais-e-automacoes.md): inclui os vínculos de templates por finalidade (F-CFG-12).
  - [Integrações e pagamentos](../../../../03-arquitetura/configuracoes/catalogo-integracoes-e-pagamentos.md): as conexões para as quais o release aponta (F-CFG-11).
  - [Marketing e conteúdo](../../../../03-arquitetura/configuracoes/catalogo-marketing-e-conteudo.md).
- Entitlements: as chaves de entitlement por plano (módulos, assentos, franquias, limites), checadas no backend (F-COB-03, em [Conta e cobrança](../../../../02-requisitos/catalogo-de-features/conta-equipe-e-onboarding.md#conta-e-cobrança-cob)). As chaves são proposta; os valores por plano dependem da DEC-19, em [decisões](../../../../pendencias/decisoes.md). Detalhe em [Entitlements por plano](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano).
- Feature flags: as regras de uso (rollout e desligamento de código novo, `remove_by` obrigatório, só a operação edita). Detalhe em [Feature flags](../../../../03-arquitetura/configuracoes/entitlements-e-feature-flags.md#feature-flags).
- [Exemplo de release publicado](../../../../03-arquitetura/configuracoes/exemplo-de-release.md): documento YAML completo de um release, só com placeholders.

## Pronto quando

Detalha a parte deste milestone no critério de pronto do [roadmap, PROJ-0d](../../../roadmap.md#proj-0d-design-do-produto), que prevalece em divergência.

- [Configurações](../../../../03-arquitetura/configuracoes.md) está aceito pelo dono (ACE-05, 10/11/2026), como pede o critério de pronto (a) do roadmap.
- O aceite vale antes do início do PROJ-1: o gate deste milestone no roadmap é "antes do PROJ-1", e ele bloqueia o MS-10 e o MS-13.
- O doc traz todas as partes listadas em Entregas: escopos e precedência, três classes de dado, rascunho e release publicado, `policy_version`, validação, catálogo de configurações, entitlements e feature flags.
- Os nomes de tabela citados em [Configurações](../../../../03-arquitetura/configuracoes.md) batem com os nomes finais do [Modelo de dados](../../../../03-arquitetura/modelo-de-dados.md) depois da parte 2 do [MS-94](ms-94-modelo-de-dados.md). O que a discovery ([MS-90](ms-90-discovery-com-as-clinicas-atuais.md)) mudar na configuração já está no doc ou tem pendência na seção [Em aberto](../../../../03-arquitetura/configuracoes.md#em-aberto) (decidido em 25/11/2026).
- As issues que sobraram da issue de documentação do Kickoff e vieram para este milestone estão fechadas ([encerramento do Kickoff](../../../linear.md#encerramento-do-kickoff)) (decidido em 25/11/2026).
- O que segue sem definição no modelo tem pendência com ID na seção [Em aberto](../../../../03-arquitetura/configuracoes.md#em-aberto) de Configurações, com status em [pendências](../../../../pendencias/README.md).

## Fora do escopo

- Implementação do modelo (rascunho e publicado, `policy_version`, rollback, kill switch do agente por tenant e por canal, policy packs): [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md), no PROJ-1.
- Uso da configuração pelo agente: [MS-13](../../2-p0-tecnico/proj-1-core-e-agente/ms-13-agent-runtime.md), no PROJ-1. Sandbox (F-IAG-09): [MS-15](../../2-p0-tecnico/proj-1-core-e-agente/ms-15-sandbox.md).
- Tabelas, colunas, estados e enums: [MS-94](ms-94-modelo-de-dados.md). As tabelas de configuração têm os nomes finais em [Modelo de dados](../../../../03-arquitetura/modelo-de-dados.md).
- Telas de edição e publicação da configuração: desenho no [MS-92](ms-92-produto-e-ux.md); construção no [MS-32](../../2-p0-tecnico/proj-3a-console-novo/ms-32-telas-das-features-p0-tecnico.md) (PROJ-3a).
- Mecanismo de credenciais das conexões (F-CFG-11): [MS-08](../proj-0-foundation/ms-08-segredos-e-credenciais-por-tenant.md). Templates no canal WhatsApp (F-CFG-12): [MS-11](../../2-p0-tecnico/proj-1-core-e-agente/ms-11-channel-gateway-whatsapp.md).
- Tabelas de feature flags no banco: [MS-05](../proj-0-foundation/ms-05-tenancy-e-banco.md).
- Controles de ativação que valem na hora, fora da publicação (pausa de automações por tenant e allowlist de teste do agente; F-IAG-14, SYS-CFG-05): [MS-36](../../3-piloto/proj-3b-piloto/ms-36-go-live-da-clinica-piloto.md), no PROJ-3b. Aqui o controle operacional entra só como classe de dado do modelo.
- Leitura de entitlements pelo resolvedor e camada Limites: [MS-10](../../2-p0-tecnico/proj-1-core-e-agente/ms-10-configuracao-e-catalogo-versionado.md) (atribuído na revisão de 24/11/2026). Valores de entitlement por plano, seed dos planos e billing (DEC-19; F-COB-02 a F-COB-06): [MS-42](../../4-p0-lancamento/proj-4a-self-service/ms-42-billing-e-uso.md), no PROJ-4a.
- Unidades como recurso da clínica (SYS-CFG-10, F-AGN-10): [MS-44](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-44-recursos-da-v0-no-p0-lancamento.md), no PROJ-4b, salvo se a VER-55 confirmar mais de uma unidade na clínica piloto.
- Chaves de voz (`agent.voice`; F-CFG-14 e F-CFG-15; proposta, DEC-55 e ACE-28): fecham com o aceite, no [MS-47](../../4-p0-lancamento/proj-4b-recursos-de-lancamento/ms-47-nota-de-voz-e-vozes-prontas.md) (parte P0 lançamento) e no [MS-59](../../5-p1/proj-5d-voz/ms-59-clone-de-voz-e-ligacoes-recebidas-no-whatsapp.md) (parte P1). Várias unidades como produto (F-CFG-13): [MS-66](../../6-p2/proj-6-otimizacao-e-integracoes/ms-66-multiunidade.md), no P2. O gate do PROJ-1 não espera por propostas em aberto (decidido em 25/11/2026).
