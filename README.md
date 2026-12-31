# Exogram Protocol (`RFC-0001` through `RFC-0004` · `v9.0`)

**The open architecture behind [Exogram.ai](https://exogram.ai): a conversational AI you talk to normally without a PhD in prompt engineering, four paid chatbot tabs, or babysitting follow-ups.**

[![Status: Active Spec v9.0](https://img.shields.io/badge/Spec-v9.0_(RFC--0004)-059669?style=for-the-badge)](rfcs/0004-biological-causal-neural-cortex-v9.md)
[![Live Workspace](https://img.shields.io/badge/Live_App-exogram.ai-4C2B4B?style=for-the-badge)](https://exogram.ai/dashboard/chat)
[![Python & TS SDK](https://img.shields.io/badge/SDK-exogram--sdk-2563eb?style=for-the-badge)](https://github.com/Richard-Ewing/exogram-sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-201B20?style=for-the-badge)](./LICENSE)

> **Want the live conversational AI workspace?** Try Free Forever (`$0`) at **[exogram.ai](https://exogram.ai)**. Looking for the optional Python/TypeScript SDK, reproducible 75-check Exogram v9.0 benchmark and technical report, or local SQLite MCP bridge for Cursor and Claude? See **[Richard-Ewing/exogram-sdk](https://github.com/Richard-Ewing/exogram-sdk)**.

<p align="center">
  <img src="docs/assets/exogram-workspace-retina.png" alt="Live Exogram.ai conversational workspace with 6-hop neural bridge, living bento cards, and interactive cost calculator" width="100%" />
</p>

<p align="center">
  <img src="docs/assets/exogram-biological-brain-vs-llm.svg" alt="Exogram v9.0: Biologically Inspired Memory, Reasoning, and Execution Control Architecture" width="100%" />
</p>

<p align="center">
  <img src="docs/assets/exogram-rag-vs-graph-vs-neural.svg" alt="Why Standard RAG and Static Graphs Fail vs Exogram Personal Neural Network" width="100%" />
</p>

## Exogram v9.0 (`RFC-0004`): Biologically Inspired Memory, Reasoning & Execution Control

Exogram combines its execution-governance protocol (**RFC-0001** through **RFC-0003**) with a structured memory and reasoning layer (**RFC-0004**) inside one four-layer architecture:

- **Memory**: Determines what structured, provenance-linked, bi-temporal information is stored across Work, People, and Life.
- **Reasoning**: Evaluates **7** biologically inspired graph mechanisms (directional causal edges with `0.62x` reverse damping, sparse top-`24` `k`-WTA competition, divisive inhibitory `-1` state suppression, `+0.45x` multi-hop consolidation credit, counterfactual `do(X)` graph surgery, bi-temporal `AS OF` replay, and prospective `triggers_when` edges).
- **Governance**: Enforces **1** deterministic outbound disclosure veto on `action_draft` and `ActionDraftBox` payloads alongside EAAP SHA-256 `state_hash` authorization (`RFC-0001..0003`).
- **Evidence**: Records provenance bindings, audit chains, automated runtime gates, and reproducible benchmark reports.

*Scope Note:* The memory and reasoning mechanisms in `RFC-0004` are computational graph algorithms inspired by principles in biological memory systems. They are not claims of biological equivalence or universal superiority over language models.

### Reproducible Synthetic Specification Benchmark (`75` Checks, Executed Baselines)

Run locally on Node 20+ with zero external API keys:

```bash
git clone https://github.com/Richard-Ewing/exogram-sdk.git
cd exogram-sdk
node benchmarks/run_v9_benchmark.mjs
```

| Test Category | Flat Vector Baseline (Executed) | Undirected Graph Baseline (Executed) | Exogram v9.0 Positive | Negative Controls |
| :--- | :--- | :--- | :--- | :--- |
| **Multi-Hop Causal Recall** | 3/10 | 5/10 | **10/10** | **5/5** (0 FP) |
| **Supersession & Inhibition** | 2/10 | 0/10 | **10/10** | **5/5** (0 FP) |
| **Counterfactual & Bi-Temporal** | 0/10 | 0/10 | **10/10** | **5/5** (0 FP) |
| **Outbound Disclosure Veto** | 0/10 | 0/10 | **10/10** (0 FN) | **5/5** (0 FP) |
| **Prospective Triggers & Credit** | 0/10 | 0/10 | **10/10** | **5/5** (0 FP) |
| **Total** | **5/50** | **5/50** | **50/50** | **25/25** |

Read the complete scenario definitions, information-equivalence audit, false-positive/false-negative breakdown, and separated latency distributions (local Node.js in-process compute vs **9 ms** Cloudflare Worker cold-start init vs end-to-end turn latency) in **[`BENCHMARK_REPORT_V9.md`](https://github.com/Richard-Ewing/exogram-sdk/blob/main/benchmarks/BENCHMARK_REPORT_V9.md)** and **[`RFC-0004`](rfcs/0004-biological-causal-neural-cortex-v9.md)**.

## What Exogram Actually Fixes (In Plain English)

You should not need a PhD in prompt engineering, $80 a month across four separate chatbots, and 20 back-and-forth clarifying questions just to get an AI that knows your week and helps move work forward.

**[Exogram.ai](https://exogram.ai)** replaces that pile of tab-switching with one conversational AI workspace (`$0` Free Forever or `$19/mo` Pro):

1. **16-Provider Auto Router:** Stop bouncing between ChatGPT, Claude, Gemini, Perplexity, and Grok. Exogram routes each turn to the right model across 16 top AI providers (including Gemini 4 Hydrogen and Neon) over one shared context.
2. **3-Stage Parallel Agent Swarms:** Instead of single-threaded loops that burn credits, specialist agents run in parallel. Private facts stay strictly on zero-data-retention routes while public scouts fetch live prices and verifiable sources (`stripVaultAndPiiFromPublicSubtask`).
3. **30+ Interactive Living Tiles & One-Shot Runbooks:** Instead of dumping 2,000-word walls of text, Exogram resolves constraints in Turn 1 and renders editable runbooks, decision tables, checklists, diagrams, and email drafts right beside chat.
4. **5-Layer Permanent Learning Brain & Ready For You Prep:** Tell Exogram once that a meeting moved or a preference changed and it sticks permanently across Work, Social, and Home (zero manual `CLAUDE.md` glue), with one-click undo (`/api/memory/undo`) and proactive briefings staged before you open chat.
5. **Live Screen, Voice & Mac/Windows Desktop Companion + Safety Gates:** Share a single browser window with zero install for live voice help and on-screen Guide arrows, or pair the Mac/Windows companion with sub-millisecond state-hash checks (`0.07ms` $C_{tok}$), `[Approve Step]` / `[Take Over]` controls, post-OAuth 18+ gating, non-human disclosures, and active 988 crisis stops.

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
| **[RFC 0004](rfcs/0004-biological-causal-neural-cortex-v9.md)** | Biologically inspired memory & reasoning (`7` mechanisms) + deterministic outbound disclosure veto (`+1`) | Active Standard (v9.0) |
| **[RFC 0001](0001-exogram-protocol-specification.md)** | Multi-hop personal memory graph, grounding, and action governance | Active Standard (v9.0) |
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
