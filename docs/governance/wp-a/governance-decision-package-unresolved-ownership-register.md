# WP-A — Governance Decision Package & Unresolved Ownership Register

> **Artifact state:** `RECONSTRUCTED_GOVERNANCE_DECISION_PACKAGE_DRAFT v0.1`. Assistant-produced candidate decision decomposition from SA-16 and the current WP-A archive. It is not a historical source, governance decision, approval record, owner appointment, implementation authorization, test report, or independent review.

- Workstream: WP-A — Identity, Revision, Content & Digest Contract Closure Review
- Recorded: 2026-12-09
- Branch: `main`
- Inputs: [WP-A README](README.md), [Source Artifact Register](source-register.md), [Traceability Matrix](traceability-matrix.md), [IC-03/IC-04 Decision & Conflict Matrix](IC-03-IC-04-decision-conflict-resolution-matrix.md)
- Decision namespace: provisional `WP-A-GD-01–10` (draft-local; not canonical)
- Approval: NONE RECORDED
- Accountable owners / approvers: NOT APPOINTED / NOT VERIFIED
- WP-A: OPEN

## 1. Purpose and rules

This package decomposes cross-contract conflicts into individually reviewable decision candidates. It is intended to make governance questions explicit before any normative contract or schema is changed.

The IDs `WP-A-GD-01–10` are an isolated provisional namespace chosen for this draft. A repository search for the exact prefix and the existing `CONS-DEC-07` label returned no matches; this is a limited search, not proof that no external or historical register exists. These IDs must not be represented as canonical or used to replace legacy identifiers. Before promotion, reconcile them against recovered source records and the authoritative decision register.

### Status vocabulary

- `PROPOSED_DRAFT`: recommendation authored; no approval.
- `BLOCKED_SOURCE`: exact historical source or provenance is missing.
- `BLOCKED_AUTHORITY`: accountable owner or approver is not established.
- `PENDING_EVIDENCE`: required design or verification evidence is not available.
- `APPROVED`: only after explicit approval by the designated authority for the exact decision revision.
- `SUPERSEDED`: only through a recorded successor decision; historical record retained.

All ten records are currently `PROPOSED_DRAFT`, with relevant source/authority/evidence blockers. No record is approved.

### Authority discipline

Role names below describe the expertise/authority that must be identified; they do not appoint a person or assert that such a role currently exists. “Accountable owner” and “approver” are separate fields. A contract editor cannot approve their own governance decision merely by authoring it. The actual authority model must be established under IC-10 and applicable organizational governance.

## 2. Decision register summary

| Draft ID | Decision topic | Candidate semantic owner(s) | Current state | Primary blocker |
|---|---|---|---|---|
| WP-A-GD-01 | Cryptographic profile registry, namespace and policy authority | IC-04; IC-07 for temporal selection | PROPOSED_DRAFT | Registry authority and source |
| WP-A-GD-02 | Typed reference envelope and registry resolution | IC-R2-002 candidate shared contract; domain registries | PROPOSED_DRAFT | Reference contract owner and resolver authority |
| WP-A-GD-03 | SignedStatement descriptor binding mode | IC-04 with IC-03 digest descriptor | PROPOSED_DRAFT | Normative byte grammar and archival semantics |
| WP-A-GD-04 | Temporal semantics and historical crypto-policy selection | IC-07; IC-04 supplies policy content | PROPOSED_DRAFT | Trusted-time model and policy precedence |
| WP-A-GD-05 | IC-04 to IC-06 handoff and common outcome envelope | IC-04 facts; IC-06 appraisal; IC-R2-001 common envelope | PROPOSED_DRAFT | Outcome field ownership and handoff schema |
| WP-A-GD-06 | VerifierExecutionRecord ownership and independence evidence | Shared record candidate; IC-06 evaluates independence | PROPOSED_DRAFT | Record owner, schema and provenance authenticity |
| WP-A-GD-07 | Durable cryptographic operation semantics | IC-08 | PROPOSED_DRAFT | Provider capabilities and recovery protocol |
| WP-A-GD-08 | Migration lineage, orchestration and cutover | IC-09 | PROPOSED_DRAFT | Migration authority and state machine |
| WP-A-GD-09 | Principal binding, identity and authorization authority | IC-01 identity; IC-04 cryptographic facts; IC-10 governance | PROPOSED_DRAFT | Identity issuer and delegated authority model |
| WP-A-GD-10 | Historical source recovery and legacy ID mapping | IC-10 governance process; source owners | PROPOSED_DRAFT | Original source and approval records unavailable |

