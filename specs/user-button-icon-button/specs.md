# Feature: As a user, I want Button and Icon Button to offer the defined variants, with primary, secondary and tertiary as emphasis levels on the primary blue ramp, so that action hierarchy is clear and consistent
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Button and Icon Button express action hierarchy through a single `variant` input. This feature delivers a defined, shared set of seven variants on both components: `primary`, `secondary`, `tertiary`, `secondary-neutral`, `tertiary-neutral`, `danger` and `success`. The `primary`, `secondary` and `tertiary` variants are three emphasis levels drawn from the primary blue ramp. No variant hierarchy is built from the `bg/secondary/default` or `bg/tertiary/default` tokens, which belong to the teal and navy accent roles.

The problem solved is ambiguity in action hierarchy. The words "secondary" and "tertiary" can be read as colour roles (teal, navy) or as emphasis levels. This feature fixes the meaning as emphasis levels on the primary blue ramp, so users see a consistent action hierarchy across the Cash Intelligence UI.

Expected outcome: a user sees the same visual hierarchy for equivalent actions on every page. Developers select a variant by name and get the specified rendering.

## Scope

**In scope**
- A `variant` input on Button accepting exactly: `primary`, `secondary`, `tertiary`, `secondary-neutral`, `tertiary-neutral`, `danger`, `success`.
- A `variant` input on Icon Button accepting the same seven values.
- Rendering of `primary`, `secondary` and `tertiary` as three emphasis levels on the primary blue ramp.
- A prohibition on building the Button / Icon Button variant hierarchy from `bg/secondary/default` or `bg/tertiary/default`.
- Naming of the variant property and values per the Prism naming rules (`Variant=Primary`, and so on).

**Out of scope**
- The semantics of the `danger` and `success` variants (covered by a separate story); this spec only requires that both components accept and render those two values.
- Size, state (hover, pressed, disabled, focus) and icon-placement behaviour, except where a rule below applies to variants.
- Any page-level use of the buttons in Cash Intelligence pages (dashboard, inventory, etc.).
- Exact colour values and ramp step assignments per variant and state (see Open Questions).

## Application Type & Platform Context

- User-selected architecture style: monolith.
- User-selected application types and delivery order: not provided in the source; see Open Questions.
- Platform: the Cash Intelligence micro-frontend is a React 19 web component (`kbop-cash-intelligence`) built on the vendored Prism copy (Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). Button and Icon Button are Prism components consumed by that frontend.
- TDD artifacts are excluded from this generation (job constraint).

## Actors and Permissions

| Actor | Interaction with this feature | Permission notes |
|---|---|---|
| End user (Admin, User, Service Provider) | Sees and activates buttons rendered in the variants | No variant-specific permission. Role-based page access is governed elsewhere (`automation-cash-intelligence/01-business-product/personas-and-roles.md`) and is unaffected |
| Developer / designer | Selects a variant when composing UI | None stated |

Variant selection carries no access-control meaning. Whether any variant is restricted to particular roles is not stated and is not assumed.

## Feature Development Intent

This is feature-development work on the design-system components. The behaviour to build or change:
- Both Button and Icon Button must offer the full, identical set of seven variants.
- `primary`, `secondary` and `tertiary` must be emphasis levels on the primary blue ramp, not colour roles.
- The variant hierarchy must not depend on `bg/secondary/default` or `bg/tertiary/default`.

The delivered outcome is a consistent, predictable action hierarchy that follows Prism's naming and casing rules (Golden Repo: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).

## UI Design & Interaction Contract

**Variant set (both components)**

| Variant value | Meaning (source-supported) |
|---|---|
| `primary` | Highest emphasis level, primary blue ramp |
| `secondary` | Middle emphasis level, primary blue ramp |
| `tertiary` | Lowest emphasis level, primary blue ramp |
| `secondary-neutral` | The secondary emphasis level on the neutral ramp |
| `tertiary-neutral` | The tertiary emphasis level on the neutral ramp |
| `danger` | Accepted and rendered; semantics are a separate story |
| `success` | Accepted and rendered; semantics are a separate story |

