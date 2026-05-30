# Workflow: Create a feature end-to-end

The primary pipeline. Turns a feature request into a tested, reviewed feature.

## Pipeline
1. **architect-agent** → module plan + public APIs + ordered tasks.
2. **api-agent** → Retrofit service, DTOs, mappers, repository impl, DI (skill: api-to-usecase-generator).
3. **domain-agent** → use cases, domain models, repo interfaces.
4. **ui-agent** → UiState, ViewModel, stateless Compose screen, navigation, previews (skill: compose-ui-generator).
5. **testing-agent** → unit + UI + Maestro tests.
6. **review-agent** → run review-checklist; block on failing hard rules.

## Exit criteria
review-checklist passes; tests green; conventions + security honored.
