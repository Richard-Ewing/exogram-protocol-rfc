# Exogram Protocol (`RFC-0001`)

**The open architecture behind [Exogram.ai](https://exogram.ai): one encrypted personal memory across ChatGPT, Claude, Gemini, and your desktop, with explicit approval before AI sends or changes anything.**

[![Status: Active Spec (Dec 2026)](https://img.shields.io/badge/Spec-v5.2_(Dec_2026)-059669?style=for-the-badge)](https://exogram.ai)
[![Live Workspace](https://img.shields.io/badge/Live_App-exogram.ai-4C2B4B?style=for-the-badge)](https://exogram.ai/dashboard/chat)
[![Python & TS SDK](https://img.shields.io/badge/SDK-exogram--sdk-2563eb?style=for-the-badge)](https://github.com/Richard-Ewing/exogram-sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-201B20?style=for-the-badge)](./LICENSE)

> **Want to run it locally in 30 seconds?** Install the Python/TypeScript SDK or local SQLite MCP server from **[Richard-Ewing/exogram-sdk](https://github.com/Richard-Ewing/exogram-sdk)** (`pip install exogram` or `uvx mcp-server-exogram --local`).

<p align="center">
  <img src="docs/assets/knowledge-graph-viz.png" alt="Exogram Workspace and Personal Memory Graph" width="100%" />
</p>

## Why Exogram Exists (In Plain English)

Every AI chat tool suffers from the same daily friction: close the tab or switch from ChatGPT to Claude to Gemini, and you start over from zero. You re-explain your team, your deadlines, your home logistics, and half-finished plans. If you paste personal context into whatever window is open, you lose track of which model saw what. And when the model finishes, it dumps a wall of dead Markdown that still leaves you doing the actual clicking and cleanup.

**[Exogram.ai](https://exogram.ai)** fixes that with one encrypted personal memory vault and workspace that stays yours across work, people, and everyday life:

1. **One memory you own (`Work`, `People`, `Life`):** Your facts, relationships, recurring dates, and active projects live in one encrypted graph connected to ChatGPT, Claude, Gemini, Cursor, and your desktop companion. If the AI saves a wrong assumption, click undo (`/api/memory/undo`) and it rolls back cleanly.
2. **Private context never leaks into public lookups:** Anything touching your private vault stays on zero-retention paid Gemini 4 Hydrogen / Neon routes. Public web or places lookups pass through `stripVaultAndPiiFromPublicSubtask` before leaving the boundary.
3. **Working cards instead of walls of dead text:** Answers render as editable drafts, checkable task boards, decision tables, runbooks, diagrams, and countdowns instead of static paragraphs you have to copy-paste out of chat.
4. **Hard stop before real-world actions:** Before an agent edits your vault, sends an email, or touches your screen through the desktop companion, a sub-millisecond state-hash check (`0.07ms` $C_{tok}$) and explicit `[Approve Step]` / `[Take Over]` controls sit in front of the mutation.
5. **Hard safety boundaries (Jan 2027 compliance):** Post-OAuth 18+ age gating, refresh-proof session timers, explicit non-human AI disclosures, and active 988 crisis intervention stops enforced directly in the runtime.

---

## 1. Closed-Loop Runtime Architecture (Dec 2026 / v5.2)

Basic RAG pipelines run in one dumb straight line (`Query -> Cosine Search -> Prompt -> Wall of Text`). Exogram runs a closed loop across four layers inside a single turn:

```text
+------------------------------------------------------------------------------------------+
| LAYER 1: SUB-15ms DETERMINISTIC PREFLIGHT & TWO-TIER INFERENCE GATEWAY                   |
|  - In-memory vault subject, sphere, and intent resolution (<15ms preflight)              |
|  - PERSONAL subtasks -> Paid Gemini 4 Hydrogen / Neon + gemini-decision-1 cortex         |
|  - PUBLIC_ONLY subtasks -> stripVaultAndPiiFromPublicSubtask + compressed context        |
|  - Safety perimeter -> Post-OAuth 18+ gate, non-human disclosure, 988 crisis stop        |
+-------------------+------------------------------------------------------^---------------+
                    | Scoped Context Packet & 8-12 Semantic Tools          | Post-Response
                    v                                                      | Citation Check
+--------------------------------------------------------------------------+---------------+
| LAYER 2: 6 HONEST KERNELS, DESKTOP COMPANION & MCP DISCOVERY                             |
|  - Neural Graph · Generative UI · Live Web & Places · Action & Draft · Synthesis · Cite  |
|  - Live Screen Stream & Hosted Desktop Companion (edge-gated /api/companion/* FAST-401)  |
|  - Streamable HTTP / Glama SSE MCP discovery + SIEM active telemetry schema              |
+-------------------+----------------------------------------------------------------------+
                    | Associative Memory Traversal & Scalar Conflict Supersession
                    v
+------------------------------------------------------------------------------------------+
| LAYER 3: ENCRYPTED MULTI-HOP PERSONAL MEMORY GRAPH (Work · People · Life)                |
|  - Associative Spreading Activation (decay=0.72, 1/sqrt(deg) hub damping, 5 iterations)  |
|  - HippoRAG 2 Spectral PPR + 4-Way Reciprocal Rank Fusion (k=60) + 5-Layer Causal Sync   |
|  - 3-Horizon Memory (36h ephemeral · RRULE:FREQ=YEARLY · durable_trait) + /memory/undo   |
+-------------------+----------------------------------------------------------------------+
                    | Progressive AG-UI Patching & Explicit Action Approval
                    v
+------------------------------------------------------------------------------------------+
| LAYER 4: EDITABLE WORKSPACE CARDS & 0.07ms DETERMINISTIC ACTION GATE                     |
|  - 13 Schema-Validated Cards + Parametric Runbook Tile + validateTileSpecProvenance      |
|  - Pre-Mutation Vault Gate + [Approve Step] / [Take Over] human sentinel controls        |
|  - Household vs. Work A2A Trust Boundaries + 0.07ms SHA-256 State-Hash Tokens (C_tok)    |
+------------------------------------------------------------------------------------------+
```

---

## 2. How Exogram Combines Open-Source Research Primitives

| Stack Layer | Research / Open Primitive | Exogram Production Implementation |
| :--- | :--- | :--- |
| **Multi-Hop Graph Recall** | Associative Spreading Activation & [`OSU-NLP-Group/HippoRAG`](https://github.com/OSU-NLP-Group/HippoRAG) | Traverses multi-hop links across `Work`, `People`, and `Life` with `decay=0.72` and $1/\sqrt{\text{deg}}$ hub damping so broad work topics never drown out specific personal facts. |
| **Context Pruning & Freshness** | [`volcengine/OpenViking`](https://github.com/volcengine/OpenViking) | Strips unrelated memory clauses, applies read-time scalar conflict supersession (newer address, schedule, or number wins), and caps mega-topics during personal turns. |
| **Two-Tier Privacy Routing** | [`lm-sys/RouteLLM`](https://github.com/lm-sys/RouteLLM) & Subtask Data Policy | Keeps `PERSONAL` turns strictly on zero-retention Gemini 4 Hydrogen / Neon routes while scrubbing PII from `PUBLIC_ONLY` subtasks via `stripVaultAndPiiFromPublicSubtask`. |
| **Editable Workspace Cards** | [`ag-ui-protocol/ag-ui`](https://github.com/ag-ui-protocol/ag-ui), [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design), [`heygen-com/hyperframes`](https://github.com/heygen-com/hyperframes) | Streams 13 schema-checked workspace cards, parametric runbook tiles, editorial Plum Mineral SVG diagrams, and 30fps HTML/SVG briefings with progressive JSON patching. |
| **Pre-Mutation Action Gate** | [`bhouvana/Instinct`](https://github.com/bhouvana/Instinct), [`Merit-Systems/OpenInstinct`](https://github.com/Merit-Systems/OpenInstinct), [`mariagorskikh/open-instinct`](https://github.com/mariagorskikh/open-instinct) | Runs `evaluateInstinctPreMutationGate` before vault writes, separates `Household` vs. `Work` boundaries, and enforces `[Approve Step]` / `[Take Over]` plus $0.07\text{ms}$ $C_{tok}$ tokens. |

---

## 3. Workspace Card Schemas (A2UI Composable Tiles)

Every interactive card rendered via `render_live_widget` passes `validateTileSpecProvenance` before reaching the browser:

1. **`action_draft`**: Pre-filled email, calendar invite, or message draft gated by 1-click $C_{tok}$ approval.
2. **`checklist`**: Stateful task board with owner tags that persists across turns.
3. **`decision_matrix`**: Weighted comparison table with explicit `Sourced` vs. `Estimated` provenance labels.
4. **`curated_places`**: Verified local venues with sanitized Maps and site links.
5. **`comparison_table`**: Side-by-side matrix for product, vendor, or household trade-offs.
6. **`retail_deals_tile`**: Product and price cards requiring verified merchant provenance.
7. **`media_watch_tile`**: Release status and streaming availability cards.
8. **`occasion_countdown_tile`**: Recurring birthday, anniversary, and milestone countdowns (`RRULE:FREQ=YEARLY`).
9. **`memory_undo_tile`**: Instant correction card wired to `/api/memory/undo`.
10. **`agent_hud_tile`**: Shows which kernels ran and which earned `Complete · Cited` after post-response verification.
11. **`branded_diagram_tile`**: Editorial SVG/HTML architecture, workflow, timeline, and comparison diagrams.
12. **`hyperframes_video_tile`**: Deterministic 30fps HTML/SVG motion briefings with `window.__renderFrame(frameIndex)`.
13. **`instinct_computer_tile`**: Live screen / browser operator card with trajectory inspection, `[Approve Step]`, and `[Take Over]`.

---

## 4. Specification Documents

| Document | Focus | Status |
| :--- | :--- | :--- |
| **[RFC 0001](0001-exogram-protocol-specification.md)** | Multi-hop personal memory graph, grounding, and action governance | Active Standard (v5.2) |
| **[RFC 0002](0002-intent-based-permissioning.md)** | Privacy boundary isolation (`PERSONAL` vs. `PUBLIC_ONLY`, `Household` vs. `Work`) | Active Standard (v5.2) |
| **[RFC 0003](0003-cryptographic-execution-tokens.md)** | SHA-256 execution tokens ($C_{tok}$), sentinel approvals, and instant undo | Active Standard (v5.2) |
| **[Layer 1 Guide](docs/layer-1-intelligence.md)** | Two-tier inference gateway and sub-15ms deterministic preflight | Architecture |
| **[Layer 2 Guide](docs/layer-2-orchestration-connectors.md)** | 6 honest kernels, semantic tool selector, and FastMCP connectors | Architecture |
| **[Layer 3 Guide](docs/layer-3-memory-vault-graph.md)** | Spreading activation, HippoRAG 2 PPR, and 3-horizon episodic memory | Architecture |
| **[Layer 4 Guide](docs/layer-4-action-boundaries.md)** | Composable workspace cards, provenance checks, and 0.07ms action gate | Architecture |
| **[Developer Tooling](docs/developer-agent-tooling.md)** | Python/TypeScript SDK (`pip install exogram`) and local SQLite MCP server | Developer Guide |
| **[Platform Architecture](docs/enterprise-ai-companies.md)** | Governed personal and workspace AI integration patterns | Architecture |
| **[Full Stack Synthesis](docs/synthesis-the-full-stack.md)** | Systems synthesis across all four runtime layers | Architecture |
| **[RFC-01 Schema](rfcs/rfc-01-persistent-context-schema.md)** | `EXO-STATE`: portable personal context and conflict supersession schema | Draft Standard |
| **[RFC-02 Gateway](rfcs/rfc-02-target-validation-gateway.md)** | 0.07ms target validation gateway and pre-mutation gate | Draft Standard |
| **[RFC-03 Ledger](rfcs/rfc-03-auditable-ledger-format.md)** | Chained audit ledger (`turn_traces`), provenance envelopes, and `/api/memory/undo` | Draft Standard |

---

## 5. Six Hard Runtime Rules

1. **No uncited claims:** Retrieved memory and web facts carry explicit attribution (`Memory Vault`, `Live Web`, or numbered source), and claims only mark `Used` after predicate entailment checks pass.
2. **Strict PII isolation:** `PERSONAL` turns never hit free third-party pools; `PUBLIC_ONLY` subtasks pass through `stripVaultAndPiiFromPublicSubtask` first.
3. **Zero amnesia across spheres:** Entities across `Work`, `People`, and `Life` stay linked via spreading activation and 3-horizon TTL rules instead of disappearing when a chat ends.
4. **Honest agent attribution:** `verifyAgentContributionsAgainstTurnOutput` ensures a kernel only displays `Complete · Cited` when its work actually backed the final answer.
5. **Deterministic action gates:** Vault writes pass `evaluateInstinctPreMutationGate`, and irreversible external actions require SHA-256 $C_{tok}$ verification plus human approval.
6. **You own the off-switch:** One-click undo (`/api/memory/undo`), local-first SQLite WAL portability, and hard cryptographic delete stay in the user's hands.

---

<p align="center">
  <sub>Built by <a href="https://github.com/Richard-Ewing">Richard Ewing</a> · Runnable SDK at <a href="https://github.com/Richard-Ewing/exogram-sdk">Richard-Ewing/exogram-sdk</a> · Live App at <a href="https://exogram.ai">exogram.ai</a></sub>
</p>
