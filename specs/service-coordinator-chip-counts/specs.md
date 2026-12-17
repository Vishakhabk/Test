# Feature: As a service coordinator, I want chip counts calculated for TCR devices only using each device's own thresholds so that the counts reflect how each device is configured
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence's TCR device health summary shows three chips: **Downtime**, **Maintenance** and **Proactive**. This feature defines how the counts behind those chips are produced.

- Only TCR devices are counted; devices of any other type are never included.
- Each TCR device is classified against **its own configured thresholds**, not one shared value.
- Two TCR devices with identical measured values but different thresholds may therefore be classified differently.
- When a device's thresholds change, the new thresholds are used from the next calculation, and the chips reflect them.

Expected outcome: a service coordinator sees chip counts that reflect how each TCR device is actually configured.

## Scope

**In scope**
- Restricting chip-count calculation to TCR devices.
- Classifying each TCR device using the thresholds configured for that device.
- Feeding the resulting counts to the Downtime, Maintenance and Proactive chips of the TCR device health widget.
- Reflecting changed thresholds in classification and counts on the next calculation.

**Out of scope**
- Configuring the thresholds themselves (stated out of scope in the user story).
- The definition of the Downtime, Maintenance and Proactive classes and the measured values compared with thresholds (not defined in the source context; see Open Questions).
- Any other widget, page or device type.
- Delivery timelines and TDD test artifacts (excluded for this generation).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification are provided in the source context. Application types are therefore recorded as an Open Question.
- The golden repo describes Cash Intelligence as a web page and widget experience ("TCR device health" widget, route `/health`) backed by `ci-service` (api and jobs units) over a per-tenant MySQL database.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Service coordinator | User story actor | Views the chips. Not mapped to Admin or User role in the source (golden repo OQ-012). |
| System | Implied (classification logic) | Performs the calculation. |

Permissions and access constraints from the golden repo that apply to the page:
- Admin and User roles can access analytics pages; User analytics are scoped to assigned branches/sites.
- Service Provider role sees only devices whose model is in their serviced models (no serviced models → no devices, fail-closed).
- Whether chip counts shown to a scoped user or Service Provider are restricted to that user's visible devices is not stated for this feature (Open Question).

## Feature Development Intent

This is feature-development work. The behavior to build or change:
1. Make the chip-count calculation include TCR devices only.
2. Make classification of each TCR use that device's own thresholds rather than a shared value.
3. Ensure the Downtime, Maintenance and Proactive chips display the resulting counts.
4. Ensure threshold changes take effect on the next calculation.

Delivered outcome: chip counts that accurately reflect per-device configuration.

## UI Design & Interaction Contract

Source-supported:
- The TCR device health widget (route `/health`, page titled "TCR/TCD Maintenance Status") shows summary chips for **Downtime**, **Maintenance** and **Proactive**, which display the calculated counts (`page-and-widget-catalog.md`; US AF-83).
- The page includes TCR devices only (`page-and-widget-catalog.md`).

Applicable Prism naming and casing guidance (non-normative engineering guidance, `prism-naming-and-casing.md`): chip labels and any helper text are ordinary language and use sentence case; numerals are used for all countable values (for example "3 devices"); labels carry no trailing colons or terminal periods.

Not source-supported (see Open Questions): chip visual treatment, ordering, click-through behavior, empty/zero-state display, loading and error states, and accessibility text.

## API Contract

The source context names `ci-service-api.openapi.yaml` as a Golden Repo reference for this story, but its content was truncated in the provided context. No endpoint, method, request, response or error shape for chip counts can be stated from the supplied material.

Source-supported constraints:
- The `ci-service` api unit is the service layer for pages (`code-repo-baseline.md`).
- Page queries are scoped to the calling user (`acc_v_user_device_scope` and related scope views); no scope rows means no data (`audit-and-security.md`, `architecture-overview.md` P9).

All endpoint-level details are recorded under Open Questions.

## Business Logic & Rules

