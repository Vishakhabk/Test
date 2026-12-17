# Feature: As a user, I want a colour-matched tooltip with a total when I hover over a denomination bar so that I can see exact dollar values per denomination
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Users viewing a denomination-based bar chart need exact dollar values per denomination, which the chart segments convey only visually. This feature adds a hover tooltip on a denomination bar that:

- lists each denomination's dollar value for that bar,
- colour-matches each entry to its corresponding chart segment, and
- shows a **Total** equal to the sum of the listed denomination dollar values.

The tooltip closes when the pointer leaves the bar. The expected outcome is that a user can read exact per-denomination dollar values and the bar total without leaving the chart or exporting data.

This spec covers user story AF-99 (feature 10712). The source does not name the specific chart or page(s) that carry denomination bars; see Scope and Open Questions.

## Scope

**In scope**
- A tooltip shown on pointer hover over a denomination bar in a chart that renders denominations as colour-coded segments.
- Per-denomination dollar-value entries in the tooltip, each colour-matched to the corresponding chart segment.
- A **Total** line equal to the sum of the denomination dollar values listed for that bar.
- Dismissal of the tooltip when the pointer moves off the bar.

**Out of scope (not stated in the source)**
- Selection of which page(s)/chart(s) host the tooltip (see Open Questions).
- Keyboard, touch, or screen-reader access to the tooltip (the source defines hover behaviour only; see Open Questions).
- Changes to chart data retrieval, chart drill behaviour, exports, or thresholds.
- Per-transaction views or any data not already present in the chart's bar data.
- New backend endpoints or data sources (none are stated in the source).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: not provided in job settings. The Golden Repo describes Cash Intelligence as a web page experience delivered as a React web component (`kbop-cash-intelligence`) served by the `api` unit of `ci-service` (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). Whether this feature is web-only is recorded as an Open Question rather than assumed.
- Delivery order and any mobile/native scope: not stated; see Open Questions.

## Actors and Permissions

| Actor | Description | Permission relevant to this feature |
|---|---|---|
| User | The story's actor ("As a user"). Maps to the Admin or User role in the Golden Repo, but the source does not state the mapping for this story. | Can see the tooltip on any chart they are already permitted to view. |

Source-supported constraints:
- The tooltip only presents data already shown for the bar the user can view; it introduces no new data access. Role/scope rules (Admin, User, Service Provider; branch/site and device-model scoping, fail-closed) continue to govern which bars and data a user sees (`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`).
- Whether the Service Provider role sees this tooltip is determined by whether that role can access the host chart; see Open Questions.

## Feature Development Intent

This is feature-development work: build new interactive behaviour on top of existing denomination bar charts. Today the chart conveys composition only visually. The delivered outcome is a hover tooltip that exposes exact dollar values per denomination, colour-matched to the chart segments, plus a computed Total, so users can read precise amounts in place.

This work extends the existing frontend micro-frontend (`frontend/`), which the code-repo baseline lists as built (skeleton) with only the Home view and no analytics pages built. The feature must be delivered on the page(s) that host denomination bars; those page(s) are not identified in the source (see Open Questions).

## UI Design & Interaction Contract

**Trigger and dismissal**
- Hovering the pointer over a denomination bar displays a tooltip for that bar.
- Moving the pointer off the bar closes the tooltip.

**Tooltip content**
- One entry per denomination represented in that bar, showing the denomination and its dollar value.
- Each entry is rendered in the same colour as its corresponding chart segment.
- A **Total** entry showing the sum of the denomination dollar values listed for that bar.

**Formatting and copy (Golden Repo-sourced conventions)**
- Dollar values are currency-formatted. The Golden Repo states that chart tooltip values are currency-formatted (`REQ-CI-HEOD`, Historic EOD Inventory multi-line chart: "tooltip values are currency-formatted"; `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`).
- Denomination presentation order: where the Golden Repo orders denominations, it lists them from $100 down to $0.01 (`REQ-CI-HEOD` denomination breakdown and exports). Applying that order within the tooltip is a Validate item (see Open Questions) because the source story does not state an order.
- UI copy follows Prism casing rules: ordinary-language text uses sentence case, with no trailing colon on labels and no terminal period on single-phrase labels (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). The label text for the total ("Total") is as given in the story.
- Numerals are used for countable values (Prism casing guidance).

**Colour**
- Segment colour is the single source of truth for the tooltip entry colour; tooltip and segment must not diverge. The specific colour tokens are governed by the Prism design system; no token names are specified in the source (see Open Questions).

**States**
- Not stated in source: behaviour for bars with zero-value denominations, empty bars, or loading/error states. Recorded in Open Questions rather than invented.

**Accessibility**
- Not stated in the source. Recorded in Open Questions.

## API Contract

No API operation, endpoint, request/response schema, or error contract is stated in the source for this feature. The tooltip is specified as a presentation behaviour over the denomination data already supplied to the chart. No new or changed API is specified. Any need for additional denomination-level amounts from the service is an Open Question.

## Business Logic & Rules

