---
name: release-generator
description: Drive versioning and release artifacts.
---

# release-generator

## When to use
Cutting a release.

## Reads
- .claude/context/git-workflow.md, company-context.md (DoD)

## Steps
1. Semantic version bump. 2. Verify CI green. 3. Build signed artifact. 4. Tag + release notes.

## Output
A versioned, tagged release with notes (CI green required).

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
