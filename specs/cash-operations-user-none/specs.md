# Feature: As a cash operations user, I want a 'None urgent' message in widget sections with no urgent devices so that I can tell that nothing needs action
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Sections of the Cash order management widget list urgent devices. When a section has no urgent devices, an empty section is ambiguous: a user cannot tell whether nothing needs action or whether data is missing or failed to load. This feature adds an explicit "None urgent" message to any widget section that has no urgent devices, and replaces it with the device list as soon as a device becomes urgent.

Expected outcome: a cash operations user can tell at a glance, per widget section, that nothing needs action.

Source: US AF-72 (feature 10685).

## Scope

**In scope**
- Displaying the text "None urgent" in any Cash order management widget section that has no urgent devices.
- Applying the behavior to the "Need loading" section, the "Acceptor emptying" section, and any other section of the widget.
- Evaluating each section independently.
- Replacing "None urgent" with the section's device list when a device becomes urgent, and restoring "None urgent" when the last urgent device stops being urgent.

**Out of scope**
- Defining which devices are classified as urgent, or the thresholds that drive urgency. The user story does not define these; see Open Questions.
- Changes to the Cash order management detail page (`/forecasting`) beyond what the widget section behavior requires.
- Any widget other than the Cash order management widget, unless the source is extended (the source scopes the story to this widget).
- New API endpoints, data fields, or settings.

## Application Type & Platform Context

- User-selected architecture style: monolith (job setting; configuration only).
- User-selected application types: not provided in the job settings. The Golden Repo describes Cash Intelligence as a web dashboard with a React micro-frontend (`kbop-cash-intelligence`) served by the `api` unit of ci-service. Treating this feature as a web UI change is therefore a Validate item; see Open Questions.
- TDD artifacts are excluded for this generation (job constraint).

## Actors and Permissions

- **Cash operations user** (primary actor named in the user story). The Golden Repo does not map this label to a defined role (OQ-012 in the Golden Repo: "cash operations user" may be a descriptive label for Admin or User).
- Per the Golden Repo, Admin and User roles can access analytics pages; Service Provider access is limited to the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages. The Dashboard widget's visibility per role is not stated for this feature; see Open Questions.
- Device visibility within each section follows existing scoping rules (users see only devices in their assigned branches/sites; Service Providers see only devices of serviced models; no scope means no data, fail-closed). "None urgent" must reflect the urgent devices visible to the signed-in user within their scope.

## Feature Development Intent

This is feature-development work on an existing widget. Today a section with no urgent devices renders as an empty list, which is ambiguous. The feature must add a deterministic empty-state message so that an empty urgent list is distinguishable from missing or unloaded data. The delivered outcome is the "None urgent" message behavior described in this spec, extending the existing widget rather than creating a new one.

## UI Design & Interaction Contract

**Placement and behavior**
- UI-1: Each section of the Cash order management widget that has zero urgent devices displays the text "None urgent" in place of its device list.
- UI-2: The behavior applies to the "Need loading" section, the "Acceptor emptying" section, and any other section of the widget.
- UI-3: Each section is evaluated independently. One section may show "None urgent" while another lists devices.
- UI-4: A section with at least one urgent device lists its devices and does not display "None urgent".
- UI-5: When the last urgent device in a section stops being urgent, the section displays "None urgent" instead of an empty list.
- UI-6: When a device in a section that was showing "None urgent" becomes urgent, the message is replaced by the device list as soon as the device becomes urgent.

**Copy and casing**
- UI-7: The message text is exactly "None urgent" (sentence case: first word capitalised, no terminal period). This is consistent with the Prism naming and casing guidance that ordinary-language labels and messages use sentence case and that single-phrase messages take no terminal period (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).

**Not specified by the source (see Open Questions)**
- Visual styling of the message (typography, color, icon, alignment).
- Whether the section header or a device count is shown alongside the message.
- Accessibility announcements when the message appears or disappears.
- Loading and error states of the widget, and how they differ from "None urgent".

## API Contract

The source specifies no new or changed API operations. The widget's data source, the field that indicates a device is urgent, and the refresh mechanism are not described in the user story.