## 3. Individual decision records

### WP-A-GD-01 — Cryptographic profile registry, namespace and policy authority

**Problem.** IC34-XA-F01/F04/F05 expose overlapping notions of crypto profile, algorithm policy, canonicalization profile, digest framing and temporal selection. A duplicated authoritative algorithm registry would create collision and drift risks.

**Options.**
1. IC-03 owns both digest semantics and hash primitive/algorithm registry. Simple local ownership, but conflicts with the proposed separation of semantic coverage from crypto primitive policy.
2. IC-04 owns all cryptographic primitive/profile definitions and their authoritative registry; IC-03 references immutable exact profile revisions. Clear separation, but requires a registry namespace, issuer and governance model.
3. A central global registry owns all profiles. Easier cross-domain discovery, but risks centralizing domain semantics and authority.

**Recommendation.** Prefer option 2 as a candidate: IC-03 owns digest purpose, coverage, canonical bytes and digest-input framing; IC-04 owns cryptographic primitive/profile identifiers, parameters and algorithm-policy content; IC-07 owns temporal selection of policy revisions. A global catalog may index definitions but must not silently become semantic owner.

**Trade-offs / constraints.** Avoid duplicate algorithm registries; distinguish profile definition from policy selection; no implicit latest; retired/deprecated profiles remain resolvable for historical verification under explicit policy; profile namespace and issuer must be explicit.

**Cross-contract dependencies.** IC-03, IC-04, IC-07, IC-R2-002, IC-R2-008, IC-10.

**Accountable owner required.** Named crypto-profile registry owner with authority over profile schema, namespace and lifecycle; IC-04 contract owner for semantic contract text. NOT APPOINTED.

**Approver required.** Governance authority designated by IC-10, with security/cryptography review and affected contract owners consulted. NOT APPOINTED.

**Evidence required.** Recovered original D-05/IC-R2-008 sources; registry ownership matrix; namespace and collision rules; versioned profile schema; compatibility/retirement policy; tests for unknown, retired, conflicting, wrong-purpose and historical profile resolution.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_SOURCE / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-02 — Typed reference envelope and registry resolution

**Problem.** IC34-XA-F04/F07/F12 require exact typed references while IC-R2-002 is a candidate shared contract. Domain-specific registries need a common envelope without conflating reference identity, resolution, trust and authorization.

**Options.**
1. Each contract defines unrelated reference shapes. Domain autonomy is high, but interoperability and consistent exact-reference semantics suffer.
2. IC-R2-002 defines a shared typed envelope and resolution semantics; domain contracts own target-specific identity and registry semantics. Better interoperability while retaining semantic ownership.
3. A global registry owns all reference meanings and authorization. Consistent but over-centralizes domain authority and risks making resolution imply trust.

**Recommendation.** Prefer option 2 as a candidate. Shared envelope should carry reference kind, issuer/namespace, immutable revision or external pin, and explicit strength (e.g. identity-only, exact, external-pinned). Domain registry remains authoritative for the referenced definition/object. Resolution must not imply authorization, authenticity or freshness.

**Trade-offs / constraints.** No implicit latest; no silent strength promotion/demotion; wrong-type references rejected; stale/unknown/unavailable resolution distinguished; external references require explicit pinning and trust policy. Resolver availability and revocation behavior need explicit semantics.

**Cross-contract dependencies.** IC-01, IC-02, IC-03, IC-04, IC-06, IC-07, IC-09, IC-R2-002, IC-10.

**Accountable owner required.** IC-R2-002 semantic owner plus owners of each authoritative domain registry. NOT APPOINTED.

**Approver required.** IC-10-designated governance authority; identity/security authorities consulted. NOT APPOINTED.

**Evidence required.** Original IC-R2-002 source; reference envelope schema; namespace ownership; resolver protocol; exact/identity-only/external-pinned conformance vectors; wrong-type, stale, collision, substitution and unauthorized-resolution tests.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_SOURCE / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-03 — SignedStatement descriptor binding mode

