# 9. Marketing engine: execução segura

Seção 9 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 8. Scheduling engine: regras de consistência](08-scheduling-engine.md) · [10. Segurança, privacidade e compliance →](10-seguranca-e-compliance.md)

## 9.1 Subcomponentes

- `MarketingGoalService`: objetivo, serviço, região, faixa de orçamento, capacidade operacional agregada.
- `CampaignPlanner`: estratégia textual, proposta de público e plano de teste, usando apenas conteúdo aprovado.
- `CreativeService`: geração de copy/CTA e gerenciamento de assets versionados; criativos visuais P1 somente a partir de assets autorizados ou ferramentas dedicadas com revisão. A ferramenta dedicada é o Estúdio de conteúdo do P3 (seção 3.14, proposta), que inclui a edição de vídeo por plano de edição (SYS-CNT-10, SYS-CNT-11).
- `AdComplianceEngine`: regras por profissão/canal, proibição de alegações inadequadas, sinalização de revisão obrigatória. Usa o policy pack do conselho da clínica (CFM, CFO, CFBM; DEC-14, 10/11/2026), o mesmo aplicado ao texto do agente na conversa (SYS-CFG-11). Revisão jurídica dos três packs antes do piloto e quem aprova material publicitário: pendentes em JUR-07.
- `ApprovalService`: snapshot imutável com hash de campanha, verba, público, assets, autor e expiração.
- `BudgetGuard`: valida envelope de gastos, ritmo, automação permitida, reconciliação, alertas, pausa.
- `AdPlatformAdapter`: operações tipadas `draft/create_paused/activate/update/pause/get_metrics`, sem decisões LLM.
- `AttributionService`: conecta origem observada à timeline comercial com grau de confiança.
- `OptimizationPlanner`: gera hipóteses; no P2 pode executar somente mudanças pequenas aprovadas por *policy*.

## 9.2 Política de autonomia

| Nível | Ação | Exemplo |
|---|---|---|
| L0 — leitura | Sem publicação/gasto | Insights e propostas |
| L1 — rascunho | IA cria sugestões, requer aprovação | Copy de anúncio; plano do estrategista, imagem, vídeo e post gerados, vídeo editado (P3, proposta) |
| L2 — execução aprovada | Publica revisão exatamente aprovada | Campanha de R$ 800 com criativos autorizados; post orgânico agendado (P3, proposta) |
| L3 — bounded autopilot (P2) | Ajustes dentro de envelope predefinido | Reduzir investimento em campanha ineficiente |
| L4 — autonomia irrestrita | **Proibido** | Aumentar verba sem limites / públicos sensíveis |

Aumentos de limite, troca de região/segmentação sensível, mudança substancial de promessa comercial e nova campanha requerem revisão conforme política. O fluxo deve ser *fail closed*: se aprovação, conta, permissão ou política estiver inválida, não publicar.

## 9.3 Dados de marketing e privacidade

- Dados de agenda que chegam ao marketing são **agregados**: ex. capacidade livre por unidade/serviço em um período, sem nomes, IDs ou condições de pacientes.
- Não gerar custom audiences, lookalikes nem retargeting baseados em dados de paciente ou dados de saúde inferidos.
- Não usar condições clínicas ou informações de conversa para segmentação de anúncios.
- Não instalar pixels/eventos que transmitam diagnósticos, procedimentos individuais ou URLs reveladoras de condição sensível. A Meta CAPI (SYS-MKT-13) é a exceção da invariante 3, nas condições de lá.
- Capturar `source`, `campaign_id` e `referral` apenas quando observados e com bases/permissões compatíveis.
- Exibir `provider-reported` vs `internally-attributed` como medidas diferentes, com janela de atribuição documentada e taxa de `unknown`.

## 9.4 Budgets e telemetria

- Usar conta publicitária **do cliente** e cobrança da mídia pelo respectivo fornecedor.
- Valor monetário em unidade menor/currency, jamais float; ledger de alterações aprovado.
- Reconciliar gasto publicado pelo provedor periodicamente (intervalo determinado por limites de quota e risco).
- Guardar `last_provider_spend_at` e `last_synced_at`; se telemetria ficar defasada, bloquear aumentos e considerar auto-pausa.
- Kill switch global, por tenant e por campanha; ações de pausa são priorizadas sobre outras mutações.
- Quando campanha for rejeitada pela plataforma, marcar `provider_rejected`, indicar motivo e não insistir em publicação sem revisão.
