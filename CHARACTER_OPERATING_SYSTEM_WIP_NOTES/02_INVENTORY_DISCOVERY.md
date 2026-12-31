# Inventory — Ontology and Integration Discovery

**Recorded:** 2026-10-16  
**Status:** Active conceptual design discussion; **not** an approved canonical schema or implementation.  
**Target:** Future extension of `CHARACTER_OPERATING_SYSTEM_WIP`; stable ChaOS remains untouched.

## Core motivation

**USER-ESTABLISHED:** Inventory was deferred largely because of Stage 1 context cost and because items potentially interact with many character systems. New LLM ability and direct GitHub collaboration make WIP exploration more practical; they do **not** remove Stage 1 execution/context limits.

The discussion progressed from item persistence and attachment, to skill/capability affordances, to Alterations-style cascades, and finally to a **sparse, line-oriented state representation defined against a comprehensive schema**.

## 1. What an inventory item can do

**USER-ESTABLISHED:**
- Inventory can affect skill performance and success possibilities.
- An item can unlock a capability or make an action accessible even when the character did not previously possess the relevant personal skill.
- Some inventory items may be understood through the causal/cascade pattern already demonstrated in Alterations.
- Items need not instantiate every possible field.

**WORKING INFERENCE:**
- Distinguish **enabling** an attempt, **augmenting** performance, **substituting** for missing personal competence, and **constraining** action. These are design categories, **not** approved enumerations.
- Possessing an item does not automatically imply knowing how to use it. Having the opportunity to try does not establish successful execution.
- Skill mastery (durable `SKL_XX`) should not be rewritten solely because equipment helps a performance. Existing `DYNAMICS_SKILLS` admission and progression gates still apply.
- The character may decide to try using the item; DM/world authority determines external results.

## 2. Sparse, line-oriented item records

**USER-ESTABLISHED DESIGN DIRECTION:**
- Let `SCHEME_INVENTORY` (provisional name) define the **possible** item properties and how to represent them.
- Let the canonical dictionary define their **lawful names, addressing, and value forms**.
- Construct each item record **line by line**, containing only properties relevant for that specific item/type at that point in the character's experience.
- Avoid instantiating a giant full record for each item with `NOT_APPLICABLE`, `FALSE`, `NONE`, or explanatory applicability boilerplate for every unused field.
- A line might address the character's relationship to an object; another line might describe an available ability. An individual object need not include both.

**Crucial semantic rule from the discussion:** **An absent property line is not a claim that the object lacks that property.** It simply is not represented in this character-side state at present. There is no need to predeclare whether Mother's Locket is or is not magical.

**WORKING INFERENCE:** Treat present canonical property lines as independently governable so learning one property need not replace an entire item. Details of the legal operation for field insertion, removal, and partial modification of a multi-value line are **OPEN**; obey existing closed update operations rather than inventing a new verb.

### Nonbinding illustration

The following names, IDs, values, and property spelling are **illustrative only** and MUST NOT be treated as an approved schema:

```text
[ITM_01]
ITEM_NAME: Mother's Locket
AVAILABILITY: WORN
ITEM_RELATIONSHIP: SENTIMENTAL | [MEM_04]
```

After a DM-established encounter with a wizard revealing a minor enchantment, the same item might acquire an additional line:

```text
[ITM_01]
ITEM_NAME: Mother's Locket
AVAILABILITY: WORN
ITEM_RELATIONSHIP: SENTIMENTAL | [MEM_04]
KNOWN_ABILITY: MINOR_PROTECTIVE_ENCHANTMENT
```

This example shows **structural extension**, not settled field names or proof that the enchantment must be represented by this exact line.

## 3. Discovery, change, and epistemic boundaries

**USER-ESTABLISHED:** The DM may later reveal a property not represented earlier. A wizard can discover that the locket has a minor enchantment, allowing the item record to be extended. An earlier omission must not preclude that revelation.

