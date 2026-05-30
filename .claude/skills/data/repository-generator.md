---
name: repository-generator
description: Generate repository interface + implementation.
---

# repository-generator

## When to use
Implementing data access behind a domain interface.

## Reads
- .claude/rules/repository-rules.md
- .claude/templates/repository-template/

## Steps
1. Define domain interface. 2. Implement in data with sources injected. 3. Map errors. 4. Bind in Hilt.

## Output
Repository interface (domain) + impl (data) returning domain types.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
