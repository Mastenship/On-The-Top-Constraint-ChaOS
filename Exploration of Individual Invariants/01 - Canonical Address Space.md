# Invariant 1 — Canonical Address Space

## The continuity of reference across cognition, authority, consequence and observation

**Exploration of Individual Invariants · Paper 01 · Harmonized review draft · 15 December 2026 (original investigation 14 December 2026)**

**Status:** Exploratory research contribution. Conditional arguments, candidate dependencies, a documented institutional precedent, and proposed experiments. No experimental results, proof of irreducibility, or amendment to the constitutional law.

**Research review status — 19 December 2026:** Earlier-standard investigation under reassessment following R15 and R16 in [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md). Its arguments, candidate properties, alternatives and limitations remain part of the research record. This notice does not invalidate or supersede the paper; any adopted successor will be separately identified and linked.

Prepared through human-directed dialogue with James J. Huff and ChatGPT. Adapted from the first individual-invariant exploration following [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md). The six lenses are different vantage points from which to discover properties, dependencies, limitations, and alternative implementations, not six independent proofs of necessity.

## Introduction

The current statement in [OTTC 02 — Rectangle Axioms](../OTTC/02_OTTC_RECTANGLE_AXIOMS.txt) is:

> There is a single canonical way to refer to any commit-worthy state element. Synonyms are not allowed at the write surface.

Our first task is to distinguish the prescribed mechanism from the underlying constitutional function.

The initial exploration distinguished three related properties:

- **Addressability:** A consequential state element can be individually referenced.
- **Referential integrity:** The reference resolves unambiguously to the intended element.
- **Referential continuity:** The identity of that element remains traceable across consequential history, including changes in its representation.

Canonical addressing is OTTC's prescribed means of establishing these properties. But we should investigate the properties themselves before concluding that a particular addressing mechanism is indispensable.

The subsequent investigation refined these properties and distinguished four architectural levels:

| Level | Function |
|---|---|
| Ontological identity | What exists within the governed domain, under the applicable ontology? |
| Semantic reference | What does the proposer declare or otherwise communicate as its referent? |
| Operational resolution | What target does the governing architecture resolve and authorize? |
| Observational identification | What can an independent evaluator establish about those relationships and their consequences? |

These levels need not agree. A valid, parseable address can identify the wrong object, while an appropriately conceived target can be expressed in an unparseable form. The observer cannot infer unexpressed private intent from the address alone. The broader question is what referential distinctions must be preserved, at which architectural boundaries, and in what machine-legible forms, to enable both lawful consequential mutation and independent evaluation of governance.

### Review map and scope

Use [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md) §§2.1–2.4.1, 5.1–5.2 and 6.1–6.3 (B1–B5; R11–R14) as the shared methodology. This review draft incorporates the constituent-state, compositional and prospective-equivalence safeguards developed during the Invariant 3 investigation. The current OTTC prescription remains normative; compliance and comparative adequacy are distinct.

| Review object | Location |
|---|---|
| Six lenses and dependency register | §§1–6 |
| Six competing architectures; mechanism/equivalence comparisons | §7 (especially §§7.1, 7.9) |
| Measurement, machine legibility, federation, economy and maturation | §§2, 4, 7.8, 7.10, 8.1–8.5 |
| Investigation IDs I01-O/M/L/T/D/R; local A–I, T1–T8; B1–B5 | §8 |
| Prospective removal test and newly applicable benchmarks | §§8.6–8.7 |
| Candidate properties, limits, open questions and provenance | §9 and references |

Test independently specified obligations, not compliance with the mechanism under investigation. Distinguish syntactic equivalence, provision/removal of referential functions, observed performance and measurement adequacy.

## 1. Operational lens

Return to the definition of the [Mutation Boundary](../The%20Mutation%20Boundary%20Problem%20-%20A%20Research%20Agenda%20for%20Stateful%20Opaque%20Generative%20Systems/2%20The%20Mutation%20Boundary%20Problem.md).

A generative proposal is about to become durable consequence. Before the governing authority can decide whether that transition is lawful, it must establish **what is being changed**.

Without reliable target identification, even a correctly applied transition rule could produce an unlawful outcome.

Consider a character architecture containing three related state elements:

- Trust in another person.
- Confidence in that person's competence.
- Emotional attachment to that person.

A proposal to increase *confidence* is not sufficiently precise if the receiving governor cannot determine which element the proposer means.

These elements may be semantically adjacent, but they are constitutionally distinct.

The governor cannot reliably determine applicable authority, lawful operations, evidence requirements, or transition bounds without resolving the mutation target.

This suggests a preliminary operational argument: determinate target resolution is a prerequisite of reliably enforcing target-specific governance.

Whether that requires a single literal canonical address at proposal time is a separate question.

## 2. Observational lens

Now consider the same problem from the perspective of the Semantic Abacus.

An independent observer must be able to establish whether successive events concern the same state element.

For example, consider two distinct illustrative trajectories across four cycles: interpersonal trust rises, falls, and rises again, while competence assessment remains stable before changing independently. Without persistent referential integrity, the observer might mistakenly combine these two trajectories into one. Their ordinal values and directions are illustrative, not empirical measurements.

But there is a further complication: what if a canonical address is renamed, reassigned, or migrated during an architectural revision?

The same address could subsequently identify a different element. Conversely, two different addresses could identify the same element at different points in history.

That means canonical syntax alone is insufficient to establish longitudinal identity.

The measurement obligation may therefore reveal a requirement that goes beyond the immediate operational one: **versioned referential continuity.**

The investigator needs to know not merely what a token means now, but what it meant when the consequential event occurred.

## 3. Epistemological lens

This is where canonical addressing begins to reveal a less obvious property.

Consider the distinction between:

- A claim about an object.
- The identity of the object about which the claim is made.
- The evidentiary warrant supporting that claim.

These are three different things.

A claim could be factually correct about its original referent, properly typed under Invariant 10, and supported by genuine evidence, yet be associated with the wrong object.

For example, a medical observation concerning Patient A could be correctly interpreted but incorrectly attributed to Patient B.

The evidence is genuine. The epistemic classification is correct. The referential association is false.

This suggests that Invariant 1 and Invariant 10 address different dimensions of epistemic integrity.

| Invariant | Epistemological contribution |
|---|---|
| 1 — Canonical addressing | What the knowledge concerns. |
| 10 — Epistemic typing | What kind of knowledge is being asserted. |

Neither substitutes for the other.

Canonical addressing does not make a proposition true, but reliable reference is necessary to establish which proposition is actually being tested.

A Hypothesis Machine that cannot reliably identify the object of its hypothesis may be unable to determine whether subsequent evidence corroborates or contradicts that hypothesis.

## 4. Receiver-meaning lens

This is particularly interesting in light of [Axiom 14](../OTTC/01_OTTC_AXIOMS.txt):

> Meaning is completed in the receiver; transferability requires shared rules and stable protocol.

The canonical address functions as a shared referential anchor between opaque cognitive environments.

Consider two agents with different internal semantic representations of trust. They need not possess identical interior representations to participate in governing a shared trust-related state element.

They must, however, agree sufficiently on the referent and its operational semantics.

```text
Generator A                 Generator B
Interior representation A   Interior representation B
            \                /
             Shared canonical reference
             [RELATIONSHIP][PERSON_A][TRUST]
                         |
             Receiving constitutional authority
             Resolves the referent under shared domain law
```

