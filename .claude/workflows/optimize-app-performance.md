# Workflow: Improve app performance

Measure, optimize, and verify.

## Pipeline
1. **performance-agent** → baseline metrics.
2. Apply recomposition/allocation/baseline-profile/Gradle fixes (skill gradle-optimizer).
3. **testing-agent** → ensure behavior unchanged.
4. **review-agent** → checklist + before/after numbers.

## Exit criteria
Measured improvement; behavior unchanged; tests green.
