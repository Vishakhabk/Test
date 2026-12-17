# Feature: As a service coordinator, I want to see the top 3 TCR devices with the longest current downtime in hours and minutes so that I can prioritise the devices that have been down longest
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Service coordinators need to find which TCR devices have been down longest so they can prioritise follow-up. This feature adds a ranked list to the **TCR device health widget**: the 3 TCR devices with the longest *current* downtime, each shown in hours and minutes, ordered longest to shortest. When no TCR device is in extended downtime, the widget shows "No devices in extended downtime" in place of a list.

The expected outcome is that a service coordinator can see at a glance which at most three TCR devices to prioritise, without opening the detail page.

## Scope

**In scope**
- A ranked list inside the TCR device health widget (route `/health`, page title "TCR/TCD Maintenance Status") showing up to 3 TCR devices.
- Ordering by current downtime, longest first.
- Formatting each device's current downtime as hours and minutes.
- The empty-state message "No devices in extended downtime" when no TCR device is in extended downtime.

**Out of scope**
- Non-TCR devices (ATMs, Coin Dispensers shown as separate devices). They never appear in the list.
- Maintenance alerting, thresholds configuration, service records, and the detail page content, except where this widget depends on them (see Open Questions).
- Exports.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types and admitted job-settings classification: not provided in the source context. The platform context (a React micro-frontend served by the Cash Intelligence service, per `code-repo-baseline.md`) is taken from the Golden Repo, not from job settings. Application-type classification is an Open Question.
- The feature is delivered as a widget of the Cash Intelligence Dashboard (a clickable summary widget linking to the `/health` page), per `page-and-widget-catalog.md`.

## Actors and Permissions

| Actor | Relationship to this feature |
|---|---|
| Service coordinator | Primary actor; views the widget to prioritise devices. Whether this is a distinct role or a descriptive label for Admin/User is not stated in the source (OQ-012 in the Golden Repo). |
| Admin, User | May view the dashboard widget (all analytics pages). |
| Service Provider | Role is limited to the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages and sees only devices whose model is in their serviced models; no serviced models means no devices (fail-closed). Whether and how the widget on the Dashboard applies to this role is unclear (Open Questions). |

Applicable Golden Repo rule: user analytics are scoped to the user's assigned branches/sites, and access scoping is fail-closed (no scope rows means no data) (`personas-and-roles.md`; `audit-and-security.md` / architecture principle P9).

## Feature Development Intent

This is feature-development work: a new behaviour inside the existing TCR device health widget. The widget must be built (or extended) to rank TCR devices by current downtime, cap the list at 3, format duration as hours and minutes, and handle the empty case. The delivered outcome is a coordinator-facing prioritisation list that is correct, scoped to the user's access, and consistent with the data shown on the `/health` detail page.

## UI Design & Interaction Contract

**Widget content**
- The widget lists at most 3 TCR devices.
- Each list item shows, at minimum, the device and its current downtime in hours and minutes. Whether it also shows branch, device identifier format, or severity is not specified (Open Questions).
- Order: longest current downtime first.

**Empty state**
- When no TCR devices are in extended downtime, the widget displays the message `No devices in extended downtime` instead of a list.
- That message is never displayed when at least one TCR device is in extended downtime.

**Copy and casing**
- Per `prism-naming-and-casing.md`, labels, messages and headings are sentence case; the empty-state text "No devices in extended downtime" follows this pattern. No trailing colons on labels; numerals for countable values.
- Hours-and-minutes display format (for example `5 h 12 min` versus `5:12`) is not specified (Open Questions).

**Navigation**
- Dashboard widgets are clickable summaries that link to their detail page; the TCR device health widget links to `/health` (`page-and-widget-catalog.md`). Whether individual list rows are separately clickable is not specified (Open Questions).

**Accessibility**
- No source-specific accessibility requirements were provided for this widget. See Non-Functional Requirements.

## API Contract

The source does not specify endpoints, request or response schemas, or error codes for this widget. The Golden Repo states general constraints that apply:

- Page queries read through scoped views bound to the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data (fail-closed). (`audit-and-security.md`, architecture principle P9.)
- The current API surface built in the code repository includes only `/session`, `/session/tenants` and `/inventory/summary` (`code-repo-baseline.md`); no health or downtime endpoint is listed as built. The endpoint for this widget is therefore **Validate / Open Question**, and no endpoint is defined here.

Contract-level behaviour the endpoint must satisfy, expressed independent of path:
- Returns at most 3 TCR devices in the caller's scope that are in extended downtime, ordered by current downtime descending.
- Returns each device's current downtime in a form from which hours and minutes can be rendered.
- Returns an empty set when no TCR devices are in extended downtime, so the UI can show the empty-state message.
- Never returns non-TCR devices.

## Business Logic & Rules

