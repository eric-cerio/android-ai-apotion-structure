# Architecture Rules (NON-NEGOTIABLE)
1. Dependency direction is `presentation → domain ← data`. Never invert it.
2. `domain` contains **no** Android, Retrofit, Room, or Compose imports. Pure Kotlin only.
3. Repositories are **interfaces in domain**, **implementations in data**.
4. DTOs never cross the data boundary. Map DTO → domain model inside the data layer.
5. UI never calls a repository directly — only use cases.
6. One feature per `:feature:*` module; no feature-to-feature dependencies (share via `:core:*`).
7. Use cases are single-responsibility and injectable; one public `operator fun invoke`.
8. Cross-cutting concerns (network, db, design system) live in `:core:*` modules.
9. Public module surface is minimal; default new types to `internal`.
10. Any deviation must be recorded as an ADR in `docs/decisions/`.
