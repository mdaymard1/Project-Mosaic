# ADR-003 — Persistence Framework Selection

**Status:** Proposed pending architecture spike  
**Version:** 1.0

## Context

Mosaic requires:

- durable local persistence
- offline operation
- graph node and edge records
- evidence provenance
- migrations
- device-to-device synchronization
- eventual family sharing
- replaceable persistence behind repository protocols

Candidate approaches include:

- SwiftData
- Core Data with `NSPersistentCloudKitContainer`
- direct CloudKit
- SQLite-based persistence such as GRDB

Apple documents SwiftData support for synchronizing model data across a person’s devices using CloudKit. Apple’s most detailed first-party guidance for sharing object graphs between different iCloud users currently centers on Core Data with CloudKit and `CKShare`.

## Decision

Use SwiftData for the architecture spike, behind repository protocols.

Do not consider SwiftData permanently selected until the spike validates:

- graph performance
- migration behavior
- out-of-order node and edge handling
- background saves
- index rebuilding
- CloudKit synchronization
- the intended family-sharing boundary

If family sharing proves awkward or insufficiently controllable, evaluate Core Data with `NSPersistentCloudKitContainer` before production commitment.

## Alternatives

### SwiftData

Advantages:

- Swift-native model declarations
- strong SwiftUI integration
- automatic CloudKit synchronization support
- lower initial implementation cost

Risks:

- family-sharing capabilities and operational control must be validated
- framework evolution may affect migration strategy
- graph-heavy access patterns require careful testing

### Core Data with CloudKit

Advantages:

- mature persistence stack
- extensive migration capabilities
- detailed Apple guidance for CloudKit synchronization and cross-user sharing
- strong control over object graphs

Risks:

- greater complexity and boilerplate
- less natural Swift syntax
- higher initial implementation cost

### Direct CloudKit

Advantages:

- explicit control over zones, shares, records, and synchronization behavior

Risks:

- substantial custom local-cache and conflict-resolution work
- higher operational complexity
- greater coupling to CloudKit record mechanics

### SQLite or GRDB

Advantages:

- precise schema and query control
- predictable local performance
- strong migration control

Risks:

- custom CloudKit synchronization and sharing layer
- more infrastructure to build and maintain

## Consequences

- persistence remains isolated behind domain repository protocols
- SwiftData record types never become domain types
- the spike must produce measured results
- no production schema is considered frozen until synchronization and sharing are tested

## Acceptance Criteria

SwiftData may be accepted after the spike if it demonstrates:

- acceptable insertion and traversal performance for 10,000 nodes and 100,000 edges
- reliable repository behavior
- safe rebuilding of derived graph indexes
- tolerance for temporarily dangling references
- practical synchronization across devices
- a credible path to family sharing

## Official References

- Apple: SwiftData — Syncing model data across a person’s devices
- Apple: Sharing Core Data objects between iCloud users
- Apple: CloudKit shared records

## Guiding Principle

> Choose the simplest persistence framework that satisfies measured product requirements without contaminating the domain model.
