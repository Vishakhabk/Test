# Feature: As a user, I want draft, deprecated and example documents to carry a status label in their body so that Astra can tell their status from the retrieved content
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Astra, the AI assistant that generates SDLC artifacts from the Golden Repo, retrieves **document content, not document metadata**. A document status that lives only in metadata (for example a front-matter `status: draft` field) is therefore invisible to generation, and Astra could treat draft, deprecated or example material as authoritative.

This feature requires that every Golden Repo document whose status is **draft**, **deprecated** or **example** carry a visible status label **inside the document body**, so the label is returned with the retrieved content and Astra can tell the document's status from the content alone. Documents with any other status receive no label.

Expected outcome: Astra, reading only retrieved body text, can recognise that a document is a draft, deprecated or an example, and can weigh or exclude it accordingly.

## Scope

**In scope**
- Adding a status label to the body text of Golden Repo documents with status draft, deprecated or example (US AF-144).
- Keeping the label within the content that Astra retrieves, so it is returned on retrieval.
- Ensuring documents that are not draft, deprecated or example carry no status label.

**Out of scope**
- Moving deprecated documents to an archive folder (covered by a separate item, per the user story).
- Tracing facts to registered sources (covered by a separate item, per the user story).
- Changing how Astra weighs, filters or ranks labelled documents (not stated in the source; see Open Questions).
- Any change to Cash Intelligence product behaviour, pages, APIs or data.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification were supplied for this feature; the application-type hint in the source context is "unknown" and is not treated as evidence. The delivery order is not stated; see Open Questions.
- The work applies to the Golden Repository content (Markdown documents) and the retrieval path that supplies that content to Astra, not to a Cash Intelligence runtime component.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| User (document author / maintainer) | User story: "As a user, I want…" | Adds or maintains the status label in document bodies |
| Astra | User story | Consumes retrieved document content and reads the label from it |
| Golden Repo Administrator | `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` (owner role) | Accountable owner of Golden Repo content; any permission to approve or change status is not stated, see Open Questions |

Permissions to set or change a document's status, and to add or remove its label, are not defined in the source and are listed under Open Questions.

## Feature Development Intent

This is feature-development work on Golden Repo content conventions and retrieval grounding. The behaviour to build is: for each document whose status is draft, deprecated or example, the body text contains a label naming that status. The delivered outcome is that a retrieval of the document's content always includes its status for those three statuses, and never includes a status label for any other document.

The Golden Repo charter states that "All content is `draft` until an accountable owner approves it" and that "Active guidance is focused, retrieval-friendly, non-duplicative and non-contradictory" (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`). Several current documents are `status: draft` in their front matter and several approved-design documents already open with a body blockquote naming their status (for example the "Approved architecture" blockquote in `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`). This feature extends that body-text pattern to draft, deprecated and example documents. Exact label wording is not specified and is an Open Question.

## UI Design & Interaction Contract

The source defines no screens, navigation, accessibility or interaction behaviour for this feature. The label is body text in Markdown documents, not a UI element.

Where the label text is authored as ordinary language, the Prism naming and casing rule applies: labels, headings and messages are sentence case, with only the first word and proper nouns capitalised (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). Whether this rule governs the status label wording is not confirmed by the source; see Open Questions. No other UI requirement is stated.

## API Contract

No API operation, endpoint, schema, job, queue or integration is stated for this feature. Astra's retrieval interface is not described in the source beyond "Astra retrieves document content and not document metadata". No contract is defined here; see Open Questions.

## Business Logic & Rules

- **BR-1:** A document with **draft** status has a label in its body identifying it as draft.
- **BR-2:** A document with **deprecated** status has a label in its body identifying it as deprecated.
- **BR-3:** An **example** document has a label in its body identifying it as an example.
- **BR-4:** The label is part of the document body text, so it is returned whenever Astra retrieves the document content.
- **BR-5:** A document that is not draft, deprecated or example receives no status label.
- **BR-6 (context):** Status held only in metadata is invisible to generation, so metadata alone does not satisfy BR-1 to BR-3.
- **BR-7 (Golden Repo rule, non-feature-specific):** Active guidance must not contradict itself and unknowns stay Open Questions; a label must not promote draft content to an authoritative requirement (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`).

State transitions (for example draft to approved, or approved to deprecated) and the obligation to add or remove a label on a transition are not stated in the source; see Open Questions.

## Data Model & Validation

- **Document status:** a document property with at least the values draft, deprecated and example, plus other values (for example approved) that receive no label. The Golden Repo front-matter `status` field exists in current documents (for example `status: draft`, `status: approved`), but the full allowed value set and whether `example` is a status value or a document type are not stated.
- **Status label:** text within the document body, not metadata.
- **Validation:**
  - V-1: A document whose status is draft, deprecated or example contains a status label in its body.
  - V-2: The label identifies the correct status (a draft document is not labelled deprecated).
  - V-3: A document with any other status contains no status label.
  - V-4: The label is present in the content returned on retrieval, not only in the stored file's metadata.

No further fields, retention or reference-data requirements are stated.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The body of a draft-status document shall contain a label identifying it as draft. | AF-144 AC1 |
| FR-2 | The body of a deprecated-status document shall contain a label identifying it as deprecated. | AF-144 AC2 |
| FR-3 | The body of an example document shall contain a label identifying it as an example. | AF-144 AC3 |
| FR-4 | The status label shall be part of the document body text and shall be returned when Astra retrieves the document content. | AF-144 AC4 |
| FR-5 | A document that is not draft, deprecated or example shall not receive a status label. | AF-144 AC5 |
| FR-6 | A status held only in metadata shall not be treated as satisfying FR-1 to FR-3. | AF-144 context |

