# Feature: As a cash operations user, I want a 'Need loading' section in the Cash order management widget so that I can see which ATMs will run empty before their next scheduled order
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The Cash Intelligence Dashboard's **Cash order management** widget summarises cash order urgency and links to the Cash Order Management page (`/forecasting`). This feature adds a **"Need loading"** section to that widget. The section lists at most 3 ATMs that are projected to run empty before their next scheduled order, most urgent first. Each entry shows the device name, the branch, and the relevant metric for that entry.

The problem it solves: cash operations users need to see at a glance which ATMs need cash before the next scheduled order arrives. The expected outcome is that a user can identify the most urgent ATMs from the dashboard without opening the detail page.

## Scope

**In scope**
- A "Need loading" section inside the Cash order management widget on the Cash Intelligence Dashboard.
- Eligibility rule: only ATMs projected to run empty before their next scheduled order are listed.
- A cap of 3 entries, ordered most urgent first.
- Per-entry content: device name, branch, and the relevant metric.

**Out of scope**
- Changes to the Cash Order Management detail page (`/forecasting`), its exports, or its recommendation logic.
- Other widgets and any other section of the Cash order management widget.
- TCR devices and Coin Dispensers (the feature is stated for ATMs only; see Open Questions).
- Product delivery timelines and TDD test artifacts (generation constraints, not product requirements).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification were supplied; the backlog describes a dashboard widget but does not state an application type. See Open Questions.
- The Golden Repo shows CI is an ABS built on the Crossroads Foundation platform, delivered as a micro-frontend web component served by the `api` unit of ci-service (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). This is stated as context; this feature adds no new deployment unit.

## Actors and Permissions

| Actor | Source label | Access relevant to this feature |
|---|---|---|
| Cash operations user | "cash operations user" (Dashboard layout) | Views the widget on the Dashboard |
| Admin | Role | All analytics pages, not restricted by branch/site |
| User | Role | All analytics pages, scoped to assigned branches/sites |
| Service Provider | Role | Sees only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages are hidden |

Source: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`.

Constraints taken from the Golden Repo:
- Scope is applied by the service as a join on the caller's `user_id`; **no scope rows means no data** (fail-closed) (`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`, principle P9).
- Whether "cash operations user" maps to the Admin or User role is not stated (OQ-012 in the Golden Repo); see Open Questions.

## Feature Development Intent

This is new feature development. The Cash order management widget exists in the Dashboard catalog (`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`: route `/forecasting`, ATMs and TCRs). The work adds a "Need loading" section so the widget answers "which ATMs will run empty before their next scheduled order" directly. The delivered outcome is a section that lists at most the 3 most urgent qualifying ATMs and nothing else.

## UI Design & Interaction Contract

**Section placement and content**
- The Cash order management widget shows a section titled **"Need loading"**.
- The section contains a list of at most 3 entries, ordered most urgent first.
- Each entry shows: **device name**, **branch**, and **the relevant metric for that ATM**.

**Naming and copy (Prism casing, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)**
- Ordinary-language UI text uses sentence case (first word and proper nouns capitalised). The section title is specified as "Need loading", which is consistent with sentence case.
- No trailing colons on labels; no terminal period on labels or single-phrase helper text.
- Numerals for countable values (for example "3 ATMs").
- Any example or fixture data must be fictional; no real institution or customer data.

**States**
- Empty state (no ATM qualifies): the source does not specify the display. See Open Questions.
- Loading and error states: not specified in the source. See Open Questions.

**Interaction**
- The source does not state whether entries or the section are clickable or link to the detail page. See Open Questions.

**Accessibility**
- No feature-specific accessibility requirement is stated in the source. Prism component conventions apply where a Prism component is used; no further requirement is invented here.

## API Contract

The source does not define a new API operation for this feature. The Golden Repo establishes constraints that any supporting data access must respect:

- Page data is read through scoped queries over scope views (`acc.v_user_device_scope`), keyed on the caller's `user_id` (`architecture-overview.md` P9; `code-repo-baseline.md`, scope views and `PageScopeTest`).
- The ci-service API contract is machine-readable in `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`. The baseline lists only `GET /session`, `GET /session/tenants` and `GET /inventory/summary` as built endpoints (`code-repo-baseline.md`). No endpoint for the "Need loading" data is stated.
- "Days until empty" is available as `cash.device_projection`, refreshed for touched devices after each feed run (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`).

