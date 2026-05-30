# Testing Rules (NON-NEGOTIABLE)
1. Every public use case and ViewModel ships with unit tests.
2. Every Compose screen ships with at least one UI test.
3. Critical journeys covered by a Maestro E2E flow.
4. Cover happy path, error path, and edge cases.
5. Deterministic data only (fake-data generators). No real network/clock in unit tests.
6. Prefer fakes for repositories; MockK for collaborators.
7. No flaky or disabled tests merged. CI runs the full suite.
8. Test names: `unit_givenCondition_expectedResult`.
