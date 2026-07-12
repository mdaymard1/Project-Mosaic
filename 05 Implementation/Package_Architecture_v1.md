# Project Mosaic

# Package Architecture v1.0

## Status

Proposed for the architecture spike.

---

# Purpose

This document defines the initial Swift package structure for Project Mosaic.

The goal is to preserve clean domain boundaries from the beginning without creating unnecessary package fragmentation.

The architecture should:

- reflect the Mosaic domain
- keep Apple frameworks at the edges
- support isolated testing
- allow persistence and AI implementations to change
- avoid circular dependencies
- remain practical for a small team
- support future iPhone, iPad, and macOS applications

---

# Decision Summary

The architecture spike will begin with five core modules:

```text
MosaicDomain
MosaicPersistence
MosaicGraph
MosaicAI
MosaicFeatures
```

The application target will compose these modules:

```text
MosaicApp
```

The Curiosity Engine and Understanding Engine will initially live inside `MosaicAI` as separate internal components.

They should become independent packages only if their size, reuse, or release cadence later justifies that separation.

---

# High-Level Dependency Graph

```text
MosaicApp
    ↓
MosaicFeatures
    ↓
MosaicAI
    ↓
MosaicGraph
    ↓
MosaicPersistence
    ↓
MosaicDomain
```

This diagram represents the primary composition direction, not a requirement that every module import every module beneath it.

The most important rule is:

> Dependencies point inward toward the domain.

`MosaicDomain` must not depend on any other Mosaic package.

---

# Package 1 — MosaicDomain

## Responsibility

`MosaicDomain` defines the technology-independent language of the system.

It contains the canonical domain types and business rules that should remain valid even if Apple replaces every framework used by the application.

## Contains

Examples:

```swift
EvidenceSource
EvidenceSegment
Narrative
Observation
Correction
Reflection
Experience
Episode
Person
Place
Environment
Community
Relationship
Theme
ValueSignal
IdentitySignal
InflectionChain
LegacyChain
GraphNode
GraphEdge
EvidenceReference
NarrativeState
Confidence
```

It may also contain:

- value types
- identifiers
- enums
- domain validation
- domain errors
- repository protocols
- service protocols
- use-case input and output types

## Must Not Import

- SwiftUI
- SwiftData
- CloudKit
- AVFoundation
- Speech
- Foundation Models APIs
- app-specific UI code

`Foundation` may be imported for basic Swift value types such as `Date`, `UUID`, and `URL`.

## Why

This package is the stable center of Mosaic.

If Mosaic later adopts Core Data, GRDB, a server database, or another AI model, these types and rules should remain substantially unchanged.

---

# Package 2 — MosaicPersistence

## Responsibility

`MosaicPersistence` implements durable local storage and repository protocols defined by `MosaicDomain`.

## Contains

- SwiftData model records
- model containers
- migrations
- repository implementations
- evidence file storage
- transaction handling
- import and export utilities
- persistence-specific mapping code
- optional CloudKit configuration

## Imports

```text
MosaicDomain
SwiftData
Foundation
```

It may later import:

```text
CloudKit
CoreData
CryptoKit
```

when those capabilities are required.

## Must Not Contain

- conversational behavior
- invitation generation
- theme interpretation
- SwiftUI views
- feature navigation

## Mapping Boundary

Persistence records should not escape the package.

SwiftData records must map into domain types before being returned to the rest of the application.

## Why

This prevents SwiftData from becoming the domain model.

SwiftData is a persistence implementation, not the architecture.

---

# Package 3 — MosaicGraph

## Responsibility

`MosaicGraph` provides graph storage abstractions, traversal, indexing, provenance lookup, and path discovery.

## Contains

- graph repository protocols or adapters
- adjacency indexes
- bounded traversal
- path search
- edge filtering
- provenance resolution
- graph validation
- dangling-edge reconciliation
- graph scoring utilities
- Life Hub detection primitives

## Imports

```text
MosaicDomain
```

It may depend on repository protocols that are implemented by `MosaicPersistence`.

