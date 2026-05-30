---
name: cicd-generator
description: Generate CI/CD pipeline config.
---

# cicd-generator

## When to use
Setting up or updating CI.

## Reads
- .claude/context/git-workflow.md

## Steps
1. Lint/detekt → unit tests → UI tests → build → Maestro. 2. Cache Gradle. 3. Gate merge on green + checklist.

## Output
A CI pipeline enforcing the quality gates.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