**WORKING INFERENCE:**
- Distinguish **discovery of a pre-existing property** from **a new change to the object**. They may both add a line to the character's representation but have different causal histories.
- Distinguish a DM-established fact from a wizard's *claim* or the character's inference. The character may believe an item is enchanted without omniscient authority over the world's true properties.
- New item knowledge can affect beliefs, goals, expectations, confidence, memories, and choices, without necessarily changing what the object physically does.
- Preserve the same item identity when properties, access, location, use, and meaning change. The `ITM_XX` prefix is a **candidate**, not yet registered.

## 4. Material continuity and psychological meaning

**DISCUSSION EXAMPLES:** Mother's Locket, a love letter, an ordinary sword, a magical sword, lockpicks, a potion, money, and a family heirloom.

**WORKING INFERENCE:**
- Differentiate object identity, physical possession, practical access, location, and ownership or perceived ownership where narratively important.
- An object may retain memory, relationship, goal, or identity significance when no longer carried. A stolen locket might still matter; a disposable used-up torch might not.
- Item attachment is not automatically an ordinary `ENT_XX` relationship with a social agent. It can link to `MEM_XX`, `ENT_XX`, goals, and beliefs without collapsing those domains.
- Character-relevant item state need not be an exhaustive database of all objects in the DM's world.

**OPEN:** Which facts warrant durable representation, how to model item attachment separately from the item itself, and whether lost/stored/consumed but psychologically important objects stay under the Inventory root or use a linked record elsewhere.

## 5. Item effects: affordances vs alterations

**USER-ESTABLISHED:** Alterations provides a useful way of thinking about some item effects because alterations can produce cascades across a character.

**ALREADY PRESENT IN ChaOS:** `SCHEME_ALTERATIONS`, `DYNAMICS_ALTERATIONS`, and `COT_ALTERATION_CASCADE_EFFECTS` distinguish:
- An alteration's operational `STATUS` from awareness and psychological stance.
- Multiple concurrent functional and psychological cascade classes.
- Source-based dependencies, including suppression of effects whose underlying source proposal did not commit.
- Conditional modifier application and expiry; stopping a source does not automatically heal or reverse every lasting consequence.

**WORKING INFERENCE for Inventory:**
- Ordinary equipment may **provide an affordance** without being an alteration. A sword need not create `ALT_XX` just because it improves combat options.
- Certain items might trigger **induced effects**, including temporary enhancements, vulnerabilities, physiological change, or a true durable `ALT_XX`.
- Item presence, possession, access, equipping, activation, attunement, charge, and condition could be independently relevant **when the established item mechanism requires them**. This is a list of candidate conditions, not mandatory fields for every item.
- An item-caused modifier should be attributable to its source and expire when its particular source condition stops applying. An actual injury, learned skill, memory, or lasting transformation requires its own lawful persistence/recovery rule.
- Operational effect, subjective awareness, perceived property, and psychological reaction must not be treated as synonyms.
- Dependencies matter: effects conditional on equipping cannot commit on a hypothetical equip action that governance suppresses.

**OPEN:** When to route an effect through the existing Alterations machinery vs inventory-driven performance/action-affordance interpretation; whether new effect families, COT triggers, or a dedicated inventory processing COT are necessary.

## 6. Integration surface to inspect before drafting

| Existing responsibility | Likely inventory interaction (candidate, not implementation) |
| --- | --- |
| `STATE_SKILLS`, `DYNAMICS_SKILLS` | Personal mastery vs item-enabled access, practice and learning gates |
| `COT_PERFORMANCE_STATE_INTEGRATION` | Situational item support, constraints, effectiveness |
| `STATE_ALTERATIONS`, alteration COT | Item-originated conditional or durable changes and cascades |
| `STATE_TEMPORARY_MODIFIERS` | Active item effects, identity/collision, refresh, expiry |
| `STATE_BODY` | Weight/load, armor, physiological effects, injury |
| `STATE_MEMORY` | Sentimental history, learning item properties, loss |
| `STATE_RELATIONAL` | Gift-giver and family significance; don't turn the item into an entity by default |
| `STATE_BELIEF_SYSTEMS` | Mistaken, uncertain, or revised interpretations of objects |
| `STATE_GOALS_MOTIVATIONS`, DPF | Acquisition, protection, anticipated uses and outcomes |
| `COT_DECISION_SYNTHESIS`, communication | Feasible options, selected attempts, subjective framing |
| Governance / canonical dictionary / cascade registry / verifier | Canonical paths, legal line changes, linked proposals, evidence and integrity |

