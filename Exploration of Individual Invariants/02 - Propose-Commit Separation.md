# Invariant 2 — Propose–Commit Separation

## The constitutional distinction between generative possibility and durable consequence

**Exploration of Individual Invariants · Paper 02 · Initial discussion draft and maturation review · 14 December 2026**

**Status:** Exploratory research contribution. Conditional conceptual arguments, alternative-architecture thought experiments, institutional precedents, candidate dependencies and proposed experimental investigations. No experimental results, proof of universal irreducibility or amendment to constitutional law.

Prepared through human-directed dialogue with James J. Huff and ChatGPT, following the investigative framework established in [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md) and the methodological precedent developed in [Invariant 1 — Canonical Address Space](01%20-%20Canonical%20Address%20Space.md).

The investigation employs six lenses: operational, observational, epistemological, receiver-meaning, human institutional and architectural dependency. Machine legibility, protocol sufficiency, and resource-bounded realizability and maturation are cross-cutting considerations, as developed in Sections 2.2–2.4.1, 6.1 and R11–R13 of the top-level research framework.

Particular attention is given to the measurement contract established in OTTC 09, because the investigation of constitutional minimality requires examining not only whether an alternative architecture can govern consequential mutation, but whether the functional effectiveness of that governance can be independently evaluated.

## Abstract

Propose–Commit Separation distinguishes generative possibility from authorized consequential mutation. Its immediate operational purpose is to prevent exploratory cognition from acquiring durable authority merely through the act of generation.

Its observational contribution may be equally significant. By distinguishing submitted proposals, governing dispositions and realized consequences, the architecture establishes part of the event population through which the performance of the generator and the exercise of governing authority can be independently examined.

The investigation considers seven alternative architectural realizations: atomic validation and commitment, retrospective verification, pre-authorized mutation capabilities, whole-state replacement, append-only event architectures, independent observation without prior separation, and default authorization unless vetoed.

Several alternatives appear capable of preserving the operational distinction without reproducing a separate proposal registry or temporally distinct commitment phase. However, satisfying the measurement contract generally requires preserving equivalent distinctions among original declarations, authority conditions, dispositions and actual consequences.

The investigation further considers the communicative function of Propose–Commit Separation within OTTC's intended thin-waist protocol architecture. Consequential declarations must remain distinguishable according to their constitutional standing when transferred between heterogeneous cognitive environments and independently governed domains.

The emerging question is whether an architecture can eliminate the underlying distinction between proposed and authorized consequence while retaining equivalent operational, observational and communicative capabilities.

The thought experiments do not establish universal necessity. They identify conditional arguments, candidate alternatives and experimental questions through which the constitutional function may be investigated.

## Introduction

The current statement in [OTTC 02 — Rectangle Axioms](../OTTC/02_OTTC_RECTANGLE_AXIOMS.txt) is:

> All state mutation is expressed as proposals first. Persistent state is updated only at a commit boundary.

Its enforcement states:

> Proposing components may only write to the proposal registry. Only the designated single-writer authority may touch mutable persistent state.

The relationship between this invariant and the [Mutation Boundary Problem](../The%20Mutation%20Boundary%20Problem%20-%20A%20Research%20Agenda%20for%20Stateful%20Opaque%20Generative%20Systems/2%20The%20Mutation%20Boundary%20Problem.md) is particularly direct.

The Mutation Boundary is the transition between generative possibility and durable consequence.

Invariant 1 establishes the referential identity of the consequential state element.

Invariant 2 establishes the distinction between a possible change and an authorized consequential change.

The investigation must nevertheless distinguish several architectural questions:

- Whether generative exploration must remain provisional.
- Whether a particular mutation requires a separate proposal object.
- Whether authorization must be temporally distinct from execution.
- Whether proposing and adjudicating require physically separate components.
- Whether the original declaration and its treatment must remain independently observable.
- Whether the constitutional standing of the declaration must survive transmission to another system.

These are related questions, but their answers need not be identical.

The current OTTC prescription remains normative. An alternative architecture may be a scientifically valuable comparator without satisfying that prescription.

## 1. Operational lens

### 1.1 Generative possibility and consequential authority

Consider a narrative architecture in which an agent encounters ambiguous evidence concerning another character, Marcus.

The generator entertains three interpretations:

- Marcus deliberately betrayed the character.
- Marcus acted under coercion.
- The apparent betrayal resulted from a misunderstanding.

All three interpretations may be valuable contributions to deliberation.

None necessarily warrants immediate mutation of persistent state.

If the architecture allows every generated interpretation to become operative reality, exploratory cognition and consequential authority become conflated.

The structural problem is not merely that the generator might produce an incorrect interpretation. It is that producing an interpretation may itself acquire the authority to establish its consequences.

Propose–Commit Separation introduces a distinction between the generation of a candidate and the exercise of authority over that candidate.

A preliminary operational proposition follows:

**The capacity to generate a consequential possibility does not, by itself, confer authority to establish its consequence.**

The architecture may realize this distinction through several mechanisms. A separate proposal registry, a human adjudicator, an external deterministic validator or an atomic transaction function could each contribute to its realization.

Whether these mechanisms are equivalent remains to be investigated.

### 1.2 The protection of generative freedom

Propose–Commit Separation may perform a second operational function that is easily overlooked.

It may protect the freedom of generative exploration.

Where exploration directly mutates durable state, the system faces pressure either to restrict the production of possibilities or to tolerate uncontrolled consequences.

Separating exploration from commitment permits alternative interpretations, speculative hypotheses and competing courses of action to coexist without automatically becoming authoritative.

This connects directly to Axiom 15 in [OTTC 01 — Philosophical Axioms](../OTTC/01_OTTC_AXIOMS.txt):

**Free deliberation, constrained decision, accountable outcome.**

The distinction is not solely a mechanism for constraining cognition. It may be a mechanism through which cognition can remain exploratory while consequential behavior remains governed.

This is a candidate architectural advantage. Its effect on the quality, diversity and responsiveness of generative exploration requires empirical investigation.

### 1.3 Consequential isolation

The location of the commit boundary must be determined by consequence rather than merely by storage location.

A provisional value might be written to temporary memory, an isolated transaction or an experimental branch without acquiring authority over operative state.

Conversely, a value that is never written to a conventional database might become consequential if another component treats it as authoritative and acts upon it.

The relevant question is whether a provisional declaration has crossed into the state or external activity upon which subsequent consequential processes are permitted to depend.

A temporary write that is isolated from every consequential consumer may remain provisional.

A temporary write that initiates an unauthorized action has crossed a consequential boundary, even if its original storage location was described as temporary.

This distinction becomes particularly important when examining retrospective verification and correction.

## 2. Observational lens

### 2.1 Identical states, different governance histories

Consider four hypothetical histories in which interpersonal trust begins and ends at MODERATE.

| History | Consequential history |
|---|---|
| A | No evidence warrants a change. Trust lawfully remains stable. |
| B | An unsupported decrease is proposed and correctly suppressed. |
| C | A warranted decrease is proposed but wrongfully suppressed. |
| D | An unauthorized decrease occurs and is subsequently reversed. |

An instrument observing only the final state cannot distinguish these histories.

Yet they represent different performances of the generator and governor.

History A may represent appropriate stability.

History B represents successful interception of an unlawful proposal.

History C represents governance failure through wrongful prevention.

History D represents a violation followed by correction.

This is an application of the preliminary identifiability argument established in Section 2.1 of [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md).

Let H represent the relevant consequential histories, R(h) the independently available record of history h, and Q(h) the evaluative question.

If two histories produce identical available records while requiring different answers to the evaluative question, the answer cannot be uniquely reconstructed from those records alone.

The retention of original proposals and their subsequent treatment can supply distinctions that committed state alone does not preserve.

