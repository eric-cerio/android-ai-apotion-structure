# Android AI Workflow
### How a `.claude/` operating system accelerates Android development

A portable system of agents, skills, rules, workflows, and context that lets AI-assisted
development run at speed while staying inside our architecture and compliance lines —
across both Android projects.

---

## Slide 1 — Workflow

**One command drives the whole feature.**

`/create-feature` chains specialized agents in the right order, so AI work follows the same
path our best engineer would:

```
architect → api → domain → ui → testing → review
```

- **Specialized agents** each own one layer and read only the context they need.
- **Reusable skills** (31 generators) turn an API contract or a screen spec into compiling code.
- **Workflows** package multi-step pipelines: new feature, XML→Compose migration, new API, hotfix, release, perf.

*Impact: less prompt-engineering per task, repeatable output, and the same flow on both projects.*

---

## Slide 2 — Delivery

**Faster, more consistent shipping.**

- `api-to-usecase-generator` produces the full path — Retrofit service → DTO → mapper → repository → use case → DI → tests — in one pass.
- `compose-ui-generator` emits a stateless, themed screen with loading/content/empty/error states and previews.
- Templates give canonical scaffolds, so every feature starts from the same proven structure.

*Impact: feature scaffolding drops from hours to minutes, and the generated code already matches our conventions — less rework before merge.*

---

## Slide 3 — Documentation

**Knowledge lives in the repo, not in people's heads.**

- `context/` holds persistent project knowledge: architecture, modularization, conventions, security.
- `company-context.md` carries org-wide constraints (compliance, brand, supported platforms) and **overrides** project defaults — guidance stays consistent across both apps.
- `documentation-generator` writes KDoc and ADRs; `changelog-generator` keeps the CHANGELOG current.

*Impact: onboarding reads one tree; decisions are recorded as ADRs; the AI explains which rule drove each choice.*

---

## Slide 4 — Quality

**Tests and reviews are built into the pipeline, not bolted on.**

- `testing-agent` generates unit (JUnit5 + MockK + Turbine), Compose UI, and Maestro E2E tests covering happy, error, and edge paths.
- `review-agent` runs `review-checklist.md` as a final gate — architecture, Compose, tests, security, conventions.
- CI enforces ktlint/detekt, the full test suite, and the checklist before merge.

*Impact: every feature ships tested and reviewed to the same bar; no flaky or untested code reaches trunk.*

---

## Slide 5 — Guard rails

**Non-negotiable standards the AI cannot quietly break.**

- `rules/` encode hard constraints: strict Clean Architecture layering, stateless Compose, injected dispatchers, Hilt-only DI.
- **Security rules**: no secrets in source, no PII in logs, encrypted sensitive storage, TLS — with `company-context.md` compliance taking precedence.
- `settings.json` denies risky operations (force-push, reading keystores/`local.properties`).
- When a request conflicts with a rule, the AI **surfaces the conflict** instead of breaking it.

*Impact: speed without drift — AI moves fast inside boundaries that protect architecture, security, and compliance.*

---

### Backbone files
`CLAUDE.md` · `company-context.md` · `architecture-rules.md` · `compose-rules.md` ·
`api-to-usecase-generator.md` · `compose-ui-generator.md` · `review-checklist.md`
