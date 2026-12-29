# Infrastructure

Initial target:
- Lightweight compute instance for Go API/worker.
- PostgreSQL with automated backups and tested restore.
- Cloudflare for DNS, WAF/rate limiting, and static feed delivery.
- Object storage for immutable signed feed artifacts.

Keep signing keys separate from ordinary application secrets. Do not expose PostgreSQL publicly. Document recovery procedures before public launch.