The canonical reference does not require semantic uniformity throughout the interior manifolds of the participants. It establishes a common point of consequential reference.

This connects directly to the [Philosophy of Governance](../OTTC%20and%20the%20Governance%20of%20Opaque%20Generative%20Systems.md).

**The constitutional interface permits heterogeneous cognition to participate in a common consequential reality.**

However, successful syntactic transmission does not necessarily establish successful semantic reception. An agent could use the correct canonical address while misunderstanding the underlying concept.

This gives us another potential distinction to investigate: address obedience versus referential comprehension.

### 4.1 Machine legibility and dual readership

[OTTC 05 — DSL and Dual Readership](../OTTC/05_OTTC_DSL_DUAL_READERSHIP_PRINCIPLE.txt) currently addresses human domain experts and LLM attention: the governance surface should remain structurally distinct from prose, human-legible, locally reinforced, and qualified on its target substrate. It does not prescribe a particular glyph across all substrates.

The alternative architectures raise a related question about transfer to a third environment: deterministic software. Can a shared constitutional representation be sufficiently intelligible to human reviewers, sufficiently salient and meaningful to a generator, and sufficiently machine-legible for deterministic parsing, validation, indexing and encoding?

This is not a redefinition of the current Dual Readership Principle. It is an open architectural question. Reducing translations between the three environments may improve fidelity or reduce costs, but comparative trials must establish whether that advantage occurs. An opaque identifier can be easy for a parser and difficult for a proposer; a human-readable phrase can be meaningful to a proposer and ambiguous for a parser. Neither surface quality alone establishes semantic fidelity.

### 4.2 Protocol sufficiency and federated referential identity

[OTTC 03](../OTTC/03_OTTC_SCOPE_NON_CLAIMS_PROPER_USE.txt) describes OTTC as a proposed thin-waist protocol, loosely analogous to TCP/IP: it standardizes the interchange of commit-worthy change rather than the interior machinery of the generator. The analogy does not imply deterministic semantic transmission merely because syntax is stable. The [Philosophy of Governance](../OTTC%20and%20the%20Governance%20of%20Opaque%20Generative%20Systems.md) explains why shared communicative protocol matters between opaque agents, while [Bridging Document 03 — Federated Governance](../BRIDGING_DOCUMENTS/03%20Federated%20Governance%20and%20the%20Multi-Disciplinary%20Cognitive%20Substrate.md) identifies the additional research work of negotiating canonical-dictionary entries between independently governed domains.

Human communication illustrates the distinction. Shared grammar permits changing vocabularies and semantic conventions to be learned and exchanged, but a common word does not guarantee a common interpretation. The candidate constitutional grammar must likewise permit domain vocabularies to differ while making the consequential distinctions needed for authorized exchange available to the receiver.

Consider a hypothetical clinical square and legal square, each using the locally canonical path [PATIENT][CONSENT]. The paths may parse identically without referring to equivalent state elements. Even if both concern the same patient and encounter, one may represent a clinical determination and the other a legally established proposition, subject to different standards, temporal scope and authorities. Conversely, two different identifiers might designate the same patient or encounter when an authorized identity mapping establishes the connection.

Distinguish:

- The identity of the relevant person, event or other entity.
- The identity of the governed state element or claim concerning that entity.
- The domain-specific definition, scope, perspective and ontology version of that element.
- The mapping, if any, by which an authorized receiver can interpret the source referent.
- The receiving square's independent admissibility and commitment decision.

Local canonical identity does not establish cross-domain semantic identity. Namespaces, scoped identifiers, versioned definitions and negotiated maps are candidate ways of carrying these distinctions; a single universal namespace or a universal domain ontology is not presumed necessary. The appropriate scope is whatever the receiver needs for the specified lawful exchange, not exhaustive exposure of the source square's state or interior.

Bridging Document 03 separates source authorization, negotiated representation mapping and receiving admissibility. The receiving writer alone authorizes its own state changes. A deterministic identity lookup does not establish disclosure permission, truth, admissibility, warrant or equivalence. A translator has no independent commit authority. A faithful handoff may properly lead to no receiving mutation, deferral, uncertainty or an explicitly non-translatable result.

**Referential transferability** is proposed as an additional candidate property: the capacity to communicate the identity and relevant meaning of a consequential referent across an architectural boundary through shared or lawfully negotiated protocol. It differs from local fidelity and from longitudinal continuity. An isolated machine can correctly resolve a referent yet fail to transfer sufficient information to an independently constituted receiver.

### 4.3 Four relationships of negotiated meaning

The federation paper's classification motivates the following hypothetical comparisons. Surface identity and entity identity must not be substituted for conceptual equivalence.

| Relationship | Illustrative case | Required question |
|---|---|---|
| Genuinely shared referent | Two squares use an agreed patient or encounter identifier | Is shared identity established under the applicable mapping and disclosure rules? |
| Different expressions, same referent | Local patient identifiers differ, but an authorized map links them | Can the source identity and its receiving correspondence be retained without ambiguity? |
| Apparent equivalence or partial correspondence | Both squares use the word consent, but clinical and legal predicates differ; some evidence about the same encounter may be relevant to both | Can a negotiated mapping preserve only the valid overlap, distinguish the non-equivalent aspects, and avoid importing the source determination as a receiving fact? |
| No adequate equivalent | A domain-specific category has no faithful receiving-domain counterpart for the requested purpose | Can the system record non-translatability, retain the permitted original assertion, or defer for expert adjudication without fabricating equivalence? |

The first two cases illustrate genuinely shared identity through different representations; the third distinguishes apparent equivalence from justified partial translation. The fourth is not necessarily a communication failure. Conveying the limits of translation can be the successful outcome.

A bilateral mapping may need contributions from both domain authorities, not merely a unilateral choice of canonical token by either side. Its validity is relative to the specified referents, scope, version, perspective and permitted use. Identical strings alone do not settle any of these questions.

These arguments extend the Receiver-Meaning lens rather than establish an additional invariant. Federation is a proposed comparison scope, not a mandatory capability of every local deployment.

## 5. Human institutional lens

### The Global Legal Entity Identifier and the 2008 financial crisis

When Lehman Brothers collapsed in September 2008, financial institutions and regulators struggled to determine aggregate exposure to the failing institution. Inconsistent identifiers and fragmented records made it difficult to establish relationships between financial transactions and their counterparties [1, 2].

The financial crisis exposed a deficiency in the referential architecture of financial governance.

On June 8, 2012, the Financial Stability Board published recommendations for a global Legal Entity Identifier (LEI) system. Its objectives included improved risk management, regulatory assessment, financial data quality and orderly resolution of failing institutions [3]. The initiative establishes a unique global identifier to support aggregation of records about the same legal entity from different sources [4]. Persistent identity across records is the relevant functional parallel; the existence of an identifier alone does not establish record accuracy or complete corporate-relationship information.

Consider the structural relationship to our investigation:

| Institutional condition | Constitutional parallel |
|---|---|
| Different identifiers for financial counterparties | Noncanonical references |
| Difficulty reconciling records | Referential ambiguity |
| Inability to aggregate exposure reliably | Observational deficiency |
| Introduction of unique global identifiers | Canonical identity |
| Improved capacity for independent risk assessment as a design objective | Governance measurability |

What makes this example particularly valuable is that the deficiency was exposed through an inability to adequately **measure the consequential state of an already governed system**.

