# Feature: As an admin, I want to set the days-until-empty threshold for Branch Cash Level Status with a slider so that forecasting flags devices appropriately
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

This feature lets an administrator set the **days-until-empty threshold** used by **Branch Cash Level Status** through a slider in the Branch Cash Level Status settings. Forecasting uses the saved threshold to decide which devices are flagged. Today the threshold is not under admin control; this feature gives admins that control within a bounded range (1 to 10 whole days) and ensures the saved value is the one applied when flagging devices and the one shown when the settings are reopened.

Business outcome: admins can tune how early forecasting flags devices as approaching empty, so flagging matches the institution's replenishment lead times.

## Scope

**In scope**
- A slider control for the days-until-empty threshold in the Branch Cash Level Status settings (US AF-113).
- Slider range of 1 to 10 days; whole-number selection only.
- Saving the selected value and rejecting values below 1 or above 10.
- Using the saved value as the threshold when Branch Cash Level Status flags devices.
- Showing the saved value when the settings are reopened.

**Out of scope** (per the feature description)
- The bill acceptor days-until-full threshold.
- ATM Cash Level Status flagging.
- Any change to other thresholds on the Settings page, to Dashboard widget layout, or to forecasting models.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification were provided for this feature; the heuristic application-type hint is "unknown" and is not treated as evidence. See Open Questions.
- Golden Repo context describes Cash Intelligence as a micro-frontend (React web component) served by the `api` unit of `ci-service`, with jobs running in the `jobs` unit (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). This is non-normative engineering guidance for where the feature lands, not a requirement of this spec.

## Actors and Permissions

| Actor | Capability for this feature |
|---|---|
| Admin | Can access the Admin section and Settings; can view and change the Branch Cash Level Status days-until-empty threshold. |
| User | Cannot access the Admin section or Settings; cannot change the threshold. |
| Service Provider | Cannot access the Admin section or Settings. |
| System (forecasting / flagging logic) | Reads the saved threshold to flag devices. |

Source: `personas-and-roles.md` (Admin has the Admin section including Settings; User and Service Provider do not). Whether a non-admin may view the saved threshold read-only is not stated (see Open Questions).

## Feature Development Intent

This is feature-development work: add a bounded, admin-controlled setting that parameterizes an existing forecasting/flagging behavior. The deliverable is (1) a slider setting in Branch Cash Level Status settings, (2) validation and persistence of the value within 1 to 10, and (3) forecasting that flags devices against the saved value. The setting must be persisted and applied as an admin-configured threshold, not hard-coded.

## UI Design & Interaction Contract

**Screen/location:** Branch Cash Level Status settings, within the admin-only Settings area.

**Slider control**
- Whole-number steps from a minimum of **1** to a maximum of **10**.
- Admin can select any whole value in the range.
- The currently selected value is visible to the admin while adjusting (display format of the value is an Open Question).
- When settings are reopened, the slider shows the **last saved** value.

**Interaction flow**
1. Admin opens Branch Cash Level Status settings.
2. Admin moves the slider to a value from 1 to 10.
3. Admin saves.
4. Forecasting flags devices using the saved threshold.

**Validation messaging:** Out-of-range values (below 1 or above 10) are not accepted by the system. The slider's bounds prevent normal out-of-range entry; the server-side rejection behavior and message text are Open Questions.

**Copy and casing (non-normative design guidance):** Labels, helper text, buttons, and messages follow Prism sentence case (for example, "Days until empty threshold", "Save changes"), no trailing colons on form labels, no terminal period on labels or single-phrase helper text; full-sentence error messages end with a period and say how to fix the problem (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). Exact label and error copy for this feature is not specified in the source (see Open Questions).

## API Contract

The source does not define endpoints, methods, schemas, or error codes for reading or saving this threshold. No endpoint is specified here.

Behavioral contract only:
- The system exposes a way for an authorized admin to read the current saved threshold and to save a new one.
- A save with a value below 1 or above 10 is rejected and the stored value is unchanged.
- Non-admin callers cannot change the value (consistent with Roles & Access Control).
- Golden Repo guidance indicates settings are stored by the Platform Config Service and validated against a config schema owned by CI, with configuration changes audited (`CONFIG_CHANGED` with actor and diff) (`cash-intelligence/architecture/audit-and-security.md`, `architecture-overview.md` decision D). The exact settings endpoint and setting key are not stated and are listed as Validate in Open Questions.

## Business Logic & Rules

- **BR-1 Range:** The threshold is a whole number from 1 to 10 inclusive.
- **BR-2 Rejection:** Values below 1 or above 10 are not accepted.
- **BR-3 Application:** After saving, Branch Cash Level Status flags devices using the saved days-until-empty threshold.
- **BR-4 Persistence and display:** The saved value is what the admin sees on reopening the settings.
- **BR-5 Effect on flagging:** Per Golden Repo, days-until-empty is derived from `cash.device_projection`, which is refreshed on any input change, including configuration changes, so a threshold change takes effect without waiting for a daily recompute (principle P11, `architecture-overview.md`; `freshness-options.md`). The exact moment flags update after a save is an Open Question.
- **BR-6 Out-of-scope separation:** Changing this threshold does not alter the bill acceptor days-until-full threshold or ATM Cash Level Status flagging.

