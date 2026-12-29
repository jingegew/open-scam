# Privacy Model

## Default rule

Private communication content is processed on device. The app must not upload raw SMS, email bodies, contact lists, call history, or clipboard contents by default.

## Data categories

| Data | Default location | Cloud transfer |
|---|---|---|
| Pasted message / email body | Device memory | Never by default |
| URL being analyzed | Device | Only indicator/report if user explicitly submits |
| Downloaded threat indicators | Device cache | Download from CDN |
| User preferences | Device | No sync in V0.1 |
| Optional crash diagnostics | Device / approved diagnostics provider | Only after privacy review and consent |
| Community report | Review queue | Only after preview and explicit submit |
| Account/email | Backend, only if account feature is introduced | Minimum necessary |

## Consent requirements

Before submitting a report, show:
- Exact fields to be sent.
- Whether the original text is included (default: no).
- Detected personal information and redactions.
- Retention and publication implications.
- A clear cancel action.

## Hashing is not anonymization

Phone numbers and many URLs have enumerable spaces. A plain SHA-256 hash of a phone number is not anonymous and may be reversible by dictionary enumeration. Do not describe hashed phone numbers as anonymous. Evaluate keyed hashing, private information retrieval, OHTTP, or other privacy-preserving lookup methods where appropriate.

## Data minimization and retention

- Do not collect identifiers without a product requirement.
- Define retention per data class.
- Delete rejected reports and unnecessary raw evidence according to a documented schedule.
- Keep security audit logs separate from user content.
- Provide a process for correction, removal, and appeals.

## Privacy review gates

Any new analytics, account sync, cloud AI, email connector, or automatic report feature requires a documented privacy impact review and an ADR.
