# Future Character Capabilities — Discussion Backlog

**Recorded:** 2026-10-16  
**Status:** Topics identified during design discussion; not specifications or implementation commitments.

The WIP directory provides a safe place to extend ChaOS, but **character-domain meaning and cross-module authority boundaries must come before file drafting**.

Research lineages and candidate distinctions for each item below: [04 — Research anchors](04_RESEARCH_ANCHORS.md).

## Inventory / item continuity — ACTIVE DISCOVERY

See [02_INVENTORY_DISCOVERY.md](02_INVENTORY_DISCOVERY.md). Proposed item records are sparse, line-oriented, governed by a broad schema and canonical token dictionary, and extendible as new DM-established facts enter the character's experience. Items can affect action affordances, skill performance, cascades, and personal meaning. No canonical schema adopted yet.

## Equipment and tools

Ordinary weapons, tools, protective gear, and special devices may enable attempts or improve/constrain performance without conferring permanent mastery. Distinguish item properties, access/activation, current performance, personal skill, subjective beliefs, and DM resolution. May be a facet of inventory rather than a separate persistent subsystem; undecided.

## Money and economic resources

Purchases, trade, price/value interpretations, spending, scarcity, opportunity costs, and resource decisions. The character chooses whether and how to spend; the DM establishes external transactions and outcomes. Still open whether fungible currency belongs as item records, a special inventory resource category, or an adjacent economic surface. Avoid false precision in Stage 1 calculations.

## Item attachment and sentimental meaning

Mother's Locket, a love letter, heirlooms, gifts, important possessions. Material presence vs durable memory/identity/relationships must remain distinct; emotional meaning may persist after loss or transfer. Open whether attachment is a conditional line within the item record or a separately governed link.

## Embodied self-concept

Separate objective or DM-established physiological capabilities/conditions (`SCHEME_BODY`) from the character's perceived bodily competence, self-image, confidence, or mistaken beliefs about bodily capacity. Must not grant objective physical capabilities from self-perception alone.

## Appearance, clothing, and personal style

Objects and clothing connect Inventory to character self-presentation and personal choice. Choice of what to wear belongs to the character; DM establishes material availability and external consequences. Appearance affects identity, social interpretation, possibly performance, but is not reducible to equipment bonuses.

## Delayed processing / “Memories of Obligations of the Future” — DEFERRED BY CHOICE

The human architect explicitly chose **not** to design this first. Later exploration may address persistent promises, pending requests, intentions, uncompleted concerns, avoidance, deferral, and eventual completion or abandonment.

Potential distinction from existing modules:
- `MEM_XX`: past episodic experience
- `GOAL_XX`: desired outcome or motivation
- `PRD_XX`: future expectation/prediction
- `DEFERRED_NARRATIVE_CUES`: governance-related postponed update processing

A potential `OBL_XX` is **only an assistant-side candidate**, not an approved record type. Prospective memory must allow the character to voluntarily postpone, ignore, reject, or abandon commitments; do not turn character cognition into a productivity application. Bounded active attention should not silently erase significant unresolved history. Integration decisions remain open.

**2026-12-09 — USER-ESTABLISHED broadening:** The architect generalized this item from obligations to deferral as a whole, under the name "Asynchronous Processing." Cognition still runs in distinct cycles. Within them, characters defer things for many reasons (interruption, mental pressure, apathy, and others); the deferrals are stored, and may later resurface as relevant, be forgotten, or lose or gain importance as the character's viewpoint changes or new information arrives. The ability to defer is part of being a hypothesis machine. Obligations become one case of this capacity. The design order is unchanged unless the architect says otherwise. See [04 — Research anchors](04_RESEARCH_ANCHORS.md), section 8.

**2026-12-09 (evening) — USER-ESTABLISHED:** Deferred processing is a domain function of the character, not an OTTC invariant. A resurfaced deferral is re-evaluated against the character's present STATE, not the state in which it was deferred. Deferrals carry a "WHY?" reason code, and any sufficiently powerful hypothesis machine would own its deferral reason codes. Directions and assistant proposals: [04 — Research anchors](04_RESEARCH_ANCHORS.md), section 8.

## Place memory — RECORDED DIRECTION (2026-12-31)

See [05_PLACE_MEMORY.md](05_PLACE_MEMORY.md). The architect wants memory of locations recorded and connected to the Map Generator. The character currently has no reliable record of ordinary layout once it leaves a room. The candidate is a last-seen place record, kept by the map runtime and allowed to go stale, with significant events remaining ordinary `MEM_XX` memories. Whether any of it belongs inside ChaOS is open. Parser side: [Map Generator companion note](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/LAST_SEEN_PLACE_RECORD.md).

## Spatial references and ending spatial effects — RECORDED DIRECTION (2026-12-31)

See [06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md](06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md). Two problems the architect identified as important. The character has no canonical way to name a place or object it acts on. Effects such as hypervigilance end on spatial conditions that a map could check, but checking the true map instead of the character's perception would leak hidden facts. Parser side: [Map Generator companion note](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md).

## Memory reframing and emotional valence — RECORDED DIRECTION (2026-12-31)

See [08_MEMORY_REFRAMING_AND_CONTEXT.md](08_MEMORY_REFRAMING_AND_CONTEXT.md). The architect wants the memory system to reflect changes in a memory's emotional valence. Current rules let a memory's story be reframed but lock its feeling. The change would touch modules 018 and 050 in the WIP architecture. Draft wording is in the note and has not been applied.

## Instantiation exceptions for starting memories — RECORDED DIRECTION (2026-12-31)

See [09_STARTING_MEMORIES_AND_INSTANTIATION_EXCEPTIONS.md](09_STARTING_MEMORIES_AND_INSTANTIATION_EXCEPTIONS.md). Characters are created with a set of high-salience and low-salience memories. The architect may want explicit exceptions so that the one-memory-per-cycle cap and salience minimum do not block them during setup. Starting memories count as already used up and are not fresh evidence for a shift. Draft wording for 041, 004, 018, 044 and 046 is in the note and has not been applied.

## Design order

Inventory is the present exploration topic. The remaining list is a **backlog, not a mandated sequence**. Dependencies will become clearer as the human architect evaluates concrete DM scenarios. No subsystem here has been canonically registered.
