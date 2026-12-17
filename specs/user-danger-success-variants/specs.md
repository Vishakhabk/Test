# Feature: As a user, I want the danger and success variants reserved for destructive and outcome-committing actions so that button colour reliably signals the state of an action and never its rank
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

This feature establishes a usage rule for the **danger** and **success** variants of the Prism `Button` and `Icon Button` components: colour must signal the *state* of an action, never its *rank*.

- The **danger** variant is reserved for destructive actions.
- The **success** variant is reserved for affirmative decisions that commit an outcome (for example, Approve).
- Emphasis and rank are expressed only by the **primary**, **secondary** and **tertiary** variants; the tone tokens behind danger and success encode state only.

The problem solved is semantic drift: if a red or green button can be used simply to make an action look more important, users can no longer rely on button colour to understand what an action will do. The expected outcome is consistent, documented usage guidance for both components that product teams (including Cash Intelligence pages) can apply uniformly, so users read colour as "state of the action" and never as "importance of the action".

## Scope

**In scope**
- Usage rules for the `danger` and `success` variants of `Button` and `Icon Button`.
- Statement of those rules in the usage guidance for both components so they can be applied consistently.
- The principle that tone tokens used by these variants express state only, and that no rank or emphasis ordering is derived from them.
- Conformance of any Cash Intelligence UI action that uses these variants.

