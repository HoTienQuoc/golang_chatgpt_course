# WP-A-R2-R3 — Contract-Level Traceability Matrix

> **Status:** Draft v0.1. This is a contract-level coverage map, not clause-level traceability and not an approval record. WP-A remains **OPEN**.

- Recorded: 2026-12-07
- Repository: `HoTienQuoc/golang_chatgpt_course`
- Source register: [WP-A Source Artifact Register](source-register.md)
- Parent archive: [WP-A Workstream Archive](README.md)

## 1. Traceability model

The target traceability chain is:

`Source Artifact / Normative Clause → Decision & Owner → Acceptance Criterion → Verification Method → Test/Review Execution → Evidence Artifact → Independent Evaluation → Approval / Closure`

A link is not considered complete merely because two records mention the same topic. Each edge must identify exact source and target revisions, relationship semantics, provenance, and status.

### 1.1 Link status vocabulary

| Status | Meaning |
|---|---|
| `VERIFIED` | Both endpoints and the relationship were checked against source evidence |
| `PARTIAL` | A high-level relationship exists, but exact clause/item linkage is missing |
| `PROPOSED` | Candidate mapping only |
| `BLOCKED_SOURCE` | Original source endpoint unavailable |
| `BLOCKED_AUTHORITY` | Required accountable/approving authority unknown |
| `NOT_EVALUATED` | No verification activity/evidence was supplied |
| `NOT_APPLICABLE` | Applicability explicitly assessed and justified |

No row in this matrix should be read as VERIFIED unless supporting source records are added.

## 2. Contract-level matrix

| Contract | Primary responsibility | Candidate decision references | Candidate acceptance/verification focus | Evidence required | Current traceability |
|---|---|---|---|---|---|
| IC-01 Identity & Issuer | Stable logical identity, issuer provenance, uniqueness and allocation | D-02; IC-R2-002 | Duplicate allocation, issuer trust, identity immutability, retirement/reuse, split/merge mapping | Issuance records, registry snapshot, uniqueness checks, issuer trust evidence, mapping review | PARTIAL / BLOCKED_SOURCE |
| IC-02 Revision Commit | Immutable committed revisions, canonical head, optimistic concurrency, commit/event consistency | D-01; IC-R2-003 | Stale writer, atomic commit boundary, retry/replay, crash recovery, immutable history | Commit ledger, transaction/outbox evidence, event records, concurrency and recovery test results | PARTIAL / BLOCKED_SOURCE |
| IC-03 Canonical Content & Digest | Semantic model, canonical serialization, digest coverage and domain separation | D-03, D-04; IC-R2-008 | Golden vectors, canonical byte equivalence, Unicode/number/null/array edge cases, digest framing | Normative profile, schema revision, golden vectors, cross-implementation results, digest verification records | RECONSTRUCTED_DRAFT v0.1; historical source blocked; not approved/tested |
| IC-04 Cryptographic Trust & Authority | Profiles, algorithms, keys, certificates, identity, trust, delegation and authorization boundaries | D-05, D-06; IC-R2-008 | Fully specified algorithms, key purpose/lifecycle, signature validation, trust/identity/authority separation, compromise/revocation | Profile/policy registry revisions, key/cert evidence, verifier provenance, historical policy and authorization results | RECONSTRUCTED_DRAFT v0.1; historical source blocked; not approved/tested |
| IC-05 Lifecycle Transition | State/transition ownership, guards, lifecycle separation and impact handling | D-07, D-09; IC-R2-006 | Valid transitions, stale state, unauthorized transition, propagation boundaries, cycle semantics | Transition specification, policy revisions, event history, state-machine tests, impact assessment | PARTIAL / BLOCKED_SOURCE |
| IC-06 Evidence & Verification | Evidence acquisition/preservation, appraisal, claims, assurance and verification results | D-10, D-15; IC-R2-005, IC-R2-008 | Evidence integrity/authenticity, exact subject binding, claim support, assurance scope, verifier independence | Evidence manifest, chain of custody, appraisal procedure/policy, claim/assurance evaluation, independent review | PARTIAL / BLOCKED_SOURCE |
| IC-07 Temporal Policy | Time semantics, historical policy, valid-time/record-time, trusted time | D-11; IC-R2-004 | Clock semantics, timestamp validation, temporal policy selection, retroactive effects and re-evaluation | Time-source metadata, policy revisions, timestamp tokens, evaluation records, clock/temporal tests | PARTIAL / BLOCKED_SOURCE |
| IC-08 Durable Operation & Recovery | Operation identity, durable intent, retries, unknown outcomes and reconciliation | D-12; IC-R2-003 | Idempotency scope, duplicate delivery, unknown external outcome, crash/restore reconciliation | Operation ledger, attempt records, outbox/inbox, external reconciliation records, fault-injection results | PARTIAL / BLOCKED_SOURCE |
| IC-09 Migration Lineage & Cutover | Snapshot, mapping/transformation, CDC, validation, cutover and recovery lineage | D-13; IC-R2-007 | Snapshot consistency, identity mapping, lossy transformation, CDC checkpoint, validation and rollback/forward recovery | Source/target snapshots, mapping/transformation revisions, checkpoint logs, validation reports, cutover approval | PARTIAL / BLOCKED_SOURCE |
| IC-10 Governance & Closure | Decision authority, approval, risk acceptance, independent review and work closure | D-14, D-15; IC-R2-001, IC-R2-005 | Authority scope, separation of duties, risk acceptance, exception expiry, assurance case and closure gate | Authority matrix, signed/attributed decisions, risk records, review report, closure evidence | BLOCKED_AUTHORITY / BLOCKED_SOURCE |

