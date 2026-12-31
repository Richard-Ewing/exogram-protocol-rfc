# RFC-0004: Biologically Inspired Memory, Reasoning, and Outbound Execution Control (v9.0)

- **RFC Number**: 0004
- **Title**: Biologically Inspired Memory, Reasoning, and Outbound Execution Control (v9.0)
- **Author**: Richard Ewing (`richard@exogram.ai`)
- **Status**: Active (`ADR-0016`)
- **Created**: 2026-12-31
- **License**: MIT

---

## 1. Abstract

AI agents operating over multi-turn personal and organizational workflows require more than flat conversation history or undirected text retrieval. They require structured memory, directional causal relationships, inhibitory state suppression when information changes, temporal validity windows, and deterministic controls over outbound actions.

**RFC-0004** specifies **7 biologically inspired memory and reasoning mechanisms** plus **1 deterministic outbound execution-control veto** that compose directly with Exogram's existing execution governance specifications (**RFC-0001** through **RFC-0003**). Together, `RFC-0001..0004` form a single four-layer architecture:

1. **Memory** determines what structured, provenance-linked, bi-temporal information is available.
2. **Reasoning** evaluates directional causal relationships, sparse competition, inhibitory suppression, prospective triggers, and counterfactual dependencies.
3. **Governance** determines which proposed outbound drafts and external tool mutations are permitted before execution (`RFC-0001..0003` EAAP SHA-256 authorization + `RFC-0004` recipient-boundary veto).
4. **Evidence** records provenance bindings, audit chains, reproducible benchmark scenarios, and automated verification artifacts.

*Scope Note:* The memory and reasoning mechanisms in this specification are computational graph algorithms inspired by principles in biological memory systems. They are not claims of biological equivalence or universal superiority over language models.

---

## 2. Motivation: Structural Limits of Flat Retrieval & Prompt-Only Guardrails

| Structural Challenge | Flat Retrieval / Undirected Graph Behavior | RFC-0004 Specification Mechanism |
| :--- | :--- | :--- |
| **1. Undirected causal drift** | Treats `A --requires--> B` identically in reverse, blurring root causes with symptoms | **Directional causal relationships (`0.62x` retrograde damping on `causal_rung >= 2`)** |
| **2. High-degree hub washout** | Unbounded neighbor expansion lets noisy hub nodes dilute specific constraints | **Sparse traversal competition (`kWinnersPerHop = 24`, loser-edge pruning)** |
| **3. Superseded-state resurfacing** | Toggling preferences (`A -> B -> A`) leaves outdated text chunks retrievable alongside new state | **Inhibitory state suppression (divisive shunting on `polarity = -1` edges)** |
| **4. Static recall topology** | User approvals and corrections never reinforce upstream multi-hop edges | **Multi-hop path reinforcement (`+0.45x` presynaptic consolidation credit)** |
| **5. No counterfactual intervention operator** | Cannot sever incoming dependencies to inspect downstream schedule or plan impacts | **Counterfactual graph surgery (`G_bar_X` incoming-edge cut)** |
| **6. Destructive state overwrite** | Overwriting a fact erases what was valid on an earlier date | **Bi-temporal memory replay (`AS OF` timestamp filter & `T1 -> T2` diff)** |
| **7. Retrospective-only storage** | Stores past facts without firing stored future conditions when cues return | **Prospective trigger edges (`cue --triggers_when--> intention`)** |
| **8. Prompt-only outbound privacy** | Relies solely on prompt compliance to keep recipient-withheld facts out of drafts | **Deterministic outbound disclosure veto + post-redaction EAAP SHA-256 signing** |

---

## 3. Normative Specifications (`7` Memory & Reasoning Mechanisms + `1` Execution-Control Gate)

### 3.1 Directional Causal Relationships & Sparse Traversal Competition (Mechanisms 1 & 2)

Each directed relationship edge $e = (u \to v)$ stores:
- `weight` $w_e \in [0.50, 5.0]$
- `polarity` $p_e \in \{+1, -1\}$ (`+1` excitatory, `-1` inhibitory supersession)
- `causal_rung` $r_e \in \{1, 2, 3\}$ (`1` associative, `2` causal dependency/trigger, `3` counterfactual)

