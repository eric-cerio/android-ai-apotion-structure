# Security Guidelines
- No secrets, tokens, or keys in source or VCS. Use the secrets manager / encrypted properties.
- No PII in logs, analytics, or crash reports. Redact before logging.
- Network: TLS only; certificate pinning for sensitive endpoints; validate all server input.
- Storage: EncryptedSharedPreferences / SQLCipher for sensitive local data.
- Auth tokens stored in Keystore-backed storage; never plain SharedPreferences.
- Follow OWASP MASVS. Defer org-level overrides to company-context.md.
