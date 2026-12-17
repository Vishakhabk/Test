# Feature: As a content owner, I want active Golden Repo guidance to stay free of contradictions so that Astra does not retrieve conflicting rules when generating artifacts
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Astra retrieves guidance from the Golden Repo files a project has selected as active, and it has no mechanism to decide which of two contradictory files prevails. If two active files give different guidance on the same topic, both can be retrieved as context for artifact generation, and the generated artifact may reflect either rule or a blend of both.

This feature establishes a content-governance control, owned by content owners, that keeps the set of active Golden Repo files free of contradictions. A new or changed file is checked against existing active files on the same topic before it becomes active. When a contradiction is found between two active files, the content owner corrects one file or takes the superseded guidance out of active use before the next generation run. Superseded guidance is never left in the active selection alongside the guidance that replaces it.

Expected outcome: any guidance Astra retrieves for a topic is internally consistent, so generated artifacts do not inherit conflicting rules. This feature is a governance and content-curation practice. It does not introduce automatic conflict detection or resolution in Astra.

## Scope

**In scope**

- A pre-activation review by content owners of every new or changed Golden Repo file against existing active files on the same topic.
- A consistency requirement: a topic covered by more than one active file has no mutually contradicting statements.
- A resolution requirement: when a contradiction between two active files is found, one file is corrected or the superseded guidance is taken out of active use before the next generation run.
- A prohibition on leaving superseded guidance in the active selection alongside its replacement.
- An ownership rule: contradiction resolution is the responsibility of content owners, not Astra.

**Out of scope** (per the user story)

- Automatic conflict detection or resolution by Astra.
- Archiving of deprecated documents.
- Status labelling of draft, deprecated and example documents (these are separate stories). This feature relies on the document status handling already planned to take superseded guidance out of active use, and does not define that handling.

**Not defined by this feature**

- The mechanism, tooling or checklist used to perform the review (see Open Questions).
- Product timelines or sprint calendars, and test artifacts for TDD, which are excluded for this generation.

## Application Type & Platform Context

- User-selected architecture style: monolith.
- No user-selected application types or admitted job-settings classification beyond the monolith architecture style are provided in the source context. The application type for this governance feature is not stated, and the only platform hint offered is a heuristic "unknown" (not source-backed). See Open Questions.
- This feature governs Golden Repo content (Markdown files and their active/inactive selection in Astra). It does not change the Cash Intelligence product runtime.

## Actors and Permissions

| Actor | Role in this feature | Source support |
|---|---|---|
| Content owner | Reviews new or changed guidance against existing active guidance; corrects a file or removes superseded guidance from active use; owns all contradiction resolution | User story AF-146 |
| Astra | Retrieves guidance from the selected active files; does not detect or resolve conflicts | User story AF-146 |
| Golden Repo Administrator | Accountable owner role for the Golden Repo; approves content so it can leave `draft` | `golden-repo-charter.md` (owner_role, principle 3) |

Permissions are not specified beyond "content owner is responsible." Who may mark a file active, and who may approve that action, is not stated (see Open Questions).

## Feature Development Intent

This is a feature-development item that delivers a governed content practice so that Astra's retrieval context stays consistent. The behaviour to be delivered is a repeatable content-owner control with a defined moment (before a file becomes active, and again before the next generation run when a contradiction is found) and a defined outcome (no contradictory active files on a shared topic). The delivered outcome is that guidance retrieved for a topic is consistent, and that conflict resolution is never left to Astra.

This aligns with Golden Repo Charter principle 5: "Active guidance is focused, retrieval-friendly, non-duplicative and non-contradictory," and with its statement that "Conflicting sources, missing approvals or ambiguous requirements are surfaced through the open-questions register and decision log before downstream artifacts are treated as controlled baselines."

## UI Design & Interaction Contract

The source context defines no screens, layouts, navigation, copy or validation messages for this feature. The user story describes a content-owner practice, not a user interface. No UI contract is specified.

