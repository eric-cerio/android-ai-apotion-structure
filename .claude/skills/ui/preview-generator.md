---
name: preview-generator
description: Generate @Preview functions with fake state.
---

# preview-generator

## When to use
A composable lacks previews.

## Reads
- .claude/rules/compose-rules.md

## Steps
1. Build fake UiState fixtures. 2. Add light + dark previews. 3. Cover key states.

## Output
Light/dark previews covering loading/content/empty/error.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
