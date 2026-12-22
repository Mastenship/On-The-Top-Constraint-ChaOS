# Architecture and Project Scope

**Recorded:** 2026-12-21  
**Reference:** Canonical ChaOS and OTTC at the baseline linked in the [project README](README.md).  
**Status:** Working synthesis and implementation candidates.

## 1. The object being built

ChaOS emerged from the problem of enabling an LLM to participate at a tabletop RPG as a persistent player-character. It is a psychologically informed narrative Hypothesis Machine. The character inherits state, interprets experience, anticipates consequences, makes choices and can revise beliefs or remain mistaken. The Dungeon Master retains authority over external circumstances and resolved world outcomes.

The character’s beliefs and predictions admit degrees of certainty. Independent contradictory evidence may warrant correction without automatically changing an entire worldview. This is a narrative-domain choice. Preserve the corpus’s distinction between clean prediction resolution, epistemic warrant, abandoned predictions and broader belief accommodation.

The three pillars are conceptual depth, reasoning as a transient process resolving into governed state, and qualitative state-machine mechanics. Preserve meaningful qualitative categories even when their enforcement moves to deterministic machinery.

Sources: [Recursive Constitution](../BRIDGING_DOCUMENTS/07%20The%20Recursive%20Constitution.md), [player-character problem](../The%20Mutation%20Boundary%20Problem%20-%20A%20Research%20Agenda%20for%20Stateful%20Opaque%20Generative%20Systems/5%20A%20High-Resolution%20Test%20Case%20-%20The%20Player-Character%20Problem.md), [DPF scheme](../CHARACTER_OPERATING_SYSTEM/015_SCHEME_DPF.txt), [belief dynamics](../CHARACTER_OPERATING_SYSTEM/044_DYNAMICS_BELIEF_SYSTEMS.txt).

## 2. The seam under investigation

The first engineering focus is what exits the LLM into governance. ChaOS already defines a shared proposal language and separates behavioral impulses from requests for persistent mutation.

| Cascade position | Responsibility in the existing architecture |
| --- | --- |
| 01–12 | Triggered cognitive processes produce eligible impulses, proposals and traces. |
| 13 | Always-run DPF synthesis produces CURRENT_DPF and eligible persistent proposals. |
| 14 | Decision synthesis produces SELECTED_ACTION from feasible impulses. |
| 15 | Communication realizes the selected action within character subjectivity. It may also propose communication-state changes. |
| 16 | Sole writer processes the ordinary proposal population, reconciles conflicts and dependencies, commits lawful changes and produces primary audit. |
| 17 | Verification inspects committed state and relevant artifacts. It can originate restricted governance-runtime corrective proposals. |
| 18 | The same sole writer commits or suppresses verifier-originated proposals, closes its audit, and the volatile scratchpad is wiped. |

Priority is execution order. The model/software allocation can cross this sequence: a COT may contain a mechanically decidable check, while a DYNAMICS rule may rely on a semantic judgment. Preserve the role and meaning of each artifact while moving responsibility to the appropriate substrate. The out-of-cycle character-instantiation process (041) also needs a lawful path through the writer during migration.

The proposal schema is defined in [005](../CHARACTER_OPERATING_SYSTEM/005_UPDATE_CASCADE_REGISTRY.txt) and [069](../CHARACTER_OPERATING_SYSTEM/069_COGNITIVE_SCRATCHPAD.txt). Required fields are PROPOSAL_ID, SOURCE_COT, TARGET_MODULE, TARGET_FIELD, OPERATION_TYPE, PROPOSED_VALUE, STRENGTH, MECHANISM_TAG, EPISTEMIC_TAG, JUSTIFICATION_CATEGORY and JUSTIFICATION. EVIDENCE_REF, INVOKED_RULE_NAME, NARRATIVE_CUE_REFERENCE, SCHEME_INVARIANT_NOTE and NOTES apply according to their respective conditions. Domain-specific rules can require evidence beyond the generic COMMITTED_FACT gate.

The receiver also needs authorized initial state, the applicable law/version and relevant admissible evidence; verification may require other cycle artifacts, including selected action and realized output. Determine the actual receiver contract from the sources. Do not assume that a proposal schema alone suffices for every rule.

## 3. Candidate physical arrangement

**ASSISTANT PROPOSAL — not a finalized stack.** A local Python application with SQLite-backed state and event storage, communicating with a remotely hosted LLM through an API. Python and SQLite are reasonable initial candidates for an inspectable, single-user experiment. JSON may provide a transport encoding while preserving canonical meanings. The provider, serialization, schema, application topology and budget remain open.

The application would own the state transaction, capture the incoming proposal batch, adjudicate, apply changes, verify, close corrective actions and publish the authorized next-cycle view. The model is an interpreter and proposer. It has no direct persistent-write capability in the mature realization. The Semantic Abacus is an observational consumer of retained history with independently assessable measurement rules.

Avoid simply turning the complete Stage One architecture into a smaller prompt or treating every file as one new program module. SCHEME includes structural law and character-specific baselines; STATE includes durable commitments; soft modifiers have their own lifecycle. Keep effective projections and constituent records distinguishable. Governance-internal content stays outside character cognition's read boundary.

Sources: [003](../CHARACTER_OPERATING_SYSTEM/003_CANONICAL_TOKEN_DICTIONARY.txt), [004](../CHARACTER_OPERATING_SYSTEM/004_STATE_GOVERNANCE_OVERLAY.txt), [006](../CHARACTER_OPERATING_SYSTEM/006_STATE_GOVERNANCE_AND_COMMIT.txt), [042](../CHARACTER_OPERATING_SYSTEM/042_COT_UPDATE_VERIFICATION.txt), [002A](../CHARACTER_OPERATING_SYSTEM/002A_ATTENTION_ENGINEERING_PRINCIPLE.txt), [OTTC 05](../OTTC/05_OTTC_DSL_DUAL_READERSHIP_PRINCIPLE.txt).

## 4. Migration and research scope

[OTTC 08](../OTTC/08_OTTC_STAGE_MATURATION_DOCTRINE.txt) distinguishes Stage One discovery, Stage Two migration and Stage Three independent enforcement. Early software fixtures can exercise proposed deterministic mechanisms without API use. They are limited implementation experiments; they establish neither complete architecture compliance nor model qualification. The architect has directed the initial conversation toward engineering rather than coupling. Revisit the applicable qualification and regression requirements when moving toward an actual qualified runtime.

The project can also investigate R15 (realization economy) and R16 (protocol sufficiency) in the [Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md). Report limitations and costs. A successful program or a smaller prompt alone would not establish a research hypothesis. The [Semantic Abacus bridge](../BRIDGING_DOCUMENTS/06%20The%20Semantic%20Abacus%20From%20Governed%20Meaning%20to%20Longitudinal%20Measurement.md) and [OTTC 09](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt) guide observations that must survive the boundary and scratchpad wipe.
