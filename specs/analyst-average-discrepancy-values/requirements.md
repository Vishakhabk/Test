# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Overstock analysis widget: average discrepancy values shown in the warning colour (Feature 10690, User Story AF-77)

## Functional Acceptance Criteria

- [ ] [R1] Every average discrepancy value rendered in the Overstock analysis widget uses the warning colour
- [ ] [R2] When the widget shows several average discrepancy values, each one uses the warning colour (no value is skipped, including values added through pagination, sorting, filtering or re-render)
- [ ] [R3] No average discrepancy value in the widget is rendered in any colour other than the warning colour
- [ ] [R4] Only average discrepancy values change colour; other values in the widget (for example device counts, amounts, labels) keep their existing styling
- [ ] [R5] The widget is scoped to ATMs and TCRs, with Coin Dispensers excluded, and the colour change does not alter which devices or values are shown
- [ ] [R6] Primary path (one or more average discrepancy values), alternate path (several values at once) and the empty/no-value path (nothing to colour, no error) are verified

## UI Acceptance Criteria

- [ ] [R7] The warning colour is taken from the existing Prism semantic colour tokens (a warning role in the `fg/`, `bg/` or `border/` families), not a hard-coded hex or RGB value
- [ ] [R8] The token name used follows the Prism `{bg|fg|border}/{family}/{role}[-{state}]` naming pattern in `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R9] The widget keeps its existing layout, spacing and typography; only the colour of the average discrepancy values changes
- [ ] [R10] Any UI text touched by this change stays in sentence case, per the Prism casing rules
- [ ] [R11] The rendered warning colour meets the contrast and accessibility expectations of the existing Prism design system (see Open Questions below on whether colour alone may carry the meaning)
- [ ] [R12] Existing Prism components and local UI conventions are reused; no new colour tokens are created in the frontend
- [ ] [R13] The widget renders correctly across supported viewport sizes with the warning colour applied

## API and Integration Acceptance Criteria

- [ ] [R14] No new API endpoint, request field or response field is introduced for this feature (it is a presentation change only)
- [ ] [R15] The existing Overstock analysis data contract (average discrepancy values as returned by the current page query) is unchanged and backward-compatible
- [ ] [R16] The widget keeps reading data through the existing scoped queries, so access scoping on the caller's `user_id` is unaffected
- [ ] [R17] No frontend change bypasses or weakens the fail-closed scope behaviour described in the identity and access design

## Business Logic and Data Acceptance Criteria

- [ ] [R18] The average discrepancy values displayed are the same values produced before this change; their calculation, rounding and formatting are unchanged
- [ ] [R19] The warning colour is applied regardless of the magnitude of the average discrepancy value (no threshold logic is introduced), as stated by the acceptance criteria
- [ ] [R20] No new entities, fields, settings or persistence are introduced
- [ ] [R21] Existing Overstock threshold and flagging rules in `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` and `.../02-requirements/default-threshold-settings.md` are not altered by this change
- [ ] [R22] Missing or null average discrepancy values follow the widget's existing empty-value handling and do not render a coloured placeholder unless confirmed (see Open Questions)

## Non-Functional Acceptance Criteria

- [ ] [R23] Rendering performance of the widget is not degraded by the colour change
- [ ] [R24] Golden Repo terminology (Overstock analysis, average discrepancy, flagged devices, ATMs and TCRs, Coin Dispensers excluded) is used consistently where the widget touches that domain
- [ ] [R25] The implementation does not introduce an unrelated domain or unrelated widget changes
- [ ] [R26] No staff or end-customer personal data is added to the widget, logs or exports as part of this change
- [ ] [R27] Automated verification covers the highest-risk behaviours: a single value, multiple values, and the absence of any non-warning colour on average discrepancy values (component or visual regression test)
- [ ] [R28] The widget has been checked as a signed-in Admin or User with access to the Overstock analysis page

## Traceability

- [ ] [R29] Every implemented change maps back to the AF-77 acceptance criteria (all values warning colour; several values each warning colour; no other colour)
- [ ] [R30] Every change maps to the Overstock analysis widget in `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (route `/overstock`; ATMs and TCRs; Coin Dispensers excluded)
- [ ] [R31] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R32] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (must not be implemented as assumptions)

- [ ] [R33] Source detail not provided: which Prism token is "the warning colour" (exact token name). Do not guess; resolve from the Prism design system before implementation, or record in specs/<slug>/assumptions.md if non-blocking
- [ ] [R34] Source detail not provided: whether colour alone may carry the "discrepancy" meaning or an additional non-colour cue (icon or text) is required for accessibility. Do not add one unless confirmed
- [ ] [R35] Source detail not provided: whether the Overstock analysis page's own detail view (beyond the dashboard widget) is also in scope for the warning colour. The story names only "the Overstock analysis widget"; do not extend the change to other surfaces
- [ ] [R36] Source detail not provided: how a missing or zero average discrepancy value should be coloured. Do not invent a rule

## Assumptions

- [R37] (none)

## Notes

- [R38] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R39] Mark an item complete only after verifying actual implementation code and behavior.
- [R40] Source References: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`.