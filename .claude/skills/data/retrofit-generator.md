---
name: retrofit-generator
description: Generate Retrofit service interfaces and OkHttp config.
---

# retrofit-generator

## When to use
Adding a new network API area.

## Reads
- .claude/rules/networking-rules.md

## Steps
1. Define service interface with suspend funcs. 2. Configure timeouts/interceptors in :core:network. 3. Add serialization models.

## Output
Retrofit service + network config, no secrets in code.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
