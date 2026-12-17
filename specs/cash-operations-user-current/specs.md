# Feature: As a cash operations user, I want the Current Device Inventory page to open at the regions level with a drill-down caption so that I know where to start navigating
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The Current Device Inventory page supports drill-down from region to branch to device. This feature makes the page open at the **regions level** and shows a short caption, **"Use the navigation above to drill down"**, at the region and branch levels. The caption tells a cash operations user where to start and how to go deeper. It is not shown at the device level, where no further drill-down exists.

Expected outcome: a user who opens the page lands at the regions level, sees the caption, and understands the breadcrumb and drill-down controls above are the way to navigate deeper.

## Scope

**In scope**
- The default (initial) level of the Current Device Inventory page: regions.
- Display of the caption "Use the navigation above to drill down" at the regions and branch levels.
- Non-display of the caption at the device level.

**Out of scope**
- The content, calculations and layout of the inventory data shown at each level (including the existing summary cards).
- Drill-down mechanics themselves (breadcrumb/dropdown behavior), which are defined by the page's existing navigation and are not changed here.
- Other pages, widgets and exports.
- Any change to scope, permissions, ingestion or data freshness.

## Application Type & Platform Context

- No user-selected application types or admitted job-settings classification for application type were provided in the job settings.
- User-selected architecture style: **monolith**.
- The Golden Repo describes the product UI as a React web component (`kbop-cash-intelligence`) served by the `api` unit of `ci-service`, with the Current Device Inventory route at `/inventory`. This is cited as existing product context only. Delivery order and platform specifics for this feature are listed under Open Questions.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Cash operations user | Named in the feature title and user story | Opens the Current Device Inventory page. |

- The Golden Repo defines the roles Admin, User and Service Provider. It does not map "cash operations user" to a role (OQ-012 in the Golden Repo).
- Region/branch visibility is restricted to the user's assigned scope, with fail-closed behavior when no scope is assigned (non-normative guidance below). The caption itself carries no data and requires no additional permission.
- Whether every role that can open the page sees the caption identically is an Open Question.

## Feature Development Intent

This is feature-development work on an existing page. Behavior to deliver:
1. The page's initial state is the regions level.
2. A caption guides the user to the navigation controls above at the region and branch levels.
3. The caption is absent at the device level.

The outcome is a clearer starting point for navigation. No new data, entities or integrations are introduced.

## UI Design & Interaction Contract

**Screens and states**

| Page level | Caption "Use the navigation above to drill down" |
|---|---|
| Regions (default on open) | Shown |
| Branch | Shown |
| Device | Not shown |

**Interaction**
- Opening the page (initial load) presents the regions level.
- The caption directs the user to "the navigation above"; navigation is performed with the page's existing drill-down controls (the Golden Repo's Historic EOD Inventory describes breadcrumb dropdown pickers with count chips; the equivalent for Current Device Inventory is the existing page navigation, not redefined here).
- The caption updates with the level: it remains visible when drilling from regions to branch, and disappears on reaching the device level. Returning to a region or branch level through the navigation shows it again.

**Copy**
- The caption text is exactly `Use the navigation above to drill down`. It follows Prism sentence-case conventions (first word capitalized, no trailing period), consistent with `prism-naming-and-casing.md`.

**Validation messages:** none applicable.

**Accessibility:** no feature-specific accessibility requirements are stated in the source. See Open Questions for caption placement, styling and assistive-technology behavior.

## API Contract

No new API operation, input, output or error is stated for this feature. The caption and default level are presentation behavior.

Existing context (non-normative): the Golden Repo OpenAPI contract and code baseline show `GET /inventory/summary` (summary cards filtered by `locationId` and `deviceType`) as the only built Current Device Inventory endpoint. This spec does not change it. Data endpoints needed to populate region, branch and device views are not specified here (see Open Questions).

## Business Logic & Rules

- BR-1: On opening the Current Device Inventory page, the displayed level is regions.
- BR-2: The caption `Use the navigation above to drill down` is shown when the displayed level is regions.
- BR-3: The caption is shown when the displayed level is branch.
- BR-4: The caption is not shown when the displayed level is device.
- BR-5: The drill hierarchy is region → branch → device (source context for the page), with the device level terminal.

## Data Model & Validation

No new entities, fields or validation rules are introduced. The feature relies on the existing hierarchy Region → Branch/Site → Device described in the Golden Repo domain model. No retention or data-quality changes apply.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | When a user opens the Current Device Inventory page, the page shall display the regions level. | AF-90 AC1 |
| FR-2 | At the regions level, the page shall display the caption "Use the navigation above to drill down". | AF-90 AC2 |
| FR-3 | At the branch level, the page shall display the caption "Use the navigation above to drill down". | AF-90 AC3 |
| FR-4 | At the device level, the page shall not display the caption. | AF-90 AC4 |
| FR-5 | The caption visibility shall change with the displayed level as the user navigates between levels (shown at regions and branch, hidden at device). | AF-90 AC2–AC4 |

