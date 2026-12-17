# Feature: As a service coordinator, I want to see a freshness number for each TCR so that I can judge how current the TCR data is
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Service coordinators viewing TCR (Teller Cash Recycler) device data in Cash Intelligence need to judge how current that data is before acting on it. TCR cash and health data arrives through scheduled feeds, so its age varies. This feature adds a **freshness number** to each TCR view, giving users a direct indicator of how current the TCR data shown is.

Expected outcome: a service coordinator opening any TCR view sees a freshness number for the TCR data on that view, derived only from the signed-in user's own institution's data, containing no end-customer personal data, and styled strictly from design-frame bindings (Prism tokens).

The source does not define what the freshness number measures, its unit, or how it is calculated. These are recorded as Open Questions rather than invented.

## Scope

**In scope**
- Display of a freshness number on each TCR view for the TCR data that view presents (US AF-122).
- Calculation and display of the number from the signed-in user's own institution's data only.
- Exclusion of other institutions' data and of end-customer personal data from the freshness number in any store, prompt or view.
- Styling the freshness number and its text from design-frame bindings: exact Prism token where bound; divergence reporting where the frame shows a literal colour or raw number.

**Out of scope** (no source support)
- Defining new feeds, changing feed schedules or changing the freshness tier of any feed.
- Freshness for ATM or non-TCR device data.
- Cross-institution or peer-benchmark freshness comparisons.
- Alerting or rule evaluation based on the freshness number.
- Product delivery timelines or sprint calendars; TDD test artifacts (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not stated in the source context. A heuristic hint of "mixed" appears but is non-normative and is not relied on here (see Open Questions).
- The delivery surface for TCR views is the Cash Intelligence web UI (React web component on Prism React, served by the `ci-service` api unit, per `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).

## Actors and Permissions

| Actor | Source-supported behavior |
|---|---|
| Service coordinator | Sees a freshness number on each TCR view. The source labels "service coordinator" as an actor of the TCR Device Health summary and maintenance alerting. |
| Signed-in user (any role) | The freshness number is calculated and shown only from the signed-in user's own institution's data. |
| Service Provider role | Sees only TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages, and only devices whose model is in their serviced models (fail-closed) (`personas-and-roles.md`). |

Constraints:
- Institution isolation is mandatory (see Business Logic & Rules).
- Whether "service coordinator" maps to Admin, User or Service Provider is not stated in the source (Golden Repo OQ-012). See Open Questions.

## Feature Development Intent

This is new feature-development work (feature state: New). The behavior to build: every TCR view presents a freshness number for the TCR data it shows, so users can decide how far to trust the data before acting. The deliverable is the number, its tenant-scoped calculation and its token-compliant presentation. It does not change how TCR data is ingested.

Context: TCR device views show cash and health data from scheduled feeds. The Golden Repo states that "current" values carry `as_of` (source event time) and that the UI shows `as_of` (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`).

## UI Design & Interaction Contract

**Source-supported**
- Each TCR view displays a freshness number for the TCR data shown (US AF-122).
- Where the design frame binds a Prism token to the freshness number or its text, the screen uses that exact token.
- Where the design frame shows a literal colour or a raw number instead of a token binding, the difference is reported as a divergence and not copied into the screen.
- For a reported divergence, the semantic token is chosen by its role, never by matching the literal value in the frame.
- Bindings are read from the frame and never guessed when the freshness number is styled.

**Golden Repo UI conventions that apply** (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, non-normative engineering guidance):
- Semantic colour tokens follow the `{bg|fg|border}/{family}/{role}[-{state}]` pattern (for example `fg/neutral/default`); the primary colour role is `primary`, never `brand`.
- Labels, headings and messages are sentence case (only the first word and proper nouns capitalised), with no trailing colons on labels and no terminal period on labels or single-phrase helper text.
- Numerals are used for countable values.
- No end-customer personally identifiable data in any design artifact, token name or description.

**Not specified by source (see Open Questions):** placement within each TCR view, number format and unit, label text, loading/empty/error states, tooltip or help text, accessibility attributes, and which TCR views qualify.

## API Contract

The source defines no API operation, endpoint, request or response schema, or error contract for the freshness number. The Golden Repo contains an API contract (`ci-service-api.openapi.yaml`), but only truncated guidance was delivered, and no freshness-specific operation can be confirmed from it. No endpoints are asserted here. See Open Questions.

Source-supported constraints on any integration that serves the number:
- Scope is the signed-in user's institution only.
- The Golden Repo states that page queries apply branch/device-model scope as a join on the caller's `user_id` and fail closed, and that tenant isolation is by one database per tenant (`architecture-overview.md`, decisions H and P5, P9).

## Business Logic & Rules

1. **Institution scoping.** The freshness number is calculated and shown only from the signed-in user's own institution's data (US AF-122).
2. **No cross-institution data.** No other institution's data, including aggregate benchmarks that are not anonymized by design and approved by Legal, is held, cached or displayed for the freshness number in any store, prompt or view (US AF-122). Golden Repo extension guidance independently states that cross-client peer comparison is not in the tenant database, requires a separate anonymized store and needs Legal review first (`extension-points.md`).
3. **No personal data.** The freshness number does not store or display personal data of financial-institution end customers or members, such as names, account numbers or SSNs (US AF-122). This matches Golden Repo principle P10 (CI holds no end-customer personal data) (`architecture-overview.md`, `audit-and-security.md`).
4. **Token binding.** Styling is read from the frame bindings and never guessed. Exact token where bound; divergence reported where a literal or raw number is shown; token chosen by role for a divergence.
5. **Fail-closed access.** Where a user's scope yields no accessible devices, no data is shown (Golden Repo principle P9; Service Provider with no serviced models sees no devices).
6. **Freshness context from Golden Repo.** Current-state values carry `as_of` (source event time); freshness tier (daily, micro-batch, push) is a per-feed configuration, and the PRD leaves freshness undefined (`freshness-options.md`). The freshness number's definition is therefore a product decision not yet made (see Open Questions).

## Data Model & Validation

No fields, entities or schemas for the freshness number are defined in the source. Source-supported data constraints only:
- The number is derived solely from the signed-in user's institution's data (tenant-scoped).
- The number carries no end-customer personal data.
- Golden Repo data context (non-normative): `as_of` and `source_version` exist on current-state rows (for example `cash.device_inventory_current*`, `health.device_status_current`), and feed runs record checkpoints (`freshness-options.md`). Whether the freshness number is computed from these is not stated and is listed under Open Questions.

Validation expectations:
- The displayed number must never be sourced from another tenant's rows (verifiable through the tenant-isolation tests the Golden Repo describes).
- Any value that is not available must be handled consistently with Golden Repo principle P12 (NULL plus a reason, never silently imputed). The specific presentation is an Open Question.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | Each TCR view shall display a freshness number for the TCR data shown on that view. | AF-122 AC1 |
| FR-2 | The freshness number shall be calculated and shown only from the signed-in user's own institution's data. | AF-122 AC2 |
| FR-3 | The system shall not hold, cache or display any other institution's data (including non-anonymized aggregate benchmarks, or benchmarks lacking Legal approval) for the freshness number in any store, prompt or view. | AF-122 AC3 |
| FR-4 | The freshness number shall not store or display end-customer or member personal data (for example names, account numbers, SSNs). | AF-122 AC4 |
| FR-5 | Where the design frame binds a Prism token to the freshness number or its text, the screen shall use that exact token. | AF-122 AC5 |
| FR-6 | Where the design frame shows a literal colour or raw number instead of a token binding, the system shall report the difference as a divergence and shall not copy the literal into the screen. | AF-122 AC6 |
| FR-7 | For a reported divergence, the semantic token shall be chosen by its role and not by matching the literal value shown in the frame. | AF-122 AC7 |
| FR-8 | Styling bindings shall be read from the frame and never guessed. | AF-122 AC8 |
| FR-9 | The freshness number's definition, unit, calculation method and display format shall be resolved before implementation. | Open Questions OQ-1 to OQ-4 |

## Non-Functional Requirements

- **Security / tenant isolation:** The freshness number must honor tenant isolation. Golden Repo states one database per tenant, `tenant_id` on every row, and fail-closed scope (`architecture-overview.md`; `audit-and-security.md`).
- **Privacy:** No end-customer personal data (P10); staff personal data limited to what a story needs. Per `audit-and-security.md`, privacy and compliance topics there require Kinective Legal review before reliance. Applicability to this feature is limited to the no-cross-institution-data and no-personal-data rules above.
- **Design-system compliance:** Token usage per Prism naming and casing guidance (non-normative engineering guidance, see below).
- **Performance, reliability, accessibility, observability targets:** not stated in the source for this feature. NFR targets are noted as absent in the Golden Repo (`draft-status-and-gaps.md`). See Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance; none of this is promoted to a Functional or Non-Functional Requirement.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism semantic token naming, sentence-case copy, no PII in design artifacts.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: freshness tiers; `as_of` shown in UI; current-state tables versioned.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: no end-customer PII in CI; Legal review of compliance topics.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md`: cross-client peer comparison is not in the tenant database and needs Legal review first.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: tenancy (one database per tenant), fail-closed scope, P5, P9, P10, P12.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing built modules (api unit, frontend micro-frontend skeleton on vendored Prism) rather than re-planning them.

## Acceptance Scenarios

**Scenario 1: Freshness number shown on a TCR view (happy path)**
- Given a signed-in service coordinator whose scope includes TCR devices
- When they open a TCR view
- Then a freshness number for the TCR data shown is displayed

**Scenario 2: Own-institution-only calculation**
- Given a signed-in user of Institution A and TCR data existing for Institution B
- When the freshness number is calculated and displayed
- Then it is derived only from Institution A's data and no Institution B data appears in any store, prompt or view used for it

**Scenario 3: Non-anonymized benchmark excluded**
- Given an aggregate benchmark that is not anonymized by design or lacks Legal approval
- When the freshness number is produced
- Then the benchmark is not held, cached or displayed for the freshness number

**Scenario 4: No personal data**
- Given TCR data associated with end customers or members
- When the freshness number is stored or displayed
- Then it contains no names, account numbers, SSNs or other end-customer personal data

**Scenario 5: Token bound in the frame**
- Given the design frame binds a Prism token to the freshness number or its text
- When the screen is built
- Then the screen uses that exact token

**Scenario 6: Literal colour in the frame (divergence)**
- Given the design frame shows a literal colour or raw number instead of a token binding
- When the screen is built
- Then the difference is reported as a divergence and the literal is not copied into the screen

**Scenario 7: Divergence token selection**
- Given a reported divergence
- When a semantic token is chosen
- Then it is chosen by its role, not by matching the literal value shown in the frame

**Scenario 8: No guessing of bindings**
- Given the freshness number needs styling
- When bindings are determined
- Then they are read from the frame and not guessed

**Scenario 9: Fail-closed access (alternate path, Golden Repo-derived)**
- Given a Service Provider user with no serviced models
- When they open a TCR view
- Then no devices, and therefore no data to base a freshness number on, are shown (fail-closed). Presentation of the freshness number in this state is an Open Question.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-122 | FR-1 | AC1: Each TCR view displays a freshness number | Scenario 1 |
| AF-122 | FR-2 | AC2: Calculated and shown only from own institution's data | Scenario 2 |
| AF-122 | FR-3 | AC3: No other institution's data (including non-anonymized, non-Legal-approved benchmarks) held, cached or displayed | Scenarios 2, 3 |
| AF-122 | FR-4 | AC4: No end-customer or member personal data | Scenario 4 |
| AF-122 | FR-5 | AC5: Exact Prism token where bound | Scenario 5 |
| AF-122 | FR-6 | AC6: Literal colour or raw number reported as divergence, not copied | Scenario 6 |
| AF-122 | FR-7 | AC7: Divergence token chosen by role, not literal value | Scenario 7 |
| AF-122 | FR-8 | AC8: Bindings read from frame, never guessed | Scenario 8 |
| AF-122 | FR-9 | Context: definition and format of the number (not in source) | Open Questions OQ-1 to OQ-4 |
| Golden Repo (personas-and-roles.md; architecture-overview.md P9) | Fail-closed scope | Service Provider with no serviced models sees no devices | Scenario 9 |

## Open Questions

| # | Question | Why it matters |
|---|---|---|
| OQ-1 | What does the "freshness number" measure (for example age of data in minutes/hours, time since last successful feed run, `as_of` age, percentage)? | The source gives no definition; the Golden Repo says freshness is undefined in the PRD (§9) and the feed tier is still a proposal (Q5). |
| OQ-2 | What is the unit, format, rounding and display label of the number? | Required for UI and testable acceptance; not stated. |
| OQ-3 | What is the calculation basis: per TCR device, per view, or per data section (cash vs health)? Which timestamp(s) (`as_of`, feed checkpoint, last run) feed it? | "For the TCR data it presents" is ambiguous when a view mixes cash and health data. |
| OQ-4 | Which TCR views are in scope (Current Device Inventory, Historic EOD, TCR Device Health / TCR/TCD Maintenance Status, TCR Usage Health, Cash Order Management, Overstock, others)? Does it appear in the dashboard widget? | The source says "each TCR view" without naming them; TCR page titles are inconsistent in Golden Repo (OQ-003). |
| OQ-5 | Does the number have thresholds, colour states (for example stale vs current) or alert behavior? | Token choice by role depends on whether semantic states exist; none are specified. |
| OQ-6 | What are the loading, empty, error and "not available" presentations (consistent with Golden Repo P12 NULL-with-reason)? | Needed for complete interaction contract. |
| OQ-7 | What accessibility requirements apply (text alternatives, contrast, screen-reader announcement)? | None stated in source. |
| OQ-8 | Which API operation, if any, serves the number? Is it part of existing TCR view responses or a new operation? Request/response schema and errors? | No endpoint is defined; only truncated API guidance was provided. |
| OQ-9 | Which design frame is the authoritative source of bindings, and where is it located? | Required to read bindings per AC; no frame reference is supplied. |
| OQ-10 | Which application types and platform delivery order apply (web only, or also mobile)? | User-selected application types are not provided; the "mixed" hint is a non-normative heuristic. |
| OQ-11 | Does "service coordinator" map to Admin, User or Service Provider, and may Service Providers see the number? | Golden Repo OQ-012 leaves actor-to-role mapping open. |
| OQ-12 | Does Legal need to review how the number is computed for the "no other institution's data" and "no personal data" rules before release? | Golden Repo marks audit/security and tenant-isolation topics as requiring Legal review. |
| OQ-13 | Are there performance or refresh-latency targets for the number (for example how quickly it reflects a new feed run)? | NFR targets are absent in the Golden Repo (`draft-status-and-gaps.md`). |

## Source References

**Feature / user story**
- Feature ID 10735: "As a service coordinator, I want to see a freshness number for each TCR so that I can judge how current the TCR data is".
- User story US AF-122 (all eight acceptance criteria).

**Golden Repo files used**
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`

**Golden Repo files reviewed but not relied upon (not applicable or truncated):** `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (truncated; no freshness operation confirmed), `ddl-deviations.md`, `repo-manifest.yaml`, `golden-repo-charter.md`, `project-charter.md`, `page-and-widget-catalog.md`, `export-and-report-specifications.md`, `product-overview.md`, `minimum-brd-context-pack.md`, `req-historic-eod-inventory.md`, `harness-intent.md`, `req-tcr-usage-health.md`.