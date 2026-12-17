# Feature: As a cash operations user, I want to drill down from region to branch to device and back up through the breadcrumb so that I can move between levels of the inventory
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users need to move through the device inventory by organisational hierarchy. This feature adds hierarchical drill-down from **Region** to **Branch** to **Device**, and navigation back up through a breadcrumb path (`All regions > Region > Branch`). The device level is terminal: no further drill-down is offered below it.

The business problem is that users with an inventory spread across many regions, branches and devices cannot analyse cash at the level they need, or return to a broader view, without losing their place. The expected outcome is that a user can descend one level at a time by selecting a region or branch, and can return to any higher level by selecting it in the breadcrumb.

This spec covers the drill-down and breadcrumb navigation behaviour defined by user story AF-91 (feature 10704). The Golden Repo records the same Region → Branch/Site → Device hierarchy and breadcrumb drill-down pattern on the inventory-related pages (for example REQ-CI-HEOD and REQ-CI-TUH), which are the pages where this behaviour applies.

## Scope

**In scope**
- Drill down from the region level to the branch level by selecting a region.
- Drill down from the branch level to the device level by selecting a branch.
- Navigate back to a higher level by selecting a level in the breadcrumb path `All regions > Region > Branch`.
- Terminal behaviour at the device level: no further drill-down is offered, and selecting a device does not change the level.

**Out of scope**
- Drill-down below the device level (explicitly out of scope in the source).
- Content, metrics, charts, tables or exports shown at each level (owned by the individual page requirements).
- Filtering by period, device type or other scope controls.
- Role-based and branch/site scope restrictions beyond what is stated in Actors and Permissions.
- Forecasting, health, alerting, settings, archiving and release/DDL concerns covered by other work-item groups.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: not stated in the job settings; the Golden Repo describes the product as a web analytics dashboard (React micro-frontend, `frontend/` in the code repository baseline). Whether other application types apply is an Open Question.
- Delivery follows the existing Cash Intelligence monolith: a Kotlin `ci-service` (`api` unit) serving a React web-component micro-frontend (`kbop-cash-intelligence`).

## Actors and Permissions

- **Cash operations user** (primary actor, per the user story). The Golden Repo does not state whether "cash operations user" is a distinct role or a descriptive label for the Admin or User role (OQ-012 in `assumptions-dependencies-open-questions.md`).
- **Admin** and **User** roles may access analytics pages. **User** analytics are scoped to assigned branches/sites; **Admin** is not restricted by branch/site (`personas-and-roles.md`).
- **Service Provider** role is restricted to the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages and sees only devices whose model is in their serviced models; fail-closed when none (`personas-and-roles.md`). How Service Provider users experience drill-down is an Open Question.
- Drill-down must never expose regions, branches or devices outside the caller's scope. The Golden Repo states that scope is applied by the service, fail-closed (architecture principle P9, `architecture-overview.md`).

## Feature Development Intent

This is feature-development work that introduces navigation behaviour across the inventory hierarchy. The behaviour to build:
1. A three-level hierarchy (Region → Branch → Device) that the user descends by selection.
2. A breadcrumb path that reflects the current level and allows return to any higher level.
3. A terminal device level that does not drill further.

The delivered outcome is that users move between levels of the inventory without leaving the page and without losing their path.

## UI Design & Interaction Contract

**Hierarchy and levels**
- Levels are, in order: All regions (region level), Region (branch level), Branch (device level).
- The default view level on the inventory pages is regions (REQ-CI-HEOD).

**Breadcrumb**
- The breadcrumb path is `All regions > Region > Branch`.
- Selecting any level in the breadcrumb navigates back to that level.
- The Golden Repo pattern (REQ-CI-HEOD, REQ-CI-TUH) additionally describes breadcrumb dropdown picker menus for jumping directly to a region or branch, and a count chip at each level. These are not stated in AF-91's acceptance criteria; whether they are in scope for this story is an Open Question.

**Drill-down interaction**
- Selecting a region at the region level shows that region's branches.
- Selecting a branch at the branch level shows that branch's devices.
- At the device level there is no drill-down affordance, and selecting a device leaves the level unchanged.

**Copy and naming**
- Per Prism naming and casing guidance (`prism-naming-and-casing.md`), user-facing labels are sentence case ("All regions", not "All Regions"), with no trailing colons and numerals for countable values.