**Important:** these are candidate mappings from the available summaries. They are not verified clause-to-decision links and do not confirm ownership.

## 3. Cross-contract integration traceability

| Integration area | Contract participants | Required relationship | Current gap |
|---|---|---|---|
| Identity to revision | IC-01, IC-02 | Every revision belongs to a stable identity and has attributable creation/commit provenance | Atomic first-creation and issuer-vs-commit authority need exact clauses |
| Revision to digest | IC-02, IC-03 | Digest binds exact immutable revision and defined bytes | Canonical byte profile and revision digest coverage not finalized |
| Digest/signature to authority | IC-03, IC-04, IC-06, IC-10 | Integrity, signature, identity, authorization, approval and assurance remain separate | Cross-contract ownership and byte-level interface decisions remain open; see IC-03/IC-04 audit |
| Commit to event/recovery | IC-02, IC-08 | Commit point, event/outbox, operation ledger and recovery outcomes reconcile | Storage transaction boundary and restore contract need formal acceptance |
| Lifecycle to dependency impact | IC-05, IC-R2-006, IC-06, IC-10 | Graph analysis informs policy assessment; state transition requires authorized decision | Impact policy owner and edge-specific propagation unresolved |
| Evidence to claim/assurance | IC-06, IC-04, IC-10 | Evidence appraisal supports scoped claim evaluation; governance decision remains separate | Evidence/result schema and contradiction handling unresolved |
| Temporal policy to historical verification | IC-07, IC-04, IC-06, IC-10 | Every evaluation binds policy revision and relevant time semantics | Authority for retroactive effect and historical policy conflicts unresolved |
| Migration to identity and history | IC-09, IC-01, IC-02, IC-06, IC-10 | Source/target identities, snapshots, transformations, operations and approvals retain lineage | Original mapping and cutover authority absent |
| Closure to all evidence | IC-10 and all contracts | Closure binds exact scope, accepted residual risk, unresolved findings, review and authority | No closure authority or independent reviewer appointed |

## 4. Verification-method mapping

Not every requirement should be tested only with unit tests. The method must match the claim.

