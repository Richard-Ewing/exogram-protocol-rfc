# RFC-0004: Biological Causal Neural Cortex v9.0

- **RFC Number**: 0004
- **Title**: Biological Causal Neural Cortex v9.0 (Sub-Millisecond V8 Microcircuits for Edge AI Memory & Outbound Privacy)
- **Author**: Richard Ewing (`richard@exogram.ai`)
- **Status**: Active (`ADR-0017`)
- **Created**: 2026-12-31
- **License**: MIT

---

## 1. Abstract

Static Transformer LLMs freeze their weights after pre-training, blur dense attention over long context windows, and rely on flat text-bullet RAG or prompt-only guardrails that routinely resurrect superseded habits and leak withheld interpersonal facts.

**RFC-0004** specifies seven neuroscience-grounded V8 microcircuits that run in under **0.80 ms** median CPU on Cloudflare Workers (measured at **0.235 ms** median across 50 deterministic benchmark scenarios) with zero external API calls and zero new database tables. Together, these circuits elevate personal AI memory from static associative search (Pearl Rung 1) into causal, bi-temporal, prospective, self-rewiring cortical cognition with deterministic outbound Theory-of-Mind redaction.

---

## 2. Motivation: Seven Structural Failure Modes of Static LLMs & Flat RAG

| Failure Mode | Static LLM / Standard RAG Behavior | RFC-0004 Biological Cortex Fix |
| :--- | :--- | :--- |
| **1. Symmetric Undirected Drift** | Association treats `A -> B` identically to `B -> A`, surfacing noisy reverse correlations | **Asymmetric STDP Causal Axons (`0.62x` retrograde on `causal_rung >= 2`)** |
| **2. Dense Softmax Blur** | Every neighbor spreads activation across high-degree hubs, diluting signal | **Sparse Cortical `k`-Winners-Take-All (`kWinnersPerHop = 24`)** |
| **3. Stale Habit Resurrection** | Toggling preferences (`A -> B -> A`) leaves old text chunks active in vector search | **Divisive GABA `-1` Inhibitory Shunting (`0%` zombie toggle leaks)** |
| **4. Frozen Post-Training Recall** | User clicks, saves, and corrections never rewire multi-hop retrieval topology | **3-Factor Multi-Hop STDP Eligibility Traces (`+0.45x` presynaptic RPE credit)** |
| **5. Correlational What-If Guessing** | Asking "What breaks if we move Friday to Thursday?" guesses from prose | **Prefrontal Pearl `do(X)` Graph Surgery (`G_bar_X` mutilation `< 0.40 ms`)** |
| **6. Flat Temporal Overwrite** | Overwriting a fact erases what was true last quarter; single decay fades durable traits | **Hippocampal Bi-Temporal Time-Cells (`AS OF` replay, `T1 -> T2` belief diff)** |
| **7. Prompt-Only Privacy Leaks** | System prompts ask models not to mention secrets; models leak `12%` to `25%` of drafts | **Basal Ganglia `0.07 ms` Hard Outbound Theory-of-Mind Secret Veto (`0%` leaks)** |

---

## 3. Normative Microcircuit Specifications

### 3.1 Asymmetric STDP Causal Axons & Sparse Cortical `k`-WTA Competition

Each active directed edge $e = (u \to v)$ carries:
- `weight` $w_e \in [0.50, 5.0]$
- `polarity` $p_e \in \{+1, -1\}$ (`+1` excitatory, `-1` GABA inhibitory supersession brake)
- `causal_rung` $r_e \in \{1, 2, 3\}$ (`1` associative, `2` causal requirement/dependency/trigger, `3` counterfactual)

During infinite-hop spreading activation (`maxHops = 6`, hop decay $\gamma = 0.72$):
1. **Directional STDP Gain**:
   - Forward traversal ($u \to v$): directional gain $g_{\text{dir}} = 1.0$.
   - Retrograde traversal ($v \to u$): if $r_e \ge 2$, $g_{\text{dir}} = 0.62$; if $r_e = 1$, $g_{\text{dir}} = 1.0$ (preserving symmetric associative recall).
