# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want a device's denomination split replaced when a newer run of the selected model succeeds so that the split never disappears or goes stale (Feature 10748; US AF-135)

## Functional Acceptance Criteria

- [ ] [R1] After a newer run of the selected model succeeds for a device, that device's `device_forecast_denom_current` rows match the newer run's denomination rows exactly (same denominations and counts, no leftover rows from the previous run)
- [ ] [R2] A successful newer run of the selected model for a device is detected as the trigger for the overwrite; runs of other (non-selected) models do not trigger it
- [ ] [R3] A run that has not succeeded (failed, partial or still running) never causes any change to the device's existing current rows
- [ ] [R4] While a newer run has not succeeded for a device, that device keeps its existing current denomination rows unchanged
- [ ] [R5] The device has no gap in which its denomination split is missing while the overwrite is applied (readers see either the full old set or the full new set, never an empty or partial set)
- [ ] [R6] A successful run for one device does not change the `device_forecast_denom_current` rows of any other device
- [ ] [R7] A run that is not newer than the run already reflected in the current rows does not replace them (verified for an older run and for a replay of the same run)
- [ ] [R8] Re-processing the same successful run is idempotent: the resulting current rows are identical after the second application

## UI Acceptance Criteria

- [ ] [R9] Any page or widget that displays a device's denomination split reads from `device_forecast_denom_current` and shows the newer run's split after the overwrite, without showing an empty state during the overwrite
- [ ] [R10] No new screens are introduced by this feature unless a source-supported display requirement is identified (none is stated in the source)
- [ ] [R11] Any denomination labels displayed follow the existing Prism naming and casing conventions (sentence case for labels and messages, Title Case for names) per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R12] Any "as of" or freshness label shown with the split reflects the newer run's time after the overwrite, consistent with the "as of" convention in `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`

## API and Integration Acceptance Criteria

- [ ] [R13] The overwrite consumes the forecast run records and denomination rows produced for the selected model (`fcst.model` / `model_selection` run vintages) and does not require changes to the source systems
- [ ] [R14] No new API endpoint is added by this feature; any existing endpoint that returns a device's denomination split continues to return `device_forecast_denom_current` content with its current contract unchanged (backward-compatible)
- [ ] [R15] Concrete table, column and job/queue names beyond `device_forecast_denom_current` are taken from the existing DDL in the code repository (`db/tenant/`); where the DDL does not define them, they are marked Validate and not invented
- [ ] [R16] The overwrite runs inside the tenant's own database only; no cross-tenant read or write occurs
- [ ] [R17] Where the overwrite is run by a ci-service job, it follows the existing job pattern (job lease with epoch fence, one device per transaction, per-unit database login) described in `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- [ ] [R18] If the overwrite affects data shown to open sessions, the change notification mechanism (change signal / server-sent events scoped to touched devices) is used rather than adding a new mechanism, per `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`

## Business Logic and Data Acceptance Criteria

- [ ] [R19] "Current" means the denomination rows of the latest successful run of the selected model for that device; the selection of the model comes from the existing model selection, not from a new rule
- [ ] [R20] "Newer" is determined by an unambiguous, deterministic comparison of run vintages for the same device and selected model (exact comparison key must be taken from the existing forecast run schema; if not stated there, it is an Open Question and not an assumption)
- [ ] [R21] The replacement of a device's rows (delete old rows, insert new rows) is atomic: one transaction per device, committed or rolled back as a whole
- [ ] [R22] On failure during the overwrite, the transaction rolls back and the device's previous current rows remain intact; the failure is logged with a correlation id and the device is retried by the next run
- [ ] [R23] Denomination detail keeps counts as truth with amounts derived (persisted computed columns), exact `DECIMAL(19,4)` money, and `tenant_id` leading every key, per P4/P5 of `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- [ ] [R24] If the newer run contains no denomination rows for a device, the behavior (retain previous rows vs. clear) is not decided here: it is Open Question OQ-1 below and must not be implemented as an assumption
- [ ] [R25] Concurrent runs for the same device are serialized so two overwrites cannot interleave and leave a mixed set of rows (locking approach follows the existing lock-order convention in `services/common`)
- [ ] [R26] The versioned-history pattern is respected: if `device_forecast_denom_current` has a `_hist` table and trigger in the existing DDL, the previous rows are preserved there on overwrite; otherwise no history table is added without a source requirement