The default value and the precise flagging comparison (for example, flag when projected days until empty is less than or equal to the threshold) are not confirmed in the supplied source; see Open Questions. The Golden Repo `default-threshold-settings.md` was listed as selected but its content was not provided, so no default is asserted here.

## Data Model & Validation

| Field | Type | Validation | Notes |
|---|---|---|---|
| Branch Cash Level Status days-until-empty threshold | Integer (whole days) | Required on save; 1 <= value <= 10 | Stored as a configuration setting; the exact storage key/schema is not stated (Open Question) |

- Non-integer, missing, or out-of-range values are rejected; the previously saved value remains in effect.
- Configuration changes are versioned and audited per Golden Repo (`audit-and-security.md`, `architecture-overview.md` principle P8).
- No end-customer personal data is involved (principle P10).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The Branch Cash Level Status settings shall display a slider for the days-until-empty threshold to an admin. |
| FR-2 | The slider shall have a minimum of 1 and a maximum of 10. |
| FR-3 | The admin shall be able to select any whole value from 1 to 10 and save it. |
| FR-4 | The system shall not accept a threshold value below 1 or above 10. |
| FR-5 | After a successful save, Branch Cash Level Status shall flag devices using the saved days-until-empty threshold. |
| FR-6 | When the admin reopens the settings, the slider shall show the saved threshold value. |
| FR-7 | Only admins shall be able to view/change this setting through the Settings area; Users and Service Providers shall not have access to Settings. |
| FR-8 | Changing this setting shall not modify the bill acceptor days-until-full threshold or ATM Cash Level Status flagging. |

## Non-Functional Requirements

- **Security / access control:** Settings access is limited to Admin; access fails closed for unauthorized roles (`personas-and-roles.md`, principle P9).
- **Auditability:** Configuration changes are recorded with actor and before/after values (`CONFIG_CHANGED`) per the audit design (`audit-and-security.md`).
- **Data integrity:** Invalid values never overwrite the saved value.
- **Accessibility and usability:** The slider must be operable by keyboard and expose its value to assistive technology, following Prism conventions. No source-specified accessibility target is given (Open Question for the target level).
- **Performance / freshness:** No numeric target is stated in the source. Golden Repo notes that projections are refreshed on configuration change (BR-5); a measurable latency target is an Open Question.

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of these items is a requirement of this feature.

- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: configuration changes are audited by the Platform Config Service (`CONFIG_CHANGED`); admin writes record actor and before/after.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: decision D (CI owns configuration shape, the Platform Config Service stores it) and principles P8, P9, P11.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: days-until-empty in `cash.device_projection` is refreshed after touched devices change.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: Settings write endpoints, the config schema (`schemas/config/product.v1.json`) and projection job exist or are partially built; extend them rather than planning them again.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism casing and copy conventions for labels and messages.

## Acceptance Scenarios

**AS-1 Slider is shown (happy path)**
- Given I am signed in as an admin
- When I open the Branch Cash Level Status settings
- Then I see a slider for the days-until-empty threshold

**AS-2 Slider bounds**
- Given I am viewing the slider
- When I move it to its lowest and highest positions
- Then the minimum value is 1 and the maximum value is 10

**AS-3 Save a valid value (happy path)**
- Given I am an admin on the Branch Cash Level Status settings
- When I select a whole value between 1 and 10 (for example 4) and save
- Then the value is saved successfully

**AS-4 Boundary values**
- Given I am an admin on the settings
- When I save a value of 1, and separately save a value of 10
- Then both saves succeed and each saved value is retained

**AS-5 Reject below range (failure path)**
- Given a request to save a threshold of 0 (or any value below 1)
- When the system validates it
- Then the value is not accepted and the previously saved threshold is unchanged

**AS-6 Reject above range (failure path)**
- Given a request to save a threshold of 11 (or any value above 10)
- When the system validates it
- Then the value is not accepted and the previously saved threshold is unchanged

**AS-7 Reject non-whole value (failure path)**
- Given a request to save a non-integer threshold (for example 2.5)
- When the system validates it
- Then the value is not accepted and the previously saved threshold is unchanged

**AS-8 Forecasting uses the saved threshold**
- Given an admin has saved a days-until-empty threshold of N
- When Branch Cash Level Status evaluates devices
- Then devices are flagged using N as the days-until-empty threshold

**AS-9 Saved value is shown on reopen**
- Given an admin previously saved a threshold of N
- When the admin closes and reopens the Branch Cash Level Status settings
- Then the slider shows N

**AS-10 Non-admin cannot change the setting (failure path)**
- Given I am signed in as a User or Service Provider
- When I attempt to reach the Settings area or change this setting
- Then access is denied

