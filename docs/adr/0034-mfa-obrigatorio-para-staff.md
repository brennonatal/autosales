# 0034. MFA obrigatório para staff

- **Status:** Aceita (25/11/2026, DEC-72 e DEC-78, decididas por delegação do dono)
- **Data:** 25/11/2026
- **Relacionadas:** [0009](0009-identity-platform.md) (revista em parte), PRD seção 10.1

## Contexto

O [ADR 0009](0009-identity-platform.md) deixou o MFA obrigatório para `owner` e para os papéis de plataforma e opcional para `staff`. O `staff` lê conversa e contato com dado de saúde, e uma senha vazada dá esse acesso sem segundo fator (DEC-72, aberta na revisão de infraestrutura de 12/11/2026).

A segurança dizia que o MFA de `staff` e `read_only` era "configurável pelo owner", mas nenhum doc definia onde a exigência ficava guardada, que regra a `api` aplicava nem que ação a tela Equipe tinha (DEC-78, aberta na revisão dos milestones de 24/11/2026). O ADR 0009 nunca disse "configurável pelo owner".

TOTP não tem custo por uso no Identity Platform, segundo o levantamento em [custos](../04-infra/custos.md) (confirmação na VAL-08), e a imposição por papel já existe na `api` para o `owner` ([segurança, MFA](../03-arquitetura/seguranca-e-lgpd.md#mfa)).

## Decisão

1. MFA TOTP obrigatório para `owner`, `staff` e todos os papéis de plataforma. A `api` exige o claim de segundo fator (`firebase.sign_in_second_factor`) na criação da sessão do `staff`, como já faz para o `owner`. Vale desde o MS-04 e em todos os ambientes; o staff de teste do seed cadastra o TOTP no primeiro login.
2. `read_only` continua opcional, por cadastro voluntário de cada pessoa em Meu perfil. Não há controle do owner, chave de configuração nem coluna para isso.
3. Step-up continua só nas operações sensíveis da tabela de MFA da [segurança](../03-arquitetura/seguranca-e-lgpd.md#mfa).
4. A equipe da clínica piloto cadastra o segundo fator antes do go-live (MS-36).

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Manter opcional para `staff`, contando com reCAPTCHA e a proteção do IdP (DEC-72, opção A) | Não protege conta com senha vazada que lê dado de saúde |
| O owner exigir MFA da própria equipe (DEC-78, opção B) | Pede estado guardado, regra na `api` e ação na tela Equipe. Com o `staff` obrigatório, a escolha só sobraria para o `read_only` |

## Consequências

**Positivas**
- Menos risco de conta comprometida com acesso a dado de saúde.
- Uma regra só, por papel, sem configuração por clínica.

**Negativas**
- Mais atrito no primeiro acesso da equipe.
- Pedidos de reset de MFA mais frequentes. O `owner` reseta o de `staff` e `read_only` da própria clínica com step-up, e a operação reseta a pedido do `owner`, pelo procedimento de [segurança, MFA](../03-arquitetura/seguranca-e-lgpd.md#mfa), com runbook no MS-38 (decidido em 25/11/2026).
- Toda a equipe precisa de um app autenticador.

## Pontos a validar

- Suporte e preço de TOTP no Identity Platform: VAL-08 (respondida no MS-04).
