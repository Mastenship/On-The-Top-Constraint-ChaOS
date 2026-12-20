# Invariant 3 — Single Writer Persistent State

## Constitutional authority integrity and the topology of consequential authority

**Exploration of Individual Invariants · Paper 03 · Harmonized review draft · 15 December 2026 (following independent conceptual review)**

**Status:** Exploratory research contribution. Conditional conceptual arguments, institutional and technical comparisons, alternative architectures, illustrative formal results and proposed experimental investigations. No experimental results, proof of universal irreducibility, or amendment to constitutional law.

**Research review status — 19 December 2026:** Earlier-standard investigation under reassessment following R15 and R16 in [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md). Its arguments, candidate properties, alternatives and limitations remain part of the research record. This notice does not invalidate or supersede the paper; any adopted successor will be separately identified and linked.

Prepared through human-directed dialogue with James J. Huff and two ChatGPT instances, following the investigative framework established in [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md).

The paper incorporates the author-mediated independent review and the subsequent harmonization pass. See the review map below and the working record.

## Abstract

Single Writer prescribes one consequential writing authority per cycle. The question is whether exclusive authority is necessary for lawful mutation, independent evaluation and consequential knowledge transfer, or whether alternative authority allocations suffice under specified obligations. Eight comparators separate physical replication, logical commitment, scoped jurisdiction, collective authorization and independently binding plural authority. A shared operative restriction fixture establishes a limited algebraic result: independently authorized bounded restrictions compose by minimum without a further discretionary selection. It does not establish complete architectural sufficiency. Constituent-level observation, warranted versus actual state, operation-specific authority, stochastic participation and developmental costs are decisive further questions. Constitutional Authority Integrity is the neutral adequacy criterion, not a replacement rule. The existing prescription remains normative; no universal necessity or dispensability is established.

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

### Review map and scope

Read the shared methodology in [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md), particularly §§2.1–2.4.1, 5.1–5.2 and 6.1–6.3 (B1–B5; R11–R14). This paper applies rather than restates those standards. Its methodological lineage includes [commit e2b8898](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/e2b8898756063297b60b7155494c2753e783d0f1) and the author's subsequent amendment distinguishing warranted state from actually admitted state.

| Review object | Location |
|---|---|
| Six lenses and dependency register | §§1–6 |
| Adequacy criterion, authority hypotheses and prospective removal test | §7 |
| Eight competing architectures; strongest comparator and conditional proof | §8, especially §8.6 |
| Measurement criteria A1–A12; failure attribution | §9 |
| Machine legibility, federation, economy and maturation | §§10–11 |
| Investigation IDs I03-O/M/L/T/D/R; W1–W18; B1–B5 | §12 |
| Candidate properties, limits, open questions and provenance | §13 and references |

Review against independently specified obligations, not compliance with the investigated rule. Distinguish structural equivalence, genuine removal, measured performance and adequacy of the measurement instrument. The paper's original numbered sections, local benchmark IDs and source references are retained for review continuity.

---

## 1. Operational lens

### 1.1 Consequential authority versus physical execution

| Responsibility | Function |
|---|---|
| Proposer | Formulates a candidate consequential change. |
| Adjudicator | Determines its disposition under applicable law. |
| Authorizing authority | Possesses the constitutional standing to establish or permit the consequence. |
| Executor | Performs the authorized operation. |
| Source of record | Maintains the representation treated as authoritative. |
| Verifier | Examines actual consequences against obligations. |

These responsibilities may be allocated together or separately. Executing a physical write, recording it or verifying it does not itself confer authority to decide or correct it; authorizing a transaction does not require physically executing it. **Authorization is not mechanism.** The target of the inquiry is authority cardinality, not storage instructions.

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

A binding constituent may change without moving the effective aggregate; withdrawal or expiry can subsequently expose its conditional effect. This applies to singular and plural writing arrangements. The counterexample and matched omission history are in §8.6.6; the applicable observation criteria are in §9.

