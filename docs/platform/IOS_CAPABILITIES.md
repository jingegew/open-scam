# iOS Platform Capability Assessment

This document is a planning guide, not a guarantee of entitlement or App Store approval. Validate against current Apple documentation and real devices before committing roadmap dates.

## Call identification and blocking

### Call Directory Extension
Potentially supports providing identification labels and blocking entries through the system's CallKit integration. The app cannot freely inspect all call content or arbitrarily intercept every call. Data updates and extension reload behavior must be designed around Apple constraints.

### Live Caller ID Lookup
Apple provides a privacy-preserving network lookup architecture for supported regions and configurations. Evaluate availability, server requirements, privacy properties, and operational complexity. Do not assume a conventional HTTP lookup endpoint is sufficient.

## SMS/MMS filtering

IdentityLookup Message Filter Extension is designed for eligible filtering of messages from unknown senders, subject to Apple's platform behavior and restrictions. It is not permission to read the user's entire message database. It does not provide arbitrary scanning of iMessage conversations.

## Email

There is no general-purpose iOS API that lets a third-party app silently read all mail in all mail apps. V0.1 should use:
- Share sheet / user-selected content.
- Pasteboard only in response to a user action, with clear UX.
- Optional provider OAuth integration in a later release, using minimum scopes and explicit consent.

## Extension engineering constraints

- Keep extension code and dependencies small.
- Avoid long-running work and network dependencies in latency-sensitive extension paths.
- Share only extension-safe components and storage.
- Define a deterministic fallback when the local intelligence database is unavailable.
- Test install, update, disable/enable, reboot, low-storage, and offline cases.

## Required validation checklist

- [ ] Choose minimum iOS version.
- [ ] Confirm entitlements and extension points available to the developer account.
- [ ] Build a minimal Call Directory prototype on physical devices.
- [ ] Build a minimal IdentityLookup prototype on physical devices.
- [ ] Measure extension memory, execution time, and update behavior.
- [ ] Validate database sharing between app and extensions using supported App Groups.
- [ ] Review Apple App Store Review Guidelines and privacy disclosures.
- [ ] Document unsupported scenarios in onboarding and help pages.

## Official references

- https://developer.apple.com/documentation/callkit
- https://developer.apple.com/documentation/identitylookup
- https://developer.apple.com/documentation/foundation/app_extension_support
- https://developer.apple.com/app-store/review/guidelines/
