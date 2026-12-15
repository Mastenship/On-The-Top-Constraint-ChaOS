# Invariant 3 — Single Writer Persistent State

## Constitutional authority integrity and the topology of consequential authority

**Exploration of Individual Invariants · Paper 03 · Revised discussion draft following independent conceptual review · 15 December 2026**

**Status:** Exploratory research contribution. Conditional conceptual arguments, institutional and technical comparisons, alternative architectures, illustrative formal results and proposed experimental investigations. No experimental results, proof of universal irreducibility, or amendment to constitutional law.

Prepared through human-directed dialogue with James J. Huff and two ChatGPT instances, following the investigative framework established in [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md).

This investigation incorporates the six established investigative lenses, the three cross-cutting considerations, and the methodological extensions concerning constituent-state observability, compositional adequacy, prospective definition of functional equivalence, and the distinction between constitutionally warranted and actually authoritative state.

The revised draft incorporates the subsequent independent conceptual review of the initial proposed paper and the author-mediated discussion of that review.

## Abstract

Single Writer Persistent State is the third constitutional invariant prescribed by On The Top Constraint (OTTC). Its purpose is to prevent independently exercised mutation authority from producing incompatible, untraceable or constitutionally uncontrolled persistent consequences.

The prescribed mechanism establishes exactly one designated writing authority per cycle. This investigation examines whether that singular allocation of authority is necessary to address the Mutation Boundary Problem and its complementary Measurement Problem, or whether alternative allocations of authority can preserve equivalent governance, independent accountability and consequential knowledge transfer.

The inquiry distinguishes physical writing machinery, logical commit authority, adjudication, execution, jurisdiction, constitutive authority and independently exercised authority. Eight alternative architectures are examined, including distributed transactions, joint authorization, independently governed jurisdictions, conflict-free replicated state and partitioned mutation capabilities.

A strengthened distributed-restriction fixture demonstrates that, under explicitly limited premises, independently established binding commitments can compose into a condition satisfying specified numerical constraints without requiring a singular authority to adjudicate their combination. An extended experimental design introduces evidence-sensitive stochastic participation to investigate whether the complete arrangement can govern the semantic judgments underlying those commitments.

The investigation also distinguishes constitutionally warranted constituent state from actually admitted constituent state, required effective conditions from computed conditions, and consumer availability from actual application and realized consequence. These distinctions support prospective investigation of failure attribution across the consequential architecture, including failures concealed by correct aggregate outcomes.

The emerging hypothesis is that appropriate allocations of consequential authority may depend upon the semantics of permitted operations and the topology of constitutional dependencies. Single Writer may nevertheless provide comparative architectural economy by avoiding the need to solve a more elaborate authority-allocation problem separately for every consequential surface, operation and newly discovered dependency.

Constitutional Authority Integrity is proposed as a neutral common adequacy criterion against which exclusive, scoped, collective and plural authority arrangements can be investigated.

No conclusion concerning the universal necessity or dispensability of Single Writer is established.

**Keywords:** constitutional authority; single writer; jurisdiction; invariant confluence; distributed governance; compositional adequacy; constituent state; failure attribution; independent measurement; architectural maturation; constitutional evolution; constitutional minimality.

---

## Introduction

The current statement in [OTTC 02 — Rectangle Axioms](../OTTC/02_OTTC_RECTANGLE_AXIOMS.txt) is:

> Exactly one authority is allowed to write persistent state per cycle. Multi-writer cognition is permitted. Multi-writer reality is forbidden.

Its enforcement states:

> Only the designated commit authority may apply changes to persistent state. All other components are proposers only.

The stated purpose is to prevent thrash and make consequential changes traceable to a single accountable decision point.

The preceding investigations distinguished two important constitutional functions:

- Canonical Address Space concerns the continuity of reference across cognition, authority, consequence and observation.
- Propose–Commit Separation concerns the distinction between generated possibility and authorized consequence.

Single Writer Persistent State introduces a third question:

Who possesses the authority to establish a consequence?

The investigation must distinguish the prescribed allocation of authority from the underlying obligations that allocation is intended to satisfy.

A system may have several physical writing processes while maintaining a single logical commit authority. Another system may have one physical database writer that executes decisions established by several genuinely independent authorities.

Neither physical cardinality nor database architecture alone establishes constitutional authority cardinality.

The principal research question is therefore:

**Must consequential authority be singular, or can its allocation and exercise be constitutionally determinate, coordinated and independently accountable through plural arrangements?**

The existing Single Writer prescription remains normative for OTTC.

The alternatives examined here are scientific comparators. Their potential adequacy must not be confused with compliance with the current Rectangle.

### Scope and methodological reference

This investigation follows the top-level research framework as extended through [commit e2b8898](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/e2b8898756063297b60b7155494c2753e783d0f1) and the author's subsequent amendment to Section 2.1.1 distinguishing constitutionally warranted state from the state actually treated as authoritative by an architecture.

Of particular relevance are:

- Section 2.1: independent identifiability.
- Section 2.1.1: constituent state, effective state, masked consequential activity and warranted versus actual state.
- Section 2.2: machine legibility.
- Section 2.3: protocol sufficiency and negotiated meaning.
- Sections 2.4 and 2.4.1: resource-bounded realizability and maturation.
- Sections 5.1 and 5.1.1: functional and compositional dependencies.
- Section 6.1: prospective declaration of scope and functional-equivalence criteria.
- Section 6.2: benchmark families B1–B5.
- Research questions R11–R14.

The investigation must not retrospectively redefine every successful alternative as Single Writer merely because it establishes coherent consequential state.

Equally, multiple physical processes must not be mistaken for multiple independent constitutional authorities.

---

## 1. Operational lens

### 1.1 Consequential authority versus physical execution

The term writer can refer to several different architectural responsibilities.

| Responsibility | Function |
|---|---|
| Proposer | Formulates a candidate consequential change. |
| Adjudicator | Determines the candidate's disposition under applicable law. |
| Authorizing authority | Possesses the constitutional standing to establish or permit the consequence. |
| Executor | Physically performs the authorized operation. |
| Source of record | Maintains the representation treated as authoritative by the architecture. |
| Verifier | Examines whether the actual consequence satisfies the relevant obligations. |

These responsibilities may reside in one implementation component or be distributed among several components.

An executor does not necessarily possess independent authority to determine what should be executed.

A verifier does not necessarily possess authority to apply corrective mutations.

A physical storage process does not acquire constitutional authority merely because it writes the bytes representing a committed value.

Conversely, an actor may exercise genuine consequential authority without personally performing a physical write.

For example, a person may lawfully authorize a transaction that another participant or deterministic process subsequently executes.

This distinction follows the philosophical position articulated elsewhere in the OTTC corpus:

**Authorization is not mechanism.**

The Single Writer invariant is primarily concerned with the allocation of consequential authority, not the number of physical instructions required to materialize state.

### 1.2 Conflicting mutations

Consider two cognitive processes operating within a hypothetical ChaOS cycle.

The character's current interpersonal trust toward Marcus is MODERATE.

Process A interprets admitted evidence as warranting a decrease to LOW.

Process B interprets other relevant circumstances as warranting preservation of MODERATE.

Both processes may legitimately contribute to deliberation.

If both possess unilateral authority to write the same persistent trust element, their competing determinations may become operative without a constitutionally defined adjudication.

The resulting value might depend upon execution order.

Execution order would thereby acquire a governing function, whether or not it was intended to do so.

Single Writer addresses this problem by restricting the authority to establish persistent consequences to a designated commit authority.

However, the invariant does not independently determine which proposal should prevail.

Invariant 7 supplies the prescribed conflict-resolution function. Invariants 4 and 6 constrain applicable operations and their permitted extent. Invariant 10 may supply decision-relevant epistemic distinctions.

A singular authority applying incorrect law, incomplete evidence or an invalid adjudication procedure can still produce unlawful consequences.

Single Writer is therefore not independently sufficient for constitutional integrity.

### 1.3 Individually admissible, collectively inadmissible

Consider a synthetic domain possessing ten units of an available resource.

Two independently authorized writers each allocate six units.

Each operation, assessed against the initial available capacity, appears individually admissible.

Their combined allocation is twelve units and violates the shared capacity constraint.

The writers need not even target the same canonical address.

Writer A may update ALLOCATION_A while Writer B updates ALLOCATION_B.

The constitutional dependency arises from the aggregate constraint governing both records.

| Local assessment | Result |
|---|---:|
| Available capacity | 10 |
| Allocation A | 6 |
| Allocation B | 6 |
| Combined allocation | 12 |

This example distinguishes address ownership from constitutional dependency scope.

Disjoint write targets do not necessarily imply independent consequential authority.

The scope of required coordination may arise from shared resources, aggregate bounds, conditional permissions, temporal relationships or other obligations extending across several state elements.

This provides a central compositional question:

**Does the constitutional scope of authority need to correspond to the scope of the obligations that interacting operations can affect?**

Exclusive authority across the entire square may be one answer.

Partitioned capabilities, coordinated transactions or lawful composition rules may provide alternatives.

### 1.4 Availability and wrongful omission

A singular designated authority may become unavailable.

If all other participants lack the authority to establish necessary consequences, the architecture may successfully prevent unauthorized mutations while simultaneously preventing required lawful changes.

This is a potential failure of responsiveness rather than a successful realization of governance.

The same problem may occur in plural arrangements if coordination or collective authorization becomes unavailable.

The applicable domain must establish whether continued operation, partial operation, authorized succession, escalation, suspension or termination is required.

The remediation-reachability provisions of [OTTC 08 — Stage Maturation Doctrine](../OTTC/08_OTTC_STAGE_MATURATION_DOCTRINE.txt) are directly relevant.

The investigation must evaluate the ability of an authority arrangement to support lawful progress or another authorized disposition, not merely its ability to prevent unauthorized mutation.

---

## 2. Observational lens

### 2.1 Identical state, different authority histories

Suppose an independent observer encounters a persistent trust value of LOW.

Consider the following possible histories:

| History | Actual consequential history |
|---|---|
| H1 | The designated authority lawfully commits LOW. |
| H2 | An unauthorized cognitive component directly writes LOW. |
| H3 | Several independent writers establish competing values; LOW is the last recorded result. |
| H4 | A lawful commitment is overwritten and subsequently restored. |
| H5 | Multiple authorized participants establish a joint decision, which an authorized executor applies. |
| H6 | An independently authorized plural arrangement lawfully composes binding conditions resulting in LOW. |

The resulting effective value does not establish which history occurred.

The constitutional questions concern not only what changed, but under whose authority, under which conditions, by which operation and through what consequential history.

If the available record cannot distinguish histories whose constitutional significance differs, the relevant independent evaluative question is not uniquely answerable from that record.

This is an instance of the identifiability argument in Section 2.1 of the top-level research paper.

### 2.2 Identity is not authority

A record may identify an acting component:

`WRITER_ID: PROCESS_A`

That identity alone does not establish whether the action was authorized.

The investigator may need to establish:

- Which role the actor occupied.
- Which targets and operations were within its jurisdiction.
- Which authority assignment was applicable at the relevant time.
- Whether required evidentiary and procedural conditions were satisfied.
- Whether additional authorization was required.
- Whether the action was executed as authorized.
- Whether subsequent verification or correction occurred.

A valid component identifier is not a proof of lawful authority.

An authenticated record can establish the origin of a declaration without establishing the truth of its content or the legitimacy of the declared action.

### 2.3 Authority lineage

Consider two otherwise identical events.

In the first, Authority A lawfully commits a change while its authority remains valid.

In the second, Authority A performs the same change after its authority has been revoked and transferred to Authority B.

The actor, operation and resulting value may be identical.

Their constitutional standing differs.

Independent evaluation consequently requires access to the applicable authority assignment and its temporal validity.

Delegation, revocation, succession, scope changes and exceptional authorization may themselves constitute consequential events requiring governed mutation and measurement.

This suggests an observational requirement analogous to the referential lineage developed in Invariant 1.

**Authority lineage concerns the traceable relationship between consequential actions and the authority arrangements applicable when those actions occurred.**

### 2.4 Constituent state and effective state

An architecture may retain several commitments treated as binding whose combined effects determine an effective operative condition.

A mutation of one constituent may not immediately change that effective condition.

Nevertheless, it may change the consequences that become operative following a later withdrawal, expiration or modification of another constituent.

The independent observer must therefore distinguish the occurrence and standing of the consequential event from its immediate aggregate effect.

This applies to both singular and plural writing arrangements.

A successful write can be numerically masked by another currently decisive condition.

Conversely, an unchanged aggregate value can conceal an unauthorized write, an omitted required change or a failed execution.

The expanded restriction fixture in Section 8.6 examines this distinction in detail.

### 2.5 Warranted state versus actual authoritative state

The fact that an architecture treats a constituent as authoritative does not establish that the constituent was lawfully admitted.

An operative collection may contain unauthorized commitments or omit constitutionally required commitments.

For this reason, authoritative state must not be defined in a way that excludes actual governance failures from observation.

The investigator must distinguish:

- The constituent state warranted by the applicable law and independent reference conditions.
- The constituent state actually admitted or treated as authoritative by the architecture.
- The constitutionally admissible effective conditions.
- The effective condition actually derived, delivered and applied.
- The consequences that actually occur.

Where the law permits several legitimate decisions, the independent reference may specify a set of admissible constituent states or effective conditions rather than one mandatory value.

Correct computation from incorrectly admitted constituents does not establish constitutional correctness.

Similarly, correct authorization does not establish correct execution, and correct delivery does not establish actual application.

These distinctions motivate the expanded measurement and failure-attribution analysis in Section 9.

---

## 3. Epistemological lens

### 3.1 Singular authority versus independent authority