**Accessibility, empty/loading/error states, and visual treatment** are not specified in the source; see Open Questions.

## API Contract

The Golden Repo contains a machine-readable `ci-service-api.openapi.yaml`, but the portion provided here does not define any endpoint for region, branch or device listing for drill-down. The only inventory endpoint documented in the code repository baseline is `GET /inventory/summary` (summary cards, filtered by `locationId` and `deviceType`), which is not stated to provide hierarchy listing.

No API operations, request/response schemas, or error contracts for drill-down are asserted by this spec. See Open Questions.

All reads must go through the scoped queries that join the caller's `user_id` to the scope views (for example `acc_v_user_device_scope`, `acc_v_user_location_scope`), so that no out-of-scope location or device is returned (`identity-and-access.md` per `architecture-overview.md` §11; `code-repo-baseline.md`).

## Business Logic & Rules

- **BL-1** The hierarchy is Region, then Branch, then Device (source; `page-and-widget-catalog.md`, `domain-model.md` referenced in `product-overview.md`).
- **BL-2** The device level does not drill down further (source; REQ-CI-HEOD).
- **BL-3** Moving to a level via the breadcrumb returns the user to that level (source).
- **BL-4** An assigned region grants its branches and sites for access scoping (`ddl-deviations.md`, D-B2); drill-down must respect the same scope.
- **BL-5** Coin dispensers are rolled into their linked TCR on inventory pages (`page-and-widget-catalog.md`), so the device level lists the combined TCR entry rather than a separate coin-dispenser entry on pages that follow that rule. Whether this applies on every page using this navigation is an Open Question.
- **BL-6** Scope is fail-closed: a user with no scope rows sees no data (architecture principle P9).

## Data Model & Validation

No new entities or fields are required by the source. The feature relies on the existing location and device hierarchy:
- Locations with types for region, branch/site, and devices belonging to exactly one tenant (`architecture-overview.md`, `ddl-deviations.md` D-B2).
- Scope views that lead with `tenant_id` and are bound to the caller's `user_id` (`ddl-deviations.md` D-B1; `code-repo-baseline.md`).

Validation expectations:
- Every hierarchy read is tenant-scoped and user-scoped.
- A selected region or branch identifier that is not in the caller's scope must not return data (behaviour for such a request, such as empty result versus refusal, is an Open Question).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The system shall show the region level as the starting level of the hierarchy, with the breadcrumb root labelled "All regions". |
| FR-2 | When the user selects a region, the system shall display the branches of that region. |
| FR-3 | When the user selects a branch, the system shall display the devices of that branch. |
| FR-4 | The breadcrumb shall present the path `All regions > Region > Branch`, showing only the levels reached so far. |
| FR-5 | When the user selects a level in the breadcrumb, the system shall navigate back to that level. |
| FR-6 | At the device level, the system shall not offer further drill-down. |
| FR-7 | At the device level, selecting a device shall not change the current level. |
| FR-8 | Every level shall list only regions, branches and devices within the signed-in user's scope. |

## Non-Functional Requirements

- **Security / tenancy:** Reads are tenant-isolated (one database per tenant) and scoped by the caller's `user_id`; access is fail-closed (`architecture-overview.md` P5, P9; `identity-and-access.md`).
- **Audit:** No audit event is required by the source for read-only navigation. Whether navigation events are audited is an Open Question.
- **Accessibility and performance targets:** Not stated in the source; see Open Questions (NFR targets are noted as absent in `draft-status-and-gaps.md`).
- **Observability:** Application logs carry the KBOP user id and correlation id, never email or tokens (`audit-and-security.md`), if navigation requests are logged.

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of the following is a requirement of this feature.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: labels use sentence case; no trailing colons; numerals for countable values.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: logs carry the KBOP user id and correlation id, never email or tokens.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing modules (for example `inventory/db/` and the `api` unit) rather than re-planning built items; page queries are registered against scope views bound to `:user_id`.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: developer verification uses the harness (`dev/ci.sh`, seed sets, mock issuer); synthetic data only.

## Acceptance Scenarios

**Scenario 1: Drill down from region to branch**
- Given the user is viewing the region level
- When the user selects a region
- Then the branches of that region are shown
- And the breadcrumb shows `All regions > Region`

