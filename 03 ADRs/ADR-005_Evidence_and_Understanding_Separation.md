# ADR-005 — Evidence and Understanding Separation

**Status:** Accepted  
**Version:** 1.0

## Context

Mosaic preserves original human testimony while also using model-assisted analysis to extract entities, suggest experiences, identify themes, and support discovery.

Without a strict boundary, derived interpretation could be mistaken for the storyteller’s own words or for historical fact.

## Decision

Mosaic will maintain a permanent architectural separation between:

### Preserved Evidence

- original audio
- original video
- original text
- photographs
- documents
- transcript segments
- storyteller corrections
- storyteller reflections

### Storyteller Meaning

- explicit significance
- personal interpretation
- counterfactual reflection
- later reinterpretation

### Derived Understanding

- Experience candidates
- Theme candidates
- Value Signals
- Identity Signals
- Inflection Chains
- Legacy Chains
- Life Hub classifications
- generated summaries and answers

Derived understanding must include:

- provenance
- confidence
- derivation status
- analysis version
- creation time
- supporting evidence references

## Consequences

### Benefits

- explainable AI behavior
- future reprocessing with improved models
- protection against hallucinated biography
- preservation of uncertainty
- clear ownership of meaning
- reversible interpretation

### Costs

- more storage records
- more complex UI labeling
- need for provenance-aware queries
- versioning of derived results
- need to distinguish confirmed and proposed understanding

## Mutability Rules

### Immutable or historical

- original evidence
- prior corrections
- prior reflections

### Append-only

- new evidence
- new corrections
- new reflections

### Revisable or regenerable

- themes
- identity signals
- value signals
- generated stories
- discovery answers
- provisional graph relationships

## Rejected Alternative

Storing model-generated summaries as canonical biography was rejected because future models may reinterpret the same evidence more accurately and because summaries can obscure uncertainty.

## Guiding Principle

> Evidence is entrusted to Mosaic. Meaning belongs to the storyteller. Understanding remains provisional.
