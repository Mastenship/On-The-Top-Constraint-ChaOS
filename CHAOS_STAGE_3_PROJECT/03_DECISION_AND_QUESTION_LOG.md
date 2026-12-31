# Decision and Question Log

**Started:** 2026-12-21.  
This log distinguishes discussion directions, source requirements and proposed choices. An entry is not a change to the canonical corpus.

## 2026-12-21 — Project formation

| ID | Status | Item |
| --- | --- | --- |
| D01 | USER-ESTABLISHED | Investigate a Stage Three ChaOS using an LLM API now that inference economics may make it feasible. Much of ChaOS is expected to move into deterministic programming. |
| D02 | USER-ESTABLISHED | Concentrate the initial engineering discussion on what exits the LLM into governance. Static cascade tracing is available; live coupling evaluation is outside the immediate discussion. |
| D03 | USER-ESTABLISHED | Preserve the narrative-domain treatment of character hypothesis formation and degrees of certainty. Do not turn the character's beliefs into a globally objective fact database or force worldview correction on every contradiction. |
| D04 | USER-ESTABLISHED | Use a dedicated repository project folder to maintain continuity across multiple collaboration sessions. |
| D05 | CORPUS-ESTABLISHED | Use the existing canonical architecture and authority distinctions as the source. OTTC 08 defines the maturation through Stage Two and Stage Three. The user has not waived that doctrine by postponing coupling discussion. |
| D06 | ASSISTANT PROPOSAL | Local Python application and SQLite-backed state/event retention; an API-hosted LLM; JSON as a candidate encoding of the canonical protocol. Technology choices are still provisional. |
| D07 | ASSISTANT PROPOSAL | Start with the Priority 15/16 seam and a hand-authored proposal fixture for a single externally governed mutation. Relational trust is an initial candidate. |
| D08 | ASSISTANT PROPOSAL | Preserve existing canonical and Stage One WIP directories while working separately in this project. Maintain source-linked, dated handoffs and clearly label proposed versus established choices. |

## 2026-12-22 — Spatial input and parallel map work

| ID | Status | Item |
| --- | --- | --- |
| D09 | USER-ESTABLISHED | Develop the Map Generator in a separate collaboration session. The human DM's ability to see, inspect and work with the generated map is the primary difficulty identified by the architect. Generating rich map content for LLM and parser use is already familiar work. |
| D10 | USER-ESTABLISHED | Interactive map authoring is intended to use the existing LLM environment. The recurring incremental inference expense of concern is API use during ChaOS gameplay. No particular API provider or price has been selected. |
| D11 | CORPUS-ESTABLISHED | ChaOS [026](../CHARACTER_OPERATING_SYSTEM/026_COT_SPATIAL_EMBODIMENT_PROCESSING.txt) explicitly consumes external MAP_DATA, scene geometry, narrative input and relevant character state. The Map Generator's established design separates the pre-authored static map, approved runtime changes, character-dependent sensory slicing and the DM-facing view. See [Map Generator notebook](https://github.com/Mastenship/Map-Generator/blob/68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78/DESIGN_NOTES/World_Generator_Rebuild_Design_Notebook.md#L57-L65), [consumer and perceptual slicing](https://github.com/Mastenship/Map-Generator/blob/68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78/DESIGN_NOTES/World_Generator_Rebuild_Design_Notebook.md#L180-L240) and [DM interface priority](https://github.com/Mastenship/Map-Generator/blob/68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78/DESIGN_NOTES/World_Generator_Rebuild_Design_Notebook.md#L308-L333). |
| D12 | ASSISTANT PROPOSAL | Keep deterministic governor development moving with controlled scene inputs and hand-authored proposal fixtures while the map work proceeds. A small common reference environment could later exercise map authoring, parser behavior and ChaOS without waiting for a complete world simulation. This is a proposed test strategy; it does not narrow the map generator's authoring scope. |

## 2026-12-22 — Automated dynamic maps and project sequencing

