---
name: business-rule-generator
description: Encode business rules as pure, testable functions.
---

# business-rule-generator

## When to use
A feature has non-trivial domain logic.

## Reads
- .claude/context/company-context.md (org rules)

## Steps
1. Capture rule as pure function/policy object. 2. Make inputs explicit. 3. Exhaustively unit-test.

## Output
Pure business-rule functions with full unit coverage.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
