# Stage Three — Cognitive Input, Spatial Ingress and Shadow Memory Retrieval

**Recorded:** 2026-12-30  
**Status:** Work-in-progress design discussion; no implementation, qualification, or measured performance result.  
**Scope:** ChaOS Stage Three; outside the canonical load order. These notes do not amend the Rectangle, the Square, its stage doctrine, or the ordinary priority sequence.

## 1. Established direction and developmental sequence

**USER-ESTABLISHED:** Complete the rebuilt Map Generator, its DM-facing graphical interface and its map parser before beginning the Stage Three ChaOS lift. The environment is one part of the larger architecture, not a replacement for ChaOS. The DM and LLM collaborate on creating maps; during play the parser supplies character-specific environmental information. Consider the companion [Map Generator design note on the graphical editor and information flow](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/WORLD_EDITOR_AND_RUNTIME_INFORMATION_FLOW.md).

**USER-ESTABLISHED:** Transfer substantial mechanically decidable responsibilities from the Stage One language-native implementation to deterministic machinery as the architecture matures. The LLM remains primarily a semantic proposer; each cognitive cycle receives DM input, parsed environmental information and relevant committed character state. Reducing the amount of information the LLM must examine is an intended benefit, not a measured result. Retain Stage Two migration and role qualification as required by [OTTC 08](../OTTC/08_OTTC_STAGE_MATURATION_DOCTRINE.txt), even though the mature implementation is the target.

**CORPUS-ESTABLISHED:** [001](../CHARACTER_OPERATING_SYSTEM/001_TABLE_OF_CONTENTS.txt) describes the 70 canonical modules and distinguishes session load order from execution order. [005](../CHARACTER_OPERATING_SYSTEM/005_UPDATE_CASCADE_REGISTRY.txt) defines priorities 01–15 (character cognition), 16 (primary commit), 17 (verification), 18 (restricted post-verification commit), followed by scratchpad wipe. The same sole writer performs both commits. An external implementation need not send all 70 source files to the model on every cycle, but it must still realize their applicable laws and preserve their authority distinctions.

## 2. Input flow and the Spatial COT

**USER-ESTABLISHED:** DM narrative/input, the parser's current map slice and relevant STATE must be available together to character cognition. The DM ordinarily does not countermand information supplied by the parser. In extraordinary circumstances, the DM may supply observations the parser is not equipped to calculate (for example, a character affected by an X-ray vision spell). The DM's narrative is an independent authoritative source of adjudicated external events and permitted experience, not merely a string that the parser may discard or rewrite.

**CORPUS-ESTABLISHED:** [026 — Spatial Embodiment Processing](../CHARACTER_OPERATING_SYSTEM/026_COT_SPATIAL_EMBODIMENT_PROCESSING.txt) is informed by MAP_DATA (external input, not a canonical ChaOS module root), scene geometry, narrative input, STATE_BODY, STATE_ALTERATIONS, STATE_RELATIONAL, STATE_TEMPORARY_MODIFIERS and the applicable relational and temporary-modifier laws. It produces bounded proposals, approach/retreat/explore/claim-space/hide impulses, and a trace; it does not own an independent spatial SCHEME, DYNAMICS or STATE. It prefers temporary overlays for short-horizon effects. Proximity to an ally alone cannot authorize durable affective valence movement.

**ASSISTANT PROPOSAL — information flow, not a settled API:**

```mermaid
flowchart TD
  DM["DM input / adjudicated events"] --> W["Current authoritative world view"]
  Base["Published static map + authorized runtime changes"] --> W
  W --> P["Map parser"]
  State["Latest applicable committed ChaOS STATE"] --> P
  DM --> N["Character-available narrative / supplementary perception"]
  State --> C["Cycle context assembly"]
  P --> C
  N --> C
  C --> Cog["Qualified semantic cognition / proposal generation"]
  Cog --> G["Deterministic governor: primary commit, verification, corrective commit"]
  G --> Next["Next committed STATE"]
  G --> Obs["Independent observation and measurement"]
```

