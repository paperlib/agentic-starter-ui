# Security & Threat Model

## System Trust Boundaries
- **Deployment model:** Deployed on cloud providers VM instances (AWS)
- **Untrusted inputs:** All HTTP request bodies, query params, URL slugs, and webhook payloads.

## What We Actively Protect Against
- **Auth & Secrets:** Never log tokens, session cookies, or PII; read secrets strictly from `process.env`.
- **XSS / Injection:** Sanitize user-generated Markdown/HTML before rendering; use parameterized queries only.

## Explicit Non-Goals (Avoid Over-Engineering)
- Do not add custom rate-limiting middleware (handled at the Cloudflare/edge layer).
- Do not add client-side obfuscation or extra encryption layers on non-sensitive UI preferences.