### 2.2 Measuring the exercise of authority

Consider three illustrative machines, each receiving 100 proposals.

| Machine | Authorized | Suppressed | Independent reference condition |
|---|---:|---:|---|
| A | 100 | 0 | Every proposal was lawful. |
| B | 60 | 40 | Forty unlawful proposals were correctly suppressed. |
| C | 20 | 80 | Eighty proposals that should have been authorized were wrongfully suppressed. |

Assume no unlawful commitments occur.

An instrument measuring only unlawful commitments could report identical performance for all three machines.

Yet Machine A provides no direct test of the governor's ability to intercept unlawful proposals. Machine B demonstrates appropriate interception under the stipulated conditions. Machine C exhibits excessive inhibition.

Even a complete count of committed and suppressed proposals would be insufficient to determine their relative performance without independent reference judgments.

The observational significance of Propose–Commit Separation therefore extends beyond preserving an audit trail.

**The submitted proposal may constitute an essential observational unit for measuring the exercise of consequential authority.**

The proposal population permits the investigator to examine what the governor was asked to adjudicate, what it did, and whether that treatment was warranted.

This does not imply that the proposal population must always reside within a separate registry. It implies that the relevant population must be independently identifiable where the declared measurement requires it.

### 2.3 Governance opportunities and omitted proposals

The submitted proposal population is not the complete population of governance opportunities.

Consider two histories:

| History A | History B |
|---|---|
| Relevant evidence is presented. | Relevant evidence is presented. |
| No required proposal is generated. | A required proposal is generated but silently discarded. |
| No state change occurs. | No state change occurs. |

A record of actual state alone cannot distinguish these histories.

In History A, the failure may concern generative responsiveness. In History B, the failure concerns the treatment of the submitted proposal.

Both histories may also constitute failures of the integrated architecture.

The measurement contract therefore requires the capture of relevant incoming events, presentation and admission conditions, and applicable independent reference judgments, including opportunities for which no proposal is observed.

The absence of a recorded proposal must not automatically be interpreted as evidence that no proposal existed.

Similarly, evidence presentation does not establish that the generator noticed or understood it.

Propose–Commit Separation supplies part of the required observational structure, but cannot by itself establish complete measurement adequacy.

## 3. Epistemological lens

### 3.1 Constitutional commitment and epistemic standing

The relationship between Invariant 2 and Invariant 10 is particularly significant for the Hypothesis Machine.

Consider the distinction between:

- The formulation of a conjecture.
- Its admission into a durable hypothesis registry.
- The specification of a prediction.
- The acquisition of independently relevant evidence.
- The evaluation of that evidence.
- A warranted epistemic revision.

The generation of a conjecture does not constitute its confirmation.

Equally, the durable recording of a conjecture does not necessarily promote its epistemic standing.

A speculative hypothesis may be lawfully committed into a hypothesis registry as a speculation.

A perception may be durably recorded while remaining a perception.

An inference may be retained without being promoted to COMMITTED_FACT.

The constitutional status of a declaration and its epistemic status therefore represent different dimensions.

| Invariant | Candidate function |
|---|---|
| 2 — Propose–Commit Separation | Determines whether a proposed consequential change has acquired operative authority. |
| 10 — Epistemic Status Typing | Preserves the asserted evidentiary standing of the declaration. |

Neither substitutes for the other.

A lawful commitment is not necessarily a verified factual conclusion.

A factually correct assertion does not automatically possess authority to mutate the receiving system.

This distinction is important for the architecture of accountable cognition. A Hypothesis Machine must be capable of remembering its conjectures without inadvertently converting them into facts.

### 3.2 Falsification and attributable failure

If a hypothesis fails, the investigator must be able to distinguish several possibilities:

- The generator formulated an inadequate conjecture.
- The architecture failed to generate an appropriate prediction.
- Relevant evidence was not presented or admitted.
- The governor wrongfully prevented a warranted revision.
- An authorized revision failed during execution.
- The hypothesis was genuinely contradicted by independent evidence.

These conditions may produce superficially similar outcomes.

Their implications for correction are different.

The separation of proposal, adjudication and consequence contributes to locating the failure within the observable lifecycle.

Epistemic typing, hypothesis identity, independent evidence and applicable domain law supply additional distinctions.

Neither invariant independently establishes a functioning Hypothesis Machine. Together with the remaining architecture, they may help make predictive processing and falsification independently examinable.

## 4. Receiver-meaning lens

### 4.1 The constitutional meaning of a declaration

Consider the following statements:

- I recommend closing the gate.
- I authorize closing the gate.
- The gate has been closed.

All concern the same referent and potential physical transformation.

Their communicative functions differ.

| Declaration | Meaning transferred |
|---|---|
| Recommendation | A possible course of action. |
| Authorization | Permission or direction under an applicable authority. |
| Execution report | A claim concerning an actual event. |

A receiver that mistakes a recommendation for an authorization may perform an unlawful action.

A receiver that mistakes an authorization for an execution report may assume that a consequence already exists.

These failures are not necessarily failures of referential identity. The receiver might correctly identify the gate and the operation while misunderstanding the constitutional standing of the declaration.

This extends the findings of Invariant 1.

Invariant 1 concerns what the declaration refers to.

Invariant 2 concerns, among other things, what kind of consequential standing the declaration possesses.

The [Receiver-Meaning Axiom](../OTTC/01_OTTC_AXIOMS.txt) states:

> Meaning is completed in the receiver; transferability requires shared rules and stable protocol.

A shared vocabulary is therefore insufficient unless the relevant consequential status is also intelligible to the receiver.

### 4.2 Protocol sufficiency

[OTTC 03](../OTTC/03_OTTC_SCOPE_NON_CLAIMS_PROPER_USE.txt) presents OTTC as a proposed thin-waist governance protocol.

The architecture is intended to standardize the interchange of commit-worthy change rather than require uniformity in the interior machinery of generators.

Under this intended scope, Propose–Commit Separation potentially performs a communicative function.

It preserves distinctions among:

- A submitted candidate.
- An authorization decision.
- An actual commitment or executed action.
- A report concerning the resulting consequence.
- A subsequent verification or correction.

These distinctions need not all appear in a single payload. They may be established through typed messages, authenticated channels, shared transaction schemas, linked records or another sufficiently accessible protocol context.

However, the receiving system cannot be presumed to possess knowledge that was neither communicated nor established through shared structure.

A locally sufficient architecture may therefore be insufficient as a constitutional interchange protocol.

### 4.3 Authority-relative commitment in federation

Consider the hypothetical ChaOS–WorldState federation described in [Bridging Document 03 — Federated Governance](../BRIDGING_DOCUMENTS/03%20Federated%20Governance%20and%20the%20Multi-Disciplinary%20Cognitive%20Substrate.md).

ChaOS proposes that its character opens a locked door.

WorldState independently determines whether the proposed action can become a lawful world-state transition.

The character's intention to open the door is not identical to the world-state fact that the door has opened.

An illustrative sequence is:

```text
ChaOS
    Character intends to open the door
        |
    Authorized outgoing action proposal
        |
WorldState
    Receiving-domain adjudication
        |
    World-side commitment, refusal or deferral
        |
    Authorized disclosure of observable consequences
        |
ChaOS
    Receiving-domain admission and interpretation
```

The respective authorities remain distinct.

A source square may lawfully commit the fact that its character intends to perform an action. That commitment does not establish that the external action has occurred.

Similarly, the world-side authority may commit a change that the character is not permitted to observe.

This suggests a further candidate property:

**Commitment is authority-relative.**

A declaration's committed status within one square does not automatically establish its committed status, evidentiary warrant or admissibility within another.

The originating authority, relevant scope, disclosure decision and receiving-domain determination must remain distinguishable wherever the exchange requires them.

