# WP-A-R2 — IC-03 / IC-04 Cross-Contract Consistency Audit

> **Artifact state:** RECONSTRUCTED_AUDIT_DRAFT v0.1. This audit compares the current reconstructed IC-03 and IC-04 drafts against the WP-A contract summaries available in the project context. It is not an independent review, historical-source reconciliation, approval, or test report. WP-A remains **OPEN**.

- Recorded: 2026-12-07
- Branch inspected: `main`
- Baseline commit inspected: `838f48444eba04fb1e831553484956680cf33dfb`
- Inputs inspected:
  - [IC-03 — Canonical Content & Digest Contract](IC-03-canonical-content-digest.md)
  - [IC-04 — Cryptographic Trust & Authority Contract](IC-04-cryptographic-trust-authority.md)
  - [Contract-Level Traceability Matrix](traceability-matrix.md)
  - [Source Artifact Register](source-register.md)
  - WP-A conversation summaries for IC-01–IC-10 and IC-R2-001–008
- Source state: current IC-03/IC-04 files are `RECONSTRUCTED_DRAFT`; earlier contracts are only partially represented in available summaries.
- Review status: assistant-performed design consistency inspection only; no independent reviewer appointed.

## 1. Executive result

**Disposition: DESIGN_RECONCILIATION_REQUIRED.**

The IC-03 and IC-04 drafts are directionally compatible, but they contain ownership overlaps and missing interface definitions that should be resolved before either draft is promoted to a review candidate.

The most important boundary is:

- **IC-03** owns the semantic content model, canonicalization, exact byte representation, digest purpose, coverage, and digest-input framing.
- **IC-04** owns cryptographic primitive profiles, algorithm identifiers/parameters, key and trust requirements, signature operations, and cryptographic policy evaluation.
- **IC-06** owns evidence appraisal, claim evaluation, and assurance arguments.
- **IC-07** owns temporal field semantics and policy-time interpretation.
- **IC-01** owns logical identity and issuer semantics.
- **IC-08** owns durable operation/retry/reconciliation semantics.
- **IC-09** owns migration execution, mapping, validation, and cutover lineage.
- **IC-10** owns governance approval, risk acceptance, and closure authority.

These are candidate ownership boundaries, not approved assignments.

## 2. Contract boundary matrix

| Concern | Proposed semantic owner | IC-03 responsibility | IC-04 responsibility | Required interface |
|---|---|---|---|---|
| Logical object identity / issuer | IC-01 | Consume exact typed reference | Consume key/principal/issuer references without redefining object identity | Typed exact references |
| Content schema / semantic validation | Content-domain contract; governance unresolved | Bind schema/model revision and validation rules used for canonicalization | Consume resulting exact content/digest statement | Schema and validation provenance |
| Canonicalization | IC-03 | Own canonicalization profile and exact bytes | Must not redefine content canonicalization | Canonicalization profile ref + byte result |
| Digest purpose / coverage | IC-03 | Own semantic purpose and included/excluded content | Verify only the declared digest operation/profile | Digest-purpose and coverage profile |
| Hash algorithm / parameters | IC-04 cryptographic profile registry (candidate) | Reference exact algorithm profile; no duplicate authoritative algorithm registry | Own allowed algorithm/parameters and policy | Exact cryptographic profile ref |
| Digest framing / domain separation | IC-03 for digest input | Own unambiguous content-digest framing | Validate cryptographic profile compatibility | Digest framing profile + exact input bytes |
| Signature input framing / context | IC-04 | Supply immutable digest/content statement | Own signed-message construction and signature context | Signed-statement profile |
| Key / certificate / trust | IC-04 | No ownership | Own cryptographic trust evaluation | Exact key/cert/trust refs and results |
| Principal / issuer identity | IC-01 / identity provider; exact owner requires confirmation | No ownership | Consume verified identity evidence; do not equate key ID with principal | Identity binding evidence |
| Authorization / delegation | IC-04 candidate, relying-party decision boundary; authority owner unresolved | No ownership | Evaluate or supply facts to designated authorization authority | Principal-action-resource-scope-policy tuple |
| Evidence appraisal / claim / assurance | IC-06 | Supply digest provenance | Supply cryptographic verification facts | Evidence appraisal input/result contract |
| Temporal semantics | IC-07 | Bind profile revision and relevant times | Supply operation/key/cert/timestamp facts | Temporal context and policy refs |
| Durable operation / retry | IC-08 | No ownership | No ownership | Operation ID, attempt, durable result |
| Migration / transformation | IC-09 | Preserve old canonical bytes and digest lineage | Preserve old profiles, signatures, keys/trust evidence | Snapshot/mapping/transform lineage |
| Governance approval / risk | IC-10 | No ownership | No ownership | Exact subject/revision/scope and authority refs |

