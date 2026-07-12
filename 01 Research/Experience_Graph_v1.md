# Project Mosaic

# Experience Graph v1.0

## Purpose

The Experience Graph is the conceptual center of Mosaic.

Its purpose is to represent a human life as interconnected experiences rather than as a simple timeline.

---

# Core Principle

Lives are networks.

People rarely remember:

    Event A → Event B → Event C

They more often remember:

- places
- people
- songs
- routines
- relationships
- transformations

that lead naturally into one another.

---

# High-Level Model

```text
Evidence
    ↓
Narratives
    ↓
Experiences
    ↓
Graph Connections
    ↓
Understanding
    ↓
Discovery
```

---

# Why Graphs?

A timeline cannot easily represent:

- one person influencing many experiences
- one environment shaping multiple life chapters
- recurring themes
- counterfactual reflections
- legacy chains

Graphs model these relationships naturally.

---

# Node Types

## Person
Examples:
- Mother
- Lori
- Lee Bird
- Wife

---

## Experience
Examples:
- Ice Rink Years
- Finding Faith
- Becoming a Programmer

---

## Episode
Examples:
- First Bible Study
- First Utility Program
- Gap Rejection

---

## Place
Examples:
- Sunset District
- Marina District
- San Bruno

---

## Environment
Examples:
- Childhood Home
- Ice Rink
- Church
- Gap

---

## Object
Examples:
- Speed Skates
- CP/M Computer
- COBOL Book

---

## Community
Examples:
- Church Community
- Skating Community
- Engineering Teams

---

## Theme
Examples:
- Family
- Curiosity
- Faith
- Mentorship

---

## Reflection
Examples:
- "He was like the big brother I never had."
- "Maybe I should have been less shy."

---

## Journey
Examples:
- Becoming a Programmer
- Developing Faith

---

## Legacy Chain
Examples:
- Faith Through Generations
- Stories Passed to Family

---

# Edge Types

## involvedIn

Person → Experience

---

## occurredAt

Experience → Place

---

## existedWithin

Experience → Environment

---

## influenced

Person → Person

Person → Experience

Experience → Experience

---

## associatedWith

Song → Person

Object → Experience

Theme → Experience

---

## ledTo

Episode → Experience

Experience → Experience

---

## remindedBy

Experience → Song

Experience → Object

---

## revisitedBy

Experience → Reflection

---

## partOf

Episode → Experience

Experience → Journey

---

## continuesThrough

Value → Legacy Chain

---

# Provenance

Every meaningful graph relationship should be traceable.

Example:

Lee Bird
    ↓ influenced
Mentorship Theme

Supported by:

- Narrative #005
- Transcript timestamp
- Reflection evidence

---

# Life Hubs

Certain environments repeatedly appear across many experiences.

Examples:

- Childhood Home
- Ice Rink
- Gap
- Church

These become:

## Life Hubs

A Life Hub may contain:

- people
- routines
- transformations
- relationships
- identity formation

---

# Journey Examples

## Becoming a Programmer

Graveyard Shift
    ↓
Programmer Mentor
    ↓
COBOL
    ↓
City College
    ↓
Career

---

## Finding Faith

Girl at Gap
    ↓
Bible Study
    ↓
Church Community
    ↓
Marriage
    ↓
Family Legacy

---

# Discovery Examples

Questions the graph should answer:

- Who influenced Grandpa the most?
- Which places mattered most?
- How did Grandpa become a programmer?
- What experiences shaped faith?
- Which memories involve belonging?
- What songs are associated with important people?

---

# Graph Principles

1. Evidence remains the source of truth.
2. Graph relationships are explainable.
3. Derived relationships remain provisional.
4. Understanding can evolve.
5. Multiple interpretations may coexist.
6. Open narratives remain open.
7. Generated stories are views over the graph.

---

# Long-Term Vision

Future family members should be able to explore:

Person
    ↓
Relationship
    ↓
Experience
    ↓
Theme
    ↓
Understanding

rather than merely reading chronological data.

The Experience Graph exists to make lives discoverable.