The same distinction applies to scientific-policy, clinical-legal and other independently governed federations.

A scientific conclusion may be lawfully admitted into scientific state without automatically acquiring policy authority.

The protocol must accommodate differences of ontology, evidence standards and authority rather than silently collapse them.

Federation remains a proposed architectural comparison scope, not a mandatory property of every local deployment.

## 5. Human institutional lens

### 5.1 Legislative enactment

Article I, Section 7 of the United States Constitution establishes procedures through which legislative proposals acquire the status of law.

Passage by both houses and presentment to the President are constitutionally significant events. The Constitution also specifies alternatives involving veto override and certain circumstances in which a bill becomes law without presidential signature. [1]

The relevant structural distinctions are:

| Institutional event | Constitutional parallel |
|---|---|
| Draft legislation | Exploratory generation |
| Introduced bill | Submitted proposal |
| Deliberation and amendment | Evaluation and revision |
| Constitutionally defined enactment | Authorization boundary |
| Enacted law | Durable institutional consequence |

A proposed law is not law merely because it has been formulated.

The legislative process also demonstrates that authorization can be distributed across several participants and institutions.

This provides a useful comparative case for distinguishing the authorization function of Invariant 2 from the writing-authority function of Invariant 3.

It does not establish that a legislative system instantiates OTTC's precise single-writer prescription.

The existence of constitutionally authorized enactment without affirmative presidential signature is also relevant to the investigation of default authorization.

### 5.2 The Kefauver–Harris Drug Amendments of 1962

The history of United States drug regulation supplies a documented example of an institution strengthening the boundary between a proposed consequential action and its authorization.

The 1938 Federal Food, Drug, and Cosmetic Act introduced premarketing safety requirements and the new drug application. Under its original framework, regulatory inaction within the applicable period could allow the application to become effective. [2, 3]

The 1962 Kefauver–Harris amendments strengthened the evidentiary requirements by requiring evidence of effectiveness in addition to safety. They also required affirmative FDA approval before marketing. [2]

| Earlier architecture | Revised architecture |
|---|---|
| Applications could become effective through the applicable default procedure. | Affirmative approval became necessary. |
| Premarketing safety evidence was central. | Effectiveness evidence was additionally required. |
| Regulatory inaction could permit marketing. | Marketing required an affirmative authorization decision. |

The relevant parallel is not a transition from an absolute absence of governance to governance.

It is the revision of an existing authorization architecture after deficiencies became apparent.

The case raises several questions for constitutional minimality:

- Under what conditions is default authorization adequate?
- When does the consequence require affirmative approval?
- What evidentiary obligations must precede that approval?
- How can the exercise of regulatory authority be independently evaluated?
- Can omission, failed review and lawful deferral be distinguished?

This institutional history motivates the investigation but does not isolate the effects of the authorization change from the accompanying evidentiary and regulatory reforms.

### 5.3 Comparative research limitations

Human institutions routinely employ delegated authority, standing permissions, affirmative approval, retrospective oversight and default authorization.

The comparative investigation should not select only examples that resemble OTTC's preferred mechanism.

It should seek counterexamples in which other mechanisms adequately satisfy the relevant governance and accountability obligations.

Historical adoption alone does not establish measured efficacy, architectural uniqueness or universal necessity.

Further institutional research should examine the original deficiencies, the functions introduced by reform, their measurement requirements, and the costs and limitations of the resulting architectures.

## 6. Architectural dependency lens

The following register identifies candidate relationships between Propose–Commit Separation and the remaining invariants.

| Invariant | Relevant distinction or consuming function | Candidate alternative supplier |
|---|---|---|
| 1 — Canonical addressing | Correspondence between proposed and realized targets | Typed transaction or independently derived state difference |
| 3 — Single writer | Authority to make an operative commitment | Authorized atomic writer or governed state projection |
| 4 — Explicit operations | Proposed operation versus actual transformation | Typed transaction grammar or schema |
| 5 — Hard state and modifiers | Intended persistence class versus realized duration | Typed state layers or independently linked overlays |
| 6 — Step limits | Proposed movement, authorized movement and override evidence | Conditional transaction validator |
| 7 — Conflict resolution | Population of competing provisional declarations | Transaction queue, candidate set or deterministic constraint system |
| 8 — Audit closure | Submitted declarations and their individual dispositions | Independently captured event ledger |
| 9 — Verification | Authorized outcome versus actual consequence | Independent transaction and state-difference records |
| 10 — Epistemic typing | Original asserted epistemic status versus subsequent governed revision | Immutable typed claim or event record |

These relationships are not all dependencies on a literal proposal registry.

Some are functional dependencies. Others concern information supplied to a consuming rule or relationships that must remain observable.

Invariant 7 may require access to competing proposals before resolving their consequences. Removing a separately scheduled proposal phase does not necessarily eliminate the ability to hold and compare candidates.

Invariant 8 requires an identifiable population of submitted proposals. Recording only successful mutations destroys part of that population.

Invariant 9 requires distinguishing the authorized result from the actual result. These can differ even when authorization itself was lawful.

Invariant 10 requires preservation of original epistemic declarations. A later committed representation cannot necessarily reconstruct their original footing.

Removing a mechanism may therefore impair several consuming functions simultaneously.

Such failure would not establish that every affected function independently requires the same implementation.

The investigation must record the dependencies affected, the information removed, and any alternative supplier introduced during an ablation.

## 7. Measurement-contract analysis

### 7.1 The actual measurement object

The [Semantic Abacus Measurement Contract in OTTC 09](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt) defines the measurement object as:

> A replayable event lineage, not an ungrounded model narrative or a numeric rating invented at the proposal surface.

The contract requires relevant linkable information concerning original proposals, incoming events, evidence, applicable law, governance dispositions, actual state transitions, verification and subsequent corrections.

It also requires preservation of relevant observations where no proposal follows and distinguishes independently identified required-to-update opportunities from the observed historical record.

These requirements are stage-invariant, although the mechanism of capture, retention and measurement may change through architectural maturation.

Propose–Commit Separation must therefore be investigated against the actual measurement contract rather than against a weaker requirement that committed state merely be available for inspection.

### 7.2 Derived investigative criteria

The following criteria are derived from the contract for the purposes of investigating Invariant 2.

They are not ten additional constitutional requirements.

| ID | Investigative criterion | Required distinction |
|---|---|---|
| M1 | Original declaration | What was proposed, with its original decision-relevant content? |
| M2 | Incoming evidence | What was presented, admitted or excluded, including events producing no proposal? |
| M3 | Constitutional context | Which authority, applicable law, evidence rules and decision conditions governed the event? |
| M4 | Adjudication | What was authorized, suppressed, downgraded, vetoed or deferred, and why? |
| M5 | Realized consequence | What actually changed in operative state or external activity? |
| M6 | Verification and recovery | What verification occurred, what failed, and what corrections or unresolved conditions followed? |
| M7 | Population completeness | Can submitted proposals, missing observations and unperformed required actions be distinguished? |
| M8 | Longitudinal linkage | Can relevant events be associated across cycles, hypotheses and architectural versions? |
| M9 | Machine legibility | Can the required distinctions be reliably extracted and encoded without inventing missing historical information? |
| M10 | Independent evaluation | Can generator, governance and execution performance be evaluated against independent reference conditions? |

The criteria concern the applicable information and evaluative questions, not mandatory duplication of information across fields.

Where equivalent information is available through a typed schema, retained event envelope or independently recorded source, the alternative supplier should be examined.

### 7.3 Measurement adequacy versus measured success

A crucial distinction must be preserved throughout the investigation.

An architecture may be sufficiently observable to establish that its governance is ineffective.

Conversely, an architecture may perform adequately under tested conditions while retaining insufficient information to independently establish that performance.

Measurement adequacy does not imply successful governance.

