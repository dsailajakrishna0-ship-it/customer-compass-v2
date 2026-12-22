# 03 NFR sheet

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 · Audience: owner, Technical Architect, SRE, Security, AI

[INDEX](../INDEX.md) · [Frozen specification](00-specification-frozen.md) · [Document plan](01-architecture-document-plan.md) · [Threat model](04-threat-model-llm.md)

Why this matters: quality goals decide design more often than features do. This sheet lists the ones the existing documents state or imply, says how much evidence there is for each, and keeps proposals apart from facts. Evidence wording is defined in [02.6](02-conventions-and-colour-legend.md): **Specified** (a document says it is designed so), **Reported** (a document reports a manual run, cited), **Not measured**. Nothing here says a test passes or that anything was run by the author of this file.

## 03.1 [ARCH] Requirements

Tags: `[APP]` business behaviour, `[SRE]` operations, `[AI]` model and retrieval quality, `[ARCH]` structure and safety mechanisms.

| Id | Tag | Quality | Requirement or limit | Evidence | Source | Traces to |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-1 | [SRE] | Resilience | If the requested provider (`ollama` or `cloud`) fails, retry once on the other; a request fails (503) only when both fail. The fallback is flagged in `usage.fallbackUsed` and `usage.fallbackFrom`, not silent. | Specified; the forced-failure check is described as a manual step, no result recorded | [07](../../part-3-trust-safety/07-production-concerns.md); [api-reference](../../api-reference.md) | FR-8, 11.1 |
| NFR-2 | [AI] | Grounding | Retrieval drops chunks below `MIN_SIMILARITY` 0.45 (raised from 0.3 after sampling scores); an empty result returns a fixed message and makes no model call. | Specified; tuning Reported | [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e | FR-4, 11.1 |
| NFR-3 | [AI] | Isolation | CRM-mode retrieval is filtered to the named company (`company_id` payload filter) so citations do not cross companies. `/chat/rag` is not scoped, by design. | Specified | [architecture](../../architecture.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e | FR-6, TM-3, G-8 |
| NFR-4 | [ARCH] | Safety of writes | The only chat write is `create_followup_task`; it proposes first; the route, not the model, sets `confirm` from the user's latest message; the agent write path is separate (`/agent/confirm`). | Specified; the earlier bug (model claiming success) Reported as found and fixed in manual testing | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md); [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) | FR-12, FR-15, 11.2, 11.3 |
| NFR-5 | [AI] | Boundedness (tools) | At most 4 tool iterations per turn (`MAX_TOOL_ITERATIONS`); after the limit one final text-only turn is forced. | Specified | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) | FR-11, 11.2 |
| NFR-6 | [AI] | Boundedness (agent) | `AGENT_MAX_STEPS` 8, `AGENT_TIMEOUT_SECONDS` 180, `AGENT_MAX_REVISIONS` 1; outcomes `budget_exceeded` and `timed_out` return a partial trace. Described as "starting assumptions, tune with measurements". | Specified | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) | FR-14, 11.3 |
| NFR-7 | [SRE] | Latency (agent) | No target. Reported with the local `qwen2.5:3b` on CPU: about 30 to 35 s per agent call, a normal run about 80 s, one with a revision about 150 s; one Acme run about 79 s; a 60 s timeout stopped cleanly. | Reported ([10](../../part-4-autonomy-protocols/10-agentic-assistant.md) "Live evidence"); one machine, few runs | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) | FR-14 |
| NFR-8 | [SRE] | Latency (chat, retrieval) | No target and no chat-latency measurement beyond a per-request `latencyMs` field. A retrieval demo on 20,000 random vectors reports 5.39 ms per query without and 3.48 ms with a payload index (not the real corpus). | Not measured (chat); Reported (demo) | [api-reference](../../api-reference.md); [03](../../part-1-foundations/03-basic-rag.md) | FR-4 |
| NFR-9 | [SRE] | Observability | Per answer: `llm_usage` log line and `usage` object (provider, model, tokens, latency, cost, fallback); `prompt_guard_flagged` warnings; audit tables with read endpoints. No dashboards, metrics aggregation or alerting; app logs have no retention policy. | Specified; gaps Specified | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e; [testing-guide](../../testing-guide.md) | FR-8, FR-10 |
| NFR-10 | [SRE] | Audit and retention | Every tool call and every guard detection is recorded; `security_audit_log` rows older than `SECURITY_AUDIT_RETENTION_DAYS` (default 90) are purged at startup; an audit write failure is logged and never fails the chat request. Other retention: TBD (G-7). | Specified | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.c; [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) | FR-10, FR-12, TM-13 |
| NFR-11 | [AI] | Injection resistance | Rules are free and instant but brittle; the optional classifier adds one model call and can false-positive. Detection on a 19-prompt set: rules 10 of 15 attacks, 0 false positives; classifier and both 15 of 15. promptfoo adversarial run in `rules` mode: 14 of 19 passed (the 5 failures are the 5 rule misses). | Reported (one live run, 2026-10-24, small set, small local model; classifier latency and cost not measured) | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.d | FR-9, FR-10, TM-1, TM-2 |
| NFR-12 | [ARCH] | Fail-safe defaults | The Reviewer fails closed (an unreadable verdict counts as `revise`); a citation to a nonexistent evidence label is rejected in code; the LLM classifier fails open (flag-only) if the model is unreachable. | Specified | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.d | FR-10, FR-14 |
| NFR-13 | [SRE] | Input limits | 1 to 12 messages, each non-blank and at most 4,000 characters. The coverage map says "no message-length limit". Conflict kept open. | Specified (conflicting) | [api-reference](../../api-reference.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e | G-4 |
| NFR-14 | [APP] | Cost | Estimated cost is 0.0 today: the UI offers only free OpenRouter models and Ollama is local. Paid models are listed but disabled. A per-model price map exists for later. Free-tier models change often and are rate-limited. | Specified; free-tier instability Reported | [api-reference](../../api-reference.md); [tech-stack](../../tech-stack.md); [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) | FR-5, FR-8 |
| NFR-15 | [SRE] | Cache | The OpenRouter model list is cached server-side for 5 minutes. | Specified | [api-reference](../../api-reference.md) | FR-5 |
| NFR-16 | [ARCH] | Swappability | Alternatives are additive, opt-in toggles (environment variable or per-request selector), never silent replacements. | Specified | [tech-stack](../../tech-stack.md) | FR-5, FR-10 |
| NFR-17 | [ARCH] | Compatibility | Error bodies carry both `error` and `detail`; the frontend reads `error`. | Specified; the earlier mismatch Reported as found and fixed (PR #7) | [api-reference](../../api-reference.md); [07](../../part-3-trust-safety/07-production-concerns.md) | FR-16 |
| NFR-18 | [AI] | Testability | Retrieval and CRM correctness are checked by a promptfoo suite (deterministic checks plus an LLM judge); unit tests exist for the guard and the adversarial fixture. Recommendation quality was only spot-checked on the local model; no evaluation set exists for the agent. | Specified; gaps Reported | [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md); [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) "Limits of this stage" | FR-7 |
| NFR-19 | [ARCH] | Security baseline | No authentication, authorization, or rate limiting. Synthetic data only. | Specified (absence) | [07](../../part-3-trust-safety/07-production-concerns.md) | TM-9, TM-12 |
| NFR-20 | [ARCH] | Transparency | Fallback, guard detections and agent trace are visible to the user, not hidden: usage footer, warning tag, expandable trace. | Specified | [07](../../part-3-trust-safety/07-production-concerns.md); [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md); [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) | FR-8, FR-9, FR-14 |

## 03.2 [SRE] Proposals (not agreed, not measured)

Why this matters: a number invented here must never be mistaken for one from the documents. These are labelled questions for the owner, not requirements.

| Id | Proposal | Needs |
| --- | --- | --- |
| P-1 | A target for agent run time on the local model (for example "completes under the 180 s timeout in a normal run"), taken from NFR-6 and NFR-7 rather than invented. | Repeated timed runs |
| P-2 | A chat-latency target per provider. | Measurements, currently Not measured |
| P-3 | Availability targets. | A deployment (G-2); none proposed |
| P-4 | A recall target for retrieval. | The ~30-question benchmark, deferred in [06](../../part-2-grounded-intelligence/06-retrieval-evaluation.md) |

## 03.3 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | The numbers in 03.1 are copied from the cited documents. Where a document gives an example (for example a `latencyMs` of 23841 in an API sample), it is not treated as a measurement. |
| A-2 | The per-call timings in NFR-7 depend on the hardware and model named in the stage document. |
| Q-1 | Settle G-4 (message length). Decides whether NFR-13 is one requirement or two. |
| Q-2 | Which of P-1 to P-4 does the owner want as real targets, and when? |

Before sharing: confidentiality check, review assumptions, confirm classification label.
