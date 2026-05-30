---
description: Review the current diff against the review checklist
---

# /review-pr

Adopt review-agent and run .claude/rules/review-checklist.md against the working diff.

## Steps
1. Collect the diff (git diff). 2. Walk every checklist item. 3. Report pass/fail with rule citations + a merge recommendation.

## Guardrails
Obey all .claude/rules/ and .claude/context/company-context.md. Cite the rule behind each decision.
