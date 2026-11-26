# Catálogo: marketing e conteúdo

Parte do [Catálogo de configurações](../configuracoes.md#catálogo-de-configurações), que traz a legenda de escopo e os tipos compartilhados (`WeeklySchedule`, `Money`, `Ref<X>`).

## Marketing e verba (`marketing`)

Gate `module.marketing`. P1, salvo F-MKT-11.

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `marketing.autonomy_level` | enum `L0`, `L1`, `L2`, `L3` (L4 não existe no schema) | `L0` | P, T (`clamp`) | Sim | Política de autonomia (PRD 9.2). `L3` só com entitlement P2 |
| `marketing.budget.monthly_cap_minor`, `campaign_cap_minor`, `daily_cap_minor` | `Money` | null (sem gasto) | T | Sim | Tetos aplicados pelo `BudgetGuard` |
| `marketing.budget.max_change_pct` | int 0..50 | 20 | T | Sim | Variação máxima sem nova aprovação |
| `marketing.budget.target_cpa_minor`, `alert_cpa_minor` | `Money` | null | T | Sim | Custo alvo e de alerta (F-MKT-03) |
| `marketing.budget.telemetry_stale_after_h` | int 1..48 | 6 | G, T (`clamp`) | Sim | Telemetria defasada bloqueia aumento (PRD 9.4) |
| `marketing.service_area` | `{cities[], radius_km}` | null | T | Sim | Região de campanha |
| `marketing.eligible_service_ids` | `Ref<services>[]` | [] | T | Sim | Serviços anunciáveis |
| `marketing.conversions_api` | `{enabled, connection_id, events[]}`; `events` em lista fechada sem procedimento nem dado de saúde; gatilho `appointment.booked` | desligado (DEC-13) | T | Sim | Envio de conversão à Meta (F-MKT-11), opt-in por clínica, no P0 lançamento (PROJ-4) (DEC-13, 10/11/2026). Depende do parecer JUR-11 |

O kill switch de marketing (tenant e campanha) e a redução de teto de verba são controle operacional e valem na hora ([Ciclo de vida](ciclo-de-vida.md)).

## Conteúdo (`content`, P3)

Proposta ([ADR 0028](../../adr/0028-estudio-de-conteudo-e-estrategista-de-campanhas.md), ACE-29); edição de vídeo em [ADR 0032](../../adr/0032-edicao-de-video-por-plano-de-edicao.md) (ACE-32). Gate `module.content`. Fornecedor e modelo de cada tipo de mídia ficam no `platform_bundle`, não na clínica.

| Chave | Tipo | Default | Escopo | Versionada | Efeito |
|---|---|---|---|---|---|
| `content.brand` | `{logo_asset_id, colors[], fonts[], tone, avoid[], watermark}`; `watermark` é `{enabled, position}` (ADR 0032) | null; `watermark` desligado | T | Sim | Kit de marca usado em toda geração (F-CNT-02). Na edição de vídeo (F-CNT-04), cores e fontes vão na legenda e na capa, e `watermark` põe o logo como marca d'água. `fonts[]` vem de lista fechada de fontes de licença aberta, embutidas no render (ADR 0032 item 1, ACE-32) |
| `content.targets` | lista de `instagram`, `facebook_page` | [] | T | Sim | Destinos de post habilitados; exige conexão ativa |
| `content.posting.max_posts_per_week` | int 0..21 | 5 | G, T (`clamp`) | Sim | Teto de publicações por semana, somando agendadas |
| `content.daily_generation_cost_cap_micros` | int, micros de USD | teto do plano | T (`clamp` por `limit.content_cost_daily_micros`) | Sim | Acima do teto, novo pedido de geração é recusado até o dia seguinte |
| `content.video.default_aspect_ratios` | lista de `9:16`, `1:1`, `16:9`; sem repetição, ao menos um valor | `["9:16"]` | T | Sim | Proporções já marcadas ao exportar um vídeo editado (ADR 0032 item 6). O usuário pode pedir outra em cada item |
| `content.video.captions` | `{enabled, style}`; `style` com posição e tamanho, nas cores e fontes de `content.brand` | ligado (proposta, ACE-32) | T | Sim | Legenda automática queimada no vídeo (ADR 0032 item 4). O texto de cada legenda é editado no item, não aqui |
| `marketing.strategist` | `{enabled, cadence}`; `cadence` em `weekly`, `monthly`, `on_demand` | desligado | T | Sim | Liga o agente estrategista (F-MKT-14) e define quando o job `strategy_run` é criado. Autonomia em DEC-66 |

Não é configurável: o aceite da pessoa retratada em vídeo com avatar, a marca de IA em conteúdo gerado e os bloqueios do item 6 da ADR 0028 valem sempre. Na edição de vídeo (ADR 0032), também valem sempre a declaração de direitos da trilha (SYS-CNT-11), o policy pack e o lint de PII no texto da legenda e o bloqueio de corte no meio da fala do avatar. A duração máxima vem do plano (`limit.content_video_max_seconds`). O consentimento de avatar e a revogação são controle operacional e valem na hora.
