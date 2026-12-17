# Feature: As a cash operations user, I want ATMs projected to be empty before their next scheduled order to be flagged automatically so that I can act before they run out of cash
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users need advance warning when an ATM will run out of cash before its next scheduled cash order arrives. This feature adds an automatic flag on each ATM whose projected empty date falls before its next scheduled order date. The flag is computed by the system from the ATM's forecast and order schedule, and it requires no ATM Cash Level Status configuration by an administrator.

Expected outcome: a cash operations user can see which ATMs are at risk of running out of cash ahead of their next order, and can act before the ATM runs empty.

Primary source: User Story AF-115 (Feature 10728).

## Scope

**In scope**
- Comparing each ATM's projected empty date with its next scheduled order date.
- Flagging an ATM when its projected empty date is earlier than its next scheduled order date.
- Not flagging an ATM when its projected empty date is on or after its next scheduled order date.
- Applying the flagging logic with no admin configuration of ATM Cash Level Status.

**Out of scope**
- Admin-configurable thresholds for ATM Cash Level Status (explicitly out of scope in AF-115).
- Any control for ATM Cash Level Status within Settings.
- Flagging of device types other than ATMs (no source support).
- TDD test artifacts and delivery timelines (generation non-goals).

## Application Type & Platform Context

- User-selected architecture style: monolith.
- User-selected application types: not provided. The application type is not stated in the backlog (the heuristic hint is "unknown"). See Open Questions.
- The Golden Repo describes Cash Intelligence as a web micro-frontend (React web component) served by the `ci-service` API unit, with background evaluation in the `jobs` unit. This is cited as non-normative engineering guidance, not as a requirement of this feature.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Cash operations user | AF-115 | Views flagged ATMs and acts on them. |
| System | AF-115 ("The system flags...") | Performs the comparison and flagging without human configuration. |
| Admin | AF-115 (negative requirement) | Has no ATM Cash Level Status threshold control; no admin setup is required for flagging. |

Per the Golden Repo, the Admin and User roles can access all analytics pages, and a User's analytics are scoped to assigned branches/sites. Whether a "cash operations user" maps to the Admin or User role is not stated (Golden Repo OQ-012). See Open Questions.

## Feature Development Intent

This is feature-development work: new behavior must be built so that ATMs are classified automatically against their next scheduled order. Today an ATM that will run out of cash before its next order has no automatic flag, so a user must inspect forecasts and order dates manually.

Behavior to deliver:
- A system-evaluated flag per ATM, driven only by the relationship between the ATM's projected empty date and its next scheduled order date.
- No dependency on any administrator-set threshold for ATM Cash Level Status.

## UI Design & Interaction Contract

The user story does not define screens, layouts, flag styling, copy, or navigation for the flag. The following source-supported constraints apply:

- Settings must not contain any threshold control for ATM Cash Level Status (AF-115 acceptance criterion).
- Where UI text is written for this feature, the Golden Repo Prism naming and casing guidance applies as non-normative guidance: labels, headings, buttons, messages, and tooltips use sentence case; names of components or pages use Title Case; no trailing colons on form labels; no terminal period on labels, badges, or single-phrase helper text; numerals for countable values (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).

Where the flag appears, its visual treatment, its label text, and any filtering or sorting by flag are not specified. See Open Questions.

## API Contract

The user story defines no API operations, inputs, outputs, or errors. No endpoints, methods, or schemas are specified here.

The Golden Repo states that API contracts are governed by `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`. That content was truncated in the provided source context, so no operation from it is reproduced. Whether this feature requires a new or changed operation, and its shape, is an Open Question.

## Business Logic & Rules

**BR-1: Flag condition.** For each ATM, compare its projected empty date with its next scheduled order date. If the projected empty date is earlier than the next scheduled order date, the ATM is flagged (AF-115).

**BR-2: No-flag condition.** If the projected empty date is on or after the next scheduled order date, the ATM is not flagged (AF-115).

**BR-3: No configuration dependency.** The flagging applies without any ATM Cash Level Status configuration set by an admin. No threshold or setting for ATM Cash Level Status is needed (AF-115).

