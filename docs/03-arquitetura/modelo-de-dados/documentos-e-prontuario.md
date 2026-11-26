# Documentos e prontuário

Parte do [Modelo de dados](../modelo-de-dados.md), que traz princípios, convenções de coluna, classificação de dados e classes de retenção.

Decidido no [ADR 0024](../../adr/0024-documentos-do-paciente-e-prontuario.md) (DEC-52, DEC-38, 10/11/2026). Módulo `records`. Classe de dado e retenção em JUR-25 (documentos) e JUR-24 (evolução).

```mermaid
erDiagram
  appointments ||--o{ patient_documents : "gera"
  contacts ||--o{ patient_documents : "recebe"
  appointments ||--o| clinical_notes : "evolução (P1)"
  clinical_notes ||--o{ clinical_note_addenda : "correções (P1)"
```

## `patient_documents`

Documento gerado a partir de um modelo do release e enviado ao paciente (F-DOC-02, F-DOC-03). O agente lê só os `sent` (F-DOC-04).

Módulo `records` · Dados SAÚDE · Retenção a definir (JUR-25)

| Coluna | Tipo | Nulo | Default | Nota |
|---|---|---|---|---|
| `contact_id` | uuid | N | | → `contacts`. Cópia do contato do agendamento, para o índice da tool do agente |
| `appointment_id` | uuid | N | | → `appointments`, na FK composta `(tenant_id, appointment_id, contact_id)` |
| `service_id` | uuid | N | | → `services` |
| `release_id` | uuid | N | | Release de onde veio o modelo |
| `template_key` | text | N | | `document_templates[].key` |
| `kind` | text | N | | `post_care` |
| `source` | text | N | | `template` (PROJ-4), `llm_draft` (P1) |
| `status` | text | N | | [`patient_document_status`](estados-e-enums.md#documentos-e-prontuário) |
| `body_text` | text | N | | Texto renderizado. É o que o agente lê |
| `body_sha256` | bytea | N | | Hash do texto enviado |
| `pdf_object_path` | text | S | | PDF no bucket `documents` |
| `clinical_note_id` | uuid | S | | → `clinical_notes` (P1, `llm_draft`) |
| `approved_by_user_id`, `approved_at` | uuid, timestamptz | S | | → `users`. Obrigatórios para `llm_draft` sair de `draft` |
| `send_due_at` | timestamptz | S | | Vencimento do job `post_care_document` |
| `sent_message_id`, `sent_at` | uuid, timestamptz | S | | → `messages` |
| `block_reason` | text | S | | `CHANNEL_POLICY_BLOCKED`, `template_missing`, `render_failed` |

Constraints: `UNIQUE (tenant_id, appointment_id, template_key)` (idempotência); `CHECK (source <> 'llm_draft' OR status IN ('draft','cancelled') OR approved_by_user_id IS NOT NULL)`. Índice `(tenant_id, contact_id, status)` para a tool do agente.

Comparecimento desfeito antes do envio leva `scheduled` a `cancelled` e cancela o job. A correção é a transição `attended` → `no_show` do [PRD 4.3](../../02-requisitos/system-prd/04-estados-e-fluxos.md#43-agendamento) (DEC-77, decidido em 25/11/2026); a correção `no_show` → `attended` cria o documento como o registro. Reenvio pela equipe usa a mesma linha e grava em `audit_logs`.

## Evolução clínica (P1, proposta)

Fecha no desenho do MS-58, com JUR-24.

| Tabela | Propósito | Colunas principais | Constraints e índices |
|---|---|---|---|
| `clinical_notes` | Evolução do atendimento, escrita por quem atendeu (F-DOC-05) | `appointment_id`; `contact_id` (na FK composta `(tenant_id, appointment_id, contact_id)`); `professional_id`; `author_user_id` (ligado ao profissional por `professionals.user_id`); `body` (SAÚDE); `status` (`open`, `signed`); `signed_at` | `UNIQUE (tenant_id, appointment_id)`. Trigger recusa `UPDATE` de `body` com `status = 'signed'`. Retenção a definir (JUR-24; mínimo de 20 anos pela Lei 13.787/2018) |
| `clinical_note_addenda` | Correção de evolução assinada | `clinical_note_id`; `author_user_id`; `body` (SAÚDE) | Append-only |
