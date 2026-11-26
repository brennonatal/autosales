# Pesquisas

Levantamentos datados que informam decisões: comparação de fornecedores, preços, alternativas de arquitetura e a síntese da discovery com as clínicas (MS-90), esta sem dados de clínica. Uma pesquisa registra o que foi encontrado numa data e com quais fontes. Ela **não decide nada** e não é dona de nenhum fato do plano:

- O número ou a regra que o plano adota vai para o doc dono (por exemplo, preços para [custos.md](../04-infra/custos.md)), que cita a pesquisa como fonte.
- O que ficou sem confirmar vira item em [Pendências](../pendencias/README.md).
- Se a pesquisa levar a uma mudança de decisão, a mudança vira ADR nova.

Pesquisas não são atualizadas depois de publicadas, salvo correção de texto e links e notas de acompanhamento. Uma pesquisa refeita entra como arquivo novo.

| Data | Pesquisa | Resultado |
|---|---|---|
| 13/11/2026 | [Custos GCP × AWS](custos-gcp-vs-aws.md) | Manter o GCP. A AWS sai mais cara em staging e no prod com 2 clínicas e empata com ~50 clínicas; a troca custaria de 21 a 30 pessoa-dias de replanejamento. Corrigiu a estimativa de [custos.md](../04-infra/custos.md) (VER-75) |
