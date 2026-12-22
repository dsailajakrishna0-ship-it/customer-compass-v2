# 11 Sequence diagrams

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 2 to 10 · Audience: owner, Technical Architect, AI, Security, SRE

[INDEX](../INDEX.md) · [C4 views](10-c4-context-container-component.md) · [Threat model](../non-diagrams/04-threat-model-llm.md) · [NFR sheet](../non-diagrams/03-nfr-sheet.md) · [Conventions](../non-diagrams/02-conventions-and-colour-legend.md)

Why this matters: three flows cross several parties and have failure or guard paths that decide behaviour. A table of steps hides the order; a sequence shows it. Each diagram is followed by the requirement and the document it comes from. Sequence diagrams carry the domain tag in the participant name instead of a fill colour ([02.2](../non-diagrams/02-conventions-and-colour-legend.md)). Nothing here says the flow was run; each is Specified by the cited stage documents unless marked Reported.

## 11.1 [AI] Grounded chat with guards and one fallback (RAG mode)

Why this matters: the guard, the similarity floor and the fallback are three separate safety nets on one request; the order is easy to get wrong.

```mermaid
sequenceDiagram
  autonumber
  actor U as Developer
  participant W as Web app (APP)
  participant A as API routes (ARCH)
  participant G as Guardrails (AI)
  participant R as Retrieval (AI)
  participant E as Google embeddings (ext)
  participant Q as Qdrant (AI)
  participant P as Provider layer (SRE)
  participant M as Ollama or OpenRouter (ext)
  participant D as Postgres audit (ARCH)

  U->>W: question, provider, optional model
  W->>A: POST /chat/rag
  A->>G: scan user message
  G-->>A: redacted copy, flagged or not
  Note over A,R: retrieval uses the ORIGINAL question, the redacted copy is for the prompt
  A->>R: retrieve relevant chunks
  R->>E: embed question
  E-->>R: vector
  R->>Q: nearest chunks
  Q-->>R: chunks with similarity
  R-->>A: chunks at or above 0.45
  alt no chunk clears the floor
    A-->>W: fixed message, no citations, no model call
  else chunks found
    A->>G: scan each chunk
    G-->>A: redacted chunks, reasons
    A->>A: wrap context in untrusted_context, require n citations
    A->>P: generate with requested provider
    P->>M: call
    alt requested provider fails
      P->>M: retry once on the other provider
      Note over P,M: usage.fallbackUsed and fallbackFrom are set
    end
    M-->>P: answer, token counts
    P-->>A: result with usage
    A->>G: scan answer
    G-->>A: redacted answer if leak or jailbreak
    A->>D: write detections to security_audit_log
    A-->>W: message, citations, provider, usage, guardrail
  end
```

| Step group | Requirement | Source |
| --- | --- | --- |
| Scan and redact the message, retrieve with the original text | FR-9 | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) "Rule-based scan" |
| Similarity floor and empty result | FR-4, NFR-2 | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.e Grounding |
| Provider call and one retry | FR-8, NFR-1 | [07](../../part-3-trust-safety/07-production-concerns.md) |
| Output scan and audit rows | FR-10 | [08](../../part-3-trust-safety/08-prompt-injection-guardrails.md) 8.b, 8.c |

Failure paths: both providers fail gives 503 with both `error` and `detail` (FR-16). An audit write failure is logged and does not fail the request (NFR-10). Threats shown: TM-2 (chunk scan), TM-4 (output scan), TM-11 (fallback to a cloud provider).

## 11.2 [AI] Tool chat with the confirm rule

Why this matters: this is the only chat write. The sequence shows that the user's own message, not the model, turns "propose" into "create".

```mermaid
sequenceDiagram
  autonumber
  actor U as Developer
  participant A as API tools route (ARCH)
  participant G as Guardrails (AI)
  participant P as Provider layer (SRE)
  participant C as MCP client (ARCH)
  participant S as MCP server subprocess (ARCH)
  participant D as Postgres (APP)

  U->>A: message, for example create a follow-up task for Acme
  A->>G: scan user message
  A->>C: list live tools from the server
  loop up to 4 iterations
    A->>P: generate with tool descriptions
    P-->>A: text, maybe a fenced tool_call block
    alt tool_call present
      A->>A: set confirm from the user's latest raw message, overwriting the model's value
      A->>C: call tool with arguments
      C->>S: stdio request
      S->>D: read, or insert task only if confirm is true
      S->>D: write tool_audit_log row
      S-->>C: result
      C-->>A: result
      A->>G: scan tool result
      A->>A: wrap as untrusted and feed back as a new message
    else plain text
      A-->>U: answer and toolsUsed
    end
  end
  Note over A,P: after the limit one final text-only turn is forced
```

