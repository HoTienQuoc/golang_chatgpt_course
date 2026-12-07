# IC-03 / IC-04 — Typed Interface Contract Draft

> **Artifact state:** `RECONSTRUCTED_INTERFACE_DRAFT v0.1`. This is a new design artifact reconstructed from available WP-A summaries and the current reconstructed IC-03/IC-04 drafts. It is not a recovered historical source, approved schema, implementation specification, test report, or independent review.

- Workstream: WP-A — Identity, Revision, Content & Digest Contract Closure Review
- Recorded: 2026-12-07
- Branch: `main`
- Contract participants: IC-01, IC-03, IC-04, IC-06, IC-07, IC-08, IC-09, IC-10
- Related: [IC-03 draft](IC-03-canonical-content-digest.md), [IC-04 draft](IC-04-cryptographic-trust-authority.md), [cross-contract audit](IC-03-IC-04-cross-contract-audit.md), [source register](source-register.md), [traceability matrix](traceability-matrix.md)
- Approval: none recorded
- Implementation: NOT AUTHORIZED / NOT VERIFIED
- Schema validation and tests: NOT EXECUTED
- Independent review: NOT PERFORMED

## 1. Purpose and status boundary

This draft defines candidate typed boundaries for four objects:

1. `CanonicalContentResult` — IC-03 canonicalization output.
2. `DigestResult` — IC-03 digest semantics using an IC-04-owned cryptographic profile.
3. `SignedStatement` / `SignatureEvidence` — IC-04 signed binding of an immutable digest descriptor and its context.
4. `CryptographicVerificationResult` — IC-04 cryptographic facts consumed by IC-06.

The field groups below are conceptual contract material, not JSON, Protobuf, CBOR, database, or Go schemas. The labels **Required**, **Conditional**, and **Optional** describe this draft's proposed presence rules only. They are not approved normative requirements.

This document does not select a canonicalization format, hash algorithm, signature algorithm, profile registry implementation, serialization, transport, or storage technology. No production implementation should be inferred or started from this draft alone.

## 2. Cross-contract ownership

| Concern | Candidate owner | Boundary |
|---|---|---|
| Logical object identity and issuer | IC-01 | Supplies typed identity and issuer references; IC-03/04 do not redefine their registries |
| Exact committed revision and commit provenance | IC-02 | Supplies immutable `ObjectRevisionRef`; identity-only or mutable-head references are insufficient for historical content |
| Semantic content, canonicalization, digest purpose/coverage and digest-input framing | IC-03 | Defines what is represented and which exact bytes are covered |
| Hash/signature primitives, parameters, cryptographic profiles, key/certificate/trust operations | IC-04 | Owns cryptographic profile definitions and cryptographic operation semantics |
| Evidence appraisal, claim evaluation and assurance | IC-06 | Consumes IC-04 facts; decides relevance, sufficiency and claim support |
| Time semantics and historical policy selection | IC-07 | Defines time fields, temporal query and policy-selection semantics |
| Durable operation IDs, attempts, idempotency, UNKNOWN and reconciliation | IC-08 | Owns operation lifecycle and recovery semantics |
| Migration run, mapping, snapshots, validation and cutover | IC-09 | Coordinates lineage; does not rewrite IC-03/04 historical artifacts |
| Approval, authorization of governance decisions, risk acceptance and closure | IC-10 / applicable relying party | Separate from cryptographic verification |

### 2.1 Non-equivalence rules

The following implications are prohibited:

- Digest match ⇒ source authenticity.
- Signature cryptographically valid ⇒ signer identity established.
- Signer identity established ⇒ actor authenticated for this session.
- Authentication ⇒ authorization.
- Authorization ⇒ governance approval.
- Signature valid ⇒ evidence sufficient.
- Evidence sufficient ⇒ claim true without claim evaluation.
- Cryptographic verification PASS ⇒ IC-06 appraisal PASS or IC-10 approval.
- Timestamp token valid ⇒ asserted business event occurred at that time.
- Profile reference resolves ⇒ profile is allowed for the operation's temporal context.

Each layer must produce its own typed result and provenance.

## 3. Typed reference model

All references in these interfaces are proposed typed values, not untyped strings.

### 3.1 Reference strength

| Strength | Meaning | Example use |
|---|---|---|
| `IDENTITY_ONLY` | Identifies a logical entity, not a particular revision | Object identity for navigation only |
| `EXACT` | Identifies one immutable object/revision/profile/evidence record | Subject revision, schema revision, profile revision |
| `EXTERNAL_PINNED` | Identifies an external resource with immutable version/content pin and retrieval/verification metadata | External standard artifact or externally hosted evidence |

