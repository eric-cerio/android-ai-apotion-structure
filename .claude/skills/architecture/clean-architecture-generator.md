---
name: clean-architecture-generator
description: Scaffold a feature's layered structure following Clean Architecture.
---

# clean-architecture-generator

## When to use
Starting a new feature that needs data/domain/presentation/di layers.

## Reads
- .claude/rules/architecture-rules.md
- .claude/templates/feature-template/

## Steps
1. Read the architect plan. 2. Copy feature-template. 3. Create package dirs per layer. 4. Stub interfaces and DI module. 5. Verify dependency direction.

## Output
A compiling feature skeleton with correct layering and DI wiring.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