**AS-11 Out-of-scope thresholds unaffected**
- Given an admin changes the days-until-empty threshold
- When the change is saved
- Then the bill acceptor days-until-full threshold and ATM Cash Level Status flagging are unchanged

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-113 | FR-1: Slider shown in Branch Cash Level Status settings | Admin sees a slider for the days-until-empty threshold | AS-1 |
| AF-113 | FR-2: Slider range 1 to 10 | The slider minimum is 1 and the maximum is 10 | AS-2, AS-4 |
| AF-113 | FR-3: Select any whole value 1 to 10 and save | Admin can select any whole value from 1 to 10 and save it | AS-3, AS-4 |
| AF-113 | FR-4: Reject values below 1 or above 10 | The system does not accept a threshold value below 1 or above 10 | AS-5, AS-6, AS-7 |
| AF-113 | FR-5: Flag devices using saved threshold | After saving, Branch Cash Level Status flags devices using the saved days-until-empty threshold | AS-8 |
| AF-113 | FR-6: Show saved value on reopen | Admin sees the saved threshold value when reopening the settings | AS-9 |
| AF-113 / `personas-and-roles.md` | FR-7: Admin-only access to Settings | Admin role context (Settings is admin-only) | AS-10 |
| Feature 10726 (out of scope) | FR-8: No effect on bill acceptor days-until-full or ATM Cash Level Status | Out-of-scope statement | AS-11 |

## Open Questions

1. **Default value:** What is the default days-until-empty threshold for Branch Cash Level Status before an admin saves a value? (`default-threshold-settings.md` was selected but its content was not supplied.)
2. **Flagging comparison:** Exactly when is a device flagged: projected days until empty less than or equal to the threshold, or strictly less than? Which device types and forecast basis (ATM `last_eod` versus TCR baseline) does Branch Cash Level Status evaluate?
3. **Relationship to "Branch Cash Level Status":** Is Branch Cash Level Status a Dashboard widget, a page, or a classification used elsewhere? Which surfaces change when the threshold changes?
4. **Settings location and navigation:** The exact route, page, and section title of the Branch Cash Level Status settings, and where in Settings the slider sits, are not specified.
5. **Slider display and copy:** The label, the display format of the selected value (for example "5 days"), helper text, unit wording, save and success confirmation copy, and out-of-range error message text are not specified.
6. **Save interaction model:** Is there an explicit Save button, or does the change save on release? Is there a reset-to-default or cancel action? Is a confirmation shown on success?
7. **Server-side rejection behavior:** How are out-of-range or non-integer values rejected via the API (error code, message), given the slider normally prevents them?
8. **API contract:** The endpoint(s), method(s), payload schema, and setting key for reading and saving the threshold are not specified. The Golden Repo config schema and settings write endpoints are Validate items; how this setting is represented in `schemas/config/product.v1.json` is unconfirmed.
9. **Scope of the setting:** Is the threshold one value per tenant (institution), or can it vary by region, branch, or device? The source describes a single threshold; per-scope overrides are not stated.
10. **Effect timing:** How quickly after saving must devices be re-flagged (immediately, within the next projection refresh, or at the next daily run)? Is there a measurable latency target?
11. **Non-admin visibility:** May Users or Service Providers see the saved threshold read-only anywhere, or is it fully hidden?
12. **Audit and notification:** Beyond the audit record of the configuration change, are there any user-facing notifications when the threshold changes?
13. **Accessibility target:** Is a specific accessibility standard (for example WCAG level) required for the slider?
14. **Platform context:** No user-selected application types or admitted job-settings classification were provided; confirm the delivery surface (web micro-frontend) and any mobile expectations.
15. **Existing implementation:** Is a days-until-empty threshold already present among the 16 default threshold settings? If so, does this feature replace its existing input control, and how are existing saved values migrated into the 1 to 10 range?

## Source References

- Feature ID 10726 (feature title, description, constraints, out-of-scope statement).
- User Story AF-113: "As an admin, I want to set the days-until-empty threshold for Branch Cash Level Status with a slider so that forecasting flags devices appropriately" (description and all six acceptance criteria).
- Golden Repo paths used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Admin/User/Service Provider access to Settings)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (configuration change auditing, security posture)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (decision D, principles P8, P9, P10, P11)
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (days-until-empty projection refresh)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing config schema, settings write use cases, projection job)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (UI copy and casing conventions)
- Golden Repo files listed as selected but whose content was not supplied and so are not relied on for any stated rule: `astra.yaml`, `00-governance/project-charter.md`, `00-governance/source-intake-status.md`, `01-business-product/business-context.md`, `01-business-product/business-rules.md`, `01-business-product/glossary.md`, `01-business-product/scope-and-boundaries.md`, `02-requirements/assumptions-dependencies-open-questions.md`, `02-requirements/default-threshold-settings.md`, `02-requirements/req-atm-cash-replenish-history.md`, `02-requirements/req-atm-usage.md`.