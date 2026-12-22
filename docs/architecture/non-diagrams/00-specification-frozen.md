# 00 Frozen specification: v2 baseline

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 (as documented on `main`, 2026-12-22) · Audience: owner, Technical Architect, SRE, Security, AI, Product

[INDEX](../INDEX.md) · [Document plan](01-architecture-document-plan.md) · [Conventions](02-conventions-and-colour-legend.md) · [NFR sheet](03-nfr-sheet.md)

Frozen as of 2026-12-22. This is the v0.1 baseline of what the existing documents say v2 is. It is written from prose documents only: [README](../../../README.md), [docs index](../../README.md), [architecture](../../architecture.md), [tech-stack](../../tech-stack.md), [agent-boundaries](../../agent-boundaries.md), [api-reference](../../api-reference.md), the stage documents under `docs/part-*/`, [project-history-reference](../../project-history-reference.md) and [testing-guide](../../testing-guide.md). No source code, database scripts, evaluation files or scripts were read. Where a fact exists only in code it is written `TBD` and listed in 00.9. Later changes to the baseline are new versions, not silent edits.

## 00.0 [ARCH] Stage and versioning

Why this matters: three editions of the product exist, and each has its own documents. A reader must know which one this is.

This repository is **v2**, the earlier stage of the Customer Compass product: a Python (FastAPI) backend, React web app, Postgres, Qdrant and two model providers, built in ten stages. The later stages are the repositories `customer-compass-v3` (Python) and `customer-compass-v3-java` (Java); both already carry a `docs/architecture/` folder on their `main`. This baseline does not describe them and copies none of their content. The v2 documents mention v3 only as non-binding future planning ([v3-roadmap-draft](../../v3-roadmap-draft.md)); nothing here treats v3 content as specified for v2.

Reported inconsistency in the source: [project-history-reference](../../project-history-reference.md) says Stage 10 is "planned, not started", while [docs index](../../README.md), [architecture](../../architecture.md) and [10-agentic-assistant](../../part-4-autonomy-protocols/10-agentic-assistant.md) say it is complete. This baseline follows the stage document (complete) and records the conflict as G-1.

## 00.1 [ARCH] Purpose

Why this matters: a one-line purpose stops scope drift.

An intentionally small CRM with an AI assistant, built stage by stage by hand to learn how retrieval, guardrails, tool calling and a bounded agent work. It uses only synthetic data and does not reproduce an existing CRM product. Source: [docs index](../../README.md), [project-history-reference](../../project-history-reference.md).

## 00.2 [ARCH] Scope

Why this matters: reviewers can tell quickly whether a question belongs here.

| In scope (Specified) | Out of scope (Specified as deferred or not built) |
| --- | --- |
| CRM read API and dashboard (Stage 1) | Creating or editing companies, contacts, deals in the UI: open todo `add-new-company-ui` ([project-history-reference](../../project-history-reference.md)) |
| Chat in four modes: general, RAG, CRM copilot, tools (Stages 2 to 5, 9) | Authentication, authorization-aware retrieval, rate limiting, structured tracing: deferred ([07](../../part-3-trust-safety/07-production-concerns.md)) |
| Local (Ollama) and cloud (OpenRouter) generation, per request, with one automatic fallback (Stages 4, 7) | Agent that chooses its own tools or steps; long-term memory; parallel agents: "not built in V2" ([agent-boundaries](../../agent-boundaries.md), [10](../../part-4-autonomy-protocols/10-agentic-assistant.md)) |
| Prompt guard, output guard, audit log, optional LLM classifier (Stage 8) | NeMo Guardrails and Guardrails AI: "not installed or evaluated" ([08](../../part-3-trust-safety/08-prompt-injection-guardrails.md)) |
| MCP tool server with one confirmed write (Stage 9) | Support-case lookup, email drafting, per-user authorization ([09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md), "Deferred") |
| Account follow-up agent with a confirmation gate (Stage 10) | Hybrid search, reranking, query rewriting, the 30-question benchmark ([06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md)) |
| Local run with Docker Compose for services, `npm run dev` for the web app ([testing-guide](../../testing-guide.md)) | Any deployment target: TBD, none is documented (G-2) |

## 00.3 [APP] Functional requirements

Why this matters: each row is something a reviewer can check against a document. Ids are `FR-n`, local to this repository and written from the documents, not invented by the code.

