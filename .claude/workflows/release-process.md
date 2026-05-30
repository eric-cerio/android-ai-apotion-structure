# Workflow: Cut a release

Version, document, and ship.

## Pipeline
1. **release-agent** → verify CI green + Definition of Done.
2. skill changelog-generator → CHANGELOG.
3. skill release-generator → version bump, signed artifact, tag, notes.

## Exit criteria
CI green; CHANGELOG + notes written; tagged release; DoD met.