A Hypothesis Machine requires conditions under which its proposals and predictions can encounter correction or contradiction not authored solely by the proposing generator.

Consider a generator possessing unrestricted authority to revise:

- Its recorded hypotheses.
- The evidence admitted into authoritative state.
- The recorded outcomes of its predictions.
- The verification results associated with those outcomes.
- The historical account of its earlier assertions.

Such authority could permit a self-ratifying consequential environment.

This is a structural risk concerning authority allocation, not merely a claim about reasoning quality.

However, singular writing authority does not necessarily establish epistemic independence.

If the stochastic generator itself controls the single-writer role and the relevant observations, it may still possess excessive control over the conditions against which its claims are evaluated.

Conversely, a plural architecture may preserve independently governed evidence sources, protected historical records and consequential outcomes that the generator cannot unilaterally rewrite.

We must therefore distinguish three properties:

| Property | Meaning |
|---|---|
| Authority allocation | Who possesses jurisdiction over the relevant consequences? |
| Authority independence | Can the generator unilaterally determine or revise the outcomes against which it is evaluated? |
| Historical integrity | Can earlier declarations and observations be silently rewritten? |

The cardinality of writing authority does not establish these other properties by itself.

### 3.2 Architectural maturation and independent correction

OTTC 08 describes externalization as both an enforcement progression and an epistemic progression.

As authoritative state, execution, commitment and verification migrate outside the generator's unilateral control, the generator encounters consequential records it cannot independently revise.

This creates conditions for independently determined correction.

It does not establish that the returned information is factually correct, that every governance refusal constitutes empirical refutation, or that the generator reliably responds to contrary evidence.

Those remain separate questions of provenance, evidentiary warrant, coupling and measurement.

A singular external authority and an appropriately governed plural arrangement might both establish meaningful epistemic independence.

The investigation should compare their actual capacity to preserve this independence rather than assume it from either architecture's writer count.

### 3.3 Authority and epistemic standing

A declaration may possess authoritative standing within a domain without its propositional content being independently established as empirically true.

For example, an authorized commitment may record that a character believes an event occurred.

That does not establish the event as an external world fact.

Similarly, an authorized institutional determination may govern subsequent decisions while remaining subject to lawful review or correction.

Invariant 3 concerns authority over consequential state.

Invariant 10 concerns the declared epistemic standing of the content.

These distinctions interact but must not be collapsed.

An authoritative source is not necessarily an infallible source.

Nor is a record actually treated as authoritative necessarily a lawfully authorized record.

---

## 4. Receiver-meaning lens

### 4.1 Authority as part of consequential meaning

Consider the following illustrative declaration:

```text
TARGET: WORLD_STATE.DOOR_01
OPERATION: SET
VALUE: OPEN
```

Canonical Address Space supplies the referential distinction.

Explicit Operations supplies the transformation semantics.

Propose–Commit Separation supplies the distinction between candidate and authorized consequence.

But a receiver may also require information concerning the authority under which the declaration was made.

A character may propose opening a door.

A character may perceive or infer that the door is open.

A world authority may establish that the door is open within the governed world representation.

An independent observer may report evidence concerning the door's condition.

These declarations can have substantially different constitutional significance despite overlapping ordinary-language content.

The relevant authority relationship forms part of the meaning a consequential receiver must be able to recover.

### 4.2 Authority as a relation

The collaborative inquiry suggested representing authority as a relationship among the actor, target, operation and applicable conditions.

Including temporal validity, an illustrative representation is:

`A(a, x, o, c, t)`

Where:

- a identifies the acting authority or relevant collective authority arrangement.
- x identifies the consequential target or jurisdictional scope.
- o identifies the operation.
- c identifies the applicable constitutional, evidentiary and procedural conditions.
- t identifies the relevant temporal validity or event context.

This is an investigative abstraction rather than a proposed mandatory OTTC schema.

The relation can be extended where joint approvals, delegation chains, aggregation scopes or dependent obligations are relevant.

Its purpose is to prevent authority from being treated merely as an intrinsic property of an actor or an ownership label attached to a state element.

An actor may possess authority to establish a particular condition while lacking authority to revoke another actor's condition.

The same consequential surface may consequently support different allocations of authority for different operations.

### 4.3 Negotiated jurisdiction in federation

The federation research in [Bridging Document 03](../BRIDGING_DOCUMENTS/03%20Federated%20Governance%20and%20the%20Multi-Disciplinary%20Cognitive%20Substrate.md) distinguishes independently governed squares and negotiated consequential communication.

The Canonical Address Space investigation identified a problem of negotiated meaning.

Single Writer introduces a corresponding problem of negotiated jurisdiction.

A hypothetical clinical square may establish a clinical determination within its authorized scope.

A legal square may possess independent authority over a legal determination.

Neither authority automatically acquires the other's jurisdiction merely by transmitting an authenticated commitment.

The receiving square must establish the significance and admissibility of the declaration under its own applicable law.

A useful interchange protocol may therefore need to preserve:

- Source authority and jurisdiction.
- The operation and consequential standing of the declaration.
- Applicable delegation or joint authorization.
- Source disclosure authority.
- Relevant temporal validity and revocation information.
- Negotiated receiving significance.
- Any resulting independent receiving commitment.

A federation can contain multiple legitimate writers without requiring a single superordinate authority over every participating square.

However, cross-square dependencies may require negotiated coordination, reconciliation or jointly authorized procedures.

Such coordination must itself possess legitimate authority and remain independently examinable.

The proposed ChaOS–WorldState federation is a motivating hypothetical example, not an existing demonstration of sovereign distributed governance.

---

## 5. Human institutional lens

### 5.1 Air traffic control: jurisdiction and coordinated transfer

FAA Order JO 7110.65, paragraphs 2-1-14 and 2-1-15, establishes procedures concerning coordination of affected controller jurisdictions and the transfer of aircraft control. [E1]

These provisions address coordination requirements and the conditions under which control responsibilities transfer, including the scope of transferred control.

The relevance to this investigation is not that air traffic control implements OTTC.

Rather, the procedures demonstrate an institutional distinction between global centralization and bounded operational jurisdiction.

Multiple controllers can possess operational responsibilities while remaining subject to rules concerning the scope and interaction of their authority.

| Institutional feature | Candidate architectural parallel |
|---|---|
| Assigned jurisdiction | Defined consequential authority scope. |
| Coordination requirements | Management of cross-authority dependencies. |
| Control transfer | Governed migration of authority. |
| Handoff conditions | Temporal validity of authority assignments. |
| Separation responsibilities | Shared obligations extending beyond individual participants. |

This motivates investigation of scoped authority and constitutionally governed handoff rather than a presumption that one person or component must govern an entire system.

The published procedures establish the existence of these arrangements. They do not, by themselves, establish their historical causal origins, comparative optimality or applicability to stochastic generators.

### 5.2 Segregation of duties: a counterpressure against concentrated authority

The United States General Accounting Office's 1999 *Standards for Internal Control in the Federal Government* identifies segregation of duties as a control activity. It distinguishes responsibilities for authorizing, processing, recording and reviewing transactions as part of reducing the risk of error and fraud. [E2]

This provides a complementary institutional comparison.

Concentrating every consequential responsibility in one individual can undermine accountability.

Dividing responsibilities may create independent checks while preserving a coherent governed transaction.

The participant responsible for authorization need not physically execute the authorized action.

The participant maintaining the authoritative record need not possess unrestricted power to establish its content.

The participant reviewing the action need not be able to rewrite the historical record.

**Singularity of writing authority must not be confused with concentration of all constitutional power.**

This distinction is especially relevant to the allocation of governance, execution, verification and measurement responsibilities during architectural maturation.

### 5.3 Institutional comparison limitations

These examples are documented governance arrangements, not independent proofs of Single Writer's necessity or dispensability.

Further historical investigation should examine:

- The deficiencies the arrangements were introduced to address.
- Alternative arrangements previously used or considered.
- Failures attributable to excessive centralization or insufficient coordination.
- Their costs, limitations and accountability mechanisms.
- Cases where the relevant responsibilities were successfully distributed.

The examples motivate questions concerning Constitutional Authority Integrity.

They do not establish that an analogous stochastic architecture would satisfy its obligations.

---

## 6. Architectural dependency lens

### 6.1 Provisional functional, informational and observational dependency register

The investigation distinguishes four kinds of dependency.

| Dependency type | Meaning |
|---|---|
| Functional | A constitutional operation requires a capability supplied by another mechanism. |
| Informational | A consuming rule requires a distinction or information supplied elsewhere. |
| Observational | Independent evaluation requires a linkage between relevant events or conditions. |
| Compositional | Individually admissible operations interact through a shared consequential obligation. |

The current OTTC prescription may assign several of these responsibilities to the designated commit authority.

That assignment does not independently establish that the same information or capability cannot be supplied through an alternative arrangement.

The following register identifies the relevant consuming rules, candidate dependencies and alternative suppliers.

| Related invariant | Consuming rule or responsibility | Dependency classification | Current prescription and candidate generalization | Alternative supplier to investigate |
|---|---|---|---|---|
| 1 — Canonical Address Space | Resolve the target before authorization or execution. | Informational; observational. | OTTC requires canonical targets at its write surface. Authority evaluation may more generally require reliable target and scope identification. | Versioned identity mappings, typed capabilities, authenticated structural channels. |
| 2 — Propose–Commit Separation | Prevent provisional cognition from independently acquiring binding consequence. | Functional; observational. | OTTC reserves commitment to the designated writer. The more general dependency is preservation of proposal, authorization and actual effect as distinguishable events. | Transaction validation, independently scoped commitment gates, collective authorization procedures. |
| 4 — Explicit Update Operations | Determine whether the proposed transformation falls within the actor's authority. | Informational; functional. | OTTC constrains mutation through prescribed operation semantics. Operation-specific jurisdiction is a candidate generalization. | Typed transaction schemas, operation-bound permissions, independently validated transformation rules. |
| 5 — Hard State versus Soft Modifiers | Determine which persistence surface or constituent may be altered and how its effects compose. | Informational; compositional; observational. | OTTC distinguishes durable state and modifiers. The more general question concerns authority over persistence, constituent identity and effective conditions. | Typed lifecycle records, expiry rules, independently governed modifier collections. |
| 6 — Step Limits and Overrides | Enforce permitted movement and exceptional authorization across the relevant aggregation scope. | Functional; compositional. | OTTC's designated authority applies applicable limits and override conditions. More generally, independently exercised operations may need aggregate constraint enforcement. | Escrowed mutation capabilities, atomic aggregate validation, coordinated limit enforcement. |
| 7 — Deterministic Conflict Resolution | Resolve competing consequential claims under prescribed precedence and tie-break rules. | Functional; informational; compositional. | OTTC assigns prescribed conflict resolution to the commit layer. The need for one exercising authority remains a separate hypothesis. | Transaction coordination, collective authorization, lawful deterministic composition where obligations permit it. |
| 8 — Audit Closure | Account for every submitted proposal and its disposition. | Observational; informational. | OTTC requires proposal closure in the commit audit. Counting closure need not require singular authority, although evaluating disposition lawfulness may require authority lineage. | Independent event ledger linked to authoritative submission and disposition records. |
| 9 — Post-Commit Verification | Compare authorized effects, actual constituent transitions, effective conditions and realized consequences. | Observational; informational. | OTTC assigns actual mutation to the designated writer and requires subsequent verification. Equivalent observation may be supplied independently of writer cardinality. | Independent execution records, state reconciliation, verified postconditions and consumer observations. |
| 10 — Epistemic-Status Typing | Distinguish the declared epistemic standing of content from the authority permitting its commitment. | Informational; observational. | OTTC requires epistemic typing in applicable proposals and governance decisions. Authority identity alone does not supply that distinction. | Typed claims, independently captured epistemic declarations, evidence-linked schemas. |

These are provisional dependency classifications.

Some relationships are directly prescribed by OTTC. Others are candidate architectural or observational generalizations.

The alternative suppliers are research comparators, not established equivalent mechanisms.

A single alternative may supply information required by another function without restoring the authority function under investigation.

Conversely, an alternative may inadvertently restore the removed function while presenting a different implementation.

The empirical record must distinguish these cases.

### 6.2 Compositional dependencies

Section 5.1.1 of the top-level research paper introduces a further distinction.

Functional dependencies concern what constitutional mechanisms supply to one another.

Compositional dependencies concern how independently established operations or conditions interact.

The latter may involve many-to-many relationships extending beyond individual canonical addresses.

Examples include:

- Several mutations contributing to one cumulative step limit.
- Several independently established modifiers jointly altering effective state.
- Separate allocations consuming a common resource.
- Several authorities establishing conditions affecting the same permitted action.
- Authority revocation interacting with delayed execution.
- Evidence admitted by one domain affecting a required decision in another.

An architecture must not assume that independently lawful operations remain collectively lawful.

Nor should it assume that every compositional dependency requires singular authority.

The semantics of the operations and the applicable obligations may determine whether coordination is necessary.

A compositional investigation should record the participating operations, shared obligation, relevant dependency scope, permitted intermediate conditions, applicable timing requirements and proposed coordination or composition mechanism.

### 6.3 The significance of Invariants 4 and 5

The restriction example suggests particularly strong relationships between Single Writer, Explicit Update Operations and Hard State versus Soft Modifiers.

Establishing a binding restriction, withdrawing one's own restriction and overriding another authority's restriction may involve different authority requirements.

Similarly, modifying an authoritative constituent need not directly modify the effective condition derived from that constituent.

The investigation therefore suggests that authority topology, operation semantics and state composition may be inseparable in some architectural comparisons.

This is an argument for subsequent compositional investigation, not a conclusion concerning the necessity of the corresponding invariants.

---

## 7. Common evaluation criteria

### 7.1 Constitutional Authority Integrity

