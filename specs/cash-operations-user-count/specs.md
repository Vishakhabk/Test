# Feature: As a cash operations user, I want a count chip at each level of the breadcrumb so that I can see how many items sit at each level
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users drill through the Current Device Inventory page along a breadcrumb path of Region, Branch and Device. Today the breadcrumb shows only the path; it gives no sense of how many items sit at each level. This feature adds a **count chip** at every level of the breadcrumb path so a user can see, at a glance, how many items sit at each level, and keeps those chips visible while the user drills down and navigates back up.

Expected outcome: a user viewing the Current Device Inventory breadcrumb sees a count chip beside each level shown in the path, and the chips persist across drill-down and back-navigation.

## Scope

**In scope**
- A count chip displayed at each level shown in the Current Device Inventory breadcrumb path (US AF-93).
- Persistence of the count chips as the user drills down and navigates back up the path.

**Out of scope (not supported by the source)**
- Any change to which levels exist in the path (Region, Branch, Device) or to how drill-down works.
- Count chips on pages other than Current Device Inventory (see Open Questions: the Historic EOD Inventory requirement also mentions chips; this story names only Current Device Inventory).
- Any new threshold, setting, export, or role behaviour.
- Count chip click/hover behaviour (not specified; see Open Questions).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected / admitted application types: not provided in job settings. The Golden Repo describes a React micro-frontend (`kbop-cash-intelligence` web component) served by ci-service; this is stated as engineering context, not as a job setting.
- Platform and delivery-order details beyond the above are not stated in the source (see Open Questions).

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Cash operations user | US AF-93 | Role label used in the story. |
| Admin / User roles | personas-and-roles.md | Both can access all analytics pages; analytics for the User role is scoped to assigned branches/sites. |
| Service Provider | personas-and-roles.md | Can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; the Current Device Inventory page is therefore not accessible to this role. |

Whether "cash operations user" is a distinct role or a descriptive label for Admin/User is not stated in the source (OQ-012 in the Golden Repo). How the count at each level behaves for a User whose scope is limited to assigned branches/sites is not stated (see Open Questions).

## Feature Development Intent

This is feature-development work on an existing page (Current Device Inventory). It must add a visual element, a count chip, to each level of the existing breadcrumb path, and ensure that element stays visible through drill-down and back-navigation. The delivered outcome is the chip display behaviour defined in US AF-93; no change to inventory data, navigation structure, or access control is intended.

Per the code-repo baseline, the Current Device Inventory page is only partially built (the summary cards endpoint `GET /inventory/summary` and Home view exist; the breadcrumb is not listed as built). Work must extend the existing frontend (`frontend/`) and not re-plan built items.

## UI Design & Interaction Contract

**Source-supported behaviour**
1. The Current Device Inventory breadcrumb shows the path through Region, Branch and Device.
2. Each level shown in the breadcrumb path displays a count chip.
3. The count chips remain visible as the user drills down and as the user navigates back up.

**Copy and casing (applicable Golden Repo guidance, non-normative)**
- `prism-naming-and-casing.md`: user-facing text (labels, tooltips, messages) uses sentence case; numerals are used for countable values (for example "3 accounts"); no terminal period on single-phrase labels. If the chip carries any accompanying label or tooltip text, it follows these rules.

**Not specified by the source (see Open Questions)**
- Chip visual treatment (Prism component, colour, size), position relative to the level label, and empty/zero-count rendering.
- Whether chips are interactive, and what a screen reader announces for a chip.
- Loading and error states for the count values.

## API Contract