Endpoint name, method, request parameters, response schema, and error behaviour for the "Need loading" data are **not stated**. See Open Questions.

## Business Logic & Rules

1. **Eligibility.** An ATM is eligible only if it is projected to run empty before its next scheduled order. An ATM not so projected is not listed.
2. **Ordering.** Eligible ATMs are ordered most urgent first.
3. **Cap.** When more than 3 ATMs qualify, only the 3 most urgent are shown. When fewer than 3 qualify, only those that qualify are shown (no padding).
4. **Device scope.** The feature is stated for ATMs. Golden Repo catalog lists Cash order management as covering ATMs and TCRs; whether TCRs are excluded from this section is a product decision not stated. See Open Questions.
5. **Scope and access.** Only devices within the user's scope are considered; a user with no scope sees no entries (fail-closed).
6. **Data currency.** ATM current inventory is the last approved EOD (`basis = 'last_eod'`) because Cash Optimizer provides no intraday ATM data. The projection shown in this section therefore reflects the last approved EOD and, if an "as of" label is displayed elsewhere, should be consistent with it (`freshness-options.md`).

Not stated and therefore not specified: the definition of "most urgent", the projection method, the identity of "the relevant metric", and how "next scheduled order" is determined. See Open Questions.

## Data Model & Validation

Source-supported data concepts only:

| Concept | Source | Notes |
|---|---|---|
| Device (ATM) | Golden Repo domain | Device name displayed |
| Branch | Golden Repo domain (Region → Branch/Site → Device) | Branch displayed per entry |
| Projection of when an ATM runs empty | `cash.device_projection` (days until empty) | Refreshed after each feed run |
| Next scheduled order | Stated in user story | Source of truth and storage not stated; see Open Questions |
| Relevant metric | Stated in user story | Field not identified; see Open Questions |

Validation rules:
- The list length must be between 0 and 3 inclusive.
- Every listed ATM must satisfy the eligibility rule.
- Entries must be within the user's scope.
- Monetary values, if the metric is monetary, follow the Golden Repo's exact-money convention (`DECIMAL(19,4)`, counts are truth, amounts derived; `architecture-overview.md` P4). Whether the metric is monetary is unstated.

No new fields or tables are invented by this spec.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The Cash order management widget shall display a section titled "Need loading". | AF-70 AC1 |
| FR-2 | The "Need loading" section shall list at most 3 ATMs. | AF-70 AC2 |
| FR-3 | The listed ATMs shall be ordered most urgent first. | AF-70 AC2 |
| FR-4 | The section shall include only ATMs projected to run empty before their next scheduled order. | AF-70 AC3 |
| FR-5 | An ATM not projected to run empty before its next scheduled order shall not be listed. | AF-70 AC4 |
| FR-6 | Each entry shall show the device name, the branch, and the relevant metric for that ATM. | AF-70 AC5 |
| FR-7 | When more than 3 ATMs qualify, the section shall show only the 3 most urgent. | AF-70 AC6 |
| FR-8 | The section shall include only ATMs within the signed-in user's branch/site scope, and shall show no data when the user has no scope. | Golden Repo P9, `personas-and-roles.md` |
| FR-9 | The section shall not include data for another tenant. | Golden Repo P5, H |

## Non-Functional Requirements

Source-supported only:

