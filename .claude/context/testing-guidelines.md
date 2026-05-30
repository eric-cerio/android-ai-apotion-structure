# Testing Guidelines
- Unit tests: JUnit5 + MockK + Turbine (Flow) + kotlinx-coroutines-test. Test use cases & ViewModels.
- UI tests: Compose test rule; assert on UiState-driven content and semantics.
- E2E: Maestro flows for critical user journeys.
- Use fakes over mocks for repositories where possible. Deterministic test data via fake-data generators.
- Coverage gate on domain + presentation logic. No flaky tests merged.
- Test naming: `methodUnderTest_givenCondition_expectedResult`.
