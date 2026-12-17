# Feature: As a user, I want small controls to have a full-size touch target so that I can activate them reliably without enlarging their icons
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Several small interactive controls in the Prism design system render visually smaller than the 44px touch-target size that Prism defines: small Button, small Icon Button, Close Button, Switch, Checkbox, Radio, and a Tag's remove control. This makes them hard to activate reliably, especially on touch devices.

This feature requires each of these controls to extend its **interactive (hit) area** to at least 44px × 44px using padding or a wrapping hit area, while the **visible glyph/icon keeps its designed size**. For Checkbox, Radio and Switch, the **label is part of the control's hit area**, so selecting the label changes the control's state.

Expected outcome: users can activate small controls reliably without any visual enlargement of icons or glyphs.

## Scope

**In scope**
- Interactive-area sizing (minimum 44px × 44px) for: small Button, small Icon Button, Close Button, Switch, Checkbox, Radio, and the remove control of a Tag.
- Closing the gap to 44px via padding or a wrapping hit area.
- Preserving the designed glyph size on all listed controls.
- Including the label inside the hit area for Checkbox, Radio and Switch, and state change on label selection.

**Out of scope**
- Certifying conformance to WCAG or to any law or regulation (explicitly stated: Prism is an authoring target).
- Controls not listed above (for example, default/large Buttons whose size already meets the target).
- Enlarging glyphs or icons as a means of meeting the touch-target size (explicitly prohibited).
- Cash Intelligence business functionality (pages, widgets, thresholds, ingestion, etc.); this spec concerns the shared Prism control behavior only.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the source context. Heuristic hint is "unknown" and is not treated as evidence.
- The feature targets the Prism design system as the UI component layer; the Cash Intelligence micro-frontend (React web component built on Prism React) consumes these controls (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).
- Whether delivery targets web only or also native/mobile is not stated (see Open Questions).

## Actors and Permissions

| Actor | Description | Permissions / constraints |
|---|---|---|
| End user | Any signed-in user of a product built on Prism, activating controls by touch, pointer or keyboard | No role-based distinction; the behavior applies equally to all roles (Admin, User, Service Provider as defined in `personas-and-roles.md`) |
| Design-system / component author | Maintains Prism controls | Implements the hit-area behavior within Prism controls |

No permission differences are stated or implied. Role and scope rules from the Golden Repo (Admin / User / Service Provider) are unrelated to this feature and do not alter control behavior.

## Feature Development Intent

This is feature-development work on the Prism component library. The behavior to build or change:

1. Each listed small control must present an interactive area of at least 44px × 44px.
2. The gap between the control's visual size and 44px is closed with padding or a wrapping hit area, never by enlarging the glyph.
3. Checkbox, Radio and Switch must treat their label as part of the target: the label lies inside the hit area and activating it changes the control's state.

Desired outcome: reliable activation of small controls with no change to the visible design of glyphs.

## UI Design & Interaction Contract

**Controls covered**
- Button (small size)
- Icon Button (small size)
- Close Button
- Switch
- Checkbox
- Radio
- Tag remove control

**Touch-target contract**
- Minimum interactive area: **44px × 44px** for each covered control.
- Mechanism: padding or a wrapping hit area. The visible glyph is unchanged in size.
- Using glyph enlargement to reach 44px is not permitted on any listed control.

**Label behavior (Checkbox, Radio, Switch)**
- The label lies inside the control's hit area.
- Selecting the label changes the control's state (checks/unchecks Checkbox, selects Radio, toggles Switch).

**Naming and copy conventions (applicable Prism guidance)**
- Component names are Title Case and singular (for example `Button`, `Icon Button`); variant properties use `Property=Value` (for example `Size=Sm`). Labels, messages and descriptions are sentence case. Switch labels describe the ON state. (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, non-normative engineering guidance.)
- Layer names act as property anchors; structural wrapper layers used for hit areas should use structural names (for example `Content`, `Spacer`) rather than default names. This is non-normative guidance and does not define the wrapper's required name.

**Not specified by source**
- Visual affordance of the extended hit area (for example, whether it is visible on hover/focus), focus-ring extent, and spacing/overlap behavior between adjacent controls are not stated (see Open Questions).

