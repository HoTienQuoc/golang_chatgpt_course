# IC-04 — Cryptographic Trust & Authority Contract

<aside>
**Artifact state:** RECONSTRUCTED_DRAFT v0.1 — derived from conversation summaries; not recovered historical source, not approved, not canonical, not implemented, and not tested.
</aside>

- Contract ID: IC-04
- Title: Cryptographic Trust & Authority Contract
- Workstream: WP-A / WP-A-R2-R3
- Recorded: 2026-12-07
- Source state: `RECONSTRUCTED_DRAFT`
- Basis: WP-A Parts 5–7 summaries; D-05 and D-06 candidate recommendations; IC-R2-008 summary; IC-R2-005 evidence/assurance boundary
- Related records: [Source Artifact Register](source-register.md), [Traceability Matrix](traceability-matrix.md)
- Approval: none recorded
- Implementation/test status: NOT IMPLEMENTED / NOT EXECUTED

## 1. Purpose

Define boundaries and evidence requirements for cryptographic operations, algorithm/profile selection, key and certificate lifecycle, trust evaluation, signer identity, delegation, authorization, and cryptographic verification results.

The contract prevents cryptographic validity from being confused with identity, authority, approval, evidence appraisal, or business acceptance.

This draft does not select a production cryptographic allowlist, key-management provider, certificate policy, or final registry topology.

## 2. Scope and ownership boundaries

IC-04 owns candidate contracts for:
- cryptographic profile identification and exact parameter binding;
- algorithm policy evaluation for new operations and historical verification;
- key identity, purpose, lifecycle, and compromise/revocation context;
- certificate and trust-path evaluation interfaces;
- signer/key/principal/actor/authority identity separation;
- authentication, delegation, and authorization evaluation boundaries;
- cryptographic operation results and their provenance;
- cryptographic migration and historical verification requirements.

Related contracts retain their own authority:
- IC-01: logical object identity and issuer identity registry.
- IC-03: canonical bytes, digest purpose, framing, and content digest.
- IC-06: evidence appraisal, claims, assurance arguments, and evaluation of evidence sufficiency.
- IC-07: temporal semantics and historical policy selection.
- IC-08: durable operation identity, retry, and reconciliation.
- IC-10: governance approval, risk acceptance, and closure authority.

IC-04 MUST NOT decide that a business claim is true merely because a signature verifies.

## 3. Required separation of concepts

The system MUST distinguish at least:

1. Cryptographic operation validity.
2. Digest/content integrity.
3. Key status and key trust.
4. Certificate/path validation.
5. Signer/key-to-principal identity binding.
6. Authentication of an actor.
7. Delegated authority.
8. Authorization for an action on a resource/scope.
9. Governance approval.
10. Evidence appraisal and claim/assurance evaluation.
11. Residual-risk acceptance.

No result at one layer implies success at another layer.

Examples:
- Valid signature does not prove the signer had authority.
- Valid certificate path does not prove a principal is authorized for a business action.
- Authenticated actor does not imply the action is allowed.
- Authorization ALLOW does not mean governance approval exists.
- Approval does not mean cryptographic verification passed.
- A verified evidence signature does not prove the underlying claim is true.

## 4. Cryptographic profile registry

### 4.1 Profile identity

A cryptographic profile MUST be versioned and immutable after approval/publication. A candidate profile record includes:
- profile ID and revision;
- operation type;
- fully specified algorithm identifier;
- exact parameters and permitted parameter ranges;
- key type, size/strength, curve or domain parameters where relevant;
- input/output encoding and protocol container;
- digest/prehash behavior;
- context string and domain separation;
- nonce/randomness requirements where applicable;
- key-purpose requirements;
- applicable standards and errata references;
- implementation constraints and conformance requirements;
- validity/status metadata and approval provenance.

A generic algorithm family name without required parameters is insufficient for security-critical verification.

### 4.2 Operation types

The registry MUST distinguish operation classes, including:
- hash/digest;
- digital signature and signature verification;
- message authentication code (MAC);
- key agreement;
- key encapsulation mechanism (KEM);
- key derivation function (KDF);
- encryption/decryption;
- key wrapping;
- random generation;
- timestamping.

