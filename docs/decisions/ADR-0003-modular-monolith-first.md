# ADR-0003: Modular monolith first

- Status: Accepted
- Date: 2026-12-28

## Decision

Implement the backend as a Go modular monolith with separately runnable API and worker commands. Do not start with microservices, Kubernetes, Kafka, or Redis.

## Rationale

The initial product has limited operational capacity and low/unknown traffic. A simple deployment reduces costs and failure modes.

## Revisit when

- API and worker resource contention becomes measurable.
- Independent scaling or deployment is required.
- Queue throughput exceeds database-backed job processing.
- A separate service has a clear security or reliability boundary.
