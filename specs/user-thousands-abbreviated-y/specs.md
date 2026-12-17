# Feature: As a user, I want a thousands-abbreviated Y-axis and a legend showing only the denominations in the data so that I can read the denomination chart quickly
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence users who open the denomination chart on the **Current Device Inventory** page need to read it at a glance. Today the chart's Y-axis can show long raw currency values, and its legend is not constrained to the denominations that are actually in the data being shown. This feature makes two presentation changes to the denomination chart:

1. The Y-axis values are abbreviated in thousands (`k`).
2. The legend lists a denomination only when that denomination is present in the current data, and it updates when the data changes.

Expected outcome: a user can scan the denomination chart, read magnitudes from a compact axis, and match series to the legend without seeing entries for denominations that have no data.

This specification covers the single user story **AF-97** under Feature **10710**. It is one work-item group (the denomination chart presentation on the Current Device Inventory page) and is deliberately limited to the axis and legend behavior stated in the story.

## Scope

**In scope**
- Y-axis value abbreviation in thousands (`k`) on the denomination chart of the Current Device Inventory page.
- Legend content on that chart: only denominations present in the current data are listed.
- Legend updates when the underlying data changes (for example, a change of scope or filter that changes the data set).

**Out of scope** (not stated in the source; not specified here)
- Other charts, including the Historic EOD Inventory multi-line chart, which has its own Y-axis requirement (`REQ-CI-HEOD`, acceptance criterion 3 of the trend-chart story) and is not changed by this feature.
- Tooltip formatting, series colors, chart type, drill behavior, sorting, or export content.
- New API operations, new data fields, or changes to thresholds and Settings.
- Governance, design-system conventions, or other work-item groups in the 128-item generation set; each is specified in its own spec.

## Application Type & Platform Context

- Admitted/user-selected architecture style: **monolith** (from job settings; configuration only).
- No user-selected application types or delivery order are provided in the source. The backlog describes a page of the Cash Intelligence web micro-frontend, but the application type is not stated as a job setting. The only platform indication is a non-normative heuristic hint, which is not treated as source evidence. Application-type classification is recorded as an Open Question.
- Golden Repo context: the product is a Kotlin/Ktor `ci-service` serving a React web-component frontend (`kbop-cash-intelligence`) built on Prism, per `code-repo-baseline.md`. The Current Device Inventory page is not yet fully built; only the summary-cards endpoint exists.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| User (signed-in) | Story: "As a user" | Views the denomination chart on the Current Device Inventory page |
| Admin | `personas-and-roles.md` | Has access to all analytics pages |
| Service Provider | `personas-and-roles.md` | Sees only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; the Current Device Inventory page is hidden from this role |

- Analytics for the User role are scoped to the user's assigned branches/sites (`personas-and-roles.md`); the denomination chart therefore reflects only data in the caller's scope.
- Whether the chart's data scoping additionally follows the page's location and device-type filters is a page-level behavior not defined in the source (see Open Questions).

## Feature Development Intent

This is **feature-development work**: it changes how an existing (planned) page element is presented. The behavior to build or change:

- Render the denomination chart's Y-axis tick labels in compact thousands notation.
- Build the legend from the set of denominations present in the data currently displayed, not from a fixed list of all possible denominations.
- Recompute the legend whenever the displayed data changes.

The delivered outcome is a denomination chart whose axis and legend are faster to read, with no change to the underlying data, scope rules, or access control.

## UI Design & Interaction Contract

**Screen**: Current Device Inventory page (route `/inventory`, per `page-and-widget-catalog.md`); component: denomination chart.

**Y-axis**
- Tick labels are abbreviated in thousands using the `k` suffix.
- The abbreviation applies to the Y-axis only. This story states no change to tooltip or other value formatting.

**Legend**
- Contains one entry per denomination present in the current data.
- A denomination absent from the current data has no legend entry.
- When the data changes, the legend is rebuilt to reflect the denominations present in the new data.

**Copy/label conventions** (Prism naming and casing, `prism-naming-and-casing.md`, non-normative design guidance applied where relevant):
- Legend labels and any visible text are ordinary language and use sentence case, except proper nouns.
- Denomination labels are shown as currency denomination values (for example `$100`); the exact legend label format is not specified in the source and is recorded as an Open Question.
- No trailing colons on labels; no terminal period on single-phrase labels.

