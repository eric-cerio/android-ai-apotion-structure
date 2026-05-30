# Repository Rules
1. Interface in domain, implementation in data.
2. Return domain models / `Flow<DomainModel>`, never DTOs or framework types.
3. Single source of truth: offline-first repos expose DB as SoT, sync remote in.
4. Encapsulate caching, paging, and error mapping inside the repository.
5. No Android Context leakage into repository public APIs.
6. Repositories are stateless beyond injected sources; thread-safe.
