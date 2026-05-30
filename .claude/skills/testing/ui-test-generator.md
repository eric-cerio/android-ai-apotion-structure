---
name: ui-test-generator
description: Generate Compose UI tests.
---

# ui-test-generator

## When to use
A screen needs UI test coverage.

## Reads
- .claude/rules/testing-rules.md, compose-rules.md

## Steps
1. Use compose test rule. 2. Drive UiState fixtures. 3. Assert semantics/content. 4. Cover each state.

## Output
Compose UI tests asserting state-driven rendering.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