### 3.2 Candidate reference types

- `ObjectIdentityRef` — IC-01 logical identity; never sufficient alone for historical content verification.
- `ObjectRevisionRef` — exact immutable revision; required where an object revision is the subject.
- `ContentSchemaRevisionRef` — exact semantic schema/model revision.
- `CanonicalizationProfileRevisionRef` — exact immutable IC-03 profile revision.
- `DigestCoverageProfileRevisionRef` — exact IC-03 purpose/coverage definition.
- `DigestInputFramingProfileRevisionRef` — exact IC-03 digest input byte grammar.
- `CryptoProfileRevisionRef` — exact immutable IC-04 cryptographic operation profile.
- `AlgorithmPolicyRevisionRef` — exact policy revision selected under IC-07 temporal semantics.
- `SignatureInputProfileRevisionRef` — exact IC-04 signed-statement encoding and context rules.
- `KeyRevisionRef`, `CertificateRevisionRef`, `TrustAnchorRevisionRef` — exact key/credential/trust material references.
- `PrincipalRef`, `IssuerRef`, `ActorRef`, `AuthorityRef`, `DelegationRef` — distinct identity/authority types with ownership assigned to their respective contracts.
- `EvidenceRef`, `VerificationResultRef`, `PolicyEvaluationRef` — exact evidence and evaluation references.
- `OperationRef`, `AttemptRef` — IC-08 durable operation and attempt references.
- `TimestampEvidenceRef`, `RevocationEvidenceRef` — exact supporting evidence references.
- `ExternalPinnedRef` — externally governed, version/content-pinned reference.

A reference value should carry a namespace/issuer or registry identity, stable identifier, immutable revision/version, reference type, and optional integrity locator as appropriate. The exact wire shape is unresolved.

### 3.3 Resolution rules

1. No implicit `latest`, mutable branch, alias, floating tag, or unpinned URL is accepted where an exact historical reference is required.
2. A resolver MUST verify that the resolved object's type matches the declared reference type.
3. An identity-only reference MUST NOT be promoted to exact by resolving the current head.
4. An exact reference MUST NOT be silently downgraded to identity-only.
5. Missing, inaccessible, retired, malformed, conflicting, or unauthorized references remain distinguishable outcomes.
6. Registry lookup and authorization to use a resolved object are separate checks.
7. A profile's immutable revision and schema revision are both bound; profile name alone is insufficient.
8. Cross-registry references must identify the owning registry and its trust context.
9. External pinning must state what is pinned (version, digest, immutable locator, or a combination) and the verification method.

## 4. Interface A — CanonicalContentResult (IC-03)

### 4.1 Purpose

Represents the result of validating and canonicalizing one exact semantic content input under one exact schema and canonicalization profile. It does not compute or imply a cryptographic digest.

### 4.2 Candidate field groups

| Field group | Presence | Candidate content / constraints |
|---|---|---|
| Result identity | Required | Unique immutable result ID/revision and result-definition revision |
| Subject binding | Required | Exact subject type and `ObjectRevisionRef`; if the subject is not a committed object revision, a separately defined exact subject reference is required |
| Schema/model | Required | Exact `ContentSchemaRevisionRef` and semantic model identifier |
| Canonicalization profile | Required | Exact `CanonicalizationProfileRevisionRef`; no default |
| Input binding | Required | Immutable input reference or exact input bytes plus source provenance; avoid ambiguous mutable locator |
| Canonical output | Required on success | Exact canonical bytes or immutable content-addressed reference to those bytes |
| Byte metadata | Required on success | Byte length; encoding/representation metadata; content locator integrity metadata if bytes are external |
| Validation | Required | Validation procedure/revision, outcome, diagnostics and unsupported-value disposition |
| Execution provenance | Required | Canonicalizer implementation/build identity, relevant configuration and execution environment |
| Operation context | Conditional | IC-08 `OperationRef` and `AttemptRef` when the work is durable/retriable |
| Temporal context | Required | IC-07-defined evaluation/recording time references; exact semantic meaning, source and uncertainty |
| Limitations | Required | Explicit limitations, omitted fields, lossy transformations (normally prohibited), warnings and unsupported features |
| Lineage | Conditional | Source result, correction, reevaluation or migration lineage references |

