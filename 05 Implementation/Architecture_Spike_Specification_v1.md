# Project Mosaic

# Architecture Spike Specification v1.0

## Purpose

The purpose of this spike is to validate the core architectural assumptions of Mosaic before significant implementation begins.

The spike is intentionally narrow.

Its goal is learning, not building features.

---

# Primary Questions

1. Can SwiftData support the Experience Graph?
2. Can graph indexes be rebuilt efficiently?
3. Can Foundation Models support the Curiosity workflow?
4. Can evidence and understanding remain properly separated?
5. Does a local-first architecture feel natural?
6. What assumptions are incorrect?

---

# Scope

The spike should implement only the smallest end-to-end slice.

---

# Vertical Slice

```text
Record Narrative
        ↓
Transcribe
        ↓
Persist Evidence
        ↓
Extract Entities
        ↓
Create Graph Relationships
        ↓
Generate Follow-Up Invitation
        ↓
Simple Discovery UI
```

---

# Out of Scope

The following should NOT be built during the spike:

- family sharing
- books
- legacy transfer
- avatar functionality
- timeline visualizations
- multi-user support
- cloud synchronization
- advanced search
- export pipelines

---

# Deliverables

## 1. Audio Recording

Validate:

- recording quality
- file management
- transcript association

---

## 2. Narrative Persistence

Persist:

- audio file
- transcript
- metadata
- timestamps

---

## 3. Entity Extraction

Extract:

- people
- places
- environments
- objects
- uncertainty signals

---

## 4. Experience Candidate Generation

Create provisional:

- Experiences
- Episodes
- Relationships

All should remain explainable.

---

## 5. Experience Graph Prototype

Validate:

- node creation
- edge creation
- graph traversal
- index rebuilding

---

## 6. Curiosity Prototype

Generate:

- one grounded follow-up invitation

Examples:

"Let's go back to the ice rink."

"What do you remember most about Lee?"

---

## 7. Discovery Prototype

Display:

- people
- places
- experiences
- relationships

No advanced UI required.

---

# Technical Goals

---

## Persistence Test

Target Dataset:

- 10,000 nodes
- 100,000 edges

Validate:

- insertion speed
- retrieval speed
- index rebuilding

---

## Graph Queries

Examples:

Find all experiences involving a person.

Find related experiences within three hops.

Find evidence supporting a relationship.

---

## Foundation Model Evaluation

Measure:

- extraction quality
- invitation quality
- hallucination rate
- latency

---

# Success Criteria

The spike succeeds if we can:

1. Record and transcribe a narrative.
2. Build graph relationships.
3. Generate grounded invitations.
4. Explore relationships.
5. Preserve provenance.
6. Maintain explainability.

---

# Failure Conditions

The spike should trigger architectural reconsideration if:

- graph performance is unacceptable
- persistence becomes overly complex
- AI quality is insufficient
- evidence provenance becomes difficult
- local-first assumptions fail

---

# Candidate Package Structure

```text
Packages
├── MosaicDomain
├── MosaicEvidence
├── MosaicGraph
├── MosaicCuriosity
├── MosaicUnderstanding
├── MosaicPersistence
├── MosaicFoundationModels
└── MosaicApp
```

---

# Recommended Implementation Order

Phase 1
- Audio recording
- Transcription

Phase 2
- Evidence persistence
- Graph prototype

Phase 3
- Entity extraction
- Curiosity invitations

Phase 4
- Discovery prototype

---

# Deliverable Demo

The spike should support:

1. Record story about childhood home.
2. Persist transcript.
3. Identify people and places.
4. Build graph connections.
5. Ask an intelligent follow-up question.
6. Display discovered relationships.

---

# Metrics

Measure:

- transcription latency
- extraction latency
- graph rebuild time
- memory usage
- graph traversal speed
- invitation usefulness

---

# Conclusion

The Architecture Spike exists to validate assumptions.

The goal is not feature completeness.

The goal is confidence.

At the end of the spike, Mosaic should answer:

Can this architecture support the long-term vision?