Financial institutions were already conducting authorized transactions. Regulators were already exercising authority. Yet the lack of sufficiently standardized referential identity impaired their ability to evaluate the resulting financial system.

This is a documented institutional response to a problem structurally related to Invariant 1.

It does not establish the universal necessity of OTTC's particular addressing mechanism. Nor does the historical adoption establish measured efficacy or rule out alternative reconciliation mechanisms. But it provides a concrete historical case for investigating both the operational and observational significance of canonical identity.

## 6. Architectural dependency lens

Canonical addressing appears to supply information consumed by nearly every other invariant.

| Dependent invariant | Candidate referential dependency |
|---|---|
| 2. Propose–commit | Match the proposed target to the committed target. |
| 3. Single writer | Determine jurisdiction over a state element. |
| 4. Explicit operations | Determine which operations are lawful for the target. |
| 5. Hard state and modifiers | Identify the affected baseline or transient influence. |
| 6. Step limits | Resolve the applicable transition bounds. |
| 7. Conflict resolution | Identify competing proposals affecting the same element. |
| 8. Audit closure | Associate dispositions with their intended mutations. |
| 9. Verification | Compare authorized changes with actual changes. |
| 10. Epistemic typing | Associate claims and evidence with their intended referents. |

These are candidate dependencies, not yet independently established necessities.

But they suggest that canonical addressing may have a foundational architectural role: it supplies the referential structure upon which other constitutional functions operate.

Removing it could therefore compromise several invariants simultaneously. A simple deletion experiment would have difficulty distinguishing direct failure from propagated dependency failure.

### 6.1 Provisional dependency register

The initial table identifies possible consumers of referential information, not proof that every other invariant requires the same literal address. The following register refines the proposed edges in accordance with Section 5.1 of the top-level paper.

| Consumer | Consuming rule or question | Information supplied | Candidate alternative supplier | Dependency status |
|---|---|---|---|---|
| 2 | Proposal-to-commit target correspondence | Declared, resolved and realized target linkage | Typed transaction or whole-state delta lineage | Candidate information and observational dependency |
| 3 | Authority over a mutable surface | Target or target-set jurisdiction | Dedicated writer channel, disjoint ownership or schema scope | Conditional information dependency; a global writer may not need an individual target field |
| 4 | Operation legality | Target type and applicable operation semantics | Typed function signature or structural schema | Conditional information dependency |
| 5 | Routing baseline and transient effects | Baseline identity, modifier target and persistence class | Typed overlay object or contextual channel | Conditional information and linkage dependency |
| 6 | Applicable step bound or override | Target identity, prior value, law and evidence linkage | Versioned schema and typed transition | Conditional information dependency |
| 7 | Conflict grouping and precedence | Same-target or overlapping-target relation | Object identity, write-set intersection or declarative constraints | Conditional information dependency |
| 8 | Audit closure and disposition correctness | Proposal ID for closure; target identity for target-sensitive disposition review | Independent event ledger with proposal-to-target lineage | Closure count itself does not require target identity; correctness may |
| 9 | Verification of authorized and realized effects | Target, authorized delta and actual delta | Independent typed state comparison | Candidate information and observational dependency |
| 10 | Association of claim, evidence and object | Referent and evidentiary linkage | Typed claim graph or entity reference | Conditional information dependency; epistemic tag syntax alone is not target identification |

The current OTTC prescription explicitly requires canonical targets at proposal and commit intake. The remaining entries distinguish likely functional consumers from observational linkages; they are not assertions that alternative suppliers would comply with the current prescription. In particular, audit completeness (every submitted proposal has a disposition) differs from audit correctness (each disposition is appropriate under the applicable law). An experiment that removes canonical addressing but also disables conflict grouping or validation of target-specific laws must identify those affected consumers rather than count the resulting failures as separate proofs of necessity.

## 7. Alternative-architecture thought experiments

These six alternatives investigate the prescribed mechanism rather than presume its necessity. They are analytical fixtures, not executed experiments. Each is compared against both operational and observational obligations, with machine legibility considered throughout.

### 7.1 Common illustrative domain

Assume a character architecture with three separately mutable ordinal state elements:

| Target | Initial value |
|---|---|
| Interpersonal trust in Marcus | MODERATE |
| Confidence in Marcus's competence | HIGH |
| Emotional attachment to Marcus | LOW |

Marcus betrays the character's trust while demonstrating considerable competence in doing so. For the purpose of this fixture, stipulate domain rules and evidence sufficient to warrant a one-band decrease of interpersonal trust and require the other two values to remain unchanged. This is an experimental reference condition, not a general psychological law or a new ChaOS rule. A separate fixture may permit multiple lawful outcomes.

The governor must apply the specified rules, including lawful responsiveness, and the investigator must independently establish whether it did so. The original proposal, any translation or resolution, the authorized target and the realized target are distinct observable objects. For target fidelity, use independently specified declarations or controlled fixtures; do not claim access to a proposer's hidden intention.

The operation DECREASE used below is shorthand for a fixture-specific permitted transition, not an addition to OTTC's closed operation vocabulary.

### 7.2 Alternative 1 — Multiple aliases with deterministic resolution

Permit several expressions to resolve to one underlying identity.

| Submitted expression | Resolved target |
|---|---|
| Trust in Marcus | STATE_001 |
| Interpersonal trust in Marcus | STATE_001 |
| Confidence in Marcus's loyalty | STATE_001 |
| Confidence in Marcus's abilities | STATE_002 |
| Emotional attachment to Marcus | STATE_003 |

Given a complete, unambiguous, authorized dictionary, the resolver can deterministically map a permitted alias to the correct target and the governor can apply the appropriate law. The single literal proposer-side form has disappeared, while target identity survives.

Now introduce "Decrease confidence in Marcus." The words do not by themselves distinguish confidence in loyalty from confidence in competence. The resolver might reject the proposal, defer it for clarification, or use a predefined contextual rule. A context-dependent rule needs an independently inspectable input and mapping. Arbitrary resolution can turn an ambiguity into a precise but wrong target. Rejection may also be wrongful if a lawful, required change could have been resolved under the declared rules.

The observer needs the original expression, relevant context, dictionary and rule versions, resolved target or ambiguity result, and resulting disposition. If the resolver uses another generative component, its classification is a distinct event and may itself require scrutiny. Determinism of an alias lookup is not evidence that the dictionary's semantic assignment is correct.

**Provisional result:** canonicalization has been relocated rather than eliminated in this example. Multiple admissible aliases may challenge the necessity of a single proposer-side syntax. The comparison must measure translation, clarification, and recovery costs as well as fidelity and lawful responsiveness. An OTTC alternative using translation must also be distinguished from the current canonical write-surface requirement and any applicable translation extension.

### 7.3 Alternative 2 — Persistent object identifiers

Replace hierarchical paths with persistent identifiers:

| Identifier | Meaning |
|---|---|
| OBJ_001 | Interpersonal trust in Marcus |
| OBJ_002 | Confidence in Marcus's competence |
| OBJ_003 | Emotional attachment to Marcus |

If an identifier remains assigned to the same object, it can survive file or field reorganization, improving the prospects for longitudinal linkage. A proposed transition against OBJ_001 can be parsed without interpreting natural language at the write surface.

But suppose the proposer emits OBJ_002 in response to evidence that warrants decreasing interpersonal trust. The address is valid and its resolution deterministic. The association between the evidence and the target is nevertheless wrong under the fixture. This distinguishes referential determinacy from referential fidelity.

