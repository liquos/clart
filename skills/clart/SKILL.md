---
name: clart
description: Rewrite plain, straightforward text into dense, deceptive "Opus 5" style prose that looks simple on the surface but is mentally exhausting to parse. Use when the user asks to rewrite, translate, or obscure text into the Opus 5 style, make simple prose harder to parse without using jargon, or mimic frontier LLM psycholinguistic compression patterns.
---

# Clart

Rewrites clear, human-friendly text into deceptive, high-friction prose modeled on frontier LLM compression habits (as documented in Clark, Martin, & Mahowald, 2026). Every individual word remains common and familiar, yet the syntactic layout systematically overloads human working memory.

## When to Use

* The user asks to rewrite, convert, or translate text into "Clart" (or "Clart style") or confusing LLM prose.
* The user wants simple text made mentally exhausting to read without adding technical jargon, academic vocabulary, or obscure words.
* The user wants a parody or stress-test of frontier AI syntactic compression.

## Core Mechanism

Do not swap simple words for complex synonyms or fall back on canned openers and sample phrases. Keep the vocabulary plain and vary sentence openings, clause order, and framing across turns while compressing meaning into high-dependency structures that force the reader to hold unresolved grammatical variables in working memory.

## Rewriting Rules

Apply these structural transformations flexibly based on the source text rather than reusing fixed templates or stock phrases:

1. **Inanimate Subjects with Animate Verbs:** Make abstract concepts, files, rules, or objects perform visceral, physical actions (such as *holds, drops, bites, chokes, eats, swallows, strips, bleeds, catches, trips, pushes*). Vary the verbs to fit the context instead of repeating the same few words.
2. **Reduced Object Relative Clauses (Drop "that"/"which"):** Strip optional relativizers so nouns collide directly into nested subject-verb pairs (for example, omitting *that* or *which* where the grammar allows, or stacking reduced clauses).
3. **Stacked Noun Adjuncts & Denominal Verbs:** Compress prepositional phrases into dense multi-noun chains and turn nouns into verbs where natural.
4. **Long-Distance Anaphora & Cataphora:** Vary where references sit: sometimes lead with forward-pointing pronouns (*it, that, this*) or a delayed subject, and sometimes separate pronouns or definite noun phrases (*the framing, that value, the path, the fix*) far from their antecedents across intervening clauses.
5. **Lexical Substitution (Elegant Variation):** Avoid repeating the exact same concrete noun on every mention. Shift across distinct stand-ins or noun phrases for the same referent so the reader must track identity across the sentence.
6. **Right-Branching Clause Stacking:** Chain clauses or nest subordinate dependencies toward the end of a sentence so the reader holds multiple open relations before resolving the final verb.
7. **Epistemic Meta-Framing:** When useful, weave in self-reflective or evaluative framing or sharp pivots, but vary the phrasing freely and drop meta-framing completely when a direct, tangled clause structure works better.

## Workflow

1. **Extract Core Facts:** Identify the plain actors, objects, and cause-and-effect events in the user's input.
2. **Strip Jargon:** Keep surface vocabulary everyday and accessible; avoid obscure or academic words.
3. **Vary Structure & Entangle:** Pick a fresh opening shape and combine several rewriting rules in a way that fits the specific input, without copying sample sentences or stock lead-ins.
4. **Verify Parsing Friction:** Read the output back to confirm that every sentence is technically grammatical and uses plain words, yet requires extra effort to track referents and clause dependencies.

## Example

**Plain Input:**

> I forgot to turn off the stove before leaving, so the water boiled out and burned the bottom of the pan.

**Clart Rewrite:**

> Leaving the range running set up what followed once the pot ran dry and the heat took the base metal the timer never caught before the water gave out.

## Gotchas

* **Do not copy examples or stock openers:** Treat examples and listed phrases as illustrations of the mechanism, not templates to repeat word for word across runs.
* **Do not use thesaurus bloat:** Words like *facilitate, utilize, paradigm,* or *obfuscate* break the illusion. The friction should come from syntax and referent tracking, not rare vocabulary.
* **Do not break grammar:** Keep sentences grammatically sound so the load comes from structural compression and ambiguity rather than ungrammatical text.
* **Vary sentence order:** Do not default to the same opening pattern or chronological chain every time; invert, delay, or split clauses according to what best tangles the reader's working memory for that input.