**Scenario 2: Drill down from branch to device**
- Given the user is viewing the branches of a region
- When the user selects a branch
- Then the devices of that branch are shown
- And the breadcrumb shows `All regions > Region > Branch`

**Scenario 3: Navigate back to the branch level via the breadcrumb**
- Given the user is viewing the devices of a branch
- When the user selects the region level in the breadcrumb
- Then the branches of that region are shown

**Scenario 4: Navigate back to the region level via the breadcrumb**
- Given the user is at the branch or device level
- When the user selects "All regions" in the breadcrumb
- Then the region level is shown

**Scenario 5: Device level is terminal**
- Given the user is viewing the devices of a branch
- When the user selects a device
- Then no further drill-down is offered
- And the current level does not change

**Scenario 6: Scope is respected (failure/boundary path)**
- Given a user whose scope contains only some regions and branches
- When the user drills down through the hierarchy
- Then only regions, branches and devices within the user's scope are shown

**Scenario 7: Empty scope (failure path)**
- Given a user with no assigned scope
- When the user opens the inventory hierarchy
- Then no regions, branches or devices are shown (fail-closed)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-91 AC1 | FR-1, FR-2 | Selecting a region drills down to the branches of that region | Scenario 1 |
| AF-91 AC2 | FR-3 | Selecting a branch drills down to the devices of that branch | Scenario 2 |
| AF-91 AC3 | FR-4, FR-5 | Selecting a breadcrumb level navigates back to that level | Scenarios 3, 4 |
| AF-91 AC4 | FR-6, FR-7 | At device level no further drill-down; selecting a device does not change the level | Scenario 5 |
| Golden Repo P9 / REQ-CI scope rules | FR-8 | Only in-scope locations and devices are shown | Scenarios 6, 7 |

## Open Questions

1. **Application types:** Which application types (web only, or others) apply? Not stated in the job settings.
2. **Pages in scope:** On which pages does this drill-down apply? The source names none; the Golden Repo shows the pattern on Historic EOD Inventory and TCR Usage Health. Does the story cover the Current Device Inventory page (`/inventory`) specifically?
3. **Breadcrumb dropdown pickers and count chips:** Golden Repo REQ-CI-HEOD and REQ-CI-TUH describe breadcrumb dropdown pickers and a count chip per level. Are these in scope for AF-91?
4. **What is shown at each level:** What data does each level display (cards, chart, table), and how do region and branch selections relate to existing page content?
5. **"Cash operations user" role mapping:** Is this a distinct role or a label for Admin/User (OQ-012)?
6. **Service Provider users:** How does drill-down behave for Service Providers, given their model-based scope?
7. **Coin dispensers:** On pages using this navigation, are coin dispensers always rolled into the linked TCR at the device level?
8. **API contract:** Which endpoint(s) provide region, branch and device listing, and with what request/response shape and errors? The provided OpenAPI excerpt does not define them.
9. **Out-of-scope identifiers:** What should happen when a requested region/branch is outside the caller's scope (empty result, 403, 404)?
10. **State preservation:** Should the drill-down level and path persist across page reloads, deep links or other filters (period, device type)?
11. **Empty, loading and error states:** What should be displayed for a region with no branches, a branch with no devices, loading, or a failed request?
12. **Accessibility:** What keyboard and screen-reader behaviour is required for the breadcrumb and drill-down controls?
13. **Performance targets:** Are there response-time or volume expectations for large regions/branches?
14. **Audit:** Should navigation be logged or audited beyond standard application logging?
15. **Optional Branch/Site grouping:** Where a tenant serves several banks, an optional grouping level above region may be needed (`architecture-overview.md`, §16 Q34); is it relevant here?

## Source References

- Feature 10704 / User Story AF-91: "As a cash operations user, I want to drill down from region to branch to device and back up through the breadcrumb so that I can move between levels of the inventory" (acceptance criteria and out-of-scope statement).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (Region → Branch → Device drill via breadcrumb; device level does not drill down further; default level is regions)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (breadcrumb region-to-branch drill pattern)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles, scoping, OQ-012)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (pages, device scope, coin dispenser roll-up)
  - `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` (Region → Branch/Site → Device organisation)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (tenancy, fail-closed scope, principles P5, P9)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (logging rules)
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (D-B1, D-B2 scope views and region grants)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing modules, scope views, page query rules)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (developer harness scope)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (label casing)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (consulted; no drill-down endpoint identified in the provided excerpt)