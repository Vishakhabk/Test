# Feature: As a cash operations user, I want an 'Acceptor emptying' section in the Cash order management widget so that I can see which ATMs are about to reach bill acceptor capacity
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Add an **"Acceptor emptying"** section to the Cash order management widget (the Dashboard widget that summarises the `/forecasting` page) so a cash operations user can see which ATMs are about to reach bill acceptor capacity. The section lists at most 3 ATMs projected to reach capacity, most urgent first. Each entry shows the device name, the branch and the days until full. An ATM whose bill acceptor is already full shows "Full now" instead of a number of days.

Problem solved: bill acceptors fill with deposited notes and must be emptied; users lack early warning of which ATMs are closest to capacity.

Expected outcome: a user opening the dashboard can immediately identify up to 3 ATMs that most urgently need acceptor emptying.

## Scope

**In scope**
- A new "Acceptor emptying" section inside the Cash order management widget.
- Selection of at most 3 ATMs projected to reach bill acceptor capacity, ordered most urgent first.
- Per-entry display of device name, branch and days until full, or "Full now" for an ATM already full.
- Behaviour when more than 3 ATMs qualify (only the 3 most urgent are shown).
- Scoping of listed ATMs to the signed-in user's assigned branches/sites (Golden Repo access rule, see Actors and Permissions).

**Out of scope** (not stated in the source; do not build under this feature)
- Changes to the Cash order management detail page (`/forecasting`) or its CSV export.
- Notifications or alerts for acceptor capacity.
- Ordering or scheduling of acceptor emptying; navigation behaviour of the new entries.
- Any other Dashboard widget.
- TCRs and Coin Dispensers (the story refers to ATMs only; see Open Questions).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the job settings. The Golden Repo describes the product as a web analytics application (React micro-frontend `kbop-cash-intelligence` served by the `ci-service` api unit). The application type is recorded as an Open Question rather than assumed.
- Delivery order: not stated in the source (Open Question).
- Golden Repo platform context: the widget is part of the Cash Intelligence Dashboard (`/forecasting` is the route of the Cash order management detail page); the system is built on the Crossroads Foundation with a MySQL 8 database per tenant (non-normative engineering guidance, see below).

## Actors and Permissions

| Actor | Source | Permission / constraint |
|---|---|---|
| Cash operations user | Story AF-71; Golden Repo catalog lists "cash operations user" as a Dashboard actor | Views the "Acceptor emptying" section within the widget. |
| Admin, User roles | `personas-and-roles.md` | Both access all analytics pages; a User's analytics are scoped to assigned branches/sites. |
| Service Provider | `personas-and-roles.md` | Sees only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages are hidden. The Dashboard widget is therefore not expected to be visible to this role. |

Rules supported by the Golden Repo:
- Users with a role other than Admin see analytics only for their assigned branches/sites; no scope rows means no data (fail-closed).
- The mapping of the actor label "cash operations user" to the roles Admin/User is not stated in the source (Golden Repo OQ-012); see Open Questions.

## Feature Development Intent

This is feature-development work: new behaviour must be built within an existing widget. The widget must gain a section that surfaces, per the user story, the three ATMs closest to bill acceptor capacity so users get early warning. The delivered outcome is a visible, correctly ordered, correctly labelled list that reflects the acceptance criteria below.

## UI Design & Interaction Contract

Source-supported:
- The Cash order management widget contains a section titled **"Acceptor emptying"**.
- The section lists at most 3 entries, most urgent first.
- Each entry shows: device name, branch, and days until full.
- For an ATM whose bill acceptor is already full, the days-until-full value is replaced by the text **"Full now"**.
- An ATM that is not yet full never displays "Full now".

Golden Repo UI conventions that apply (non-normative guidance; `global/03-engineering-architecture/prism-naming-and-casing.md`):
- Visible text is sentence case (first word and proper nouns capitalised only). The section title specified by the story, "Acceptor emptying", already conforms; "Full now" is the literal specified label.
- Numerals are used for countable values (e.g. "3 days", not "three days").
- Labels have no trailing colons and no terminal period.
- Any illustrative or test data must be fictional (no real names or customer data).

Not specified by the source (see Open Questions): empty-state copy when no ATM qualifies, the exact display format of days until full (e.g. "5 days" vs "5"), singular wording for 1 day, whether entries are clickable, loading/error states, and responsive/accessibility details beyond the Prism design-system defaults.

## API Contract

The source does not define any endpoint, request, response or error shape for this section. The Golden Repo contains an API contract file (`ci-service-api.openapi.yaml`) and states the api unit currently implements only `GET /session`, `GET /session/tenants` and `GET /inventory/summary`; no acceptor-capacity operation is stated. No endpoint is invented here. See Open Questions.