A concrete composition layer may inject persistence implementations into graph services.

## Must Not Contain

- SwiftData record types
- Foundation Model prompts
- SwiftUI views
- user-facing copy

## Why

Graph behavior is central enough to deserve its own boundary.

It should remain independent of how nodes and edges are physically stored.

---

# Package 4 — MosaicAI

## Responsibility

`MosaicAI` contains the model-assisted behavior of the system.

It coordinates structured extraction, curiosity planning, understanding passes, and grounded answer generation.

## Internal Components

### Curiosity Engine

Responsible for:

- identifying entry points
- tracking retrieval paths
- detecting narrative signals
- reducing cognitive load
- proposing follow-up invitations
- respecting open narratives

### Understanding Engine

Responsible for:

- candidate Experience extraction
- entity extraction
- relationship proposals
- Theme proposals
- Life Hub detection
- Inflection Chain suggestions
- Legacy Chain suggestions
- confidence and provenance metadata

### Model Gateway

Responsible for isolating Apple Foundation Models from Mosaic logic.

The principle is:

> Mosaic logic depends on a model gateway, not directly on one vendor API.

## Imports

```text
MosaicDomain
MosaicGraph
```

The concrete Apple implementation may additionally import Apple's Foundation Models framework.

## Must Not Contain

- SwiftUI screens
- SwiftData records
- navigation state
- file-system implementation details

## Why

AI models are replaceable.

Curiosity and understanding rules are Mosaic intellectual property and should not be inseparably coupled to one model API.

---

# Package 5 — MosaicFeatures

## Responsibility

`MosaicFeatures` contains user-facing feature logic and SwiftUI views.

## Initial Features

### Capture

- audio recording screen
- transcription progress
- narrative review
- save and retry behavior

### Conversation

- current invitation
- storyteller response
- conversational state
- session completion

### Discovery

- people list
- places list
- Experience list
- graph connection details
- evidence provenance display

## Contains

- SwiftUI views
- feature state
- presentation models
- feature coordinators
- UI-specific formatting
- accessibility behavior

## Imports

```text
MosaicDomain
MosaicGraph
MosaicAI
```

It should receive persistence capabilities through injected protocols rather than importing SwiftData records directly.

## Must Not Contain

- persistence schema
- Foundation Model implementation details
- graph traversal algorithms
- business rules duplicated from `MosaicDomain`

---

# Application Target — MosaicApp

## Responsibility

The application target is the composition root.

It creates concrete implementations and injects them into features.

## Contains

- app entry point
- dependency container
- environment configuration
- package composition
- application lifecycle
- entitlements
- app-specific assets
- top-level navigation

## Why

The application target should be thin.

Its job is assembly, not domain behavior.

---

# Repository Protocol Placement

Repository protocols should live in `MosaicDomain`.

Concrete implementations should live in `MosaicPersistence`.

This keeps dependency direction correct.

---

# Dependency Rules

## Rule 1 — No Package Imports MosaicFeatures

Feature code is an outer layer.

## Rule 2 — MosaicDomain Has No Mosaic Dependencies

It is the innermost package.

## Rule 3 — Persistence Models Never Escape MosaicPersistence

Convert them to domain types.

## Rule 4 — AI Framework Types Never Escape MosaicAI

Convert model outputs into Mosaic domain types.

## Rule 5 — SwiftUI Never Appears Below MosaicFeatures

Domain and architecture packages remain UI-independent.

## Rule 6 — No Circular Dependencies

If two packages require each other, the boundary is wrong.

Extract a protocol or value type into `MosaicDomain`.

## Rule 7 — Protocols Follow the Consumer

A protocol belongs with the layer that needs the capability, not automatically with the layer that implements it.

---

# Concurrency Model

Mosaic should adopt Swift Concurrency from the beginning.

Recommendations:

- Domain values should generally conform to `Sendable`.
- Repository implementations should use actors when protecting mutable state.
- Graph index mutation should occur inside an actor.
- Long-running transcription and AI work should be cancellable.
- SwiftUI-facing state should remain `@MainActor`.
- Do not pass SwiftData model objects across actors.