1. **Device-type filter:** Only devices of type TCR are included in chip counts. Non-TCR devices are never counted.
2. **Per-device thresholds:** Each TCR device is classified using the thresholds configured for that specific device, not a single shared value.
3. **Differing classification:** Two TCR devices with different thresholds and the same measured values can be classified differently.
4. **Threshold change:** When a device's thresholds change, its classification and the chip counts use the new thresholds on the next calculation.
5. **Chip feed:** The Downtime, Maintenance and Proactive counts are the output of this classification and are displayed on the chips.
6. **Coin dispensers:** The golden repo states TCR device health covers "TCR devices only" and that coin dispensers roll into their linked TCR on other pages (`page-and-widget-catalog.md`). Whether a linked coin dispenser is counted separately or merged for chip counts is not stated here (Open Question).
7. Derived values are computed at request time unless materialized, and configuration changes must refresh materialized state (architecture principle P11). Whether chip counts are computed at request time or materialized is not stated (Open Question).

## Data Model & Validation

Source-supported entities and attributes:
- TCR device: has a device type and its own configured thresholds (user story).
- Thresholds: configured per device; versioned configuration is held by the Platform Config Service with rule assignments in CI's database (`architecture-overview.md` decision D, P8).
- Device type reference data (`ref_device_type`) exists with a TCR family (`extension-points.md`, `code-repo-baseline.md`).

Validation expectations:
- A device with a non-TCR type must never contribute to any chip count.
- A TCR device with no configured thresholds: behavior is not stated (Open Question). The golden repo notes unsourced values should be NULL with a reason, never silently imputed (P12).

No new fields or tables are specified by the source for this feature.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The chip-count calculation shall include TCR devices only; non-TCR devices shall never be counted. | AF-83 AC1 |
| FR-2 | The system shall classify each TCR device using that device's own configured thresholds. | AF-83 AC2 |
| FR-3 | The system shall be capable of classifying two TCR devices differently when their thresholds differ and their measured values are the same. | AF-83 AC3 |
| FR-4 | When a device's thresholds are changed, the system shall use the new thresholds for that device's classification and for the chip counts on the next calculation. | AF-83 AC4 |
| FR-5 | The Downtime, Maintenance and Proactive chips shall display the calculated counts. | AF-83 AC5 |
| FR-6 | Chip counts shall not be derived from a single shared threshold value. | AF-83 Key functionality |

## Non-Functional Requirements

Source-supported:
- **Security/tenancy:** Counts are computed from the tenant's own database only; page queries apply the user's scope fail-closed (`architecture-overview.md` P5, P9; `audit-and-security.md`).
- **Data privacy:** No end-customer personal data is ingested or displayed (`architecture-overview.md` P10).
- **Auditability:** Configuration changes are versioned and audited (`audit-and-security.md`), which supports traceability of threshold changes that affect counts.
- **Freshness:** "Next calculation" is the stated latency for threshold changes; the actual freshness target is undefined (Open Question; see `freshness-options.md`, where the PRD has no freshness target).

No performance, accessibility or availability targets are stated for this feature.

## Applicable Engineering Guidance

Non-normative engineering guidance selected for this job (not requirements):
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for labels, numerals for countable values, no trailing colons or terminal periods on labels.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: tenant isolation, audit of configuration changes, no end-customer PII.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: current values are kept up to date by feed runs; freshness tier determines latency.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing modules (rule evaluator, scope views, api unit) rather than planning them again.

## Acceptance Scenarios

**Scenario 1: Only TCR devices are counted**
- Given a tenant has TCR devices and ATM devices
- When the chip counts are calculated
- Then only TCR devices contribute to the Downtime, Maintenance and Proactive counts
- And no ATM device is counted in any chip.

**Scenario 2: Devices with different thresholds are classified differently**
- Given TCR device A and TCR device B report the same measured values
- And device A and device B have different configured thresholds
- When the chip counts are calculated
- Then each device is classified against its own thresholds
- And the two devices may fall into different chips.

**Scenario 3: Threshold change is reflected on the next calculation**
- Given a TCR device is classified into a chip based on its current thresholds
- When the device's thresholds are changed
- And the next calculation runs
- Then the device's classification uses the new thresholds
- And the Downtime, Maintenance and Proactive chip counts reflect the new classification.