### 4.3 Success semantics

A successful result asserts only that:
- the declared input was accepted under the exact schema/model revision;
- the declared canonicalization profile was resolved and applied;
- the resulting canonical bytes and byte length are recorded/bound;
- the reported procedure and execution provenance are identified.

It does **not** assert that the content is truthful, authentic, authorized, approved, complete for every downstream purpose, or safe to consume.

### 4.4 Failure and unknown semantics

Candidate outcome categories:
- `SUCCESS` — canonicalization completed and output is bound.
- `REJECTED_INPUT` — input violates schema/profile eligibility.
- `UNSUPPORTED_PROFILE` — profile unknown or unsupported.
- `REFERENCE_UNRESOLVED` — exact input/schema/profile reference could not be resolved.
- `EXECUTION_FAILED` — operation failed with known failure.
- `OUTCOME_UNKNOWN` — side effect/result cannot yet be determined; IC-08 reconciliation required.
- `INCOMPLETE` — required output or evidence is missing.
- `NOT_EVALUATED` — no execution was performed.

These are candidate values only. Do not collapse unknown, unsupported, rejected and failed into one generic false result.

## 5. Interface B — DigestResult (IC-03 semantics + IC-04 crypto profile)

### 5.1 Purpose

Binds a digest's semantic meaning and coverage (IC-03) to the exact cryptographic hash profile and parameters (IC-04). It is not a signature and does not authenticate its producer.

### 5.2 Candidate field groups

| Field group | Presence | Candidate content / constraints |
|---|---|---|
| Result/descriptor identity | Required | Immutable digest result/descriptor ID and revision |
| Subject binding | Required | Exact subject type and `ObjectRevisionRef` or other exact subject type explicitly supported by the coverage profile |
| Semantic purpose | Required | Exact `DigestCoverageProfileRevisionRef`; defines purpose, included/excluded semantic content and eligible subject types |
| Canonicalization binding | Conditional | Exact `CanonicalizationProfileRevisionRef` and `CanonicalContentResult` reference; required for canonicalized mode |
| Raw-byte mode | Conditional | Explicit raw-byte mode and exact immutable source-byte reference; mutually exclusive with canonicalized mode |
| Digest framing | Required | Exact `DigestInputFramingProfileRevisionRef` owned by IC-03 |
| Crypto profile | Required | Exact `CryptoProfileRevisionRef` owned by IC-04; profile specifies hash primitive, algorithm identifier, parameters, output rules and applicable constraints |
| Input binding | Required | Exact canonical-content result or immutable raw input bytes; input byte length |
| Digest output | Required on success | Digest output bytes in a lossless representation and declared encoding; length/size consistent with exact crypto profile |
| Algorithm policy | Required | Exact `AlgorithmPolicyRevisionRef` and IC-07 temporal evaluation context; policy outcome kept distinct from digest computation |
| Execution provenance | Required | Implementation/build, provider/library/HSM context where relevant, procedure and configuration |
| Operation context | Conditional | IC-08 `OperationRef` and `AttemptRef` where durable operation semantics apply |
| Verification context | Conditional | Exact verifier/evaluation reference if the digest is recomputed or checked |
| Limitations | Required | Unsupported algorithm/profile, unavailable input, policy limitations, partial verification, and other constraints |

### 5.3 Ownership and byte pipeline

Candidate pipeline:

`Semantic input → IC-03 validation/canonicalization → IC-03 digest framing → IC-04 hash primitive/profile → DigestResult`

- IC-03 defines *what* is hashed: subject, purpose, coverage, canonical bytes, and exact digest-input framing.
- IC-04 defines *how* the hash primitive operates: fully specified algorithm identifier, parameters, output properties and crypto policy.
- IC-03 MUST NOT create a second authoritative hash-algorithm registry.
- IC-04 MUST NOT redefine semantic coverage or canonicalization.
- `DigestInputFramingProfileRevisionRef` and `SignatureInputProfileRevisionRef` are distinct types and registries.
- Digest input length and exact input bytes (or immutable reproducible input reference) must be available to conformance verification.
- Digest descriptor fields must not recursively include their own digest output in the digest input unless a separately specified non-circular construction exists.

### 5.4 Digest descriptor binding

A signed statement must bind the complete immutable digest descriptor semantics, including at minimum:
- exact subject reference;
- exact digest purpose/coverage profile revision;
- canonicalization profile revision or explicit raw-byte mode;
- digest-input framing profile revision;
- exact crypto profile revision;
- digest input byte length;
- digest output bytes and encoding;
- descriptor/result revision and relevant schema/definition revisions.

