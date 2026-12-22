# 10 C4 views: context, containers, components

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 · Audience: owner, Technical Architect, SRE, Security, AI

[INDEX](../INDEX.md) · [Frozen specification](../non-diagrams/00-specification-frozen.md) · [Sequences](11-sequence-diagrams.md) · [Data model](12-data-model.md) · [Conventions](../non-diagrams/02-conventions-and-colour-legend.md)

Why this matters: three zoom levels of the same system so a reviewer can find who talks to whom without reading ten stage documents. They restate [architecture.md](../../architecture.md) and [00.5](../non-diagrams/00-specification-frozen.md) in the folder's notation; where they differ, the older document is not changed and the difference is a question below. Module names are those the stage documents give; no source file was read.

Legend (all three diagrams): blue `[APP]` business, green `[SRE]` operations, purple `[AI]` models and agents, amber `[ARCH]` structure, grey people and external parties.

## 10.1 [ARCH] Level 1: system context

Why this matters: shows what is inside the system boundary and which outside parties receive data (see [05.3](../non-diagrams/05-data-classification-and-retention.md)).

```mermaid
flowchart LR
  dev["Developer-owner<br/>person: runs the stack, uses the UI and curl"]
  cc["Customer Compass v2<br/>system: CRM dashboard, grounded chat, tools, follow-up agent"]
  ollama["Ollama<br/>external, local container: generating model qwen2.5:3b"]
  or["OpenRouter<br/>external, internet: hosted generating models"]
  goog["Google Gemini embeddings<br/>external, internet: gemini-embedding-001"]
  pf["promptfoo<br/>external tool: sends test questions, grades answers"]

  dev -->|"R1 uses via browser and HTTP"| cc
  cc -->|"R2 prompts (default)"| ollama
  cc -->|"R3 prompts (cloud or fallback)"| or
  cc -->|"R4 text to embed (always)"| goog
  pf -->|"R5 calls the live API"| cc
  dev -->|"R6 runs evaluations"| pf

  classDef app fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef sre fill:#dcfce7,stroke:#15803d,color:#111827
  classDef ai fill:#f3e8ff,stroke:#7e22ce,color:#111827
  classDef arch fill:#fef3c7,stroke:#b45309,color:#111827
  classDef neutral fill:#f3f4f6,stroke:#6b7280,color:#111827
  class dev,ollama,or,goog,pf neutral
  class cc app
```

| Rel | Meaning | Traces to | Source |
| --- | --- | --- | --- |
| R1 | The developer uses the web app and curl | FR-17 | [testing-guide](../../testing-guide.md) |
| R2 | Default generation is local | FR-5 | [architecture](../../architecture.md) |
| R3 | Cloud generation by choice, or automatic fallback | FR-5, FR-8 | [07](../../part-3-trust-safety/07-production-concerns.md) |
| R4 | Embeddings always come from Google | FR-3, FR-4 | [tech-stack](../../tech-stack.md) |
| R5, R6 | Evaluation over the live HTTP API | FR-7 | [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md) |

## 10.2 [ARCH] Level 2: containers

Why this matters: the deployable parts and data stores, with their documented ports.

```mermaid
flowchart TB
  dev["Developer-owner<br/>person"]

  subgraph host["Developer machine: Docker Compose services plus npm dev server"]
    web["Web app<br/>React, Vite, TypeScript, :5173<br/>dashboard, chat, agent panel"]
    api["API<br/>FastAPI, Python, :8001<br/>routing, guards, provider layer, agent"]
    mcp["MCP server<br/>stdio subprocess of the API<br/>4 tools named in Stage 9"]
    pg[("PostgreSQL 17, :5432<br/>CRM tables, documents, ingestion_runs,<br/>tasks, tool_audit_log, security_audit_log")]
    qd[("Qdrant, :6333 / :6334<br/>collection document_chunks")]
    ol["Ollama, host :11435, container :11434<br/>qwen2.5:3b, judge qwen2.5:7b"]
  end

  or["OpenRouter<br/>external"]
  goog["Google embeddings<br/>external"]

  dev -->|"R1 browser"| web
  web -->|"R2 JSON over HTTP"| api
  api -->|"R3 SQL, connection pool"| pg
  api -->|"R4 vectors and payload filter"| qd
  api -->|"R5 generate"| ol
  api -->|"R6 generate, cloud or fallback"| or
  api -->|"R7 embed"| goog
  api -->|"R8 spawn per chat turn, stdio"| mcp
  mcp -->|"R9 SQL and retrieval"| pg
  mcp -->|"R10 search_documents"| qd

  classDef app fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef sre fill:#dcfce7,stroke:#15803d,color:#111827
  classDef ai fill:#f3e8ff,stroke:#7e22ce,color:#111827
  classDef arch fill:#fef3c7,stroke:#b45309,color:#111827
  classDef neutral fill:#f3f4f6,stroke:#6b7280,color:#111827
  class dev,or,goog neutral
  class web,pg app
  class api,mcp arch
  class qd,ol ai
```

| Rel | Meaning | Traces to | Source |
| --- | --- | --- | --- |
| R1, R2 | The UI never touches the database; the API owns queries | FR-1, FR-17 | [01](../../part-1-foundations/01-foundation.md) |
| R3 | Relational data and both audit tables | FR-1, FR-10, FR-12 | [architecture](../../architecture.md) |
| R4 | Chunk vectors; company filter for CRM mode | FR-4, FR-6 | [architecture](../../architecture.md) |
| R5, R6 | Per-request provider choice, one fallback | FR-5, FR-8 | [07](../../part-3-trust-safety/07-production-concerns.md) |
| R7 | Embeddings at ingest and at query | FR-3, FR-4 | [tech-stack](../../tech-stack.md) |
| R8 to R10 | MCP server is a separate process started per turn with the full parent environment; its tools reuse the CRM query and retrieval modules | FR-11 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |

