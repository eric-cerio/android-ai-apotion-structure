# Security Rules (NON-NEGOTIABLE)
1. No secrets, API keys, or tokens in source or VCS history.
2. No PII in logs, analytics, or crash reports — redact first.
3. Sensitive local data uses EncryptedSharedPreferences / SQLCipher.
4. Auth tokens stored in Keystore-backed storage only.
5. TLS everywhere; pin certs for sensitive endpoints.
6. Validate all external input. Follow OWASP MASVS.
7. company-context.md compliance constraints override these defaults when stricter.