Review actual source modules before designing contracts; this table is navigational, not a replacement for source rules.

## 7. Open architecture questions

1. What is the **minimal universal item identity**? Which fields, if any, must always be present?
2. How should the sparse schema determine lawful item field combinations and types without per-item applicability boilerplate?
3. Which property lines represent **DM-established observation**, **character belief**, or **subjective value**, and how are these epistemically differentiated?
4. What precisely counts as an **item admission cue** and a **materially significant discovery**? Avoid treating every encountered pebble as a durable record.
5. How are repeated, fungible, divisible, consumed, or depleted items represented without making Stage 1 perform unreliable arithmetic?
6. Which downstream effects are **action affordances**, which are **temporary modifiers**, and which require a **durable alteration**?
7. How will source-linked cascade proposals, dependency suppression, equipment changes, and reversal be governed under existing closed operations?
8. How can per-line updates and multi-value effects remain independently addressable and verifiable?
9. What are the exact boundaries with money, equipment, wearable appearance, personal identity, attachment, and delayed obligations?
10. What active-context representation is supportable in Stage 1, and what will be externalized in Stages 2/3?

## 8. Working conclusion, not approval

**The strongest shared direction so far:** a comprehensive **canonical schema of possibilities**, combined with **sparse per-item line representation** that may grow as the DM brings information into play, and lawful interaction with existing character-domain subsystems.

**Not yet decided:** the canonical item record, exact field names, legal enums and operations, COT ownership, effect routing, or verifier additions.

**Implementation status:** no inventory edits have been made to the WIP modules. Do not interpret example paths in this file as new law.

## 9. External map parser and mechanical item definitions — new discussion (2026-10-16)

**Cross-references added 2026-12-31:** The parser's numbers, such as a light radius, stay behind the screen. The character receives [prose, never code](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md); see [07](07_TURN_INPUT_AND_SHADOW_SCAN.md). For how the map describes objects, see [Semantic objects](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/SEMANTIC_OBJECTS_AND_LIVE_DM_AUTHORING_BRAINSTORM.md). An object that moves from the map into Inventory should stay one object; see [06](06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md).

**USER-ESTABLISHED EXAMPLE:** The human architect is building a map generator and a parser that supplies the character with **slices** of a map. `COT_SPATIAL_EMBODIMENT_PROCESSING` already accepts `MAP_DATA` as external narrative/substrate input. When a character enters darkness carrying a torch, a parser might need the torch's **effective light radius of 20 feet** to determine which parts of a dark map area are illuminated or included in the character's view. The radius is a concrete parameter another system must consume, not simply descriptive prose for the LLM.

**Design consequence under discussion:** We should distinguish at least:
1. A **mechanical item definition/profile** establishing reproducible parser-facing properties for an item *kind* (e.g., a lit torch emits light with radius 20 feet).
2. An **individual item instance** in or linked from character inventory, with specific identity, availability, and relevant runtime conditions such as whether the torch is lit.
3. An **external world/map state and parser**, which knows position, geometry, line of sight, obstacles and environmental conditions, and computes the actual slice delivered to the character.