An algorithm intended for one operation MUST NOT be used as if it were another. In particular, ML-KEM is a KEM, not a digital signature algorithm.

### 4.3 Fully specified identifiers

Where a protocol or standard provides fully specified identifiers, the profile should use them rather than relying on parameters inferred from external context. If an identifier is polymorphic, the profile MUST bind every required external parameter and reject missing or conflicting values.

RFC 9864 addresses fully specified and polymorphic algorithm identifiers in JOSE/COSE. Its scope MUST NOT be generalized into a universal identifier rule without a separate application profile.

## 5. Algorithm policy registry

The algorithm policy registry is separate from the cryptographic profile registry.

A candidate policy binds:
- policy ID/revision;
- scope, system, tenant, protocol, and operation;
- permitted profile revisions;
- prohibited profile revisions;
- effective and recorded times;
- new-operation rules;
- historical-verification rules;
- migration requirements;
- exceptions, approval, and review evidence.

Candidate classifications (internal proposal, not standardized enums):
- `AllowedForNewOperations`
- `VerifyHistoricalOnly`
- `Deprecated`
- `Prohibited`
- `Unknown`

Policy evaluation MUST be time- and purpose-aware. At minimum distinguish:
- policy applicable when the operation/signature was created;
- current policy;
- historical verification policy;
- policy for new operations;
- incident/remediation policy.

No unknown or missing algorithm/profile may silently fall back to a default. Deprecation does not automatically invalidate every historical signature. Compromise, prohibited use, and historical-verification rules require explicit policy evaluation.

## 6. Key registry and lifecycle

### 6.1 Key identity and purpose

A candidate key record binds:
- key ID and revision;
- public-key material reference or protected key-handle reference;
- key type and exact profile compatibility;
- owner/principal and issuer references;
- permitted purpose(s);
- creation/activation/deactivation/expiry times where applicable;
- custody, protection, and hardware/software boundary metadata;
- lifecycle state and state-transition evidence;
- certificate/trust references;
- compromise/revocation evidence and temporal uncertainty.

Private key material MUST NOT be placed in a general-purpose metadata registry. Secret handling and custody belong in an explicitly secured key-management boundary.

Key purposes MUST be explicit and separated, e.g. digital signing, signature verification, key agreement, key encapsulation, MAC, attestation, and timestamping.

### 6.2 Candidate key states

Candidate vocabulary, subject to the applicable key-management standard and policy:
- `PRE_ACTIVATION`
- `ACTIVE`
- `SUSPENDED`
- `DEACTIVATED`
- `COMPROMISED`
- `DESTROYED`

The exact transition graph and permitted operations depend on key type and policy. Do not infer that every key type supports every state or transition.

### 6.3 Lifecycle distinctions

Rotation, deactivation, revocation, expiration, compromise, and destruction are different events:
- Rotation replaces or supplements operational key material; it does not imply compromise.
- Deactivation ends or restricts permitted use under policy.
- Revocation changes trust/credential status under a defined authority and effective-time model.
- Expiration follows a validity rule; it is not proof of compromise.
- Compromise indicates suspected or confirmed loss of security; discovery time may differ from the actual compromise interval.
- Destruction removes key material; public verification material and historical evidence may still need preservation.

Originator-usage and recipient-usage periods can differ. Do not assume a private signing key and its public verification key share identical operational lifetimes.

## 7. Certificate and trust evaluation

Certificate path validation, trust-anchor selection, identity binding, authorization, and approval MUST remain separate outcomes.

A verification record should bind:
- certificate and chain references;
- trust-anchor identity and revision;
- path-validation procedure/version;
- applicable certificate policy and constraints;
- validity interval evaluation time;
- revocation evidence and freshness;
- name/identity binding rules;
- algorithm constraints;
- policy revision and verifier implementation.

A valid path under a trust anchor does not prove that the subject is authorized for a specific action. Trust-anchor provenance and policy rollback protection are part of the verifier trust boundary.

## 8. Principal, actor, authority, delegation, and authorization

