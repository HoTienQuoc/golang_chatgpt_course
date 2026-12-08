# WP-A — Cross-Contract Ownership & Decision Conflict Audit

> **Artifact state:** `RECONSTRUCTED_OWNERSHIP_CONFLICT_AUDIT_DRAFT v0.1`. Assistant-performed comparison of the current reconstructed WP-A documents available in the repository. It is not an independent review, historical-source reconciliation, governance decision, owner appointment, approval, test report, or implementation authorization.

- Workstream: WP-A — Identity, Revision, Content & Digest Contract Closure Review
- Recorded: 2026-12-09
- Branch: `main`
- Primary input: [Governance Decision Package & Unresolved Ownership Register](governance-decision-package-unresolved-ownership-register.md)
- Additional inputs: [IC-03 draft](IC-03-canonical-content-digest.md), [IC-04 draft](IC-04-cryptographic-trust-authority.md), [Typed Interface Draft](IC-03-IC-04-interface-contracts.md), [Decision & Conflict Matrix](IC-03-IC-04-decision-conflict-resolution-matrix.md), [Source Register](source-register.md), [Traceability Matrix](traceability-matrix.md)
- Audit type: document-to-document ownership and semantic-boundary comparison
- Independent reviewer: NOT APPOINTED / NOT VERIFIED
- Approval: NONE RECORDED
- Implementation authorization: NOT GRANTED / NOT VERIFIED
- WP-A: OPEN

## 1. Scope and evidence limitations

This audit compares:
1. the ten provisional decision candidates WP-A-GD-01–10;
2. the reconstructed IC-03 and IC-04 contract drafts;
3. the reconstructed IC-03/IC-04 typed-interface draft;
4. the SA-16 finding/decision matrix and current traceability summaries.

The inspected repository contains standalone reconstructed drafts for IC-03 and IC-04, but does not contain verified authoritative standalone source specifications for IC-01, IC-02, IC-05, IC-06, IC-07, IC-08, IC-09, IC-10 or IC-R2-001–008 in the inspected WP-A documentation set. Search results for those identifiers did not surface source files. This is a bounded repository inspection, not proof that no originals exist in conversation exports, other branches, backups, external repositories or user-held files.

Therefore:
- Statements about IC-01/02/05/06/07/08/09/10 and IC-R2 contracts are candidate boundaries from summaries and reconstructed drafts only.
- No clause-level reconciliation is claimed for unavailable contracts.
- The audit does not decide the unresolved authority model.
- Findings below are provisional audit findings, not formal QA findings.
- Severity labels are proposed prioritization only, not accepted organizational risk ratings.

## 2. Executive disposition

| Dimension | Result |
|---|---|
| Candidate decisions compared | 10 |
| Reconstructed contract drafts directly inspected | IC-03, IC-04 |
| Typed interface draft inspected | Yes |
| Authoritative IC-01–IC-10 / IC-R2 source set | Not available in inspected WP-A archive |
| New provisional ownership/conflict findings | 8 |
| Findings closed by this audit | 0 |
| Candidate decision approvals | 0 |
| Accountable owners / approvers confirmed | 0 |
| Tests / schema validation / model checking | NOT EXECUTED |
| Independent review | NOT PERFORMED |
| WP-A | OPEN — NOT READY FOR CLOSURE |

### 2.1 Key observations

1. **Digest descriptor ownership is not fully aligned.** IC-03 §4.9 includes digest algorithm identifier and parameters in its candidate descriptor, while IC-04 §4 owns cryptographic profiles and exact parameters. The typed-interface draft separates semantic digest ownership from crypto profile ownership, but the standalone IC-03 wording has not been reconciled.
2. **Verifier provenance has two layers that need an explicit contract boundary.** IC-04 §12 describes extensive verifier provenance and independence dimensions; GD-06 proposes a shared execution-provenance record and IC-06-owned independence appraisal. These can coexist only if shared execution facts and crypto-specific facts are explicitly partitioned.
3. **Authorization boundary wording in IC-04 is broader than GD-09's recommendation.** IC-04 §2 says it owns authentication, delegation and authorization evaluation boundaries; §8 says authorization is evaluated at the relying-party/application boundary. GD-09 assigns identity/issuer semantics to IC-01 and authorization authority to the relying party / IC-10-designated authority. This is likely a wording/ownership clarification, not proof of substantive contradiction.
4. **Migration orchestration and authority need sharper separation.** IC-04 §11 presents a migration workflow containing APPROVE, AUTHORIZE and CUTOVER, while GD-08 assigns orchestration/cutover lineage to IC-09 and approval authority to IC-10. IC-04 may define cryptographic migration steps, but should not silently own system-wide cutover authority.
5. Several other GD proposals are compatible at a conceptual level with IC-03/IC-04, but remain unverified against absent contract sources.

