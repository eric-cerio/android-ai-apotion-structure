---
name: ui-state-generator
description: Generate an immutable UiState model for a screen.
---

# ui-state-generator

## When to use
Defining the state contract before building a screen.

## Reads
- .claude/rules/compose-rules.md

## Steps
1. Model loading/content/empty/error as a sealed UiState or flags. 2. Keep it immutable + stable. 3. Provide preview fixtures.

## Output
An immutable, stable UiState + preview fixtures.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
