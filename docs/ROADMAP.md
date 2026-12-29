# Roadmap

Roadmap is indicative and gated by platform validation, security review, and maintainer capacity.

## Phase 0 — Validate assumptions
- [ ] Confirm product name and domain availability.
- [ ] Select code and data licenses separately.
- [ ] Confirm launch countries and minimum iOS version.
- [ ] Prototype Call Directory Extension.
- [ ] Prototype IdentityLookup Message Filter Extension.
- [ ] Validate App Group storage approach.
- [ ] Review threat-feed source licenses and redistribution rights.
- [ ] Create threat model and privacy impact review.

## Phase 1 — V0.1 local analysis
- [ ] SwiftUI app shell and onboarding.
- [ ] Rust URL/text rule engine.
- [ ] Share Extension.
- [ ] SQLite local store.
- [ ] Synthetic test corpus.
- [ ] Explainable result UI.
- [ ] No account required.
- [ ] No raw content upload.

## Phase 2 — Trusted intelligence updates
- [ ] Go feed-generation worker.
- [ ] PostgreSQL indicator/provenance schema.
- [ ] Signed manifest and feed artifacts.
- [ ] CDN distribution.
- [ ] Client signature verification and atomic activation.
- [ ] Expiry and rollback tests.

## Phase 3 — iOS protection extensions
- [ ] Call Directory prototype hardened.
- [ ] Message Filter prototype hardened.
- [ ] Extension performance and reliability tests.
- [ ] App Store policy and privacy review.
- [ ] User-facing limitations and false-positive workflow.

## Phase 4 — Community intelligence
- [ ] User-consented report submission.
- [ ] Redaction and preview.
- [ ] Moderation queue and audit trail.
- [ ] Appeals and correction workflow.
- [ ] Data-source licensing register.

## Phase 5 — Expand
- [ ] Admin web app.
- [ ] Android feasibility and implementation.
- [ ] Optional email OAuth integrations.
- [ ] Family education features.
- [ ] Governance and donation transparency.

## Release gates

Do not launch public blocking based solely on unreviewed community reports. Do not claim complete SMS/email/phone coverage. Do not launch a feed until signature verification, expiry, rollback, and key rotation are tested.
