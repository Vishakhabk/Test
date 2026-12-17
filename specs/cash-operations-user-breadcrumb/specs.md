# Feature: As a cash operations user, I want a breadcrumb picker menu so that I can jump directly to any region or branch
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users navigate the Region → Branch/Site → Device hierarchy on analytics pages using breadcrumb navigation. This feature adds a **breadcrumb picker menu**: clicking a breadcrumb link, or its down-arrow, opens a menu that lists the sibling entries at that level, so the user can jump directly to any region or branch without stepping through each level.

- The top-level breadcrumb opens a picker listing **all regions**.
- A selected region's breadcrumb opens a picker listing **the branches of that region**.
- Choosing an entry navigates directly to that region or branch.

The problem it solves is slow, level-by-level drill navigation. The expected outcome is direct, one-step navigation across the hierarchy on pages that use breadcrumb drill-down (source-stated for Historic EOD Inventory and TCR Usage Health; see Open Questions for other pages).

## Scope

**In scope**
- Picker menu opened from a breadcrumb link or its down-arrow at the top level (regions) and at the region level (branches of the selected region).
- Direct navigation to the chosen region or branch.
- Picker contents restricted to the hierarchy entries the signed-in user is permitted to see (see Actors and Permissions).

**Out of scope (source-supported boundaries)**
- Device-level drill: the device level does not drill down further (REQ-CI-HEOD drill acceptance criterion 5).
- Any change to breadcrumb count chips, period selection, device-type filtering, exports, or other page behavior beyond the picker.
- TDD test artifacts and delivery timelines (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: not provided in the job settings; the heuristic platform hint is "unknown" and is not evidence. See Open Questions.
- The existing Cash Intelligence product is delivered as a React web component (`kbop-cash-intelligence`) on Prism, served by the `api` unit of ci-service, per `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`. This is non-normative context; the feature itself does not depend on a platform decision beyond the page where it is embedded.

## Actors and Permissions

| Actor | Source-supported behavior |
|---|---|
| Cash operations user (feature actor; also labeled "user"/"signed-in user" on pages) | May open the picker and navigate. |
| Admin | Not restricted by branch/site. |
| User | Analytics scoped to assigned branches/sites. |
| Service Provider | Access limited to the TCR/TCD pages; sees only devices whose model they service. |

- Access scoping is applied by the service on every page query and is **fail-closed**: no scope rows means no data (`audit-and-security.md`, `architecture-overview.md` P9; `personas-and-roles.md`).
- Whether the cash operations user maps to Admin or User is not stated (OQ-012 in `personas-and-roles.md`). See Open Questions for scope of picker entries.

## Feature Development Intent

This is feature-development work: build a new interaction on the existing hierarchy breadcrumb. Behavior to build: open a picker from a breadcrumb link or down-arrow, list sibling regions (top level) or the selected region's branches (region level), and navigate directly on selection. Delivered outcome: a user can reach any permitted region or branch in one selection rather than drilling level by level.

## UI Design & Interaction Contract

**Breadcrumb behavior (source-stated)**
- Drill-down is performed via breadcrumb dropdown picker menus for region and branch; the user can jump directly to any region or branch via these menus (REQ-CI-HEOD).
- The breadcrumb path displays a count chip at each level (REQ-CI-HEOD).
- The default view level is regions (REQ-CI-HEOD).

**Picker triggers**
1. Clicking the top-level breadcrumb link opens a picker listing all regions.
2. Clicking the down-arrow of the top-level breadcrumb opens a picker listing all regions.
3. Clicking a selected region's breadcrumb link opens a picker listing the branches of that region.
4. Clicking a selected region's breadcrumb down-arrow opens a picker listing the branches of that region.

**Picker selection**
- Choosing a region navigates directly to that region.
- Choosing a branch navigates directly to that branch.

**Copy and casing (Golden Repo, non-normative guidance)**
- Per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: component and page names are Title Case; labels, headings, menu items and messages are sentence case (for example, "Download statement"); no trailing colons on form labels; no terminal period on single-phrase labels; numerals for countable items. Any picker label or empty-state text must follow this. Fictional/synthetic data only in examples.

**Not specified by source (see Open Questions):** picker visual layout, keyboard and screen-reader behavior, selected-entry indication, handling of long lists, empty/loading states, and the breadcrumb tail for branch/device levels.

## API Contract

No API operation for the picker is source-supported. The source does not define an endpoint that lists regions or branches for the picker.

- Existing API context (non-normative): the api unit exposes `GET /session`, `GET /session/tenants`, and `GET /inventory/summary` (`code-repo-baseline.md`). None is stated as supplying picker entries.
- Page queries must be scoped by the caller's `user_id` through the scope views (`acc_v_user_location_scope` and related), per `code-repo-baseline.md` and `architecture-overview.md` P9. Any region/branch listing for the picker must follow the same rule.

Exact endpoints, methods, parameters, and response schemas are **not defined** and are recorded under Open Questions.

## Business Logic & Rules

1. Hierarchy is Region → Branch/Site → Device (`product-overview.md`).
2. The top-level picker lists all regions; a region-level picker lists only the branches of that region.
3. A user's picker entries are limited to their permitted scope: Admin is not branch/site-restricted; User is scoped to assigned branches/sites; scope is fail-closed (`personas-and-roles.md`, `audit-and-security.md`).
4. An assigned region grants its branches and sites (DDL deviation D-B2 in `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`), so a user assigned a region is expected to see that region's branches in its picker.
5. Selecting an entry changes the page's current drill level to that region or branch; page filters (period, device type) continue to apply at all drill levels per REQ-CI-HEOD ("The filter applies at all drill levels"). Whether the picker preserves the other selected filters on navigation is not stated (see Open Questions).

## Data Model & Validation

No new fields are source-supported. The picker reads existing hierarchy entities:
- Region and Branch/Site locations (`ref_location`) and the user's location scope (`acc_v_user_location_scope`, `acc_v_user_rollup_scope`) as described in `code-repo-baseline.md`.
- Validation: a navigation target must be a region or branch within the caller's scope; an out-of-scope target must not be navigable (fail-closed). Exact validation and error responses are not defined (see Open Questions).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Clicking the top-level breadcrumb link opens a picker menu listing all regions the user may access. |
| FR-2 | Clicking the down-arrow of the top-level breadcrumb opens a picker menu listing all regions the user may access. |
| FR-3 | Clicking a selected region's breadcrumb link opens a picker menu listing the branches of that region the user may access. |
| FR-4 | Clicking a selected region's breadcrumb down-arrow opens a picker menu listing the branches of that region the user may access. |
| FR-5 | Choosing a region in the picker navigates directly to that region. |
| FR-6 | Choosing a branch in the picker navigates directly to that branch. |
| FR-7 | Picker entries never include regions or branches outside the user's permitted scope (fail-closed). |
| FR-8 | Picker labels and any messages follow the Prism sentence-case/Title-Case naming rules. |

FR-1 to FR-6 derive directly from the user story acceptance criteria. FR-7 derives from `personas-and-roles.md` and `audit-and-security.md`. FR-8 derives from `prism-naming-and-casing.md`.

## Non-Functional Requirements

- **Security / access control:** scope applied by the service on each query, fail-closed; no dependence on session or connection state (`architecture-overview.md` P9; `audit-and-security.md`).
- **Privacy:** no end-customer personal data; examples and fixtures use synthetic names only (`prism-naming-and-casing.md`, `harness-intent.md`).
- **Accessibility, performance, and observability targets:** not stated in the source for this feature. See Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance (not requirements), with selected repository paths:
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — naming and sentence-case/Title-Case rules for labels and components.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — fail-closed scoping and data-handling posture.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — existing frontend/api baseline to extend rather than re-plan.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` — D-B2 (region assignment grants its branches).

## Acceptance Scenarios

**Scenario 1: Top-level breadcrumb link opens region picker**
- Given a signed-in user viewing a page with hierarchy breadcrumbs
- When the user clicks the top-level breadcrumb link
- Then a picker menu opens listing all regions the user may access.

**Scenario 2: Top-level down-arrow opens region picker**
- Given the same page
- When the user clicks the down-arrow of the top-level breadcrumb
- Then a picker menu opens listing all regions the user may access.

**Scenario 3: Selected region breadcrumb link opens branch picker**
- Given the user has selected a region
- When the user clicks that region's breadcrumb link
- Then a picker menu opens listing the branches of that region the user may access.

**Scenario 4: Selected region down-arrow opens branch picker**
- Given the user has selected a region
- When the user clicks that region's breadcrumb down-arrow
- Then a picker menu opens listing the branches of that region the user may access.

**Scenario 5: Choosing a region navigates directly**
- Given the region picker is open
- When the user chooses a region
- Then the page navigates directly to that region.

**Scenario 6: Choosing a branch navigates directly**
- Given a region's branch picker is open
- When the user chooses a branch
- Then the page navigates directly to that branch.

**Scenario 7: Scope limits picker contents (failure/boundary path)**
- Given a User whose access is scoped to specific branches/sites
- When the user opens a picker
- Then only regions and branches within the user's scope are listed, and an out-of-scope entry cannot be navigated to.

**Scenario 8: No scope yields no entries (fail-closed)**
- Given a user with no scope rows
- When the user opens a picker
- Then no region or branch entries are listed. (Exact empty-state wording is an Open Question.)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-92 / Feature 10705 | FR-1 | Top-level breadcrumb link opens region picker | Scenario 1 |
| AF-92 / Feature 10705 | FR-2 | Top-level down-arrow opens region picker | Scenario 2 |
| AF-92 / Feature 10705 | FR-3 | Region breadcrumb link opens branch picker | Scenario 3 |
| AF-92 / Feature 10705 | FR-4 | Region down-arrow opens branch picker | Scenario 4 |
| AF-92 / Feature 10705 | FR-5 | Choosing a region navigates directly | Scenario 5 |
| AF-92 / Feature 10705 | FR-6 | Choosing a branch navigates directly | Scenario 6 |
| REQ-CI-HEOD (drill acceptance criteria), personas-and-roles.md, audit-and-security.md | FR-7 | Picker limited to permitted scope, fail-closed | Scenarios 7, 8 |
| prism-naming-and-casing.md | FR-8 | Picker copy follows Prism casing rules | Review of picker labels and messages |

## Open Questions

1. **Page coverage:** Which pages host the picker? Source states breadcrumb drill for Historic EOD Inventory and TCR Usage Health; other pages with region/branch drill are not enumerated.
2. **Application types / platform:** User-selected application types are not provided; confirm target delivery surface.
3. **API contract:** What endpoint(s) supply region and branch entries for the picker, with what inputs, outputs, and errors? (Not defined; not inferable from `GET /session`, `/session/tenants`, `/inventory/summary`.)
4. **Role mapping:** Is "cash operations user" Admin, User, or both? (OQ-012.) Is the picker available to Service Providers on the TCR/TCD pages?
5. **Entry scoping details:** Does a User with only some branches in a region see that region in the top-level picker, and only their branches in the region picker? Is a region with zero permitted branches shown?
6. **Selected-entry indication:** Is the current region/branch marked in the picker?
7. **Branch-level and device-level breadcrumb:** Does a selected branch's breadcrumb open a picker (for example, sibling branches or devices)? Source states only the top-level and region-level pickers; the device level does not drill further.
8. **Filter preservation:** Are period, device type, and other filters preserved when navigating via the picker?
9. **Interaction/accessibility:** Keyboard operation, focus management, screen-reader semantics, long-list handling (search, scrolling), loading and empty states, and error behavior are unspecified.
10. **Count chip behavior:** Does the picker display counts per entry, or do count chips apply only to the breadcrumb path?
11. **Performance targets:** No response-time or list-size expectations are stated.
12. **Sort order of entries:** Alphabetical or other ordering of regions and branches is unstated.
13. **Branch/Site terminology:** Whether "branch" entries include sites (the source uses "Branch/Site") in the picker.

## Source References

- Feature 10705 — "As a cash operations user, I want a breadcrumb picker menu so that I can jump directly to any region or branch" (user-selected architecture style: monolith).
- User story AF-92 and its five acceptance criteria.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (REQ-CI-HEOD drill-down criteria)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (breadcrumb drill, region to branch)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
  - `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`