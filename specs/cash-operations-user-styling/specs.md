# Feature: As a cash operations user, I want styling outside Prism reported as a defect so that deviations from the design system are corrected
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

This feature establishes a defect-reporting rule for the Cash Intelligence (CI) user interface: any styling on a Cash Intelligence screen that does not originate from Prism components or `--prism-*` design tokens is recorded as a defect and tracked to resolution. Each defect identifies the affected screen and the specific element carrying the non-Prism styling. A screen that uses only Prism components and `--prism-*` tokens produces no styling defect.

The business problem is design-system drift: screens with styling outside Prism break visual consistency with the KBOP shell. The expected outcome is that deviations are detected during specification review or build review, raised as traceable defects, and corrected, so that every CI screen remains consistent with the Prism design system.

## Scope

**In scope**
- Raising a defect when a Cash Intelligence screen contains styling not sourced from Prism components or `--prism-*` tokens.
- Defect content: each defect identifies the screen and the element carrying the non-Prism styling.
- Detection points named by the source: specification review and build review.
- Tracking each raised defect to resolution.
- The negative case: a screen using only Prism components and `--prism-*` tokens raises no styling defect.

**Out of scope**
- Defining or changing the Prism design system itself (owned by the Prism 2.0 repository; the Golden Repo copy is a verbatim, non-edited reference).
- Automated tooling, linters, CI pipeline gates, or scanners for detecting non-Prism styling (not stated in the source; see Open Questions).
- Defect severity, priority, SLA, or assignment rules (not stated in the source).
- Functional behavior of any individual CI page or widget.
- Product delivery timelines or sprint calendars (explicit non-goal of the generation).
- TDD test artifacts (explicit non-goal of the generation).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification were provided in the source. A heuristic hint suggested "web"; this is non-normative and is not treated as a requirement. The frontend is described in the Golden Repo as a React web component (`kbop-cash-intelligence`) on a vendored Prism copy, but the platform and delivery context for this governance-style rule beyond that is recorded under Open Questions.

## Actors and Permissions

| Actor | Role in this feature | Source support |
|---|---|---|
| Cash operations user | Beneficiary and requester: wants styling deviations reported as defects so they are corrected | User story AF-164 |
| Reviewer performing specification review / build review | Raises the defect when non-Prism styling is found | "Non-Prism styling found during specification review or build review is raised as a defect" (the specific reviewer role is not named) |

Permissions: the source states no access restrictions on who may raise or view styling defects. The reviewer role(s) and defect-tracker permissions are recorded as an Open Question. The CI product roles (Admin, User, Service Provider) in the Golden Repo govern page access, not defect raising.

## Feature Development Intent

This is feature-development work to introduce a design-system conformance rule for Cash Intelligence screens. Behavior to be delivered:
- A conformance check applied at specification review and build review that classifies each screen's styling as Prism-sourced (Prism components or `--prism-*` tokens) or non-Prism.
- A defect-raising behavior for non-Prism styling, carrying screen and element identification.
- Tracking of each defect to resolution.

The delivered outcome is that deviations from the design system are surfaced as defects and corrected, keeping CI consistent with the KBOP shell.

## UI Design & Interaction Contract

This feature governs how existing and future CI screens are styled; it does not introduce a new screen or interaction of its own.

- **Conformance standard:** all styling on a Cash Intelligence screen must come from Prism components or `--prism-*` tokens (source: AF-164 description and acceptance criteria).
- **Prism naming and casing (applicable guidance, non-normative engineering guidance):** the Golden Repo carries the verbatim Prism `casing.md` (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). Relevant points when judging conformance: the primary colour role is `primary` (there is no `brand` token); semantic colours follow `{bg|fg|border}/{family}/{role}[-{state}]`; labels, headings, buttons, messages and tooltips use sentence case; names (components, styles) use Title Case. Whether casing/copy deviations are themselves treated as "styling outside Prism" for this feature is not stated and is recorded as an Open Question.
- **Frontend baseline:** the micro-frontend is built on a vendored Prism copy (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, temporary measure TM-07).
- No new screens, layouts, navigation, validation messages, or accessibility behaviors are specified by the source for this feature.

## API Contract

No API operations, inputs, outputs, errors, or integrations are specified by the source for this feature. The defect-reporting mechanism (tracker, endpoint, or integration) is not stated. See Open Questions. No endpoints are defined by this spec.