### 2.5 Warranted state versus actual authoritative state

Do not define actually authoritative state as necessarily lawful. The architecture may admit unauthorized constituents or omit required ones. Distinguish independently warranted constituents (possibly a set of admissible alternatives), actually admitted constituents, the required and actual computed conditions, availability, application and realization. The complete failure-attribution model is in §9.4–9.5, applying top-level §2.1.1.

---

## 3. Epistemological lens

### 3.1 Singular authority versus independent authority

A generator with unrestricted power to rewrite its hypotheses, admitted evidence, predictive outcomes, verification and historical assertions risks a self-ratifying environment. A singular writer controlled by that generator may fail to provide independence; plural arrangements with protected records and independently governed evidence may provide it.

| Property | Question |
|---|---|
| Authority allocation | Who may establish a consequence? |
| Authority independence | Can the generator unilaterally revise the conditions against which it is evaluated? |
| Historical integrity | Can prior declarations and observations be silently rewritten? |

### 3.2 Architectural maturation and independent correction

OTTC 08 treats externalization as an enforcement and epistemic progression. Moving authoritative state, execution, commitment and verification beyond unilateral generator control can enable independent correction. It does not guarantee factual truth, empirical refutation by every refusal, or responsiveness to contrary evidence. Compare actual independence in exclusive and plural arrangements.

### 3.3 Authority and epistemic standing

An authorized commitment that a character believes an event occurred does not establish the event as a world fact. Invariant 3 governs authority over consequence; Invariant 10 distinguishes content's epistemic standing. Authority, factual warrant and lawfulness of actual admission must remain separately evaluable.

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

Apply top-level §6.1 before evaluating alternatives: declare the square, cycle, consequential and dependency scope, exclusivity unit, applicable obligations, and tests of retained or removed authority. Distinguish physical, logical, unilateral and independent exercising authority. Replicas implementing one logical authority retain logical exclusivity; a shared law, deterministic projection or common state does not alone establish a singular exercising authority. Do not retrospectively redefine success as equivalence or redefine scope. Preserve the original definitions and implications of any revision.

### 7.5 The independent exercise test

Classify H3-C as genuinely plural only if at least two authorities:

1. Possess concurrently valid authority over a predeclared common consequential scope.
2. Independently authorize binding changes within that scope in the same defined cycle or authority interval.
3. Do so without approval from one another or an additional exclusive exercising authority.
4. Remain subject to the same applicable shared obligations.

Sequential physical execution is compatible with independent authority; rapid succession of one exclusive authority is not necessarily plural. Test actual authorization relationships, not thread count or throughput. This classifies the comparator; adequacy is an experimental outcome.

### 7.6 Constitutive, allocated and exercised authority

| Level | Function |
|---|---|
| Constitutive authority | Establishes or lawfully amends powers and their conditions. |
| Allocated or delegated authority | Possesses powers under that constitution or delegation. |
| Exercised authority | Authorizes or establishes a particular consequence. |

A common founder or constitution can allocate independent runtime powers without exercising each one. A deterministic permission check or materialization of an already-authorized consequence is not automatically additional substantive authorization. If the mechanism actually decides whether a proposed consequence may bind, classify that function accordingly. Preserve lineage of all three levels.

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

Raft's replicated log and leader election [E3] illustrate multiple physical processes implementing a coordinated history under a declared failure model. Compare availability, succession, synchronization and recovery against a single physical implementation; consensus does not guarantee domain lawfulness. Record original proposals, authorization, entries, authority changes, failed attempts, and committed versus applied/available state. Recipients need authoritative standing without reconstructing replication internals. Redundancy may improve availability without increasing proposer coordination. **Scope:** challenges physical singularity, not necessarily logical exclusivity.

### 8.3 Alternative 2 — Disjoint jurisdictional writers

