# Feature: As an admin, I want to set the bill acceptor days-until-full threshold with a slider so that ATMs filling soon are flagged at the level I choose
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Admins need to control which ATMs are flagged as "filling soon" based on bill acceptor capacity. The ATM bill acceptor cash level panel reports *days until full* for each ATM; this feature adds an admin-facing **slider in Settings** that sets the bill acceptor days-until-full threshold. The slider accepts whole values from 1 to 10. After the value is saved, ATMs whose bill acceptor is projected to fill within the saved number of days are flagged, and the saved value is shown when the settings are reopened.

Expected outcome: an admin can choose the flagging sensitivity for bill acceptors, the choice persists, and flagging uses the saved value.

## Scope

**In scope**
- A slider control for the bill acceptor days-until-full threshold in Settings (admin only).
- Slider range of 1 to 10 whole days; saving a selected value.
- Rejection of values below 1 or above 10.
- Persisting the saved value and displaying it when settings are reopened.
- Flagging ATMs whose bill acceptor is projected to fill within the saved number of days.

**Out of scope**
- The days-until-empty threshold for Branch Cash Level Status and ATM Cash Level Status flagging.
- Any other threshold in the Settings page.
- Non-ATM devices (TCRs, coin dispensers), unless later confirmed (see Open Questions).
- The computation of the days-until-full projection itself (an existing projection supplies it; see Business Logic & Rules).
- Delivery timelines and TDD test artifacts.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the source context. Heuristic hint (non-normative, not source-backed): `api-service`. The platform context (an admin Settings UI backed by service endpoints) is therefore recorded as an Open Question rather than asserted.
- Golden Repo context (non-normative for platform choices): Cash Intelligence is delivered as a micro-frontend (web component) served by the `api` unit of `ci-service`, with settings and rule parameters stored by the Platform Config Service against CI's configuration schema (`cash-intelligence/architecture/architecture-overview.md`, decision D).

## Actors and Permissions

| Actor | Permission |
|---|---|
| **Admin** | Can open Settings, view and change the bill acceptor days-until-full threshold, and save it. |
| **User** | Cannot access the Admin section or Settings (per `personas-and-roles.md`); cannot change the threshold. |
| **Service Provider** | Cannot access Settings; sees only TCR/TCD pages. |
| **System** | Evaluates ATM bill acceptors against the saved threshold and flags them. |

Whether non-admin roles may *see* flagged ATMs is governed by existing page scoping and is not changed by this feature. Whether the threshold is global to the tenant or can vary by branch/ATM is not stated (see Open Questions).

## Feature Development Intent

This is feature-development work: build a new admin control and the persistence and evaluation behavior behind it. The behavior to deliver is:
1. An admin sets the threshold with a slider (1–10 days) and saves it.
2. The saved value becomes the threshold the system uses to decide which ATM bill acceptors are "filling soon".
3. The saved value is displayed again whenever the admin reopens the setting.

The outcome is that flagging reflects the level the admin chose rather than a fixed/default level.

## UI Design & Interaction Contract

**Screen / location:** Settings (Admin section), bill acceptor threshold settings.

**Controls**
- A **slider** labeled for the bill acceptor days-until-full threshold.
- Minimum value **1**, maximum value **10**; selectable values are whole numbers only.
- A **Save** action to persist the selected value.

**Interaction flow**
1. Admin opens the bill acceptor threshold settings in Settings.
2. Admin moves the slider to a whole value from 1 to 10.
3. Admin saves.
4. Bill acceptor flagging then uses the saved threshold.
5. On reopening Settings, the slider shows the previously saved value.

**States**
- Initial: slider shows the currently saved value (or the default, see Open Questions).
- Changed-unsaved: value differs from the saved value (indicator behavior not specified; see Open Questions).
- Saved: confirmation behavior and copy not specified; see Open Questions.
- Error: save is refused for out-of-range values (see Data Model & Validation).

