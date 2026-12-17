# Feature: As a cash operations user, I want a total devices summary card on the Current Device Inventory page so that I can see how many devices are in the fleet at a glance
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users reviewing the device fleet on the **Current Device Inventory** page (`/inventory`) currently have no single at-a-glance figure for fleet size. This feature adds a **Total devices** summary card that shows the count of all devices in the fleet and is visible as soon as the page opens at the **regions** level (the page's default drill level).

The business outcome is that a user can see "how many devices are in the fleet" without scanning region, branch or device rows.

This spec covers only the Total devices card (user story AF-88, feature 10701). Other Current Device Inventory summary cards, filters and drill behaviour are separate work items.

## Scope

**In scope**
- A summary card on the Current Device Inventory page, labelled for total devices.
- The card displays the count of all devices in the fleet.
- The card is visible when the page opens at the regions level.
- Count behaviour that is stated by the Golden Repo (user scope, device types, coin dispenser roll-up) and is needed to make the count testable (see Business Logic & Rules).

**Out of scope**
- Any other summary card (for example current cash) beyond what already exists on the page.
- Changes to drill-down (region → branch → device), breadcrumb or device-type filter behaviour.
- Dashboard widgets, the Historic EOD page and other pages.
- Export, alerting, thresholds, forecasting and archiving.
- Introducing new device types or changing how devices are classified.
- Real-time/intraday freshness guarantees beyond the existing "as of" behaviour of the page (see Open Questions).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: not provided in job settings. The Golden Repo describes Cash Intelligence as a web micro-frontend (`kbop-cash-intelligence`) served by the CI API unit at `/mfe/ci/`; this spec therefore treats the delivery surface as the existing web page. Whether any other application type applies is an Open Question.
- Delivery order: not stated in source; no ordering is specified.
- Technology context (non-normative, from the Golden Repo): React web component on Prism React, backed by the `api` unit of `ci-service`. See Applicable Engineering Guidance.

## Actors and Permissions

| Actor | Source-supported access |
|---|---|
| Cash operations user (story actor) | Views the Current Device Inventory page and the card. The source does not map this label to a formal role (Golden Repo OQ-012). |
| Admin | Sees all analytics pages; not restricted by branch/site. |
| User | Sees all analytics pages; analytics scoped to assigned branches/sites. |
| Service Provider | Cannot access the Current Device Inventory page. Only TCR/TCD Maintenance Status and TCR/TCD Usage and Health are visible; any other route redirects to TCR/TCD Maintenance Status. |

Constraints:
- Access scoping is **fail-closed**: a user with no scope rows sees no data (zero devices), never fleet-wide data.
- "Fleet" for a scoped User means the devices within that user's assigned branches/sites (see Open Questions for confirmation that the card must respect scope).

## Feature Development Intent

This is **feature-development** work: extend the existing Current Device Inventory page (already partially built, per the code repository baseline: `GET /inventory/summary` returns summary cards for devices and current cash in the user's scope) with a clearly labelled Total devices summary card. The delivered outcome is a visible, labelled, correct count of devices on first page load at the regions level. The work extends existing modules rather than re-planning them (see Applicable Engineering Guidance).

## UI Design & Interaction Contract

**Placement and visibility**
- The card appears on the Current Device Inventory page (`/inventory`).
- The card is visible when the page first opens at the **regions** level (the page's default view level). No user action (drill, filter change) is required to see it.

**Content**
- Label: identifies the card as **total devices**. Exact label text is not specified in source; Golden Repo casing rules state labels are sentence case (e.g. "Total devices"). The exact copy is marked **Validate** (see Open Questions).
- Value: a single count of all devices in the fleet (numeral, per the Prism rule "numerals for everything countable").

**States** (source-supported expectations only)
- Loaded: label and count shown.
- Empty/zero scope: the count is shown as 0 for a user whose scope contains no devices (fail-closed). Exact empty-state copy is an Open Question.
- Loading and error presentation: not specified in source (Open Question).

**Naming and copy conventions (Golden Repo, Prism naming and casing)**
- Labels, headings and messages use sentence case; no trailing colon on labels; no terminal period on single-phrase labels; numerals for counts.

**Accessibility**
- No page-specific accessibility requirement is stated in source. Accessibility expectations beyond Prism defaults are an Open Question.

## API Contract

The Golden Repo code baseline states that `GET /inventory/summary` is **Built** and returns the Current Device Inventory summary cards: devices and current cash in the user's scope, filtered by `locationId` and `deviceType` (REQ-CI-CDI-001, REQ-CI-CDI-005).

Source-supported behaviour:
- The summary endpoint is authenticated and scoped to the calling user (fail-closed, per the §11 scope-view rule that every page query joins on the caller's `user_id`).
- The device count is read through the scoped views, never directly from base tables.
- The endpoint's response must be consistent with the CI API contract (`ci-service-api.openapi.yaml`).

Not stated in the provided source (must be validated against the contract before implementation, not invented here):
- The exact response field name and shape for the total device count.
- Error response codes for this card specifically.

## Business Logic & Rules

1. **Count definition.** The card shows the count of all devices in the fleet. The fleet is organised Region → Branch/Site → Device (Golden Repo domain model); the count is of devices, not of regions or branches.
2. **Device types included.** The Current Device Inventory page covers ATMs and TCRs, with Coin Dispensers rolled into their linked TCR (Golden Repo page catalog: "ATMs and TCRs; Coin Dispensers rolled into linked TCR"). Consequently a Coin Dispenser must not be counted as a separate device on this card, consistent with the page's display rule. Confirmation is requested as an Open Question because the story states only "all devices".
3. **Scope.** The count respects the viewing user's access scope (Admin: all; User: assigned branches/sites). A user with no scope sees 0 (fail-closed, Golden Repo identity-and-access principle P9).
4. **Page-level filters.** The page offers a device-type filter and drill levels. Whether the card reflects the active device-type filter or always shows the unfiltered fleet total is not stated; the story's acceptance criteria require only that the card is visible at the regions level and shows the count of all devices. Marked as an Open Question.
5. **Freshness.** "Current" values on this page are the state as last updated by feed runs (Golden Repo freshness options); ATM current inventory is the last approved EOD. The card count carries no separate freshness rule in source.
6. **Fail-closed on missing data.** The card must not display an invented or guessed count when scope or data is unavailable.

## Data Model & Validation

Source-supported entities (Golden Repo, no new fields invented):
- **Device** with identity `ref_device` and device types ATM and TCR; coin dispensers are linked children of a TCR (`ref_device_link`: child device, effective from, one active child).
- **Location hierarchy**: region, branch/site; users are scoped via `acc_v_user_device_scope` / `acc_v_user_location_scope`.

Validation expectations:
- The count is a non-negative integer.
- Every device counted belongs to exactly one tenant, and the count includes only the calling user's tenant (one database per tenant; tenant resolved from the token, never from client-supplied input).
- No new persisted fields are required by this story.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The Current Device Inventory page displays a summary card labelled to identify it as the total devices card. |
| FR-2 | The card displays the count of all devices in the fleet. |
| FR-3 | The card is visible when the page opens at the regions level, without requiring any drill-down or filter interaction. |
| FR-4 | The count is computed only from devices within the signed-in user's access scope; a user with no scope sees 0 and never sees another tenant's or out-of-scope devices. |
| FR-5 | Coin Dispensers are not counted as separate devices on this card (rolled into their linked TCR), subject to confirmation in Open Questions. |
| FR-6 | The label and count follow Prism copy conventions: sentence-case label, no trailing colon, numerals for the count. |
| FR-7 | The Service Provider role cannot view this card because it cannot access the Current Device Inventory page. |

## Non-Functional Requirements

- **Security / tenancy:** Tenant isolation is structural (one database per tenant); scope is applied through the scoped views on the caller's `user_id`; no credentials or tenant identity are taken from client-supplied headers or parameters. Fail-closed access.
- **Data protection:** The card exposes only an aggregate count; no end-customer personal data is involved (principle P10).
- **Performance / availability / observability:** No numeric targets are stated in source for this card; NFR targets are listed as absent in the Golden Repo status note. See Open Questions.
- **Naming and casing:** Prism naming-and-casing rules apply to the card's label and any message.

## Applicable Engineering Guidance

Non-normative guidance, not requirements:
- `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` is not among the provided excerpts; scope behaviour here relies on the principle P9 statement in `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (scope applied by the service, fail-closed).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: `GET /inventory/summary` is already Built (summary cards only); the work should extend `services/ci-service/.../Main.kt` and `inventory/db/` and the frontend `frontend/src/app/views/` rather than plan them again; the Current Device Inventory page itself is otherwise not built.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence-case labels, numerals for counts.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: development and verification use the developer harness (`dev/ci.sh`, seed sets, dev sign-in); the harness is for developers, and QA verifies the deployed product.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: "current" values reflect the latest feed run; ATM current is the last approved EOD.

## Acceptance Scenarios

**Scenario 1: Card visible on page open (AC1, AC3)**
- Given a signed-in Admin or User with access to the Current Device Inventory page
- When the page opens at the default regions level
- Then a summary card labelled for total devices is visible without any further interaction

**Scenario 2: Card shows fleet count (AC2)**
- Given a tenant whose fleet contains a known number of devices (for example 12 ATMs and 8 TCRs, with linked coin dispensers)
- When an Admin opens the Current Device Inventory page
- Then the Total devices card shows the count of all devices in the fleet, with coin dispensers not counted separately (subject to Open Questions)

**Scenario 3: Scoped user (AC2, FR-4)**
- Given a User assigned to a subset of branches/sites
- When the User opens the page
- Then the card shows the count of devices in the assigned scope only, and no out-of-scope devices are included

**Scenario 4: No scope, fail-closed (FR-4)**
- Given a User with no scope assignments
- When the User opens the page
- Then the card shows 0 and no other device data is shown

**Scenario 5: Tenant isolation (FR-4)**
- Given a token for tenant 1
- When the page data is requested
- Then only tenant 1's devices are counted and no tenant 2 devices contribute to the count

**Scenario 6: Service Provider (FR-7)**
- Given a Service Provider user
- When they navigate to the Current Device Inventory page
- Then they are redirected to TCR/TCD Maintenance Status and no Total devices card is shown

**Scenario 7: Empty fleet**
- Given a tenant with zero devices in scope
- When the page opens
- Then the card is shown with a count of 0 (exact empty-state copy per Open Questions)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-88 / 10701 | FR-1 Labelled Total devices card on the page | AC1: page shows a summary card labelled for total devices | Scenario 1 |
| AF-88 / 10701 | FR-2 Card shows count of all devices | AC2: card shows the count of all devices in the fleet | Scenarios 2, 3, 7 |
| AF-88 / 10701 | FR-3 Visible at regions level on open | AC3: card visible when the page opens at the regions level | Scenario 1 |
| REQ-CI-CDI-001 / REQ-CI-CDI-005 (via code-repo-baseline) | Summary cards scoped to the user | Supports AC2 | Scenarios 3, 4, 5 |
| Golden Repo access control (personas-and-roles, architecture P9) | FR-4 scope applied, fail-closed | Supports AC2 | Scenarios 3, 4, 5 |
| Golden Repo page catalog | FR-5 Coin dispensers rolled into linked TCR | Supports AC2 | Scenario 2 |
| Golden Repo personas-and-roles | FR-7 Service Provider excluded | Supports AC1 | Scenario 6 |
| Golden Repo Prism naming and casing | FR-6 sentence-case label, numerals | Supports AC1 | Scenario 1 (copy review) |

## Open Questions

1. **Exact label text.** What is the exact card label (for example "Total devices")? The story only says "labelled for total devices".
2. **Device types in the count.** Confirm the count is of ATMs and TCRs with Coin Dispensers rolled into their linked TCR (consistent with the Golden Repo page catalog), rather than counting every physical device including coin dispensers.
3. **Scope.** Confirm the card must respect the user's branch/site scope (Golden Repo fail-closed scoping) versus always showing the tenant-wide fleet total.
4. **Filter interaction.** Should the count change with the page's device-type filter or with drill level (region/branch), or is it always the unfiltered fleet total? The acceptance criteria only require visibility at the regions level.
5. **Source/definition of "fleet".** Are decommissioned, archived or disabled devices included? The source does not define.
6. **Response contract.** What is the exact field name and shape for the total device count in the Current Device Inventory summary response (`GET /inventory/summary`)? Must be confirmed against the CI API contract (`ci-service-api.openapi.yaml`, not provided in full) before implementation.
7. **Placement and layout.** Position of the card relative to existing summary cards (for example current cash) and responsive behaviour is not specified; no design reference was provided.
8. **States.** Loading, error and zero/empty presentation and copy are not specified.
9. **Accessibility.** Any accessibility requirement beyond Prism defaults (for example announcements, contrast) is not stated.
10. **Application types / delivery order.** No user-selected application types or delivery order were supplied; confirm web-only.
11. **Performance and freshness target.** No NFR target is stated for card load time or data freshness (Golden Repo notes NFR targets as absent; freshness is undefined in the PRD, Open Question Q5 in the architecture).
12. **Role mapping.** The story actor "cash operations user" is not mapped to the Admin/User roles in source (Golden Repo OQ-012).
13. **Client naming in exports/copy.** Not applicable to this card, but the Golden Repo notes "Meridian Bank" literals as an open item (OQ-001); no such literal is required here.

## Source References

- Feature ID 10701; Feature Title "As a cash operations user, I want a total devices summary card on the Current Device Inventory page so that I can see how many devices are in the fleet at a glance".
- User story AF-88 and its three acceptance criteria (labelled card; count of all devices; visible at regions level).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles, scope, Service Provider redirect, OQ-012)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Current device inventory route `/inventory`, device scope: ATMs and TCRs, coin dispensers rolled into linked TCR)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (`GET /inventory/summary` built; summary cards; extend rather than re-plan)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (principles P5, P9, P10; tenant and scope model; decision H one database per tenant)
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (current-state semantics; ATM last approved EOD)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence case labels, numerals, no trailing colon)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (developer harness and test approach)
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (NFR targets and other gaps still absent)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (API contract; provided in truncated form, exact response shape not confirmed)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (adjacent drill-level/breadcrumb convention: default level is regions)