# Modularization
- One feature = one `:feature:<name>` module. Avoid god-modules.
- Cross-feature sharing goes through `:core:*`, never feature-to-feature deps.
- Public API of a module is minimal; mark internals `internal`.
- Convention plugins in `:build-logic` standardize compile options, Compose, testing, lint.
- New module checklist: add to settings.gradle, apply convention plugin, wire DI, add to dependency graph doc.
