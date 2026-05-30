# Workflow: Migrate a legacy XML screen to Compose

Replace a View/XML screen with a stateless Compose implementation.

## Pipeline
1. **architect-agent** → confirm boundaries.
2. **ui-agent** + skill compose-migrator → map Views to composables, hoist state to UiState/VM.
3. **testing-agent** → previews + UI tests.
4. **review-agent** → checklist.

## Exit criteria
XML removed; Compose screen stateless, themed, tested; behavior preserved.
