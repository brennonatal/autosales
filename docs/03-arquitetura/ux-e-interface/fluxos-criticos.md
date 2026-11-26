# Fluxos críticos

Parte de [UX e interface](../ux-e-interface.md), que traz princípios, personas, fronteiras com outros docs, lições da v0 e pendências.

## 1. Cadastro self-service até a primeira conversa no Simulador

Meta: o dono conversa com o próprio agente antes de pagar ou conectar o WhatsApp. O Simulador funciona com a conta ainda inativa porque não envia mensagem nem reserva horário. Não é trial: não há trial nem estado `trialing`, e o tenant vai a `active` só com WhatsApp conectado e pagamento (DEC-07, 10/11/2026; F-COB-01).

```mermaid
flowchart LR
  A[/signup/] --> B[Verificar e-mail]
  B --> C[Dados da clínica]
  C --> D[Serviços]
  D --> E[Profissionais e disponibilidade]
  E --> F[Persona e regras<br/>a partir de um ponto de partida]
  F --> G[Simulador com o rascunho]
  G --> H{Gostou?}
  H -- ajustar --> F
  H -- sim --> I[WhatsApp, agenda Google, templates, plano]
  I --> J[Revisar e publicar]
  J --> K[Go-live: agente ativo]
```

1. `/signup`: nome, e-mail, senha, nome da clínica, código de indicação opcional. Cria clínica e dono (F-ONB-01).
2. Verificação de e-mail pelo `/auth/action`. Dono cadastra MFA no primeiro acesso ao console (F-EQP-01).
3. `/setup/clinic`: cidade, fuso (sugerido pela cidade), endereço e horário de funcionamento da unidade principal (gravados na unidade, U6).
4. `/setup/services`: pelo menos um serviço. Importar dados do site como rascunho de configuração fica fora (DEC-34, 10/11/2026).
5. `/setup/professionals`: pelo menos um profissional com grade. Conectar o Google é opcional neste ponto; sem agenda conectada o checklist avisa que o agente não agenda sozinho (F-ONB-02).
6. `/setup/agent`: escolher ponto de partida (ex.: "agenda avaliações", "só qualifica"), nome e tom. O formulário mostra o piso de declaração de IA (`when_asked`, DEC-15). Cada ponto de partida é um modelo de valores de `agent.*` versionado no `platform_bundle` e avaliado pela suíte de eval. Quando escolhido, é copiado para o rascunho da clínica, que edita e publica como qualquer rascunho. Até o P0 lançamento só existe "agenda avaliações" (MS-16); os demais entram no MS-40 (decidido em 25/11/2026).
7. `/setup/try`: Simulador abre com a mensagem "Oi, quanto custa?" sugerida. Rótulo "Simulação: nada é enviado nem reservado". Ferramentas chamadas aparecem ao lado.
8. O checklist mostra o restante: WhatsApp (com a verificação do negócio na Meta antes, L20), Google por profissional, templates obrigatórios, plano. Cada item diz se bloqueia o go-live e de qual item depende.
9. `/setup/go-live`: revisão, publicação (step-up) e ativação. Se faltar pagamento ou WhatsApp, o botão fica desabilitado com o motivo (F-COB-01).

