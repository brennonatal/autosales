# Design system

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

Novo. Nenhum token, cor, fonte ou componente da v0 é portado. A paleta e as fontes da v0 (glow-hub-docs `docs/05-ux/paleta.md`) são uma opção a avaliar na definição da marca, não o padrão.

## Identidade visual

A marca do produto novo está em aberto (DEC-03). Glow Hub, marca da v0, não é reusado ([ADR 0005](../../adr/0005-codinome-neutro.md)). A marca definitiva tem prazo no início do piloto em staging (PROJ-3b). O console é construído com um tema neutro provisório e a marca entra por um arquivo de tema, sem mexer em componente. A decisão de marca precisa entregar:

| Item | Requisito |
|---|---|
| Nome e logotipo | SVG, versão monocromática, versão reduzida para ícone de 32px |
| Cor primária | Escala de 50 a 950 em que o tom de ação passe AA sobre o fundo claro (4.5:1 para texto do botão) |
| Tipografia | Família para a interface (ver abaixo) e, se quiser, uma de display só para site e materiais |
| Tom de voz | Base para os textos de interface e para os pontos de partida da persona |

## Fundações

Três camadas de token, em CSS custom properties expostas ao Tailwind v4 por `@theme`:

| Camada | Exemplo | Quem usa |
|---|---|---|
| Primitivo | `--brand-600`, `--gray-100`, `--amber-700` | Só o arquivo de tema |
| Semântico | `--color-surface`, `--color-text-muted`, `--color-action`, `--color-tone-warning-fg` | Componentes |
| Componente | `--sidebar-width`, `--composer-max-height` | Só quando um componente precisa de valor próprio |

Tokens semânticos mínimos:

| Grupo | Tokens |
|---|---|
| Superfície | `bg`, `surface`, `surface-raised`, `surface-sunken`, `overlay` |
| Texto | `text`, `text-muted`, `text-inverse`, `text-link` |
| Borda e foco | `border`, `border-strong`, `focus-ring` |
| Ação | `action`, `action-hover`, `action-text`, `action-secondary`, `action-danger` |
| Tons de estado | `tone-{neutral,info,success,warning,danger,ai}-{bg,fg,border}` |
| Dados | `chart-1` a `chart-6`, `chart-grid` |

O tom `ai` marca conteúdo e estado da IA (U4) e é distinto de `info`.

**Cor e contraste (AA).** Texto normal ≥ 4.5:1, texto grande ≥ 3:1, borda de campo, ícone informativo e anel de foco ≥ 3:1 contra o vizinho. Cada par `tone-*-fg`/`tone-*-bg` e cada texto sobre cada superfície é verificado por um script no CI que lê o arquivo de tema e falha abaixo do limite. Hex fora do arquivo de tema é barrado por lint. Antes do código, a especificação do MS-93 registra nesta página os valores primitivos do tema neutro e uma tabela de pares de cor (cada `tone-*-fg`/`tone-*-bg`, cada texto sobre cada superfície, borda, ícone e anel de foco contra o vizinho), com a razão de contraste calculada. Essa conta é a verificação AA da especificação; o script do MS-30 passa a fazê-la sobre o arquivo de tema (decidido em 25/11/2026).

**Tipografia.** Uma família sans para a interface, com números tabulares e boa cobertura de acentos, auto-hospedada por `next/font` (candidatas a decidir com a marca). Corpo com peso mínimo 400. Base 16px; campos de formulário em 16px no celular para evitar zoom no iOS.

| Token | Tamanho / altura de linha | Uso |
|---|---|---|
| `text-xs` | 12 / 16 | Selos, metadados. Nunca texto corrido |
| `text-sm` | 14 / 20 | Tabelas, listas densas |
| `text-base` | 16 / 24 | Corpo, campos |
| `text-lg` | 18 / 28 | Títulos de seção |
| `text-xl` | 20 / 28 | Título de tela no celular |
| `text-2xl` | 24 / 32 | Título de tela |
| `text-3xl` | 30 / 36 | Números de destaque |

**Espaçamento e forma.** Escala de 4px (4, 8, 12, 16, 24, 32, 48, 64). Margem lateral de 16px no celular. Raio: `sm` 4px, `md` 8px, `lg` 12px, `full`. Três níveis de elevação (raised, overlay, modal).

**Movimento.** Transições CSS de 150 a 250ms. `prefers-reduced-motion` desliga deslocamentos. Sem biblioteca de animação até um caso exigir.

**Dark mode (opcional).** Os tokens semânticos têm variante escura desde o início (`[data-theme="dark"]`), para não acoplar componente a cor clara. Decidido em DEC-39 (10/11/2026): lançar só o tema claro; o escuro entra depois da marca definida e os pares passarem no mesmo script de contraste. No plano, fica no PROJ-6 (P2), sob demanda e sem milestone próprio ([roadmap](../../05-planejamento/roadmap.md#proj-6-otimização-e-integrações)).

**Ícones.** lucide. Ícone sozinho só com `aria-label` e tooltip.

## Base técnica

| Item | Escolha | Observação |
|---|---|---|
| Estilo | Tailwind v4 com tokens em CSS | Configuração no CSS, sem `tailwind.config` |
| Primitivas | Radix, via shadcn/ui gerado no repositório | Código nosso, gerado do zero pelo CLI e ajustado aos tokens. Nenhum componente vem da v0 |
| Toast | sonner (padrão do shadcn) | |
| Busca global | `cmdk` (componente Command do shadcn) | |
| Gráficos | recharts, com tabela alternativa | |
| Datas | `Intl` e date-fns | Seletor de data nativo onde servir |

Componentes de domínio, compostos sobre a base:

| Componente | Uso |
|---|---|
| `StatusBadge` | Todo estado do [vocabulário](vocabulario-de-estados.md): texto, ícone e tom |
| `FreshnessStamp` | "Atualizado às HH:MM" e marca de defasado (U5) |
| `WindowTimer` | Tempo restante da janela de 24h no composer |
| `HandoffCard` | Motivo, resumo, espera, ações Assumir e Devolver |
| `SlotPicker` | Horários verificados, com hora da disponibilidade |
| `AppointmentCard` | Estado da reserva, confirmação de presença, horário antigo em remarcação |
| `DraftBar` | Barra de rascunho não publicado (U9) |
| `PlanGate` | Estados fora do plano e conta inativa |
| `StepUpDialog` | Reautenticação com segundo fator |
| `EmptyState`, `ErrorState` | Padrões de estado |
| `AiMark` | Marca de conteúdo gerado ou enviado pela IA |

Cada componente base e de domínio ganha nesta página uma ficha, escrita no MS-93, com os estados de interação (hover, foco, ativo, desabilitado, carregando), o foco visível, o alvo de toque e o rótulo acessível, conforme [Acessibilidade](acessibilidade-e-i18n.md#acessibilidade) (decidido em 25/11/2026).

Documentação viva dos componentes: proposta de Storybook ou página interna `/_ui` só em ambiente local e staging; escolher no MS-30.
