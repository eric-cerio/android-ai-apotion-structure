---
name: documentation-generator
description: Generate KDoc and docs/ entries.
---

# documentation-generator

## When to use
Code or architecture needs documentation.

## Reads
- .claude/context/architecture.md

## Steps
1. KDoc public APIs. 2. Update docs/architecture or docs/api. 3. Add ADR if a decision was made.

## Output
KDoc + updated docs and ADRs.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
