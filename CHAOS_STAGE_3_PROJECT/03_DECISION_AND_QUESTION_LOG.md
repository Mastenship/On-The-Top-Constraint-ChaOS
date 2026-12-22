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

## Recording subsequent decisions

Add a dated entry naming the decision or question, its status, source/rationale, affected component, and any superseded choice. Record observed results with the reference revision, fixture, actual outcomes and limitations. Preserve alternatives and unresolved disagreements where they affect future implementation.
