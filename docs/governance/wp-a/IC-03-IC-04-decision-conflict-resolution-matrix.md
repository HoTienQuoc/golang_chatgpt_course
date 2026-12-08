# IC-03 / IC-04 — Decision & Conflict Resolution Matrix

> **Artifact state:** RECONSTRUCTED_DECISION_MATRIX_DRAFT v0.1. Assistant-produced document-to-document analysis of 12 temporary findings against the reconstructed typed-interface draft. Not an independent review, governance decision, finding-closure record, historical-source reconciliation, test report, or implementation authorization.

- Workstream: WP-A — Identity, Revision, Content & Digest Contract Closure Review
- Recorded: 2026-12-09
- Branch: main
- Inputs: [Cross-Contract Audit](IC-03-IC-04-cross-contract-audit.md); [Typed Interface Draft](IC-03-IC-04-interface-contracts.md); [IC-03](IC-03-canonical-content-digest.md); [IC-04](IC-04-cryptographic-trust-authority.md); [Source Register](source-register.md); [Traceability Matrix](traceability-matrix.md)
- Review type: assistant-performed document comparison only
- Independent reviewer: NOT APPOINTED / NOT VERIFIED
- Approval: NONE RECORDED
- Implementation authorization: NOT GRANTED / NOT VERIFIED
- WP-A: OPEN

## 1. Purpose and interpretation

This matrix identifies what the interface draft discusses for each temporary finding IC34-XA-F01–F12, what remains unresolved, and what evidence would be needed before closure could be considered.

A design paragraph, proposed field group, candidate acceptance criterion or cross-reference is not proof of conformance. All 12 findings remain OPEN.

### 1.1 Disposition vocabulary

| Disposition | Meaning |
|---|---|
| DRAFT_COVERAGE_PRESENT_NOT_VALIDATED | Plausible resolution discussed; no normative decision, schema, test or independent evidence |
| PARTIAL_DRAFT_COVERAGE | Some aspects addressed; material ownership, semantics, edge cases or evidence remain unresolved |
| NO_DIRECT_DRAFT_COVERAGE | Interface draft does not directly resolve the finding |
| BLOCKED_SOURCE | Exact historical source/legacy mapping unavailable |
| BLOCKED_AUTHORITY | Accountable owner or approving authority not established |
| NOT_EVALUATED | No execution or independent evaluation evidence |

These are analysis dispositions, not finding lifecycle states.

### 1.2 Evidence ladder

1. Discussed in a reconstructed draft.
2. Candidate decision formulated.
3. Decision approved by authorized governance.
4. Normative contract/profile/schema revised and versioned.
5. Acceptance criteria and test oracles approved.
6. Tests executed with reproducible evidence.
7. Independent evaluation completed.
8. Finding closure approved by designated authority.

Current work is primarily at steps 1–2. Steps 3–8 are not claimed.

## 2. Finding-to-interface reconciliation

| Finding | Concern | Interface-draft coverage | Candidate criterion links | Disposition | Finding state |
|---|---|---|---|---|---|
| IC34-XA-F01 | Duplicate hash-algorithm ownership | Sections 5.2–5.3 separate IC-03 semantic coverage/framing from IC-04 crypto profile ownership; IC-03 references exact CryptoProfileRevisionRef | IF-AC-04, 09, 15 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F02 | Digest framing vs signature-input framing | Sections 5.3 and 6.3 define distinct typed profile refs and separate byte pipelines | IF-AC-05, 07 | DRAFT_COVERAGE_PRESENT_NOT_VALIDATED | OPEN |
| IC34-XA-F03 | Signature not bound to complete digest descriptor | Sections 5.4 and 6.2 require exact subject and immutable digest descriptor semantics | IF-AC-06 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F04 | Profile taxonomy and registry collisions | Section 3 defines typed profile refs; Section 10 requires immutable revisions and no implicit latest | IF-AC-01, 02 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F05 | Historical algorithm policy/time ownership | Sections 5.2, 6.2 and 8.1 bind policy revision and IC-07 temporal context | IF-AC-10 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F06 | Cryptographic verification vs evidence appraisal | Sections 2.1 and 7.3–7.4 separate IC-04 facts from IC-06 appraisal and IC-10 governance | IF-AC-08 | DRAFT_COVERAGE_PRESENT_NOT_VALIDATED | OPEN |
| IC34-XA-F07 | Key/cert/principal/issuer/object identity conflation | Sections 3.2 and 6.2 use distinct typed reference categories and separate principal-binding evidence | IF-AC-01 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F08 | Operation durability/retry/unknown outcome | Sections 4.2, 5.2, 6.2 and 8.2 reference IC-08 operation/attempt and reconciliation | IF-AC-11, 14 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F09 | Content vs cryptographic migration lineage | Section 8.3 separates IC-03 content/digest lineage, IC-04 crypto lineage and IC-09 orchestration | IF-AC-12 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F10 | Domain outcome vs common envelope duplication | Sections 7.3 and 9 distinguish layered outcomes; common-envelope integration is not normative | IF-AC-14 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F11 | Verifier provenance duplicated across IC-04/IC-06 | Sections 7.2–7.4 require verifier provenance and separate it from independence; shared record owner/schema unresolved | IF-AC-13 | PARTIAL_DRAFT_COVERAGE | OPEN |
| IC34-XA-F12 | Historical acceptance/test ID traceability missing | Section 15 preserves source gaps and draft-local IDs but does not reconstruct/map historical clauses, criteria or tests | No direct IF-AC mapping | NO_DIRECT_DRAFT_COVERAGE / BLOCKED_SOURCE | OPEN |

