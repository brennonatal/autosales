# 17. Definition of Done do sistema P0

Seção 17 do [System PRD](../system-prd.md) (`autosales`, v1.1). [← 16. Referências técnicas para implementação](16-referencias-tecnicas.md)

O P0 estará tecnicamente completo quando uma clínica puder:

1. Criar tenant e configurar serviços, políticas, profissionais e conexão de agenda sem suporte de engenharia (no P0 técnico, a clínica piloto entra por onboarding assistido).
2. Simular conversas sem acionar provedores de produção.
3. Ativar o WhatsApp, receber contato e permitir que o agente responda só sobre fatos aprovados. A ativação é por conexão assistida até haver Embedded Signup (DEC-31).
4. Consultar slots reais, efetivar agendamento e conferir o resultado verificável no calendário.
5. Cancelar e remarcar com idempotência, segurança, reconciliação e rastreabilidade.
6. Visualizar contato/oportunidade/agenda em CRM atualizado automaticamente por eventos.
7. Aplicar handoff, opt-out e registros de comparecimento confiáveis. Lembrete automático de consulta só no P0 lançamento (DEC-17).
8. Ver origem observada do lead e métricas, **sem publicação paga no P0**. Rascunho de campanha fica no Marketing P1 (M5).
9. Identificar e resolver falhas de provider via status, alertas e runbooks sem gerar ações duplas.
10. Garantir tenant isolation, regras de dados sensíveis, auditoria e limites de execução/custos nos testes de segurança.

**Gate do Marketing P1:** conectar conta publicitária própria, revisar um criativo, aprovar revisão exata e verba, publicar/pausar com reconciliação e exibir métricas de mídia distintas das métricas internas de agendamento, sem transmitir informações sensíveis de pacientes à plataforma de anúncios.