| Verification method | Appropriate use | Minimum evidence |
|---|---|---|
| Static/schema validation | Required fields, types, enums, references, schema compatibility | Validator/tool version, input revision, output, diagnostics |
| Unit/property-based tests | Local invariants, canonicalization, parsing, edge cases | Test source revision, generator/seed, environment, result |
| Golden-vector/conformance tests | Canonical bytes, digests, signatures, interoperable encodings | Exact vectors, profile revision, implementation versions, expected bytes/results |
| State-transition tests | Allowed/forbidden transitions, concurrency and stale state | State model, action sequence, expected/actual transitions |
| Integration tests | Transaction boundaries, outbox/inbox, registries and cross-contract behavior | Environment, configuration, run logs, correlated IDs |
| Fault injection/recovery tests | Crash, timeout, duplicate delivery, restore, unknown outcome | Fault point, recovery trace, final reconciliation |
| Formal modeling/model checking | Properties over an explicit abstract model | Model revision, assumptions, tool/version, explored state space, counterexamples |
| Manual/independent review | Authority, semantics, threat model, assurance argument, source fidelity | Reviewer identity, independence basis, scope, checklist/report, findings |
| Operational validation | Migration, cutover, monitoring, restore and external reconciliation | Snapshots, checkpoints, validation report, approval, reconciliation |

A method being listed does not mean it was executed.

## 5. Current gap register

| Gap ID | Description | Severity proposal | Status |
|---|---|---|---|
| TR-G01 | Original normative clauses unavailable for exact clause-to-decision links | Critical | BLOCKED_SOURCE |
| TR-G02 | Clause-to-acceptance-criterion mapping is not item-level | High | BLOCKED_SOURCE |
| TR-G03 | Acceptance criteria lack exact verification method and oracle mapping | High | BLOCKED_SOURCE |
| TR-G04 | Verification-to-evidence artifact mapping is absent | High | NOT_EVALUATED |
| TR-G05 | Evidence evaluator, procedure, policy and independence provenance are not linked | High | BLOCKED_AUTHORITY |
| TR-G06 | Decision approval evidence and accountable authority are unavailable | Critical | BLOCKED_AUTHORITY |
| TR-G07 | Legacy invariant/test IDs have ambiguous namespaces and no verified item mapping | High | AMBIGUOUS |
| TR-G08 | Finding remediation, retest and closure evidence chain is incomplete | High | BLOCKED_SOURCE |
| TR-G09 | IC-03 has a reconstructed draft, but historical source comparison, normative profile decisions, schema, vectors, and approval remain incomplete | Critical | RECONSTRUCTED_DRAFT / BLOCKED_SOURCE |
| TR-G10 | IC-04 has a reconstructed draft, but historical source comparison, profile/key/trust decisions, schemas, tests, and approval remain incomplete | Critical | RECONSTRUCTED_DRAFT / BLOCKED_SOURCE |
| TR-G11 | Independent reviewer and review scope are not established | High | BLOCKED_AUTHORITY |
| TR-G12 | Canonical ID migration and definition compatibility policy are not approved | High | BLOCKED_AUTHORITY |

Severity labels are proposed workstream prioritization, not an accepted organizational risk rating.

## 6. Rules for adding clause-level rows

When source artifacts become available, each row must include:
- stable row ID distinct from the historical source ID;
- exact source artifact ID, revision, location/line/page/message reference;
- exact source state and integrity/provenance evidence;
- exact clause/requirement text or a faithful bounded excerpt;
- decision ID and exact decision revision;
- accountable owner and approving authority (or explicit unresolved state);
- acceptance criterion ID/revision;
- verification method, test case ID/revision, oracle and expected result;
- execution status and run evidence;
- evidence artifact ID/revision and evaluator/procedure/policy;
- finding/remediation/retest links if applicable;
- explicit mapping relationship and confidence/rationale.

Do not fabricate clause IDs or exact text from summary paragraphs.

## 7. Reconstructed contract drafts

Two new working drafts were created from available summaries, explicitly labeled `RECONSTRUCTED_DRAFT`:
- [IC-03 — Canonical Content & Digest Contract](IC-03-canonical-content-digest.md)
- [IC-04 — Cryptographic Trust & Authority Contract](IC-04-cryptographic-trust-authority.md)

These drafts improve standalone specification coverage but do not recover historical source text, resolve governance decisions, or establish approval. Their candidate acceptance criteria are new draft identifiers, not replacements for legacy criteria.

## 8. IC-03 / IC-04 cross-contract audit

