# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a content owner, I want active Golden Repo guidance to stay free of contradictions so that Astra does not retrieve conflicting rules when generating artifacts (Feature 10759; User Story AF-146)

## Functional Acceptance Criteria

- [ ] [R1] A new or changed Golden Repo file is reviewed by its content owner against existing active files on the same topic before it is made active
- [ ] [R2] For any topic covered by more than one active Golden Repo file, no statement in one active file contradicts a statement in another
- [ ] [R3] When a contradiction between two active files is found, exactly one outcome is applied before the next generation run: one file is corrected, or the superseded guidance is taken out of active use
- [ ] [R4] Superseded guidance is not left in the active selection alongside the guidance that replaces it
- [ ] [R5] Responsibility for resolving contradictions is assigned to content owners; no behavior is introduced that has Astra choose between conflicting files
- [ ] [R6] Primary path (no contradiction found, file becomes active), alternate path (contradiction corrected in place), and failure path (contradiction found, guidance withdrawn from active use) are each observable in the repository state

## UI Acceptance Criteria

- [ ] [R7] Not applicable: the story's source defines no screens, states, or messages; no new UI is introduced for this feature
- [ ] [R8] Any file name, label, or message touched by this work follows the sentence-case and naming rules in `global/03-engineering-architecture/prism-naming-and-casing.md` (labels and messages in sentence case; names in Title Case)
- [ ] [R9] Any example data added to guidance stays fictional and contains no real end-customer data (`prism-naming-and-casing.md`)

## API and Integration Acceptance Criteria

- [ ] [R10] No Astra API, endpoint, or automatic conflict-detection integration is added; automatic conflict detection or resolution by Astra is out of scope for this story
- [ ] [R11] File paths of active Golden Repo files stay stable once selected in Astra (`golden-repo-charter.md`, rule 6); resolving a contradiction does not rename or move a selected file unless the owner explicitly accepts re-selection
- [ ] [R12] Withdrawing superseded guidance from active use is done through the document status handling already planned (separate stories for status labelling and archiving); this feature does not implement archiving or draft/deprecated/example status labels
- [ ] [R13] Any file whose content changes while selected for a project is re-vectorised and not stale before the next generation run (`minimum-brd-context-pack.md`: verify every selected file is vectorised and not stale)

## Business Logic and Data Acceptance Criteria

- [ ] [R14] The charter rule that active guidance is focused, retrieval-friendly, non-duplicative and non-contradictory (`golden-repo-charter.md`, rule 5) is applied as the review criterion for every change
- [ ] [R15] Overlapping topics are identified by comparing the changed file against the other active files on the same subject (for example, retention, audit and security, freshness tiers, thresholds, exports) before activation
- [ ] [R16] Contradictions of the following kinds are checked: conflicting rules or thresholds, conflicting terminology or definitions, conflicting statements of status or approval (for example, draft versus approved-design content on the same point)
- [ ] [R17] Where two active files conflict and the precedence is stated in the charter or the files' own status banners (for example, approved architecture over derived summaries, "where this and the architecture differ, the architecture wins"), that stated precedence is used to decide which file is corrected
- [ ] [R18] Where no precedence is stated and the correct guidance cannot be decided from sources, the conflict is recorded in the open-questions register and decision log and is not silently resolved (`golden-repo-charter.md`)
- [ ] [R19] Files with unresolved conflicts are not left active together; at least one is removed from active use until the question is answered
- [ ] [R20] Facts in corrected guidance trace to a registered source in the project's `source-index.md`; no new unsupported facts are introduced while resolving a contradiction

## Non-Functional Acceptance Criteria

- [ ] [R21] Guidance retrieved for any single topic is internally consistent, so generation runs do not receive conflicting rules for that topic
- [ ] [R22] Golden Repo terminology, entities and rules are preserved when guidance is corrected (for example Region → Branch/Site → Device, REQ-CI IDs, tier names A/B/C, role names Admin/User/Service Provider)
- [ ] [R23] Corrected guidance does not introduce secrets, credentials, uncontrolled production data or personal data (`golden-repo-charter.md`, rule 4)
- [ ] [R24] Files covering compliance topics (audit, security, retention, staff data, tenancy) remain flagged for Legal review after any edit; a contradiction fix does not remove the legal-review notice
- [ ] [R25] The review step is repeatable: another content owner can follow the same comparison on any new or changed file and reach the same activation decision
- [ ] [R26] The implementation does not introduce an unrelated domain or automation beyond content-owner review

## Traceability

- [ ] [R27] Every implemented change maps back to an acceptance criterion of AF-146 or to a Golden Repo rule in `golden-repo-charter.md` (rules 2, 5 and 6)
- [ ] [R28] Every non-blocking Open Question that was implemented has a recorded decision and one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R29] No BLOCKING Open Question was implemented as an assumption; a feature with an unresolved blocking question is held at needs-clarification
- [ ] [R30] Open Question: the story does not define how content owners are identified per file or topic (owner_role values are often "TBC"); this must not be implemented as an assumption
- [ ] [R31] Open Question: the story does not define where the contradiction review is recorded (for example a checklist, pull request note, or log); this must not be implemented as an assumption
- [ ] [R32] Open Question: the exact mechanism that takes superseded guidance out of active selection depends on the separate document-status story and must not be built here as an assumption
- [ ] [R33] Source References cite the Golden Repo files actually used: `global/00-control-plane/golden-repo-charter.md`, `docs/minimum-brd-context-pack.md`, `docs/draft-status-and-gaps.md`, `global/03-engineering-architecture/prism-naming-and-casing.md`

## Assumptions

- [R34] (none)

## Notes

- [R35] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R36] Mark an item complete only after verifying actual repository content and behavior (the active file set, file statuses, and retrieval selections), not intent.
- [R37] Out of scope for this feature: automatic conflict detection or resolution by Astra, and archiving or status labelling of draft, deprecated and example documents (separate stories).