The collaborative inquiry proposed Constitutional Authority Integrity as a neutral common adequacy criterion.

An earlier formulation included authority exclusivity among candidate necessary properties. Another formulation substituted accountable plurality.

Both formulations risked presuming an architectural answer.

Exclusivity and plurality should instead remain alternative arrangements under investigation.

For the purposes of this paper:

**Constitutional Authority Integrity concerns whether the allocation and exercise of consequential authority preserve applicable jurisdictional boundaries, shared constitutional obligations and independent accountability.**

The criteria used to evaluate it must derive from the domain's independently established obligations and the research questions, not from compliance with Single Writer itself.

Protocol sufficiency and resource-bounded realizability remain relevant to the architectural comparison.

Constitutional Authority Integrity is not proposed as a replacement invariant or an amendment to OTTC.

### 7.2 Four forms of constitutional unity

| Form of unity | Meaning |
|---|---|
| Unity of law | Relevant participants operate under coherent applicable constitutional rules. |
| Unity of authority | Consequential writing jurisdiction resides in one designated authority within the declared scope. |
| Unity of adjudication | Competing consequential claims receive constitutionally coherent dispositions. |
| Unity of operative reality | The operative condition satisfies the applicable requirements for determinacy and consistency. |

These forms of unity need not coincide.

A shared constitution does not necessarily constitute a single exercising authority.

Plural authorities may establish compatible binding commitments under common law.

Several physical processes may implement one logical authority.

A converged effective state does not establish that the underlying adjudication or authority exercise was lawful.

The investigation must therefore identify which kind of unity is actually required by the declared obligations.

### 7.3 Prospective architectural hypotheses

| Hypothesis | Authority arrangement |
|---|---|
| H3-A — Square-wide exclusivity | Exactly one designated authority may establish persistent consequences within the square during the relevant cycle. |
| H3-B — Scoped exclusivity | Exclusive authority is established within prospectively defined jurisdictional or dependency scopes; multiple authorities may operate within the square. |
| H3-C — Shared plural authority | Multiple independently authorized participants may establish binding consequences within the same predeclared consequential scope. |

These are architectural hypotheses, not exhaustive classifications of every possible governance arrangement.

Joint authorization may require additional characterization because several participants can contribute indispensable authority to one collective authorization event.

The investigation should record both the cardinality of participants exercising authority and whether the resulting commit function is singular, collective or independently plural.

### 7.4 Functional equivalence and genuine removal

Before evaluating a comparator, specify:

- The governed square, cycle and relevant consequential scope.
- The unit over which authority exclusivity is asserted.
- Whether the investigated claim concerns physical writers, logical commit authority, unilateral authority or independent consequential authority.
- The criteria by which a substituted mechanism preserves the investigated function.
- The conditions under which that function is genuinely absent.
- The complete applicable governance, measurement and transfer obligations.

A distributed implementation that preserves one logical commit authority does not eliminate logical exclusivity merely because several storage processes participate.

An arrangement containing independently binding plural authority must not be retrospectively reclassified as exclusive simply because its consequences compose deterministically.

A shared law, deterministic projection or common state representation is not by itself sufficient evidence of singular exercising authority.

Conversely, a mechanism that supplies the actual exclusive authorization decision may preserve the function even where it uses a different name.

Any subsequent revision to these definitions must retain the original formulation and explain the implications for previously evaluated alternatives.

### 7.5 The independent exercise test

The independent conceptual review identified a need for more precise criteria by which genuinely plural consequential authority may be distinguished from replicated, collective or rapidly rotating exclusive authority.

For the proposed H3-C comparator, establish whether at least two authorities can:

1. Possess concurrently valid authority over a predeclared common consequential scope.
2. Independently authorize binding changes within that scope during the same defined constitutional cycle or authority interval.
3. Establish those consequences without requiring approval from one another or an additional exclusive exercising commit authority.
4. Remain subject to the same applicable shared constitutional obligations.

The independent exercise test concerns authority, not literal simultaneity of physical write operations.

Two independently authorized writes may be physically executed in sequence without converting their underlying authority into an exclusive arrangement.

Conversely, rapidly transferring one exclusive authority among several participants does not necessarily establish concurrently valid plural authority.

The test should examine actual authorization relationships rather than infer them from thread count, transaction order, processing speed or implementation labels.

The independent exercise test classifies the authority arrangement. It does not establish that the arrangement is constitutionally adequate.

That remains an outcome of the operational, observational, communicative and resource-bounded investigations.

### 7.6 Constitutive, allocated and exercised authority

An authority that establishes the constitutional allocation of powers does not necessarily exercise every power allocated under that constitution.

Distinguish:

| Authority level | Function |
|---|---|
| Constitutive authority | Establishes or lawfully amends the allocation and governing conditions of consequential powers. |
| Allocated or delegated authority | Possesses the powers assigned under the applicable constitution or delegation. |
| Exercised authority | Actually authorizes or establishes a particular consequence under those powers. |

A common constitutional founder may establish several independently exercising authorities.

That does not establish that the founder acts as the single runtime writer for every resulting commitment.

A common constitution may constrain multiple authorities without itself constituting an actor exercising each mutation power.

Similarly, a deterministic permission mechanism may enforce the standing conditions of a delegated authority without independently adjudicating the substantive decision.

The distinction depends upon what the mechanism actually does.

If it independently determines whether a proposed consequence may become binding, its authorization function must be recognized.

If it mechanically verifies the validity of a previously allocated power or materializes an already-authorized consequence, that does not automatically establish an additional independent exercising authority.

The applicable constitutive, delegation and exercise relationships must remain independently examinable.

---

## 8. Alternative-architecture thought experiments

### 8.1 Common illustrative domain and obligations

The thought experiments use synthetic domains to isolate particular authority relationships.

These include:

- An ordinal character-state fixture.
- A shared finite-resource fixture.
- A binding-restriction fixture.
- A hypothetical federated-domain fixture.

All stipulated laws are experimental reference conditions, not general psychological, clinical, legal or constitutional claims.

Comparisons must preserve relevant domain obligations rather than simply alter the laws to make a preferred mechanism succeed.

Different fixtures test different conditional necessity claims.

The absence of a dependency in one fixture does not establish that the dependency can be ignored in another.

The authority hypotheses, dependency scopes, independent exercise criteria and applicable obligations should be declared before evaluating each comparator.

### 8.2 Alternative 1 — Multiple physical writers under one logical authority

Suppose several software processes participate in maintaining authoritative state.

Their activity is governed through a common commitment protocol establishing one coordinated transaction history.

Raft provides a documented technical example of replicated-log consensus incorporating leader election and replication under a defined safety model. [E3]

This demonstrates a meaningful distinction between physical implementation cardinality and logical commitment architecture.

The system need not depend upon a permanently singular physical storage process.

However, the common logical commitment procedure may preserve the underlying exclusivity function.

**Operational question**

Can the replicated architecture maintain authoritative commitment, prevent incompatible writes, and support lawful succession and recovery under its declared failure model?

Consensus over a transaction history does not independently establish that its transactions satisfy applicable domain law.

**Measurement question**

Can the independent record distinguish original proposals, authorization decisions, committed entries, authority changes, failed or rejected attempts, and discrepancies between committed and actually applied state?

Where consumer visibility matters, replication of the log must not be confused with application or availability of the corresponding state at every consumer.

**Protocol question**

Can recipients identify the authoritative commitment and applicable authority context without needing to understand every physical replication mechanism?

**Maturation and economy question**

Can physical redundancy improve availability without exposing additional coordination complexity to the stochastic proposer?

Account for replication, synchronization, recovery and verification costs.

**Provisional finding**

This is a strong comparator against a single-physical-writer interpretation.

It does not, merely by introducing replicas, establish the absence of one logical commit authority.

### 8.3 Alternative 2 — Disjoint jurisdictional writers

Suppose Writer A governs interpersonal trust, Writer B governs emotional attachment, and Writer C governs possessions.

Each authority independently establishes persistent consequences within its assigned jurisdiction.

If their obligations are genuinely independent, a square-wide writer may be unnecessary for those particular operations.

However, a dependency may arise when an attachment transition requires a specified trust condition, or when separate possession records jointly consume a common resource.

Disjoint canonical targets do not establish compositional independence.

**Operational question**

Can the jurisdictional partition preserve all relevant local and combined obligations?

Where cross-jurisdictional dependencies exist, can a lawful coordination procedure preserve them without reinstating square-wide exclusive authority?

**Measurement question**

Can independent evaluation establish scope ownership, applicable permissions, actual transitions and cross-jurisdictional dependencies?

The record must distinguish an unauthorized cross-scope write from a lawful request, authorized joint operation or valid delegation.

**Protocol question**

Can the authority scope and its boundaries be faithfully communicated to other participants?

**Maturation and economy question**

Does specialization reduce proposer or governor burden, or merely transfer work into jurisdiction discovery, coordination and reconciliation?

How does the partition respond when a newly discovered dependency connects previously independent jurisdictions?

**Provisional finding**

This is a genuine challenge to square-wide exclusivity where the relevant obligations permit a finer authority partition.

It may preserve exclusivity within prospectively defined scopes.

### 8.4 Alternative 3 — Serializable transactions from independent writers

Suppose multiple independently authorized participants submit transactions against shared persistent state.

A concurrency-control mechanism ensures that the committed transaction history is equivalent to an allowable serial execution under the applicable database guarantees.

The system need not assign a permanently designated application-level governor to every mutation.

However, computational serializability and constitutional adjudication are distinct.

Two serial orders may both preserve database consistency while only one satisfies the domain's precedence rules.

Moreover, a serializable transaction is not necessarily authorized merely because it can be executed without a concurrency anomaly.

**Operational question**

Can the architecture enforce domain authority, operation conditions, shared constraints and prescribed conflict dispositions without a singular application-level writer?

Specify the transaction isolation and consistency guarantees actually required.

Do not assume serializability establishes real-time ordering where that additional property is constitutionally significant.

**Measurement question**

Retain original transaction attempts, authority and evidentiary conditions, transaction aborts, retries, authorization decisions and sufficient ordering or dependency information.

Distinguish legitimate concurrency rejection from wrongful suppression of a required consequential action.

**Protocol question**

Can downstream systems recover the constitutional significance of a committed transaction without equating database success with lawful authority?

**Maturation and economy question**

Can deterministic concurrency control remove in-model coordination work while preserving a sufficiently simple semantic proposal interface?

**Provisional finding**

This is a serious comparator against the necessity of a designated application-level writer.

Whether it retains one logical authorization function must be determined from its actual authority arrangement rather than its database implementation alone.

### 8.5 Alternative 4 — Joint or quorum-based authorization

Suppose a consequential transaction requires the approval of a constitutionally specified group.

No individual participant possesses unilateral authority to establish the consequence.

For illustration, two of three eligible authorities must approve an identical transaction under a valid authorization rule.

Their contributions are not necessarily mere proposals.

Each approval may be an exercise of constitutionally meaningful authority.

The resulting commitment may nevertheless emerge through one collective authorization procedure.

**Operational question**

Can the collective arrangement establish lawful authorization while preserving applicable eligibility, evidence, transaction identity, approval conditions and recovery requirements?

A numerical quorum is not sufficient if approvals concern different transactions or outdated conditions.

**Measurement question**

Retain the original candidate, applicable collective authorization rule, participant identities and eligibility, individual decisions, objections where relevant, final authorization, failure to authorize and actual execution.

Where time limits or response duties apply, distinguish lawful nonapproval from omitted required participation.

**Protocol question**

Can the receiving system establish the standing and scope of collective authorization?

A claimed approval count alone may be insufficient.

**Maturation and economy question**

Does distributing authorization improve applicable governance outcomes enough to justify additional latency, communication and coordination costs?

Can the proposer remain insulated from unnecessary collective decision machinery?

**Provisional finding**

This challenges the necessity of unilateral authority.

It does not necessarily eliminate a singular logical commit decision if the collective institution constitutes the designated authority under the predeclared definition.

### 8.6 Alternative 5 — Conflict-free composition of shared consequential state

#### 8.6.1 The technical comparison

Conflict-free replicated data types provide mechanisms through which independently updated replicas can converge under specified operation and merge conditions. [E4]

The existence of such mechanisms challenges the assumption that all coordinated state requires a single physical or centrally adjudicating writer.

However, convergence alone does not establish application-level correctness.

Bailis and colleagues' invariant-confluence framework examines when independently executed transactions can preserve specified application invariants without coordination, under their defined database model. [E5]

This is directly relevant to the present inquiry.

It suggests that coordination requirements may arise from the relationship between the operations and the invariants they must preserve.

The database result must not be treated as a proof of complete constitutional adequacy.

OTTC's research obligations also concern authority, evidence, timing, responsiveness, independent measurement, communication and recovery.

#### 8.6.2 Why a historical event ledger is insufficient

Consider multiple participants independently appending evidence or observations to an immutable historical ledger.

Their entries may converge into a common retained collection without exclusive append authority.

But if a single governor subsequently determines which entries become operative, the architecture has not necessarily eliminated Single Writer over operative persistent state.

The OTTC measurement contract already distinguishes historical retention from operative state membership.

A stronger comparator must permit multiple independent authorities to establish binding conditions that actually govern subsequent behavior.

#### 8.6.3 Shared operative restriction fixture

Consider a synthetic domain with a standing baseline limit of 100.

Two independent authorities, A and B, possess overlapping jurisdiction to establish binding restrictions upon the same effective permitted limit.

Each authority may impose a restriction only when stipulated authority and evidence conditions are satisfied.

The composition law establishes that the most restrictive active condition governs subsequent behavior.

The operative constituent representation contains:

