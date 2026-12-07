# IC-03 — Canonical Content & Digest Contract

<aside>
**Artifact state:** RECONSTRUCTED_DRAFT v0.1 — derived from conversation summaries; not recovered historical source, not approved, not canonical, not implemented, and not tested.
</aside>

- Contract ID: IC-03
- Title: Canonical Content & Digest Contract
- Workstream: WP-A / WP-A-R2-R3
- Recorded: 2026-12-07
- Source state: `RECONSTRUCTED_DRAFT`
- Basis: WP-A Parts 1–4 summaries; D-03 and D-04 candidate recommendations; IC-R2-008 summary; IC-R2-004 temporal semantics where relevant
- Related records: [Source Artifact Register](source-register.md), [Traceability Matrix](traceability-matrix.md)
- Approval: none recorded
- Implementation/test status: NOT IMPLEMENTED / NOT EXECUTED

## 1. Purpose

Define a versioned, reproducible contract for converting a precisely identified semantic content object into bytes and computing purpose-bound digests over explicitly defined byte sequences.

The contract must prevent ambiguous serialization, accidental semantic normalization, digest coverage confusion, self-referential descriptors, and silent changes in historical interpretation.

This draft does not select a final serialization format, hash algorithm, numeric model, or production profile.

## 2. Scope

IC-03 owns:
- semantic content eligibility and validation requirements relevant to canonicalization;
- canonicalization profile identity and versioning;
- deterministic serialization requirements;
- digest purpose and coverage definitions;
- unambiguous digest input framing and domain separation;
- digest descriptor semantics;
- golden-vector and cross-implementation conformance requirements;
- historical digest preservation and migration lineage.

IC-03 does not own:
- logical object identity or issuer trust (IC-01);
- revision creation and commit atomicity (IC-02);
- signature algorithms, key management, certificates, or authorization (IC-04);
- temporal policy selection (IC-07);
- evidence appraisal and assurance claims (IC-06);
- migration execution/cutover authority (IC-09).

## 3. Terms

| Term | Meaning |
|---|---|
| Semantic content | The typed logical value being represented, before deterministic byte serialization |
| Canonicalization profile | Versioned rules mapping an eligible semantic value to one deterministic byte sequence |
| Canonical bytes | Exact output bytes produced under a named profile revision |
| Digest algorithm | Fully identified hash algorithm and required parameters |
| Digest purpose | The reason and exact scope for which a digest is computed |
| Digest descriptor | Metadata binding purpose, subject, profile, algorithm, framing, and resulting digest |
| Golden vector | Fixed input and expected outputs used to test deterministic behavior |
| Domain separation | Unambiguous binding of digest input to a defined purpose/context |

## 4. Contract requirements

### 4.1 Exact subject binding

1. A digest record MUST identify the exact subject type and exact immutable subject revision when the digest is intended to represent a committed revision.
2. An identity-only reference MUST NOT be treated as an exact historical content reference.
3. A digest MUST NOT silently resolve a mutable head pointer to "latest" without recording the exact revision observed.
4. The subject binding MUST remain stable when a new revision is created.
5. A digest match MUST NOT be interpreted as proof of source authenticity, signer identity, authorization, or approval.

### 4.2 Separate semantic validation, serialization, and hashing

The processing pipeline MUST keep these stages distinct:

`Semantic validation → Canonicalization → Byte framing → Hash computation → Digest descriptor`

- Semantic validation decides whether the input belongs to the declared data model.
- Canonicalization produces bytes under an exact profile revision.
- Framing binds bytes to purpose/context without ambiguity.
- Hash computation applies the named algorithm and parameters.
- The descriptor records enough information to reproduce and interpret the result.

An implementation MUST NOT hide semantic transformations inside a serializer or hash helper.

### 4.3 Canonicalization profile

A canonicalization profile MUST be immutable once published and MUST identify:
- profile ID and revision;
- accepted semantic data model and schema revision(s);
- serialization format and exact standard/profile version;
- character encoding;
- string comparison/normalization behavior;
- object/map key ordering;
- array ordering semantics;
- number representation and permitted range;
- treatment of missing, null, default, and empty values;
- treatment of binary data, tags, and extension values;
- rejection rules for ambiguous or unsupported inputs;
- deterministic output requirements;
- implementation/conformance constraints.

