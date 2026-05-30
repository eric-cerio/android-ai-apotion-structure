# Compose Guidelines
- Stateless composables; hoist state. Screen-level composable takes `UiState` + event lambdas.
- One `@Composable` = one responsibility. Keep them small and previewable.
- Every screen/component has at least one `@Preview` (light + dark).
- Use the design system; no raw colors/typography/spacing literals.
- Avoid recomposition traps: stable params, `remember`, `derivedStateOf`, keys in lists.
- No business logic in composables. No `ViewModel` access below the screen root.
- Side effects via `LaunchedEffect`/`rememberCoroutineScope`, never in composition.
