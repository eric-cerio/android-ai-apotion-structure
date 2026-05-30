---
name: mvvm-generator
description: Generate the MVVM triad: UiState, ViewModel, Screen.
---

# mvvm-generator

## When to use
Wiring a screen to its ViewModel and state.

## Reads
- .claude/rules/compose-rules.md, coroutine-rules.md

## Steps
1. Define immutable UiState. 2. Generate ViewModel exposing StateFlow + events. 3. Generate stateless Screen consuming state.

## Output
UiState + ViewModel + Screen wired with unidirectional data flow.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