## Non-Functional Acceptance Criteria

- [ ] [R27] Reader queries against `device_forecast_denom_current` still pass through the user scope views (fail-closed scope by `user_id`); the overwrite does not bypass or widen scope
- [ ] [R28] The overwrite job uses only the grants of its own unit login (no DROP/TRUNCATE; `tests/db/expected_grants.txt` stays satisfied, and any new grant is added to `V1_85__grants.sql` and the expected-grants file)
- [ ] [R29] The overwrite is auditable: a change to the current split is attributable to a run id (system actor), and any write that falls under the audit rules is recorded through the existing `AuditWriter`; whether a system overwrite requires an `audit_log` row is Open Question OQ-2
- [ ] [R30] The overwrite does not ingest or store any end-customer personal data, card data or free-text source fields (P10, `audit-and-security.md`)
- [ ] [R31] The overwrite completes per device within the existing per-device job timing expectations and does not hold locks across devices (performance target not stated in source: Validate)
- [ ] [R32] Golden Repo terminology and rules are applied: tenant, device, business date, `as_of` labelling, counts-as-truth, and the "no made-up data" rule (a value with no source stays NULL with a reason, never imputed)
- [ ] [R33] The implementation does not introduce an unrelated domain (no TDD test artifacts, no delivery timelines, no new product features beyond the overwrite behavior)
- [ ] [R34] Integration tests against a seeded tenant database cover: successful overwrite, no-gap read during overwrite, no change on failed/older/non-selected-model run, other devices untouched, idempotent replay, rollback on error, and cross-tenant isolation
- [ ] [R35] Any DDL change follows the Flyway changeset convention in `db/tenant/` and is recorded in `ddl-deviations.md` if it departs from the design sections

## Traceability

- [ ] [R36] Every implemented change maps back to an AF-135 acceptance criterion or to a Golden Repo rule cited in Source References
- [ ] [R37] Acceptance criterion 1 (rows match newer run) maps to the overwrite and its integration test
- [ ] [R38] Acceptance criterion 2 (no gap) maps to the atomic transaction and a concurrent-read test
- [ ] [R39] Acceptance criterion 3 (existing rows kept until success) maps to the failed/unsuccessful-run test
- [ ] [R40] Acceptance criterion 4 (other devices unchanged) maps to the multi-device isolation test
- [ ] [R41] Source References used: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R42] Every non-blocking Open Question that was implemented has a recorded decision and one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R43] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R44] OQ-1: What happens when a newer successful run contains zero denomination rows for a device (keep the previous rows or clear them)? Not specified in AF-135 or the Golden Repo; must not be implemented as an assumption
- [ ] [R45] OQ-2: Does a system-initiated overwrite of `device_forecast_denom_current` require an `audit_log` entry? The source defines audit for admin writes and a few system events but is silent on forecast overwrites; must not be implemented as an assumption
- [ ] [R46] OQ-3: What defines "newer" and "selected model" in the schema (run timestamp, run id, or `as_of`), and where does the trigger run (a ci-service job vs. the forecast load)? The source states the behavior but not the mechanism; take it from the existing schema or raise it, do not invent it

## Assumptions

- [R47] (none)

## Notes

- [R48] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R49] Mark an item complete only after verifying actual implementation code and behavior.
- [R50] Extend the existing modules listed in `code-repo-baseline.md` rather than planning them again; name the existing module or path in any story that touches it.