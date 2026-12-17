# Feature: As a user, I want load-bearing boundaries, controls and errors to use strong, interactive or tone borders so that I can always perceive them
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

This feature establishes a border-token usage rule for Prism-based Cash Intelligence UI: the subtle and default neutral border tokens are low-emphasis and used only for decoration, while anything that carries meaning (a control boundary, a meaningful container boundary, an error indication) uses the strong neutral token, the interactive neutral token, or a tone border.

The problem it solves is perceivability. If a boundary, control or error is signalled only by a low-emphasis neutral border, a user may be unable to perceive it. The expected outcome is that removing every subtle and default neutral border from a screen leaves each control, boundary and error still identifiable.

This spec concerns a cross-cutting design-system convention applied to the Cash Intelligence UI (a micro-frontend built on Prism React). It does not add pages, API operations, or data.

## Scope

**In scope**
- Rules governing which Prism border tokens may be used for: decorative separators; control boundaries; meaningful container boundaries; error indication.
- Verification that existing and new Cash Intelligence UI surfaces comply with those rules.

**Out of scope**
- Certifying conformance to WCAG or to any law or regulation (stated explicitly in the user story: Prism is an authoring target).
- Defining new border tokens, token values, or colour contrast ratios (no values are given in the source).
- New pages, widgets, API operations, data fields, or business logic.
- TDD test artifacts and delivery timelines (per generation constraints).

## Application Type & Platform Context

- Heuristic hint only (non-normative): web. No user-selected application types or admitted job-settings classification were provided in the source context.
- User-selected architecture style: monolith (configuration only).
- The Golden Repo states that the Cash Intelligence UI is a React web component (`kbop-cash-intelligence`) on the Prism React library, served by the `api` unit; the dashboard replaces the Home view and no other page is built yet (`code-repo-baseline.md`). This spec therefore applies to the current skeleton and all subsequently built pages.
- Whether this feature also applies to non-web surfaces is not stated (see Open Questions).

## Actors and Permissions

| Actor | Relationship to this feature |
|---|---|
| User (any CI role: Admin, User, Service Provider) | Perceives borders, controls and errors; the rule applies identically to all roles. |
| Designer / front-end developer | Applies border tokens when authoring or changing UI. |

The feature introduces no permission, role or access-scope changes. Role definitions are those in `personas-and-roles.md` and are unchanged.

## Feature Development Intent

This is feature-development work that constrains how Prism border tokens are chosen in the CI frontend. The behavior to be built or changed is the assignment of border tokens to UI elements by meaning:

- Decorative element → subtle or default neutral token permitted.
- Meaningful boundary, control or error → strong neutral, interactive neutral, or tone border required.

The delivered outcome is a UI in which no boundary, control or error depends solely on a subtle or default neutral border.

## UI Design & Interaction Contract

**Border token classes (as named in the source)**
- Subtle neutral border token — decoration only.
- Default neutral border token — decoration only.
- Strong neutral border token — permitted for meaningful boundaries.
- Interactive neutral border token — permitted for meaningful boundaries.
- Tone border — permitted for meaningful boundaries and required for error indication.

**Rules**
1. Subtle and default neutral border tokens are used only on decorative separators.
2. A control whose boundary is its only visual cue uses the strong neutral, interactive neutral or a tone border, never the subtle or default neutral token.
3. A field in an error state shows a tone border; the error does not depend on a subtle or default neutral border.
4. A container boundary that carries meaning uses the strong neutral, interactive neutral or a tone border.
5. Decorative neutral borders are never the only signal of a boundary, control or error.
6. Removing every subtle and default neutral border from a screen leaves each control, boundary and error still identifiable.

**Naming and copy conventions (applicable Golden Repo guidance)**
- Semantic border tokens follow the pattern `border/{family}/{role}[-{state}]` (for example `border/neutral/...`), with slashes forming hierarchy and hyphens joining words within a segment (`prism-naming-and-casing.md`). The exact token names for subtle, default, strong, interactive and tone borders are not stated in the source (see Open Questions).
- Any error message shown alongside a tone-bordered field is ordinary language: sentence case, no terminal period on single-phrase text, and it states how to fix the problem (for example, "Enter a date in DD / MM / YYYY format", not "Invalid date") (`prism-naming-and-casing.md`).
- Illustrative content used in examples or fixtures stays fictional; no real member or account data (`prism-naming-and-casing.md`).

**Not specified by source:** specific screens, components, states, hover/focus behavior, border widths, colour values, or contrast ratios.

## API Contract

Not applicable. This feature changes presentation only. No API operations, inputs, outputs, errors or integrations are introduced or modified. (The existing `ci-service` contract in `ci-service-api.openapi.yaml` is unaffected.)

## Business Logic & Rules

- BR-1: Border-token selection is determined by the meaning the border carries: decorative vs. load-bearing.
- BR-2: Decorative borders may use the subtle or default neutral tokens; load-bearing borders may not.
- BR-3: Error indication is conveyed by a tone border and never left to a neutral border.
- BR-4: A decorative neutral border can never be the sole signal of a boundary, control or error.
- BR-5 (verification rule): a screen is compliant if, with all subtle and default neutral borders removed, every control, meaningful boundary and error remains identifiable.

## Data Model & Validation