1. **Device type filter:** only TCR devices are eligible; non-TCR devices never appear.
2. **Eligibility:** a TCR device is listed only if it is in extended downtime. The definition of "extended downtime" (threshold) is not stated in this feature's source (Open Questions). Golden Repo context: TCR health is derived from downtime rows (`health.downtime_episode`, with the open episode `ended_at` NULL representing a device down now) and the stale rule as a backstop (`freshness-options.md`, device-health design).
3. **Current downtime:** the elapsed time of the device's open (ongoing) downtime episode as of the current time or the data's `as_of` time. The exact reference point (render time versus last feed run) is an Open Question.
4. **Ranking:** descending by current downtime; ties are unspecified (Open Questions).
5. **Limit:** show the top 3 only; if more than 3 TCR devices are in extended downtime, only the 3 with the longest current downtime are shown.
6. **Empty state:** if zero eligible devices, show "No devices in extended downtime".
7. **Coin dispensers:** Coin Dispensers are rolled into their linked TCR in cash views; the TCR device health page covers "TCR devices only" (`page-and-widget-catalog.md`). Treatment of a coin dispenser's downtime for this ranking is an Open Question.
8. **Scope:** results respect the user's branch/site scope and, for Service Providers, serviced device models (fail-closed).
9. **Staleness:** downtime deletes from iQ are detected and flagged approximate, with the stale rule as backstop; the display of an "approximate" or stale state is not specified here (Open Questions).

## Data Model & Validation

Source-supported data concepts (from the Golden Repo; no new fields are invented):
- **Device** with type (TCR vs other) and branch/site location.
- **Downtime episode** (`health.downtime_episode`) with a start time and an `ended_at` that is NULL while the device is down; current downtime derives from it.
- **Device status current** (`health.device_status_current`) for the device's present state.
- Each current value carries `as_of` (source event time) and `source_version`; the UI shows `as_of` (`freshness-options.md`).

Validation rules:
- Downtime duration is non-negative; hours and minutes are derived from the elapsed interval.
- Devices without a usable downtime start (missing or invalid) are handled as Open Questions rather than ranked as zero. The Golden Repo principle P12 states that unavailable values are stored as NULL with a flag and the page must exclude rather than rank them as zero.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The TCR device health widget shall list at most 3 TCR devices. |
| FR-2 | The list shall be ordered from longest to shortest current downtime. |
| FR-3 | When more than 3 TCR devices are in extended downtime, the widget shall show only the 3 with the longest current downtime. |
| FR-4 | Each listed device shall show its current downtime in hours and minutes. |
| FR-5 | Non-TCR devices shall never appear in the list. |
| FR-6 | When no TCR devices are in extended downtime, the widget shall display "No devices in extended downtime" instead of a list. |
| FR-7 | The message "No devices in extended downtime" shall not be displayed when at least one TCR device is in extended downtime. |
| FR-8 | The list shall include only devices within the user's access scope (branches/sites; for Service Providers, serviced device models), and shall return no devices when no scope applies (fail-closed). |

## Non-Functional Requirements

Source-supported or Golden Repo-supported only:
- **Freshness:** "current" values are kept up to date by each feed run; latency is the feed tier's (A nightly, B every 5–15 min, C seconds). The widget shall show data as of the latest feed run; the freshness target for downtime is not defined in the source (Open Questions).
- **Security and tenancy:** data is isolated per tenant (one database per tenant); every page query is scoped by the caller's `user_id` and fails closed.
- **Privacy:** no end-customer personal data is displayed; staff data is limited to what a story requires.
- **Casing and copy:** labels and messages follow sentence case per `prism-naming-and-casing.md`; numerals for counts.
- **Accessibility, performance targets, and observability:** not stated in the source for this feature. Golden Repo notes that NFR targets are absent (`draft-status-and-gaps.md`). See Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance, delivered with this job; not a source of functional or non-functional requirements:

- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`: names the TCR device health widget, route `/health`, and device scope (TCR devices only).
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: how "device down now" is read (open `health.downtime_episode`), `as_of` display, and downtime delete/staleness handling.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: access scoping and tenant isolation context.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence-case rules for UI text.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing modules; no health endpoint is listed as built.
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`: Admin/User/Service Provider access and scoping.

## Acceptance Scenarios

**Scenario 1: Top 3 shown in order**
- Given 5 TCR devices are in extended downtime with current downtimes of 9 h 05 min, 7 h 40 min, 6 h 10 min, 3 h 00 min and 1 h 15 min,
- When a service coordinator views the TCR device health widget,
- Then exactly 3 devices are listed, in the order 9 h 05 min, 7 h 40 min, 6 h 10 min.

**Scenario 2: Fewer than 3 devices**
- Given 2 TCR devices are in extended downtime,
- When the widget is viewed,
- Then exactly 2 devices are listed, longest downtime first, and the empty-state message is not shown.