## 3. Cross-contract findings

Severity is provisional prioritization for this workstream, not an accepted enterprise risk rating. Finding IDs below are temporary audit IDs and must not be treated as canonical QA IDs.

### IC34-XA-F01 — Hash algorithm ownership overlaps between IC-03 and IC-04

- Severity: **HIGH — proposed**
- Observation: IC-03 currently requires the digest descriptor to contain a digest algorithm identifier and parameters. IC-04 also defines a Cryptographic Profile Registry that includes hash/digest operations, fully specified identifiers, parameters, and algorithm policy.
- Risk: two authoritative sources may disagree about algorithm parameters, allowed status, deprecation, or historical verification.
- Proposed resolution:
  - IC-03 owns digest meaning: purpose, subject, coverage, canonical bytes, framing, and expected digest semantics.
  - IC-04 owns the cryptographic hash primitive profile, fully specified algorithm identifier, parameters, and algorithm policy.
  - IC-03 references an exact immutable `crypto_profile_ref` from IC-04 rather than defining a second authoritative algorithm registry.
  - A digest record carries both a digest-purpose/coverage profile reference and the exact cryptographic profile reference.
- Acceptance evidence: one normative owner per algorithm definition; unknown profile rejection; historical profile resolution tests.
- Status: OPEN — recommendation only.

### IC34-XA-F02 — Digest framing and signature-input framing are not explicitly separated

- Severity: **HIGH — proposed**
- Observation: IC-03 owns digest framing/domain separation; IC-04 also requires unambiguous signature input encoding and domain separation.
- Risk: implementers may reuse one generic “domain separator” field for different protocol layers or sign bytes different from those that the digest descriptor claims.
- Proposed resolution:
  - Name and version the two concepts separately: `digest_input_framing_profile_ref` (IC-03) and `signature_input_profile_ref` (IC-04).
  - IC-03 defines the exact bytes hashed for a digest purpose.
  - IC-04 defines the exact signed statement bytes, including the binding to the digest descriptor and signature context.
  - No implicit nested concatenation; each profile defines a complete byte grammar.
- Acceptance evidence: byte-level vectors proving the digest input and signature input are distinct, unambiguous, and reproducible.
- Status: OPEN — recommendation only.

### IC34-XA-F03 — Signature-to-digest binding is underspecified

- Severity: **CRITICAL — proposed**
- Observation: IC-04 says signed evidence binds a payload or digest descriptor and exact subject revision, but does not define whether the signature covers the complete immutable digest descriptor or only the digest output.
- Risk: a valid signature over digest bytes alone may be detached from its purpose, coverage, canonicalization profile, subject identity, or algorithm context.
- Proposed resolution:
  - Define a versioned `SignedStatement` that binds at minimum the exact subject reference, digest-purpose/coverage profile revision, canonicalization profile revision (if used), exact digest descriptor revision or fully embedded immutable descriptor, digest algorithm profile reference, digest output, and signature context.
  - Signature input encoding and domain separation remain IC-04-owned.
  - A reference to a mutable descriptor/head is prohibited.
- Acceptance evidence: descriptor substitution, subject substitution, purpose substitution, profile substitution, and cross-context replay tests.
- Status: OPEN — recommendation only.

### IC34-XA-F04 — Canonicalization profile and cryptographic profile taxonomies need explicit separation

- Severity: **MEDIUM — proposed**
- Observation: both contracts use “profile” as a central term, but the profiles describe different layers.
- Risk: generic profile IDs or registries may collide or be resolved under the wrong policy.
- Proposed resolution:
  - Use distinct typed identifiers: `canonicalization_profile_ref`, `digest_coverage_profile_ref`, `digest_framing_profile_ref`, `cryptographic_profile_ref`, `signature_input_profile_ref`, and `algorithm_policy_revision_ref`.
  - Define a registry namespace and owner for each.
  - A profile name alone is never a sufficient reference; exact immutable revision required.
- Acceptance evidence: schema validation rejects wrong profile types, ambiguous refs, and mutable latest pointers.
- Status: OPEN — recommendation only.

### IC34-XA-F05 — Historical algorithm policy and time semantics are split across IC-04 and IC-07

