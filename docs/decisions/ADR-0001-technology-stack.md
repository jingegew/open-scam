# ADR-0001: Technology Stack

- Status: Accepted for initial prototype; revisit after benchmarks and platform proof-of-concept.
- Date: 2026-12-28

## Context

OpenScam needs native iOS integrations, cross-platform detection logic, a maintainable backend, and low-cost intelligence distribution.

## Decision

- iOS: Swift + SwiftUI and native extension targets.
- Shared detection: Rust library with stable FFI.
- Backend: Go modular monolith.
- Database: PostgreSQL.
- Device storage: SQLite.
- Admin UI: TypeScript / Next.js when needed.
- CDN/object distribution: Cloudflare, subject to pricing, privacy, and service-term review.

## Rationale

Swift provides direct access to Apple frameworks and extension lifecycle. Rust provides a shared, memory-safe detection core. Go provides efficient development of network services, APIs, and background workers with a relatively low operational burden. PostgreSQL provides durable relational storage and moderation queries.

## Alternatives considered

### Rust full stack
Strong safety and shared code advantages, but higher implementation and maintenance complexity for ordinary backend workflows. Reconsider if the team is Rust-first or benchmarks justify it.

### TypeScript backend
Excellent iteration speed and web ecosystem. Retain for the admin UI; not selected for the initial core backend to limit runtime and dependency diversity.

### Flutter / React Native
Could share UI, but native iOS extension targets still require native platform code. Not selected for iOS-first development.

## Consequences

- Multiple languages are used, so API schemas and generated bindings must be carefully versioned.
- Rust FFI adds build and debugging complexity.
- Go backend remains a modular monolith until scaling evidence justifies service extraction.
