# Place Memory: What the Character Knows About Where It Has Been

**Recorded:** 2026-12-31  
**Status:** Design discussion; **not** an approved schema, module, or implementation. Stable ChaOS remains untouched.  
**Companion:** [Map Generator: Last-seen place record](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/LAST_SEEN_PLACE_RECORD.md). This file covers the character's side. The companion covers how the parser builds, stores, and delivers the record.

## 1. Direction

**USER-ESTABLISHED (2026-12-31):** Memory of locations is worth pursuing. Record it in the ChaOS WIP notes and connect it to the Map Generator, so that the two sets of notes point to each other.

Everything below is an **ASSISTANT PROPOSAL** or **WORKING INFERENCE** unless it cites an existing source.

## 2. The gap

A character walks through three rooms and needs to leave. Nothing in the current design reliably tells it where the exit was.

- [026](../CHARACTER_OPERATING_SYSTEM/026_COT_SPATIAL_EMBODIMENT_PROCESSING.txt) receives `MAP_DATA` as external input. The planned parser slice covers what the character can perceive now, not rooms it has left.
- The scratchpad is wiped after Priority 18 ([005](../CHARACTER_OPERATING_SYSTEM/005_UPDATE_CASCADE_REGISTRY.txt)).
- `DYNAMICS_MEMORY.NON_ADMISSION_CASES` ([050](../CHARACTER_OPERATING_SYSTEM/050_DYNAMICS_MEMORY.txt)) excludes "Routine scene texture" and "Ordinary travel or waiting without consequence." This is sound for episodic memory. It also means an ordinary floor plan never becomes a `MEM_XX`.
- `SCHEME_MEMORY.SYSTEM_LINKAGE` ([018](../CHARACTER_OPERATING_SYSTEM/018_SCHEME_MEMORY.txt)) links to an entity, skill, alteration, or prediction. It has no link to a place or object.

In Stage One, earlier turns still in the model's context may hide this gap. That is incidental recall, not governed state, and it disappears when context is trimmed or assembled fresh each cycle, as Stage Three intends.

A human player remembers the way out or glances at a sketch. The Map Generator's accepted [player parity requirement](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/World_Generator_Rebuild_Design_Notebook.md#player-parity-across-human-and-llm-players--confirmed-principle) asks for the same rules whether a person or an LLM plays the character.

## 3. Four things to keep separate

| Question | Where it lives | Can it be wrong? |
| --- | --- | --- |
| What is true? | The current world map, under DM authority | No, by definition |
| What can the character sense now? | The parser's slice and any DM-supplied perception | It is bounded by the senses |
| What did the character last see there? | **Proposed:** a last-seen place record | Yes, it goes stale |
| What did it mean to the character? | `MEM_XX`, beliefs, predictions | Yes, it is interpretation |

The third row is the missing piece. The floor plan of an inn is not an episode. The night the character was betrayed in that inn is.

## 4. Candidate arrangement

**ASSISTANT PROPOSAL:** Keep a last-seen place record for each character **outside** ChaOS, maintained by the map runtime. Supply the relevant part each cycle, clearly marked as remembered rather than perceived.

- It holds only what was actually delivered to that character.
- It keeps the last-seen condition. It is never quietly refreshed from the true map.
- It adds no `MEM_XX` and leaves the memory admission gate alone.
- A place still earns an ordinary `MEM_XX` when something significant happens there.

### Alternatives to weigh

| Option | For | Against |
| --- | --- | --- |
| **A. External record** (proposed) | No change to canonical modules; no per-cycle memory cap spent on floor plans; works for human players too | Part of what the character knows sits outside the single writer |
| **B. New ChaOS state domain for places** | Fully governed; can fade, distort, or carry feeling | New root, ID prefix, SCHEME, DYNAMICS, and Stage One context cost |
| **C. Place link on `MEM_XX`** | Small change; ties meaning to location | Does not solve ordinary layout on its own |

