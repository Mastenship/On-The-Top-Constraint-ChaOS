# Session Handoff

**Last updated:** 2026-12-31  
**Phase:** Pre-implementation; map project takes priority by architect's decision  
**Canonical reference:** `978208c41c7b3d1a3ee24c299bc21386484fdf17`

## Completed

- Reviewed the ten core OTTC documents, 70 canonical ChaOS modules and relevant supporting research in previous discussion. This was source inspection, not execution or instrument validation.
- Established that the user wants to explore a Stage Three implementation with API-hosted inference and substantial deterministic externalization.
- Identified the proposer-to-governor boundary as the immediate focus. Discussed a static example through attachment, memory, predictive framing, decision synthesis, communication and the two governance passes.
- Created project notes separate from canonical and Stage One WIP modules.

## Current position

No application code, database schema, API integration, benchmark results or assurance claims exist in this project yet. Python and SQLite were suggested in discussion; neither is a binding dependency. The first functional experiment was proposed, not yet implemented.

Read [README](README.md), [architecture and scope](01_ARCHITECTURE_AND_SCOPE.md), [working plan](02_WORKING_PLAN.md), [decision log](03_DECISION_AND_QUESTION_LOG.md), and [current input/Shadow retrieval note](05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md). Then inspect the exact source sections implicated by the next piece of work. Prior summaries are navigation aids.

## Suggested next ChaOS session

The architect has elected to get the Map Generator working first. Resume the ChaOS implementation conversation after that separate effort reaches the architect's intended working state. The following remains the proposed starting experiment **when ChaOS development resumes**.

Begin with the first receiver/commit slice described in the working plan. Review the 005/069 proposal contract, 004/006 law and the candidate relational rules. Define the precise initial-state and proposal fixtures, objective expected dispositions, and the boundary between programmatically checkable facts and semantic judgments. Then propose or implement the smallest testable prototype as directed by the architect.

Keep the initial work inspectable, with plain-language explanations of implementation and verification. The intended development method mirrors the corpus's collaborative proposer/commit process and permits constructive disagreement.

## Handoff record for later sessions

For each material session, append the date and scope, the source revision, changes made and where to find them, decisions adopted, tests run and results/limitations, questions remaining, and the next actionable step. Note any departure from this proposed working sequence and why it was useful. Avoid recording raw private conversation, credentials or unverified research claims.

### 2026-12-21 — Initialization

Created this documentation set to provide shared continuity for future collaborators. No existing canonical or WIP modules were changed. No implementation work or empirical qualification was performed.

### 2026-12-22 — Parallel Map Generator workstream