Not shown because the documents do not say: the Postgres image is `pgvector/pgvector:pg17` but its vector type is unused ([architecture](../../architecture.md)); which compose services start the web app (it is started with `npm run dev`, not by compose, [testing-guide](../../testing-guide.md)); what an in-network name for the MCP server is (none, it is a subprocess). Container colours: Postgres is `[APP]` (the CRM), the API and MCP server are `[ARCH]`, Qdrant and Ollama are `[AI]`; this is a reading choice, written once here.

## 10.3 [ARCH] Level 3: components of the API

Why this matters: the API is where the guard, provider, retrieval and agent responsibilities meet. This is how the stage documents say they connect.

```mermaid
flowchart TB
  web["Web app<br/>caller"]

  subgraph api["API container: apps/api-py"]
    routes["HTTP routes<br/>health, companies, chat x4, documents,<br/>llm/models, tasks, audit logs, agent"]
    router["Query router<br/>keyword classifier: facts, documents or both"]
    crm["CRM queries<br/>structured facts from SQL"]
    rag["Retrieval<br/>chunking, embeddings client, Qdrant client,<br/>similarity floor 0.45, company filter"]
    prov["Provider layer<br/>dispatch, one fallback, usage telemetry"]
    cloud["Cloud client<br/>OpenRouter, price map"]
    olc["Ollama client"]
    guard["Guardrails<br/>prompt guard, output scan, audit writer,<br/>optional LLM classifier"]
    mcpc["MCP client and tools<br/>tool loop max 4, confirm gate, tool audit"]
    agent["Agent workflow<br/>Analyst, Reviewer, Task Drafter,<br/>code-set order, budget, trace"]
    db["DB pool<br/>asyncpg"]
  end

  pg[("Postgres")]
  qd[("Qdrant")]
  ext["Ollama, OpenRouter,<br/>Google embeddings"]

  web -->|"R1"| routes
  routes -->|"R2 crm mode"| router
  router -->|"R3"| crm
  router -->|"R4"| rag
  routes -->|"R5 rag mode"| rag
  routes -->|"R6 every chat route"| guard
  routes -->|"R7 generate"| prov
  prov --> cloud
  prov --> olc
  cloud --> ext
  olc --> ext
  rag --> qd
  rag -->|"R8 embed"| ext
  crm --> db
  routes -->|"R9 tools mode"| mcpc
  mcpc -->|"R10 reuses"| crm
  mcpc -->|"R11 reuses"| rag
  routes -->|"R12 agent endpoints"| agent
  agent -->|"R13 reuses tools"| mcpc
  agent --> guard
  agent --> prov
  guard -->|"R14 audit rows"| db
  mcpc -->|"R15 audit rows, tasks"| db
  db --> pg

  classDef app fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef sre fill:#dcfce7,stroke:#15803d,color:#111827
  classDef ai fill:#f3e8ff,stroke:#7e22ce,color:#111827
  classDef arch fill:#fef3c7,stroke:#b45309,color:#111827
  classDef neutral fill:#f3f4f6,stroke:#6b7280,color:#111827
  class web,ext neutral
  class routes,db arch
  class router,rag,prov,cloud,olc,guard,mcpc,agent ai
  class crm,pg app
  class qd ai
```

| Rel | Meaning | Traces to | Source |
| --- | --- | --- | --- |
| R2 to R4 | CRM mode: router picks facts, documents or both, and scopes retrieval to the named company | FR-6 | [architecture](../../architecture.md) |
| R6 | Input, document, tool and output scans on all four chat routes; guard events reach `security_audit_log` | FR-9, FR-10 | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) |
| R7 | Generation is timed, usage extracted, one retry on the other provider | FR-8 | [07](../../part-3-trust-safety/07-production-concerns.md) |
| R10, R11 | MCP tools wrap existing CRM and retrieval modules; no duplicated logic | FR-11 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |
| R12, R13 | The agent reuses Stage 9 tools and Stage 5 queries; no separate write mechanism | FR-14, FR-15 | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md); [agent-boundaries](../../agent-boundaries.md) |

The module names in the diagram boxes come from [architecture.md](../../architecture.md) and the stage documents (`app/chat/router.py`, `app/crm/queries.py`, `app/rag/`, `app/llm/`, `app/guardrails/`, `app/mcp/`, `app/agent/`). They are repeated as the documents state them, not as an inspection of the code. Component colours follow 10.2's reading: the model-facing mechanisms are `[AI]`.

## 10.4 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | Components are those the documents name. A component that exists only in code is absent here, by design. |
| A-2 | R8 in 10.3 shows embedding calls from retrieval; whether tool-mode `search_documents` embeds through the same client is taken from "no retrieval logic is duplicated" ([09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md)). |
| Q-1 | The Stage 10 flow uses `get_recent_interactions` (G-5). If it is a fifth tool, update 10.2's "4 tools". |
| Q-2 | [architecture.md](../../architecture.md) shows the route list without `security-audit-log`; the API reference has it. Owner to decide whether to edit the older file (this change does not). |

Before sharing: confidentiality check, review assumptions, confirm classification label.
