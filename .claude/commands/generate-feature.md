---
description: Scaffold and implement a full feature end-to-end
---

# /generate-feature

Run the create-feature workflow for the feature described in $ARGUMENTS.

## Steps
1. Invoke .claude/workflows/create-feature.md.
2. Chain architect → api → domain → ui → testing → review agents.
3. Stop at review-agent; present the checklist result before merge.

## Guardrails
Obey all .claude/rules/ and .claude/context/company-context.md. Cite the rule behind each decision.
