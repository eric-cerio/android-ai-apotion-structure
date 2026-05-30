---
name: fake-data-generator
description: Generate deterministic fake/test data factories.
---

# fake-data-generator

## When to use
Tests/previews need stable sample data.

## Reads
- .claude/rules/testing-rules.md

## Steps
1. Build factory funcs with sensible defaults. 2. Deterministic values. 3. Cover edge variants.

## Output
Reusable deterministic data factories for tests and previews.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