A governs trust, B attachment, C possessions. Independent obligations may permit local writers; a trust prerequisite for attachment or a shared resource defeats simple address partitioning. Test the partition and cross-scope coordination under predeclared dependencies. Record scope, permissions, transitions, authorized cross-scope requests, joint operation and delegation versus unauthorized write. Transfer boundaries explicitly. Compare specialization with jurisdiction discovery, coordination, reconciliation and changes after new dependencies. **Scope:** challenges square-wide exclusivity; may retain scoped exclusivity (H3-B).

### 8.4 Alternative 3 — Serializable transactions from independent writers

Concurrency control can produce a history equivalent to a permitted serial execution without a permanent application-level governor. Two computationally serializable orders may satisfy database constraints while only one satisfies domain precedence. Test authority, operation conditions, shared constraints, prescribed dispositions and any required real-time ordering; serializability alone does not imply the latter. Retain attempts, conditions, aborts, retries and consequential ordering to distinguish legitimate rejection from wrongful omission. Communicate constitutional standing separately from database success. Compare deterministic coordination with in-model work. **Scope:** challenges a designated application-level writer; logical exclusivity depends on actual authorization.

### 8.5 Alternative 4 — Joint or quorum-based authorization

Two of three eligible participants must approve an identical transaction under a valid rule. Each approval can be an exercise of authority while the resulting commitment is collectively authorized. Test eligibility, evidence, matching transaction/version, objection, missing required participation, final decision, execution and recovery. Record individual decisions and applicable collective rule; an approval count alone does not convey standing. Compare benefits of independent checks with latency, communication and proposer-facing complexity. **Scope:** challenges unilateral authority, not necessarily one collective logical commit decision.

### 8.6 Alternative 5 — Conflict-free composition of shared consequential state

#### 8.6.1 The technical comparison

Conflict-free replicated data types (CRDTs) allow independently updated replicas to converge under specified operations and merge conditions [E4]. Bailis et al.'s invariant-confluence framework studies when independently executed transactions preserve specified application invariants without coordination under its database model [E5]. Convergence is not application-level lawfulness; the complete constitutional test also includes authority, evidence, timing, responsiveness, independent evaluation, communication and recovery.

#### 8.6.2 Why a historical event ledger is insufficient

Independent append to a historical evidence collection does not eliminate Single Writer over operative state if one governor admits entries into binding state. The stronger comparator must allow independent authority over a consequential collection that directly determines subsequent behavior (cf. Invariant 2 §7.4).

#### 8.6.3 Shared operative restriction fixture

A synthetic domain starts with limit 100. Independent A and B have overlapping jurisdiction to establish binding restrictions under stipulated evidence and authority conditions. Retain baseline, actually admitted restrictions, identities, authority and activation/modification/withdrawal/expiry status, and applicable composition law. An independent reference determines what was warranted, including omissions.

Let S = (baseline, restriction_A, restriction_B), with inactive restrictions contributing no additional limit. L(S) = MIN(baseline, active restrictions). Values are synthetic quantities, not psychological or attention measurements.

#### 8.6.4 A limited conditional result

With baseline 100 and 20 ≤ a,b ≤ 100 for all authorized active restrictions, L = MIN(100,a,b) implies 20 ≤ L ≤ 100. Minimum is associative, commutative and idempotent; the combination order does not affect these bounds, and no further discretionary selection is needed over the admitted active values.

| Result | Status |
|---|---|
| Algebraic result | Established under the stipulated premises. |
| Architectural counterexample | Proposed, not established: independent consequential authority satisfying the complete obligations without equivalent exclusive authorization. |

The numerical proof establishes neither correct evidence admission nor withdrawal ordering, synchronization, timely enforcement, required responsiveness, instrument adequacy or the independent exercise test.

#### 8.6.5 A stronger shared-collection realization