**Colour and token rules**
- `primary`, `secondary`, `tertiary` take their colours from the primary blue ramp and represent three emphasis levels.
- A "secondary button" is not teal and a "tertiary button" is not navy. The `bg/secondary/default` and `bg/tertiary/default` tokens belong to the secondary (teal) and tertiary (navy) colour roles, used for accents, tags, charts and marketing surfaces, and must not be used to build the Button / Icon Button variant hierarchy.
- The primary colour role is named `primary` everywhere; there is no `brand` token. Any `brand` reference in descriptions, comments or code is a leftover to correct.

**Naming and casing (Prism)**
- Component names are Title Case and singular: `Button`, `Icon Button`.
- The variant property is written `Property=Value`: `Variant=Primary`, `Variant=Secondary`, `Variant=Tertiary`; neutral emphasis levels are written `Secondary neutral` and `Tertiary neutral`.
- Semantic colour tokens follow `{bg|fg|border}/{family}/{role}[-{state}]` (for example `bg/primary/hover`).
- Button label text is ordinary language in sentence case (for example `Save changes`, not `Save Changes`), with no trailing colon and no terminal period on single-phrase labels.

**Interaction**
- Selecting a variant changes the rendered appearance only. Activation behaviour is not defined by this feature.
- Per-state visuals (hover, pressed, disabled, focus), layout, and Icon Button accessible-name requirements are not specified; see Open Questions.

## API Contract

Not applicable. The source defines no API operations, endpoints or schemas for this feature. This is a component-level input contract only:
- Input: `variant`, one of `primary` | `secondary` | `tertiary` | `secondary-neutral` | `tertiary-neutral` | `danger` | `success`, on both Button and Icon Button.
- Behaviour on an unsupported value is not stated; see Open Questions.

## Business Logic & Rules

- BR-1: Button and Icon Button each accept all seven variant values listed above.
- BR-2: `primary`, `secondary` and `tertiary` are emphasis levels on the primary blue ramp (three levels of the same hue family).
- BR-3: `secondary-neutral` and `tertiary-neutral` are the secondary and tertiary emphasis levels on the neutral ramp.
- BR-4: No Button or Icon Button variant hierarchy is built from `bg/secondary/default` or `bg/tertiary/default`.
- BR-5: The variant set is identical across Button and Icon Button (parity).
- BR-6: Variant semantics for `danger` and `success` are out of scope here and are not defined by this feature.

## Data Model & Validation

No persisted data entities or fields are introduced.

**Input validation (component contract)**
- `variant` must be one of the seven allowed values. Handling of an unsupported or omitted value is not stated and is not assumed; see Open Questions.
- Variant names are lowercase hyphenated at the input level (for example `secondary-neutral`); Prism design-file property values use Title / sentence case as per the naming rules.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Button shall accept each of the variants `primary`, `secondary`, `tertiary`, `secondary-neutral`, `tertiary-neutral`, `danger` and `success` and render the selected variant. |
| FR-2 | Icon Button shall accept each of the variants `primary`, `secondary`, `tertiary`, `secondary-neutral`, `tertiary-neutral`, `danger` and `success` and render the selected variant. |
| FR-3 | The `primary`, `secondary` and `tertiary` variants shall take their colours from the primary blue ramp and represent three emphasis levels. |
| FR-4 | No Button or Icon Button variant hierarchy shall be built from the `bg/secondary/default` or `bg/tertiary/default` tokens. |
| FR-5 | Button and Icon Button shall expose the same variant set (no variant available on one component and missing on the other). |
| FR-6 | Variant property naming shall follow the Prism `Property=Value` pattern, and the primary colour role shall be named `primary` (no `brand` token). |
| FR-7 | Button and Icon Button label and descriptive text shall follow Prism sentence-case rules. |

## Non-Functional Requirements

- Consistency: equivalent actions use the same variant across the product so hierarchy is predictable (feature intent).
- Naming/casing conformance: all names follow `prism-naming-and-casing.md`.
- Data hygiene: any illustrative content (labels, examples, fixtures) in the design file or docs uses fictional institution and customer data only, never real member or account data (Prism naming rule).
- Accessibility, performance and observability targets: not stated in the source; see Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance (informs implementation but adds no requirements):
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism 2.0 naming and casing, including the definition of Secondary/Tertiary as emphasis levels on the primary blue ramp and the prohibition on teal/navy role tokens for the button hierarchy.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: the frontend is a React 19 web component on the vendored Prism copy; no page other than Home is built yet.

