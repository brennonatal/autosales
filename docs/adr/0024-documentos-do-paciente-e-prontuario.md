# 0024. Documentos do paciente e prontuário

- **Status:** Aceita (DEC-52 e DEC-38, 10/11/2026; JUR-24, JUR-25, VER-59 e VAL-43 podem reabrir)
- **Data:** 10/11/2026
- **Relacionadas:** [0008](0008-filas-outbox-cloud-tasks.md), [0012](0012-provider-de-llm.md), [0019](0019-retencao-e-dados-sensiveis.md), [0023](0023-autentique-para-termo-de-consentimento.md), DEC-08, DEC-38, DEC-52, JUR-24, JUR-25, F-DOC-01 a F-DOC-06, MS-46, MS-58

## Contexto

- As clínicas mandam ao paciente orientações de pós-procedimento (cuidados, o que evitar, quando voltar). Hoje isso é feito à mão, e a equipe responde as mesmas dúvidas depois. A v0 não tem a capacidade.
- O dono quer que a clínica configure modelos de documento, que o sistema gere o PDF e o envie pelo chat depois do atendimento, e que o agente de atendimento consiga consultar os documentos do paciente. Num segundo passo, o documento usaria o prontuário escrito por quem atendeu, com um LLM ajudando a redigir.
- O PRD excluía prontuário, anamnese estruturada e orientação clínica individual (seção 1.2), e o DEC-38 pedia para confirmar essa exclusão.
- Prontuário tem regras próprias: guarda mínima de 20 anos (Lei 13.787/2018), sigilo, autoria e as normas de cada conselho (médico, biomédico, enfermeiro). Documento, PDF e prontuário são dado de saúde (classe SAÚDE, [modelo de dados](../03-arquitetura/modelo-de-dados.md#convenções-deste-schema); retenção pelo mecanismo da [ADR 0019](0019-retencao-e-dados-sensiveis.md)).

## Decisão

1. **Duas etapas.**
   - **PROJ-4 (P0 lançamento):** modelos de documento por serviço, só com variáveis; PDF; envio automático depois que o agendamento vira `attended`; reenvio pela equipe; o agente lê os documentos já enviados ao contato.
   - **PROJ-5 (P1):** prontuário mínimo (evolução por atendimento) e modelo do tipo `generated`, em que o LLM redige o rascunho a partir do modelo e da evolução, e quem atendeu aprova antes do envio.
2. **Escopo do prontuário (DEC-38).** Entra só a evolução clínica por atendimento: texto livre ligado ao agendamento, escrito pelo profissional durante ou depois da consulta. Anamnese estruturada e vertical cirúrgico continuam fora.
3. **Modelo no release de configuração.** `document_templates[]` (`key`, `title`, `kind = post_care`, `mode = fixed | generated`, `body` com variáveis de uma lista fechada, `generation_instructions` no P1) e `services[].post_care_document` (`template_key`, `send_delay_min`). O documento gerado guarda o hash do texto e o release de origem; editar o modelo não muda documento já gerado. Mesmo padrão do termo de consentimento ([ADR 0023](0023-autentique-para-termo-de-consentimento.md)).
4. **Módulo novo `records`** (Clinical Records), o 13º, a partir do PROJ-4. É dono de `patient_documents` (PROJ-4), `clinical_notes` e `clinical_note_addenda` (PROJ-5). O `payments` do [ADR 0022](0022-asaas-como-provider-de-pagamentos.md) passa a ser o 14º. Grafo síncrono: `records` chama `clinic_config` (modelo e serviço) e `integrations` (LLM, P1); `conversations` chama `records` só para ler documentos enviados. O envio é composto no entrypoint, como no termo.
5. **PDF em `core`.** Renderizador HTML → PDF compartilhado entre o documento e o termo de consentimento, rodando no `worker`. Biblioteca, fontes e tempo em VAL-43. O PDF vai para o bucket `documents`; o texto renderizado fica em `patient_documents.body_text` para a leitura pelo agente e para a auditoria.
6. **Fluxo do PROJ-4.**
   - Comparecimento registrado como `attended` em serviço com `post_care_document` → `records` grava o documento (`scheduled`) e gera o PDF; `messaging_automation` agenda o job `post_care_document` para `attended` + `send_delay_min`, respeitando o horário de silêncio.
   - No vencimento, o `worker` relê o agendamento (ainda `attended`) e envia pelo `channels.public.send()`: com a janela de 24 h aberta, documento com legenda; com a janela fechada, template da finalidade `post_care_document` com cabeçalho de documento (VER-59). Mesma elegibilidade de todo envio (SYS-CH-04). É envio transacional: opt-out comercial não bloqueia (SYS-AUT-04).
   - Envio bloqueado (sem template aprovado, sem base) leva o documento a `blocked` e abre item na fila de trabalho. Comparecimento desfeito (corrigido para `no_show`, DEC-77) antes do envio cancela o job e o documento.
   - Um documento por agendamento e modelo (`UNIQUE`); reenvio usa o mesmo documento.
7. **Fluxo do PROJ-5.**
   - A evolução fica na tela do agendamento. Só escreve o usuário ligado ao profissional do agendamento (`professionals.user_id`); não há papel novo (DEC-08). Leem os profissionais vinculados e o `owner`; `staff` sem vínculo, `read_only` e o suporte da plataforma não leem, nem com `support_grants` (proposta, JUR-24).
   - Evolução assinada não muda. Correção é adendo, com autor e hora.
   - Com modelo `generated`, assinar a evolução dispara a task `document-draft`: o LLM preenche o modelo com structured output, usando o modelo, as instruções e a evolução. O resultado é `draft`.
   - Quem atendeu revisa, edita e aprova. A aprovação leva o documento a `scheduled`, e o envio segue o fluxo do PROJ-4. Sem aprovação, nada sai. Editar depois de aprovado volta a `draft`. Rascunho parado abre item na fila de trabalho.
8. **O agente de atendimento lê só documentos enviados.** A tool `get_patient_documents` devolve o texto dos documentos `sent` do contato da conversa. Rascunho, documento de outro contato e prontuário nunca entram no contexto do agente. O agente responde só o que o texto cobre; o que pede julgamento clínico vira handoff `clinical_question` (AT-08, AT-24). O texto entra como dado, não como instrução.
9. **Retenção e jurídico.** `patient_documents` e o PDF: JUR-25. Evolução e adendos: no mínimo 20 anos e entrega à clínica no fim do contrato, em JUR-24. O LLM que redige a partir da evolução segue o critério eliminatório do JUR-13 e o JUR-24.

## Alternativas consideradas

| Alternativa | Por que não |
|---|---|
| Documento gerado por LLM enviado sem revisão | Orientação clínica errada chegaria ao paciente sem ninguém ler. Preterido pelo dono |
| Agente de atendimento lê o prontuário | Mais dado de saúde no contexto do agente de conversa e risco de orientação individual (AT-08). Preterido pelo dono |
| Equipe edita o modelo para cada paciente no PROJ-4 | Vira orientação individual antes de haver prontuário e autoria definida. Fica no PROJ-5, com aprovação de quem atendeu |
| Upload de PDF pronto pela equipe | Sem personalização nem envio automático. Pode entrar depois, se uma clínica pedir |
| Evolução mais anamnese configurável já no P1 | Escopo bem maior. Anamnese segue fora (DEC-38) |
| Tabelas em `crm` ou `policy` | Prontuário pede acesso mais restrito que o resto do CRM. Um módulo próprio isola permissões e retenção |
| Prontuário só por ERP clínico (MS-62) | P2 e sob demanda; não cobre clínica sem ERP |

## Consequências

**Positivas**
- Orientação padronizada chega ao paciente sozinha, no tempo certo.
- O agente responde dúvidas de pós-procedimento com o texto que a clínica aprovou, e passa para a equipe o resto.
- No PROJ-5, quem atende escreve uma vez e o documento sai redigido para revisão.

**Negativas**
- Mais dado de saúde em mais lugares: PDF no GCS, documento no WhatsApp (Meta como operadora), texto no contexto do LLM (JUR-25).
- O prontuário torna a plataforma operadora de registro clínico, com guarda de 20 anos e regra de conselho (JUR-24). A exclusão do PRD foi revista (DEC-38).
- Módulo novo, template com cabeçalho de documento aprovado pela Meta (VER-59) e renderizador de PDF no `worker` (VAL-43).

## Pontos a validar

- [ ] JUR-24: prontuário eletrônico (guarda, sigilo, autoria e assinatura, normas por conselho, quem lê, LLM sobre a evolução, entrega no fim do contrato).
- [ ] JUR-25: documentos do paciente (base legal, envio de dado de saúde pelo WhatsApp, leitura pelo LLM do agente, retenção do texto e do PDF).
- [ ] VER-59: template com cabeçalho de documento para envio fora da janela, limites de tamanho e nome do arquivo na Cloud API.
- [ ] VAL-43: biblioteca de PDF no `worker`.
