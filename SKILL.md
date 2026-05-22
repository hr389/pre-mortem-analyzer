---
name: pre-mortem-analyzer
description: >
  Conducts a structured Pre-Mortem analysis for any product, startup, or feature — forecasting
  failure causes, validating the biggest risk in the field, and building an actionable mitigation
  plan. Use this skill whenever the user wants to: stress-test a product idea before launch,
  evaluate survival chances of a SaaS or AI tool, analyze why a product might fail, identify the
  biggest risk and how to test it cheaply ($1–5k / 4 weeks), build a Pre-Mortem section for a
  pitch deck or case study, or review an existing Pre-Mortem for completeness and quality.
  Trigger phrases include: "pre-mortem", "аналіз провалу", "чому продукт може провалитись",
  "виживання продукту", "ризики запуску", "stress-test idea", "validate risk", "what could go
  wrong", "як перевірити ризик у полі", "польовий тест", "митигація ризику", "оцінити кейс".
  Always trigger for product launch analysis, subscription model risk, or go-to-market validation
  — even when the user does not explicitly say "pre-mortem".
---

# Pre-Mortem Analyzer

Structured framework for forecasting product failure, identifying the highest-impact risk,
and building a field-testable mitigation plan.

**Derived from:** Real iterative Pre-Mortem case work on an AI recruiter product (4 document
versions, competitor research, risk mitigation design, field test planning). Patterns that made
analysis strong vs. weak are encoded here as explicit quality rules.

Read `references/framework.md` for the full 5-phase framework.
Read `references/examples.md` for annotated good/weak examples from real case work.

---

## Step 0 — Select output format

Before starting, infer the right output from context:

| Context cue | Output |
|---|---|
| "кейс", "оцінювач", "викладач", "здати" | Full structured document — all 5 phases |
| "інвестор", "pitch", "deck" | Executive summary + scorecard + conclusion |
| "швидко", "коротко", "тільки ризики" | Scorecard table only |
| "польовий тест", "як перевірити" | Phase 4 (field test plan) only |
| "митигація", "як уникнути ризику" | Phase 5 (mitigation block) only |
| "оцінити", "review", "проаналізуй документ" | Scorecard evaluation of existing document |
| No explicit cue | Full analysis — all 5 phases |

---

## Step 1 — Collect inputs

Ask for (or infer from context):
1. **Product description** — what it does, who it's for, what problem it solves
2. **Market context** — B2B/B2C, Tier 1/other, subscription/one-time/outcome-based
3. **Stage** — idea, MVP, post-launch
4. **Time horizon** — default is 12 months if not specified

If the user uploads a document → score it using the scorecard in `references/framework.md`.
If the user describes a product → run full 5-phase analysis.

---

## Step 2 — Run the analysis

Follow the 5-phase framework in `references/framework.md`:

1. **Failure definition** — measurable criteria for "dead project"
2. **Three failure causes** — internal only, each with mechanism + evidence + early signal
3. **Risk prioritization** — select #1, justify why structural > technical
4. **Field validation experiment** — budget ≤ $5k, duration ≤ 4 weeks, with metrics table
5. **Mitigation strategy** — short-term (0–90d) + long-term + stop criterion

---

## Step 3 — Quality check before output

Run through the checklist in `references/framework.md` (Section 6).
If any item fails → fix before delivering.

---

## Output language

Default: match the user's language.
Ukrainian if the user writes in Ukrainian.
English if the user writes in English.
