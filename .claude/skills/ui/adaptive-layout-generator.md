---
name: adaptive-layout-generator
description: Generate responsive layouts for phone/tablet/foldable.
---

# adaptive-layout-generator

## When to use
Supporting multiple window size classes.

## Reads
- .claude/context/company-context.md (form factors)

## Steps
1. Use WindowSizeClass. 2. Branch layout (list/detail vs pane). 3. Preview each size. 4. Verify touch targets.

## Output
Adaptive composables driven by window size class with previews.

## Rules respected
Honor all applicable files in .claude/rules/ and overrides in .claude/context/company-context.md.
