# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As an admin, I want to set the bill acceptor days-until-full threshold with a slider so that ATMs filling soon are flagged at the level I choose (Feature 10727; User Story AF-114)

## Functional Acceptance Criteria

- [ ] [R1] Settings shows a slider control for the bill acceptor days-until-full threshold to an admin
- [ ] [R2] The slider minimum is 1 and the maximum is 10, and the admin can select any whole value from 1 to 10
- [ ] [R3] The admin can save the selected value as the bill acceptor days-until-full threshold
- [ ] [R4] A value below 1 or above 10 is not accepted (rejected on save; the saved threshold is unchanged)
- [ ] [R5] After saving, ATMs whose bill acceptor is projected to fill within the saved number of days are flagged
- [ ] [R6] Reopening Settings shows the previously saved threshold value on the slider
- [ ] [R7] Primary path (select a value and save), alternate path (re-save a different value), and failure path (out-of-range or failed save) are each exercised and verified against actual behavior

## UI Acceptance Criteria

- [ ] [R8] The slider appears only in the admin-accessible Settings section; the User and Service Provider roles cannot reach it (Source: `personas-and-roles.md` role access rules)
- [ ] [R9] The current value is visible while the slider is moved and after save, and a failed save shows a message that says how to fix the problem
- [ ] [R10] The slider is operable by keyboard and exposes its label, min, max and current value to assistive technology
- [ ] [R11] Labels, helper text and messages follow Prism sentence-case rules: no trailing colons, no terminal period on single-phrase labels, numerals for counts (Source: `prism-naming-and-casing.md`)
- [ ] [R12] The slider uses the Prism 2.0 component and token conventions already used by the frontend skeleton; no ad hoc styling (Source: `code-repo-baseline.md`, `prism-naming-and-casing.md`)
- [ ] [R13] The control follows the existing Settings page layout once that page exists; this story does not create unrelated Settings controls

## API and Integration Acceptance Criteria

- [ ] [R14] The threshold is written and read through the platform configuration path: CI owns the configuration shape, and the Platform Config Service stores it (Source: `architecture-overview.md` decision D)
- [ ] [R15] The setting is declared in `schemas/config/product.v1.json` with type integer, range 1 to 10 and a default, and the range is enforced by that schema (Source: `code-repo-baseline.md` config schema row)
- [ ] [R16] The exact setting key, default value, and API operation (path, verb, request and response shape) are taken from `ci-service-api.openapi.yaml` where defined; if the contract defines none, they are not invented (see Open Questions below)
- [ ] [R17] The setting is read and written through CI's `ConfigSource` interface (local file adapter in development), with no direct dependency on the unbuilt Crossroads services SDK adapter (Source: `code-repo-baseline.md`, TM-06, Q62)
- [ ] [R18] Write access is limited to the Admin role; non-admin callers are refused and tenant scoping comes from the token, not the request (Source: `personas-and-roles.md`, `identity-and-access` rules referenced in `architecture-overview.md` P9)
- [ ] [R19] The change is audited, and a threshold change is recorded as `CONFIG_CHANGED` with actor and diff by the Platform Config Service (Source: `audit-and-security.md`)
- [ ] [R20] Existing API contracts remain backward-compatible; any endpoint response checked against the API contract in the end-to-end suite (Source: `code-repo-baseline.md` test lanes)

## Business Logic and Data Acceptance Criteria

- [ ] [R21] Bill acceptor flagging uses the saved days-until-full threshold as its comparison value, with no hard-coded value in the evaluation path
- [ ] [R22] An ATM is flagged when its bill acceptor projected days-until-full is within the saved number of days (comparison boundary: see Open Questions)
- [ ] [R23] Days-until-full is read from the existing device projection (`cash.device_projection`, produced by the projection job); this story does not change how days-until-full is calculated (Source: `freshness-options.md`, `code-repo-baseline.md` projection job)
- [ ] [R24] Flagging is re-evaluated when the threshold changes, because derived values refresh on any input change including configuration changes (Source: `architecture-overview.md` P11)
- [ ] [R25] The days-until-empty threshold used for Branch Cash Level Status and ATM Cash Level Status flagging is not changed by this story (explicitly out of scope)
- [ ] [R26] Per-tenant isolation holds: one tenant's threshold never affects another tenant's flagging (Source: `architecture-overview.md` decision H, P5)
- [ ] [R27] A save that fails validation or storage leaves the previous threshold in effect and does not change flagging

## Non-Functional Acceptance Criteria

- [ ] [R28] Security: only an authenticated admin of the tenant can change the setting; the Service Provider role never sees Settings (Source: `personas-and-roles.md`)
- [ ] [R29] Reliability: if the configuration store is unavailable, the last good value stays in effect and the failure is reported to the admin (the local adapter keeps the last good version per `code-repo-baseline.md`)
- [ ] [R30] The setting stores a number only; it adds no staff or end-customer personal data (Source: `audit-and-security.md`, P10)
- [ ] [R31] The implementation reuses the existing Settings, configuration and flagging code listed as Built in `code-repo-baseline.md` and does not re-plan it
- [ ] [R32] No unrelated domain concepts are introduced (no forecasting, vault or TCR health changes)
- [ ] [R33] Tests cover the highest-risk behavior: bounds (0, 1, 10, 11), save then reopen persists the value, flagging changes after a threshold change, a non-admin write is refused, and cross-tenant isolation (developer lanes: unit, integration, API end to end)
- [ ] [R34] Test data is synthetic only (Source: `harness-intent.md`)

## Traceability

- [ ] [R35] Every implemented change maps back to a User Story AF-114 acceptance criterion or to a cited Golden Repo rule
- [ ] [R36] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R37] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R38] Source References used: `ci-service-api.openapi.yaml`, `architecture-overview.md`, `audit-and-security.md`, `code-repo-baseline.md`, `personas-and-roles.md`, `page-and-widget-catalog.md`, `freshness-options.md`, `prism-naming-and-casing.md`, `harness-intent.md`, `ddl-deviations.md`

## Open Questions (do not implement as assumptions)

- [R39] **OQ-1 (non-blocking)**: Default value of the bill acceptor days-until-full threshold is not stated in the story or the supplied Golden Repo excerpts. Check `default-threshold-settings.md` and the OpenAPI contract; if the default remains absent, record the decision in `assumptions.md`.
- [R40] **OQ-2 (non-blocking)**: Whether the flag condition is "less than" or "less than or equal to" the threshold at the boundary day is not stated.
- [R41] **OQ-3 (non-blocking)**: The Settings route and the existing Settings page layout are not defined in the supplied sources (no route stated for Settings in `page-and-widget-catalog.md`).
- [R42] **OQ-4 (non-blocking)**: The exact setting key, the endpoint that reads and writes it, and its place in the configuration document are not stated in the supplied excerpt of `ci-service-api.openapi.yaml`.
- [R43] **OQ-5 (non-blocking)**: Whether the saved threshold applies tenant-wide only, or can vary by region, branch or device, is not stated; the story reads as a single tenant-wide setting.

## Assumptions

- [R44] (none)

## Notes

- [R45] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R46] Mark an item complete only after verifying actual implementation code and behavior.
- [R47] This story is the days-until-full (bill acceptor) threshold; the days-until-empty threshold for Branch Cash Level Status and ATM Cash Level Status flagging is out of scope.