For context only, the Golden Repo describes that after each feed run ci-service pushes change notifications to sessions whose scope contains a touched device, and the page then re-reads through its scoped queries (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`). Whether the widget uses this mechanism to update "None urgent" state is not stated for this feature and is recorded under Open Questions. No endpoints, methods, or schemas are specified here.

## Business Logic & Rules

- BR-1: A section shows "None urgent" if and only if it contains zero urgent devices within the signed-in user's scope.
- BR-2: Sections are evaluated independently; the state of one section does not affect another.
- BR-3: State transitions per section:
  - Zero urgent devices to at least one urgent device: "None urgent" is replaced by the device list.
  - At least one urgent device to zero urgent devices: the device list is replaced by "None urgent" (not by an empty list).
- BR-4: Device scoping rules (branch/site assignment, service provider model scoping, fail-closed behavior) continue to determine which devices can count as urgent for the user.
- BR-5: The definition of "urgent" is governed by existing Cash order management logic and configurable Settings thresholds. This feature does not alter that logic (see Open Questions for the missing definition).

## Data Model & Validation

- No new entities or fields are introduced by this feature.
- The feature consumes an existing per-section determination of urgent devices. The field, flag, or computed rule that identifies a device as urgent is not defined in the source (see Open Questions).
- Validation: the displayed state must always be consistent with the count of urgent devices in the section after the most recent data load or refresh. "None urgent" must never be shown alongside a non-empty list.
- The Golden Repo states CI holds no end-customer personal data; this feature introduces none.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | A Cash order management widget section with no urgent devices displays "None urgent". |
| FR-2 | The "None urgent" message appears independently in each section that has no urgent devices. |
| FR-3 | A section with at least one urgent device lists its devices and does not display "None urgent". |
| FR-4 | When a section's last urgent device stops being urgent, the section displays "None urgent" instead of an empty list. |
| FR-5 | When a device becomes urgent in a section that was displaying "None urgent", the message is replaced by the device list as soon as the device becomes urgent. |
| FR-6 | The behavior applies to the "Need loading" and "Acceptor emptying" sections and to any other section of the widget. |
| FR-7 | The message text is exactly "None urgent". |

## Non-Functional Requirements

- NFR-1 (Consistency): The displayed section state must be consistent with the underlying urgent-device data at the time of display; a stale "None urgent" while urgent devices exist is a defect. The acceptable staleness bound is not stated in the source (see Open Questions).
- NFR-2 (Copy standard): UI copy follows Prism sentence-case conventions for labels and messages.
- NFR-3 (Security/scope): The message reflects only data the user is permitted to see; no device or count information outside the user's scope is revealed by the presence or absence of "None urgent".
- NFR-4 (Accessibility): No accessibility requirement is stated in the source; see Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance selected with this job. None of it is promoted to a requirement.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism sentence-case rule for messages and labels; no terminal period on single-phrase messages. Informs UI-7 only as guidance.
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: describes current-state refresh and change-notification behavior in ci-service. Informs the Open Question on how the widget updates.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: states what is already built (the frontend skeleton and Home view exist; no widget pages are built). Guidance that stories extend existing modules rather than re-planning them.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`: names the "Cash order management" widget (route `/forecasting`, devices: ATMs and TCRs).

## Acceptance Scenarios

**Scenario 1: Section with no urgent devices**
- Given the Cash order management widget is displayed
- And the "Need loading" section contains no urgent devices
- When the widget renders
- Then the "Need loading" section displays "None urgent"

**Scenario 2: Sections evaluated independently**
- Given the "Need loading" section has no urgent devices
- And the "Acceptor emptying" section has at least one urgent device
- When the widget renders
- Then the "Need loading" section displays "None urgent"
- And the "Acceptor emptying" section lists its urgent devices
- And the "Acceptor emptying" section does not display "None urgent"

**Scenario 3: Both sections without urgent devices**
- Given neither the "Need loading" nor the "Acceptor emptying" section has urgent devices
- When the widget renders
- Then each section displays "None urgent" independently

**Scenario 4: Section with urgent devices**
- Given a section has at least one urgent device
- When the widget renders
- Then the section lists its urgent devices
- And "None urgent" is not displayed in that section

**Scenario 5: Last urgent device stops being urgent**
- Given a section currently lists exactly one urgent device
- When that device stops being urgent
- Then the section displays "None urgent" instead of an empty list

**Scenario 6: Device becomes urgent**
- Given a section is displaying "None urgent"
- When a device in that section becomes urgent
- Then "None urgent" is replaced by the device list showing that device

**Scenario 7: Other widget sections**
- Given the widget contains a section other than "Need loading" and "Acceptor emptying"
- And that section has no urgent devices
- When the widget renders
- Then that section displays "None urgent"

**Scenario 8: Scoped user with no urgent devices in scope (failure/edge path)**
- Given a user whose assigned scope contains no urgent devices in a section, while urgent devices exist outside their scope
- When the widget renders
- Then the section displays "None urgent"
- And no device outside the user's scope is shown

**Scenario 9: Empty list is never shown (negative)**
- Given a section has zero urgent devices
- When the widget renders or refreshes
- Then the section never renders as a blank or empty list without the "None urgent" message

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-72 | FR-1: Section with no urgent devices displays "None urgent" | AC1: A widget section with no urgent devices displays "None urgent" | Scenarios 1, 3, 7 |
| US AF-72 | FR-2: Message appears independently per section | AC2: The message appears independently in each section that has no urgent devices | Scenarios 2, 3 |
| US AF-72 | FR-3: Section with urgent devices lists devices, no message | AC3: A section with at least one urgent device lists its devices and does not display "None urgent" | Scenarios 2, 4 |
| US AF-72 | FR-4: Last urgent device stops being urgent shows "None urgent" | AC4: When a section's last urgent device stops being urgent, it displays "None urgent" instead of an empty list | Scenarios 5, 9 |
| US AF-72 | FR-5: Device becomes urgent replaces message with list | Description: message is replaced by the device list as soon as a device becomes urgent | Scenario 6 |
| US AF-72 | FR-6: Applies to Need loading, Acceptor emptying and other sections | Description: applies to both named sections and any other section | Scenarios 1, 2, 7 |
| US AF-72 | FR-7: Exact text "None urgent" | AC1 and AC4 (literal text) | Scenarios 1, 5 |
| Golden Repo (personas-and-roles.md) | NFR-3: Scope-limited display, fail-closed | Derived from role/scope rules | Scenario 8 |
| Golden Repo (prism-naming-and-casing.md) | NFR-2: Sentence-case copy | Non-normative guidance for UI-7 | Scenarios 1, 5 (copy check) |

## Open Questions

1. **Definition of "urgent":** What criteria (thresholds, flags, Settings values) classify a device as urgent in each section ("Need loading", "Acceptor emptying", others)? The Golden Repo files listed for this feature (for example `default-threshold-settings.md`) are referenced but their content was not provided in the source context; the rule must be confirmed.
2. **Complete list of sections:** What are all the sections of the Cash order management widget? The source names "Need loading" and "Acceptor emptying" and says "any other section".
3. **Device scope of the widget:** The Golden Repo states the Cash order management page covers ATMs and TCRs. Does the widget list both device types in each section, and are coin dispensers excluded?
4. **Application type/platform:** Job settings do not state user-selected application types. Is this a web-only change in the `kbop-cash-intelligence` micro-frontend?
5. **Visual design:** What is the styling of "None urgent" (typography, color, icon, alignment, spacing)? Should the section header, a count, or a link to the detail page appear alongside it?
6. **Accessibility:** Should the appearance or disappearance of "None urgent" be announced to assistive technology (for example a live region)? Which accessibility standard and target level apply?
7. **Refresh behavior:** How does the widget learn that a device became or stopped being urgent (page reload, polling, or the ci-service change-notification push described in `freshness-options.md`)? What is the acceptable latency for "as soon as a device becomes urgent"?
8. **Loading, error and stale-data states:** How should the widget distinguish "None urgent" from a loading state, a failed load, or stale data? Should the "as of" timestamp convention in `freshness-options.md` apply?
9. **Role visibility:** Which roles see the Cash order management widget? Is "cash operations user" a distinct role or a label for Admin/User (Golden Repo OQ-012)? Does a Service Provider ever see this widget?
10. **Localization:** Is "None urgent" subject to localization or translation, or English only?
11. **Other widgets:** Should the same empty-state pattern apply to other Dashboard widgets (for example Overstock analysis, TCR device health)? The source scopes the story to the Cash order management widget only.
12. **Governance carry-forward:** Per the job constraints, open questions in the Golden Repo (for example OQ-012 on role labels) are carried forward unanswered and are not resolved by this spec.

## Source References

- Feature ID 10685: "As a cash operations user, I want a 'None urgent' message in widget sections with no urgent devices so that I can tell that nothing needs action"
- User story US AF-72 (acceptance criteria 1 to 4; description including context, desired state, and key functionality)
- Job generation constraints: monolith architecture; TDD artifacts excluded; open questions carried forward unanswered
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- Golden Repo files listed with the story but whose content was not provided in the source context, so not relied on for any requirement: `astra.yaml`, `00-governance/project-charter.md`, `00-governance/source-intake-status.md`, `01-business-product/business-context.md`, `01-business-product/business-rules.md`, `01-business-product/glossary.md`, `01-business-product/scope-and-boundaries.md`, `02-requirements/assumptions-dependencies-open-questions.md`, `02-requirements/default-threshold-settings.md`, `02-requirements/req-atm-cash-replenish-history.md`, `02-requirements/req-atm-usage.md`