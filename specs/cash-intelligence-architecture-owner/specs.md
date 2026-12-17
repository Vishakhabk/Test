# Feature: As a Cash Intelligence architecture owner, I want each departure of the built DDL from its design sections recorded as a row naming the code note so that the design record stays traceable to the code
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence (CI) is built from an approved design baseline (the architecture sections, approved as DEC-006). The built DDL in the code repository can depart from a design section it implements, or fill a gap the section leaves open. Under approved decision DEC-027 (2026-11-21), each such departure or gap-fill is recorded as one row in the DDL deviations register. Each row names the note in the code (for example `D-A3`, `D-B21`, `D-F1`) that describes the deviation, so that the design record stays traceable to the code.

This feature delivers the rule and the means to check it: every departure and gap-fill in the built DDL has a register row, every row names a note that exists in the code repository, and any departure or gap-fill without a row is reported as an incomplete record.

Outcome: the Cash Intelligence architecture owner can look at any deviation in the built DDL and find its row in `ddl-deviations.md`, and can look at any row and find the note in the code that describes it.

## Scope

**In scope**
- Adding one register row for each departure of the built DDL from a design section it implements.
- Adding one register row for each gap in a design section that the built DDL fills.
- Each row naming the note in the code that describes the deviation.
- Verifying that a note named in a row can be located in the code repository.
- Reporting a departure or gap-fill that has no row as an incomplete record.