The architect identified supplying the Spatial COT as a significant concern and will work on the [Map Generator](https://github.com/Mastenship/Map-Generator) in a separate collaboration session. Source review of that repository at revision `68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78` found a historical LLM passthrough generator, revised draft COT sequences, a textual Black Mesa Facility reference map, grid-generation tools and design notes. A finished gameplay parser/DM viewer was not found in that repository.

Relevant existing decisions are recorded in the [World Generator design notebook](https://github.com/Mastenship/Map-Generator/blob/68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78/DESIGN_NOTES/World_Generator_Rebuild_Design_Notebook.md#L180-L240). It distinguishes the richer authoritative static map from approved changes during play and the observer-specific perceptual slice. [DM-facing visualization](https://github.com/Mastenship/Map-Generator/blob/68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78/DESIGN_NOTES/World_Generator_Rebuild_Design_Notebook.md#L308-L333) is the architect's stated major difficulty. The separate [grid convention reference](https://github.com/Mastenship/Map-Generator/blob/68ebfb9053eca72c6b0c10f3a5f4ac0e963d9e78/DESIGN_NOTES/GRID_COORDINATES_AND_MAP_READING_WORKING_REFERENCE.md) records working coordinate conventions. The [ChaOS inventory design notes](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/02_INVENTORY_DISCOVERY.md#9-external-map-parser-and-mechanical-item-definitions--new-discussion-2026-10-16) also identify parser-facing physical properties and observer-dependent disclosure.

Keep the two efforts distinct. ChaOS's Spatial COT (026) consumes MAP_DATA as an external input and translates accessible environmental information into impulses and proposed effects. It does not require a full WorldState implementation. Preserve the perceptual detail that supports character interpretation and the DM's authority over external facts and action resolution. The map work concerns authored geography, world/play overlays, parsing and human-readable representation; the ChaOS effort concerns character-state cognition and governance. Any shared parser/receiver contract remains open.

The architect clarified that map authoring can use the existing interactive LLM environment; the ongoing inference budget concern is running ChaOS through the API. The proposed first governor exercise still stands. Use controlled, character-available scene description and proposal fixtures when appropriate. No implementation or measurement was performed in this discussion, and no Map Generator files were changed. See D09–D12 and Q09 in the decision log.

### 2026-12-22 — Map-first decision and environmental continuity

The architect clarified that lengthy SVG output and manual position tracking are major obstacles. The potential DM interface should automate rendering and maintain character position in the same map data used by the parser. A specific viewer technology has not been selected.

A map must also support DM-authorized changes and change over elapsed world time. The architect's example contrasts an occupied inn, where staff may restore displaced furnishings after the character leaves, with an abandoned farmhouse, where a chair remains displaced on the later visit unless an intervening event causes another change. The assistant suggested applying time-aware world processes to the static baseline and runtime overlay, potentially using lazy resolution. That suggestion is open; no general reset rule or simulation mechanics have been adopted.

**Current priority:** the architect will work on the Map Generator before beginning Stage Three ChaOS implementation. Preserve this project's initial plan and resume it when the architect returns. The exact generator/parser/renderer interface remains to be worked out with that project. No software implementation was begun, and neither the canonical ChaOS architecture nor the Map Generator repository was changed. See D13–D16 and Q10.


### 2026-12-30 — Graphical editor, cycle ingress, distributed lift and Shadow retrieval

The architect confirmed the desire to rebuild the Map Generator/parser from a fresh engineering foundation while retaining the layered human–LLM authoring spirit; move beyond SVG as the primary DM interaction toward a manipulable simple 3D/wireframe view with multiple cameras, overlays and direct environment edits. The map-first sequence remains the priority. A new [Map Generator design note](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md) records the authoring/editor and runtime data-flow discussion, with a link to it in the historical map notebook. Three.js and a small two-room prototype are proposed options, not approved technology or scope constraints.

ChaOS should receive the DM's character-available narrative, parsed character-specific MAP_DATA and relevant committed STATE together during cognitive processing. The DM normally does not countermand the parser, but supplies exceptional results (for example, unsupported magical sensory modalities). Character-state consequences are handled by the existing proposals and governing law. The 026 Spatial and 029 Shadow COTs have no independent SCHEME/DYNAMICS/STATE domains; they operate on existing inputs and produce bounded outputs.

The architect explicitly established a Stage Three Shadow retrieval direction: request a governed heuristic scan of allocated memory below specified salience for associations relevant to current context, then inject relevant memories for recurring cognitive processing. A deterministic eligibility filter plus bounded heuristic matching, scoped injection, and measurement of result dispositions are candidate mechanisms. The salience boundary, trigger placement, retrieval algorithm and conscious-recall distinction are open.

Read [05 — Cognitive input, spatial ingress and Shadow memory retrieval](05_COGNITIVE_INPUT_AND_SHADOW_RETRIEVAL.md) and [03](03_DECISION_AND_QUESTION_LOG.md) D17–D21 and Q11–Q13 for source links, explicit status labels, and further questions. These notes also identify distributed lift points and selective context assembly; no software implementation, qualification or empirical result was produced. No canonical or Stage One WIP source modules were changed. Resume map development first, then the existing proposed Stage Three engineering experiment once the architect directs the transition.

### 2026-12-31 — Prose boundary, turn order, context and memory retrieval

Notes only; no software was built and no canonical or WIP modules changed. Added WIP notes [05](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/05_PLACE_MEMORY.md), [06](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/06_SPATIAL_REFERENCES_AND_EFFECT_EXPIRY.md) and [07](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md), each paired with a Map Generator note, and Stage Three note [06](06_CONTEXT_AND_MEMORY_RETRIEVAL.md). WIP note [08](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/08_MEMORY_REFRAMING_AND_CONTEXT.md) covers the context dial and memory reframing, with draft wording for 018 and 050 awaiting the architect's approval. WIP note [09](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/09_STARTING_MEMORIES_AND_INSTANTIATION_EXCEPTIONS.md) covers starting memories and exceptions for creating a character; read it before helping to create one. See D22 to D33 and Q14. The rule to carry forward is that the character receives the environment as rich, steady prose, never as code. The map-first sequence still holds. The proposed next step is the two-room map prototype, which the architect has not yet approved.

The two repositories were then checked against each other. The [Map Generator README](https://github.com/Mastenship/Map-Generator/blob/main/README.md) now gives a reading order and a table pairing its notes with ChaOS.
