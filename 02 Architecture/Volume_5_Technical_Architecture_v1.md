# Project Mosaic

# Volume 5 — Technical Architecture v1.0

## Purpose

This volume defines the initial technical architecture of Mosaic.

It translates philosophy and research into software systems.

---

# Architectural Goals

Mosaic should be:

- Private by default
- Local first
- Evidence grounded
- Explainable
- Durable for decades
- AI-improvable over time
- Family shareable
- Replaceable at every major layer

---

# High-Level Architecture

```text
SwiftUI Applications
        ↓
Conversation Runtime
        ↓
Curiosity Engine
        ↓
Understanding Engine
        ↓
Experience Graph
        ↓
Persistence Layer
        ↓
Evidence Archive
```

---

# Runtime Layers

## Presentation Layer

Responsibilities:

- storytelling UI
- discovery UI
- family exploration
- visualizations
- audio playback

Technology:

- SwiftUI
- Observation framework

---

## Conversation Runtime

Responsibilities:

- maintain conversational state
- orchestrate AI interactions
- preserve context
- coordinate invitations

Concepts:

- Current World
- Current Experience
- Active People
- Active Themes
- Retrieval Paths

---

## Curiosity Engine

Responsibilities:

- identify entry points
- detect energy peaks
- reduce cognitive load
- suggest invitations
- maintain narrative flow

Purpose:

Help memories emerge naturally.

---

## Understanding Engine

Responsibilities:

- derive Experiences
- identify Themes
- discover relationships
- identify Life Hubs
- build Identity Signals
- build Legacy Chains

Purpose:

Support discovery and reinterpretation.

---

## Experience Graph

Responsibilities:

- represent relationships
- support exploration
- preserve provenance
- support future AI models

The Experience Graph is the conceptual center of Mosaic.

---

## Persistence Layer

Responsibilities:

- local storage
- synchronization
- rebuild indexes
- archive durability

Initial technologies:

- SwiftData
- CloudKit

---

## Evidence Archive

Responsibilities:

- preserve original evidence
- support export
- retain history

Examples:

- audio
- photos
- videos
- journals
- documents

Evidence is immutable.

---

# Proposed Apple Technologies

## SwiftUI

UI framework.

---

## SwiftData

Metadata persistence.

---

## CloudKit

Synchronization and family sharing.

---

## Foundation Models

Responsibilities:

- extraction
- classification
- invitation planning
- answer generation

Not responsible for truth.

---

## Speech Framework

Responsibilities:

- transcription
- speaker separation
- voice input

---

## AVFoundation

Responsibilities:

- recording
- playback
- media management

---

# Processing Pipeline

Audio
    ↓
Transcription
    ↓
Narrative
    ↓
Observations
    ↓
Experience Candidates
    ↓
Graph Updates
    ↓
Understanding Pass
    ↓
Discovery Ready

---

# Understanding Passes

Examples:

1. Entity extraction
2. Relationship discovery
3. Theme recalculation
4. Journey identification
5. Legacy chain detection

These passes should be rerunnable.

---

# Persistence Principles

Persist:

- evidence
- graph nodes
- graph edges
- embeddings
- confirmations

Regenerate:

- stories
- summaries
- answers
- themes
- identity signals

---

# Graph Principles

The graph should be:

- explainable
- provenance backed
- rebuildable
- evolvable

Derived relationships remain provisional.

---

# Privacy Model

Tier 1:
Fully local.

Tier 2:
Encrypted cloud synchronization.

Tier 3:
Family sharing.

Tier 4:
Legacy transfer.

---

# Family Architecture

Examples:

Private Archive

Shared Archive

Family Archive

The storyteller remains in control.

---

# Embeddings

Candidate embedding types:

- semantic
- emotional
- relationship
- atmosphere

Purpose:

Enable discovery.

Examples:

- memories involving belonging
- experiences similar to Christmas Eve
- recurring mentorship experiences

---

# Architectural Boundaries

AI should:

- observe
- classify
- suggest
- connect

AI should not:

- invent memories
- impersonate people
- assign truth
- remove uncertainty

---

# Replaceable Components

The following layers should remain replaceable:

- persistence
- transcription
- AI models
- embedding models

The Human Experience Model should remain stable.

---

# Initial Product Slice

Record narrative
    ↓
Transcribe
    ↓
Extract entities
    ↓
Create graph relationships
    ↓
Generate invitation
    ↓
Enable discovery

This validates the entire architecture.

---

# Success Criteria

A future family member should feel:

"I am getting to know this person."

rather than:

"I am reading stored information."

---

# Conclusion

Project Mosaic is fundamentally:

Evidence Archive
        +
Experience Graph
        +
Curiosity Engine
        +
Understanding Engine
        +
Discovery Platform

AI is an important capability.

It is not the center.

Human experience remains the center.