Only those world changes actually established by the DM or authorized world mechanisms change the world view. Hidden DM-only facts and the full authoritative map must not leak into character cognition. The parser uses observer position, operational sensory capabilities and relevant conditions to compute a bounded perceptual slice. The DM can account for unsupported modalities and adjudicate extraordinary mechanics without requiring a new parser feature for each fictional ability. Ordinary vision blocked by a wall and a DM-supplied magical perception through that same wall may both be correct.

A parser result is evidence, not itself a psychological conclusion. ChaOS interprets spatial significance and may form proposals using its existing epistemic tags, evidence rules and domain law. Unsupported or unobserved is not the same as observed absent; preserve that distinction in the input. ChaOS governance adjudicates character-state proposals; it does not acquire authority over the map simply by consuming it.

**OPEN:** Exact cycle envelope, world and STATE snapshot identifiers, authority and timing of changes between cycles, same-cycle capability changes, sensory profiles and MAP_DATA encoding. Synchronizing these sources is a proposed interface discipline; the present Spatial COT does not prescribe a complete machine schema. The map must remain richer than the current COT's immediate consumption needs.

**USER-ESTABLISHED (2026-12-31):** The character LLM must not be handed JSON or similar code as its picture of the environment. The parser side ends by producing prose as semantically rich and stable as the DM's own input, married to that input every turn. See [WIP note 07](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md) and the [Map Generator companion](https://github.com/Mastenship/Map-Generator/blob/main/DESIGN_NOTES/CHARACTER_FACING_PROSE_AND_TURN_SEQUENCE.md).

## 3. Distributed candidate lift points

The existing architecture exposes numerous lift points; do not equate a file or a COT with one indivisible implementation component. The following are source-guided candidates, not an adopted allocation or implementation claim.

| Source | Mechanically decidable responsibility to investigate |
| --- | --- |
| [003](../CHARACTER_OPERATING_SYSTEM/003_CANONICAL_TOKEN_DICTIONARY.txt), [004](../CHARACTER_OPERATING_SYSTEM/004_STATE_GOVERNANCE_OVERLAY.txt), [005](../CHARACTER_OPERATING_SYSTEM/005_UPDATE_CASCADE_REGISTRY.txt) | Canonical addressing, typed vocabulary, bounded legal operations, dispatch, priority and packet schema |
| [006](../CHARACTER_OPERATING_SYSTEM/006_STATE_GOVERNANCE_AND_COMMIT.txt), [042](../CHARACTER_OPERATING_SYSTEM/042_COT_UPDATE_VERIFICATION.txt) | Validation, reconciliation, aggregate movement limits, registry integrity, commit, independent verification, corrective handling and audit closure |
| [027](../CHARACTER_OPERATING_SYSTEM/027_COT_TEMPORAL_FLOW_PROCESSING.txt), [028](../CHARACTER_OPERATING_SYSTEM/028_COT_TEMPORAL_DECAY_RESOLUTION.txt), [053](../CHARACTER_OPERATING_SYSTEM/053_DYNAMICS_TEMPORAL_DYNAMICS.txt) | Established temporal conditions, bounded progression/decay endpoints and mechanically resolvable expiry; semantic cues still need an authorized source |
| [044](../CHARACTER_OPERATING_SYSTEM/044_DYNAMICS_BELIEF_SYSTEMS.txt), CONSUMED_BASIS_RETENTION_NOTE | Explicit lift specification: retain committed EVIDENCE_REF history and reconstruct consumed evidence bases by canonical field; fresh relevance/sufficiency is a separate judgment |
| [015](../CHARACTER_OPERATING_SYSTEM/015_SCHEME_DPF.txt), [048](../CHARACTER_OPERATING_SYSTEM/048_DYNAMICS_DPF.txt) | Prediction admission structure, caps, registry consistency, allowed lifecycle outcomes and checkable markers; actual hypothesis/outcome interpretation remains semantic |
| [054](../CHARACTER_OPERATING_SYSTEM/054_DYNAMICS_TEMPORARY_MODIFIERS.txt) | Exact match-key tuple, collision resolution, refresh/replacement, stacking, caps and known expiry conditions |
| [002A](../CHARACTER_OPERATING_SYSTEM/002A_ATTENTION_ENGINEERING_PRINCIPLE.txt) | ALWAYS_CONSULTED, ON_TRIGGER and ON_DEMAND consultation, governing which law/state views the proposer actually needs |