Binding only a bare digest output is insufficient because it permits context, purpose, subject or profile substitution.

## 6. Interface C — SignedStatement / SignatureEvidence (IC-04)

### 6.1 Purpose

Defines the immutable statement that is signed and the evidence record that carries the signature and associated trust/context references. The signature input is defined by an exact IC-04 signature-input profile. It is distinct from the IC-03 digest-input framing.

### 6.2 Candidate SignedStatement field groups

| Field group | Presence | Candidate content / constraints |
|---|---|---|
| Statement identity/version | Required | Immutable statement ID/revision and statement schema revision |
| Statement type/context | Required | Explicit statement purpose, protocol/context identifier and domain separation context |
| Subject binding | Required | Exact subject type and immutable subject revision |
| Digest binding | Required | Complete immutable `DigestResult` descriptor or exact immutable `DigestResultRef`; mutable descriptor/head forbidden |
| Signature-input profile | Required | Exact `SignatureInputProfileRevisionRef` |
| Signature crypto profile | Required | Exact `CryptoProfileRevisionRef` for a signature operation; must be compatible with the declared key |
| Signer key | Required | Exact `KeyRevisionRef`; public verification material or protected key-handle reference as applicable |
| Certificate/trust | Conditional | Exact `CertificateRevisionRef` and `TrustAnchorRevisionRef` where the signature profile/policy uses certificates/path trust |
| Principal binding | Conditional | Exact principal and binding evidence references; certificate subject or key identifier alone does not establish principal identity |
| Issuer/actor/authority | Conditional | Typed `IssuerRef`, `ActorRef`, `AuthorityRef`, `DelegationRef`; never conflate with key or certificate IDs |
| Signing policy | Required | Exact signing/algorithm policy revision and authorization context reference, with temporal semantics from IC-07 |
| Timestamp/revocation | Conditional | Exact `TimestampEvidenceRef` and `RevocationEvidenceRef`; absence must be explicit where policy requires them |
| Signature output | Required on successful signing | Signature bytes and exact encoding/container |
| Operation | Required for durable signing | IC-08 `OperationRef` and `AttemptRef`; idempotency/reconciliation governed by IC-08 |
| Signing provenance | Required | Signer service/HSM/KMS identity, implementation/build, configuration, and execution context as appropriate |
| Limitations | Required | Explicit absence/unavailability of trust or timestamp evidence, policy exceptions and other limitations |

### 6.3 Signed byte grammar

The signature-input profile must define a complete, versioned, injective byte grammar. It must specify:
- protocol/domain identifier and version;
- exact field identifiers and ordering;
- field types, encodings and length framing;
- representation of optional/absent fields;
- exact embedded or referenced digest descriptor content;
- statement context and signature purpose;
- rejection behavior for unknown critical fields, duplicate fields and malformed encodings.

No generic concatenation of variable-length fields is acceptable. A reference to mutable metadata is not a substitute for binding the immutable referenced content. If references are included, the signed statement must bind the exact reference type, namespace, immutable revision and integrity/pinning data required to resolve it.

### 6.4 Signature evidence vs statement

Keep two concepts separate:
- `SignedStatement`: exact semantic statement and exact byte representation to be signed.
- `SignatureEvidence`: signature output plus exact crypto profile, key/certificate/trust references, signing operation provenance, temporal evidence and verification lineage.

The exact boundary (embedded statement vs separate immutable object) remains unresolved. Either design must ensure the verifier can reconstruct precisely the same signed bytes without mutable lookup or hidden defaults.

### 6.5 Signing outcome

A signing operation may report:
- `SIGNED` — signature bytes and complete evidence record durably bound.
- `REJECTED_POLICY` — signing policy forbids the operation.
- `KEY_UNAVAILABLE` — required key operation could not be performed.
- `FAILED` — known failure with no ambiguous side effect.
- `OUTCOME_UNKNOWN` — external signing service may have completed; IC-08 reconciliation required.
- `INCOMPLETE_EVIDENCE` — signature exists but required binding/provenance evidence is missing.

These are candidates, not approved enums. A timeout after an HSM/KMS side effect is not automatically a safe failure or permission to issue another signature.

## 7. Interface D — CryptographicVerificationResult (IC-04 → IC-06)

### 7.1 Purpose

