---
name: maestro-generator
description: Generate Maestro E2E flows for critical journeys.
---

# maestro-generator

## When to use
A user journey needs end-to-end coverage.

## Reads
- .claude/templates/maestro-template/

## Steps
1. Identify the journey. 2. Write Maestro YAML steps. 3. Add assertions + tags. 4. Keep deterministic.

## Output
A Maestro flow YAML for the journey.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