## 3. Provisional conflict findings

All IDs below use a new isolated provisional namespace `WPA-OWN-F01–F08`. They are draft-local identifiers only; do not map them to historical finding families or treat them as canonical QA IDs.

### WPA-OWN-F01 — Digest descriptor duplicates crypto-profile semantics

- **Related candidates:** WP-A-GD-01, WP-A-GD-03.
- **Related contracts:** IC-03 §4.9; IC-04 §§2, 4; typed-interface draft §5.
- **Proposed severity:** HIGH.
- **Observed text relationship:** IC-03's candidate Digest Descriptor includes “digest algorithm identifier and parameters”. IC-04 owns cryptographic profile identification and exact parameter binding. The typed-interface draft instead models an exact IC-04-owned `CryptoProfileRevisionRef` while IC-03 owns semantic purpose/coverage and framing.
- **Conflict type:** overlapping field semantics / registry authority ambiguity.
- **Risk:** two independently maintained sources could disagree about algorithm identifier, parameter defaults, output encoding or profile revision. A digest could then be interpreted under different algorithm semantics by producer and verifier.
- **Candidate resolution:** IC-03 should retain a typed exact reference to the IC-04 crypto profile and the resulting digest output/encoding, but not define a second authoritative primitive/parameter registry. If descriptor fields duplicate algorithm facts for archival convenience, they must be explicitly marked as a denormalized snapshot bound to the immutable profile revision, with consistency validation and no independent authority.
- **Decision owner required:** IC-03 and IC-04 contract owners; crypto-profile registry owner.
- **Approver required:** IC-10-designated governance/security authority.
- **Evidence needed:** original IC-03/IC-04 clauses; normative DigestDescriptor schema; profile snapshot/reference semantics; mismatch and substitution tests.
- **Disposition:** OPEN / BLOCKED_SOURCE / BLOCKED_AUTHORITY.

### WPA-OWN-F02 — Crypto profile registry and algorithm policy registry need separate authority

- **Related candidates:** WP-A-GD-01, WP-A-GD-04.
- **Related contracts:** IC-04 §§4–5; IC-07 candidate ownership from summaries; typed-interface draft §3.
- **Proposed severity:** HIGH.
- **Observed text relationship:** IC-04 explicitly distinguishes a cryptographic profile registry from an algorithm policy registry. GD-01 recommends IC-04 owning profile definitions and policy content while IC-07 owns temporal selection. This is conceptually compatible, but the exact boundary between policy content, policy issuance/approval, policy applicability and historical selection is not normatively defined.
- **Conflict type:** incomplete authority partition / lifecycle ambiguity.
- **Risk:** profile validity, algorithm allow/deny policy and temporal selection could be controlled by different registries without an explicit precedence and binding model.
- **Candidate resolution:** keep profile definition, algorithm-policy definition/approval, and time-based policy selection as distinct typed concepts. IC-04 may define cryptographic policy inputs and evaluation facts; IC-07 should define temporal semantics and selection procedure. The authority that approves policy content must be explicitly named by IC-10 rather than inferred from contract ownership.
- **Decision owner required:** IC-04 crypto-profile/policy owner and IC-07 temporal-policy owner.
- **Approver required:** designated policy authority under IC-10.
- **Evidence needed:** original IC-07 and IC-R2-004 source; policy schema; policy/profile binding; effective-vs-recorded time semantics; precedence and historical evaluation vectors.
- **Disposition:** OPEN / BLOCKED_SOURCE / BLOCKED_AUTHORITY.

### WPA-OWN-F03 — Shared execution provenance versus IC-04 verifier-specific provenance

