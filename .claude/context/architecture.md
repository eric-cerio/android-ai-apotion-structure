# Architecture

Clean Architecture, MVVM, multi-module.

## Layers
- **presentation** — Compose UI, ViewModels, UiState. Depends on `domain` only.
- **domain** — Use cases, domain models, repository *interfaces*. Pure Kotlin, no Android imports.
- **data** — Repository *implementations*, Retrofit services, Room, DTOs + mappers. Depends on `domain`.

Dependency rule: `presentation → domain ← data`. Domain never depends outward.

## Module taxonomy
- `:app` — entry point, navigation host, DI wiring.
- `:core:*` — shared infra (network, database, designsystem, common, testing).
- `:feature:*` — one module per feature, internally split into data/domain/presentation/di.
- `:build-logic` — convention plugins for Gradle.

## Data flow
UI event → ViewModel → UseCase → Repository → (remote/local source) → mapped to domain model →
UseCase result → ViewModel reduces into immutable UiState → Compose recomposes.

## Threading
Coroutines + Flow everywhere. Repositories expose `Flow`/`suspend`. ViewModels use `viewModelScope`.
Inject dispatchers; never hardcode `Dispatchers.IO`.
