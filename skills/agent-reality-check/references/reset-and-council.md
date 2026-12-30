# Context Reset & Multi-Model Competition

Use this for **Protocol 4 (Kill Thread Poisoning)** whenever an agent thread gets anchored to timid compromises, over-engineered workarounds, or circular pushback.

---

## 1. Poisoned-Thread Detection

In long conversations, earlier conservative arguments act as gravitational anchors—even if you switch models mid-thread, the new model reads the prior rationalizations and inherits the bias.

**Stop iterating in the current thread and Reset if:**
- 2+ turns have been spent tuning a weak workaround (`<50%` of the desired outcome)
- The agent keeps returning to the same complex escape hatch (e.g., caching, compression, extra layers) instead of testing the simple hypothesis
- The agent is defending its earlier design instead of testing the user's pushback

---

## 2. Sterile Reset Brief Template

Hand this to a **brand-new thread or fresh delegate**. **Crucial:** Include ONLY measured facts, constraints, and the sandbox—never paste the old thread's failed debates or conservative caveats.

```markdown
# Reset Brief: <Problem>

## 1. Ground Truth (Measured)
- **Total Denominator:** <exact real-world baseline>
- **Irreducible Core:** <essential value unit & its % of total>
- **Target Goal:** <bold target>
- **Impact Floor:** Ignore single changes below <X>% of total.

<Paste Denominator Breakdown Table>

## 2. Real Usage Evidence
- <Bullet measured hit rates, caller audits, or traces that settle "what if it's used?">

## 3. Prior Art
<Paste 3–5 peer tool table>

## 4. Real-World Sandbox
- Isolated baseline path: `<absolute path>`
- Clone before testing; never mutate live state or baseline.

## 5. Hard Constraints
1. **Hit the Target Goal empirically** on a clone of the real sandbox (not estimates).
2. **Simple/bold first:** Test removing, skipping, expiring, or simplifying before proposing complex workarounds.
3. **No hypotheticals or doc-lawyering:** Only verified live callers and real usage data count. Stale internal docs can be updated.
4. **Measure full-scale operational runtime** (not just toy fixtures).
5. **Deliverable:**
   - Exact mechanism + smallest clean diff / opt-in rollout plan
   - Measured before/after scorecard from the real sandbox
   - Real correctness hazards only (`[EXPLODING TOY]` items—races, corruption, core regressions)
```

---

## 3. Multi-Model Competition Protocol

Different frontier models have different blind spots (one may stubbornly defend a complex workaround while another accepts the telemetry and designs the clean fix).

When a high-leverage decision is stuck:
1. Run **2–3 distinct strong models** in parallel on the **exact same Reset Brief and Sandbox**:
   - In T3 Code: call `orchestrator_capabilities`, then launch parallel `delegate_task` runs across distinct providers/models.
   - Outside T3 Code: launch independent sessions/subagents with the identical Reset Brief.
2. **Force comparable output** using the scorecard below so eloquent prose cannot disguise weak numbers.

### Objective Comparison Scorecard

| Criterion | Model A | Model B | Model C | Selection Rule |
|---|---|---|---|---|
| **Measured % of Total Goal Achieved** | | | | Disqualify `<50%` of target |
| **Approach Simplicity (Diff / Complexity)** | | | | Prefer removing/simplifying over adding layers |
| **Measured Regressions (Latency / UX / Reliability)** | | | | Reject unmeasured claims or real regressions |
| **Worst-Case Operational Runtime** | | | | Must finish in practical time on real heavy load |
| **Irreducible Core Safety** | | | | Zero unverified loss of core functionality/data |

**Decision rule:** Pick the simplest approach that empirically hits the target on real scale—even if another model wrote a longer, more "thorough-sounding" defense of a complex compromise.
