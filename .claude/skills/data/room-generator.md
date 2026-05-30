---
name: room-generator
description: Generate Room entities, DAOs, and database wiring.
---

# room-generator

## When to use
Adding local persistence.

## Reads
- .claude/rules/security-rules.md

## Steps
1. Define entities + DAO (suspend/Flow). 2. Add DB + migration. 3. Encrypt if sensitive (SQLCipher). 4. Map entity↔domain.

## Output
Room entity/DAO/DB + entity↔domain mappers, encrypted when sensitive.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
