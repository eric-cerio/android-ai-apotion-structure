---
name: module-planner
description: Plan new modules and their dependency edges.
---

# module-planner

## When to use
Deciding module boundaries for a feature or refactor.

## Reads
- .claude/context/modularization.md

## Steps
1. Identify new vs reused modules. 2. Define public APIs. 3. Output dependency graph edges. 4. Flag any banned dependency.

## Output
A module plan + updated dependency graph for docs/architecture.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
