# Feature: As a user, I want the disabled foreground token used only on disabled controls so that de-emphasised text stays readable
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The design system binds foreground colour by semantic role. The `fg/neutral/disabled` token marks controls that are in a disabled state, and those controls are exempt from WCAG 1.4.3 (contrast minimum). Text that is only de-emphasised (helper, secondary or supporting text) is not exempt, so it must be bound to `fg/neutral/subtle`, which is evaluated against 1.4.3.

This feature makes the token binding unambiguous and verifiable:

- `fg/neutral/disabled` is used on disabled controls and nowhere else.
- De-emphasised text that is not part of a disabled control uses `fg/neutral/subtle`.
- A review of component and page token bindings finds no use of `fg/neutral/disabled` outside disabled controls.

Expected outcome: de-emphasised text remains readable and meets the 1.4.3 contrast requirement, while disabled controls keep their exempt, visually muted treatment.

## Scope

**In scope**

- Binding `fg/neutral/disabled` to the foreground of every control in a disabled state.
- Binding `fg/neutral/subtle` to de-emphasised text (helper, secondary, supporting) that is not part of a disabled control.
- Reviewing component and page token bindings to confirm `fg/neutral/disabled` has no use outside disabled controls.
- Evaluating `fg/neutral/subtle` text against WCAG 1.4.3, with disabled controls treated as exempt.

**Out of scope** (per the user story)

- Changing the colour values of either token.
- Creating new foreground tokens.

## Application Type & Platform Context

- User-selected architecture style: monolith (configuration only).
- No user-selected application types or admitted job-settings application-type classification are present in the source context. A non-normative heuristic hint suggests a web application; it is not source-backed evidence. See Open Questions.
- The affected surface is the Prism 2.0 design-system token layer and the components and pages that bind it, including the Cash Intelligence frontend (`frontend/`), which uses the vendored Prism copy (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).

## Actors and Permissions

- **User**: the story's actor, who perceives readable de-emphasised text and recognisably disabled controls. No role-based permission differences are stated.
- **Design-system and frontend contributors**: the people who bind tokens to components and pages and perform the binding review. Their roles and approval permissions are not stated (see Open Questions).
- Cash Intelligence roles (Admin, User, Service Provider) do not alter token binding; no role-specific behaviour is supported by the source.

## Feature Development Intent

This is feature-development work to correct and constrain semantic token usage. The behaviour to be built or changed is:

1. Disabled controls bind their foreground to `fg/neutral/disabled`.
2. De-emphasised, non-disabled text binds to `fg/neutral/subtle`.
3. Any existing binding of `fg/neutral/disabled` to de-emphasised text is rebound to `fg/neutral/subtle`.

The delivered outcome is a design-system and UI state in which token role, not visual similarity of colour values, determines which token is applied.

## UI Design & Interaction Contract

**Token roles**

| Token | Applies to | Contrast treatment |
|---|---|---|
| `fg/neutral/disabled` | Foreground of controls in a disabled state only | Exempt from WCAG 1.4.3 |
| `fg/neutral/subtle` | De-emphasised text (helper, secondary, supporting) not part of a disabled control | Evaluated against WCAG 1.4.3 |

**Rules**

- Tokens are bound by semantic role, not by visual similarity of the colour values.
- A control that is not disabled never uses `fg/neutral/disabled`, even if its design looks muted.
- Helper, secondary or supporting text never uses `fg/neutral/disabled`.

**Naming**

- Token names follow the design-system convention: slash-separated hierarchy with lowercase segments. Semantic colours follow `{bg|fg|border}/{family}/{role}[-{state}]`, so `fg/neutral/disabled` and `fg/neutral/subtle` conform. Hyphens join words within a single segment (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).
- Text in labels, headings, messages and helper text is sentence case; this feature does not change copy.

**Screens, states and navigation**

- No new screens, navigation or copy are introduced. Specific screens and components affected are not enumerated in the source (see Open Questions).

## API Contract

Not applicable. The source describes no API operations, inputs, outputs or integration behaviour for this feature. No endpoints, schemas, jobs or queues are introduced.

## Business Logic & Rules

- **BR-1**: `fg/neutral/disabled` is applied only to controls in a disabled state.
- **BR-2**: Every disabled control uses `fg/neutral/disabled` for its foreground.
- **BR-3**: De-emphasised text that is not part of a disabled control uses `fg/neutral/subtle`.
- **BR-4**: No de-emphasised text (helper, secondary or supporting) is bound to `fg/neutral/disabled`.
- **BR-5**: Text bound to `fg/neutral/subtle` is evaluated against the WCAG 1.4.3 contrast requirement; disabled controls are treated as exempt.
- **BR-6**: Token selection is by semantic role, not by visual similarity of colour values.

## Data Model & Validation

- No persisted entities or fields are introduced.
- The two tokens are existing design-system semantic colour variables named by hierarchy. Their colour values are unchanged by this feature.
- **Validation (binding review)**: every component and page token binding of `fg/neutral/disabled` is checked to belong to a disabled control; any binding on other text is a defect.
- **Validation (naming)**: token names conform to the lowercase, slash-separated naming convention.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | `fg/neutral/disabled` shall be applied only to controls that are in a disabled state. |
| FR-2 | Every disabled control shall use `fg/neutral/disabled` for its foreground. |
| FR-3 | De-emphasised text that is not part of a disabled control shall use `fg/neutral/subtle`. |
| FR-4 | No de-emphasised text, including helper, secondary and supporting text, shall be bound to `fg/neutral/disabled`. |
| FR-5 | Text bound to `fg/neutral/subtle` shall be evaluated against the WCAG 1.4.3 contrast requirement, and disabled controls shall be treated as exempt. |
| FR-6 | A review of component and page token bindings shall find no use of `fg/neutral/disabled` outside disabled controls. |
| FR-7 | Token binding shall be by semantic role and not by visual similarity of colour values. |

