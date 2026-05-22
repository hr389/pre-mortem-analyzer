# Pre-Mortem Framework — Full Reference

## Table of Contents
1. [Phase 1 — Failure Definition](#phase-1)
2. [Phase 2 — Three Failure Causes](#phase-2)
3. [Phase 3 — Risk Prioritization](#phase-3)
4. [Phase 4 — Field Validation Experiment](#phase-4)
5. [Phase 5 — Mitigation Strategy](#phase-5)
6. [Quality Checklist](#quality-checklist)
7. [Scorecard — Evaluating Existing Documents](#scorecard)
8. [Competitor Benchmark Rules](#competitors)
9. [Killer Feature + LTV Connection](#ltv)

---

## Phase 1 — Failure Definition {#phase-1}

**Goal:** measurable criteria for "this project is dead" — established before any analysis.

**Required outputs:**
- 3–5 specific, measurable failure signals
- Time horizon stated explicitly (default: 12 months)
- Distinguish "product exists but isn't needed" from "product doesn't work technically"

**Quality bar:**

| ✅ Strong | ❌ Weak |
|---|---|
| `churn > 40% after month 1` | "not profitable" |
| `< 5 paying clients/month` | "users don't like it" |
| `NPS < 6 among recruiters` | "no traction" |
| `hire rate unchanged vs. baseline` | "not growing fast enough" |

**If input is vague:** Ask — "How will you know it's time to shut down? Give me one number."

---

## Phase 2 — Three Failure Causes {#phase-2}

**Goal:** 3 most likely internal reasons the product dies.

**Mandatory rules:**
1. **Internal only** — no war, recession, "competitor launched". Focus on what the team controls.
2. **Each cause needs a mechanism** — not "bad product" but the specific failure chain
3. **Each cause needs evidence** — benchmark, competitor data, market pattern

**Structure per cause:**
```
[Title]
→ Core risk: what specifically fails
→ Failure chain: how this leads to project death (step by step)
→ Evidence: why this is likely (competitor data, benchmark, market pattern)
→ Early signal metric: one measurable indicator this is happening NOW
```

**Common cause categories for SaaS / AI products:**

| Category | Description |
|---|---|
| Product complexity trap | Built a feature, not a workflow. Users don't change behavior. |
| Distribution gap | Tool works, but no one comes. No own pool, no traffic, no channel. |
| Compliance / trust gap | Can't meet regulated segment requirements. Legal exposure on client side. |
| Pricing / value mismatch | Client pays for tool, expects outcome. Perceived value < price. |
| Wrong ICP | Built for enterprise, priced for SMB — or vice versa. |
| Network effect dependency | Value requires many users, but can't get first 100. |

---

## Phase 3 — Risk Prioritization {#phase-3}

**Goal:** select the ONE highest-impact risk from Phase 2 and justify.

**Selection criteria — pick the risk that is:**
- **Structural** — can't be fixed by code iteration alone (distribution gap > technical bug)
- **Day-1 impact** — kills value before the product can prove itself
- **Not easily copyable fix** — compliance moat, network effect, data advantage take years

**Output format:**
```
Selected risk: [name]

Why this over the others:
  - [Risk A]: can be mitigated by [X] in [timeframe] → not structural, lower priority
  - [Risk B]: serious but solvable via partnership → workable path exists
  - [Risk C — SELECTED]: structural, day-1 impact, can't be coded away → highest priority

Early signal metric:
  If [specific measurement] is below [threshold] after [N weeks] → risk confirmed, stop or pivot.
```

---

## Phase 4 — Field Validation Experiment {#phase-4}

**Goal:** real-world test that confirms or kills the risk hypothesis within constraints.

**Hard constraints:** budget ≤ $5,000 · duration ≤ 4 weeks

**Required elements — all 5 must be present:**
1. **Hypothesis** — one sentence: "If we do X, we expect Y — which proves/disproves Z"
2. **Method** — specific steps, who does what, which tools
3. **Budget breakdown** — line items, not a single number
4. **Weekly timeline** — Week 1 / 2 / 3 / 4 with specific deliverables
5. **Success/failure metrics table** — metric name / fail threshold / success threshold

**Method selection by risk type:**

| Risk type | Recommended method |
|---|---|
| Distribution / no candidate pool | Manual outreach sprint (WhatsApp/SMS/email) + small paid traffic test |
| Value perception / willingness to pay | Concierge pilot with 1 real client, manual workflow simulation |
| Compliance readiness | 5 customer discovery calls with regulated-segment buyers |
| Pricing / WTP | Landing page + fake-door test |
| Channel fit (messenger) | A/B message variants, measure response rate + completion rate |
| ICP mismatch | Sales discovery: pitch to 10 target companies, count serious responses |

**Anti-pattern to reject:**
> "We'll post on social media and see if people respond"

This is not a field test. A field test has: specific target audience, specific ask, specific measurement, specific pass/fail threshold.

**Budget breakdown template:**
```
Method: [name]
Total: $X

Line items:
- WhatsApp Business API / SMS tool: $Y
- Paid ads (if applicable): $Y
- Job board access / data tools: $Y
- Team time (hrs × rate): $Y
- Contingency: $Y
```

---

## Phase 5 — Mitigation Strategy {#phase-5}

**Goal:** actionable plan at two time horizons + explicit stop criterion.

**Structure:**

```
5.1 Short-term (0–90 days) — actions regardless of field test result
    [3–5 specific actions, each with: what to do → why it reduces risk]

5.2 Long-term (product-level) — how the product structurally solves this
    [2–3 product decisions that shrink the risk over time]

5.3 If risk confirmed — what next
    Pivot A: [description + rationale]
    Pivot B: [description + rationale]

    STOP CRITERION:
    If [X] after [Y weeks of testing] → close or commit to pivot. No partial measures.
```

**Quality bar:**

| ✅ Strong | ❌ Weak |
|---|---|
| "Partner with Checkr — compliance covered in 30 days, margin −15% but regulated clients unlocked" | "Improve our compliance story" |
| "Integrate with Indeed API day 1 — bypasses cold-start candidate pool problem" | "Build partnerships" |
| "If 0 of 5 pilot clients pay after 4 weeks → pivot to tool-only positioning" | "Monitor and reassess" |

---

## Quality Checklist {#quality-checklist}

Before delivering any Pre-Mortem, verify all 11 items:

- [ ] Failure definition has ≥ 3 specific, measurable signals
- [ ] Time horizon is explicitly stated
- [ ] All three causes are internal (zero external factors like war/recession/competition)
- [ ] Each cause has a failure chain (mechanism), not just a label
- [ ] Each cause has evidence (data point, benchmark, competitor proof)
- [ ] Each cause has an early signal metric
- [ ] Risk selection is justified — explains why this one over the other two
- [ ] Field test has budget line items (not one total number)
- [ ] Field test has weekly timeline
- [ ] Field test has a success/failure metrics table with thresholds
- [ ] Mitigation ends with an explicit stop criterion (one sentence, one number)

---

## Scorecard — Evaluating Existing Documents {#scorecard}

Use when asked to **review** rather than **create** a Pre-Mortem.

| Block | Weight | What makes it strong | Common weaknesses |
|---|---|---|---|
| Failure definition | 15% | Specific metrics, time-bound | Vague ("not profitable") |
| Three causes | 20% | Internal, mechanism + evidence + signal | External causes, no evidence |
| Risk selection | 10% | Justified choice, structural logic | Chosen arbitrarily |
| Field test | 25% | Budget items, weekly timeline, metrics table | 3 lines, no plan |
| Mitigation | 20% | Two horizons + explicit stop criterion | Scattered, no stop |
| Competitor benchmark | 10% | Named players, real data, fit rationale | Missing or name-only |

**Score interpretation:**
- **8.5–10.0** → Ready to present to investor / evaluator
- **7.0–8.4** → Strong draft, 1–2 blocks need targeted work
- **5.5–6.9** → Solid foundation; field test and mitigation need rebuilding
- **< 5.5** → Structural rework needed; surface the gaps explicitly

**How to score:** for each block, rate 1–10, multiply by weight, sum. Show per-block scores + weighted total + 2–3 priority fixes.

---

## Competitor Benchmark Rules {#competitors}

Include a competitor table when:
- Product operates in an existing category
- Evaluator / investor will ask "who else does this?"
- Risk causes reference competitor advantages as evidence

**Minimum columns:**

| Column | What to show |
|---|---|
| Company | Name |
| Product essence | 1–2 sentences |
| Pricing model | Model type + any public numbers |
| Channel fit | WhatsApp ✔/✗, Telegram ✔/✗, SMS ✔/✗ |
| Fit to specific problem | ★ rating (1–5) with one-line rationale |
| Key public result | One metric, not a marketing claim |
| Key limitation | What they can't do for this use case |

**Rule:** never list competitors without showing WHY the analyzed product has a gap or advantage vs. each one. A list of names without positioning is not analysis.

---

## Killer Feature + LTV Connection {#ltv}

These are **outputs of the Pre-Mortem**, not separate topics. Risk analysis drives product decisions.

| If biggest risk is... | Killer Feature should address... | LTV mechanism should be... |
|---|---|---|
| No candidate/user pool | Feature that builds data lock-in over time | Private database (operational lock-in, can't export) |
| Low value perception | Feature generating measurable outcome proof | Market intelligence (weekly habit, frequency) |
| Easy to copy | Feature requiring network to have value | Cross-employer / cross-user rating (network effect) |
| Compliance gap | Feature reducing legal exposure for client | Compliance audit trail (switching cost) |
| ICP mismatch | Feature hyper-specific to one vertical | Deep vertical data (moat through specialization) |

**Killer Feature naming rule:** must be explicitly labeled as "Killer Feature" and linked to virality — why does this feature make users recommend the product to others for free? If it's buried in the LTV section without this label, it fails the ТЗ requirement.
