# Severity-Locked Review & Real-Scale Rollout

Use this for **Protocol 5 (Exploding Toy vs. Shade of Pink)** and **Protocol 6 (Dumb Rollouts & Real-Scale Proof)**.

---

## 1. Why Agent Reviews Fail

Two failure modes show up constantly when models review bold changes:
1. **Flat-list severity flattening:** A catastrophic race condition or crash is presented with the same visual weight as a trivial style or stale-doc objection.
2. **Blanket-waiver hallucination:** The user dismisses the trivial objection (*"I don't care about the shade of pink"*), and the builder agent treats that as permission to merge *without fixing the exploding toy*.

---

## 2. Adversarial Review Prompt

Give this to a fresh reviewer (ideally a different model than the author) along with the diff and real measurements:

```markdown
Review this bold change strictly for real production hazards.

Context:
- Goal & mechanism: <one-line summary>
- Measured evidence justifying the change: <telemetry / sandbox numbers>
- Out of scope: Do NOT argue against the premise using hypotheticals or stale internal
  docs unless backed by a real user contract or live broken caller.

Hunt specifically for:
1. **Races & concurrency bugs** (e.g., background jobs, compaction, sync, or active
   requests colliding with the new behavior)
2. **Irreducible Core damage** (could active/essential user data or primary flows break?)
3. **Crash / partial-execution recovery** (what happens if it fails halfway?)
4. **Worst-case scale & runtime traps** (will batching, locking, or memory explode or
   take hours/days on the heaviest real-world user?)
5. **Unrequested rollout cleverness** (invented gating logic, multi-machine checks, or
   hidden prerequisites that stop the opt-in flag from working cleanly)

Classify EVERY finding strictly under one of two headers—never mix them:
- `[EXPLODING TOY]` — Crash, data corruption, race condition, loss of core data,
  security flaw, broken primary flow, or severe lockup/multi-day runtime.
- `[SHADE OF PINK]` — Minor edge case on stale/non-core paths, stale doc mismatch,
  naming/style preference.

For each item provide: file:line, exact trigger condition, and concrete fix.
```

---

## 3. The Blocker Ledger (Required Before Merge)

Always present review triage to the user in this exact split format:

```markdown
## Review Blocker Ledger

### [EXPLODING TOY] — Hard Merge Blockers (Fix Required Unless Explicitly Waived by ID)
| ID | Location | Failure Trigger | Status |
|---|---|---|---|
| ET-1 | `path/file.ts:142` | Concurrent background job fails if triggered mid-operation | **OPEN — MUST FIX** |
| ET-2 | `path/file.ts:88` | Throttled batching takes ~6 days on real heavy workload | **OPEN — MUST FIX** |

### [SHADE OF PINK] — Non-Blocking / User Call
| ID | Location | Note | Why Low-Severity | Status |
|---|---|---|---|---|
| SP-1 | `path/file.ts:64` | Drops stale failed items | Only mentioned in old agent-written doc; 0% real usage | Dismissable |
```

### No-Blanket-Waiver Enforcement
- **Rule 1:** Never merge, push as final, or declare "ready to ship" while **any** `ET-*` row is `OPEN`.
- **Rule 2:** If the user dismisses an `SP-*` item, update *only* that row to `WAIVED`, keep all `ET-*` rows `OPEN`, and explicitly report which `ET-*` blockers you are fixing next.
- **Rule 3:** An `ET-*` item can ONLY become `WAIVED` if the user explicitly names that specific risk (e.g., *"ship even with ET-1"*).
- **Rule 4:** Whenever a reviewer cites internal docs as a blocker, check `git blame` / code callers first. If the doc reflects an earlier cautious assumption rather than a real user contract, classify as `[SHADE OF PINK]` and update the doc.

---

## 4. Safe Rollout & Real-Scale Verification Checklist

Before declaring a bold change done:

- [ ] **Simple Opt-In Rollout:** Risky/bold changes ship behind a plain opt-in flag, labs toggle, or dry-run mode first—never watered down into a weak compromise just to avoid a flag.
- [ ] **Zero Invented Gating:** No unrequested fleet-wide version checks, cross-machine sync prerequisites, or "smart" conditions hiding the toggle from users.
- [ ] **Control Surface Verified:** Confirm the flag/setting/CLI option actually appears and toggles on a real build.
- [ ] **Worst-Case Manual Run Completed:** Execute the exact shipping code path manually on the heaviest real-world dataset/machine/workload (not a small unit test).
  - Record actual **wall-clock time to 100% completion**.
  - Verify foreground responsiveness / locking / memory during the run.
- [ ] **End-State Verified:** Measure actual observable outcome on the real system (not logical counters—real OS bytes, real wall-clock p95, real bill/tokens, real user experience).
- [ ] **Final Before/After Report:** Show baseline → result with `% of total` improvement across real workloads.
