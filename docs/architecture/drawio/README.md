# draw.io copies of the architecture diagrams

One diagram, one question. The Mermaid block in each `.md` file is the master; each `.drawio` file is an editable copy (open in diagrams.net). Change the Mermaid first, then the copy.

Colours follow the `classDef` and `box` colours of the Mermaid source.

| # | Diagram (Mermaid master) | draw.io | Question it answers |
| --- | --- | --- | --- |
| 1 | [10.1 [ARCH] Level 1: system context](../diagrams/10-c4-context-container-component.md#101-arch-level-1-system-context) | [drawio](10-c4-context-container-component-1-system-context.drawio) | Who uses Customer Compass v2 and which outside parties receive data? |
| 2 | [10.2 [ARCH] Level 2: containers](../diagrams/10-c4-context-container-component.md#102-arch-level-2-containers) | [drawio](10-c4-context-container-component-2-containers.drawio) | What are the deployable parts and data stores of v2, and on which ports? |
| 3 | [10.3 [ARCH] Level 3: components of the API](../diagrams/10-c4-context-container-component.md#103-arch-level-3-components-of-the-api) | [drawio](10-c4-context-container-component-3-api-components.drawio) | Which components inside the v2 API handle guarding, providers, retrieval and agents? |
| 4 | [11.1 [AI] Grounded chat with guards and one fallback (RAG mode)](../diagrams/11-sequence-diagrams.md#111-ai-grounded-chat-with-guards-and-one-fallback-rag-mode) | [drawio](11-sequence-diagrams-1-grounded-chat.drawio) | How does a RAG chat pass the guards, the similarity floor and the one fallback? |
| 5 | [11.2 [AI] Tool chat with the confirm rule](../diagrams/11-sequence-diagrams.md#112-ai-tool-chat-with-the-confirm-rule) | [drawio](11-sequence-diagrams-2-tool-chat-confirm.drawio) | How does a tool chat write only after the user's own message confirms? |
| 6 | [11.3 [AI] Agent recommend, then confirm](../diagrams/11-sequence-diagrams.md#113-ai-agent-recommend-then-confirm) | [drawio](11-sequence-diagrams-3-agent-recommend-confirm.drawio) | How does the agent recommend, pause, and write only after a second request? |
| 7 | [12.1 [ARCH] Postgres entities and the Qdrant collection](../diagrams/12-data-model.md#121-arch-postgres-entities-and-the-qdrant-collection) | [drawio](12-data-model-1-data-model.drawio) | Which Postgres entities and Qdrant chunk record exist and how are they linked? |
