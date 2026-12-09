# WP-A-R2-R3 — Source Artifact Register

> **Status:** Draft working register. WP-A remains **OPEN**. This register records what is and is not available; it does not recreate missing historical source records.

- Recorded: 2026-12-07
- Repository: `HoTienQuoc/golang_chatgpt_course`
- Workstream: WP-A — Identity, Revision, Content & Digest Contract Closure Review
- Register version: 0.1
- Authority: project conversation summaries and the repository snapshot inspected on 2026-12-07
- Source provenance: **SUMMARY_ONLY** unless an artifact is explicitly marked otherwise

## 1. Purpose

Establish a conservative inventory for the historical WP-A work products so that later reconstruction, ID migration, and traceability do not silently convert summaries into original specifications.

This register distinguishes:
- existence of a summary in conversation context;
- existence of an authoritative original artifact;
- provenance and revision verification;
- permission to use an item as normative input.

A summary is useful for navigation and recovery, but is not sufficient evidence for exact clause wording, test definitions, approval, or canonical status.

## 2. Source-state vocabulary

| State | Meaning | Permitted use |
|---|---|---|
| `SOURCE_NOT_AVAILABLE` | No authoritative source artifact is currently available in the inspected scope | Record the gap; do not reconstruct as original |
| `SUMMARY_ONLY` | A summary or paraphrase exists, but the original artifact is unavailable | Planning and recovery only |
| `AMBIGUOUS` | Multiple interpretations, namespaces, revisions, or mappings remain plausible | Preserve alternatives; block canonical mapping |
| `RECONSTRUCTED_DRAFT` | New text reconstructed from summaries or partial evidence | Candidate proposal only; never label historical original |
| `SOURCE_VERIFIED` | Exact source artifact, provenance, revision, and relevant integrity metadata have been checked | Eligible for controlled reconciliation, not automatically approved |

These are WP-A working labels, not standardized external statuses.

## 3. Source inventory