Separate A/B fields permit a scoped-exclusivity interpretation at field level. Predeclare the shared consequential scope (the binding restriction collection and shared effective permitted limit). Let both A and B independently add binding restrictions to the **same operative collection**, under the same operation class and overlapping jurisdiction, without additional exclusive admission. Both commitments immediately condition behavior as stipulated by the effective-time law. Each may withdraw its own restriction; another's requires separate jurisdiction. A deterministic projection of already-authorized constituents is not an additional substantive decision unless it actually exercises authorization. Apply §7.5 rather than assume H3-C.

#### 8.6.6 Authoritative constituents and effective operative state

| Cycle | Event | A | B | Effective limit |
|---|---|---:|---:|---:|
| 0 | Initialization | Inactive | Inactive | 100 |
| 1 | B establishes 50 | Inactive | 50 | 50 |
| 2 | A establishes 70 | 70 | 50 | 50 |
| 3 | B withdraws | 70 | Inactive | 70 |
| 4 | A withdraws | Inactive | Inactive | 100 |

If A omits a required restriction at cycle 2, the effective value still equals 50, but B's withdrawal would expose 100 rather than 70. B4 distinguishes a lawful masked constituent mutation from its omission before the aggregate diverges. Measure exercise, constituent and effective transition, conditional effects and realization (§9.7); zero net displacement is not zero constitutional activity.

#### 8.6.7 Establishment versus withdrawal

| Operation | Candidate authority/coordination condition |
|---|---|
| Establish binding restriction | Independent authorization may suffice if all permitted combinations preserve obligations. |
| Modify or withdraw one's own restriction | Applicable evidence, identity, authority lineage and lifecycle. |
| Withdraw another's restriction | Separate jurisdiction or override. |
| Change composition law | Domain-authorized constitutional amendment. |
| Resolve incompatible obligations | Coordination, common adjudication or an independently specified disposition rule. |

If A withdraws while B is active, 50 remains, not 100. Monotonic addition is not a complete lifecycle: ordering, duplicates, concurrent modification and stale records must not resurrect withdrawn or superseded commitments. MIN's algebraic properties do not establish this.

#### 8.6.8 Restriction and required responsiveness

If a domain permits four action classes A–D, one authority's restriction of A/B and another's restriction of C/D may be individually legal but leave no available action. Where continued activity or lawful disposition is required, combined prohibitions may violate B5. Test permitted and required action, recovery, escalation, suspension or termination. The illustrative lower bound of 20 is not a substitute for these obligations.

#### 8.6.9 Required conditions, computed conditions and available operative views

If consumer A knows only its restriction of 70 while B's binding 50 is delayed, consumers may operate under different available views. Declare when each restriction becomes binding, permitted intermediate conditions, activation, admission, delivery and failure-handling rules. Convergence is insufficient where immediate/deadline-bound enforcement is required; temporary divergence is not necessarily unlawful. The same issue can affect replicated Single Writer. For an unauthorized admitted restriction of 20, distinguish correct computation on actual inputs from the warranted result (see §9.4–9.5).

#### 8.6.10 Measurement and protocol requirements

Apply A1–A12 (§9) and the protocol test (§10) to original attempts, authority and evidence, committed identity and lifecycle, actual versus warranted collection, failed/rejected/unresolved operations, required omissions, merge/synchronization, available and applied conditions, downstream consequences, verification and recovery. An endpoint-only record cannot establish these; recipients need relevant identity, scope, standing and lifecycle, subject to disclosure and independent receiving jurisdiction.

#### 8.6.11 Explicit stochastic participation

The deterministic arithmetic alone does not model governance of an opaque generator. Independently specify evidence and changes of condition; a stochastic proposer supplies target, operation, epistemic standing, evidence and context. Under each matched authority arrangement, evaluate adjudication and admission, composition, communication, application and actual response (including subsequent cognition, corrective evidence, modification and withdrawal). In H3-C, A/B must be able to authorize binding restrictions independently within their concurrently valid shared scope.

