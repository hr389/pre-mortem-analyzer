# pre-mortem-analyzer

A structured skill for Claude that conducts Pre-Mortem analysis on any product — forecasting failure causes, identifying the highest-impact risk, and designing a field-testable mitigation plan.

## What it does

Given a product description, the skill runs a 5-phase framework:

1. **Failure definition** — measurable criteria for "project is dead"
2. **Three failure causes** — internal only, each with mechanism + evidence + early signal
3. **Risk prioritization** — select #1, justify why it's structural
4. **Field validation** — $1–5k / 4-week experiment to confirm or kill the hypothesis
5. **Mitigation strategy** — short-term (0–90d) + long-term + explicit stop criterion

It also scores existing Pre-Mortem documents using a weighted scorecard.

## When it triggers

- `"pre-mortem"`, `"аналіз провалу"`, `"ризики запуску"`
- `"чому продукт може провалитись"`, `"виживання продукту"`
- `"як перевірити ризик у полі"`, `"польовий тест"`
- `"stress-test idea"`, `"what could go wrong"`, `"validate risk"`
- Any product launch or subscription model risk analysis

## Structure

```
pre-mortem-analyzer/
├── SKILL.md                    # Main skill instructions (Claude reads this first)
├── README.md                   # This file
├── references/
│   ├── framework.md            # Full 5-phase framework with quality rules
│   └── examples.md             # Annotated good/weak examples from real case work
└── evals/
    └── evals.json              # 5 test cases for skill validation
```

## Output formats

The skill adapts its output based on context:

| User says | Output |
|---|---|
| "кейс", "оцінювач", "для здачі" | Full structured document — all 5 phases |
| "інвестор", "pitch" | Executive summary + scorecard + conclusion |
| "тільки ризики" | Three causes only |
| "польовий тест" | Phase 4 only (experiment plan) |
| "митигація" | Phase 5 only (mitigation block) |
| "оцінити документ" | Scorecard review of existing Pre-Mortem |
| (no cue) | Full analysis |

## Origin

Built from iterative real-world case work on an AI recruiter product for drivers/couriers (Tier 1 market, subscription model, 4 document versions). Patterns that distinguished strong vs. weak analysis at each phase are encoded as explicit quality rules.

Key lessons encoded:
- Field tests need budget line items, weekly timelines, and binary pass/fail metrics — not "we'll see what happens"
- Risk selection must compare all candidates and explain why structural > technical
- Mitigation must end with an explicit stop criterion — one sentence, one number, one action
- Killer Feature must be labeled and linked to virality, not buried in the LTV section

## Usage

### In Claude.ai / Claude Code (as a skill file)
Install the `.skill` file via the Skills section in your project settings.

### As a system prompt
Copy the contents of `SKILL.md`, `references/framework.md`, and `references/examples.md` into your system prompt or context window.

### For agents via GitHub
Reference raw URLs:
```
https://raw.githubusercontent.com/YOUR_ORG/pre-mortem-analyzer/main/SKILL.md
https://raw.githubusercontent.com/YOUR_ORG/pre-mortem-analyzer/main/references/framework.md
https://raw.githubusercontent.com/YOUR_ORG/pre-mortem-analyzer/main/references/examples.md
```

## Evaluations

5 test cases in `evals/evals.json` cover:
1. Full Pre-Mortem for a new SaaS product
2. Scorecard review of a weak existing document
3. Field test only (partial output mode)
4. English-language output (language matching)
5. Three causes only (partial output mode)

## License

MIT
