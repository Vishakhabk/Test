# Feature: As a cash operations user, I want a device's denomination split replaced when a newer run of the selected model succeeds so that the split never disappears or goes stale
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence shows cash operations users a per-device denomination split taken from forecast runs of the selected model. The forecast is stored per device in `device_forecast_denom_current`. New runs of the selected model are produced over time for each device, and the current split must follow the latest successful run.

This feature specifies the overwrite behavior: when a newer run of the selected model succeeds for a device, that device's rows in `device_forecast_denom_current` are replaced with the newer run's denomination rows. The replacement must leave no period in which the device has no split, and a device keeps its existing rows until its newer run has succeeded. A successful run for one device must not alter any other device's rows.

The expected outcome is a denomination split that never disappears and never lags the latest successful run.

## Scope

**In scope**
- Detecting that a newer run of the selected model has succeeded for a device.
- Overwriting that device's `device_forecast_denom_current` rows with the newer run's denomination rows.
- Retaining the device's existing current rows until its newer run has succeeded.
- Isolating the overwrite to the one device (other devices' rows are unchanged).

**Out of scope** (not supported by the source)
- How runs are produced, scheduled, or how the "selected model" is chosen.
- Presentation of the denomination split on any page.
- Handling of failed runs beyond the requirement that existing rows are retained.
- Historical retention of superseded splits (the stories only require the current rows to match the newer run).
- Product delivery timelines or sprint calendars; TDD test artifacts.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: not stated in the job settings; the heuristic hint is "unknown" and is not treated as evidence. See Open Questions.
- The Golden Repo describes Cash Intelligence as two Kotlin units (`api`, `jobs`) of one `ci-service` image, with the maintenance steps run from the same image, plus `ci-ingest`. Jobs run on job leases with an epoch fence (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). This is engineering guidance only (see Applicable Engineering Guidance).

## Actors and Permissions

| Actor | Role in this feature |
|---|---|
| Cash operations user | Beneficiary: relies on a denomination split that is present and current. Not stated to perform any action that triggers the overwrite. |
| System | Detects the successful newer run and performs the overwrite. |

Permissions: the sources do not state who may trigger or view the overwrite. Existing tenant and device-scope rules apply to reads of device data (every page query joins the caller's scope views and fails closed; `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`). Whether any role-specific permission applies to this behavior is an Open Question.

## Feature Development Intent

This is feature-development work to build behavior that does not yet exist: keeping each device's current denomination split synchronized with its latest successful run of the selected model. The delivered outcome is that, for every device, `device_forecast_denom_current` always holds either the prior split (while no newer run has succeeded) or the newer run's split (after it has succeeded), never an empty or partially replaced state.

Per the code baseline, Cash Intelligence already has a Partial TCR baseline forecast job and forecast storage in the `fcst_` table area (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). The work extends that existing code and does not re-plan it.

## UI Design & Interaction Contract

The user story defines no screens, layouts, copy, or interaction behavior. No UI requirements are specified here. Any display of the denomination split on a page is outside this feature's source.

Where a future UI surfaces the split, the Prism sentence-case rule (labels, messages, and buttons in sentence case; names in Title Case) applies (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). This is non-normative guidance.

## API Contract

The user story defines no API operations. The behavior described is a system-side data update, not a request/response contract.

- No endpoints, request or response schemas, error codes, or idempotency rules are supported by the source, and none are invented.
- The existing `/inventory/summary`, `/session`, and `/session/tenants` endpoints are unrelated to this feature (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).
- Whether an API or job entry point triggers the overwrite is an Open Question.

## Business Logic & Rules

- **BR-1 Trigger.** A newer run of the selected model that succeeds for a device triggers replacement of that device's current denomination rows.
- **BR-2 Replacement content.** After the overwrite, the device's `device_forecast_denom_current` rows match the newer run's denomination rows.
- **BR-3 No gap.** There is no moment at which the device's denomination split is missing while the overwrite is applied.
- **BR-4 Retention until success.** While no newer run has succeeded for a device, the device keeps its existing current denomination rows. The source does not define a failed or in-progress run beyond this retention rule.
- **BR-5 Device isolation.** A successful run for one device does not change any other device's `device_forecast_denom_current` rows.
- **BR-6 "Newer" and "selected model".** The source uses both terms without defining how "newer" is determined or how the selected model is identified. The Golden Repo notes that forecasting is pluggable, with a model registry and `model_selection` (`cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md`). The exact comparison rule is an Open Question.

## Data Model & Validation

- **Entity:** `device_forecast_denom_current`, holding the device's current denomination split rows. Its columns are not specified in the source.
- **Per-device unit of change:** all rows for one device are replaced together as one unit, to satisfy BR-3 and BR-5.
- **Validation:** after an overwrite, the set of rows for the device must equal the set of rows from the newer run. No other validation, field, or constraint is specified.

Golden Repo context (non-normative): Cash Intelligence is a MySQL 8 InnoDB store with one database per tenant, `tenant_id` leading primary keys, and the `fcst` area holding forecasts with model registry and run vintages. Current-state tables are versioned through history tables (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`). Whether `device_forecast_denom_current` is versioned, keyed by device, or follows these patterns is not stated; see Open Questions.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | When a newer run of the selected model succeeds for a device, the system shall overwrite that device's `device_forecast_denom_current` rows with the newer run's denomination rows. | US AF-135; AC 1 |
| FR-2 | After the overwrite, the device's `device_forecast_denom_current` rows shall match the newer run's denomination rows. | US AF-135; AC 1 |
| FR-3 | The overwrite shall not leave the device without a denomination split at any point while it is applied. | US AF-135; AC 2 |
| FR-4 | While no newer run has succeeded for a device, the system shall retain that device's existing current denomination rows. | US AF-135; AC 3 |
| FR-5 | A successful run for one device shall not modify the `device_forecast_denom_current` rows of any other device. | US AF-135; AC 4 |
| FR-6 | The system shall detect that a newer run of the selected model has succeeded for a device. | US AF-135 (Key functionality) |

## Non-Functional Requirements

The source states no performance, accessibility, reliability, security, or observability targets for this feature. The following are derived directly from the acceptance criteria and are not new commitments:

- **Consistency:** a reader of `device_forecast_denom_current` never observes a device with no rows during an overwrite (FR-3). The mechanism that guarantees this is not specified.
- **Isolation:** the overwrite is scoped to one device (FR-5).

Applicable platform standards are listed under Applicable Engineering Guidance. Throughput, latency, and observability targets are Open Questions.

## Applicable Engineering Guidance

The following Golden Repo items are non-normative engineering guidance only. They are not requirements of this feature.

- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: the audit approach (append-only log; admin writes audited; application logs carry correlation ids). Whether this overwrite is audited is not stated by the source.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md`: forecasting is pluggable (`fcst.model`, `model_selection`), and CI stores all forecasts with history.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: the TCR baseline forecast job and the `fcst_` tables already exist and must be extended and not re-planned. Jobs run on job leases with an epoch fence; each unit of work is one device per transaction in the rule evaluator.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: decisions E (forecasting is pluggable; CI stores all forecasts with history), G (no made-up data), and P5/P6 (`tenant_id` on every row; idempotent, source-keyed ingestion).

## Acceptance Scenarios

**Scenario 1: Newer successful run replaces the split**
- Given a device whose current denomination split came from an earlier run
- When a newer run of the selected model succeeds for that device
- Then the device's `device_forecast_denom_current` rows match the newer run's denomination rows

**Scenario 2: No gap during overwrite**
- Given a device with an existing denomination split
- When the overwrite from a newer successful run is applied
- Then at no point is the device's denomination split missing

**Scenario 3: Existing rows kept before a newer run succeeds**
- Given a device with existing current denomination rows
- When no newer run of the selected model has succeeded for that device
- Then the device keeps its existing `device_forecast_denom_current` rows unchanged

**Scenario 4: Other devices are unaffected**
- Given devices A and B each with current denomination rows
- When a newer run of the selected model succeeds for device A only
- Then device A's rows are replaced and device B's `device_forecast_denom_current` rows are unchanged

**Scenario 5: Run not successful (failure path)**
- Given a device with existing current denomination rows
- When a run for that device does not succeed
- Then the device's existing `device_forecast_denom_current` rows are retained (per AC 3; no further failure behavior is specified)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-135 | FR-1, FR-2: overwrite device rows with newer run's rows | After a newer run succeeds, the device's `device_forecast_denom_current` rows match the newer run's rows | Scenario 1 |
| US AF-135 | FR-3: no gap during overwrite | No period in which the device's split is missing | Scenario 2 |
| US AF-135 | FR-4: retain existing rows until newer run succeeds | Device keeps existing current rows while no newer run has succeeded | Scenarios 3, 5 |
| US AF-135 | FR-5: isolate to one device | A successful run for one device does not change other devices' rows | Scenario 4 |
| US AF-135 (Key functionality) | FR-6: detect successful newer run | Implied by the trigger of AC 1 | Scenario 1 |
| Feature 10748 | Goal: split never disappears or goes stale | AC 1–4 collectively | Scenarios 1–5 |

## Open Questions

1. **Application type:** the job settings do not state the user-selected application types; none is assumed.
2. **"Newer run" definition:** how is a run determined to be newer (run timestamp, run identifier, source watermark)?
3. **"Selected model" scope:** how is the selected model identified per device or per tenant (the Golden Repo mentions `model_selection`), and what happens to a device's rows if the selected model changes?
4. **Run success criteria:** what constitutes a "successful" run, and how is a failed, partial, or in-progress run distinguished?
5. **Trigger mechanism:** is the overwrite triggered by a job, an event on run completion, or a poll? The Golden Repo baseline lists a partial TCR baseline forecast job; is that the intended host?
6. **Atomicity mechanism:** the source requires no gap but not how; is the replacement a single transaction, a swap, or another approach?
7. **Table structure:** the columns, keys, and versioning of `device_forecast_denom_current`, and whether replaced rows must be kept in a `_hist` table.
8. **Device types:** do ATMs (forecasts from Cash Optimizer) and TCRs (baseline computed by CI) both fall under this behavior, and how are coin dispensers rolled into linked TCRs handled?
9. **Empty or degenerate runs:** what happens when a successful newer run contains zero denomination rows, or fewer denominations than the existing split?
10. **Concurrency:** behavior when two newer runs succeed for the same device close together or concurrently.
11. **Audit and observability:** is each overwrite audited, logged, or surfaced (for example, a freshness `as_of` label)?
12. **Permissions:** are any roles specifically permitted or restricted for viewing or triggering this behavior?
13. **Non-functional targets:** latency or freshness targets for how soon after a run succeeds the split must be replaced.

## Source References

- Feature ID: 10748 — "As a cash operations user, I want a device's denomination split replaced when a newer run of the selected model succeeds so that the split never disappears or goes stale".
- User Story: AF-135 (State: New), including its four acceptance criteria and its Key Functionality list.
- Golden Repo files used (all under `cash-intelligence-golden-repo/`):
  - `cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence/architecture/extension-points.md`
  - `cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence/integrations/freshness-options.md`
  - `automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `global/03-engineering-architecture/prism-naming-and-casing.md`
- Business Requirements Document: no BRD references were included in the SOURCE CONTEXT.