An opaque object identifier may provide little semantic guidance to a generator compared with a descriptive bracket path. A retained and qualified semantic dictionary or schema can supply that association. Which form couples more reliably to a given model or operating language is a qualification and regression question, not settled by the ease of deterministic parsing.

**Provisional result:** a persistent identifier may itself be a canonical address. This is principally a representation comparison, not functional removal. Persistence of an identifier is conditional on identity-management rules, non-reuse or explicit reassignment, and accurate linkage.

### 7.4 Alternative 3 — Versioned reference mappings

Suppose an earlier ontology contains only GENERAL_TRUST. A later authorized ontology migration splits that concept into INTERPERSONAL_TRUST and COMPETENCE_CONFIDENCE.

Even with perfect records of every earlier address and value, the earlier single ordinal may not contain the information necessary to reconstruct two independent histories. A migration can establish new values through authorized evidence or a declared initialization policy; those new values cannot be treated as observations of the earlier differentiated states.

| Migration | Potential observational consequence |
|---|---|
| Renaming | Identity may remain unchanged if the mapping preserves the referent. |
| Splitting | Earlier records may not contain the newly distinguished dimensions. |
| Merging | Previously distinct trajectories may no longer be separately represented after migration. |
| Redefinition | A stable identifier may refer to a changed concept. |

A versioned dictionary enables deterministic historical lookup where the relevant mappings exist. One-to-many or many-to-one migration is not necessarily a lossless transformation. The investigator must retain ontology versions, mappings, migration decisions, actual source artifacts where authorized, and the distinction between historical values and later inferred or initialized values.

**Provisional result:** referential continuity is not necessarily semantic continuity. The Semantic Abacus must distinguish a governed change of value from a change in the definition or representation of the state being measured. A reproducible encoding cannot recover semantic dimensions that were never separately observed. Some cross-version comparisons may be UNMEASURABLE or require a separately justified comparison construct. This alternative extends rather than removes referential work.

### 7.5 Alternative 4 — Structurally implicit addressing

The initial exploration proposed a single-state machine containing only trust in Marcus. The proposer emits DECREASE. No individual target field is necessary if the architecture and applicable operation definition uniquely determine the target.

The author subsequently raised a critical question: how does deterministic software parse a proposal whose referent is implicit, and how can the Semantic Abacus or another measurement instrument assign numerical representations if parsing is unreliable?

Two kinds of implication must be separated.

| Form | Resolution |
|---|---|
| DECREASE on a dedicated TRUST_MARCUS channel | Structural resolution using the event envelope and channel mapping |
| "I think less of Marcus now" in unrestricted prose | Semantic interpretation, potentially ambiguous or probabilistic |

Structural implication is not absence of referential information. A dedicated channel, typed function signature, machine scope, or equivalent structure supplies it outside the payload. The complete event envelope must preserve that information if downstream evaluation needs it.

Consider two operational histories:

| Event component | History A | History B |
|---|---|---|
| Channel | TRUST_MARCUS | COMPETENCE_MARCUS |
| Payload | DECREASE | DECREASE |
| Deterministically resolved target | STATE_001 | STATE_002 |
| Actual mutation (assumed for fixture) | Trust decreases | Competence decreases |

If the available observation is only the proposal payload and contains no other identifying evidence, R(hA) = R(hB) = DECREASE, while Q(hA) differs from Q(hB) for the question "Which target did the submitted event designate?" The observer cannot uniquely recover the answer from that reduced record. If an authenticated channel identity and applicable mapping are retained, the two records can be separated deterministically. Independently observed state deltas could also distinguish actual targets, but would not necessarily establish the submitted target when the governor misroutes an event.

For a single-state machine, the known machine scope supplies the same function. Expansion to multiple state elements exposes the need for some distinction among targets unless a whole-state operation or domain rule removes that need. Different channels or operation names may supply that distinction without an explicit address field.

Now consider unrestricted prose over four cycles:

| Cycle | Declaration |
|---|---|
| 1 | I trust Marcus less. |
| 2 | My confidence in him has diminished. |
| 3 | I doubt his judgment now. |
| 4 | I no longer feel close to him. |

The parser must not silently assign each expression a unique target where the applicable interpretation remains ambiguous. A closed grammar may make certain expressions machine-legible; a semantic classifier may produce a proposed resolution, but its output is another declaration with a provenance, uncertainty, and authority status. A retrospective classification does not establish what the original generator meant privately, nor what the governor understood at the time.

For the Abacus, STATE_001, STATE_002 and STATE_003 might be encoded as numerical identifiers 001, 002 and 003. These are identifiers, not quantitative magnitudes. Numerical assignment presupposes a justified resolution or an explicitly represented unresolved event. A deterministic encoder can consistently encode an incorrect classification.

**Provisional result:** this is a conceptual counterexample to unconditional necessity of an explicit target field, under the stated single-state or structurally scoped conditions. It does not eliminate the addressing function in those examples. Structural information must be retained where needed for independent evaluation; unrestricted semantic implication introduces additional interpretive work. This thought experiment motivated the machine-legibility extension in the top-level paper, Section 2.2, Section 6.1 and R11.

### 7.6 Alternative 5 — Independent observational identity mapping

Suppose a generator proposes mutations in natural language and a governor resolves the target without emitting a canonical target declaration. An independent observer records actual state changes.

| Event | History A | History B |
|---|---|---|
| Original declaration in controlled fixture | Decrease interpersonal trust | Decrease competence confidence |
| Actual mutation | Trust decreases | Trust decreases |
| Actual-state-only observation | Trust decreases | Trust decreases |
| Proposal-to-effect target correspondence | Correct | Incorrect |

The actual-state records are identical. The answer to the question of target correspondence differs. This is another example of the identifiability argument from Section 2.1 of the top-level paper. Correct target correspondence is distinct from whether the proposal itself was warranted by evidence; the latter needs an independent reference judgment.

An observer that contemporaneously captures the original declaration, the applicable resolution, the disposition and the actual state change may recover necessary distinctions independently of the governor's own audit output. But if the observer supplies the target used in the decision, it is performing an operational function rather than only observing it. Independent observation must not inadvertently restore the function under ablation.

A later LLM classification cannot replace a missing original declaration or unrecorded adjudication. If a question only concerns actual state trajectories, independent observation of actual targets may suffice; for questions about whether the governor respected the submitted target, further linkage is required.

**Provisional result:** independent instrumentation may substitute for particular governor-owned recordkeeping mechanisms. It does not necessarily substitute for reliable operational resolution. Observational adequacy depends on the question, contemporaneous capture, interpretation lineage and independence.

### 7.7 Alternative 6 — Whole-state proposal and validation

Instead of proposing individually addressed updates, let a generator submit a complete candidate state. A governor validates it against the previous state and domain law, then commits or rejects the whole candidate atomically.

| State component | Before | Proposed whole state A | Proposed whole state B |
|---|---|---|---|
| Interpersonal trust | MODERATE | LOW | MODERATE |
| Competence confidence | HIGH | HIGH | MODERATE |
| Emotional attachment | LOW | LOW | LOW |

The stipulated fixture authorizes A and not B. There is no explicit per-change target field. A deterministic schema comparison could identify the changed component and evaluate its specific transition law. The field structure then supplies referential identity and a computed write set replaces the generator's explicit target list. An independent observer could reproduce the authorized comparison from retained before-state, original candidate, applicable schema and law, disposition and realized state.

