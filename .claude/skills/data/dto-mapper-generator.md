---
name: dto-mapper-generator
description: Generate DTOs and DTO↔domain mappers.
---

# dto-mapper-generator

## When to use
Translating API payloads into domain models.

## Reads
- .claude/rules/architecture-rules.md

## Steps
1. Generate DTO with serialization annotations. 2. Generate `toDomain()`/`toDto()` ext funcs. 3. Add null/format handling. 4. Unit-test mappers.

## Output
DTOs + tested mappers; DTOs never leak past data layer.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