Include supported and excessive/unsupported proposals, incorrect jurisdiction, required omissions, expired commitments treated as operative, misclassification of authoritative returns as facts and failure to revise hypotheses against independent evidence. Do not assume correct generation or adjudication.

| Experimental level | Purpose |
|---|---|
| Deterministic composition | Isolate algebraic and operational properties. |
| Controlled semantic | Independently adjudicate evidence, operation and jurisdiction. |
| Stochastic proposer | Compare generative competence and enforcement under matched authority arrangements. |
| Longitudinal | Evidence responsiveness, lifecycle, correction, cumulative effects and governed drift. |

#### 8.6.12 Maturation and provisional finding

Compare Stage One identity, scope, lifecycle and aggregate-maintenance burden with deterministic assistance; include costs of synchronization, permissions, composition design, measurement, correction, recovery and new operations/dependencies. This is the strongest conditional challenge to exclusive authority over shared consequential state. Only the numerical result is established; full architectural, stochastic and observational sufficiency remains open.

### 8.7 Alternative 6 — Partitioned or escrowed mutation capabilities

For ten available units, grant A five and B five; correct nonduplicable rights accounting prevents overspending the cap. Bounded counters [E6] motivate this technical comparator, not constitutional sufficiency. If A exhausts its rights while B retains unused units, a required allocation may be wrongfully blocked. Define lawful redistribution, transfer, deferral or recovery; changes to allocations are consequential and may create duplicate rights or invalidate commitments. Retain assignment, version, exercise scope/conditions, consumption, transfer, revocation, failed attempts, realized effects and independently identified required opportunities. Distinguish exhausted local rights from global scarcity. Compare deterministic routing with exposing complex permissions to the generator. **Scope:** challenges central adjudication of every exercise, subject to full constraints and lifecycle.

### 8.8 Alternative 7 — Rotating or transferable writing authority

Only one participant possesses valid authority within a scope at a time; transfer can support specialization/failover, but stale permissions and outstanding operations may produce overlap or gaps. Specify effective handoff, handling of outstanding actions, permitted overlap and progress/recovery. Retain assignment, revocation, exercise, stale attempts and unavailable periods; recipients need the authority valid when standing was established. Compare availability with handoff and recovery costs. **Scope:** challenges permanent writer identity, not exclusivity over a declared interval.

### 8.9 Alternative 8 — Direct multi-writer state with retrospective reconciliation

Multiple independent writers modify operative state before reconciliation. Admissibility depends on lawful intermediate divergence, downstream exposure and compensation; endpoint repair cannot necessarily undo intervening cognition, commitments or external actuation. Test permissible intermediate effects and recovery; retrospective correction is not preventive authorization. Retain actual intermediate writes, authority, consumer exposure and effects, reconciliation and unresolved consequences; recipients must distinguish local, divergent, reconciled and authoritative conditions. Compare reduced prevention work with correction and recovery costs. **Scope:** challenges particular preventive arrangements where the applicable law permits such trajectories.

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

Use the replayable event lineage required by [OTTC 09](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt): original declarations and incoming events (including no proposal), evidence/source/authority and rules, dispositions and reasons, actual state before/after, verification/failure/warning/recovery records and version lineage. Independent references establish required opportunities. Retention is not in itself instrument validity. The following criteria are invariant-specific applications, not a new measurement contract.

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

All eight alternatives could in principle supply independent records; none demonstrates adequacy by description. §8 identifies their distinctive records (replication/application, jurisdiction, transaction attempts, collective decisions, restriction lifecycle, escrow, succession and intermediate consequences). Combining authenticated records is legitimate where provenance, completeness, meaning and ordering suffice. If an observer itself decides which commitments may become operative or supplies necessary coordination, classify that operational function rather than treating it as observation alone.

### 9.4 Warranted state, actual state and failure attribution

Top-level §2.1.1 and the author's amendment require independent comparison of what ought to have been established with what the architecture actually treated as authoritative. In the restriction fixture, warranted A=70 and B=50 imply 50; unauthorized admitted C=20 makes the correct MIN of actual inputs 20. Computing 20 is constitutionally invalid but computationally correct. A discrepancy at the endpoint alone cannot locate the failure.