**Problem.** IC34-XA-F02/F03 require an unambiguous signature input and complete binding to the exact digest descriptor. Embedding the descriptor and referencing it immutably have different archival and resolution properties.

**Options.**
1. Embed the complete digest descriptor in SignedStatement. Self-contained and robust for archival verification, but increases statement size and requires a canonical encoding.
2. Include an exact immutable descriptor reference. Smaller and avoids duplication, but verification depends on durable reference resolution and availability.
3. Support both under one versioned grammar. Flexible, but increases parser and policy complexity and creates downgrade/ambiguity risks unless tightly constrained.

**Recommendation.** Prefer option 1 for the baseline signed representation. Consider option 2 only as a separately versioned profile with mandatory immutable pinning, inclusion/authenticity evidence, and archival resolution guarantees. Do not permit ambiguous “descriptor may be embedded or looked up” behavior within the same profile.

**Trade-offs / constraints.** Define exact field ordering, length framing, domain separation, encoding, absent/unknown-critical-field behavior and signature context. Bind subject identity and exact revision, digest purpose/coverage, canonicalization profile, digest-input framing profile, crypto profile, digest output, and signature context. Separate digest-input framing from signature-input framing.

**Cross-contract dependencies.** IC-03, IC-04, IC-07, IC-09, IC-R2-002, IC-R2-008.

**Accountable owner required.** IC-04 SignedStatement profile owner with IC-03 digest-descriptor owner. NOT APPOINTED.

**Approver required.** IC-10-designated technical/security authority after independent cryptographic protocol review. NOT APPOINTED.

**Evidence required.** Normative grammar; canonical byte-level examples; golden vectors; cross-language independent implementations; mutation, replay, cross-context, parser differential, unknown-field and archival-resolution tests.

**Current disposition.** `PROPOSED_DRAFT / PENDING_EVIDENCE / BLOCKED_AUTHORITY`.

### WP-A-GD-04 — Temporal semantics and historical crypto-policy selection

**Problem.** IC34-XA-F05 and IC-R2-004 require policy evaluation across operation time, trusted timestamp, revocation, compromise discovery and later verification. A single timestamp cannot safely represent all these facts.

**Options.**
1. Use operation wall-clock time as the policy selector. Simple, but cannot establish trusted signing time or causal ordering.
2. Use a trusted timestamp where available and preserve uncertainty/limitations. Stronger evidence, but timestamp authority, availability and semantics must be defined.
3. Use a multi-dimensional temporal record with policy-specific selection rules. Most expressive, but more complex and requires explicit policy governance.

**Recommendation.** Prefer option 3. IC-07 owns temporal types, uncertainty and historical policy-selection semantics; IC-04 owns crypto-policy content and cryptographic facts. Preserve claimed time, observed time, operation time, trusted timestamp, revocation effective time and compromise discovery as distinct fields. No timestamp alone establishes signer authority or truth.

**Trade-offs / constraints.** Define clock source, accuracy, precision, uncertainty interval, trust basis, precedence, conflict handling and retroactive-effect authority. Preserve historical evaluation context; reevaluation creates a new result rather than overwriting prior history.

**Cross-contract dependencies.** IC-04, IC-06, IC-07, IC-08, IC-09, IC-R2-004, IC-R2-005, IC-10.

**Accountable owner required.** IC-07 temporal-policy owner and IC-04 cryptographic-policy owner. NOT APPOINTED.

**Approver required.** Governance authority under IC-10 with trusted-time/security expertise. NOT APPOINTED.

**Evidence required.** Original temporal-policy clauses; approved temporal vocabulary and precedence algorithm; trusted timestamp and revocation source profiles; uncertainty, compromise, retroactivity and historical reevaluation test scenarios.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_SOURCE / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-05 — IC-04 to IC-06 handoff and common outcome envelope

**Problem.** IC34-XA-F06/F10 require IC-04 cryptographic facts to be consumed by IC-06 evidence appraisal without converting cryptographic success into claim support or assurance acceptance. IC-R2-001 common envelope ownership remains incomplete.

