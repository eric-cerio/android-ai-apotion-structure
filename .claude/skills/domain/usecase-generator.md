---
name: usecase-generator
description: Generate a single-responsibility use case.
---

# usecase-generator

## When to use
Encapsulating a business operation.

## Reads
- .claude/rules/architecture-rules.md
- .claude/templates/usecase-template/

## Steps
1. Define one `operator fun invoke`. 2. Inject repository interface + dispatcher. 3. Return domain Result. 4. Unit-test.

## Output
A pure, injectable, tested use case.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
