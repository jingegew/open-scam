# Local Development

This scaffold does not yet contain runnable app or service implementations.

## Suggested prerequisites

- macOS with a current Xcode release for iOS development.
- Rust stable toolchain and Apple targets.
- Go stable toolchain.
- PostgreSQL.
- Optional Node.js LTS for the future admin console.

## Initial implementation order

1. Create Xcode project with app, Share Extension, Call Directory Extension, and Message Filter Extension targets.
2. Add Rust workspace and a small pure function API for URL normalization and deterministic rules.
3. Add Swift/Rust FFI proof of concept.
4. Add Go API health endpoint and PostgreSQL migration framework.
5. Implement feed manifest schema and signing verification before real feed ingestion.
6. Add synthetic end-to-end fixtures.

## Test data policy

Only use reserved domains such as `example.com`, `.invalid`, and synthetic phone numbers. Never commit real user reports or personal data.