[IC-03 / IC-04 Cross-Contract Consistency Audit](IC-03-IC-04-cross-contract-audit.md) records 12 temporary findings covering digest-algorithm ownership, byte framing, signature-to-digest binding, profile taxonomy, temporal policy, evidence appraisal boundaries, identity references, operation recovery, migration lineage, outcome ownership, verifier provenance, and source traceability. The audit is a reconstructed design review only; it is not independent review or approval. No finding is closed.

## 9. Current assessment

- Contract-level map: **PARTIAL**, based on summaries.
- Clause-level traceability: **BLOCKED_SOURCE**.
- Test/evidence execution traceability: **NOT_EVALUATED**.
- Decision authority traceability: **BLOCKED_AUTHORITY**.
- Legacy ID migration: **AMBIGUOUS / BLOCKED**.
- Independent assurance: **NOT PERFORMED**.
- WP-A closure readiness: **NOT READY**.

## 10. Next step

Recover source artifacts and populate the matrix from exact records. Until then, use this document as a gap map only, not as evidence that requirements have been satisfied.


## 11. IC-03 / IC-04 typed interface draft

[Typed Interface Contract Draft](IC-03-IC-04-interface-contracts.md) proposes typed boundaries and field groups for `CanonicalContentResult`, `DigestResult`, `SignedStatement` / `SignatureEvidence`, and `CryptographicVerificationResult`.

| Traceability dimension | Current status |
|---|---|
| Contract/interface design | RECONSTRUCTED_INTERFACE_DRAFT; candidate only |
| Exact historical clauses and legacy ID mapping | BLOCKED_SOURCE / AMBIGUOUS |
| Candidate interface acceptance criteria | Draft-local IF-AC-01–15; not mapped to legacy criteria |
| Machine-readable schemas and byte-level profiles | NOT DEFINED |
| Verification execution and evidence | NOT_EVALUATED |
| Ownership/approval authority | BLOCKED_AUTHORITY |
| Independent review | NOT PERFORMED |

The interface draft is a design artifact, not evidence that any criterion has been satisfied. It does not close the 12 temporary cross-contract findings or authorize implementation.


## 12. IC-03 / IC-04 decision and conflict resolution

[Decision & Conflict Resolution Matrix](IC-03-IC-04-decision-conflict-resolution-matrix.md) maps IC34-XA-F01–F12 against the reconstructed typed-interface draft. It records conceptual coverage, candidate criterion links, unresolved design/governance conflicts and proposed verification packages.

| Dimension | Status |
|---|---|
| Finding-to-interface document mapping | ANALYSIS COMPLETED; assistant-performed only |
| Findings with partial/conceptual draft coverage | 11; not resolved or mitigated |
| Findings without direct draft resolution | F12; BLOCKED_SOURCE |
| Findings closed | 0; all remain OPEN |
| Governance decisions | NOT APPROVED |
| Tests / evidence execution | NOT EXECUTED |
| Independent review | NOT PERFORMED |
| WP-A | OPEN — NOT READY FOR CLOSURE |

The matrix is not a finding-closure record, source reconciliation, approval or implementation authorization.


## 13. Governance decision and ownership traceability checkpoint

[WP-A Governance Decision Package & Unresolved Ownership Register](governance-decision-package-unresolved-ownership-register.md) decomposes ten decision topics into provisional records `WP-A-GD-01–10` and links them to IC34-XA-F01–F12. These are candidate links, not finding resolutions or approved decision mappings.

| Traceability dimension | Status |
|---|---|
| Candidate decision records | 10; RECONSTRUCTED_GOVERNANCE_DECISION_PACKAGE_DRAFT |
| Draft-local ID namespace | WP-A-GD-01–10; provisional, not canonical |
| Accountable owners | 0 confirmed; BLOCKED_AUTHORITY |
| Approvers | 0 confirmed; BLOCKED_AUTHORITY |
| Decision approval | 0 approved |
| Source recovery / legacy mapping | BLOCKED_SOURCE / AMBIGUOUS |
| Normative schema / test / implementation mapping | NOT ESTABLISHED |
| Tests / execution evidence | NOT EXECUTED |
| Independent review | NOT PERFORMED |
| IC34-XA-F01–F12 | 12 OPEN; 0 closed |
| WP-A | OPEN — NOT READY FOR CLOSURE |