A mechanically bounded consequence must not be confused with the semantic predicate that warrants it (for example, deliberate betrayal or meaningful interaction). Hard-code the decidable checks; obtain or assess the other judgments through qualified cognition and independently specified domain authority. Preserve the qualitative semantics when translating the implementation into code.

**ASSISTANT PROPOSAL:** A deterministic cycle controller assembles authorized, purpose-specific context; it may evaluate formally decidable triggers and request semantic triage or relevant state when needed. The LLM receives pertinent rules, cues and state rather than necessarily reprocessing all bookkeeping. Preserve mandatory cognitive responsibilities and the possibility of relevant but non-obvious contextual cues. Do not assume that a smaller prompt, fewer calls, or selective retrieval is sufficient or more economical. Compare missed triggers, stale or omitted state, lawful responsiveness, inference tokens, latency, reprocessing, and lifecycle cost. Preserve input and disposition history for the Semantic Abacus and independent evaluation, including no-proposal, rejection, execution failure and actual state transitions.

## 4. Shadow COT — governed heuristic retrieval

**USER-ESTABLISHED — new Stage Three direction:** During cognitive processing, the Shadow COT will require a specialized tool call through governance. The LLM requests a heuristic scan of allocated character memory for memories below a specified salience, related to the input and present context. The architect's intended recurring flow is to inject the resulting relevant memories during each cognitive cycle for associative processing; the precise trigger/empty-result behavior remains open. The technical realization is not yet decided.

**CORPUS-ESTABLISHED:** [029 — Shadow COT](../CHARACTER_OPERATING_SYSTEM/029_COT_SHADOW_COT.txt) has no separate persistent Shadow SCHEME, DYNAMICS or STATE. It consumes ambient/spatial cues, memory, body and temporary modifiers, and allows low-priority gut feelings, symbolic resonances and intrusive impulses. It may propose only soft temporary overlays, with associative mechanisms using SPECULATION and UNJUSTIFIED_LEAP. An isolated ambient cue is insufficient; firing discipline requires supporting association, recurrent loading or suppressed drive; output strength is bounded and at most one of each named impulse type may be produced in a cycle. It uses the ordinary proposal/impulse/trace surfaces and shared modifier law. The Shadow COT models narrative cognition, not a claim to mechanistically implement a human subconscious.

[018 — SCHEME_MEMORY](../CHARACTER_OPERATING_SYSTEM/018_SCHEME_MEMORY.txt) already provides MEM_XX identity, MEMORY_METADATA (including SALIENCE and EMOTIONAL_VALENCE), NARRATIVE_CONTENT (CORE_EVENT_SUMMARY, SENSORY_IMPRINT, INTERNAL_MONOLOGUE_EXCERPT) and SYSTEM_LINKAGE. [050](../CHARACTER_OPERATING_SYSTEM/050_DYNAMICS_MEMORY.txt) provides decay and reconsolidation rules; decay changes salience rather than silently deleting memories. [003](../CHARACTER_OPERATING_SYSTEM/003_CANONICAL_TOKEN_DICTIONARY.txt) defines QUALITATIVE_INTENSITY as the ordered bands MINIMAL, LOW, MODERATE, HIGH, EXTREME. No new memory schema or dedicated Shadow state is required merely to investigate the retrieval function.

**USER-ESTABLISHED (2026-12-31):** The scan is called by the LLM after the parser has combined the DM's input with the environment, and uses cues from both to see whether Shadow should fire. [WIP note 07](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/07_TURN_INPUT_AND_SHADOW_SCAN.md) proposes its place in the turn, and returning only a memory's impression rather than the event. [06](06_CONTEXT_AND_MEMORY_RETRIEVAL.md) covers how this depends on what is left in context, and how ordinary recall could share the same search.

### Candidate tool mechanism — ASSISTANT PROPOSAL

