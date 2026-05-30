---
name: offline-cache-generator
description: Generate an offline-first repository (DB as single source of truth).
---

# offline-cache-generator

## When to use
Feature must work offline / sync remote into local.

## Reads
- .claude/rules/repository-rules.md

## Steps
1. DB as SoT exposing Flow. 2. Remote sync writes to DB. 3. NetworkBoundResource-style sync. 4. Conflict + staleness handling.

## Output
Offline-first repository emitting from DB with background sync.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
