# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want draft, deprecated and example documents to carry a status label in their body so that Astra can tell their status from the retrieved content (Feature 10757; US AF-144)

## Functional Acceptance Criteria

- [ ] [R1] A document with draft status carries a label in its body text that identifies it as draft.
- [ ] [R2] A document with deprecated status carries a label in its body text that identifies it as deprecated.
- [ ] [R3] An example document carries a label in its body text that identifies it as an example.
- [ ] [R4] The status label is part of the document body text itself (not metadata only), so it is included in the content Astra retrieves for that document. Verify by retrieving the document content and confirming the label is present in the returned text.
- [ ] [R5] A document whose status is not draft, deprecated or example receives no status label. Verify with a document of another status (for example `approved`) and confirm its body is unchanged.
- [ ] [R6] The label stays consistent with the document's status when the status changes: it is present while the status is draft, deprecated or example, and absent once the status is no longer one of these. (Source-backed only as far as "a document that is not draft, deprecated or example does not receive a status label"; see Open Questions for how label updates are triggered.)
- [ ] [R7] Documents that are in the Golden Repo at the paths named in Source References and carry draft, deprecated or example status are covered, not only newly created documents. (Whether existing documents are backfilled is an Open Question and must not be assumed.)

## UI Acceptance Criteria

- [ ] [R8] Not applicable to a user-facing screen: the source defines no screen, control or interaction for this story. No UI work is implemented for this feature.
- [ ] [R9] If the label text is rendered anywhere in a UI, it follows the Prism sentence-case rule for ordinary language (only the first word and proper nouns capitalised, no terminal period on single-phrase labels) per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`. The exact label wording remains an Open Question and must not be assumed.

## API and Integration Acceptance Criteria

- [ ] [R10] Astra's retrieval of document content returns the body including the status label; no separate metadata lookup is required for Astra to learn the document's status.
- [ ] [R11] The Golden Repo files that carry the label remain valid for Astra selection and vectorisation (files stay vectorised and not stale after the label is added), consistent with `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`.
- [ ] [R12] No existing public contract is changed: `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` and the `astra.yaml` selection mechanism remain backward-compatible; this feature touches document body text only.
- [ ] [R13] Existing front-matter metadata (`status`, `content_state`, and similar fields) is retained as it is; the body label supplements it and does not replace it. (Whether front-matter is also changed is not specified and must not be assumed.)
- [ ] [R14] Moving deprecated documents to an archive folder and tracing facts to registered sources are NOT implemented here; they are covered by separate items.

## Business Logic and Data Acceptance Criteria

- [ ] [R15] Label rule is deterministic: status draft → draft label; status deprecated → deprecated label; example document → example label; any other status → no label.
- [ ] [R16] A document that is both an example and in another labelled state (for example an example that is also draft) behaves as defined in Open Questions; until that is answered, this combination must not be implemented as an assumption.
- [ ] [R17] The label is placed so that it is returned with retrieved content. Exact position in the body (first line, after front-matter, repeated per section) is an Open Question and must not be implemented as an assumption.
- [ ] [R18] Applying the label is idempotent: running the labelling on an already-labelled document does not duplicate the label.
- [ ] [R19] The label text introduces no secrets, credentials, personal data or customer facts, consistent with `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` principle 4.
- [ ] [R20] Open items about the label are carried forward unanswered, consistent with the Golden Repo rule that unknowns remain Open Questions and are never silently promoted to requirements (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`, principle 2).

## Non-Functional Acceptance Criteria

- [ ] [R21] Governance alignment: the change follows the Golden Repo Charter (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`): content stays focused, retrieval-friendly, non-duplicative and non-contradictory, and paths stay stable once selected in Astra (no path is renamed or moved by this feature).
- [ ] [R22] Golden Repo terminology is respected where documents are touched: status values (`draft`, `approved`) and `content_state` values are used as they appear in the document front-matter of the Golden Repo (for example `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md`).
- [ ] [R23] The implementation does not introduce an unrelated domain: no Cash Intelligence product behaviour (widgets, device inventory, thresholds, alerts, forecasts, archiving, freshness) is changed by this feature.
- [ ] [R24] Documents with legal-review banners (audit and security, retention, staff data) keep those banners intact when a label is added.
- [ ] [R25] Verification covers the highest-risk behaviour: (a) label present in retrieved content for each of draft, deprecated and example; (b) no label for any other status; (c) no duplicate label on repeated runs; (d) no unintended change to documents of other statuses.
- [ ] [R26] Verification is performed against actual document content as retrieved by Astra, not only against the stored file or its metadata.

## Traceability

- [ ] [R27] Every implemented change maps back to the five acceptance criteria of US AF-144 (draft label, deprecated label, example label, label inside retrieved body text, no label for other documents).
- [ ] [R28] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R29] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R30] The Golden Repo file paths actually used are cited in Source References:
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`
  - `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/repo-manifest.yaml`

## Open Questions (carried forward unanswered; do not implement as assumptions)

- [R31] OQ-1: What is the exact wording of each label (draft, deprecated, example)? The source requires a label that identifies status but does not give text.
- [R32] OQ-2: Where in the body does the label go (first line, immediately after front-matter, top of each section)? The source only requires it to be within retrieved body text.
- [R33] OQ-3: How is "example document" identified (a front-matter field, a path convention, a naming rule)? The source does not define it.
- [R34] OQ-4: How are documents that are both example and draft or deprecated labelled (one label, several labels, precedence)?
- [R35] OQ-5: Are existing Golden Repo documents backfilled, or only new and changed ones? Is the label applied manually, by a script, or by a generation step?
- [R36] OQ-6: Does the label need to be kept in sync automatically with front-matter `status` when it changes, and by what mechanism?

## Assumptions

- [R37] (none)

## Notes

- [R38] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R39] Mark an item complete only after verifying actual implementation code and behavior.