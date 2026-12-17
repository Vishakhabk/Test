# Feature: As a cash operations user, I want a stale-forecast alarm raised when a device's current run is older than forecast_stale_days so that I know when a forecast can no longer be relied on
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users rely on forecasts (cash order recommendations, projected days until empty) to plan replenishment. A device's forecast is only trustworthy while its **current run** is recent. If no newer run succeeds, the current run ages and the forecast can mislead operators without any visible signal.

This feature raises a **stale-forecast alarm** for a device when the age of that device's current run exceeds the configured threshold `forecast_stale_days`. The expected outcome is that cash operations users are told when a forecast can no longer be relied on, evaluated independently per device, and that changing `forecast_stale_days` changes which devices are evaluated as stale.

Source: user story AF-137 (Feature 10750).

## Scope

**In scope**
- Comparing the age of each device's current run with `forecast_stale_days`.
- Raising the stale-forecast alarm for each device whose current run is older than the threshold.
- Not raising the alarm for a device whose current run is not older than the threshold.
- Re-evaluating stale status when the value of `forecast_stale_days` changes.
- Per-device evaluation (each device against its own current run's age).

**Out of scope (not supported by source)**
- Producing, scheduling or retrying forecast runs.
- Recomputing or repairing forecasts for stale devices.
- Defining the alarm's presentation, delivery channels, recipients or lifecycle (acknowledge/resolve); see Open Questions.
- Other work-item groups in the same generation (widgets, device inventory, profile, archiving, release/DDL, iQ delete sync, governance, design-system conventions).
- TDD test artifacts and delivery timelines (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not stated in the source context. See Open Questions.
- The golden repo describes ci-service as one image deployed as two units (`api`, `jobs`) chosen by `CI_UNIT`; scheduled evaluation work is run by the `jobs` unit. This is guidance on the existing codebase, not a new platform decision.

## Actors and Permissions

| Actor | Role in this feature |
|---|---|
| Cash operations user | Beneficiary; needs to know when a forecast can no longer be relied on. |
| System | Evaluates each device's current run age against `forecast_stale_days` and raises the alarm. |

Golden Repo roles (Admin, User, Service Provider) apply to who may see device data, with User access scoped to assigned branches/sites and Service Provider access limited to serviced device models (`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`). Which roles may see or receive the stale-forecast alarm, and whether "cash operations user" maps to Admin/User, is not stated (see Open Questions; the Golden Repo itself lists this mapping as unresolved, OQ-012).

## Feature Development Intent

This is **feature-development work**: new behavior must be built. The system must evaluate, for every device, whether the device's current run is older than `forecast_stale_days`, and raise a stale-forecast alarm when it is. The delivered outcome is that cash operations users have a reliable signal that a device's forecast is no longer dependable, driven by a configurable threshold.

The Golden Repo states the alert and rule engine is already partially built (rule evaluator, rule sweep, `rule_eval` queue items, alert sender, jobs unit) per `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`. Generated work should extend those existing modules rather than plan them again; whether the stale-forecast alarm is implemented as a rule in that engine is not stated (see Open Questions).

## UI Design & Interaction Contract

The source does not define any screen, widget, layout, navigation, copy, validation message or accessibility behavior for the stale-forecast alarm. No UI elements are specified here; see Open Questions.

Applicable general conventions from the Golden Repo, if any UI text is later specified (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, non-normative for this feature):
- Labels, headings, buttons and messages use sentence case; only names (components, pages, defined terms) use Title Case.
- No terminal period on labels, buttons, badges or single-phrase helper text; full-sentence descriptions and error messages take one.
- Error messages say how to fix the problem.
- Illustrative data in any design artifact must be fictional (no real institution or end-customer data).

## API Contract

The source does not specify any API operation, request/response schema, error contract, permission rule or integration behavior for this feature. No endpoint is invented. Whether the alarm is exposed through an existing contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`) is not stated (see Open Questions).

## Business Logic & Rules

- **BR-1 Staleness definition.** A device's forecast is stale when the age of that device's **current run** is greater than `forecast_stale_days`.
- **BR-2 Raise.** The stale-forecast alarm is raised for a device when BR-1 holds for it.
- **BR-3 No raise at or below threshold.** No stale-forecast alarm is raised for a device whose current run is not older than `forecast_stale_days`.
- **BR-4 Per-device evaluation.** Each device is evaluated against its own current run's age; one device's run age does not affect another device's evaluation.
- **BR-5 Threshold is configurable.** Changing the value of `forecast_stale_days` changes which devices are evaluated as stale.
- **BR-6 Why a run ages.** A current run ages when no newer run succeeds (context from the story); the alarm is based only on the age of the current run.
- **Golden Repo constraint (non-normative guidance).** Rule and alert state is refreshed on any input change, including configuration changes (principle P11, `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`), consistent with BR-5. Settings and rule parameters are versioned and configuration changes are audited (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`).

## Data Model & Validation

Source-supported data concepts only:
- **Device**: the unit evaluated.
- **Current run** of a device, with an age (time since the run).
- **`forecast_stale_days`**: a configured threshold.

Not specified by source (see Open Questions): the unit and type of `forecast_stale_days`, its default and valid range, where it is configured, how "run age" is measured (which timestamp, which clock/time zone), and how "older than" is compared at the boundary.

Golden Repo data guidance (non-normative): forecasts are stored with history as run vintages with a model registry (`fcst.model`, `model_selection`), and a value with no source is stored as NULL with a reason rather than imputed (decision G). Whether a device with no current run is stale is not stated.

## Functional Requirements

- [FR1] **FR-1** The system shall compare, for each device, the age of the device's current run with `forecast_stale_days`. (AC-1, AC-4)
- [FR2] **FR-2** The system shall raise the stale-forecast alarm for a device when the age of its current run is greater than `forecast_stale_days`. (AC-1)
- [FR3] **FR-3** The system shall not raise the stale-forecast alarm for a device whose current run is not older than `forecast_stale_days`. (AC-2)
- [FR4] **FR-4** The system shall reflect a change to the value of `forecast_stale_days` in which devices are evaluated as stale. (AC-3)
- [FR5] **FR-5** The system shall evaluate each device independently against its own current run's age. (AC-4)

## Non-Functional Requirements

The source states no performance, reliability, accessibility or compliance targets for this feature. Golden Repo guidance that may apply (non-normative, see next section) concerns auditing of configuration changes and fail-closed, scope-restricted data access. No numeric targets are invented; see Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance from the selected Golden Repo (not requirements):

- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: principle P11 (derived rule and alert state is refreshed on any input change, including configuration changes); principle P9 (scope is applied by the service and is fail-closed); principle P12 (every value has a registered origin).
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: settings and rule parameters are versioned and audited by the Platform Config Service (`CONFIG_CHANGED`, with actor and diff); application logs carry user id and correlation id, never email or tokens.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: existing rule evaluator, rule sweep, `rule_eval` queue items, alert sender and projection jobs live in the `jobs` unit; extend existing modules rather than re-planning them.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: current values are kept up to date by each feed run and shown with an "as of" time; the feed freshness tier (daily, micro-batch, push) determines data latency.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: casing and wording conventions if UI text is introduced.

## Acceptance Scenarios

**Scenario 1: Alarm raised for a stale device**
- Given a device whose current run is older than `forecast_stale_days`
- When the system evaluates that device
- Then the stale-forecast alarm is raised for that device.

**Scenario 2: No alarm for a fresh device**
- Given a device whose current run is not older than `forecast_stale_days`
- When the system evaluates that device
- Then no stale-forecast alarm is raised for that device.

**Scenario 3: Threshold change alters which devices are stale**
- Given a set of devices with current runs of differing ages and a configured `forecast_stale_days`
- When the value of `forecast_stale_days` is changed
- Then the devices evaluated as stale are those whose current run is older than the new value, and the set differs accordingly from before.

**Scenario 4: Per-device evaluation**
- Given two devices, one with a current run older than `forecast_stale_days` and one with a current run not older
- When the system evaluates both
- Then the alarm is raised only for the first device and not for the second.

**Failure/edge paths** (device with no current run, run exactly equal to the threshold, invalid `forecast_stale_days`) are not defined by the source; see Open Questions.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-137 | FR-1, FR-2: compare current-run age to `forecast_stale_days` and raise alarm when older | AC-1: alarm raised when current run older than `forecast_stale_days` | Scenario 1 |
| AF-137 | FR-3: no alarm when not older | AC-2: no alarm when current run not older than threshold | Scenario 2 |
| AF-137 | FR-4: threshold change alters stale set | AC-3: changing `forecast_stale_days` changes which devices are evaluated as stale | Scenario 3 |
| AF-137 | FR-5: per-device evaluation | AC-4: each device evaluated against its own current run's age | Scenario 4 |

## Open Questions

1. **Boundary:** Is a current run whose age is exactly equal to `forecast_stale_days` stale? (Source says "older than".)
2. **Threshold definition:** What are the unit (days vs. fractional), type, default value and valid range of `forecast_stale_days`? Where and by whom is it configured, and is it a Settings page value, a rule parameter or a platform configuration value? The Golden Repo `default-threshold-settings.md` was selected as context but its content was not provided here, so it cannot be confirmed whether the threshold already exists there.
3. **Run age measurement:** Which timestamp defines a run's age (run start, completion, data as-of)? Which clock and time zone, and how does business-date logic apply?
4. **No current run:** How is a device with no current run (never forecast, or no run available) evaluated?
5. **Device scope:** Which devices are evaluated: ATMs, TCRs, both? Are devices without forecasts (e.g., coin dispensers merged into a linked TCR) excluded?
6. **Alarm presentation and delivery:** Where is the alarm shown (dashboard widget, page, notification, email)? What is its content, wording and severity? No UI or channel is defined.
7. **Alarm lifecycle:** Does the alarm clear automatically when a newer run succeeds or the threshold changes? Does it re-raise or deduplicate while the device remains stale? Is there acknowledge/escalate behavior?
8. **Evaluation timing:** How often is staleness evaluated, and what latency is acceptable between a run becoming stale (or the threshold changing) and the alarm being raised/cleared?
9. **Recipients and permissions:** Which roles or users see or receive the alarm, and how are branch/site scope and Service Provider model scope applied? How does "cash operations user" map to Admin/User (Golden Repo OQ-012)?
10. **Relationship to existing rule/alert engine:** Is the stale-forecast alarm a new rule type in the existing rule evaluator, with assignments, recipients and breach history, or a separate mechanism?
11. **Auditing:** Must raising/clearing the alarm and changes to `forecast_stale_days` be recorded in the audit log beyond the standard configuration-change audit?
12. **API/contract:** Is the alarm exposed through an API, and does it require changes to the ci-service API contract?
13. **Application type / platform:** User-selected application types and delivery order are not stated in the source context.

## Source References

- Feature ID / Reference: 10750 ("As a cash operations user, I want a stale-forecast alarm raised when a device's current run is older than forecast_stale_days so that I know when a forecast can no longer be relied on")
- User story: AF-137 (state New), including its four acceptance criteria, Context & Background, Desired State and Key Functionality
- Golden Repo paths used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (referenced only; content truncated in source context)
- Other selected Golden Repo files (including `default-threshold-settings.md`, `business-rules.md`, `glossary.md`) were listed in the feature context but their content was not provided; no requirements are derived from them here.