**WORKING INFERENCE / ASSISTANT PROPOSAL — not yet adopted:**
- The canonical dictionary defines legal field names, ID/addressing formats, unit/value forms, and interface vocabulary; it should not need one token per radius or one token per conceivable torch type.
- An item definition/profile can carry numeric, typed, machine-readable values such as `LIGHT_RADIUS_FT: 20` **for the deterministic parser**, even though ChaOS Stage 1's cognitive state mechanics deliberately favor qualitative reasoning. A real geometry engine can compute exact radius/occlusion; the LLM need not emulate that arithmetic.
- A compact `ITM_XX` record might refer to a definition (e.g., `ITEM_DEFINITION: STANDARD_TORCH`) plus current character-relevant instance state (e.g., `USE_STATE: LIT`), rather than duplicating a 20-foot definition in every torch record. Names are illustrative, not canonical.
- Alternatively, the sparse item record could store an exact typed `LIGHT_RADIUS_FT` line directly when needed; the location/ownership of profiles versus instance overrides is **OPEN**.
- **No free omniscience:** mechanical truth used by a DM-controlled parser is not necessarily all character-visible. The character consumes a filtered map slice. If an item's hidden properties are not known to the character, the external mechanical definition should not leak them into character-cognition input through `STATE_INVENTORY`.
- Light emission, map illumination, unobstructed viewing radius, and actual character perception are different. A nominal 20-foot light radius does not itself establish seeing through walls, smoke, obstructions, or other perception limits.
- **Authority and sequence:** the character may attempt to light a torch; a proposed action does not itself establish successful ignition. DM/world resolution plus lawful state update must precede treating the torch as lit in authoritative parser calculations. Where the DM directly establishes that a torch is already lit, that established condition can be used as source evidence under the appropriate input contract.
- Existing `MAP_DATA` is **external input**, not a canonical ChaOS root; avoid inventing such a root or giving a character COT direct access to hidden full-map truth.

### Illustrative interface sketch (not a canonical proposal)

```text
ITEM_DEFINITION: STANDARD_TORCH
LIGHT_RADIUS_FT: 20

[ITM_01]
ITEM_NAME: Torch
ITEM_DEFINITION: STANDARD_TORCH
USE_STATE: LIT
```

Here the **parser** must still establish the relevant light source position and apply obstruction and scene rules before emitting character-visible `MAP_DATA`. The exact record owner, interface schema, light semantics, and definition/instance split have **not** been approved.

**OPEN:** Which system authors and stores these reusable mechanical definitions? Are definitions part of a DM-controlled item catalog, part of an expanded ChaOS scheme, or an explicit negotiated interface between them? How are per-item overrides, multiple light sources, condition changes, unit/scale conversion, and synchronization handled?

**Key refinement:** A descriptive item name may suffice for freeform character improvisation, but **deterministic parser-facing properties must be explicit data**. The inventory ontology may therefore need a machine-consumable mechanical definition in addition to canonical field grammar and optional character-readable description.

## 10. Items as conditional sources of Alterations — sword and interchangeable-eye thought experiments (2026-10-16)

**DISCUSSION STATUS:** Exploratory, not a ratified ontology, module contract, or decision to extend the present architecture. The human architect emphasized: **we are kicking ideas around and preserving them, not committing to an implementation.**

### Important correction from the human architect

**NOT every inventory item creates an alteration.** Twenty gold coins, an ordinary sword, or other mundane possessions need not create `ALT_XX` entries. Earlier speculation that *any* item necessarily becomes an Alteration is **explicitly rejected**. The current hypothesis is narrower: **some DM-established items**, such as a magical sword or cybernetic device, **may act as sources of character alterations** when their particular abilities and conditions warrant it.

An item remains an independently manipulable object: it may be carried, picked up, put down, worn, installed, removed, stolen, damaged, traded, or exchanged. An alteration is the **change in the character's operating capabilities/constraints or bodily condition** produced by that item under applicable conditions. These are distinct aspects of reality; an item is not identical to its effect.

### Magical sword: source, applicability, effect

**USER-ESTABLISHED EXAMPLE:** A DM creates a sword that makes its wielder more skilled in swordplay.

**WORKING PROPOSAL:**
- Inventory tracks the **particular sword**, its availability, and any relevant use/equipment condition.
- A DM-defined magical property supplies the **potential source mechanism**; possession alone need not activate it.
- While the sword is lawfully wielded, its dependent swordplay enhancement *may* be represented by an `ALT_XX` with conditional operational `STATUS`, propagating through the existing Alterations/temporary-performance-modifier machinery.
- When the sword is put down or unavailable, **the physical object continues to exist**, but the conditional enhancement no longer applies if the mechanism requires wielding. Whether the alteration record becomes DORMANT, INACTIVE, or REMOVED must be decided against the actual mechanism and existing DYNAMICS; do **not** silently create a fresh alteration every time the sword is drawn.
- Enhanced performance **does not automatically increase durable `SKL_XX` mastery**. If an item actually teaches enduring skill and the DM supplies evidence of real learning, `DYNAMICS_SKILLS` admission/progression rules govern that separate consequence.
- Equipping, attempting activation, and actually achieving activation are distinct events. The character cannot establish world outcomes merely by deciding to use an item.

