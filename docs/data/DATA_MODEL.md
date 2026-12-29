# Data Model

Initial logical model for PostgreSQL. Physical schema and migrations will be added after moderation and feed contracts are validated.

## Core entities

### indicator
- `id` UUID
- `indicator_type` enum: phone, domain, url, email_sender, text_pattern
- `normalized_value` text (sensitive for some types; access-controlled)
- `status` enum: pending, verified, rejected, expired, disputed
- `confidence` smallint / calibrated band
- `first_seen_at`, `last_seen_at`, `expires_at`
- `created_at`, `updated_at`

### source
- `id` UUID
- `name`
- `source_url`
- `license_identifier`
- `attribution_text`
- `redistribution_allowed`
- `terms_reviewed_at`

### evidence
- `id` UUID
- `indicator_id`
- `source_id` nullable
- `evidence_type`
- `evidence_reference` (avoid raw private content)
- `observed_at`
- `review_status`

### report
- `id` UUID
- `indicator_id` nullable until deduplication
- `reporter_token_hash` nullable
- `submitted_at`
- `moderation_status`
- `redaction_version`
- `consent_version`
- `expires_at`

### feed_release
- `version` bigint
- `schema_version`
- `artifact_uri`
- `sha256`
- `signature`
- `created_at`
- `published_at`
- `expires_at`

### audit_event
- `id` UUID
- `actor_id`
- `action`
- `object_type`
- `object_id`
- `created_at`
- `metadata` JSONB with strict allowlist; never include private message content

## Important constraints

- Store source provenance and license data for every imported indicator.
- Do not treat a report count as proof.
- Support dispute, expiry, removal, and correction.
- Keep personally identifying data out of public feeds unless a separate legal and safety review approves it.
- Consider separate schemas/roles for moderation and public feed generation.
