# Memory Reframing and What Is Still on the Page

**Recorded:** 2026-12-31  
**Status:** Design discussion for the future of ChaOS. No stable or WIP module has been changed. Section 5 holds draft wording that is ready to apply if the architect approves it.  
**Builds on:** [Stage Three 06 — Context, fresh instancing and memory retrieval](../CHAOS_STAGE_3_PROJECT/06_CONTEXT_AND_MEMORY_RETRIEVAL.md) and [07 — Turn input and the Shadow memory scan](07_TURN_INPUT_AND_SHADOW_SCAN.md).  
**Map Generator side:** the dial and the end-of-scene control belong on the DM's screen. See [World editor, section 7](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md#7-dm-screen-controls-that-chaos-will-need).

"On the page" here means still readable in the context sent to the LLM.

## 1. Direction

**USER-ESTABLISHED (2026-12-31):**

- How much earlier context stays in front of the LLM should be adjustable. A quick trip to a shop needs little. A deep philosophical discussion, or an extremely important scene, needs much more.
- The system needs a way to tell where a memory falls relative to the context, so that a memory is not brought back while its source is still on the page.
- Recontextualizing a memory has to work alongside that check. Example: a remark offends the character and becomes a memory, and later conversation calls for it to be seen differently.
- The memory system needs to be able to reflect changes in a memory's emotional valence.

Everything below is an **ASSISTANT PROPOSAL** unless it cites a source.

## 2. The context dial

- **Settings on the DM's screen,** such as Light, Normal and Deep. Software may suggest one. The DM decides.
- **The character's LLM does not set it.** Otherwise it would choose its own conditions, and Semantic Abacus readings would be harder to trust.
- **Tie it to the scene.** In a deep scene, keep everything since the scene began. When the scene ends, it leaves the context and memory carries it.
- **Turning it up does not reach back into earlier scenes by itself.** That could put a faded event back in plain view and undo the forgetting. The DM may bring back an earlier scene on purpose.
- **Record the setting every turn,** as Stage Three 06 asks.

This needs someone to say when a scene ends. Several ChaOS effects already end on a "scene transition" that the modules never define ([06](06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md)). One DM control could serve both.

## 3. The on-the-page check

Each memory carries the turns it rests on. Before bringing one back, the software asks whether those turns are still on the page.

| Situation, with turns 40 to 60 on the page | Result |
| --- | --- |
| Memory from turn 52 | Skip. The character can still read it |
| Memory from turn 12 | May come back |
| Memory from turn 12, already brought back at turn 55 | Skip. It is on the page again |
| Memory resting on turns 38 and 55 | May come back. Only part of the story is on the page |

Seeing the same event twice could make it seem weightier than it is, or as if it happened twice.

`TIMESTAMP` in [018](../CHARACTER_OPERATING_SYSTEM/018_SCHEME_MEMORY.txt) is free text, so it cannot support this check. The program can keep exact turn numbers beside the memory without changing ChaOS.

**The check covers reminding, not updating.** ChaOS reframes a memory on retrieval with new context ([037](../CHARACTER_OPERATING_SYSTEM/037_COT_MEMORY_FORMATION_CRITERIA.txt), [050](../CHARACTER_OPERATING_SYSTEM/050_DYNAMICS_MEMORY.txt)). If a skipped memory could never be reached, it could never be reframed. So:

- **Reminding** the character: skip when the whole story is on the page.
- **Updating** a memory: always open, whether or not it is on the page.

## 4. Worked example: the remark

1. **Turn 45.** Bram says something that wounds the character. A memory forms: *Bram mocked me.*
2. **Turn 55.** She learns that he was quoting his dead father.
3. The memory is not brought back, because turn 45 is on the page. It is still open to an update.
4. She may reframe it: *Bram said something that hurt me. I later learned he was quoting his father.*
5. The memory now rests on turns 45 and 55. If either leaves the page, the whole memory may come back. Otherwise she could see the insult without the explanation, or the explanation without the insult.

**A new meaning, not a new past.** The words were still said and the hurt was real. This follows the existing bound in 050: "Must not rewrite core event into contradictory past."

**She may not believe him.** Whether to reframe is a character judgment. The explanation is an opportunity, not a command.

**Nothing else is repaired by it.** Trust, mood, beliefs and predictions that the remark affected follow their own rules.

## 5. The feeling attached to a memory

**The gap:** `RETROACTIVE_EDIT_LIMITS` in 018 and `RECONSOLIDATION_RULES` in 050 allow later changes to salience, summary, sensory imprint, inner monologue and linkage. `EMOTIONAL_VALENCE` is on neither list. Today the story can change while the feeling is locked for good.

**Where it would change:** A search of the 70 modules found only 018 and 050 listing these fields. 037 refers to "lawful mutable memory subfields" and would follow. Any change belongs in `CHARACTER_OPERATING_SYSTEM_WIP` first, not in the stable modules.

**Draft for 018, under `RETROACTIVE_EDIT_LIMITS`:**

```text
- [STATE_MEMORY][MEM_XX][MEMORY_METADATA][EMOTIONAL_VALENCE]
```

**Draft for 050, added to the subfield list in `ON_RETRIEVAL_WITH_NEW_CONTEXT`:**

```text
  - EMOTIONAL_VALENCE
```

**Draft for 050, added to `RECONSOLIDATION_BOUNDS`:**

```text
- EMOTIONAL_VALENCE may change only when new understanding of the remembered event supports it. It may soften, deepen, or become mixed.
- EMOTIONAL_VALENCE must not simply flip or vanish. The original feeling remains part of what happened.
- A reframed event does not require a changed feeling.
```

The last line lets her understand Bram and still be hurt.

**Free text or a ladder?** `EMOTIONAL_VALENCE` is free text, such as "hurt and humiliated." Keeping it that way is the small change drafted above. A fixed ladder would be easier to check and to measure, but feelings are often mixed, and "hurt, but touched" has no place on one. Free text is suggested first.

**For the Semantic Abacus:** keep the earlier wording in the log whenever a memory is reframed. The current memory shows what the character feels now. Only the log can show that it changed, when, and why.

## 6. Open questions

1. Is the draft wording in section 5 right for the character domain?
2. Can one memory be reframed again and again? Should there be a limit, or a need for fresh cause each time?
3. When the character refuses an explanation, is that worth remembering in its own right?
4. Can a memory be reframed for the worse, as when a kindness turns out to have been a trick? The draft allows it.
5. If reframing removes the reason for lost trust, is that a repair act, or was the trust lost on a false belief? The current rules cover repair, not discovering a mistake.
6. If a faint memory is reframed, does it become more salient?
7. What should each dial setting mean in practice?

## 7. Not decided

No module, field, or setting is changed by this note. The map-first sequence (Stage Three [D16](../CHAOS_STAGE_3_PROJECT/03_DECISION_AND_QUESTION_LOG.md)) still holds.