Source-supported constraints on any data supplied to this section:
- Data must be restricted to the signed-in user's scope (branches/sites; fail-closed), as page queries join the caller's scope views.
- Staff/end-customer personal data must not be exposed; the section shows only device name, branch and a days value.

## Business Logic & Rules

1. **Qualification:** an ATM qualifies for the section when it is projected to reach bill acceptor capacity (a projection exists) or its bill acceptor is already full.
2. **Limit:** at most 3 ATMs are shown. When more than 3 qualify, only the 3 most urgent are shown.
3. **Ordering:** most urgent first. Urgency is determined by days until full, smallest first; an already-full ATM ("Full now") is most urgent.
4. **Already full:** an ATM whose bill acceptor is already full displays "Full now" instead of a days value.
5. **Not yet full:** an ATM that is not yet full never displays "Full now"; it displays its days until full.
6. **Device scope:** ATMs only, per the story wording and the Golden Repo catalog (the Cash order management page covers ATMs and TCRs; the acceptor section is stated for ATMs).

Golden Repo context (non-normative): the architecture stores a per-device projection (`cash.device_projection`, "days until empty and full" computed by the projection job) and an `acceptor_capacity_source` column (`VARCHAR(20)`, values such as `cm_threshold_proxy`, per DDL deviation D-A9). The source does not state that this section must read these structures or how the days-until-full value is derived; the derivation, tie-breaking and treatment of ATMs with no capacity source are Open Questions. Where capacity is unavailable the Golden Repo principle (P12) is that the value is NULL and excluded, not ranked as zero.

## Data Model & Validation

Display fields (source-supported): device name, branch, days until full (non-negative whole number of days, or "Full now").

Validation rules:
- A numeric days value and "Full now" are mutually exclusive on an entry.
- "Full now" appears only for ATMs whose bill acceptor is already full.
- The list never contains more than 3 entries.
- Entries are in non-decreasing order of days until full, with "Full now" entries first.

Golden Repo context (non-normative, not a requirement of this story): daily/derived device facts and projections are stored per tenant; counts are authoritative and amounts derived; values with no source are NULL with a reason rather than imputed. The source does not define new fields for this feature; none are invented.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The Cash order management widget shall contain a section titled "Acceptor emptying". |
| FR-2 | The section shall list at most 3 ATMs projected to reach bill acceptor capacity. |
| FR-3 | The listed ATMs shall be ordered most urgent first. |
| FR-4 | Each entry shall display the device name, the branch, and the days until full. |
| FR-5 | For an ATM whose bill acceptor is already full, the entry shall display "Full now" instead of days until full. |
| FR-6 | An ATM that is not yet full shall never display "Full now". |
| FR-7 | When more than 3 ATMs qualify, only the 3 most urgent shall be shown. |
| FR-8 | The listed ATMs shall be limited to those within the signed-in user's permitted branch/site scope (fail-closed when no scope exists). |

## Non-Functional Requirements

The source states no performance, availability or accessibility targets for this feature (Golden Repo notes that NFR targets are still absent). Source-supported cross-cutting constraints:
- **Security/privacy:** the section exposes no end-customer personal data and no staff personal data; access scoping is applied by the service on every page query (Golden Repo P9, P10).
- **UI consistency:** text follows Prism sentence-case and numeral conventions (see UI section).
- **Freshness:** the Golden Repo states the UI shows an "as of" label for current values and that the freshness tier is undecided for R1 (Open Question Q5); no freshness target is specified for this section (Open Question).

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of the following is promoted to a requirement:
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism sentence-case, numerals and label conventions for visible text.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: monolith-style single `ci-service` with api/jobs units; per-tenant MySQL database; P9 fail-closed scope; P12 every value has a registered origin and unsourced values are NULL, not imputed.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: current/projection values refresh per feed tier; the UI shows an "as of" label.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`: `acceptor_capacity_source` exists as `VARCHAR(20)` (D-A9).
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: tenant isolation and no end-customer PII (legal review noted by the source).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing built modules (e.g. the jobs-unit projection and the inventory summary endpoint) instead of re-planning them.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`: the Cash order management widget routes to `/forecasting`.

## Acceptance Scenarios

**Scenario 1: Section is displayed**
- Given a signed-in cash operations user with access to the Dashboard
- When the user views the Cash order management widget
- Then an "Acceptor emptying" section is shown.

**Scenario 2: Entries show required fields**
- Given at least one ATM is projected to reach bill acceptor capacity
- When the section is displayed
- Then each listed entry shows the device name, the branch and the days until full.

**Scenario 3: Most urgent first**
- Given three ATMs project to be full in 9, 2 and 5 days
- When the section is displayed
- Then the entries appear in the order 2 days, 5 days, 9 days.