- Severity: **HIGH — proposed**
- Observation: IC-04 describes signing-time, current, historical verification, and incident/remediation policy. IC-07 owns temporal semantics, valid-time/record-time, and policy revision selection.
- Risk: IC-04 may independently invent time fields or policy precedence; historical verification could silently select current policy.
- Proposed resolution:
  - IC-04 owns cryptographic policy content and cryptographic operation applicability.
  - IC-07 owns timestamp semantics, temporal query semantics, effective/recorded time, and historical policy-selection rules.
  - Every cryptographic evaluation binds exact policy revision plus the temporal evaluation context supplied under IC-07.
  - Re-evaluation appends a new result; it never overwrites the historical result.
- Acceptance evidence: signing-time/current/historical/new-operation/incident-policy scenarios with explicit time sources and expected outcomes.
- Status: OPEN — recommendation only.

### IC34-XA-F06 — Cryptographic verification and evidence appraisal need a strict result boundary

- Severity: **CRITICAL — proposed**
- Observation: IC-04 produces cryptographic verification facts; IC-06 owns Evidence Evaluation, Claim Evaluation, and Assurance Case Evaluation. Both drafts discuss evidence and verifier trust.
- Risk: “signature verified” could be treated as “evidence verified” or “claim supported.”
- Proposed resolution:
  - IC-04 emits a cryptographic verification result only, including exact subject/evidence/profile/key/trust/policy/verifier refs and limitations.
  - IC-06 decides whether evidence is sufficient/relevant/reliable for a claim and evaluates claim/assurance support.
  - IC-10 remains the owner of governance approval and risk acceptance.
  - No cross-domain outcome conversion.
- Acceptance evidence: negative tests showing cryptographic PASS does not imply Evidence VERIFIED, Claim SUPPORTED, Assurance SUPPORTED, Approval APPROVED, or Risk ACCEPTED.
- Status: OPEN — recommendation only.

### IC34-XA-F07 — Key, certificate, issuer, principal, and object identity references need typed separation

- Severity: **HIGH — proposed**
- Observation: IC-04 lists `key_id`, `certificate_id`, `principal_id`, `actor_id`, `authority_id`, and `trust_anchor_id`; IC-01 separately owns object identity and issuer semantics.
- Risk: issuer identity, certificate subject, key owner, principal, actor, and logical object issuer may be conflated.
- Proposed resolution:
  - Use typed exact references for every identity class.
  - IC-01 owns logical object identity and its issuer; IC-04 consumes these references but does not redefine their trust registry.
  - Certificate-to-principal and key-to-principal bindings require separately verifiable evidence and policy.
  - Identity authentication, delegation, authorization, and approval remain separate decisions.
- Acceptance evidence: substitution tests across key/certificate/principal/actor/authority/object issuer; revoked or untrusted issuer cases.
- Status: OPEN — recommendation only.

### IC34-XA-F08 — Operation durability and cryptographic operation outcomes need IC-08 binding

- Severity: **HIGH — proposed**
- Observation: IC-04 describes cryptographic operations and verification results but does not define durable operation identity, retry, unknown outcome, or idempotency. IC-08 owns these semantics.
- Risk: retries may create duplicate signatures, timestamps, key operations, or evidence records; timeout may be misreported as failure or success.
- Proposed resolution:
  - IC-04 defines operation semantics and cryptographic output requirements.
  - IC-08 supplies `operation_id`, attempt identity, idempotency scope, durable result, and reconciliation semantics.
  - Cryptographic result records reference the operation and attempt; UNKNOWN remains unresolved until reconciled.
  - No “exactly once” claim across external HSM/KMS/TSA services without a specific supported protocol.
- Acceptance evidence: timeout-after-side-effect, duplicate request, changed-request/same-operation-ID, HSM/TSA response-loss, and recovery tests.
- Status: OPEN — recommendation only.

### IC34-XA-F09 — Cryptographic migration and content migration need coordinated but separate lineage

- Severity: **HIGH — proposed**
- Observation: IC-03 preserves canonical bytes/digest history; IC-04 preserves signatures/profiles/key/trust evidence; IC-09 owns migration snapshots, mapping, transformation, validation, and cutover.
- Risk: content migration may rewrite digest/signature history or crypto migration may be confused with object/data migration.
- Proposed resolution:
  - IC-03 owns old/new canonicalization and digest lineage.
  - IC-04 owns old/new cryptographic profile, key, signature, and verifier lineage.
  - IC-09 owns migration run, source/target snapshots, mapping/transformation, validation, cutover, and reconciliation.
  - Each migration references exact IC-03/IC-04 artifacts and never overwrites historical evidence.
- Acceptance evidence: migration round-trip, transformation-loss, source/target snapshot, old-signature preservation, and independent revalidation tests.
- Status: OPEN — recommendation only.

### IC34-XA-F10 — Outcome vocabulary and result aggregation may duplicate IC-R2-001