**Copy and casing (Golden Repo guidance applies):** labels, headings, buttons and messages use **sentence case** (for example, "Save changes", not "Save Changes"); no trailing colons on form labels; no terminal period on labels or buttons; error messages say how to fix the problem (for example, "Enter a whole number from 1 to 10"); numerals are used for countable values ("3 days"). Source: `global/03-engineering-architecture/prism-naming-and-casing.md`.

**Accessibility:** no feature-specific accessibility requirements are stated in the source; the slider should be operable by keyboard and expose its value to assistive technology (see Open Questions for confirmation of the standard to apply).

## API Contract

The source context names the Golden Repo contract file `ci-service-api.openapi.yaml` but its content was truncated, so **no endpoint, method, path, schema or error code for reading or saving this setting is stated** and none is invented here.

Behavioral expectations the API must satisfy (independent of exact shape):
- **Read:** return the currently saved bill acceptor days-until-full threshold so the Settings screen can display it on reopen.
- **Write:** accept a threshold value, reject values below 1 or above 10 (and non-integers) with a validation error, and persist an accepted value.
- **Authorization:** only an admin may write; non-admins are refused.
- **Audit:** per the Golden Repo, configuration changes are versioned and audited (`CONFIG_CHANGED`, with actor and diff) by the Platform Config Service (`cash-intelligence/architecture/audit-and-security.md`).

Exact operations, payloads and error formats are listed under Open Questions.

## Business Logic & Rules

1. **Threshold range:** the threshold is a whole number of days, minimum 1, maximum 10 inclusive.
2. **Flagging rule:** after the threshold is saved, an ATM is flagged when its bill acceptor is projected to fill **within the saved number of days** (that is, its days-until-full projection is less than or equal to the saved value; boundary inclusivity is to be confirmed, see Open Questions).
3. **Scope of rule:** applies to the ATM bill acceptor days-until-full flagging only. It does **not** affect the days-until-empty threshold used for Branch Cash Level Status and ATM Cash Level Status.
4. **Immediate effect:** consistent with Golden Repo principle P11, configuration changes take effect without code changes; derived/flag state is refreshed on any input change, including configuration changes (`cash-intelligence/architecture/architecture-overview.md`). The specific latency from save to flag update is not stated (see Open Questions).
5. **Configuration ownership:** thresholds are stored in the Platform Config Service against CI's configuration schema (decision D); CI owns the schema (`schemas/config/product.v1.json`).
6. **Fail-closed data handling:** if an ATM has no usable days-until-full projection, it is not ranked as zero or flagged by default; unavailable values are excluded rather than imputed (Golden Repo principle P12). How such ATMs display is not specified here.

## Data Model & Validation

**Setting**
| Field | Type | Constraint |
|---|---|---|
| Bill acceptor days-until-full threshold | Integer (days) | Whole number; 1 ≤ value ≤ 10 |

**Validation rules**
- Values below 1 are rejected.
- Values above 10 are rejected.
- Non-integer and non-numeric values are rejected.
- Validation is enforced at the service boundary, not only in the slider UI (the UI constraint is not sufficient on its own).
- Error text says how to fix it, for example "Enter a whole number from 1 to 10".

**Persistence**
- The saved value is versioned and audited by the Platform Config Service (actor and diff recorded).
- The default value and the level (tenant-wide vs per-location) are not stated (see Open Questions).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Settings shall display a slider for the bill acceptor days-until-full threshold to admins. |
| FR-2 | The slider minimum shall be 1 and the maximum shall be 10. |
| FR-3 | An admin shall be able to select any whole value from 1 to 10 and save it. |
| FR-4 | The system shall not accept a threshold value below 1 or above 10, including when submitted outside the slider UI. |
| FR-5 | After a successful save, the system shall flag ATMs whose bill acceptor is projected to fill within the saved number of days. |
| FR-6 | When an admin reopens the settings, the slider shall show the saved threshold value. |
| FR-7 | The setting shall be available only to admins; non-admin roles shall not be able to view or change it in Settings. |
| FR-8 | Changing this threshold shall not alter the days-until-empty threshold or the Branch Cash Level Status and ATM Cash Level Status flagging. |
| FR-9 | Saving the threshold shall record an audit entry with actor and before/after values. |