## Non-Functional Requirements

- **Accessibility**: de-emphasised text bound to `fg/neutral/subtle` must meet WCAG 1.4.3 (contrast minimum); disabled controls are exempt.
- **Consistency and maintainability**: token names follow the design-system naming convention (lowercase, slash-separated hierarchy).
- **Verifiability**: token bindings must be reviewable at component and page level so that FR-6 can be confirmed.
- No performance, security or observability requirements are supported by the source for this feature.

## Applicable Engineering Guidance

Non-normative engineering guidance, drawn from explicitly selected Golden Repo files. It informs implementation and is not a requirement of this specification.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (non-normative): semantic colour tokens follow `{bg|fg|border}/{family}/{role}[-{state}]`; slashes make the hierarchy and hyphens join words inside one segment; UI language uses sentence case. This file is a verbatim copy of the Prism `casing.md`; where it differs from the Prism repository, the repository wins.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (non-normative): the `frontend/` micro-frontend is built on the vendored Prism copy; stories touching an existing item should extend the existing module and path rather than plan it anew.

## Acceptance Scenarios

**Scenario 1: Disabled control uses the disabled token**
- Given a control in a disabled state
- When its foreground token binding is inspected
- Then its foreground is bound to `fg/neutral/disabled`.

**Scenario 2: Every disabled control is covered**
- Given the set of all controls in a disabled state across components and pages
- When their foreground bindings are reviewed
- Then each one uses `fg/neutral/disabled`.

**Scenario 3: De-emphasised text uses the subtle token**
- Given helper, secondary or supporting text that is not part of a disabled control
- When its foreground token binding is inspected
- Then it is bound to `fg/neutral/subtle`.

**Scenario 4: De-emphasised text is never bound to the disabled token**
- Given any de-emphasised text, such as helper, secondary or supporting text
- When its foreground token binding is inspected
- Then it is not bound to `fg/neutral/disabled`.

**Scenario 5: Contrast evaluation treats the tokens differently**
- Given text bound to `fg/neutral/subtle` and a disabled control bound to `fg/neutral/disabled`
- When WCAG 1.4.3 contrast is evaluated
- Then the `fg/neutral/subtle` text is evaluated against the requirement and the disabled control is treated as exempt.

**Scenario 6: Binding review finds no misuse**
- Given the component and page token bindings
- When a review searches for `fg/neutral/disabled`
- Then no use is found outside disabled controls.

**Scenario 7 (failure path): Misused disabled token is detected**
- Given de-emphasised, non-disabled text bound to `fg/neutral/disabled`
- When the binding review runs
- Then the binding is reported as a defect and must be rebound to `fg/neutral/subtle`.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-149 | FR-1 `fg/neutral/disabled` only on disabled controls | AC1: token applied only to controls in a disabled state | Scenario 1, 7 |
| US AF-149 | FR-2 every disabled control uses `fg/neutral/disabled` | AC2: every disabled control uses it for its foreground | Scenario 1, 2 |
| US AF-149 | FR-3 de-emphasised non-disabled text uses `fg/neutral/subtle` | AC3: de-emphasised text outside disabled controls uses `fg/neutral/subtle` | Scenario 3 |
| US AF-149 | FR-4 no de-emphasised text bound to `fg/neutral/disabled` | AC4: helper, secondary, supporting text not bound to it | Scenario 4, 7 |
| US AF-149 | FR-5 contrast evaluation: subtle evaluated, disabled exempt | AC5: `fg/neutral/subtle` evaluated against 1.4.3; disabled controls exempt | Scenario 5 |
| US AF-149 | FR-6 binding review finds no misuse | AC6: review finds no use outside disabled controls | Scenario 6, 7 |
| US AF-149 | FR-7 binding by semantic role | Technical considerations: bound by role, not visual similarity | Scenario 3, 4 |

## Open Questions

1. **Application type**: the user-selected application types and the admitted job-settings classification are not provided. Only a non-normative heuristic hint (web) exists. Which application types does this feature target?
2. **Affected surface**: which components and pages are in scope for the binding review? The Cash Intelligence `frontend/` is the only UI surface evident in the source, and it is described as a skeleton with a Home view. Is the review limited to that or does it cover the full Prism component library?
3. **Review mechanism**: how is the "review of component and page token bindings" performed and evidenced (manual audit, automated lint, or design-file inspection), and who owns and approves it?
4. **Definition of "disabled control" and "de-emphasised text"**: is there an enumerated list of control types and text styles, or is classification decided case by case?
5. **Contrast threshold for `fg/neutral/subtle`**: the source cites WCAG 1.4.3 but does not state the target ratio or the surfaces (background tokens) against which it is measured. Which backgrounds apply?
6. **Remediation**: is rebinding existing misuse in scope for this story, or only detection and reporting?
7. **Source consistency**: the user story is confirmed in scope, but its governing design-system rules live in the Prism repository; confirm that no Prism-side token-usage guidance beyond naming and casing exists and should be cited.

## Source References

- Feature ID / Reference: 10762 — "As a user, I want the disabled foreground token used only on disabled controls so that de-emphasised text stays readable"
- User story: US AF-149 (acceptance criteria 1–6, description, key functionality, technical considerations, out of scope)
- BRD references: none supplied in the source context
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`