**Scenario 4: Already full ATM**
- Given an ATM whose bill acceptor is already full
- When the section is displayed
- Then that ATM's entry shows "Full now" instead of a number of days
- And it is ordered ahead of ATMs showing a days value.

**Scenario 5: Not-yet-full ATM never shows "Full now"**
- Given an ATM whose bill acceptor is not yet full and is projected to be full in 4 days
- When the section is displayed
- Then its entry shows "4 days" (days until full) and does not show "Full now".

**Scenario 6: More than 3 ATMs qualify**
- Given 5 ATMs qualify as projected to reach capacity
- When the section is displayed
- Then exactly 3 entries are shown
- And they are the 3 most urgent.

**Scenario 7: Fewer than 3 ATMs qualify**
- Given 2 ATMs qualify
- When the section is displayed
- Then exactly 2 entries are shown, most urgent first.

**Scenario 8: Scope restriction (failure/alternate path)**
- Given a user whose scope contains only branch A
- When the section is displayed
- Then only ATMs in branch A can appear
- And, if the user has no assigned scope, no ATMs are listed.

**Scenario 9: No qualifying ATM**
- Given no ATM is projected to reach bill acceptor capacity
- When the section is displayed
- Then no ATM entries are listed (empty-state wording is an Open Question).

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-71 | FR-1: "Acceptor emptying" section in widget | The widget shows an 'Acceptor emptying' section | Scenario 1 |
| AF-71 | FR-2, FR-7: at most 3 ATMs; only 3 most urgent when more qualify | The section lists at most 3 ATMs…; When more than 3 ATMs qualify, only the 3 most urgent are shown | Scenarios 6, 7 |
| AF-71 | FR-3: ordered most urgent first | …ordered with the most urgent first | Scenario 3 |
| AF-71 | FR-4: device name, branch, days until full | Each entry shows the device name, the branch and the days until full | Scenario 2 |
| AF-71 | FR-5: "Full now" for already-full ATM | An ATM whose bill acceptor is already full shows 'Full now' instead of days until full | Scenario 4 |
| AF-71 | FR-6: "Full now" never shown for not-yet-full ATM | An ATM that is not yet full never shows 'Full now' | Scenario 5 |
| Golden Repo (personas-and-roles.md; architecture P9) | FR-8: results limited to user's scope, fail-closed | Derived from Golden Repo access rules (not a story AC) | Scenario 8 |

## Open Questions

1. **Capacity projection source and derivation:** how is "projected to reach bill acceptor capacity" and "days until full" calculated (which fields, which thresholds, rounding, e.g. floor/ceil)? The Golden Repo references `device_projection` and `acceptor_capacity_source` but does not define this derivation or whether a default threshold for acceptor fill exists (not present in `default-threshold-settings.md` as provided).
2. **Qualification cut-off:** is there a maximum days-until-full horizon beyond which an ATM is not listed, or does the section always show the 3 lowest values even if far in the future?
3. **Tie-breaking:** how are ATMs with equal days until full ordered (e.g. by device name, branch)? How are multiple "Full now" ATMs ordered?
4. **Days display format:** exact text (e.g. "5 days", "1 day", "5") and rounding for fractional projections.
5. **Empty state:** copy and behaviour when no ATM qualifies; behaviour when capacity data is unavailable for a device (exclude vs. show a marker).
6. **Device scope:** confirm the section covers ATMs only (not TCRs/Coin Dispensers) and how recyclers/CDMs are treated.
7. **Interaction:** are entries clickable (navigate to a device or to `/forecasting`)? Does the section affect widget export/CSV?
8. **Placement and visual design:** position of the section within the widget, loading/error states, accessibility requirements and responsive behaviour beyond Prism defaults.
9. **Actor-to-role mapping:** whether "cash operations user" is a distinct role or a label for Admin/User (Golden Repo OQ-012), and whether the Service Provider role must be explicitly excluded from this widget.
10. **Freshness:** acceptable data freshness and whether an "as of" label is shown for this section (architecture Q5 is open).
11. **API and application type:** which API operation(s) supply the data, since none is defined for this section; and the user-selected application type/delivery order (job settings did not provide them).
12. **Persona/notes alignment:** whether the Golden Repo statement that the Dashboard widgets are "driven by configurable thresholds defined in Settings" implies a new Settings threshold for acceptor capacity; none is stated in the provided default threshold content.

## Source References

- Feature 10684 (Feature Reference 10684): "As a cash operations user, I want an 'Acceptor emptying' section in the Cash order management widget so that I can see which ATMs are about to reach bill acceptor capacity".
- User story AF-71 (State: New) with its acceptance criteria and key functionality, as listed in SOURCE CONTEXT.
- BRD references: none provided in SOURCE CONTEXT.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (referenced as an open-question source; content not provided in full)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (referenced; content truncated in source context, no acceptor operation confirmed)