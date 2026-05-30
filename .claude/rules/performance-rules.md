# Performance Rules
1. Measure before optimizing; attach before/after numbers to any perf change.
2. Avoid unnecessary recomposition: stable params, `remember`, `derivedStateOf`, list keys.
3. No heavy work in composition or on the main thread.
4. Use Baseline Profiles for hot startup/scroll paths.
5. Lazy-load and paginate large lists; avoid loading full datasets into memory.
6. Watch allocations in hot loops; reuse where measurable.
7. Keep Gradle builds fast: config cache, build cache, modularization, avoid `api` over-exposure.
