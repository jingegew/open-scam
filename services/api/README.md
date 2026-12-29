# Go API

Planned modular monolith. Suggested packages:
- internal/http
- internal/reports
- internal/intelligence
- internal/moderation
- internal/auth (only when accounts are introduced)
- internal/store
- internal/config

Do not log submitted private content. Add request size limits, rate limiting, schema validation, and structured redacted logs.
