# 05 Data classification and retention

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 · Audience: owner, Security, Technical Architect, SRE

[INDEX](../INDEX.md) · [Frozen specification](00-specification-frozen.md) · [Threat model](04-threat-model-llm.md) · [Data model](../diagrams/12-data-model.md)

Why this matters: even synthetic data has the shape of real data, and the habits formed now carry over. This file says which kinds of data v2 holds, where each goes (including off the machine), and what the documents say about keeping it. Labels are a **proposal**: the documents define no classification scheme (G-7). Evidence words: [02.6](02-conventions-and-colour-legend.md).

## 05.1 [ARCH] Proposed labels

Why this matters: a small scale everybody can apply beats a long one nobody does.

| Label | Meaning (proposal) |
| --- | --- |
| Public | May be shared outside the project with no check. |
| Internal | Project material; share only inside the owner's circle. |
| Confidential | Would harm a person or a business if disclosed; real personal data would sit here. |
| Secret | Credentials and keys. |

The data in v2 is documented as synthetic ([docs index](../../README.md)). The proposed rule is: synthetic data is labelled by what it imitates, handled at that label, and re-labelled the day any real record enters the system.

## 05.2 [APP] Data classes (DC-n)

| Id | Data class | Examples (Specified) | Where stored | Proposed label | Personal data? | Source |
| --- | --- | --- | --- | --- | --- | --- |
| DC-1 | CRM business records | Company name, industry, website, relationship status; deals (name, amount, status, expected close date) | Postgres | Internal (synthetic) | No | [01](../../part-1-foundations/01-foundation.md); [api-reference](../../api-reference.md) |
| DC-2 | Contact fields | Full name, job title, email | Postgres `contacts` | Confidential if real; Internal while synthetic | Yes, shaped like it (T-6) | [api-reference](../../api-reference.md) |
| DC-3 | Free text | Interaction summaries and subjects; ingested documents (emails, notes, support tickets) | Postgres `interactions`; documents; Qdrant payload (chunk text) | Confidential if real | Could contain personal data; also untrusted input (TM-2, TM-6) | [03](../../part-1-foundations/03-basic-rag.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) |
| DC-4 | Vectors | 768-dimension embeddings of chunks, with payload: document title, company id, chunk text, source path | Qdrant `document_chunks` | Same as the text they come from | Indirectly | [03](../../part-1-foundations/03-basic-rag.md) |
| DC-5 | Chat content | User messages (history up to 12), model answers, citations | Request and response; whether stored or logged: TBD | Same as the data used to answer | Possible | [api-reference](../../api-reference.md) |
| DC-6 | Tasks | Follow-up task note, company, status | Postgres `tasks` | Internal | Possible in the note | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |
| DC-7 | Tool audit | Tool name, arguments (company name, note), status, result summary | Postgres `tool_audit_log` | Internal | Possible in arguments | [api-reference](../../api-reference.md) |
| DC-8 | Security audit | Event type, endpoint, pattern, location, excerpt (matched phrase, max 120 characters) | Postgres `security_audit_log` | Internal | Possible in excerpts | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.c |
| DC-9 | Usage telemetry | Provider, model, token counts, latency, estimated cost, fallback flag; logged as `llm_usage` | App log; response | Internal | No content stated | [07](../../part-3-trust-safety/07-production-concerns.md) |
| DC-10 | Secrets | `GOOGLE_API_KEY`, `OPENROUTER_API_KEY`, `DATABASE_URL`, other env values | `.env` on the host; environment of the API and of the MCP subprocess | Secret | No | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md); [tech-stack](../../tech-stack.md) |

The claim "a PII register for v2" is deliberately not made: the documents give field names only through API examples, so the register is limited to what they show (G-6). A column-level register is a later step.

## 05.3 [SRE] Where data goes (including off the machine)

Why this matters: the most important classification fact is which data leaves the host. It is not obvious from the UI.

| Flow | Data | Destination | Always or optional | Source |
| --- | --- | --- | --- | --- |
| F-1 | Chunk text at ingestion, and the question at query time, for embedding | Google `gemini-embedding-001` | Always (embeddings do not come from Ollama) | [tech-stack](../../tech-stack.md) |
| F-2 | The prompt: question, retrieved chunks, CRM facts, tool results | OpenRouter | Only when the provider is `cloud` or after a fallback from `ollama` | [04](../../part-2-grounded-intelligence/04-cloud-llm-provider.md); [07](../../part-3-trust-safety/07-production-concerns.md) |
| F-3 | The prompt | Ollama in a local container | Default | [architecture](../../architecture.md) |
| F-4 | The same prompt and answers, graded by a second model | Local Ollama judge `qwen2.5:7b` | During evaluation runs only | [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md) |
| F-5 | Full parent environment, secrets included | The MCP subprocess (same host) | Per tool-calling turn | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |

Consequence (proposal): while data is synthetic, F-1 and F-2 are acceptable. Before real data, F-1 and F-2 need a decision on provider terms, and a switch to prevent a local request falling back to cloud (TM-11).

## 05.4 [SRE] Retention

| Data class | Documented rule | Status |
| --- | --- | --- |
| DC-8 security audit | Rows older than `SECURITY_AUDIT_RETENTION_DAYS` (default 90) purged at API startup | Specified |
| DC-7 tool audit | None stated | TBD |
| DC-1 to DC-3, DC-6 Postgres data | Persist in a Docker volume; the schema initialises only when a new volume is created ([01](../../part-1-foundations/01-foundation.md)); no deletion rule | Specified (persistence); TBD (retention) |
| DC-4 vectors | Re-created by re-ingestion; replace-versus-append behaviour on re-ingest: TBD | TBD |
| DC-5 chat content | Not stated | TBD |
| DC-9 app logs | "No retention policy" ([08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e) | Specified (absence) |
| DC-10 secrets | No rotation rule | TBD |

## 05.5 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | Labels are a proposal; none is stated in the documents. |
| A-2 | "Synthetic" is taken from the docs index at face value; nothing here checked the data files. |
| Q-1 | Adopt the four labels in 05.1, or use the owner's own scheme? |
| Q-2 | Are chat messages or answers written to any log? Needs a statement in a stage document (DC-5). |
| Q-3 | Should delete or reset rules be documented for the Postgres volume and Qdrant (TBD in 05.4)? |

Before sharing: confidentiality check, review assumptions, confirm classification label.