| Id | Requirement | Stage | Source |
| --- | --- | --- | --- |
| FR-1 | CRM read API: `GET /health` (also confirms Postgres is reachable), `GET /api/v1/companies`, `GET /api/v1/companies/{id}` with contacts, deals, interactions; unknown id gives 404. | 1 | [01](../../part-1-foundations/01-foundation.md); [api-reference](../../api-reference.md) |
| FR-2 | General chat: `POST /api/v1/chat`; no document or CRM grounding; the model is told it has no CRM access. | 2 | [api-reference](../../api-reference.md) |
| FR-3 | Document ingest and inspection: parse, chunk, embed, store from `sample-data/documents` into Qdrant plus a row in Postgres; list documents; list the last 10 ingestion runs. | 3 | [api-reference](../../api-reference.md); [03](../../part-1-foundations/03-basic-rag.md) |
| FR-4 | RAG chat: `POST /api/v1/chat/rag`; answer grounded in retrieved chunks with `[n]` citations; chunks below the similarity floor are dropped; when nothing is left, return a fixed "could not find" message with no model call. | 3, 6 | [api-reference](../../api-reference.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e |
| FR-5 | Provider choice per request: `provider` is `ollama` or `cloud`; for cloud an optional `model`; `GET /api/v1/llm/models` lists free models (selectable) and example paid models (shown disabled). | 4 | [api-reference](../../api-reference.md); [tech-stack](../../tech-stack.md) |
| FR-6 | CRM copilot: `POST /api/v1/chat/crm`; a keyword router picks structured CRM facts, document retrieval, or both; retrieval is scoped to the named company so citations do not cross companies. | 5 | [api-reference](../../api-reference.md); [architecture](../../architecture.md) |
| FR-7 | Retrieval evaluation: a promptfoo suite sends questions to the live RAG and CRM endpoints and grades answers with deterministic checks and an LLM judge. | 6 | [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md) |
| FR-8 | Fallback and telemetry: if the requested provider fails, retry once on the other provider; every chat response carries a `usage` object (provider, model, tokens, latency, estimated cost, fallback flag). | 7 | [07](../../part-3-trust-safety/07-production-concerns.md); [api-reference](../../api-reference.md) |
| FR-9 | Input and document guard: the user message and each retrieved chunk are scanned for injection phrases; matches are redacted in place, not blocked; document context is wrapped in `<untrusted_context>`; every chat response carries a `guardrail` object. | 8 | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) |
| FR-10 | Output guard and audit: model answers are scanned for system-prompt leak, jailbreak compliance and other-company names (CRM route, scoped); every detection is written to `security_audit_log`, purged after `SECURITY_AUDIT_RETENTION_DAYS` (default 90); readable at `GET /api/v1/security-audit-log`; optional LLM classifier via `GUARD_MODE` (`rules` default, `llm`, `both`), detection only. | 8.b to 8.d | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md); [api-reference](../../api-reference.md) |
| FR-11 | Tool chat: `POST /api/v1/chat/tools`; the model asks for MCP tools through a fenced `tool_call` block; at most 4 iterations per turn; tool results are scanned and wrapped as untrusted. Tools named in the documents: `get_company_summary`, `get_open_deals`, `search_documents`, `create_followup_task`. | 9 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md); [api-reference](../../api-reference.md) |
| FR-12 | Confirm rule: `create_followup_task` proposes first; the route, not the model, sets `confirm` from the user's own latest message; the model must call the tool a second time; every tool call is recorded in `tool_audit_log`. | 9 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |
| FR-13 | Reads of stored actions: `GET /api/v1/tasks` (optional `company_id`), `GET /api/v1/tool-audit-log` (optional `limit`, default 50). | 9 | [api-reference](../../api-reference.md) |
| FR-14 | Account follow-up agent: `POST /api/v1/agent/recommend` never writes; three agents (Analyst, Reviewer, Task Drafter) in a code-controlled order; limits `AGENT_MAX_STEPS` 8, `AGENT_TIMEOUT_SECONDS` 180, `AGENT_MAX_REVISIONS` 1; returns status, evidence, trace, proposed task; simple questions return `route: direct`. | 10 | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md); [agent-boundaries](../../agent-boundaries.md) |
| FR-15 | Agent write path: `POST /api/v1/agent/confirm` is the only agent write; `confirm: false` records a decline and writes nothing; `confirm: true` creates the task through the Stage 9 tool. | 10 | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) |
| FR-16 | Error shape: every non-2xx body carries both `error` and `detail` with the same message; chat routes return 503 only when the provider and its fallback both failed. | 7 | [api-reference](../../api-reference.md) |
| FR-17 | Web UI: company dashboard and chat panel with chat-mode and provider selectors, a model picker for cloud, citations list, usage footer, guardrail warning tag, agent run panel with Confirm and Decline. | 1 to 10 | [docs index](../../README.md); [testing-guide](../../testing-guide.md); [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) |

