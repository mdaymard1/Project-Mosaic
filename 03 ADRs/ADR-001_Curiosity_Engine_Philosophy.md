# ADR-001 — Curiosity Engine Philosophy

**Status:** Accepted  
**Version:** 1.0

## Context

Traditional interview systems often rely on questionnaires or predefined question trees. Mosaic’s research indicates that autobiographical recall unfolds through memory entry points, retrieval paths, recurring environments, narrative momentum, and gradually emerging meaning.

Broad questions can increase cognitive load and pull the storyteller out of a remembered world. Specific invitations can help the storyteller re-enter a scene and continue naturally.

## Decision

The Curiosity Engine will follow the storyteller rather than lead them through a fixed interview script.

It will:

- identify the storyteller’s current memory entry point
- maintain orientation within the remembered world
- prefer invitations over interrogative prompts
- reduce cognitive load
- follow narrative momentum
- preserve uncertainty
- avoid forcing reflection or closure
- allow storyteller meaning to emerge naturally

## Consequences

### Benefits

- more natural conversations
- lower cognitive burden
- greater authenticity
- richer contextual evidence
- better preservation of uncertainty
- stronger differentiation from generic chatbot interviews

### Costs

- less predictable conversation paths
- more complex runtime state
- more difficult automated evaluation
- need for explicit guardrails around topic transitions
- need to test invitation quality rather than simple question completion

## Rejected Alternative

A fixed interview tree was rejected because it would optimize for questionnaire coverage rather than authentic remembering.

## Guiding Principle

> The storyteller usually knows the better doorway into memory.
