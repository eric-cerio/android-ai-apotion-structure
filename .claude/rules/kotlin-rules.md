# Kotlin Rules
1. No `!!` operator. Resolve nullability explicitly.
2. Prefer `val`, data classes, and immutable collections in public APIs.
3. Model errors as sealed types or `Result`, not exceptions across layers.
4. Use sealed classes/interfaces for closed state hierarchies.
5. Extension functions for util, not god-objects. No static utility classes.
6. ktlint + detekt must pass with zero new violations.
7. Avoid `GlobalScope`; scope coroutines to a lifecycle.
8. Public APIs documented with KDoc.