Reports cryptographic and trust-evaluation facts for one exact signature/digest/evidence context. IC-06 consumes this result and independently evaluates evidentiary relevance, sufficiency, claims and assurance.

### 7.2 Candidate field groups

| Field group | Presence | Candidate content / constraints |
|---|---|---|
| Result identity/version | Required | Immutable result ID/revision and result-definition revision |
| Subject/evidence | Required | Exact subject revision, `SignatureEvidenceRef`, `SignedStatementRef`, and exact digest descriptor reference |
| Profile resolution | Required | Exact signature and digest `CryptoProfileRevisionRef` values and registry resolution evidence |
| Structural parsing | Required | Parser/encoding profile revision, structural outcome and diagnostics |
| Digest/integrity | Conditional | Recomputed digest result, exact coverage/framing/profile refs and comparison outcome |
| Signature operation | Required | Signature verification outcome, exact signature input bytes/profile and verifier implementation |
| Key status | Required | Exact key revision, key purpose, status and policy context |
| Certificate/trust | Conditional | Exact chain/trust-anchor refs, path result, policy and revocation evidence/freshness |
| Identity binding | Conditional | Principal/key/certificate binding result and evidence; separate from authentication/authorization |
| Algorithm policy | Required | Exact policy revision, operation time context and outcome |
| Temporal evaluation | Required | IC-07-defined evaluation time, relevant claimed/trusted times, source/accuracy/uncertainty and historical policy-selection reference |
| Verifier provenance | Required | Verifier identity, build/artifact digest, source/dependency provenance, configuration, environment and relevant trust-store snapshot |
| Operation context | Conditional | IC-08 operation/attempt refs for durable/retriable verification |
| Limitations | Required | Unsupported features, unavailable evidence, stale revocation, clock uncertainty, partial checks, policy exceptions and common-mode dependencies |
| IC-06 handoff | Required | Typed result reference and explicit scope statement describing what was and was not verified |

### 7.3 Result dimensions

Do not reduce all dimensions to a single `valid: true/false`. At minimum keep distinct:
- structural parsing;
- digest recomputation/comparison;
- cryptographic signature operation;
- key status/purpose;
- certificate path/trust;
- signer/principal binding;
- algorithm policy;
- temporal/freshness evaluation;
- verifier execution completeness.

Each dimension may be `PASS`, `FAIL`, `UNKNOWN`, `UNSUPPORTED`, `NOT_APPLICABLE`, `NOT_EVALUATED`, or a more precise domain outcome. The final vocabulary and aggregation rules remain unresolved.

A top-level cryptographic outcome is a summary of IC-04-owned dimensions only. It MUST NOT contain IC-06 evidence appraisal, claim support, assurance acceptance, IC-10 approval, or risk acceptance as if those were IC-04 facts.

### 7.4 IC-06 handoff contract

The handoff includes:
- exact IC-04 result revision;
- exact subject and evidence refs;
- exact profile and policy revisions;
- verifier procedure and execution provenance;
- verified dimensions and unverified dimensions;
- limitations and assumptions;
- relevant time context;
- evidence chain-of-custody/acquisition refs if supplied by IC-06 or upstream.

IC-06 decides whether the evidence is relevant, reliable, fresh, complete and sufficient for a specific claim. Presence of verifier provenance does not establish verifier independence; IC-06 evaluates independence for its appraisal context.

## 8. Temporal, durable-operation and migration semantics

### 8.1 IC-07 temporal binding

All time values must be typed by semantic meaning, not represented as an unqualified timestamp. Distinguish at least claimed signing time, trusted timestamp time, operation time, observation time, recording time, evaluation time, policy effective time, certificate validity time, revocation effective time, compromise discovery time and suspected compromise interval.

IC-04 owns cryptographic policy content; IC-07 owns temporal semantics and historical policy selection. A result binds exact policy revisions selected under the IC-07 context. Current policy must not silently replace historical policy.

### 8.2 IC-08 durable operation binding

For operations with external side effects, bind exact operation and attempt refs. IC-08 defines:
- operation identity and semantic request binding;
- idempotency scope;
- retry/attempt semantics;
- durable intent and result;
- UNKNOWN outcome handling;
- reconciliation and duplicate prevention.

No exactly-once claim is made for HSM/KMS/TSA or other external systems without a documented protocol and evidence.

### 8.3 IC-09 migration lineage

