# OpenScam

**Privacy-first, local-first scam protection.** Open-source, free to use, with optional community donations.

> Project status: planning / architecture baseline. This repository is a product and engineering scaffold, not a working security product. Platform capabilities, legal terms, threat feeds, and Apple entitlements must be validated before implementation.

## Product principles

1. Local-first detection: private content stays on device by default.
2. No ads, no sale of personal data, no behavioral tracking.
3. User consent for every optional data-sharing workflow.
4. Explainable warnings; conservative defaults to reduce false positives.
5. Signed, versioned threat-intelligence updates.
6. Open development, reproducible releases where practical, documented data provenance.
7. Free core product; donations support infrastructure and maintenance.

## Proposed stack

| Layer | Technology |
|---|---|
| iOS app and system extensions | Swift, SwiftUI, native Apple extension APIs |
| Shared detection engine | Rust |
| Backend API and workers | Go |
| Primary database | PostgreSQL |
| Local database | SQLite |
| CDN / static intelligence distribution | Cloudflare CDN / R2 (subject to cost and terms review) |
| Admin/community web app | TypeScript / Next.js (later milestone) |

## Repository map

- `docs/` — requirements, architecture, privacy, security, API, data model, roadmap, decisions.
- `apps/ios/` — planned SwiftUI app and extension targets.
- `crates/` — shared Rust detection engine.
- `services/api/` — Go API service.
- `services/worker/` — Go ingestion and feed-generation workers.
- `infra/` — deployment and operational configuration.
- `data/` — threat-feed schemas and sample fixtures only; never commit real personal data.
- `scripts/` — developer and release utilities.

## Getting started

This is an architecture-first scaffold. See:

1. [Requirements](docs/requirements/PRD.md)
2. [System architecture](docs/architecture/SYSTEM_ARCHITECTURE.md)
3. [iOS capability assessment](docs/platform/IOS_CAPABILITIES.md)
4. [Privacy model](docs/security/PRIVACY_MODEL.md)
5. [Roadmap](docs/ROADMAP.md)

Before implementation, create a threat model, validate the required Apple extension capabilities on supported iOS versions, select licenses for code and data separately, and complete a privacy/legal review.

## Non-goals for V0.1

- Reading all messages or all email automatically.
- Scanning iMessage or arbitrary third-party app databases.
- Guaranteeing that a call or message is fraudulent.
- Blocking all unknown callers by default.
- Uploading raw SMS, email, contacts, or call history to the backend.
- Building a general-purpose antivirus or endpoint security suite.

## License

No license is assigned in this scaffold. Choose and add a code license before accepting external contributions. Threat-intelligence data requires a separate license and provenance policy.
