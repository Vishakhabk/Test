# Feature: As an admin, I want the current denomination split rebuilt when the selected model changes so that it reflects the newly selected model's run
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

When an admin changes the selected forecast model for a device family, the "current" denomination split (held in `device_forecast_denom_current`) must be rebuilt so it reflects the denomination rows of the newly selected model's run. Without this, the dashboard and forecast pages could continue to show a denomination split from the previously selected model, which would be inconsistent with the model the admin has chosen.

The expected outcome is that, after a model-selection change, the current denomination split matches the newly selected model's run, no rows from the previous model's run remain current, and, while a family has only one model, the newest run is treated as the selected model's run.

The source places model-selection changes in the second release (R2). In the first release (R1) there is one model per family, so the newest run is the selected model's run. This spec defines behavior for both situations as stated in the user story.

## Scope

**In scope**
- Triggering a rebuild of `device_forecast_denom_current` when a model-selection change is made.
- Rebuilding the rows from the newly selected model's run.
- Removing denomination rows of the previously selected model's run from the current set as part of the rebuild.
- Using the newest run as the selected model's run for any family that has only one model.

**Out of scope**
- Creating forecast runs, training or computing forecasts, and the forecast models themselves (pluggable model registry is described in the architecture overview; its contents are not specified here).
- The admin user interface for choosing a model, and the API operation that records a model selection (no source defines either; see Open Questions).
- Changes to the denomination split of historical (non-current) runs, which are retained as vintages (see Business Logic & Rules).
- Cash Order Management or any other page's presentation of the split.
- R3 vault/drawer positions and Check21.

## Application Type & Platform Context

- User-selected architecture style: **monolith** (job setting; configuration only).
- User-selected application types: not provided in the job settings. The architecture guidance describes a web analytics product with `api` and `jobs` deployment units sharing one tenant database (`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`); whether this rebuild runs in the `api` unit or the `jobs` unit is an Open Question.
- Data store: MySQL 8, one database per tenant, `tenant_id` on every row, with logical areas implemented as table-name prefixes (`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`; non-normative engineering guidance, see Applicable Engineering Guidance).
- Delivery order: model-selection changes arrive in R2; R1 operates with one model per family (feature description, AF-136).

## Actors and Permissions

| Actor | Role in this feature | Source |
|---|---|---|
| Admin | Makes the model-selection change that triggers the rebuild | AF-136 ("As an admin"); role definition in `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Admin has access to the Admin section including Settings) |
| System | Performs the rebuild of `device_forecast_denom_current` in response to the change | AF-136 key functionality ("Trigger a rebuild") |

- Only an Admin initiates the model-selection change. Whether the change is made under Settings or in another Admin-section screen is not stated (see Open Questions).
- Users and Service Providers do not initiate the change; they only see the resulting split where forecast pages display it. Their scoping rules (branch/site assignment, serviced models) are unaffected by this feature.

## Feature Development Intent

The selected model determines which run is a device's current run. The current denomination split must therefore be derived from that run. This is feature-development work: build the behavior that, on every model-selection change, regenerates the current denomination split from the newly selected model's run, and guarantees that rows from the prior selection are no longer held as current. It must also behave correctly in R1 conditions, where each family has a single model and the newest run is the selected model's run.

Delivered outcome: after any model-selection change, `device_forecast_denom_current` is consistent with the newly selected model's run.

## UI Design & Interaction Contract

No screens, controls, copy, validation messages, or accessibility behaviors are specified for this feature in the source. The user story describes only the data outcome of a model-selection change. No UI is defined by this spec.

If any admin-facing confirmation, progress, or error messaging is added elsewhere, it would need to follow the casing rules in `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence case for labels, messages and buttons; errors say how to fix the problem). This is guidance only; no message is required by this feature.

## API Contract

The source does not define any endpoint, request, response, or error shape for recording a model selection or triggering the rebuild. No API operation is specified by this spec. See Open Questions for the gaps that must be resolved before implementation.