- Severity: **MEDIUM — proposed**
- Observation: IC-04 defines layered verification result dimensions; IC-R2-001 owns the common outcome envelope while domain contracts own outcome codes.
- Risk: a new IC-04 result schema may duplicate generic outcome fields or introduce inconsistent codes.
- Proposed resolution:
  - IC-04 owns cryptographic-verification domain codes and semantics.
  - IC-R2-001 owns only common envelope/provenance/lineage fields.
  - IC-06 owns evidence/claim/assurance domain codes; IC-10 owns governance/risk decisions.
  - Do not create implicit conversion or aggregate unrelated outcomes into one PASS boolean.
- Acceptance evidence: schema ownership map and cross-domain negative tests.
- Status: OPEN — recommendation only.

### IC34-XA-F11 — Verifier provenance is repeated across IC-04 and IC-06

- Severity: **MEDIUM — proposed**
- Observation: IC-04 binds verifier build/dependencies/environment; IC-06 requires verifier independence and evidence-appraisal provenance.
- Risk: duplicate verifier registries or inconsistent independence assessments.
- Proposed resolution:
  - Define one shared, typed `VerifierExecutionRecord` (owner and schema unresolved; candidate owner IC-06 for appraisal context, with IC-04-specific cryptographic execution fields).
  - IC-04 records facts about the cryptographic verifier execution.
  - IC-06 evaluates whether that execution is sufficiently independent/reliable for evidence appraisal.
  - Do not equate provenance presence with independence.
- Acceptance evidence: same-binary rerun, shared dependency, shared trust anchor, policy rollback, and separate-build scenarios.
- Status: OPEN — recommendation only.

### IC34-XA-F12 — Acceptance criteria and historical ID traceability remain incomplete

- Severity: **CRITICAL — proposed**
- Observation: the two reconstructed drafts introduce new candidate criterion IDs, but historical clause/criterion/test source records are not available.
- Risk: new draft criteria may be mistaken for recovered historical requirements or silently replace ambiguous legacy IDs.
- Proposed resolution:
  - Keep new criterion IDs local to reconstructed draft versions.
  - Mark all historical mappings `SOURCE_NOT_AVAILABLE`, `AMBIGUOUS`, or `NOT_EVALUATED` as applicable.
  - Once original artifacts are supplied, compare clause by clause and create explicit one-to-one, one-to-many, many-to-one, or rejected mappings with provenance.
- Acceptance evidence: source-backed clause-to-criterion-to-test-to-evidence traceability and explicit approval lineage.
- Status: OPEN — recommendation only.

## 4. Candidate interface objects (not schemas)

These names describe boundaries for future schema design. They are not approved data structures.

### 4.1 CanonicalContentResult (IC-03)

Candidate fields:
- exact subject type and `ObjectRevisionRef`;
- content schema/model revision;
- canonicalization profile exact ref;
- canonical bytes or immutable content-addressed location;
- canonical byte length;
- validation procedure/version and result;
- source-content provenance;
- canonicalization implementation/version;
- limitations and unsupported-value report.

### 4.2 DigestResult (IC-03 semantic contract + IC-04 crypto profile)

Candidate fields:
- exact subject revision;
- digest purpose and coverage profile exact ref;
- canonicalization profile exact ref or explicit raw-byte mode;
- digest framing profile exact ref;
- exact cryptographic profile exact ref (IC-04);
- digest input byte length;
- digest output bytes and encoding;
- operation/evaluation provenance;
- limitations and verification status.

### 4.3 SignedStatement / SignatureEvidence (IC-04)

Candidate fields:
- exact subject revision;
- exact immutable DigestResult/descriptor reference or complete immutable descriptor;
- signature-input profile exact ref;
- cryptographic signature profile exact ref;
- key and certificate refs;
- signer/principal identity binding evidence;
- signing policy revision and temporal context;
- timestamp/revocation evidence refs where applicable;
- signature bytes and encoding;
- cryptographic verification result and verifier execution provenance.

### 4.4 Evidence appraisal input (IC-06)

Candidate inputs:
- exact evidence and subject refs;
- IC-04 cryptographic verification result;
- source/acquisition provenance;
- reference values/endorsements where relevant;
- appraisal procedure and policy revision;
- freshness, completeness, trust, and limitations;
- claim/assurance context.

IC-06 decides evidentiary relevance/sufficiency; IC-04 does not.

## 5. Candidate cross-contract invariants

