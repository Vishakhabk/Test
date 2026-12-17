# Feature: As a user, I want a focus ring that stays clearly visible in light and dark themes so that I can see which control has keyboard focus
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Keyboard users depend on the focus ring to know which control currently has focus. A ring that is too faint against its adjacent background, especially on a dark canvas, hides that position. This feature defines a keyboard focus ring whose colour keeps a contrast ratio of at least 3:1 against the adjacent background in every theme (light and dark), and whose dark-theme colour is visibly bright on a dark canvas. When a control receives keyboard focus, the ring is shown in the theme currently active.

Expected outcome: a user navigating by keyboard can always see which control has focus, in the light theme and in the dark theme.

## Scope

**In scope**
- A light-theme focus ring colour that meets a 3:1 contrast ratio against the adjacent background (US AF-152).
- A dark-theme focus ring colour that meets a 3:1 contrast ratio against the adjacent background and is visibly bright on a dark canvas (US AF-152).
- Display of the focus ring in the currently active theme when a control receives keyboard focus (US AF-152).

**Out of scope**
- Certifying conformance to WCAG or to any law or regulation. Prism is an authoring target (US AF-152).
- Any change to focus behaviour other than ring colour/visibility (for example, focus order, focus trapping, or which controls are focusable). These are not supported by the source.
- The other work-item groups named in the feature's generation constraints (widgets, device inventory, thresholds, alerts, and so on); each is specified in its own spec.
- TDD test artifacts and delivery timelines (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: monolith (job setting, configuration only).
- User-selected application types / admitted job-settings classification: not provided in the source context. See Open Questions.
- Golden Repo context: the Cash Intelligence UI is a React web component (`kbop-cash-intelligence`) built on Prism React, served by the `ci-service` api unit (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). The Golden Repo does not state whether this focus-ring work targets Prism itself or the CI frontend. See Open Questions.

## Actors and Permissions

| Actor | Relevance to this feature |
|---|---|
| Keyboard user (any signed-in CI user: Admin, User, Service Provider) | Sees the focus ring while navigating by keyboard. |

- The source states no permission or role restriction on focus-ring visibility; the behaviour is a presentation property applying to all roles (`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` lists the roles; none is excluded).
- Whether theme selection is a per-user setting, a system preference, or a tenant setting is not stated. See Open Questions.

## Feature Development Intent

This is feature-development work: build or change the focus-ring styling so that:
1. In the light theme, the ring colour meets ≥ 3:1 contrast against the adjacent background.
2. In the dark theme, the ring colour meets ≥ 3:1 contrast against the adjacent background and is bright enough to remain visible on a dark canvas.
3. On keyboard focus, the ring renders using the active theme's colour.

Delivered outcome: keyboard focus position is clearly visible in both themes.

## UI Design & Interaction Contract

**Source-supported behaviour**
- The focus ring appears when a control receives keyboard focus.
- The ring colour is theme-specific: one value for the light theme, one for the dark theme.
- The ring displayed always corresponds to the theme currently active.
- The dark-theme ring colour is visibly bright on a dark canvas.

**Design-system conventions that apply (non-normative guidance)**
- Prism token naming follows `{bg|fg|border}/{family}/{role}[-{state}]` with lowercase slash-separated names, and Title Case for component names (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). Any new or changed token for the focus ring colour should follow this pattern (for example, a `border/...` role). The exact token name is not specified by the source and is an Open Question.
- The primary colour role is `primary`; there is no `brand` token (same file).

**Not specified by the source (see Open Questions)**
- Ring width, offset, style, shape, and radius.
- Exact colour values for either theme.
- Which components and controls the ring applies to.
- How the theme is selected or switched.
- Whether a focus ring is shown on mouse/pointer focus.

## API Contract

No API operations, inputs, outputs, errors, or integration behaviour are supported by the source for this feature. The feature is a presentation concern. No endpoints are defined.

## Business Logic & Rules

- BR-1: In the light theme, focus ring contrast against the adjacent background is ≥ 3:1.
- BR-2: In the dark theme, focus ring contrast against the adjacent background is ≥ 3:1.
- BR-3: The dark-theme ring colour is visibly bright on a dark canvas.
- BR-4: When a control receives keyboard focus, the ring is displayed in the theme currently active.
- BR-5: The 3:1 ratio applies in every theme (US AF-152, Desired State).
- BR-6: This work does not certify conformance to WCAG or to any law or regulation (US AF-152, Out of Scope).

Exception handling: the source defines none (for example, behaviour when the adjacent background varies, is an image, or changes between states). See Open Questions.

## Data Model & Validation

No entities or fields are supported by the source. Validation applies to design values only:
- Light-theme ring colour vs adjacent background: contrast ratio ≥ 3:1.
- Dark-theme ring colour vs adjacent background: contrast ratio ≥ 3:1.
- The method for computing contrast ratio (for example, the WCAG relative-luminance formula) is not stated by the source. See Open Questions.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | When a control receives keyboard focus in the light theme, the system displays a focus ring whose contrast ratio against the adjacent background is at least 3:1. | AF-152 AC1 |
| FR-2 | When a control receives keyboard focus in the dark theme, the system displays a focus ring whose contrast ratio against the adjacent background is at least 3:1. | AF-152 AC2 |
| FR-3 | The dark-theme focus ring colour is visibly bright on a dark canvas. | AF-152 AC3 |
| FR-4 | When a control receives keyboard focus, the ring is displayed in the theme currently active. | AF-152 AC4 |
| FR-5 | The light-theme and dark-theme focus ring colours are each defined as part of the theme definitions, so that each theme supplies its own ring colour. | AF-152 Key Functionality |

## Non-Functional Requirements

- NFR-1 (Accessibility): The focus ring clears 3:1 contrast against the adjacent background in every theme (AF-152 Desired State).
- NFR-2 (Accessibility, scope limit): This work does not certify conformance to WCAG or to any law or regulation (AF-152 Out of Scope). Specs and tests must not claim such certification.
- NFR-3 (Design system): Any tokens introduced or changed should follow Prism naming and casing conventions (`prism-naming-and-casing.md`).

No performance, reliability, security, compliance, or observability requirements are stated by the source for this feature.

## Applicable Engineering Guidance

Non-normative engineering guidance, not a Functional or Non-Functional Requirement:
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism token and style naming conventions (slash hierarchy, hyphens inside a segment, `primary` not `brand`, sentence case for ordinary language). Relevant if a focus-ring token is added or renamed.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: describes the existing frontend skeleton (`frontend/`, React web component on a vendored Prism copy, Vitest and Playwright test lanes). Relevant for where UI changes and tests would live.

## Acceptance Scenarios

**Scenario 1: Light-theme contrast (AC1)**
- Given the light theme is active
- When a control receives keyboard focus
- Then a focus ring is displayed
- And its contrast ratio against the adjacent background is at least 3:1

**Scenario 2: Dark-theme contrast (AC2)**
- Given the dark theme is active
- When a control receives keyboard focus
- Then a focus ring is displayed
- And its contrast ratio against the adjacent background is at least 3:1

**Scenario 3: Dark-theme brightness (AC3)**
- Given the dark theme is active
- When a control receives keyboard focus
- Then the focus ring colour is visibly bright against the dark canvas

**Scenario 4: Ring follows the active theme (AC4)**
- Given a user is using the light theme
- When a control receives keyboard focus
- Then the ring is displayed in the light-theme ring colour
- Given the user switches to the dark theme
- When a control receives keyboard focus
- Then the ring is displayed in the dark-theme ring colour

**Failure path**
- Given a theme's ring colour measures below 3:1 against the adjacent background
- When the contrast check is performed
- Then the check fails and the colour is not accepted for that theme

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-152 | FR-1, BR-1 | AC1: ≥ 3:1 in light theme | Scenario 1; contrast check of light-theme ring token vs adjacent background |
| AF-152 | FR-2, BR-2 | AC2: ≥ 3:1 in dark theme | Scenario 2; contrast check of dark-theme ring token vs adjacent background |
| AF-152 | FR-3, BR-3 | AC3: dark-theme ring visibly bright | Scenario 3; visual review on dark canvas |
| AF-152 | FR-4, BR-4 | AC4: ring shown in active theme on keyboard focus | Scenario 4; UI test toggling theme and tabbing to a control |
| AF-152 | FR-5 | Key Functionality: per-theme ring colours | Scenario 4; token definition review |
| AF-152 | NFR-1, BR-5 | Desired State: 3:1 in every theme | Scenarios 1–2 and failure path |
| AF-152 | NFR-2, BR-6 | Out of Scope: no conformance certification | Review that specs/tests make no WCAG or legal conformance claim |

## Open Questions

1. **Colour values:** What are the exact ring colour values (or token references) for the light and dark themes?
2. **Adjacent background definition:** Which background is "adjacent" when a control sits on varying surfaces (cards, tables, filled buttons, images)? Must the ring meet 3:1 against every possible adjacent surface?
3. **Contrast method:** Which contrast-ratio formula and tooling are used to verify 3:1? The source states a ratio but not the method.
4. **"Visibly bright" criterion:** How is "visibly bright on a dark canvas" measured or verified, beyond the 3:1 ratio?
5. **Component coverage:** Which components and controls must show the ring (all interactive controls, or a defined set)? The source says "control" without listing them.
6. **Ring geometry:** What are the ring width, offset, and style, and do they differ by component?
7. **Target codebase:** Is this change made in the Prism design system, in the CI frontend (`frontend/`), or both? The out-of-scope note calls Prism an "authoring target"; the Golden Repo does not say which repository owns the focus-ring token.
8. **Theme mechanism:** How are the light and dark themes selected and switched (user setting, OS preference, tenant setting)? Does CI currently ship a dark theme?
9. **Token naming:** What is the token name and path for the focus ring, following Prism conventions?
10. **Pointer focus:** Should the ring appear on mouse/pointer focus, or only keyboard focus (for example, `:focus-visible` behaviour)?
11. **Application type / platform:** User-selected application types are not provided; confirm the delivery target (web only?).
12. **Test lane:** Which harness lane (Vitest unit, Playwright e2e) should hold the contrast and theme-switch checks? The Golden Repo lists the lanes but does not assign this feature.

## Source References

- Feature 10765: "As a user, I want a focus ring that stays clearly visible in light and dark themes so that I can see which control has keyboard focus"
- User Story AF-152 (description, acceptance criteria AC1–AC4, desired state, key functionality, out of scope)
- Feature generation constraints (monolith, TDD artifacts excluded, Open Questions carried forward, one spec per work-item group)
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- Golden Repo files selected for the job but not applicable to this feature (cash-intelligence business data, ingestion, audit, and export specifications) were intentionally not used.