No implicit default profile is permitted for a security-relevant digest operation.

### 4.4 Serialization candidates

The following are candidates, not selected policy:

- **RFC 8785 JSON Canonicalization Scheme (JCS):** suitable only when the input conforms to its JSON/I-JSON and number-model constraints. JCS does not normalize Unicode strings.
- **RFC 8949 deterministic CBOR:** a candidate for typed data that benefits from CBOR's data model, provided the application profile fully defines tags, numeric semantics, map ordering, and permitted values.

A format name alone is insufficient. The exact profile and data-model restrictions must be version-bound.

### 4.5 Unicode and text

1. Unicode normalization MUST NOT occur implicitly.
2. If normalization is required, the profile MUST name the normalization form, applicable field(s), Unicode version, and processing stage.
3. NFC/NFD and compatibility forms NFKC/NFKD MUST NOT be treated as interchangeable.
4. The profile MUST define invalid encoding behavior and whether unpaired surrogates or other non-scalar values are rejected.
5. Canonicalization MUST NOT silently trim, case-fold, rewrite line endings, or otherwise mutate text unless the semantic schema explicitly requires it.

### 4.6 Numbers and collections

1. The profile MUST define the numeric domain, range, precision, and representation.
2. Floating-point special values and negative zero MUST be handled explicitly; unsupported values MUST be rejected rather than silently coerced.
3. Decimal values MUST NOT be converted through binary floating point unless the profile explicitly defines and accepts that conversion.
4. Missing, null, empty, and default values remain distinct unless the schema explicitly declares an equivalence.
5. Arrays preserve order by default.
6. An unordered collection may be sorted only when its semantic definition declares order irrelevant and specifies a deterministic comparison/key rule.
7. Duplicate object/map keys MUST be rejected where the chosen format/profile does not define an unambiguous interpretation.

### 4.7 Digest purpose and coverage

The system MAY define separate digest purposes, including:
- `raw_source_digest`: exact acquired source bytes;
- `content_digest`: canonical semantic content bytes;
- `revision_digest`: exact committed revision representation under a declared coverage profile;
- `event_digest`: exact event representation;
- `snapshot_digest`: a defined snapshot manifest/content scope.

These names are illustrative candidate vocabulary. Each purpose MUST define:
- eligible subject types;
- exact included fields/bytes;
- excluded metadata;
- canonicalization profile, if applicable;
- framing/domain-separation profile;
- hash algorithm and parameters;
- versioning and migration rules.

No generic field named simply `hash` should be relied on where its purpose and coverage are security-relevant.

### 4.8 Framing and domain separation

Digest input MUST be unambiguous. Concatenation of variable-length fields without length-prefixing or another injective framing method is prohibited.

A candidate construction is:

`digest_input = domain_tag || versioned_framing(subject_context, canonical_bytes)`

The exact byte grammar, lengths, encoding, version, and domain tag MUST be specified by a profile before implementation. The illustrative expression `H(P || 0x00 || C)` is not itself a complete normative framing specification.

A digest descriptor MUST NOT include its own output digest in the bytes being digested unless a formally defined non-circular construction is used.

### 4.9 Digest descriptor

A candidate descriptor contains:
- digest descriptor ID/revision;
- subject type and exact subject reference;
- digest purpose;
- canonicalization profile ID/revision, or explicit raw-byte mode;
- digest algorithm identifier and parameters;
- framing/domain-separation profile ID/revision;
- byte length and encoding metadata;
- digest output bytes/encoding;
- creation/recording provenance;
- optional verifier/evaluation reference.

The descriptor schema and required fields remain unresolved.

### 4.10 Historical preservation and migration

1. A profile change MUST NOT reinterpret or overwrite historical canonical bytes or digest values.
2. New profiles produce additional digest records linked to the same exact subject where appropriate.
3. Migration MUST preserve the original bytes, original profile, original digest, and lineage.
4. A new digest does not retroactively prove that an old digest was correct.
5. Verification MUST report unsupported, unavailable, malformed, or ambiguous profile information distinctly from success.

## 5. Security requirements