**Options.**
1. IC-04 returns a single PASS/FAIL result consumed directly by downstream contracts. Simple but collapses multiple dimensions and invites unsafe inference.
2. IC-04 emits a typed cryptographic verification result with facts, limitations and domain outcome; IC-06 performs appraisal; IC-R2-001 wraps common metadata without owning domain semantics. Clear layering, but requires a stable interface.
3. IC-06 owns the full cryptographic verification procedure. Reduces handoff complexity but risks duplicating crypto expertise and conflating primitive verification with evidence appraisal.

**Recommendation.** Prefer option 2. IC-04 owns cryptographic verification facts and limitations; IC-06 owns evidence appraisal, claim evaluation and assurance argument evaluation; IC-10 owns approval, risk disposition and closure. IC-R2-001 should own only common envelope structure and must not redefine domain outcome meaning.

**Trade-offs / constraints.** Distinguish PASS, FAIL, UNKNOWN, UNSUPPORTED, NOT_APPLICABLE, NOT_EVALUATED and PARTIAL at the correct domain layer. No automatic status conversion; define aggregation and contradiction behavior. Preserve procedure, policy, evaluator, exact subject/revision, timestamps and limitations.

**Cross-contract dependencies.** IC-04, IC-06, IC-10, IC-R2-001, IC-R2-005, IC-R2-008.

**Accountable owner required.** Separate IC-04, IC-06 and IC-R2-001 semantic owners; one integration owner must coordinate the handoff. NOT APPOINTED.

**Approver required.** IC-10-designated governance authority. NOT APPOINTED.

**Evidence required.** Original IC-R2-001/005 clauses; normative handoff schema; field ownership table; outcome registry; negative tests proving crypto PASS cannot imply evidence support, assurance acceptance, authorization or approval.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_SOURCE / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-06 — VerifierExecutionRecord ownership and independence evidence

**Problem.** IC34-XA-F11 notes duplicated verifier provenance requirements between IC-04 and IC-06. Provenance records what ran; independence is a separate assurance judgment.

**Options.**
1. IC-04 owns the complete verifier execution record. Keeps execution details near crypto verification but may not cover non-crypto evidence evaluators.
2. IC-06 owns all verifier/evaluator provenance. Centralizes appraisal but may blur execution facts and appraisal.
3. Define a shared versioned execution-provenance record in a common contract; IC-04 and IC-06 reference it and retain domain-specific assessments.

**Recommendation.** Prefer option 3 as a candidate, subject to checking whether an existing common contract already owns this record. Shared record should describe executable/build/dependency/configuration/environment/trust-store identity, inputs, execution and result provenance. IC-06 evaluates independence/common-mode risk; the record itself must not assert independence.

**Trade-offs / constraints.** Avoid duplicated authoritative fields; provenance authenticity and completeness need a trust model. Distinguish independent organization, implementation, codebase, dependencies, build pipeline, operator, infrastructure and trust roots.

**Cross-contract dependencies.** IC-04, IC-06, IC-R2-001, IC-R2-005, IC-10.

**Accountable owner required.** Candidate common execution-provenance record owner plus IC-06 independence-assessment owner. NOT APPOINTED.

**Approver required.** IC-10-designated assurance/governance authority. NOT APPOINTED.

**Evidence required.** Existing schema/source search; canonical record ownership decision; provenance attestation model; common-mode threat model; examples where different binaries share a common failure; independent review criteria.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-07 — Durable cryptographic operation semantics

**Problem.** IC34-XA-F08 requires durable identity, retries and reconciliation when HSM/KMS/TSA or other external services may perform an action before the caller records the result.

**Options.**
1. Treat each API call as a new operation and retry on timeout. Simple but can duplicate external effects and create ambiguous signatures/timestamps.
2. IC-08 owns durable operation intent, attempts, idempotency and reconciliation; provider adapters declare capabilities and limitations. Strong separation, but requires provider-specific contracts.
3. Claim exactly-once external execution. Attractive but generally unsupported without a concrete provider protocol and proof.

**Recommendation.** Prefer option 2. Never claim exactly-once as a generic property. Persist a stable operation ID and semantic request binding before external effects where feasible; distinguish attempt from operation; preserve UNKNOWN when outcome is uncertain; reconcile with provider evidence before retry or finalization.

**Trade-offs / constraints.** Define idempotency scope, duplicate request handling, timeout-after-side-effect behavior, provider queryability, cancellation, retention, key-version pinning and audit correlation. Local atomicity does not imply atomicity across external systems.

