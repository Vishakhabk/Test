# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As an admin, I want deprecated documents removed from active Astra selections and moved to an archive folder so that superseded content is not used as context (Feature 10756; User Story AF-143)

## Functional Acceptance Criteria

- [ ] [R1] A document whose status is `deprecated` is not offered in active Astra selections (AF-143 AC1)
- [ ] [R2] A document whose status is `deprecated` is moved to the archive folder (AF-143 AC2)
- [ ] [R3] A previously selected document is removed from the active selection when its status changes to `deprecated` (AF-143 AC3)
- [ ] [R4] A document whose status is not `deprecated` stays in its current folder and remains selectable (AF-143 AC4)
- [ ] [R5] Detection of `deprecated` status is driven by the document's existing status attribute; documents with no recognisable status are left untouched and not archived
- [ ] [R6] Alternate path covered: a document is deprecated, moved to archive, and no longer appears in any active selection list
- [ ] [R7] Failure path covered: if the move to the archive folder fails, the document is not left half-processed (still selectable but unarchived, or archived but still selected) and the failure is reported
- [ ] [R8] Re-running the process on an already deprecated and archived document causes no duplicate archive entry, error, or further change
- [ ] [R9] Out-of-scope behavior is not implemented: labelling document bodies with their status, and tracing facts to registered sources (covered by separate items)

## UI Acceptance Criteria

- [ ] [R10] The Astra selection surface lists only non-deprecated documents; archived documents do not appear in it
- [ ] [R11] When a previously selected document becomes deprecated, the active selection view reflects its removal without requiring a manual reload (exact refresh mechanism: see Open Questions, do not assume)
- [ ] [R12] Any labels, messages, or errors added for this feature use sentence case, no trailing colons, no terminal period on single-phrase labels, and error messages that say how to fix the problem (`global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R13] Any new UI elements follow Prism component naming and existing local UI conventions
- [ ] [R14] No UI is added that is not supported by AF-143 (no admin screens, badges, or archive browsers unless the source requires them)

## API and Integration Acceptance Criteria

- [ ] [R15] The mechanism by which Astra reads document status and exposes selectable documents is identified from the existing Astra/Golden Repo integration (`astra.yaml`, `repo-manifest.yaml`) and reused, not reinvented
- [ ] [R16] Exact endpoints, schemas, hosts, and storage operations for the archive move are marked Validate and are not invented beyond what the Golden Repo states
- [ ] [R17] Existing Astra selection contracts remain backward-compatible; removal of deprecated documents from selections does not break consumers of non-deprecated documents
- [ ] [R18] Any path stability expectations are respected: Golden Repo paths stay stable once selected in Astra (`global/00-control-plane/golden-repo-charter.md` principle 6); the archive move must not silently break references for non-deprecated documents
- [ ] [R19] Generation flows that consume selected context (for example, BRD generation per `docs/minimum-brd-context-pack.md`) no longer receive deprecated documents after this change

## Business Logic and Data Acceptance Criteria

- [ ] [R20] Rule implemented: status `deprecated` means superseded content must not influence generated artifacts (AF-143 Context & Background)
- [ ] [R21] A status change to `deprecated` triggers both actions (removal from active selections and move to archive) as one consistent outcome
- [ ] [R22] Archived documents are retained (moved, not deleted), consistent with the archive-folder requirement
- [ ] [R23] Status values other than `deprecated` (for example `draft`, `approved`) do not trigger archiving, consistent with the content-state and status vocabulary in the Golden Repo document metadata (`global/00-control-plane/golden-repo-charter.md`)
- [ ] [R24] Archive folder location, naming, and structure (flat vs mirrored hierarchy, collision handling): see Open Questions, do not implement as an assumption
- [ ] [R25] Edge cases covered: document is deprecated while selected in multiple selections; document name collision in the archive folder; document deprecated and later restored to a non-deprecated status (restore behavior is not defined by the source, see Open Questions)

## Non-Functional Acceptance Criteria

- [ ] [R26] Only admins can trigger or be affected by administration of this behavior as described in the story; permission handling follows existing Astra/Golden Repo roles, with no new permission model invented
- [ ] [R27] The archive move and selection removal are recorded or logged so the change is traceable, using the project's existing audit/logging approach (specific audit mechanism not defined by the source, see Open Questions)
- [ ] [R28] Deprecated content is excluded from context before generation, consistent with the Golden Repo charter principle that active guidance is non-duplicative and non-contradictory
- [ ] [R29] Golden Repo terminology is applied (document status, `content_state`, Golden Repo, Astra selection), and no unrelated domain (for example Cash Intelligence ATM/TCR product logic) is introduced into this feature
- [ ] [R30] Monolith architecture style is respected: the capability is implemented within the existing application structure, with no new services introduced
- [ ] [R31] No TDD test artifacts are generated for this feature; verification is via acceptance checks against the actual implementation
- [ ] [R32] Verification covers the highest-risk behavior: a deprecated document is never offered or retained in an active selection and is never left outside the archive

## Traceability

- [ ] [R33] Every implemented change maps back to AF-143 acceptance criteria (AC1 to AC4) or to the Key Functionality bullets (detect, remove from active selections, move to archive)
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision plus one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R36] Source References are cited: `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`, `cash-intelligence-golden-repo/repo-manifest.yaml`, `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`

## Open Questions (must not be implemented as assumptions)

- [R37] OQ-A: Where is the archive folder located, how is it named, and does it mirror the source folder hierarchy or stay flat? (source does not state; BLOCKING for the archive-move item)
- [R38] OQ-B: How is a document's `deprecated` status determined (metadata field, front matter, external register), and where is that field read from? (source states only that documents "carry a status")
- [R39] OQ-C: Is the process triggered on status change events, on a schedule, or on demand by an admin? (source does not state)
- [R40] OQ-D: If a deprecated document is later restored to a non-deprecated status, should it be moved back and become selectable again? (source does not state; restore behavior must not be built until decided)
- [R41] OQ-E: What happens to references in other documents or in existing generated artifacts that point to a document that has been archived? (source does not state)
- [R42] OQ-F: What audit or notification, if any, is required when a document is archived? (source does not state)

## Assumptions

- [R43] (none)

## Notes

- [R44] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R45] Mark an item complete only after verifying actual implementation code and behavior.