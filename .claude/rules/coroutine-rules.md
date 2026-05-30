# Coroutine Rules
1. Inject dispatchers (`@IoDispatcher`, `@DefaultDispatcher`); never hardcode `Dispatchers.IO`.
2. No blocking calls on the main dispatcher.
3. ViewModels use `viewModelScope`; repositories expose `suspend`/`Flow`.
4. Use structured concurrency; cancel work with scope lifecycle.
5. Cold `Flow` for streams; `StateFlow` for UI state; `SharedFlow`/`Channel` for one-shot events.
6. Test coroutines with `kotlinx-coroutines-test` + `Turbine`.
7. Handle cancellation cooperatively; don't swallow `CancellationException`.