## Non-Functional Requirements

- **Security / access:** access to Settings is restricted to the Admin role; scoping is enforced by the service, fail-closed (Golden Repo P9, `identity-and-access`; `personas-and-roles.md`).
- **Auditability:** configuration changes are versioned and audited (`CONFIG_CHANGED` with actor and diff) (`audit-and-security.md`).
- **Data protection:** no end-customer personal data is involved; the setting holds only a numeric threshold (P10).
- **Content standards:** UI copy follows the Prism naming and casing guidance (sentence case for labels and messages) (`prism-naming-and-casing.md`).
- **Performance, availability, accessibility and observability targets:** not stated in the source for this feature (see Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance from the selected Golden Repo; none of it is promoted to a requirement above beyond what the user story states.

- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — non-normative: configuration owned by CI's schema and stored in the Platform Config Service (decision D); derived state refreshed on configuration change (P11).
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — non-normative: configuration changes versioned and audited (`CONFIG_CHANGED`, actor, diff); append-only audit log.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — non-normative: sentence case for labels, buttons and messages; error messages explain how to fix.
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — non-normative: Admin has access to Settings; User and Service Provider do not.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — non-normative: Settings belongs to the Admin section.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — non-normative: the configuration interface and config schema (`schemas/config/product.v1.json`) are Built/Partial; a story that touches them should extend the listed modules rather than plan them again.

## Acceptance Scenarios

**Scenario 1 — Slider is shown (happy path)**
- Given I am signed in as an admin
- When I open the bill acceptor threshold settings in Settings
- Then I see a slider for the bill acceptor days-until-full threshold with a minimum of 1 and a maximum of 10

**Scenario 2 — Save a valid value (happy path)**
- Given I am an admin on the bill acceptor threshold settings
- When I move the slider to a whole value from 1 to 10 and save
- Then the value is saved and no validation error is shown

**Scenario 3 — Boundary values accepted**
- Given I am an admin on the bill acceptor threshold settings
- When I save the value 1, and separately save the value 10
- Then each save succeeds

**Scenario 4 — Below-minimum rejected (failure path)**
- Given a threshold value of 0 or less is submitted
- When the system validates the request
- Then the value is not accepted and the previously saved value is unchanged

**Scenario 5 — Above-maximum rejected (failure path)**
- Given a threshold value of 11 or more is submitted
- When the system validates the request
- Then the value is not accepted and the previously saved value is unchanged

**Scenario 6 — Non-whole value rejected (failure path)**
- Given a non-integer or non-numeric threshold value is submitted
- When the system validates the request
- Then the value is not accepted and an error explains that a whole number from 1 to 10 is required

**Scenario 7 — Flagging uses saved threshold**
- Given the saved threshold is N days
- When an ATM's bill acceptor is projected to fill within N days
- Then that ATM is flagged as filling soon

**Scenario 8 — Not flagged beyond threshold**
- Given the saved threshold is N days
- When an ATM's bill acceptor is projected to fill in more than N days
- Then that ATM is not flagged for bill acceptor filling soon

**Scenario 9 — Persistence across reopen**
- Given I saved a threshold value
- When I reopen the settings
- Then the slider shows the saved value

**Scenario 10 — Changing the threshold changes flagging**
- Given the saved threshold is 3 and an ATM is projected to fill in 5 days
- When I change the saved threshold to 7
- Then that ATM is flagged

**Scenario 11 — Non-admin cannot change (permission failure path)**
- Given I am signed in as a User or Service Provider
- When I attempt to open Settings or submit a threshold change
- Then I cannot view or change the threshold

**Scenario 12 — Days-until-empty unaffected**
- Given I change the bill acceptor days-until-full threshold
- When Branch Cash Level Status and ATM Cash Level Status flagging is evaluated
- Then it continues to use its own days-until-empty threshold, unchanged

**Scenario 13 — Audit entry**
- Given I save a changed threshold
- When the save completes
- Then an audit entry records the actor and the before/after values

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-114 | FR-1: Slider shown in Settings | Admin sees a slider for the bill acceptor days-until-full threshold in Settings | Scenario 1 |
| AF-114 | FR-2: Range 1–10 | The slider minimum is 1 and the maximum is 10 | Scenarios 1, 3 |
| AF-114 | FR-3: Select and save any whole value 1–10 | Admin can select any whole value from 1 to 10 and save it | Scenarios 2, 3 |
| AF-114 | FR-4: Reject out-of-range values | The system does not accept a threshold value below 1 or above 10 | Scenarios 4, 5, 6 |
| AF-114 | FR-5: Flag ATMs filling within saved days | After saving, ATMs whose bill acceptor is projected to fill within the saved number of days are flagged | Scenarios 7, 8, 10 |
| AF-114 | FR-6: Show saved value on reopen | Admin sees the saved threshold value when reopening the settings | Scenario 9 |
| AF-114 | FR-7: Admin-only access | Admin sees a slider… in Settings (Settings is Admin-only per personas) | Scenario 11 |
| AF-114 | FR-8: Days-until-empty unaffected | Out of scope: days-until-empty threshold for Branch/ATM Cash Level Status | Scenario 12 |
| AF-114 | FR-9: Audit of change | Golden Repo audit requirement (configuration changes audited) | Scenario 13 |

## Open Questions

1. **Default value:** what is the default threshold before an admin saves one, and what does the slider show on first open?
2. **Boundary semantics:** is "within the saved number of days" inclusive (≤ N) or exclusive (< N)?
3. **Level of the setting:** is the threshold tenant-wide, or can it vary by region, branch/site or ATM? (The Golden Repo notes per-target rule assignment for other rules; this story implies a single value.)
4. **Device scope:** does the flag apply to ATMs only, or also to TCRs/CDMs/recyclers with bill acceptors?
5. **Where flagging appears:** which pages or widgets show the flag (for example, the ATM bill acceptor cash level panel, dashboard widgets, alerts), and what is the flag's visual treatment and copy?
6. **Propagation latency:** how soon after saving must flagging reflect the new value (immediately, next refresh cycle, next feed run)?
7. **API contract:** what are the exact read and write operations, paths, payloads and error formats for this setting? The Golden Repo `ci-service-api.openapi.yaml` content was truncated in the provided context.
8. **Slider UX details:** are tick marks or value labels shown, is the current value displayed numerically, is there a keyboard-increment behavior, and is there an unsaved-changes indicator or reset/cancel action?
9. **Save feedback:** what confirmation and error messages are shown on success and failure (exact copy)?
10. **Accessibility standard:** which accessibility standard (for example, WCAG level) applies to the slider?
11. **Source of days-until-full:** which existing projection field supplies days-until-full for the bill acceptor, and how are ATMs with no projection (missing data) handled in flagging?
12. **Placement in Settings:** which Settings section/group contains this control, and how does it relate to the 16 default thresholds in `default-threshold-settings.md`? (That file was not provided in the context.)
13. **Application type / platform:** user-selected application types and job-settings classification were not provided; confirm the platform delivery context.
14. **Concurrent edits:** behavior if two admins change the threshold at the same time.
15. **Alerting:** does flagging also trigger email or other maintenance alerts, or is it display-only?

## Source References

- Feature 10727: "As an admin, I want to set the bill acceptor days-until-full threshold with a slider so that ATMs filling soon are flagged at the level I choose".
- User story AF-114 (acceptance criteria and description as provided).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (named in the feature; content truncated, no contract details relied on)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- BRD references: none provided in the source context.