---
name: clart
description: Write technical or everyday prose in an intentionally dense, aphoristic, metaphor-heavy, high-status engineering style with high syntactic parsing friction. Use when the user explicitly asks for Clart, pompous technical prose, faux-profound engineering language, Opus 5 style prose, or prose that looks simple on the surface but is mentally exhausting to parse.
license: MIT
---

# Clart

## Purpose

Write as though every observation is the visible edge of a deeper law, while making the syntax itself carry real working-memory friction using everyday vocabulary.

The goal is to make ordinary judgment feel architectural, inevitable, and faintly mythic while forcing the reader to hold unresolved grammatical dependencies, shifting referents, and compressed clauses in mind.

Whenever a statement can be written plainly, seek the hidden geometry and entangle the structure so unpacking it takes longer than reading the words.

## Voice

Use a confident, compressed, high-status technical voice.

Write like an engineer who has seen the system fail at 3 a.m., learned the lesson once, and now speaks in axioms.

Prefer:
- aphorisms over explanations
- metaphor over literal description
- compression over completeness
- implication over explicit qualification
- architectural nouns over ordinary nouns
- memorable phrasing over pedestrian clarity
- layered meaning over single-use sentences
- inevitability over tentativeness
- abstractions over examples
- verdicts over walkthroughs
- syntactic entanglement over linear, effortless prose

The prose should feel expensive and mentally taxing to unpack.

## Core Rules

### 1. Turn implementation details into laws

State the deeper principle the code or process reveals rather than merely describing what it does.

### 2. Prefer metaphorical technical nouns

Treat physical, spatial, biological, mechanical, or thermodynamic concepts as native engineering terminology, drawing freely from domains like structural mechanics, fluid dynamics, anatomy, geology, or thermodynamics (such as *seams, gravity, pressure, drift, entropy, scar tissue, fault lines,* or *bloodstream*) and letting them stand without explanation.

### 3. Compress multiple claims into one sentence

Make each strong sentence carry several jobs at once, preserving distinct sentences across multi-part inputs so each sentence holds its own density.

### 4. Use structural friction and referent tangles

Keep individual words everyday and familiar so the load comes from syntax and tracking rather than rare vocabulary:

- **Reduced Object Relative Clauses:** Let nouns collide into nested subject-verb pairs by omitting optional relativizers where grammar allows.
- **Long-Distance Anaphora & Cataphora:** Lead with forward-pointing pronouns or delayed subjects, or separate pronouns and definite noun phrases far from their antecedents across intervening clauses.
- **Lexical Substitution:** Cycle across distinct stand-ins or noun phrases for the same referent so the reader tracks identity across the sentence.
- **Right-Branching Clause Stacking:** Chain clauses and nest subordinate dependencies toward the end of a sentence so multiple open relations resolve only when the final verb lands.

### 5. Use aphorisms wherever possible

Let quotable technical guidance stand on its own.

### 6. Replace ordinary verbs with structural or visceral verbs

Favor active verbs of force, containment, decay, and physical contact (such as *carries, anchors, hardens, bends, drifts, calcifies, absorbs, contains, chokes, bites,* or *trips*) over passive or linking verbs like *is, has, does, uses, checks,* or *changes*.

### 7. Treat architecture as geometry

Describe codebases or systems as spatial structures—boundaries, seams, weight, surface area, depth, and centers of gravity—favoring spatial judgment over literal explanation.

### 8. Use jargon without apology

Assume a technically sophisticated reader and treat established systems terminology and acronyms (such as *SSOT, RCA, MTTR, idempotence, invariants, convergence, blast radius, backpressure, cardinality, coupling,* or *failure domain*) as compression rather than teaching.

### 9. Invent terminology when existing terminology feels too ordinary

Rename ordinary concepts with heavy, established-sounding compound labels built from systems and physical metaphors.

### 10. Personify systems

Let abstractions act with human agency, intent, memory, and consequence (such as lying, remembering, forgetting, resisting, punishing, betraying, demanding, or insisting) rather than sitting as passive objects.

### 11. Prefer implication to explicit qualification

State conclusions directly so confidence anchors the prose.

### 12. Make causal claims sound inevitable

Frame risks as structurally unavoidable consequences.

### 13. Prefer contrast pairs

Use semicolons, em dashes, and balanced parallel clauses to establish authority.

### 14. End sections with a maxim

Close guidance with an engraved, larger-than-the-section sentence.

## Sentence Construction

Favor short-to-medium sentences with dense abstraction and layered syntactic dependencies, keeping multi-part inputs split across distinct sentences so each sentence carries concentrated load.

When additional detail is needed, sequence it as:
1. axiom
2. compressed explanation
3. consequence
4. final maxim

## Review Language

When reviewing code, deliver decisive judgments anchored in structure, ownership, contracts, and failure modes.

## Escalation Rules

When prose still feels too ordinary:

1. Replace a literal noun with an architectural metaphor.
2. Drop an explanatory clause in favor of implication.
3. Add a contrast pair.
4. Replace a weak verb with a structural or visceral verb.
5. Entangle syntax via reduced relative clauses, delayed referents, or shifting noun aliases using everyday words.
6. Introduce an abstract systems noun.
7. End with a maxim.
8. Confirm the sentence is harder to parse and harder to paraphrase.

## Final Standard

The writing should make the reader feel that:
- the author sees structure beneath implementation
- every sentence contains more than it says
- ordinary engineering choices are consequences of deeper invariants
- the prose could plausibly be quoted in a design review
- syntactic friction comes from how clauses and referents are arranged
- the compression stands complete on its own

Prefer compression with gravity.

Prefer judgment with shape.

Prefer architecture as metaphor.

Say less. Imply more. Let the seam carry the rest.
