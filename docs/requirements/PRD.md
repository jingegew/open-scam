# Product Requirements Document

- Status: Draft
- Version: 0.1
- Product: OpenScam
- Initial platform: iOS
- Audience: Individuals and families seeking privacy-preserving scam awareness and protection

## 1. Problem

Scams arrive through phone calls, SMS/MMS, email, URLs, and social-engineering messages. Existing protection is fragmented across carriers, operating systems, mail providers, and commercial applications. Users need useful warnings without surrendering their private communications to a centralized service.

## 2. Vision

Provide free, open-source, privacy-first protection that uses on-device analysis and community-maintained, verifiable threat intelligence.

## 3. Product principles

- Local-first, privacy by default.
- User control and informed consent.
- Explainable, proportionate warnings.
- Data minimization and short retention.
- Open formats and auditable implementations.
- Accessible UX and multilingual support over time.

## 4. Target users and jobs

### Individual user
- Wants to know whether a caller, message, link, or email appears suspicious.
- Wants to understand why a warning appeared.
- Wants protection to continue when the main app is closed, where iOS permits it.

### Family organizer (later)
- Wants to help family members understand common scams.
- Does not need or receive access to family members' private message content.

### Community contributor
- Wants to submit scam indicators with evidence.
- Wants feedback on whether a report was reviewed and incorporated.

## 5. Scope

### V0.1 — iOS foundation
- SwiftUI app shell and onboarding.
- Privacy and permission explainer.
- Manual paste/share analysis for text and URLs.
- Local detection engine integration proof of concept.
- Local SQLite threat cache.
- Signed threat-feed download prototype.
- Explainable result: risk level, matched indicators, recommended next step.
- User-initiated report submission with preview, redaction, and explicit consent.
- Basic accessibility and localization foundations.

### V0.2 — iOS system integrations (subject to Apple capability validation)
- Call Directory Extension for supported caller identification/blocking workflows.
- IdentityLookup Message Filter Extension for eligible unknown-sender SMS/MMS workflows.
- Share Extension improvements.
- Extension-safe local data access and update strategy.

### V0.3 — backend/community
- Go API, PostgreSQL data model.
- Report intake, deduplication, moderation queue.
- Signed intelligence package generation and CDN distribution.
- Admin console (TypeScript) after API and moderation workflow stabilize.

### Later
- Android app and extensions.
- Email provider integrations using narrowly scoped, read-only OAuth where supported.
- Family education features.
- Additional language packs and regional threat feeds.

## 6. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Analyze user-pasted text locally | P0 |
| FR-002 | Analyze URLs and normalize safely | P0 |
| FR-003 | Explain risk findings in plain language | P0 |
| FR-004 | Store downloaded intelligence locally | P0 |
| FR-005 | Verify feed signature and version before activation | P0 |
| FR-006 | Work offline using last valid intelligence package | P0 |
| FR-007 | Share report only after explicit confirmation | P0 |
| FR-008 | Redact likely personal data before report submission | P0 |
| FR-009 | Support Call Directory extension | P1, platform validation required |
| FR-010 | Support eligible SMS/MMS filtering extension | P1, platform validation required |
| FR-011 | Connect email accounts | P2, explicit opt-in and provider review |
| FR-012 | Provide community moderation workflow | P2 |

## 7. Non-functional requirements

- Privacy: no raw content upload by default.
- Security: authenticated transport, signed feeds, secure secret storage.
- Reliability: detection works offline with last-known-good data.
- Performance: common local checks should feel instantaneous; benchmark on supported devices.
- Battery: avoid frequent background work and expensive continuous processing.
- Accessibility: VoiceOver, Dynamic Type, contrast, clear language.
- Maintainability: shared Rust core with stable, versioned interfaces.
- Observability: collect only operational metrics that are privacy-reviewed and opt-in where they can be linked to a person/device.

## 8. UX requirements

Every result should include:
- Risk category: Unknown / Low / Elevated / High.
- Confidence and limitations, without false certainty.
- Reasons: matched URL/domain/number/pattern and source freshness.
- Recommended action: verify independently, do not share codes, avoid opening link, etc.
- Report correction / false-positive path.

Avoid fear-inducing language. Do not label a person a scammer solely because an indicator was reported.

## 9. Success metrics

Measure product usefulness without invasive tracking:
- Local analysis completion and latency from opt-in aggregate diagnostics.
- Feed update success rate.
- False-positive / false-negative feedback rates from voluntary feedback.
- Time to review community reports.
- Number of independently corroborated indicators.
- Crash-free sessions using privacy-preserving diagnostics.

Do not optimize for raw report volume or number of blocked calls alone.

## 10. Open questions

- Minimum supported iOS version.
- Initial launch countries and languages.
- Whether call identification uses static Call Directory lists, Live Caller ID Lookup, or both.
- Threat-data licensing and redistribution permissions.
- Moderation staffing and abuse/appeal process.
- Donation entity, tax, and governance model.