**Cross-contract dependencies.** IC-04, IC-08, IC-R2-003, IC-R2-001, provider-specific HSM/KMS/TSA adapters, IC-10.

**Accountable owner required.** IC-08 durable-operation owner and each external-provider integration owner. NOT APPOINTED.

**Approver required.** IC-10-designated reliability/security authority. NOT APPOINTED.

**Evidence required.** IC-08 normative state machine; provider capability matrix; durable operation/attempt schema; timeout-after-side-effect, duplicate, lost-response, restore and reconciliation fault-injection tests.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-08 — Migration lineage, orchestration and cutover

**Problem.** IC34-XA-F09 requires content/digest migration and cryptographic migration to remain distinct but coordinated. Recanonicalization, rehashing, resigning, key rotation and archival preservation have different semantics.

**Options.**
1. IC-03 and IC-04 each migrate their own artifacts independently. Domain separation is clear but end-to-end consistency and cutover coordination may fail.
2. IC-09 owns orchestration, snapshots, mapping, validation, cutover and recovery; IC-03/IC-04 own transformations and domain evidence. Clear separation with coordinated lineage.
3. One global migration service owns all transformation semantics. Consistent orchestration but risks taking domain-specific correctness authority away from contract owners.

**Recommendation.** Prefer option 2. IC-09 owns migration run/attempt/checkpoint/snapshot/mapping/validation/cutover/recovery lineage. IC-03 owns content/canonicalization/digest transformation semantics; IC-04 owns cryptographic profile/key/signature transformation semantics. Preserve source artifacts and historical verification.

**Trade-offs / constraints.** Define causal ordering, partial failure handling, forward recovery vs rollback, lossy transformation disclosure, unmapped data, target validation and authority for cutover. Rollback must not erase historical events. Equal digest does not prove equal logical identity.

**Cross-contract dependencies.** IC-01, IC-02, IC-03, IC-04, IC-06, IC-08, IC-09, IC-R2-007, IC-10.

**Accountable owner required.** IC-09 migration owner plus IC-03/IC-04 transformation owners. NOT APPOINTED.

**Approver required.** Explicit cutover authority under IC-10; source/target data owners as required by policy. NOT APPOINTED.

**Evidence required.** Original IC-R2-007 clauses; migration state machine; source/target snapshots; versioned mappings and transformations; validation and loss reports; fault/recovery tests; cutover and rollback/forward approvals.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_SOURCE / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-09 — Principal binding, identity and authorization authority

**Problem.** IC34-XA-F07 requires key, certificate, trust anchor, principal, issuer, actor, delegation and authorization to remain distinct. A valid signature proves use of a key under a verification procedure, not by itself the real-world identity or authority of a person/service.

**Options.**
1. IC-04 owns principal identity and authorization. Convenient for crypto flows but collapses identity issuance and governance authority.
2. IC-01 owns logical identity/issuer and principal-binding evidence; IC-04 reports key/certificate/trust/signature facts; IC-10 or a delegated authorization authority determines approval/risk authority. Preserves boundaries but requires explicit interfaces.
3. Trust the certificate subject as the principal and derive authorization from it. Simple but often insufficient and unsafe without an explicit policy and binding evidence.

**Recommendation.** Prefer option 2. IC-01 owns identity and issuer semantics; IC-04 owns cryptographic credential/signature facts and the evidence it can actually establish; authorization and approval are explicit policy decisions owned by the appropriate authority under IC-10. No inference from key ID or certificate subject alone.

**Trade-offs / constraints.** Define identity proofing, binding evidence, validity intervals, delegation, revocation, role changes, service identities, key rollover, issuer trust and separation of duties. Preserve historical identity and authority context for past decisions.

**Cross-contract dependencies.** IC-01, IC-04, IC-06, IC-07, IC-10, IC-R2-002, IC-R2-005, IC-R2-008.

**Accountable owner required.** IC-01 identity/issuer owner and designated authorization-policy owner. NOT APPOINTED.

**Approver required.** Organizational identity/authorization authority designated by IC-10. NOT APPOINTED.