- **Security and tenancy:** Tenant isolation is by database per tenant; scope is enforced by the service on every page query and fails closed (`architecture-overview.md` P5, P9, decision H). Page queries must name a scope view bound to `:user_id` (checked by `PageScopeTest`, `code-repo-baseline.md`).
- **Data privacy:** No end-customer personal data is displayed or logged; fictional data only in fixtures and examples (`prism-naming-and-casing.md`; `architecture-overview.md` P10).
- **Freshness:** The section's currency follows the feed tier of the tenant; ATM inventory reflects the last approved EOD (`freshness-options.md`). A numeric freshness target is not stated in the PRD.
- **Change notification:** After each feed run, ci-service may push a change notification to sessions whose scope contains a touched device; the page re-reads through scoped queries (`freshness-options.md`). Whether this section subscribes to it is not stated.
- **Accessibility, performance, and observability targets:** not stated for this feature. See Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance selected with this job; none of it is promoted into a requirement above beyond what the user story and cited Golden Repo rules state.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for ordinary-language UI text, no trailing colons or terminal periods on labels, numerals for countable values, fictional example data.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: tenancy, fail-closed scope (P5, P9), derived values computed at request time except materialised projections (P11).
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: "current" ATM state is the last approved EOD; `cash.device_projection` is the days-until-empty source.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing modules (scope views, page-query pattern, harness) rather than re-planning them.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: no end-customer personal data; staff data minimal. No audit or export behaviour is stated for this read-only section.

## Acceptance Scenarios

**Scenario 1: Section is shown**
- Given a signed-in cash operations user with access to the Dashboard
- When the Dashboard loads the Cash order management widget
- Then the widget shows a "Need loading" section.

**Scenario 2: Fewer than 3 ATMs qualify**
- Given 2 ATMs in the user's scope are projected to run empty before their next scheduled order
- When the widget is displayed
- Then the "Need loading" section lists exactly those 2 ATMs, most urgent first, and no others.

**Scenario 3: More than 3 ATMs qualify**
- Given 5 ATMs in the user's scope are projected to run empty before their next scheduled order
- When the widget is displayed
- Then the section lists exactly the 3 most urgent ATMs, ordered most urgent first, and the other 2 are not shown.

**Scenario 4: ATM not projected to run empty is excluded**
- Given an ATM that is not projected to run empty before its next scheduled order
- When the widget is displayed
- Then that ATM does not appear in the "Need loading" section, regardless of its current inventory level.

**Scenario 5: Entry content**
- Given an ATM that qualifies
- When its entry is displayed
- Then the entry shows the device name, the branch, and the relevant metric for that ATM.

**Scenario 6: Ordering**
- Given 3 qualifying ATMs with different urgency
- When the section is displayed
- Then the most urgent ATM is first and the least urgent of the three is last.

**Scenario 7: No qualifying ATMs**
- Given no ATM in the user's scope is projected to run empty before its next scheduled order
- When the widget is displayed
- Then the section lists no ATMs (the exact empty-state presentation is an Open Question).

**Scenario 8: Scope enforcement**
- Given a User-role user assigned to a subset of branches, and an ATM outside that subset that would otherwise qualify
- When the widget is displayed
- Then that ATM is not listed.

**Scenario 9: Fail-closed access**
- Given a user with no assigned branches/sites and without enterprise access
- When the widget is displayed
- Then the "Need loading" section lists no ATMs.