Migration may create new canonical bytes, digests, profiles, keys or signatures, but must preserve prior immutable artifacts. IC-09 binds source/target snapshots, mapping/transformation revisions, migration run/attempt, validation and cutover. IC-03 owns content/digest lineage; IC-04 owns crypto/profile/key/signature lineage. No migration operation silently rewrites historical verification results.

## 9. Unknown, unsupported and failure semantics

The interface layer must preserve at least these distinctions:

| Condition | Candidate treatment |
|---|---|
| Exact profile unknown | `UNSUPPORTED_PROFILE`; no fallback |
| Exact profile known but prohibited for this operation/time | `REJECTED_POLICY` |
| Reference absent or cannot be resolved | `REFERENCE_UNRESOLVED` |
| Reference resolves but caller lacks permission | `UNAUTHORIZED_REFERENCE_USE` |
| Input malformed or ambiguous | `REJECTED_INPUT` |
| Algorithm/provider unavailable | `UNAVAILABLE` or `UNSUPPORTED`, with cause |
| Operation known to have failed | `FAILED` |
| External side effect may have happened | `OUTCOME_UNKNOWN`; reconcile through IC-08 |
| Verification not run | `NOT_EVALUATED` |
| Only some dimensions checked | `PARTIAL` with explicit dimension coverage |
| Historical evidence unavailable | `INCONCLUSIVE` or precise unavailable state, not PASS |
| Evidence cryptographically valid but claim relevance unknown | IC-04 result may pass; IC-06 appraisal remains NOT_EVALUATED |

No unknown, missing, unsupported, stale or ambiguous value is treated as success. No automatic downgrade, alternate profile selection or fallback algorithm is permitted unless a separately approved, explicit negotiation/policy profile defines it and records the selected profile.

## 10. Versioning and compatibility

1. Every interface definition, schema, profile and policy is versioned independently and immutably.
2. Each result binds the exact interface/schema revision used to create it.
3. Additive fields are not automatically backward-compatible if they alter signed bytes, digest coverage, interpretation, defaulting or validation.
4. Unknown non-critical fields may be ignored only if the exact profile explicitly permits this; unknown critical fields must cause rejection.
5. No implicit default for absent security-relevant fields.
6. A new schema/profile revision does not reinterpret historical results.
7. Compatibility mappings are explicit, versioned and separately governed; semantic equivalence must not be inferred from matching field names.
8. A breaking change creates a new profile/schema revision and requires new conformance vectors.
9. A verifier must report the exact versions it used.
10. Historical records retain their original byte representation, profile refs, policy refs and result revisions.

## 11. Security threat analysis

| Threat | Failure mode | Required design control / verification focus |
|---|---|---|
| Descriptor substitution | Same digest bytes presented with altered purpose/coverage/subject | Signature binds full immutable descriptor; substitution negative tests |
| Subject substitution | Valid signature replayed for another object/revision | Exact subject revision included in signed statement |
| Cross-context replay | Signature reused in another protocol, tenant or operation | Explicit statement purpose, context and domain separation |
| Algorithm confusion | Same generic identifier interpreted with different parameters/operation | Typed exact crypto profile; fully specified parameters; reject conflicts |
| Downgrade/fallback | Unknown or disallowed profile silently replaced | No implicit fallback; policy-bound negotiation only |
| Malformed encoding | Different parsers reconstruct different signed bytes | One normative byte grammar; strict parser; duplicate/unknown critical field rejection |
| Parser differential | Canonicalizer and verifier disagree on semantic input | Strict schema and profile; cross-implementation golden vectors |
| Stale/mutable reference | Verification resolves latest object/profile instead of signed revision | Exact immutable references; no latest resolution |
| Key/certificate/principal confusion | Key possession treated as proof of human or organizational identity | Separate typed refs and binding evidence |
| Trust rollback | Older trust store/policy reintroduced | Versioned trust snapshots, rollback detection and policy provenance |
| Compromise-time ambiguity | Historical signature accepted/rejected using an assumed time | IC-07 uncertainty and temporal policy context |
| Replay/duplicate signing | Retry creates multiple externally visible signatures | IC-08 operation/attempt/idempotency and reconciliation |
| Verifier common-mode failure | Multiple checks share same parser/library/trust anchor | Record dependencies; IC-06 evaluates independence |
| Resource exhaustion | Oversized/deep content or pathological encodings consume resources | Explicit limits, bounded parsing, fuzz/resource tests |
| Migration history loss | New profile overwrites old evidence | Append-only lineage and IC-09 snapshot/validation evidence |

