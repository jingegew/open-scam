# System Architecture

- Status: Draft
- Decision baseline: iOS-first, Go + PostgreSQL backend, Rust shared engine, local-first analysis, Cloudflare CDN + lightweight compute.

## 1. High-level architecture

```mermaid
flowchart TD
  subgraph Device["User device"]
    UI["SwiftUI app"]
    EXT["iOS system extensions"]
    CORE["Rust detection core"]
    DB["SQLite + local intelligence"]
    UI --> CORE
    EXT --> CORE
    CORE <--> DB
  end
  subgraph Cloud["OpenScam cloud"]
    API["Go API"]
    WORKER["Go ingestion / feed workers"]
    PG[("PostgreSQL")]
    OBJ["Signed intelligence packages"]
    API <--> PG
    WORKER <--> PG
    WORKER --> OBJ
  end
  CDN["Cloudflare CDN / object storage"]
  OBJ --> CDN
  CDN --> DB
  UI -->|"consented reports / metadata"| API
```

## 2. Architectural boundaries

### Mobile
- Swift owns Apple lifecycle, permissions, UI, and extension entry points.
- Rust owns deterministic parsing, normalization, matching, and risk scoring.
- SQLite stores downloaded indicators, local preferences, and minimal user-visible history.
- System extensions must remain small, deterministic, and compliant with extension memory/time limits.

### Backend
- Go modular monolith initially; avoid premature microservices.
- PostgreSQL is the system of record for reviewed intelligence, reports, moderation, and feed versions.
- Background workers perform source ingestion, normalization, deduplication, expiry, review queue processing, and feed generation.
- Cloudflare distributes immutable, signed feed artifacts. API and CDN are separate traffic paths.

### Intelligence pipeline
1. Import from a source whose terms permit the intended use.
2. Preserve source attribution, license, and retrieval timestamp.
3. Normalize indicators.
4. Deduplicate and correlate.
5. Assign confidence using evidence and provenance, not popularity alone.
6. Human review for high-impact indicators.
7. Generate a versioned package.
8. Sign package manifest.
9. Publish immutable artifact and update manifest.
10. Clients verify signature, schema, version, and expiry before activation.

## 3. Trust boundaries

- Device private content is untrusted input and remains local by default.
- User reports are untrusted allegations until reviewed.
- External feeds are untrusted until parsed, validated, licensed, and normalized.
- CDN is a distribution layer, not the root of trust; clients verify signatures.
- Admin accounts are high-value targets and require MFA, least privilege, and audit logs.

## 4. Initial deployment topology

- One Go API deployment.
- One worker process (can be same binary with separate command).
- Managed PostgreSQL or a hardened single-node PostgreSQL deployment with tested backups.
- Object storage for immutable feed artifacts.
- Cloudflare in front of public API and feed endpoints.
- No Redis in V0.1. Add only after measured need for caching, queues, or coordination.

## 5. Scaling path

Start as a modular monolith. Scale stateless API instances horizontally. Move workers to separate processes when resource isolation or throughput requires it. Partition or archive large event tables only after measuring. Do not introduce Kafka, Kubernetes, or microservices without demonstrated operational need.
