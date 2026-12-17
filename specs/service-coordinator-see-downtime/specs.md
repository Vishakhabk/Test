# Feature: As a service coordinator, I want to see Downtime, Maintenance and Proactive summary chips in the TCR device health widget so that I can see the health status of TCR devices at a glance
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The Cash Intelligence dashboard's **TCR device health** widget gives service coordinators a quick view of the health of TCR devices. This feature adds three summary chips to that widget: **Downtime**, **Maintenance** and **Proactive**, each showing a count. A service coordinator can see the health status of TCR devices at a glance, without opening the detail page.

This feature covers the presentation of the three chips and their counts in the widget. How devices are classified into each chip and how the counts are calculated is covered by a separate story and is not specified here.

## Scope

**In scope**
- A **Downtime** chip in the TCR device health widget, showing its count (US AF-82, AC 1).
- A **Maintenance** chip in the TCR device health widget, showing its count (US AF-82, AC 2).
- A **Proactive** chip in the TCR device health widget, showing its count (US AF-82, AC 3).
- Simultaneous visibility of all three chips in the widget (US AF-82, AC 4).
- Display of a count of `0` for any chip with no matching devices (US AF-82, AC 5).

**Out of scope**
- The rules that classify a TCR device as Downtime, Maintenance or Proactive, and the calculation of the counts (explicitly covered by a separate story).
- The TCR device health detail page (`/health`, page title "TCR/TCD Maintenance Status") and any of its content.
- Configuration of thresholds in Settings.
- Maintenance alerting, email notifications and service records.
- Any behavior of other dashboard widgets.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification were provided in the source context, and the backlog does not state an application type or delivery order. This is recorded under Open Questions.
- The widget is part of the Cash Intelligence dashboard, delivered as the `kbop-cash-intelligence` React web component micro-frontend served by the `api` unit of ci-service (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Service coordinator | US AF-82 | Primary actor who views the chips. The Golden Repo does not map this label to a defined role (Open Question OQ-012 in `personas-and-roles.md`). |
| Admin, User | `personas-and-roles.md` | Both have access to all analytics pages, so the dashboard widget is available to them. Analytics for the User role are scoped to assigned branches/sites. |
| Service Provider | `personas-and-roles.md` | May only access the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages and sees only devices whose model is in their serviced models; fail-closed when none. Whether the dashboard widget and its chips are visible to this role is not stated (see Open Questions). |

Access scoping rules from the Golden Repo that apply to any count shown:
- A User's analytics are scoped to assigned branches/sites.
- Scope is applied as a fail-closed join on the caller's identity: no scope rows means no data (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`; principle P9 in `architecture-overview.md`).

## Feature Development Intent

This is feature-development work on the existing dashboard. The TCR device health widget exists and provides a quick view of TCR device health. The behavior to be built is the display of three summary chips, each with its count, so that service coordinators can see device health status at a glance.

The delivered outcome is a widget that always presents the Downtime, Maintenance and Proactive chips together, each with a numeric count (including `0`).

## UI Design & Interaction Contract

**Widget and placement**
- The chips appear in the **TCR device health** widget on the dashboard. In the catalog this widget routes to `/health` and its detail page is titled "TCR/TCD Maintenance Status"; device scope is TCR devices only (`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`).

**Chips**
- Exactly three chips: **Downtime**, **Maintenance**, **Proactive**.
- Each chip displays its label and its count.
- All three chips are visible together at the same time (US AF-82, AC 4).
- A chip with no matching devices displays a count of `0`; it is not hidden or blank (US AF-82, AC 5).

**Copy and casing (Prism 2.0 naming and casing, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)**
- Chip labels are ordinary language, so they use sentence case with only the first word capitalised. The three single-word labels (`Downtime`, `Maintenance`, `Proactive`) match the wording given in the story.
- No trailing colons and no terminal period on chip labels.
- Numerals are used for counts, including values under ten (for example `3`, `0`).
- Any example or fixture data uses fictional names only; no real member, account or personal data in design files, fixtures or documentation.

**Freshness**
- Pages show an "as of" indication for current values; any future change notification re-reads through scoped queries and carries no data itself (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`). Whether the widget shows an "as of" label for the chip counts is not specified in the story (see Open Questions).

**Not specified by source (see Open Questions):** chip colors and icons, chip ordering, whether chips are clickable or navigate to `/health`, loading/error/empty states of the widget, tooltip content, and responsive layout behavior.

## API Contract

The user story and Golden Repo extract do not define an endpoint for the chip counts. The machine-readable API contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`) was provided only in truncated form, and the code repository baseline lists only `GET /session`, `GET /session/tenants` and `GET /inventory/summary` as built endpoints (`code-repo-baseline.md`).

- No endpoint, method, request parameters or response schema for the Downtime, Maintenance or Proactive counts is stated in the source. These are **not defined here** and are listed under Open Questions.
- Any endpoint that serves these counts must follow the general constraints stated in the Golden Repo:
  - Authentication is via the KBOP token; the tenant is resolved from the token (FI user) or the `CI-Tenant` header (partner user), as built in the api unit session start (`code-repo-baseline.md`).
  - Page queries must name a scope view bound to the caller's `user_id` (enforced by `PageScopeTest`, `code-repo-baseline.md`).
  - Responses are checked against the API contract in end-to-end tests.

## Business Logic & Rules

**Rules in scope for this feature**
- BL-1: The widget presents three chips (Downtime, Maintenance, Proactive), each showing a count.
- BL-2: When no devices match a chip, its count is `0`.
- BL-3: The widget covers TCR devices only (`page-and-widget-catalog.md`: "TCR devices only").

**Rules explicitly out of scope**
- How a device is classified into Downtime, Maintenance or Proactive, and how each count is calculated, is covered by a separate story. This spec does not define classification, thresholds, time windows, double-counting behavior (whether one device may count in more than one chip) or tie-break rules.

**Related Golden Repo context (non-normative, for traceability only)**
- Downtime is held as downtime episodes in the health data (open episode = `ended_at` NULL), updated by feed runs that read downtime rows (`freshness-options.md`; `device-health.md` is referenced by the architecture overview but was not provided). These are cited as context for the separate classification story and do not add requirements here.
- Coin Dispensers are rolled into their linked TCR on inventory-related pages; whether coin dispensers contribute to the chip counts is not stated for this widget (see Open Questions).

## Data Model & Validation

**Displayed values**
- Three counts: Downtime count, Maintenance count, Proactive count.
- Validation rules for the display:
  - Each count is a non-negative whole number.
  - A missing or zero result is rendered as `0` for each chip (AC 5), not as an empty value or a dash.

**Data source context (non-normative)**
- Device health data resides in the tenant database `health.*` tables with current-state rows per device (`health.device_status_current`) and downtime episodes (`health.downtime_episode`) (`freshness-options.md`). Exact tables, fields and queries that produce these counts are defined by the separate classification/calculation story and are not specified here.

**Data handling**
- CI holds no end-customer personal data; the chips display aggregate counts only and must not expose personal data (`audit-and-security.md`, principle P10).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The TCR device health widget displays a **Downtime** chip showing the count for Downtime. | US AF-82 AC 1 |
| FR-2 | The TCR device health widget displays a **Maintenance** chip showing the count for Maintenance. | US AF-82 AC 2 |
| FR-3 | The TCR device health widget displays a **Proactive** chip showing the count for Proactive. | US AF-82 AC 3 |
| FR-4 | The Downtime, Maintenance and Proactive chips are all visible together in the widget at the same time. | US AF-82 AC 4 |
| FR-5 | A chip with no matching devices displays a count of `0`. | US AF-82 AC 5 |
| FR-6 | The widget's chip labels follow Prism sentence-case naming and casing rules, with numerals used for counts. | `prism-naming-and-casing.md` |
| FR-7 | Counts shown in the chips reflect only devices within the signed-in user's permitted scope, applied fail-closed (no scope means no data, which displays as `0`). | `personas-and-roles.md`; `audit-and-security.md`; `architecture-overview.md` P9. Interaction of fail-closed with "displays 0" is an Open Question. |

## Non-Functional Requirements

- **Accessibility:** No source-specific accessibility criteria were provided for the chips. See Open Questions.
- **Performance:** No performance targets were provided. NFR targets are noted as absent in the Golden Repo (`docs/draft-status-and-gaps.md`).
- **Security and tenant isolation:** Counts must be tenant-isolated (one database per tenant) and scoped to the user's permitted branches/sites and, for Service Providers, serviced models (`architecture-overview.md` decisions H and P9; `personas-and-roles.md`).
- **Privacy:** The chips display aggregate counts only; no end-customer personal data (`audit-and-security.md`).
- **Freshness:** Count currency follows the freshness tier configured for the TCR feed; no freshness target is defined in the source (`freshness-options.md`; Open Question Q5 referenced there).
- **Data quality:** Values with no source are never silently imputed; a value with no origin is stored as NULL with a reason (architecture decision G). How such a case affects a chip count is not defined here.

## Applicable Engineering Guidance

Non-normative engineering guidance; these items do not add Functional or Non-Functional Requirements.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism 2.0 naming and casing (sentence case for labels, numerals for countable values, fictional example data only).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: Extend existing built modules rather than re-planning them; the frontend is a React 19 web component on the vendored Prism copy; page queries must pass `PageScopeTest`; Home view and dashboard are partially built.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: "Current" values on pages are kept up to date by feed runs and shown with an "as of" label; change notifications carry no data.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: Developers verify deliveries on the harness (`dev/ci.sh`, seed sets, mock issuer, dev sign-in) using synthetic data only; no secrets in the repository.

## Acceptance Scenarios

**Scenario 1: Downtime chip is shown with its count**
- Given a service coordinator is signed in and has access to the dashboard
- When the dashboard loads the TCR device health widget
- Then a Downtime chip is displayed showing its count.

**Scenario 2: Maintenance chip is shown with its count**
- Given a service coordinator is signed in and has access to the dashboard
- When the dashboard loads the TCR device health widget
- Then a Maintenance chip is displayed showing its count.

**Scenario 3: Proactive chip is shown with its count**
- Given a service coordinator is signed in and has access to the dashboard
- When the dashboard loads the TCR device health widget
- Then a Proactive chip is displayed showing its count.

**Scenario 4: All three chips visible together**
- Given the TCR device health widget is displayed
- When the user views the widget
- Then the Downtime, Maintenance and Proactive chips are all visible at the same time, without requiring interaction to reveal any of them.

**Scenario 5: Chip with no matching devices shows zero**
- Given no TCR devices match the Maintenance classification for the user's scope
- When the TCR device health widget is displayed
- Then the Maintenance chip is displayed with a count of `0`
- And the other chips continue to display their own counts.

**Scenario 6: All chips show zero**
- Given no TCR devices match any of the three classifications for the user's scope
- When the TCR device health widget is displayed
- Then the Downtime, Maintenance and Proactive chips are each displayed with a count of `0`.

**Scenario 7: Counts respect the user's scope**
- Given a User whose analytics scope is limited to specific branches/sites
- When the TCR device health widget is displayed
- Then the chip counts include only devices within those branches/sites.

**Failure path: Counts cannot be retrieved**
- Given the chip counts cannot be loaded (for example, the data request fails)
- When the widget is displayed
- Then the behavior is not defined by the source (see Open Questions); the widget must not present an incorrect count in place of the unavailable value.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-82 / AC 1 | FR-1: Downtime chip with count | The TCR device health widget displays a Downtime chip showing its count. | Acceptance Scenario 1 |
| US AF-82 / AC 2 | FR-2: Maintenance chip with count | The TCR device health widget displays a Maintenance chip showing its count. | Acceptance Scenario 2 |
| US AF-82 / AC 3 | FR-3: Proactive chip with count | The TCR device health widget displays a Proactive chip showing its count. | Acceptance Scenario 3 |
| US AF-82 / AC 4 | FR-4: All three chips visible together | All three chips are visible together in the widget at the same time. | Acceptance Scenario 4 |
| US AF-82 / AC 5 | FR-5: Zero count display | A chip with no matching devices displays a count of 0. | Acceptance Scenarios 5, 6 |
| `prism-naming-and-casing.md` | FR-6: Sentence-case labels, numerals for counts | n/a (guideline-derived) | UI review of chip labels and counts |
| `personas-and-roles.md`, `audit-and-security.md`, `architecture-overview.md` P9 | FR-7: Scope-limited, fail-closed counts | n/a (guideline-derived) | Acceptance Scenario 7; scope-view test per `PageScopeTest` |

## Open Questions

1. **Application type and delivery order:** No user-selected application types or admitted job-settings classification were provided; confirm the application type(s) and delivery order for this feature.
2. **API contract for the counts:** Which endpoint, request parameters and response schema supply the Downtime, Maintenance and Proactive counts? The OpenAPI contract was truncated and the built endpoints do not include one for these counts.
3. **Classification and calculation:** The separate story that defines classification and counting needs to be identified and referenced (story ID not provided). Can a device be counted in more than one chip?
4. **Coin Dispensers:** Do coin dispensers (rolled into linked TCRs elsewhere) contribute to these counts, or are only TCR devices counted?
5. **Service Provider visibility:** Is the dashboard widget and its chips visible to Service Providers, given they are restricted to the TCR/TCD Maintenance Status and Usage and Health pages and redirected elsewhere?
6. **Role mapping:** Is "service coordinator" a distinct role or a descriptive label for Admin/User (OQ-012 in `personas-and-roles.md`)?
7. **Chip interaction:** Are the chips clickable? Do they navigate to `/health` (TCR/TCD Maintenance Status), and with a pre-applied filter?
8. **Visual design:** Chip colors, icons, ordering, spacing and responsive behavior are not specified; Prism chip/badge component usage and variant must be confirmed.
9. **Widget states:** Loading, error, no-data and fail-closed (no scope rows) states of the widget are not defined; confirm whether the chips still show `0` when the user has no scope.
10. **Freshness:** Is an "as of" label required for the chip counts, and what freshness target applies (PRD freshness is undefined; Q5 in the architecture)?
11. **Accessibility:** Accessibility requirements for the chips (accessible names for count and label, color-independent status cues, contrast) are not stated.
12. **Count formatting:** Behavior for very large counts (abbreviation, truncation) is not stated.
13. **Navigation/route naming:** The widget is named "TCR device health" while its page title is "TCR/TCD Maintenance Status" (OQ-003/OQ-004 in the Golden Repo); confirm preferred terminology for UI copy.

## Source References

**Backlog**
- Feature ID/Reference: 10695 — "As a service coordinator, I want to see Downtime, Maintenance and Proactive summary chips in the TCR device health widget so that I can see the health status of TCR devices at a glance"
- User story: US AF-82 (acceptance criteria 1–5)
- Golden Repo link noted in the story: `page-and-widget-catalog.md`

**Golden Repo files used**
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (widget name, route `/health`, TCR-only device scope, page title)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles, scoping, Service Provider restrictions, open role-label question)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (label casing, numerals, fictional data)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (staff-data handling, no end-customer PII, tenant isolation, scope)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (monolith/tenant model, principles P5, P9, P10, P11, decision G, section map)
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (current-state refresh, "as of", downtime episodes, change notifications)
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (built modules, frontend skeleton, endpoint baseline, extend-not-replan guidance)
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (developer harness, synthetic data, verification expectations)
- `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` (dashboard and widget context)
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (NFR targets absent)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (referenced; provided truncated, so no endpoint is derived from it)