- **Related candidates:** WP-A-GD-05, WP-A-GD-06.
- **Related contracts:** IC-04 §12; IC-06 candidate ownership from summaries; typed-interface draft §§7–8.
- **Proposed severity:** HIGH.
- **Observed text relationship:** IC-04 §12 lists verifier identity/version, build/dependencies, environment, configuration, trust-anchor set, reference values, policies, subject/evidence revisions, procedure, evaluation time and limitations. GD-06 proposes a shared `VerifierExecutionRecord` owner while IC-06 assesses independence. The current drafts do not define which fields are shared execution facts versus crypto-verification-specific facts versus assurance appraisal.
- **Conflict type:** overlapping record ownership / provenance duplication.
- **Risk:** conflicting provenance values, incomplete verifier lineage, or an execution record being mistaken for proof of independence.
- **Candidate resolution:** define a shared immutable execution-provenance envelope only if an existing common contract does not already own one. IC-04 owns crypto-specific verification procedure, crypto trust inputs and crypto result references; IC-06 evaluates independence/common-mode risk and evidence sufficiency. The shared record reports facts and provenance, not an independence verdict.
- **Decision owner required:** common provenance-record owner, IC-04 owner and IC-06 owner.
- **Approver required:** IC-10-designated assurance authority.
- **Evidence needed:** search/recovery of existing shared schemas; field-level ownership matrix; provenance authenticity model; common-mode dependency model; tampering and omission tests.
- **Disposition:** OPEN / BLOCKED_SOURCE / BLOCKED_AUTHORITY.

### WPA-OWN-F04 — IC-04 authorization scope versus relying-party / IC-10 authority

- **Related candidates:** WP-A-GD-02, WP-A-GD-09.
- **Related contracts:** IC-04 §§2–3 and §8; IC-01/IC-10 candidate ownership from summaries; typed-interface draft §2.
- **Proposed severity:** HIGH.
- **Observed text relationship:** IC-04 §2 lists authentication, delegation and authorization evaluation boundaries among its candidate scope. IC-04 §8 states authorization MUST be evaluated at the relying-party/application boundary and the cryptographic verifier must not silently become business authorization authority. GD-09 assigns logical identity/issuer semantics to IC-01, crypto facts to IC-04, and approval/authorization authority to the applicable relying party or IC-10-designated authority.
- **Conflict type:** scope wording ambiguity / possible authority overlap.
- **Risk:** an implementation may treat cryptographic credential validation as authorization, or may duplicate authorization policy in IC-04 and application/IC-10 layers.
- **Candidate resolution:** IC-04 may define cryptographic evidence and interface requirements for identity binding, delegation and authorization evaluation, but must not own business authorization policy or governance approval unless an explicit delegated authority model says so. IC-01 owns identity/issuer semantics; relying party owns action/resource authorization; IC-10 governs organizational approval and risk acceptance.
- **Decision owner required:** IC-01 and IC-04 owners plus designated relying-party authorization-policy owner.
- **Approver required:** organizational identity/authorization authority under IC-10.
- **Evidence needed:** original IC-01 and IC-10 clauses; authorization decision schema; identity/delegation binding rules; negative tests separating valid signature, identity binding, authentication, authorization and approval.
- **Disposition:** OPEN / BLOCKED_SOURCE / BLOCKED_AUTHORITY.

### WPA-OWN-F05 — Cryptographic migration workflow versus migration orchestration/cutover authority

- **Related candidates:** WP-A-GD-08, WP-A-GD-09.
- **Related contracts:** IC-03 §4.10; IC-04 §11; IC-09/IC-10 candidate ownership from summaries.
- **Proposed severity:** HIGH.
- **Observed text relationship:** IC-03 §4.10 requires historical preservation and lineage. IC-04 §11 gives a candidate cryptographic migration workflow with APPROVE, AUTHORIZE, CUTOVER and RETIRE stages. GD-08 assigns migration run, snapshots, mapping, validation, cutover and recovery lineage to IC-09; GD-08/GD-09 assign approval authority to IC-10 or the designated authority.
- **Conflict type:** orchestration and authority boundary ambiguity.
- **Risk:** IC-04 could appear to authorize system-wide cutover or retire source artifacts, despite IC-09/IC-10 owning orchestration and approval.
- **Candidate resolution:** IC-04 defines cryptographic migration operations, preservation requirements and crypto-specific validation evidence. IC-09 owns end-to-end migration orchestration, checkpoints, lineage, cutover execution and recovery. IC-10-designated authority approves and authorizes cutover/retirement. Workflow labels in IC-04 must be clarified as external gates, not IC-04-owned approvals.
- **Decision owner required:** IC-04, IC-09 and IC-10 owners.
- **Approver required:** explicit migration/cutover authority designated by IC-10.
- **Evidence needed:** original IC-R2-007 and IC-09 source; migration state machine; responsibility matrix; cutover approval record schema; interrupted migration/recovery tests.
- **Disposition:** OPEN / BLOCKED_SOURCE / BLOCKED_AUTHORITY.