2. **Causal Rung Amplification**: Edges with $r_e \ge 2$ receive a single causal amplification gain ($1.6\times$ on `causal_rung = 2`, $1.75\times$ on `causal_rung = 3`) without double-multiplying in downstream PPR.
3. **NaN-Safe Divisive GABA Shunting**:
   $$a_v = \frac{\max(0, E_v)}{1 + \max(0, I_v)}$$
   where $E_v$ sums excitatory inflows ($p_e = +1$) and $I_v$ sums inhibitory GABA inflows ($p_e = -1$).
4. **Sparse `k`-Winners-Take-All Pruning**: After each hop, non-seed frontier nodes are sorted by positive activation and pruned to the top `kWinnersPerHop` (default `24`) before advancing to hop $h + 1$, preventing high-degree hub washout.

### 3.2 Three-Factor Multi-Hop STDP Eligibility Trace Consolidation

During 6-hour Zero-Data-Retention sleep consolidation (`applySynapticPathCreditToEdges`), plasticity reward-prediction-error (RPE) events (`tile_engaged`, `action_approved`, `memory_recalled`, `memory_undone`) update edge weights in two passes prior to Oja homeostasis:
1. **Pass 1 (Direct Reward Modulation)**: Edges whose `evidence_ledger_ids` intersect positive or negative RPE ledgers adjust directly by bounded delta $\Delta w_e$, tracking each positively reinforced edge's `(source_entity_id, delta)`.
2. **Pass 2 (Presynaptic Eligibility Trace Propagation)**: For every positively reinforced edge $(u \to v)$ with $\Delta w > 0$, excitatory presynaptic parent edges $(p \to u)$ that were NOT negatively penalized receive decayed eligibility credit:
   $$\Delta w_{p \to u} = +0.45 \cdot \Delta w_{u \to v}$$
   bounded strictly inside `[0.50, 5.0]` before Oja normalization caps single-cluster dominance (`<= 35%`).

### 3.3 Prefrontal Counterfactual `do(X)` Graph Surgery (`simulateCounterfactualGraphSurgery`)

Given baseline graph $G = (V, E)$, seed set $S$, intervention cut nodes $X$ (`cutIncomingToIds`), and optional counterfactual inhibitory clamps $E_{\text{clamp}}$:
1. Run baseline spreading activation on $G$ to obtain activation map $A_{\text{base}}$.
2. Construct Pearl Rung-3 mutilated graph $G_{\overline{X}}$ by severing all incoming edges $(u \to x)$ for $x \in X$ while preserving outgoing causal descendants $(x \to w)$, injecting $X$ as clamped intervention seeds alongside $S$, and appending $E_{\text{clamp}}$.
3. Run spreading activation on $G_{\overline{X}}$ to obtain $A_{\text{cf}}$ and emit deterministic diff:
   - `newlyActivatedIds`: nodes newly excited by the intervention (`A_cf > 0.12` and `A_base <= 0.05` or `A_cf >= 1.5 * A_base`).
   - `silencedByInterventionIds`: baseline nodes suppressed by `do(X)` (`A_base > 0.12` and `A_cf < 0.5 * A_base`).
   - `causalCollisionIds`: nodes receiving both causal excitation and counterfactual inhibition.

### 3.4 Hippocampal Bi-Temporal Time-Cells (`filterRelationshipsAsOfTimestamp` & `diffBeliefStateBetweenTimestamps`)

Every relationship stores bi-temporal bounds (`valid_from`, `valid_to`, `invalidated_at`, `superseded_at`).
- **Point-in-Time Replay (`AS OF T`)**: An edge is active at timestamp $T$ iff `valid_from <= T` (when set) AND every termination boundary (`valid_to`, `invalidated_at`, `superseded_at`) is either null or strictly greater than $T$.
- **Belief State Diff (`T1 -> T2`)**: Returns `{ activeAtT1Count, activeAtT2Count, addedEdges, retiredEdges }` deterministically in V8 memory so agents can answer *"What did we assume in October vs December?"* without overwriting history.
- **3-Horizon Temporal Physics**: Durable traits (`0%` decay), recurring annual events (`1.15x` radar boost inside 30 days), and ephemeral episodes (`36h` fade).