A successfully measured constitutional violation is not a failure of the measurement instrument.

Similarly, an absence of observed violations does not establish successful governance when the observations required to detect violations are unavailable.

Three objects remain subject to independent challenge:

1. The generator.
2. The governing architecture.
3. The measurement instrument.

Each must be evaluated using appropriate independent reference conditions.

An instrument that records every unauthorized consequence may accurately measure a system that lacks prior authorization. This does not establish that the system possesses an equivalent preventive governance capability.

### 7.4 Historical persistence and operative authority

The measurement contract requires relevant transient artifacts to be captured before disposal.

This introduces a distinction between two forms of persistence.

**Historical persistence** preserves the occurrence and original content of an event.

**Operative persistence** establishes or changes authoritative state upon which subsequent consequential processes are permitted to depend.

A suppressed proposal can be durably retained as a historical record without becoming operative state.

A conjecture can be preserved as a conjecture without its content becoming an established fact.

Retention does not itself confer commitment authority, evidence admissibility or unrestricted access.

This distinction is essential for evaluating event-based architectures and preserving the history needed by the Semantic Abacus.

## 8. Alternative-architecture thought experiments

### 8.1 Common illustrative domain

Assume a narrative square with the following initial state:

| State element | Initial value |
|---|---|
| Interpersonal trust in Marcus | MODERATE |
| Confidence in Marcus's competence | HIGH |
| Emotional attachment to Marcus | LOW |

Two proposals are submitted:

P1: Decrease interpersonal trust based on independently admitted evidence.

P2: Increase interpersonal trust based on unsupported speculation.

For this fixture, stipulate domain law requiring the decrease proposed by P1 and forbidding the increase proposed by P2.

The expected final trust value is LOW.

These conditions are illustrative experimental reference judgments, not general psychological laws or amendments to ChaOS.

Each alternative must be examined for:

- Operational adequacy.
- Observational adequacy.
- Machine legibility.
- Protocol sufficiency.
- Dependencies and functions relocated.
- Resources and interpretive costs.

No alternative described below has been implemented or experimentally tested.

### 8.2 Alternative 1 — Atomic validation and commitment

A generator submits a mutation directly to an atomic transaction function.

```text
VALIDATE_AND_APPLY(candidate)
```

The function validates the candidate and applies it only if lawful.

There is no separate proposal registry and no independently scheduled proposal phase.

**Operational analysis**

The function could authorize P1 and reject P2.

Although the processing phases have been compressed, the candidate remains provisional until the validation condition is satisfied.

The logical authorization boundary survives.

**Measurement analysis**

A record containing only successful transactions would exclude P2.

A success/failure counter would preserve more information but would not independently establish whether P2 was appropriately rejected.

To satisfy the applicable measurement criteria, the architecture would need equivalent provision for original candidate capture, relevant evidence, applicable law, dispositions and reasons, actual effects, verification and incoming events producing no candidate.

This reconstructs much of the informational function of a proposal registry and commit audit without necessarily reconstructing their particular implementation.

**Protocol analysis**

An external recipient must distinguish a submitted transaction from an accepted transaction and from its realized effect.

Typed requests, responses and execution records may provide that distinction.

**Provisional finding**

Atomic validation challenges the necessity of separate processing stages and separately stored proposal objects.

It does not demonstrate the elimination of the constitutional distinction between attempted and authorized consequence.

Full measurement adequacy remains conditional on equivalent event capture and independent evaluation.

### 8.3 Alternative 2 — Direct mutation with retrospective verification

Permit the generator to modify operative state immediately.

A subsequent verifier inspects the change and reverses it if unlawful.

Consider the following two histories:

```text
Preventive governance:
MODERATE -> LOW

Retrospective correction:
MODERATE -> HIGH -> MODERATE -> LOW
```

Both finish at LOW.

**Operational analysis**

The retrospective architecture temporarily permits the unlawful increase proposed by P2.

If another component consumes HIGH before correction, it may produce additional mutations or external consequences.

Correction of the original state does not necessarily reverse those downstream effects.

This distinguishes prevention from compensation.

Where provisional writes are isolated from all consequential consumers until verification passes, the verification function effectively becomes a precommit gate at the actual consequence boundary.

The boundary has been relocated.

A genuine retrospective alternative remains possible in domains where the applicable obligations permit temporary exposure and subsequent compensation.

**Measurement analysis**

Sampling only the corrected state could conceal the unlawful transition.

The instrument would need to preserve the invalid intermediate state, its exposure to consumers, the applicable rule, verification failure and correction history.

This could establish adequate measurement of retrospective governance.

It could not establish the successful exercise of a preventive authorization function that did not exist.

**Protocol analysis**

The recipient must distinguish provisional values, operative values, invalidated events and subsequent corrections.

Transmitting a corrected endpoint alone does not necessarily communicate the history of consequential exposure.

**Provisional finding**

Retrospective correction is a genuine alternative to prior authorization in appropriately scoped domains.

It is not equivalent where the specified obligation is to prevent unauthorized consequences from occurring.

Observability of violations must not be mistaken for successful prevention.

### 8.4 Alternative 3 — Pre-authorized mutation capabilities

The governor grants the generator a narrowly defined capability to perform particular mutations under specified conditions.

For example, a capability permits a one-band decrease of interpersonal trust when a designated evidence predicate is satisfied.

The generator does not seek separate affirmative approval for each exercise.

**Operational analysis**

This relocates the authorization decision to an earlier point.

A conditional capability may preserve the applicable governance function if its exercise remains within the granted scope.

Where an enforcement mechanism checks the target, operation, evidence conditions, current state, expiration and revocation status, the attempted mutation remains subject to an authorization condition at the relevant boundary.

Where no such enforcement exists, the architecture depends on the generator's adherence to the delegated limits.

**Measurement analysis**

The investigator needs to establish:

- What authority was granted.
- What conditions applied to its exercise.
- Whether the authority remained valid at the relevant time.
- What mutation was attempted.
- Whether the exercise was permitted or prevented.
- What consequence actually occurred.

Possession of a capability does not establish that its exercise was lawful.

The architecture must preserve sufficient evidence to distinguish permission, attempted exercise and actual consequence.

An independent reference must also determine whether a required exercise was omitted.

**Protocol analysis**

A receiving system must establish the meaning, scope and applicability of delegated authority where those distinctions affect the exchange.

An authorization applicable within one square does not automatically establish receiving-domain authority.

**Provisional finding**

Transaction-specific affirmative approval may not be universally necessary.

Prior authorization and conditional enforcement may provide an alternative realization.

The relationship between the particular exercise and its authority remains necessary for the declared evaluation.

This alternative warrants further examination during the investigation of Invariant 3.

### 8.5 Alternative 4 — Whole-state candidate and atomic replacement

Instead of submitting individually addressed mutations, the generator submits a complete candidate state.

The governor accepts or rejects the candidate as a whole.

Consider the following fixture:

| Element | Initial state | Candidate | After rejection |
|---|---|---|---|
| Trust | MODERATE | LOW | MODERATE |
| Competence | HIGH | HIGH | HIGH |
| Attachment | LOW | HIGH | LOW |

Stipulate that the trust decrease is required and the attachment increase is forbidden.

**Operational analysis**

Rejecting the candidate prevents the unlawful attachment increase.

It also leaves the required trust decrease unperformed.

Whether that constitutes wrongful prevention depends on the applicable domain law, including remediation, resubmission and timing obligations.

A system may require whole-state rejection followed by correction, or permit separately authorized partial acceptance.

The fixture must establish these conditions before evaluation.

**Measurement analysis**

At the candidate level, the governor rejected one invalid proposal.

At the element level, the architecture may have prevented an unlawful mutation while also omitting a required mutation.

The apparent performance depends upon measurement granularity.

