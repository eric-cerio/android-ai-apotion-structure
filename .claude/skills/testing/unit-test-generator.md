---
name: unit-test-generator
description: Generate JUnit5 + MockK + Turbine unit tests.
---

# unit-test-generator

## When to use
A use case or ViewModel needs tests.

## Reads
- .claude/rules/testing-rules.md
- .claude/templates/test-template/

## Steps
1. Arrange fakes/mocks + dispatcher rule. 2. Cover happy/error/edge. 3. Assert Flow with Turbine. 4. Deterministic data.

## Output
Comprehensive unit tests with no flakiness.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
