# Feature: As an analyst, I want the Overstock analysis widget to show the total cash overage in USD across flagged devices so that I can see how much excess cash is held
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The Overstock analysis widget on the Cash Intelligence dashboard must display a single figure for the **total cash overage in USD across all flagged devices**, so an analyst can see at a glance how much excess cash the institution is holding. The total is the sum of each flagged device's cash overage. Each device's own acceptable-discrepancy rule is applied when that device's overage is calculated, and devices that are not flagged do not contribute.

Expected outcome: a correctly summed, USD-formatted total on the widget that is consistent with the flagging logic and per-device acceptable-discrepancy rules of the Overstock Analysis page.

## Scope

**In scope**
- A single total cash overage value on the Overstock analysis widget, formatted as USD currency.
- Summation of cash overage across all flagged devices only.
- Application of each device's own acceptable-discrepancy rule when calculating that device's overage.

**Out of scope**
- Per-device overage breakdown, drill-down or export beyond what already exists on the Overstock Analysis page (no source support in this story).
- Definition or change of the flagging rules or thresholds themselves (governed by Settings and business rules, not by this story).
- Coin Dispensers (catalogued as excluded from Overstock analysis).
- Any change to other dashboard widgets.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification were provided in SOURCE CONTEXT; see Open Questions.
- The widget is part of the Cash Intelligence Dashboard (route `/overstock` for the detail page), delivered as the `kbop-cash-intelligence` micro-frontend served by the `api` unit of ci-service (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).

## Actors and Permissions

| Actor | Permission / constraint | Source |
|---|---|---|
| Analyst (story actor) | Views the widget. Whether "analyst" maps to Admin or User is not stated (see Open Questions). | `personas-and-roles.md` (OQ-012) |
| Admin / User | Access all analytics pages, including the dashboard. Analytics are scoped to the user's assigned branches/sites for the User role. | `personas-and-roles.md` |
| Service Provider | Sees only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages are hidden, so the Overstock widget is not shown. | `personas-and-roles.md` |

Branch/site scope is fail-closed: a user with no scope rows sees no data (`audit-and-security.md`, `architecture-overview.md` P9).

## Feature Development Intent

This is new feature work: the Overstock analysis widget must surface one aggregate monetary figure (total cash overage, USD) that summarises overstock across all flagged devices. The delivered behavior is a correctly calculated and formatted total that respects per-device acceptable-discrepancy rules and excludes unflagged devices, matching the Overstock Analysis page's flagging.

## UI Design & Interaction Contract

- The widget shows **one** total cash overage value, formatted as USD currency (`product-overview.md`: the dashboard is composed of summary widgets that summarise deeper pages).
- Per the page catalog, the Overstock analysis widget links to the `/overstock` detail page (`page-and-widget-catalog.md`).
- Visible copy follows Prism casing: labels and headings in sentence case, no trailing colon on labels, numerals for countable items (`prism-naming-and-casing.md`). Exact widget label text is not specified (see Open Questions).
- The widget should show the "as of" time of its data where "current" data is displayed, consistent with the freshness model (`freshness-options.md`); whether this applies to this widget is an Open Question.
- Layout, empty state, loading state, error state and accessibility specifics for this widget are not specified (see Open Questions).

## API Contract

No endpoint, method, request or response schema for the widget total is stated in SOURCE CONTEXT. The only built `ci-service` read endpoints listed in the code baseline are `GET /session`, `GET /session/tenants` and `GET /inventory/summary` (`code-repo-baseline.md`), so any Overstock endpoint is **to be validated** and is recorded under Open Questions. Constraints that apply to any such endpoint:
- Page queries must be scoped to the caller's `user_id` through the scope views (e.g. `acc_v_user_device_scope`); no scope rows means no data (`architecture-overview.md` P9; `code-repo-baseline.md` `PageScopeTest`).
- Derived values are computed at request time unless explicitly materialized (`architecture-overview.md` P11).

## Business Logic & Rules

1. **BR-1:** Total cash overage = the sum of the cash overage of every flagged device in the user's scope.
2. **BR-2:** For each flagged device, its cash overage is calculated by applying that device's own acceptable-discrepancy rule.
3. **BR-3:** Devices that are not flagged contribute nothing to the total.
4. **BR-4:** Coin Dispensers are excluded from Overstock analysis; ATMs and TCRs are the in-scope device types (`page-and-widget-catalog.md`).
5. **BR-5:** The result is presented in USD currency format.

The flagging criteria, the acceptable-discrepancy rule definition and the overage formula are not defined in SOURCE CONTEXT (see Open Questions).

## Data Model & Validation

- Inputs are per-device: flagged state, current cash, and the device's acceptable-discrepancy rule/parameters. Money is stored as `DECIMAL(19,4)` and is exact (`architecture-overview.md` P4).
- Denomination counts are the source of truth and amounts are derived (P4); this story does not add fields.
- Configurable thresholds and rule parameters come from Settings via the Platform Config Service (`architecture-overview.md` decision D); specific field names for acceptable discrepancy are not stated (see Open Questions).
- Validation: a device with a missing or non-computable overage must not be silently treated as zero. Values with no source are stored as NULL with a reason, never imputed (`architecture-overview.md` decision G, P12). Handling of such devices in the total is an Open Question.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The Overstock analysis widget shall display exactly one total cash overage value. |
| FR-2 | The displayed value shall be formatted as USD currency. |
| FR-3 | The total shall equal the sum of the cash overage of all flagged devices within the user's scope. |
| FR-4 | Each device's overage shall be calculated using that device's own acceptable-discrepancy rule. |
| FR-5 | Devices that are not flagged shall not contribute to the total. |
| FR-6 | Coin Dispensers shall not contribute to the total. |
| FR-7 | The total shall update when the flagged set, device cash, or a device's acceptable-discrepancy rule changes (derived values reflect configuration changes without delay, per P11). |

