# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Cash Intelligence DDL deviation record: each departure of the built DDL from its design sections is recorded as a row naming the code note (Feature 10744 / US AF-131)

## Functional Acceptance Criteria

- [ ] [R1] Every departure of the built DDL (`db/` changesets in the code repository) from a design section it implements has exactly one row in the deviation record `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (AF-131 AC1)
- [ ] [R2] Every gap in a design section that the built DDL fills has exactly one row in the same deviation record (AF-131 AC2)
- [ ] [R3] Each record row carries the four columns in use today: Note, Design section, What the DDL does, Why
- [ ] [R4] Each row's Note value (for example `D-A3`, `D-B22`, `D-F1`) names the note in the code that describes the deviation (AF-131 AC3)
- [ ] [R5] Each Note value in the record can be located by searching the code repository's `db/` for that identifier, and the search returns the note in the changeset that makes the deviation (AF-131 AC4)
- [ ] [R6] The record's existing rows (D-A3, D-A4, D-A5, D-A6, D-A9, D-A10, D-A11, D-A12, D-B1, D-B2, D-B9, D-B11, D-B21, D-B22, D-F1) each resolve to a note in `db/`, and any that does not is reported
- [ ] [R7] A departure or gap-fill present in the DDL with no row in the record is reported as an incomplete record (AF-131 AC5)
- [ ] [R8] A row whose Note cannot be found in the code is reported as a broken record row, since the record would otherwise name a note no reader can locate
- [ ] [R9] A code note describing a deviation (the `D-A*`, `D-B*`, `D-F*` identifiers in the changesets) with no matching record row is reported as a missing row, so completeness is checked in both directions
- [ ] [R10] Rows are added, not substituted: adding a row for a new departure leaves every existing row unchanged

## UI Acceptance Criteria

- [ ] [R11] No end-user screen is required; the deviation record is a Golden Repo Markdown artifact and the check is a repository/developer-tooling concern, not a Cash Intelligence page (no UI requirement appears in the AF-131 source)
- [ ] [R12] The record file follows the Golden Repo Markdown conventions already used by `ddl-deviations.md`: front matter, one table, no real client or personal data
- [ ] [R13] Any message printed by the completeness check is sentence case, names the offending Note or code location, and states how to fix it (per `prism-naming-and-casing.md` message rules, applied to developer-facing output if any is produced)

## API and Integration Acceptance Criteria

- [ ] [R14] No ci-service API endpoint, contract change or new external integration is introduced; `ci-service-api.openapi.yaml` is unchanged
- [ ] [R15] The completeness check reads only the code repository (`db/` changesets) and the record file; it needs no source system, tenant database, iQ, Cash Optimizer or Crossroads access
- [ ] [R16] If the check is run through the developer harness, it is exposed through the existing single entry point `dev/ci.sh` and, if added to the pipeline, as a step in `.gitlab-ci.yml`; the exact command name and pipeline lane are not stated in the source (see Open Questions)
- [ ] [R17] The existing design sections and the record's DEC-027 approval banner remain consistent with each other: the record stays "part of the design" (`ddl-deviations.md` front-matter banner)

## Business Logic and Data Acceptance Criteria

- [ ] [R18] "Departure" and "gap-fill" are both recorded as rows: a departure changes what a design section says; a gap-fill supplies a shape or rule the design section left unstated
- [ ] [R19] A row's Design section column cites the architecture section (for example §5.1, §13, §14.1) that the built DDL implements
- [ ] [R20] The Why column states the reason for the departure or gap, matching the style of the existing rows
- [ ] [R21] Removal of deviations that should no longer stand is out of scope for this feature and is handled by a separate story; this feature adds no removal behavior
- [ ] [R22] "Designed but not yet built" items (the staging version guard, staging retention, source-count and content-digest reconciliation checks, backfill requests and runs) stay in the record's separate not-yet-built paragraph (DEC-026) and are not turned into deviation rows
- [ ] [R23] Edge case: a deviation spanning more than one design section is recorded so each affected section is traceable, and still names a single locatable code note
- [ ] [R24] Edge case: a code note referenced by two rows, or a row with a blank Note, is reported rather than accepted

## Non-Functional Acceptance Criteria

- [ ] [R25] The check is deterministic and repeatable: running it twice on the same repository state gives the same result, and it modifies neither the record nor the DDL
- [ ] [R26] Golden Repo terminology is used as written: "deviation record" / "DDL deviations register", Note identifiers `D-Xn`, section references as `§n`, tenant databases with table-name prefixes
- [ ] [R27] The implementation does not introduce an unrelated domain (no new tables, tenant data, schema changes or runtime services); the work is a record plus a traceability check
- [ ] [R28] No secrets, credentials, personal data or real client names appear in the record, the check or its fixtures
- [ ] [R29] Tests or verification steps cover the highest-risk behaviors: a departure with no row is reported; a row whose note cannot be found is reported; a fully consistent record passes
- [ ] [R30] Test fixtures use synthetic data only (per `harness-intent.md` "Synthetic data only")

## Traceability

- [ ] [R31] Every implemented change maps back to AF-131 acceptance criteria 1 to 5 or to the Functional Requirements and Acceptance Scenarios in specs.md
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R34] Source References cite the Golden Repo files used: `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (§-to-file map and DDL deviations row), `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (what the code repository holds), `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (harness entry point and synthetic-data rule), `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (message casing)

## Open Questions (must not be implemented as assumptions)

- [ ] [R35] OQ-1 (non-blocking, record in assumptions.md if implemented): The AF-131 source does not state how an "incomplete record" is reported (a failing check, a printed list, a pipeline failure) or where the report appears. Implement only the reporting form the owner confirms.
- [ ] [R36] OQ-2 (non-blocking, record in assumptions.md if implemented): The source does not say how the check recognizes a "departure" or "gap-fill" in the DDL. The existing note identifiers (`D-A*`, `D-B*`, `D-F*`) in the changesets are the only stated marker. Do not invent a detection rule beyond them without confirmation.
- [ ] [R37] OQ-3 (non-blocking, record in assumptions.md if implemented): The source does not state who runs the check or when (developer on demand, every merge request, or release). Do not wire it into the pipeline until this is confirmed.

## Assumptions

### ASM-1
- [R38] Statement: The completeness check works in both directions: a code note with no record row, and a record row whose note cannot be found, are each reported.
- [R39] Source: AF-131 AC3, AC4 and AC5 (a row names a locatable note; a missing row is reported as incomplete); the reverse check is inferred.
- [R40] Rationale: AC4 requires the named note to be locatable, which implies a broken row is a defect; AC5 covers the missing-row direction.
- [R41] Potential impact: If the owner wants only the missing-row check, the broken-row item over-delivers; low impact.
- [R42] Confidence: medium
- [R43] Recommended resolution: Confirm both directions with the architecture owner during review.

### ASM-2
- [R44] Statement: The record keeps its existing four-column table (Note, Design section, What the DDL does, Why) and its Markdown format; no new columns are added.
- [R45] Source: `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (current table); AF-131 requires only that rows name the code note.
- [R46] Rationale: The existing format already satisfies "a row naming the code note", and changing it was not requested.
- [R47] Potential impact: A tooling-friendly extra column would be a format change.
- [R48] Confidence: high
- [R49] Recommended resolution: None needed unless the owner requests a format change.

## Notes

- [R50] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R51] Mark an item complete only after verifying actual implementation code and behavior.