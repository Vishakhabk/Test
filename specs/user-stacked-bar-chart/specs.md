# Feature: As a user, I want a stacked bar chart of notes and coins by dollar denomination on the Current Device Inventory page so that I can see the cash makeup of each bar
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Add a stacked bar chart to the Current Device Inventory page that shows the cash makeup of each bar by denomination. Each segment of a bar represents one denomination and is sized by its dollar value. The chart supports six note denominations ($100, $50, $20, $10, $5, $1) and four coin denominations ($0.25, $0.10, $0.05, $0.01). Notes and coins appear as separate segments within the same stacked bar.

Business outcome: a user can see, at a glance, how the cash held in each bar is split across denominations without leaving the Current Device Inventory page.

Axis formatting, legend behaviour, caption and tooltip are covered by separate stories and are not part of this spec.

## Scope

**In scope**
- A stacked bar chart on the Current Device Inventory page (route `/inventory`).
- One segment per denomination within each bar, sized by the denomination's dollar value.
- Note denominations: $100, $50, $20, $10, $5, $1.
- Coin denominations: $0.25, $0.10, $0.05, $0.01.
- Notes and coins rendered as separate segments within the same stacked bar.

**Out of scope**
- Axis formatting, legend behaviour, caption and tooltip (separate stories, per the user story description).
- Any other page or widget (Dashboard widget, Historic EOD Inventory chart, etc.).
- New data ingestion or changes to source systems.
- Product delivery timelines and TDD test artifacts (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: monolith.
- No user-selected application types or admitted job-settings classification were provided in SOURCE CONTEXT. The frontend is described in the Golden Repo as a React micro-frontend (`kbop-cash-intelligence`) served by the `api` unit of ci-service; see Open Questions for confirmation of application type.

## Actors and Permissions

| Actor | Access to this chart |
|---|---|
| Admin | Can view the Current Device Inventory page and chart (all analytics pages). |
| User | Can view the chart for data scoped to assigned branches/sites. |
| Service Provider | Not stated as having access to the Current Device Inventory page; only TCR/TCD Maintenance Status and TCR/TCD Usage and Health are accessible. |

The user story uses the generic actor "user". Scoping follows the Golden Repo rule that data is restricted to the caller's scope and fails closed (no scope rows means no data).

## Feature Development Intent

This is feature-development work extending an existing page. The Current Device Inventory page already exists in the catalog (route `/inventory`), and the code repository baseline reports `GET /inventory/summary` and the summary cards as built, with the rest of the CDI page not built. The work is to build the denomination chart on that page so that cash composition by denomination is visible per bar.

## UI Design & Interaction Contract

- The Current Device Inventory page displays a stacked bar chart of denominations.
- Each bar is composed of stacked segments; each segment represents exactly one denomination.
- Segment size is proportional to the denomination's dollar value (amount), not to its count.
- Notes and coins are separate segments within the same stacked bar.
- Denominations are displayed in dollar terms: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01.
- Casing and copy for any text introduced by this feature follow Prism conventions: names are Title Case; labels, headings and messages are sentence case; numerals for countable values (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).

Not specified by source (see Open Questions): what each bar represents (device, branch, region, drill level), segment ordering, colors, empty state, loading state, responsive behaviour, and accessibility behaviour.

## API Contract

No chart-specific API operation is defined in SOURCE CONTEXT.

Context from the Golden Repo:
- `GET /inventory/summary` exists (summary cards: devices and current cash in the user's scope, filtered by `locationId` and `deviceType`) per `code-repo-baseline.md`. It returns summary cards only and is not stated to carry per-denomination data.
- Page queries are scoped through the user scope views bound to the caller's `user_id` (`acc_v_user_device_scope`), fail-closed (`audit-and-security.md`, `architecture-overview.md` P9).
- Current inventory is held in `cash.device_inventory_current(_line)` and rolled up for coin devices via `cash.v_device_rollup` (`freshness-options.md`, `ddl-deviations.md` D-B21).

The endpoint, request parameters and response schema that supply per-denomination data to the chart are not stated and are recorded as Open Questions. No endpoint shall be assumed.

## Business Logic & Rules

1. Each segment represents one denomination and is sized by its dollar value.
2. Supported denominations are exactly: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01.
3. Notes and coins are rendered as separate segments in the same stacked bar.
4. Coin dispensers are not shown as separate entries; a coin dispenser's inventory is rolled into its linked TCR (Golden Repo page catalog: "Coin Dispensers rolled into linked TCR"; `ddl-deviations.md` D-B21). Whether this rollup applies to the chart is to be confirmed (see Open Questions).
5. Denomination amounts are derived from counts (counts are truth, amounts are derived; `architecture-overview.md` P4), so segment dollar value = count × face value.
6. Current inventory for ATMs is the last approved EOD (`basis = 'last_eod'`), shown with an "as of" label per the freshness design (`freshness-options.md`); whether the chart shows an as-of indication is not stated (see Open Questions).
7. Data visible in the chart is limited to the user's assigned branches/sites and, for fail-closed behaviour, no scope means no data (`personas-and-roles.md`, `architecture-overview.md` P9).

## Data Model & Validation

Source-supported entities and fields:
- Denomination reference (`denomination_id`, face value) with the ten denominations listed above.
- Device inventory current lines holding per-denomination counts, with amounts as persisted computed columns (`cash.device_inventory_current(_line)`).
- Money values are `DECIMAL(19,4)` (P4).

Validation:
- Only the ten supported denominations are charted.
- Segment value = denomination count × face value; a denomination with a zero count contributes a zero-size segment.
- Coin denominations are valued at $0.25, $0.10, $0.05, $0.01 (not as whole dollars).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The Current Device Inventory page shall display a stacked bar chart of denominations. |
| FR-2 | Each segment within a bar shall represent exactly one denomination. |
| FR-3 | Each segment shall be sized by its denomination's dollar value. |
| FR-4 | The chart shall support the note denominations $100, $50, $20, $10, $5 and $1. |
| FR-5 | The chart shall support the coin denominations $0.25, $0.10, $0.05 and $0.01. |
| FR-6 | Notes and coins shall appear as separate segments within the same stacked bar. |
| FR-7 | The chart shall present only data within the signed-in user's access scope. |

## Non-Functional Requirements

- **Access control:** Chart data must respect the fail-closed branch/site scope applied to all page queries (`architecture-overview.md` P9; `audit-and-security.md`).
- **Data accuracy:** Money is exact decimal (`DECIMAL(19,4)`); amounts are derived from counts.
- **Casing and copy:** Any text introduced follows Prism naming and casing rules (`prism-naming-and-casing.md`).
- **Data hygiene:** The chart must not display end-customer personal data; CI holds none (P10).
- No performance, accessibility, reliability or observability targets for this feature are stated in SOURCE CONTEXT (see Open Questions; the Golden Repo notes NFR targets are still absent per `draft-status-and-gaps.md`).

## Applicable Engineering Guidance

Non-normative engineering guidance from selected Golden Repo files (not requirements):
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism naming and casing conventions for names versus ordinary-language text.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: counts-are-truth/amounts-derived (P4), fail-closed scope (P9), derived values computed at request time (P11).
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: where current inventory is read from and how "as of" is carried.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: existing CDI summary endpoint and frontend skeleton to extend rather than re-plan.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`: coin roll-up view behaviour (D-B21).

## Acceptance Scenarios

**Scenario 1: Chart is displayed**
- Given a signed-in user with access to the Current Device Inventory page and in-scope inventory data
- When the user opens the page
- Then a stacked bar chart of denominations is displayed.

**Scenario 2: Segments are denominations sized by dollar value**
- Given a bar with $100 count of 2 and $20 count of 5
- When the chart renders
- Then the bar contains one segment for $100 sized to $200 and one segment for $20 sized to $100.

**Scenario 3: Note denominations supported**
- Given inventory containing notes of each denomination
- When the chart renders
- Then segments exist for $100, $50, $20, $10, $5 and $1 as applicable to the data.

**Scenario 4: Coin denominations supported**
- Given inventory containing coins of each denomination
- When the chart renders
- Then segments exist for $0.25, $0.10, $0.05 and $0.01 as applicable to the data, valued at their cent amounts.

**Scenario 5: Notes and coins are separate segments in one bar**
- Given a bar whose inventory includes both notes and coins
- When the chart renders
- Then notes segments and coins segments appear as separate segments within the same stacked bar.

**Scenario 6: Out-of-scope data is not shown (failure path)**
- Given a user whose scope contains no branches/sites
- When the user opens the page
- Then no denomination data for other branches/sites is shown (fail-closed).

**Scenario 7: Denomination with zero count**
- Given a bar where the $5 count is 0
- When the chart renders
- Then the $5 segment contributes zero dollar value (it adds no visible height).

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-96 | FR-1 | The Current Device Inventory page displays a stacked bar chart of denominations. | Scenario 1 |
| US AF-96 | FR-2, FR-3 | Each segment within a bar represents one denomination and is sized by its dollar value. | Scenarios 2, 7 |
| US AF-96 | FR-4 | The chart supports the note denominations $100, $50, $20, $10, $5 and $1. | Scenario 3 |
| US AF-96 | FR-5 | The chart supports the coin denominations $0.25, $0.10, $0.05 and $0.01. | Scenario 4 |
| US AF-96 | FR-6 | Notes and coins appear as separate segments within the same stacked bar. | Scenario 5 |
| Golden Repo (personas-and-roles.md; architecture-overview.md P9) | FR-7 | Data shown is limited to the user's assigned scope (fail-closed). | Scenario 6 |

## Open Questions

1. What does each bar represent (region, branch, device), and does the chart follow the page's drill level and filters (`locationId`, `deviceType`)?
2. Which API operation supplies per-denomination current inventory to the chart? `GET /inventory/summary` returns summary cards only; is a new endpoint or an extension of it required, and what is its request/response schema?
3. Are coin dispensers rolled into their linked TCR's bar for this chart, consistent with the Golden Repo roll-up rule?
4. Should the chart show an "as of" indication, given ATM current inventory is the last approved EOD?
5. What are the segment ordering, colors and the visual distinction between notes and coins (design tokens)?
6. What are the empty, loading and error states for the chart?
7. What are the accessibility requirements (for example, text alternative or data table equivalent)?
8. What is the application type/platform classification (the Golden Repo indicates a web micro-frontend; no user-selected application type was provided)?
9. Is the Service Provider role excluded from this page and chart, as implied by the role access rules?
10. Are there performance or data-volume targets for rendering the chart (Golden Repo notes NFR targets are absent)?
11. Is the chart per-bar denomination breakdown consistent with how any existing page chart (for example Historic EOD Inventory, which uses a multi-line chart) is expected to relate, or is this a distinct widget?

## Source References

- Feature ID / Reference: 10709
- User story: US AF-96 (acceptance criteria and description as provided)
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (context on denomination handling and coin dispenser merging)
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`