# 12 Data model

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 · Audience: owner, Technical Architect, Security

[INDEX](../INDEX.md) · [C4 views](10-c4-context-container-component.md) · [Data classification](../non-diagrams/05-data-classification-and-retention.md) · [Frozen specification](../non-diagrams/00-specification-frozen.md)

Why this matters: persistent data is where personal data and retention questions live. This diagram shows only what the documents show. Column lists are taken from the API response examples in [api-reference](../../api-reference.md) and the stage documents; types, keys and constraints are not stated there, so none are drawn beyond the fields shown (G-6). The schema file itself was not read.

Tag: this is `[ARCH]`. Entity-relationship diagrams in Mermaid do not take the folder's colour classes ([02.2](../non-diagrams/02-conventions-and-colour-legend.md)); the legend below uses text tags.

## 12.1 [ARCH] Postgres entities and the Qdrant collection

```mermaid
erDiagram
  COMPANIES ||--o{ CONTACTS : "has"
  COMPANIES ||--o{ DEALS : "has"
  COMPANIES ||--o{ INTERACTIONS : "has"
  COMPANIES ||--o{ TASKS : "follow-up for"
  COMPANIES ||--o{ TOOL_AUDIT_LOG : "tool call about"

  COMPANIES {
    int id
    string name
    string industry
    string website
    string relationship_status
  }
  CONTACTS {
    int id
    int company_id
    string full_name
    string job_title
    string email
  }
  DEALS {
    int id
    int company_id
    string name
    decimal amount
    string status
    date expected_close_date
  }
  INTERACTIONS {
    int id
    int company_id
    string interaction_type
    string subject
    datetime occurred_at
    string summary
  }
  TASKS {
    int id
    int company_id
    string note
    string status
    datetime created_at
  }
  TOOL_AUDIT_LOG {
    int id
    string tool_name
    json arguments
    string status
    string result_summary
    int company_id
    datetime created_at
  }
  SECURITY_AUDIT_LOG {
    int id
    string event_type
    string endpoint
    string pattern
    string location
    string excerpt
    datetime created_at
  }
  DOCUMENTS {
    int id
    string title
    string doc_type
    string source_path
    string company_name
  }
  INGESTION_RUNS {
    int id
    datetime started_at
    datetime completed_at
    string status
    string embedding_model
    int documents_processed
    int chunks_created
    string error
  }
  DOCUMENT_CHUNKS_QDRANT {
    vector embedding_768d
    string document_title
    int company_id
    string chunk_text
    string source_path
  }
  DOCUMENTS ||--o{ DOCUMENT_CHUNKS_QDRANT : "chunked into (link TBD)"
  INGESTION_RUNS }o--o{ DOCUMENTS : "processed (link TBD)"
```

Reading notes:

- Relationships to `COMPANIES` are drawn where a `company_id` appears in the documents. `DOCUMENTS` shows `company_name` (as in the API list response), not a `company_id`; whether it is a foreign key is TBD (G-6).
- `SECURITY_AUDIT_LOG` has no company link in the documents.
- `DOCUMENT_CHUNKS_QDRANT` is a Qdrant collection (`document_chunks`, cosine distance, 768 dimensions), not a Postgres table; it is drawn here only to show where the vectors sit. Its payload fields are those listed in [03](../../part-1-foundations/03-basic-rag.md).
- Postgres also holds a legacy `vector(1024)` column definition that v2 does not use ([tech-stack](../../tech-stack.md)); it is not drawn.
- Types in the diagram (`int`, `string`, `decimal`) are display words, not a claim about column types. `amount` is returned as a string in the API sample.

## 12.2 [ARCH] Entity table with personal-data pointers

| Entity | Purpose | Personal-data fields (from documents) | Data class | Source |
| --- | --- | --- | --- | --- |
| COMPANIES | Account | None stated | DC-1 | [01](../../part-1-foundations/01-foundation.md) |
| CONTACTS | People at an account | `full_name`, `job_title`, `email` | DC-2 | [api-reference](../../api-reference.md) |
| DEALS | Commercial amount, status, expected close | None stated | DC-1 | [01](../../part-1-foundations/01-foundation.md) |
| INTERACTIONS | Call, email, meeting, note or support summary | `subject`, `summary` are free text | DC-3 | [01](../../part-1-foundations/01-foundation.md) |
| TASKS | Follow-up tasks created after confirmation; the status field's allowed values other than `open` are TBD | `note` is free text | DC-6 | [api-reference](../../api-reference.md) |
| TOOL_AUDIT_LOG | Every MCP tool call; status `executed`, `proposed`, `confirmed`, `error` | `arguments` can hold a note | DC-7 | [api-reference](../../api-reference.md) |
| SECURITY_AUDIT_LOG | Guard detections; 90-day purge | `excerpt` (matched phrase, at most 120 characters) | DC-8 | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.c |
| DOCUMENTS | One row per ingested document | None stated; the text is DC-3 | DC-3 | [api-reference](../../api-reference.md) |
| INGESTION_RUNS | History of ingest runs | None | DC-9 | [api-reference](../../api-reference.md) |
| document_chunks (Qdrant) | Chunk vectors and payload | Chunk text | DC-4 | [03](../../part-1-foundations/03-basic-rag.md) |

## 12.3 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | The `TOOL_AUDIT_LOG` to `COMPANIES` link is drawn because the log shows a `company_id` field; nullability (for example a company not found) is TBD. |
| A-2 | Entity names are the table names the documents use (`tasks`, `tool_audit_log`, `security_audit_log`, `ingestion_runs`, `documents`). |
| Q-1 | Settle G-6 with a pointer to a column-level description if one is wanted; this file would then gain types and keys. |
| Q-2 | Re-ingestion: are existing rows and vectors replaced or appended? TBD ([05.4](../non-diagrams/05-data-classification-and-retention.md)). |

Before sharing: confidentiality check, review assumptions, confirm classification label.