## Acceptance Scenarios

**Scenario 1: Button renders each variant**
- Given a Button
- When the variant is set to each of `primary`, `secondary`, `tertiary`, `secondary-neutral`, `tertiary-neutral`, `danger` and `success` in turn
- Then the Button renders the selected variant each time.

**Scenario 2: Icon Button renders each variant**
- Given an Icon Button
- When the variant is set to each of the seven allowed values in turn
- Then the Icon Button renders the selected variant each time.

**Scenario 3: Blue ramp emphasis levels**
- Given Buttons rendered with `primary`, `secondary` and `tertiary`
- When their colours are inspected
- Then all three take their colours from the primary blue ramp and read as three distinct emphasis levels.

**Scenario 4: No teal/navy role tokens in the hierarchy**
- Given the Button and Icon Button variant definitions
- When their token references are inspected
- Then none of the variants uses `bg/secondary/default` or `bg/tertiary/default`.

**Scenario 5: Parity between components**
- Given the variant lists of Button and Icon Button
- When they are compared
- Then both contain exactly the same seven values.

**Scenario 6: "Secondary" is not teal (failure/misuse path)**
- Given a `secondary` Button
- When it is rendered
- Then it is not teal, and any teal-coloured result is a defect.

**Scenario 7: Naming conformance**
- Given the design-file variant property
- When it is reviewed
- Then it reads `Variant=Primary`, `Variant=Secondary`, `Variant=Tertiary` (and the neutral and status values), with no `brand` token present.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-156 / Feature 10769 | FR-1 | Button accepts all seven variants and renders the selected one | Scenario 1 |
| AF-156 / Feature 10769 | FR-2 | Icon Button accepts all seven variants and renders the selected one | Scenario 2 |
| AF-156 / Feature 10769 | FR-3, BR-2 | primary/secondary/tertiary use the primary blue ramp as three emphasis levels | Scenario 3 |
| AF-156 / Feature 10769 | FR-4, BR-4 | No hierarchy built from `bg/secondary/default` or `bg/tertiary/default` | Scenarios 4, 6 |
| AF-156 / Feature 10769 | FR-5, BR-5 | Same variant set on both components | Scenario 5 |
| Golden Repo prism-naming-and-casing.md | FR-6, FR-7 | `Property=Value` naming, `primary` role, sentence-case text | Scenario 7 |

## Open Questions

1. Application types and delivery order are not provided in the source (only monolith architecture). Which platforms and delivery sequence apply to the Button and Icon Button work?
2. Exact primary-blue-ramp step assignments (for example `color/blue/NNN` and token names) for each emphasis level and each state are not specified.
3. What do `secondary-neutral` and `tertiary-neutral` use on the neutral ramp, and which neutral steps?
4. Per-state behaviour (hover, pressed, focus, disabled, loading) for each variant is not defined.
5. What happens when `variant` is omitted or given an unsupported value (default variant, error, or fallback)?
6. Which variant is the default for Button and Icon Button when none is specified?
7. Accessibility expectations (contrast ratios per variant, focus indicator, Icon Button accessible name or tooltip) are not stated.
8. Whether Icon Button supports all variants in all sizes, and how its visual treatment differs from Button, is not stated.
9. The semantics and rendering of `danger` and `success` are deferred to a separate story; its identifier and timing are not given.
10. Guidance on how many `primary` buttons may appear per view (hierarchy usage rules) is not stated.
11. Is the source's wording "the defined variants" tied to an existing variant list in the Prism repository that should be cited here for verification?

## Source References

- Feature ID 10769: "As a user, I want Button and Icon Button to offer the defined variants, with primary, secondary and tertiary as emphasis levels on the primary blue ramp, so that action hierarchy is clear and consistent"
- User Story AF-156 (State: New), including its four Acceptance Criteria and Description (context, desired state, key functionality, technical considerations, out of scope)
- Golden Repo: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (Prism 2.0 naming and casing: component names, `Property=Value` variants, `primary` role, emphasis-level definition of Secondary/Tertiary, sentence case rules)
- Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (frontend is a React 19 web component on the vendored Prism copy)
- Golden Repo: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (role context; no variant-specific permissions)
- Golden Repo: `cash-intelligence-golden-repo/repo-manifest.yaml` (Prism UI context pack reference)