### Cybernetic eyes: removable objects versus character alterations

**USER-ESTABLISHED THOUGHT EXPERIMENT:** Someone might reasonably call a cybernetic eye an item. If a character can freely remove and re-socket eyes, they might carry several swappable eye units in inventory, each with different abilities.

**WORKING DISTINCTIONS:**
1. **Interchangeable eye unit:** Independently existing, transferable inventory object whether it is in a bag or socket.
2. **Body/socket interface:** A potentially lasting physiological/cybernetic change to the character, which may warrant a separate Alterations or Body representation, independent of any single eye unit.
3. **Installed eye's function:** A conditional character capability (e.g., thermal perception) sourced by the specific fitted eye when installed, compatible, and functional; potentially an alteration effect distinct from both the eye object and the underlying socket.
4. **Swap/remove:** Changes the item–character connection and potentially which effects operate, without erasing the eye unit or automatically reversing the socket or durable downstream consequences.

The **DM's world and character facts** determine whether a cybernetic socket is itself an alteration: artificial appearance alone is not the criterion; what differs from the character's established physiology/continuity matters. These are cases to test, not universal automatic admission rules.

### Two different psychological relationships

**USER-ESTABLISHED:** How the character feels about the *item* can differ from how they feel about the *alteration* it produces.

Illustration: The character deeply loves the enchanted sword because it was inherited from a parent but dislikes the uncanny loss of control caused by its swordplay enchantment. Conversely, they might dislike the artifact yet welcome the functional augmentation.

**WORKING IMPLICATION:** Inventory-side attachment/significance and `SCHEME_ALTERATIONS.CHARACTER_AWARENESS.PSYCHOLOGICAL_STANCE` are **distinct phenomena**; neither can substitute for the other. Do not automatically classify an object as an `ENT_XX` interpersonal relationship or force a single emotional value onto both surfaces. The exact inventory-side representation of attachment is **OPEN**.

### Proposed boundary, *not adopted*

> **Inventory represents the detachable/transferable object and its item-level properties. Alterations represents the consequential change in the character when a qualified, DM-established source mechanism applies. The item–character connection determines when a source-dependent effect is eligible.**

This could let Inventory reuse existing Alterations cascade/reversal mechanics for **special** items without building a duplicate inventory-effects cascade or turning every mundane affordance into an `ALT_XX`.

**Existing source alignment and caveats:** `SCHEME_ALTERATIONS` recognizes CYBERNETIC, MAGICAL, CONDITIONAL, and independent STATUS/AWARENESS/STANCE; `DYNAMICS_ALTERATIONS` already gates record-worthy changes and conditional activation, and `COT_ALTERATION_CASCADE_EFFECTS` handles multiple effect classes with source-dependent reversal. **None currently establishes a canonical `ITM_XX` source-link contract**. An example link or effect name in these notes does not create a token or make any new proposal lawful.

### Unresolved design decisions

1. How does a specific `ITM_XX` link to one or more `ALT_XX` effects? Where does the source/condition contract reside?
2. Does picking up, equipping, installing, attuning, or actively using an item trigger the ability—and who confirms the condition?
3. When an item is removed, which status endpoint is appropriate, and how do we avoid duplicate `ALT_XX` entries on re-equipping?
4. How do we distinguish a removable source effect from a **lasting induced change**, such as socket surgery, lingering curse, physiological injury, or genuine learned skill?
5. Should all DM-defined **special item abilities** enter through Alterations, or only those that genuinely satisfy the alteration admission gate? How do ordinary item affordances remain usable without excess records?
6. How should an item's subjective sentimental/psychological relationship be represented separately from the character's attitude toward its induced alteration?
7. What evidence and dependency handling prevent a suppressed equip/install proposal from producing functional effects anyway?

**Development posture:** Remain in low-cost conceptual experimentation; do not draft runtime Inventory or revise Alterations solely on the strength of this thought experiment. Test more examples and have the human architect decide the ontology before schema changes.
