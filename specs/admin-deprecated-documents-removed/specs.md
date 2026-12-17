# Feature: As an admin, I want deprecated documents removed from active Astra selections and moved to an archive folder so that superseded content is not used as context
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Documents in the golden repository carry a status. A document whose status is **deprecated** has been superseded by newer content and must no longer influence generated artifacts. This feature removes deprecated documents from every active Astra selection and moves them into an archive folder, so superseded content is not used as context when Astra generates BRDs, specs, backlogs or other artifacts.

Expected outcomes:
- A deprecated document is never offered in an active Astra selection.
- A deprecated document is stored in the archive folder, not in its active folder.
- A deprecated document that was already selected is dropped from the active selection when its status changes to deprecated.
- A document that is not deprecated stays where it is and remains selectable.

This specification covers one work-item group (US AF-143) of the Cash Intelligence Astra/Golden Repo governance work. It is a repository-governance capability, not a Cash Intelligence runtime feature of the product described in `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`.

## Scope

**In scope**
- Detecting documents in the golden repository whose status is deprecated.
- Removing those documents from active Astra selections, both from the set of selectable documents and from any selection that already contains them.
- Moving those documents to an archive folder.
- Leaving non-deprecated documents in their current folder and selectable.

**Out of scope**
- Labelling document bodies with their status, and tracing facts to registered sources. These are covered by separate backlog items (stated in the user story).
- TDD test artifacts and product delivery timelines or sprint calendars (generation non-goals).
- Changes to the document status model itself (which statuses exist, who may set them). The source mentions only the status "deprecated" and that documents "carry a status" (see Open Questions).
- Any change to Cash Intelligence runtime services, schemas, or APIs. No Cash Intelligence API or database object is changed by this feature.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: not provided in the job settings. Heuristic application-type hint is "unknown" and is not treated as evidence.
- The capability operates on the golden repository (documents with front matter such as `status`, `content_state`, `source_of_truth`, per the document headers in the Golden Repo) and on Astra's file selection, which `docs/minimum-brd-context-pack.md` describes as "explicit Astra file selection".
- Platform details for Astra's selection mechanism (UI, API, storage) are not stated in the source; see Open Questions.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Admin | User story: "As an admin, I want deprecated documents removed from active Astra selections and moved to an archive folder" | Beneficiary and initiator of the capability. |
| Golden Repo Administrator | `golden-repo-charter.md` and `repo-manifest.yaml` (`owner_role: Golden Repo Administrator`) | Owner role for golden repo governance. Relationship to "admin" in the user story is not stated. |
| System | Implied by "Detect documents whose status is deprecated" | Performs detection, removal and move, unless a manual trigger is chosen (see Open Questions). |

Permission details (who may mark a document deprecated, who may trigger or reverse the archive move) are not stated. Recorded under Open Questions.

## Feature Development Intent

This is feature-development work that governs the context supplied to Astra. The Golden Repo charter states the purpose: maintain reviewed, retrievable context so that Astra and delivery teams generate consistent artifacts, with "active guidance … focused, retrieval-friendly, non-duplicative and non-contradictory" (`global/00-control-plane/golden-repo-charter.md`). Superseded documents that remain selectable contradict that intent.

Behavior to be built:
1. Detection of documents whose status is deprecated.
2. Removal of those documents from active Astra selections.
3. Relocation of those documents to an archive folder.

Delivered outcome: superseded content is never used as context for generated artifacts.

The charter also states "Paths stay stable once selected in Astra." Moving a deprecated document changes its path. The interaction between that rule and the archive move is not resolved in the source (see Open Questions).

## UI Design & Interaction Contract

The source defines no screens, layouts, or interaction flows for this feature. The only source-supported UI-adjacent statements are:
- Deprecated documents are **not offered** in active Astra selections (Acceptance Criterion 1).
- A previously selected deprecated document is **removed** from the active selection (Acceptance Criterion 3).

If any Astra selection screen or message is introduced, the following Golden Repo conventions from `global/03-engineering-architecture/prism-naming-and-casing.md` apply:
- Labels, headings, buttons, messages, tooltips and descriptions use sentence case (for example "Archive folder", not "Archive Folder").
- No trailing colons on form labels; no terminal period on labels, buttons, badges or single-phrase helper text.
- Messages and errors say how to fix the problem.
- Numerals are used for countable items (for example "3 documents").

Whether the admin is shown a notification, confirmation, or list of removed/archived documents is not stated (see Open Questions). No screens are invented here.

## API Contract

No API operations, endpoints, request/response schemas, errors, idempotency rules, or integration behavior are stated for this feature in the source. The Golden Repo API contract (`ci-service-api.openapi.yaml`) belongs to the Cash Intelligence service and does not cover Astra document selection or archiving, so it does not apply here.

The interface through which Astra lists selectable documents, stores selections, and moves documents is therefore an Open Question. No endpoints are defined by this specification.

## Business Logic & Rules

