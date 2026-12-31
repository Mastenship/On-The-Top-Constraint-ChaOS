# Starting Memories and Instantiation Exceptions

**Recorded:** 2026-12-31  
**Status:** Design note. No stable or WIP module has been changed. Section 4 holds draft wording for the architect to approve, change or reject.

## 1. Direction

**USER-ESTABLISHED (2026-12-31):**

- A character does not begin as a blank slate. The architect creates characters with a number of high-salience and low-salience memories already in place. These serve as the character's starting background life.
- The usual number was 10 to 12, using the architect's earlier pipeline. The right target for ChaOS may differ.
- The architect can bypass the memory rules by hand during setup today.
- ChaOS may need explicit exceptions for instantiation, so that an LLM helping to build a character does not object that only one memory may be created.
- **Starting memories are already used up.** Anything created at instantiation has already made the character exactly what she is at the start of play. It does not count as new evidence for changing her.

## 2. For any LLM helping to build a character now

Until the modules are updated, read this as the architect's standing intent:

- **The one-memory-per-cycle cap is for play, not for creating a character.** Do not refuse, ration or spread out starting memories because of it.
- **Low salience is not a defect in a starting memory.** Do not reject, raise or drop one for being faint.
- **Ordinary memories are welcome.** Do not turn one away as routine.
- **Starting memories are already used up.** Do not shift a belief or a way of speaking on the strength of starting memories alone.

This note does not itself amend the modules. If a rule still appears to block the architect's approved memories, say so once, plainly, and let the architect decide. The architect has said that bypassing it is acceptable.

## 3. What the rules say today

| Source | Rule | Effect on starting memories |
| --- | --- | --- |
| [041](../CHARACTER_OPERATING_SYSTEM/041_COT_CHARACTER_INSTANTIATION_PROCESS.txt), Layer 05 | "Key entities and formative events." | Allows starting memories, but gives no number, no mix and no mention of salience |
| [004](../CHARACTER_OPERATING_SYSTEM/004_STATE_GOVERNANCE_OVERLAY.txt), `MEMORY_LIMITS` | "Ordinary memory creation cap: 1 MEM_XX per cycle." | No exception is stated for instantiation. Read strictly, the second memory is blocked |
| [018](../CHARACTER_OPERATING_SYSTEM/018_SCHEME_MEMORY.txt), `INVARIANTS` | Salience must meet a creation threshold "defined by DYNAMICS_MEMORY" | [050](../CHARACTER_OPERATING_SYSTEM/050_DYNAMICS_MEMORY.txt) never names that threshold. A faint memory could be refused |
| 050, `NON_ADMISSION_CASES` | Excludes "Routine scene texture" and similar | Right for play. It could turn away an ordinary childhood day |
| [037](../CHARACTER_OPERATING_SYSTEM/037_COT_MEMORY_FORMATION_CRITERIA.txt) and [042](../CHARACTER_OPERATING_SYSTEM/042_COT_UPDATE_VERIFICATION.txt) | Respect and verify the memory cap | Would repeat the same objection |
| [044](../CHARACTER_OPERATING_SYSTEM/044_DYNAMICS_BELIEF_SYSTEMS.txt) and [046](../CHARACTER_OPERATING_SYSTEM/046_DYNAMICS_COMMUNICATION_DIALOGUE.txt), persistence clusters | Three or more memories pointing the same way can support a shift. 044 treats memories as used only when a committed shift has cited them | Starting memories have never been cited, so they would look unused. Three could support a shift as soon as play adds one matching cue |

## 4. Draft exception

**ASSISTANT PROPOSAL — not applied.** Any change belongs in `CHARACTER_OPERATING_SYSTEM_WIP` first.

**For 041, a new section:**

```text
=== SECTION: STARTING_MEMORIES ===

[[LLM_INSTRUCTION]]: A character begins with a lived past. Seed the full set of user-approved starting memories during instantiation.

INSTANTIATION_MEMORY_EXCEPTION:
- Applies only when INSTANTIATION_MODE = TRUE, SOURCE_COT = COT_CHARACTER_INSTANTIATION_PROCESS, and EVIDENCE_REF is the resolved USER_CONFIRMATION:<CONFIRMATION_ID>.
- The ordinary memory creation cap does not apply. The user sets the number of starting memories.
- Any SALIENCE band is lawful, including MINIMAL and LOW.
- DYNAMICS_MEMORY.MEMORY_ADMISSION_GATE and NON_ADMISSION_CASES do not apply. User approval is the admission.
- Each memory still requires its registry-record SET pair, a schema-valid record, and lawful SYSTEM_LINKAGE.
- Starting memories are a consumed basis for every field from the start of play. They formed the character's starting state and are not fresh evidence for changing it.
- The exception ends with instantiation. It does not apply to OUT_OF_CHARACTER_BASELINE_REVISION, which does not reseed memories.

=== SECTION_BREAK ===
```

**For 004, added under `MEMORY_LIMITS`:**

```text
- The ordinary cap does not apply to starting memories seeded under COT_CHARACTER_INSTANTIATION_PROCESS.STARTING_MEMORIES.
```

**For 018, added to the salience invariant:**

```text
- Starting memories seeded under COT_CHARACTER_INSTANTIATION_PROCESS.STARTING_MEMORIES may hold any SALIENCE band.
```

**For 044, added to `CONSUMED_BASIS_DEFINITION`:**

```text
- Starting memories seeded under COT_CHARACTER_INSTANTIATION_PROCESS.STARTING_MEMORIES are a consumed basis for every field from the start of play, without requiring a prior committed shift.
```

**For 046, added to its persistence rules:**

```text
- Starting memories count as already consumed per DYNAMICS_BELIEF_SYSTEMS.CONSUMED_BASIS_DEFINITION.
```

**For 042,** the memory-cap check should recognize the same exception. Its used-memory check already follows 044.

The exception is tied to setup mode, the setup process and the user's approval together, so it cannot be used to create extra memories during play.

## 5. Why the mix matters

**WORKING INFERENCE:**

- **Low-salience memories let Shadow work from the first scene.** The scan looks only at faint memories ([07](07_TURN_INPUT_AND_SHADOW_SCAN.md)). Without any at the start, the character has none until enough time has passed for something to fade.
- **High-salience memories give strong anchors** for beliefs, relationships and goals.
- **Setup is the only way to give a character an ordinary past.** During play, routine moments are deliberately not kept.
- **Used up does not mean gone.** Starting memories can still be recalled, reached by Shadow, or reframed ([08](08_MEMORY_REFRAMING_AND_CONTEXT.md)). They only stop counting as new evidence.
- **Concrete memories give the LLM something particular to work from,** so it has less reason to fall back on stock types.

Variety probably matters more than the exact number. Candidates include a person, a place, a smell, a cherished object, a source of pride, a source of shame, and a few plain days when nothing happened.

## 6. Open questions

1. What number of starting memories suits ChaOS, and what mix of high and low salience?
2. What should `SYSTEM_LINKAGE` point to for a plain, ordinary memory? At least one canonical path is still required.
3. What minimum salience, if any, should 050 name for memories formed during play?
4. **Resolved 2026-12-31 (USER-ESTABLISHED):** starting memories are already used up. **Still open:** 044 lets used memories join a new cluster as long as at least one memory is fresh. So two starting memories of betrayal plus one new betrayal could still shift a belief. Is that right, or must all three be new?
5. Do any other per-cycle limits get in the way when a whole character is seeded at once?

## 7. Not decided

The draft wording is waiting for the architect. Until it is approved and applied, section 2 records the intent.