### WPA-OWN-F06 — IC-04 verification result mixes domain facts with externally owned outcomes

- **Related candidates:** WP-A-GD-05, WP-A-GD-06, WP-A-GD-09.
- **Related contracts:** IC-04 §9.3; IC-06/IC-10 candidate ownership from summaries; typed-interface draft §7.
- **Proposed severity:** MEDIUM-HIGH.
- **Observed text relationship:** IC-04 §9.3 says a result may separately report evidence-appraisal status (owned by IC-06) and governance decision (owned by IC-10). Typed-interface draft describes a cryptographic verification result consumed by IC-06. The distinction is stated, but the output boundary does not say whether IC-04 carries those statuses, owns only references to them, or aggregates them.
- **Conflict type:** outcome-field ownership / aggregation ambiguity.
- **Risk:** consumers may attribute an IC-06 or IC-10 decision to the IC-04 verifier, or infer an overall PASS from unrelated domain outcomes.
- **Candidate resolution:** IC-04 output should contain IC-04-owned cryptographic facts and limitations, plus typed references to external appraisal/authorization/approval records where relevant. IC-04 must not author, calculate or aggregate IC-06/IC-10 outcomes. IC-R2-001, if confirmed as the shared envelope, may carry independent typed outcome components without redefining their semantics.
- **Decision owner required:** IC-04, IC-06, IC-10 and IC-R2-001 owners.
- **Approver required:** IC-10-designated governance authority.
- **Evidence needed:** original IC-R2-001/005 and IC-06/IC-10 source; result schema; outcome ownership matrix; tests for PASS/FAIL/UNKNOWN separation and forbidden implication.
- **Disposition:** OPEN / BLOCKED_SOURCE / BLOCKED_AUTHORITY.

### WPA-OWN-F07 — IC-03/IC-04 signed descriptor and profile references need one authoritative binding grammar

- **Related candidates:** WP-A-GD-01, WP-A-GD-02, WP-A-GD-03.
- **Related contracts:** IC-03 §§4.8–4.9; IC-04 §9.1; typed-interface draft §§5–6.
- **Proposed severity:** HIGH.
- **Observed text relationship:** IC-03 requires unambiguous digest framing and proposes a descriptor with algorithm identifier/parameters and framing profile. IC-04 requires signed evidence to bind a payload or digest descriptor, signature profile, key/certificate references, principal-binding evidence, policy and context. The typed-interface draft separates digest-input framing from signature-input framing and proposes exact typed references, but no normative encoding or reference resolution grammar exists.
- **Conflict type:** cross-contract binding/serialization gap.
- **Risk:** a signature may be valid over bytes whose semantic descriptor can be interpreted differently; a profile or subject reference may be substituted or resolved under a different namespace/revision.
- **Candidate resolution:** establish one versioned SignedStatement grammar that binds exact subject revision, immutable digest descriptor (or separately versioned immutable pin mode), digest purpose/coverage, canonicalization and digest-framing refs, exact IC-04 crypto profile, output digest, signature-input profile and context. Define namespace/issuer and exact revision resolution. No flexible embed-or-resolve behavior within one profile.
- **Decision owner required:** IC-03 and IC-04 owners plus typed-reference contract owner.
- **Approver required:** IC-10-designated technical/security authority after independent protocol review.
- **Evidence needed:** normative byte grammar; exact profile/ref schema; golden vectors; independent implementations; cross-context, replay, substitution, parser differential and downgrade tests.
- **Disposition:** OPEN / BLOCKED_SOURCE / PENDING_EVIDENCE / BLOCKED_AUTHORITY.

### WPA-OWN-F08 — Candidate decision package depends on unavailable contract and authority sources

