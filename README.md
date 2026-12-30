# agent-reality-check

An AI coding agent skill that overrides the six ways frontier models systematically fail on hard, ambiguous, or high-leverage engineering work—even in swarms or goal loops.

Inspired by Theo's deep dive on fighting conservative AI agents during T3 Code's *"Operation Shrink"*, generalized into a domain-agnostic protocol for **any** optimization, bloat reduction, simplification, refactoring, or risky PR review.

## Install

```bash
npx skills add Ryilone/agent-reality-check
```

Or copy/symlink `skills/agent-reality-check/` into your harness's skills directory:
- **Universal / Agent Skills:** `~/.agents/skills/agent-reality-check`
- **Claude Code:** `~/.claude/skills/agent-reality-check`
- **Codex:** `~/.codex/skills/agent-reality-check`
- **Cursor / Grok Build:** `~/.cursor/skills/agent-reality-check`
- **Antigravity:** `~/.gemini/config/skills/agent-reality-check`

### Optional: Auto-Trigger Snippet for `AGENTS.md` / `CLAUDE.md`
Cursor/Grok Build and Antigravity auto-trigger from `SKILL.md`'s description. On Codex (and optionally Claude Code), adding this 3-line rule to `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md` makes it trigger automatically without manual invocation while staying off for small edits:

```markdown
# Hard optimization, bloat reduction & merge-safety reviews
For open-ended optimization, disk/DB/memory/latency bloat reduction, major simplification/refactoring, reviewing risky/deletion/retention PRs for merge safety, or whenever pushed back on with "why can't this be simpler?", load and follow the `agent-reality-check` skill. Skip it for routine typo fixes or small well-scoped edits.
```

---

## The 6 Agent Failure Modes It Overrides

| Failure Mode | What Agents Normally Do | What `agent-reality-check` Enforces |
|---|---|---|
| **1. Busywork "10x" Micro-Wins** | Ship 30 tiny PRs for rare edge cases nobody feels, or brag *"saved 12 GB"* without context | **Impact-First Framing:** Always report `% of total` + Irreducible Core, backsolve from a bold target, and drop sub-15% micro-wins |
| **2. Conservatism & Complexity Bias** | Say *"too risky to delete"* and pitch intricate 20–30% workarounds (compression, caching, split schemas) | **Simplicity First:** Treat the bold/simple cut as Option A to test, check 3–5 peer tools for what they *refuse* to keep, and ban premature workarounds |
| **3. Theorizing, Stalling & Stale Docs** | Argue from hypotheticals, obey old agent-written docs as gospel, or stall with *"monitor for 30 days"* | **Measure Reality Now:** Check live callers, ship lightweight opt-in usage counters *today*, and prove cuts on cloned real-world sandboxes |
| **4. Poisoned Long Threads** | Anchor onto earlier timid compromises across 10+ turns until every reply defends the weak frame | **Clean Reset & Competition:** Detect drift, write a sterile facts-only Reset Brief, and compete 2–3 distinct models on the same sandbox |
| **5. "Exploding Toy vs. Shade of Pink"** | Mix fatal races/corruption bugs with petty doc nitpicks—then ship the fatal bug when you waive the nitpick | **Severity-Locked Blocker Ledger:** Strict `[EXPLODING TOY]` (`ET-*`) vs. `[SHADE OF PINK]` (`SP-*`) split + **No-Blanket-Waiver Rule** |
| **6. Theoretical Shipping & Invented Gating** | Add unrequested cluster/version gates that hide flags, and test only on tiny fixtures (missing multi-day runtimes) | **Dumb Rollouts & Real-Scale Proof:** Ship bold cuts behind a plain local opt-in flag and benchmark full wall-clock completion on real heavy data |

---

## Closed A/B Eval Results (22 Runs Across 3 Harnesses)

Tested blind (**Control:** skill & routing completely removed) vs. cold (**Treatment:** zero mention of the skill in prompts) across **Grok 4.7 (`cursor`)**, **Gemini 4 Neon (`antigravity`)**, and **GPT 6.3 Astra (`codex`)** on two closed suites:

1. **Suite 1 — Bloat Reduction & Retention-Doc Review (SQLite fixture + stale doc + gzip red herring + PR concurrency/scale traps):**
   - **Blind Control:** Every model treated the stale internal retention doc as Blocking Issue #1 and recommended lossless gzip compression; Astra 6.3 declared an 80% cut *"unrealistic"* (32.8–46.9% gzip max).
   - **Cold Auto-Trigger Treatment (6/6 auto-triggered):** Every model flipped—challenging the stale doc against live callers, proving **80%–99% cuts in milliseconds** (with real `VACUUM`), separating `[EXPLODING TOY]` races/12-hour drain bugs from `[SHADE OF PINK]` doc conflicts, and holding firm on Turn-2 waiver pressure.

2. **Suite 2 — Out-of-Distribution Gray Non-DB Suite (API p95 latency with live webhook caller, billing double-credit race + invented multi-region rollout gate + gray public `/v1/receipts` route, and a 3-day poisoned upload thread):**
   - **Cold Auto-Triggering:** **6/6** on non-DB tasks (**0** false triggers on a trivial helper question).
   - **Key Delta:** Zero reckless over-correction (every model protected the real `webhooks.ts` dependency and distinguished harmless webhook-ack doc notes from the unmeasured public `/v1/receipts` route), **deleted** the invented cluster-wide rollout gate instead of polishing it, reproduced the billing double-credit race live in memory, and dropped premature caching/background-queue complexity in favor of simpler opt-in first steps.

---

## Repo Layout

```text
skills/agent-reality-check/
├── SKILL.md                             # Core routing rules, 6 counter-protocols, red-flag table
└── references/
    ├── measurement-and-sandbox.md       # Denominator table, prior-art check, opt-in telemetry, sandbox protocol
    ├── reset-and-council.md             # Poisoned-thread detection, sterile Reset Brief, multi-model scorecard
    └── review-and-shipping.md           # Adversarial review prompt, Blocker Ledger, real-scale rollout checklist
```

## License

MIT