**BR-4: Device scope.** The flag applies to ATMs. The Golden Repo states that ATMs are fed from the Cash Optimizer (CO) path and that "days until empty" is held in the device projection (`cash.device_projection`), refreshed after each feed run for touched devices (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`).

**Golden Repo alignment (non-normative):**
- The Golden Repo establishes that an ATM's "current" inventory is the last approved EOD, with CO forecast values loaded for ATMs (`freshness-options.md`; `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`, decision E and §7 reference). The source of the projected empty date for an ATM is therefore the loaded CO forecast and the device projection. The exact field is not named in the user story. See Open Questions.
- The Golden Repo's configurable default thresholds are documented in `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`. That file was not provided in full, so no threshold value is carried over. AF-115 explicitly removes thresholds for this flag.

## Data Model & Validation

The user story introduces no new fields. Referenced data concepts (source-supported by AF-115):
- ATM projected empty date.
- ATM next scheduled order date.

Golden Repo context (non-normative): a device projection structure exists that holds days until empty (`freshness-options.md`), and the CI design states every value must have a registered origin and that values lacking a source are stored as NULL rather than imputed (architecture-overview principle P12 and decision G).

Validation rules derived from the source:
- If either date is unavailable for an ATM, the flag outcome is not defined by the source. See Open Questions.
- ATMs with no scheduled order are not addressed by the source. See Open Questions.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The system shall flag an ATM whose projected empty date is earlier than its next scheduled order date. | AF-115 AC1 |
| FR-2 | The system shall not flag an ATM whose projected empty date is on or after its next scheduled order date. | AF-115 AC2 |
| FR-3 | The system shall apply the flagging logic without any ATM Cash Level Status configuration being set by an admin. | AF-115 AC3 |
| FR-4 | The Settings area shall not contain a threshold control for ATM Cash Level Status. | AF-115 AC4 |
| FR-5 | The system shall evaluate the comparison for each ATM. | AF-115 Key Functionality |

## Non-Functional Requirements

The user story states no performance, accessibility, reliability, security, or compliance targets. No numeric targets are specified here.

Non-normative Golden Repo context: access to analytics data is scoped by the signed-in user's assigned branches/sites and is fail-closed; a flagged ATM must therefore only be visible to users whose scope includes it (`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`; `architecture-overview.md`, principle P9). Whether the flag has a freshness target is an Open Question, since the Golden Repo notes the PRD defines no freshness target.

## Applicable Engineering Guidance

Non-normative engineering guidance only. None of these items is a requirement of this feature.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism 2.0 naming and casing rules for any UI text added.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: describes how device projections are refreshed after feed runs and that ATM "current" is based on the last approved EOD.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: principles that derived values are computed at request time except rule/alert state and device projections, and that every value has a registered origin.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: states that Built items are extended rather than re-planned; the projection job and rule evaluator are listed as Built in `jobs` and `common/rules`.

## Acceptance Scenarios

**Scenario 1: ATM projected to be empty before next order is flagged**
- Given an ATM with a projected empty date of a given day and a next scheduled order date later than that day
- When the system evaluates the ATM
- Then the ATM is flagged.

**Scenario 2: ATM projected to be empty on the next order date is not flagged**
- Given an ATM whose projected empty date equals its next scheduled order date
- When the system evaluates the ATM
- Then the ATM is not flagged.

**Scenario 3: ATM projected to be empty after next order is not flagged**
- Given an ATM whose projected empty date is later than its next scheduled order date
- When the system evaluates the ATM
- Then the ATM is not flagged.

**Scenario 4: Flagging requires no admin configuration**
- Given a tenant where no admin has set any ATM Cash Level Status configuration
- When the system evaluates an ATM whose projected empty date is earlier than its next scheduled order date
- Then the ATM is flagged.

**Scenario 5: No threshold control in Settings**
- Given an admin opens Settings
- When the admin reviews the available controls
- Then no threshold control for ATM Cash Level Status is present.

**Failure and edge paths** (outcomes not defined by the source) are listed under Open Questions.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-115 | FR-1: Flag ATM when projected empty date is before next scheduled order date | AF-115 AC1 | Acceptance Scenario 1 |
| AF-115 | FR-2: Do not flag ATM when projected empty date is on or after next scheduled order date | AF-115 AC2 | Acceptance Scenarios 2, 3 |
| AF-115 | FR-3: Flagging applies without admin ATM Cash Level Status configuration | AF-115 AC3 | Acceptance Scenario 4 |
| AF-115 | FR-4: Settings contains no ATM Cash Level Status threshold control | AF-115 AC4 | Acceptance Scenario 5 |
| AF-115 | FR-5: Evaluate comparison for each ATM | AF-115 Key Functionality | Acceptance Scenarios 1 to 4 |

## Open Questions

1. **Application type.** What application type(s) does this feature target (web, mobile, other)? No user-selected application type was provided and the platform hint is "unknown".
2. **Actor mapping.** Is "cash operations user" the Admin role, the User role, or a separate role? (Golden Repo OQ-012 notes the stories do not map actor labels to roles.)
3. **Where the flag is shown.** Which pages or widgets display the flag (for example Current Device Inventory, Cash Order Management, Dashboard)? The user story does not name a surface.
4. **Flag presentation.** What is the visual treatment, label text, tooltip, and accessibility behavior of the flag?
5. **Filtering and sorting.** Can users filter or sort ATMs by flag status?
6. **Source of the projected empty date.** Which field supplies the projected empty date for an ATM (for example CO forecast, device projection days until empty), and how is it converted to a date?
7. **Source of the next scheduled order date.** Which field or schedule supplies the next scheduled order date for an ATM?
8. **ATMs with no scheduled order.** Is an ATM with no next scheduled order flagged, not flagged, or shown as unknown?
9. **Missing or unavailable projection.** How is an ATM treated when no projected empty date can be computed (for example insufficient history, or no CO forecast)?
10. **ATM already empty.** How is an ATM that is already empty or whose projected empty date is in the past handled?
11. **Date granularity and time zone.** Is the comparison made by calendar date or by timestamp, and in which time zone (branch zone or tenant zone)?
12. **Evaluation timing and freshness.** When is the flag recalculated (after each feed run, on a schedule, or on request), and what freshness is expected? The PRD defines no freshness target.
13. **API support.** Does the feature need a new or changed API operation, or does it extend an existing one? The OpenAPI file content was not provided.
14. **Notification.** Should flagging also raise an alert or notification, or is it display-only? The user story does not mention alerts.
15. **Role and scope visibility.** Confirm that a flag is visible only to users whose assigned branches/sites include the ATM, and whether Service Provider users ever see it.
16. **Relationship to existing threshold settings.** The Golden Repo lists configurable default thresholds in `default-threshold-settings.md`, which was not provided in full. Confirm that none of those thresholds feed this flag and that no existing ATM-related threshold is retired or reused.
17. **Existing behavior.** Does an existing "ATM Cash Level Status" classification already exist in the product that this flag replaces or extends?

## Source References

- Feature ID 10728: "As a cash operations user, I want ATMs projected to be empty before their next scheduled order to be flagged automatically so that I can act before they run out of cash".
- User Story AF-115 (including acceptance criteria and description).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md` (referenced; content not provided in full)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (referenced; content truncated in source context)