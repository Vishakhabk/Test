# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As an admin, I want the current denomination split rebuilt when the selected model changes so that it reflects the newly selected model's run (Feature 10749; Story AF-136)

## Functional Acceptance Criteria

- [ ] [R1] A model-selection change triggers a rebuild of `device_forecast_denom_current` (AF-136 Key Functionality)
- [ ] [R2] After the rebuild, `device_forecast_denom_current` holds the denomination rows of the newly selected model's run (AF-136 AC1)
- [ ] [R3] After the rebuild, no denomination rows from the previously selected model's run remain held as current (AF-136 AC2)
- [ ] [R4] Where a family has only one model, the rebuild uses the newest run as the selected model's run (AF-136 AC3; R1 one-model-per-family behavior)
- [ ] [R5] Rebuild is limited to the family/devices affected by the selection change; other families' current rows are unchanged
- [ ] [R6] Failure path: if the newly selected model has no run to rebuild from, behavior follows the resolution of Open Question OQ-1 below and is not implemented as an assumption

## UI Acceptance Criteria

- [ ] [R7] No new screen is required by AF-136; no UI behavior is implemented beyond what is stated in the source
- [ ] [R8] If an existing page reads the current denomination split, it reflects the rebuilt rows after a model-selection change without requiring a UI change (verify against actual page queries)
- [ ] [R9] Any UI touched follows existing Prism conventions (sentence-case labels and messages, Title Case names, no trailing colons or terminal periods on labels) per `global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R10] Any UI text added uses fictional example data only (no real institution or end-customer data)

## API and Integration Acceptance Criteria

- [ ] [R11] The rebuild is triggered by the model-selection change within CI's own service/jobs units, with no change required to source systems (Link/S4, iQ, Cash Optimizer), per the "no changes in the source applications" constraint in `architecture-overview.md`
- [ ] [R12] No new `ci-service` API endpoint is added unless the contract in `ci-service-api.openapi.yaml` already defines it. Any endpoint, payload, or trigger mechanism not stated in the source is marked Validate (see OQ-2)
- [ ] [R13] Existing API contracts remain backward-compatible; no breaking change is introduced
- [ ] [R14] Forecasting stays pluggable: the rebuild reads the selected model's stored run from the forecast model registry/run history (`model_selection`, run vintages per `data/forecasting.md`), not from a hard-coded model
- [ ] [R15] The rebuild extends existing modules listed in `code-repo-baseline.md` (for example the jobs unit and the TCR baseline forecast job) rather than re-planning built items

## Business Logic and Data Acceptance Criteria

- [ ] [R16] The selected model determines which run is a device's current run; the rebuild reads denomination rows from that run only
- [ ] [R17] The rebuild is idempotent: re-running it for the same selection produces the same `device_forecast_denom_current` content (replays upsert, per principle P6)
- [ ] [R18] The rebuild is atomic per unit of work: readers never observe a mix of old-model and new-model rows (replace occurs within one transaction)
- [ ] [R19] Denomination detail follows the counts-are-truth rule (P4); amounts remain derived from counts and `denomination_id`; money is `DECIMAL(19,4)`
- [ ] [R20] Forecast run history is retained: the previous model's run rows are not deleted, only no longer current (all forecasts are stored with history, decision E)
- [ ] [R21] The table `device_forecast_denom_current` is verified against the built DDL in `db/tenant/` and the DDL deviations register; any naming or structural gap is recorded under OQ-2, not invented
- [ ] [R22] Values with no source are stored as NULL with a reason, never imputed (decision G / P12)
- [ ] [R23] The change is made per tenant database, with `tenant_id` leading keys and using the per-unit database login with only the grants required; no DROP/TRUNCATE privilege is used or added (`audit-and-security.md`, grants in `V1_85__grants.sql`)

## Non-Functional Acceptance Criteria

- [ ] [R24] Tenant isolation holds: a rebuild for tenant A reads and writes only tenant A's database; a cross-tenant test shows no effect on tenant B
- [ ] [R25] A model-selection change is an admin configuration action and is audited (actor, before/after) in `audit.audit_log` in its own transaction; verify whether the rebuild itself requires an audit row (see OQ-3)
- [ ] [R26] Only admin users can make the model-selection change; the Admin section is restricted per `personas-and-roles.md` and fail-closed access scoping is not weakened
- [ ] [R27] Rebuild respects job concurrency rules (leases, epoch fence, one device/unit per transaction) so two replicas cannot rebuild the same rows concurrently (`deployment-and-scaling.md`, `code-repo-baseline.md` jobs unit)
- [ ] [R28] Derived/materialized state is refreshed on input change, including configuration change, so a model-selection change is reflected without waiting for the next scheduled forecast run (principle P11)
- [ ] [R29] No staff personal data, end-customer data, secrets, or credentials are logged or stored by this change; logs carry the KBOP user id and correlation id only
- [ ] [R30] Tests cover the highest-risk behavior: switch from model A to model B replaces current rows; single-model family uses the newest run; old-model rows are no longer current; replay is idempotent; tenant isolation holds. Tests run on the harness lanes (`dev/ci.sh test-quick`, `test-db`, `test-service`) using synthetic seed data
- [ ] [R31] Golden Repo terminology (selected model, run, denomination, family, device_forecast_denom_current) is used as stated, and no unrelated domain is introduced

## Traceability

- [ ] [R32] Every implemented change maps back to AF-136 acceptance criteria or its Key Functionality bullets
- [ ] [R33] Source References cited for this feature: `data/forecasting.md`, `data/configuration-and-rules.md`, `architecture/extension-points.md`, `architecture/audit-and-security.md`, `data/ddl-deviations.md`, `05-delivery/code-repo-baseline.md`, `05-delivery/harness/harness-intent.md`, `01-business-product/personas-and-roles.md`, `01-business-product/glossary.md`, `01-business-product/business-rules.md`
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (must not be implemented as assumptions)

- [R36] OQ-1: The source does not state what the current denomination split should contain when the newly selected model has no run. Do not invent fallback behavior (retain the previous rows, clear them, or fail). Resolve with Product before implementing that path.
- [R37] OQ-2: The source names `device_forecast_denom_current` and a "rebuild", but it does not state the trigger mechanism (synchronous on selection change vs queued job), the exact schema/columns, or whether an API endpoint exists. Verify against `db/tenant/` and `ci-service-api.openapi.yaml`; anything not found there is Validate.
- [R38] OQ-3: The source does not state whether the rebuild itself must be audited separately from the model-selection change, nor how the model-selection change is made in R1 (the story says the change is made in R2, while R1 has one model per family).

## Assumptions

- [R39] (none)

## Notes

- [R40] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R41] Mark an item complete only after verifying actual implementation code and behavior.
- [R42] Do not add TDD artifacts or delivery timelines; this feature is part of a monolith generation with TDD off.