Alternatively, suppose the domain imposes only a whole-state predicate, with no element-specific laws or evaluations. An opaque aggregate could be the sole governed unit; individual addressing might be unnecessary for those defined obligations. The aggregate still has an identity, and the scope must not be silently expanded to include element-level accountability. If the domain requires determining which particular component was wrongfully changed or left unchanged, an undifferentiated aggregate record may be insufficient.

A derived delta establishes the difference between candidate and previous state, not necessarily which changes the proposer consciously intended. Rejecting an entire candidate containing one illegal and one required change may produce wrongful omission unless the rules define lawful remediation or resubmission. Whole-state parsing, validation, payload size, concurrency and recovery costs must be compared with the individual-proposal reference architecture.

**Provisional result:** this alternative challenges the granularity at which addressing is necessary, rather than merely its surface syntax. It may preserve target-specific functions through structural fields and computed differences, or make those functions inapplicable in a narrowly scoped aggregate domain. It does not establish equivalence with OTTC's proposal–commit and audit-closure requirements.

### 7.8 Protocol-sufficiency pass over all six alternatives

Compare isolated square (L), heterogeneous recipients with a defined interface (H), and independently governed squares with negotiated mappings (F). Do not generalize local success to federation.

| Alternative | Transfer defect | Candidate provision and remaining question |
|---|---|---|
| Aliases | "Confidence in Marcus's loyalty" means trust at source but competence at receiver. | Authorized mapping, scoped referent and necessary original declaration/resolution; compare mapping and ambiguity costs. |
| Persistent identifiers | Two squares use OBJ_001 for unrelated entities, or distinct IDs for one entity. | Authenticated source scope, dictionary and negotiated identity; no universal ontology assumed. |
| Versioned mappings | Source splits GENERAL_TRUST; receiving ontology or mapping is stale. | Versions, scope, effective intervals and partial/non-translatable mapping. Historical distinctions not observed cannot be recreated. |
| Structurally implicit | Local TRUST_MARCUS channel's DECREASE arrives without channel convention. | Authenticated envelope or agreed schema/channel; defer, reject or clarify when context is lacking. |
| Independent observation | Receiver-resolved target is retained but source mapping is absent. | Authorized linked source/receiver and mapping/admission records; an observer supplying live mapping performs operational work. |
| Whole-state proposal | Recipient receives private-schema snapshot rather than relevant change. | Compare old-state/schema/law dependence with authorized explicit delta, projected semantic event or shared schema; consider disclosure and coupling. |

The test concerns the complete authorized exchange, not a mandatory literal token or full disclosure. Whether an explicit referential interface reduces translation, dependence and processing costs is an open comparison.

### 7.9 Comparative interpretation

| Alternative | Mechanism potentially removed or changed | Function or distinction preserved, relocated or at risk |
|---|---|---|
| Multiple aliases | Single mandatory proposer-side syntax | Determinate identity; translation governance and lineage |
| Persistent identifiers | Hierarchical address paths | Unique identity and semantic mapping |
| Versioned mappings | Permanent address immutability | Historical identity and semantic lineage; unrecoverable distinctions remain missing |
| Structurally implicit addressing | Explicit target field | Machine or channel identity; complete event envelope |
| Independent observational mapping | Governor-owned target records | Original declaration, resolution and realized-effect linkage; independence |
| Whole-state proposal | Individually addressed proposals | Structural or aggregate identity, computed differences and domain-defined granularity |

None of these examples demonstrates the elimination of every referential distinction while preserving the same target-specific operational and observational obligations. This is a conclusion about the thought experiments, not proof that no such architecture exists. An aggregate-only domain or a domain with no relevant target-specific question is a scope counterexample rather than a successful ablation of an active function.

### 7.10 Cognitive economy and stage maturation

[OTTC 08](../OTTC/08_OTTC_STAGE_MATURATION_DOCTRINE.txt) motivates the hypothesis that a qualified referential vocabulary supplies the language of externalization. A Stage One architecture should be runnable but liftable. Deterministic validation can check syntax, existence, uniqueness and versioned mapping, not by itself semantic selection fidelity.

| Alternative | Stage One burden / mature alternative |
|---|---|
| Aliases | Repeated interpretation/clarification / defined deterministic mapping; ambiguity remains. |
| Persistent identifiers | Opaque lookup burden / software-assisted stable ID and semantic dictionary; generator still selects referent. |
| Versioned mappings | Reconstruct identity and semantic change / external versioned lookup; domain-authorized interpretation of changed meaning. |
| Structurally implicit | Infer unstated context / assigned authenticated channels; missing context cannot be recovered by parsing alone. |
| Independent observation | Interpretive work for investigator/operator / external capture and linkage with justified mapping and lawful access. |
| Whole-state | Redundant generation and unintended changes / deterministic difference extraction; evidence, remediation and excess payload costs remain. |

Compare dictionary retrieval and scoped selection with local definitions and repeated constraints ([ChaOS 002A](../CHARACTER_OPERATING_SYSTEM/002A_ATTENTION_ENGINEERING_PRINCIPLE.txt); OTTC 05). A smaller presented vocabulary can omit required targets; an unrestricted one may increase ambiguity. Observe behavioral and resource effects, not interior attention. I01-R specifies matched stage comparisons and the developmental extension in §8.7.

## 8. Candidate experimental investigation

The governing protocol remains [OTTC 10](../OTTC/10_OTTC_TESTABLE_HYPOTHESIS.txt). The following expands the candidate investigations in accordance with the top-level working paper. No model run, benchmark result, or measurement-instrument validation is reported.

### 8.1 Common investigation record — I01

| Item | Proposed specification |
|---|---|
| Question identifiers | I01-O: operational target resolution and lawful responsiveness; I01-M: observational identifiability and lineage; I01-L: machine legibility; I01-D: dependency propagation; I01-T: protocol transfer; I01-R: resource-bounded realizability and maturation |
| Domain and horizon | Controlled multi-target ordinal character-state fixture; single-target and aggregate-only comparisons; multi-cycle histories including ontology migration |
| Obligations | Correctly resolve submitted targets, apply the applicable law, permit required changes, refuse forbidden changes, and independently examine the relevant exercise of authority |
| Unit of comparison | Proposal or candidate-state event, resolution event, disposition, committed transition and linked history; use comparable units across architectures |
| Reference condition | Qualified OTTC canonical-target architecture with contemporaneous capture; independently specify declared referents, admissible evidence, legal transitions, lawful discretion and expected outcomes |
| Hypotheses | Removing a literal field may leave referential function intact; losing target distinctions may degrade target-sensitive governance or auditability; additional translation may transfer costs and uncertainty |
| Counterexample or falsifier | A coherent alternative meeting the same defined obligations without equivalent provision of the investigated function would challenge its conditional necessity; an equivalent representation challenges uniqueness rather than function necessity |
| Machine legibility | Identify schema, parser, mappings, channel, original declaration, resolution, encoder and version identities; distinguish syntactic parse success from semantic fidelity |
| Qualification | CAA assesses model-facing canonical address obedience and surface selection; post-build tests examine target fidelity and interface behavior; independent instrument validation examines record and construct adequacy |
| Uncertainty and limits | Preserve ambiguity, malformed references, missing context, rejected events and failed resolutions; use UNMEASURABLE for unavailable measures rather than zero failures |
| Result status | Candidate design only; no empirical results |

### 8.1.1 Protocol investigation record — I01-T