- XA-I01: Every cryptographic operation resolves one exact immutable cryptographic profile revision.
- XA-I02: Every digest result binds an exact subject revision and explicit purpose/coverage.
- XA-I03: Digest semantic profile and cryptographic algorithm profile are distinct typed references.
- XA-I04: Digest framing and signature-input framing are separately specified and versioned.
- XA-I05: A signature binds the complete immutable signed statement, not an ambiguous bare digest.
- XA-I06: No identity-only or mutable-head reference is accepted where exact historical content is required.
- XA-I07: Cryptographic verification does not imply signer authority, evidence sufficiency, claim support, approval, or risk acceptance.
- XA-I08: Temporal policy selection uses IC-07 semantics and exact policy revisions.
- XA-I09: Operation retries and UNKNOWN outcomes follow IC-08.
- XA-I10: Migration preserves IC-03 and IC-04 historical lineage under IC-09.
- XA-I11: Verifier provenance is recorded separately from verifier independence assessment.
- XA-I12: Unknown profile, algorithm, reference type, or outcome never silently becomes success.
- XA-I13: Corrections and reevaluations append new records; historical results are not overwritten.
- XA-I14: Every cross-contract result retains exact source refs, procedure, policy, evaluator, and relevant time context.

These invariants are candidate review material; they have not been formalized or executed.

## 6. Candidate verification matrix

| Test family | Required negative/positive scenarios | Expected evidence |
|---|---|---|
| Digest profile ownership | Unknown hash profile; conflicting algorithm params; deprecated profile under new-operation policy | Registry resolution and policy result |
| Digest framing | Variable-length ambiguity; wrong domain tag; altered subject context | Exact input bytes and golden vectors |
| Signature binding | Replace digest descriptor, subject, purpose, profile, or context while retaining signature | Signature verification failure |
| Reference integrity | Mutable head instead of exact revision; wrong typed ref; retired object identity | Resolver output and rejection reason |
| Identity/trust | Key/cert/principal mismatch; untrusted issuer; revoked certificate; delegation expired | Separate trust, identity, authority outcomes |
| Temporal policy | Current policy differs from signing-time/historical policy; uncertain compromise time | Historical evaluation record |
| Evidence boundary | Valid signature on false/irrelevant/incomplete evidence | IC-04 crypto result plus distinct IC-06 appraisal |
| Recovery | HSM/TSA timeout after side effect; same operation retry; same ID/different request | IC-08 operation ledger and reconciliation evidence |
| Migration | New digest/signature generated while old history is preserved | IC-09 snapshots, mapping, lineage, validation |
| Verifier independence | Same binary rerun; shared library; shared trust anchor; policy rollback | Build provenance and independence assessment |

No tests in this matrix have been executed.

## 7. Traceability changes required

The existing contract-level traceability matrix should:
1. replace the stale description “IC-03/IC-04 standalone specification incomplete” with “reconstructed draft exists; historical source and approval remain blocked”;
2. add this cross-contract audit as a design-level artifact;
3. add the cross-contract findings as temporary IDs only;
4. keep clause-level traceability `BLOCKED_SOURCE`;
5. keep test/evidence execution `NOT_EVALUATED`;
6. keep ownership and approval authority `BLOCKED_AUTHORITY`.

No legacy ID mapping is created by this audit.

## 8. Exit criteria before IC-03/IC-04 review

- Resolve the 12 findings or explicitly accept/defer them under a named authority.
- Approve ownership boundaries for IC-01/03/04/06/07/08/09/10.
- Define exact typed interface schemas and versioning.
- Define byte-level digest and signature-input profiles.
- Produce golden vectors and independent cross-implementation results.
- Execute negative, property-based, fuzz, temporal, recovery, and migration tests as applicable.
- Link test execution to immutable evidence artifacts.
- Appoint an independent reviewer and record independence dimensions.
- Reconcile reconstructed drafts against historical sources if they become available.
- Obtain explicit approval for exact revisions.

## 9. Current status

| Area | Status |
|---|---|
| Repository baseline inspected | COMPLETE for this inspection |
| IC-03 / IC-04 textual consistency audit | PERFORMED by assistant; not independent |
| Ownership overlaps identified | 12 temporary findings recorded |
| Candidate boundary recommendations | DRAFT |
| Interface schemas | NOT DEFINED |
| Golden vectors / conformance tests | NOT CREATED / NOT EXECUTED |
| Security tests / fuzzing | NOT EXECUTED |
| Historical source reconciliation | BLOCKED_SOURCE |
| Independent review | NOT PERFORMED |
| User approval of this audit revision | NOT YET RECORDED |
| IC-03 / IC-04 approval | NOT APPROVED |
| WP-A closure | NOT READY |

This audit is a design-quality improvement only. It does not authorize implementation or close WP-A.