## 00.4 [ARCH] Actors and external parties

Why this matters: the context diagram and the threat model start from this list.

| Party | Role | Source |
| --- | --- | --- |
| Developer / learner (the owner) | Only documented human user; runs the stack locally and exercises the UI and curl commands | [testing-guide](../../testing-guide.md) |
| Ollama (local container) | Local generating model `qwen2.5:3b`; also `qwen2.5:7b` as the evaluation judge | [architecture](../../architecture.md); [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md) |
| OpenRouter | Hosted generating models, free tier by default | [04](../../part-2-grounded-intelligence/04-cloud-llm-provider.md) |
| Google `gemini-embedding-001` | Embeddings, 768 dimensions, always used (not Ollama); needs `GOOGLE_API_KEY` | [tech-stack](../../tech-stack.md) |
| promptfoo | Evaluation harness calling the live API | [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md) |

## 00.5 [ARCH] Components named in the documents

| Component | Host and port (Specified) | Source |
| --- | --- | --- |
| Web app, React + Vite + TypeScript | `localhost:5173` | [architecture](../../architecture.md) |
| API, FastAPI (Python, `uv`), directory `apps/api-py` | `localhost:8001` | [architecture](../../architecture.md) |
| PostgreSQL 17 (image `pgvector/pgvector:pg17`; the vector type is unused) | Compose service `db`, `localhost:5432` | [testing-guide](../../testing-guide.md) |
| Qdrant, collection `document_chunks` | `6333` (REST), `6334` (gRPC) | [testing-guide](../../testing-guide.md) |
| Ollama | host `11435`, container `11434` | [architecture](../../architecture.md) |
| MCP server | stdio subprocess of the API, started per chat turn | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |

## 00.6 [APP] Data the documents describe

CRM tables: companies, contacts, deals, interactions ([01](../../part-1-foundations/01-foundation.md)). Added later: `ingestion_runs`, `documents` (a row per ingested document), `tasks`, `tool_audit_log` (Stage 9), `security_audit_log` (Stage 8.c). Vectors: Qdrant collection `document_chunks`, payload holds document title, company id, chunk text and source path ([03](../../part-1-foundations/03-basic-rag.md)). Detail and gaps: [12 data model](../diagrams/12-data-model.md), [05 classification](05-data-classification-and-retention.md).

## 00.7 [ARCH] Constraints stated in the documents

- Synthetic data only; the project does not reproduce an existing CRM ([docs index](../../README.md)).
- Hand-built on purpose (no agent framework) to learn the mechanics; frameworks are a deferred side exercise ([project-history-reference](../../project-history-reference.md)).
- Additive toggles, not silent replacements, when an alternative is wired in ([tech-stack](../../tech-stack.md)).
- Writes need explicit user confirmation and the write path is separate from the read path ([agent-boundaries](../../agent-boundaries.md)).
- Two `gh` accounts exist in the owner's environment ([project-history-reference](../../project-history-reference.md)); a working note, not a product constraint.

## 00.8 [ARCH] Spec traits table

Why this matters: the [document plan](01-architecture-document-plan.md) is derived from these traits and from nothing else. A trait is a fact about the specification, not a wish.