## 12. Candidate acceptance criteria

| ID | Candidate criterion | Required verification evidence |
|---|---|---|
| IF-AC-01 | Every security-relevant reference has an explicit type and strength | Schema/resolver negative tests |
| IF-AC-02 | No exact reference resolves through mutable latest/head | Resolver tests and audit trace |
| IF-AC-03 | Canonical content result binds exact subject, schema and canonicalization profile | Schema and golden-vector evidence |
| IF-AC-04 | Digest result separates semantic coverage/framing from IC-04 crypto profile | Ownership/schema checks and byte vectors |
| IF-AC-05 | Digest input framing is unambiguous and injective for its declared fields | Property-based and adversarial tests |
| IF-AC-06 | Signed statement binds the complete immutable digest descriptor and exact subject | Descriptor/subject/purpose/profile substitution tests |
| IF-AC-07 | Digest framing and signature-input framing cannot be confused | Distinct type/profile validation and byte-level vectors |
| IF-AC-08 | Signature verification cannot produce IC-06 appraisal or IC-10 approval by implication | Cross-domain negative integration tests |
| IF-AC-09 | Unknown, unsupported, stale or prohibited profiles never silently fall back | Policy/resolver negative tests |
| IF-AC-10 | Temporal policy selection uses exact IC-07 context and policy revision | Historical-time scenario tests |
| IF-AC-11 | External side-effect uncertainty follows IC-08 reconciliation | HSM/KMS/TSA timeout and retry fault injection |
| IF-AC-12 | Migration preserves old content, digest, signature and verification history | Snapshot/lineage/restore validation |
| IF-AC-13 | Verifier provenance is distinct from verifier-independence assessment | Provenance and independent review scenarios |
| IF-AC-14 | Partial/unknown/unavailable results remain distinct from success | Outcome matrix and negative tests |
| IF-AC-15 | Historical schema/profile revisions remain resolvable and interpretable | Compatibility and archival verification tests |

These are new draft-local candidate IDs, not recovered historical criteria and not canonical IDs.

## 13. Candidate test plan — NOT EXECUTED

| Test family | Minimum scenarios | Expected evidence |
|---|---|---|
| Typed references | Wrong type, identity-only where exact required, mutable latest, stale revision, cross-registry collision | Resolver trace and rejection reason |
| Canonical content | Duplicate keys, invalid Unicode, number boundaries, null/missing, array order, unsupported tags | Input, profile revision, canonical bytes and diagnostics |
| Digest ownership | Wrong crypto profile type, parameter conflict, unsupported algorithm, wrong purpose/coverage | Registry/policy result and exact input bytes |
| Digest framing | Variable-length collision, domain tag mismatch, altered subject/tenant/purpose | Golden vectors and property-test counterexamples |
| Signed statement | Change subject, digest output, descriptor revision, coverage profile, crypto profile or context | Signature verification must fail |
| Signature parser | Duplicate fields, malformed encoding, unknown critical fields, alternate encodings | Strict parser result and byte-for-byte reconstruction |
| Trust and identity | Key/cert mismatch, principal substitution, untrusted issuer, expired/revoked evidence, delegation expiry | Separate cryptographic, trust, identity and authority outcomes |
| Temporal policy | Signing-time vs current policy, uncertain compromise interval, stale timestamp/revocation | IC-07-bound evaluation record |
| Evidence boundary | Valid signature on false, irrelevant, incomplete or contradictory evidence | IC-04 result plus independent IC-06 appraisal outcome |
| Recovery | Timeout after HSM/TSA side effect, duplicate request, same operation ID/different request | IC-08 ledger, attempt refs and reconciliation |
| Migration | Recanonicalization, rehash, re-sign, key rotation, transformation loss, rollback/forward recovery | Source/target snapshots and preserved history |
| Verifier independence | Same binary, shared parser, shared library, shared trust anchor, shared policy source | Build provenance and IC-06 independence assessment |
| Resource limits | Deep nesting, huge lengths, malformed streams, adversarial collections | Resource bounds, crash-free fuzz evidence and diagnostics |

No schema, golden vectors, test harness, test execution, fuzzing, fault injection or independent cross-implementation result is claimed.

## 14. Unresolved design decisions

