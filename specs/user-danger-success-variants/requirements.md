# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want the danger and success variants reserved for destructive and outcome-committing actions so that button colour reliably signals the state of an action and never its rank (Feature 10770; User Story AF-157)

## Functional Acceptance Criteria

- [ ] [R1] The danger variant of Button and of Icon Button is applied only to destructive actions (AF-157 AC-1)
- [ ] [R2] The danger variant is never applied to mark an action as more important or more prominent (AF-157 AC-1)
- [ ] [R3] The success variant of Button and of Icon Button is applied only to affirmative decisions that commit an outcome, such as Approve (AF-157 AC-2)
- [ ] [R4] Every existing usage of the danger and success variants in the codebase is audited, and any usage that is not a destructive or outcome-committing action is moved to an emphasis variant (Primary, Secondary or Tertiary)
- [ ] [R5] Emphasis and rank in any action group come only from the Primary, Secondary and Tertiary variants, never from the danger or success variants (AF-157 Key Functionality)
- [ ] [R6] Verified that no code path derives ordering, prominence or emphasis from the danger or success tone tokens (AF-157 AC-3)

## UI Acceptance Criteria

- [ ] [R7] Button and Icon Button expose the `Variant` property values used by this rule using the Prism `Property=Value` naming pattern, and tone variants are not renamed to or documented as emphasis levels (`prism-naming-and-casing.md`)
- [ ] [R8] The variant property is kept distinct from the emphasis variants: Secondary and Tertiary describe emphasis level drawn from the primary blue ramp, not the teal secondary or navy tertiary colour roles (`prism-naming-and-casing.md`)
- [ ] [R9] Usage guidance for Button states that danger is reserved for destructive actions and success is reserved for affirmative outcome-committing decisions such as Approve (AF-157 Technical Considerations)
- [ ] [R10] Usage guidance for Icon Button states the same danger and success rules (AF-157 Technical Considerations)
- [ ] [R11] Usage guidance states that tone tokens encode state, while emphasis and rank come from the Primary, Secondary and Tertiary variants (AF-157 Key Functionality)
- [ ] [R12] Guidance text and any button labels follow Prism casing: component and variant names in Title Case, labels and descriptions in sentence case, with no trailing colons and no terminal period on single-phrase labels (`prism-naming-and-casing.md`)
- [ ] [R13] Any illustrative examples in guidance use fictional names and data only, with no real member or account data (`prism-naming-and-casing.md`)
- [ ] [R14] Existing Prism design-system conventions and token naming (`bg/{family}/{role}[-{state}]`, `fg/...`, `border/...`) are followed, and no `brand` token is introduced (`prism-naming-and-casing.md`)
- [ ] [R15] Where a destructive or outcome-committing action has a paired non-committing alternative (for example Cancel), the alternative uses an emphasis variant, not a tone variant

## API and Integration Acceptance Criteria

- [ ] [R16] No new API endpoints, request or response fields, or data contracts are introduced by this story, and the existing `ci-service` API contract is unchanged
- [ ] [R17] If component props or the Prism variant API are touched, existing public props and variant names remain backward-compatible
- [ ] [R18] The frontend continues to build against the vendored Prism copy without requiring a Prism upgrade (`code-repo-baseline.md`, TM-07)

## Business Logic and Data Acceptance Criteria

- [ ] [R19] No new entities, fields, persistence or migrations are introduced by this story
- [ ] [R20] A defined, reviewable rule exists for classifying an action as destructive (for example delete, remove, discard) versus outcome-committing (for example Approve), recorded in the usage guidance
- [ ] [R21] Actions that fit neither class, including any action that is merely important, are verified to use Primary, Secondary or Tertiary rather than danger or success
- [ ] [R22] Edge case: an action that is both important and non-destructive (for example a primary Save) uses the Primary variant, not success
- [ ] [R23] Edge case: a destructive action that is also the primary call to action on a page still uses danger for state, and any emphasis comes from layout and hierarchy rather than from the tone variant
- [ ] [R24] Out of scope confirmed and not implemented: definition of the Primary, Secondary and Tertiary emphasis levels, which is covered by a separate story (AF-157 Out of Scope)
- [ ] [R25] The boundary of what counts as an outcome-committing action beyond Approve is not implemented as an assumption; see Assumptions ASM-1

## Non-Functional Acceptance Criteria

- [ ] [R26] Accessibility: the meaning conveyed by danger and success is not communicated by colour alone, and each such button has a text label or accessible name stating the action (Prism accessibility conventions; see ASM-2)
- [ ] [R27] Accessibility: colour contrast of danger and success variants meets the design system's existing contrast requirements in default, hover, focus and disabled states
- [ ] [R28] Golden Repo terminology and conventions applied: Prism naming and casing rules from `prism-naming-and-casing.md` are followed in all guidance and code touched by this feature
- [ ] [R29] Golden Repo Cash Intelligence UI surfaces that use danger or success buttons (for example export, archive, delete or approve style actions in Settings and service-record pages) are checked against this rule only where they exist in the code, and no new Cash Intelligence feature behaviour is introduced
- [ ] [R30] The implementation does not introduce an unrelated domain, new pages or new product behaviour
- [ ] [R31] Tests or verification steps cover the highest-risk behaviour: a lint or review check, or component test, confirms danger appears only on destructive actions and success only on outcome-committing actions, and a visual or story check shows no rank is implied by tone
- [ ] [R32] Frontend tests are run through the harness (`dev/ci.sh test-frontend`, `dev/ci.sh lint`) and pass, with synthetic data only (`harness-intent.md`)

## Traceability

- [ ] [R33] Every implemented change maps back to AF-157 Acceptance Criteria 1 to 3 or to AF-157 Key Functionality and Technical Considerations
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R36] Source References cited for guidance used: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`

## Assumptions

### ASM-1
- [R37] Statement: The set of "outcome-committing" actions eligible for the success variant is limited to affirmative decisions that commit an outcome, with Approve as the only named example; any other action (for example Submit, Confirm, Save) is treated as eligible only if it commits an outcome and otherwise uses an emphasis variant.
- [R38] Source: AF-157 Acceptance Criteria 2 ("such as Approve") and Key Functionality
- [R39] Rationale: The story gives one example and no exhaustive list, so a classification rule is needed to audit existing usages.
- [R40] Potential impact: Actions wrongly classified could keep or lose the success or danger styling, causing visible colour changes on existing screens.
- [R41] Confidence: medium
- [R42] Recommended resolution: Product and design owner confirm the list of destructive and outcome-committing action types and record it in the component usage guidance.

### ASM-2
- [R43] Statement: Danger and success buttons must also be distinguishable by text label or accessible name, not by colour alone.
- [R44] Source: General accessibility expectation of the design system (no specific statement in AF-157 or the selected Golden Repo files)
- [R45] Rationale: The story says colour signals state, which implies colour must not be the sole carrier of meaning.
- [R46] Potential impact: May require label or accessible-name additions on icon-only danger or success buttons.
- [R47] Confidence: medium
- [R48] Recommended resolution: Design system owner confirm the accessibility requirement and apply it to Icon Button.

## Notes

- [R49] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R50] Mark an item complete only after verifying actual implementation code and behavior.