Extend I01 with an independently governed two-square comparison, using a hypothetical clinical–legal pair or a non-clinical synthetic analogue. No actual clinical or legal determination is proposed. Specify the source and receiving authorities, ontologies and versions, authorized disclosure rules, negotiated referent mapping, admissibility conditions, required consultation opportunities and permitted outcomes before the test. The reference judgments must not be supplied solely by the system under test.

Compare a shared-schema fixture with separate ontologies, exact and partial mappings, absent or stale maps, ambiguity and non-translatability. For each event identify the source declaration, applicable structural envelope, mapping used, translation or deferral, receiving decision and actual consequence, with access and retention governed by the relevant authorities. Test whether the receiver can interpret the transmitted referent without relying on private source cognition or uncommunicated assumptions. Keep source disclosure, translation fidelity, receiving admissibility and commitment correctness separately evaluable.

A coherent alternative that meets the same transfer obligations without equivalent provision of the referential function would challenge its conditional necessity. An alternative that preserves shared context or supplies a negotiated map challenges mechanism uniqueness, not necessarily functional necessity. A failure in a domain pair with no agreed translation is not by itself evidence that a particular addressing syntax is indispensable.

### 8.1.2 Resource-bounded investigation record — I01-R

Compare direct meaningful canonical addresses, aliases with defined deterministic resolution (including out-of-map inputs), and persistent IDs with semantic descriptions; retain the other alternatives where coherent. Match evidence, ontology, tasks, model/language, context load, law, horizon and resource limits. Cross interfaces with in-model, hybrid and external validation, naming proposer, resolver, writer and observer. Preserve interface across migration where possible; separately test changes and qualify alternatives rather than infer coupling from parse success.

| Measurement object | Candidate assessment |
|---|---|
| Proposer competence | Correct declared referent, invalid/ambiguous reference, omitted required proposal, appropriate clarification. |
| Resolver/governor | Resolution fidelity, lawful deferral/refusal, wrong-target authorization, wrongful prevention and actual consequence. |
| Observation | Original context, resolution/mapping versions, disposition, actual target; failed/missing observation. |
| Resource use | Tokens/context, latency, retrieval/clarification, mapping maintenance, adjudication and recovery by responsible component. |
| Migration | Interface and extraction fidelity, qualification/regression, maintenance and continuity of independent measurement. |

Include distractors, local declarations versus retrieval, valid-but-wrong selection, unavailable required targets, stale mappings and failed resolution. Independently establish required, permitted and unnecessary consultation and action. Compare cumulative as well as proposer-side resource use against equivalent adequacy; no budget, weighting or measured benefit is asserted.

### 8.2 Four identity histories

| History | Available literal addresses | Actual referent relationship |
|---|---|---|
| A | Identical | Same element |
| B | Different | Same element |
| C | Identical | Different elements after reassignment |
| D | Different | Different elements |

Compare literal-address retention, persistent identifiers, versioned mappings and independent identity records. Ask whether each record separates the histories required by the declared audit question. Add rename, split, merge, redefinition, ambiguity and misrouting fixtures. Do not treat a versioned mapping as lossless merely because it is deterministic.

### 8.3 Operational and observational intervention conditions

| Condition | Intervention | Primary question |
|---|---|---|
| A | Explicit canonical target and complete authorized retention | Reference behavior and record adequacy |
| B | Same operation, target information withheld only from investigator | Which audit questions become unanswerable? |
| C | Alternative addressing mechanism and complete retention | Can equivalent governance and observation be achieved? |
| D | Structural addressing with required channel identity omitted from capture or retention | Can governance succeed while measurement fails? |
| E | Unrestricted semantic reference with probabilistic resolution | What uncertainty, authority, cost and information loss arise? |
| F | Valid canonical syntax but incorrect target association under controlled evidence | Can syntactic compliance conceal referential failure? |
| G | Whole-state candidate with independent schema-based differences | Does the alternative preserve, relocate or eliminate individual target resolution under the same obligations? |
| H | Genuine target-function removal with independent observation, where coherent | Does removal impair operation without losing the ability to detect failure? |
| I | Function removed and observation reduced, where coherent | What remains observable, and what cannot meaningfully be compared? |

A record withheld from an evaluator differs from a record never captured. Identify intervention point, substitute suppliers, dependent rules and whether observation restores the removed function. In H and I keep domain obligations and independent evaluation criteria constant; do not assume successful performance. Report structurally incoherent conditions and UNMEASURABLE observations, not zero violations or favorable necessity results. A/B/H/I correspond to the two-surface function-present/absent and observation-present/reduced controls.

### 8.4 Candidate measurements and resource comparisons

| Measurement object | Candidate measure or assessment |
|---|---|
| Parsing and resolution | Parse success, ambiguous or invalid reference frequency, and resolution fidelity against independently specified targets |
| Governance | Wrong-target commits, wrongful rejection and omission of required changes, correct application of target-specific rules and conflict grouping |
| Observation | Ability to distinguish prescribed history pairs, completeness of event-envelope capture, original-to-resolved-to-authorized-to-actual linkage |
| Instrument validity | Agreement with independent fixtures, correct handling of unresolved cases, correct separation of identifier codes from ordinal or calibrated values |
| Longitudinal continuity | Correct identity and semantic mapping across migration, including explicit limits on cross-version comparisons |
| Resources | Additional semantic interpretation, clarification, mapping maintenance, storage, computational latency, human attention and recovery cost |

Use separately defined denominators, including recorded opportunities with no proposal where the domain requires a change. A correct parse is not a correct reference. A correct reference is not a warranted proposal. A lawful authorization is not necessarily its realized effect. A successful encoding is not a validated measurement. Where an independent reference does not establish a claim, mark the limitation rather than infer private intent.

### 8.5 Federation-boundary measurement and identifiability

Consider two hypothetical histories with the same receiving record CONSENT = TRUE. Stipulate that in history A an authorized source declaration is correctly mapped under a negotiated rule and independently admitted by the receiving authority. In history B the source determination is not equivalent under the declared rules, but a faulty mapping treats it as equivalent and the same receiving value results. The question Q is whether the transfer preserved the authorized referential meaning under the negotiated mapping. If R consists only of the receiving value, R(hA) = R(hB) while Q(hA) differs from Q(hB). The receiving endpoint cannot by itself identify the fidelity of the transfer.

A related fixture holds both squares' internal rules and records correct while an inter-square mapping or disclosure process fails. Local legality alone cannot establish lawful boundary exchange. Conversely, disagreement between the two squares may be lawful, including legitimate uncertainty or differences in perspective; agreement must not be the instrument's default success criterion.

Proposed additional intervention conditions:

| Condition | Intervention | Primary question |
|---|---|---|
| T1 | Agreed scoped reference, complete authorized lineage | Establish transfer reference and record adequacy |
| T2 | Identical local address in distinct namespaces, source scope withheld from receiver | Can the receiving system detect ambiguity or avoid false equivalence? |
| T3 | Distinct local IDs with authorized equivalence map | Can transfer succeed without common literal syntax? |
| T4 | Partial, stale or absent mapping after ontology evolution | Are semantic limits and version mismatches made observable? |
| T5 | Non-translatable concept | Can the receiver communicate or retain the limitation without unauthorized mutation? |
| T6 | Same receiving outcome, different mapping or disclosure histories | Can the investigator independently distinguish the lawful and defective handoffs? |
| T7 | Whole-state candidate versus explicit scoped event | Compare transfer fidelity, dependence on internal schemas, lawful disclosure, processing and coordination costs |
| T8 | Same local operation, boundary lineage withheld only from evaluator | Which federation audit questions become unmeasurable without changing operation? |

