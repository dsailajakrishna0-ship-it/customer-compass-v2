# Architecture documents: index

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 · Audience: owner, Technical Architect, SRE, Security, AI, Product

This folder holds the Technical Architect documents of the v2 stage of Customer Compass. They start from a frozen baseline of what the existing documents say v2 is ([00](non-diagrams/00-specification-frozen.md)), and that baseline decides which documents exist ([01 plan](non-diagrams/01-architecture-document-plan.md)). Existing documents are not moved or edited; this index links to them.

Why this matters: one page to find every architecture document, see who owns it, and see which are written, planned or only mentioned.

Editable draw.io copies of the Mermaid diagrams: [drawio/README.md](drawio/README.md).

## Stage and versioning note

v2 is the **earlier stage** of the product: Python (FastAPI) backend, React web app, Postgres, Qdrant, Ollama and OpenRouter, built in ten stages. The later stages are the repositories `customer-compass-v3` (Python) and `customer-compass-v3-java` (Java). Both already carry a `docs/architecture/` folder on their `main`. This folder follows their layout, numbering and conventions ([02](non-diagrams/02-conventions-and-colour-legend.md)) but contains only what v2's own documents support. Nothing from v3 or v3-java is copied or treated as specified for v2.

## Folder and file naming

`docs/architecture.md` (an existing file, the system overview) and `docs/architecture/` (this new folder) sit side by side. They do not clash, because a file and a folder have different names on disk, but the names are similar. Rule: the file is the older overview and stays unchanged; the folder is the numbered document set. When this index says "architecture", it means the folder.

## How to read

1. [00 Frozen specification](non-diagrams/00-specification-frozen.md): what the documents say v2 is.
2. [01 Document plan](non-diagrams/01-architecture-document-plan.md): why these documents and not others.
3. [10 C4 views](diagrams/10-c4-context-container-component.md), then [11 sequences](diagrams/11-sequence-diagrams.md), then [12 data model](diagrams/12-data-model.md).
4. [03 NFR sheet](non-diagrams/03-nfr-sheet.md), [04 threat model](non-diagrams/04-threat-model-llm.md), [05 data classification](non-diagrams/05-data-classification-and-retention.md).

Legend of tags and colours: [02 Conventions](non-diagrams/02-conventions-and-colour-legend.md). Tags: `[APP]` business domain, `[SRE]` what on-call watches, `[AI]` models and agents, `[ARCH]` structure and contracts. No coloured-square term code was found in this repository's prose, so none is defined or changed here.

## Numbering rule

`NN` is a document and `NN.M` a section or diagram. Non-diagrams use 00 to 09, diagrams 10 to 19. Numbers are never reused; a withdrawn item is marked withdrawn. Next free: non-diagram **06**, diagram **13**. Ids: `FR-n` ([00](non-diagrams/00-specification-frozen.md)), `G-n` gaps (00.9), `NFR-n` ([03](non-diagrams/03-nfr-sheet.md)), `TM-n` ([04](non-diagrams/04-threat-model-llm.md)), `DC-n` ([05](non-diagrams/05-data-classification-and-retention.md)).

## Catalogue

Status: **Written** (in this folder), **Planned** (decided, trigger named in the plan), **Mentioned** (belongs to another owner, not written).

### Technical Architect

| Id | Document | Tag | Status |
| --- | --- | --- | --- |
| 00 | [Frozen specification, v2 baseline](non-diagrams/00-specification-frozen.md) | [ARCH] | Written |
| 01 | [Architecture document plan](non-diagrams/01-architecture-document-plan.md) | [ARCH] | Written |
| 02 | [Conventions and colour legend](non-diagrams/02-conventions-and-colour-legend.md) | [ARCH] | Written |
| 03 | [NFR sheet](non-diagrams/03-nfr-sheet.md) | [ARCH] | Written |
| 10 | [C4 context, containers, components](diagrams/10-c4-context-container-component.md) (10.1 to 10.3) | [ARCH] | Written |
| 11 | [Sequence diagrams](diagrams/11-sequence-diagrams.md) (11.1 grounded chat, 11.2 tools, 11.3 agent) | [AI] | Written |
| 12 | [Data model](diagrams/12-data-model.md) | [ARCH] | Written |
| n/a | State machines (task status, agent run status) | [ARCH] | Planned (trigger: a second write tool or a resumable run) |
| 13 | DFD with trust boundaries | [ARCH] | Planned (trigger: authentication or deployment) |
| n/a | Deployment view | [ARCH] | Planned (trigger: first deployment) |
| n/a | Standalone traceability matrix | [ARCH] | Planned; "traces to" columns exist in 03, 04, 10, 11 |
| n/a | Risk register | [ARCH] | Mentioned (TA with Product) |
| n/a | ADR index | [ARCH] | Not needed: no ADR folder exists ([plan](non-diagrams/01-architecture-document-plan.md)) |