## Business Logic & Rules

1. **BR-1 (Non-Prism styling raises a defect):** If a Cash Intelligence screen contains styling that is not from Prism components or `--prism-*` tokens, a defect is raised for that screen.
2. **BR-2 (Defect identification):** Each defect identifies (a) the screen and (b) the element carrying the non-Prism styling.
3. **BR-3 (Conforming screens are clean):** A screen that uses only Prism components and `--prism-*` tokens produces no styling defect.
4. **BR-4 (Detection points):** Non-Prism styling found during specification review or build review is raised as a defect.
5. **BR-5 (Tracked to resolution):** A raised defect remains tracked until the non-Prism styling is resolved (corrected to Prism components/tokens).

Exception handling, severity classification, waiver/exception processes, and resolution criteria beyond "corrected to Prism" are not stated; see Open Questions.

## Data Model & Validation

The source implies a minimal defect record but does not define a schema. Source-supported attributes only:

| Attribute | Description | Validation (source-supported) |
|---|---|---|
| Screen | The Cash Intelligence screen on which non-Prism styling was found | Required; every defect must identify the screen (AC 2) |
| Element | The element on that screen carrying the non-Prism styling | Required; every defect must identify the element (AC 2) |
| Status / resolution | Tracked to resolution | Defect must be trackable until resolved (description) |

No field names, identifiers, types, retention, or storage location are specified; these are Open Questions. No new CI database tables are implied by this feature.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | When a Cash Intelligence screen contains styling that is not from Prism components or `--prism-*` tokens, the process shall raise a defect for that screen. | AF-164 AC 1 |
| FR-2 | Each raised defect shall identify the screen and the element carrying the non-Prism styling. | AF-164 AC 2 |
| FR-3 | A screen that uses only Prism components and `--prism-*` tokens shall produce no styling defect. | AF-164 AC 3 |
| FR-4 | Non-Prism styling found during specification review shall be raised as a defect. | AF-164 description (Key Functionality) |
| FR-5 | Non-Prism styling found during build review shall be raised as a defect. | AF-164 description (Key Functionality) |
| FR-6 | A raised styling defect shall be tracked to resolution. | AF-164 description (Desired State) |

## Non-Functional Requirements

- **Consistency:** CI screens shall remain consistent with the KBOP shell by sourcing all styling from Prism (source: Context & Background).
- **Traceability:** defects shall be identifiable by screen and element so they can be located and corrected (AC 2).
- No performance, availability, security, compliance, accessibility, or observability targets are stated for this feature in the source. Audit/security guidance in the Golden Repo (`audit-and-security.md`) concerns CI data and is not applicable to this governance rule; it is intentionally not applied.

## Applicable Engineering Guidance

Non-normative engineering guidance selected with this job (does not create requirements):

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: verbatim Prism naming/casing rules (token naming, `primary` colour role, sentence-case copy). Useful when reviewers decide what constitutes Prism-conformant styling.
- `cash-intelligence-golden-repo/repo-manifest.yaml`: references `astra.yaml` as the `prism_ui_context_pack` (no selection page yet).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: states the frontend (`frontend/`) is built on a vendored Prism copy; the generated work should extend it rather than plan it again.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: describes the frontend skeleton on Prism React and the developer harness; the harness is for developers and is not QA's test environment (DEC-031).

## Acceptance Scenarios

**Scenario 1: Non-Prism styling raises a defect (happy path for defect raising)**
- Given a Cash Intelligence screen that contains an element styled with something that is not a Prism component or a `--prism-*` token
- When the screen is examined during specification review or build review
- Then a defect is raised for that screen
- And the defect identifies the screen and the element carrying the non-Prism styling

**Scenario 2: Conforming screen produces no defect**
- Given a Cash Intelligence screen whose styling comes only from Prism components and `--prism-*` tokens
- When the screen is examined during specification review or build review
- Then no styling defect is raised for that screen

**Scenario 3: Detection during specification review**
- Given non-Prism styling described or specified for a Cash Intelligence screen
- When specification review is performed
- Then a defect is raised identifying the screen and element

**Scenario 4: Detection during build review**
- Given a built Cash Intelligence screen containing non-Prism styling
- When build review is performed
- Then a defect is raised identifying the screen and element