Criterion links above are draft-local references only. They are not approved, historically mapped or satisfied.

## 3. Per-finding resolution analysis

### IC34-XA-F01 — Hash algorithm ownership

**Draft coverage:** IC-03 owns digest purpose, semantic coverage, canonical bytes and digest framing. IC-04 owns the exact hash primitive/profile and parameters. IC-03 references an exact immutable IC-04 crypto profile.

**Unresolved:** authoritative registry namespace/issuer/governance; exact boundary between crypto profile and algorithm policy; operation-type constraints; historical profile and archival rules.

**Evidence needed:** approved single registry owner; normative profile schema; resolver tests for unknown, retired, conflicting and wrong-operation profiles; historical profile and policy-time tests.

**Blocker:** governance authority and schema/test evidence absent.

### IC34-XA-F02 — Digest framing vs signature-input framing

**Draft coverage:** distinct IC-03 DigestInputFramingProfileRevisionRef and IC-04 SignatureInputProfileRevisionRef are named and separately owned.

**Unresolved:** exact byte grammars, field ordering, length framing, domain tags, absent/optional representation, duplicate/unknown-critical field behavior, digest descriptor encoding and cross-language equivalence.

**Evidence needed:** approved byte-level specifications, golden vectors, independent implementations/interoperability evidence and parser-differential tests.

**Blocker:** conceptual separation exists; byte-level unambiguity is not demonstrated.

### IC34-XA-F03 — Signature-to-digest binding

**Draft coverage:** SignedStatement must bind exact subject revision and complete immutable digest descriptor semantics: purpose/coverage, canonicalization mode/profile, digest framing, crypto profile, input length, digest output and context.

**Unresolved:** embedded descriptor vs immutable reference; inclusion/integrity proof for reference mode; exact statement schema and signed bytes; archival resolution.

**Evidence needed:** approved signed-statement grammar, field-mutation tests, replay/context tests, archival resolution tests and independent verifier agreement.

**Blocker:** binding rule proposed but not encoded or tested.

### IC34-XA-F04 — Profile taxonomy and registry separation

**Draft coverage:** typed refs distinguish canonicalization, coverage, digest framing, crypto, signature input and algorithm policy; exact immutable revisions and no implicit latest are required.

**Unresolved:** registry owners/namespaces/collision rules; shared reference-envelope ownership vs IC-R2-002; resolution authorization/API; schema-profile compatibility.

**Evidence needed:** approved registry ownership matrix, reference envelope contract, collision/stale-reference tests and compatibility policy.

**Blocker:** type names exist; registry governance and interoperable resolution are missing.

### IC34-XA-F05 — Temporal policy ownership

**Draft coverage:** IC-07 owns time semantics and historical policy selection; IC-04 owns cryptographic policy content. Exact policy revision and temporal context are required.

**Unresolved:** exact time types and source trust; precedence among claimed signing time, trusted timestamp, operation time, revocation effective time and compromise discovery; uncertain intervals; historical policy selection and reevaluation semantics.

**Evidence needed:** approved temporal vocabulary and policy-selection algorithm; timestamp/revocation profiles; uncertainty and historical-policy tests.

**Blocker:** ownership direction drafted, temporal semantics not normative.

### IC34-XA-F06 — Cryptographic verification vs evidence appraisal

**Draft coverage:** IC-04 emits cryptographic facts and limitations; IC-06 appraises evidence, claims and assurance; IC-10 owns approval and risk acceptance. Implicit outcome conversion is prohibited.

**Unresolved:** IC-06 handoff schema/procedure; exact trust and identity checks IC-04 must perform vs report; partial/unknown aggregation; executable negative enforcement.

**Evidence needed:** approved IC-04/IC-06 handoff, outcome registry, negative integration tests and independent assurance review.

**Blocker:** prose boundary exists; no executable enforcement evidence.

### IC34-XA-F07 — Identity and credential type separation

