# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a service coordinator, I want to see the top 3 TCR devices with the longest current downtime in hours and minutes so that I can prioritise the devices that have been down longest (Feature 10697; User Story AF-84)

## Functional Acceptance Criteria

- [ ] [R1] The TCR device health widget lists at most 3 TCR devices.
- [ ] [R2] Listed devices are ordered from longest to shortest current downtime.
- [ ] [R3] When more than 3 TCR devices are in extended downtime, only the 3 with the longest current downtime are shown.
- [ ] [R4] Each listed device shows its current downtime formatted in hours and minutes.
- [ ] [R5] Non-TCR devices (ATMs, coin dispensers rolled into linked TCRs) never appear in the list.
- [ ] [R6] When no TCR devices are in extended downtime, the widget displays "No devices in extended downtime".
- [ ] [R7] The "No devices in extended downtime" message is not displayed when at least one TCR device is in extended downtime.
- [ ] [R8] Primary path (1–3 devices), alternate path (more than 3 devices, truncated to 3) and empty path (0 devices) each have observable behavior in the application.
- [ ] [R9] Current downtime is derived from open downtime episodes (`ended_at` NULL) in `health.downtime_episode` / `health.device_status_current`, per the Golden Repo freshness design, and not from a stored daily figure.
- [ ] [R10] The threshold that defines "extended downtime" is read from the configured settings and is not hard-coded. Its default value is an Open Question (see Notes) and must not be implemented as an assumption.

## UI Acceptance Criteria

- [ ] [R11] The list renders within the existing TCR device health dashboard widget (`/health` detail page, titled "TCR/TCD Maintenance Status").
- [ ] [R12] Each row presents the device identifier and its downtime as hours and minutes.
- [ ] [R13] The empty state shows the exact text "No devices in extended downtime", in sentence case with no terminal period, per the Prism naming and casing rules.
- [ ] [R14] Prism design-system components, tokens and naming conventions are used; no ad hoc styling is introduced.
- [ ] [R15] The empty state and the list state are mutually exclusive.
- [ ] [R16] Accessibility and responsive behavior follow existing Prism and dashboard widget conventions.
- [ ] [R17] The widget needs no per-user setup beyond its role-based and scope-based visibility.

## API and Integration Acceptance Criteria

- [ ] [R18] The widget data is served through a `ci-service` `api` unit endpoint that reads only through the scoped views (`acc.v_user_device_scope`). Endpoint path and response shape must be added to or confirmed against `ci-service-api.openapi.yaml` (Validate; the contract is not provided here and must not be invented).
- [ ] [R19] The page query joins the scope view bound to the caller's `user_id`, so it is fail-closed: a user with no scope rows receives no devices.
- [ ] [R20] Service Provider users see only devices whose model is in their serviced models.
- [ ] [R21] Admin and User roles are scoped to assigned branches/sites per the roles and access rules.
- [ ] [R22] The tenant is resolved from the token only; no client-supplied tenant header is trusted.
- [ ] [R23] The query filters on TCR device type only and includes no ATM or coin dispenser rows.
- [ ] [R24] Existing API contracts remain backward-compatible; any addition is additive.
- [ ] [R25] The response is checked against the API contract in the end-to-end suite.

## Business Logic and Data Acceptance Criteria

- [ ] [R26] Devices are ranked by current downtime duration, descending, with the top 3 selected.
- [ ] [R27] Current downtime is computed from the open downtime episode start to the evaluation time, using the controlled clock (`CI_CLOCK`) so tests can fix time.
- [ ] [R28] Downtime is displayed as whole hours and minutes. The rule for downtimes under 1 hour or over 24 hours (for example "0h 45m", "30h 5m") is not stated in the source; it must be confirmed (see Notes) and not implemented as an assumption.
- [ ] [R29] Tie-breaking among devices with equal downtime is not specified in the source and must be confirmed (see Notes).
- [ ] [R30] Downtime episodes closed approximately by the stale rule or by iQ delete handling are treated as the Golden Repo device-health design states (§8) and are not re-invented in this feature.
- [ ] [R31] Data freshness follows the configured feed tier; the widget shows or respects the `as_of` value where the page already surfaces it.
- [ ] [R32] Source-supported edge cases are covered: no TCRs in scope, TCRs present but none in extended downtime, and exactly 3 devices.

## Non-Functional Acceptance Criteria

- [ ] [R33] Role-based and scope-based access is enforced server-side (`acc.v_user_device_scope`), fail-closed, and verified by a test.
- [ ] [R34] Tenant isolation holds: tenant 1's token cannot read tenant 2's devices.
- [ ] [R35] No end-customer or personal data is read or displayed; only device and downtime data.
- [ ] [R36] Golden Repo terminology (TCR, TCD, extended downtime, Service Provider) is used consistently with `page-and-widget-catalog.md`.
- [ ] [R37] The implementation introduces no unrelated domain concepts and reuses existing `ci-service` modules rather than rebuilding Built items (`code-repo-baseline.md`).
- [ ] [R38] Monolith architecture is respected and no TDD artifacts are produced for this feature.
- [ ] [R39] Tests or verification steps cover the highest-risk behavior: ordering, top-3 truncation, TCR-only filtering, empty-state message toggle, role and tenant scope, and hours/minutes formatting. Use `dev/ci.sh` seed sets and the controlled clock.
- [ ] [R40] Unit tests are written for the ordering and formatting logic.
- [ ] [R41] Integration tests are written for the scoped query.
- [ ] [R42] End-to-end checks are written for the widget.

## Traceability

- [ ] [R43] Every implemented change maps back to AF-84's acceptance criteria and the Golden Repo `page-and-widget-catalog.md` (TCR device health widget, route `/health`, TCR devices only).
- [ ] [R44] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed).
- [ ] [R45] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed).
- [ ] [R46] Source references are cited: `cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence/integrations/freshness-options.md`, `automation-cash-intelligence/01-business-product/personas-and-roles.md`, `global/03-engineering-architecture/prism-naming-and-casing.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md` and `automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`.

## Assumptions

- [R47] (none)

## Notes

- [R48] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R49] Open Questions carried forward unanswered. None of these may be implemented as assumptions:
  - What default threshold defines "extended downtime" for the widget. The source references the configurable thresholds in Settings but this story does not state which setting or its default value.
  - Hours/minutes format details for durations under 1 hour or over 24 hours.
  - Tie-breaking order for devices with equal current downtime.
  - The exact `ci-service` API path and response shape for this widget (not present in the provided context).
- [R50] Mark an item complete only after verifying actual implementation code and behavior.