The package does not assign people, approve decisions, authorize implementation, close findings or resolve historical traceability gaps.


## 14. Cross-contract ownership and decision conflict audit

[WP-A Cross-Contract Ownership & Decision Conflict Audit](cross-contract-ownership-decision-conflict-audit.md) compares GD-01–10 with the reconstructed IC-03/IC-04 drafts and typed-interface draft. It records eight provisional observations `WPA-OWN-F01–F08` covering digest descriptor/profile ownership, profile vs policy authority, verifier provenance, authorization scope, migration/cutover authority, result-field ownership, signed binding grammar, and missing authoritative sources.

| Traceability dimension | Status |
|---|---|
| GD-01–10 crosswalk | Document comparison completed; assistant-performed only |
| New provisional ownership/conflict observations | 8; WPA-OWN-F01–F08 |
| Authoritative IC-01/02/05/06/07/08/09/10 and IC-R2 source clauses | Not available in inspected WP-A set; BLOCKED_SOURCE |
| Accountable owners / approvers | 0 confirmed; BLOCKED_AUTHORITY |
| New audit findings closed | 0 |
| Existing IC34-XA-F01–F12 | 12 OPEN; 0 closed |
| Tests / schema validation / model checking | NOT EXECUTED |
| Independent review | NOT PERFORMED |
| WP-A | OPEN — NOT READY FOR CLOSURE |

The eight new observations supplement but do not replace or renumber IC34-XA-F01–F12. No source reconciliation, decision approval, implementation authorization or finding closure is implied.


## 15. Source recovery checkpoint SA-19

[SA-19 — Repository Source Recovery Checkpoint](source-recovery-checkpoint-SA-19.md) records the bounded repository search performed on 2026-12-09.

| Traceability dimension | Result |
|---|---|
| Known WP-A files directly fetched | 5 |
| Branches returned by branch search | `main` |
| Repository Code Search index | NOT INDEXED (`is_code_search_indexed: false`); zero-result queries are NON-PROBATIVE |
| Recent commit records returned/inspected | 47; changed-file lists showed Go bootstrap/module files, root README and WP-A governance Markdown only |
| Historical normative source artifacts recovered | 0 |
| Approval / delegation records recovered | 0 |
| Independent review records recovered | 0 |
| Search-index completeness | NOT ESTABLISHED |
| Absence outside inspected repository/search scope | NOT ESTABLISHED |
| Exact clause-to-decision mapping | BLOCKED_SOURCE |
| Approval / authority traceability | BLOCKED_AUTHORITY |
| Legacy ID migration | BLOCKED |
| WP-A | OPEN — NOT READY FOR CLOSURE |

The search log is discovery evidence only. Repository Code Search is not indexed, so zero-result searches provide no evidence of absence. The 47 returned commit records are a bounded search result, not a guaranteed complete history or deleted-file audit. No source absence outside the inspected scope is established. No historical IDs were remapped, no candidate decisions were approved, and no findings were closed.


## 16. Source recovery checkpoint SA-20

[SA-20 — Repository Source Recovery Checkpoint](source-recovery-checkpoint-SA-20.md) adds current-tree and conversation-context evidence. The recursive `main` tree response was not truncated and contained no path-level original IC-01/02/05–10 contracts, IC-R2-001–008 source bundle, CONS-DEC records, authority register, or independent-review records. Tag matching refs returned an empty array. REST commit-list pagination returned 53 records on page 1 and 0 on page 2; this is distinct from the 47-record commit-search result in SA-19, and SA-20 does not claim all 53 commit diffs were inspected. Targeted prior-conversation retrieval returned summaries, not original source artifacts. Fork enumeration was not completed. These observations do not establish global absence. Clause-level traceability remains BLOCKED_SOURCE; authority traceability remains BLOCKED_AUTHORITY; WP-A remains OPEN — NOT READY FOR CLOSURE.
