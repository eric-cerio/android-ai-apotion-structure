---
name: domain-model-generator
description: Generate immutable domain models.
---

# domain-model-generator

## When to use
Defining the core entities a feature operates on.

## Reads
- .claude/rules/kotlin-rules.md

## Steps
1. Model as immutable data classes/value types. 2. No framework types. 3. Encode invariants in constructors.

## Output
Immutable, framework-free domain models.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