No entities, fields, reference data or retention expectations are introduced. The only validation is the design-compliance check in BR-5. No data is persisted.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The UI shall use the subtle or default neutral border token only on decorative separators. | AF-151 AC1 |
| FR-2 | A control whose boundary is its only visual cue shall use the strong neutral, interactive neutral or a tone border, and shall not use the subtle or default neutral token. | AF-151 AC2 |
| FR-3 | A field in an error state shall show a tone border. | AF-151 AC3 |
| FR-4 | The indication of an error shall not depend on a subtle or default neutral border. | AF-151 AC3 |
| FR-5 | A container boundary that carries meaning shall use the strong neutral, interactive neutral or a tone border. | AF-151 AC4 |
| FR-6 | A decorative neutral border shall never be the only signal of a boundary, control or error. | AF-151 AC5 |
| FR-7 | With every subtle and default neutral border removed from a screen, each control, boundary and error shall remain identifiable. | AF-151 AC6 |
| FR-8 | Error messages accompanying tone-bordered fields shall follow Prism sentence-case copy conventions and tell the user how to fix the problem. | `prism-naming-and-casing.md` (applicable guidance) |

## Non-Functional Requirements

- NFR-1 (Perceivability): Load-bearing boundaries, controls and errors must be perceivable without reliance on low-emphasis decorative borders (intent of the feature).
- NFR-2 (Non-certification): The work makes no claim of WCAG or legal/regulatory conformance; verification is limited to the stated acceptance criteria.
- NFR-3 (Consistency): Token usage follows Prism's naming conventions so that the border family and role are identifiable from the token name.

No performance, reliability, security, compliance or observability requirements are stated in the source.

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of the below is promoted to a requirement.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism token naming pattern (`{bg|fg|border}/{family}/{role}[-{state}]`), sentence-case copy rules, error-message guidance, fictional-data rule.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — current frontend state: React 19 web component on a vendored Prism copy (TM-07); Home view is the only built view.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` — developers verify their own deliveries in the harness (Playwright browser lane, Vitest unit lane); QA verifies in a real environment (DEC-031).

## Acceptance Scenarios

**Scenario 1: Decorative separator (happy path)**
- Given a screen containing a purely decorative divider
- When the divider is rendered
- Then it may use the subtle or default neutral border token.

**Scenario 2: Control boundary as only visual cue**
- Given a control whose boundary is its only visual cue
- When the control is rendered
- Then its border uses the strong neutral, interactive neutral or a tone border
- And it does not use the subtle or default neutral token.

**Scenario 3: Field in error state**
- Given a field in an error state
- When the field is rendered
- Then it shows a tone border
- And the error indication does not rely on a subtle or default neutral border.

**Scenario 4: Meaningful container boundary**
- Given a container whose boundary carries meaning
- When the container is rendered
- Then its boundary uses the strong neutral, interactive neutral or a tone border.

**Scenario 5: Decorative border is never the sole signal (failure path)**
- Given an element whose boundary, control identity or error is signalled only by a subtle or default neutral border
- When the screen is reviewed against this spec
- Then the element is non-compliant and must be changed to a strong neutral, interactive neutral or tone border.

**Scenario 6: Border-removal check**
- Given a screen
- When every subtle and default neutral border is removed
- Then each control, meaningful boundary and error is still identifiable.

**Scenario 7: Error copy**
- Given a tone-bordered field displaying an error message
- When the message is shown
- Then it is in sentence case and states how to fix the problem.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-151 | FR-1 | Neutral subtle/default border used only on decorative separators | Scenario 1 |
| AF-151 | FR-2 | Control with boundary as only cue uses strong/interactive/tone border | Scenario 2 |
| AF-151 | FR-3, FR-4 | Error field shows tone border; error not dependent on neutral border | Scenario 3 |
| AF-151 | FR-5 | Meaningful container boundary uses strong/interactive/tone border | Scenario 4 |
| AF-151 | FR-6 | Decorative neutral borders never the only signal | Scenario 5 |
| AF-151 | FR-7 | Removing subtle/default neutral borders leaves all signals identifiable | Scenario 6 |
| AF-151 (guidance) | FR-8 | Error copy conventions (Golden Repo) | Scenario 7 |

## Open Questions

1. **Token names and values:** What are the exact Prism token names (and resolved values) for the subtle neutral, default neutral, strong neutral, interactive neutral and tone borders? The source names them only descriptively.
2. **Tone definitions:** Which tones qualify as "a tone border" (for example error/danger vs. other tones), and which tone is mandated for error state?
3. **Scope of screens:** The Golden Repo states only the Home view is built and other pages are not started. Does this feature apply only to the current skeleton, to all pages as they are built, or to a defined component inventory?
4. **Decorative vs. load-bearing classification:** Who decides whether a given border is decorative or load-bearing, and is there a reviewable inventory or checklist?
5. **Verification method:** How is AC6 (border-removal check) to be verified — manual review, automated visual/DOM check, or both — and in which lane (developer harness Playwright/Vitest vs. QA in a real environment)?
6. **Interaction states:** Do the rules also govern hover, focus, disabled and selected states of controls? The source does not say.
7. **Non-web surfaces:** Does this apply to printable outputs such as the branded audit report (`export-and-report-specifications.md`), or to web UI only?
8. **Vendored Prism copy:** Does the vendored Prism copy (TM-07) already expose the required border tokens, or must they be added/updated?
9. **Application type confirmation:** No user-selected application types or admitted job-settings classification were provided; confirm web is the sole target.

## Source References

- Feature: 10764 — "As a user, I want load-bearing boundaries, controls and errors to use strong, interactive or tone borders so that I can always perceive them"
- User story: AF-151 (acceptance criteria 1–6, description, out-of-scope statement on WCAG/legal conformance)
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` (referenced only to frame the Open Question on printable outputs)
  - `cash-intelligence-golden-repo/astra.yaml` and `cash-intelligence-golden-repo/repo-manifest.yaml` (Prism UI context pack reference; no further Prism token detail available in the provided text)
- Not applicable to this feature (reviewed, not used): API contract, audit/security, data/DDL, freshness, forecasting and requirement registers for other pages.