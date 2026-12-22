# 01 Architecture document plan (the decision file)

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 · Audience: owner, Technical Architect, SRE, Security, AI, Product

[INDEX](../INDEX.md) · [Frozen specification](00-specification-frozen.md) · [Conventions](02-conventions-and-colour-legend.md) · [NFR sheet](03-nfr-sheet.md)

This file decides which architecture documents v2 needs and why. It works from the specification traits in [00.8](00-specification-frozen.md), not from code. Owners: TA = Technical Architect, SRE, SEC = Security, AI, PRD = Product.

Why this matters: effort goes only where a trait in the specification asks for it. A trait triggers a document; no trait, no document. The same rules can be reused on the next project.

## 01.1 [ARCH] Part A: decision rules (trait to document to owner)

| Spec trait | Architecture document it triggers | Kind | Owner |
| --- | --- | --- | --- |
| Users and external parties | C4 L1 context | Diagram | TA |
| More than one deployable or data store | C4 L2 containers | Diagram | TA |
| One container with several internal responsibilities that reviewers will ask about | C4 L3 components | Diagram | TA |
| Flows that cross three or more parties, or have failure paths that matter | Sequence diagrams | Diagram | TA |
| An object with a lifecycle and rules about moves | State machines | Diagram | TA |
| Persistent data | Data model (ERD) | Diagram | TA |
| Personal data present | PII register, data classification, retention | Non-diagram | SEC, TA |
| A deployment target | Deployment view | Diagram | TA, SRE |
| Untrusted input, external callers, or model-driven actions | Threat model with LLM-specific threats; data flow diagram with trust boundaries | Non-diagram, plus DFD | SEC |
| No authentication, or authentication introduced | Authentication and authorization design | Non-diagram | SEC |
| A contract shared with consumers | API and event contract summary | Non-diagram | TA |
| Quality goals that drive design | NFR sheet | Non-diagram | TA |
| Cost-bearing or rate-limited dependencies, or a deployment | Capacity and cost plan | Non-diagram | SRE |
| A service that must be operated | SLO/SLI sheet, runbooks, observability design | Non-diagram | SRE |
| Models, prompts, retrieval or agents | Evaluation and quality plan; model and prompt registry | Non-diagram | AI |
| Stored data that must survive failure | Disaster recovery | Non-diagram | SRE |
| More than one environment or a release process | Release and environment plan | Non-diagram | SRE |
| Many decisions over time | ADR index | Non-diagram | TA |
| Words that different people use differently | Glossary | Non-diagram | PRD |
| Open uncertainties with impact | Risk register | Non-diagram | TA, PRD |
| Requirements that must be checked against design | Traceability matrix | Non-diagram | TA |
| Secrets used by the system | Secrets management and rotation | Non-diagram | SEC, SRE |

## 01.2 [ARCH] Part B: decision for this project

Why this matters: each line says whether to spend effort now, later, or never, and which trait justifies it.

Legend: **Required now** (written in this change), **Required later** (with its trigger), **Not needed** (with the reason). Trait ids refer to [00.8](00-specification-frozen.md).