1. At a defined point during a cycle, the model or controller submits a read-only Shadow scan request with current DM/perceptual cues, authorized contextual fields, the character identity, purpose and requested salience boundary. The actual authorization and bounds are set by law, not by a generator choosing arbitrary access.
2. Governance resolves that character's allocated memory and committed snapshot. Deterministically filter for lawful accessible MEM_XX records below the specified ordinal band; enforce exact inclusive/exclusive semantics once the architect defines them. Do not search another character's private memories or governance-internal records.
3. Conduct a heuristic relevance scan within eligible memory: candidate techniques include lexical or canonical entity/link matches, sensory terms, semantic embedding similarity or an appropriate hybrid. A matching result is a candidate association, not proof that the association is meaningful or a fact about current reality. A secondary search index is derived, not authoritative character state; keep it synchronized to committed memory.
4. Return a bounded result (possibly empty), with appropriate memory references and character-available associative material. Record the query, eligible scope, selection/retrieval version, returned IDs and result/failure as authorized observation; the purpose is reproducible inspection, not universal capture of private cognition.
5. Scope the returned material to the Shadow cognitive process and its allowed outputs. Do not automatically publish a retrieved episodic record as conscious recall, factual knowledge, or durable state. Shadow proposes only what 029 permits; the single writer remains responsible for any committed modifier. Retrieval alone does not alter salience or consume evidence.
6. Evaluate output and actual subsequent consequences through normal governance and observation. Preserve the distinction between the tool returning an association, the model generating an impulse, and a proposal being authorized or suppressed.

Salience eligibility and associative relevance are independent. A faint memory may be strongly relevant to the present cue. A high similarity score alone is not evidence of a current threat or a warrant for a durable belief rewrite.

Example fixture: a character enters a damp cellar; a faded memory includes damp wood and metallic scraping. A candidate scan may return the related record; the Shadow COT can propose a bounded GUT_FEELING overlay with the existing SPECULATION / UNJUSTIFIED_LEAP discipline. The memory need not appear in dialogue as if explicitly recalled.

### Questions to resolve before implementation

- What precisely constitutes the allocated memory set, the salience cutoff, and its ownership? Is the cutoff fixed domain law or a governed parameter?
- How should the architect's recurring per-cycle scan be placed relative to ordinary trigger evaluation, and how should no-cue and empty-result cycles be handled? A faded-memory match is itself a FIRES_WHEN anchor in 029, creating a discovery/trigger ordering question. A preflight before final firing eligibility is a candidate, not a change to canonical priority.
- Which contextual fields should be supplied to the heuristic? How should relevance, no match, ambiguous match, multiple matches and service failure be represented? How are cost and result size bounded without silently excluding a significant association?
- How can retrieved content be isolated from unrelated cognitive processing and ordinary conscious recollection, especially if several COTs share one LLM context? Compare scoped calls, restricted projections and other arrangements rather than presuming prompt instructions guarantee separation.
- How are results and record versions retained for independent evaluation without exposing private or unauthorized material? Avoid treating a tool's candidate match as proof of its own validity.
- Test relevant low-salience versus irrelevant low-salience memories, relevant but ineligible high-salience records, no-match/empty results, forbidden cross-character access, stale index, false associations, and harmful promotion from an associative impression into unsupported fact or persistent belief. Distinguish actual character-domain behavior from system failure.

## 5. Other WIP distinctions and next step

Keep this retrieval tool distinct from [Asynchronous Processing / character-level deferral](../CHARACTER_OPERATING_SYSTEM_WIP_NOTES/04_RESEARCH_ANCHORS.md#8-deferral-asynchronous-processing), and from the existing governance-owned DEFERRED_NARRATIVE_CUES. Deferred concerns are unfinished processing to be reassessed against present STATE; the Shadow scan is associative episodic memory retrieval. No new deferral schema is adopted here.

Resume the practical ChaOS migration only after the map work reaches the architect's intended functional state. Test the map/parser with independent character capability fixtures before coupling it to ChaOS; later adapt the interface as 026 and other character domains expand. Preserve the small proposed receiver/commit experiment in [02](02_WORKING_PLAN.md). No implementation was conducted or tested in this discussion.