- **BR-1 Per-denomination values.** The tooltip lists the dollar value of each denomination in the hovered bar.
- **BR-2 Colour matching.** Each tooltip entry uses the same colour as its corresponding chart segment.
- **BR-3 Total.** Total = sum of the denomination dollar values listed in that bar's tooltip.
- **BR-4 Dismissal.** The tooltip is visible only while the pointer is over the bar; it closes when the pointer moves off the bar.
- **BR-5 Denomination amounts are derived values.** Golden Repo architecture states that denomination counts are the stored truth and amounts are derived from count × face value (principle P4 in `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`). The tooltip presents the dollar values the chart already holds and does not recompute them independently, so the tooltip and chart agree. Exact data source is a Validate item (Open Questions).
- **BR-6 Fail-closed scope.** The tooltip shows only values from bars the user is already authorised to view (access scoping is fail-closed per `personas-and-roles.md` and P9 in `architecture-overview.md`).

## Data Model & Validation

- No new entities or fields are specified in the source.
- Data consumed (conceptual): per bar, a set of (denomination, dollar value) pairs and the bar's segment colour per denomination. Denominations used in the Golden Repo are $100 through $0.01 (`req-historic-eod-inventory.md`; `export-and-report-specifications.md`). Which denominations a given chart includes is not stated for this feature.
- Validation:
  - Total equals the sum of the displayed denomination dollar values for that bar (exact money; the Golden Repo requires money be exact, `DECIMAL(19,4)` at storage, P4).
  - Displayed values are currency-formatted and consistent with the bar's data.
- Rounding, precision to display (for example whether cents are shown), and treatment of denominations with $0 value: not stated; see Open Questions.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | When the pointer hovers over a denomination bar, the system displays a tooltip for that bar. | AF-99 AC1 |
| FR-2 | The tooltip lists each denomination's dollar value for that bar. | AF-99 AC1 |
| FR-3 | Each denomination entry in the tooltip is rendered in the same colour as its corresponding chart segment. | AF-99 AC2 |
| FR-4 | The tooltip includes a Total equal to the sum of the denomination dollar values listed for that bar. | AF-99 AC3 |
| FR-5 | When the pointer moves off the bar, the tooltip closes. | AF-99 AC4 |
| FR-6 | Dollar values in the tooltip are currency-formatted. | Golden Repo: `req-historic-eod-inventory.md` (tooltip values currency-formatted) — Validate for this chart |
| FR-7 | Tooltip content is limited to data for bars the user is permitted to view. | Golden Repo: `personas-and-roles.md`, `architecture-overview.md` P9 |
| FR-8 | Tooltip labels follow Prism sentence-case and no-trailing-colon conventions. | Golden Repo: `prism-naming-and-casing.md` |

Items without a source decision (host chart, ordering, zero-value handling, accessibility, touch/keyboard) are recorded under Open Questions and are not assigned requirement IDs.

## Non-Functional Requirements