Keep distinct identifiers:
- `key_id`
- `certificate_id`
- `principal_id`
- `actor_id`
- `authority_id`
- `role_id`
- `delegation_id`
- `approval_id`
- `trust_anchor_id`

A candidate authorization evaluation binds:

`Principal + Action + Resource + Scope + Context + PolicyRevision + EvaluationTime`

Delegation evidence should bind:
- delegator and delegate;
- source authority;
- permitted actions and resource scope;
- effective and expiry times;
- revocation/suspension status;
- maximum delegation depth and onward-delegation rules;
- policy revision;
- evidence and approval provenance.

Authorization MUST be evaluated at the relying-party/application boundary. A cryptographic verifier can report facts about signature, key, certificate, or attestation evidence; it must not silently become the business authorization authority.

## 9. Signed evidence and verification result

### 9.1 Signed evidence binding

A signed evidence record should bind exact:
- payload or digest descriptor;
- subject type and immutable revision;
- signature profile and exact parameters;
- key and certificate references;
- signer/principal binding evidence;
- signing-time policy revision;
- trusted timestamp evidence, if any;
- encoding and domain-separation context.

The signature input MUST have an unambiguous, versioned encoding. Digest and signature coverage must be explicit and independently verifiable.

### 9.2 Verification pipeline

A candidate verification pipeline is:

1. Resolve the exact subject revision.
2. Resolve signed evidence and verify its structural encoding.
3. Resolve the exact cryptographic profile.
4. Evaluate applicable algorithm policy.
5. Recompute and compare the declared digest, if present.
6. Verify the cryptographic signature/MAC under the declared operation.
7. Evaluate key status and purpose.
8. Evaluate certificate path/trust and revocation evidence, if applicable.
9. Evaluate signer/principal identity binding.
10. Evaluate relevant temporal and historical policy context.
11. Produce a layered result with limitations and provenance.
12. Pass evidence appraisal/claim evaluation to IC-06 and relying-party/governance decisions to their owners.

### 9.3 Result dimensions

Do not compress all outcomes into one boolean. A result may separately report:
- structural validity;
- digest/integrity result;
- cryptographic operation result;
- key status;
- certificate/path trust;
- signer identity;
- temporal/freshness status;
- algorithm-policy status;
- authority/authorization status;
- evidence-appraisal status (owned by IC-06);
- governance decision (owned by IC-10).

Unknown, unsupported, unavailable, stale, inconclusive, and blocked states must remain distinguishable from success.

## 10. Timestamp and historical verification

A trusted timestamp can support a time assertion about a message imprint under a TSA's policy. It does not prove the business event occurred, the signer was authorized, or the key was uncompromised.

Timestamp verification must consider:
- message-imprint algorithm and value;
- TSA identity and certificate path;
- token signature;
- TSA policy;
- token generation time and declared accuracy;
- nonce/order semantics when used;
- certificate/revocation status and historical trust material;
- verifier and policy versions.

Preserve distinct time concepts such as claimed signing time, trusted timestamp time, key activation/deactivation, certificate validity, revocation effective time, compromise discovery time, suspected compromise interval, evidence collection time, and verification time.

Historical verification MUST preserve original signature, payload, profile, key/certificate/trust context, relevant policy, and previous verification results. A later re-evaluation appends a new result; it does not overwrite the historical result.

## 11. Cryptographic agility and post-quantum migration

The architecture must support controlled profile and policy evolution without rewriting history.

PQC distinctions:
- ML-KEM: key encapsulation mechanism, not a signature.
- ML-DSA: digital signature.
- SLH-DSA: stateless hash-based digital signature.

Before profile selection, verify current standards, errata, implementation maturity, interoperability, performance, and applicable policy. A hybrid signature is not automatically safer; it requires explicit binding, downgrade resistance, component acceptance rules, negotiation behavior, and interoperability analysis.

Candidate migration workflow:

`DISCOVER → INVENTORY → ASSESS → PLAN → APPROVE → AUTHORIZE → STAGE → VALIDATE → CUTOVER → MONITOR → RECONCILE → RETIRE`

Migration MUST preserve old digest/signature/evidence and add new profile-bound evidence. New evidence must not erase the historical cryptographic record.

