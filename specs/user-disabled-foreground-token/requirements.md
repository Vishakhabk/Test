# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Disabled foreground token used only on disabled controls (Feature 10762; User Story AF-149)

## Functional Acceptance Criteria

- [ ] [R1] The `fg/neutral/disabled` token is applied only to controls that are in a disabled state
- [ ] [R2] Every disabled control uses `fg/neutral/disabled` for its foreground
- [ ] [R3] De-emphasised text that is not part of a disabled control (helper, secondary or supporting text) uses `fg/neutral/subtle`
- [ ] [R4] No de-emphasised text is bound to `fg/neutral/disabled`
- [ ] [R5] A review of component and page token bindings finds no use of `fg/neutral/disabled` outside disabled controls
- [ ] [R6] Tokens are bound by semantic role, not by visual similarity of colour values
- [ ] [R7] Any token binding in the touched Cash Intelligence components and pages that currently pairs `fg/neutral/disabled` with non-disabled text is corrected to `fg/neutral/subtle`

## UI Acceptance Criteria

- [ ] [R8] Disabled controls render with `fg/neutral/disabled` in their disabled state, and only in that state
- [ ] [R9] De-emphasised text in Cash Intelligence pages and widgets renders with `fg/neutral/subtle` and stays readable
- [ ] [R10] Text bound to `fg/neutral/subtle` is evaluated against the WCAG 1.4.3 (contrast minimum) requirement
- [ ] [R11] Disabled controls are treated as exempt from WCAG 1.4.3 and are not held to the contrast minimum
- [ ] [R12] No new foreground tokens are created and the colour values of `fg/neutral/disabled` and `fg/neutral/subtle` are unchanged (out of scope)
- [ ] [R13] The existing Prism design-system and local UI conventions are followed

## API and Integration Acceptance Criteria

- [ ] [R14] No API, service, integration or contract changes are introduced; this feature affects UI token bindings only
- [ ] [R15] Existing ci-service contracts and frontend behaviour remain backward-compatible

## Business Logic and Data Acceptance Criteria

- [ ] [R16] The rule "disabled token = disabled controls only; de-emphasised text = subtle token" is applied consistently across all components and pages touched by the binding review
- [ ] [R17] No data, persistence or business-rule changes are introduced
- [ ] [R18] Controls that change between enabled and disabled states switch to and from `fg/neutral/disabled` only when disabled
- [ ] [R19] Non-control de-emphasised text never acquires `fg/neutral/disabled` when its surrounding control or page state changes

## Non-Functional Acceptance Criteria

- [ ] [R20] Token names follow the Prism naming convention from `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: slash-separated hierarchy, lowercase segments, `{bg|fg|border}/{family}/{role}[-{state}]` (for example `fg/neutral/disabled`, `fg/neutral/subtle`)
- [ ] [R21] The primary colour role is referred to as `primary`; no `brand` token or reference is introduced
- [ ] [R22] Any user-facing text added or changed follows the Prism casing rules (sentence case for labels, buttons, messages and headings)
- [ ] [R23] No real end-customer or institution personal data appears in any token name, description, fixture or screenshot (fictional examples only)
- [ ] [R24] Accessibility expectation (WCAG 1.4.3) is verified for all non-disabled de-emphasised text
- [ ] [R25] Tests or verification steps cover the highest-risk behaviour: a token-binding audit that fails when `fg/neutral/disabled` is bound outside a disabled control, plus a contrast check on `fg/neutral/subtle` text

## Traceability

- [ ] [R26] Every implemented change maps back to a User Story AF-149 acceptance criterion
- [ ] [R27] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R28] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R29] Source References are limited to the references actually applied: User Story AF-149 and `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`

## Assumptions

### ASM-1
- [R30] Statement: The token-binding review is scoped to the components and pages the feature touches in the Cash Intelligence frontend, and to the Prism component bindings those pages consume.
- [R31] Source: User Story AF-149 acceptance criterion "A review of component and page token bindings finds no use of fg/neutral/disabled outside disabled controls"; the story does not enumerate which components or pages are in scope.
- [R32] Rationale: The story requires a review but names no inventory; scoping it to the touched surface keeps the checklist testable without inventing a full inventory.
- [R33] Potential impact: Bindings in components or pages outside the touched scope could keep a wrong binding unnoticed.
- [R34] Confidence: medium
- [R35] Recommended resolution: Product Owner confirms whether the review covers only the Cash Intelligence frontend or the whole Prism component library.

### ASM-2
- [R36] Statement: A verification step (automated audit or documented manual review) is acceptable evidence for the token-binding criterion.
- [R37] Source: User Story AF-149 acceptance criterion on the token-binding review; no tooling is specified in the story or the Golden Repo references.
- [R38] Rationale: The story says a review "finds no use" but names no method. The checklist uses a check that fails on a wrong binding, which supports repeatable verification.
- [R39] Potential impact: If the team prefers a different verification method, the "tests or verification steps" item may need rewording.
- [R40] Confidence: medium
- [R41] Recommended resolution: Tech Lead confirms the preferred verification approach (static audit, unit test or documented review).

## Notes

- [R42] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R43] Mark an item complete only after verifying actual implementation code and behavior.
- [R44] Out of scope per the story: changing the colour values of either token, and creating new foreground tokens.