**Draft coverage:** key, certificate, trust anchor, principal, issuer, actor, authority and delegation are distinct typed references. Key/certificate identifiers alone do not prove principal identity.

**Unresolved:** IC-01 schema/identity provider; principal-binding evidence and lifetime; authentication/delegation/authorization authority; certificate path vs organizational identity proof.

**Evidence needed:** approved identity taxonomy and binding schema; trust-anchor governance; authority decisions and substitution tests.

**Blocker:** typed labels drafted; authoritative identity semantics and evidence missing.

### IC34-XA-F08 — Durable operation and recovery

**Draft coverage:** IC-08 owns operation IDs, attempts, idempotency, unknown outcomes and reconciliation. Result objects reference operation/attempt; uncertain external side effects remain UNKNOWN.

**Unresolved:** operation request binding/idempotency state machine; provider-specific HSM/KMS/TSA behavior; external result missing locally; signature evidence atomicity and duplicate suppression.

**Evidence needed:** approved IC-08 contract, provider capability matrix, timeout-after-side-effect fault injection, duplicate/replay tests and reconciliation report.

**Blocker:** IC-08 references do not constitute a durable operation protocol.

### IC34-XA-F09 — Migration lineage

**Draft coverage:** IC-03 preserves content/digest lineage; IC-04 preserves crypto/profile/key/signature/verifier lineage; IC-09 owns migration runs, snapshots, mappings, validation and cutover.

**Unresolved:** lineage schema; causal order of recanonicalize/rehash/resign/key rotation; partial failure recovery; historical archive verification; cutover and rollback authority.

**Evidence needed:** approved IC-09 migration contract, source/target snapshots, transformation records, rollback/forward tests and independent target validation.

**Blocker:** ownership split proposed; migration protocol/evidence absent.

### IC34-XA-F10 — Outcome envelope integration

**Draft coverage:** verification dimensions and PASS/FAIL/UNKNOWN/UNSUPPORTED/NOT_APPLICABLE/NOT_EVALUATED/PARTIAL are conceptually separated.

**Unresolved:** IC-R2-001 common envelope fields; ownership of operation refs, timestamps, diagnostics, lineage and limitations; overlap between common execution status and domain codes; mixed-result aggregation.

**Evidence needed:** recovered/approved IC-R2-001 contract, field ownership table, outcome registry and compatibility/negative conversion tests.

**Blocker:** vocabulary discussed; envelope ownership not integrated.

### IC34-XA-F11 — Verifier provenance and independence

**Draft coverage:** verifier identity/build/dependency/environment/trust-store provenance is required; provenance does not imply independence; IC-06 evaluates independence.

**Unresolved:** audit-proposed shared VerifierExecutionRecord owner/schema; whether provenance is IC-04-owned, shared IC-R2 object or IC-06 extension; provenance authenticity; common-mode failure thresholds.

**Evidence needed:** explicit record owner and schema, provenance authenticity policy, common-mode threat model and independent evaluation scenarios.

**Blocker:** conceptual boundary exists; duplicate record/schema ownership remains unresolved.

### IC34-XA-F12 — Historical traceability and ID mapping

**Draft coverage:** new IF-AC-01–15 IDs are draft-local and historical mapping remains blocked. This preserves the gap; it does not resolve it.

**Unresolved:** original WP-A source artifacts and item-level records; historical acceptance/test ID mapping; approval authority and finding closure records; complete source-to-approval chain.

**Evidence needed:** source bundle with provenance, exact legacy records, collision analysis, explicit mapping decisions, test/evidence execution, independent evaluation and approval lineage.

**Blocker:** source and authority records unavailable. This cannot be resolved by drafting more prose from summaries.

## 4. Cross-finding conflicts and governance decisions required

| Decision topic | Findings | Candidate direction | Unresolved issue |
|---|---|---|---|
| Crypto profile registry owner/namespace | F01, F04, F05 | IC-04 owns crypto profile definitions; IC-07 owns temporal selection | Registry authority, namespace issuer and policy approver unknown |
| Reference envelope and resolution | F04, F07, F12 | Typed exact refs; common envelope may belong to IC-R2-002 | Shared-contract owner and identity authority unresolved |
| Signed statement representation | F02, F03 | Versioned, domain-separated full descriptor binding | Embedded vs pinned reference and byte grammar unresolved |
| Temporal policy semantics | F05, F08, F09 | IC-07 owns time; IC-08 operations; IC-09 migration lineage | Time authority, policy precedence and historical source absent |
| Verification/appraisal handoff | F06, F10, F11 | IC-04 reports facts; IC-06 appraises | IC-R2-001 integration and verifier record owner unresolved |
| Identity binding/authorization | F07 | Separate key/cert/principal/actor/authority refs | IC-01 identity issuer and authorization authority unknown |
| Durable crypto operation | F08 | IC-08 owns durable intent, attempts and reconciliation | Provider capabilities and exactly-once guarantees unestablished |
| Migration orchestration | F09 | IC-09 owns snapshots, mappings, validation and cutover | Migration authority and rollback/forward policy absent |
| Historical source and IDs | F12 | Preserve historical IDs; no inferred mappings | Original source and approval records unavailable |

