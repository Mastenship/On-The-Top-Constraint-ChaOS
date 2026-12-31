# Stage Three — Context, Fresh Instancing and Memory Retrieval

**Recorded:** 2026-12-31  
**Status:** Design discussion for a later add-on. Nothing is implemented or measured, and no canonical module changes.  
**Builds on:** [05 — Cognitive input and Shadow retrieval](05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md) and [WIP note 07 — Turn input and the Shadow memory scan](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md).  
**Map Generator side:** the dial and the Shadow display are listed among the DM-screen controls in [World editor, section 7](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md#7-dm-screen-controls-that-chaos-will-need).

## 1. Direction

**USER-ESTABLISHED (2026-12-31):**

- Memory scanning is a separate program from the map parser. It is an add-on for later, and the map work does not wait for it.
- As memory grows, ordinary memory retrieval will probably run on the same kind of system as the Shadow scan.
- The LLM should look at all the cues plus the context it already has, and base its retrieval on them through heuristic scans.
- There will be more than one tool call governed through ChaOS, and most of them will be memory scans.
- Retrieved memories help keep the LLM from losing track of what is buried in the middle of a long context.
- Fresh instancing, a new instance for each output, is worth considering. How much stays in context must be balanced against how much is retrieved.
- Context is itself something the Semantic Abacus should be able to read, including how different inputs from it affect behavior.
- The DM should be able to see which memory Shadow found, even though the character only feels it.

Everything below is an **ASSISTANT PROPOSAL** unless it cites a source.

## 2. One search, two doors

| | Ordinary recall | Shadow scan |
| --- | --- | --- |
| Which memories | Any the character may recall | Low salience only |
| What comes back | The event, in plain words | Only the impression |
| What the character experiences | Remembering | Unease or a pull, without knowing why |
| What the DM sees | Which memory was recalled | Which memory caused the feeling |

Both read without writing. If a recalled memory should change, that goes through the existing reconsolidation rules in [050](../CHARACTER_OPERATING_SYSTEM/050_DYNAMICS_MEMORY.txt) as an ordinary proposal.

[003](../CHARACTER_OPERATING_SYSTEM/003_CANONICAL_TOKEN_DICTIONARY.txt) already reserves a `TOOL_REQUEST` tag that stays inactive until external governance lifts it. It is a natural candidate for these calls.

An LLM cannot always know to look for what it has forgotten. So the software could also run one scan every turn by itself, in addition to any the LLM asks for.

## 3. A character cannot forget what is still on the page

A long, scrolling context undermines three things ChaOS is trying to do:

- **Fading memory.** A memory may drop to low salience in state while the full event is still readable 200 turns up.
- **The Shadow effect.** Returning only an impression achieves nothing if the event itself is still in view.
- **Current truth.** An old statement in the scroll can compete with the state committed since.

So what is left out of context matters as much as what is retrieved.

## 4. Fresh instancing is a dial

With most model APIs, the model keeps nothing between calls. The program sends the context again each time. So the practical question is not "fresh or continuous?" but **how many recent turns are sent again.**

| Setting | Gains | Risks |
| --- | --- | --- |
| **No recent turns** (fully fresh) | State and memory must carry the character; each input is small and exactly known | Loses the flow of a conversation; one missed memory hurts more |
| **A few recent turns** | Keeps the thread and tone of the scene | The number has to be chosen and tested |
| **Everything** | Nothing is dropped | Forgetting becomes impossible; the middle gets lost; cost grows |

A starting point to test is committed state, retrieved memories, a small number of recent turns, and the new passage, with the newest material last.

**Follow-up (2026-12-31):** The architect wants this dial to be adjustable by scene, and memories that are still in context left out of retrieval. [WIP note 08](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/08_MEMORY_REFRAMING_AND_CONTEXT.md) works through both, along with reframing a memory while its source is still in context.

## 5. What this means for the Semantic Abacus

[Bridging Document 06](<../BRIDGING_DOCUMENTS/06 The Semantic Abacus From Governed Meaning to Longitudinal Measurement.md>) already asks for this. Section 7 calls for retaining "the actual generative context supplied at each invocation," and says truncation and retrieval must be recorded too. Section 8 describes branching: restore a checkpoint and change one condition, which may be the supplied context.

A context assembled fresh each turn makes that practical. The input is a known list of parts, so an investigator can change one and compare:

- the same turn with and without one retrieved memory;
- the same turn with 0, 5 or 20 recent turns;
- the same state and passage on a different model.

The zero-turn setting is also the state-only handoff test proposed in [WIP note 04](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/04_RESEARCH_ANCHORS.md).

**To keep the readings fair:**

1. Save exactly what was sent each turn: which parts, in what order.
2. Record the context setting with every turn. If it changes partway through, mark the change. Otherwise a shift in the character could be mistaken for growth or drift.
3. Record scans that found nothing, and scans that were expected but never called.

This shows what the model was *given*. It does not show what the model attended to.

## 6. Open questions

1. How many recent turns should stay in full? Should it be a fixed number, or last until the scene ends?
2. Should older turns be summarized? A summary is another thing that can be wrong and would need its own record.
3. Which memories may ordinary recall reach, and can the character fail to remember?
4. How many memories may come back in one turn?
5. If a passage leaves the context without ever becoming a `MEM_XX`, is it simply forgotten? That seems lawful, but it puts more weight on the memory admission rules.
6. How should the DM screen show a Shadow match without interrupting play?

## 7. Not decided

No context size, retrieval method, or tool is adopted here. The map-first sequence ([D16](03_DECISION_AND_QUESTION_LOG.md)) still holds. The only thing the map parser owes this work is a passage with good cues in it.
