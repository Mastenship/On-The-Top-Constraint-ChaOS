# Turn Input and the Shadow Memory Scan

**Recorded:** 2026-12-31  
**Status:** The directions marked USER-ESTABLISHED come from the architect. The mechanisms are proposals; nothing is implemented, and stable ChaOS remains untouched.  
**Companion:** [Map Generator: Character-facing prose and the turn sequence](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md). This file covers the character's side. The companion covers what the parser side produces.  
**Builds on:** [Stage Three 05 — Cognitive input and Shadow retrieval](../CHAOS_STAGE_3_PROJECT/05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md).

## 1. The environment reaches the character as prose

**USER-ESTABLISHED (2026-12-31):** The LLM playing the character is not to be exposed to JSON or similar code as its picture of the environment. What comes out of the parser must be as semantically stable and rich as the Dungeon Master's own input. Converting to prose is the last thing the parser side does.

**Pitfall to avoid:** An earlier version of [06](06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md) proposed labels such as `OBJ_07` in the character's view. That is corrected there. Future collaborators should not bring it back for software convenience.

**WORKING INFERENCE — scope:** This governs what the character is told about the *world*. ChaOS's own law surface, with its canonical tokens and IDs such as `MEM_XX`, is a separate matter and is not changed by this note.

## 2. Order of a turn

**USER-ESTABLISHED:** When the DM presses Enter, the input runs through the parser first, which marries it to the environmental details. This happens every turn. A call is then expected from the LLM for a heuristic scan of low-salience memories, based on the DM's input and the environmental cues, to see whether the Shadow COT should fire and what happens with it.

**ASSISTANT PROPOSAL — placement in the existing cascade ([005](../CHARACTER_OPERATING_SYSTEM/005_UPDATE_CASCADE_REGISTRY.txt)):**

1. The character receives one passage: the DM's words as written, with the perceivable environment around them.
2. Priority 01, Spatial, runs on it, followed by the temporal COTs at 02 and 03.
3. Before Priority 04, the LLM calls for the scan with cues from the passage, such as damp, old wood, and scraping metal.
4. The scan returns a few matches or none.
5. Priority 04, Shadow, applies its own firing rules. The rest of the cycle continues as normal.

The canonical order does not change. This also suggests an answer to the ordering question in Stage Three 05: a faded-memory match is itself an anchor cue in [029](../CHARACTER_OPERATING_SYSTEM/029_COT_SHADOW_COT.txt), so the scan has to happen before Shadow decides whether to fire.

## 3. What the scan may do

**ASSISTANT PROPOSAL:**

- **It belongs to ChaOS, not to the parser.** The parser knows the world. Memories are character state.
- **It reads and never writes.** Being found by the scan does not change a memory's salience.
- **It looks only at this character's low-salience memories.** The cutoff is still open.
- **It cannot be skipped.** The program running the turn should notice if no call was made. Otherwise Shadow could go quiet without anyone knowing.
- **An empty result is normal.** Most turns should probably find nothing.

A match does not make Shadow fire. Under 029's firing discipline a single ambient cue is not enough. It must combine with a faded memory match, a recurring entity, a suppressed drive, or earlier association.

## 4. Return the impression, not the event

**ASSISTANT PROPOSAL:** An LLM cannot un-read what it is given. If the scan returns the whole memory, the character effectively remembers it, and nothing about it is subconscious any longer.

So return only the impression, in plain words, drawn from `SENSORY_IMPRINT` and `EMOTIONAL_VALENCE` in [018](../CHARACTER_OPERATING_SYSTEM/018_SCHEME_MEMORY.txt). Hold back `CORE_EVENT_SUMMARY`.

> **Returned:** Wet wood. Metal scraping. Dread.
>
> **Held back:** the cellar where the character's brother died.

The character feels uneasy without knowing why. That fits the `GUT_FEELING` effect in 029: "vague unease or pull without identified source." The record's ID stays in the log, so the DM can later see where the feeling came from.

This is a candidate answer to the isolation question in Stage Three 05.

## 5. Open questions

1. What salience band is the cutoff, and is it fixed law or adjustable?
2. Who chooses the cues: the LLM, the software, or both?
3. When does a faint impression become real recall? Repetition, a stronger cue, or a DM decision are candidates.
4. How many matches should come back at most?
5. How should the DM's screen show what Shadow found? The architect wants the DM to be able to see it (D27).

How much stays in context, and how ordinary recall relates to this scan, are covered in [Stage Three 06](../CHAOS_STAGE_3_PROJECT/06_CONTEXT_AND_MEMORY_RETRIEVAL.md).

## 6. Not decided

No tool, field, cutoff, or module change is adopted here. The map-first sequence (Stage Three [D16](../CHAOS_STAGE_3_PROJECT/03_DECISION_AND_QUESTION_LOG.md)) still holds.