If a UI for activating files or flagging contradictions is later required, it is not supported by the current source (see Open Questions). Where any such UI references names, labels or messages, the Prism casing rules in `global/03-engineering-architecture/prism-naming-and-casing.md` would apply (sentence case for labels, headings, buttons and messages; Title Case for names; no terminal period on labels and single-phrase helper text; errors state how to fix the problem). These are cited as non-normative guidance for any future UI, not as requirements of this feature.

## API Contract

The source context defines no API operations, inputs, outputs or errors for this feature. No endpoint, schema, job or queue is specified. Any programmatic conflict check, activation gate or status change is unsupported by the source and is recorded under Open Questions.

## Business Logic & Rules

**BR-1: Pre-activation review.** Before a new or changed Golden Repo file is made active, a content owner reviews it against the existing active files on the same topic.

**BR-2: Topic consistency.** Where a topic is covered by more than one active Golden Repo file, no statement in one file may contradict a statement in another.

**BR-3: Contradiction resolution.** When a contradiction between two active files is found, the content owner does exactly one of the following before the next generation run:
  - corrects one of the files so the contradiction no longer exists, or
  - takes the superseded guidance out of active use.

**BR-4: No co-active superseded guidance.** Superseded guidance must not remain in the active selection alongside the guidance that replaces it.

**BR-5: Ownership.** Resolution of contradictions between active files stays with content owners. Astra does not resolve conflicts between files.

**BR-6: Status handling dependency.** Taking superseded guidance out of active use is performed through the document status handling already planned (a separate story). This feature depends on that handling and does not redefine it.

**BR-7: Source-of-truth precedence for overlapping selected work items.** Where Golden Repo content overlaps selected work items, Golden Repo content is authoritative (feature constraint). This does not relieve content owners of the duty in BR-2 to remove contradictions between Golden Repo files themselves.

**Exception handling:** If the content owner cannot determine which of two contradicting statements is correct, the source does not define an escalation path (see Open Questions). Per Charter principle 2 and the closing statement of the Charter, unknowns remain open questions and are surfaced through the open-questions register and decision log rather than silently resolved.

## Data Model & Validation

The source context defines no entities, fields, reference data or retention expectations for this feature. The only data referenced is existing Golden Repo file metadata, which this feature reads and does not extend:

- `status` (for example `draft`, `approved`), `content_state`, `owner_role`, `applies_to`, `source_refs`, `last_updated`, `review_due`, as shown in the Golden Repo file front matter.
- The set of files "selected" (active) for a project in Astra.

No new fields are introduced. Any new field, such as a "supersedes" or "superseded_by" link, a topic tag or a review-completed flag, is unsupported by the source and is listed under Open Questions. Golden Repo paths must remain stable once selected in Astra (Charter principle 6), so any resolution that takes guidance out of active use must not rely on renaming or moving a selected file's path.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | Before a new Golden Repo file is made active, a content owner shall review it against existing active files on the same topic. | AC-1 |
| FR-2 | Before a changed Golden Repo file remains or becomes active after the change, a content owner shall review the changed file against existing active files on the same topic. | AC-1 |
| FR-3 | For any topic covered by more than one active Golden Repo file, the active files shall contain no statements that contradict each other. | AC-2 |
| FR-4 | When a contradiction between two active files is found, the content owner shall correct one of the files or take the superseded guidance out of active use. | AC-3 |
| FR-5 | The contradiction shall be resolved before the next generation run. | AC-3 |
| FR-6 | Superseded guidance shall not remain in the active selection alongside the guidance that replaces it. | AC-4 |
| FR-7 | Responsibility for resolving contradictions shall rest with content owners. | AC-5 |
| FR-8 | Astra shall not be required to detect or resolve conflicts between files. | AC-5; Out of scope |
| FR-9 | Taking superseded guidance out of active use shall use the document status handling already planned, and not a separate mechanism defined by this feature. | User story KEY FUNCTIONALITY; Out of scope |