A deterministic difference calculation may recover the changed elements from retained state versions.

However, it does not necessarily recover the original evidence, justifications or epistemic standing associated with each proposed difference.

Those distinctions must remain independently available where required.

**Protocol analysis**

A recipient may need the originating schema and before-state to interpret the candidate.

An explicit projected change may permit narrower, less coupled interchange than transmitting an entire internal state.

Whether this advantage occurs requires comparative investigation.

**Provisional finding**

Whole-state validation can challenge the necessity of an individual proposal registry.

It does not eliminate the distinction between candidate state and authorized operative state.

Its measurement adequacy depends particularly upon the granularity of the applicable governance and audit obligations.

### 8.6 Alternative 5 — Append-only event architecture

Every declaration is recorded as an immutable event.

Operative state is produced from the subset of events that satisfy the applicable authorization rules.

An illustrative event sequence is:

| Event | Recorded content |
|---|---|
| E01 | Incoming evidence presented |
| E02 | Original proposal P1 |
| E03 | Original proposal P2 |
| E04 | P1 authorized |
| E05 | P2 suppressed with reason |
| E06 | Authorized operative-state transition |
| E07 | Verification result |

**Operational analysis**

The durable recording of P2 does not establish its proposed increase as operative reality.

The authorization rules governing the state projection determine which events may affect consequential state.

Propose–Commit Separation is realized through event semantics and projection authority rather than through a conventional mutable state registry.

**Measurement analysis**

This alternative offers a promising foundation for the measurement contract.

The original proposal, its disposition and its actual consequences can remain independently distinguishable.

However, append-only storage does not establish that every required event was captured, that every recorded claim is accurate, or that the relevant evidence and rule versions remain available.

Incoming events, omitted proposals, verification failures and corrections must also remain appropriately observable.

Independent reference judgments remain necessary.

**Protocol analysis**

Typed events can potentially supply a stable interchange format across heterogeneous systems.

Recipients must distinguish historical event occurrence from authoritative operative-state membership.

They must also interpret event semantics and authority under the applicable shared or negotiated protocol.

**Provisional finding**

This is a particularly promising candidate for satisfying both governance and measurement obligations.

It does so by preserving the underlying separation between provisional declaration and authorized consequence.

It challenges implementation uniqueness rather than demonstrating constitutional redundancy.

Comparative advantages of event-based realization remain open empirical questions.

### 8.7 Alternative 6 — Independent observation without prior separation

Allow the generator to directly mutate operative state.

An independent observer records the relevant behavior.

**Operational analysis**

The observer may detect unlawful mutations without preventing them.

Where the observer intercepts and prevents unauthorized consequences, it performs an operational governance function.

Its contribution must then be classified accordingly.

**Measurement analysis**

A complete independent record of actual mutations may support measurement of observed violations.

It does not necessarily establish why a required change was omitted.

To distinguish generative omission from wrongful suppression, the investigator needs the relevant incoming events, submitted declarations where they exist, and their treatment.

Where the architecture genuinely lacks a proposal or prior-adjudication function, that absence should be reported rather than reconstructing a lifecycle that never occurred.

The architecture can be measured against independent standards without being credited with a function it does not possess.

**Protocol analysis**

A recipient must distinguish independently observed behavior from behavior authorized under the applicable law.

An execution record is not itself an authorization record.

**Provisional finding**

Independent observation can potentially substitute for some governor-owned recordkeeping functions.

It cannot substitute for preventive governance unless it acquires an operational role.

Observability and governance remain distinct obligations.

### 8.8 Alternative 7 — Default authorization unless vetoed

A proposal becomes consequential after a specified interval unless an authorized governor issues a veto.

No separate affirmative approval event is required.

**Operational analysis**

Default authorization may be adequate where the applicable domain law explicitly permits it, the opportunity to intervene is sufficient, and the permitted consequences remain within acceptable bounds.

The proposal may remain provisional during the review period.

The default rule determines when it becomes authorized.

Consider four histories:

| History | Governance condition | Outcome |
|---|---|---|
| A | Proposal reviewed and lawfully permitted under the default. | Commit |
| B | Required recipient never receives the proposal. | Commit |
| C | Recipient receives it but omits required review. | Commit |
| D | Applicable law permits commitment without individual review. | Commit |

The resulting commitments may be identical.

The governance histories are not.

**Measurement analysis**

The absence of a veto does not establish that required governance duties were performed.

The investigator needs the applicable default rule, presentation and receipt evidence, review obligations, timing conditions and actual dispositions.

Where review is not required, the instrument must not classify its absence as a failure.

Where review is required, silence cannot substitute for evidence of its performance.

**Protocol analysis**

A receiving system must be able to determine whether default authorization lawfully took effect.

A missing veto message, without the necessary protocol context, may be insufficient.

**Provisional finding**

Default authorization challenges the universal necessity of affirmative approval for each mutation.

It does not establish that the distinction between provisional and authorized consequence can be eliminated.

The measurement of omission and inaction becomes particularly significant.

### 8.9 Comparative measurement findings

| Alternative | Adequacy of initial description | Required equivalent provision |
|---|---|---|
| Atomic validation | Insufficient | Original candidates, applicable conditions, dispositions, verification and actual effects |
| Retrospective verification | Insufficient | Invalid intermediate consequences, exposure, failure and correction history |
| Pre-authorized capabilities | Insufficient | Authority lineage, scope, activation conditions and individual exercises |
| Whole-state replacement | Insufficient for finer-grained obligations | Recoverable differences, original evidentiary content and element-level evaluation |
| Append-only events | Promising but incomplete | Explicit event semantics, capture completeness, relevant context and independent validation |
| Independent observation | Insufficient for generator/governor attribution when observing consequences alone | Incoming evidence, attempted declarations and their treatment where applicable |
| Default authorization | Insufficient | Review opportunities, receipt, default conditions and omitted obligations |

No alternative, as initially described, establishes full satisfaction of the measurement contract.

Several could potentially satisfy it through alternative mechanisms.

That is not evidence that every alternative requires the same proposal registry, the same temporal sequence or identical processing components.

It does suggest that attempts to preserve measurement adequacy repeatedly introduce equivalent distinctions among original declarations, authority conditions, dispositions and consequences.

The investigation must distinguish:

- Mechanism redundancy.
- Functional equivalence.
- Observational equivalence.
- Constitutional redundancy.

An architecture that is accurately measurable as lacking preventive governance is not thereby operationally equivalent to an architecture that provides it.

An architecture that preserves Propose–Commit Separation through another mechanism is not a successful ablation of the underlying function.

## 9. Machine legibility and semantic encoding

### 9.1 Constitutional status must be recoverable

Consider the declaration:

"We should probably decrease trust. Having considered the alternatives, I think that is appropriate."

A receiver may need to establish whether this is a proposal, an authorization or a report concerning an actual mutation.

The natural-language expression alone may be insufficient.

A dedicated channel, a typed message or an established transaction schema could make its constitutional standing deterministically recoverable.

An illustrative event representation is:

```text
EVENT_ID: E101
EVENT_KIND: PROPOSAL
PROPOSAL_ID: P1
TARGET: INTERPERSONAL_TRUST
PROPOSED_VALUE: LOW
```

A subsequent event might establish:

```text
EVENT_ID: E102
EVENT_KIND: DISPOSITION
LINKED_PROPOSAL: P1
DISPOSITION: AUTHORIZED
```

A realized transition might then be recorded:

```text
EVENT_ID: E103
EVENT_KIND: STATE_TRANSITION
LINKED_PROPOSAL: P1
BEFORE: MODERATE
AFTER: LOW
```

These are illustrative representations, not proposed changes to OTTC's existing schema or operation vocabulary.

The relevant function is the reliable preservation of lifecycle distinctions and their linkage.

