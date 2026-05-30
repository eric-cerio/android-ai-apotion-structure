# Dependency Injection Rules
1. Hilt only. No service locators, no manual singletons.
2. Bind repository interfaces to implementations in a `@Module` in the data layer.
3. Scope correctly: `@Singleton` for app-wide, `@ViewModelScoped` for VM-bound deps.
4. Inject dispatchers via qualifiers.
5. No field injection in classes you can constructor-inject.
6. Each feature provides its own DI module; `:app` wires the graph.