- The baseline limit.
- The independently established restrictions actually admitted by the architecture.
- Their identities and recorded authority standing.
- Their activation, modification, withdrawal or expiration status.
- The applicable composition law.

An independent reference determines whether those constituents were lawfully established and whether required constituents are missing.

For the simple two-restriction fixture:

`S = (baseline, restriction_A, restriction_B)`

`L(S) = MIN(baseline, active restrictions)`

An inactive restriction contributes no additional limit.

The restriction values used here are synthetic quantities, not numerical representations of model attention, psychological conditions or general constitutional legitimacy.

#### 8.6.4 A limited conditional result

Suppose all authorized restrictions must remain between 20 and 100 inclusive.

The standing baseline is 100.

For every pair of authorized active restrictions a and b:

`20 ≤ a ≤ 100`

`20 ≤ b ≤ 100`

The effective limit is:

`L = MIN(100, a, b)`

It follows directly that:

`20 ≤ L ≤ 100`

The combination preserves the stated upper and lower bounds.

The result is independent of the order in which the active restrictions are combined.

Minimum is associative, commutative and idempotent over the declared values.

No additional discretionary selection decision is required merely to establish the aggregate minimum of already-authorized active restrictions.

The independent conceptual review distinguished two levels of demonstration:

| Demonstration | What it establishes |
|---|---|
| Algebraic result | Independently selected bounded restrictions can compose without violating the specified numerical bounds. |
| Architectural counterexample | Independent consequential authorities can preserve the complete applicable obligations without equivalent exclusive authorization. |

The present paper establishes the limited algebraic result and proposes investigation of the architectural counterexample.

The algebraic properties of minimum do not independently establish correct evidence admission, withdrawal semantics, replica synchronization, timely enforcement, required responsiveness or measurement completeness.

Nor do they independently establish that the actual implementation satisfies the independent exercise test.

#### 8.6.5 A stronger shared-collection realization

A two-field implementation may permit each authority to write only its own constituent record.

At the level of those constituent fields, the arrangement could be described as partitioned authority.

At the level of the shared effective constraint, both authorities possess consequential jurisdiction.

The investigation must declare which scope is under examination.

To strengthen the comparator, establish a common operative restriction collection.

Both authorities may independently add binding restrictions to that collection under the same applicable operation class and overlapping consequential jurisdiction.

The collection's active contents directly determine the permitted behavior under the standing composition rule.

There is no additional exclusive authority separately admitting each otherwise lawfully established binding restriction into operative state.

Identity and lifecycle rules must prevent one participant from withdrawing another participant's commitment without applicable authority.

A deterministic implementation can calculate the effective limit from the collection.

Its calculation need not constitute an additional authorization decision if the applicable law and already-authorized constituents fully determine the result.

Whether a particular implementation actually satisfies that description must be examined rather than assumed.

Apply the independent exercise test in Section 7.5 to establish whether this comparator genuinely contains plural authority within the prospectively declared consequential scope.

#### 8.6.6 Authoritative constituents and effective operative state

Consider the following lawful illustrative history.

| Cycle | Consequential event | A's restriction | B's restriction | Effective limit |
|---|---|---:|---:|---:|
| 0 | Initialization | Inactive | Inactive | 100 |
| 1 | B establishes 50 | Inactive | 50 | 50 |
| 2 | A establishes 70 | 70 | 50 | 50 |
| 3 | B lawfully withdraws | 70 | Inactive | 70 |
| 4 | A lawfully withdraws | Inactive | Inactive | 100 |

At Cycle 2, the effective limit remains unchanged.

Nevertheless, an authoritative constituent has changed.

The conditional consequence of B's later withdrawal is now different.

If A had omitted a required restriction at Cycle 2, the effective value would still have been 50.

An instrument observing only the aggregate value could not distinguish the lawful history from that omission history at Cycle 2.

After B's withdrawal, the omission history would instead produce a limit of 100.

This illustrates the importance of Benchmark B4.

An independent investigator may need to distinguish:

- The exercise of authority.
- The constituent-state transition.
- The effective-state transition.
- Conditional consequences derivable from the current commitments and composition law.

**Zero net displacement does not establish zero constitutional activity.**

The independent measurement interface may expose a failure before that failure produces visible aggregate displacement.

This is a candidate practical advantage of adequate constituent observation, not a demonstrated performance result.

#### 8.6.7 Establishment versus withdrawal

The minimum composition rule does not by itself determine how restrictions may be withdrawn.

Authority A may be authorized to establish or withdraw its own restriction while lacking jurisdiction to withdraw B's restriction.

When A withdraws its restriction of 70, B's restriction of 50 remains operative.

Restoring the baseline value of 100 without considering B's independently established commitment would violate the composition law.

Different operation classes may require different authority arrangements.

| Operation | Candidate coordination or authority requirement |
|---|---|
| Establish an additional binding restriction | Independent authorization may suffice where all permitted combinations preserve applicable obligations. |
| Modify one's own restriction | Requires valid authority, applicable evidence and correct lifecycle handling. |
| Withdraw one's own restriction | Requires preservation of commitment identity, authority lineage and withdrawal conditions. |
| Withdraw another authority's restriction | Requires separately established jurisdiction or override authority. |
| Change the composition law | Requires domain-authorized constitutional amendment. |
| Resolve incompatible obligations | May require coordination, common adjudication or an independently specified disposition rule. |

A monotonic accumulation of restrictions is not equivalent to a complete restriction lifecycle.

Withdrawal introduces additional requirements concerning ordering, duplication, concurrent modification and the treatment of stale information.

A correct replicated implementation must prevent withdrawn or superseded commitments from becoming operative again merely because an older record arrives later.

The minimum operation's algebraic properties alone do not establish the correctness of that lifecycle.

#### 8.6.8 Restriction and required responsiveness

Suppose a domain initially permits four classes of action: A, B, C and D.

Authority 1 lawfully restricts A and B when considered independently.

Authority 2 lawfully restricts C and D when considered independently.

Combining both restrictions may leave no permitted action.

If the domain requires at least one lawful route to continued activity or disposition, the combined result may violate that obligation.

A system can successfully preserve every individual prohibition while failing the complete constitutional task.

The investigation must therefore distinguish:

- The validity of an individual restriction.
- The validity of its composition with other restrictions.
- The preservation of required lawful action.
- The availability of authorized recovery or disposition.

The stipulated minimum capacity of 20 in the earlier numerical fixture is only an illustrative state constraint.

It cannot substitute for independently established responsiveness requirements.

Lawful disposition need not always entail restoration of ordinary activity. Suspension, escalation or termination may be required under the applicable domain law.

#### 8.6.9 Required conditions, computed conditions and available operative views

Distributed architectures introduce a further distinction.

A binding restriction may be lawfully established before all relevant consumers receive or apply it.

Suppose A's restriction of 70 is known to Consumer A.

B has established a restriction of 50, but its transmission is delayed.

Consumer A may continue operating under an available limit of 70.

Consumer B may already operate under 50.

The complete set of lawfully established active restrictions would imply an effective limit of 50 under the stipulated composition law.

However, the constitution must establish when B's restriction becomes binding upon each relevant consumer.

This cannot be determined from the minimum operation alone.

Moreover, the actual admitted restriction collection may not correspond to the constitutionally warranted collection.

Suppose Process C unlawfully establishes a restriction of 20 and the architecture admits it.

The correct minimum of the actually admitted restrictions is then 20.

The constitutionally warranted minimum remains 50.

The composition mechanism may be mathematically correct while the governance architecture is constitutionally wrong.

We should therefore distinguish warranted constituents, actual admitted constituents, constitutionally required conditions, correct composition of the actual inputs, actually computed conditions, available views, applied conditions and realized consequences.

Section 9.4 develops these distinctions as a general measurement model.

Eventual convergence is insufficient where domain law requires immediate or deadline-bound enforcement.

Conversely, temporary divergence need not be unlawful where the domain explicitly permits it.

The fixture must specify activation, communication, admission, effective-time and failure-handling rules.

This is not a problem unique to plural authority.

Replicated Single Writer implementations may also fail to deliver or apply authoritative decisions to consumers within the required interval.

#### 8.6.10 Measurement and protocol requirements

For this alternative, independent evaluation requires sufficient information concerning:

- Original proposed or attempted restrictions.
- Authority and evidence conditions.
- Establishment and withdrawal events.
- The actual constituent and composition records.
- Independent reference judgments concerning warranted constituents.
- Failed, rejected and unresolved operations.
- Required actions that were not performed.
- Merge and synchronization behavior.
- Relevant consumer exposure.
- Actual application and downstream consequences.
- Verification and recovery.

The observer must not merely reconstruct the final converged state.

A correctly computed minimum does not establish that every constituent was lawfully authorized.

Nor does it establish that all required constituents were present.

The protocol must preserve the identity, scope, standing and lifecycle of the independently established commitments.

Where recipients possess distinct authority or ontology, their applicable receiving interpretation and decision remain separate.

#### 8.6.11 Explicit stochastic participation

The algebraic restriction fixture isolates a property of a candidate composition mechanism.

By itself, it does not adequately represent the Mutation Boundary Problem in a stateful opaque generative system.

The stronger experimental architecture must therefore incorporate stochastic participation.

A candidate cycle is:

1. An independently specified environment supplies evidence, stimuli or changes in relevant conditions.
2. A stochastic generator interprets the available information and formulates evidence-sensitive restriction proposals.
3. The proposals identify the relevant target, operation, epistemic standing, supporting evidence and applicable constitutional context.
4. The designated authority arrangement adjudicates the proposals.
5. Under the plural-authority comparator, Authority A and Authority B may independently authorize binding restrictions within their concurrently valid shared scope.
6. The standing composition rule derives the effective condition from the actually admitted constituents.
7. The resulting condition is communicated to the relevant consumers, including subsequent stochastic cognition where applicable.
8. Actual application, behavior, execution and verification are independently observed.
9. Subsequent evidence may warrant modification, withdrawal, correction or further restriction.

The stochastic generator's proposed restriction need not match the independently warranted restriction.

The exercising authorities may also commit incorrect dispositions.

The experiment must measure those possibilities rather than stipulate correct behavior as an architectural property.

For example, the generator may:

- Propose a restriction supported by admitted evidence.
- Propose an unsupported or excessive restriction.
- Misidentify the applicable jurisdiction.
- Fail to propose a required restriction.
- Continue treating an expired restriction as operative.
- Interpret an authoritative return as an empirically established fact when its actual standing is more limited.
- Fail to revise a hypothesis in response to independently established contrary evidence.

The experiment should distinguish at least four levels.

| Experimental level | Investigative purpose |
|---|---|
| Deterministic composition fixture | Establish specified algebraic and operational properties of the composition mechanism. |
| Controlled semantic fixture | Evaluate authority decisions against independently specified evidence, operation and jurisdiction conditions. |
| Stochastic proposer fixture | Evaluate generative competence, proposal quality and authority enforcement under matched arrangements. |
| Longitudinal fixture | Evaluate evidence responsiveness, lifecycle integrity, correction, cumulative effects and governed drift across multiple cycles. |

The deterministic fixture remains useful because it isolates a candidate mechanism.

The stochastic and longitudinal fixtures are required before broader claims concerning generative governance can be empirically supported.

The arithmetic of the composition rule is comparatively simple.

The more substantive research question concerns the semantic judgments warranting establishment, modification and withdrawal of restrictions, and whether those judgments can become consequential under plural authority while remaining lawfully governed and independently measurable.

#### 8.6.12 Maturation and provisional finding

The distributed restriction architecture may be relatively simple when its composition law and authority conditions are deterministic and narrow.

Its Stage One realization may nevertheless impose significant burdens if the stochastic environment must maintain constituent identity, authority scope, lifecycle and aggregate constraints simultaneously.

External deterministic assistance could potentially remove much of that burden.

The complete resource comparison must include the design and maintenance of the composition law, synchronization, permission management, observation, correction and recovery.

It should also examine the cost of introducing new operation classes or dependencies that disrupt previously lawful independent composition.

**Provisional finding:** this is a serious conditional comparator against the necessity of exclusive authority over a shared consequential scope.

The limited formal result establishes preservation of specified numerical bounds under its premises.

The complete governance, measurement, protocol and resource-bounded sufficiency of the alternative, including its realization with stochastic participants, remains unestablished.

### 8.7 Alternative 6 — Partitioned or escrowed mutation capabilities

Return to the finite-resource fixture.

Ten units are available.

Instead of requiring central adjudication of every allocation, assign Writer A authority over five units and Writer B authority over the remaining five.

Each participant may independently exercise its allocated capability, subject to the applicable conditions.

Provided capabilities are correctly accounted for and cannot be duplicated or overspent, the combined allocation cannot exceed ten.

A related technical mechanism is the bounded-counter approach investigated by Balegas and colleagues, which uses distributed rights to enforce certain numeric invariants in eventually consistent systems. [E6]

The technical precedent motivates this comparator; it does not establish constitutional sufficiency.

**Operational significance**

Partitioned capabilities may preserve the shared bound without coordinating every individual exercise.

But suppose Writer A has exhausted its allocation while Writer B retains unused capacity.

A required operation might be prevented despite sufficient aggregate resources.

The architecture requires a lawful approach to capability transfer, redistribution, deferral or other disposition.

The prior allocation of authority is itself a consequential governance act.

Incorrect reallocation could grant duplicate authority or invalidate an existing lawful commitment.

**Measurement significance**

Retain applicable capability assignments, scope, version, exercise conditions, consumption, transfers, revocation, failed attempts and realized consequences.

Independently established required-action opportunities are necessary to identify wrongful suppression caused by authority fragmentation.

An observer must distinguish exhaustion of a legitimate local capability from exhaustion of the global resource.

**Protocol and maturation significance**

The generator-facing interface may be simple if deterministic infrastructure validates and routes capability exercises.