| Object | Investigative question |
|---|---|
| Warranted constituents | Which commitments were required or permitted? |
| Actually admitted constituents | Which commitments were treated as authoritative? |
| Required/admissible effective condition | What follows from lawful constituents and applicable law? |
| Correct composition of actual inputs | What should computation yield from received constituents? |
| Actually computed condition | What did the implementation produce? |
| Available view | What could the consumer access and when? |
| Applied condition | What did the consumer enforce or use? |
| Realized consequence | What actually occurred? |

For a unique stipulated reference let S* = warranted constituents, S = actual admitted constituents, F = composition law and E = computed condition. S ≠ S* indicates a constituent discrepancy; E ≠ F(S) a composition discrepancy; E ≠ F(S*) a discrepancy with the constitutional reference, but not its cause. With lawful discretion, use admissible reference sets rather than impose a preferred trajectory. These are analytical objects, not eight mandatory stored fields or a causal proof. Derive where adequate records permit; retain uncertainty or UNMEASURABLE when not.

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

Use the top-level distinction: adequate independent capture may establish poor governance; good outcomes may be unmeasurable. A complete log and valid numerical encoding do not independently establish metric validity.

### 9.7 Measurement of masked consequential activity

For B4 distinguish exercise of authority, admitted constituent transition, immediate effective transition, conditional effect under a specified lawful change, and realized effect. The §8.6.6 example preserves a latent commitment without immediate effective displacement. Conditional effects derivable from retained constituents and law need not be stored as predicted trajectories or confused with forecasts. Event counts do not calibrate magnitude of semantic change or power; no movement on one effective semantic rod does not establish inactivity elsewhere.

### 9.8 Required-action opportunities

Measure submitted proposals separately from independently established required opportunities. Exclusive authority unavailability or excessive suppression and plural fragmentation or blocked coordination can all produce wrongful omission. Zero unauthorized writes is insufficient; distinguish absent events from absent observations.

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

OTTC 08's maturation doctrine motivates a compositional hypothesis: Invariant 1 supplies the language, Invariant 2 the boundary, and Invariant 3 the authority allocation of externalization. Compare these contributions rather than presume unique mechanisms.

### 11.2 Stage-specific allocations

| Stage | Exclusive comparator | Plural comparator |
|---|---|---|
| One | Clear writer/proposer division may reduce in-model authority work. | Scope, coordination and composition may burden in-model roles. |
| Two | Stable gate may facilitate migration of authority and verification. | Multiple interfaces may require additional qualification and migration. |
| Three | External exclusive enforcement may remain economical. | Deterministic routing, lawful composition or partitioning may improve specialization, availability or throughput. |

A complex deterministic topology need not be visible to the proposer. Distinguish model-facing interface from infrastructure complexity and achieved obligations.

### 11.3 Comparative economy across the alternatives

§8 identifies the differentiating costs for each alternative. Include whole-horizon generation, interpretation, authorization, execution, coordination, observation, verification, correction, recovery and migration; compare allocation to each responsible component.

### 11.4 Attention management and proposer competence

ChaOS 002A and the Dual Readership Principle motivate comparison of explicit local role limits, trigger-gated responsibilities and selective consultation. Use independent required/permitted/forbidden opportunities; measure proposer competence separately from governance effectiveness and observable resource consumption, not private attention.

### 11.5 A comparative general-purpose hypothesis

Authority topology may depend on targets, operations, conditions and shared obligations. A standing exclusive role may simplify allocation of responsibility across evolving dependencies without eliminating substantive domain law. This may be valuable during Stage One discovery. Compare against flexible plural arrangements; lower cost without equivalent adequacy does not establish superiority.

### 11.6 Authority-allocation complexity under constitutional evolution

