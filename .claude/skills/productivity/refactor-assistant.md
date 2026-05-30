---
name: refactor-assistant
description: Safely refactor code preserving behavior.
---

# refactor-assistant

## When to use
Improving structure without changing behavior.

## Reads
- all .claude/rules/

## Steps
1. Characterize current behavior with tests. 2. Refactor in small steps. 3. Keep tests green. 4. No API change unless intended.

## Output
Behavior-preserving refactor with green tests.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