- Exact serialization of typed references and whether a common reference envelope is owned by IC-R2-002.
- Whether canonical bytes are embedded, content-addressed, or both; retention and confidentiality requirements.
- Exact schema language and schema evolution policy.
- Exact digest descriptor canonical encoding.
- Whether a signed statement embeds the digest descriptor or references an immutable descriptor plus inclusion proof.
- Exact signature-input profile grammar and domain separation.
- Algorithm/profile registry namespace and authority.
- Exact status/outcome enums and aggregation rules.
- Which trust/identity checks IC-04 performs versus delegates to a relying party.
- Timestamp and revocation evidence requirements per profile/policy.
- Required verifier provenance format and IC-06 independence model.
- Exact operation idempotency/reconciliation behavior for each HSM/KMS/TSA integration.
- External reference pinning and long-term archival strategy.
- Compatibility and deprecation policy, including post-quantum migration.
- Data minimization, privacy, access control and secret-handling constraints for result records.

## 15. Traceability and provenance

- Source basis: IC-03 reconstructed draft v0.1, IC-04 reconstructed draft v0.1, IC-03/IC-04 cross-contract audit v0.1, and WP-A summaries.
- Source state: `RECONSTRUCTED_DRAFT` / `SUMMARY_ONLY`; no historical clause is claimed as recovered.
- New IDs `IF-AC-01–15` and test-family labels are draft-local. They do not replace or map historical IDs.
- Historical clause/criterion/test mapping remains `BLOCKED_SOURCE`.
- Ownership and approval mapping remains `BLOCKED_AUTHORITY`.
- Verification execution remains `NOT_EVALUATED`.

## 16. References

- RFC 8785, *JSON Canonicalization Scheme (JCS)*, Informational RFC, June 2020. Relevant: Sections 1–3 and appendices on implementation/test vectors. https://www.rfc-editor.org/rfc/rfc8785.html
- RFC 8949, *Concise Binary Object Representation (CBOR)*, December 2020. Relevant: deterministic encoding considerations and map-key ordering; any application profile must further constrain the data model. https://www.rfc-editor.org/rfc/rfc8949.html
- RFC 7493, *The I-JSON Message Format*, March 2015. Relevant: JSON interoperability constraints referenced by JCS. https://www.rfc-editor.org/rfc/rfc7493.html
- RFC 9864, *Fully Specified Algorithms for JOSE and COSE*, 2025. Relevant only to its JOSE/COSE algorithm-identifier scope; do not generalize it into a universal registry mandate. https://www.rfc-editor.org/rfc/rfc9864.html
- RFC 3161, *Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)*, August 2001. Relevant: timestamp token and message-imprint semantics; timestamp does not prove business-event truth. https://www.rfc-editor.org/rfc/rfc3161.html
- NIST SP 800-57 Part 1 Rev. 5, *Recommendation for Key Management: Part 1 — General*, May 2020. Relevant: key lifecycle and key-management terminology. https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final

References are design inputs, not proof of compliance. Exact applicability, current status/errata, and any selected profile must be verified before approval or implementation.

## 17. Current disposition and next gates

| Area | Status |
|---|---|
| Four candidate interface boundaries | DRAFTED |
| Field groups and typed refs | DRAFTED; not schemas |
| IC-03/IC-04 ownership split | PROPOSED; not approved |
| Signature-to-digest binding | Specified as candidate requirement; not validated |
| Outcome and unknown semantics | DRAFTED; enums unresolved |
| Security threat review | Assistant design analysis only |
| Historical source reconciliation | BLOCKED_SOURCE |
| Authority/ownership approval | BLOCKED_AUTHORITY |
| Schema validation | NOT EXECUTED |
| Golden vectors and tests | NOT CREATED / NOT EXECUTED |
| Independent review | NOT PERFORMED |
| Implementation authorization | NOT GRANTED / NOT VERIFIED |
| WP-A closure | NOT READY — OPEN |

### Next steps

1. Reconcile this draft against recovered historical WP-A source artifacts if supplied.
2. Obtain explicit decisions on ownership, reference semantics, byte grammar and result vocabulary.
3. Resolve unresolved decisions and update the cross-contract audit findings with evidence; do not mark them closed merely because this draft discusses them.
4. Define machine-readable schemas and exact byte-level profiles only after governance approval.
5. Create golden vectors, independent implementations and test oracles.
6. Execute negative, property-based, fuzz, temporal, recovery and migration tests as applicable.
7. Obtain independent review and approval of exact artifact revisions.

**This artifact does not approve IC-03/IC-04, authorize implementation, close any audit finding, or close WP-A.**