| Source ID | Artifact family | Known material | Current source state | Blocking issue |
|---|---|---|---|---|
| SA-01 | WP-A Parts 1–10 | Detailed conversation summaries | SUMMARY_ONLY | Original part-by-part source records unavailable |
| SA-02 | D-01–D-15 | Recommendation summaries | SUMMARY_ONLY | Exact decision records, rationale, and approval evidence unavailable |
| SA-03 | IC-01–IC-10 historical source family | Partial contract descriptions | SUMMARY_ONLY | Original contract source records unavailable; reconstructed drafts are tracked separately as SA-12 and SA-13 |
| SA-04 | IC-R2-001–IC-R2-008 | Candidate contract summaries | SUMMARY_ONLY | Full clauses, schemas, revision history, and acceptance records unavailable |
| SA-05 | CONS-DEC-01–CONS-DEC-12 | Analysis summaries | SUMMARY_ONLY | Exact source records for CONS-DEC-01–06 missing; 07–12 remain recommendations |
| SA-06 | Invariants | Historical ID families and ranges | AMBIGUOUS | Full invariant statements and stable namespace mapping unavailable |
| SA-07 | Acceptance criteria | Partial descriptions and category summaries | SUMMARY_ONLY | Exact criteria, scope, and expected results unavailable |
| SA-08 | Test cases | Test family names/ranges and scenario summaries | AMBIGUOUS | Exact setup, action, oracle, expected result, and execution evidence unavailable |
| SA-09 | Findings | Temporary finding families and summaries | SUMMARY_ONLY | Original finding records, severity rationale, owner, remediation, and closure evidence unavailable |
| SA-10 | Approval and authority records | No verified records in inspected material | SOURCE_NOT_AVAILABLE | Approvers, delegated authority, decision scope, and approval evidence not established |
| SA-11 | Independent review records | No verified records in inspected material | SOURCE_NOT_AVAILABLE | Reviewer, independence basis, review scope, and report not established |
| SA-12 | IC-03 reconstructed contract draft | New draft derived from Parts 1–4, D-03/D-04 and IC-R2-008 summaries | RECONSTRUCTED_DRAFT | Not historical source; needs source comparison, decisions, schema, vectors, tests, and approval |
| SA-13 | IC-04 reconstructed contract draft | New draft derived from Parts 5–7, D-05/D-06 and IC-R2-008 summaries | RECONSTRUCTED_DRAFT | Not historical source; needs source comparison, profiles, schemas, tests, review, and approval |
| SA-14 | IC-03/IC-04 cross-contract consistency audit | New audit comparing current reconstructed drafts with available WP-A contract summaries | RECONSTRUCTED_AUDIT_DRAFT | Assistant-performed design inspection only; not independent review, historical source, test evidence, or approval |
| SA-15 | IC-03/IC-04 typed interface contract draft | New candidate field groups, typed refs, outcome semantics, security controls and test plan for four interface objects | RECONSTRUCTED_INTERFACE_DRAFT | Derived from reconstructed drafts and summaries; not historical source, schema, approval, implementation, test evidence or independent review |
| SA-16 | IC-03/IC-04 decision and conflict resolution matrix | Document-level mapping of 12 temporary audit findings to typed-interface draft coverage, unresolved conflicts and proposed evidence packages | RECONSTRUCTED_DECISION_MATRIX_DRAFT | Assistant analysis only; not independent review, governance decision, historical source reconciliation, finding closure, test evidence or approval |
| SA-17 | WP-A governance decision package and unresolved ownership register | Ten provisional decision candidates decomposed from SA-16; includes options, trade-offs, candidate semantic owners, required authority and evidence gates | RECONSTRUCTED_GOVERNANCE_DECISION_PACKAGE_DRAFT | Draft-local IDs WP-A-GD-01–10 only; no owners/approvers appointed, no decisions approved, no source recovery, implementation, tests or independent review |
| SA-18 | WP-A cross-contract ownership and decision conflict audit | Document comparison of GD-01–10 against reconstructed IC-03/IC-04 and typed-interface drafts; records eight provisional ownership/semantic-boundary findings | RECONSTRUCTED_OWNERSHIP_CONFLICT_AUDIT_DRAFT | Assistant-performed bounded audit only; authoritative IC-01/02/05/06/07/08/09/10 and IC-R2 source clauses unavailable in inspected set; no independent review, approval, tests or finding closure |
| SA-19 | Repository source-recovery checkpoint | Bounded GitHub file/code search, branch pagination, direct file fetches and inspection of all 47 commit records returned by repository commit search; records unavailable Code Search index, commit-path observations and scope limitations | REPOSITORY_SOURCE_RECOVERY_LOG | Repository Code Search is NOT INDEXED, so zero-result searches are NON-PROBATIVE; no historical source or authority record appeared in the 47 returned commit diffs; complete history, tags, forks, deleted refs and absence outside inspected scope are NOT ESTABLISHED; no ID mapping, approval or closure |

### 3.1 Repository inspection evidence

The default branch `main` was inspected on 2026-12-07. At that time, the tracked tree contained:
- `README.md`
- `go.mod`
- `main.go`
- `docs/governance/wp-a/README.md`

The repository was **not empty**: it already contained the Go module files. The governance documentation area had not previously been populated before the documentation bootstrap. The WP-A README is a conversation-derived archive, not a recovered original source bundle.

No claim is made that the originating conversation export, external backups, or user-held files do not exist. The search scope is limited to material accessible and inspected in this work session.

## 4. Historical ID families requiring preservation

The following labels are known from conversation summaries. Their full item-level content and one-to-one identity are not verified.

| Legacy family | Intended subject according to summary | Reconciliation status |
|---|---|---|
| `IC03-R2-I01–20` / `IC03-R2-T01–20` | Commit/event/recovery; associated in summary with IC-R2-003 | AMBIGUOUS |
| `IC05-R2-I01–28` / `IC05-R2-T01–25` | Evidence/assurance; associated in summary with IC-R2-005 | AMBIGUOUS |
| `IC06-R2-I01–30` / `IC06-R2-T01–30` | Dependency graph; associated in summary with IC-R2-006 | AMBIGUOUS |
| `IC07-R2-I01–35` / `IC07-R2-T01–35` | Migration; associated in summary with IC-R2-007 | AMBIGUOUS |
| `IC08-R2-I01–35` / `IC08-R2-T01–30` | Cryptographic integration; associated in summary with IC-R2-008 | AMBIGUOUS |
| `TIME-I01–25` / `TIME-T01–24` | Temporal field semantics | SUMMARY_ONLY |
| `REF-N01–30` / `REF-C01–26` | Typed reference requirements/tests | SUMMARY_ONLY |
| `OUT-N01–12` / `OUT-C01–18` | Common outcome envelope requirements/tests | SUMMARY_ONLY |