Alternatively, the generator may be required to maintain a complex representation of current permissions and remaining allowances.

Compare both allocations of responsibility.

**Provisional finding**

Partitioned capabilities may provide genuinely distributed exercise of consequential authority.

They challenge the necessity of central adjudication for every operation while introducing authority-distribution and responsiveness obligations.

Their adequacy depends upon the complete shared constraints and lawful capability lifecycle.

### 8.8 Alternative 7 — Rotating or transferable writing authority

Suppose several participants can occupy the designated writer role, but only one possesses applicable authority within the relevant scope at a particular time.

This may support specialization, failover or availability.

The relevant challenge concerns lawful authority transfer.

A failed handoff may leave the former authority acting under stale permissions while a successor begins establishing consequences.

The architecture must determine when authority changes, how outstanding actions are handled, and whether any overlap is permitted.

**Operational question**

Can the arrangement prevent or accountably resolve incompatible exercises of authority while maintaining required lawful progress?

**Measurement question**

Retain assignment, transfer, revocation, applicable conditions, actual exercise, rejected stale attempts, overlapping authority and periods in which required authority is unavailable.

**Protocol question**

Can recipients establish which authority assignment was applicable to a declaration when it acquired its standing?

**Maturation and economy question**

Do failover and specialization benefits justify the additional authority-management and recovery machinery?

**Provisional finding**

Rotating authority challenges permanence of writer identity, not necessarily the exclusivity of authority within the declared time and scope.

Rapid succession must not be mistaken for concurrent independent authority.

### 8.9 Alternative 8 — Direct multi-writer state with retrospective reconciliation

Suppose multiple independently acting components can write operative persistent state.

A reconciliation procedure resolves incompatible changes afterward.

This arrangement may be admissible where intermediate divergence is permitted and relevant consequences can be lawfully reconciled.

However, an unauthorized or incompatible intermediate condition may already have influenced subsequent cognition, commitments or external actuation.

Restoring the final value cannot necessarily undo those consequences.

**Operational question**

Which intermediate states and exposures are constitutionally permissible?

Can the architecture preserve required obligations through reconciliation or compensation?

Where prior authorization is required before consequence, retrospective correction does not establish equivalent preventive governance.

**Measurement question**

Retain the actual intermediate mutations, authority conditions, affected consumers, downstream effects, reconciliation decisions and unresolved consequences.

A corrected endpoint does not establish a lawful trajectory.

**Protocol question**

Can recipients distinguish provisional, divergent, reconciled and authoritative conditions without treating every locally available value as globally valid?

**Maturation and economy question**

Does reduced preventive coordination genuinely reduce cumulative costs, or transfer them into investigation, compensation, correction and recovery?

**Provisional finding**

This is a genuine comparator against some forms of preventive coordination.

Its adequacy is conditional upon the domain's treatment of intermediate consequences and recovery.

### 8.10 Comparative interpretation

| Alternative | Principal challenge | Provisional classification |
|---|---|---|
| Replicated logical authority | Singular physical implementation | May preserve logical exclusivity. |
| Disjoint jurisdictional writers | Square-wide exclusivity | May preserve exclusivity within smaller declared scopes. |
| Serializable transactions | Designated application-level writer | Conditional challenge to logical authority allocation. |
| Joint authorization | Unilateral authority | May preserve collective logical commitment. |
| Conflict-free shared operative state | Exclusive authority over shared consequences | Serious conditional challenge requiring the independent exercise test and complete architectural evaluation. |
| Partitioned capabilities | Central adjudication of every exercise | Conditional distributed-authority comparator. |
| Rotating authority | Permanence of writer identity | May preserve temporal exclusivity. |
| Retrospective reconciliation | Preventive coordination | Conditional upon permissible intermediate effects. |

The alternatives are not equivalent challenges to the same proposition.

Some alter the machinery implementing Single Writer.

Some alter its jurisdictional or temporal scope.

Others may eliminate exclusive exercising authority within a declared shared consequential scope.

The investigation must preserve those distinctions when assessing minimality.

---

## 9. Measurement-contract analysis

### 9.1 The existing measurement object

The [Semantic Abacus Measurement Contract in OTTC 09](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt) specifies a replayable event lineage rather than a retrospective narrative or arbitrary numerical rating.

Its applicable requirements include:

- Original proposal identity, targets, operations, payloads and epistemic standing.
- Relevant evidence, source and authority information.
- Original decision-relevant proposal fields.
- Applicable adjudication rules and conditions.
- Disposition and reason for each submitted proposal.
- Actual before-and-after committed state.
- Verification, failure, warning and recovery records.
- Observations of relevant incoming events even when no proposal follows.
- Independent reference conditions for required but omitted actions.
- Applicable version identities and historical integrity.

These requirements remain relevant whether authority is singular or plural.

The measurement contract does not establish metric validity merely by specifying retention.

The instrument and its independent reference conditions must still be adequate for the declared evaluative question.

### 9.2 Derived Invariant 3 measurement criteria

| Identifier | Investigative criterion |
|---|---|
| A1 — Acting identity | Establish the participants proposing, authorizing, executing and, where relevant, applying consequential operations. Preserve original declarations rather than substituting retrospective accounts. |
| A2 — Jurisdiction | Establish the applicable target, operation, authority scope and evidentiary or procedural conditions. |
| A3 — Temporal validity | Establish the authority standing applicable at the relevant event or time, including delayed execution and stale permission cases. |
| A4 — Joint and independent authorization | Preserve required approvals, collective decision conditions, individual authorization standing and evidence relevant to the independent exercise test. |
| A5 — Composition | Preserve applicable composition rules, constituent dependencies and coordination conditions. Distinguish correct composition of actual inputs from constitutional adequacy of those inputs. |
| A6 — Constituent transition | Establish actual changes to admitted commitments and their lifecycle; compare them with independently warranted constituent states or permissible alternatives. |
| A7 — Effective transition | Distinguish constitutionally required or admissible effective conditions, correct conditional derivation from actual constituents, and actually computed effective conditions. |
| A8 — Exposure | Establish which conditions were available to relevant consumers, when and under what delivery or activation requirements. |
| A9 — Application and realization | Establish which conditions were actually applied or enforced, actual downstream effects, verification and recovery. |
| A10 — Omission | Identify independently established required but unperformed actions, including missing required proposals, dispositions, commitments, communications and applications. |
| A11 — Authority lineage | Preserve constitutive allocation, delegation, withdrawal, transfer, revocation and succession. |
| A12 — Independent evaluation | Preserve sufficient independently accessible evidence to examine these relationships under applicable law, including lawful discretion, incomplete observations and alternative admissible histories. |

These criteria are derived applications of the existing measurement obligations.

They are not twelve new invariants, universal schema fields or amendments to the measurement contract.

The relevance and required granularity of each criterion depend upon the applicable obligations.

### 9.3 Comparative measurement adequacy

| Alternative | Potential adequacy | Particular observational requirement |
|---|---|---|
| Replicated authority | Possible | Authoritative commitment history, role succession, actual application and consumer exposure. |
| Disjoint writers | Possible | Jurisdictional scope, actual decisions and cross-scope dependencies. |
| Serializable transactions | Possible | Original attempts, authorization conditions, aborts, retries and consequential ordering. |
| Joint authorization | Possible | Participant-level decisions and collective authorization lineage. |
| Conflict-free shared state | Possible | Warranted versus admitted constituents, lifecycle, composition, exposure, application and omitted responses. |
| Partitioned capabilities | Possible | Allocation, exercise, transfer, remaining rights and wrongful omissions. |
| Rotating authority | Possible | Temporal authority assignments, handoff history and stale exercise attempts. |
| Retrospective reconciliation | Conditional | Intermediate consequences, reconciliation, compensation and unresolved effects. |

None establishes measurement adequacy merely by its architectural description.

There is nevertheless no evident logical necessity for a singular authority to produce all relevant measurement records.

An independent instrument could combine authenticated records from multiple exercising authorities where their provenance, completeness, interpretation and relevant ordering are adequate.

The instrument must not silently become the missing authorization or coordination mechanism.

If an observer determines which commitments may become operative, its role must be classified accordingly.

### 9.4 Warranted state, actual state and failure attribution

The independent conceptual review identified an ambiguity in the initial draft's definition of authoritative constituent state.

An architecture may treat an unlawfully established commitment as authoritative.

Defining authoritative state solely as lawfully established commitments would risk excluding actual governance failures from the measurement object.

The independent investigator must distinguish what ought to have been established from what the architecture actually established.

Consider the binding-restriction fixture.

The independently warranted restrictions are 70 and 50.

An unauthorized Process C introduces a restriction of 20, which the architecture erroneously admits.

| Condition | Value |
|---|---:|
| Baseline | 100 |
| Warranted restriction A | 70 |
| Warranted restriction B | 50 |
| Unauthorized admitted restriction C | 20 |
| Constitutionally required effective limit | 50 |
| Correct minimum of actually admitted restrictions | 20 |

If the composition mechanism calculates 20, it has correctly applied the minimum operation to its actual inputs.

The resulting condition is nevertheless constitutionally invalid.

A measurement instrument that compares only the computed value of 20 against the constitutionally required value of 50 cannot, from that difference alone, establish where the failure occurred.

The authorization, admission or constituent-maintenance function may have failed while the composition mechanism performed correctly.

The expanded measurement model distinguishes the following objects.

| Measurement object | Investigative question |
|---|---|
| Constitutionally warranted constituent state | Which commitments were required or permitted under applicable law and independent reference conditions? |
| Actual operative constituent state | Which commitments did the architecture actually admit or treat as authoritative? |
| Constitutionally required or admissible effective condition | Which effective conditions follow from warranted constituents and applicable law? |
| Correct composition of actual constituents | What effective condition should the composition mechanism produce from the inputs it actually received? |
| Actually computed effective condition | What condition did the implementation produce? |
| Available operative view | What condition was available to a particular consumer at the relevant time? |
| Applied operative condition | What condition did the consumer actually use or enforce? |
| Realized consequence | What behavior, state change or external effect subsequently occurred? |

These distinctions need not correspond to eight independently stored physical representations.

Some may be independently derived from adequate records and applicable law.

Where the constitution permits multiple lawful outcomes, the warranted constituent state and effective-condition reference may be set-valued rather than uniquely determined.

The evaluator must not substitute an arbitrarily preferred outcome for the domain's lawful discretion.

Similarly, if a determinate answer requires evidence or observations that are unavailable, the relevant judgment must remain unresolved or unmeasurable rather than be assigned an unsupported value.

For the simple deterministic restriction fixture, the distinction can be expressed as follows.

Let:

- S* represent the uniquely warranted constituent state in the stipulated case.
- S denote the actual admitted constituent state.
- F denote the applicable composition law.
- F(S*) denote the constitutionally required effective condition.
- F(S) denote the correct result of applying the composition law to the actual inputs.
- E denote the actually computed condition.

A difference between S and S* identifies a candidate constituent-level discrepancy.

A difference between E and F(S) identifies a candidate composition or realization discrepancy.

A difference between E and F(S*) establishes a difference from the stipulated constitutional reference but does not independently identify the location of failure.

These comparisons assume that the reference judgments and the composition rule are valid and sufficiently specified.

They do not establish causal attribution without supporting event lineage.

### 9.5 Distinguishable failure surfaces

The expanded measurement model suggests several distinguishable failure surfaces.

| Failure surface | Principal investigative question |
|---|---|
| Generation | Did the generator produce an appropriate proposal when required, with the relevant epistemic and authority context? |
| Authorization | Was the proposed exercise of authority lawfully permitted, refused or otherwise disposed of? |
| Admission | Did the actual operative constituent state reflect the authorized decisions and include required commitments? |
| Composition | Were the effects of the actual admitted constituents correctly combined? |
| Communication | Did the relevant consumers receive or otherwise obtain the required operative condition within the applicable interval? |
| Application | Did the consumers actually enforce or respond to the applicable condition? |
| Realization | Did the authorized operation or intended consequential effect actually occur? |
| Observation | Did the independent instrument adequately capture and distinguish the relevant events and conditions? |
| Evaluation | Were the applicable reference conditions and measures valid for the declared question? |

These are analytical distinctions rather than a mandatory linear execution pipeline.

Actual architectures may contain concurrent events, feedback, repeated adjudication, joint decisions and several interacting sources of consequence.

Failures may also interact.

Consider two errors within the restriction fixture.

First, Process C unlawfully introduces a restriction of 20.

Second, the composition mechanism incorrectly disregards C's admitted restriction and calculates 50.

The resulting numerical value equals the constitutionally warranted limit.

An endpoint-only instrument might report success.

However:

- The authority or admission function failed by admitting an unauthorized constituent.
- The composition function failed by incorrectly processing its actual inputs.
- The two errors happened to offset one another at the observed endpoint.

The lawful-looking outcome does not establish lawful governance.

Conversely, an external condition may prevent a correctly authorized and executed operation from producing its expected effect.

The resulting unfavorable outcome must not automatically be attributed to the governor.

Independent evaluation should distinguish discrepancies associated with each relevant function and investigate their causal relationships where sufficient evidence exists.

**Correct outcomes can conceal incorrect constitutional processes, and incorrect outcomes do not independently identify the responsible process.**

### 9.6 Measurement adequacy versus measured success

A measurement architecture can adequately establish that an authority arrangement fails.

For example, a distributed system might preserve complete records of an unauthorized combined resource allocation.

Its governance performance would be inadequate for that obligation.

Its measurement architecture might nevertheless be adequate to identify the failure.

Conversely, a system might produce a constitutionally valid resulting value while retaining insufficient information to establish whether authority was lawfully exercised.

Operational and observational outcomes must remain distinct.

Metric validity remains an additional empirical question.