## Non-Functional Requirements

No performance, reliability, security, compliance or observability requirements are stated for this feature in the source. Items not stated are listed under Open Questions rather than invented.

## Applicable Engineering Guidance

Non-normative engineering guidance from selected Golden Repo files. These are not requirements of this feature:

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — non-normative: labels, headings, messages and descriptions use sentence case (only the first word and proper nouns capitalized); no terminal period on single-phrase labels and helper text.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — non-normative: access to cash data is scoped per user and fail-closed; the caption itself carries no cash data.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — non-normative: the micro-frontend is a React web component on the vendored Prism copy; extend existing built items instead of re-planning them.

## Acceptance Scenarios

**Scenario 1: Page opens at the regions level with caption (AC1, AC2)**
- Given a cash operations user who can access Current Device Inventory
- When the user opens the page
- Then the regions level is displayed
- And the caption "Use the navigation above to drill down" is shown

**Scenario 2: Caption shown at branch level (AC3)**
- Given the user is viewing the regions level
- When the user drills down to the branch level using the page navigation
- Then the branch level is displayed
- And the caption "Use the navigation above to drill down" is shown

**Scenario 3: Caption hidden at device level (AC4)**
- Given the user is viewing the branch level
- When the user drills down to the device level
- Then the device level is displayed
- And the caption is not shown

**Scenario 4: Caption returns when navigating back up (AC2, AC3)**
- Given the user is viewing the device level (caption hidden)
- When the user navigates back to the branch or regions level using the page navigation
- Then the caption "Use the navigation above to drill down" is shown

**Scenario 5: Fresh open always starts at regions (AC1)**
- Given the user previously viewed the device level
- When the user opens the Current Device Inventory page again as a new visit
- Then the regions level is displayed (subject to OQ-3 on returning-visit behavior)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-90 / Feature 10703 | FR-1: Page opens at regions level | AC1: Opening the page shows the regions level | Scenario 1, Scenario 5 |
| AF-90 / Feature 10703 | FR-2: Caption at regions level | AC2: Regions level shows the caption | Scenario 1, Scenario 4 |
| AF-90 / Feature 10703 | FR-3: Caption at branch level | AC3: Branch level shows the caption | Scenario 2, Scenario 4 |
| AF-90 / Feature 10703 | FR-4: No caption at device level | AC4: Device level does not show the caption | Scenario 3 |
| AF-90 / Feature 10703 | FR-5: Caption visibility follows displayed level | AC2–AC4 | Scenarios 2, 3, 4 |

## Open Questions

1. **OQ-1 Caption presentation:** Where is the caption placed relative to the breadcrumb/navigation, and what text style and styling does it use (the source gives text and behavior only)?
2. **OQ-2 Accessibility:** Are there accessibility expectations for the caption (for example, programmatic association with the navigation or announcement on level change)?
3. **OQ-3 Returning visits:** Should the page always open at the regions level, or restore the user's last level or filters on return? The source states only that it opens at regions.
4. **OQ-4 Deep links and other entry points:** If the page is reached with a specific region, branch or device already selected, does it still open at regions?
5. **OQ-5 Single-scope users:** If a user's scope contains a single region or branch, does the page still open at regions?
6. **OQ-6 Roles:** Which roles see the caption and the page (the source says only "cash operations user")? The Golden Repo does not map this actor label to Admin, User or Service Provider.
7. **OQ-7 Navigation controls:** What exactly are "the navigation above" controls on Current Device Inventory (the Golden Repo defines breadcrumb dropdowns for Historic EOD Inventory, not Current Device Inventory)?
8. **OQ-8 Data/API for levels:** The Golden Repo shows only `GET /inventory/summary` built for this page. Which endpoints supply region, branch and device level views, and is that work in this feature or elsewhere?
9. **OQ-9 Application types and delivery order:** No application types, platform classification or delivery order were provided in the job settings.
10. **OQ-10 Localization:** Is the caption text subject to localization?

## Source References

- Feature ID 10703 (Feature Reference 10703): "As a cash operations user, I want the Current Device Inventory page to open at the regions level with a drill-down caption so that I know where to start navigating"
- User story AF-90 and its four acceptance criteria (regions level on open; caption at regions level; caption at branch level; no caption at device level)
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (structural precedent for region → branch → device drill-down and default regions level; its breadcrumb mechanics are not assumed for this page)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence-case copy conventions)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (scoped, fail-closed access context)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (built `GET /inventory/summary`, React micro-frontend context)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Current Device Inventory route `/inventory`, device scope)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles and actor labels)