| ID | Rule | Source |
|---|---|---|
| BR-1 | A document whose status is deprecated is not offered in active Astra selections. | AC 1 |
| BR-2 | A document whose status is deprecated is moved to the archive folder. | AC 2 |
| BR-3 | When a previously selected document's status changes to deprecated, it is removed from the active selection. | AC 3 |
| BR-4 | A document whose status is not deprecated stays in its current folder and remains selectable. | AC 4 |
| BR-5 | A deprecated document is one that "has been superseded by newer content and should no longer influence generated artifacts." | Story description |
| BR-6 | Document status values are not limited to "deprecated". The Golden Repo front matter uses `status` values such as `draft` and `approved`. Only `deprecated` triggers this feature. | Golden Repo front matter; story AC 4 |

Related Golden Repo rules that apply:
- Selected files must be vectorised and not stale before generation (`docs/minimum-brd-context-pack.md`, "Before generation, verify every selected file is vectorised and not stale"). Removing a document from selection is consistent with this; the effect on its vectorised copy is not stated (see Open Questions).
- Golden repo content is non-contradictory and non-duplicative (`global/00-control-plane/golden-repo-charter.md`, item 5), which motivates excluding superseded content.

State transitions are limited to those stated: status becomes deprecated, selection membership ends, document location changes to the archive folder. The reverse transition (un-deprecating) is not stated.

## Data Model & Validation

Only the following data elements are supported by the source:

| Element | Description | Source |
|---|---|---|
| Document status | A status carried by each golden repository document; the value "deprecated" is the trigger. | Story description |
| Active Astra selection | The set of documents selected for use as Astra context. | Story description |
| Archive folder | The location where deprecated documents are stored. | Story description |

Validation expectations derived from the acceptance criteria:
- Membership: after processing, no deprecated document is a member of any active selection.
- Location: after processing, every deprecated document resides in the archive folder.
- Non-interference: documents with any other status are unchanged in location and selectability.

No new fields, identifiers, or retention periods are defined. The archive folder's name and path, and retention of archived documents, are not stated (see Open Questions). The Golden Repo document front matter fields (for example `status`, `content_state`, `last_updated`, `review_due`) exist but the source does not say whether this feature reads or updates any of them other than `status`.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The system shall treat a document as deprecated when its status is deprecated. | Story description; AC 1, AC 2 |
| FR-2 | The system shall not offer a deprecated document in active Astra selections. | AC 1 |
| FR-3 | The system shall move a deprecated document to the archive folder. | AC 2 |
| FR-4 | When a document that is currently part of an active selection changes status to deprecated, the system shall remove it from that active selection. | AC 3 |
| FR-5 | The system shall leave a document whose status is not deprecated in its current folder. | AC 4 |
| FR-6 | The system shall keep a document whose status is not deprecated selectable. | AC 4 |
| FR-7 | The system shall not use a deprecated document as context for generated artifacts. | Story title; Story description (desired state) |

Requirements on detection timing, notification, auditability, and reversal are not stated and are recorded under Open Questions rather than invented.

## Non-Functional Requirements

The source states no performance, availability, or capacity targets for this feature. The following source-supported constraints apply:

- **Auditability.** The Golden Repo charter requires that content be reviewed and traceable, and the architecture requires admin writes to be audited (`audit-and-security.md`, for Cash Intelligence admin writes). Whether archive moves must be audited is not stated for this feature (see Open Questions).
- **No sensitive data in context.** The charter prohibits secrets, credentials, uncontrolled production data and personal data in Golden Repo content (`golden-repo-charter.md`, item 4). Archiving must not copy document content to any location outside the repository's governed storage. (Derived from the charter; not an explicit statement about archiving.)
- **Compliance review.** Some Golden Repo files (for example `audit-and-security.md`) carry a "Legal review required" note. The source does not state whether archiving such documents has special handling; see Open Questions.
- **Naming and copy conventions** in `prism-naming-and-casing.md` apply to any user-visible text.

## Applicable Engineering Guidance

Non-normative engineering guidance from the selected Golden Repo; none of it is promoted to a requirement.

- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` (non-normative): all content is draft until an owner approves it; active guidance should be focused, retrieval-friendly, non-duplicative and non-contradictory; paths stay stable once selected in Astra.
- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md` (non-normative): selected files should be vectorised and not stale before generation.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (non-normative): sentence-case copy for any user-facing labels and messages.
- `cash-intelligence-golden-repo/repo-manifest.yaml` (non-normative): identifies the golden repo, its owner role, and `astra.yaml` as the selection configuration file.
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (non-normative): the Golden Repo is v0.1 and mostly draft; documents carry `status` values such as `draft` and `approved`.

## Acceptance Scenarios

**Scenario 1: Deprecated document is not offered for selection** (AC 1)
- Given a golden repository document whose status is deprecated
- When an admin opens or lists the documents available for an active Astra selection
- Then the deprecated document is not offered.

**Scenario 2: Deprecated document is moved to the archive folder** (AC 2)
- Given a golden repository document whose status is deprecated
- When the deprecated status is processed
- Then the document is stored in the archive folder.