The source defines no API operation for the count values. The Golden Repo code-repo baseline lists `GET /inventory/summary` (Current Device Inventory summary cards: devices and current cash in the user's scope, filtered by `locationId` and `deviceType`) as built. Whether the count chip values are served by that endpoint, by an extension of it, or by a new endpoint is **not stated** and is recorded as an Open Question. No endpoint, method, schema or error shape is defined by this spec.

General constraints that apply to any endpoint serving these counts (from the Golden Repo):
- Page queries must apply the caller's scope through the scope views bound to `:user_id` (`acc_v_user_device_scope` and related views), fail-closed (no scope rows means no data) per identity-and-access/`audit-and-security` guidance and the `PageScopeTest` convention in code-repo-baseline.md.
- Responses are checked against the API contract (`ci-service-api.openapi.yaml`) in the end-to-end suite.

## Business Logic & Rules

- BR-1: A count chip is present at **each level shown** in the breadcrumb path (US AF-93 AC1).
- BR-2: Count chips stay visible while the user drills down and while navigating back up (US AF-93 AC2).
- BR-3: The Current Device Inventory page rolls Coin Dispensers into their linked TCR (page-and-widget-catalog.md). The effect of this on what the Device-level count represents is not stated (see Open Questions).
- BR-4: Region → Branch → Device is the hierarchy (domain model). What each level's count counts (for example child items at the next level, or devices under that node) is **not stated** in US AF-93 and is recorded as an Open Question.

## Data Model & Validation

- No new entities or fields are defined by the source.
- The page's data comes from the existing Region → Branch/Site → Device hierarchy and current-inventory read model (`cash.device_inventory_current*`, per freshness-options.md); any count values are derived from existing data. Whether the count is computed at request time or materialised is not stated (principle P11 of the architecture favours request-time computation for derived values, but this is not a requirement of the story).
- Validation expectations for count values (non-negative integer, formatting for large numbers) are not stated; see Open Questions.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The Current Device Inventory breadcrumb shall display a count chip at every level shown in the breadcrumb path. | US AF-93 AC1 |
| FR-2 | Count chips shall remain visible as the user drills down the path. | US AF-93 AC2 |
| FR-3 | Count chips shall remain visible as the user navigates back up the path. | US AF-93 AC2 |
| FR-4 | The count chips shall be shown only to users who can access the Current Device Inventory page under existing role rules (Admin, User). | personas-and-roles.md |
| FR-5 | Count values shall respect the user's existing branch/site scope. | Golden Repo access-scope rule; **Validate** (exact behaviour is an Open Question) |

## Non-Functional Requirements

- **Access scoping:** any data used for counts must be read through the scoped views, fail-closed (code-repo-baseline.md; identity-and-access guidance referenced in architecture-overview.md principle P9).
- **No end-customer PII:** counts are aggregate figures; no personal data is introduced (principle P10).
- **Freshness:** "current" values on the page are kept up to date by feed runs, with change notifications prompting the page to re-read through scoped queries (freshness-options.md). Whether chip counts must refresh on those notifications is not stated (Open Question).
- **Accessibility, performance, responsiveness:** no targets are stated in the source (Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance selected with this job; none of it creates a requirement here.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for ordinary-language UI text, numerals for countable values, no terminal period on labels.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing built items instead of re-planning them; `GET /inventory/summary` and the frontend Home view exist, and the page's scope-view convention (`PageScopeTest`) applies to any new page query.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: current-state tables, `as_of` display and change-notification refresh pattern for "current" values.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: no end-customer PII; staff data limited to what a story needs.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: principles P9 (scope applied by the service, fail-closed), P10 (no end-customer PII), P11 (derived values computed at request time).

## Acceptance Scenarios

**Scenario 1: Chips shown at every level (happy path)**
- Given a signed-in Admin or User viewing the Current Device Inventory page
- When the breadcrumb path is displayed
- Then each level shown in the path displays a count chip

**Scenario 2: Chips persist when drilling down**
- Given the breadcrumb shows the Region level with a count chip
- When the user drills down to a Branch, and then to a Device
- Then every level shown in the path (including the newly added levels) displays a count chip, and previously shown chips remain visible

**Scenario 3: Chips persist when navigating back up**
- Given the user has drilled down to the Device level
- When the user navigates back up to the Branch level, and then to the Region level
- Then each level still shown in the path displays a count chip, with no chip disappearing during navigation

**Scenario 4: Scoped user (alternate path)**
- Given a User whose access is limited to assigned branches/sites
- When the breadcrumb is displayed
- Then the count chips are displayed at each level; the count values reflect the user's scope (**Validate**: exact count semantics under scoping are an Open Question)

**Scenario 5: Count values unavailable (failure path)**
- Given the count values cannot be retrieved
- When the page renders the breadcrumb
- Then the expected chip rendering is not defined by the source (**Validate**: see Open Questions on loading and error states)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-93 | FR-1 | AC1: Each level shown in the breadcrumb path displays a count chip | Acceptance Scenario 1 |
| US AF-93 | FR-2 | AC2: Chips remain visible as the user drills down | Acceptance Scenario 2 |
| US AF-93 | FR-3 | AC2: Chips remain visible as the user navigates back up | Acceptance Scenario 3 |
| REQ-CI-HEOD (drill-down AC4, referenced for terminology only) | FR-1 (terminology) | "The breadcrumb path displays a count chip at each level" (Historic EOD Inventory page) | Not a test target for this story; see Open Questions |
| personas-and-roles.md | FR-4 | Admin and User can access analytics pages; Service Provider cannot reach this page | Acceptance Scenario 1 (role precondition) |
| Golden Repo access-scope rule | FR-5 | Scope applied fail-closed | Acceptance Scenario 4 (**Validate**) |

## Open Questions

1. **What does each level's count represent?** (for example number of child items one level down, or total devices under that node). The story does not say.
2. **Which levels are "shown" in the path at a given time?** The story says "each level shown"; confirm whether the Device level (a leaf, no further drill-down) also carries a count and what that count means.
3. **Coin Dispensers:** the page rolls Coin Dispensers into their linked TCR. Are they counted as separate devices, merged into the TCR, or excluded from the Device-level count?
4. **Filter interaction:** do counts respond to the device-type filter or the `locationId` filter used by `GET /inventory/summary`?
5. **Scoped users:** for a User limited to assigned branches/sites, do counts show only in-scope items? Does the Region count include out-of-scope branches?
6. **Data source:** are counts served by `GET /inventory/summary`, an extension of it, or a new endpoint? No endpoint or response shape is defined in the source.
7. **Visual specification:** Prism component to use for the chip, size, colour, placement, truncation of large numbers, and zero-count rendering.
8. **Interaction and accessibility:** is the chip interactive, and what is its accessible name or announcement (for example "3 branches")? Keyboard and screen-reader expectations are not stated.
9. **Loading, empty and error states** for chip values.
10. **Refresh behaviour:** should chip counts refresh when a feed run notifies the page of changes?
11. **Other pages:** the Historic EOD Inventory requirement (REQ-CI-HEOD drill-down AC4) also mentions a count chip at each breadcrumb level. Is this story intended to cover that page too, or only Current Device Inventory?
12. **Role label:** is "cash operations user" a distinct role or a label for Admin/User (Golden Repo OQ-012)?
13. **Performance and responsiveness** targets for chip rendering and for narrow viewports.

## Source References

- Feature 10706: "As a cash operations user, I want a count chip at each level of the breadcrumb so that I can see how many items sit at each level"
- User story AF-93 (acceptance criteria 1 and 2)
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles and scoping)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Current Device Inventory page, Coin Dispenser roll-up)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (breadcrumb count chip wording on a sibling page; terminology only)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (UI text conventions)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing built items, scope-view convention)
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (current-state read model and change notifications)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (no end-customer PII)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (principles P9, P10, P11)