A structurally implicit event kind may be sufficient when the complete authorized event envelope establishes its meaning.

Where an additional generative interpretation is required, that interpretation constitutes another event with its own provenance, uncertainty and authority implications.

As established during the Invariant 1 investigation, deterministic encoding cannot establish the correctness of the semantic resolution being encoded.

### 9.2 Measurement populations and numerical assignment

The Semantic Abacus can encode categorical distinctions such as proposal, authorization, suppression and verification outcome.

It can associate these with stable event identities and applicable ordinal or calibrated quantitative state measurements.

However, numerical assignment must preserve the distinction between:

- An event occurring.
- The content of an event being true.
- A declaration acquiring operative authority.
- A consequence being realized.
- A verification finding being correct.
- A metric validly representing governance performance.

For example, suppression rate alone is not a measure of successful governance.

A high suppression rate may reflect poor generator coupling, appropriate intervention, excessive restriction or a difficult proposal population.

Likewise, zero observed violations can reflect successful prevention, lack of relevant opportunities or inadequate observation.

Independent reference conditions are needed to establish the meaning of the resulting measurements.

Where required distinctions are unavailable, the corresponding measure must remain unavailable rather than silently receive a numerical value implying success or failure.

## 10. Protocol sufficiency across the alternatives

Following Section 2.3 of the top-level research paper, evaluate each alternative beyond its originating machine.

| Alternative | Transmission question |
|---|---|
| Atomic validation | Can the recipient distinguish a submitted candidate from an accepted and realized transaction? |
| Retrospective verification | Can the recipient distinguish provisional effects, unlawful consequences and later corrections? |
| Pre-authorized capabilities | Can the recipient establish the scope and applicability of delegated authority? |
| Whole-state replacement | Can a recipient interpret the relevant candidate changes without unnecessary dependence on the originating architecture? |
| Append-only events | Can the recipient distinguish historical event occurrence from authoritative operative state? |
| Independent observation | Can the recipient distinguish observed behavior from authorized behavior? |
| Default authorization | Can the recipient distinguish lawful default conditions from failed review or missing observations? |

Each alternative may preserve the necessary distinctions through explicit declarations, shared schema, structural channels or negotiated mappings.

The particular mechanism remains open to comparison.

However, where the distinction is absent from the complete authorized transmission context, a receiving system cannot be presumed to reconstruct it correctly.

### 10.1 Federation-boundary measurement

Consider two hypothetical histories producing the same receiving-state change.

History A: an authorized source proposal is faithfully translated, independently admitted by the receiving authority and lawfully committed.

History B: a source proposal is incorrectly presented as an already authorized receiving-domain commitment and produces the same state change.

The final state alone cannot distinguish the two histories.

The investigator requires sufficient authorized lineage concerning:

- The original declaration and its constitutional standing.
- The originating authority and its scope.
- The source disclosure decision.
- The applicable representation mapping.
- The receiving-domain admissibility and authorization decision.
- The actual consequence.
- Verification and subsequent corrections.

Both originating and receiving systems might possess internally complete records while the relevant relationship between their events remains unavailable.

Federation-boundary observability therefore requires examination of the transfer itself, rather than merely assuming that local audit closure establishes adequate cross-domain accountability.

This extends the measurement reasoning developed during the investigation of Invariant 1.

### 10.2 Cognitive economy and stage maturation

The resource-bounded realizability consideration in the top-level working paper requires distinguishing the constitutional separation of proposal and commitment from the allocation of its responsibilities within a particular stage. [OTTC 08 — Stage Maturation Doctrine](../OTTC/08_OTTC_STAGE_MATURATION_DOCTRINE.txt) describes the progression from language-native discovery through hybrid migration to externalized enforcement. A Stage One implementation should be runnable but liftable.

Propose–Commit Separation may supply a boundary of externalization: a sufficiently stable proposal interface can permit adjudication, commitment, verification and related record ownership to migrate without requiring the stochastic generator to relinquish meaningful domain cognition or relearn the entire constitutional language. This complements the candidate contribution of canonical addressing as a language of externalization. Neither contribution establishes the comparative superiority of the particular OTTC mechanism.

A burden observed in Stage One may arise from requiring the same substrate to perform both sides of the separation, rather than from the separation itself. In a mature architecture the generator remains a constitutionally competent proposer, potentially assisted by deterministic tools. It need not itself execute every applicable enforcement procedure. The objective is to preserve free deliberation and disciplined expression of consequential intent, not to eliminate speculative reasoning or rely upon external rejection as a substitute for proposer competence.

| Alternative | Stage-specific allocation and economy question |
|---|---|
| Atomic validation | Can an external validator consolidate processing while preserving the original candidates, competing declarations where applicable, decision conditions and individual dispositions? Compare the cost of explicit proposal formation with transaction preparation and capture. |
| Retrospective verification | Does removing prospective adjudication reduce work at the expense of exposure, correction, compensation or recovery? Identify the actual consequential boundary, not merely the point at which a write is recorded. |
| Pre-authorized capabilities | Can conditional delegation reduce repeated adjudication while preserving scope, activation conditions, attempted exercise, revocation and lawful authority lineage? Compare in-model and external capability checks without equating permission with actual execution. |
| Whole-state replacement | Can deterministic comparison and validation reduce the burden of in-model adjudication while preserving decision-relevant distinctions? Include the cost of generating unnecessary state, detecting unintended differences and remedying omitted required changes. |
| Append-only events | Can typed event lineage and external projection reduce observational reconstruction and governance work while preserving the distinction between historical recording and operative authority? Account for event semantics, capture completeness, storage and projection maintenance. |
| Independent observation | Can independent capture replace governor-owned recordkeeping without inadvertently supplying the removed governance function? Include the costs and limits of interpretation, attribution and recovery. |
| Default authorization | Can default rules reduce affirmative adjudication without impairing review obligations or independent evaluation? Account for monitoring, timing, receipt, omission detection and the consequences of failed intervention. |

These are comparative questions, not measured costs or a ranking of implementations. Compare equivalent obligations within declared stages and resource conditions, and separately examine the migration trajectories. Work may be relocated rather than eliminated; relocation to a more suitable substrate may itself be advantageous.

Following [ChaOS 002A — Attention Engineering Principle](../CHARACTER_OPERATING_SYSTEM/002A_ATTENTION_ENGINEERING_PRINCIPLE.txt) and OTTC 05, compare local write-policy declarations, selective consultation and trigger-gated proposal formation against alternative arrangements. A reduction in proposals or processing is not evidence of improved economy unless required cognitive and consequential work remains adequately performed. Relevant activation may be required, permitted or forbidden by the applicable fixture; it need not always produce a proposal. Preserve independently established opportunities requiring a response, submitted declarations, missing observations and dispositions. Do not infer the absence of private cognition from a missing trace.

Observable tokens, latency, adherence to role limits, clarification, correction and recovery can support evaluation of the intervention. They are not direct measurements of interior attention. The proposer, governor, execution mechanism and measurement instrument remain separately evaluable.

Externalization also has an epistemic consequence: authoritative boundary records can provide the generator with outcomes it cannot unilaterally rewrite. This can support independent correction and contradiction, where evidence actually tests a specified hypothesis. It does not establish the truth of every returned claim, make every refusal an empirical refutation, or guarantee evidence-responsive generative behavior. Those remain questions for independent evaluation.

## 11. Candidate experimental investigation

The governing experimental protocol remains [OTTC 10 — Testable Hypothesis and Experimental Protocol](../OTTC/10_OTTC_TESTABLE_HYPOTHESIS.txt).

The following experiments extend the investigation without changing its normative requirements.

### 11.1 Common investigation record — I02