**Scenario 4: Chips display calculated counts**
- Given chip counts have been calculated
- When the service coordinator opens the TCR device health widget
- Then the Downtime, Maintenance and Proactive chips display the calculated counts.

**Scenario 5 (failure/edge): Non-TCR device never counted**
- Given a device that is not a TCR has measured values that would meet a classification rule
- When the chip counts are calculated
- Then the device is not counted in any chip.

**Scenario 6 (edge, pending decision): TCR device without thresholds**
- Given a TCR device has no configured thresholds
- When the chip counts are calculated
- Then behavior is as determined by the resolution of the related Open Question.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-83 | FR-1: Count TCR devices only | AC1: Chip counts include TCR devices only; non-TCR devices are never counted | Scenarios 1, 5 |
| AF-83 | FR-2, FR-6: Classify using each device's own thresholds | AC2: Each TCR device is classified using its own configured thresholds | Scenarios 2, 3 |
| AF-83 | FR-3: Differing thresholds can yield differing classification | AC3: Two TCR devices with different thresholds and the same measured values can be classified differently | Scenario 2 |
| AF-83 | FR-4: New thresholds apply on next calculation | AC4: When a device's thresholds are changed, its classification and the chip counts reflect the new thresholds on the next calculation | Scenario 3 |
| AF-83 | FR-5: Chips display calculated counts | AC5: The Downtime, Maintenance and Proactive chips display the calculated counts | Scenario 4 |
| 10696 | Feature scope (TCR-only, per-device thresholds) | Feature title and description | Scenarios 1–5 |

## Open Questions

1. **Classification definitions:** What measured values and comparison rules define Downtime, Maintenance and Proactive for a TCR device, and are the classes mutually exclusive or can a device be counted in more than one chip?
2. **Threshold source:** Which configured thresholds apply per device (names, units, defaults), and how do device-level values relate to the 16 tenant-level default settings in `default-threshold-settings.md` (not provided here)? Where are they stored and how are they read during calculation?
3. **Missing thresholds:** How is a TCR device with no configured thresholds classified or counted?
4. **"Next calculation":** What triggers a calculation (request time, scheduled job, feed run) and what is the expected maximum latency? Are counts materialized, and if so, what refreshes them on a threshold change (principle P11)?
5. **Scope of counts:** Are chip counts restricted to the viewing user's branch/site scope and, for Service Providers, to their serviced device models, or are they tenant-wide?
6. **Coin dispensers:** Are coin dispensers linked to a TCR counted, merged into the linked TCR, or excluded from chip counts?
7. **Kiosk recyclers:** Kiosk recyclers arrive as TCRs per `extension-points.md`; are they included in chip counts?
8. **API contract:** Which `ci-service` endpoint(s) return the chip counts, their response schema, error responses and permissions? The content of `ci-service-api.openapi.yaml` was truncated in the supplied context.
9. **UI details:** Chip ordering, visual states, zero-count display, loading and error states, click-through behavior, and accessibility requirements.
10. **Application types and delivery order:** No user-selected application types or job-settings classification were provided; the heuristic "mixed" hint is not source-backed.
11. **Actor mapping:** Is "service coordinator" a distinct role or a label for Admin/User (golden repo OQ-012)?
12. **Page naming:** Resolution of the "TCR Device Health" vs "TCR/TCD Maintenance Status" naming and the missing route for related pages (golden repo OQ-003, OQ-004).
13. **Test data:** Which seeded devices and thresholds in the harness seed sets should be used to verify per-device classification?

## Source References

- Feature 10696 and user story AF-83, including acceptance criteria and description.
- Golden Repo references used:
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (named by the story; content truncated, so no contract details are asserted)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (TCR device health widget, `/health`, TCR devices only)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles, scope, actor labels)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (principles P5, P8, P9, P10, P11, P12; decisions D, H)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (audit of configuration changes, tenant isolation)
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (freshness and current-state behavior)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md` (kiosk recycler as TCR family)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing modules to extend)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (label casing guidance)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (related TCR page behavior, for context only)