Até o P0 lançamento, os passos 1 e 2 são da operação (`/admin/tenants/new`) e o dono entra por convite. Os passos 3 em diante são iguais, feitos pelo dono ou pela operação em modo suporte. A exceção é o plano (passos 8 e 9): o checkout e `/setup/plan` só chegam no P0 lançamento (DEC-46). Até lá a operação marca a conta como cortesia na área admin (F-OPS-01, MS-33), e a assinatura `active` que isso cria conta como o pagamento do passo 9 ([estados](../modelo-de-dados/estados-e-enums.md#identity-billing-e-plataforma); atribuído na revisão de 24/11/2026).

## 2. Atendimento com handoff e devolução ao agente

```mermaid
sequenceDiagram
  participant P as Paciente
  participant AG as Agente
  participant UI as Console
  participant R as Recepção
  P->>AG: pergunta clínica
  AG->>UI: handoff (motivo, resumo)
  UI-->>R: notificação + item em Hoje + filtro "Aguardando equipe"
  R->>UI: abre a conversa, lê o cartão de handoff
  R->>UI: Assumir
  UI-->>R: "Com você", agente não responde nesta conversa
  R->>P: resposta (texto na janela ou template fora dela)
  R->>UI: agenda pelo painel do contato
  R->>UI: Devolver ao agente (nota opcional)
  UI-->>AG: conversa volta ao agente com a nota como contexto
```

1. O agente transfere e registra motivo e resumo (F-IAG-07). A conversa vai para "Aguardando equipe".
2. Avisos: notificação do navegador para quem está online, WhatsApp para o contato de plantão, item em Hoje, contador em Conversas (F-BAS-02, F-ATD-16).
3. A recepção abre a conversa. O cartão de handoff no topo mostra motivo, resumo e há quanto tempo espera.
4. "Assumir" grava quem e quando. Se outra pessoa assumiu antes, a `api` recusa e a UI mostra "Assumida por {nome} às HH:MM" sem perder o texto digitado. Assumir com o agente no meio de um turno interrompe o turno. Se ele já tinha agendado, remarcado ou cancelado, o cartão de handoff mostra a ação e avisa que o paciente não recebeu a confirmação (proposta, ACE-35, [agent runtime](../agent-runtime.md#lease-com-dono-e-teto-do-turno)).
5. O composer mostra o tempo restante da janela de 24h. Fora da janela, o campo de texto vira seletor de template com prévia (F-ATD-05, F-ATD-08). Mensagem enviada aparece como "Enviando" e só depois ganha o status do provedor.
6. "Sugerir resposta" preenche o composer com um rascunho marcado "Sugestão da IA"; nada sai sem a pessoa enviar (F-ATD-12).
7. Ações no painel do contato (agendar, remarcar, mudar etapa) seguem o fluxo 3 sem sair da conversa.
8. "Devolver ao agente" pede nota opcional, que vai como contexto. O histórico de handoffs é append-only e aparece na linha do tempo (F-ATD-04).
9. Mensagens novas chegam por SSE. Com a conversa rolada para cima, aparece a âncora "N novas mensagens" em vez de pular a rolagem.

## 3. Agendar, remarcar e cancelar

Horário já reservado pela plataforma, regra descumprida e chave de idempotência repetida voltam na própria request (409 ou 422), e a tela mostra o erro na hora. As outras respostas são 202, e o resultado chega por SSE, com polling de reserva enquanto o cartão está pendente ([Frontend](../frontend.md#inbox-em-tempo-real-sse); [PRD 6.3](../../02-requisitos/system-prd/06-apis-e-tools.md); decidido em 25/11/2026).

**Agendar**

1. Escolher serviço; a lista de profissionais e unidades filtra pelo serviço.
2. Horários vêm da disponibilidade verificada, com "Disponibilidade de HH:MM". Horário escrito à mão não existe.
3. Buscar contato por nome ou telefone, ou cadastrar com o mínimo (F-CRM-02).
4. "Reservar" gera `Idempotency-Key`. O cartão vira "Verificando na agenda".
5. Resultado:
   - `confirmed`: "Confirmado pelo calendário · verificado às HH:MM". Só aqui a UI oferece "Enviar confirmação ao paciente".
   - Horário tomado (na hora, por outra reserva da plataforma, ou depois, na revalidação no calendário): "Esse horário acabou de ser ocupado", com a grade atualizada.
   - `failed`: motivo e o que fazer (ex.: "Agenda de {profissional} desconectada. Reconectar").
   - `needs_reconciliation`: "Precisa de conferência", item em Hoje, ações "Conferir de novo no calendário" e "Abrir no Google Calendar". A UI não sugere reservar de novo, para não duplicar evento.

**Remarcar**

1. No agendamento, "Remarcar" abre a mesma escolha de horário.
2. Durante `reschedule_pending`, o cartão mostra os dois horários: o antigo como "Mantido até a confirmação", o novo como "Verificando".
3. Confirmado: o antigo some e a linha do tempo registra a troca. Falhou: "Remarcação não feita. O horário anterior continua valendo". Ambíguo: `needs_reconciliation` como acima.

**Cancelar**

1. "Cancelar" pede motivo (obrigatório) e confirmação. Não existe "excluir".
2. `cancel_pending` até o provedor confirmar; depois "Cancelado". Lembretes futuros do agendamento somem da lista de próximos envios.

Mudar profissional, duração ou unidade passa por Remarcar (F-AGN-04).

## 4. Editar e publicar a configuração do agente

Estados e papéis seguem o [ciclo de vida](../configuracoes/ciclo-de-vida.md): `draft`, `candidate`, `approved` e `rejected` são do release; ativo, canary e substituído vêm de `config_deployments`.

```mermaid
flowchart LR
  D[draft<br/>salva por seção] --> S[Simulador com rascunho]
  S --> CA[candidate<br/>Revisar e publicar:<br/>diff + verificações]
  D --> CA
  CA -->|validação ou eval falhou| RJ[rejected<br/>volta a editar o draft]
  CA -->|validação + eval ok| AP[approved]
  AP -->|owner publica, step-up se o gate pede| AC[active vN]
  AP -->|operação inicia canary, opcional| CN[canary<br/>parte das conversas novas]
  CN -->|operação promove, step-up| AC
  CN -->|operação aborta| SU[superseded]
  AC -->|voltar versão, step-up| RB[active vN-1]
```

1. Toda tela com campo versionado (ver [Onde cada configuração é editada](inventario-de-telas.md#onde-cada-configuração-é-editada)) edita o rascunho único da clínica. O salvamento é por seção: ao sair de um campo, a seção inteira é enviada com a versão da seção que a tela leu. A tela mostra "Salvo" ou o erro (U10). Os blocos versionados levam o selo "Entra na próxima publicação".
2. Com rascunho aberto, uma barra fixa no rodapé do console mostra "N mudanças não publicadas · há X dias · Testar · Revisar e publicar" para quem pode editar (U9).
3. Duas pessoas no mesmo rascunho: edição em seções diferentes não conflita. Se a mesma seção mudou desde a leitura, a `api` responde 409 com o valor atual e o autor da mudança; a UI mostra os dois lados e pede escolha, sem perder o que foi digitado.
4. Simulador com "Rascunho" selecionado. Trocar para "Publicada" compara comportamento.
5. `/agent/review` gera o candidato a partir das seções do diff que quem publica escolhe ([Candidato](../configuracoes/ciclo-de-vida.md)); as demais ficam no rascunho. A tela mostra diff por seção, resultado das verificações automáticas ([evals](../agent-runtime.md#evals-e-promotion-gates)) e lista das conversas de Simulador feitas sobre este rascunho ou candidato. Verificação reprovada bloqueia publicar e mostra o caso que falhou. Quando o gate de Simulador se aplica (primeira publicação, mudança em `agent.persona` ou `agent.policy`), Publicar fica desabilitado até existir uma conversa de Simulador sobre este rascunho ou candidato.
6. Publicar pede nota e, quando o gate da seção pede, step-up de MFA (`owner`, ou operação com concessão).
7. Canary é decisão da operação, a partir de um candidato aprovado e antes de publicar. Durante o canary, `/agent` mostra "Em teste em parte das conversas novas" com handoff e erros comparados, só leitura para a clínica. Promover (com step-up) e abortar ficam na aba Agente do admin. O kill switch da clínica continua valendo.
8. Versões: cada uma com autor, nota e diff. "Voltar para esta versão" pede step-up; a `api` revalida as referências e pode recusar com o motivo (profissional arquivado, template reprovado). O rascunho não muda e a tela avisa que ele parte de outra versão.

## 5. Aprovar campanha (P1)

1. `/marketing/campaigns/new`: objetivo, região, serviço elegível, teto. Ao lado, capacidade livre de agenda do serviço, agregada (F-MKT-10). Salvar não gasta nada.
2. "Gerar textos": variantes marcadas "Rascunho gerado por IA", só com fatos aprovados. Termos barrados pelo pacote do conselho aparecem sublinhados com a regra (F-MKT-06, F-CFG-09).
3. Revisão: prévia do anúncio, verba e envelope de gasto, checagem de limites (F-MKT-03). Problema de limite bloqueia aprovar e diz qual limite.
4. "Aprovar revisão N" com step-up. A aprovação fica ligada a essa revisão exata (F-MKT-07).
5. Editar texto, verba, região ou público depois de aprovar invalida a aprovação: selo "Aprovação invalidada por edição" e volta ao passo 3.
6. "Publicar": estado "Publicando" até o provedor responder. Falha de conta, permissão ou política não publica e mostra o motivo (fail closed).
7. Ativa: métricas com "Sincronizado às HH:MM" e marca de defasado; agendamentos e comparecimentos internos em coluna separada do reportado pela Meta (F-MKT-09).
8. "Pausar" na campanha e kill switch geral em Limites de verba.

## 6. Criar clone de voz com consentimento (P1, proposta)

1. `/agent/voice/clone`, com o próprio login de quem cede a voz (maior de 18 anos). O `owner` não grava pela pessoa.
2. Termo de consentimento separado do contrato de trabalho, com finalidade, revogação sem prejuízo, provider nos EUA e aviso de que o agente sempre se declara IA (JUR-26; texto final no JUR-18). Aceite com step-up.
3. Gravar a frase de consentimento (nome, data e finalidade) e depois 1 a 2 minutos de roteiro com números, preços e nomes de procedimento.
4. Estado "Processando" até o provider responder; "Precisa de verificação" ou "Falhou" mostram o motivo.
5. Pronto: prévia em Voz do agente. O `owner` escolhe o clone e publica (step-up).
6. Revogar (a pessoa ou o `owner`), ou a saída da pessoa da equipe: a voz pronta padrão vale na hora e a tela pede para escolher outra voz.

## 7. Do plano da IA ao post publicado (P3, proposta)

1. `/marketing/strategy`: o plano do período, com a hora da última sincronização das métricas. Cada item mostra por que foi proposto e com que números. Com métrica defasada, o plano avisa e não traz aumento de verba.
2. "Aceitar" num item de post abre o rascunho em `/marketing/content/[itemId]`; num item de campanha, abre o briefing do fluxo 5. Recusar pede motivo.
3. Texto e roteiro marcados "Rascunho gerado por IA", só com fatos aprovados. Termo barrado pelo conselho aparece sublinhado com a regra e bloqueia gerar.
4. "Gerar imagem" ou "Gerar vídeo": escolher mídia da biblioteca como referência. A tela mostra o custo estimado e o saldo da franquia antes de confirmar. Estado "Gerando (etapa N de M)".
5. Revisão: prévia no formato do destino. "Refazer" age só na cena ou na legenda escolhida. "Editar vídeo" abre o fluxo 8.
6. "Aprovar revisão N". Com avatar, a pessoa retratada recebe o pedido de aceite em `/marketing/avatar`; sem o aceite, o item fica "Aguardando aceite de {nome}".
7. Editar texto, mídia, destino ou o plano de edição do vídeo (fluxo 8) depois de aprovar invalida a aprovação e volta ao passo 5.
8. "Publicar agora" ou "Agendar". Falha de conta, permissão ou política não publica e mostra o motivo.
9. Publicado: alcance e engajamento com "Sincronizado às HH:MM". "Apagar post" remove no provedor.

## 8. Editar e exportar vídeo (P3, proposta)

Desenho em [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md) (ACE-32). O navegador só edita o plano de edição; prévia e arquivo final saem do render no `worker-media` (fila `content-render`); a transcrição da legenda roda no `worker`. Mutações respondem 202 e o resultado chega por SSE.

1. Em `/marketing/content/[itemId]`, "Editar vídeo" abre `/marketing/content/[itemId]/edit`. Vale para vídeo gerado e para vídeo próprio da Biblioteca. Vídeo acima da duração máxima do plano bloqueia a prévia e a exportação e diz o limite.
2. Clipes: ordenar, cortar início e fim de cada um e escolher a transição entre eles (corte seco, fade, dissolve). Em vídeo com avatar, a ordem das cenas com fala é fixa e o corte só vale nos limites de cena (remover cena inteira das pontas); reordenar cenas e cortar dentro da fala ficam desabilitados, com o motivo.
3. Legenda: vídeo feito de roteiro traz a legenda do roteiro aprovado; vídeo enviado ou com fala gravada passa por "Transcrevendo". O resultado é uma lista de falas com tempo e texto editável. Termo barrado pelo conselho ou dado pessoal aparece sublinhado com a regra e bloqueia exportar.
4. Trilha: escolher um áudio da Biblioteca, o volume e a redução sob a fala. Áudio sem declaração de direitos não pode ser escolhido: "Trilha sem declaração de direitos", com atalho para declarar na Biblioteca. Não há música da Meta nem busca de áudio de terceiros (DEC-70, JUR-33).
5. Proporções: marcar 9:16, 1:1 e 16:9 e ajustar o ponto focal de cada clipe.
6. Capa: quadro do vídeo ou imagem da Biblioteca, com título opcional. Marca d'água, fontes e cores vêm do kit de marca publicado quando a revisão é salva e não são editados aqui.
7. Salvar mudança no plano cria revisão nova. Se o item já estava aprovado, a tela avisa antes de salvar; depois, selo "Aprovação invalidada por edição" e volta ao fluxo 7, passo 5. Vídeo com avatar pede de novo o aceite da pessoa retratada em `/marketing/avatar`.
8. "Gerar prévia" usa o plano salvo; com mudança pendente, a tela salva antes. "Renderizando prévia" e depois "Prévia pronta", em baixa resolução e com o selo "Prévia: não publicável".
9. "Exportar" também usa o plano salvo. A tela mostra o custo estimado e o que resta do teto diário antes de confirmar. Estado "Renderizando (etapa N de M)", com uma etapa por proporção. Etapa que falhou mostra o motivo e "Tentar de novo" só nela; as etapas prontas não são refeitas.
10. Os arquivos exportados aparecem no item e na Biblioteca como "Editado", com marca de IA quando algum insumo foi gerado por IA, e podem ser baixados. Aprovar só fica disponível depois do export concluído das proporções dos destinos; aprovar e publicar seguem o fluxo 7, passos 6 e 8, e cada destino recebe a saída da sua proporção.

## Protótipos e teste com as clínicas

Decidido em 25/11/2026 (MS-92, VER-11). Os fluxos 2, 3 e 4 são testados com as equipes das clínicas A e B antes de o PROJ-3a construir as telas deles. O fluxo 1 é testado no MS-40, com usuários de fora.

- Formato: protótipo navegável em HTML estático, gerado com agentes de IA (DEC-02), sem backend e só com dados fictícios. Mostra as telas e os estados do fluxo como estão neste doc, no [Inventário de telas](inventario-de-telas.md) e nos [Padrões de estado](padroes-de-estado.md).
- Quem testa: por clínica, ao menos uma pessoa de cada persona que usa o fluxo ([Personas e jobs](../ux-e-interface.md#personas-e-jobs)): recepção/atendente nos fluxos 2 e 3, profissional no fluxo 3, dono no fluxo 4.
- Passa quando: cada pessoa conclui as tarefas do fluxo sem ajuda. O que travar vira ajuste neste doc, e o passo ajustado é testado de novo antes da construção.
- Registro: síntese sem dados de clínica na linha Resolvida da VER-11 ([verificações](../../pendencias/verificacoes.md)). O link do protótipo vai na issue da área do MS-92 no Linear.