All directions are candidate recommendations, not approved governance decisions.

## 5. Coverage gaps in the interface draft

1. No normative byte grammars for digest or signature input.
2. No machine-readable schemas or compatibility checker.
3. No approved common reference envelope, registry authority or resolver contract.
4. No integration with IC-R2-001 common outcome envelope.
5. No canonical VerifierExecutionRecord owner/schema.
6. No provider-specific HSM/KMS/TSA durable-operation protocol.
7. No executable IC-07 temporal policy model.
8. No IC-09 migration state machine or failure recovery contract.
9. No historical clause/criterion/test traceability.
10. No approval or independent assurance evidence.

## 6. Proposed verification package by finding

| Finding | Minimum package before closure consideration |
|---|---|
| F01 | Registry ownership approval; crypto-profile schema; unknown/retired/wrong-purpose tests; historical resolution tests |
| F02 | Two normative byte grammars; deterministic vectors; cross-implementation and parser differential tests |
| F03 | Signed-statement specification; subject/descriptor/profile/context mutation and replay tests; independent verifier agreement |
| F04 | Reference type/namespace contract; wrong-type, stale-ref, collision, unauthorized-use and latest-pointer rejection tests |
| F05 | IC-07 temporal semantics; historical policy tests; uncertain clock/compromise/revocation scenarios |
| F06 | IC-04→IC-06 handoff schema; negative integration tests; independent appraisal |
| F07 | IC-01 identity schema; key/cert/principal/issuer substitution tests; delegation/authorization review |
| F08 | IC-08 operation contract; provider capability records; timeout/duplicate/reconciliation fault injection |
| F09 | IC-09 migration state machine; snapshots; transformation-loss and rollback/forward tests |
| F10 | IC-R2-001 common envelope; domain outcome registry; mixed-result aggregation and compatibility tests |
| F11 | Verifier execution record; build/dependency provenance; common-mode independence assessment |
| F12 | Exact historical source bundle; item-level mappings; provenance; complete traceability and approval chain |

These are proposed evidence requirements. None is asserted to exist or have been executed.

## 7. Finding lifecycle and closure control

Candidate lifecycle illustration:

OPEN → RESOLUTION_PROPOSED → DECISION_APPROVED → IMPLEMENTED → VERIFIED → INDEPENDENTLY_REVIEWED → CLOSURE_APPROVED → CLOSED

This is not a replacement for the authoritative WP-A finding-state model. It requires reconciliation against historical WP-A material and IC-05/IC-10.

Rules:
- A draft update cannot move a finding to IMPLEMENTED, VERIFIED or CLOSED.
- A candidate criterion link is not a verified historical mapping.
- Test design is not test execution.
- A passing test does not itself grant governance closure.
- Closure must bind exact finding/resolution/test/evidence revisions, independent review and closure authority.
- Reopened findings and reevaluations preserve prior history.

## 8. Current disposition

| Area | Status |
|---|---|
| 12 findings reconciled against typed-interface draft | ANALYSIS COMPLETED at document level |
| Findings with at least partial conceptual draft coverage | 11; not resolved or technically mitigated |
| Findings closed | 0 |
| Candidate ownership/decision conflicts | IDENTIFIED; NOT APPROVED |
| Historical source reconciliation | BLOCKED_SOURCE |
| Accountable/approving authority | BLOCKED_AUTHORITY |
| Machine-readable schemas / byte grammars | NOT CREATED |
| Tests / golden vectors / fuzzing / fault injection | NOT EXECUTED |
| Independent review | NOT PERFORMED |
| Implementation authorization | NOT GRANTED / NOT VERIFIED |
| WP-A | OPEN — NOT READY FOR CLOSURE |

The count of 11 indicates discussion coverage only, not mitigation.

## 9. Next gates

1. Recover original WP-A source records and compare exact clauses/IDs before historical mapping.
2. Obtain explicit decisions for registry ownership, typed reference envelope, signed-statement grammar, temporal policy, common outcome envelope, verifier record ownership and durable operation semantics.
3. Revise interface drafts only against approved decisions, retaining immutable revisions and change history.
4. Define machine-readable schemas and byte-level profiles after approval.
5. Create golden vectors, negative/property/fuzz tests, provider fault-injection scenarios and migration tests.
6. Execute tests and preserve reproducible evidence.
7. Obtain independent review and explicit closure decisions for each finding.

**This matrix does not close any finding, approve any candidate decision, establish historical traceability, authorize implementation, or close WP-A.**
