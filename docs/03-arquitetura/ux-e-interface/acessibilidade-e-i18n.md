# Acessibilidade e i18n

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

## Acessibilidade

Alvo WCAG 2.2 AA nas telas principais (NFR-13, F-BAS-01). Telas principais: login, ativação, Hoje, Conversas e Conversa, Agenda e Agendar, Agendamento, Contato, Funil, editor do Agente, Simulador, Revisar e publicar, Plano.

| Critério | Como cumprir |
|---|---|
| Teclado (2.1.1) e foco visível (2.4.7, 2.4.11) | Toda ação por teclado; anel de foco por token, nunca escondido por barra fixa (a barra de rascunho e a barra inferior reservam espaço) |
| Alvo de toque (2.5.8) | Mínimo 24px pela norma; 44px para ações primárias no celular (ACE-07) |
| Arraste (2.5.7) | Funil: "Mover para etapa" por menu. Agenda: remarcar por formulário |
| Mensagens de status (4.1.3) | Nova mensagem na conversa aberta anunciada em região `polite`; resultado de agendar e publicar anunciado; contadores da lista não são anunciados a cada mudança |
| Cor (1.4.1) | Estado sempre com texto e ícone |
| Conteúdo não textual (1.1.1) | Áudio com transcrição; imagem do paciente com a descrição gerada como texto alternativo, marcada como gerada por IA; nota de voz do agente mostra o texto falado; ligação mostra o transcrito (proposta) |
| Gráficos | Tabela com os mesmos números, acessível por botão |
| Autenticação acessível (3.3.8) | Colar senha e gerenciador de senhas liberados; sem quebra-cabeça |
| Entrada redundante (3.3.7) | Dado já informado é preenchido (ex.: contato da conversa no Agendar) |
| Formulários (3.3.1, 3.3.3) | Rótulo visível, erro ligado ao campo por `aria-describedby`, resumo de erros no envio |
| Grade da agenda | Visão "Lista" equivalente para leitor de tela e celular |
| Editor de vídeo (P3, proposta, [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md)) | Toda operação por teclado, sem depender de arraste (2.5.7): ordem dos clipes por "Mover para cima" e "Mover para baixo"; corte e ponto focal por campo numérico e setas, além das alças. Legenda editada como lista de texto, sem depender do player. Player com controles por teclado e sem som automático. "Transcrevendo", "Prévia pronta" e falha de etapa anunciados em região `polite` (4.1.3) |
| Tempo (2.2.1) | O contador da janela de 24h é informativo; sessão não expira no meio de uma digitação sem aviso |

Testes: axe nos testes de ponta a ponta das telas principais no CI; checagem manual com teclado e com leitor de tela (VoiceOver no iOS, NVDA no Windows) antes de cada milestone com tela nova. A ferramenta desses testes e o ponto do pipeline em que rodam estão em aberto (VAL-11, [validações](../../pendencias/validacoes.md)).

Convenções técnicas que evitam quebra (tradução automática do navegador, `min-w-0`) ficam em [Frontend](../frontend.md#convenções).

## i18n e textos

- pt-BR primeiro e único no lançamento. Todo texto de interface sai de um catálogo de mensagens desde o primeiro commit, com formato ICU (plurais e variáveis). Proposta de biblioteca: `next-intl`. Outro idioma só sob demanda.
- Sem concatenar frase com variável; sem texto em imagem.
- Data `dd/MM/yyyy`, hora 24h, via `Intl`. Tempo relativo ("há 5 min") sempre com a data e hora absolutas em `title`.
- Horário de agendamento exibido no fuso do agendamento (F-AUT-03). Se o navegador estiver em outro fuso, o horário leva a sigla do fuso.
- Moeda em `Intl.NumberFormat('pt-BR', { currency: 'BRL' })`. Telefone guardado em E.164 e exibido no formato nacional.
- Texto de erro: o que aconteceu, por quê, o que fazer. Sem jargão técnico e sem culpar o usuário.

Glossário de interface (aceito em ACE-06; o nome técnico é do [Modelo de dados](../modelo-de-dados.md)):

| Conceito | Rótulo na UI | Evitar |
|---|---|---|
| Pessoa que conversa com a clínica | Contato (paciente, quando já é) | Lead, cliente, misturados na mesma tela |
| Oportunidade | Oportunidade | Card, negócio |
| Handoff | Atendimento pela equipe; ações "Assumir" e "Devolver ao agente" | Transbordo |
| Template | Modelo de mensagem (template) | |
| Janela de 24h | Janela de resposta | |
| Sandbox | Simulador | Playground |
| Policy, persona, catálogo | Configuração do agente | Prompt |
| `needs_reconciliation` | Precisa de conferência | Erro |
