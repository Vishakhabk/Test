# Feature: As a cash operations user, I want each screen composed around the work being done so that I am not presented with a grid of equal cards
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence (CI) is a web analytics product for cash operations. This feature requires every Cash Intelligence screen to be composed around the work the user does on it, instead of presenting a uniform grid of equal-weight cards. Each screen design must state the work being done on it and the composition chosen for it, make primary work visually more prominent than supporting content, and place the destructive actions, irreversible submissions and money movement already identified for that screen according to the chosen composition.

The problem solved: a grid of equal cards gives all content the same weight regardless of task, which hides the primary work. The expected outcome is that each screen's emphasis and placement reflect the user's task and the high-risk actions already identified.

This specification is a design-composition contract. It governs how screens are composed and documented. It does not add new pages, data or business rules.

## Scope

**In scope**
- A per-screen design statement of (a) the work being done on the screen and (b) the composition chosen for it.
- A rule that a screen is not composed as a grid of equal cards unless the work justifies equal weighting.
- A rule that primary work on a screen is visually more prominent than supporting content.
- Placement of destructive actions, irreversible submissions and money movement, once identified for a screen, according to that screen's chosen composition.
- Application to the Cash Intelligence screens named in the source catalog: Dashboard, Current Device Inventory, Historic EOD Inventory, ATM Cash Replenish History, Cash Order Management, Overstock Analysis, TCR/TCD Maintenance Status, ATM Usage, TCR/TCD Usage and Health, Branch Cash Positioning, Settings and Profile.

**Out of scope**
- Identifying which actions are destructive, irreversible or money movement. That is covered separately (feature source, OUT OF SCOPE).
- New pages, new widgets, new data fields or changes to business rules, thresholds or classification logic.
- Production delivery timelines or sprint calendars, and TDD test artifacts (job constraints).
- Governance and design-system documents themselves; this spec only consumes the Prism naming and casing conventions that apply to screen copy.

## Application Type & Platform Context

- User-selected architecture style: monolith (job configuration only).
- User-selected application types / admitted job-settings classification: not provided in the job settings. A heuristic hint suggests web, but it is not evidence. The Golden Repo describes a React web component (`kbop-cash-intelligence`) served by the api unit on the vendored Prism copy (`code-repo-baseline.md`), which is non-normative here. See Open Questions.
- Delivery order: not stated in the backlog. See Open Questions.

## Actors and Permissions

| Actor | Source | Relevance to this feature |
|---|---|---|
| Cash operations user | Feature and user story AF-166; `personas-and-roles.md` (a descriptive actor label, not mapped to a role by the source, OQ-012) | Primary beneficiary of task-composed screens |
| Admin | `personas-and-roles.md` | Access to all analytics pages and the Admin section including Settings |
| User | `personas-and-roles.md` | Access to all analytics pages; no Admin section or Settings |
| Service Provider | `personas-and-roles.md` | Access only to TCR/TCD Maintenance Status and TCR/TCD Usage and Health; other routes redirect to TCR/TCD Maintenance Status |

Composition rules apply to every screen a role can reach. Role-based visibility of pages is unchanged by this feature. Which screens a given actor sees is determined by the existing role rules.

## Feature Development Intent

This is feature-development work on the screen design of Cash Intelligence. Today a uniform grid of equal cards gives all content the same weight regardless of task. The behavior to build or change is that, for each screen, the composition is chosen from the work the user performs on it, with emphasis and placement reflecting that work and the already-identified high-risk actions. The delivered outcome is a documented work statement and composition per screen, and screens that follow those compositions.

## UI Design & Interaction Contract

**Composition statement (per screen)**
- Each screen design MUST state (1) the work being done on that screen and (2) the composition chosen for it.
- The composition MUST be derived from the stated work.

**Hierarchy and emphasis**
- Primary work on a screen MUST be visually more prominent than supporting content.
- A screen MUST NOT be composed as a grid of equal cards unless the work being done justifies equal weighting; the justification MUST be stated in the screen's composition statement.

**High-risk action placement**
- Destructive actions, irreversible submissions and money movement identified for a screen MUST be placed according to the chosen composition for that screen. Their identification is out of scope and consumed as an input.

**Screen-copy conventions that apply (Prism naming and casing, non-normative engineering guidance)**
- Labels, headings, buttons, messages, tooltips and descriptions use sentence case; names of components and pages use Title Case.
- No trailing colons on form labels; no terminal period on labels, buttons, badges or single-phrase helper text.
- Error messages say how to fix the problem.
- Numerals are used for countable items.

**Existing screen facts (from source) that composition must respect**
- The Dashboard is an at-a-glance landing page summarizing cash operations across all views and linking to each detailed page, composed of seven clickable summary widgets driven by configurable thresholds in Settings (`product-overview.md`, `page-and-widget-catalog.md`). Whether those seven widgets are justified as equal-weight is a per-screen decision to be stated in its composition statement, not assumed here.
- Page routes, titles and widget-to-page mapping are as listed in `page-and-widget-catalog.md`.
- Screen-specific compositions, layouts and visual treatments are not defined in the source. See Open Questions.

## API Contract

No API operations, inputs, outputs or errors are specified for this feature in the source context. This feature changes screen composition and does not introduce or alter endpoints. Anything beyond that is an Open Question.

## Business Logic & Rules

- BR-1: A screen's composition is derived from the work performed on it, not from a default layout.
- BR-2: Equal weighting of content (a grid of equal cards) is permitted only when the work being done justifies it, and that justification is stated.
- BR-3: Primary work outranks supporting content in visual prominence.
- BR-4: Placement of destructive actions, irreversible submissions and money movement follows the screen's chosen composition.
- BR-5: Existing business rules, thresholds, classification and flagging logic are unchanged by this feature.