---

# Testing Strategy

## MosaicDomainTests

Test:

- validation
- equality
- confidence rules
- narrative-state transitions
- domain invariants

## MosaicPersistenceTests

Test:

- mappings
- migrations
- CRUD behavior
- evidence immutability
- out-of-order graph records
- repository contracts

## MosaicGraphTests

Test:

- adjacency building
- one-to-three-hop traversal
- cycles
- provenance queries
- dangling edges
- path limits

## MosaicAITests

Test:

- structured parsing
- grounding
- uncertainty preservation
- invitation selection
- unsupported inference rejection

## MosaicFeaturesTests

Test:

- presentation state
- cancellation
- error handling
- loading states
- navigation behavior

---

# Initial Spike Targets

For the architecture spike, create:

```text
Packages/
├── MosaicDomain/
├── MosaicPersistence/
├── MosaicGraph/
├── MosaicAI/
└── MosaicFeatures/

Apps/
└── MosaicApp/
```

Do not create additional packages during the spike unless a clear boundary problem appears.

---

# Packages Deferred

The following possible packages should not be created yet:

```text
MosaicCuriosity
MosaicUnderstanding
MosaicDiscovery
MosaicSharing
MosaicCloudKit
MosaicAudio
MosaicTranscription
MosaicExport
```

These concepts may begin as folders or internal components inside the five core packages.

They should be promoted only when at least one of the following is true:

- the component is independently reusable
- the component has substantial isolated tests
- the component needs a separate dependency set
- the component changes at a different cadence
- the component is becoming difficult to understand within its current package

This avoids package proliferation.

---

# Suggested Internal Structure

## MosaicDomain

```text
Sources/MosaicDomain/
├── Evidence/
├── Narrative/
├── Experience/
├── People/
├── Graph/
├── Understanding/
├── Repositories/
└── Shared/
```

## MosaicPersistence

```text
Sources/MosaicPersistence/
├── SwiftDataRecords/
├── Repositories/
├── Mapping/
├── Files/
├── Migration/
└── Configuration/
```

## MosaicGraph

```text
Sources/MosaicGraph/
├── Index/
├── Traversal/
├── Provenance/
├── Validation/
└── Services/
```

## MosaicAI

```text
Sources/MosaicAI/
├── Curiosity/
├── Understanding/
├── FoundationModels/
├── Prompts/
├── StructuredOutput/
└── Evaluation/
```

## MosaicFeatures

```text
Sources/MosaicFeatures/
├── Capture/
├── Conversation/
├── Discovery/
├── SharedUI/
└── Navigation/
```

---

# Naming Guidance

Use domain names rather than technical names.

Prefer:

```text
ExperienceRepository
CuriosityPlanner
EvidenceReference
GraphConnection
```

Avoid vague names such as:

```text
DataManager
AIService
Helper
Utils
Common
```

A type name should communicate its role in Mosaic without requiring knowledge of its implementation.

---

# Tradeoffs

## Benefits

- clean dependency direction
- strong testability
- replaceable persistence
- replaceable AI implementation
- easier future multi-platform reuse
- reduced risk of SwiftData leaking into domain logic
- clear ownership of behavior

## Costs

- more mapping code
- more dependency injection
- additional targets
- slightly slower initial prototyping
- need to maintain package boundaries deliberately

These costs are justified because Mosaic is intended to evolve for years and preserve data for decades.

---

# Final Decision

The architecture spike will begin with five Swift packages and one thin application target:

```text
MosaicDomain
MosaicPersistence
MosaicGraph
MosaicAI
MosaicFeatures
MosaicApp
```

The system will not begin with a package for every conceptual subsystem.

Boundaries will be promoted gradually when evidence from the codebase justifies them.

---

# Guiding Principle

> Modularize around stable responsibilities, not every noun in the design documents.

The purpose of modularity is clarity and replaceability.

It is not to maximize the number of packages.
