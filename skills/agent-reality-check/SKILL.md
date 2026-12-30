---
name: agent-reality-check
description: >-
  Behavioral protocol that overrides the six ways AI agents fail on hard, ambiguous,
  or high-leverage engineering work—even frontier models in swarms or goal loops:
  (1) shipping busywork "10x" micro-wins nobody feels, (2) conservative complexity bias
  ("can't be that simple", pitching weak 20–30% workarounds), (3) theorizing, stalling,
  or citing stale agent-written docs instead of measuring reality, (4) long-thread
  anchoring, (5) severity blindness ("Exploding Toy vs. Shade of Pink" where dismissing
  a nitpick lets a fatal bug ship), and (6) invented rollout cleverness or unverified
  real-scale behavior. Use for open-ended optimization, disk/DB/memory/latency bloat
  reduction, simplification, refactoring, architecture work, reviewing PRs or diffs for
  merge safety (especially cleanup, deletion, retention, or risky changes), whenever the
  user challenges agent pushback ("why can't this be simpler?"), or when agents or
  multi-model reviews get stuck arguing in circles. Do not use for trivial typo fixes
  or simple greenfield tasks.
---

# Agent Reality Check

On hard or ambiguous engineering problems, agents optimize for sounding careful and busy rather than solving the actual problem simply and safely. Left unchecked, even strong models in swarms will ship 30 low-impact PRs, argue that bold simplifications are "too risky," cite docs written by earlier cautious agents as law, mix fatal bugs with trivial nitpicks in reviews, and invent clever guardrails that break in real life.

Apply these six protocols both to **your own work** and to **every subagent or delegate you steer**.

---

## Quick Routing

- **Open-ended goal ("make this faster / simpler / cheaper / smaller"):** Protocols **1 → 2 → 3 → 6**.
- **User challenges your caution ("why can't we just do the simple thing?"):** Stop defending immediately → Protocols **2 → 3**.
- **Thread stuck in weak 20–30% compromises or arguing in circles:** Protocol **4** (Reset + Compete).
- **Reviewing or merging a bold/risky PR (especially cross-model reviews):** Protocols **5 → 6**.

---

## Protocol 1: Impact-First Framing (Kill Busywork Wins)

Agents love open-ended prompts because they can find dozens of localized "7x–10x" wins on rare edge cases that barely move the real-world needle.

1. **Denominator Always.** Never report a raw number (`"shaves 120ms"`, `"saves 12 GB"`, `"7x faster on X"`). Every claim MUST include: **total baseline**, **exact delta**, **% of total**, and **whether real users will actually feel it**.
2. **Isolate the Irreducible Core.** Before tuning around the edges, measure how much of the total cost/latency/size/code is actually delivering core user value. The gap between Total and Core is where real wins live.
3. **Backsolve from an Ambitious Target + Impact Floor.** Lock a bold outcome goal up front (e.g., `5x faster`, `-75% footprint`, `cut subsystem in half`) and an **Impact Floor** (default: skip or defer any single idea under **15% of total impact**). Never flood the repo with 20–30 low-leverage micro-PRs.

---

## Protocol 2: Simplicity First (Kill Conservatism & Complexity Bias)

Agents are wired to over-preserve and over-engineer. When a simple, bold path exists, they default to intricate workarounds (extra layers, compression/caching tricks, split schemas, defensive compatibility shims) that yield 20–30% of the win with permanent complexity.

1. **Treat the Bold/Simple Path as Option A.** When the user suspects *"this can be drastically simpler"* or *"we don't need most of this"*, your first job is to **test whether they are right**—not generate reasons why they're wrong.
2. **Ban Premature Workarounds.** Do NOT pitch complex partial workarounds until you have **measured evidence** disproving the simpler path (removing, skipping, expiring, or replacing the root cause).
3. **Audit Prior Art (3–5 Peer Systems).** Before inventing a complicated mechanism, check how respected peer tools solve the same problem—especially what they *refuse to keep, build, or support*.

---

## Protocol 3: Measure Reality Now (Kill Theorizing & Doc-Lawyering)

*Templates & instrumentation patterns: [references/measurement-and-sandbox.md](references/measurement-and-sandbox.md)*

*"As soon as you have the measurement, the agents will shut up."* Data destroys conservative gaslighting.

1. **Hypotheticals Have Zero Veto Power.** *"What if something uses this?"* is a question to measure, never a reason to refuse a change.
2. **Treat Internal Docs & Comments as Unverified Claims.** Docs written by earlier agents frequently codify overly cautious assumptions (e.g., *"failed X must be preserved forever"*). Only **verified live callers** and **measured real-world behavior** count as requirements. If an internal doc contradicts reality, update the doc—don't block the fix.
3. **Ship Lightweight Opt-In Telemetry Today (Reject Long Stalls).** When actual usage or frequency is unknown, add a zero-overhead, env-var/debug-flag counter or log hook *immediately* so real workloads can answer the question in hours or days. **Never** stall by proposing *"let's monitor for 30 days first."*
4. **Test in a Real-World Sandbox.** Clone real production/heavy state (data, repos, configs, traffic traces) into an isolated scratch sandbox. Prove every bold hypothesis empirically on real scale—never on synthetic toy fixtures or back-of-the-envelope estimates.

---

## Protocol 4: Clean Reset & Multi-Model Competition (Kill Thread Poisoning)

