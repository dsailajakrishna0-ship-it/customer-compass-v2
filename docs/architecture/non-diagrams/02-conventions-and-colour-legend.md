# 02 Conventions and colour legend

Classification: Private – Draft · Version 0.1 · Applies to: v2 Stages 1 to 10 (all architecture documents in this folder) · Audience: owner, Technical Architect, SRE, Security, AI, Product

[INDEX](../INDEX.md) · [Frozen specification](00-specification-frozen.md) · [Document plan](01-architecture-document-plan.md)

The same tags, colours and rules are used by the later-stage repositories `customer-compass-v3` and `customer-compass-v3-java` (their `docs/architecture/03-conventions-and-colour-legend.md`). They are kept identical in meaning on purpose. If they ever differ, the owner decides which wins; this file does not.

## 02.1 [ARCH] Domain tags

Why this matters: one glance at a heading or a diagram box tells a reader whose concern it is, so the right person reads the right part.

| Tag | Meaning | Typical content in v2 |
| --- | --- | --- |
| `[APP]` | The business domain | Companies, contacts, deals, interactions, tasks, follow-up recommendations |
| `[SRE]` | What an on-call person watches or acts on | Health check, provider fallback, usage telemetry, audit-log retention, Docker services and ports |
| `[AI]` | Models, retrieval, agents, guardrails, evaluation | Ollama and OpenRouter models, embeddings, Qdrant retrieval, prompt guard, MCP tools, the three agents, promptfoo |
| `[ARCH]` | Structural mechanisms and contracts | HTTP API contract, error shape, confirm gate, module layout, documents in this folder |

Rules:

- Put the tag in headings and in the index, as text, for example `## 10.2 [ARCH] Containers`.
- A heading carries one primary tag. If two apply, pick the one whose owner would act first.
- Tags are text so they survive copy and paste, screen readers and plain-text diffs.

## 02.2 Diagram colours (Mermaid classDef)

Why this matters: the same colour always means the same domain, in every diagram.

| Domain | Fill | Stroke | classDef line |
| --- | --- | --- | --- |
| APP | `#dbeafe` | `#1d4ed8` | `classDef app fill:#dbeafe,stroke:#1d4ed8,color:#111827` |
| SRE | `#dcfce7` | `#15803d` | `classDef sre fill:#dcfce7,stroke:#15803d,color:#111827` |
| AI | `#f3e8ff` | `#7e22ce` | `classDef ai fill:#f3e8ff,stroke:#7e22ce,color:#111827` |
| ARCH | `#fef3c7` | `#b45309` | `classDef arch fill:#fef3c7,stroke:#b45309,color:#111827` |
| Neutral (people, external systems, anything unassigned) | `#f3f4f6` | `#6b7280` | `classDef neutral fill:#f3f4f6,stroke:#6b7280,color:#111827` |

Text colour is `#111827` everywhere. Colour is never the only carrier of meaning: every box also carries a type word and a short description, and every diagram has a legend. Sequence diagrams and entity-relationship diagrams do not support classDef colouring in the same way; they use the text tags in participant and entity names instead.

## 02.3 Relationship to the repository's existing term colours

Why this matters: two colour codes in one repository would confuse readers unless it is clear they answer different questions.

A search of `README.md` and the prose under `docs/` (excluding `archive-01/`) found no coloured-square term codes in this v2 repository. The later-stage repositories use 🟪 concept, 🟦 framework or tool, 🟩 data store or service, 🟧 model for terms. This repository does not define them and this folder does not redefine them. The v2 docs do use coloured shield badges per stage in [tech-stack.md](../../tech-stack.md); those mark stages, not domains, and are unchanged. The architecture documents use only the text tags and the classDef colours above.

## 02.4 Numbering

Why this matters: numbers never change meaning, so a reference written today is still right next year.

- `NN` is a document, `NN.M` a section or a diagram inside it. Numbers are never reused, even when a document is withdrawn (mark it withdrawn instead).
- Non-diagram documents use `00` to `09`; diagram documents use `10` to `19`. Next free numbers are listed in the [INDEX](../INDEX.md).
- Ids: functional requirements `FR-n` ([00](00-specification-frozen.md)), gaps `G-n` (00.9), quality requirements `NFR-n` ([03](03-nfr-sheet.md)), threats `TM-n` ([04](04-threat-model-llm.md)), data classes `DC-n` ([05](05-data-classification-and-retention.md)). In diagrams, relationships are numbered `R1`, `R2`, and so on per diagram.
- Versions: `X.Y` in each header. `X` changes when the meaning changes, `Y` for edits that keep it.

## 02.5 Header and footer rule

Every document starts with:

`Classification: Private – Draft · Version X.Y · Applies to: <scope> · Audience: ...`

and ends with the section "Assumptions and open questions" followed by the line "Before sharing: confidentiality check, review assumptions, confirm classification label." Each major section carries a one or two line "Why this matters" note in plain words. A fact that is not in a repository document is written `TBD`, never guessed, and each fact names the document it comes from.

## 02.6 Evidence wording

Why this matters: a reader must be able to tell a design intention from a measurement.

| Word | Meaning |
| --- | --- |
| **Specified** | A repository document says the system is designed or required to behave this way. Nothing is claimed about whether it was run. |
| **Reported** | A repository document reports a manual run or measurement. The document is cited, with its date or conditions when given. Not re-run here. |
| **Not measured** | No document reports a measurement. The value is `TBD` or a labelled proposal. |

These documents never state that tests pass or that anything was executed by their author. They were written from prose documents only; no source code, database scripts or evaluation files were read.

## 02.7 Notation policy

Why this matters: a few notations that everybody can read beat many that only specialists can.

| Use | Notation | Mermaid type |
| --- | --- | --- |
| System and container structure | C4-style L1 context, L2 containers, L3 components | `flowchart` |
| Behaviour over time | Sequence diagram | `sequenceDiagram` |
| Persistent data | Entity-relationship diagram | `erDiagram` |

Heavyweight UML (class, deployment, activity, component diagrams) is not used. Each Mermaid block is validated with `@mermaid-js/mermaid-cli` before commit (see the plan, [01.4](01-architecture-document-plan.md)).

## 02.8 Assumptions and open questions

| Id | Item |
| --- | --- |
| A-1 | The meaning of tags and colours is copied from the later-stage editions; the owner confirmed those, not this file. |
| Q-1 | Should the later-stage term colours (🟪🟦🟩🟧) be introduced to v2 prose? Not proposed here; v2 has no such code today. |

Before sharing: confidentiality check, review assumptions, confirm classification label.