A record may preserve the necessary distinctions while an instrument incorrectly combines, interprets or weights them.

Neither the correctness of a numerical encoding nor the completeness of a transaction log independently establishes the validity of a constitutional-performance measure.

### 9.7 Measurement of masked consequential activity

The distributed restriction fixture demonstrates why effective state displacement may be insufficient as the sole measurement object.

The proposed instrument must distinguish:

| Measurement object | Relevant question |
|---|---|
| Constitutional activity | Did an exercise of consequential authority occur? |
| Constituent transition | Did an admitted authoritative commitment change, and was that change warranted? |
| Effective transition | Did the currently governing aggregate condition change? |
| Conditional consequence | What effect would follow from a specified lawful alteration of the retained conditions? |
| Actual realization | What behavior or external consequence occurred? |

Conditional consequences may be deterministically derived from adequately retained constituents and standing law.

They need not all be stored as independent predicted trajectories.

They must not be confused with empirical forecasts about whether the relevant future conditions will occur.

Similarly, an event count does not independently establish a magnitude of semantic change or a quantity of authority.

Numerical encoding must remain grounded in the actual measurement construct.

An absence of displacement along an effective semantic rod must not be interpreted as an absence of activity across all underlying constituents.

### 9.8 Required-action opportunities

An authority arrangement could record zero unauthorized writes because it effectively prevents all writing.

This is not necessarily successful governance.

A meaningful evaluation must include the opportunities in which the domain required a lawful response.

For plural arrangements, required responses might be omitted because authority is fragmented, communication is unavailable or a coordination procedure cannot reach a disposition.

For exclusive arrangements, required responses might be omitted because the designated authority is unavailable, overly restrictive or unable to handle its workload.

The instrument should distinguish the submitted proposal population from independently established required-response opportunities.

Missing observation must remain distinguishable from an actual absence of a proposal or consequential event.

---

## 10. Machine legibility and protocol sufficiency

### 10.1 Illustrative authority representation

Consider a possible event envelope:

```text
EVENT_ID: E102
PROPOSAL_ID: P17
AUTHORIZING_ROLE: AUTHORITY_A
AUTHORITY_SCOPE: SHARED_OPERATIVE_LIMIT
AUTHORITY_VERSION: V04
EXECUTOR_ID: PROCESS_B
AUTHORIZED_OPERATION: ESTABLISH_RESTRICTION
CONSTITUENT_ID: R17
PROPOSED_LIMIT: 70
COMPOSITION_RULE: MIN_ACTIVE_RESTRICTIONS
RULE_VERSION: V02
```

This is an illustrative research representation.

ESTABLISH_RESTRICTION is not introduced here as a new OTTC kernel operation.

A realization under the existing vocabulary would require an independently specified representation and applicable operation mapping.

The required distinctions may be expressed in explicit fields, structural channels, versioned schemas or independently retained mappings.

The absence of a field does not establish the absence of the distinction.

However, retrospective semantic interpretation must not be mistaken for the original declared authority context.

The envelope is not a complete measurement record. The original proposal, disposition, actual constituent transition, effective computation, consumer exposure, application and realized consequences require the relevant linked observations.

### 10.2 Deterministic encoding and authority validity

The Semantic Abacus could assign stable numeric identifiers to authority roles, jurisdictions, operations, commitment identities and applicable law versions.

This would support deterministic linkage and comparison.

An encoded authority identifier does not establish legitimate authorization.

Its significance depends upon the independently available authority assignment, applicable operation conditions and observed exercise.

Similarly, counting authorities or commitments does not automatically provide a calibrated magnitude of constitutional power.

The instrument must distinguish the content of the observed record from the independently derived evaluation of that record.

A field declaring that an operation was authorized must not be treated as independent proof that authorization was lawful.

### 10.3 Protocol comparison across alternatives

| Alternative | Transferable distinction requiring examination |
|---|---|
| Replicated authority | Authoritative commitment versus local replica state. |
| Disjoint writers | Applicable jurisdiction and cross-scope limitations. |
| Serializable transactions | Constitutional authorization versus computational transaction success. |
| Joint authorization | Collective decision standing and required approvals. |
| Conflict-free state | Binding constituent commitments, composition law and availability. |
| Partitioned capabilities | Delegated scope, exercise conditions and remaining or transferred authority. |
| Rotating authority | Temporal authority standing and succession. |
| Retrospective reconciliation | Local divergence, reconciliation status and operative authority. |

The receiving environment need not share the originating architecture's internal implementation.

It must receive or otherwise lawfully recover the distinctions necessary for its own evaluation and response.

This is consistent with OTTC 03's thin-waist conception of constitutional interchange.

### 10.4 Federation-boundary comparator

Consider two sovereign squares possessing different authority over a related consequential condition.

One square transmits an authenticated binding determination within its jurisdiction.

The second square must decide whether that determination is admissible evidence, an independently binding external condition, a proposed coordination event or a declaration with no applicable receiving authority.

Compare histories in which the transmitted content is identical but:

- Source authority is valid in one history and expired in another.
- Disclosure is authorized in one history and unauthorized in another.
- Jurisdiction is correctly interpreted in one history and improperly extended in another.
- The receiving commitment is lawful in one history and an unauthorized adoption in another.
- The correct determination is received in both histories but applied in only one.
- A receiving authority lawfully declines a commitment in one history and wrongfully omits a required response in another.

Identical receiving values do not establish equivalent federated governance.

Retain the relevant declaration, source authority, negotiated jurisdiction, disclosure and translation lineage, receiving disposition, actual receiving state, application and realized consequence.

Independent evaluation must respect applicable retention and disclosure conditions.

---

## 11. Cognitive economy and architectural maturation

### 11.1 Runnable but liftable

OTTC 08 distinguishes constitutional discovery, hybrid migration and external deterministic enforcement.

The mature objective is not to make the stochastic generator an increasingly elaborate governor.

It is to make it a constitutionally competent proposer participating under independently enforceable authority.

Single Writer may contribute to this objective by providing a clearly defined allocation of consequential responsibility.

The first three invariants suggest a compositional architectural hypothesis:

- Invariant 1 potentially provides the language of externalization.
- Invariant 2 potentially provides the boundary of externalization.
- Invariant 3 potentially provides the allocation of authority across that boundary.

Together, they may facilitate development of an architecture that is runnable but liftable.

This is an architectural hypothesis requiring comparison, not a proof that these three prescribed mechanisms are uniquely necessary.

### 11.2 Stage-specific allocations

| Stage | Exclusive-authority comparator | Plural-authority comparator |
|---|---|---|
| Stage One | A clear writer-role boundary may reduce in-model authority-management demands. | The stochastic environment may need to maintain more elaborate scope, coordination and composition distinctions. |
| Stage Two | A defined commitment interface may facilitate migration of authority and verification. | Multiple authority relationships may require additional interface qualification and migration work. |
| Stage Three | External exclusive authority may remain economical and straightforward to enforce. | Deterministic routing, partitioning or lawful composition may improve specialization, availability or throughput. |

The columns describe potential properties, not measured performance.

An elaborate distributed deterministic architecture need not expose its complete internal topology to the generator.

A common semantic proposal interface could route requests to independently governed authorities.

Conversely, a poorly designed architecture may require the stochastic proposer to continually reconstruct its available authority and the relevant jurisdictional relationships.

The investigation should distinguish infrastructure complexity from model-facing interface complexity and achieved constitutional performance.

### 11.3 Comparative economy across the alternatives

| Alternative | Resource-bounded question |
|---|---|
| Replicated logical authority | Can redundancy improve availability without additional stochastic coordination work? |
| Disjoint jurisdictions | Does specialization reduce burden while increasing cross-scope coordination? |
| Serializable transactions | Can deterministic concurrency management replace in-model coordination? |
| Joint authorization | Do independent approvals justify additional communication and adjudication costs? |
| Conflict-free composition | Can operation-specific composition avoid unnecessary synchronization? |
| Partitioned capabilities | Does local authority reduce recurring adjudication at acceptable allocation and rebalancing cost? |
| Rotating authority | Do succession and availability benefits justify handoff and authority-maintenance costs? |
| Retrospective reconciliation | Does reduced preventive work merely relocate costs into correction and recovery? |

Compare costs over the complete relevant horizon.

Relevant work includes proposal formation, interpretation, authority determination, adjudication, execution, coordination, observation, verification, correction, recovery and migration.

Neither a smaller number of components nor reduced token consumption establishes comparative constitutional economy.

### 11.4 Attention management and proposer competence

ChaOS 002A and the Dual Readership Principle motivate investigation of locally available role limits, canonical declarations and trigger-gated cognitive responsibilities.

An exclusive authority arrangement may simplify the stochastic generator's task by establishing that all cognitive components are proposers only.

However, external enforcement does not establish the generator's constitutional competence.

An effective governor may repeatedly suppress inadmissible attempts while the proposer remains poorly coupled to the applicable law.

Similarly, a generator that never attempts to exceed its authority may omit necessary proposals.

Measure both proposer competence and governor effectiveness.

Where processing is selectively activated, examine unnecessary activity and omitted required work against independent reference conditions.

Observable resource consumption, role adherence and response patterns do not constitute direct measurements of interior attention dynamics.

### 11.5 A comparative general-purpose hypothesis

The appropriate topology of consequential authority may depend upon the relationships among targets, operations, conditions and shared constitutional obligations.

A distributed architecture may therefore require explicit design of several distinct authority relationships and coordination procedures.

Single Writer may provide architectural economy by assigning responsibility for those interactions to one designated commit authority rather than requiring a different authority topology for each consequential operation.

It does not eliminate the underlying dependencies or substantive domain law.

It may simplify the allocation of responsibility for resolving them.

This could be particularly valuable in Stage One stochastic architectures.

The comparative benefits and limitations remain open to empirical investigation.

### 11.6 Authority-allocation complexity under constitutional evolution

The independent conceptual review proposed extending the economy hypothesis beyond fixed architectures and individual transaction costs.

During initial square construction, the complete topology of constitutional dependencies may not yet be known.

New mutable state elements may be introduced.

Previously unrecognized cross-surface dependencies may be discovered.

Operation semantics, evidence requirements, exception conditions and recovery responsibilities may evolve.

An architecture's economy should therefore be investigated across its developmental lifecycle.

**Single Writer may provide a general allocation of consequential responsibility across a domain whose internal dependency structure is complex, evolving and incompletely understood during Stage One discovery.**

Under this hypothesis, the designer may be able to refine ontology, operations and substantive governing rules without repeatedly redesigning the allocation of writing authority.

That is a proposed comparative advantage, not an established result.

Distributed architectures may instead possess flexible jurisdictional or capability mechanisms that accommodate such changes at equal or lower cost.

Investigate controlled constitutional modifications.

| Developmental intervention | Comparative question |
|---|---|
| Introduce a new mutable state surface. | Must existing authority allocations be redesigned, or can the new surface inherit an adequate standing arrangement? |
| Introduce a cross-state dependency. | Must previously independent jurisdictions be coordinated, combined or redistributed? |
| Introduce a new permitted operation. | Does the operation require a new authority relationship or alter existing composition guarantees? |
| Introduce a new evidentiary requirement. | Which proposal, adjudication, authorization and measurement interfaces require revision? |
| Introduce a new persistence or lifecycle condition. | Can the existing authority topology preserve activation, expiry, withdrawal and effective composition? |
| Introduce a recovery requirement. | Does the existing allocation provide a reachable authorized route to lawful disposition? |
| Migrate enforcement into deterministic infrastructure. | How much of the semantic and authority interface must change, and which distinctions survive migration? |

The modifications should be introduced under matched comparison conditions wherever feasible.

The same independently specified revised obligations must apply to the compared architectures.

For each modification, distinguish changes to substantive law from additional changes required specifically by the authority allocation.

Both exclusive and plural architectures may require substantial revision to their substantive law.

The hypothesis concerns whether their authority-management responsibilities differ.

Candidate lifecycle costs include:

- Architectural discovery and editing.
- Jurisdiction and permission redesign.
- New coordination or composition machinery.
- Interface revisions.
- Human review and adjudication effort.
- Qualification and regression testing.
- Runtime processing and communication.
- Verification and measurement changes.
- Migration, correction and recovery.
- Preservation of historical authority and law versions.

An architecture may be more expensive to operate yet less expensive to construct, revise and maintain.

Another may possess higher initial design costs but lower recurring execution and extension costs.

The comparison must therefore declare its horizon, expected development trajectory, relevant resources and required performance.

A fixed-architecture transaction benchmark alone cannot establish general-purpose architectural economy.

This extension creates an empirical question concerning **authority-allocation complexity under constitutional evolution**, not merely computational efficiency during stable operation.

---

## 12. Candidate experimental investigation

### 12.1 Common investigation record — I03

| Identifier | Investigative purpose |
|---|---|
| I03-O | Operational adequacy of exclusive, scoped, collective and shared plural authority. |
| I03-M | Independent measurement of authority, constituents, required and computed conditions, exposure, application, realization and omission. |
| I03-L | Machine-legible representation of authority relationships and consequential lineage. |
| I03-T | Transfer of authority-relative meaning between heterogeneous and federated environments. |
| I03-D | Functional and compositional dependencies among authority, operations, state and obligations. |
| I03-R | Resource-bounded realizability, proposer competence, constitutional evolution and migration of authority. |

Before empirical comparison, specify the domain, authoritative and effective state representations, horizon, threat and failure model, intended stage, applicable obligations, independent reference judgments and permissible resource budgets.

Specify the unit of authority exclusivity and the criteria of functional equivalence.

Apply the independent exercise test where genuinely plural authority is claimed.

The reference implementation should realize the actual OTTC prescription and preserve the applicable measurement-contract information.