The design and implementation must address:
- parser differentials and duplicate-key ambiguity;
- Unicode normalization mismatch;
- number precision/rounding disagreement;
- order-sensitive vs order-insensitive collection mistakes;
- type confusion and schema confusion;
- ambiguous concatenation and cross-purpose digest reuse;
- self-reference/circular descriptors;
- algorithm downgrade or unknown algorithm handling;
- maliciously large/deep inputs and resource exhaustion;
- serializer implementation divergence;
- digest descriptor substitution;
- historical profile removal or reinterpretation.

Unknown profiles or algorithms MUST NOT silently fall back to a default. A verifier MUST preserve an explicit unsupported/unknown result.

## 6. Golden-vector requirements

Each golden vector SHOULD record:
- vector ID and revision;
- canonicalization profile ID/revision;
- schema/data-model revision;
- exact semantic input and, where relevant, raw input bytes;
- expected validation outcome;
- expected canonical bytes in a lossless representation;
- expected framing bytes;
- digest algorithm and parameters;
- expected digest bytes;
- rejection reason for negative vectors;
- producing implementation/version;
- independent verification implementation/version;
- provenance and review status.

Required vector classes include:
- Unicode normalization and non-normalization;
- key ordering;
- duplicate keys;
- missing/null/default/empty distinctions;
- integer boundaries and large numbers;
- decimal and floating-point edge cases;
- negative zero and special float values;
- array ordering;
- unordered collection sorting;
- invalid encodings;
- unsupported tags/extensions;
- length/framing ambiguity;
- domain-separation mismatch;
- profile-version mismatch;
- digest descriptor self-reference;
- oversized and deeply nested inputs.

## 7. Candidate acceptance criteria

| Criterion | Expected property | Verification method |
|---|---|---|
| IC03-AC-01 | Exact subject revision is bound | Reference/schema and integration tests |
| IC03-AC-02 | Profile is explicit and immutable | Registry/schema validation |
| IC03-AC-03 | Same semantic input/profile yields identical canonical bytes | Golden vectors and cross-implementation tests |
| IC03-AC-04 | Unsupported or ambiguous input is rejected | Negative vectors/fuzzing |
| IC03-AC-05 | Missing/null/default/empty semantics are explicit | Boundary vectors |
| IC03-AC-06 | Unicode behavior is deterministic and documented | Unicode vectors |
| IC03-AC-07 | Numeric behavior is deterministic within declared domain | Numeric vectors |
| IC03-AC-08 | Digest coverage is explicit and non-self-referential | Descriptor/framing tests |
| IC03-AC-09 | Framing is injective for declared fields | Property-based/adversarial tests |
| IC03-AC-10 | Unknown profile/algorithm never silently falls back | Negative integration tests |
| IC03-AC-11 | Historical digest/profile records remain verifiable | Migration/history tests |
| IC03-AC-12 | Resource limits prevent unbounded parser work | Fuzzing and resource tests |

These criterion IDs are new candidate IDs in this reconstructed draft. They are not mappings or replacements for unavailable historical acceptance IDs.

## 8. Unresolved decisions

- JSON/JCS vs deterministic CBOR vs multiple supported profiles.
- Semantic schema and number model.
- Unicode policy and versioning.
- Digest algorithm allowlist and agility rules.
- Exact domain-separation/framing byte grammar.
- Digest descriptor schema.
- Profile registry authority and lifecycle.
- Required cross-implementation conformance threshold.
- Compatibility and deprecation policy.

## 9. Required validation before approval

- Review against exact source artifacts if recovered.
- Resolve the decisions above through the appropriate governance process.
- Produce a formal schema and byte-level profile.
- Generate golden vectors with at least two independent implementations where feasible.
- Execute property-based, negative, fuzz, and resource-limit tests.
- Record implementation versions, inputs, outputs, and evidence.
- Obtain independent security/design review.
- Obtain explicit approval of this exact revision.

## 10. Status

**RECONSTRUCTED_DRAFT v0.1 — NOT APPROVED — NOT IMPLEMENTED — NOT TESTED — NOT INDEPENDENTLY REVIEWED.**

This draft improves continuity but does not close IC-03 or WP-A.
