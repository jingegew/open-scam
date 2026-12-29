# Threat Intelligence Feed Format

Status: proposed V1 format.

## Distribution model

Clients download a small manifest and immutable versioned package. A package is activated only after signature, hash, schema, expiry, and rollback checks pass.

## Manifest example

```json
{
  "schema_version": 1,
  "feed_version": 1001,
  "generated_at": "2026-01-01T00:00:00Z",
  "expires_at": "2026-01-08T00:00:00Z",
  "artifact": "feeds/1001/feed.json.zst",
  "sha256": "REPLACE_WITH_REAL_SHA256",
  "signature": "BASE64_SIGNATURE",
  "key_id": "openscam-feed-2026-a"
}
```

## Feed record example

```json
{
  "id": "indicator-uuid",
  "type": "domain",
  "value": "example.invalid",
  "risk": "high",
  "confidence": "medium",
  "reason_codes": ["KNOWN_PHISHING_DOMAIN"],
  "source_ids": ["source-uuid"],
  "first_seen_at": "2025-12-01T00:00:00Z",
  "last_seen_at": "2025-12-30T00:00:00Z",
  "expires_at": "2026-01-07T00:00:00Z"
}
```

## Signing and key management

- Use a well-reviewed signature scheme and canonical serialization.
- Keep private signing keys out of application servers where practical.
- Support key rotation with overlapping trust periods.
- Ship trust-root updates through a separately reviewed release process.
- Document emergency revocation and client recovery.
- Never trust TLS/CDN alone as feed authenticity.

## Update behavior

- Fetch manifest conditionally.
- Download package to temporary storage.
- Verify all integrity and authenticity checks.
- Validate schema and record bounds.
- Atomically activate only after full validation.
- Retain last-known-good package.
- Reject rollback to older versions unless an authenticated recovery procedure allows it.