| Trait | Value in v2 | Evidence | Source |
| --- | --- | --- | --- |
| T-1 Users | One developer-owner; no roles documented | Specified | [testing-guide](../../testing-guide.md) |
| T-2 Authentication and authorization | None; deferred | Specified | [07](../../part-3-trust-safety/07-production-concerns.md) |
| T-3 External parties | Ollama (local), OpenRouter, Google embeddings | Specified | 00.4 |
| T-4 Deployables and stores | Web, API, MCP subprocess, Postgres, Qdrant, Ollama | Specified | 00.5 |
| T-5 Persistent data | Postgres tables (00.6) and Qdrant collection | Specified | 00.6 |
| T-6 Personal data fields | Contact name, job title, email; free-text interaction summaries; all synthetic | Specified | [api-reference](../../api-reference.md); [docs index](../../README.md) |
| T-7 Retention rule | One documented: audit table rows older than 90 days purged at startup; others TBD | Specified | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.c |
| T-8 Untrusted input | User messages, ingested documents, interaction text, tool results | Specified | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md); [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |
| T-9 Model-driven actions | One write tool behind a confirm gate; an agent that only proposes | Specified | FR-12, FR-14, FR-15 |
| T-10 Contract shared with consumers | One HTTP contract between the web app, curl users and promptfoo | Specified | [api-reference](../../api-reference.md) |
| T-11 Multi-step flows with failure paths | Fallback retry, tool loop, agent with revision and limits | Specified | FR-8, FR-11, FR-14 |
| T-12 Object lifecycles | Task `proposed` to `confirmed`; agent run status (`completed`, `company_not_found`, `budget_exceeded`, `timed_out`) | Specified | [api-reference](../../api-reference.md) |
| T-13 Quality goals | Limits stated (8 steps, 180 s, 4 tool iterations, 0.45 floor); no service-level targets | Specified / Not measured | 03 NFR sheet |
| T-14 Cost-bearing dependencies | OpenRouter and Google API; estimated cost is 0.0 today because only free models are offered | Specified | [api-reference](../../api-reference.md) |
| T-15 Models, retrieval, agents | Central to the product | Specified | all stages |
| T-16 Deployment target | None documented | Specified (absence) | G-2 |
| T-17 Environments and releases | Local Docker only; branch and PR workflow, no release process documented | Specified (absence) | [project-history-reference](../../project-history-reference.md) |
| T-18 Decision records | Decisions live inside stage documents; there is no ADR folder | Specified (absence) | [docs index](../../README.md) |
| T-19 Terminology | Terms are explained in line in prose | Specified | [tech-stack](../../tech-stack.md) |

## 00.9 [ARCH] Gaps and conflicts in the source (G-n)

Why this matters: unstated facts are `TBD`, never inferred. This list is what the owner could settle.

| Id | Gap or conflict | Where |
| --- | --- | --- |
| G-1 | Stage 10 status: "planned, not started" versus complete. | [project-history-reference](../../project-history-reference.md) versus [docs index](../../README.md) |
| G-2 | No deployment target, hosting, or environment list is documented. | whole docs set |
| G-3 | `GET /api/v1/documents/vector-search-info` (Stage 3.a) is listed in the testing guide but not in the API reference, so its response shape is TBD. | [testing-guide](../../testing-guide.md) versus [api-reference](../../api-reference.md) |
| G-4 | Message length: the API reference says each message is at most 4,000 characters (1 to 12 messages), while the guardrail coverage map says "no message-length limit". | [api-reference](../../api-reference.md) versus [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e |
| G-5 | Tool list: Stage 9 and the tech stack name four tools; the Stage 10 flow also calls `get_recent_interactions`. Whether that is a fifth tool or an internal call is not stated. | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md); [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) |
| G-6 | Column lists are documented only for the fields shown in API examples; keys, types, constraints and the link between `documents` and companies are not stated. | [api-reference](../../api-reference.md) |
| G-7 | Retention for logs, Postgres tables, Qdrant and `.env` content is not stated (only the audit table). | 00.8 T-7 |
| G-8 | `/chat/rag` is not company-scoped by design; whether that is acceptable beyond synthetic data is not stated. | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e |
| G-9 | The "four chat routes" count: older sentences say "three chat routes"; the API reference lists four (`chat`, `rag`, `crm`, `tools`). The API reference is followed. | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md); [api-reference](../../api-reference.md) |
| G-10 | The agent endpoints and the model-written task `note` are described as scanned in Stage 10 but the coverage map (written before Stage 10) says the note is not scanned. Stage 10 says the note is output-scanned. Stage 10 is followed. | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e versus [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) |

## 00.10 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | `FR-n` numbering is this repository's own; the later-stage editions number theirs separately. No mapping is attempted. |
| A-2 | "Frozen" means this file records the documents as they were on `main` at the date above; it is not a design approval. |
| Q-1 | Settle G-1 to G-10 or accept them as known. Owner: product owner. |
| Q-2 | Is a deployment ever planned for v2? It decides when the "Later" documents in the [plan](01-architecture-document-plan.md) become due. |

Before sharing: confidentiality check, review assumptions, confirm classification label.
