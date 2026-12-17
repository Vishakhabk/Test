# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10696 — As a service coordinator, I want chip counts calculated for TCR devices only using each device's own thresholds so that the counts reflect how each device is configured (User Story AF-83)

## Functional Acceptance Criteria

- [ ] [R1] Chip counts include TCR devices only; devices of any other type (ATM, CDM, standalone coin dispenser, other non-TCR) are never counted
- [ ] [R2] Each TCR device is classified into Downtime, Maintenance, or Proactive using the thresholds configured for that specific device, not a single shared or global value
- [ ] [R3] Two TCR devices with different thresholds and identical measured values are classified differently when their thresholds produce different outcomes (verified with a two-device scenario)
- [ ] [R4] When a device's thresholds are changed, its classification and the chip counts reflect the new thresholds on the next calculation
- [ ] [R5] The Downtime, Maintenance and Proactive chips display the calculated counts
- [ ] [R6] Primary, alternate, and failure paths are covered: no TCR devices in scope (counts show zero), a TCR with no configured thresholds (see Open Questions), and mixed fleets containing non-TCR devices
- [ ] [R7] Threshold configuration itself is not implemented (out of scope for this story)

## UI Acceptance Criteria

- [ ] [R8] The TCR device health widget (`/health`, page title "TCR/TCD Maintenance Status") shows Downtime, Maintenance and Proactive summary chips bound to the calculated counts
- [ ] [R9] Chips render defined empty/zero states when no TCR devices are in scope, and handle loading and error states consistently with the other widgets
- [ ] [R10] Chip labels and any message text follow Prism sentence-case rules (ordinary language is sentence case; no trailing colons or terminal periods on short labels), per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R11] Existing Prism design-system components and local UI conventions are reused; no bespoke chip styling is introduced
- [ ] [R12] Chip counts are announced accessibly (visible text label plus count; not conveyed by color alone)
- [ ] [R13] Chips remain legible and usable at supported responsive breakpoints

## API and Integration Acceptance Criteria

- [ ] [R14] The chip counts are served through the existing ci-service API contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`); the exact operation, path, and response shape must be validated against that contract and not invented (see Open Questions)
- [ ] [R15] Any new or changed response fields are added to the OpenAPI contract and remain backward-compatible with existing consumers
- [ ] [R16] Count queries are scoped through the caller's scope view (`acc_v_user_device_scope`, bound to `:user_id`) so counts reflect only devices the user may see; no scope rows means zero counts (fail-closed), per `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md` and P9 in `architecture-overview.md`
- [ ] [R17] Service Provider users see counts only for TCR devices whose model is in their serviced models; users with no serviced models see zero
- [ ] [R18] Unauthorized or out-of-scope requests are refused using the existing typed refusal and error conventions
- [ ] [R19] Counts are derived from existing CI data (`health_*`, `ref_device`, device-type reference data) with no new source-system integration and no change to source applications

## Business Logic and Data Acceptance Criteria

- [ ] [R20] TCR membership is determined from the device-type reference data (`ref_device_type`); the TCR/coin dispenser linkage is handled consistently with the product rule that coin dispensers roll into their linked TCR (see Open Questions for how this affects chip counts)
- [ ] [R21] Classification reads per-device threshold values (per-device effective rule/parameters), resolved with the existing precedence (device's own assignment, else the next-level assignment, else tenant default) per `cfg_v_effective_rule` and DDL deviation D-B22 in `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
- [ ] [R22] The classification logic evaluates one device at a time against its own resolved thresholds; no tenant-wide single threshold is applied to all devices
- [ ] [R23] Counts are computed at request time or refreshed on any input change, including configuration changes, so a threshold change is reflected on the next calculation (P11 in `architecture-overview.md`)
- [ ] [R24] Each device is counted in the correct chip according to the classification rules; the rule for a device that qualifies for more than one chip must be taken from the source (see Open Questions)
- [ ] [R25] Devices with missing or not-available inputs are excluded or flagged by the documented quality flag, never silently treated as zero (P12 / Decision G)
- [ ] [R26] Stale-status handling and downtime episodes follow `cash-intelligence-golden-repo/cash-intelligence/data/device-health.md`; no new downtime semantics are invented
- [ ] [R27] Database changes, if any, go through a Flyway changeset in `db/tenant/`, including the grants matching `tests/db/expected_grants.txt` and history triggers where the table is versioned
- [ ] [R28] Edge cases covered: zero TCRs, all TCRs in one category, devices with identical vs differing thresholds, threshold change between two consecutive calculations