**Scenario 10: Tenant isolation**
- Given a user of tenant A
- When the section is built
- Then no ATM belonging to tenant B is listed.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-70 / 10683 | FR-1 Section shown | AC1: The widget shows a 'Need loading' section | Scenario 1 |
| AF-70 | FR-2, FR-3 Max 3, most urgent first | AC2: lists at most 3 ATMs, most urgent first | Scenarios 2, 3, 6 |
| AF-70 | FR-4 Only projected-empty ATMs | AC3: only ATMs projected to run empty before next scheduled order | Scenarios 2, 3, 4 |
| AF-70 | FR-5 Exclude non-projected ATMs | AC4: an ATM not projected to run empty is not listed | Scenario 4 |
| AF-70 | FR-6 Entry content | AC5: each entry shows device name, branch, relevant metric | Scenario 5 |
| AF-70 | FR-7 Cap at 3 | AC6: when more than 3 qualify, only the 3 most urgent are shown | Scenario 3 |
| Golden Repo (personas, P9) | FR-8 Scope and fail-closed | Derived from Golden Repo scope rule; no story AC | Scenarios 8, 9 |
| Golden Repo (P5, decision H) | FR-9 Tenant isolation | Derived from Golden Repo tenancy rule; no story AC | Scenario 10 |

## Open Questions

1. **Definition of "most urgent".** What ordering criterion is used (for example days until empty, projected empty time, or shortfall amount), and how are ties broken?
2. **"Relevant metric".** Which metric does each entry show, and is it the same for every entry? Its unit, format, and precision are not stated.
3. **"Next scheduled order".** How is the next scheduled order determined per ATM (the Golden Repo mentions replenish schedules and a schedule calendar but this story does not tie to them), and what happens for an ATM with no scheduled order?
4. **Projection basis.** Is "projected to run empty" taken from `cash.device_projection` (days until empty), from the Cash Optimizer forecast, or from the Cash Order Management page's recommendation logic? What is the horizon comparison against the next scheduled order?
5. **Device scope.** Are TCRs and Coin Dispensers excluded from this section? The user story says ATMs; the catalog states the widget covers ATMs and TCRs.
6. **Role mapping.** Is "cash operations user" the Admin role, the User role, or both (Golden Repo OQ-012)? Is the section hidden or shown to Service Provider users, given Service Providers cannot access the Dashboard pages other than their own two?
7. **Empty, loading, and error states.** What is displayed when no ATM qualifies, while data loads, and when data cannot be retrieved? What is the exact copy?
8. **Interaction.** Are entries or the section clickable, and do they navigate to the Cash Order Management page (`/forecasting`) or a device view?
9. **API contract.** Which endpoint, parameters, response shape, and error codes supply this data? No endpoint is defined in the baseline.
10. **Configurable thresholds.** Does the section depend on any Settings threshold from `default-threshold-settings.md` (the widget is described as threshold-driven), and if so which one?
11. **Freshness and "as of" display.** Should the section show an "as of" label tied to the last approved EOD, and what is the refresh expectation (page load only, or change-notification driven)?
12. **Application type.** What is the user-selected application type (web, mobile, other) for this feature? Only a heuristic hint of "web" was supplied.
13. **Accessibility, performance, and telemetry.** No accessibility criteria, response-time target, or analytics events are stated for this section.
14. **Currency and number formatting.** If the metric is monetary or a count, what locale and format rules apply, including any relationship to the "Meridian Bank" naming noted elsewhere in the Golden Repo (OQ-001)?

## Source References

**Backlog**
- Feature ID / reference: 10683, "Need loading section in the Cash order management widget"
- User story: US AF-70 (State: New), including its Acceptance Criteria AC1–AC6
- User clarification: generate one spec per work-item group; internal generation constraints (monolith, TDD off, no timelines) applied as scope shaping only

**Golden Repo files used**
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Cash order management widget, route `/forecasting`, device scope)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles, scoping, actor labels, OQ-012)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (P4, P5, P9, P10, P11, decision H, ATM/TCR estates)
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (last approved EOD basis, `cash.device_projection`, change notifications)
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing endpoints, scope views, page-query test, extend-do-not-replan rule)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (UI casing and copy rules, fictional data)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (no end-customer personal data; staff data minimisation)
- `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` (Dashboard and threshold-driven widgets)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (referenced as the API contract location; content was truncated in the supplied context, so no endpoint is asserted)
- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md` and `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (context only; no requirement drawn)