## API Contract

Not applicable. The source describes no API operations, inputs, outputs, errors, permissions, idempotency or integration behavior for this feature. No endpoints are defined or implied.

## Business Logic & Rules

- BR-1: The interactive area of each listed control is at least 44px × 44px.
- BR-2: The 44px target is met by adding padding or a wrapping hit area; the glyph size is unchanged.
- BR-3: Enlarging a glyph must not be used to meet the touch-target size on any listed control.
- BR-4: For Checkbox, Radio and Switch, the label is inside the hit area; activating the label changes the control's state.
- BR-5: Controls that already meet or exceed 44px are not required to change (implied by "closes the gap"; no additional size is mandated).

No calculations, state machines or exception policies beyond the above are stated.

## Data Model & Validation

No persistent data entities, fields, retention or data-quality constraints apply. The only validation is the dimensional rule: measured interactive area ≥ 44px in both width and height per BR-1.

Design-token details (for example, the exact token name for the 44px touch-target size) are not stated in the source and are not invented here (see Open Questions).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | A small Button shall have an interactive area of at least 44px × 44px. |
| FR-2 | A small Icon Button shall have an interactive area of at least 44px × 44px. |
| FR-3 | A Close Button shall have an interactive area of at least 44px × 44px. |
| FR-4 | A Switch shall have an interactive area of at least 44px × 44px. |
| FR-5 | A Checkbox shall have an interactive area of at least 44px × 44px. |
| FR-6 | A Radio shall have an interactive area of at least 44px × 44px. |
| FR-7 | A Tag's remove control shall have an interactive area of at least 44px × 44px. |
| FR-8 | For each control in FR-1 to FR-7, the gap to 44px shall be closed with padding or a wrapping hit area, and the glyph's designed size shall remain unchanged. |
| FR-9 | Selecting the label of a Checkbox, Radio or Switch shall change that control's state. |
| FR-10 | The label of a Checkbox, Radio or Switch shall lie inside the control's hit area. |
| FR-11 | Enlarging a glyph shall not be used to meet the touch-target size on any listed control. |

## Non-Functional Requirements

- NFR-1 (Usability / accessibility intent): Touch targets of the listed controls support reliable activation at the Prism-defined 44px size. Prism is an authoring target; this work does not certify conformance to WCAG or to any law or regulation.
- NFR-2 (Visual consistency): Adding hit-area padding or wrappers must not alter the visible glyph size or the control's designed appearance.
- Performance, reliability, security, compliance and observability targets are not stated for this feature (see Open Questions where relevant).

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of the following is promoted to a requirement.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism 2.0 naming and casing conventions (component names Title Case, variant `Property=Value`, sentence case for labels, structural layer naming, layer names as property anchors). Relevant when naming any wrapper or hit-area layers/properties added to the controls.
- `cash-intelligence-golden-repo/repo-manifest.yaml` — identifies `astra.yaml` as the `prism_ui_context_pack` with "no selection page yet"; indicates Prism UI context is referenced via `astra.yaml`.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — notes the frontend is a React 19 web component on a vendored Prism copy (TM-07); extend existing paths rather than plan them again.

## Acceptance Scenarios

**Scenario 1: Small controls meet the touch-target size**
- Given a small Button, small Icon Button, Close Button, Switch, Checkbox, Radio, and a Tag with a remove control are rendered
- When the interactive area of each control is measured
- Then each interactive area is at least 44px wide and at least 44px high

**Scenario 2: Gap closed without changing glyph size**
- Given a listed control whose designed visual size is smaller than 44px
- When the control is rendered
- Then the gap to 44px is provided by padding or a wrapping hit area
- And the glyph retains its designed size

**Scenario 3: Label selection toggles Checkbox**
- Given a Checkbox with a label
- When the user selects the label
- Then the Checkbox state changes

**Scenario 4: Label selection selects Radio**
- Given a Radio with a label that is not selected
- When the user selects the label
- Then the Radio becomes selected

**Scenario 5: Label selection toggles Switch**
- Given a Switch with a label
- When the user selects the label
- Then the Switch state changes

