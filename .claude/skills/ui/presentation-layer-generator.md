---
name: presentation-layer-generator
description: Generate the full presentation layer (state + VM + screen + nav).
---

# presentation-layer-generator

## When to use
Standing up a feature's UI end to end.

## Reads
- .claude/rules/compose-rules.md, coroutine-rules.md

## Steps
1. UiState. 2. ViewModel (StateFlow + events). 3. Screen. 4. Navigation. 5. Previews + UI test stub.

## Output
Complete presentation layer wired to domain use cases.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
