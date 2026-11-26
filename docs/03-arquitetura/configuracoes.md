# Configurações

Modelo de configuração da plataforma `autosales`: o que é configurável, em que escopo, quem edita, como valida, versiona, publica e volta atrás, e como cada decisão registra a versão usada. Desenhado do zero ([ADR 0020](../adr/0020-plataforma-do-zero-com-piso-de-features.md)). Não há importação da configuração da v0 ([ADR 0021](../adr/0021-sem-migracao-da-v0.md)): a configuração de cada clínica, inclusive a clínica piloto, é feita do zero no onboarding.

Estado: **aceito** em ACE-05 (10/11/2026). Requisitos: PRD 3.1 (SYS-CFG-01 a 05, SYS-ID-03), 7.2, 7.4, 8.1, 9.2 e 9.4. Features: domínio CFG do [catálogo](../02-requisitos/catalogo-de-features/configuracao-da-clinica.md#configuração-da-clínica-cfg), mais F-AUT-01 a F-AUT-09, F-BAS-02, F-COB-03, F-IAG-09, F-IAG-11 e F-IAG-12.

Documentos vizinhos: entidades e tabelas em [Modelo de dados](modelo-de-dados.md), telas de edição em [UX e interface](ux-e-interface.md), uso pelo agente em [Agent runtime](agent-runtime.md), credenciais em [ADR 0011](../adr/0011-segredos-kms-e-secret-manager.md), papéis em [Segurança e LGPD](seguranca-e-lgpd.md#rbac).

## Princípios

1. O agente, o motor de agenda e as automações só leem configuração **publicada**. Rascunho não tem efeito, salvo no sandbox.
2. Uma publicação é um snapshot imutável com um ID. Esse ID é o `policy_version` do PRD (SYS-CFG-04) e vai para toda decisão.
3. Regra de segurança da plataforma não é configurável pela clínica. A clínica só aperta limites; nunca afrouxa.
4. Segredo nunca entra em configuração. Configuração aponta para uma conexão, que aponta para `credential_ref`.
5. Configuração não guarda dado pessoal. Pessoas entram por referência (`user_id`, `professional_id`, `notification_recipient_id`), nunca por nome, telefone ou e-mail. O nome do profissional vive no registro.
6. Controle operacional (kill switch, pausa, exceção de agenda, plantão, redução de teto de verba) vale na hora e não passa por publicação.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [Escopos e precedência](configuracoes/escopos-e-precedencia.md) | Níveis de configuração, modos de combinação, overrides por escopo e resolução (`EffectiveConfig`, cache) |
| [Classes de dado e armazenamento](configuracoes/classes-de-dado-e-armazenamento.md) | Registro, configuração versionada e controle operacional; agenda manual; decisão de armazenamento e tabelas de `clinic_config` |
| [Ciclo de vida](configuracoes/ciclo-de-vida.md) | Rascunho, candidato, sandbox, eval, publicação, canary e rollback; gates por seção; quem edita; `policy_version` em cada decisão |
| [Validação, segredos e auditoria](configuracoes/validacao-segredos-e-auditoria.md) | Camadas de validação, templates obrigatórios, segredos fora do schema, eventos auditados |
| [Exemplo de release publicado](configuracoes/exemplo-de-release.md) | Documento YAML completo de um release, com placeholders |

O catálogo de chaves está na seção [Catálogo de configurações](#catálogo-de-configurações), abaixo.

## Catálogo de configurações

Legenda de escopo: G global, P plano, T tenant, U unidade (em `locations[]` e `locations[].overrides`), PR profissional (campos do próprio profissional, sem override), S serviço, C canal (em `channels.overrides.<id>`). "Versionada" sim = vive no release. Defaults aceitos em ACE-05 (10/11/2026). Onde aparece "v0", o valor da v0 é só o ponto de partida: vale até ser validado por dado ou eval, com o critério indicado na linha.

Tipos compartilhados:

- `WeeklySchedule`: `{mon..sun: [[start, end], ...]}` em `HH:MM` local, intervalos ordenados e sem sobreposição.
- `Money`: inteiro em centavos (`*_minor`), moeda de `clinic.currency`.
- `Ref<X>`: UUID de uma linha ativa do registro `X`.

| Arquivo | Seções |
|---|---|
| [Clínica e agenda](configuracoes/catalogo-clinica-e-agenda.md) | `clinic`, `locations[]`, `professionals[]`, `services[]` (inclui `consent_terms[]` e `document_templates[]`), `scheduling` |
| [Agente](configuracoes/catalogo-agente.md) | `agent.persona`, `agent.policy`, `agent.voice`, `knowledge`, `handoff` |
| [Canais, automações, CRM, privacidade e notificações](configuracoes/catalogo-canais-e-automacoes.md) | `channels`, `automations`, `crm`, `privacy`, `notifications` |
| [Marketing e conteúdo](configuracoes/catalogo-marketing-e-conteudo.md) | `marketing`, `content` (P3) |
| [Integrações e pagamentos](configuracoes/catalogo-integracoes-e-pagamentos.md) | Conexões apontadas pelo release, `payments` (P1) |
| [Entitlements e feature flags](configuracoes/entitlements-e-feature-flags.md) | Chaves de entitlement por plano; regras de feature flags |

## Em aberto

Status consolidado em [Pendências](../pendencias/README.md).

| Tema | Dependência |
|---|---|
| Bases aceitas em `privacy.outbound_start_bases` (JUR-10) | Revisão jurídica |
| Tetos globais de retenção (JUR-12) | [ADR 0019](../adr/0019-retencao-e-dados-sensiveis.md) |
| Default de `inbound_debounce_s` para tenant novo (VAL-17) | Eval |
| Valores de entitlement por plano (DEC-19) | Decisão comercial (F-COB-02) |
| Definição de conversa não faturada para o excedente (DEC-36) | Antes do PROJ-4 |
| Aval jurídico do piso `when_asked`, já decidido pelo Dono (DEC-15; JUR-35), e revisão dos três policy packs (JUR-07) | Jurídico, antes do piloto (MS-38) |
| Parecer sobre Meta CAPI (JUR-11) | Jurídico, antes do PROJ-4 |
| Base legal dos documentos do paciente (JUR-25) e template com cabeçalho de documento (VER-59) | Antes do PROJ-4 |
| Regras do prontuário para o modo `generated` (JUR-24) | Antes do P1 |
| Defaults marcados "v0" (reengajamento, inatividade, `slots_per_offer`, `confirmation_lead_h`) (VER-44) | Dado de uso e eval |
| Fase, planos e declaração de IA da voz (DEC-55, DEC-58, DEC-57) | Dono |
| Chaves `agent.voice` e entitlements de voz (ACE-28) | Aceite do dono |
| Seção `content`, `marketing.strategist` e entitlements de conteúdo (P3; ACE-29, DEC-65, DEC-66) | Dono |
| Chaves `content.video`, `content.brand.watermark` e `limit.content_video_max_seconds` da edição de vídeo (P3; ACE-32) | Dono |

## Documentos afetados

Este modelo substitui as tabelas `agent_personas`, `agent_policies`, `faq_entries`, `config_versions`, `availability_policies`, `service_professionals`, `automation_rules` e `budget_policies`. Ajustados nesta rodada para apontar para `config_releases` e `EffectiveConfig`:

| Documento | O que mudou |
|---|---|
| [Backend e módulos](backend-e-modulos.md) | Tabelas de `clinic_config`, `policy`, `crm`, `messaging_automation`, `billing`, `integrations`; dependências de `clinic_config` e `policy` |
| [Dados e tenancy](dados-e-tenancy.md) | Convenção de tempo e `version`, tabelas de configuração, escrita de `plans`, policy packs no bundle |
| [Agent runtime](agent-runtime.md) | Camadas do prompt, `inbound_debounce_s`, ciclo de vida |
| [Glossário](../00-visao/glossario.md) | Linhas de Meu Agente, horário do agente, especialista, procedimento, tráfego |
| [ADR 0018](../adr/0018-substituicao-do-n8n.md) | Nota de nomes superados pelo ADR 0020 |
| [UX e interface](ux-e-interface.md) | Onde se publica cada seção; `crm.intake_funnel_id` |
| [Ambientes e deploy](../04-infra/ambientes-e-deploy.md) | Kill switch fora da tabela de flags |