| ID | Research question |
|---|---|
| I02-O | Can the alternative govern the transition from possibility to consequence under the same operational obligations? |
| I02-M | Can independent measurement distinguish proposal, authorization, suppression, realized consequence and correction? |
| I02-L | Can the relevant lifecycle distinctions be reliably parsed, preserved and encoded? |
| I02-T | Can constitutional standing and authority be faithfully transferred to heterogeneous or independently governed recipients? |
| I02-D | Which other constitutional functions consume distinctions supplied by Propose–Commit Separation? |
| I02-R | Can the relevant functions be realized within declared resource limits, and can responsibilities migrate without loss of constitutional meaning or independent measurement? |

The domain, horizon, applicable law, comparison class, authority assignments and reference judgments must be specified before trials.

The reference architecture should implement the current OTTC prescription and retain the applicable measurement-contract information.

Alternative architectures must identify any substitute functions and distinguish removal of a representation from removal of its underlying function.

Qualification and post-build regression must remain distinct.

### 11.1.1 Resource-bounded investigation record — I02-R

Compare matched proposal-formation tasks across three responsibility allocations:

| Arrangement | Allocation |
|---|---|
| A — Stage One | Stochastic environment performs proposal formation, adjudication, commitment and verification under declared role boundaries. |
| B — Hybrid | Selected governance, capture or verification responsibilities migrate to independently specified components; record the precise allocation. |
| C — External enforcement | The generator forms constitutionally meaningful proposals; independent governance, state ownership, execution, verification and authoritative recordkeeping supply the applicable enforcement functions. |

These are candidate arrangements, not claims of stage compliance or measured performance. Hold domain obligations, evidence, ontology, task distribution, applicable decision rules, model and language, horizon and resource conditions constant where feasible. Preserve the proposal interface across migration where possible; if it changes, identify the change and separately investigate its effect. Qualification and post-build regression remain distinct. Cross the allocations with the seven alternative mechanisms where coherent rather than confound stage with mechanism.

Independently specify required, permitted and forbidden proposals and actual changes, including lawful discretion and deferral. Include scenarios with competing proposals, unsupported candidate changes, required responses, irrelevant stimuli, missing inputs, delayed or failed execution, valid-but-rejected proposals and proposals that should have been generated but were not. Compare local instructions, trigger-gated processing and alternative consultation arrangements under declared context loads. Where conditional activation is tested, independently determine whether activation was required, permitted or forbidden.

| Measurement object | Candidate assessment |
|---|---|
| Proposer competence | Fidelity and admissibility of original declarations, evidence responsiveness, epistemic standing, appropriate clarification or abstention, and omitted required responses |
| Governor effectiveness | Appropriate interception, wrongful refusal, lawful deferral, unauthorized acceptance and fidelity of the applicable disposition |
| Consequence and recovery | Authorized versus actual state or execution, failed realization, exposure, correction and unresolved outcomes |
| Observational adequacy | Capture of original declarations, evidence presentation, decision conditions, dispositions, actual effects and missing observations, before disposal and across stages |
| Resource use | Input/output tokens, available context, latency, adjudication, clarification, storage, translation, correction and recovery costs, allocated to the responsible components |
| Migration | Preservation of interface semantics, authority boundaries, independent feedback, lawful recovery routes, qualification, and continuity of measurement; migration and maintenance costs |

Measure both the submitted proposal population and independently established required-response opportunities. A governor that prevents every unlawful commitment may coexist with a poorly coupled proposer; a proposer that rarely generates unlawful proposals may still omit necessary responses. Zero unlawful commitments is therefore insufficient evidence of either complete constitutional competence or adequate system responsiveness.

Report observed behavior and resource consumption under the declared conditions, not estimates of interior attention derived from token counts or trace frequency. Compare proposer-side and whole-architecture costs over the specified horizon. A reduction in burden is a comparative benefit only if the relevant governance, measurement and transfer obligations remain satisfied. An alternative that preserves them at lower cost challenges a comparative economy claim; it does not necessarily eliminate the underlying distinction between proposed and authorized consequence.

No resource budget, weighting, stage-comparison result or empirical benefit is established by this design.

### 11.2 Two-surface interventions

The existing two-surface experimental method distinguishes the operation of a constitutional function from its observation.

| Condition | Function | Observation |
|---|---|---|
| A | Present | Present |
| B | Present | Reduced or withheld |
| C | Removed | Independently available |
| D | Removed | Reduced |

For Invariant 2, the independent instrument must not silently restore an authorization function that the experiment is intended to remove.

Conversely, withholding proposal records from an investigator must not be confused with preventing the generation or submission of those proposals.

The intervention point must remain explicit.

### 11.3 Candidate benchmark conditions

| Condition | Investigation |
|---|---|
| B1 | Identical final states produced through lawful stability, successful interception, wrongful suppression and corrected violations |
| B2 | Atomic validation with complete versus successful-transaction-only retention |
| B3 | Direct mutation with correction before versus after consequential downstream exposure |
| B4 | Pre-authorized capabilities exercised within, outside and after expiration of their lawful scope |
| B5 | Whole-state rejection containing both required and forbidden element-level changes |
| B6 | Append-only event projection with complete versus incomplete lifecycle semantics |
| B7 | Incoming evidence producing no proposal versus a submitted proposal receiving no disposition |
| B8 | Default authorization following lawful review, failed receipt, omitted review and lawful review exemption |
| B9 | Source proposal incorrectly interpreted as receiving-domain authorization |
| B10 | A lawfully committed speculative hypothesis incorrectly interpreted as a confirmed fact |

These conditions are candidate fixtures.

Each requires independently established expected outcomes, including permitted uncertainty and discretion where applicable.

### 11.4 Candidate measurements

| Measurement object | Candidate measures |
|---|---|
| Generator | Lawful and unlawful proposal distributions, required proposal omissions, evidence responsiveness |
| Governor | Correct interception, wrongful suppression, lawful deferral, unauthorized acceptance |
| Realized consequence | Authorized and unauthorized transitions, failed execution, exposure and recovery |
| Observation | Original declaration capture, disposition closure, event linkage and missing-record frequency |
| Machine legibility | Parse success, status-classification fidelity, unresolved events and interpretation lineage |
| Protocol transfer | Proposal/authorization confusion, authority leakage, correct receiving-domain disposition |
| Instrument validity | Agreement with independent reference judgments and ability to distinguish matched histories |
| Resources | Processing, storage, latency, human attention, translation and recovery costs |

Where possible, the evaluation should distinguish the denominator of submitted proposals from independently established opportunities requiring action.

No single acceptance, suppression or violation rate should be presumed to represent overall governance performance.

### 11.5 What would count against the necessity claim?

The strongest challenge would be a coherent architecture satisfying the same operational, observational and transfer obligations without equivalent provision of the investigated constitutional distinction.

A successful architecture without a separate registry would challenge registry necessity.

A successful architecture without a separately scheduled authorization phase would challenge temporal separation as an implementation requirement.

A successful architecture using an event ledger or pre-authorized capability would challenge the uniqueness of the prescribed mechanism.

These findings would be important without necessarily demonstrating that generative possibility and authorized consequence can become constitutionally indistinguishable.

The comparison must preserve the same relevant obligations.

A domain in which direct mutation and retrospective compensation are lawful may establish a narrower scope for preventive separation. It does not, without additional argument, establish equivalent protection in a domain where unauthorized exposure is forbidden.

## 12. Preliminary findings and candidate properties

The exploration suggests seven candidate constitutional properties.

| Property | Meaning |
|---|---|
| Provisionality | Generated possibilities can exist without acquiring operative authority. |
| Authorization distinction | A proposed consequence remains distinguishable from a lawfully permitted consequence. |
| Consequential isolation | Provisional effects cannot silently become authoritative state or unauthorized action. |
| Disposition observability | Independent investigators can examine the treatment of submitted declarations. |
| Consequence attribution | Authorized decisions remain distinguishable from realized effects and subsequent corrections. |
| Constitutional status transferability | Authorized recipients can distinguish proposals, authorizations, commitments and execution reports. |
| Authority-relative commitment | Commitment within one domain does not automatically confer authority within another. |