Constraint carried from the architecture guidance: any state-changing admin write is recorded in the audit log with before/after detail in its own transaction (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`). Whether the model-selection change and this rebuild must be audited as separate entries is an Open Question.

## Business Logic & Rules

1. **Trigger.** A model-selection change made by an admin triggers a rebuild of `device_forecast_denom_current` (AF-136, key functionality).
2. **Source of rebuilt rows.** The rebuilt rows come from the newly selected model's run. The selected model determines which run is a device's current run.
3. **Replacement semantics.** After the rebuild, denomination rows from the previously selected model's run are no longer held as current (AC 2).
4. **Single-model families.** Where a family has only one model, the rebuild uses the newest run as the selected model's run (AC 3). This is the R1 condition, where there is one model per family.
5. **Release boundary.** Model-selection changes are made in R2; in R1 no selection change occurs, and the newest run is the selected model's run (AF-136 context).
6. **Run history is retained.** Forecasts are stored as run vintages with history (architecture decision E: "CI stores all forecasts with history"; model registry plus `model_selection`). The rebuild changes which run's denomination rows are held as *current*; it does not delete the previously selected model's run itself. This follows the cited decision and is non-normative guidance; confirm in Open Questions whether prior-run denomination rows must remain queryable.
7. **Atomicity expectation.** A reader must not observe a mixture of rows from two different models' runs as the current split for a device; see Non-Functional Requirements and Open Questions for the mechanism, which is not stated in the source.

## Data Model & Validation

Source-supported structures only:

- `device_forecast_denom_current`: holds the current denomination rows per device, derived from the selected model's run. Its columns are **not** specified in the source or Golden Repo excerpts provided; column definitions are an Open Question.
- Model selection: the architecture guidance names `fcst.model` and `model_selection` as the registry and selection structures (`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`, decision E; `.../architecture/extension-points.md`, "R2 AI forecasting" row). Their exact shape is not provided here.
- Run vintage: forecasts are stored per run with history (decision E). A run's identifier and the notion of "newest run" are required by AC 3; the ordering key that defines "newest" (for example run timestamp) is not stated and is an Open Question.

Validation rules supported by the source:
- Every row held as current in `device_forecast_denom_current` for a device must belong to that device's selected model's run (AC 1, AC 2).
- No current row may belong to a previously selected model's run after the rebuild (AC 2).
- Where a family has a single model, current rows must belong to the newest run of that model (AC 3).

Tenant guidance (non-normative): data is held in one database per tenant with `tenant_id` on every row; the rebuild must operate within the tenant's own database.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | When a model-selection change is made, the system shall trigger a rebuild of `device_forecast_denom_current`. | AF-136 key functionality |
| FR-2 | The rebuild shall populate `device_forecast_denom_current` with the denomination rows of the newly selected model's run. | AF-136 AC 1 |
| FR-3 | After the rebuild, no denomination row from the previously selected model's run shall be held as current. | AF-136 AC 2 |
| FR-4 | Where a family has only one model, the rebuild shall treat the newest run as the selected model's run. | AF-136 AC 3 |
| FR-5 | The rebuild shall be scoped to the tenant in which the model-selection change was made and shall not modify any other tenant's data. | Architecture decision H, principle P5 (non-normative); flagged for confirmation in Open Questions |
| FR-6 | The rebuild shall be idempotent: re-running it for the same selection and run shall produce the same current rows. | Principle P6 (idempotent ingestion), applied by analogy; **Validate** |

FR-5 and FR-6 are derived from Golden Repo engineering guidance rather than from the user story; they are marked for confirmation by the product owner.

## Non-Functional Requirements

Source-supported expectations only:

- **Consistency:** a reader shall never observe current denomination rows for one device drawn from more than one run after a rebuild completes (derived from AC 1 and AC 2). The mechanism (for example a single transaction) is not stated and is an Open Question.
- **Auditability:** administrative writes are audited with actor and before/after detail (`audit-and-security.md`, non-normative guidance). Applicability to this rebuild is an Open Question.
- **Tenant isolation:** the rebuild operates only on the acting tenant's database (non-normative guidance).
- **Performance, reliability, and observability targets:** none are specified in the source for this feature. NFR targets are noted as absent in `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`. See Open Questions.

## Applicable Engineering Guidance

The following are non-normative engineering guidance from selected Golden Repo files. They are not requirements and must not be treated as functional or non-functional requirements of this feature.

- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (approved design baseline, DEC-006): decision E (forecasting is pluggable; CI stores all forecasts with history; model registry plus run vintages); decision H and principle P5 (one database per tenant, `tenant_id` on every row); principle P6 (idempotent, source-keyed ingestion); principle P11 (derived values are refreshed on any input change, including configuration changes).
- `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md`: "R2 AI forecasting" lands in `fcst.model` and `model_selection` as a new model row, which is the structure whose change triggers this rebuild.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: admin writes are audited in their own transaction with before/after JSON; the app account has INSERT-only access to the audit log; no secrets in the schema.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: lists what is already built (the jobs unit with a scheduler, TCR baseline forecast, rollup and queue jobs; the audit chain; `dev/ci.sh` harness). Work on this feature extends those modules and does not re-plan them. The document does not list a model-selection rebuild as built.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`: states where the built DDL departs from the design; consult it before changing any table definition.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence-case rules for any user-facing text that may accompany this feature.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: the developer harness uses synthetic data only; it is for developer verification and is not the QA test environment.

## Acceptance Scenarios

**Scenario 1 – Model change rebuilds the current split (AC 1)**
- Given a family with more than one model and a device whose current split was built from Model A's run
- When an admin changes the selected model to Model B
- Then `device_forecast_denom_current` holds the denomination rows of Model B's run for that device.

**Scenario 2 – Previous model's rows are no longer current (AC 2)**
- Given a device whose current denomination rows came from Model A's run
- When an admin changes the selected model to Model B and the rebuild completes
- Then no denomination row from Model A's run is held as current for that device.

**Scenario 3 – Single-model family uses the newest run (AC 3)**
- Given a family with only one model and several runs of that model
- When the rebuild runs for that family
- Then the rows held as current are those of the newest run of that model.

**Scenario 4 – R1 behavior without a selection change**
- Given the first release, where each family has one model
- When a new run for that model becomes the newest run and a rebuild is triggered
- Then the current split reflects that newest run (the newest run is the selected model's run).
- **Validate:** whether a new run itself triggers a rebuild in R1 is not stated; only a model-selection change is stated as a trigger (see Open Questions).

**Scenario 5 – Tenant isolation**
- Given two tenants each with a model-selection change
- When one tenant's admin changes the selected model
- Then only that tenant's `device_forecast_denom_current` is rebuilt.

**Scenario 6 – Failure path: rebuild does not complete**
- Given an admin changes the selected model and the rebuild fails part-way
- When a reader requests the current denomination split
- Then the reader does not see a mixture of rows from two different runs as current.
- **Validate:** failure and recovery behavior is not specified in the source (see Open Questions).

**Scenario 7 – Selected model has no run**
- Given an admin selects a model that has no run for a device
- When the rebuild runs
- **Validate:** expected result (empty current split, retain prior split, or reject the change) is not stated; see Open Questions.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-136 | FR-1: trigger rebuild on model-selection change | Key functionality bullet 1 | Scenario 1; integration test that a selection change invokes the rebuild |
| AF-136 | FR-2: rebuild from newly selected model's run | AC 1: After a model-selection change, `device_forecast_denom_current` holds the denomination rows of the newly selected model's run | Scenario 1; data assertion that every current row's run equals the selected model's run |
| AF-136 | FR-3: no prior-run rows held as current | AC 2: Rows from the previously selected model's run are no longer held as current after the rebuild | Scenario 2; data assertion that no current row references the prior run |
| AF-136 | FR-4: single-model family uses newest run | AC 3: Where a family has only one model, the rebuild uses the newest run as the selected model's run | Scenarios 3 and 4; data assertion on the newest-run choice |
| AF-136 / Golden Repo | FR-5: tenant-scoped rebuild | Derived (decision H, P5) | Scenario 5; two-tenant integration test |
| AF-136 / Golden Repo | FR-6: idempotent rebuild | Derived (P6) | Repeat-run test; **Validate** |
| AF-136 | Consistency (no mixed-run reads) | AC 1 and AC 2 | Scenario 6; concurrency/failure test |

## Open Questions

1. **Trigger mechanism and unit:** Is the rebuild performed synchronously within the model-selection write, or asynchronously by the `jobs` unit via the work queue? Which deployment unit owns it?
2. **Model-selection operation:** What API operation, UI screen, and permission record a model selection? None is defined in the source or in the portion of the API contract provided; the R1 baseline shows no model-selection endpoint.
3. **Selection granularity:** Is a model selected per family, per device, or per tenant? AF-136 refers to "a family" but also to "a device's current run".
4. **Definition of "newest run":** What attribute orders runs (run start time, completion time, vintage date, run id), and does a partially completed or failed run qualify?
5. **Table definition:** What are the columns, keys, and constraints of `device_forecast_denom_current`, and how does it relate to the `fcst` run and denomination-detail tables? Consult `ddl-deviations.md` and the physical design files, which were not included in this context.
6. **Prior run's denomination rows:** Must the previously selected model's run remain stored and queryable (consistent with decision E's "stores all forecasts with history") or may it be pruned?
7. **Atomicity and failure handling:** Must the replacement be transactional so readers never see an intermediate state? What happens if the rebuild fails: roll back the selection, retain the prior split, or retry?
8. **Selected model with no run:** If the newly selected model has no run for a device (or for a denomination), what is the expected current split?
9. **New run in R1:** Does the arrival of a new run for a single-model family also trigger a rebuild, or only a model-selection change? AC 3 describes the choice of run but not an additional trigger.
10. **Auditing:** Must the model-selection change and the resulting rebuild each write an audit-log entry (actor, before/after)?
11. **Concurrency:** How are two near-simultaneous selection changes by different admins, or a selection change during a forecast run load, resolved?
12. **User notification:** Should connected sessions be notified (for example by the change-notification mechanism) when the current split changes, and should forecast pages show an "as of" or model indicator?
13. **Non-functional targets:** Are there time limits for completing the rebuild, and expected row volumes per rebuild?
14. **Scope of consumers:** Which pages read `device_forecast_denom_current` (for example Cash Order Management), and does any need visible indication of the selected model?
15. **Release gating:** Because model selection arrives in R2, is the rebuild to be delivered and dormant in R1, or deferred? The R1/R2 boundary for this work item is not explicit.

## Source References

- Feature ID 10749 (feature reference 10749): "As an admin, I want the current denomination split rebuilt when the selected model changes so that it reflects the newly selected model's run".
- User story AF-136, including acceptance criteria 1–3 and the key functionality bullets (trigger a rebuild of `device_forecast_denom_current`; rebuild from the newly selected model's run; newest run is the selected model's run while there is one model per family).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`