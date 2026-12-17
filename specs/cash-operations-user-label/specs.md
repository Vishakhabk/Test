# Feature: As a cash operations user, I want an 'as of' label with the EOD time on ATM pages so that I know which end-of-day position the ATM data reflects
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence (CI) shows ATM data that reflects the **last approved end-of-day (EOD) position**, because Cash Optimizer (CO) provides no intraday ATM data. Today, nothing on the ATM pages tells a cash operations user which EOD position the figures represent.

This feature adds an **"as of" label carrying the EOD time** to every ATM page. The label states the EOD position the displayed ATM data reflects, and it must use only the signed-in user's own institution's data, with no other institution's data held, cached or displayed in connection with the label in any store, prompt or view.

Expected outcome: a cash operations user can see, on each ATM page, exactly which end-of-day position the ATM data reflects.

## Scope

**In scope**
- An "as of" label, reading "as of" followed by the EOD time, displayed on ATM pages (US AF-123).
- The EOD time in the label matches the last approved EOD for the ATM data displayed on that page.
- Tenant isolation of the label's data: own-institution data only, nothing from another institution held, cached or displayed in connection with the label.

**Out of scope**
- Intraday ATM data, intraday "current" ATM positions, or any freshness tier change (CO has no intraday data; `basis = 'last_eod'`).
- Freshness labels for TCR data (TCR freshness follows the feed tier, a separate decision in the Golden Repo, Q5).
- Changes to ingestion, feed schedules, EOD capture logic or reconciliation.
- Aggregate benchmarks or cross-institution comparison (a separate anonymized store, Legal review first).
- Definition of which routes/pages count as "ATM pages" beyond what the source states (see Open Questions).
- Product delivery timelines or sprint calendars; TDD test artifacts (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the source context. A heuristic hint suggests a web application, but this is non-normative; the application type is recorded as an Open Question.
- Golden Repo context (non-normative for platform choice): CI is delivered as a React web component (`kbop-cash-intelligence`) served by the `api` unit of ci-service on the Prism design system, with a MySQL 8 database per tenant (`products/cash-intelligence/architecture/*`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`).

## Actors and Permissions

| Actor | Source basis | Access relevant to this feature |
|---|---|---|
| Cash operations user | US AF-123 | Sees the "as of" label on ATM pages for their own institution's data |
| Admin / User roles | Golden Repo personas (`personas-and-roles.md`) | Both roles can access analytics pages; whether the "cash operations user" label maps to Admin, User or both is unresolved (OQ-012 in source) |
| Service Provider | Golden Repo personas | Sees only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; ATM pages are hidden, so the label is not applicable to this role |

Access constraints:
- The label is shown only with data from the signed-in user's own institution (tenant).
- Analytics scope for the User role is limited to assigned branches/sites; the label reflects the EOD of the data displayed within that scope.

## Feature Development Intent

This is feature-development work that **adds a new UI element** (the "as of" label) to existing ATM pages. It requires:
- Surfacing the last approved EOD time for the ATM data on each ATM page.
- Presenting it as a label of the form "as of" followed by the EOD time.
- Guaranteeing the label is derived only from the signed-in user's own institution's data.

The delivered outcome is that users can tell which end-of-day position ATM data reflects, consistent with the Golden Repo proposal for ATMs: "the last approved EOD, shown with an 'as of' label carrying the EOD time" (`integrations/freshness-options.md`, R1 proposal Q5).

## UI Design & Interaction Contract

**Label content**
- The label reads **"as of"** followed by the EOD time (US AF-123, key functionality).
- Per Prism casing guidance, ordinary-language labels use sentence case; "as of" is therefore lowercase with no terminal period and no trailing colon (`global/03-engineering-architecture/prism-naming-and-casing.md`).
- The exact EOD time format (date, time, time zone, locale) is not defined by the source (see Open Questions).

**Placement and states**
- The label appears on ATM pages (US AF-123). Exact placement within each page layout is not specified (see Open Questions).
- The label is displayed with the ATM data of the page and is not shown alongside any data from another institution.
- Behavior when no approved EOD exists for the displayed ATM data is not specified (see Open Questions).

**Accessibility, navigation, validation messages**
- No source-supported accessibility, navigation or validation-message requirements specific to this label beyond Prism naming/casing rules; additional expectations are Open Questions.

**Page set (context from Golden Repo, non-normative)**
- Pages whose source scope is ATM devices include ATM Cash Replenish History (`/replenish-history`, ATM devices only) and ATM Usage (`/usage`); other pages (Current Device Inventory, Historic EOD Inventory, Cash Order Management, Overstock Analysis) include ATMs alongside TCRs (`domain/page-and-widget-catalog.md`). Which of these pages count as "ATM pages" for this feature is an Open Question.

## API Contract

The source specifies no API operations, endpoints, request/response schemas or error codes for this feature.

Source-supported constraints on any supporting data access:
- ATM "current" data is the last approved EOD; there is no intraday ATM data (`integrations/freshness-options.md`).
- Page data is read through scoped queries bound to the caller's `user_id` (scope views, fail-closed) and tenant (`architecture/identity-and-access.md` referenced via the code baseline; `code-repo-baseline.md`).
- Whether the EOD time is returned by an existing endpoint, a new endpoint or a field on existing responses is **not defined**; see Open Questions. No endpoint, method or schema is invented here.

## Business Logic & Rules

1. **EOD basis:** The label's EOD time **must equal the last approved EOD** for the ATM data displayed on that page (US AF-123 AC2).
2. **Approved-only:** The ATM current position is the last approved end-of-day position (`basis = 'last_eod'`); CO has no intraday data. The label must therefore not imply intraday freshness (`integrations/freshness-options.md`).
3. **Per-page consistency:** When the displayed data on a page changes (for example, a different date selection or scope), the label must continue to carry the EOD time of the data actually shown. How date-range views map to a single EOD time is not defined (see Open Questions).
4. **Tenant isolation:** The label is shown only with data from the signed-in user's own institution. No other institution's data, including aggregate benchmarks that are not anonymized by design and approved by Legal, may be held, cached or displayed in connection with the label in any store, prompt or view (US AF-123 AC3, AC4; technical considerations).
5. **Fail-closed scoping:** Where the user's scope yields no ATM data, no other institution's data may be substituted (Golden Repo principle P9, fail-closed).

## Data Model & Validation

Source-supported data points:
- **EOD time** of the last approved EOD for the displayed ATM data (US AF-123).
- Golden Repo context: current-state rows carry `as_of` (source event time), and "the UI shows `as_of`" (`integrations/freshness-options.md`); the EOD business date is assigned once per source with that source's own rule, and CO's date is UTC minus the fixed `TermOffset` (Golden Repo principle P3). The specific column/table from which the label's EOD time is read is **not stated for this feature** and is an Open Question.

Validation constraints:
- EOD time displayed must match the last approved EOD for the data on the page.
- Every value must have a registered origin; a value with no source is stored/shown as unavailable with a reason, never imputed silently (Golden Repo decision G). Handling when the EOD time is unavailable is an Open Question.
- No fields are invented; no new persisted fields are defined by this spec.

Tenant data rules (from the Golden Repo, applicable to isolation requirements):
- One database and one object-storage bucket per tenant; `tenant_id` on every row (decision H, P5).
- No end-customer PII; no cross-client data in a tenant's database (`architecture/audit-and-security.md`, `architecture/extension-points.md`).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | Every ATM page shall display an "as of" label. | US AF-123 AC1 |
| FR-2 | The label shall read "as of" followed by the EOD time. | US AF-123 key functionality, AC1 |
| FR-3 | The EOD time in the label shall equal the last approved EOD for the ATM data displayed on that page. | US AF-123 AC2 |
| FR-4 | The label shall be shown only with data from the signed-in user's own institution. | US AF-123 AC3 |
| FR-5 | The label shall not hold, cache or display any other institution's data (including aggregate benchmarks not anonymized by design and approved by Legal) in any store, prompt or view. | US AF-123 AC4, technical considerations |
| FR-6 | The label shall not present ATM data as intraday; the ATM position it describes is the last approved EOD. | `integrations/freshness-options.md` |
| FR-7 | The label text shall follow Prism casing: sentence case, no trailing colon, no terminal period. | `prism-naming-and-casing.md` |

## Non-Functional Requirements

- **Security / tenant isolation:** No cross-institution data in any store, prompt or view related to the label (US AF-123 AC4). Tenant resolution comes from the verified token; scope is applied fail-closed (Golden Repo P5, P9).
- **Privacy:** CI holds no end-customer personal data; the label introduces no new personal data (P10, `audit-and-security.md`).
- **Compliance:** Aggregate benchmarks may only appear if anonymized by design and approved by Legal; this feature uses none. Cross-client comparison is out of scope and requires Legal review first (`extension-points.md`).
- **Accuracy:** The label must not diverge from the data shown (FR-3).
- **Performance, accessibility (beyond Prism conventions), observability:** no source-supported targets for this feature; see Open Questions (the Golden Repo notes NFR targets are still absent).

## Applicable Engineering Guidance

Non-normative engineering guidance (not requirements):

- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: ATM current = last approved EOD (`basis = 'last_eod'`), CO has no intraday data, the UI shows `as_of`, and the R1 proposal shows ATMs with an "as of" label carrying the EOD time.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for ordinary-language labels; no trailing colons; no terminal period on single-phrase labels.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: tenant data stays in the tenant's own database/bucket; no end-customer PII; Legal review for compliance-touching content.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing modules (for example the frontend and api unit) rather than re-planning built items; stories touching a listed item name the existing module or path.

## Acceptance Scenarios

**Scenario 1: Label shown on an ATM page (happy path)**
- Given a signed-in cash operations user of Institution A with ATM data whose last approved EOD time is T
- When the user opens an ATM page
- Then the page displays a label reading "as of" followed by T.

**Scenario 2: Label time matches the last approved EOD**
- Given the last approved EOD for the displayed ATM data is T1
- When the page renders
- Then the label's EOD time equals T1.

**Scenario 3: Label updates with a new approved EOD**
- Given the page previously showed "as of" T1 and a later EOD T2 has been approved and ingested
- When the user reloads the page (or the page refreshes after the data change)
- Then the label shows T2 and the displayed ATM data reflects the T2 position.

**Scenario 4: Label on every ATM page**
- Given the set of pages identified as ATM pages
- When the user visits each one
- Then each displays the "as of" label with the EOD time of the data shown on that page.

**Scenario 5: Own-institution data only**
- Given users of Institution A and Institution B
- When the user of Institution A views an ATM page
- Then the label and the associated data come only from Institution A, and nothing from Institution B appears.

**Scenario 6: No cross-institution data held or cached**
- Given the label is rendered for Institution A
- When stores, caches, prompts and views connected with the label are inspected
- Then no other institution's data, including non-anonymized aggregate benchmarks, is present.

**Scenario 7: Fail-closed when the user has no ATM scope**
- Given a user whose assigned scope contains no ATM devices
- When the user opens an ATM page
- Then no other institution's or out-of-scope data is shown in connection with the label.

**Scenario 8: No approved EOD available (failure path; behavior to confirm)**
- Given no approved EOD exists for the displayed ATM data
- When the page renders
- Then the label's behavior follows the product decision recorded under Open Questions, and no EOD time is invented.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-123 (Feature 10736) | FR-1: ATM pages display an "as of" label | AC1: Each ATM page displays an 'as of' label that carries the EOD time of the data shown | Scenarios 1, 4 |
| AF-123 | FR-2: Label reads "as of" followed by the EOD time | AC1 | Scenarios 1, 2 |
| AF-123 | FR-3: EOD time equals last approved EOD for the displayed ATM data | AC2: The EOD time in the label matches the last approved EOD for the ATM data displayed on that page | Scenarios 2, 3 |
| AF-123 | FR-4: Label shown only with own-institution data | AC3: The label is shown only with data from the signed-in user's own institution | Scenarios 5, 7 |
| AF-123 | FR-5: No other institution's data held, cached or displayed | AC4: No other institution's data, including non-anonymized aggregate benchmarks, is held, cached or displayed in any store, prompt or view | Scenarios 5, 6 |
| `freshness-options.md` | FR-6: Label does not imply intraday data | AC1, AC2 (by consistency with last approved EOD) | Scenarios 2, 3 |
| `prism-naming-and-casing.md` | FR-7: Prism casing for the label | AC1 (label text) | Scenario 1 (text check) |

## Open Questions

1. **Which pages are "ATM pages"?** The source says "ATM pages" without a list. Golden Repo catalog marks ATM Cash Replenish History and ATM Usage as ATM-only, while other pages mix ATMs with TCRs. Which pages must carry the label, and does it apply to mixed ATM/TCR pages (and, if so, only to ATM rows/figures)?
2. **EOD time format and display:** What exact format (date + time, time zone, locale, 12/24-hour) does the label use, and which time zone applies (tenant, branch or user)?
3. **Label placement:** Where on each page does the label appear (page header, section header, near the data), and is it responsive/visible on all breakpoints?
4. **Date-range and historical views:** On pages with a selectable period or historical EOD data (for example, Historic EOD Inventory-style views), which EOD time does the label carry: the latest approved EOD, or the EOD of the selected date?
5. **No approved EOD:** What should the label show when no approved EOD exists yet for the displayed data (hidden, "not available", or other)?
6. **Multiple ATM data sources/devices with different EOD times:** If devices on a page have different last-approved-EOD times (for example, one device's EOD is late or unapproved), which time does the label show, or should it show a range or the oldest?
7. **Definition of "approved EOD" and its source field:** Which table/column supplies the last approved EOD time (for example, an `as_of` field on current ATM inventory), and how is approval recorded and determined?
8. **API/data delivery:** Does the label's EOD time come from an existing endpoint/field or require a new one? No contract is defined for this feature.
9. **Application type and platform settings:** User-selected application types / job settings are not provided; only a non-normative web hint exists.
10. **Role mapping:** Is "cash operations user" Admin, User or both (source OQ-012), and should the Service Provider role be confirmed as excluded since ATM pages are hidden from it?
11. **Accessibility and localization:** Are there specific accessibility (screen-reader text, contrast) or localization requirements for the label beyond Prism conventions?
12. **Stale-label risk:** Is any staleness or "data delayed" indication required when the last approved EOD is older than expected?
13. **Observability/testing expectations:** Are there monitoring or alerting requirements (for example, a label-versus-data mismatch check)? Test coverage is defined only at scenario level here (TDD artifacts are excluded).
14. **Legal review:** Does the isolation rule (no cross-institution data in any store, prompt or view) require explicit Legal sign-off for this feature, given the Golden Repo flags compliance-touching topics for Legal review?

## Source References

**Feature and user story**
- Feature ID/Reference: 10736 (title: "As a cash operations user, I want an 'as of' label with the EOD time on ATM pages so that I know which end-of-day position the ATM data reflects")
- User story: AF-123 (state: New), including acceptance criteria AC1–AC4, context/background, desired state, key functionality and technical considerations
- Feature description constraints: monolith architecture; TDD artifacts excluded; open questions carried forward unanswered; per-work-item-group specs

**Golden Repo files used**
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (ATM current = last approved EOD, `as_of` shown in the UI, R1 proposal for the "as of" label)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (label casing conventions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (tenant data isolation, no end-customer PII, Legal review note)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md` (cross-client peer comparison excluded; Legal review first)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (principles P3, P5, P9, P10, P12; decisions G, H)
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (pages and ATM device scope)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles, Service Provider page access, OQ-012)
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (extend existing modules; frontend/api unit context)
- `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md` (product context)