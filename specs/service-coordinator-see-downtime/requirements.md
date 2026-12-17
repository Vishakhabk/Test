# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10695 — As a service coordinator, I want to see Downtime, Maintenance and Proactive summary chips in the TCR device health widget so that I can see the health status of TCR devices at a glance (User Story AF-82)

## Functional Acceptance Criteria

- [ ] [R1] The TCR device health widget on the dashboard renders a Downtime chip that shows its count
- [ ] [R2] The TCR device health widget renders a Maintenance chip that shows its count
- [ ] [R3] The TCR device health widget renders a Proactive chip that shows its count
- [ ] [R4] All three chips (Downtime, Maintenance, Proactive) are visible together in the widget at the same time, with no interaction required to reveal any of them
- [ ] [R5] A chip with no matching devices displays a count of 0 (the chip is still rendered, never hidden or blank)
- [ ] [R6] The widget scopes its content to TCR devices only, per the widget catalog entry for TCR device health (`/health`)
- [ ] [R7] The classification and calculation of which device falls into Downtime, Maintenance or Proactive is NOT implemented in this story (separate story); the chips display counts supplied by that logic
- [ ] [R8] Primary path (devices exist in each category), alternate path (some categories empty, showing 0) and failure path (counts cannot be loaded) are each handled with defined observable behavior

## UI Acceptance Criteria

- [ ] [R9] The three chips are placed inside the TCR device health widget on the dashboard as a summary of health status at a glance
- [ ] [R10] Each chip displays its label and its count together
- [ ] [R11] Chip labels use sentence case per Prism naming guidance (`Downtime`, `Maintenance`, `Proactive`)
- [ ] [R12] The widget loading state, the zero-count state and the data-unavailable state are implemented and visually distinct
- [ ] [R13] Chips use the existing Prism component(s) and semantic tokens (`bg/*`, `fg/*`, `border/*`) rather than ad hoc colors
- [ ] [R14] Layout remains usable at the supported responsive breakpoints of the dashboard (chips wrap or stack without clipping)
- [ ] [R15] Chips and counts are exposed to assistive technology with meaningful accessible names (label plus count), and color is not the only means of distinguishing the three chips
- [ ] [R16] The widget's existing link or navigation behavior to the TCR device health page (`/health`) is not broken by the added chips

## API and Integration Acceptance Criteria

- [ ] [R17] The widget obtains the Downtime, Maintenance and Proactive counts through an existing or extended `ci-service` operation; the exact endpoint, request and response shape are validated against `ci-service-api.openapi.yaml` and not invented (see Open Questions)
- [ ] [R18] The count query is scoped through the caller's user scope views (the §11 scope-view join on the caller's `user_id`, e.g. `acc_v_user_device_scope`); a user with no scope rows sees counts of 0 (fail-closed)
- [ ] [R19] For a Service Provider user, counts include only devices whose model is in their serviced models, consistent with the access rules for the TCR/TCD Maintenance Status page
- [ ] [R20] The counts are served from CI's own read model; no new direct reads of Link, iQ or Cash Optimizer are introduced
- [ ] [R21] Existing API contracts remain backward-compatible; any addition is additive and validated against the contract tests
- [ ] [R22] The widget refreshes its counts consistently with the page's existing change-notification and re-read behavior (a notification carries no data; the widget re-reads through its scoped query)

## Business Logic and Data Acceptance Criteria

- [ ] [R23] Counts are non-negative integers and are never null in the UI; the absence of matching devices is rendered as `0`
- [ ] [R24] Only TCR devices are counted; ATMs are not included in the TCR health chip counts
- [ ] [R25] Coin dispensers are treated per the health-page device scope convention (rolled into their linked TCR where the existing health data model does so); any divergence is resolved via Open Questions rather than assumed
- [ ] [R26] No count is imputed or defaulted from missing data other than the explicit zero-matching-devices case; a data failure shows the error state, not a misleading 0
- [ ] [R27] No new tables, columns or persistence are introduced unless required by the separate classification story; this story consumes existing or forthcoming classification output
- [ ] [R28] Error handling covers: query failure, partial data, empty result set and an unauthorized or out-of-scope caller

## Non-Functional Acceptance Criteria

- [ ] [R29] Tenant isolation holds: counts are read only from the signed-in user's tenant database, and a request cannot return another tenant's counts
- [ ] [R30] Permission behavior: all roles that can see the dashboard widget (Admin, User, Service Provider where the widget is shown) see only counts within their scope
- [ ] [R31] The widget fits the dashboard's expected response time; the count query is a single scoped read (no per-device round trips)
- [ ] [R32] No staff or end-customer personal data is added to logs or payloads for this widget (log KBOP user id and correlation id only)
- [ ] [R33] Golden Repo terminology is applied: widget name "TCR device health", persona "service coordinator", device scope "TCR devices only", route `/health`
- [ ] [R34] The implementation does not introduce an unrelated domain or reimplement the classification and calculation logic owned by the separate story
- [ ] [R35] Automated tests or verification steps cover the highest-risk behavior: all three chips visible together, zero-count display, scope enforcement (including Service Provider and no-scope fail-closed) and the error state
- [ ] [R36] Prism naming and casing conventions (sentence case for ordinary language, `Property=Value` variants) are followed for any new component variants

## Traceability

- [ ] [R37] Every implemented change maps back to a specs.md Functional Requirement, Acceptance Scenario or Traceability Matrix entry for AF-82
- [ ] [R38] Each of the five acceptance criteria of AF-82 (Downtime chip, Maintenance chip, Proactive chip, all three visible together, zero count) maps to at least one verified behavior above
- [ ] [R39] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R40] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

- [R41] (none)

## Notes

- [R42] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R43] Open Questions that must not be implemented as assumptions (unresolved in the source; confirm via specs.md Open Questions):
  - **Count source and endpoint**: the story does not state which API operation supplies the chip counts, and no such operation is confirmed in the Golden Repo excerpt (the code baseline lists only `/session`, `/session/tenants` and `/inventory/summary` as built endpoints). The exact endpoint and schema must be validated against `ci-service-api.openapi.yaml` or defined in a decision.
  - **Count semantics**: how Downtime, Maintenance and Proactive are classified and calculated is explicitly out of scope (separate story), and whether the chips count devices or events, and over what time basis, is not stated.
  - **Chip interactivity**: the story does not say whether chips are clickable filters or navigation to the TCR/TCD Maintenance Status page, or purely informational.
  - **Page title and scope naming**: the source uses both "TCR Device Health" and "TCR/TCD Maintenance Status" (OQ-003); the widget label follows the story wording until resolved.
  - **Service Provider visibility**: whether the Service Provider role sees the dashboard widget at all (the role is limited to TCR/TCD pages) is not stated; scope filtering above is required wherever it is shown.
  - **Chip order, color and iconography** are not specified; use Prism defaults until a design decision exists.
- [R44] Mark an item complete only after verifying actual implementation code and behavior.
- [R45] Source References: `page-and-widget-catalog.md` (widget and route), `req-tcr-usage-health.md` (TCR scope, Service Provider scoping), `personas-and-roles.md` (roles, service coordinator, fail-closed scope), `prism-naming-and-casing.md` (Prism naming and sentence-case rules), `identity-and-access.md` and `audit-and-security.md` (scope-view and tenant isolation rules), `freshness-options.md` (change notification and "as of" behavior), `code-repo-baseline.md` (existing endpoints and what is already built).