**States**
- Data present with a subset of denominations: axis abbreviated; legend lists only those denominations.
- Data changes: legend refreshes to match the new data.
- Empty data / no denominations: chart and legend behavior is not defined in the source (see Open Questions).

**Accessibility**: no accessibility requirements are stated in the source for this chart. Recorded as an Open Question rather than invented.

## API Contract

No API operation for this feature is defined in the source. The Golden Repo baseline (`code-repo-baseline.md`) shows that `GET /inventory/summary` exists (summary cards only) and that the rest of the Current Device Inventory page, including any denomination data endpoint, is **not built**. This spec does not invent an endpoint, method, or schema. The data source and response shape for the denomination chart are recorded as Open Questions. Any API used must honor tenant routing and caller-scope rules (`/session`-based scope applied by the service, fail-closed) stated in the Golden Repo architecture.

## Business Logic & Rules

- **BR-1 (axis abbreviation):** Y-axis values are shown in thousands, using `k`.
- **BR-2 (legend membership):** a denomination appears in the legend if and only if it is present in the current data.
- **BR-3 (absent denominations):** a denomination absent from the current data does not appear in the legend.
- **BR-4 (legend reactivity):** when the data changes, the legend reflects the denominations present in the new data.
- **BR-5 (scope fidelity, from Golden Repo):** the data that drives the chart, and therefore the legend, is limited to devices in the caller's access scope (fail-closed: no scope rows means no data).
- **BR-6 (device roll-up, from Golden Repo):** on this page, Coin Dispensers are rolled into their linked TCR (`page-and-widget-catalog.md`); the definition of "present in the data" therefore applies after that roll-up. Whether coin denominations (for example `$0.25`) are plotted on this chart is not stated (see Open Questions).

## Data Model & Validation

No new entities or fields are introduced by this story. The chart consumes existing denomination-level inventory data (per-denomination counts/amounts from the current inventory model, `cash_device_inventory_current*` in the Golden Repo architecture). Validation rules:

- A denomination's "presence" definition (for example, count greater than zero versus any row existing for it) is not specified in the source and is recorded as an Open Question.
- Money values are exact decimals (`DECIMAL(19,4)` per Golden Repo principle P4); abbreviation to `k` is a display-only transformation and must not alter the stored or computed values.
- The rounding/precision of abbreviated values (for example `1.5k` versus `2k`) is not specified (see Open Questions).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The Y-axis of the denomination chart on the Current Device Inventory page shall display values abbreviated in thousands (`k`). | AF-97 AC1 |
| FR-2 | The legend shall list a denomination only when that denomination is present in the current data. | AF-97 AC2 |
| FR-3 | A denomination absent from the current data shall not appear in the legend. | AF-97 AC3 |
| FR-4 | When the data changes, the legend shall be updated to reflect the denominations present in the new data. | AF-97 AC4 |
| FR-5 | The chart and its legend shall use only data within the signed-in user's access scope. | `personas-and-roles.md`; `audit-and-security.md` (fail-closed scope) |
| FR-6 | Abbreviation shall be display-only and shall not change underlying values or any exported/served data. | Golden Repo P4 (counts truth, amounts derived); no export change stated in AF-97 |

## Non-Functional Requirements

No performance, reliability, or observability targets are stated for this story. NFR targets are absent from the Golden Repo as well (`draft-status-and-gaps.md`: "NFR targets still absent"). The following are inherited constraints that apply, not new targets:

- **Security / tenancy:** data access remains fail-closed and tenant-isolated (one database per tenant); the chart must not expose data outside the caller's scope.
- **Privacy:** no end-customer personal data is involved (Golden Repo P10); this change adds none.
- **Accessibility, performance, and browser support:** not stated; see Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance from explicitly selected Golden Repo files. These are not requirements.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (non-normative): ordinary language such as legend labels uses sentence case; names use Title Case; numerals for countable values.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (non-normative): scope and tenant-isolation constraints that bound what data the chart may show.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (non-normative): extend existing modules; the Current Device Inventory page and any denomination endpoint are not yet built, and a story touching an existing item should name the module or path it extends.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (non-normative): the page's route and the Coin Dispenser roll-up into the linked TCR.

## Acceptance Scenarios

**Scenario 1: Y-axis abbreviated in thousands**
- Given a user viewing the Current Device Inventory page with denomination data in scope
- When the denomination chart is rendered
- Then the Y-axis values are shown abbreviated in thousands with the `k` suffix