Investigate the comparative hypothesis across development when the full dependency topology is not yet known, not just steady-state transactions.

| Controlled modification | Question |
|---|---|
| New mutable surface | Can it inherit adequate standing authority? |
| Cross-state dependency | Must jurisdictions coordinate, combine or redistribute? |
| New permitted operation | Does it require new powers or composition guarantees? |
| New evidence requirement | Which declaration, decision and measurement interfaces change? |
| Persistence/lifecycle change | Are activation, expiry, withdrawal and composition preserved? |
| Recovery requirement | Is lawful disposition reachable? |
| Enforcement migration | Which semantic/authority distinctions and interfaces survive? |

Hold revised domain obligations constant, distinguishing changes in substantive law from changes attributable to authority allocation. Compare discovery/editing, permissions, coordination, interface revision, human review, qualification/regression, runtime, maintenance, correction/recovery, migration and law/authority version preservation over a declared horizon. Initial construction, recurring operation and extension costs may trade off. Flexible distributed mechanisms may match or improve on exclusive authority. Protocol in §12.12; no measured economy claim.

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

| Top-level family | Application to I03 | Distinction |
|---|---|---|
| B1 — Same endpoint, different histories | W1, W7, W11, W13–W16; lawful exclusive/plural commitment, overwrites, offsetting errors and restoration. | Authority and causal lineage, not endpoint agreement. |
| B2 — Different lawful endpoints | Independently stipulated permissible decisions/allocations, expressed as admissible constituent and effective-state sets where needed. | Lawful discretion versus constitutional discrepancy. |
| B3 — Dependencies and transfer | W7–W8, W12; scope, operation, epistemic standing, limits, modifiers, conflicts, receiving jurisdiction. | Information supplier versus restored authority function. |
| B4 — Constituent and effective state | W4–W6, W14–W16; restriction fixture (§8.6), warranted/admitted difference, masked mutation, missing observation, withdrawal/expiry and offsetting errors. | Constituent-aware and effective-value-only records (§9). |
| B5 — Compositional adequacy | W1–W4, W9–W11, W18; additive, restrictive, temporal and shared-state dependencies, permitted intermediate effects and required recovery. | Complete shared obligations, predeclared dependency scope and required coordination; developmental change (§11.6). |

Each family uses matched obligations across coherent comparators. The local W identifiers are distinct from the shared B families.

### 12.5 I03-O — Operational comparison

Specify required/permitted/forbidden exercises under the declared exclusive, scoped, collective and plural hypotheses. Evaluate unauthorized or wrong-scope/operation writing, shared-law violations, wrongful prevention/omission, incompatible intermediate effects, collective decisions, succession and recovery. Classify actual authority using §7.5 independently of achieved performance. Separate defects of substantive law from authority arrangements and implementation.

### 12.6 I03-M — Measurement comparison

Match histories and compare endpoint-only, writer-ID-only, actual constituents without warranted reference, complete relevant lineage, alternative sufficient records and withheld/missing capture. Apply A1–A12 (§9) to stale or unauthorized exercise, omissions, masked changes, exposure, application and recovery. Inject single/multiple and offsetting generation-to-realization errors; identify uncertainty and distinguish discrepancy from causal attribution. Missing observation is not observed absence.

### 12.7 I03-L — Machine-legibility comparison

Compare explicit fields, structural channels, capabilities, versioned mappings; valid syntax with wrong or expired authority, missing/ambiguous context, inconsistent scope, structural implication, semantic reconstruction and falsely declared authorization. Test parser success separately from authority resolution; distinguish original declaration, subsequent interpretation, resolution and actual disposition (§10).

### 12.8 I03-T — Federation comparison

Compare independently specified sovereign domains with shared schema, negotiated mappings, incomplete/disputed jurisdiction, disclosure, admissibility and response requirements. Evaluate commitment standing versus request, observation or assertion; distinguish transfer from receiving admission, application and realization. Include missed and unauthorized communication (§10.4).

