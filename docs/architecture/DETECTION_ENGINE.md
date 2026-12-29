# Shared Rust Detection Engine

## Responsibilities

- Phone number canonicalization (region-aware; do not infer country silently).
- URL parsing and canonicalization.
- Domain/IP indicator matching.
- Text feature extraction and deterministic rule evaluation.
- Risk scoring with reason codes.
- Feed package parsing and validation.
- Stable FFI interface for Swift and Kotlin.

## Non-responsibilities

- UI, permissions, networking policy, account management.
- Uploading user content.
- Automatically visiting suspicious URLs.
- Making definitive legal or factual claims about a person.

## Suggested crate layout

```text
crates/
  openscam-core/       # public API and orchestration
  openscam-normalize/  # phone, URL, domain normalization
  openscam-rules/      # deterministic rules and reason codes
  openscam-feed/       # signed feed schema and validation
  openscam-ffi/        # UniFFI / C ABI boundary
  openscam-testdata/   # synthetic fixtures only
```

## Output contract

Each analysis returns:
- `risk_level`: unknown / low / elevated / high
- `confidence`: calibrated numeric band or ordinal category
- `reasons`: stable machine-readable reason codes
- `matched_indicators`: references to feed records, not private user data
- `recommendations`: localized message keys
- `engine_version` and `feed_version`

Avoid a single unexplained score. Risk and confidence are different concepts.

## Testing

- Unit tests for normalization edge cases.
- Property-based tests for parsers.
- Fuzz tests for untrusted strings and feed files.
- Golden tests to guarantee cross-platform output consistency.
- Benchmarks on representative low-end and older supported devices.
