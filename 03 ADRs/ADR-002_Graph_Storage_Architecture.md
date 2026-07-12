# ADR-002 — Graph Storage Architecture

**Status:** Accepted for the architecture spike  
**Version:** 1.0

## Context

Mosaic’s domain is graph-shaped. Experiences connect to people, places, environments, objects, communities, reflections, themes, inflection chains, legacy chains, and supporting evidence.

Many important relationships require their own metadata:

- confidence
- provenance
- derivation method
- creation time
- analysis version
- storyteller confirmation
- supersession state

A simple array of direct object relationships is not sufficient for all of these needs.

## Decision

Mosaic will use:

- conventional local persistence
- stable domain records
- explicit graph node records
- explicit graph edge records
- provenance records linking derived edges to evidence
- rebuildable in-memory adjacency indexes
- a domain-level graph service

Mosaic will not introduce a dedicated graph database for V1.

## Consequences

### Benefits

- graph semantics remain explicit
- provenance can be stored directly
- bounded graph traversal remains efficient
- local-first operation remains practical
- only one durable persistence system is required
- future migration to another persistence engine remains possible

### Costs

- custom graph traversal code
- more persistence records
- custom index rebuilding
- dangling-edge reconciliation
- stricter governance of graph vocabulary

## Decision Rule

Use direct persistence relationships for ownership and lifecycle.

Use explicit graph edges when a relationship needs provenance, confidence, history, independent lifecycle, or analysis metadata.

## Reconsideration Triggers

Revisit a dedicated graph database only if measured requirements show:

- millions of edges per archive
- unacceptable bounded traversal performance
- central server-side graph analytics
- routine cross-archive graph queries
- graph algorithms becoming a core interactive feature

## Guiding Principle

> Store important connections explicitly. Add infrastructure only when reality requires it.