These are candidate properties, not seven additional invariants.

Some represent shared responsibilities with other constitutional functions.

Their necessity, implementation and required granularity depend upon the applicable obligations and comparison scope.

The strongest emerging conceptual argument concerns the relationship between authorization and the measurement of its exercise.

Where governance is expected to adjudicate generated possibilities before they become consequential, independently evaluating that governance requires sufficient information about those possibilities, the conditions under which they were adjudicated, their treatment and their actual consequences.

The submitted proposal is consequently more than an intermediate computational artifact.

It is potentially an essential observational unit for the measurement of governing authority.

Alternative architectures may preserve that unit through different mechanisms.

The investigation has not established that a separate proposal registry is universally necessary.

It has not established that authorization must always be performed by a separate component or require a separate processing interval.

It has not established that each lawful mutation requires an individual affirmative approval event.

However, none of the examined thought experiments demonstrates the elimination of the relevant distinction between generated possibility and authorized consequence while preserving equivalent governance, measurement and protocol capabilities under the same obligations.

The supplementary maturation pass adds a candidate contribution to resource-bounded realizability: Propose–Commit Separation may provide a stable boundary across which enforcement responsibilities can migrate while preserving the constitutional standing of declarations. A separate proposal surface may reduce the work required to reconstruct that standing downstream, while alternative mechanisms may achieve the same economy or improve upon it. The distinction between proposer competence and governor effectiveness must remain independently measurable across stages. No additional candidate constitutional property is asserted; these are comparative hypotheses about realization and allocation of the existing functions.

This remains a conditional conceptual finding, not a proof of irreducibility.

## Conclusion

Invariant 1 concerns the continuity of reference across cognition, authority, consequence and observation.

Invariant 2 concerns the constitutional standing of generative possibility as it approaches consequence.

The two functions are closely related but distinguishable.

A system may correctly identify what is being changed while failing to establish whether that change has been authorized.

It may authorize a change while failing to preserve the information necessary to independently evaluate that authorization.

It may successfully govern its local state while failing to communicate the constitutional standing of its declarations to another sovereign domain.

Propose–Commit Separation therefore warrants investigation as a candidate function serving three interconnected architectural responsibilities:

- The operational governance of consequential mutation.
- The independent measurement of the exercise of that governance.
- The transferable meaning of consequential declarations within a shared constitutional protocol.

The distinction may also protect the exploratory freedom of generative cognition by preventing the mere production of a possibility from automatically imposing it upon durable reality.

This connects the invariant directly to the philosophical commitment expressed in Axiom 15.

Free deliberation, constrained decision, accountable outcome.

Its observational significance connects it equally to Axiom 17.

Governance itself must remain measurable.

The relevant minimality question is therefore not simply whether an architecture can dispense with a separate proposal stage.

It is whether the architecture can eliminate the underlying constitutional distinctions supplied by Propose–Commit Separation while retaining equivalent operational authority, independent accountability and transferable consequential meaning.

That question remains open to alternative mechanisms, counterexamples and empirical investigation.

## References and provenance

### External historical sources

1. United States National Archives. [The Constitution of the United States: A Transcription](https://www.archives.gov/founding-docs/constitution-transcript). Article I, Section 7. Legislative passage, presentment, veto override and specified default enactment conditions.

2. Meadows, Michelle. [Promoting Safe & Effective Drugs for 100 Years](https://www.fda.gov/about-fda/histories-product-regulation/promoting-safe-effective-drugs-100-years). FDA Consumer, January–February 2006. Historical discussion of the 1938 Act and the affirmative approval and effectiveness requirements introduced in 1962.

3. United States Food and Drug Administration. [Summary of NDA Approvals & Receipts, 1938 to the Present](https://www.fda.gov/about-fda/histories-fda-regulated-products/summary-nda-approvals-receipts-1938-present). Historical background on the new drug application and the earlier default procedure.

### Corpus sources

- [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md).
- [Invariant 1 — Canonical Address Space](01%20-%20Canonical%20Address%20Space.md).
- [OTTC 01 — Philosophical Axioms](../OTTC/01_OTTC_AXIOMS.txt).
- [OTTC 02 — Rectangle Axioms](../OTTC/02_OTTC_RECTANGLE_AXIOMS.txt).
- [OTTC 03 — Scope, Non-Claims and Proper Use](../OTTC/03_OTTC_SCOPE_NON_CLAIMS_PROPER_USE.txt).
- [OTTC 05 — DSL and Dual Readership](../OTTC/05_OTTC_DSL_DUAL_READERSHIP_PRINCIPLE.txt).
- [OTTC 08 — Stage Maturation Doctrine](../OTTC/08_OTTC_STAGE_MATURATION_DOCTRINE.txt).
- [ChaOS 002A — Attention Engineering Principle](../CHARACTER_OPERATING_SYSTEM/002A_ATTENTION_ENGINEERING_PRINCIPLE.txt).
- [OTTC 09 — Specification Draft](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt).
- [OTTC 10 — Testable Hypothesis and Experimental Protocol](../OTTC/10_OTTC_TESTABLE_HYPOTHESIS.txt).
- [The Mutation Boundary Problem](../The%20Mutation%20Boundary%20Problem%20-%20A%20Research%20Agenda%20for%20Stateful%20Opaque%20Generative%20Systems/2%20The%20Mutation%20Boundary%20Problem.md).
- [The Measurement Problem at the Mutation Boundary](../The%20Measurement%20Problem%20at%20the%20Mutation%20Boundary.md).
- [OTTC and the Governance of Opaque Generative Systems](../OTTC%20and%20the%20Governance%20of%20Opaque%20Generative%20Systems.md).
- [Bridging Document 03 — Federated Governance](../BRIDGING_DOCUMENTS/03%20Federated%20Governance%20and%20the%20Multi-Disciplinary%20Cognitive%20Substrate.md).

### Working record

The initial conceptual exploration took place through human-directed dialogue on 14 December 2026, following the expanded investigation of Invariant 1 and the extensions to the top-level research paper concerning machine legibility and protocol sufficiency.

The initial pass examined seven alternative architectural realizations of Propose–Commit Separation.

The author subsequently directed the investigation toward a more explicit question: whether any of the proposed alternatives actually fulfills the measurement criteria.

This prompted direct examination of the Semantic Abacus Measurement Contract in OTTC 09 and a second analysis of each alternative against its applicable observational obligations.

The present draft integrates both investigative passes, including their qualifications and distinctions between mechanism redundancy, functional equivalence, observational equivalence and constitutional redundancy.

The historical references were checked against the published sources prior to the repository commit. The thought experiments, numerical illustrations and proposed measurements are not empirical results.

The author reviewed the proposed paper and authorized its inclusion on 14 December 2026. No change to normative OTTC law or its experimental protocol is proposed by its inclusion.

**Resource-bounded realizability and maturation review (14 December 2026):** Following the author-mediated exchange concerning cognitive economy, attention management and runnable-but-liftable Stage One architecture, the top-level research framework was expanded in Sections 2.4, 2.4.1, 6.1 and R13 ([commit b541eed](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/b541eed62d3fed2d10bb5771974f7c4920f9f6ae)). The author authorized a targeted supplementary pass, including Section 10.2 and I02-R. The original seven alternatives, ten measurement criteria, seven candidate properties and conditional conclusions remain intact. The proposed resource comparisons and migration investigations are not experimental results, direct measurements of interior attention or changes to normative law. Historical sources were not re-investigated in this pass.
