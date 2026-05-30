---
name: pr-reviewer
description: Review a PR against the review-checklist.
---

# pr-reviewer

## When to use
Reviewing a diff before merge.

## Reads
- .claude/rules/review-checklist.md and all rules/

## Steps
1. Walk the checklist. 2. Comment per finding with rule citation. 3. Block on failing hard rules.

## Output
A structured review with pass/fail and a merge recommendation.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
