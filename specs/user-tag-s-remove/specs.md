# Feature: As a user, I want a Tag's remove control to have its own accessible name so that I can identify and operate it with assistive technology
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

A Tag in the Prism design system can be removed through a dedicated remove control. Today that control has no accessible name of its own, so assistive-technology users cannot tell it apart from the Tag it belongs to. This feature gives the Tag's remove control its own accessible name, distinct from the Tag's label, that states the control removes the Tag.

Expected outcome: a user of assistive technology can identify the remove control as a separate, operable control and understand what it does before activating it.

Source: User Story AF-154 (Feature 10767).

## Scope

**In scope**
- The Tag component's remove control exposing its own accessible name to assistive technology (AF-154 AC1).
- That accessible name being different from the Tag's label text and conveying that it removes the Tag (AF-154 AC2).

**Out of scope**
- Certification of conformance to WCAG or any law or regulation (stated in the story: "Prism is an authoring target. This work does not certify conformance...").
- Behavior other than naming: how removal is performed, what happens after removal, and visual redesign of the Tag are not described by the source.
- Product feature specs for Cash Intelligence pages, widgets, ingestion, and configuration. The grouping instructions in the feature description concern other work-item groups; this spec covers only AF-154.
- TDD test artifacts and delivery timelines (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification are provided for this feature. The heuristic hint ("unknown") is not source evidence and is not relied on here.
- The Tag is a component of the Prism design system. The Golden Repo states that the Cash Intelligence micro-frontend is a React 19 web component on a Prism React copy (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`; non-normative context). Whether the Tag component is authored in the Prism repository, in Figma, or both is not stated (see Open Questions).

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| User using assistive technology | AF-154 title ("As a user... identify and operate it with assistive technology") | The only actor named by the story |

- The source states no role- or permission-based differences for this behavior. The Golden Repo roles (Admin, User, Service Provider) in `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` govern page and Settings access, not component naming. No role-specific variation is specified or implied.

## Feature Development Intent

This is feature-development work on a design-system component. The Tag's remove control currently cannot be distinguished from the Tag it belongs to by assistive technology. The work must build or change the Tag so that:
- the remove control has an accessible name of its own, and
- that name is distinct from the Tag's label and communicates "removes the Tag".

Outcome: the remove control is independently identifiable and operable by assistive-technology users.

## UI Design & Interaction Contract

**Source-supported behavior**
- The remove control is a dedicated control belonging to a Tag (AF-154 context).
- The remove control exposes an accessible name to assistive technology (AC1).
- The accessible name differs from the Tag's label and states that it removes the Tag (AC2).

**Naming and casing (Prism conventions, non-normative engineering guidance)**
- Prism specifies that ordinary-language strings, such as labels, buttons, messages, and tooltips, use sentence case (first word and proper nouns capitalized), with no terminal period on single-phrase labels. An accessible name is ordinary language and should follow this convention (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).
- Prism component names are Title Case and singular (for example `Button`, `Icon Button`); variant properties use `Property=Value` form. Layer names are property anchors and must not be renamed casually; structural layers use structural names (same file). Any layer or property added to the Tag for the remove control must follow these rules.
- The Golden Repo's illustrative-data rule applies to any example text used with the Tag: use fictional content only, never real end-customer data (same file).

**Not specified by the source (see Open Questions)**
- The exact accessible-name wording or pattern (for example, whether it includes the Tag's label).
- Whether the name is supplied by the consumer, derived from the Tag label, or fixed by the component.
- Localization behavior.
- Keyboard focus order, focus indication, and activation keys for the remove control.
- Visual treatment of the remove control.

## API Contract

Not applicable. The source describes no API operations, inputs, outputs, errors, or integration behavior for this feature. No endpoints or schemas are specified or invented.

## Business Logic & Rules

- **BL-1.** A Tag that offers removal has a dedicated remove control (AF-154 context).
- **BL-2.** The remove control's accessible name is exposed independently of the Tag's own text (AC1).
- **BL-3.** The remove control's accessible name is not identical to the Tag's label and states that the control removes the Tag (AC2).
- **BL-4.** No rule is stated for a Tag that has no remove control. Presumably it needs no remove-control name; this is not stated (see Open Questions).

## Data Model & Validation

- No entities, fields, reference data, or retention expectations are stated for this feature. No data model is invented.
- **Validation (derived from AC2):** the remove control's accessible name must (a) be non-empty, (b) not equal the Tag's label, and (c) convey a removal action. The source does not define further validation, such as length or formatting limits.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | A Tag's remove control shall expose its own accessible name to assistive technology. | AF-154 AC1 |
| FR-2 | The accessible name of the remove control shall differ from the Tag's label. | AF-154 AC2 |
| FR-3 | The accessible name of the remove control shall state that the control removes the Tag. | AF-154 AC2 |
| FR-4 | The remove control shall be identifiable by assistive technology as a control separate from the Tag it belongs to. | AF-154 context and desired state |
| FR-5 | Accessible-name strings introduced for the remove control shall follow Prism sentence-case and no-terminal-period conventions for labels. | `prism-naming-and-casing.md` (non-normative guidance) |

Open Question references: exact wording (OQ-1), Tag-label inclusion (OQ-2), and keyboard behavior (OQ-4) affect how FR-2 and FR-3 are verified in detail.

## Non-Functional Requirements

- **Accessibility:** the feature's purpose is assistive-technology support (AF-154). No specific standard, level, or assistive-technology matrix is stated.
- **Conformance claim:** none. The story states that this work does not certify conformance to WCAG or any law or regulation. Specs, release notes, and documentation produced from this feature must not assert such conformance.
- No performance, reliability, security, compliance, observability, or operational requirements are stated for this feature.

## Applicable Engineering Guidance

Non-normative engineering guidance only. These items do not create Functional or Non-Functional Requirements beyond those listed above.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism naming and casing rules (sentence case for ordinary language, Title Case singular component names, `Property=Value` variants, layer names as property anchors, fictional example data only).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: describes the existing frontend skeleton (React 19 web component on a vendored Prism copy) that a Tag change may extend.

## Acceptance Scenarios

**AS-1: Remove control exposes its own accessible name (happy path)**
- Given a Tag that includes a remove control
- When assistive technology inspects the remove control
- Then the control exposes an accessible name of its own

**AS-2: Name differs from the Tag's label and states removal (happy path)**
- Given a Tag with label text and a remove control
- When assistive technology reads the Tag's label and the remove control's accessible name
- Then the two are not identical
- And the remove control's name states that it removes the Tag

**AS-3: Control is independently identifiable (alternate path)**
- Given a user navigating a Tag with assistive technology
- When the user reaches the remove control
- Then the control is announced as distinct from the Tag, so the user can tell the Tag from the control that removes it

**AS-4: Failure condition (negative check)**
- Given a Tag whose remove control has no accessible name, or has the same name as the Tag's label
- When the acceptance check is run
- Then the Tag fails the acceptance check for AF-154

**AS-5: No conformance claim (constraint)**
- Given documentation or release material produced for this feature
- When it describes the feature's accessibility
- Then it does not state conformance to WCAG or any law or regulation

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-154 | FR-1: Remove control exposes its own accessible name | AC1: A Tag's remove control exposes its own accessible name to assistive technology | AS-1, AS-4 |
| AF-154 | FR-2: Name differs from the Tag's label | AC2: The accessible name differs from the Tag's label | AS-2, AS-4 |
| AF-154 | FR-3: Name states that it removes the Tag | AC2: The accessible name states that it removes the Tag | AS-2 |
| AF-154 | FR-4: Control identifiable as distinct from the Tag | Desired state: the remove control has its own accessible name | AS-3 |
| AF-154 | FR-5: Prism casing conventions for accessible-name strings | None (guidance-derived) | Review against `prism-naming-and-casing.md` |
| AF-154 | Out of scope: no conformance certification | Story out-of-scope statement | AS-5 |

## Open Questions

1. **OQ-1:** What is the exact accessible-name wording or pattern for the remove control (for example, "Remove" alone or "Remove {Tag label}")? The source requires only that it differ from the label and state removal.
2. **OQ-2:** Must the accessible name include the Tag's label so that multiple Tags on one page are distinguishable from each other? AC2 requires the name to differ from the label but does not say whether it may contain it.
3. **OQ-3:** Is the accessible name fixed by the component, derived from the Tag's label, or supplied by the consuming application? Is there a default if the consumer supplies none?
4. **OQ-4:** Are keyboard behavior requirements (focusability, focus order, activation keys, visible focus) in scope? AF-154 mentions "operate it with assistive technology" but its acceptance criteria cover naming only.
5. **OQ-5:** Which assistive technologies, browsers, and platforms must be verified against? None are stated.
6. **OQ-6:** Is localization required for the accessible name? Prism casing guidance is English-oriented; no locale requirement is stated.
7. **OQ-7:** Where is the Tag authored and delivered (Prism code repository, Figma library, or both), and which Prism release carries the change? The Golden Repo notes that the Prism copy in the code repository is vendored until a published release supports React 19 (non-normative).
8. **OQ-8:** Should a Tag without a remove control be unaffected? This is presumed but not stated.
9. **OQ-9:** What is the expected relationship between this story and the broader grouping of Prism design-system conventions work items named in the feature description? AF-154 is the only story selected for this feature.
10. **OQ-10:** Does any Cash Intelligence page currently use a Tag with a remove control? If so, are those usages in scope for verification? The source lists none.

## Source References

- Feature 10767: "As a user, I want a Tag's remove control to have its own accessible name so that I can identify and operate it with assistive technology" (state: New; architecture style: monolith).
- User Story AF-154 (state: New), including its context and background, desired state, key functionality, out-of-scope statement, and acceptance criteria AC1 and AC2.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (Prism naming and casing; sentence case for ordinary language; layer-name and property-anchor rules; fictional example data)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (frontend skeleton on vendored Prism copy; used as non-normative context only)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (checked; roles govern page access, not component naming, so no role-specific behavior is applied)
- Golden Repo files reviewed and not applied (no applicable rule for this feature): `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`, `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`, and the other Cash Intelligence data, architecture, and requirements files supplied.