- **Accuracy:** Tooltip values and Total must exactly match the chart's underlying denomination amounts; money is exact (Golden Repo P4).
- **Consistency:** Tooltip entry colours must match segment colours at all times.
- **Security / access:** No additional data exposure beyond the user's authorised scope; fail-closed scoping applies (`architecture-overview.md` P9; `audit-and-security.md`).
- **Privacy:** The tooltip shows aggregate cash amounts only; no end-customer personal data is involved (P10).
- **Performance, accessibility, observability:** No targets are stated in the source (see Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance selected with this job (informs implementation; not requirements):

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism naming and sentence-case conventions for UI copy and labels.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — the frontend is a React web component; extend existing code rather than re-plan built items; no analytics pages are built yet.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — counts are truth and amounts are derived (P4); fail-closed scoping (P9).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` — local development harness; synthetic data only (relevant to preparing verification data, not to product behaviour).

## Acceptance Scenarios

**Scenario 1 — Hover shows per-denomination values**
- Given a denomination bar is displayed with several denomination segments
- When the user hovers the pointer over the bar
- Then a tooltip appears listing each denomination's dollar value for that bar

**Scenario 2 — Colour matching**
- Given the tooltip is displayed for a bar
- When the user compares each tooltip entry to the chart
- Then each entry is in the same colour as its corresponding chart segment

**Scenario 3 — Total**
- Given the tooltip is displayed for a bar whose denomination values are, for example, $500.00, $200.00 and $50.00 (illustrative values)
- When the user reads the tooltip
- Then it shows a Total of $750.00, equal to the sum of the listed denomination values

**Scenario 4 — Dismissal**
- Given the tooltip is displayed
- When the user moves the pointer off the bar
- Then the tooltip closes

**Scenario 5 — Moving between bars**
- Given the tooltip is displayed for bar A
- When the user moves the pointer directly onto bar B
- Then the tooltip for bar A closes and the tooltip for bar B displays that bar's values and Total (derived from FR-1/FR-5; exact transition behaviour is a Validate item)

**Scenario 6 — Scoped data only**
- Given a user whose access scope excludes certain branches/devices
- When the user hovers a bar they are permitted to view
- Then the tooltip shows values only for that bar and no data from out-of-scope locations

**Scenario 7 — Total consistency (failure/negative path)**
- Given the tooltip is displayed
- When the sum of the listed denomination values is computed independently
- Then it equals the displayed Total; a mismatch is a defect

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-99 | FR-1 Tooltip displays on bar hover | AC1: Hovering over a bar displays a tooltip | Scenario 1 |
| AF-99 | FR-2 Tooltip lists each denomination's dollar value | AC1: tooltip lists each denomination's dollar value for that bar | Scenarios 1, 3 |
| AF-99 | FR-3 Entries colour-matched to segments | AC2: each entry uses the same colour as its chart segment | Scenario 2 |
| AF-99 | FR-4 Total equals sum of listed values | AC3: tooltip includes a Total equal to the sum | Scenarios 3, 7 |
| AF-99 | FR-5 Tooltip closes when pointer leaves bar | AC4: moving the pointer off the bar closes the tooltip | Scenarios 4, 5 |
| Golden Repo `req-historic-eod-inventory.md` | FR-6 Currency-formatted values | Currency formatting of tooltip values (Validate) | Scenarios 1, 3 |
| Golden Repo `personas-and-roles.md`, `architecture-overview.md` | FR-7 Scoped data only | Fail-closed scope applies | Scenario 6 |
| Golden Repo `prism-naming-and-casing.md` | FR-8 Prism copy conventions | Sentence case, no trailing colon | Review of UI copy against Prism rules |

## Open Questions

1. **Host chart(s) and page(s):** Which chart(s)/page(s) render denomination bars that get this tooltip (for example Current Device Inventory, Historic EOD Inventory, ATM Usage, TCR Usage Health, Dashboard widgets, or another)? The source story does not name them.
2. **Bar definition:** What does one bar represent (for example a date, a device, a region/branch, or a period), and is the bar stacked by denomination?
3. **Denomination set and order:** Which denominations does the chart include, and in what order should tooltip entries appear? (The Golden Repo lists denominations from $100 down to $0.01 elsewhere; is that order required here?)
4. **Zero-value denominations:** Should denominations with a $0 value be listed or omitted? (The Golden Repo skips denominations with no activity in exports; applicability to the tooltip is not stated.)
5. **Total scope:** If the chart supports hiding/filtering denomination segments, is Total the sum of only the denominations listed in the tooltip (as AF-99 states) or of all denominations in the bar?
6. **Coin dispenser handling:** Where applicable, coin dispenser denominations are merged into the linked TCR in the Golden Repo requirements; does the tooltip show merged coin denominations for TCR bars?
7. **Formatting details:** Required display precision for dollar values (whole dollars vs cents), thousands separators, and currency symbol/locale.
8. **Colour specification:** Which Prism colour tokens (chart colour roles) map to each denomination, and how does the tooltip obtain the segment colour (shared token vs derived)?
9. **Accessibility:** Required behaviour for keyboard focus, touch (tap) devices, and screen readers, and whether hover-only access is acceptable. Contrast and colour-only-encoding expectations (the denomination label accompanies the colour) are unspecified.
10. **Platform scope:** Is this web-only, or are mobile/touch or other application types in scope? User-selected application types are not provided.
11. **Data source:** Does the existing chart data already contain per-denomination dollar values, or is an additional API field needed? The source states no API change.
12. **Tooltip positioning and transitions:** Positioning relative to the bar/viewport edge, behaviour when moving between adjacent bars, and any show/hide delay are not stated.
13. **Empty/error/loading states:** Behaviour for bars with no data or when data is unavailable.
14. **Role applicability:** Whether Service Provider users (who see only TCR/TCD pages) are expected to see this tooltip wherever they can view a denomination bar.
15. **Test data:** The Golden Repo notes it carries open questions OQ-001 and OQ-004 and related items (`assumptions-dependencies-open-questions.md`); any that bear on denomination chart behaviour should be reviewed before implementation. The full contents of that file were not available in the supplied context.

## Source References

**Backlog**
- Feature 10712: "As a user, I want a colour-matched tooltip with a total when I hover over a denomination bar so that I can see exact dollar values per denomination" (State: New).
- User story AF-99 (same title) and its four acceptance criteria (tooltip on hover; colour-matched entries; Total equals sum; closes on pointer leave).
- Generation constraints: monolith architecture; TDD artifacts excluded; open questions carried forward unanswered.

**Golden Repo files used**
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` — chart tooltip currency formatting; denomination ordering ($100 to $0.01); coin dispenser merge.
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — roles and fail-closed scoping.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism copy and casing conventions; colour role guidance.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — counts are truth/amounts derived (P4); fail-closed scope (P9); no end-customer PII (P10).
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — data-handling and access constraints.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — frontend state (React web component; pages not yet built).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` — synthetic-data and developer-harness conventions.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — catalogue of pages/widgets considered when identifying candidate host pages (no host page is asserted).
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` — denomination ordering in exports (context only).