## Data Model & Validation

This feature introduces no new entities or fields. The only new artifact is documentation per screen: a work statement and a composition statement (and, where equal weighting is used, its justification). The shape and storage location of this documentation are not specified in the source and are listed under Open Questions.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | Each screen design states the work being done on that screen. | AF-166 AC1 |
| FR-2 | Each screen design states the composition chosen for that screen. | AF-166 AC1 |
| FR-3 | The composition of a screen is derived from its stated work. | AF-166 description (Key functionality) |
| FR-4 | A screen is not composed as a grid of equal cards unless the work being done justifies equal weighting, and the justification is stated. | AF-166 AC2 |
| FR-5 | Primary work on a screen is visually more prominent than supporting content. | AF-166 AC3 |
| FR-6 | Destructive actions, irreversible submissions and money movement identified for a screen are placed according to that screen's chosen composition. | AF-166 AC4 |
| FR-7 | Screen copy follows sentence-case and Title Case naming conventions. | `prism-naming-and-casing.md` (non-normative guidance) |

## Non-Functional Requirements

No performance, reliability, security, compliance or operational requirements are stated in the source for this feature. The following apply by reference to the feature's design intent and are testable by design review:
- NFR-1 (Design consistency): the work and composition statements exist for 100% of in-scope screens before the screen is considered complete.
- NFR-2 (Accessibility): accessibility expectations for the chosen compositions are not stated in the source and are an Open Question.

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of the following is promoted to a requirement.

- Prism 2.0 naming and casing conventions (sentence case for ordinary language; Title Case for names): `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`.
- The micro-frontend skeleton and vendored Prism copy (the current Home view is a partial skeleton and no other page is built): `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`.
- Pages, routes and device-scope notes for the screens in scope: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`.
- Role-based page access: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`.
- Golden Repo governance stating draft status and that unknowns remain Open Questions: `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`.

## Acceptance Scenarios

**Scenario 1: Work and composition stated (happy path)**
- Given a Cash Intelligence screen design is prepared
- When the design is reviewed
- Then it states the work being done on the screen and the composition chosen for it

**Scenario 2: Composition derived from work**
- Given a screen's stated work
- When its composition is reviewed
- Then the composition (emphasis and placement) reflects that work

**Scenario 3: No unjustified grid of equal cards**
- Given a screen composed as a grid of equal cards
- When the design is reviewed
- Then the screen's composition statement justifies equal weighting from the work being done, otherwise the design is rejected

**Scenario 4: Primary work is more prominent**
- Given a screen with primary work and supporting content
- When the screen is rendered
- Then the primary work is visually more prominent than the supporting content

**Scenario 5: High-risk actions placed by composition**
- Given a screen with identified destructive actions, irreversible submissions or money movement
- When the screen is composed
- Then those actions are placed according to the chosen composition for that screen

**Scenario 6: Equal weighting justified (alternate path)**
- Given a screen whose work is a set of equally important parallel summaries
- When the composition is documented
- Then a grid of equal cards is permitted and the justification is stated in the composition statement

**Scenario 7: Missing statement (failure path)**
- Given a screen design with no stated work or composition
- When the design is reviewed
- Then it fails review until both are stated

**Scenario 8: Screen with no identified high-risk actions**
- Given a screen with no identified destructive actions, irreversible submissions or money movement
- When the composition is reviewed
- Then no high-risk placement is required and the other composition rules still apply

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-166 AC1 | FR-1, FR-2: state work and composition per screen | Scenarios 1, 7 | Design review of each screen's composition statement |
| AF-166 AC2 | FR-4: no unjustified grid of equal cards | Scenarios 3, 6 | Design review; justification present where equal weighting is used |
| AF-166 AC3 | FR-5: primary work more prominent | Scenario 4 | Visual review of rendered screen |
| AF-166 AC4 | FR-6: high-risk actions placed by composition | Scenarios 5, 8 | Design review against the identified high-risk action list |
| AF-166 Description | FR-3: composition derived from work | Scenario 2 | Design review |
| `prism-naming-and-casing.md` | FR-7: screen copy conventions | Scenarios 1, 4 | Copy review (guidance only) |

## Open Questions

1. Which user-selected application types and delivery order apply to this job? None are stated in the job settings. The Golden Repo's React/Prism web component is non-normative here.
2. What are the per-screen "work being done" statements and chosen compositions for each Cash Intelligence screen? None are defined in the source.
3. Which screens, if any, are justified as equal-weighted? Does the Dashboard's seven-widget summary qualify? The source does not decide.
4. What objective criteria define "visually more prominent" (size, position, contrast, weight)? The source gives none.
5. Where are the work and composition statements recorded (design file, spec, repository), and in what format?
6. What is the authoritative list of destructive actions, irreversible submissions and money movement per screen? This is covered by a separate feature and its output is an input here.
7. Are there responsive, accessibility (including keyboard order and focus for high-risk actions) or confirmation-pattern expectations for the chosen compositions? None are stated.
8. Do the composition rules apply to routes whose page titles or routes are unresolved in the source (OQ-003, OQ-004)?
9. Which role labels (cash operations user, analyst, service coordinator) map to Admin, User or Service Provider (OQ-012)?
10. How should this requirement be verified before the pages themselves are built, given that only the Home view skeleton exists in the code baseline?

## Source References

- Feature 10779 (feature reference 10779): "As a cash operations user, I want each screen composed around the work being done so that I am not presented with a grid of equal cards".
- User story AF-166, including its four acceptance criteria and description (Context, Desired state, Key functionality, Out of scope).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`
- BRD references: none provided beyond the feature and user story source.