## Non-Functional Requirements

- **Retrievability:** The label must survive the retrieval path that returns document content, so it appears in what Astra receives. Any content chunking, truncation or summarisation that could drop the label is not described in the source (see Open Questions). The Golden Repo charter requires retrieval-friendly content (`golden-repo-charter.md`).
- **Consistency:** The same status must not be expressed contradictorily between body label and other status indicators, consistent with the charter's "non-contradictory" principle.
- **Maintainability:** Paths stay stable once selected in Astra (charter); adding a label must not change a document's path.
- No performance, accessibility, security, compliance or observability targets are stated for this feature. The source states no numeric targets.

## Applicable Engineering Guidance

Non-normative engineering guidance, listed for context only and not promoted to requirements:

- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`: non-normative guidance that content is `draft` until an accountable owner approves it, that unknowns remain Open Questions, and that active guidance is retrieval-friendly and non-contradictory.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: non-normative guidance that ordinary-language text such as labels, headings and messages uses sentence case.
- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`: non-normative guidance that selected files must be vectorised and not stale before generation, which bears on whether a body label is actually retrievable.

## Acceptance Scenarios

**Scenario 1: Draft document is labelled**
- Given a Golden Repo document whose status is draft
- When Astra retrieves the document content
- Then the returned body text contains a label identifying the document as draft

**Scenario 2: Deprecated document is labelled**
- Given a document whose status is deprecated
- When Astra retrieves the document content
- Then the returned body text contains a label identifying the document as deprecated

**Scenario 3: Example document is labelled**
- Given an example document
- When Astra retrieves the document content
- Then the returned body text contains a label identifying the document as an example

**Scenario 4: Label is part of the body, not metadata only**
- Given a draft document whose status is also recorded in metadata
- When Astra retrieves only the document content (without metadata)
- Then the status label is still present in the returned text

**Scenario 5: Non-draft, non-deprecated, non-example document has no label (alternate path)**
- Given a document whose status is none of draft, deprecated or example
- When Astra retrieves the document content
- Then the returned body text contains no status label

**Scenario 6: Metadata-only status is non-compliant (failure path)**
- Given a draft document whose body has no status label and whose status is recorded only in metadata
- When the document is checked against this feature
- Then it is reported as non-compliant with FR-1 and FR-6

**Scenario 7: Wrong label is non-compliant (failure path)**
- Given a deprecated document whose body labels it as draft
- When the document is checked
- Then it is reported as non-compliant because the label does not identify the correct status

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-144 | FR-1: draft body label | AC1 | Scenarios 1, 6 |
| AF-144 | FR-2: deprecated body label | AC2 | Scenarios 2, 7 |
| AF-144 | FR-3: example body label | AC3 | Scenario 3 |
| AF-144 | FR-4: label is body text and retrievable | AC4 | Scenarios 1, 2, 3, 4 |
| AF-144 | FR-5: no label for other documents | AC5 | Scenario 5 |
| AF-144 | FR-6: metadata-only status insufficient | Context (AC1 to AC4) | Scenarios 4, 6 |
| 10757 | Feature outcome: Astra tells status from retrieved content | AF-144 AC1 to AC5 | Scenarios 1 to 7 |

## Open Questions

1. **Label wording and format:** What exact text and format (for example a blockquote, a heading or a banner line) identifies each status? The source requires only "a label identifying it".
2. **Label position:** Must the label appear at the start of the body, or may it appear anywhere in the body? Position affects whether it survives chunked retrieval.
3. **Status value set:** What is the complete set of document statuses, and is `example` a status value or a document type? Current documents show `draft` and `approved` front-matter values; `deprecated` and `example` are not defined in the sources provided.
4. **Existing documents:** Must the label be added to all existing draft, deprecated and example documents (for example the many `status: draft` documents in the Golden Repo), or only to new ones? Which documents count as "example" is not stated.
5. **Metadata and body consistency:** Should the body label and the front-matter status be kept in sync, and what enforces that when one changes?
6. **Status transitions:** Is the label added or removed automatically when a document's status changes, or manually? Who is permitted to change a document's status, and who approves it?
7. **Verification mechanism:** How is compliance checked (manual review, automated lint, or a retrieval test)? No tooling or check is stated.
8. **Retrieval behaviour:** Does Astra's retrieval chunk, truncate or summarise content such that a label could be dropped? How should Astra act on a labelled document (exclude, down-weight or only disclose)?
9. **Language/casing:** Does the Prism sentence-case rule apply to the label wording?
10. **Platform context:** No user-selected application types or delivery order were provided. Confirm there are no component, platform or ordering constraints beyond the Golden Repo content.
11. **Relationship to sibling items:** The archive-folder move for deprecated documents and the source-tracing item are separate; confirm there is no ordering dependency between them and this item.

## Source References

- Feature ID: 10757, "As a user, I want draft, deprecated and example documents to carry a status label in their body so that Astra can tell their status from the retrieved content" (State: New; architecture style: monolith).
- User story: US AF-144 (same title), including its five acceptance criteria and its stated context, desired state, key functionality and out-of-scope notes.
- BRD references: none supplied.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` (draft-until-approved rule, unknowns as Open Questions, retrieval-friendly and non-contradictory guidance, stable paths)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence case for ordinary-language labels)
  - `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md` (selected files must be vectorised and not stale)
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (current `draft` status convention across Golden Repo areas)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (example of an existing body-text status blockquote)