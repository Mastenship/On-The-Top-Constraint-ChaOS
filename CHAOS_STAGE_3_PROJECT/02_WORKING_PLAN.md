# Working Plan and First Experiment

**Recorded:** 2026-12-21  
**Status:** Assistant-proposed starting sequence; open to revision as the sources and implementation reveal dependencies.

## Milestone 0 — Project setup

- [x] Identify a canonical baseline revision.
- [x] Establish a project directory with separate notes and a handoff.
- [ ] Confirm the first precise implementation slice and its reference cases.

## Milestone 1 — One externally governed mutation

Start at the Priority 15/16 seam. Trace the actual incoming proposal and all law needed for one narrow operation. Use a hand-authored valid fixture and known reference outcomes initially, so an API key or inference expense is unnecessary.

Suggested sequence:

1. Read the relevant sections of 003, 004, 005, 006 and 069 and the selected domain’s SCHEME, DYNAMICS, COT and STATE. Identify canonical field definitions, permitted writers, evidence requirements and cross-domain dependencies before translating them.
2. Specify an input fixture with authorized initial state and immutable character baselines where relevant, a complete proposal packet in the existing vocabulary, any source evidence, and an associated cycle identity. Distinguish a test fixture from ordinary character instantiation.
3. Implement the smallest receiver and transactional writer that can validate and adjudicate the selected operation under the fixture’s declared scope. Preserve original packets and records of actual outcomes independently of the proposer’s self-report.
4. Test a lawful transition, an inadmissible transition, a malformed or unknown target, and a failed commit. Check disposition closure and actual before/after state. Add no-proposal and conflicting-proposal cases when the selected slice can support them. Identify unimplemented rules explicitly.
5. Inspect the resulting code, state and event history with the architect. Explain implementation changes and their relation to specific ChaOS law in accessible terms.

### Candidate domain — relational trust

Sources: [020 — SCHEME_RELATIONAL](../CHARACTER_OPERATING_SYSTEM/020_SCHEME_RELATIONAL.txt), [033 — COT_ATTACHMENT_BEHAVIORAL_MAPPING](../CHARACTER_OPERATING_SYSTEM/033_COT_ATTACHMENT_BEHAVIORAL_MAPPING.txt), [051 — DYNAMICS_RELATIONAL](../CHARACTER_OPERATING_SYSTEM/051_DYNAMICS_RELATIONAL.txt), [064 — STATE_RELATIONAL](../CHARACTER_OPERATING_SYSTEM/064_STATE_RELATIONAL.txt).

The explicit off-ladder trust rupture is a clear candidate:

- From applicable standing trust, a warranted deliberate betrayal can support SET to BETRAYED with TRUST_RUPTURE. It counts as one ordinary off-ladder movement; proof of a multi-step override is not required for the rupture itself.
- An entity already rated DISTRUSTFUL does not undergo that trust rupture on the same type of event.
- Meaningful repair can support SET from BETRAYED to DISTRUSTFUL with TRUST_REPAIR. The passage of time alone is insufficient.
- AFFECTIVE_VALENCE, perceived other-mind valence, memory formation and other consequences are distinct and need their own warrants.

This example deliberately leaves open how the receiver acquires reliable semantic judgments such as deliberate betrayal and meaningful repair. Early fixtures can establish these conditions independently. Do not infer from a syntactically valid mechanism tag or justification alone that a semantic condition is satisfied.

## Milestone 2 — Expand the governance slice

Candidate dependencies and tests, with ordering to be refined:

- Canonical addressing, enum legality, operation semantics, field mutability, epistemic/justification typing, applicable evidence and overrides.
- Complete batch handling, deterministic conflict reconciliation, coupled movement definitions, aggregate ordinary two-step limit, downgrade and audit closure.
- Atomic registry/record creation units, provisional references and dependency closure.
- Temporary-modifier lifecycle, projected-state cross-field invariants, enumerated forced correction and deferred-cue bookkeeping.
- Stage 1's Primary Pass → Verification → Post-verification Pass, with restricted corrective authority and explicit recovery dispositions.

A test of one field is not a test of these shared budgets or dependencies.

### Particularly clear retention lift — consumed belief evidence

[044 — DYNAMICS_BELIEF_SYSTEMS](../CHARACTER_OPERATING_SYSTEM/044_DYNAMICS_BELIEF_SYSTEMS.txt), CONSUMED_BASIS_DEFINITION and CONSUMED_BASIS_RETENTION_NOTE, expressly specify an external lift. Stage One loses the prior audit history; an external governor can retain the committed EVIDENCE_REF stream and reconstruct consumed bases by canonical belief field. Test that an otherwise admissible later persistence proposal cannot fund another shift with an already-consumed basis, while fresh accumulation and use of a memory on a different field remain possible under the law. Rejected proposals do not consume a basis. Semantic relevance and substantive fresh evidence still require appropriate judgment.

Capture original proposal/evidence lineage linked to actual dispositions and committed changes before scratchpad wipe. Retention of accepted endpoint values alone would lose the information needed for this lift. See [036](../CHARACTER_OPERATING_SYSTEM/036_COT_BELIEF_INTEGRATION_PROCESSING.txt) and [042](../CHARACTER_OPERATING_SYSTEM/042_COT_UPDATE_VERIFICATION.txt).

## Milestone 3 — Integrate cognition and mature the boundary

Add a model adapter and governed cycle driver when the relevant interfaces are ready. Determine which instructions and state projections the proposer needs, and which artifacts have to return across the boundary. Test end-to-end continuity against independently judged narrative fixtures. Account for input/output inference volume, latency, failed attempts, reprocessing and retention. Revisit the applicable OTTC stage qualification and regression gates at this point.

Mature measurement and replay in parallel with state authority. Preserve the observation contract from the beginning; later analytics cannot retrieve distinctions that were discarded. Compare proposer responsiveness, governance dispositions and actual state changes separately. Keep missing observations, no proposals, rejected proposals, authorized changes and failed execution distinguishable. See [Measurement Problem](../The%20Measurement%20Problem%20at%20the%20Mutation%20Boundary.md) and [OTTC 09](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt).