**Scenario 5: Multiple deviations on one screen**
- Given a screen with non-Prism styling on more than one element
- When the screen is reviewed
- Then a defect is raised for the screen, and each affected element is identifiable from the defect(s) (exact one-defect-per-screen versus one-per-element granularity is an Open Question)

**Scenario 6: Defect tracked to resolution**
- Given a raised styling defect
- When the non-Prism styling is corrected to use Prism components or `--prism-*` tokens
- Then the defect is resolved and no further defect is raised for that screen on re-review

**Scenario 7: Incomplete defect is not valid (failure path)**
- Given a styling defect that does not identify the screen or the element
- When the defect is reviewed for completeness
- Then it does not satisfy this feature's defect-identification requirement (AC 2)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-164 | FR-1: Raise a defect for a screen containing non-Prism styling | AC 1: defect raised when styling is not from Prism components or `--prism-*` tokens | Scenarios 1, 3, 4 |
| AF-164 | FR-2: Defect identifies screen and element | AC 2: each defect identifies the screen and the element with non-Prism styling | Scenarios 1, 5, 7 |
| AF-164 | FR-3: Conforming screen produces no defect | AC 3: Prism-only screen produces no styling defect | Scenario 2 |
| AF-164 | FR-4: Detection at specification review | Key Functionality: found during specification review is raised as a defect | Scenario 3 |
| AF-164 | FR-5: Detection at build review | Key Functionality: found during build review is raised as a defect | Scenario 4 |
| AF-164 | FR-6: Defect tracked to resolution | Desired State: recorded as a defect and tracked to resolution | Scenario 6 |
| Feature 10777 | Parent feature intent: report styling outside Prism as a defect | AC 1–3 above | Scenarios 1–7 |

## Open Questions

1. **Reviewer role and permissions:** Who performs specification review and build review, and who may raise, view, and close styling defects? (Actors are not defined beyond "cash operations user".)
2. **Defect tracking system:** Which tool or tracker records and tracks these defects, and does any API/integration or field schema apply?
3. **Defect granularity:** Is one defect raised per screen, or one per non-conforming element? (AC says "a defect is raised for that screen" and "each such defect identifies the screen and the element".)
4. **Detection method:** Is detection manual (reviewer inspection), automated (linting/scanning), or both? The source names only review activities.
5. **Definition of "styling outside Prism":** Does this include hard-coded colours/spacing, custom CSS, third-party component libraries, inline styles, and non-Prism-conformant casing/copy (per the Prism casing guide), or only visual styling? Are Prism-component overrides allowed?
6. **Resolution and closure criteria:** What constitutes "resolved", who verifies it, and is a waiver/exception process permitted?
7. **Severity, priority, and SLA:** Are defects classified or time-bound?
8. **Scope of screens:** Which Cash Intelligence screens are in scope (all CI pages, including Settings and Profile, and any future ones)?
9. **Prism version/baseline:** Which Prism release defines "Prism components and `--prism-*` tokens" for conformance, given the frontend currently uses a vendored Prism copy (TM-07) and Prism is refreshed per Prism release?
10. **Applicable platform/application type:** No user-selected application types or job-settings classification were supplied; confirm the web (micro-frontend) context applies.

## Source References

**Feature / user story**
- Feature 10777: "As a cash operations user, I want styling outside Prism reported as a defect so that deviations from the design system are corrected"
- User story AF-164 (state: New), including its three acceptance criteria, description, context, desired state, and key functionality

**Golden Repo files used**
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism token naming, `primary` colour role, sentence-case copy rules (applicable guidance)
- `cash-intelligence-golden-repo/repo-manifest.yaml`: `prism_ui_context_pack: astra.yaml`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: frontend built on a vendored Prism copy (TM-07); extend existing code rather than re-plan
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: frontend skeleton on Prism React; developer harness versus QA environment (DEC-031)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`: CI roles (Admin, User, Service Provider) and actor wording (reviewed; "cash operations user" is not mapped to a role, see Open Questions)

**Reviewed and intentionally not applied (not applicable to this governance rule):** `audit-and-security.md`, `ddl-deviations.md`, `freshness-options.md`, `extension-points.md`, `export-and-report-specifications.md`, and the page requirement registers (`req-historic-eod-inventory.md`, `req-tcr-usage-health.md`), as they concern CI data, ingestion, and page behavior rather than design-system conformance.