## Non-Functional Acceptance Criteria

- [ ] [R29] Tenant isolation holds: counts for one tenant never include another tenant's devices (one database per tenant; `tenant_id` on every row)
- [ ] [R30] Threshold changes made through existing configuration paths remain audited; this story adds no unaudited writes
- [ ] [R31] No end-customer PII or secrets are introduced in logs, fixtures, or responses (P10)
- [ ] [R32] Count calculation meets the existing page and job timing expectations in `tests/db/`, and does not degrade the `/health` page query time on the large seed set
- [ ] [R33] Freshness behavior follows the configured feed tier; the displayed counts carry or reuse the existing "as of" semantics (`as_of`) and are not presented as real-time unless the tier supports it
- [ ] [R34] Golden Repo terminology is used consistently (TCR, TCR/TCD, Coin Dispenser, Service Provider, service coordinator, chip), and the implementation introduces no unrelated domain
- [ ] [R35] Unit tests cover the classification logic, including the two-devices-different-thresholds case and the non-TCR exclusion
- [ ] [R36] Integration tests against a seeded database cover scope enforcement (admin, user, service provider) and threshold-change recalculation
- [ ] [R37] An end-to-end API test verifies the response against the API contract, and a browser test verifies the chips display the counts (using the dev sign-in and seed sets)
- [ ] [R38] Test data is synthetic only

## Traceability

- [ ] [R39] Every implemented change maps back to AF-83 acceptance criteria and to the TCR Device Health requirements in `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/` (`REQ-CI-TDH-*` for the Downtime, Maintenance and Proactive chip behavior)
- [ ] [R40] Source References cited in the implementation: `ci-service-api.openapi.yaml`, `page-and-widget-catalog.md`, `identity-and-access.md`, `device-health.md`, `configuration-and-rules.md`, `prism-naming-and-casing.md`, `ddl-deviations.md`, `code-repo-baseline.md`
- [ ] [R41] The implementation extends existing code listed in `code-repo-baseline.md` (api unit, scope views, rule evaluator) rather than rebuilding it, and names the existing module or path it extends
- [ ] [R42] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R43] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (must not be implemented as assumptions)

- [ ] [R44] Open Question: the exact classification rules and threshold parameters that define Downtime, Maintenance and Proactive (names, comparison direction, how they combine) are not stated in the story; take them from the TCR Device Health requirements and the default threshold settings, and if unresolved, hold at needs-clarification rather than inventing them
- [ ] [R45] Open Question: behavior for a TCR with no per-device thresholds configured (fall back to tenant default vs. exclude) is not stated in the story; implement only what the configuration precedence in the Golden Repo defines, and record any remaining gap
- [ ] [R46] Open Question: whether a device that meets more than one category is counted in one chip or several is not stated in the story
- [ ] [R47] Open Question: how a coin dispenser linked to a TCR affects that TCR's classification and the counts is not stated; the Golden Repo says coin dispensers roll into their linked TCR on inventory pages, but the health-chip rule is not specified
- [ ] [R48] Open Question: the exact API operation and response fields that carry the chip counts are not identified in the provided source; validate against `ci-service-api.openapi.yaml` before implementing
- [ ] [R49] Open Question: Golden Repo OQ-003 (TCR Device Health vs. TCR/TCD Maintenance Status naming) and OQ-004 (no route stated for some pages) remain unresolved and must not be settled silently

## Assumptions

- [R50] (none)

## Notes

- [R51] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R52] Mark an item complete only after verifying actual implementation code and behavior.
- [R53] Configuring the thresholds themselves is out of scope for this story.