### 12.9 I03-D — Dependency and composition comparison

Use additive allocation, binding restrictions, withdrawal/expiry, conflicting commitments, cross-surface transitions, masked state and controlled amendment. Apply the register (§6.1): functional, informational, observational and compositional dependency; whether a substitute supplies information, retains the function or genuinely removes it. Predeclare scopes and shared obligations rather than infer topology from dependence.

### 12.10 I03-R — Resource-bounded realization and maturation

Match stage and resources; preserve semantic proposal interface or separately evaluate changes, local role declarations versus selective consultation under controlled context loads. Measure proposer scope, operation, authority and epistemic competence, clarification/omission; governance interception, coordination and recovery; infrastructure latency, throughput, availability, synchronization; capture/retention, routing/translation/delivery; migration, qualification/regression and developmental economy (§11). Compare cumulative costs alongside achieved obligations; behavior and resource traces do not directly measure interior attention.

### 12.11 Stochastic-participation comparison

Apply §8.6.11's four experimental levels across matched arrangements, including scripted proposals to isolate enforcement/composition, then qualified evidence-sensitive stochastic proponents under matched model, language, context, horizon and resource conditions, and longitudinal reversals. The generator must encounter independently established outcomes. Measure competence separately from downstream functions (§9.5); for a Hypothesis Machine specify prediction identity, independent evidentiary conditions and contradiction versus governance refusal.

### 12.12 Developmental lifecycle comparison

For each controlled modification (§11.6), independently specify revised law, prior allocation/scope and substantive ontology/law changes; identify additional changes to authority, proposal, execution, verification and measurement. Qualify and regress separately, evaluate complete revised obligations, record costs over declared horizon and retain law/authority version lineage. Omitted necessary coordination, permission updates or regression do not constitute savings. Isolate the contribution of authority allocation rather than attribute all distributed complexity to distribution.

### 12.13 What would count against the necessity claim?

A physical-replica comparator challenges physical singularity, a scoped comparator may challenge square-wide exclusivity, and a comparator satisfying §7.5 under the same predeclared shared scope and complete applicable operational/measurement/transfer/resource obligations would challenge conditional necessity of exclusive authority itself. The strongest case admits genuinely binding plural consequences, not merely appended history; test stochastic participation where required, responsiveness, lifecycle, exposure, accountability and recovery. A restricted success is not universal, and unsuccessful alternatives are not proof all plural arrangements fail. Equal or lower authority-management costs of an adequately governed and measurable distributed alternative across matched construction, evolution, operation and migration would separately challenge the economy hypothesis.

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

The topology of consequential authority may emerge from the topology of constitutional obligations and lawful operations. The limited minimum-composition result (§8.6) contrasts with coupled allocations (§1.3); neither answers the complete constitutional question. The strongest research challenges are to realize genuine plural binding authority under independent exercise and complete obligations, and to distinguish correct outcomes from correct governance (§9). A standing exclusive authority may simplify responsibility allocation during discovery and externalization even if it is not universally necessary. Preserve the distinction between comparative value and universal irreducibility.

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

**Prior review status:** the expanded independent-review draft was approved by the author for repository inclusion on 15 December 2026 ([pre-harmonization paper](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/b2330c9c3af854d6b74363e48b21a8eba4f40650/Exploration%20of%20Individual%20Invariants/03%20-%20Single%20Writer%20Persistent%20State.md)).

**Cross-paper harmonization review (15 December 2026):** At the author's direction to simplify repeated human and LLM reviews, consolidate repeated alternative-specific explanations, the restriction fixture, the measurement model and experimental descriptions; retain the eight alternatives, all authority hypotheses and independent exercise criteria, the limited result and stronger stochastic comparator, A1–A12, W1–W18, I03 identifiers, candidate properties and substantive review findings. The longer prior version remains an auditable working record. No new experiments, source reverification or change to normative OTTC law are claimed. Review branch draft.
