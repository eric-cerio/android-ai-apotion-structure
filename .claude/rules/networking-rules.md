# Networking Rules
1. Retrofit + OkHttp + kotlinx.serialization. One service interface per API area.
2. TLS only; certificate pinning for sensitive endpoints.
3. Validate and sanitize all server responses; never trust input.
4. Map HTTP/IO errors to domain error types in the data layer.
5. Timeouts and retry/backoff configured centrally in `:core:network`.
6. No secrets/tokens in code; inject auth via interceptors from secure storage.
7. Log no PII; redact tokens and personal fields.