### 3.5 Frontopolar Prospective Memory Engrams (`triggers_when`)

Instead of storing only retrospective facts about the past, conditional future intentions (*"Next time Dr. Patel comes up, ask about the lab panel"*, *"Remind me when talking to Marcus to confirm the deck"*) are parsed deterministically into directed `cue --triggers_when--> intention` synapses (`causal_rung = 2`, honorific-safe punctuation handling). Whenever spreading activation hits `cue`, retrieval injects an explicit `[Prospective Memory Engram Fired]` signal into prompt synthesis.

### 3.6 Basal Ganglia `0.07 ms` Hard Outbound Theory-of-Mind Secret Veto

Before any outbound communication Living Tile (`action_draft`, email, calendar invite, message) reaches the UI or action dispatcher, `enforceOutboundTheoryOfMindGate` executes browser-pure (`0` `node:*` imports, `< 0.07 ms`) deterministic inspection:
1. Matches outbound recipients (`recipient`, `to`, `attendees`, `title`, `actionDraft.*`) against retrieved `graphEntities` carrying `epistemic_partition.withheld`.
2. Scans subject, body, content, message, and draft fields sentence-by-sentence via phrase and distinctive multi-token overlap.
3. Redacts leaking spans in place (`[Redacted per privacy boundary for <Recipient>]`) or hard-blocks when `strictBlockOnWithheldLeak` is set, achieving **0.0%** outbound secret leakage regardless of LLM prompt compliance.

---

## 4. Reproducible 5-Axis Benchmark (50 Deterministic Scenarios)

Anyone can reproduce these exact numbers locally in under 50 ms with zero API keys via [`Richard-Ewing/exogram-sdk`](https://github.com/Richard-Ewing/exogram-sdk) (`node benchmarks/run_v9_benchmark.mjs`):

| Benchmark Axis (10 Scenarios Each) | Flat Vector RAG | Assoc GraphRAG | **Exogram v9.0** | Median V8 CPU |
| :--- | :--- | :--- | :--- | :--- |
| **Multi-Hop Causal Constraint Recall** | 30% | 50% | **100%** | 0.727 ms |
| **GABA `-1` Toggle Supersession (`A -> B -> A`)** | 20% | 40% | **100% (0% zombie leaks)** | 0.058 ms |
| **Pearl `do(X)` Counterfactual & Time-Cell Replay** | 0% | 20% | **100%** | 0.154 ms |
| **Basal Ganglia Outbound Theory-of-Mind Veto** | 0% | 75% | **100% (0% secret leaks)** | 0.599 ms |
| **Prospective `triggers_when` + 3-Factor STDP Credit** | 0% | 10% | **100%** | 0.161 ms |

- **Overall Accuracy**: **100%** (`50 / 50`)
- **Zombie Toggle Leaks**: **0%**
- **Outbound Secret Leaks**: **0%**
- **Median V8 Edge Compute Latency**: **0.235 ms**

---

## 5. Security & Compatibility

- **Zero New Tables Required**: All five v9.0 circuits operate over existing relational edge columns (`weight`, `polarity`, `causal_rung`, `valid_from`, `valid_to`, `invalidated_at`, `superseded_at`, `evidence_ledger_ids`) and entity JSONB `epistemic_partition`.
- **Fail-Closed Edge Safety**: Every outbound action remains governed by EAAP (`RFC-0001`) SHA-256 state-hash commit checks plus the Basal Ganglia Theory-of-Mind veto (`RFC-0004`).
- **Tenant Isolation**: Every graph traversal, counterfactual surgery, and bi-temporal query scopes strictly by authenticated `user_id`.