**Out of scope**
- Definition of the primary, secondary and tertiary emphasis levels (covered by a separate story).
- Definition of new variants, new tone tokens or changes to token values (not stated in the source).
- Selection of which specific Cash Intelligence actions are "destructive" or "outcome-committing" beyond the examples given in the source (see Open Questions).
- Product delivery timelines, TDD test artifacts and any non-UI-component work (per generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the source context. The Cash Intelligence UI is delivered as a React 19 web component (`kbop-cash-intelligence`) served by the `api` unit on the vendored Prism copy, per `code-repo-baseline.md`; this is stated as repository context, not as a job setting.
- Delivery order and mobile/desktop classification are not stated; see Open Questions.

## Actors and Permissions

| Actor | Relevance to this feature |
|---|---|
| End user (any CI role: Admin, User, Service Provider) | Sees buttons rendered with danger/success variants and relies on colour to interpret the action's state. |
| Product designer / frontend developer (feature teams) | Applies the variant rules when composing screens with `Button` and `Icon Button`. |

The source defines no permission changes. The feature does not alter role-based access (Admin / User / Service Provider) defined in `personas-and-roles.md`; whether a given action is visible to a role remains governed by the existing access rules. Whether a design-system maintainer role owns the guidance is not stated (see Open Questions).

## Feature Development Intent

This is feature-development work on the design system's usage contract. The behaviour to be built or changed is:

1. The usage guidance for `Button` and `Icon Button` states the danger and success rules explicitly, so they can be applied consistently.
2. Product UI that renders these variants uses them only according to those rules, so that colour reliably signals the state of an action.

The delivered outcome is a consistent, enforceable meaning for danger and success across components and pages, with emphasis handled exclusively by primary/secondary/tertiary.

## UI Design & Interaction Contract

Source-supported rules only:

- **Danger variant:** applied only to a destructive action. It must not be applied to mark an action as more important.
- **Success variant:** applied only to an affirmative decision that commits an outcome, such as Approve.
- **Tone tokens:** the tokens used by the danger and success variants represent state only. No rank or emphasis ordering is derived from them.
- **Emphasis and rank** come from the `Primary`, `Secondary` and `Tertiary` variants. `Secondary` and `Tertiary` describe emphasis level on the primary blue ramp, and are distinct from the secondary (teal) and tertiary (navy) *colour* roles (`prism-naming-and-casing.md`). A "secondary button" is not teal.
- Applies to both `Button` and `Icon Button` components (variant property written `Variant=Value` per Prism naming).
- Copy for any button label follows Prism casing: labels are sentence case, with no terminal period and no trailing colons (`prism-naming-and-casing.md`).

Not specified by the source (see Open Questions): colour values, hover/pressed/disabled state treatment for these variants, confirmation-dialog patterns for destructive actions, and accessibility treatments beyond colour.

## API Contract

No API operations are in scope. This feature changes UI usage guidance and does not add or modify endpoints, request/response schemas, errors or integrations. No endpoint is derived from `ci-service-api.openapi.yaml` for this feature.

## Business Logic & Rules

| Rule ID | Rule |
|---|---|
| BR-1 | The danger variant is used only on destructive actions. |
| BR-2 | The danger variant must not be used to mark an action as more important. |
| BR-3 | The success variant is used only on affirmative decisions that commit an outcome (for example, Approve). |
| BR-4 | Tone tokens used by the danger and success variants represent state only; no rank or emphasis ordering is derived from them. |
| BR-5 | Emphasis and rank are expressed only through the primary, secondary and tertiary variants. |
| BR-6 | Where an action is neither destructive nor outcome-committing, it uses a primary, secondary or tertiary variant (neutral-ramp equivalents included), not danger or success. |

BR-6 is the direct consequence of BR-1, BR-3 and BR-5 and introduces no new behaviour.

## Data Model & Validation

No data entities, fields, persistence or retention are introduced. No database or tenant-data change is implied (the Cash Intelligence data layer in the Golden Repo is unrelated to this UI usage rule).

Validation here is design-time/review-time conformance rather than runtime data validation:
- Each occurrence of `Variant=Danger` is attributable to a destructive action.
- Each occurrence of `Variant=Success` is attributable to an affirmative, outcome-committing decision.
- No use of danger/success is justified by "importance".

How conformance is enforced (design review, lint, automated check) is not stated; see Open Questions.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The `Button` component's usage guidance MUST state that the danger variant is reserved for destructive actions. |
| FR-2 | The `Icon Button` component's usage guidance MUST state that the danger variant is reserved for destructive actions. |
| FR-3 | The `Button` and `Icon Button` usage guidance MUST state that the success variant is reserved for affirmative decisions that commit an outcome, such as Approve. |
| FR-4 | The usage guidance for both components MUST state that the danger variant is not to be used to mark an action as more important. |
| FR-5 | The usage guidance for both components MUST state that the tone tokens used by the danger and success variants represent state only and that no rank or emphasis ordering is derived from them. |
| FR-6 | The usage guidance MUST state that emphasis and rank come from the primary, secondary and tertiary variants. |
| FR-7 | Any Cash Intelligence UI action rendered with the danger variant MUST be a destructive action. |
| FR-8 | Any Cash Intelligence UI action rendered with the success variant MUST be an affirmative decision that commits an outcome. |
| FR-9 | An action that is more important but neither destructive nor outcome-committing MUST be rendered with an emphasis variant (primary/secondary/tertiary), not danger or success. |

## Non-Functional Requirements

- **Consistency:** the rules apply identically to `Button` and `Icon Button` so the same colour means the same thing everywhere (source: "applied consistently").
- **Naming/casing:** variant properties and labels follow Prism naming and casing conventions (`prism-naming-and-casing.md`).
- **Accessibility:** the source states no accessibility criteria for these variants. Requirements such as non-colour cues or contrast ratios are not asserted here; see Open Questions.
- Performance, reliability, security and observability: not applicable to this usage rule; none are stated in the source.

## Applicable Engineering Guidance

Non-normative engineering guidance selected with this job (not requirements):

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: clarifies that `Variant=Secondary` and `Variant=Tertiary` denote emphasis levels on the primary blue ramp, not the teal/navy colour roles; and sets sentence-case label conventions.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: records that the frontend is a React 19 web component on a vendored Prism copy, with only the Home view built; useful for locating where variants are applied.
- `cash-intelligence-golden-repo/repo-manifest.yaml`: notes that `astra.yaml` is the Prism UI context pack with no selection page yet.

## Acceptance Scenarios

**AS-1: Danger reserved for destructive actions (happy path)**
- Given a screen contains a destructive action (for example, a delete)
- When the action is rendered as a `Button` or `Icon Button`
- Then it may use the danger variant, and the variant conveys that the action is destructive.

**AS-2: Danger not used for importance (failure path)**
- Given an action is important but not destructive
- When a designer or developer selects a variant for it
- Then the danger variant is not used, and emphasis is expressed with primary, secondary or tertiary.

**AS-3: Success reserved for outcome-committing decisions (happy path)**
- Given an affirmative decision that commits an outcome, such as Approve
- When it is rendered as a `Button` or `Icon Button`
- Then it may use the success variant.

**AS-4: Success not used for non-committing actions (failure path)**
- Given an action that is not an affirmative outcome-committing decision (for example, navigation or a neutral save-draft)
- When a variant is selected
- Then the success variant is not used.

**AS-5: Tone tokens carry no rank (alternate path)**
- Given two buttons on a screen, one danger and one success
- When their relative prominence is evaluated
- Then no rank or emphasis ordering is derived from their tone tokens; rank is determined only by primary/secondary/tertiary variants.

**AS-6: Guidance is present on both components**
- Given the usage guidance for `Button` and for `Icon Button`
- When a reader looks up danger and success
- Then both pages state the destructive-only and outcome-committing-only rules and the state-not-rank principle.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-157 / Feature 10770 | FR-1, FR-2, FR-4, FR-7, BR-1, BR-2 | The danger variant is used only on destructive actions and is not used to mark an action as more important. | AS-1, AS-2, AS-6 |
| AF-157 / Feature 10770 | FR-3, FR-8, BR-3 | The success variant is used only on affirmative decisions that commit an outcome, such as Approve. | AS-3, AS-4, AS-6 |
| AF-157 / Feature 10770 | FR-5, FR-6, FR-9, BR-4, BR-5, BR-6 | Tone tokens used by the danger and success variants represent state only, and no rank or emphasis ordering is derived from them. | AS-2, AS-5, AS-6 |

Test coverage is expressed as acceptance scenarios; no TDD test artifacts are generated, per the generation constraints.

## Open Questions

1. **Enforcement mechanism:** Is conformance checked by design review, lint rules, component API constraints or automated tests? The source says only that guidance states the rules "so they can be applied consistently".
2. **Cash Intelligence action inventory:** Which concrete CI actions are destructive (danger) or outcome-committing (success)? Examples known from the Golden Repo (such as rule or service-record deletion, or approvals) are not mapped to UI buttons by any source.
3. **Variant states:** What are the hover, pressed, focus and disabled treatments for danger and success, and which tone tokens do they use? The source names tone tokens only generically.
4. **Accessibility:** Are non-colour cues (icon, label wording) or minimum contrast ratios required for danger and success so state is not conveyed by colour alone? Not stated.
5. **Destructive confirmation:** Must destructive actions require a confirmation step? Not stated.
6. **Guidance ownership and location:** Who owns the `Button`/`Icon Button` usage guidance and where is it published (Prism repository vs this repo)? `repo-manifest.yaml` notes the Prism UI context pack has no selection page yet.
7. **Application types and delivery order:** No user-selected application types or admitted job-settings classification was provided; platforms and delivery order are therefore unconfirmed.
8. **Existing usage audit:** Is there a requirement to audit and correct existing Cash Intelligence screens that may already misuse these variants? Not stated.

## Source References

- Feature 10770 / Feature Reference 10770: "As a user, I want the danger and success variants reserved for destructive and outcome-committing actions so that button colour reliably signals the state of an action and never its rank".
- User Story AF-157 (State: New), including its three acceptance criteria and its Description (context, desired state, key functionality, technical considerations, out of scope).
- BRD references: none supplied.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/repo-manifest.yaml`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (role context only; no permission change)
- Golden Repo files reviewed and not applied (no bearing on this UI usage rule): `audit-and-security.md`, `ddl-deviations.md`, `freshness-options.md`, `extension-points.md`, `architecture-overview.md`, `harness-intent.md`, and the Cash Intelligence requirement registers (`req-historic-eod-inventory.md`, `req-tcr-usage-health.md`).