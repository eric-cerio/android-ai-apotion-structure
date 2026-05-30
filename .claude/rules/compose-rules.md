# Compose Rules (NON-NEGOTIABLE)
1. Composables are **stateless**; hoist state to the caller/ViewModel.
2. Screen root takes an immutable `UiState` and event lambdas — nothing else.
3. **No business logic** in composables. No repository/use-case calls from UI.
4. Use design-system tokens for color/typography/spacing/shape. No literals.
5. Every screen and reusable component has a `@Preview` (light + dark).
6. Handle all four states explicitly: loading, content, empty, error.
7. Stability: pass stable/immutable params; use `remember`, `derivedStateOf`, list `key`s.
8. Side effects only in effect handlers (`LaunchedEffect`, `DisposableEffect`), never in composition.
9. Pass `Modifier` as the first optional param, defaulting to `Modifier`.
10. No `ViewModel` access below the screen root composable.