**Out of scope**
- Removal of deviations that should no longer stand, which is covered by a separate story (a deviation that should no longer stand is changed in the code and removed from the register).
- Changing the architecture design sections themselves.
- Designed-but-not-yet-built items (the staging version guard, staging retention, the source-count and content-digest reconciliation checks, backfill requests and runs; DEC-026), which are listed separately in the register and are not deviations of built DDL.
- Any business-feature, page or API behavior of CI.
- TDD test artifacts and product delivery timelines (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: monolith.
- User-selected application types: not stated in the source context. See Open Questions.
- The deviation record is a Golden Repo document (`ddl-deviations.md`) in the `data/` area. The notes live in the code repository `cash-intelligence-code-repo`, in the `db/` folder (Flyway changesets).
- The target database is MySQL 8 with logical areas implemented as table-name prefixes in one database per tenant (architecture overview, decisions B and H).

## Actors and Permissions

| Actor | Role in this feature |
|---|---|
| Cash Intelligence architecture owner | Owns the design record and the deviation register; approves rows; is the story's actor |
| Developer / coding agent (implied by the code repository workflow) | Writes DDL changesets and the code notes that describe a deviation |

Permissions: the register is owned by the Cash Intelligence architecture owner (`owner_role` in the register's metadata). Who may edit the register, who reviews register changes, and whether a developer may add a row without the owner's approval are not stated. See Open Questions.

## Feature Development Intent

This is feature-development work on the design record and its traceability to code. It must establish that:
- the built DDL's departures and gap-fills are all captured, not only those a developer happens to remember;
- each captured deviation names a locatable code note, so a reader can move from the design record to the code;
- an uncaptured deviation is detectable and reported rather than silently missing.

The delivered outcome is a complete, checkable deviation register with the behavior described under Functional Requirements.

## UI Design & Interaction Contract

No screens or interactions are defined for this feature in the source. The deviation record is a Markdown document in the Golden Repo, and no CI page, widget or UI element is specified. Presentation of the "incomplete record" report is not stated. See Open Questions.

## API Contract

No API operations, inputs, outputs or errors are defined for this feature. The CI service API contract (`ci-service-api.openapi.yaml`) is not shown to apply to the deviation register, and no endpoint is invented here. See Open Questions.

## Business Logic & Rules

1. **DEC-027 (approved 2026-11-21).** Where the built DDL departs from, or fills a gap in, the design sections it implements, each such deviation is a row in the register, and each row names the note in the code (search the code repository's `db/` for it).
2. **Two kinds of deviation.** A *departure* is where the built DDL differs from what a design section states. A *gap-fill* is where a design section is silent or incomplete and the built DDL supplies the missing detail. Both require a row.
3. **Row anatomy.** Each row carries: Note (the code note identifier), Design section, What the DDL does, and Why. Existing rows illustrate the shape (for example D-A3 names §14.1 and §6; D-B22 names §10.2).
4. **Note naming.** Existing notes use identifiers of the form `D-A*`, `D-B*` and `D-F*`. The rule for assigning a new identifier (series letter and numbering) is not stated. See Open Questions.
5. **Locatability.** A note named in a row must be findable in the code repository, searching `db/` (the deviation notes `D-A*`, `D-B*`, `D-F*` live in the changesets).
6. **Completeness check.** A departure or gap-fill that has no row in the register is reported as an incomplete record.
7. **Register is part of the design.** Per the register's own header, each row "is part of the design". A deviation that should no longer stand is changed in the code and removed from the register; that removal is a separate story.
8. **Not-yet-built items are not deviations.** The register separately lists designed-but-not-yet-built items (DEC-026, tracked in the code repository's `TEMPORARY-MEASURES.md`). They do not need deviation rows.
9. **Precedence.** The architecture is the approved design baseline, and a spec that needs something different is a change to the architecture first (GOV-CI-004). A deviation row records where built DDL differs; it does not change the design section itself.

## Data Model & Validation

The register is a document (`cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`), not a database table. Its row structure is:

| Column | Content | Validation |
|---|---|---|
| Note | Identifier of the note in the code (for example `D-A3`) | Required; must be locatable in the code repository's `db/`; must be unique per row |
| Design section | The architecture section(s) the DDL implements (for example `§14.1, §6`) | Required |
| What the DDL does | The departure or gap-fill, stated concretely | Required |
| Why | The reason for the deviation | Required |

Document metadata (`id: DAT-KIN-CI-120`, `status: approved`, `last_updated`, `source_refs`) is maintained by the register owner. The `last_updated` date on the document when rows are added is expected to change, but the rule for updating it is not stated.

No other entities or fields are introduced. Uniqueness of the Note identifier across rows, and whether a note may be named by more than one row, are not stated. See Open Questions.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The deviation register shall contain one row for each departure of the built DDL from a design section that it implements. |
| FR-2 | The deviation register shall contain one row for each gap in a design section that the built DDL fills. |
| FR-3 | Every register row shall name the note in the code that describes the deviation, in its Note column. |
| FR-4 | The note named in a register row shall be locatable in the code in the code repository (searching the repository's `db/`). |
| FR-5 | A departure or gap-fill that has no row in the register shall be reported as an incomplete record. |
| FR-6 | Every register row shall also state the design section implemented, what the DDL does, and why (the existing register's column set). |
| FR-7 | The register shall not carry rows for designed-but-not-yet-built items; those remain in the register's separate not-yet-built statement. |

## Non-Functional Requirements

- **Traceability.** A reader can move in both directions: from a deviation in the code to its register row (via the note), and from a register row to the note in the code (FR-3, FR-4).
- **Verifiability.** The completeness and locatability checks (FR-4, FR-5) must be repeatable by anyone with access to the code repository and the register, with a deterministic outcome. The mechanism (manual review, script, pipeline lane) is not stated. See Open Questions.
- **Data handling.** The register contains design and code references only. No tenant, staff or end-customer personal data, and no secrets, belong in it (Golden Repo Charter rule 4; architecture principle P10).
- **Governance.** The register follows Golden Repo content rules: an accountable owner approves content, unknowns stay open questions, and the register is retrieval-friendly and non-duplicative (Golden Repo Charter).
- **Authority.** A row must not contradict the design sections or the code. Where a row and the code differ, the discrepancy is a defect to resolve through the architecture owner.

## Applicable Engineering Guidance

Non-normative engineering guidance, not a requirement:
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`: the existing register, its row structure and the DEC-027 rule. It is the artifact this feature extends.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: the design baseline (DEC-006) and the section map to which "Design section" values refer; it lists the register as the place that records deviations (DEC-027).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: describes the code repository's `db/tenant/`, `db/catalog/` and `db/audit-archive/` changesets and states that the architecture and requirements win where they differ.
- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`: content rules (traceability, no unsupported claims, draft until approved).

## Acceptance Scenarios

**Scenario 1: A departure is recorded**
- Given the built DDL departs from a design section it implements (for example a table keyed differently from the design),
- When the architecture owner reviews the deviation register,
- Then the register has a row for that departure, naming the design section, what the DDL does, why, and the code note.

**Scenario 2: A gap-fill is recorded**
- Given a design section is silent on a detail (for example a key or a table) and the built DDL supplies it,
- When the register is reviewed,
- Then the register has a row for that gap-fill naming the code note.

**Scenario 3: Every row names a note**
- Given the register contains rows,
- When each row is inspected,
- Then every row's Note column names the note in the code, and none is blank.

**Scenario 4: A named note can be found**
- Given a register row names a note (for example `D-A3`),
- When a reader searches the code repository's `db/` for that note,
- Then the note is found and describes the deviation the row states.

**Scenario 5: A note that cannot be found (failure path)**
- Given a register row names a note that does not exist in the code repository,
- When the locatability check is performed,
- Then the row is reported as failing the check and the record is not considered complete.

**Scenario 6: A departure with no row is reported (failure path)**
- Given the built DDL contains a departure from a design section and the register has no row for it,
- When the completeness check is performed,
- Then the departure is reported as an incomplete record.

**Scenario 7: A gap-fill with no row is reported (failure path)**
- Given the built DDL fills a gap in a design section and the register has no row for it,
- When the completeness check is performed,
- Then the gap-fill is reported as an incomplete record.

**Scenario 8: Deviation removal is not part of this feature (boundary)**
- Given a deviation should no longer stand,
- When the register is updated under this feature,
- Then no row is removed by this feature; removal is handled by the separate story.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-131 / AC-1 | FR-1: row for each departure from a design section | Each departure of the built DDL from a design section it implements has a row in the deviation record | Scenario 1, Scenario 6 |
| US AF-131 / AC-2 | FR-2: row for each gap-fill | Each gap in a design section that the built DDL fills has a row in the deviation record | Scenario 2, Scenario 7 |
| US AF-131 / AC-3 | FR-3, FR-6: every row names the code note | Every record row names the note in the code that describes the deviation | Scenario 3 |
| US AF-131 / AC-4 | FR-4: named note is locatable | The note named in a record row can be located in the code in the code repository | Scenario 4, Scenario 5 |
| US AF-131 / AC-5 | FR-5: uncaptured deviation reported | A departure or gap-fill that has no row in the record is reported as an incomplete record | Scenario 6, Scenario 7 |
| US AF-131 (out of scope) / DEC-027 | FR-7 and Business Logic rules 7–8 | Removal of deviations is handled by a separate story; not-yet-built items are listed separately | Scenario 8 |

## Open Questions

1. **Application type.** No user-selected application type or admitted job-settings classification is given for this feature. Is it purely a documentation/governance artifact, or does it include tooling in the code repository?
2. **Report format and mechanism.** How is an "incomplete record" reported (CI pipeline failure, a generated report, a review checklist, a script)? Who receives it, and when is the check run (per merge request, on release, on demand)?
3. **How departures and gap-fills are identified.** Is the set of deviations determined by a developer declaring them in code notes, or by a comparison of the built DDL against the design sections? The source does not say what the "complete set" is measured against.
4. **Note format and location.** What is the required format of a code note (comment syntax, header, identifier pattern) and in which files (changesets under `db/tenant/`, `db/catalog/`, `db/audit-archive/`) must it appear? The existing series `D-A*`, `D-B*`, `D-F*` is observed but the assignment rule for new identifiers (series letter, numbering, retired numbers such as D-A1, D-A2) is not stated.
5. **Uniqueness and multiplicity.** May one note be named by more than one row, or one row name more than one note? Must note identifiers be unique across the register?
6. **Permissions and review.** Who may add or edit rows, and does adding a row require the architecture owner's approval? The register has an `owner_role` of Cash Intelligence architecture owner, but the change process is not stated beyond the architecture change rule (GOV-CI-004).
7. **Locatability scope.** "Located in the code repository" is stated; is it searched only under `db/`, or anywhere in the repository? Should a note that exists only in a closed or unmerged branch count as locatable?
8. **Metadata maintenance.** Must `last_updated` (and any version marker) in the register's metadata change whenever rows are added, and who maintains it?
9. **Legal/compliance review.** Does the register fall under any review requirement? The source states none for this document, unlike the audit and security architecture file.

## Source References

- Feature 10744; User Story US AF-131 (state New), including its five acceptance criteria, context, desired state, key functionality and out-of-scope statement.
- Decision DEC-027 (approved 2026-11-21), as stated in US AF-131 and in the register.
- Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (the DDL deviations register: row structure, existing notes D-A*, D-B*, D-F*, the not-yet-built statement; DEC-026 and DEC-027).
- Golden Repo: `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (design baseline DEC-006, section map, and the register's listing as the DDL deviations record).
- Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (code repository `db/` layout; "architecture wins where they differ").
- Golden Repo: `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` (content rules: traceability, open questions, no secrets or personal data).
- Golden Repo: `cash-intelligence-golden-repo/repo-manifest.yaml` (code repository location and authoritative systems).