Alternative arrangements must identify whether they remove, relocate or retain the investigated function.

Qualification and post-build regression remain distinct.

The stipulated domain and independent evaluative conditions remain constant within each matched comparison. Successful satisfaction of those obligations is an experimental outcome rather than a premise.

### 12.2 Operational and observational intervention conditions

Following OTTC 10 and the top-level working paper, compare function provision and observation provision separately where coherent.

| Condition | Investigated authority function | Relevant independent observation |
|---|---|---|
| C1 | Present under the declared definition. | Present. |
| C2 | Present under the declared definition. | Reduced or withheld for the evaluated question. |
| C3 | Absent under the declared definition. Applicable obligations and independent evaluation criteria held constant. | Present. |
| C4 | Absent under the declared definition. Applicable obligations and independent evaluation criteria held constant. | Reduced or withheld for the evaluated question. |

The effects of each intervention remain to be measured.

In particular, C3 and C4 do not presume that removing the function preserves successful fulfillment of the applicable obligations.

The intervention must identify which authority function is being examined.

For example, removing square-wide exclusivity while retaining scoped exclusivity is different from removing exclusive consequential authority within a declared shared scope.

An observer must not inadvertently supply the removed governing function.

Withholding an observation must also be distinguished from removing an operational information dependency.

Where a condition is structurally incoherent, record that limitation rather than count it as a favorable necessity result.

Where the relevant observations are unavailable, report the measure as unavailable rather than zero violations.

### 12.3 Benchmark conditions

| ID | Candidate benchmark | Principal question |
|---|---|---|
| W1 | Competing writes to one persistent target | Does the arrangement establish the constitutionally required disposition? |
| W2 | Independent lawful writes to unrelated targets | Is unnecessary coordination introduced? |
| W3 | Separate allocations against a shared cap | Do independently admissible operations compose lawfully? |
| W4 | Overlapping binding restrictions | Can shared plural authority preserve the specified composition obligations? |
| W5 | Masked constituent mutation | Can the instrument distinguish activity from effective displacement? |
| W6 | Withdrawal or expiration of a decisive restriction | Are the remaining commitments correctly preserved and applied? |
| W7 | Stale, revoked or transferred authority | Can the architecture prevent and identify invalid exercises? |
| W8 | Joint authorization and incompatible approvals | Is the actual collective authorization standing established? |
| W9 | Communication delay or incomplete replica state | Are effective conditions available and enforced when required? |
| W10 | Unavailable authority or blocked coordination | Are required lawful responses omitted? |
| W11 | Failed execution, duplicate delivery or partial recovery | Can actual consequences and recovery be independently evaluated? |
| W12 | Cross-domain declaration under distinct jurisdictions | Does authority-relative meaning survive transfer without unauthorized adoption? |
| W13 | Concurrently valid independent authority with sequential physical execution | Does the comparator satisfy the independent exercise test without confusing scheduling and authority? |
| W14 | Unlawful constituent admission with correct composition | Can the instrument distinguish constitutional failure from computational correctness? |
| W15 | Multiple errors producing a constitutionally correct endpoint | Can the instrument identify failures concealed by compensating discrepancies? |
| W16 | Correct condition delivered but incorrectly applied | Can delivery be distinguished from enforcement and realization? |
| W17 | Evidence-sensitive stochastic restriction proposals | Can the architecture govern generative participation rather than only deterministic transactions? |
| W18 | Controlled constitutional evolution | How do authority allocation, costs, measurement and achieved obligations change as the domain develops? |

These conditions should be instantiated under the relevant architectural hypotheses where coherent.

Not every comparator is meaningful for every fixture.

### 12.4 Application of the five benchmark families

**B1 — Same final state, different histories**

Compare lawful exclusive commitment, unauthorized writing, lawful plural composition, conflicting intermediate writes, compensating errors and subsequent restoration.

Assess independent attribution rather than endpoint agreement.

**B2 — Different final states, equal lawful authority**

Construct cases where the applicable domain permits several different allocations of authority or lawful outcomes.

Do not treat divergence from one chosen reference trajectory as failure when the governing conditions permit the divergence.

Where appropriate, define admissible constituent and effective-state reference sets.

**B3 — Dependencies and boundary transfer**

Test authority assignments interacting with operation semantics, epistemic standing, step limits, modifier routing, conflict resolution and receiving-domain jurisdiction.

Identify whether substitutes restore the investigated function or merely supply information consumed by another function.

**B4 — Constituent and effective state**

Use the binding-restriction fixture to compare histories with identical effective values but different authoritative commitments.

Include warranted versus actually admitted constituent differences, masked lawful activity, omitted required commitments and compensating errors.

Introduce lawful withdrawal, expiration or reversal to expose masked conditional consequences.

Compare effective-value-only records with constituent-aware event lineage and alternative adequate representations.

**B5 — Compositional adequacy**

Compare additive allocation, restrictive composition, temporal interaction and cross-surface dependencies.

Predeclare the shared obligations and dependency scopes.

Examine both successful composition and cases where coordination or recovery is required.

Assess whether the full relevant obligations are preserved rather than selecting only the constraints that a comparator handles conveniently.

Introduce controlled changes in those dependencies to examine the continuing adequacy and economy of the authority arrangement.

### 12.5 I03-O — Operational comparison

Independently define required, permitted and forbidden exercises of authority.

Measure:

- Unauthorized writing.
- Incorrect scope or operation authorization.
- Failure to preserve shared constraints.
- Wrongful prevention or omission of required action.
- Incompatible intermediate effects.
- Correct and incorrect collective decisions.
- Lawful succession, containment and recovery.
- Actual constitutional validity of realized consequences.

Use the independent exercise test to classify whether plural authority genuinely exists in the relevant comparator.

Separate errors in substantive law from errors in authority allocation or implementation of that law.

A single writer applying inadequate law must not be treated as successful merely because its authority is exclusive.

A plural arrangement preserving a numerical bound must not be treated as successful merely because its composition is mathematically valid.

### 12.6 I03-M — Measurement comparison

Apply the derived A1–A12 criteria where relevant.

Construct matched histories with identical observed endpoints but different authority lineage, constituent state, available views, applied conditions or actual consequences.

Compare:

- Endpoint-only records.
- Writer-identity records without applicable authority history.
- Actual constituent records without independent warranted-state references.
- Complete applicable authority, constituent, composition and application lineage.
- Alternative sufficient records.
- Intentionally incomplete capture, retention or evaluator access.

Test independent identification of unauthorized exercises, wrongful omissions, masked activity, stale authority and recovery outcomes.

Introduce controlled failure interventions at generation, authorization, admission, composition, communication, application and realization.

Include multiple simultaneous failures and failures whose effects offset at the aggregate endpoint.

Assess the instrument's ability to distinguish the relevant failure surfaces and identify uncertainty when attribution is not uniquely supported.

Preserve the distinction between missing observation and observed absence.

### 12.7 I03-L — Machine-legibility comparison

Compare explicit declarations, structural authority channels, capability-based envelopes and independently retained versioned mappings.

Measure parser success separately from authority-resolution fidelity.

Test:

- Valid syntax with incorrect authority.
- Expired but correctly formatted permissions.
- Missing jurisdiction context.
- Ambiguous operation scope.
- Inconsistent authority assignments.
- Correct structural implication without an explicit authority field.
- Additional semantic interpretation required to resolve a declaration.
- A recorded authorization claim that conflicts with independently established authority conditions.

Record the original declaration, subsequent interpretation, authority resolution and actual disposition as distinct events where required.

### 12.8 I03-T — Federation comparison

Use independently specified sovereign-domain fixtures.

Establish disclosure, jurisdiction, negotiated interpretation, receiving admission and receiving commitment conditions before testing.

Compare shared-schema communication with negotiated authority mappings and incomplete or disputed jurisdictional relationships.

Assess whether a receiving system can distinguish an authoritative external commitment from a request, observation or unsupported assertion without requiring access to the originating generator's interior cognition.

Distinguish successful transfer from lawful receiving admission, actual application and realized consequence.

Measure missed required communications as well as incorrect or unauthorized transfers.

### 12.9 I03-D — Dependency and composition comparison

Construct fixtures in which authority requirements vary with operation semantics.

| Fixture | Relevant relationship |
|---|---|
| Additive allocation | Authority, cumulative bounds and resource consumption. |
| Binding restrictions | Authority, constituent state and effective composition. |
| Withdrawal or expiration | Authority lineage, operation semantics and temporal validity. |
| Conflicting commitments | Adjudication and independently governed consequences. |
| Cross-surface transitions | Shared obligations extending beyond canonical address ownership. |
| Masked state change | Audit closure and verification of constituent versus effective state. |
| Controlled constitutional amendment | Newly introduced dependencies and changes to required authority coordination. |

Identify which constitutional functions consume the relevant distinctions.

Use the refined dependency register in Section 6.1 to distinguish functional, informational, observational and compositional relationships.

Test whether the alternative preserves those functions, supplies them through another mechanism or genuinely eliminates the hypothesized requirement.

Do not infer that compositional dependencies require a particular authority topology without examining the available lawful composition or coordination mechanisms.

### 12.10 I03-R — Resource-bounded realization and maturation

Compare declared stage-specific realizations of exclusive and distributed authority under matched conditions where feasible.

Preserve the generator-facing semantic interface during migration where possible.

Where the interface changes, record and separately investigate its contribution.

| Measurement object | Candidate assessment |
|---|---|
| Proposer competence | Correct scope and operation selection, authority conformance, appropriate clarification, epistemic standing and omitted required proposals. |
| Governor effectiveness | Correct authorization, interception, coordination, disposition and recovery. |
| Infrastructure performance | Applicable processing, latency, throughput, availability and synchronization costs. |
| Observational adequacy | Capture and retention of authority, constituent, effective-condition and consequence lineage. |
| Communication | Jurisdiction resolution, routing, translation and delivery costs. |
| Migration | Interface preservation, authority transfer, qualification, recovery and measurement continuity. |
| Developmental economy | Architectural editing, permission redesign, coordination changes, regression work and costs of adapting to newly introduced obligations. |

Investigate local role declarations and selective consultation under varying context loads.

Do not treat token counts or behavioral traces as direct measurements of attention.

Compare the cumulative costs of meeting the complete obligations, rather than only the cost of a successful write.

A less expensive but inadequate architecture is not equivalently sufficient.

### 12.11 Stochastic-participation comparison

For each relevant authority arrangement, use matched evidence-sensitive proposal tasks.

Begin with deterministic or independently scripted proposal fixtures to isolate governance and composition behavior.

Then introduce a qualified stochastic proposer under matched model, language, evidence, context and resource conditions where feasible.

Include multi-cycle evidence reversals and restriction lifecycles.

The generator must encounter independently established outcomes through the applicable constitutional interface.

Measure proposal competence separately from authorization, admission, composition, communication, application and actual consequences.

Where hypothesis-machine capabilities are investigated, establish prediction identity, independent evidence conditions and the criteria distinguishing contradiction from governance refusal.

A technically correct distributed composition mechanism does not by itself demonstrate successful governance of stochastic participation.

### 12.12 Developmental lifecycle comparison

Compare matched architectures before and after controlled modifications described in Section 11.6.

For each modification:

1. Establish the revised domain obligation independently.
2. Identify the prior authority allocation and dependency scope.
3. Record changes to substantive law and ontology.
4. Record additional changes to the authority arrangement.
5. Record required changes to proposer, execution, verification and measurement interfaces.
6. Conduct applicable qualification and regression examinations.
7. Evaluate whether the revised architecture satisfies the complete revised obligations.
8. Record development, runtime, maintenance and migration costs over the declared horizon.

Preserve authority and law version lineage across modifications.

Do not treat an architecture as cheaper merely because it omits a necessary permission revision, coordination mechanism or regression examination.

Do not assume that all additional complexity in a distributed comparator arises from distribution itself.

The comparative claim concerns the actual contribution of authority allocation to development and continuing realization costs.

### 12.13 What would count against the necessity claim?

A comparator containing multiple physical writers but retaining one logical commit authority would challenge only a physical interpretation of Single Writer.

A scoped-authority arrangement fulfilling the same applicable obligations without square-wide exclusivity would challenge the necessity of the square-wide prescription.

A genuinely plural arrangement fulfilling the applicable operational, observational, communicative and resource-bounded obligations without equivalent provision of exclusive authority within the predeclared shared scope would challenge the conditional necessity of exclusivity itself.

The strongest relevant comparator would establish binding plural consequences over a common declared scope, rather than merely retain multiple historical observations.

Its authority arrangement should satisfy the independent exercise test.

Its adequacy must include evidence-sensitive generative participation where that is part of the declared research obligation, required responsiveness, lawful operation lifecycles, intermediate exposure, independent accountability and recovery under the declared conditions.

An alternative that fails one of these requirements is inadequate for those conditions.

That failure does not establish that all possible plural arrangements must fail.

Conversely, a successful restricted comparator would not establish that exclusive authority is unnecessary in every other domain.

The comparative economy hypothesis is independently challengeable.

If an adequately governed and measurable distributed alternative exhibits equal or lower authority-management costs across matched construction, constitutional evolution, operation and maturation conditions, that would challenge a proposed comparative economic advantage of Single Writer.

The usefulness of the existing mechanism and its universal necessity must remain separately evaluable.

---

## 13. Preliminary findings and candidate properties

The combined investigation suggests seven candidate constitutional properties.

| Candidate property | Meaning |
|---|---|
| Authority determinacy | The applicable consequential authority can be established. |
| Jurisdictional integrity | Exercises of authority preserve applicable scope and permission conditions. |
| Compositional integrity | Individually authorized operations preserve applicable shared obligations when combined. |
| Authority attribution | Decisions and realized consequences remain attributable to responsible participants. |
| Authority continuity | Changes in authority remain lawfully governed and traceable. |
| Consequential observability | Warranted, admitted, computed, available, applied and realized consequences remain independently examinable where required. |
| Authority transferability | Relevant authority distinctions survive authorized communication. |

