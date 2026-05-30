# Workflow: Integrate a new API endpoint

From an endpoint contract to a callable, tested use case.

## Pipeline
1. **api-agent** + skill api-to-usecase-generator → service, DTOs, mappers, repo, use case, DI, tests.
2. **review-agent** → networking + repository + security rules.

## Exit criteria
Use case callable from domain; DTOs do not leak; tests green; no secrets/PII.
