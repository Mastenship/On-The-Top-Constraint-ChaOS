# Spatial References and Ending Spatial Effects

**Recorded:** 2026-12-31  
**Status:** Design discussion; **not** an approved schema, module, or implementation. Stable ChaOS remains untouched.  
**Companion:** [Map Generator: Spatial references and condition reports](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/SPATIAL_REFERENCES_AND_CONDITION_REPORTS.md). This file covers the character's side. The companion covers what the parser would supply.  
**Related:** [05 — Place memory](05_PLACE_MEMORY.md).

**USER-ESTABLISHED (2026-12-31):** Both problems below are important and belong in the notes. The proposed answers are **ASSISTANT PROPOSALS** unless they cite an existing source.

## 1. The character cannot point at a thing

### The gap

The character decides to hide behind an overturned gurney. ChaOS can say so in prose, but no field can name the gurney.

- [026](../CHARACTER_OPERATING_SYSTEM/026_COT_SPATIAL_EMBODIMENT_PROCESSING.txt) allows `TARGET_ID: ENT_XX | NONE` on its impulses. Spatial features stay in `JUSTIFICATION` "unless a canonical spatial ID namespace is later introduced."
- `SELECTED_ACTION.TARGET_ID` in [039](../CHARACTER_OPERATING_SYSTEM/039_COT_DECISION_SYNTHESIS.txt) must be a canonical ID or `NONE`. No ID prefix in [003](../CHARACTER_OPERATING_SYSTEM/003_CANONICAL_TOKEN_DICTIONARY.txt) covers a place or object.
- [040](../CHARACTER_OPERATING_SYSTEM/040_COT_COMMUNICATION_PROCESSING.txt) checks that the output's target matches the selected action's target. For a spatial action both are `NONE`, so the check proves nothing.
- `SCHEME_MEMORY.SYSTEM_LINKAGE` in [018](../CHARACTER_OPERATING_SYSTEM/018_SCHEME_MEMORY.txt) cannot tie a memory to a place or object.

A DM reading the prose copes easily. Software that must work out *which* gurney does not.

### Candidate: steady, neutral wording supplied by the parser

**Corrected 2026-12-31:** The character is never shown a label such as `OBJ_07`. The architect's direction is that the environment reaches the character as prose. See [07](07_TURN_INPUT_AND_SHADOW_SCAN.md).

Each thing the character perceives is described in plain words that stay the same from turn to turn, such as "the overturned steel gurney." The character uses those words when it acts, and software privately matches them to the map object.

| Option | What it takes | Limit |
| --- | --- | --- |
| **A. Steady wording only** | Nothing changes; the wording sits in `JUSTIFICATION` and the action description | Software must match words to objects; memories still cannot link |
| **B. Canonical spatial ID prefix** | At least: the ID list in 003, the target rule in 026, memory linkage in 018, and matching verification | A constitutional change for the architect to decide. The ID would stay in ChaOS's own records and never appear in the environment passage |

A can be tried at once. B is the lasting answer if A proves useful.

### Rules worth keeping under either option

- **The wording must not leak.** The character sees "a weathered desk," not "the magistrate's secret desk." The same goes for people: a disguised acquaintance should not arrive under their real name.
- **Recognizing something is the character's act.** Being shown a chair is perception. Deciding it is *the same* chair as last week is inference, and it can be wrong.
- **Naming a target is not success.** The character attempts; the DM resolves.
- **An object may move into Inventory.** If the character picks it up, the map reference and any future item ID ([02](02_INVENTORY_DISCOVERY.md)) should describe one object, not two.

## 2. Spatial effects do not know when to end

### The gap

026 creates temporary effects whose ending is written in plain words:

| Effect | Ends when |
| --- | --- |
| `HYPERVIGILANCE` | "threat proximity no longer present" |
| `COGNITIVE_OVERLOAD` | "confinement cue resolved" |
| `ALLY_PROXIMITY_COMFORT` | "ally proximity ends or scene transition" |
| `RELAXATION_OPENNESS` | "scene transition or cue removal" |

[028](../CHARACTER_OPERATING_SYSTEM/028_COT_TEMPORAL_DECAY_RESOLUTION.txt) proposes removal when an expiry condition is explicit or "deterministically inferable." Without a map, that rests on the model noticing. With one, distance, sight lines, and exits can be computed.

### The trap: what is true versus what the character perceives

If the check uses the true map, the character's fear lifts the moment an unseen enemy walks away. The character then knows something it could not know. The leak travels through its feelings, not through the description, so hiding the enemy from the slice does not prevent it.

**Proposed rule:** end a spatial effect on what the character perceives or has good reason to believe, never on hidden map facts.

| What happens | Does the fear lift? |
| --- | --- |
| The character watches the threat leave | It can |
| The threat slips away unseen | No. The character does not know |
| The threat hides nearby and the character believes it left | It can, wrongly |
| The character reaches somewhere it judges safe | It can |
| The threat is merely out of sight | Not on that alone |

The third row matters. A character who calms down at the wrong moment is behaving correctly.

### Division of labor

1. The parser reports facts available to the character: distance, whether something is in view, known exits, clear space.
2. ChaOS judges what they mean. *Threat*, *ally*, and *confined* are not map facts.
3. 028 proposes the removal, and the single writer commits it under existing law.

No new commit path is needed.

### Two smaller problems this exposes

- **Which threat?** The hypervigilance record targets `DOMAIN_GLOBAL:PERCEPTION`, and [024](../CHARACTER_OPERATING_SYSTEM/024_SCHEME_TEMPORARY_MODIFIERS.txt) leaves `TARGET_ID` empty for such effects. The record does not say who caused it. With two threats present, the departure of one could wrongly end the effect. The steady wording from section 1 in the `EXPIRY_CONDITION` or `JUSTIFICATION` text might be enough.
- **What is a scene?** Several effects end on a "scene transition," but a text search of the 70 modules found no definition of one. Leaving a room is a map fact; ending a scene is a narrative judgment. The DM declaring it is the simplest candidate.

## 3. Open questions

1. Try option A first, or go straight to a canonical spatial prefix?
2. If a prefix is adopted, is it one namespace, or separate ones for places and objects?
3. Should an object's wording stay the same across visits? If it does, does that reveal sameness the character has not recognized?
4. How does the character refer to a stranger who has no `ENT_XX` yet?
5. After a threat goes out of sight, what lets the fear ease: time, distance, a safe place, or a DM cue?
6. Who declares a scene transition? A control on the DM's screen is proposed in [08](08_MEMORY_REFRAMING_AND_CONTEXT.md) and [World editor, section 7](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md#7-dm-screen-controls-that-chaos-will-need).

## 4. Not decided

No prefix, field, expiry rule, or module change is adopted here. The map-first sequence (Stage Three [D16](../CHAOS_STAGE_3_PROJECT/03_DECISION_AND_QUESTION_LOG.md)) still holds.
