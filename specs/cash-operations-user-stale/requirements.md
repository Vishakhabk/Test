# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Stale-forecast alarm (Feature 10750; User Story AF-137)

## Functional Acceptance Criteria

- [ ] [R1] A stale-forecast alarm is raised for a device when that device's current run is older than `forecast_stale_days` (AF-137 AC1)
- [ ] [R2] No stale-forecast alarm is raised for a device whose current run is not older than `forecast_stale_days` (AF-137 AC2)
- [ ] [R3] Changing the value of `forecast_stale_days` changes which devices are evaluated as stale, with no code change (AF-137 AC3)
- [ ] [R4] Each device is evaluated against its own current run's age, never a fleet-wide or tenant-wide age (AF-137 AC4)
- [ ] [R5] Alarm raising and clearing follow the existing breach/alert lifecycle and rule evaluator (`services/common/.../rules/`) rather than a parallel mechanism
- [ ] [R6] Open Question: whether "older than" is strict (`>`) or inclusive (`>=`) at exactly `forecast_stale_days`, and how age is measured (calendar days vs elapsed time, and which timestamp of the current run) is not stated in the source; do not implement it as an assumption (see Open Questions in `assumptions-dependencies-open-questions.md`)
- [ ] [R7] Open Question: whether the alarm resolves automatically when a newer run becomes current, and whether it re-raises or reminds while still stale, is not stated; do not implement it as an assumption

## UI Acceptance Criteria

- [ ] [R8] Where the stale-forecast alarm is surfaced on an existing page (for example Cash Order Management or the Dashboard), it is shown per device and uses the application's existing alarm/alert presentation
- [ ] [R9] Alarm labels, messages and headings use sentence case per Prism naming and casing guidance (`global/03-engineering-architecture/prism-naming-and-casing.md`); no terminal period on single-phrase labels, numerals for counts
- [ ] [R10] Any user-facing message about a stale forecast states how to resolve it, not only that it is invalid
- [ ] [R11] Open Question: which page(s) or widget(s) display the stale-forecast alarm and its wording are not specified in AF-137; do not invent new screens or placement as an assumption

## API and Integration Acceptance Criteria

- [ ] [R12] Any exposure of the alarm state through ci-service follows the existing contract in `ci-service-api.openapi.yaml`; no new endpoint is added without the contract being changed first
- [ ] [R13] Alarm and device data reads use the existing scoped queries and scope views (`acc_v_user_device_scope`), so a user sees alarms only for devices in their scope and fail-closed behavior is preserved
- [ ] [R14] Existing API and database contracts remain backward-compatible
- [ ] [R15] Open Question: whether the alarm is exposed through a new or existing API response, and its response shape, is not stated; do not implement it as an assumption

## Business Logic and Data Acceptance Criteria

- [ ] [R16] `forecast_stale_days` is read as a configuration value through the configuration interface (`ConfigSource`) and validated against `schemas/config/product.v1.json`; it is not hard-coded
- [ ] [R17] The age of each device's current forecast run is derived from stored run/vintage data for that device (`fcst.*`), keeping forecast run history intact
- [ ] [R18] Evaluation runs inside the existing rule evaluator and jobs flow (rule sweep and `rule_eval` queue items), one device per transaction, with age compared in the tenant's configured time zone where relevant
- [ ] [R19] Alarm state is persisted using the existing breach model (`ops.breach` / rule-state tables) and a change to `forecast_stale_days` triggers re-evaluation of affected devices, since derived rule state is refreshed on configuration changes
- [ ] [R20] Alarm raise and clear actions are audited through `AuditWriter` with the existing audit hash chain preserved
- [ ] [R21] Open Question: the default value and valid range of `forecast_stale_days` is not confirmed here; take it from `default-threshold-settings.md` and the config schema, and do not invent a default
- [ ] [R22] Open Question: how devices with no current run (never forecast, or forecast failed) are treated is not stated; do not implement as an assumption
- [ ] [R23] Open Question: whether the stale-forecast alarm is a new rule type in the exclusive-rule/assignment model or a system-level check is not stated; do not implement as an assumption
- [ ] [R24] Open Question: whether the alarm triggers email alerts to rule recipients is not stated; do not implement as an assumption

## Non-Functional Acceptance Criteria

- [ ] [R25] Tenant isolation holds: evaluation and alarm data are read and written only in the tenant's own database, and `tenant_id` leads every key
- [ ] [R26] No end-customer personal data is read, stored or logged by this feature; logs carry only the user id and correlation id
- [ ] [R27] The monolith architecture is respected: the feature lives inside the existing ci-service `jobs`/`api` units and shared modules, with no new service
- [ ] [R28] Golden Repo terminology (device, current run, forecast vintage, breach, alert) and the P11 rule (derived state refreshed on any input change, including configuration changes) are applied
- [ ] [R29] The implementation does not introduce an unrelated domain
- [ ] [R30] The re-evaluation cost for a fleet-wide `forecast_stale_days` change is bounded and does not block other jobs (jobs lease and epoch fencing preserved)
- [ ] [R31] Tests cover the highest-risk behavior: stale vs not stale, the boundary at the threshold, threshold change effect, per-device independence, and tenant/scope isolation, using the harness (`dev/ci.sh`, seed sets) and synthetic data only

## Traceability

- [ ] [R32] Every implemented change maps back to AF-137 acceptance criteria, the feature description, or the cited Golden Repo references
- [ ] [R33] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R34] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R35] Source References cited in the implementation include: `cash-intelligence-golden-repo/astra.yaml`, `automation-cash-intelligence/02-requirements/default-threshold-settings.md`, `automation-cash-intelligence/01-business-product/business-rules.md`, `automation-cash-intelligence/01-business-product/glossary.md`, `automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`, `cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence/architecture/extension-points.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`

## Assumptions

- [R36] (none)

## Notes

- [R37] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R38] Mark an item complete only after verifying actual implementation code and behavior.
- [R39] Extend the Built or Partial modules named in `code-repo-baseline.md` (rule evaluator, jobs unit, configuration interface, forecasting tables) rather than re-planning them; tests use the harness and synthetic seed data only.