| ID | Status | Item |
| --- | --- | --- |
| D13 | USER-ESTABLISHED | Automate DM-facing map presentation and character position tracking where feasible. Generating lengthy SVG grids/overlays and manually tracking the character's location have been recurring obstacles. The final UI technology is open. |
| D14 | USER-ESTABLISHED | The DM must be able to change the map during play and let the passage of time alter its current state. A maintained inn may have its moved furnishings returned by ordinary staff activity after a visit; in a deserted farmhouse the same displaced chair remains where it was left absent an actual intervening cause. Preserve the distinction between the authored map, realized environmental change, and the character's beliefs or memories about the place. |
| D15 | ASSISTANT PROPOSAL | Render from the map's data with deterministic grid drawing and position tracking. Model DM-authorized environmental activity through time-aware updates to the runtime overlay, using lazy resolution where appropriate (compare [Bridging Document 03](../BRIDGING_DOCUMENTS/03%20Federated%20Governance%20and%20the%20Multi-Disciplinary%20Cognitive%20Substrate.md)). The exact maintenance rules, rendering stack, activity sources and temporal resolution remain open; elapsed time alone does not establish a restoration event. |
| D16 | USER-ESTABLISHED | Prioritize getting the Map Generator working in its own collaboration session before beginning Stage Three ChaOS implementation. This supersedes the immediate scheduling suggestion in D12; the controlled governor experiment remains a candidate for when ChaOS work resumes. |

## 2026-12-30 — Graphical rebuild, cycle ingress and Shadow retrieval

| ID | Status | Item |
| --- | --- | --- |
| D17 | USER-ESTABLISHED | Rebuild the Map Generator/parser on a fresh engineering foundation while preserving layered, collaborative LLM-assisted environmental construction. Move away from SVG as the primary DM-facing interaction toward an interactive, simple wireframe/basic-color 3D editor with multiple camera angles, overlays and direct DM manipulation. D16 (map-first sequence) remains in force. |
| D18 | USER-ESTABLISHED | During gameplay, deliver DM input, the parser's character-specific perceptual slice and relevant committed STATE together for ChaOS cognition. DM input ordinarily does not countermand the parser; the DM can supply exceptional observations or adjudicate unsupported mechanics such as magical X-ray vision. Character-state consequences remain governed by ChaOS. |
| D19 | USER-ESTABLISHED | Lift substantial mechanically decidable ChaOS machinery as it matures; the LLM serves primarily as semantic proposer, with relevant information injected each cycle. Distributed candidate lift points are inventoried in [05](05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md). No allocation or savings have been measured. |
| D20 | USER-ESTABLISHED | Shadow COT Stage Three requires a specialized governed tool call during cognitive processing: heuristically scan allocated memory below a specified salience for relevance to current input and context, and inject relevant memories for recurring associative processing. Technical design is open. |
| D21 | ASSISTANT PROPOSAL | Shared spatial data model and integrated graphical authoring; Three.js or another suitable library as a rendering candidate; purpose-scoped context assembly; deterministic Shadow memory eligibility and bounded heuristic retrieval. No technology, algorithm, allocation, schema, or salience threshold has been ratified. See [Map Generator design note](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md) and [05](05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md). |

## 2026-12-31 — Prose at the character boundary, turn order and Shadow scan

| ID | Status | Item |
| --- | --- | --- |
| D22 | USER-ESTABLISHED | The LLM playing the character is never handed JSON, object IDs, coordinates or similar code as its picture of the environment. The parser side's last step is prose as semantically rich and stable as the DM's own input. This supersedes the `OBJ_07`-style labels first proposed on 2026-12-31. See [WIP note 07](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md) and the [Map Generator companion](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md). |
| D23 | USER-ESTABLISHED | Every turn, the DM's input runs through the parser first and is married to the environmental details. The LLM is then expected to call for a heuristic scan of low-salience memories, using the input and environmental cues, to see whether the Shadow COT should fire. Extends D18 and D20. |
| D24 | ASSISTANT PROPOSAL | Keep the scan on the ChaOS side, separate from the parser. Run it before Priority 04 and detect a skipped call. Return only the memory's impression and hold back the event. The cutoff, cue selection and result limit are open (Q12). |

## 2026-12-31 — Context, fresh instancing and memory retrieval

