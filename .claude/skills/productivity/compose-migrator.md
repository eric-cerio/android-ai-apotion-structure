---
name: compose-migrator
description: Migrate XML/View screens to Compose.
---

# compose-migrator

## When to use
Replacing legacy Views with Compose.

## Reads
- .claude/rules/compose-rules.md

## Steps
1. Map View → composable. 2. Extract state to UiState/ViewModel. 3. Remove business logic from UI. 4. Add previews + UI tests.

## Output
A Compose screen replacing the XML, fully tested.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