**Rule:** do not rename, delete, reuse, or assign canonical replacements to these IDs until exact source records are recovered and compared. A family-level association is not a verified item-level mapping.

## 5. Finding families

Temporary finding families known from summaries include:
- `IC-R2-003-F01–F10` through `IC-R2-008-F01–F12`;
- `IC-REF-01–14`;
- `WPA-GR-01–10`;
- `WPA4-01–10`;
- `WPA6-F01–F10`, `WPA7-F01–F10`, `WPA8-F01–F10`, `WPA9-F01–F10`;
- `R3-F01–F10`;
- `CONS-F07–F12`.

These are working labels from analysis summaries. They are not confirmed QA-system IDs and must not be presented as formally accepted findings.

## 6. Recovery and reconciliation procedure

For every recovered artifact:

1. **Acquire** the original file/export or exact message record without altering it.
2. **Record provenance:** origin, capture method, source owner, acquisition time, original path/message reference, and available revision metadata.
3. **Verify integrity:** record a cryptographic digest of the acquired bytes and the algorithm/tool used. A digest proves byte consistency after acquisition, not source authenticity by itself.
4. **Extract** exact text while preserving headings, IDs, tables, code, and ordering.
5. **Compare** against conversation summaries and other revisions; record omissions, conflicts, and duplicates.
6. **Assign source state** and document why.
7. **Build explicit mappings** from source artifact/item IDs to candidate canonical IDs; never infer one-to-one identity from similar wording alone.
8. **Review** ambiguous or conflicting mappings.
9. **Obtain explicit governance approval** before canonicalization or implementation.

## 7. Reconstructed material rules

If source recovery is impossible but project continuity requires a new specification:
- create a new artifact with a new candidate ID;
- label it `RECONSTRUCTED_DRAFT`;
- list the summaries and assumptions used;
- record missing details and confidence limitations;
- do not backdate it or claim it is the original;
- do not reuse a historical ID;
- keep it outside canonical approved specifications until approved.

## 8. Exit criteria for R3 source reconciliation

R3 source reconciliation cannot be marked complete until:
- every known artifact family has an identified source or an explicit approved disposition as unrecoverable;
- exact legacy IDs and item-level records are inventoried;
- duplicate/collision analysis is documented;
- provenance and revision metadata are captured where available;
- mappings preserve one-to-one, one-to-many, many-to-one, and unresolved relationships explicitly;
- approval and authority records are linked to exact decision revisions;
- unresolved source gaps remain visible and are accepted by the proper authority if closure is sought.

## 9. Current disposition

- Source recovery: **BLOCKED** for authoritative historical records.
- Exact clause reconstruction: **BLOCKED**.
- Legacy ID migration: **BLOCKED**.
- Clause-level traceability: **BLOCKED**.
- Conversation summaries: usable as **SUMMARY_ONLY** planning material.
- IC-03/IC-04 cross-contract audit: **RECONSTRUCTED_AUDIT_DRAFT**; 12 temporary findings; no findings closed.
- WP-A: **OPEN**.
- No tests, schema validation, independent review, canonicalization, or implementation are claimed by this register.

## 10. Next actionable input

The highest-value next input is an export or file bundle containing the original WP-A parts, decision records, contract clauses, invariant/acceptance/test lists, findings, and approval records. Once available, reconcile it against this register rather than replacing the register from memory.


## 11. Typed interface draft checkpoint

