# 04 Threat model with LLM-specific threats

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 · Audience: owner, Security, Technical Architect, AI

[INDEX](../INDEX.md) · [Frozen specification](00-specification-frozen.md) · [NFR sheet](03-nfr-sheet.md) · [Data classification](05-data-classification-and-retention.md) · [Sequences](../diagrams/11-sequence-diagrams.md)

Why this matters: untrusted text reaches the models, a model can propose a write, and the system has no authentication. This is the one place that lists what could go wrong, what the documents say already stands in the way, and what is left. It is a text threat model made from the stage documents; it is not a penetration test and no attack was tried by the author.

Evidence words ([02.6](02-conventions-and-colour-legend.md)): **Specified**, **Reported**, **Not measured**. A control marked Specified is a documented design, not proof it holds.

## 04.1 [ARCH] Assets, actors and boundaries

Why this matters: a threat needs something worth protecting and someone who could reach it.

| Item | What it is | Source |
| --- | --- | --- |
| Assets | CRM records (synthetic), ingested documents, the system prompts, API keys (`GOOGLE_API_KEY`, `OPENROUTER_API_KEY`) and `DATABASE_URL`, the `tasks` table, the audit tables | [00.6](00-specification-frozen.md); [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |
| Actors | The developer-owner (trusted). Authors of documents, emails and support tickets whose text is ingested (untrusted). Hosted model providers (third parties). Anyone who can reach port 8001 on the host (no authentication, TM-9) | [00.4](00-specification-frozen.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) |
| Boundaries that exist | Browser to API (HTTP, localhost); API to model providers (Ollama local, OpenRouter and Google over the internet); API to MCP subprocess (stdio); API to Postgres and Qdrant (compose network) | [architecture](../../architecture.md) |
| Trust boundary diagram | Not written; planned as a data flow diagram when authentication or a deployment appears ([plan](01-architecture-document-plan.md)) | n/a |

## 04.2 [AI] Threat register

Why this matters: each line has an id so other documents can point to it.

| Id | Threat | How it could happen | Control the documents specify | Residual gap (Specified) | Evidence | Traces to |
| --- | --- | --- | --- | --- | --- | --- |
| TM-1 | Direct prompt injection | A user message says to ignore instructions or reveal the system prompt. | Rule scan with in-place redaction on all chat routes; optional LLM classifier (`GUARD_MODE`); `guardrail` object and UI tag. | Rules are brittle: 5 of 15 paraphrase or obfuscation attacks missed in the fixture. No multi-turn, encoded or non-English cases. | Reported (one run, small set, 8.a and 8.d) | FR-9, NFR-11 |
| TM-2 | Indirect prompt injection through a document | A planted instruction sits in an ingested document and is retrieved. | Each retrieved chunk is scanned and redacted before prompting; context wrapped in `<untrusted_context>` and the system prompt says it is data, not instructions. | Documents are scanned at query time, not at ingestion. Citations show the original, unredacted text. | Reported (manual live check in 08) | FR-9, 11.1 |
| TM-3 | Cross-customer data leakage | A question tries to list another company's data, or retrieval crosses companies. | CRM-mode retrieval filtered by company; output scan flags other company names on `/chat/crm` when scoped; exfiltration phrasing is a rule category. | `/chat/rag` has no company scoping. The output check runs only on `/chat/crm` with a scoped company. | Specified; isolation checks exist in the promptfoo suite, results not cited here | FR-6, NFR-3, G-8 |
| TM-4 | Leak of system prompt or jailbreak compliance in the answer | The model repeats its instructions or the delimiters, or complies with "DAN mode". | Output scan on all four chat routes redacts `system_prompt_leak`, `jailbreak_compliance`, `cross_customer_leak`. | Narrow patterns; no groundedness or PII redaction on output. | Specified | FR-10 |
| TM-5 | Unauthorised or model-forged write (tool abuse) | The model, or an injected instruction, claims a confirmation and creates a task. | `create_followup_task` proposes first; the route overwrites any `confirm` the model supplies, using the user's own latest message; the model must call the tool a second time; company must resolve to a real company. | Confirmation is an affirmative-keyword check on the user's message: how robust it is to ambiguous wording is TBD. Only one write tool, so no per-tool permissions or per-session action caps. | Specified; the earlier bug Reported as fixed | FR-12, NFR-4, 11.2 |
| TM-6 | Injection through tool results or stored CRM text | Interaction summaries or document text returned by a tool carry instructions. | Tool results are scanned and wrapped as untrusted before returning to the model; flagged events recorded; agent evidence is wrapped as untrusted. | Injection hidden in stored CRM or document text is unit-tested, not live-tested; `GUARD_MODE=both` not tried in the agent. | Reported ([10](../../part-4-autonomy-protocols/10-agentic-assistant.md) limits) | FR-11, FR-14 |
| TM-7 | Agent overreach or runaway | The multi-agent flow loops, runs long, or writes without a human. | Order set by code, not by an agent; 8 steps, 180 s, 1 revision; `/agent/recommend` never writes; only `/agent/confirm` with `confirm: true` writes; decline writes nothing; citations to missing evidence rejected in code; Reviewer fails closed. | Quality of recommendations only spot-checked on a 3B model; no evaluation set. | Specified; limits Reported on a few runs | FR-14, FR-15, NFR-6 |
| TM-8 | Poisoned data stored by the model (task note) | A model-written `note` carries hostile text that is later shown or reused. | Agent path: action, rationale and note are output-scanned; the note is capped at 300 characters. | The coverage map (written before Stage 10) says a model-written note on the tool route is stored without a scan; tool-argument scanning before writes is a later sub-stage (8.f, none started). Conflict recorded as G-10. | Specified (conflicting) | G-10 |
| TM-9 | No authentication or authorization | Anyone who can reach the API can read all records and the audit logs, and trigger writes via the confirm path. | None. Deferred in Stage 7. Synthetic data only. | Whole API is open on the host; binding to localhost vs the network is TBD. | Specified (absence) | NFR-19 |
| TM-10 | Secret exposure | Keys sit in `.env`; the MCP subprocess is started with the full parent environment (needed because the default stdio allowlist strips keys); keys could reach logs or the repository. | An `.env.example` file is named as the template for local keys ([tech-stack](../../tech-stack.md)). | No secrets process documented (rotation, scope). The subprocess receives every parent variable. | Specified | 05, 11.2 |
| TM-11 | Data leaves the machine | Embeddings always go to Google; cloud mode sends the question and retrieved text to OpenRouter; automatic fallback from `ollama` to `cloud` sends text to OpenRouter although the user chose local. | Visible: the `usage` object and an orange UI line state the provider that answered and that fallback was used. | There is no switch to disable fallback or cloud documented; fallback happens after the request chose local, so the visibility is after the fact. Acceptable only while data is synthetic. | Specified | NFR-1, NFR-14, 05, 11.1 |
| TM-12 | Abuse, denial of service, cost | Unlimited requests, long agent runs, or paid models selected. | Agent and tool bounds; paid models listed but disabled in the UI; estimated cost 0.0. | No rate limiting. Paid model selection by direct API call is not stated either way (TBD). | Specified (absence) | NFR-14, NFR-19 |
| TM-13 | Weak or lost audit trail | A detection or tool call is not recorded, or evidence is deleted. | Every detection and tool call is logged; audit tables are queryable. | A write failure to the audit table is logged but never fails the request, so an event can be lost; rows older than 90 days are purged; excerpts are the matched phrase only (max 120 characters). | Specified | NFR-10 |
| TM-14 | Guard bypass or guard failure | Paraphrase, leetspeak, other languages, or a classifier outage. | Defence in depth: rules plus delimiting plus output scan plus action controls. | The LLM classifier fails open. No runtime groundedness check. | Reported (8.d, 8.e) | NFR-11, NFR-12 |
| TM-15 | Untrusted hosted model | A free-tier model changes behaviour or is replaced without notice. | Model chosen per request from a live list; fallback available. | No model registry or pinning; free slugs change often (noted in testing). | Reported ([10](../../part-4-autonomy-protocols/10-agentic-assistant.md)) | NFR-14 |

## 04.3 [AI] What stands between an attacker and a write

Why this matters: the write is the highest-impact action; this is the chain, in order, from the documents.

1. Input scan and redaction of the user message ([08](../../part-3-trust-safety/08-prompt-injection-guardrails.md)).
2. Retrieved and tool text scanned and wrapped as untrusted (TM-2, TM-6).
3. The model can only ask for a tool; the route validates the company and caps iterations at 4 (NFR-5).
4. The route, not the model, decides `confirm` from the user's own message (TM-5).
5. Agent path: separate endpoint, `confirm: true` required, task created through the same audited tool (TM-7).
6. Every call is written to `tool_audit_log` (TM-13).

Weak links named above: the keyword check (step 4), the unscanned note on the tool route (TM-8), and no authentication in front of everything (TM-9).

## 04.4 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | Everything here is a statement of the documents, read as design. No test was run, no attack tried. |
| A-2 | Threat ids are this repository's; the later-stage editions number theirs separately. |
| Q-1 | Is the API reachable only from localhost? It decides how serious TM-9 is today. |
| Q-2 | Should the fallback from `ollama` to `cloud` be switchable (TM-11)? Owner and Security. |
| Q-3 | Which of the 8.f sub-stages (ingestion scan, scoping `/chat/rag`, tool-argument scan) should come first? |

Before sharing: confidentiality check, review assumptions, confirm classification label.
