# Review Checklist (FINAL GATE)

Reviewer (review-agent) must verify each item. Any unchecked HARD item blocks merge.

## Architecture (HARD)
- [ ] Dependency direction respected (`presentation → domain ← data`).
- [ ] No framework imports in domain.
- [ ] Repositories: interface in domain, impl in data; no DTOs leak upward.
- [ ] UI calls use cases, not repositories.
- [ ] No feature-to-feature dependency.

## Kotlin / Coroutines
- [ ] No `!!`; nullability handled.
- [ ] Dispatchers injected; no main-thread blocking.
- [ ] Errors modeled as sealed/Result across layers.

## Compose (HARD)
- [ ] Composables stateless; state hoisted.
- [ ] No business logic in UI.
- [ ] Design-system tokens used; no literals.
- [ ] Loading/content/empty/error states handled.
- [ ] Previews present (light + dark).

## Testing (HARD)
- [ ] Use cases + ViewModels unit-tested.
- [ ] Screen has a UI test; critical journey has Maestro flow.
- [ ] Happy + error + edge covered; no flaky tests.

## Security (HARD)
- [ ] No secrets in source. No PII in logs.
- [ ] Sensitive storage encrypted; TLS enforced.
- [ ] company-context.md compliance honored.

## DI / Conventions
- [ ] Hilt wiring correct and scoped.
- [ ] Naming + package conventions followed.
- [ ] No hardcoded user-facing strings.

## Hygiene
- [ ] ktlint/detekt clean. PR small + single concern.
- [ ] Conventional Commit message.
- [ ] CHANGELOG updated for user-facing changes.
- [ ] ADR added for any architectural deviation.
