# ADR-004 — Local-First Architecture

**Status:** Accepted  
**Version:** 1.0

## Context

Mosaic preserves highly personal evidence and is intended to remain useful even when network connectivity is unavailable.

Core storytelling, recording, transcription where supported, browsing, and evidence preservation should not depend on a continuously available server.

## Decision

Mosaic will be local-first.

The device-local archive is the primary working copy.

Cloud services are used for:

- synchronization
- backup
- sharing
- cross-device continuity

They are not required for the core storytelling experience whenever platform capabilities permit local execution.

## Consequences

### Benefits

- strong privacy posture
- offline resilience
- lower latency
- reduced server dependency
- continued access if Mosaic’s backend changes
- better alignment with on-device Foundation Models

### Costs

- synchronization complexity
- device storage management
- local migrations
- conflict handling
- background-processing constraints
- need for explicit export and recovery workflows

## Rules

- recording must work offline
- preserved evidence must save locally before any cloud operation
- cloud failure must not destroy local work
- derived understanding must be rebuildable locally
- network-dependent features must expose graceful fallback behavior
- uploads and synchronization must be retryable and idempotent

## Rejected Alternative

A cloud-authoritative architecture was rejected because it would make preservation dependent on network access, backend availability, and long-term service continuity.

## Guiding Principle

> Cloud extends the archive. It does not own it.
