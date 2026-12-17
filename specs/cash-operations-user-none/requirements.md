# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10685 — As a cash operations user, I want a 'None urgent' message in widget sections with no urgent devices so that I can tell that nothing needs action (User Story AF-72)

## Functional Acceptance Criteria

- [ ] [R1] A Cash order management widget section with no urgent devices displays the exact text "None urgent"
- [ ] [R2] The "None urgent" message is evaluated and rendered independently per section, covering the 'Need loading' and 'Acceptor emptying' sections and any other section of the widget
- [ ] [R3] A section with at least one urgent device lists its devices and does not display "None urgent"
- [ ] [R4] When a section's last urgent device stops being urgent, the section switches from an empty list to "None urgent"
- [ ] [R5] When a device becomes urgent in a section showing "None urgent", the message is replaced by the device list
- [ ] [R6] An empty section never renders blank or ambiguous; it always shows either devices or "None urgent"
- [ ] [R7] Defining which devices count as urgent for each section is not part of this feature; the existing urgency logic and its thresholds are reused unchanged (see Open Questions)

## UI Acceptance Criteria

- [ ] [R8] The "None urgent" message appears in the position where the section's device list would otherwise render
- [ ] [R9] Message text uses sentence case, no terminal period and no trailing colon, per Prism naming and casing rules (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R10] The message is exposed to assistive technology so a screen-reader user can tell the section has no urgent devices, and the empty state does not depend on color alone
- [ ] [R11] The message renders correctly at the widget's responsive breakpoints without truncation or overflow
- [ ] [R12] Prism components, tokens and existing local widget UI conventions are used; no ad hoc styling is introduced
- [ ] [R13] The widget's existing section headings, counts and drill-through links are unchanged by the message

## API and Integration Acceptance Criteria

- [ ] [R14] The widget reads urgent devices through the existing user-scoped data path; no new endpoint is added unless the spec requires one (an unstated endpoint or contract is Validate or an Open Question and is not invented)
- [ ] [R15] The widget's existing API contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`) remains backward-compatible; "None urgent" is derived from an empty urgent-device result, not from a new required field
- [ ] [R16] The empty determination uses the same user-scoped device set the section would list (branch and device-model scope, fail-closed per `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`), so a user whose scope has no urgent devices sees "None urgent" and no out-of-scope device affects the outcome
- [ ] [R17] An API or load failure shows the widget's existing error or loading state, not "None urgent"

## Business Logic and Data Acceptance Criteria

- [ ] [R18] "None urgent" is shown only when the urgent-device list for that section, after scope filtering, is empty
- [ ] [R19] Section emptiness is computed per section; one section's urgent devices never suppress or trigger another section's message
- [ ] [R20] Transition from urgent to non-urgent updates the section on the next data refresh or change notification, consistent with the widget's existing freshness behavior (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`)
- [ ] [R21] Threshold-driven urgency continues to follow Settings-configured values (`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`); a threshold change that makes the last urgent device non-urgent results in "None urgent"
- [ ] [R22] No new persistence, entities or configuration are introduced for this message
- [ ] [R23] Edge cases are covered: zero devices in scope, a single urgent device becoming non-urgent, a non-urgent device becoming urgent, all sections empty, and one section empty while another is not

## Non-Functional Acceptance Criteria

- [ ] [R24] Permission and tenant-scope behavior is unchanged: no device data from outside the user's scope is read or inferred in determining the message
- [ ] [R25] The empty-state check adds no material rendering or query cost to the widget
- [ ] [R26] No new logging of personal or tenant-sensitive data is introduced
- [ ] [R27] Cash Intelligence terminology (Cash order management widget, 'Need loading', 'Acceptor emptying', urgent device) is used as defined in the Golden Repo glossary and business rules (`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md`, `.../business-rules.md`)
- [ ] [R28] The implementation does not introduce an unrelated domain or unrelated widget behavior
- [ ] [R29] Tests or verification steps cover the highest-risk behaviors: per-section independence, the last-urgent-device-clears transition, the device-becomes-urgent transition, and loading and error states not being mistaken for empty

## Traceability

- [ ] [R30] Every implemented change maps back to the AF-72 acceptance criteria (empty section message, per-section independence, non-empty section lists devices, last-device-clears transition) or the story's Key Functionality notes
- [ ] [R31] Every non-blocking Open Question that was implemented has a recorded decision plus one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R32] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (must not be implemented as assumptions)

- [R33] The source does not define which widget sections beyond 'Need loading' and 'Acceptor emptying' exist ("any other section of the widget"); confirm the section list before implementing coverage. Do not invent sections.
- [R34] The source does not define what makes a device "urgent" for each section; the existing widget logic and threshold settings are the only source. Do not change or redefine urgency here.
- [R35] Whether "None urgent" must also appear on the Cash order management detail page (`/forecasting`) or only on the Dashboard widget is not stated. Do not implement it for the detail page without a decision.

## Assumptions

- [R36] (none)

## Notes

- [R37] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R38] Mark an item complete only after verifying actual implementation code and behavior.
- [R39] Golden Repo references used: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `.../automation-cash-intelligence/01-business-product/personas-and-roles.md`, `.../global/03-engineering-architecture/prism-naming-and-casing.md`, `.../cash-intelligence/integrations/freshness-options.md`, `.../automation-cash-intelligence/02-requirements/default-threshold-settings.md`.