**Scenario 3: Previously selected document is removed when it becomes deprecated** (AC 3)
- Given a document that is part of an active Astra selection
- When its status changes to deprecated
- Then the document is removed from the active selection.

**Scenario 4: Non-deprecated document is unaffected** (AC 4)
- Given a golden repository document whose status is not deprecated (for example `draft` or `approved`)
- When deprecated documents are processed
- Then the document stays in its current folder and remains selectable.

**Scenario 5: Mixed selection** (AC 3 and AC 4 combined)
- Given an active selection containing one document that becomes deprecated and one that does not
- When the status change is processed
- Then only the deprecated document is removed from the selection, and the other document remains selected and in place.

**Scenario 6: Deprecated content is not used as context** (story outcome)
- Given a deprecated document that was archived and removed from selections
- When an artifact is generated from the active selection
- Then the deprecated document is not among the context documents used.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-143 | FR-1 Detect deprecated documents | Story description (Key functionality 1) | Scenarios 1, 2, 3 |
| US AF-143 | FR-2 Do not offer deprecated documents in active selections | AC 1: A document whose status is deprecated is not offered in active Astra selections. | Scenario 1 |
| US AF-143 | FR-3 Move deprecated documents to the archive folder | AC 2: A document whose status is deprecated is moved to the archive folder. | Scenario 2 |
| US AF-143 | FR-4 Remove a newly deprecated document from an active selection | AC 3: A deprecated document that was previously selected is removed from the active selection when its status changes to deprecated. | Scenarios 3, 5 |
| US AF-143 | FR-5 Keep non-deprecated documents in place | AC 4: A document whose status is not deprecated stays in its current folder and remains selectable. | Scenarios 4, 5 |
| US AF-143 | FR-6 Keep non-deprecated documents selectable | AC 4 | Scenarios 4, 5 |
| US AF-143 | FR-7 Do not use deprecated documents as context | Story title; Desired state | Scenario 6 |

## Open Questions

1. **Status model.** Which statuses exist for golden repository documents, who sets them, and is "deprecated" set manually, by a front matter field such as `status: deprecated`, or by another mechanism? The Golden Repo front matter shows `draft` and `approved`, but `deprecated` is not defined there.
2. **Detection trigger.** Does detection run on status change, on a schedule, on repository sync, or on demand by the admin? The story says "Detect documents whose status is deprecated" without a trigger.
3. **Archive folder location and naming.** What is the archive folder's path and structure (single folder, mirrored hierarchy, per-project)? Is its name fixed or configurable?
4. **Path stability.** The charter states "Paths stay stable once selected in Astra." How is that rule reconciled with moving a document to a new path? Are references from other documents or `astra.yaml` updated?
5. **Selection mechanism.** What is an "active Astra selection" in implementation terms (stored selection list, `astra.yaml`, UI state), and which interface performs the removal? No API or screen is defined in the source.
6. **Vectorised copies.** Are vectorised or indexed copies of an archived document removed, retained, or marked? The pack requires selected files to be vectorised and not stale.
7. **Reversibility.** Can a document be restored from the archive, for example if it was deprecated in error? Who may do so, and does restoring re-add it to previous selections?
8. **Cross-references.** What happens to other documents that cite a deprecated document in `source_refs` or by path?
9. **Notification and audit.** Is the admin notified of removals and moves, and is each move recorded (actor, time, document, previous path)? The source states no audit requirement for this feature.
10. **Permissions.** Which role may mark documents deprecated and which may trigger or override archiving? Is "admin" in the story the same as the Golden Repo Administrator owner role?
11. **Partially affected selections.** If removing a deprecated document leaves a selection empty or below a required minimum context pack, how should the system behave?
12. **Legal-review documents.** Do files flagged "Legal review required" need special handling when archived?
13. **Boundary with sibling items.** The story defers body status labelling and source tracing to separate items. How are the inputs (status values) shared between those items and this one?

## Source References

- Feature ID / reference: 10756
- User story: US AF-143, "As an admin, I want deprecated documents removed from active Astra selections and moved to an archive folder so that superseded content is not used as context" (acceptance criteria AC 1 to AC 4; description; key functionality; out of scope)
- BRD references: none provided in SOURCE CONTEXT.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` (purpose, content rules, path stability)
  - `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md` (explicit Astra file selection; vectorised, not stale)
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (document status values, v0.1 draft state)
  - `cash-intelligence-golden-repo/repo-manifest.yaml` (golden repo identity, owner role, `astra.yaml`)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence-case copy conventions for any user-visible text)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (considered for audit and Legal-review notes; applies to Cash Intelligence, referenced only as context for the audit and compliance open questions)
- Golden Repo files considered and not applied: `automation-cash-intelligence/*` requirement registers, `ddl-deviations.md`, `freshness-options.md`, `extension-points.md`, `code-repo-baseline.md`, `harness-intent.md`, `architecture-overview.md`, `ci-service-api.openapi.yaml`. These describe Cash Intelligence runtime behavior and do not govern Astra document archiving.