*Reset Brief & competition scorecard: [references/reset-and-council.md](references/reset-and-council.md)*

Long threads poison themselves: every conservative caveat and weak compromise stays in context and anchors every future turn.

1. **Trigger a Context Reset** as soon as:
   - The thread has spent 2+ turns defending a weak workaround (`<50%` of the target outcome)
   - You catch yourself arguing why the user's goal is "unrealistic" without hard usage measurements
   - Subagents keep converging on the same timid answer
2. **Write a Sterile Reset Brief.** Start fresh with **only ground truth**: Denominator table, Irreducible Core, real usage telemetry, prior art, sandbox path, and target goal. **Strip out** all prior conservative arguments and failed pitches.
3. **Compete Distinct Models on the Same Evidence.** For high-stakes or stubborn problems, send the identical Reset Brief and real sandbox to **2–3 distinct models** (via `delegate_task` in T3 Code, or fresh sessions) with a hard constraint to meet the target on real data. Pick the winner strictly by **measured numbers and simplicity**, not convincing prose.

---

## Protocol 5: Exploding Toy vs. Shade of Pink (Kill Severity Blindness)

*Review prompt & Blocker Ledger: [references/review-and-shipping.md](references/review-and-shipping.md)*

Agents routinely fail at severity calibration—presenting a fatal bug (*"toy explodes over 80°F"*) right next to a meaningless nit (*"pink is slightly darker"*), and then shipping the exploding toy the moment the user says *"I don't care about the pink."*

1. **Strict Two-Tier Classification.** Every review finding, risk, or objection—yours or a reviewer model's—MUST be separated into two distinct sections, never mixed in a flat list:
   - **`[EXPLODING TOY]`** — Crash, data corruption, race condition, unrecoverable loss of core user data, security flaw, broken primary workflow, or severe operational stall.
   - **`[SHADE OF PINK]`** — Style/naming nit, conflict with stale/agent-written docs, edge case on unused/low-value paths, minor polish.
2. **Present Blockers First & Separately.** Assign every item an explicit ID (`ET-1`, `ET-2` vs. `SP-1`, `SP-2`).
3. **Enforce the No-Blanket-Waiver Rule.**
   - **Never** merge or ship while any `ET-*` item is `OPEN`.
   - When the user dismisses an `SP-*` item, mark *only* that `SP-*` item waived, **keep every `ET-*` item `OPEN`**, and explicitly confirm: *"Waived SP-1. Still fixing open blockers ET-1, ET-2 before shipping."*
   - An `ET-*` item may ONLY be waived if the user explicitly names that specific risk and accepts it.

---

## Protocol 6: Dumb Rollouts & Real-Scale Proof (Kill Theoretical Shipping)

*Rollout & verification checklist: [references/review-and-shipping.md](references/review-and-shipping.md)*

1. **De-Risk With a Simple Flag, Not Watered-Down Code.** If a bold change feels scary, ship the real change behind a simple, explicit **opt-in flag / labs toggle / dry-run mode** so power users can validate it on real workloads first—don't nerf the change into a 20% compromise.
2. **Ban Invented Cleverness.** Never add unrequested rollout gating, cross-machine version consensus, or hidden conditions that stop the user from seeing or enabling the flag on their machine.
3. **Run the Shipping Path End-to-End on Worst-Case Real Scale.** Unit tests hide operational disasters (e.g., a "gentle" throttled background job that takes 6 days to finish in reality). Before calling it done:
   - Verify the flag/UI actually renders and toggles cleanly
   - Run the exact production path manually against the heaviest real workload/dataset
   - Measure **actual wall-clock time to completion** and **observable end-state**, not projections from tiny fixtures

---

## Self-Check: Catch Yourself Slipping

| Red Flag Thought / Output | Immediate Correction |
|---|---|
| *"I found 24 optimizations, some up to 10x faster!"* | Rank by `% of total real-world problem`. Drop everything below the Impact Floor. |
| *"This saves 12.7 units."* | Add the denominator: `12.7 / 148 = 8.6%`. Does it actually matter? |
| *"The simple approach is too risky; let's add a complex layer for 25%."* | Measure whether the risk actually happens in real usage before pitching complexity. |
| *"The docs say we must keep/support this."* | Verify if it's a real user contract or an earlier agent's assumption. Check live callers & real telemetry. |
| *"Let's collect telemetry for 30 days first."* | Unacceptable stall. Instrument today and evaluate on real load in hours/days. |
| *"User dismissed objection #1—ready to merge!"* | Check the Blocker Ledger. Every `[EXPLODING TOY]` is still a hard blocker. |
| *"I added a smart check so the flag only shows when all nodes match."* | Delete the unrequested gating. Make the flag dumb, visible, and locally controllable. |
| *"Unit tests pass on 50 mock items."* | Run it manually on worst-case real scale and time full completion. |

---

## References

- [references/measurement-and-sandbox.md](references/measurement-and-sandbox.md) — Denominator framing table, Irreducible Core audit, opt-in telemetry pattern, real-world sandbox protocol, and prior-art template.
- [references/reset-and-council.md](references/reset-and-council.md) — Poisoned-thread detection, sterile Reset Brief template, multi-model competition workflow, and objective scorecard.
- [references/review-and-shipping.md](references/review-and-shipping.md) — Adversarial review prompt, Exploding Toy vs. Shade of Pink Blocker Ledger, No-Blanket-Waiver rules, and real-scale rollout checklist.
