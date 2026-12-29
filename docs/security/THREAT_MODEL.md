# Threat Model

## Assets

- User message and email content.
- Phone numbers and contact relationships.
- Local intelligence database and signing keys.
- Backend moderation/admin credentials.
- Threat-feed integrity and availability.
- Reputation of incorrectly flagged people or organizations.

## Adversaries

- Scammers submitting malicious or misleading reports.
- Attackers poisoning threat feeds.
- Malicious or compromised dependencies.
- Account takeover attackers targeting moderators.
- Network attackers attempting feed substitution or replay.
- Abusive users attempting to dox or harass a person through false reports.

## Key threats and mitigations

| Threat | Mitigation |
|---|---|
| Feed tampering | Signed manifest, pinned trust root, version/expiry checks |
| Replay / rollback | Monotonic version policy and expiry |
| False reports | Evidence, corroboration, moderation, appeals, confidence labels |
| Sensitive content leakage | Local-first processing, explicit report preview, redaction |
| Admin compromise | MFA, least privilege, audit logs, key rotation |
| Dependency compromise | Lockfiles, dependency review, SBOM, signed releases |
| Malicious URL parsing | Safe parsers, no automatic URL fetching on device |
| Denial of service | Rate limits, bounded parsing, queue limits |
| False-positive harm | Conservative thresholds, explainability, correction workflow |

## Security design rules

- Never fetch a suspicious URL automatically just because it was analyzed.
- Do not execute or render untrusted HTML.
- Do not trust user-submitted labels or source metadata.
- Keep signing keys offline or in a managed KMS/HSM where feasible.
- Separate feed-signing privileges from ordinary API administration.
- Conduct independent review before public launch.