### Security

| Id | Document | Tag | Status |
| --- | --- | --- | --- |
| 04 | [Threat model with LLM-specific threats](non-diagrams/04-threat-model-llm.md) | [ARCH] | Written |
| 05 | [Data classification and retention](non-diagrams/05-data-classification-and-retention.md) | [ARCH] | Written (proposal labels) |
| n/a | Authentication and authorization design | [ARCH] | Mentioned |
| n/a | Secrets management and rotation | [SRE] | Mentioned |

### SRE

| Id | Document | Tag | Status |
| --- | --- | --- | --- |
| n/a | SLO/SLI sheet, runbooks, capacity and cost plan | [SRE] | Mentioned |
| n/a | Release and environment plan, disaster recovery | [SRE] | Mentioned (not needed until a deployment or real data) |

### AI

| Id | Document | Tag | Status |
| --- | --- | --- | --- |
| n/a | Evaluation and quality plan | [AI] | Mentioned (evidence in [06](../part-2-grounded-intelligence/06-retrieval-evaluation.md) and [08](../part-3-trust-safety/08-prompt-injection-guardrails.md)) |
| n/a | Model and prompt registry | [AI] | Mentioned |

### Product

| Id | Document | Tag | Status |
| --- | --- | --- | --- |
| n/a | Glossary | [APP] | Not needed: terms are explained in line |

## Existing documents this folder builds on (unchanged)

| Document | Used for |
| --- | --- |
| [README](../../README.md) and [docs index](../README.md) | Stage list, baseline stack, purpose |
| [architecture.md](../architecture.md) | System overview and request flow (the older file) |
| [tech-stack.md](../tech-stack.md) | Technology per capability, alternatives |
| [agent-boundaries.md](../agent-boundaries.md) | Which pattern for which question |
| [api-reference.md](../api-reference.md) | The HTTP contract |
| [Stage documents, Parts I to IV](../README.md) | Requirements and design rules per stage |
| [project-history-reference.md](../project-history-reference.md) | How the project got here (one conflict: G-1) |
| [testing-guide.md](../testing-guide.md) | Ports, commands, observed behaviour |

## Versions by stage

If a stage changes, update the listed documents and bump their version.

| Stage | Name | Documents affected |
| --- | --- | --- |
| 1 | CRM foundation | 00, 10.2, 12 |
| 2 | First local LLM chat | 00, 11.1 (provider call) |
| 3 | Basic RAG | 00, 10.3, 11.1, 12, 05 |
| 4 | Cloud LLM provider | 00, 10.1, 05 (F-2), 04 (TM-11) |
| 5 | Realistic CRM RAG | 10.3, 03 (NFR-3), 04 (TM-3) |
| 6 | Retrieval evaluation | 03 (NFR-2, NFR-18) |
| 7 | Production concerns | 03 (NFR-1, NFR-9), 11.1, 04 (TM-11, TM-12) |
| 8 | Prompt-injection guardrails | 04, 03 (NFR-10, NFR-11), 11.1, 12 (audit table) |
| 9 | Tool calling via MCP | 10.2, 10.3, 11.2, 04 (TM-5, TM-6, TM-10), 12 |
| 10 | Agentic assistant | 10.3, 11.3, 03 (NFR-6, NFR-7, NFR-12), 04 (TM-7, TM-8) |

## Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | Status "Planned" and "Mentioned" are decisions in the plan, not commitments. |
| Q-1 | Which "Planned" or "Mentioned" document should follow? The plan suggests the AI evaluation and quality plan. |
| Q-2 | G-1 to G-10 in [00.9](non-diagrams/00-specification-frozen.md) are for the owner to settle or accept. |

Before sharing: confidentiality check, review assumptions, confirm classification label.
