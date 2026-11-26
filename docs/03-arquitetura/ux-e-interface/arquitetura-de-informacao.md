# Arquitetura de informação

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

Organizada pelo trabalho, em três camadas: operar o dia, acompanhar resultados, configurar. A v0 tinha 14 itens em 5 grupos; aqui são 5 itens de operação e 4 de gestão, sem grupos nomeados.

```mermaid
flowchart TB
  subgraph Público
    LOGIN[Entrar / Criar conta / Convite]
  end
  subgraph Ativação
    SETUP[Ativação: checklist até o go-live]
  end
  subgraph Console da clínica
    direction TB
    subgraph Operar
      TODAY[Hoje]
      INBOX[Conversas]
      CAL[Agenda]
      PIPE[Funil]
      CONT[Contatos]
    end
    subgraph Gerir
      INS[Resultados]
      MKT[Marketing P1<br/>Conteúdo P3, proposta]
      AGT[Agente]
      SET[Configurações]
    end
  end
  subgraph Plataforma
    ADM[Admin da plataforma]
  end
  WID[Widget no site da clínica P2]
  LOGIN --> SETUP --> TODAY
  LOGIN --> TODAY
  LOGIN --> ADM
```

## Navegação

| Contexto | Desktop (≥1024px) | Tablet (768 a 1023px) | Celular (<768px) |
|---|---|---|---|
| Navegação principal | Barra lateral com ícone e rótulo, recolhível. Operar no alto; Resultados, Marketing, Agente e Configurações abaixo de um divisor | Barra lateral recolhida, só ícones, rótulo em tooltip; expande sobre o conteúdo | Barra inferior: Hoje, Conversas, Agenda, Contatos, Menu. Menu abre folha com Funil e as áreas de gestão |
| Lista e detalhe | Lista e detalhe lado a lado; painel do contato como terceira coluna | Lista e detalhe em duas colunas; painel do contato abre em gaveta | Lista e detalhe em telas separadas |
| Barra superior | Clínica ativa (no P0, uma clínica por usuário, DEC-09; seletor só quando houver mais de uma), busca global, estado do agente, estado da conexão em tempo real, notificações, menu do usuário | Igual ao desktop, busca como ícone | Título da tela, busca, estado do agente |
| Contadores | Hoje: itens da fila. Conversas: não lidas e "precisa de humano" | Iguais, nos ícones | Iguais, na barra inferior |
| Busca global | `Ctrl/⌘ K`: contato por nome ou telefone, conversa, agendamento, tela de configuração. Sem rota própria na `api`: o `web` consulta em paralelo as buscas das listagens (conversas pelo nome ou telefone do contato, como na lista de `/inbox`; contatos pelo nome ou telefone, como em `/contacts`; próximos agendamentos dos contatos achados) e busca as telas de configuração localmente; cada consulta aplica o tenant da sessão e o RBAC da sua rota, e não há busca por texto de mensagem (DEC-40) (decidido em 25/11/2026) | Igual | Ícone de busca abre a mesma busca em tela cheia |
| Item fora do plano | Aparece com cadeado. Dono vê o que libera e como assinar; demais papéis veem "Disponível em outro plano, fale com o dono" | Igual | Igual |
| Item sem permissão | Não aparece no menu. Acesso direto por URL mostra o estado "Sem permissão" | Igual | Igual |

Cadeado por entitlement (chaves em [Configurações, entitlements por plano](../configuracoes/entitlements-e-feature-flags.md#entitlements-por-plano), checadas no backend, F-COB-03). Que plano libera cada chave está em aberto (F-COB-02).

| Entitlement | Onde aparece o cadeado |
|---|---|
| `module.marketing` | Área Marketing inteira; envio de conversões em Conexões |
| `module.relationship` | Automações de aniversário, pesquisa de satisfação e reativação automática (F-AUT-08; a ação manual pela lista de reativação existe sem a automação); aba Satisfação de Resultados; segmento "Aniversariantes" |
| `module.advanced_analytics` | Abas Equipe e Origem de Resultados |
| `module.voice`, `module.voice_clone`, `module.voice_calls` (proposta) | Voz do agente: modo de resposta por voz, Clone de voz e bloco de ligações; ligações por número em Conexões |
| `module.content`, `module.content_avatar` (P3, proposta) | Conteúdo, Biblioteca, Plano da IA e Avatar em Marketing; Instagram e Página em Conexões |
| `seats.max`, `locations.max`, `professionals.max`, `channel_accounts.max` | Botão de criar ou convidar, com "Limite do plano: N". A tela continua acessível |

Estado do agente na barra superior: "Agente ativo", "Agente pausado" (kill switch ou canal), "Agente sem WhatsApp", "Agenda desconectada: agente não agenda", "Voz indisponível" (kill switch `voice` ou provider fora) e "Ligações pausadas" (kill switch `calls`) (proposta). Clicar leva à causa.

## Visibilidade por papel

Referência para o menu. Quem aplica é a `api` ([RBAC](../seguranca-e-lgpd.md#rbac)).

| Área | `owner` | `staff` | `read_only` |
|---|---|---|---|
| Hoje, Conversas, Agenda, Funil, Contatos | Usa | Usa | Vê |
| Resultados | Todas as abas | — | Resumo, Funil, Agendamentos, Origem (F-ANL-02, F-ANL-03, F-ANL-05). Equipe, Mensagens, Satisfação e Metas são só do dono (F-ANL-04, F-ANL-06, F-AUT-09, F-ANL-07) |
| Marketing (P1) | Usa | — | — |
| Financeiro (P1) | Gestão financeira e Cobranças: usa. Precificação (proposta, ACE-30): vê e edita. DRE gerencial (proposta, ACE-31): vê e edita os lançamentos | Só Cobranças (F-FIN-05) | — |
| Marketing: Avatar (P3, proposta) | Usa, para o próprio avatar | Usa, para o próprio avatar e para dar o aceite em vídeo | — |
| Agente | Edita rascunho e publica | Edita rascunho e usa o Simulador | — |
| Configurações | Tudo | Edita rascunho de Serviços, Profissionais e Disponibilidade (seções `services`, `professionals`, `scheduling`; [Quem edita](../configuracoes/ciclo-de-vida.md#quem-edita)). Cria e remove exceções de agenda (feriado, fechamento), que valem na hora. Templates, Funis e etiquetas em leitura. Notificações: só as preferências próprias | — |

Documentos do paciente (P0 lançamento) não aparecem para `read_only`. Evolução clínica (P1) aparece só para o profissional vinculado ao agendamento e para o `owner` (JUR-24).

Publicar, Conexões, Equipe, Plano, Privacidade e Auditoria ficam com `owner` ([RBAC](../seguranca-e-lgpd.md#rbac)). O texto do termo de consentimento e os modelos de documento (PROJ-4) e Pagamentos (P1) também: só o `owner` edita e publica; `staff` vê em leitura (proposta, DEC-53; [Quem edita](../configuracoes/ciclo-de-vida.md#quem-edita)). Os parâmetros de custo da Precificação (`/finance/pricing`, P1, proposta, ACE-30) seguem a mesma linha: só o `owner` vê e edita (ADR 0030). A DRE gerencial (`/finance/income-statement`, P1, proposta, ACE-31) também: só o `owner` vê a tela e edita os lançamentos manuais (ADR 0031).