During multi-hop spreading activation (`hopDecay = 0.72`):
1. **Directional Damping**: Forward traversal ($u \to v$) uses gain `1.0`. Reverse traversal ($v \to u$) applies `retrogradeCausalGain = 0.62` on `propagatedEnergy` *after* degree normalization (`Math.min(1.0, wExc / sqrtOutWeight)`) whenever `causal_rung >= 2`, while associative edges (`causal_rung = 1`) preserve symmetric `1.0x` recall.
2. **Causal Rung Boost**: Edges with `causal_rung = 2` receive `1.6x` and `causal_rung = 3` receive `1.75x` during spreading activation, while unboosted `baseExcWeight` is preserved on accumulated edges so downstream HippoRAG PPR does not double-multiply.
3. **Sparse `k`-Winners-Take-All Pruning**: After each hop, non-seed frontier nodes are sorted by activation and truncated to the top `kWinnersPerHop` (default `24`). Before returning, edges whose endpoints were pruned from `visitedEntityIds` are filtered out of `accumulatedRels`.

### 3.2 Inhibitory State Suppression (Mechanism 3)

For any node $v$ receiving excitatory inflow $E_v$ (`polarity = +1`) and active inhibitory inflow $I_v$ (`polarity = -1`, scaled by `gabaGain`):
$$a_v = \frac{\max(0, E_v)}{1 + g \cdot \max(0, I_v)}$$
Superseded choices are shunted strictly below active choices while unrelated sibling preferences without incoming `polarity = -1` edges remain unaffected.

### 3.3 Multi-Hop Path Reinforcement (Mechanism 4)

During scheduled consolidation (`applySynapticPathCreditToEdges`), feedback events (`positive_ledger_ids`, `negative_ledger_ids`, `rpe_delta`) update edge weights in two passes before Oja normalization (`[0.50, 5.0]`):
1. **Pass 1 (Direct Credit)**: Edges whose `evidence_ledger_ids` overlap feedback ledgers receive bounded direct adjustment $\Delta w$. Edges overlapping `negative_ledger_ids` are recorded in `negativelyPenalizedEdgeIdxs`.
2. **Pass 2 (Upstream Eligibility Credit)**: For every positively reinforced non-self-loop edge $(u \to v)$ with $\Delta w > 0$, excitatory parent edges $(p \to u)$ that have `directDelta === 0`, are not self-loops, and are not in `negativelyPenalizedEdgeIdxs` receive decayed upstream credit $\Delta w_{p \to u} = +0.45 \cdot \Delta w_{u \to v}$. Gating on `directDelta === 0` prevents shared-ledger chains from double-counting upstream edges above direct children.

### 3.4 Counterfactual Graph Surgery (Mechanism 5)

`simulateCounterfactualGraphSurgery` executes two passes with identical `retrogradeCausalGain` parameters:
1. **Baseline Pass**: Spreads activation over unmutilated graph $G$ from `seedIds`.
2. **Intervention Pass ($G_{\overline{X}}$)**: Severs all pre-existing incoming edges (both excitatory and inhibitory) targeting any node in `cutIncomingToIds`, appends explicit `clampInhibitoryEdges`, seeds `seedIds U cutIncomingToIds`, and spreads activation.
3. **Delta Output**: Emits `newlyActivatedIds`, `silencedByInterventionIds`, and `causalCollisionIds` (requiring active presynaptic energy `> 0` or explicit clamp on inhibitory edges to avoid false collisions from dormant edges). A no-op intervention (`cutIncomingToIds: []`, no clamps) MUST emit `0` newly activated and `0` silenced nodes.

### 3.5 Bi-Temporal Memory Replay (Mechanism 6)

`filterRelationshipsAsOfTimestamp(relationships, asOfIso)` evaluates `[valid_from, min(valid_to, invalidated_at, superseded_at))`:
- Tool entrypoints MUST fail closed on unparseable timestamps and normalize valid dates to canonical ISO-8601 before querying persistent stores.
- If an edge has no valid end timestamp (`valid_to`, `invalidated_at`, and `superseded_at` are all null/unparseable), it MUST only pass if `(is_active ?? true) === true && (status ?? 'current') === 'current'`, preventing resurrection of soft-deleted rows.
- `diffBeliefStateBetweenTimestamps` compares active edge sets between `t1Iso` and `t2Iso` to report `addedEdges` and `retiredEdges`.

### 3.6 Prospective Trigger Edges (Mechanism 7)