## 12. Verifier trust and independence

Verification results should bind:
- verifier identity and version;
- binary/build provenance and dependencies;
- execution environment and relevant configuration;
- trust-anchor set and revision;
- reference values and appraisal/algorithm policies;
- exact subject/evidence revisions;
- procedure and evaluation time;
- limitations, unsupported features, and uncertainty.

Independence is multidimensional: organizational, implementation, codebase/dependency, build, execution environment, evidence acquisition, trust-anchor, policy, reviewer, and governance. Two different binaries may share common-mode dependencies; rerunning the same binary is not implementation-independent verification.

## 13. Security requirements

The design and implementation must address:
- algorithm downgrade and parameter confusion;
- unknown identifier fallback;
- cross-purpose key reuse;
- private-key exposure and weak custody;
- key compromise and uncertain compromise time;
- certificate/path and trust-anchor substitution;
- stale or missing revocation evidence;
- signer identity spoofing;
- unauthorized delegation or excessive delegation depth;
- verifier binary/dependency tampering;
- policy rollback or split-brain policy;
- timestamp replay or trust misconfiguration;
- historical evidence loss;
- signature/payload substitution;
- common-mode verifier failures;
- cryptographic migration that rewrites history.

## 14. Candidate acceptance criteria

| Criterion | Expected property | Verification method |
|---|---|---|
| IC04-AC-01 | Every operation resolves an exact immutable profile revision | Registry/schema tests |
| IC04-AC-02 | Algorithm identifier and parameters are fully specified | Negative profile/conformance tests |
| IC04-AC-03 | Unknown algorithms never silently fall back | Adversarial tests |
| IC04-AC-04 | Operation classes and key purposes are separated | Schema and policy tests |
| IC04-AC-05 | Key lifecycle and compromise/revocation times are explicit | State-transition and temporal tests |
| IC04-AC-06 | Certificate path, identity, and authorization are separate | Integration and negative tests |
| IC04-AC-07 | Delegation is scope-, time-, and authority-bound | Authorization tests |
| IC04-AC-08 | Signature verification binds exact payload/subject/profile/key | Golden vectors and substitution tests |
| IC04-AC-09 | Historical verification uses explicit historical policy context | Temporal/policy tests |
| IC04-AC-10 | Timestamp claims are not over-interpreted | Negative assurance tests |
| IC04-AC-11 | PQC operation types and profile parameters are correct | Standards conformance tests |
| IC04-AC-12 | Migration preserves old cryptographic evidence and adds lineage | Migration/recovery tests |
| IC04-AC-13 | Verifier provenance and independence limitations are recorded | Build/provenance review |
| IC04-AC-14 | Layered result dimensions are preserved | Contract/schema/integration tests |

These criterion IDs are new candidate IDs in this reconstructed draft. They are not mappings or replacements for unavailable historical acceptance IDs.

## 15. Unresolved decisions

- Registry topology, authority, and lifecycle.
- Production cryptographic profile allowlist and parameters.
- Key-management and hardware trust boundaries.
- Certificate policy and trust-anchor governance.
- Identity federation and principal binding.
- Delegation model and authorization policy language.
- Historical revocation and compromise evaluation rules.
- Timestamp trust policy and required assurance level.
- PQC/hybrid deployment policy and interoperability.
- Verifier independence threshold and evidence retention.

## 16. Required validation before approval

- Compare this reconstructed draft against recovered historical source records.
- Resolve registry, profile, key, trust, identity, authority, and temporal policy decisions.
- Define schemas and exact operation/profile encodings.
- Verify applicable standards and errata at the time of implementation.
- Execute positive, negative, conformance, adversarial, and migration tests.
- Record verifier build/dependency provenance and evidence.
- Obtain independent security and cryptographic review.
- Obtain explicit approval of this exact revision.

## 17. Status

**RECONSTRUCTED_DRAFT v0.1 — NOT APPROVED — NOT IMPLEMENTED — NOT TESTED — NOT INDEPENDENTLY REVIEWED.**

This draft improves continuity but does not close IC-04 or WP-A.
