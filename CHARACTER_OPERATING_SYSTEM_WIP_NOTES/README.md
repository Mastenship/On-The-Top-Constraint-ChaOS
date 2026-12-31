# ChaOS WIP — Design Notes

**Status:** Working discussion record, not a ChaOS runtime module or an approved architecture specification.  
**Started:** 2026-10-16.  
**Companion directory:** `../CHARACTER_OPERATING_SYSTEM_WIP/` (the editable ChaOS architecture).  
**Stable reference:** `../CHARACTER_OPERATING_SYSTEM/` (do not modify merely to explore proposals).

## Why this directory exists

Preserve the reasoning, domain distinctions, proposed mechanisms, unresolved choices, and examples from ChaOS WIP design conversations so a future collaborator or a later conversation can recover the *why*, not merely copy the surface style. The design is still in discovery. Notes here are not self-authorizing instructions to change the architecture.

Keep these notes **outside the WIP module folder and its load-order table of contents**: they are design memory, not runtime instructions. A note does not create canonical tokens, permit new operations, or amend OTTC governance.

## Read in this order

1. [01 — Architectural method and constraints](01_ARCHITECTURAL_METHOD.md) — why ChaOS's formatting, repetition, authority boundaries, and qualitative mechanics matter.
2. [02 — Inventory discovery](02_INVENTORY_DISCOVERY.md) — the principal active design conversation; established directions and unresolved questions.
3. [03 — Capability backlog](03_CAPABILITY_BACKLOG.md) — other future character capabilities and possible inventory dependencies.
4. [04 — Research anchors](04_RESEARCH_ANCHORS.md) — research lineages and candidate distinctions for adjudicating the ontology of each backlog item; records the 2026-12-09 embodiment and deferral ("Asynchronous Processing") clarifications.
5. [05 — Place memory](05_PLACE_MEMORY.md) — what the character knows about places it has been; paired with the Map Generator's [last-seen place record](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/LAST_SEEN_PLACE_RECORD.md).
6. [06 — Spatial references and ending spatial effects](06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md) — how the character points at a place or object, and when fear or comfort tied to a place should end; paired with the Map Generator's [condition reports](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md).
7. [07 — Turn input and the Shadow memory scan](07_TURN_INPUT_AND_SHADOW_SCAN.md) — **the environment reaches the character as prose, never as code**; the order of a turn; how low-salience memories are scanned for the Shadow COT. Paired with the Map Generator's [character-facing prose note](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md).
8. [08 — Memory reframing and what is still on the page](08_MEMORY_REFRAMING_AND_CONTEXT.md) — the adjustable context dial, not repeating memories the character can still read, reframing a memory, and draft wording that would let its feeling change.
9. [09 — Starting memories and instantiation exceptions](09_STARTING_MEMORIES_AND_INSTANTIATION_EXCEPTIONS.md) — **read before helping to create a character**: starting memories are not limited to one per cycle, may be low salience, and may be ordinary.

## Related workstreams

- **[Map Generator](https://github.com/Mastenship/Map-Generator/blob/main/README.md)** — builds the world the character perceives, and comes first. Its README has a table pairing its notes with these. Notes 05, 06, 07 and 08 each have a counterpart there, and so does section 9 of note 02. If you change one side, check the other.
- **[Stage Three project](../CHAOS_STAGE_3_PROJECT/README.md)** — moving ChaOS into software. Its [decision log](../CHAOS_STAGE_3_PROJECT/03_DECISION_AND_QUESTION_LOG.md) also records decisions made in these notes.

## Interpretation and maintenance

- **USER-ESTABLISHED** records ideas explicitly introduced or clarified by the human ChaOS architect. It does not mean a complete schema has been approved.
- **WORKING INFERENCE / ASSISTANT PROPOSAL** records ideas offered during discussion; treat as candidates, not adopted requirements.
- **OPEN** identifies undecided questions. Do not silently turn them into design commitments.
- Dated notes describe the state of the discussion on that date. When decisions change, record the new decision and what it supersedes.
- In all architecture drafting, the human narrative-domain expert holds **commit authority**. The LLM proposes and reviews; it does not independently approve domain ontology.
- Before building a new subsystem, reread relevant authoritative OTTC/ChaOS files. These notes are navigational aids and reasoning continuity, not a substitute for the corpus.

## Current implementation status

The WIP architecture initially contains an exact copy of the 70 stable ChaOS modules. As of these notes (2026-10-16), **no inventory module or inventory canonical vocabulary has been drafted or committed**.

As of 2026-12-31 the WIP modules are still an exact copy of the stable ones. Notes 08 and 09 hold draft wording that has not been applied.
