# Project Conventions
- Package: `com.<company>.<app>.<feature>.<layer>`.
- Naming: see rules/naming-rules.md (UseCase, Repository, ViewModel, UiState, Screen, Route suffixes).
- Strings/dimens/colors in resources or design system; no hardcoded user-facing strings.
- Feature flags via the config module; default off.
- Navigation: type-safe routes, one nav graph per feature, host in :app.