| Point | Requirement | Source |
| --- | --- | --- |
| Confirm set by the route | FR-12, NFR-4, TM-5 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) "Design rules" |
| Propose then confirm: a first call with `confirm` false writes only an audit row (`proposed`); after the user agrees the model must call the tool again (`confirmed`, task row) | FR-12 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md); [api-reference](../../api-reference.md) |
| Loop limit 4 | NFR-5 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |
| Tool results scanned and wrapped | FR-11, TM-6 | [09](../../part-4-autonomy-protocols/09-tool-calling-mcp.md) |

Task status in `tool_audit_log` is one of `executed` (read tools), `proposed`, `confirmed`, or `error` ([api-reference](../../api-reference.md)). The confirmation test is an affirmative-keyword check; its strictness is TBD (TM-5).

## 11.3 [AI] Agent recommend, then confirm

Why this matters: the long, slow flow ends at a gate, and only a second, separate request can write.

```mermaid
sequenceDiagram
  autonumber
  actor U as Developer
  participant W as Web app (APP)
  participant F as Agent workflow code (ARCH)
  participant T as Stage 9 tools (ARCH)
  participant AN as Analyst agent (AI)
  participant RV as Reviewer agent (AI)
  participant TD as Task Drafter agent (AI)
  participant D as Postgres (APP)

  U->>W: Analyze Acme Fabrication and recommend a next action
  W->>F: POST /agent/recommend
  F->>F: guard input, route direct or agent
  F->>T: identify company, get_company_summary
  F->>T: get_recent_interactions, search_documents
  Note over F,T: evidence labelled E1, E2 ..., scanned and wrapped as untrusted
  F->>AN: evidence
  AN-->>F: action and rationale citing labels
  F->>RV: proposal and evidence
  RV-->>F: approve or revise
  opt revise, at most 1 revision
    F->>AN: reviewer reasons
    AN-->>F: revised proposal
    F->>RV: check again
  end
  F->>TD: approved recommendation
  TD-->>F: note, capped at 300 characters
  F-->>W: status, trace, evidence, recommendation, proposedTask, awaiting confirmation
  Note over F,W: no write has happened. Limits: 8 steps, 180 s
  U->>W: Confirm or Decline
  W->>F: POST /agent/confirm with confirm true or false
  alt confirm true
    F->>T: create_followup_task with confirm true
    T->>D: insert task, write tool_audit_log
    F-->>W: task created
  else confirm false
    F-->>W: decline recorded, nothing created
  end
```

| Point | Requirement | Source |
| --- | --- | --- |
| Code sets the order, limits and stop; agents do judgement only | FR-14, NFR-6 | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) "The use case and the 3 agents" |
| `recommend` never writes; `confirm` is the only write path | FR-14, FR-15, NFR-4 | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) "Flow" |
| Other statuses on the first call: `company_not_found`, `budget_exceeded`, `timed_out` (partial trace) | FR-14 | [api-reference](../../api-reference.md) |
| Reviewer fails closed; missing evidence label rejected in code | NFR-12 | [10](../../part-4-autonomy-protocols/10-agentic-assistant.md) |

Reported timings, local `qwen2.5:3b` on CPU: about 80 s for a normal run, about 150 s with one revision ([10](../../part-4-autonomy-protocols/10-agentic-assistant.md) "Live evidence"). Threats shown: TM-7 (overreach), TM-6 (evidence wrapped), TM-8 (note scanned on this path). Which tool names the evidence steps call is partly TBD (G-5).

## 11.4 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | In 11.1 the order "scan answer, then audit" is read from the statement that the output scan "runs whether or not the input was flagged" and that every detection is audited; the exact order of the audit write is TBD. |
| A-2 | 11.1 is the RAG route. CRM mode adds the router fork before retrieval ([10.3](10-c4-context-container-component.md)); general chat has no retrieval. |
| A-3 | In 11.3 the order of guard checks around evidence is condensed to one step. |
| Q-1 | Is a fourth sequence (ingestion) wanted? The plan marks it Required later; the ingest flow is a linear pipeline. |
| Q-2 | Settle G-5 so the evidence steps in 11.3 can name their tools exactly. |

Before sharing: confidentiality check, review assumptions, confirm classification label.