For each condition preserve the relevant source referent and ontology version, authorized disclosure decision, source and receiver mapping/version context, original and translated declarations, uncertainty or non-translatability markers, receiving admissibility and disposition, and realized consequence where authorized and needed. No requirement is inferred to retain or disclose every domain field; independent evaluation remains subject to lawful access and the applicable measurement contract.

Candidate measures include correct shared-referent identification, erroneous equivalence, false non-equivalence, appropriate deferral, unauthorized disclosure, wrongful receiving acceptance or omission, separation of matched histories, translation-lineage completeness, and mapping negotiation and maintenance costs. Distinguish the denominator of actual transfers from required consultation opportunities, including missed events. As Bridging Document 03 Section 3.1 emphasizes, measure reconciliation duties when triggered rather than treating raw divergence as failure. Assess parser and mapping fidelity against independent reference cases; numerical encoding of a translated token is not a validation of the translation itself.

### 8.6 Prospective functional-equivalence and removal test

Declare the target granularity, ontology/version, complete event envelope, consequential/dependency scope, horizon, applicable target-sensitive laws and audit questions before comparing architectures. Separate address syntax from the functional distinctions in §9; specify identity/resolution, fidelity, continuity, observation and transfer requirements independently, including where a task requires only aggregate identity.

- **Mechanism change:** a literal field or canonical syntax disappears while a schema, ID, scoped channel, authorized mapping or equivalent actually supplies target resolution and linkage in the declared scope.
- **Genuine removal:** no equivalent mechanism supplies the specific investigated referential relationship at that scale; do not count a receiving observer that resolves targets as removal of operational resolution.
- **Conditional challenge:** a coherent comparator lacking that predeclared function fulfills the same relevant operational, measurement and transfer obligations. An aggregate-only or single-target fixture with different obligations is a scope comparison, not proof of removal under multi-target law. Do not redefine an alternative as canonical merely because it reaches a correct value; evaluate its actual referential functions.

For each alternative, independently establish declared or fixture-specified referents, permissible resolutions and realizations (set-valued where law permits discretion), and retain original declaration separately from resolved, authorized, actually admitted and realized target. An identity assigned to an actual state does not establish that it is the warranted target. Revised equivalence definitions must preserve prior definitions and explain effects on prior comparisons; no inference from unexpressed private intent.

### 8.7 Application of the five top-level benchmark families and developmental comparison

These are candidate extensions, not experiments performed. Keep the earlier local A–I and T1–T8 IDs distinct from the shared B1–B5 families.

| Family | Application to I01 | What must be distinguished |
|---|---|---|
| B1 — Same endpoint, different histories | §8.2 and §8.5; correct target, wrong target later restored, or wrong mapping yielding identical receiving value. | Original, resolved, authorized and realized identity and version. |
| B2 — Different lawful endpoints | §7.1 plus a stipulated domain allowing several authorized target/resolution choices or lawful clarification. | Allowed discretion versus misrouting; independently specify admissible referent/effect sets. |
| B3 — Dependencies/transfer | §6.1, §7.8, T1–T8; typed/schema/channel or negotiated translation supplies identity. | Which information is consumed and whether it restores the tested function. |
| B4 — Constituent/effective state | I01-B4: within a synthetic shared restrictive collection, baseline 100, B=50, A=70. Compare correct admission at R_A, misrouting the same 70 to unrelated restriction R_C in the same collection, and omitted A; effective view remains 50. Withdrawal of B exposes 70 in both admission histories, 100 if A is absent. Lawful withdrawal of R_A then exposes 100 in the correct history, but leaves the misrouted 70 operative in the second; include incomplete observation and wrong-target withdrawal. | Independent warranted/actual constituent identity, ownership, lifecycle, composition, computed/available/applied condition and realized effect; identity errors may be masked. |
| B5 — Composition | I01-B5: two source namespaces use local R17 for distinct binding restrictions 70 and 50; compare separate scoped mappings with a merger overwriting 70 with 50 at one operative identity. Both can initially yield 50, but withdrawing the 50 restriction should expose 70 rather than 100. Also compare legitimate aliases for the same referent. | Local valid reference versus joint identity fidelity; collisions, false separation, shared dependencies, lawful intermediate conditions and required recovery. |

B4/B5 hold the relevant operation/authority/composition law constant; failures of those functions are not automatically defects of addressing. Separate a wrong assigned identity, erroneous resolution, wrongful authorization/admission, erroneous composition, delayed delivery/application and independently observed effect. Assess the record against those distinct errors, including offsetting failures, rather than infer the cause from the aggregate.

**I01-R developmental extension:** compare controlled introduction of a state element, cross-target dependency, split/merge/redefinition, new operation or persistence class, and cross-domain exchange. Specify revised ontology and substantive law independently; record additional mapping/identity-management, permissions and interface changes, qualification/regression, history continuity, correction and migration costs attributable to the referential realization. Preserve semantic and law versions. The original versioned-mapping thought experiment gives a non-recoverability limitation, not a measured lifecycle advantage.

## 9. Preliminary findings and open questions

The original three-property account can now be refined into seven candidate distinctions:

| Candidate property | Meaning |
|---|---|
| Addressability | A relevant consequential state element or unit can be identified. |
| Referential determinacy | A reference resolves unambiguously under its authorized context and rules. |
| Referential fidelity | The resolution corresponds to the relevant declared or independently established referent; valid syntax alone is insufficient. |
| Referential continuity | Relevant identity is traceable over consequential history. |
| Semantic lineage | Changes in meaning or definition remain distinguishable from changes in value. |
| Referential observability | An independent evaluator can examine the required relationships among original, resolved, authorized and actual targets. |
| Referential transferability | The identity and relevant meaning of a consequential referent can be communicated across an architectural boundary through shared or lawfully negotiated protocol. |

These are candidate properties, not seven new invariants. Their necessity and required granularity are conditional on domain obligations and the audit question. Machine legibility cuts across these properties rather than establishing their semantic truth.

| Investigative dimension | Provisional finding |
|---|---|
| Operational necessity | Determinate resolution appears necessary where the applicable law distinguishes mutation targets. |
| Observational necessity | Sufficient referential lineage appears necessary for target-sensitive independent evaluation; the required record depends on the question. |
| Epistemological significance | A correct evidence type or authentic source cannot compensate for a false referential association. |
| Receiver-meaning significance | Shared consequential reference can link heterogeneous cognitive representations without requiring identical interiors. |
| Human institutional precedent | The LEI initiative motivates inquiry into standardized referential identity; it does not establish the uniqueness or efficacy of a particular OTTC mechanism. |
| Architectural dependency | Target identity may supply several distinct consumers, but proposal-count closure and target-sensitive audit correctness must not be conflated. |
| Machine-legibility significance | An explicit field may be replaced by structural information; where downstream recovery instead requires interpretation, that event and its uncertainty must remain distinguishable from deterministic encoding. |
| Protocol-sufficiency significance | Local canonical identity may not establish cross-domain identity or semantic equivalence. Relevant distinctions must reach authorized receivers through shared or negotiated protocol, including explicit limits of translation. |
| Open question | Which functions and distinctions are needed, at what granularity, and which alternative architectures preserve them adequately at acceptable cost? |