**Evidence required.** Original identity/authority clauses; principal-binding schema; issuer and delegation trust model; lifecycle/revocation tests; substitution tests; authorization decision records and separation-of-duties review.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_AUTHORITY / PENDING_EVIDENCE`.

### WP-A-GD-10 — Historical source recovery and legacy ID mapping

**Problem.** IC34-XA-F12 and R3-F01–F10 expose missing original clauses, acceptance criteria, test definitions, findings, approval records and ambiguous historical ID families. Further drafting from summaries cannot close this gap.

**Options.**
1. Reconstruct missing historical content from conversation summaries and assign canonical IDs. Fast, but fabricates provenance and risks destructive remapping.
2. Block historical mapping until original artifacts are recovered; maintain reconstructed drafts and explicit source gaps. Conservative and auditable, but progress on historical traceability is limited.
3. Create new forward-looking specifications with new IDs while retaining unresolved historical records. Enables new work but does not resolve legacy traceability.

**Recommendation.** Prefer option 2 immediately; option 3 may be considered only as a separately authorized prospective track. Never relabel reconstructed content as original. Preserve all historical labels and record one-to-one, one-to-many, many-to-one and unresolved mappings only after source comparison.

**Trade-offs / constraints.** Source recovery may require conversation export or user-provided files. A digest verifies acquired bytes, not source authenticity. Summaries remain planning evidence only. Any prospective ID namespace must be collision-checked and approved before canonical use.

**Cross-contract dependencies.** All IC-01–IC-10; IC-R2-001–008; source register; traceability matrix; IC-10.

**Accountable owner required.** Source artifact custodian/owner and WP-A records custodian. NOT APPOINTED.

**Approver required.** IC-10-designated governance authority for source-state and mapping decisions. NOT APPOINTED.

**Evidence required.** Original exports/files/messages with provenance and revision context; exact legacy item records; integrity metadata; collision analysis; mapping rationale; approval/review lineage. Until then, F12 remains BLOCKED_SOURCE.

**Current disposition.** `PROPOSED_DRAFT / BLOCKED_SOURCE / BLOCKED_AUTHORITY`.

## 4. Cross-decision dependencies and sequencing

| Decision | Must coordinate with | Sequencing note |
|---|---|---|
| GD-01 | GD-02, GD-03, GD-04 | Registry and profile identifiers must stabilize before byte-level SignedStatement profile is frozen |
| GD-02 | GD-01, GD-06, GD-09 | Reference envelope must not decide domain identity or authorization |
| GD-03 | GD-01, GD-02, GD-04 | Byte grammar depends on exact profile/reference and temporal semantics |
| GD-04 | GD-01, GD-05, GD-07, GD-08 | Policy selection must align with operation, evidence and migration time semantics |
| GD-05 | GD-06, GD-09 | Handoff must preserve provenance and identity limitations |
| GD-06 | GD-05 | Execution provenance must be consumed by appraisal without claiming independence |
| GD-07 | GD-04, GD-08 | Operation time, provider effects and migration recovery must share consistent lineage |
| GD-08 | GD-01, GD-03, GD-07, GD-09 | Migration needs immutable profile refs, signed binding, durable operations and authority |
| GD-09 | GD-02, GD-05 | Principal binding references and handoff semantics must remain typed |
| GD-10 | All | Source reconciliation can change interpretation and must precede canonical mapping or approval of historical claims |

This is a proposed dependency view, not an approved prerequisite graph. No cycle analysis or formal validation has been performed.

## 5. Ownership register

| Area | Candidate semantic owner | Accountable person/team | Approver | Status |
|---|---|---|---|---|
| Crypto profile registry | IC-04 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Temporal policy selection | IC-07 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Typed reference envelope | IC-R2-002 (candidate) | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Domain reference registries | Respective domain contracts | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| SignedStatement grammar | IC-04 + IC-03 digest descriptor | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Crypto-to-evidence handoff | IC-04 / IC-06 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Common outcome envelope | IC-R2-001 (candidate) | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Verifier execution provenance | UNRESOLVED shared owner | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Independence appraisal | IC-06 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Durable crypto operation | IC-08 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Migration orchestration/cutover | IC-09 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Principal/issuer identity | IC-01 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Authorization / approval / risk acceptance | Authority under IC-10 | NOT APPOINTED | NOT APPOINTED | BLOCKED_AUTHORITY |
| Historical source custody | UNRESOLVED | NOT APPOINTED | NOT APPOINTED | BLOCKED_SOURCE / BLOCKED_AUTHORITY |

“Candidate semantic owner” is a recommendation derived from current summaries, not an assignment. IC-10 must establish the actual authority matrix.

## 6. Evidence and promotion gates

A candidate decision must not be promoted to approved/canonical until all applicable gates are met:

1. **Source gate:** original relevant clauses/decisions recovered or explicitly treated as prospective new work; provenance and revision recorded.
2. **Conflict gate:** affected contracts and neighboring decisions reconciled; no unresolved ownership collision hidden.
3. **Authority gate:** accountable owner and approver roles are formally established; authority scope and separation of duties recorded.
4. **Specification gate:** exact normative text, schemas, state semantics, compatibility and versioning approved.
5. **Verification-design gate:** acceptance criteria, test oracle, verification method and expected outcomes approved.
6. **Execution gate:** applicable tests/experiments executed with reproducible artifacts and limitations recorded.
7. **Independent-review gate:** reviewer identity, independence basis, scope and report recorded.
8. **Decision gate:** exact decision revision explicitly approved; approval evidence linked to it.
9. **Implementation gate:** only after explicit implementation authorization, with change and migration plan.
10. **Closure gate:** findings are separately evaluated and closed only by designated authority.

A gate may be marked not applicable only with a recorded rationale and authorized decision. This package has not passed these gates.

## 7. Relationship to the 12 audit findings

| Finding | Decision candidates |
|---|---|
| IC34-XA-F01 | GD-01 |
| IC34-XA-F02 | GD-03 |
| IC34-XA-F03 | GD-03 |
| IC34-XA-F04 | GD-01, GD-02 |
| IC34-XA-F05 | GD-01, GD-04 |
| IC34-XA-F06 | GD-05 |
| IC34-XA-F07 | GD-02, GD-09 |
| IC34-XA-F08 | GD-07 |
| IC34-XA-F09 | GD-08 |
| IC34-XA-F10 | GD-05 |
| IC34-XA-F11 | GD-05, GD-06 |
| IC34-XA-F12 | GD-02, GD-10 |

These are candidate decision links, not finding resolutions. **All 12 findings remain OPEN; 0 closed.** F12 remains `BLOCKED_SOURCE`.

## 8. Open questions requiring source recovery or authority

- Does an authoritative global definition catalog or decision register already exist outside the inspected repository?
- Who owns and may issue crypto profile namespaces and revisions?
- Is IC-R2-002 the intended authoritative reference envelope, and who owns it?
- Does an existing verifier execution/provenance schema exist?
- What are the exact IC-R2-001 common envelope fields and outcome semantics?
- Which organizational authority can approve identity bindings, delegation, crypto policy, cutover and residual risk?
- What original WP-A source exports contain exact clause, invariant, acceptance, test and approval records?
- Which legacy IDs are actually unique and what are their original scopes/revisions?

No answers are inferred in this draft.

## 9. Current status

| Dimension | Status |
|---|---|
| Candidate decision records | 10 drafted |
| Draft-local IDs | WP-A-GD-01–10; provisional only |
| Accountable owners | 0 confirmed |
| Approvers | 0 confirmed |
| Decisions approved | 0 |
| Normative specifications updated | 0 |
| Implementation authorized | No |
| Tests / schema validation / model checking | NOT EXECUTED |
| Independent review | NOT PERFORMED |
| Historical source recovery | BLOCKED |
| IC34-XA-F01–F12 | 12 OPEN; 0 closed |
| WP-A | OPEN — NOT READY FOR CLOSURE |

## 10. Next actions

1. Recover original WP-A decision and contract artifacts, especially CONS-DEC records, IC-R2-001/002/004/005/007/008, and approval/authority records.
2. Compare these ten candidate topics with any existing authoritative decision register before assigning canonical IDs.
3. Confirm the IC-10 authority model and actual accountable owners/approvers.
4. Reconcile each candidate against IC-01, IC-03–IC-10 and IC-R2 contracts.
5. Revise the candidate records based on exact source clauses; preserve disagreements and provenance.
6. Submit exact decision revisions to authorized governance; do not self-approve.
7. Only after decisions and specifications are approved, define schemas, acceptance criteria, test oracles and implementation plans.

**No Learning Chat transition is proposed.** The current WP-A governance and evidence gates remain open.
