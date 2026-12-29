# ADR-0002: Local-first analysis and no raw content upload

- Status: Accepted
- Date: 2026-12-28

## Decision

All message, email, and URL analysis runs locally by default. Raw private content is never uploaded by default. User report submission is a separate, explicit action with a preview and redaction.

## Rationale

This is central to user trust and reduces the consequences of backend compromise.

## Consequences

- Detection engine and local intelligence need to be useful offline.
- Cloud-based AI cannot be silently used as a fallback.
- Report UX must explain exactly what is shared.
- Debugging must use synthetic fixtures and opt-in diagnostics.