**Scenario 2: Legend shows only denominations in the data**
- Given the current data contains only some denominations (for example `$100`, `$20` and `$5`)
- When the chart is rendered
- Then the legend lists exactly those denominations

**Scenario 3: Absent denomination not in legend**
- Given a denomination has no data in the current data set
- When the chart and legend are rendered
- Then that denomination does not appear in the legend

**Scenario 4: Legend reflects changed data**
- Given the chart is showing data with denominations `$100` and `$20`
- When the data changes so that `$50` is now present and `$20` is no longer present
- Then the legend updates to list `$100` and `$50` and no longer lists `$20`

**Scenario 5 (scope boundary): Out-of-scope data excluded**
- Given a user whose access is limited to specific branches/sites
- When the chart is rendered
- Then the Y-axis and legend are derived only from data in the user's scope

**Scenario 6 (failure/edge, defined by gap): No denomination data**
- Given the current data contains no denominations
- When the chart is rendered
- Then the behavior is undefined by the source (see Open Questions) and must be decided before implementation

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-97 / Feature 10710 | FR-1: Y-axis abbreviated in thousands (`k`) | AC1: Y-axis shows values abbreviated in thousands (k) | Scenario 1 |
| AF-97 / Feature 10710 | FR-2: Legend lists a denomination only when present in current data | AC2: Legend lists a denomination only when it is present in the current data | Scenario 2 |
| AF-97 / Feature 10710 | FR-3: Absent denomination not in legend | AC3: A denomination absent from the current data does not appear in the legend | Scenario 3 |
| AF-97 / Feature 10710 | FR-4: Legend reflects new data on change | AC4: When the data changes, the legend reflects the denominations present in the new data | Scenario 4 |
| `personas-and-roles.md`; `audit-and-security.md` | FR-5: Chart limited to caller's scope | Supports AC1-AC4 (data scope) | Scenario 5 |
| Golden Repo P4 | FR-6: Abbreviation is display-only | Supports AC1 | Scenario 1 (verify underlying values unchanged) |

## Open Questions

1. **Application type:** no user-selected application type is provided; confirm the delivery platform (web micro-frontend assumed from Golden Repo, not from job settings).
2. **Data source/endpoint:** which API operation supplies denomination-level current inventory to the chart? `GET /inventory/summary` exists but covers summary cards only; the denomination endpoint and response shape are undefined.
3. **Definition of "present in the data":** is a denomination present when its count/amount is greater than zero, or when any row exists for it (including a zero value)?
4. **Coin denominations:** are coin denominations (for example `$0.25`) plotted and listed on this chart, given Coin Dispensers are rolled into the linked TCR?
5. **Chart scope and filters:** does the chart respect the page's location and device-type filters, and does the legend recompute when those filters change?
6. **Abbreviation rules:** how are values below 1,000 shown (for example `500` versus `0.5k`)? How many decimals are shown (for example `1.5k` versus `2k`)? What is the tick interval?
7. **Legend label format and order:** how are denominations labeled (for example `$100`) and in what order are they listed (descending face value, or following chart series order)?
8. **Empty state:** what does the chart and legend show when no denominations are present, or when the data is loading or errored?
9. **Tooltip formatting:** does the tooltip continue to show full currency-formatted values while the axis is abbreviated? The Historic EOD story pairs abbreviation with currency-formatted tooltips, but AF-97 does not state this.
10. **Accessibility:** are there requirements for color contrast, text alternatives, or keyboard interaction on the chart and legend?
11. **Legend interactivity:** are legend entries clickable or togglable? The source does not say.
12. **Role access:** confirm the denomination chart is visible to Admin and User and hidden from Service Provider, per the role-to-page access in `personas-and-roles.md`.
13. **Responsive behavior:** is any behavior required for narrow widths or when many denominations are present?

## Source References

- Feature ID **10710**: "As a user, I want a thousands-abbreviated Y-axis and a legend showing only the denominations in the data so that I can read the denomination chart quickly"
- User Story **AF-97** (State: New), including acceptance criteria AC1-AC4 and the stated context and key functionality
- Golden Repo reference named by the story: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (context only: it shows the product's existing "Y-axis abbreviated in thousands (k)" convention for the Historic EOD chart; its requirements are not changed by this feature)
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`
- BRD references: none provided in the source context