## Non-Functional Requirements

- **Consistency of retrieved context:** Guidance Astra retrieves for any single topic must be consistent (no contradictory statements among the active files retrieved). Source: Desired State; Charter principle 5.
- **Timeliness:** A found contradiction must be resolved before the next generation run, so no generation run executes against a known contradiction. Source: AC-3.
- **Traceability and auditability:** Conflicting sources and ambiguous requirements are surfaced through the open-questions register and decision log (Charter). The governance outcome should therefore leave a reviewable record; the specific record format is not defined (see Open Questions).
- **Content hygiene:** Active guidance remains focused, retrieval-friendly and non-duplicative. Secrets, credentials and personal data remain prohibited in Golden Repo content (Charter principle 4). These reflect existing Charter constraints and are not new requirements introduced here.
- **Path stability:** Golden Repo paths stay stable once selected in Astra (Charter principle 6).
- **Legal review:** Where a contradiction concerns a compliance topic (for example retention, staff data handling, tenant isolation, audit and security), the affected architecture files carry a "Legal review required" notice. Resolution of such a contradiction should not bypass that review. This is a constraint carried from the cited files' notices, not a new mechanism.

## Applicable Engineering Guidance

Non-normative engineering guidance only. None of the items below is a Functional or Non-Functional Requirement of this feature.

- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`: states that active guidance is "focused, retrieval-friendly, non-duplicative and non-contradictory," that all content is `draft` until an accountable owner approves it, that unknowns remain Open Questions, and that paths stay stable once selected in Astra.
- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`: describes explicit Astra file selection for a pack and requires that "every selected file is vectorised and not stale" before generation; relevant to what "active selection" means operationally.
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`: a status note showing which areas are populated and which are known gaps; useful when judging whether two files genuinely cover the same topic.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism naming and casing conventions (sentence case for ordinary language, Title Case for names) applicable only if a UI is later specified for this feature.

## Acceptance Scenarios

**Scenario 1: New file reviewed before activation (happy path)**
- Given a content owner has a new Golden Repo file on a topic already covered by active files
- When the content owner reviews it against the existing active files on that topic before activation
- Then the file is made active only if it does not contradict the existing active guidance

**Scenario 2: Changed file reviewed before activation (happy path)**
- Given a content owner has changed an existing Golden Repo file
- When the content owner reviews the changed file against existing active files on the same topic before it is made active
- Then the file is made active only if it introduces no contradiction

**Scenario 3: Topic with multiple active files is consistent (happy path)**
- Given a topic is covered by more than one active Golden Repo file
- When the active files for that topic are examined
- Then no statement in one file contradicts a statement in another

**Scenario 4: Contradiction resolved by correcting a file (alternate path)**
- Given two active files contradict each other on a topic
- When the content owner corrects one of the files so the contradiction no longer exists
- Then the topic has no contradicting active statements before the next generation run

**Scenario 5: Contradiction resolved by removing superseded guidance (alternate path)**
- Given two active files contradict each other because one is superseded by the other
- When the content owner takes the superseded guidance out of active use
- Then only the replacing guidance remains in the active selection before the next generation run

**Scenario 6: Superseded guidance not left active beside its replacement (failure path)**
- Given a file replaces earlier guidance on the same topic
- When both the superseded and the replacing file are found in the active selection
- Then this is treated as a non-conformance and the superseded guidance is taken out of active use before the next generation run

**Scenario 7: Generation run attempted with an unresolved contradiction (failure path)**
- Given a contradiction between two active files has been found and not yet resolved
- When the next generation run is due
- Then the contradiction is resolved by the content owner first, because it must be resolved before that run

**Scenario 8: Astra does not arbitrate (boundary)**
- Given two active files give different guidance on the same topic
- When Astra retrieves guidance for that topic
- Then Astra does not decide which file prevails, and the responsibility for the conflict remains with the content owner

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-146 / 10759 | FR-1, FR-2: Content owners review a new or changed active file against existing active files on the same topic before it is made active | AC-1 | Scenarios 1, 2 |
| AF-146 / 10759 | FR-3: A topic covered by more than one active file has no mutually contradicting statements | AC-2 | Scenario 3 |
| AF-146 / 10759 | FR-4, FR-5: A found contradiction is resolved by correcting one file or removing superseded guidance from active use before the next generation run | AC-3 | Scenarios 4, 5, 7 |
| AF-146 / 10759 | FR-6: Superseded guidance is not left active alongside its replacement | AC-4 | Scenarios 5, 6 |
| AF-146 / 10759 | FR-7, FR-8: Responsibility for contradiction resolution stays with content owners; Astra does not resolve conflicts | AC-5 | Scenario 8 |
| AF-146 / 10759 | FR-9: Superseded guidance is removed through the already-planned document status handling | KEY FUNCTIONALITY (bullet 3) | Scenarios 5, 6 |

## Open Questions

1. **Review mechanism:** What artifact or checklist do content owners use to perform the pre-activation review (for example a topic index, a checklist, a decision-log entry)? None is defined in the source.
2. **Topic definition:** How is "the same topic" determined when comparing a new or changed file against active files? The Golden Repo front matter carries no topic tag.
3. **Activation control and approver:** Who is authorised to mark a file active, and does the content-owner review act as a required gate or an advisory practice? The source does not say whether anything prevents activation without the review.
4. **Escalation path:** If the content owner cannot determine which of two contradicting statements is correct, who decides and where is the decision recorded? The Charter points to the open-questions register and decision log, but no escalation owner is named.
5. **Status values and removal from active use:** Which exact document statuses and Astra selection actions take guidance out of active use? This depends on the separate planned status-handling story, and its values and behaviour are not defined here.
6. **Record of resolution:** Is a record of each review or contradiction resolution required, and in what form (decision log, change note, field on the file)?
7. **Supersession linkage:** Is a "supersedes" or "superseded_by" relationship between files needed or permitted in the file metadata? No such field exists in the current front matter.
8. **Detection responsibility timing:** The source states Astra provides no automatic conflict detection. Is a periodic audit of the whole active set (beyond per-change review) expected of content owners, and at what cadence?
9. **Legal-review interaction:** When a contradiction involves a file flagged "Legal review required" (for example audit and security, retention, tenant isolation), must the corrected or retained version be re-reviewed by Kinective's Legal team before activation?
10. **Application type:** No user-selected application types or job-settings classification are provided apart from the monolith architecture style. Confirm whether any application-type context applies to this governance feature.
11. **Measurement:** How is "free of contradictions" verified or sampled, given there is no automated check? No success measure is stated in the source.

## Source References

**Feature and user story**
- Feature ID / Reference: 10759, "As a content owner, I want active Golden Repo guidance to stay free of contradictions so that Astra does not retrieve conflicting rules when generating artifacts" (state: New).
- User story AF-146 (state: New), including its five acceptance criteria and its Context & Background, Current State, Desired State, Key Functionality and Out of Scope sections.
- Feature constraints: monolith architecture; TDD artifacts excluded; open questions carried forward and not invented; Golden Repo content authoritative where it overlaps selected work items; one spec per work-item group.
- BRD references: none supplied in the source context.

**Golden Repo files used**
- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` (principles 2, 3, 5, 6; handling of conflicting sources and ambiguous requirements)
- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md` (explicit selection of files; verification that selected files are current)
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (known content gaps; context for topic overlap)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (casing conventions, applicable only if a UI is later specified)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (carries a "Legal review required" notice relevant to resolving contradictions on compliance topics)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (carries a "Legal review required" notice; documents that generated specs follow the approved architecture and that a spec needing something different is a change to the architecture first)
- `cash-intelligence-golden-repo/repo-manifest.yaml` (repository metadata; the repository version and status are draft)