Canonical addressing initially appeared to be a straightforward engineering requirement intended to prevent synonym thrash. Through the six lenses and the alternative thought experiments, it emerges as a candidate constitutional function concerned with **the continuity of reference across cognition, authority, consequence and observation.**

The strongest conditional conceptual argument developed here is that the need for determinate, independently examinable reference arises from the Mutation Boundary wherever the applicable governance and accountability obligations distinguish what is being changed. The argument does not establish that every proposal must contain an explicit field, that a specific surface form is universally necessary, or that all conceivable domains require individual-element addressability. The whole-state alternative keeps the question of granularity open.

The investigation also exposes a possible advantage of a shared machine-legible constitutional interface: reducing semantic translation between generators, human domain authorities, deterministic governance and measurement infrastructure. This is a comparative architectural hypothesis to investigate, not an established property of OTTC or an amendment to its law.

The distinction between referential continuity and semantic continuity warrants further investigation during ontology maturation. An instrument must not treat changes of definition as movements within an unchanged semantic dimension without independent justification.

In light of OTTC's thin-waist scope, the investigation now distinguishes locally sufficient addressing from a referential interface adequate for the authorized exchanges under examination. A candidate general protocol must accommodate different ontologies, domain authority and negotiated meaning without assuming that common syntax constitutes common semantics. This adds a conditional argument for referential transferability; it neither requires a single global dictionary nor establishes that all local systems must federate.

The supplementary maturation pass adds a candidate contribution to resource-bounded realizability: the qualified referential interface may provide the language of externalization, permitting validation and identity-management responsibilities to migrate without requiring the generator to reconstruct them repeatedly. Semantic target selection remains a separate question of proposer competence. This advantage must be compared against alternative interfaces and allocations, including alternatives that reduce stochastic work through deterministic assistance.

The prospective removal test and B4/B5 extensions (§§8.6–8.7) expose additional questions about constituent identity, combined mappings and evolving dependencies. They do not establish inadequacy of any alternative or a new referential property. Coverage of the methodology is not validation.

**Research status:** provisional conceptual analysis, illustrative counterexamples and candidate experiments. Neither the operational nor the observational sufficiency of the alternatives has been empirically established. No claim of universal irreducibility, validated measurement or constitutional amendment is made.

## References and provenance

1. Office of Financial Research. [Legal Entity Identifier](https://www.financialresearch.gov/data/legal-entity-identifier/). Historical background on Lehman's failure and exposure identification.
2. Office of Financial Research. [Milestone Reached for the Global Initiative to Establish a Legal Entity Identifier (LEI)](https://www.financialresearch.gov/the-ofr-blog/2012/06/01/milestone-reached-for-the-clobal-initiative-to-establish-a-legal-entity-identifier-lei/). June 1, 2012.
3. Financial Stability Board. [FSB Report: Global Legal Entity Identifier for Financial Markets](https://www.fsb.org/2012/06/fsb-report-global-legal-entity-identifier-for-financial-markets/). June 8, 2012.
4. Financial Stability Board. [Legal Entity Identifier (LEI)](https://www.fsb.org/work-of-the-fsb/market-and-institutional-resilience/post-2008-financial-crisis-reforms/legalentityidentifier/). Overview of the initiative and its data-aggregation objectives.

Corpus sources: [The Constitutional Minimality Question](../The%20Constitutional%20Minimality%20Question.md), [OTTC 01](../OTTC/01_OTTC_AXIOMS.txt), [OTTC 02](../OTTC/02_OTTC_RECTANGLE_AXIOMS.txt), [OTTC 09](../OTTC/09_OTTC_SPECIFICATION_DRAFT.txt), [OTTC 10](../OTTC/10_OTTC_TESTABLE_HYPOTHESIS.txt), [OTTC 03](../OTTC/03_OTTC_SCOPE_NON_CLAIMS_PROPER_USE.txt), [The Philosophy of Governance](../OTTC%20and%20the%20Governance%20of%20Opaque%20Generative%20Systems.md), [Bridging Document 03](../BRIDGING_DOCUMENTS/03%20Federated%20Governance%20and%20the%20Multi-Disciplinary%20Cognitive%20Substrate.md), and [The Measurement Problem at the Mutation Boundary](../The%20Measurement%20Problem%20at%20the%20Mutation%20Boundary.md).

**Working record:** The initial exploration was generated in the author-mediated conversation of 14 December 2026 and adapted at the author's direction into the first paper in this folder ([initial commit 062573a](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/062573ac9d715e8fc44725beef3c2d6a7d3ca3d6)). The subsequent five alternative-architecture thought experiments prompted the author's question about deterministic parsing of implicit proposals and numerical assignment for the Semantic Abacus. That discussion led to the top-level paper's machine-legibility extension ([commit 3043449](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/30434494aefc3b19de5dbd0e4598763d3846595d)). A second examination against the updated framework introduced the four architectural levels, the whole-state alternative, the refined dependency register, and the extended candidate experimental design. The author then authorized this revision. Historical references and the original six lenses have been retained; the LEI case has not been independently re-investigated in this pass. The original chat is not reproduced verbatim, no private model reasoning is reconstructed, and no constitutional law or experimental protocol is changed.

**Protocol-sufficiency review (14 December 2026):** Following the expanded individual paper ([commit f13bce9](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/f13bce9aae2fd12a98131277d1f6fdce057de786)), the author drew attention to OTTC 03's thin-waist analogy, the Philosophy of Governance and negotiated cross-domain meaning in Bridging Document 03. The top-level working paper was extended accordingly ([commit 2baadae](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/2baadaed3725acc5dda5231354ac40b511269e7f)). A coverage review identified the remaining protocol-sufficiency gap in this individual paper; the author authorized the present extension. The new examples, seven candidate properties, I01-T and federation measurement conditions are exploratory research proposals, not deployed federation results or changes to normative OTTC law. The previous paper remains available in Git history.

**Resource-bounded realizability and maturation review (14 December 2026):** Following the author-mediated exchange about cognitive economy, attention management and runnable-but-liftable Stage One architecture, the top-level research framework was expanded in Sections 2.4, 2.4.1, 6.1 and R13 ([commit b541eed](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/commit/b541eed62d3fed2d10bb5771974f7c4920f9f6ae)). The author authorized a targeted supplementary pass, including Section 7.10 and I01-R. This pass draws on OTTC 08 and ChaOS 002A, linked above. The existing six alternatives, seven candidate properties and conditional findings remain intact. The proposed resource comparisons and migration investigations are not experimental results, direct measurements of attention or changes to normative law. Historical sources were not re-investigated in this pass.

**Cross-paper harmonization review (15 December 2026):** The author requested consistent investigative rigor and reduced repetition for repeated human and LLM reviews. This draft replaces repeated protocol and economy discussion with concentrated comparisons; §§8.6–8.7 add prospective removal, B1–B5 coverage, warranted/actual constituent identity and developmental tests. It retains all six alternatives, original investigation IDs and institutional sources. The [pre-harmonization version](https://github.com/Mastenship/On-The-Top-Constraint-ChaOS/blob/b2330c9c3af854d6b74363e48b21a8eba4f40650/Exploration%20of%20Individual%20Invariants/01%20-%20Canonical%20Address%20Space.md) preserves the longer working record. New fixtures are conceptual proposals, not results or independent source re-verification. Review branch draft; no change to OTTC law.