| ID | Status | Item |
| --- | --- | --- |
| D25 | USER-ESTABLISHED | Memory scanning is a program separate from the map parser and a later add-on. Ordinary memory retrieval will probably use the same kind of system as the Shadow scan, through several governed tool calls driven by the cues and the current context. |
| D26 | USER-ESTABLISHED | Fresh instancing for each output is under consideration. Balance what stays in context against what is retrieved, and keep context readable by the Semantic Abacus. |
| D27 | USER-ESTABLISHED | The DM should be able to see which memory the Shadow scan found. The character only feels it. |
| D28 | ASSISTANT PROPOSAL | Treat fresh instancing as a recorded setting: how many recent turns are sent again. Keep that number small, save exactly what was sent each turn, and give one search two doors, ordinary recall and Shadow. See [06](06_CONTEXT_AND_MEMORY_RETRIEVAL.md). |
| D29 | USER-ESTABLISHED | The amount of earlier context should be adjustable: little for a routine errand, much more for a deep or important scene. |
| D30 | USER-ESTABLISHED | A memory should not be brought back while its source is still in context, and this must work alongside recontextualizing the memory. |
| D31 | USER-ESTABLISHED | The memory system needs to reflect changes in a memory's emotional valence. Draft wording for 018 and 050 is in [WIP note 08](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/08_MEMORY_REFRAMING_AND_CONTEXT.md). It is not yet approved or applied. |
| D32 | USER-ESTABLISHED | Characters are created with high-salience and low-salience starting memories. The one-memory-per-cycle cap should not hinder creating a character, and explicit exceptions may be added. See [WIP note 09](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/09_STARTING_MEMORIES_AND_INSTANTIATION_EXCEPTIONS.md). Draft wording is not yet approved or applied. |
| D33 | USER-ESTABLISHED | Anything created at instantiation is already used up. It has made the character what she is at the start of play and is not fresh evidence for a later shift. |

## Open questions

| ID | Topic | Question |
| --- | --- | --- |
| Q01 | Receiver contract | Which proposal fields, authorized input/evidence, version identity, selected action and auxiliary artifacts must be available for each lifted responsibility? Which distinctions are deterministically recoverable? |
| Q02 | Semantic gates | How will the governor receive and lawfully assess classifications such as meaningful interaction, deliberate betrayal, salience or substantive fresh accumulation? Which predicates are formal and which require qualified semantic judgment or an authorized domain source? |
| Q03 | State and history | How should canonical addressing map to persistent data, with linked registries, temporary overlays, character-specific immutable baselines, governance-internal read restrictions and independent observation retention? |
| Q04 | Execution | What constitutes the transaction and recovery boundaries for primary commit, post-commit verification and corrective commit? How can partial failure remain accountable while unrelated lawful progress remains possible? |
| Q05 | Proposer-facing interface | Which local COT/SCHEME/DYNAMICS instructions and state views must remain available as enforcement moves outside the model? How will costs and lawful responsiveness be evaluated when selective consultation is introduced? |
| Q06 | Audit effects | Which administrative state changes have their own lineage? For example, 006's STEP_10B allows a previously recorded deferred cue to close after evidence invalidation even without a new ordinary proposal. Reconcile its administrative lineage with 004's general write contract and 042's verification checks before implementing that case. |
| Q07 | Deployment economics | What model/API, expected number of cycles, context size, inference budget and latency target are appropriate? No pricing or model selection has been established in this project. |
| Q08 | Empirical claims | Which comparisons would establish local conformance, independent measurement adequacy and meaningful migration gains? What remains a research question under OTTC 10 and the minimality investigation? |
| Q09 | Spatial ingress | What data contract will join the static map/runtime overlay, observer-specific perception and ChaOS MAP_DATA? How will the DM's renderer and the parser refer to the same world geometry and object identities while maintaining authorized visibility? See the [working grid reference](https://github.com/Mastenship/Map-Generator/blob/68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78/DESIGN_NOTES/GRID_COORDINATES_AND_MAP_READING_WORKING_REFERENCE.md). |
| Q10 | World runtime | How will DM edits, approved world events, elapsed time, maintenance activity and persistent displacements be represented so revisiting a place yields the appropriate current map? The Map Generator workstream owns discovery of these mechanisms and their DM-facing interface. |
| Q11 | Cycle ingress | How are DM-permitted narrative, world revisions, character position, sensory capabilities and pertinent committed STATE synchronized in a cycle envelope without exposing hidden facts? |
| Q12 | Shadow retrieval | Define allocated scope, ordinal salience gate, heuristic relevance, query/return contract, trigger order, per-cycle bounds, no-match/failure handling, scoped injection and independent observation. How to prevent automatic conscious recall or unsupported factual promotion? |
| Q13 | Distributed lift and attention | Which predicates and checks are mechanically decidable, which require qualified semantic interpretation, and what state and law must reach the proposer? Measure context economy without losing requisite cues or lawful responsiveness. |
| Q14 | Context balance | How many recent turns stay in full, what replaces the rest, and how is the setting recorded so that a change in context is not read as a change in the character? See [06](06_CONTEXT_AND_MEMORY_RETRIEVAL.md). |

## Recording subsequent decisions

Add a dated entry naming the decision or question, its status, source/rationale, affected component, and any superseded choice. Record observed results with the reference revision, fixture, actual outcomes and limitations. Preserve alternatives and unresolved disagreements where they affect future implementation.
