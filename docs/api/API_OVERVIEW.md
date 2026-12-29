# Backend API Overview

Status: proposed contract; not implemented.

## Principles

- Version routes (`/v1/...`).
- JSON over HTTPS.
- Strict request size limits and schema validation.
- Rate limiting and abuse controls.
- No raw message/email body endpoints in the initial API.
- Public feed downloads are static, signed artifacts via CDN.

## Proposed endpoints

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/v1/health` | Liveness/readiness | Public, minimal |
| POST | `/v1/reports` | Submit user-approved indicator report | Anonymous rate-limited initially |
| GET | `/v1/reports/{id}` | Report receipt/status | Scoped token if enabled |
| GET | `/v1/intelligence/manifest` | Latest feed manifest | Public |
| GET | `/v1/intelligence/{version}` | Feed metadata / artifact pointer | Public |
| POST | `/v1/feedback` | False-positive / correction feedback | Rate-limited |

## Example report payload

```json
{
  "schema_version": 1,
  "indicator_type": "url",
  "indicator": "https://example.invalid/path",
  "evidence_type": "user_submitted",
  "user_note": "Received in an unexpected delivery message",
  "consent": {
    "confirmed": true,
    "raw_content_included": false
  }
}
```

Use reserved `.invalid` domains in documentation and tests. Production validation must reject unsupported indicator types and enforce normalization.

## Error model

Return stable error codes, a human-readable message, and a request ID. Never echo submitted sensitive content in error messages or logs.
