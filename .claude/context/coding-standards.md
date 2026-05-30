# Coding Standards
- Kotlin official style; ktlint + detekt enforced in CI.
- Immutability by default: `val`, data classes, `List` over `MutableList` in public APIs.
- Explicit visibility; default to `internal` for module-private types.
- No `!!`. Handle nullability with `?.`, `requireNotNull`, or sealed error types.
- Functions do one thing; prefer pure functions in domain.
- Public APIs are documented with KDoc; complex logic gets a why-comment, not a what-comment.
