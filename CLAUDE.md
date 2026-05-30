# CLAUDE.md — Android AI Workflow

This file is the entry point for Claude Code in this repository. Read it first, then load
the relevant `.claude/` files for the task at hand.

## What this repo is
A multi-module Android application built with Kotlin, Jetpack Compose, and Clean Architecture.
This `.claude/` system encodes how we build features so that AI-assisted development is fast,
consistent, and safe.

## How to use this system
1. **Company level** — read `.claude/context/company-context.md` for org-wide constraints
   (security posture, compliance, supported platforms, brand). These override defaults.
2. **Project level** — read the relevant files under `.claude/context/` for architecture and conventions.
3. **Rules** — files under `.claude/rules/` are NON-NEGOTIABLE. If a rule conflicts with a request,
   surface the conflict instead of silently breaking the rule.
4. **Agents** — `.claude/agents/` define specialized personas. Adopt the persona that matches the layer
   you are working in.
5. **Skills** — `.claude/skills/` are reusable generators. Invoke the matching skill before hand-writing code.
6. **Workflows** — `.claude/workflows/` chain agents + skills into end-to-end pipelines.
7. **Commands** — `.claude/commands/` are slash-command entry points that kick off workflows.
8. **Templates** — `.claude/templates/` are the canonical scaffolds to copy from.

## Recommended execution flow
```
/create-feature
   → architect-agent  (plan modules + boundaries)
   → api-agent        (network + DTOs)
   → domain-agent     (use cases + models)
   → ui-agent         (Compose screens + state)
   → testing-agent    (unit + UI tests)
   → review-agent     (review-checklist gate)
```

## Backbone files (read these first)
- `CLAUDE.md` (this file)
- `.claude/context/company-context.md`
- `.claude/rules/architecture-rules.md`
- `.claude/rules/compose-rules.md`
- `.claude/skills/data/api-to-usecase-generator.md`
- `.claude/skills/ui/compose-ui-generator.md`
- `.claude/rules/review-checklist.md`

## Hard constraints (summary — full text in rules/)
- Strict layering: `presentation → domain ← data`. Domain has zero Android/framework imports.
- All async work uses coroutines + Flow. No blocking calls on the main dispatcher.
- DI via Hilt. No service-locators, no manual singletons.
- UI is stateless Compose driven by an immutable `UiState`; ViewModels expose `StateFlow`.
- Every public use case and ViewModel ships with unit tests. Every screen ships with a Compose UI test.
- No secrets in source. No PII in logs.

## When in doubt
Prefer surfacing a question over guessing. Cite which rule/context file drove a decision.
