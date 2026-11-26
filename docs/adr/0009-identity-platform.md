# 0009. Identity Platform como provedor de identidade

- **Status:** Aceita (10/11/2026, ACE-02; revista em parte por [0034](0034-mfa-obrigatorio-para-staff.md))
- **Data:** 08/11/2026
- **Relacionadas:** [0002](0002-regiao-e-residencia-de-dados.md), [0004](0004-frontend-nextjs.md), [0007](0007-cloud-sql-postgres-e-rls.md), PRD seção 10.1, ADR-003

## Contexto

Auth atual (glow-hub-frontend, `src/contexts/AuthContext.tsx`, `src/routes/login.tsx`, `cadastro.tsx`; glow-hub-docs, `banco-de-dados.md`, `onboarding-clinica.md`):

- Supabase Auth com e-mail e senha (`signInWithPassword`, `signUp`, `resetPasswordForEmail`). Sem MFA.
- O cadastro dispara o trigger `handle_new_user`, que cria clínica, perfil e `agent_configs`. Para membros da equipe, alguém vincula `profiles.clinic_id` à mão e apaga a clínica vazia criada pelo trigger.
- Papel do usuário em `profiles`; admins da plataforma em `admin_users` (`is_admin()`).
- Pendência de segurança: contas criadas manualmente com senha inicial nunca trocada (`SECURITY.md`).

O PRD pede OIDC gerenciado, sessões curtas, MFA para owner em operações sensíveis e RBAC `owner`, `staff`, `read_only`, `platform_support_scoped` (10.1).

## Decisão

- **Identity Platform** (GCP) como provedor de identidade: e-mail e senha, recuperação de senha, MFA.
- MFA obrigatório para `owner`, `staff` e papéis de plataforma, e opcional para `read_only` (revisto pela [0034](0034-mfa-obrigatorio-para-staff.md), 25/11/2026). Preferir TOTP a SMS (custo e risco de SIM swap). O Identity Platform habilita MFA por projeto ou tenant, não por papel, e o papel fica no Postgres. Por isso a `api` impõe a regra: no login de owner, staff ou papel de plataforma e em operações sensíveis, exige `firebase.sign_in_second_factor` no ID token ou no session cookie; sem ele, redireciona ao enrollment. O enrollment exige e-mail verificado.
- **Autorização no Postgres**, não em claims: `users` (com `idp_uid`) e `memberships (tenant_id, user_id, role, status)`. A `api` valida o ID token, resolve o usuário e carrega as memberships a cada request (com cache curto). No P0, uma clínica por usuário: o tenant vem da sessão (DEC-09, 10/11/2026) e é conferido contra as memberships.
- Cadastro e convite por endpoints da `api`: criar clínica, convidar membro, aceitar convite. Sem trigger no banco de auth.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Auth0, Clerk, WorkOS | Mais um fornecedor fora do GCP, dados de usuário em outra jurisdição, custo por usuário ativo |
| Keycloak ou Zitadel self-hosted | Operar e atualizar um IdP crítico sem time de plataforma |
| Auth própria (FastAPI + tabelas) | O PRD descarta auth custom sem necessidade |
| Manter Supabase Auth | Contraria [0001](0001-migracao-total-para-gcp.md) |
| RBAC em custom claims do token | Revogação só na expiração do token e limite de tamanho de claims. Memberships no banco valem na hora |

## Consequências

**Positivas**
- MFA disponível sem código próprio.
- Uma fonte de verdade para permissões (Postgres), auditável e coberta por testes de IDOR.

**Negativas**
- Identity Platform é serviço global: e-mail e hash de senha ficam sob o controle do Google fora da região ([0002](0002-regiao-e-residencia-de-dados.md)).
- Leitura de memberships a cada request. Mitigado por cache curto por instância.
- E-mails de autenticação (reset, verificação) com template do Identity Platform ou envio próprio via Resend.

## Pontos a validar

Status consolidado em [Pendências](../pendencias/README.md).

- [ ] Suporte e preço de TOTP e SMS para MFA no Identity Platform.
- [ ] Localização de armazenamento dos dados de usuário no Identity Platform.
- [ ] Sessão no Next.js: cookie de sessão HttpOnly emitido pela `api`, aceito em ACE-17 (10/11/2026) ([0004](0004-frontend-nextjs.md), [frontend](../03-arquitetura/frontend.md#auth-com-identity-platform)). Validar em staging.
- [ ] Domínio e remetente dos e-mails de autenticação (domínio provisório neutro, DEC-04; nome em VER-54).

## Complemento de 12/11/2026

Revisão de infraestrutura, proposta (ACE-43). Detalha a decisão sem mudá-la. O login por senha vai do navegador direto ao Identity Platform e não passa pelo Load Balancer, então o rate limit do Cloud Armor não protege contra tentativa de senha em massa. A proteção fica no próprio Identity Platform: reCAPTCHA Enterprise no login (pelo Identity Platform) e no cadastro e aceite de convite (validado pela `api`, porque o Admin SDK não passa pelo reCAPTCHA do Identity Platform), proteção contra enumeração de e-mail, chave de API restrita por referrer e `signUp` pelo cliente desligado, já que cadastro e convite passam pela `api` ([gcp-topologia](../04-infra/gcp-topologia.md#identity-platform)). O MFA de `staff` passou a obrigatório na [0034](0034-mfa-obrigatorio-para-staff.md) (DEC-72, 25/11/2026).
