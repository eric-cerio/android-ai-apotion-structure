---
name: changelog-generator
description: Generate CHANGELOG entries from Conventional Commits.
---

# changelog-generator

## When to use
User-facing changes shipped.

## Reads
- .claude/context/git-workflow.md

## Steps
1. Parse commits since last tag. 2. Group by type. 3. Write Keep-a-Changelog entry.

## Output
A CHANGELOG section for the release.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