`extractProspectiveEngramsFromClaims` parses explicit conditional future intentions (requiring explicit prospective/imperative cues and rejecting habit-frequency phrases such as `"Once a week, ..."`, while preserving honorific punctuation like `Dr. Patel` losslessly so entity names do not split) into directed `cue --triggers_when--> intention` (`causal_rung = 2`) edges. When `cue` activates in traversal, retrieval emits `[Prospective Memory Engram Fired]` context entries.

### 3.7 Deterministic Outbound Disclosure Veto & Post-Redaction EAAP Signing (Execution Control +1)

Before any outbound communication tile (`action_draft`, `action_draft_tile`, or `a2ui_composed` containing an `ActionDraftBox`) renders or persists an execution authorization:
1. `enforceOutboundTheoryOfMindGate` executes browser-pure (`0` `node:*` imports) recipient matching across `target`, `recipient`, `recipients`, `to`, `cc`, `bcc`, `attendees` (strings or objects), `actionDraft.*`, `draft.*`, and `ActionDraftBox` primitive props, normalizing email separators (`sarah_chen@example.com`), stripping honorifics (`Mr/Mrs/Ms/Dr/Prof/St`), and suppressing single-first-name matches whenever a conflicting surname is present (`Sarah Miller` never triggers `Sarah Chen`'s boundary).
2. All matching `epistemic_partition.withheld` phrases are scanned across `title`, `subject`, `subtitle`, `body`, `message`, `content`, `instructions`, `draft`, `emailBody`, `preview`, `text`, `items[]`, and `ActionDraftBox` `label`/`value`, redacting every matching span in place and recording `privacyShield` metadata.
3. EAAP execution authorization (`EaapKernel.issueActionAuthorization` + `ensureAuthorizationPersistedDurable`) MUST run strictly **after** validation and redaction so unredacted payloads are never persisted and `canonicalParamsHash` binds cryptographically to the sanitized draft.

---

## 4. Reproducible Specification Benchmark & Latency Separation

The complete 75-check specification suite (`50` positive scenarios + `25` negative/false-positive controls), both executed coded baselines, full latency distributions, and scope disclosures are published in **[`exogram-sdk/benchmarks/BENCHMARK_REPORT_V9.md`](https://github.com/Richard-Ewing/exogram-sdk/blob/main/benchmarks/BENCHMARK_REPORT_V9.md)**:

| Test Category | Flat Vector Baseline (Executed) | Undirected Graph Baseline (Executed) | Exogram v9.0 Positive | Negative Controls |
| :--- | :--- | :--- | :--- | :--- |
| **Multi-Hop Causal Recall** | 3/10 | 5/10 | **10/10** | **5/5** (0 FP) |
| **Supersession & Inhibition** | 2/10 | 0/10 | **10/10** | **5/5** (0 FP) |
| **Counterfactual & Bi-Temporal** | 0/10 | 0/10 | **10/10** | **5/5** (0 FP) |
| **Outbound Disclosure Veto** | 0/10 | 0/10 | **10/10** (0 FN) | **5/5** (0 FP) |
| **Prospective Triggers & Credit** | 0/10 | 0/10 | **10/10** | **5/5** (0 FP) |

**Separated Latency Classes:**
1. **Local in-process Node.js algorithm compute**: **0.018 ms** p50 (**0.069 ms** p95) in the standalone zero-dependency runner; **0.093 ms** p50 overall (**0.105 ms** p50 outbound veto) in the full production TypeScript runtime runner (excludes network, database, and LLM latency).
2. **Cloudflare Worker cold-start initialization**: **9 ms** reported by Wrangler on production Worker upload (module parse/init only).
3. **End-to-end production turn latency**: Hundreds of milliseconds to multiple seconds including TLS/HTTP RTT, Supabase/Pinecone I/O, and LLM token streaming.

---

## 5. Security & Compatibility

- **Zero New Database Tables**: All 7 memory/reasoning mechanisms and the outbound veto operate over existing relational edge columns (`weight`, `polarity`, `causal_rung`, `valid_from`, `valid_to`, `invalidated_at`, `superseded_at`, `evidence_ledger_ids`) and entity `epistemic_partition` JSONB.
- **Strict Tenant Isolation**: Every traversal, counterfactual cut lookup, ripple entity name resolution, and historical ledger query enforces `.eq('user_id', ctx.userId)`.
- **Fail-Closed Edge Safety**: Invalid timestamps return structured errors, outbound vetoes redact or block prior to EAAP persistence, and EAAP (`RFC-0001..0003`) rejects drifted `state_hash` commits.
