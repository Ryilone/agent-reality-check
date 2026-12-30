# Measurement, Prior Art & Real-World Sandbox

Use this for **Protocol 1 (Impact-First Framing)**, **Protocol 2 (Prior Art)**, and **Protocol 3 (Measure Reality Now)**.

---

## 1. Denominator & Irreducible Core Table

Never report raw deltas without the whole picture. Fill this out before proposing solutions:

```markdown
## Problem Breakdown
- **Total Denominator:** <exact real-world total: latency / cost / bytes / LOC / failure rate>
- **Irreducible Core:** <minimum essential work/data/code that delivers user value> (<CORE_%> of total)
- **Target Outcome:** <bold target, e.g. -75% / 5x faster>
- **Impact Floor:** <ignore/defer single changes under X% of total>

| Contributor / Subsystem | Current Share | % of Total | User-Visible / Load-Bearing? | Measured Real Usage | Simple Hypothesis to Test |
|---|---:|---:|---|---|---|
| Component A | ... | 58% | No / Rare | <0.1% hit rate | Delete / skip / expire |
| Component B | ... | 24% | Indirect | Never on hot path | Defer / decouple |
| **Irreducible Core** | ... | **4%** | **Yes** | **Primary** | **Protect** |
| **TOTAL** | ... | **100%** | — | — | — |
```

### Checking If a Win Is Real (Anti-Busywork Filter)
Before creating a PR or spawning a sub-thread for an optimization/improvement, check all 3:
1. Does it clear the **Impact Floor** (`>= 15%` of the total denominator, or directly unblocks a user-felt pain)?
2. Does it affect **common real-world usage** (not an obscure browser/config edge case)?
3. Would a heavy daily user **actually notice** the change?

If any answer is **no**, log it in a "deferred micro-wins" note and move on. Do not ship 25 low-value PRs to look productive.

---

## 2. Prior-Art Reality Check (3–5 Peer Tools)

When an agent insists *"this has to be complicated"*, check how 3–5 peer tools handle the exact same constraint:

| Peer Tool / Codebase | What They Do Simply | What They Refuse to Support / Store / Run | Tradeoff They Accept | What We Should Adopt |
|---|---|---|---|---|
| Peer 1 | ... | ... | ... | ... |
| Peer 2 | ... | ... | ... | ... |
| Peer 3 | ... | ... | ... | ... |

Focus especially on **what peers deliberately drop, skip, or bound**—agents almost never suggest dropping constraints unless shown someone else already got away with it.

---

## 3. Fast Opt-In Instrumentation Pattern

When a bold simplification is blocked by *"what if X is actually used?"*, **do not debate—instrument**.

### Rules for Fast Telemetry
- **Strictly opt-in** behind a simple env var or debug flag (e.g., `DEBUG_USAGE_AUDIT=1`). Zero overhead when off.
- **Measure the exact disputed question** (read hits, branch execution, age of accessed records, caller identity, actual timing breakdown).
- **Log structured, minimal metadata** (no secrets, no giant payloads):
  ```json
  {"ts":"...","event":"candidate_hit","caller":"...","category":"...","age_or_cost":...}
  ```
- **Inspect the caller, not just the count.** If telemetry shows unexpected hits, check *who* is calling it—often an eager background job or `SELECT *` loader is touching dead data the user never sees. Fix the caller, then make the cut.
- **Short feedback loop:** Run on the user's real workload for hours or a few days (or replay real traces/sessions). Never suggest waiting 30 days.

### Converting Telemetry Into a Decision
- **High cost (`>= 20%` of total) + near-zero real usage (`< 1%`)** → Conservative pushback is settled. Execute the simple/bold path.
- **High real usage** → Good catch! Now you have real data showing *which specific slice* is hot so you can simplify everything else.

---

## 4. Real-World Scratch Sandbox Protocol

Agents routinely misjudge both **magnitude of benefit** (claiming 60% when reality is 25%) and **operational cost** (building cleanups/migrations that take days at real scale).

1. **Copy Real Heavy State Into Scratch.** Give yourself and any delegates an isolated copy of real production-scale inputs (real large repos, real heavy databases, real traffic replays—never empty/synthetic mocks).
2. **Never Mutate the Baseline.** Clone per experiment so multiple approaches can be compared apples-to-apples.
3. **Record All 4 Empirical Measurements Per Experiment:**

| Metric | Baseline (Real Scale) | After Experiment | Delta / % of Total |
|---|---:|---:|---:|
| Primary target metric (real end-state, incl. physical reclaim / cold start / p95) | | | |
| Secondary / regression metric (read speed, memory, error rate) | | | |
| **Migration / rollout / cleanup wall-clock time** on worst-case real input | — | | |
| **Irreducible Core integrity check** (core behavior/data 100% preserved) | PASS | PASS / FAIL | |