**Scenario 3: Hours and minutes formatting**
- Given a listed TCR device has been down for 5 hours and 12 minutes,
- When the widget is viewed,
- Then its current downtime is displayed in hours and minutes (5 hours 12 minutes, in the format decided under Open Questions).

**Scenario 4: Non-TCR devices excluded**
- Given an ATM is down longer than every TCR device,
- When the widget is viewed,
- Then the ATM does not appear in the list.

**Scenario 5: Empty state**
- Given no TCR devices are in extended downtime,
- When the widget is viewed,
- Then the widget displays "No devices in extended downtime" and no device list.

**Scenario 6: Empty-state message suppressed when devices exist**
- Given at least one TCR device is in extended downtime,
- When the widget is viewed,
- Then "No devices in extended downtime" is not displayed.

**Scenario 7: Scope applied (failure/limit path)**
- Given a user whose scope contains none of the TCR devices in extended downtime, or has no scope rows,
- When the widget is viewed,
- Then no out-of-scope device is listed and the empty-state message is shown.

**Scenario 8: Device recovers**
- Given a listed TCR device returns to service and its downtime episode closes,
- When the widget next refreshes after the feed run,
- Then the device is no longer listed, and the next-longest eligible TCR device (if any) takes its place.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-84 | FR-1: list at most 3 TCR devices | The widget lists at most 3 TCR devices, ordered from longest to shortest current downtime | Scenarios 1, 2 |
| AF-84 | FR-2: order by current downtime, longest first | Same as above | Scenario 1 |
| AF-84 | FR-3: show only the longest 3 when more than 3 are down | When more than 3 TCR devices are in extended downtime, only the 3 with the longest current downtime are shown | Scenario 1 |
| AF-84 | FR-4: hours and minutes format | Each listed device shows its current downtime in hours and minutes | Scenario 3 |
| AF-84 | FR-5: exclude non-TCR devices | Non-TCR devices never appear in the list | Scenario 4 |
| AF-84 | FR-6: empty-state message | When no TCR devices are in extended downtime, the widget displays 'No devices in extended downtime' | Scenario 5 |
| AF-84 | FR-7: message suppressed when devices exist | The message is not displayed when at least one TCR device is in extended downtime | Scenarios 2, 6 |
| AF-84 (with `personas-and-roles.md`, `audit-and-security.md`) | FR-8: access scope, fail-closed | Derived from Golden Repo scoping rules; not an AF-84 acceptance criterion | Scenario 7 |

## Open Questions

1. **Extended downtime definition:** what threshold makes a TCR device "in extended downtime"? Is it a configurable Settings value (the Golden Repo lists 16 default thresholds in `default-threshold-settings.md`, not reproduced in the supplied context)? What is its default?
2. **Current downtime reference time:** is current downtime computed at render time or as of the latest feed run (`as_of`)? Should the widget show an "as of" label?
3. **Display format:** exact hours-and-minutes format (for example `5 h 12 min`, `5h 12m`, `5:12`), and handling of durations over 24 hours and under 1 minute.
4. **List item content:** beyond downtime, what identifies each device (device name/ID, branch, region, model)? Is a severity or error cause shown?
5. **Tie-breaking:** how are devices with equal current downtime ordered?
6. **Row interaction:** is each row clickable (for example to the device on `/health`), or only the whole widget?
7. **Coin dispensers:** do linked coin dispensers count toward their TCR's downtime or appear separately? The source says non-TCR devices are out of scope.
8. **Service Provider role:** does the Dashboard widget apply to Service Providers (who see only the maintenance and usage pages), and how is their serviced-model scope applied to the list?
9. **Stale or approximate downtime:** how should downtime flagged approximate (iQ deletes detected, stale rule) be shown or ranked?
10. **Missing downtime start:** how are devices with unknown downtime start excluded or flagged (principle P12: exclude, do not rank as zero)?
11. **API:** which endpoint and response shape serves this widget? No health or downtime endpoint is listed as built in `code-repo-baseline.md`.
12. **Application type classification and platform context:** user-selected application types and admitted job-settings classification were not supplied.
13. **NFR targets:** performance, freshness target for downtime, accessibility, and observability requirements are not defined (`draft-status-and-gaps.md`).
14. **Actor mapping:** whether "service coordinator" is a distinct role or a label for Admin/User (OQ-012).
15. **Auto-refresh behaviour:** does the widget refresh on change notification (server-sent events after feed runs, per `freshness-options.md`) or only on page load?

## Source References

- Feature ID / Reference: 10697
- User story: US AF-84 "As a service coordinator, I want to see the top 3 TCR devices with the longest current downtime in hours and minutes so that I can prioritise the devices that have been down longest" (acceptance criteria as listed in SOURCE CONTEXT)
- BRD references: none supplied in SOURCE CONTEXT
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`