## Non-Functional Requirements

- **Access control:** Total is limited to the caller's assigned branches/sites; fail-closed when no scope exists (`architecture-overview.md` P9).
- **Accuracy:** Exact decimal arithmetic for money; no floating-point rounding drift (P4).
- **Freshness:** "Current" values follow the feed tier's latency; ATM current data reflects the last approved EOD (`basis = 'last_eod'`) (`freshness-options.md`).
- **Data protection:** No end-customer PII is displayed or stored (`architecture-overview.md` P10).
- Performance, accessibility and availability targets for this widget are not stated (see Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance (not requirements):
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for visible text; no trailing colons or terminal periods on labels; numerals for countable values.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing built modules (ci-service `api` unit, scope views, frontend micro-frontend) rather than re-planning them.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: staff and tenant data handling; no secrets or personal data in logs or fixtures.

## Acceptance Scenarios

**AS-1 (happy path): total across flagged devices**
- Given three devices are flagged with overages of 1,200.00, 800.50 and 0.00 USD
- When an analyst opens the dashboard
- Then the Overstock analysis widget shows one total of $2,000.50

**AS-2: unflagged devices excluded**
- Given two flagged devices with overage 500.00 and 250.00 USD and one unflagged device holding excess cash
- When the widget total is calculated
- Then the total is $750.00 and the unflagged device contributes nothing

**AS-3: per-device acceptable-discrepancy rule applied**
- Given two flagged devices whose acceptable-discrepancy rules differ
- When each device's overage is calculated
- Then each uses its own rule, and the total equals the sum of the resulting overages

**AS-4: USD formatting**
- Given a computed total
- When it is displayed
- Then it appears as a single USD currency-formatted value

**AS-5 (alternate): no flagged devices**
- Given no devices are flagged in the user's scope
- When the widget is displayed
- Then the displayed total reflects zero overage (exact presentation to be confirmed, see Open Questions)

**AS-6 (alternate): scope restriction**
- Given a User assigned to specific branches
- When the widget total is calculated
- Then only flagged devices within those branches contribute

**AS-7 (failure): no scope**
- Given a user with no assigned scope
- When the dashboard loads
- Then no device data contributes to the total (fail-closed)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-74 / Feature 10687 | FR-1, FR-2: single USD-formatted total | AC1: widget shows a single total formatted as USD | AS-1, AS-4 |
| AF-74 / Feature 10687 | FR-3: total equals sum of flagged devices' overage | AC2: total equals sum of all flagged devices' overage | AS-1, AS-2 |
| AF-74 / Feature 10687 | FR-4: per-device acceptable-discrepancy rule | AC3: each device's own acceptable-discrepancy rule applied | AS-3 |
| AF-74 / Feature 10687 | FR-5: unflagged devices excluded | AC4: non-flagged devices do not contribute | AS-2 |
| `page-and-widget-catalog.md` | FR-6: Coin Dispensers excluded | Catalog states Coin Dispensers excluded from Overstock | AS-2 (extend with coin dispenser case) |
| `architecture-overview.md` P9 | Scope-limited, fail-closed total | Derived from access-control rule | AS-6, AS-7 |

## Open Questions

1. **Flagging criteria:** What makes a device "flagged" for Overstock (which threshold, defined in which setting)? Not stated in SOURCE CONTEXT.
2. **Cash overage formula:** How is a device's cash overage computed (current cash minus what target/limit)? Not stated.
3. **Acceptable-discrepancy rule:** Where is it defined (per-device setting, rule type, field names), and how does it adjust the overage (e.g. subtract from or exempt overage)?
4. **API:** Which endpoint, request and response shape provide the widget total? No Overstock endpoint is listed as built in `code-repo-baseline.md`; confirm or define.
5. **Coin Dispensers:** Confirm exclusion from the total and whether a TCR's linked coin inventory is included in the TCR's overage.
6. **Zero and missing values:** Presentation when there are no flagged devices; treatment of a flagged device whose overage cannot be computed.
7. **Currency and rounding:** Rounding mode and decimal places for display; behavior if a tenant operates in a currency other than USD.
8. **Widget label and copy:** Exact title, any subtitle or caption, and the "as of" label for the widget.
9. **States and accessibility:** Loading, error and empty states; accessibility requirements for the widget.
10. **Role mapping:** Is "analyst" Admin, User, or both (OQ-012 in the Golden Repo)? Confirm Service Provider sees no widget.
11. **Application types and platform context:** No user-selected application types or job-settings classification were provided; the heuristic hint of "web" is non-normative.
12. **Performance and refresh:** Latency expectation for updating the total after a feed run, and whether it is computed at request time or materialized.

## Source References

- Feature ID 10687; User Story AF-74 ("As an analyst, I want the Overstock analysis widget to show the total cash overage in USD across flagged devices…") and its four acceptance criteria.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- BRD references: none provided.