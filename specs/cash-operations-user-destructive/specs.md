# Feature: As a cash operations user, I want destructive actions, irreversible submissions and money movement identified before any layout is composed so that risky actions are designed deliberately
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Some actions on a Cash Intelligence screen delete data, cannot be undone once submitted, or move money. This feature requires that every screen design record those actions first, as an explicit inventory, before any layout is composed. The inventory is then handed to the layout step so that placement and treatment of risky actions follow from it rather than being decided incidentally.

Expected outcome: risky actions are designed deliberately. A screen design that reaches layout without the inventory (or without an explicit "none found" statement) is rejected at design review.

This is a design-process contract on screen designs. It does not itself introduce new product screens, endpoints, or data entities.

## Scope

**In scope**
- A required "risky actions inventory" recorded in each screen design before layout work starts, covering three categories: destructive actions, irreversible submissions, and money movements.
- An explicit "none found" statement for screens that contain no such actions.
- Making the recorded inventory available to the layout step so placement and treatment follow from it.
- A design-review gate that rejects a screen design whose layout was composed without the inventory.

**Out of scope**
- Choosing the overall screen composition (covered separately, per the story's Out of Scope).
- Defining the specific confirmation, warning, or undo treatments for any individual action (not stated in the source; see Open Questions).
- TDD test artifacts and delivery timelines or sprint calendars (generation constraints).
- Building or changing any runtime product behavior, API, or data model.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the source context. The source includes only a non-normative heuristic hint of "web"; it is not used as evidence here. Application type is recorded as an Open Question.
- Delivery order: not stated.
- Golden Repo context: Cash Intelligence is delivered as a micro-frontend (React web component) served by the `api` unit of ci-service, per `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`. This is background for where screen designs are realised; it does not alter this feature's requirements.

## Actors and Permissions

| Actor | Role in this feature | Source |
|---|---|---|
| Cash operations user | Beneficiary: the user on whose behalf risky actions are designed deliberately | User story AF-165 |
| Screen designer | Records the risky actions inventory before layout | Story's Desired State ("the screen design lists…") |
| Design reviewer | Rejects a screen design composed without the inventory | Story acceptance criterion 3 |

Notes:
- Product roles in the Golden Repo are Admin, User, and Service Provider (`personas-and-roles.md`). The source does not map "cash operations user" to any of them (see OQ-012 in that file); this spec does not assume a mapping.
- Who holds the "screen designer" and "design reviewer" roles, and whether review authority is a named role or a team, is not stated (Open Question).

## Feature Development Intent

This is feature-development work on the **screen design process**, not on a runtime capability. The behavior to be built or established:
1. A defined, required step that captures destructive actions, irreversible submissions, and money movements per screen before layout work begins.
2. A defined hand-off so the layout step consumes that inventory.
3. A review gate that enforces both.

The deliverable is that every screen design carries the inventory as its first recorded content, and that layout visibly derives from it.

## UI Design & Interaction Contract

The source supports the following design-artifact contract. It does not define any end-user screen, layout, or visual treatment, and none is invented here.

**Risky actions inventory (per screen design)**
- Recorded before layout is composed.
- Three categories, each listed explicitly:
  - Destructive actions (delete data).
  - Irreversible submissions (cannot be undone once submitted).
  - Money movements.
- When a category has no entries, the design still states that none were found (the criterion is per screen design: a screen with no such actions states that none were found).
- The inventory is the first content recorded for the screen design.

**Hand-off to layout**
- The recorded actions are available to the layout step so that placement and treatment of those actions follow from them.

**Review gate**
- Design review rejects a screen design whose layout was composed without the inventory.

**Terminology and copy conventions that apply to design artifacts and any UI copy produced from them** (non-normative engineering guidance from `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, Prism 2.0 `casing.md`):
- Names (components, pages, styles, defined terms) are Title Case; ordinary language (labels, headings, buttons, messages, tooltips, descriptions) is sentence case.
- No terminal period on labels, buttons, badges, or single-phrase helper text; full-sentence descriptions and error messages take one.
- Errors say how to fix the problem.
- Numerals for countable items.
- Illustrative data is fictional; no real end-customer personal data in design files or documents.

**Export-related risk context.** Existing exports and downloads (for example the EOD CSV, audit report, ATM/TCR transaction CSVs, cash order estimate CSV) are described in `export-and-report-specifications.md`. Whether any export, download, or file upload is classified as an irreversible submission or destructive action is a classification decision for each screen's inventory and is not stated in the source (Open Question).

## API Contract

No API operation, input, output, error, idempotency rule, or integration behavior is stated for this feature in the source. None is invented. The feature is a design-process contract with no runtime API surface.

Note on existing platform behavior relevant to how a screen inventory might later classify actions (context only, not a requirement of this feature):
- Writes that carry audit rows, such as user administration, rules, assignments, recipients, schedules, service records, attachments, and vault entries, are described in `code-repo-baseline.md`, and the audit log is append-only (`audit-and-security.md`). Whether any particular write is classified destructive, irreversible, or money movement is decided per screen and is an Open Question.

## Business Logic & Rules

1. **Inventory first.** For every screen design, the inventory of destructive actions, irreversible submissions, and money movements is recorded before any layout is composed.
2. **Completeness.** The inventory lists every such action on the screen.
3. **Empty case.** If a screen has none, the design states that none were found; an absent or empty inventory is not acceptable.
4. **Hand-off.** The recorded inventory is made available to the layout step; placement and treatment of the listed actions follow from it.
5. **Gate.** A screen design whose layout was composed without the inventory is rejected at design review.
6. **Separation of concerns.** This feature governs identification and recording only. Choosing the overall screen composition is covered separately.

Related Golden Repo rules that bear on classification (informational, not new requirements):
- Cash Intelligence is an analytics product over cash records that is "read-mostly" and writes only a defined set of CI-owned data (service records, breach and alert state, user-entered vault balances, rule assignments and recipients, CI roles and access scope, own forecasts) (`architecture-overview.md`). This bounds where write-type actions can arise.
- "Money movement" in this product context is not defined in the source. The architecture describes CI as holding cash records and positions, not executing payments. Whether any CI screen action constitutes a money movement, or whether the term applies to user-entered vault balances or cash order estimates, is not stated (Open Question).

## Data Model & Validation

No new entity or field is stated in the source, and none is invented.

**Validation rules for a screen design (artifact-level)**
- The inventory section must be present.
- It must address all three categories (destructive actions, irreversible submissions, money movements), either by listing actions or by an explicit "none found" statement.
- The inventory must precede layout composition in the design record.

**Constraint from Golden Repo (non-normative guidance).** Design files and documents use fictional illustrative data only and must not contain real end-customer personal data (`prism-naming-and-casing.md`; principle P10 in `architecture-overview.md`).

How and where the inventory is stored (document, design tool, or repository field) is not stated (Open Question).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | Each screen design shall record its destructive actions, irreversible submissions, and money movements before any layout is composed. | AF-165 AC1; Key functionality 1 |
| FR-2 | The recorded inventory shall cover all three categories for the screen, and shall list every such action on the screen. | AF-165 Desired state; AC1 |
| FR-3 | A screen design containing no such actions shall state that none were found. | AF-165 AC2 |
| FR-4 | The recorded actions shall be made available to the layout step so that their placement and treatment follow from them. | AF-165 Key functionality 2 |
| FR-5 | A screen design whose layout is composed without the inventory shall be rejected at design review. | AF-165 AC3 |
| FR-6 | The inventory shall be recorded as the first content of the screen design, ahead of layout work. | AF-165 Key functionality 1 ("first"); Desired state |

## Non-Functional Requirements

The source states no performance, reliability, or operational targets for this feature. Applicable source-supported items only:

- **Clarity and testability.** Each requirement above is verifiable by inspecting a screen design for the presence, completeness, and ordering of the inventory (see Acceptance Scenarios).
- **Compliance and data handling.** Design artifacts must not contain real end-customer personal data or secrets (Golden Repo principle P10 and charter rule 4). Legal review applies to audit, security, and staff-data topics in the architecture files cited below; this feature does not change them.
- **Terminology consistency.** UI copy derived from the inventory follows the Prism casing conventions (see UI Design & Interaction Contract).

## Applicable Engineering Guidance

Non-normative engineering guidance; not promoted to requirements.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism 2.0 casing and copy rules (sentence case for ordinary language, Title Case for names, no terminal period on labels, errors state the fix, fictional illustrative data only). Applies to any UI copy or design-file naming derived from risky-action treatments.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: audit log is append-only and hash-chained; admin writes record before/after in their own transaction. Informational background when classifying write actions during inventory; legal review is required for this file's compliance topics.
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`: lists the existing exports and downloads that a screen inventory may need to classify.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: what is already built; extend it rather than re-plan it. Note that write use cases exist but have no API endpoint yet.

## Acceptance Scenarios

**Scenario 1: Screen with risky actions (happy path)**
- Given a screen design that contains a destructive action, an irreversible submission, and a money movement
- When the screen designer prepares the design before composing any layout
- Then the design lists each of those actions under its category, recorded ahead of layout, and the layout step has access to that list.

**Scenario 2: Screen with no risky actions (alternate path)**
- Given a screen design with no destructive actions, irreversible submissions, or money movements
- When the screen designer prepares the design before composing any layout
- Then the design states that none were found.

**Scenario 3: Partial categories (alternate path)**
- Given a screen design with an irreversible submission but no destructive action or money movement
- When the inventory is recorded
- Then the irreversible submission is listed and the design states that none were found for the other categories.

**Scenario 4: Layout informed by inventory (happy path)**
- Given a recorded inventory for a screen
- When the layout step begins
- Then the recorded actions are available to it, and placement and treatment of those actions follow from the inventory.

**Scenario 5: Layout composed without the inventory (failure path)**
- Given a screen design whose layout has been composed
- When design review finds no inventory (and no "none found" statement)
- Then the screen design is rejected at design review.

**Scenario 6: Inventory recorded after layout (failure path)**
- Given a screen design where the inventory appears only after layout work began
- When design review checks ordering
- Then the design is treated as composed without the inventory first and is rejected. This reading of "before any layout is composed" is to be confirmed (see Open Questions).

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-165 / Feature 10778 | FR-1: Record destructive actions, irreversible submissions, money movements before layout | AC1: Each screen design lists these before any layout is composed | Scenarios 1, 3; design-review inspection |
| AF-165 / Feature 10778 | FR-2: Inventory covers all three categories and lists every such action | AC1 | Scenarios 1, 3 |
| AF-165 / Feature 10778 | FR-3: Explicit "none found" for screens without such actions | AC2: A screen design with no such actions states that none were found | Scenarios 2, 3 |
| AF-165 / Feature 10778 | FR-4: Inventory available to the layout step | Key functionality 2 (no separate AC) | Scenario 4 |
| AF-165 / Feature 10778 | FR-5: Reject at design review if layout composed without inventory | AC3: A screen design composed without this list is rejected at design review | Scenarios 5, 6 |
| AF-165 / Feature 10778 | FR-6: Inventory recorded first, ahead of layout | Key functionality 1 ("first"); AC1 | Scenarios 1, 6 |

## Open Questions

1. **Application type and delivery order.** User-selected application types and the admitted job-settings classification are not provided, and delivery order is not stated. Only a non-normative "web" heuristic hint exists, which is not treated as evidence.
2. **Definition of "money movement" in Cash Intelligence.** The source does not define it. CI is described as read-mostly analytics over cash records. Which actions, if any (for example user-entered vault balances, cash order estimates, replenish schedules), count as money movement is undecided.
3. **Classification of existing actions.** Which existing or planned actions are destructive or irreversible (for example deleting a rule, assignment, recipient, or service-record attachment, signing out, sensitive exports, file uploads) is not stated and must be decided per screen.
4. **Where and how the inventory is recorded.** The source does not say which artifact holds the inventory (design document, design tool, repository field), nor its required format or template.
5. **Design review authority and process.** Who the design reviewer is, what review forum applies, and how rejection is recorded and resolved are not stated.
6. **Definition of "before any layout is composed."** The source does not say how ordering is evidenced (for example version history or a review checklist), nor how to treat a design where layout and inventory were edited concurrently. Scenario 6 reflects the stricter reading and needs confirmation.
7. **Actor mapping.** "Cash operations user" is not mapped to Admin, User, or Service Provider (open question OQ-012 in the Golden Repo). It is also unclear whether the screen designer and design reviewer correspond to any product role or are outside the product's role model.
8. **Applicability to existing screens.** Whether the requirement applies retroactively to already-designed or already-built pages (for example Inventory, Overstock, Usage, Settings), or only to new and changed screen designs, is not stated.
9. **Treatment of identified actions.** The source says placement and treatment "follow from" the inventory but defines no required treatments (confirmation, warning, undo, separation). The specific treatments are covered by other work and are not defined here.
10. **Relationship to the separate composition work.** The story excludes "choosing the overall screen composition, which is covered separately," but the interface between this inventory and that work (inputs and outputs) is not specified.

## Source References

- Feature 10778; User Story AF-165 (state: New), including its three acceptance criteria, Context and Background, Desired State, Key Functionality, and Out of Scope.
- Internal generation constraints and user clarification ("Generate everything, one spec per work-item group"): used only to shape scope and exclusions, not copied into requirements.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`
- Other selected Golden Repo files were reviewed and judged not applicable to this design-process feature, so they are not cited as requirement sources.