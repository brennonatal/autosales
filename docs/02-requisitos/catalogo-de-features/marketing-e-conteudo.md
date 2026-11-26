# Marketing e conteúdo

Campanhas pagas e conteúdo orgânico. Os dois seguem a mesma política de autonomia (PRD 9.2): a IA propõe, a clínica aprova, a plataforma executa só o aprovado.

Parte do [Catálogo de features](../catalogo-de-features.md), que traz a [legenda](../catalogo-de-features.md#legenda) (ator, fase, PRD, v0) e os [problemas](../catalogo-de-features.md#problemas-que-o-produto-resolve) `PB-*`.

## Marketing (MKT)

Marketing supervisionado: a IA propõe, a clínica aprova, a plataforma executa só o aprovado. Resolve PB-5 e PB-7. Política de autonomia no PRD 9.2.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-MKT-01 | Conectar Meta Ads | Conectar a conta de anúncios da clínica e revogar o acesso | Dono | P1 | SYS-MKT-04 | Novo |
| F-MKT-02 | Visão de mídia | Ver gasto, conversas geradas, custo por aquisição e anúncios ativos, marcados como número externo com horário da última sincronização. O gasto é o mesmo número da linha de marketing da DRE gerencial (F-FIN-10, proposta). Alcance do gasto (conta de anúncio inteira ou só campanhas criadas pela plataforma) a validar no ACE-31, no desenho do MS-54 ([ADR 0031](../../adr/0031-dre-gerencial.md)) | Dono | P1 | SYS-MKT-08 | Parcial |
| F-MKT-03 | Limites de verba | Definir custo alvo, custo de alerta, teto diário e por campanha. Receber alertas e parar tudo com um kill switch | Dono | P1 | SYS-MKT-07 | Sim |
| F-MKT-04 | Sugestões | Receber sugestões de otimização (nível L0) e ver o registro do que foi aceito ou recusado | Dono, Sistema | P1 | PRD 9.2, SYS-MKT-08 | Parcial |
| F-MKT-05 | Briefing | Definir objetivo, região, serviço elegível e teto financeiro de uma campanha, sem gastar | Dono | P1 | SYS-MKT-01 | Novo |
| F-MKT-06 | Rascunho de textos | Gerar textos e variantes só com fatos aprovados e regras do conselho profissional | Dono, Sistema | P1 | SYS-MKT-02 | Novo |
| F-MKT-07 | Aprovação | Aprovar a revisão exata do criativo e da verba. Edição material invalida a aprovação | Dono | P1 | SYS-MKT-05 | Novo |
| F-MKT-08 | Publicar e pausar | Publicar e pausar a campanha aprovada, com status refletindo o provedor | Dono, Sistema | P1 | SYS-MKT-06 | Novo |
| F-MKT-09 | Atribuição | Comparar gasto reportado com agendamentos e comparecimentos internos, em medidas separadas | Dono | P1 | SYS-MKT-09 | Novo |
| F-MKT-10 | Planejar por capacidade | Ver capacidade livre de agenda por serviço e período, sem identificar pacientes, como base de campanha | Dono, Sistema | P1 | SYS-MKT-10 | Novo |
| F-MKT-11 | Conversões para a Meta | Opt-in por clínica, desligado por padrão, para enviar evento de conversão à Meta. Gatilho `appointment.booked`, lista fechada de campos, sem procedimento nem dado de saúde, dados pessoais por hash, outbox com `event_id` determinístico (DEC-13, 10/11/2026). Depende do parecer JUR-11 | Dono, Sistema | P0 lançamento (DEC-13, DEC-46) | SYS-MKT-13, PRD invariante 3 | Sim |
| F-MKT-12 | Google Ads | Mesmo ciclo de F-MKT-01 a F-MKT-09 para Google Ads | Dono | P2 | PRD 1.2 | Novo |
| F-MKT-13 | Otimização dentro de envelope | Testes com amostra mínima e ajustes automáticos só dentro de envelope aprovado (L3) | Dono, Sistema | P2 | SYS-MKT-11, SYS-MKT-12 | Novo |
| F-MKT-14 | Estrategista de campanhas | Receber, por período ou a pedido, um plano proposto pela IA com campanhas, criativos e posts, cada item com a justificativa e a evidência usada (métricas da Meta, atribuição interna, capacidade livre agregada). Aceitar, editar ou recusar item a item. Item aceito vira briefing ou rascunho de post; nada publica nem gasta sem a aprovação de F-MKT-07 ou F-CNT-07 | Dono, Sistema | P3 (proposta, DEC-62) | SYS-MKT-14 | Novo |

## Conteúdo (CNT)

Estúdio de conteúdo: a clínica produz imagem, vídeo e post com a própria mídia, aprova e publica. Proposta ([ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), [ADR 0029](../../adr/0029-geracao-de-midia-por-api-de-fornecedor.md); edição de vídeo em [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32); fase em DEC-62. Resolve PB-10. Segue a mesma política de autonomia do marketing (PRD 9.2): a IA propõe e rascunha, a clínica aprova, a plataforma publica só o aprovado.

| ID | Feature | O que o usuário consegue fazer | Ator | Fase | PRD | v0 |
|---|---|---|---|---|---|---|
| F-CNT-01 | Biblioteca de mídia | Enviar fotos e vídeos próprios da clínica (espaço, equipe, equipamento, identidade visual), declarar os direitos e quem aparece, organizar e arquivar. Imagem de paciente não entra. Enviar áudio para trilha de vídeo, com declaração de direitos de uso (origem da trilha em DEC-70) | Dono | P3 (proposta, DEC-62) | SYS-CNT-01, SYS-CNT-11 | Novo |
| F-CNT-02 | Kit de marca | Definir logo, cores, fontes, tom e o que evitar. Vale para toda geração e entra por publicação, como o resto da configuração. Na edição de vídeo, o logo vira marca d'água e as cores e fontes vão para a legenda e a capa | Dono | P3 (proposta) | SYS-CNT-02, SYS-CNT-10 | Novo |
| F-CNT-03 | Gerar imagem | Pedir uma imagem a partir de um briefing ou de um item do plano, usando a mídia própria como referência e o kit de marca. Ver variantes, com termos barrados pelo conselho apontados antes de gerar | Dono, Sistema | P3 (proposta) | SYS-CNT-03, SYS-CNT-04 | Novo |
| F-CNT-04 | Gerar e editar vídeo curto | Aprovar o roteiro, gerar as cenas e receber o vídeo montado com legenda. Refazer só a cena ou a legenda que não ficou boa, sem pagar o vídeo inteiro de novo. Editar o vídeo gerado ou um vídeo próprio da biblioteca: cortar o início e o fim de cada clipe, juntar clipes em ordem, escolher a transição entre eles (corte seco, fade, dissolve), legendar automaticamente e corrigir o texto, pôr trilha com volume que baixa sozinho sob a fala, exportar em 9:16, 1:1 e 16:9 com ponto focal por clipe e baixar o arquivo, aplicar capa (quadro do vídeo ou imagem da biblioteca, com título) e o kit de marca. Ver a prévia antes de renderizar. Trilha só com direito de uso declarado; editar um vídeo aprovado pede aprovação nova. Não é editor de timeline livre ([ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md), ACE-32) | Dono, Sistema | P3 (proposta) | SYS-CNT-03, SYS-CNT-04, SYS-CNT-10, SYS-CNT-11 | Novo |
| F-CNT-05 | Avatar do profissional | Uma pessoa da equipe, maior de 18 anos, com o próprio login, aceita o termo, grava o consentimento e o vídeo de cadastro e cria o próprio avatar. Depois, gera vídeo em que o avatar fala um roteiro aprovado. Ela ou o dono revogam a qualquer momento | Dono, Equipe | P3 (proposta) | SYS-CNT-05 | Novo |
| F-CNT-06 | Posts e calendário | Criar post com texto e mídia para Instagram e Facebook, ver o calendário da semana e do mês, mover e duplicar | Dono | P3 (proposta) | SYS-CNT-07 | Novo |
| F-CNT-07 | Aprovar e publicar | Aprovar a revisão exata do post ou do criativo. Edição material invalida a aprovação. Vídeo com avatar pede também o aceite da pessoa retratada. Publicar na hora ou agendar; conteúdo gerado sai marcado como feito com IA | Dono, Equipe, Sistema | P3 (proposta) | SYS-CNT-06, SYS-CNT-07, SYS-CNT-08 | Novo |
| F-CNT-08 | Conectar Instagram e Facebook | Conectar a conta do Instagram e a Página da clínica e revogar o acesso, em Conexões | Dono | P3 (proposta) | SYS-CNT-07 | Novo |
| F-CNT-09 | Desempenho e uso do conteúdo | Ver alcance e engajamento de cada post e criativo, como número externo com horário da sincronização, e o consumo de geração contra a franquia e o teto diário | Dono | P3 (proposta) | SYS-CNT-09 | Novo |