[IC-03 / IC-04 Typed Interface Contract Draft](IC-03-IC-04-interface-contracts.md) is registered as SA-15 with state `RECONSTRUCTED_INTERFACE_DRAFT`. Its field groups and local candidate criteria are not schemas or recovered historical requirements. Historical mapping remains BLOCKED_SOURCE; approval and authority remain BLOCKED_AUTHORITY; no tests or independent review are claimed.


## 12. IC-03 / IC-04 decision and conflict matrix

[IC-03 / IC-04 Decision & Conflict Resolution Matrix](IC-03-IC-04-decision-conflict-resolution-matrix.md) is registered as SA-16 with state RECONSTRUCTED_DECISION_MATRIX_DRAFT. It maps the 12 temporary audit findings to draft-interface coverage, candidate IF-AC references, unresolved conflicts and proposed evidence packages. It is assistant-performed document analysis only; all 12 findings remain OPEN, historical traceability remains BLOCKED_SOURCE, approval remains BLOCKED_AUTHORITY, and no tests or independent review are claimed.


## 13. Governance decision package checkpoint

[WP-A Governance Decision Package & Unresolved Ownership Register](governance-decision-package-unresolved-ownership-register.md) is registered as SA-17 with state `RECONSTRUCTED_GOVERNANCE_DECISION_PACKAGE_DRAFT`. It decomposes ten cross-contract decision topics into options, recommendations, trade-offs, candidate semantic ownership, required accountable/approval roles, dependencies and evidence gates. `WP-A-GD-01–10` are provisional draft-local IDs only; no canonical mapping is authorized. All owners and approvers remain unappointed/unverified, all ten decisions remain unapproved, and WP-A remains OPEN.


## 14. Cross-contract ownership and conflict audit checkpoint

[WP-A Cross-Contract Ownership & Decision Conflict Audit](cross-contract-ownership-decision-conflict-audit.md) is registered as SA-18 with state `RECONSTRUCTED_OWNERSHIP_CONFLICT_AUDIT_DRAFT`. It compares the ten provisional GD records against reconstructed IC-03/IC-04 and typed-interface documents, recording eight provisional findings `WPA-OWN-F01–F08`. The audit is bounded to the inspected repository artifacts; authoritative IC-01/02/05/06/07/08/09/10 and IC-R2 source clauses were not available in the inspected set. All eight new observations are OPEN, all existing IC34-XA-F01–F12 remain OPEN, owners/approvers are unconfirmed, and no tests or independent review are claimed.


## 15. Repository source-recovery checkpoint

[SA-19 — Repository Source Recovery Checkpoint](source-recovery-checkpoint-SA-19.md) records the bounded repository search performed on 2026-12-09. Five known WP-A files were fetched; branch pagination returned only `main`; repository metadata reports `is_code_search_indexed: false`, making zero-result file/code searches non-probative; all 47 commit records returned by repository commit search and their changed-file lists were inspected, showing Go bootstrap/module files, root README and WP-A governance Markdown but no original IC-01–IC-10 / IC-R2 source bundle or authority register in those returned diffs. This is a search log only: it does not prove absence outside the inspected scope or establish full code-search index coverage. No historical source, approval, delegation or independent-review record was recovered. Legacy mapping remains BLOCKED; WP-A remains OPEN.


## 16. Repository and conversation source-recovery checkpoint SA-20

[SA-20 — Repository Source Recovery Checkpoint](source-recovery-checkpoint-SA-20.md) records a non-truncated recursive tree enumeration of current `main`, an empty Git tag matching-ref result, REST commit-list pagination (53 records on page 1 and 0 on page 2), and targeted prior-conversation context retrieval. This corrects the scope distinction in SA-19: 47 was the earlier commit-search result, whereas 53 is the separate REST commit-list result; SA-20 does not claim all 53 commit diffs were inspected. The current tracked tree contains reconstructed IC-03/IC-04 drafts and governance analyses, but no standalone original IC-01/02/05–10 or IC-R2-001–008 source bundle, CONS-DEC records, approval/delegation register, or independent-review records by path. Conversation-context retrieval returned summaries only. Repository metadata reports `forks_count=0`, but the forks collection was not enumerated. All findings and governance candidates retain their prior open/unapproved status; WP-A remains OPEN.
