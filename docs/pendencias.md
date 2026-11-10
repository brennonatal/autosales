# Pendências

Registro único do que está em aberto e bloqueia construir ou lançar. Os outros docs explicam o contexto e apontam para cá.

Regra: item novo entra aqui com ID novo; ao decidir, registrar no doc de origem e mover a linha para Resolvidos. IDs são estáveis: nunca renumerar nem reutilizar.

Estado: 10/11/2026. Sem migração da v0 ([ADR 0021](adr/0021-sem-migracao-da-v0.md)): itens de ETL, cutover e legado saíram; itens com proposta reversível viraram default.

Donos: **Dono** (dono do produto), **Jurídico**, **Clínicas**, **Operação**, **Eng** (engenharia).

## Resumo: o que bloqueia o quê

| Milestone | IDs abertos |
|---|---|
| M0d design do produto | nenhum |
| M0 fundação | DEC-04, DEC-46, VER-01 |
| M1 core e agente | VER-17 (submissão), VER-19 |
| M2 e M3 | nenhum |
| M4a piloto | JUR-01, JUR-13, JUR-14, VER-17 (concluída) |
| M4b lançamento público | DEC-03, DEC-19, JUR-18, VER-45 |
| M5 e depois | nenhum aberto (adiados em Resolvidos) |

## Abertas