**Scenario 6: Label inside hit area**
- Given a Checkbox, Radio or Switch with a label
- When the control's hit area is inspected
- Then the label lies inside the hit area

**Scenario 7: No glyph enlargement**
- Given any listed control
- When its glyph size is compared with the designed glyph size
- Then the glyph size is unchanged
- And the 44px target was not achieved by enlarging the glyph

**Scenario 8 (alternate path): Control already at or above 44px**
- Given a control whose designed interactive area is already at least 44px × 44px
- When it is rendered
- Then no additional enlargement of the glyph occurs and the interactive area remains at least 44px × 44px

**Scenario 9 (failure path): Target below 44px is a defect**
- Given a listed control whose measured interactive area is less than 44px in either dimension
- When the control is validated
- Then validation fails against FR-1 to FR-7

**Scenario 10 (failure path): Glyph enlarged to meet size**
- Given a listed control whose glyph was enlarged relative to its designed size to reach 44px
- When the control is validated
- Then validation fails against FR-11

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-153 (Feature 10766) | FR-1–FR-7: 44px × 44px interactive area for small Button, small Icon Button, Close Button, Switch, Checkbox, Radio, Tag remove control | AC1: interactive area of listed controls is at least 44px × 44px | Scenarios 1, 8, 9 |
| AF-153 | FR-8: gap closed with padding/wrapping hit area; glyph size unchanged | AC2: gap closed with padding or wrapping hit area, glyph size unchanged | Scenarios 2, 7 |
| AF-153 | FR-9: label selection changes state of Checkbox, Radio, Switch | AC3: activating a Checkbox, Radio or Switch by selecting its label changes its state | Scenarios 3, 4, 5 |
| AF-153 | FR-10: label inside hit area | AC4: label lies inside the control's hit area | Scenario 6 |
| AF-153 | FR-11: no glyph enlargement to meet target | AC5: enlarging a glyph is not used to meet the size on any listed control | Scenarios 7, 10 |
| AF-153 (Out of scope) | NFR-1: no conformance certification | Out-of-scope statement | Not tested (non-certification statement) |

## Open Questions

1. **Platform scope:** Does this apply to web only, or also to native/mobile surfaces? No application type is provided (heuristic hint "unknown").
2. **Token/value source:** Is the 44px touch-target defined as a named Prism design token (and if so, what is its name), or a hard-coded value? The source says "Prism defines a 44px touch-target size" without naming a token.
3. **Measurement basis:** Is the 44px minimum measured on the interactive element's bounding box in CSS pixels? How is "interactive area" measured/validated (automated test, visual inspection, design review)?
4. **Size variants:** Which sizes of Button and Icon Button count as "small" (for example, a specific `Size=` value), and are Tag remove controls in all Tag variants covered?
5. **Adjacent control overlap:** How should overlapping hit areas be handled when small controls are placed close together (for example, in dense tables or toolbars)? Is a maximum overlap or minimum spacing required?
6. **Focus indication:** Should the keyboard focus ring cover the visible control only or the extended hit area?
7. **Visual feedback:** Should hover/pressed/active states apply to the full 44px hit area or only the visible control?
8. **Label placement:** For Checkbox, Radio and Switch, is the label always present? How should the hit area behave when a control has no label (for example, a Checkbox in a table row)?
9. **Checkbox/Radio/Switch label position:** Does the label-inside-hit-area rule apply to labels on either side of the control and across wrapped multi-line labels?
10. **Retrofit scope in Cash Intelligence:** Which existing Cash Intelligence UI usages of these controls require updating, and does the vendored Prism copy (TM-07) need to be refreshed to receive this change?
11. **Verification ownership:** Who verifies this behavior (developer harness tests vs. QA in a deployed environment), given the harness is for developer verification only (`harness-intent.md`)?

## Source References

- Feature ID / Reference: 10766
- User story: AF-153 — "As a user, I want small controls to have a full-size touch target so that I can activate them reliably without enlarging their icons" (State: New), including its five Acceptance Criteria and Out-of-scope statement
- BRD references: none provided
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/repo-manifest.yaml`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`