A and C could work together: A for layout, C for significance.

**The real objection to A:** [`STATE_GOVERNANCE_AND_COMMIT`](../CHARACTER_OPERATING_SYSTEM/006_STATE_GOVERNANCE_AND_COMMIT.txt) is the only persistent writer of character state. Option A is defensible only while the record stays a plain log of delivered observations, like a player's sketch. Once it fades, distorts, or carries emotion, it has become character cognition and belongs under ChaOS governance.

## 5. Being wrong about a place

This is where the idea earns its keep for a Hypothesis Machine.

The architect's existing example (Stage Three [D14](../CHAOS_STAGE_3_PROJECT/03_DECISION_AND_QUESTION_LOG.md)) contrasts an inn, where staff return a moved chair, with a deserted farmhouse, where it stays put. The character moved the chair and left. On return:

- **At the farmhouse,** the chair is where the character left it. Expectation holds.
- **At the inn,** the chair has moved. The character may think nothing of it, or may wonder who has been in the room.
- **At the farmhouse with the chair moved,** the same mismatch is far more unsettling.

The record supplies the expectation and the parser supplies the present. ChaOS supplies the meaning, through existing beliefs, predictions, and stress.

**WORKING INFERENCE on epistemic tags:** "The door was open when I left" reports a past observation. "The door is open" is `INFERENCE` until it is perceived again. The record is not an `EVIDENCE_REF` form in [003](../CHARACTER_OPERATING_SYSTEM/003_CANONICAL_TOKEN_DICTIONARY.txt), so it should not by itself support `COMMITTED_FACT`.

A place missing from the record means "not seen." It does not mean "nothing there."

## 6. Connections inside ChaOS

| Module | Possible connection |
| --- | --- |
| [026 Spatial](../CHARACTER_OPERATING_SYSTEM/026_COT_SPATIAL_EMBODIMENT_PROCESSING.txt) | Known escape routes and cover outside the current view |
| [029 Shadow](../CHARACTER_OPERATING_SYSTEM/029_COT_SHADOW_COT.txt) | Its anchor "Entity, place, or object recurs" needs some way to know a place has recurred |
| [018](../CHARACTER_OPERATING_SYSTEM/018_SCHEME_MEMORY.txt) / [050](../CHARACTER_OPERATING_SYSTEM/050_DYNAMICS_MEMORY.txt) Memory | Significant episodes tied to where they happened |
| [015](../CHARACTER_OPERATING_SYSTEM/015_SCHEME_DPF.txt) / [048](../CHARACTER_OPERATING_SYSTEM/048_DYNAMICS_DPF.txt) DPF | Expectations about a place, confirmed or upset on return |
| [02 Inventory discovery](02_INVENTORY_DISCOVERY.md) | A carried map or journal as a source of place knowledge |

Keep this distinct from the [governed Shadow retrieval](../CHAOS_STAGE_3_PROJECT/05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md) direction. That searches faint episodic memories for associations. This supplies plain, conscious knowledge of layout.

## 7. Open questions

1. Is option A, B, C, or a combination right for the character domain?
2. Should place knowledge fade or distort? If so, that part probably belongs in ChaOS. Would it be fair, when a human player can keep a sketch?
3. Does the character always notice that something changed, or does noticing need a DM check?
4. How does the character refer to a place or object? 026 keeps spatial references in `JUSTIFICATION` until a canonical spatial ID namespace exists. A place link on `MEM_XX` would need one. See [06](06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md).
5. How are places the character was only *told* about kept apart from places it has seen?
6. How much of the record should reach the character each cycle?

## 8. Not decided

No field name, ID prefix, storage format, or module change is adopted here. The map-first sequence (Stage Three [D16](../CHAOS_STAGE_3_PROJECT/03_DECISION_AND_QUESTION_LOG.md)) still holds, so the companion note's small test can be tried before any ChaOS change.
