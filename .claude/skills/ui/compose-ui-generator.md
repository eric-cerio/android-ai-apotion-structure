---
name: compose-ui-generator
description: Generate a complete stateless Compose screen with components, states, and previews.
---

# compose-ui-generator

## When to use
Building or revising a screen UI.

## Reads
- .claude/rules/compose-rules.md
- .claude/context/compose-guidelines.md
- .claude/templates/compose-screen-template/

## Steps
1. Read the UiState contract. 2. Generate a stateless screen root taking UiState + event lambdas.
3. Decompose into small composables using design-system tokens only.
4. Render loading/content/empty/error explicitly.
5. Add light + dark @Preview with fake UiState.
6. Ensure stability (stable params, keys, remember).

## Output
A stateless, previewable Compose screen with all UI states handled, zero business logic, zero literals.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