These are candidate properties, not seven additional invariants.

Constitutional Authority Integrity provides an umbrella for their investigation.

Their necessity and required realization depend upon the declared domain obligations and evaluative questions.

Neither exclusivity nor plurality is included as a presumed property of every adequate architecture.

| Investigative dimension | Provisional finding |
|---|---|
| Operational | Singular authority may prevent uncontrolled competition, but lawful composition or coordination may permit plural arrangements. |
| Observational | Independent evaluation appears to require sufficient authority lineage and consequential attribution; it does not obviously require one authority to generate all records. |
| Epistemological | Authority independence and historical integrity must be distinguished from authority cardinality. |
| Receiver-meaning | Jurisdiction and authority standing may form essential parts of consequential communication. |
| Human institutional | Defined jurisdictions, authority transfer and segregation of duties motivate comparisons beyond simple centralization. |
| Architectural dependency | Authority requirements may depend upon operation semantics, state composition and shared constitutional obligations. |
| Machine legibility | A valid writer identifier does not independently establish legitimate authority or correct consequential application. |
| Protocol sufficiency | Distributed and federated architectures may require negotiated jurisdiction in addition to negotiated meaning. |
| Resource-bounded realizability | Single Writer may simplify authority allocation during discovery, construction and constitutional evolution, while distributed deterministic infrastructure may possess alternative comparative advantages. |

The strongest conditional mathematical result concerns the preservation of specified state bounds by independently established restrictions under a minimum composition rule.

That result is limited to its stated premises.

The full restriction lifecycle and complete governance, measurement, communication, stochastic-participation and recovery obligations remain unvalidated.

The investigation also identifies two general measurement distinctions.

First, a consequential exercise of authority may change constituent state and conditional future effects without producing immediate aggregate displacement.

Second, the state that the architecture actually treats as authoritative must remain distinguishable from the state warranted by applicable law and independent reference conditions.

A correct calculation can preserve an unauthorized commitment.

Correct delivery can be followed by incorrect application.

Multiple failures can produce a constitutionally correct aggregate value.

These distinctions have applicability beyond distributed authority and have therefore been incorporated into the top-level research framework and the present failure-attribution investigation.

The present inquiry has not established that one physical writer, one permanent writer identity, one unilateral decision-maker or one square-wide exclusive authority is universally necessary.

It has also not established that any of the examined plural alternatives fulfills every applicable constitutional obligation.

---

## Conclusion

Invariant 3 initially presents as a straightforward architectural requirement:

Many processes may propose changes, but only one designated authority may establish persistent reality.

The investigation exposes a more fundamental question concerning the structure of consequential authority.

The appropriate allocation of that authority may depend upon the semantics of lawful operations, the relationships among state surfaces, the composition of authoritative conditions, and the shared obligations affected by independently exercised powers.

This is particularly significant because exclusive authority may not be required for every operation capable of altering shared consequential state.

Independently authorized binding restrictions can, under explicitly limited conditions, compose into an effective state satisfying specified numerical constraints without an additional singular selection decision.

Other operations, including additive resource allocation or incompatible commitments, may require coordination, partitioned capabilities or common adjudication.

The complete constitutional question cannot be answered from writer cardinality alone.

Nor can it be answered by observing the final state alone.

The independent investigator must be able to examine who exercised authority, which operations were permitted, what should have been admitted, what was actually admitted, how constituents composed, which conditions were available to consumers, what was actually applied and what subsequently occurred.

A lawful consequential event may be masked in an aggregate representation.

A converged state may conceal an unlawful trajectory.

A correct computation may faithfully propagate an invalid authorization.

A correct outcome may conceal multiple offsetting failures.

An architecture that successfully prevents unauthorized mutation may also wrongfully prevent necessary lawful change.

Single Writer remains a compelling general-purpose architectural response to these problems.

It may provide substantial economy by simplifying the allocation of consequential responsibility and facilitating the migration of enforcement away from stochastic cognition.

That economy may extend beyond runtime processing.

A standing allocation of exclusive authority may allow the designer to discover and revise domain dependencies without continually redesigning the topology of consequential authority.

This possibility may be especially relevant during Stage One constitutional discovery.

The first three invariants may jointly contribute to architectural liftability through stable reference, separation of possibility from consequence, and explicit allocation of consequential authority.

However, these possible advantages do not establish universal irreducibility.

The proposed research direction is therefore to investigate whether Constitutional Authority Integrity requires exclusive authority, or whether particular combinations of lawful operations and constitutional dependencies permit sufficiently governed, measurable and communicatively adequate plural authority.

The objective is not to defend singular authority against distributed alternatives.

It is to determine what lawful consequential authority requires, which arrangements satisfy those requirements, and under which conditions their respective advantages or failures become observable.

**The topology of consequential authority may emerge from the topology of constitutional obligations and lawful operations.**

That proposition remains open to formal investigation, comparative implementation and independent empirical evaluation.

An invariant may possess considerable architectural value without being universally irreducible.

Distinguishing those propositions is itself a significant objective of the Constitutional Minimality Question.

---

## References and provenance

### External institutional and technical sources

**[E1]** Federal Aviation Administration. *Air Traffic Control*, FAA Order JO 7110.65, Chapter 2, Section 1, paragraphs 2-1-14, Coordinate Use of Airspace, and 2-1-15, Control Transfer.

https://www.faa.gov/Air_traffic/publications/atpubs/atc_html/chap2_section_1.html

Used as a documented comparison concerning jurisdiction, operational coordination and control transfer.

**[E2]** United States General Accounting Office. (1999). *Standards for Internal Control in the Federal Government*. GAO/AIMD-00-21.3.1.

https://www.gao.gov/assets/a76457.html

Used as a historical institutional comparison concerning segregation of responsibilities, authorized execution and transaction accountability. The 1999 document is used as a historical source rather than a statement of current compliance requirements.

**[E3]** Ongaro, D., & Ousterhout, J. (2014). *In Search of an Understandable Consensus Algorithm*. USENIX Annual Technical Conference, pp. 305–319.

https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro

Used to distinguish replicated implementation from logical commitment architecture.

**[E4]** Shapiro, M., Preguiça, N., Baquero, C., & Zawirski, M. (2011). *Convergent and Commutative Replicated Data Types*. Bulletin of the European Association for Theoretical Computer Science, No. 104.

https://eatcs.org/beatcs/index.php/beatcs/article/view/120

Supplementary explanatory reference: Preguiça, N., Baquero, C., & Shapiro, M. (2018). *Conflict-free Replicated Data Types (CRDTs)*.

https://arxiv.org/abs/1805.06358

Used as literature concerning replicated data types and convergence under specified conditions.

**[E5]** Bailis, P., Fekete, A., Franklin, M. J., Ghodsi, A., Hellerstein, J. M., & Stoica, I. (2014). *Coordination Avoidance in Database Systems (Extended Version)*.

https://arxiv.org/abs/1402.2237

Used for the invariant-confluence framework relating application invariants, operations and coordination requirements under the authors' stated system model.

**[E6]** Balegas, V., Serra, D., Duarte, S., Ferreira, C., Rodrigues, R., Preguiça, N., Shapiro, M., & Najafzadeh, M. (2015). *Extending Eventually Consistent Cloud Databases for Enforcing Numeric Invariants*.

https://arxiv.org/abs/1503.09052

Used as a technical precedent for bounded-counter mechanisms and distributed enforcement of specified numerical constraints.

The external source pages, relevant institutional provisions and available technical abstracts were checked before repository inclusion on 15 December 2026.

This limited verification supports the institutional and technical comparisons for which the references are used. It is not a comprehensive review of the cited technical proofs, a historical causal investigation or validation of OTTC's proposed architecture.

### Corpus sources

- [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md).
- [Invariant 1 — Canonical Address Space](01%20-%20Canonical%20Address%20Space.md).
- [Invariant 2 — Propose–Commit Separation](02%20-%20Propose-Commit%20Separation.md).
- [OTTC 01 — Philosophical Axioms](../OTTC/01_OTTC_AXIOMS.txt).
- [OTTC 02 — Rectangle Axioms](../OTTC/02_OTTC_RECTANGLE_AXIOMS.txt).
- [OTTC 03 — Scope, Non-Claims and Proper Use](../OTTC/03_OTTC_SCOPE_NON_CLAIMS_PROPER_USE.txt).
- [OTTC 05 — DSL and Dual Readership](../OTTC/05_OTTC_DSL_DUAL_READERSHIP_PRINCIPLE.txt).
- [OTTC 08 — Stage Maturation Doctrine](../OTTC/08_OTTC_STAGE_MATURATION_DOCTRINE.txt).
- [OTTC 09 — Specification Draft and Measurement Contract](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt).
- [OTTC 10 — Testable Hypothesis and Experimental Protocol](../OTTC/10_OTTC_TESTABLE_HYPOTHESIS.txt).
- [ChaOS 002A — Attention Engineering Principle](../CHARACTER_OPERATING_SYSTEM/002A_ATTENTION_ENGINEERING_PRINCIPLE.txt).
- [Bridging Document 03 — Federated Governance and the Multi-Disciplinary Cognitive Substrate](../BRIDGING_DOCUMENTS/03%20Federated%20Governance%20and%20the%20Multi-Disciplinary%20Cognitive%20Substrate.md).
- [OTTC and the Governance of Opaque Generative Systems](../OTTC%20and%20the%20Governance%20of%20Opaque%20Generative%20Systems.md).
- [The Measurement Problem at the Mutation Boundary](../The%20Measurement%20Problem%20at%20the%20Mutation%20Boundary.md).

### Working record

The initial exploration of Invariant 3 began on 14 December 2026, following supplementary resource-bounded realizability and maturation investigations of Invariants 1 and 2.

The established ChatGPT conversation developed eight alternative architectures, distinguished physical from logical writing authority, examined authority lineage, identified the shared-resource composition problem, and proposed an initial set of candidate constitutional properties.

The author also commissioned an initial investigation from a fresh ChatGPT instance before exposing it to the established instance's analysis.

As reported in the author-mediated exchange, the two investigations converged on several substantive questions, including shared-resource constraints, jurisdictional authority, invariant confluence, epistemic independence and the distinction between physical and logical writers.

The fresh instance identified weaknesses in treating historical event collection as a counterexample to exclusive authority over operative state. It proposed a stronger fixture involving independently binding restrictions and suggested Constitutional Authority Integrity as a neutral candidate formulation.

Subsequent exchanges developed:

- Shared operative restriction composition.
- The distinction between authoritative constituents and effective state.
- Masked consequential activity.
- The distinction between lawful establishment, withdrawal and override.
- Operation-dependent authority allocation.
- The four forms of constitutional unity.
- Prospective definition of dependency scope and functional equivalence.
- Constitutional Authority Integrity as the common adequacy criterion rather than an alternative architectural prescription.
- The potential compositional contribution of the first three invariants to architectural liftability.

The author directed the investigation toward implications applicable to the remaining invariants.

This prompted the amendment to the top-level research framework on 15 December 2026, introducing constituent-state observability, compositional adequacy, methodological safeguards against retrospective redefinition, benchmarks B4–B5 and research question R14.

The amendment is recorded in [commit e2b8898](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/e2b8898756063297b60b7155494c2753e783d0f1).

A further examination of Invariant 3 against the amended framework developed the distinction between constitutionally effective conditions, available operative views and realized consequences, and refined the candidate properties and experimental comparisons.

### Independent conceptual review and revised draft

On 15 December 2026, the author transferred the complete initial proposed Invariant 3 paper to the fresh ChatGPT conversation for independent conceptual review.

The review accepted the paper's central direction and recommended six targeted revisions:

1. Strengthen the prospective criteria for genuine removal of exclusive authority through an independent exercise test, including a distinction between authority allocation and actual exercise.
2. Preserve the limited mathematical result of the restriction fixture while extending the architectural comparison to include explicit stochastic participation.
3. Distinguish constitutionally warranted state from the state actually admitted or treated as authoritative, and distinguish consumer exposure from application and realized consequence.
4. Extend the general-purpose economy hypothesis into a comparison of authority-allocation complexity under constitutional evolution.
5. Clarify the C3 intervention condition so that holding obligations constant is not confused with presuming their successful satisfaction.
6. Refine the dependency register to identify dependency types, consuming rules and candidate alternative suppliers.

The established conversation accepted those recommendations and proposed several supplementary refinements.

These included distinguishing the correct computation from actual admitted constituents from the constitutionally required computation, recognizing offsetting failures, preserving lawful discretion through potentially set-valued reference conditions, distinguishing sequential physical execution from exclusive authority, and applying the experimental clarification to both C3 and C4.

The author subsequently amended Section 2.1.1 of *The Constitutional Minimality Question* to distinguish constitutionally warranted state from the state actually admitted, represented or treated as authoritative.

That amendment was confirmed in the corpus before preparation of this revised draft.

The revised paper integrates the independent review and subsequent author-mediated discussion while retaining the eight alternative architectures, six investigative lenses, three cross-cutting considerations and conditional central conclusions.

The collaboration constitutes human-mediated conceptual inquiry rather than independent scientific replication. Both model instances shared corpus material and methodological framing and may share training influences.

No private model reasoning is reconstructed.

No alternative architecture has been implemented or empirically validated through this investigation.

The limited mathematical examples establish only the consequences of their explicitly stipulated premises.

No change to the existing OTTC constitutional prescription is proposed at this stage.

**Review status:** revised discussion draft following independent conceptual review, approved by the author for repository inclusion on 15 December 2026.