| ID | Item | Default ou plano B | Bloqueia | Dono | Onde |
|---|---|---|---|---|---|
| DEC-03 | Marca: nome, logotipo, cor, tipografia, tom | Tema neutro trocável por arquivo de tema | M4b (ideal antes do M4a) | Dono | [visão](00-visao/visao-da-plataforma.md#marca-e-codinome), [UX](03-arquitetura/ux-e-interface.md#identidade-visual) |
| DEC-04 | Domínio para `app.`/`hooks.`, e-mails, OAuth Google e apps Meta | Domínio provisório neutro, congelado até depois do M4b (R-24) | M0 (bootstrap) | Dono | [topologia](04-infra/gcp-topologia.md#load-balancer-e-cloud-armor), [riscos](06-planejamento/riscos.md#registro) |
| DEC-19 | Nomes, preços e entitlements dos planos | — | M4b (checkout) | Dono | [config](03-arquitetura/configuracoes.md#entitlements-por-plano), [modelo](03-arquitetura/modelo-de-dados.md#identity-billing-e-plataforma) |
| DEC-46 | Empresa (CNPJ) titular das contas GCP, GitHub, Meta Business, app OAuth Google e Stripe | — | M0 (bootstrap) | Dono | [roadmap](06-planejamento/roadmap.md#m0-foundation) |
| JUR-01 | Parecer de bases legais por finalidade | Defaults de JUR-09, JUR-10, JUR-12 valem até lá | M4a | Jurídico | [segurança](03-arquitetura/seguranca-e-lgpd.md#lgpd-prd-102), [ADR 0019](adr/0019-retencao-e-dados-sensiveis.md#pontos-a-validar) |
| JUR-13 | Transferência internacional e DPA do provider de LLM | OpenAI atrás da interface (DEC-29) | M4a | Jurídico | [ADR 0012](adr/0012-provider-de-llm.md#pontos-a-validar), [ADR 0002](adr/0002-regiao-e-residencia-de-dados.md#pontos-a-validar) |
| JUR-14 | Contrato e DPA com as clínicas piloto: uso anonimizado em eval, cortesia, revisão do texto do agente (JUR-07) | — | M4a | Jurídico + Dono | [segurança](03-arquitetura/seguranca-e-lgpd.md#lgpd-prd-102) |
| JUR-18 | Termos de uso, política de privacidade revista, DPA padrão e revisão do registro de operações (JUR-15) | Política inicial do M1 escrita pelo PO a partir de modelo | M4b | Jurídico | [roadmap](06-planejamento/roadmap.md#m4b-lançamento-público-self-service) |
| VER-01 | Contas GCP com billing e admin do GitHub | — | M0 | Dono | [roadmap](06-planejamento/roadmap.md#m0-foundation) |
| VER-17 | Verificação do app OAuth Google: submeter no M1, concluir antes do M4a; app In production, nunca Testing | App In production não verificado em staging | M1 (submissão), M4a (concluída) | Operação + Eng | [ADR 0014](adr/0014-calendar-provider-google.md#pontos-a-validar), [riscos](06-planejamento/riscos.md#registro) (R-20) |
| VER-19 | Conta Meta Business e app Meta de desenvolvimento com número de teste | — | M1 | Eng | [ambientes](04-infra/ambientes-e-deploy.md#contas-de-teste-dos-providers) |
| VER-45 | Conta Stripe do produto | — | M4b | Dono | [roadmap](06-planejamento/roadmap.md#m4b-lançamento-público-self-service) |

## Resolvidos em 10/11/2026

Defaults são revisáveis: para mudar, abrir item novo ou ADR.

### Removidos: sem migração (ADR 0021)

DEC-20, DEC-21, DEC-22, DEC-24, DEC-25, DEC-26, ACE-20, ACE-21, ACE-22, ACE-23, JUR-04, JUR-05, VER-09, VER-21, VER-23 a VER-34, VER-37, VER-39, VAL-09, VAL-23, VAL-25, VAL-26, VAL-27, VAL-29, VAL-30, VAL-31.

JUR-05: a regra de produto fica (CPF/RG fora do modelo, [ADR 0019](adr/0019-retencao-e-dados-sensiveis.md)). DEC-24: programa de indicação vai para o P1.

### Removidos: operação da v0 fora do plano

DEC-30, VER-15, VER-16, VER-48, VER-53.

### Sem objeto

DEC-11, DEC-12 (sem checagem de piso), VER-04, VER-06, VER-07, VER-08, VER-10, VER-11 (viram escopo do EP-90 ou critério do M0d), VER-12, VER-14, VER-22, VER-35, VER-38, VER-40 e VER-41 (viram itens do checklist do EP-45), VER-49.

### Adiados para depois do lançamento

DEC-34 (importar do site, P1), DEC-36, DEC-41, DEC-42, DEC-43, DEC-44, DEC-45, JUR-11 e JUR-19 (M5), JUR-17 (fluxo do titular no console, P1; até lá JUR-20), VER-36 (indicações, P1), VER-47 (M5), VAL-16, VAL-36 (M5).

### Decididos: default adotado, revisável

| ID | Default |
|---|---|
| DEC-01 | 1 dev; com 2, M3 em paralelo a M1/M2 |
| DEC-02 | PO com apoio de design; fallback dev (R-25) |
| DEC-05 | Prod sem HA até o M4a; HA no piloto |
| DEC-06 | Estado canônico fixo (etapas obrigatórias `new`, `engaged`, `booked`, `attended`, `lost`) + etapas configuráveis; 1 oportunidade aberta por contato; `won` só após comparecimento |
| DEC-07 | Sem trial; Simulador em onboarding; `active` com WhatsApp + pagamento ou cortesia; piloto em cortesia até o M4b |
| DEC-08 | `staff`/`read_only` + vínculo a profissional |
| DEC-09 | Uma clínica por usuário |
| DEC-10 | Coleta mínima; extras por tenant com base legal; sem CPF/RG |
| DEC-13 | CAPI fora do P0; M5 opt-in após JUR-11 |
| DEC-14 | Packs CFO (A) e CFBM (B) no P0; clínica aprova o material |
| DEC-15 | `when_asked` em modo restrict |
| DEC-16 | Tolerância zero desde o M1; metas com baseline do piloto |
| DEC-17 | Lembrete no P0 lançamento (M4b), desligado por padrão, 24 h antes |
| DEC-18 | Bloqueios por `availability_exceptions`; evento opaco, inclusive dia inteiro, ocupa |
| DEC-23 | Simulador financeiro descontinuado; pesquisa no P1, desligada |
| DEC-27 | Menor volume primeiro; a outra após 2 semanas sem incidente alto |
| DEC-28 | RPO 5 min, RTO 1 h |
| DEC-29 | OpenAI atrás da interface, sujeito a JUR-13 |
| DEC-31 | Tech Provider para novas; conexão assistida até aprovar |
| DEC-32 | Conta inativa vê só billing, conta e sair |
| DEC-33 | Aviso em 80/100% da quota, sem bloquear o agente |
| DEC-35 | Backups só em `southamerica-east1` |
| DEC-37 | Termo de consentimento fora |
| DEC-38 | Prontuário e anamnese fora |
| DEC-39 | Só tema claro no lançamento |
| DEC-40 | Busca por texto fora do P0 |
| ACE-01 | PRD vivo; E1, E2, E4, E7, E30 a E33 aplicadas; E34 e E40 removidas |
| ACE-02 | ADRs em Proposta valem como default |
| ACE-03 | Modelo de dados é a fonte do schema, sem ETL |
| ACE-04 | Estados propostos, sem exceção de import |
| ACE-05 | Modelo de configurações, sem import |
| ACE-06 | IA, navegação e rótulos de UX; aprovação por área é critério de saída |
| ACE-07 | Detalhes de UX propostos |
| ACE-08 | Catálogo é a fonte de escopo |
| ACE-09 | Fases do roadmap novo |
| ACE-10 | Admin escopado; papéis `platform_admin` e `platform_support_scoped`; `platform_billing` depois |
| ACE-11 | Edições de canal, inbox e agente; copilot no P1 |
| ACE-12 | Edições de agenda, CRM e relatórios |
| ACE-13 | CFO/CFBM; CAPI no M5 |
| ACE-14 | Cabeçalho do PRD com codinome; nome em DEC-03 |
| ACE-15 | Alertas e runbooks sem cutover |
| ACE-16 | Comportamentos de envio e agente |
| ACE-17 | Step-up 5 min, cookie 5 dias/8 h, cache 60 s |
| ACE-18 | `/api/v1`, grafo de módulos, URL de mídia 1 h |
| ACE-19 | 0013 parte 1 = conexão assistida; 0014 proposto; 0017 substituído |
| ACE-24 | Orçamentos US$ 100/500 com alertas |
| JUR-02 | `_Required` em `global` aceito |
| JUR-03 | CDPA aceito no bootstrap do M0 |
| JUR-06 | Eval com dataset sintético; piloto só com cláusula |
| JUR-07 | Packs valem; texto do agente revisado com JUR-14 antes do M4a; publicidade antes do M5 |
| JUR-08 | Uso descrito como atendimento da própria clínica |
| JUR-09 | Após opt-out, só transacional de agendamento |
| JUR-10 | Envio ativo exige registro de base legal de lista curta |
| JUR-12 | Prazos propostos; expurgo em `report_only` até JUR-01 |
| JUR-15 | Eng rascunha no EP-43; revisão com JUR-18 |
| JUR-16 | Playbook do Eng no EP-38; revisão com JUR-14 |
| JUR-20 | E-mail de privacidade, 15 dias, operação |
| JUR-21 | Destinatário não usuário só com base legal registrada |
| JUR-22 | (novo) Encarregado = dono do produto; canal = e-mail de privacidade |
| VER-02 | Sem Organization: local explícito + check no CI |
| VER-03 | Sufixo curto se ocupado |
| VER-05 | PO agenda; se uma clínica não puder, segue com a outra |
| VER-13 | Sem encaixe; EXCLUDE ativo |
| VER-18 | Pedido no M1; sem aprovação, conexão assistida |
| VER-20 | Reset do App Secret do app Meta da clínica na conexão do piloto |
| VER-42 | Títulos neutros; permissões na conexão |
| VER-43 | Conferir moeda da WABA no onboarding; WABA nova se precisar (R-27) |
| VER-44 | Defaults do catálogo; rever com o piloto |
| VER-46 | A clínica paga a Meta |
| VER-50 | Recalcular custo no fim do M1 |
| VER-51 | Candidatar no bootstrap |
| VER-52 | Registrar no ADR 0009 |
| VAL-01 | Topologia proposta, NAT só se exigido |
| VAL-02 | Custos fechados no fim do M0 |
| VAL-03 | Sink `_Default` redirecionado |
| VAL-04 | Papéis validados em staging, sem papéis de ETL |
| VAL-05 | Cookie + SSE no LB validados no M0 |
| VAL-06 | Smoke por Cloud Run Job |
| VAL-07 | Menor tier, LISTEN fora do pooler |
| VAL-08 | `firebaseauth.admin`, TOTP |
| VAL-10 | Eng escolhe no primeiro commit |
| VAL-11 | next-intl, admin em `/admin` |
| VAL-12 | Flags em tabela, canary manual |
| VAL-13 | cryptography + KMS, DEK em cache |
| VAL-14 | OpenAI atrás da interface |
| VAL-15 | Gate: zero falsa reserva, vazamento e ação não autorizada |
| VAL-17 | Debounce 10 s, teto 30 a 45 s, 3 horários |
| VAL-18 | Detector de loop; quebra como opção de persona |
| VAL-19 | TTL 60 s com recheck |
| VAL-20 | `calendar.events` + `freebusy` |
| VAL-21 | `freeBusy` + `availability_exceptions` |
| VAL-22 | `dedup_key` `{kind}:{subject_id}:{due_at}` |
| VAL-24 | Sem partição no início |
| VAL-28 | Assinatura de webhook via Graph API |
| VAL-32 | Restore testado é critério do M3 |
| VAL-33 | `own_app` por `channel_account_id`, `tech_provider` por `phone_number_id` |
| VAL-34 | Resend + templates do Identity Platform |
| VAL-35 | Conferir API no início de cada épico |
| VAL-37 | `scheduled_jobs` cobrem > 30 dias |
| VAL-38 | min-instances 0 em staging, 1 em api/webhooks prod |
| VAL-39 | Recalibrar por milestone |
| VAL-40 | Armazenamento híbrido |
