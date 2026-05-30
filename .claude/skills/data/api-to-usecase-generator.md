---
name: api-to-usecase-generator
description: End-to-end generator: from an API endpoint to a callable use case (DTO → mapper → repository → use case).
---

# api-to-usecase-generator

## When to use
You have an API contract and need the full data+domain path to consume it.

## Reads
- .claude/rules/networking-rules.md, repository-rules.md, architecture-rules.md
- docs/api/

## Steps
1. From the endpoint, generate the Retrofit service method + DTOs (kotlinx.serialization).
2. Generate `Dto.toDomain()` mappers and immutable domain models.
3. Generate the repository interface (domain) + implementation (data) with error mapping to a sealed Result.
4. Generate the use case wrapping the repository call (single `operator fun invoke`).
5. Add Hilt bindings. 6. Generate unit tests for mapper, repo impl (fake service), and use case.

## Output
A complete, tested path: Retrofit service + DTO + mapper + domain model + repo interface/impl + use case + DI + tests.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