- **Related candidates:** WP-A-GD-01–10.
- **Related contracts:** IC-01–IC-10; IC-R2-001–008; CONS-DEC-01–12.
- **Proposed severity:** CRITICAL.
- **Observed text relationship:** the ten GD records cite candidate ownership for contracts whose authoritative source clauses, revision history and approval evidence are not present in the inspected WP-A source archive. The Source Register classifies the relevant historical material as SUMMARY_ONLY, AMBIGUOUS or SOURCE_NOT_AVAILABLE.
- **Conflict type:** provenance and authority prerequisite gap.
- **Risk:** candidate recommendations may be mistaken for reconciled contract intent; a new decision ID or ownership assignment could collide with historical records or bypass existing authority.
- **Candidate resolution:** keep all GD records provisional. Recover original contracts, CONS-DEC records, decision register, approval matrix and source provenance before mapping or promotion. If a prospective new design track is later authorized, label it explicitly as new work and preserve unresolved historical mapping.
- **Decision owner required:** source custodian and WP-A records custodian; actual contract owners after source recovery.
- **Approver required:** IC-10-designated governance authority.
- **Evidence needed:** original artifacts and exports with provenance/revision; authoritative decision register; authority/delegation matrix; source-to-candidate mapping rationale and review.
- **Disposition:** OPEN / BLOCKED_SOURCE / BLOCKED_AUTHORITY.

## 4. GD decision crosswalk

| Candidate decision | Audit findings | Cross-contract disposition |
|---|---|---|
| WP-A-GD-01 | F01, F02, F07 | Requires explicit profile/algorithm-policy registry split and descriptor snapshot/reference rules |
| WP-A-GD-02 | F04, F07 | Typed envelope proposal is plausible; resolver, namespace and domain authority unavailable |
| WP-A-GD-03 | F01, F07 | SignedStatement binding is conceptually aligned; byte grammar and descriptor binding unproven |
| WP-A-GD-04 | F02 | IC-04 profile/policy distinction aligns conceptually; IC-07 source and temporal authority unavailable |
| WP-A-GD-05 | F03, F06 | Handoff boundary is plausible; output must not aggregate IC-06/IC-10 outcomes |
| WP-A-GD-06 | F03 | Shared provenance envelope may coexist with IC-04-specific verifier facts; field-level split absent |
| WP-A-GD-07 | No direct new finding | GD-07 does not conflict with available IC-04 text; IC-08/provider source and state machine unavailable, so compatibility is not established |
| WP-A-GD-08 | F05 | IC-04 crypto migration and IC-09 orchestration can coexist only with explicit cutover/approval boundary |
| WP-A-GD-09 | F04, F05 | Identity/authorization split is consistent with parts of IC-04 but scope wording needs clarification |
| WP-A-GD-10 | F08 | Source-first recommendation is consistent with current source register; historical mapping remains blocked |

“Compatible” in this table means no direct contradiction was found in the inspected reconstructed documents; it does not mean validated against unavailable authoritative contracts.

## 5. Ownership boundary proposal for reconciliation

This is a candidate boundary map only. It does not appoint owners or alter normative specifications.

| Concern | Candidate semantic owner | Required boundary |
|---|---|---|
| Logical object identity and issuer | IC-01 | Own identity/issuer registry semantics; not cryptographic signature validity |
| Exact revision and commit provenance | IC-02 | Supply immutable subject revision and commit provenance |
| Semantic content, canonicalization, digest purpose/coverage and digest framing | IC-03 | Own meaning and byte coverage; reference crypto profiles rather than duplicate primitive registry |
| Crypto profiles, keys, trust, signature and crypto verification facts | IC-04 | Own cryptographic mechanisms and facts; no business approval or evidence sufficiency decision |
| Evidence appraisal, claims and assurance | IC-06 | Evaluate evidence relevance/sufficiency and independence; do not redefine crypto facts |
| Temporal types and historical policy selection | IC-07 | Own time semantics and selection rules; do not duplicate crypto profile definitions |
| Durable operation/attempt/retry/reconciliation | IC-08 | Own external-effect durability and unknown-outcome recovery |
| Migration orchestration, lineage, cutover and recovery | IC-09 | Coordinate migration; domain contracts own transformation semantics; IC-10 authority approves cutover |
| Governance approval, risk acceptance and closure | IC-10 | Own authority and decision lifecycle; do not infer approval from evidence validity |
| Shared reference envelope / common outcome / execution provenance | UNRESOLVED | Existing IC-R2 contract/source must be recovered before appointing a shared owner |

## 6. Conflict resolution order

Recommended order for future work, not an approved prerequisite graph:

1. **Source and authority recovery:** WPA-OWN-F08; recover source and authority records before canonicalizing any candidate.
2. **Core semantic ownership:** WPA-OWN-F01/F02; resolve IC-03 vs IC-04 descriptor/profile/policy boundaries.
3. **Reference and signed binding:** WPA-OWN-F07; define exact reference and byte grammar after registry authority is clear.
4. **Identity and authorization:** WPA-OWN-F04; establish identity, principal binding, authorization and approval layers.
5. **Verification result and provenance:** WPA-OWN-F03/F06; define shared execution facts, IC-04 crypto facts and IC-06 appraisal.
6. **Migration and operation boundaries:** WPA-OWN-F05 plus the GD-07 dependency; define IC-08 operation recovery and IC-09 orchestration with IC-10 cutover authority.
7. Reconcile all findings against recovered IC-01–IC-10 and IC-R2-001–008 source text before any closure decision.

## 7. Required follow-up evidence

| Evidence package | Supports | Minimum content |
|---|---|---|
| Source and authority bundle | F08; all GD records | Original IC/R2 clauses, CONS-DEC records, decision register, approval/delegation matrix, provenance and revision data |
| Digest/profile ownership package | F01–F02 | Normative descriptor schema, crypto profile schema, algorithm policy schema, registry/namespace ownership |
| Signed binding conformance package | F07 | Exact byte grammar, canonical vectors, resolver semantics, independent implementation results |
| Identity/authorization package | F04 | Principal binding, delegation, relying-party authorization, governance approval boundary |
| Verifier provenance package | F03/F06 | Shared record schema, crypto-specific execution record, authenticity, independence/common-mode assessment |
| Migration/operation package | F05 | IC-08 operation state machine, IC-09 migration state machine, provider capabilities, cutover authority and recovery evidence |

No evidence package above has been produced or executed by this audit.

## 8. Validation checklist

- [x] Compared GD-01–10 against the inspected IC-03 and IC-04 drafts.
- [x] Compared the candidate decisions against the typed-interface draft and SA-16 matrix.
- [x] Recorded eight provisional ownership/semantic-boundary findings.
- [x] Kept severity labels explicitly proposed.
- [x] Preserved distinction between candidate semantic owner and appointed accountable owner.
- [x] Explicitly marked unavailable contract sources and bounded the audit scope.
- [x] Preserved all historical IDs and did not map provisional findings to legacy families.
- [x] Kept all findings OPEN and approval absent.
- [ ] Reconciled authoritative IC-01/02/05/06/07/08/09/10 and IC-R2-001–008 source clauses.
- [ ] Obtained accountable owners and approvers.
- [ ] Completed independent review.
- [ ] Defined and executed schemas, golden vectors, tests, fault injection or model checking.
- [ ] Obtained governance decisions or finding-closure approvals.

## 9. Current status

| Dimension | Status |
|---|---|
| Audit artifact | RECONSTRUCTED_OWNERSHIP_CONFLICT_AUDIT_DRAFT v0.1 |
| Candidate decisions crosswalked | 10 |
| New provisional findings | 8; WPA-OWN-F01–F08 |
| Findings closed | 0 |
| Candidate decisions approved | 0 |
| Accountable owners / approvers | 0 confirmed |
| Authoritative source recovery | BLOCKED |
| Tests / schema validation / model checking | NOT EXECUTED |
| Independent review | NOT PERFORMED |
| Implementation authorization | NOT GRANTED / NOT VERIFIED |
| IC34-XA-F01–F12 | All 12 remain OPEN |
| WP-A | OPEN — NOT READY FOR CLOSURE |

The eight findings in this document supplement the existing IC34-XA-F01–F12 analysis as provisional audit observations. They do not replace or silently renumber the existing findings. No existing finding is closed by this document.

## 10. Next actions

1. Recover the authoritative source bundle and decision/authority records.
2. Reconcile the IC-03 Digest Descriptor's algorithm fields against IC-04 CryptoProfile ownership.
3. Define field-level boundaries for shared verifier provenance, IC-04 crypto verification and IC-06 independence appraisal.
4. Clarify IC-04 authorization and migration wording so it cannot be read as ownership of business authorization or system-wide cutover approval.
5. Recover IC-07, IC-08, IC-09, IC-10 and IC-R2 sources before finalizing GD-04–09.
6. Update the decision package only after exact source comparison; preserve all disagreements and historical mappings.
7. Submit exact revisions to authorized governance. Do not self-approve, implement or close findings.

**No Learning Chat transition is proposed.** WP-A remains open under the existing governance and evidence gates.