| Candidate | Decision | Reason (trait, source) | Where |
| --- | --- | --- | --- |
| C4 L1 context | Required now | T-1, T-3: a developer and three external parties (Ollama, OpenRouter, Google embeddings) | [10.1](../diagrams/10-c4-context-container-component.md) |
| C4 L2 containers | Required now | T-4: web app, API, MCP subprocess, Postgres, Qdrant, Ollama | [10.2](../diagrams/10-c4-context-container-component.md) |
| C4 L3 components (API) | Required now | The API holds routing, guards, retrieval, provider layer, MCP, agent; the stage documents name these modules and reviewers ask how they connect | [10.3](../diagrams/10-c4-context-container-component.md) |
| Sequence diagrams | Required now | T-11: grounded chat with fallback and guards; tool call with confirm rule; agent recommend then confirm | [11](../diagrams/11-sequence-diagrams.md) |
| Data model (ERD) | Required now | T-5: the documents list entities and API fields; column detail is TBD (G-6) and marked | [12](../diagrams/12-data-model.md) |
| NFR sheet | Required now | T-13: limits exist and drive behaviour (fallback, step budget, similarity floor); no targets yet, so proposals are labelled | [03](03-nfr-sheet.md) |
| Threat model with LLM-specific threats | Required now | T-2, T-8, T-9: untrusted text reaches models, a model can propose a write, no authentication | [04](04-threat-model-llm.md) |
| Data classification and retention | Required now | T-6, T-7: personal data fields (synthetic) and one retention rule; data also leaves the machine to Google and OpenRouter | [05](05-data-classification-and-retention.md) |
| State machines | Required later | T-12: two small lifecycles (task `proposed` to `confirmed`; agent run status). Both are fully described by tables in the stage documents and covered in sequence 11.2 and 11.3. Trigger: a second write tool, or a paused or resumable run | n/a |
| DFD with trust boundaries | Required later | Trigger: authentication is designed, or any deployment, or the stack is exposed beyond localhost (T-2, T-16). Today everything runs on one machine | planned, next free diagram number |
| Deployment view | Required later | Trigger: first deployment target. None is documented (T-16, G-2) | planned |
| Authentication and authorization design (SEC) | Required later | Trigger: any non-synthetic data or shared use. Deferred in [07](../../part-3-trust-safety/07-production-concerns.md) | Mentioned (C) |
| Secrets management and rotation (SEC, SRE) | Required later | Three API keys and a database URL are named; no process is documented. Trigger: deployment or a second developer | Mentioned (C) |
| Evaluation and quality plan (AI) | Required later | T-15: evidence exists in [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md), [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.a and 8.d; a consolidating plan is next, owner AI | Mentioned (C) |
| Model and prompt registry (AI) | Required later | Trigger: a second person changes prompts or models, or paid models are enabled (T-14) | Mentioned (C) |
| SLO/SLI sheet, runbooks, capacity and cost plan | Required later | Trigger: a deployment or a paid model. Local troubleshooting exists in [v2-startup-troubleshooting](../../v2-startup-troubleshooting.md) | Mentioned (C) |
| Risk register | Required later | Trigger: before real data or a deployment; risks now live in "limits" sections of stage documents (owner TA with PRD) | Mentioned (C) |
| Traceability matrix | Required later (partial now) | Delivered as "traces to" columns in 03, 04 and the diagram tables; a standalone matrix is later | n/a |
| API and event contract summary | Not needed | [api-reference](../../api-reference.md) is the contract and is already per-endpoint; live Swagger at `/docs` ([testing-guide](../../testing-guide.md)). No events exist | n/a |
| ADR index | Not needed | T-18: no ADR folder; decisions sit in stage documents ("Scope actually built"). Creating ADRs retroactively would be inventing history | n/a |
| Glossary | Not needed | T-19: terms are explained in line in prose | n/a |
| Disaster recovery | Not needed | Data is synthetic and re-creatable from seed data and re-ingestion ([01](../../part-1-foundations/01-foundation.md), [api-reference](../../api-reference.md)). Revisit with real data | n/a |
| Release and environment plan | Not needed | T-17: one environment, local Docker. Revisit when a deployment exists | n/a |
| Observability design | Not needed | Log lines and audit tables exist ([08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e Monitoring); no dashboards or alerting are specified. Revisit with a deployment | n/a |
| Approach comparison architecture | Not needed | Not a v2 trait: one implementation per module. (It exists in `customer-compass-v3-java`.) | n/a |

## 01.3 [ARCH] Part C: mentioned-only documents (not written here)

Why this matters: these belong to other owners. Naming them keeps the picture complete without pretending to write them.

| Owner | Document | Trigger to write it | Tag |
| --- | --- | --- | --- |
| SRE | SLO/SLI sheet | Deployment, or a paid model | [SRE] |
| SRE | Runbooks | Deployment. A developer-level troubleshooting guide exists | [SRE] |
| SRE | Capacity and cost plan | Paid models or a deployment; today estimated cost is 0.0 | [SRE] |
| SRE | Release and environment plan | A second environment | [SRE] |
| SRE | Disaster recovery | Real data | [SRE] |
| Security | Authentication and authorization design | Any non-synthetic data or shared use | [ARCH] |
| Security | Secrets management and rotation | Deployment or a second developer | [SRE] |
| Security | Data flow diagram with trust boundaries (next free diagram number, 13) | Authentication or deployment | [ARCH] |
| AI | Evaluation and quality plan | Next, once the owner agrees to consolidate | [AI] |
| AI | Model and prompt registry | A second person changes prompts or models | [AI] |
| Product | Risk register (with TA) | Before real data | [APP] |
| Product | Glossary | Not needed unless terms diverge | [APP] |

## 01.4 [ARCH] Part D: what this change wrote

Why this matters: a reviewer can check the pull request against this list.

| Number | File | Decision row |
| --- | --- | --- |
| n/a | [INDEX](../INDEX.md) | catalogue, stage and versioning note, numbering rule |
| 00 | [00-specification-frozen.md](00-specification-frozen.md) | baseline, `FR-n`, traits, gaps |
| 01 | this file | decisions |
| 02 | [02-conventions-and-colour-legend.md](02-conventions-and-colour-legend.md) | tags, colours, evidence wording |
| 03 | [03-nfr-sheet.md](03-nfr-sheet.md) | NFR sheet |
| 04 | [04-threat-model-llm.md](04-threat-model-llm.md) | threat model |
| 05 | [05-data-classification-and-retention.md](05-data-classification-and-retention.md) | data classification |
| 10 | [10-c4-context-container-component.md](../diagrams/10-c4-context-container-component.md) | C4 L1, L2, L3 |
| 11 | [11-sequence-diagrams.md](../diagrams/11-sequence-diagrams.md) | three sequences |
| 12 | [12-data-model.md](../diagrams/12-data-model.md) | ERD |

Existing documents are not moved or edited. The new folder `docs/architecture/` sits next to the existing file `docs/architecture.md`; they do not clash (a file and a folder with different names), and the file stays the system overview.

Diagram checks: every Mermaid block in documents 10, 11 and 12 was rendered with `@mermaid-js/mermaid-cli` before commit (7 blocks: three in 10, three in 11, one in 12; all rendered without a syntax error). Relative links were checked to resolve. No source-code path is cited as authority; where a document names a module (for example `app/guardrails/`) it is repeating what a stage document says.

## 01.5 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | The decisions assume v2 stays a local learning project. Any deployment moves several "later" items to "now" (see Q-1 in [00](00-specification-frozen.md)). |
| A-2 | State machines are deferred, not rejected; a reviewer who wants them can ask for them next; they would take the next free diagram number. |
| Q-1 | Should the evaluation and quality plan (AI) be the next change? The evidence is already in the repository. |
| Q-2 | Is the retroactive ADR index really not wanted? It is the item most often asked for. |

Before sharing: confidentiality check, review assumptions, confirm classification label.
