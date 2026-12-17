# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want Open Questions from the Golden Repo or source carried forward unanswered in generated output so that accountable Kinective stakeholders resolve them rather than the generator (Feature 10783; US AF-170)

## Functional Acceptance Criteria

- [ ] [R1] Every Open Question recorded in the Golden Repo or in the source context that a generated artifact depends on appears in that artifact, still marked as open (US AF-170 AC1)
- [ ] [R2] An Open Question is carried forward only into the generated output that depends on it, and output with no dependency does not receive unrelated Open Questions
- [ ] [R3] No generated output states an answer, a resolution, or a guessed value for an Open Question (US AF-170 AC2)
- [ ] [R4] Where information is missing or inconsistent, the output carries the question forward as an Open Question instead of filling the gap (US AF-170 AC4)
- [ ] [R5] Generated output contains no Assumption content except the minimal planning assumptions listed in the open-questions file (US AF-170 AC3)
- [ ] [R6] Open Questions are never moved into an Assumptions section, and an Assumption is never worded so that it answers an Open Question
- [ ] [R7] A relevant Golden Repo rule that applies but lacks a product decision in the feature source is written as an Open Question, not as invented behavior
- [ ] [R8] Resolving Open Questions is not implemented anywhere in the generator; resolution stays with the accountable Kinective stakeholder (Out of Scope)

## UI Acceptance Criteria

- [ ] [R9] Where generated output is shown or exported, each carried-forward Open Question is visibly marked as open and distinguishable from requirements and from Assumptions
- [ ] [R10] No UI control, default, prefill, or auto-complete in the generation flow resolves, answers, or dismisses an Open Question
- [ ] [R11] Any UI copy added for this behavior follows Prism naming and casing: labels, headings, buttons and messages in sentence case, no trailing colons on form labels, no terminal period on single-phrase labels (`global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R12] Any UI surface added reuses existing Prism components and local UI conventions, with no new design-system patterns introduced

## API and Integration Acceptance Criteria

- [ ] [R13] Validate: the exact input and output shape through which Open Questions are read from the Golden Repo or source and emitted into generated output is not stated in the sources; record it as an Open Question rather than assuming an endpoint or schema
- [ ] [R14] The Open Questions source files named by the Golden Repo (the open-questions file and the architecture open-questions register) are read as inputs and are not modified by generation
- [ ] [R15] The generator does not write to or alter the Golden Repo's open-questions register or decision log
- [ ] [R16] Existing generation inputs and outputs remain backward-compatible; the only added behavior is Open Question carry-forward

## Business Logic and Data Acceptance Criteria

- [ ] [R17] The generator extracts Open Questions from the Golden Repo or source, retaining each question's identity and text, and does not reword it into a statement or answer
- [ ] [R18] Each carried-forward Open Question retains a traceable reference to its originating Golden Repo or source location (for example an OQ-nnn id or a §16 Qn id where one exists)
- [ ] [R19] Blocking and non-blocking Open Questions are both carried forward unanswered; blocking ones hold the dependent feature at needs-clarification
- [ ] [R20] Contradictory or incomplete source information produces an Open Question entry and no resolved value, derived default, or "best guess"
- [ ] [R21] Golden Repo governance is honored: unknowns remain Open Questions and are never silently promoted to requirements (`global/00-control-plane/golden-repo-charter.md`)
- [ ] [R22] Planning assumptions are limited to those listed in the open-questions file; any other inferred decision is recorded only under the Assumptions section with its required fields
- [ ] [R23] Existing Open Question references in the Golden Repo are respected where they apply, including OQ-001, OQ-003, OQ-004, OQ-007 and OQ-012 in the requirements and the §16 open questions of the architecture (Q3, Q21, Q34, Q35, Q49, Q58, Q59, Q62)

## Non-Functional Acceptance Criteria

- [ ] [R24] Carry-forward is deterministic: the same Golden Repo and source input yields the same set of Open Questions in the output
- [ ] [R25] Generated output exposes no secrets, credentials, or end-customer personal data while carrying Open Questions forward
- [ ] [R26] Open Questions that touch compliance topics (for example retention, staff personal data, audit and tenant isolation) are carried forward unanswered and are not resolved by the generator, consistent with the Golden Repo's Legal review requirement
- [ ] [R27] Golden Repo terminology (Open Question, Assumption, accountable Kinective stakeholder) is used consistently, and no unrelated domain is introduced
- [ ] [R28] Tests or verification steps cover the highest-risk behavior: an Open Question appearing unanswered in output, an Open Question never converted to an Assumption or answer, and missing or inconsistent input producing a question rather than a filled gap
- [ ] [R29] The Cash Intelligence monolith, TDD-off constraints for this generation run are respected; no TDD test artifacts are produced for this feature

## Traceability

- [ ] [R30] Every implemented change maps back to a US AF-170 acceptance criterion or to Golden Repo Source References
- [ ] [R31] Source References cite only Golden Repo files actually used, including `global/00-control-plane/golden-repo-charter.md`, `docs/minimum-brd-context-pack.md`, `docs/draft-status-and-gaps.md`, and `cash-intelligence/architecture/architecture-overview.md` (§16 open questions)
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

- [R34] (none)

## Notes

- [R35] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R36] Mark an item complete only after verifying actual implementation code and behavior.
- [R37] The open-questions file referenced by AC3 is not included in the supplied context; its contents (the permitted minimal planning assumptions) must be read from the Golden Repo at implementation time and are not restated here.