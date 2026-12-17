# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Button and Icon Button variants, with primary, secondary and tertiary as emphasis levels on the primary blue ramp (Feature 10769; User Story AF-156)

## Functional Acceptance Criteria

- [ ] [R1] Button accepts a `variant` value of each of `primary`, `secondary`, `tertiary`, `secondary-neutral`, `tertiary-neutral`, `danger` and `success`, and renders the selected variant
- [ ] [R2] Icon Button accepts a `variant` value of each of `primary`, `secondary`, `tertiary`, `secondary-neutral`, `tertiary-neutral`, `danger` and `success`, and renders the selected variant
- [ ] [R3] Button and Icon Button expose the same seven variant values, so the variant set cannot drift between the two components
- [ ] [R4] `primary`, `secondary` and `tertiary` render as three distinct emphasis levels (high, medium, low) for both components
- [ ] [R5] `secondary-neutral` and `tertiary-neutral` render as the secondary and tertiary emphasis levels on the neutral ramp, per `prism-naming-and-casing.md`
- [ ] [R6] A rendering test exists per variant per component (14 combinations) confirming each variant renders and is visually distinguishable from the others
- [ ] [R7] Variant selection is observable through the component's public API (prop or property), so action hierarchy can be chosen per use
- [ ] [R8] The danger and success variants render and are selectable; their semantics are not implemented here and are deferred to the separate story named under Out of Scope (see Open Questions)

## UI Acceptance Criteria

- [ ] [R9] `primary`, `secondary` and `tertiary` Button and Icon Button variants take all colours (fill, text/icon, border) from the primary blue ramp
- [ ] [R10] `secondary-neutral` and `tertiary-neutral` take their colours from the neutral ramp
- [ ] [R11] Variant naming follows Prism conventions: `Variant=Primary`, `Variant=Secondary`, `Variant=Tertiary` style Property=Value names on the component, Title Case singular component names (`Button`, `Icon Button`), and `{bg|fg|border}/{family}/{role}[-{state}]` token names (for example `bg/primary/hover`)
- [ ] [R12] The word `brand` does not appear in any variant, token, comment or description; the colour role is called `primary`
- [ ] [R13] No Button or Icon Button variant hierarchy is built from the `bg/secondary/default` or `bg/tertiary/default` tokens
- [ ] [R14] "Secondary" and "tertiary" button variants are not rendered in the secondary (teal) or tertiary (navy) colour roles
- [ ] [R15] Interactive states (for example hover) for each variant use state tokens from the same ramp as the variant, following the `{role}-{state}` token pattern
- [ ] [R16] Text-based labels on Button follow sentence case (for example `Save changes`, not `Save Changes`), with no trailing period or colon, per `prism-naming-and-casing.md`
- [ ] [R17] Layer and text-node naming conventions from `prism-naming-and-casing.md` are followed where the components are authored (Label layer name preserved, `autoRename = false` on created text nodes)
- [ ] [R18] Existing Prism design-system and local UI conventions are followed, including the vendored Prism copy used by the frontend
- [ ] [R19] Any example or demo content uses fictional names only (for example "Meridian Credit Union"); no real end-customer data appears in the design file, token names or component descriptions

## API and Integration Acceptance Criteria

- [ ] [R20] The change is confined to the shared Button and Icon Button components (monolith, no new service, endpoint, queue or integration)
- [ ] [R21] No ci-service API, database, or ingestion change is introduced by this feature
- [ ] [R22] The variant prop is added without breaking existing usages; existing Button and Icon Button call sites continue to render unchanged unless a variant is explicitly set
- [ ] [R23] The default variant when none is specified is not defined in the source; do not implement a default as an assumption (see Open Questions)
- [ ] [R24] Exports of the components expose the variant type/enumeration so consumers (for example the Cash Intelligence micro-frontend `frontend/`) can reference it

## Business Logic and Data Acceptance Criteria

- [ ] [R25] Variant-to-token mapping is declared in one place per component (not scattered), so the primary blue ramp and neutral ramp assignments are auditable
- [ ] [R26] An unrecognised variant value is handled per the component library's existing prop-validation approach; the exact behaviour is not specified in the source (see Open Questions)
- [ ] [R27] No persistence, entity, field or validation-rule change is introduced (UI-only feature)
- [ ] [R28] No staff or end-customer personal data is read, stored or displayed by this feature

## Non-Functional Acceptance Criteria

- [ ] [R29] No secrets, credentials or production data are introduced in fixtures, stories or screenshots; synthetic data only
- [ ] [R30] Accessibility expectations are met for every variant (visible focus state, sufficient contrast of label/icon against the variant fill), and Icon Button exposes an accessible name; specific contrast thresholds are not stated in the source (see Open Questions)
- [ ] [R31] The implementation does not introduce an unrelated domain; it is limited to design-system component variants
- [ ] [R32] Tests or verification cover the highest-risk behaviours: all seven variants render for both components, `primary`/`secondary`/`tertiary` resolve to primary-ramp tokens, and no variant resolves to `bg/secondary/default` or `bg/tertiary/default`
- [ ] [R33] A token-usage check (unit test, lint rule or review step) verifies that no Button or Icon Button variant references `bg/secondary/default` or `bg/tertiary/default`
- [ ] [R34] TDD test artifacts are not generated for this feature (out of scope per constraints); verification is by the component tests listed above

## Traceability

- [ ] [R35] Every implemented change maps back to AF-156 acceptance criteria (variant set for Button, variant set for Icon Button, primary-ramp emphasis levels, no use of `bg/secondary/default` or `bg/tertiary/default`)
- [ ] [R36] Naming, casing and colour-role decisions cite `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R37] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R38] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (must not be implemented as assumptions)

- [R39] The semantics of the `danger` and `success` variants are explicitly out of scope and covered by a separate story; do not define their colours or behaviour here beyond making the variants selectable.
- [R40] The default variant when none is specified is not stated in the source.
- [R41] Behaviour for an unrecognised variant value is not stated in the source.
- [R42] Specific accessibility thresholds (for example contrast ratio, minimum target size) are not stated in the source.
- [R43] The exact token names and ramp steps for each variant and state are not stated in the source beyond the naming pattern.

## Assumptions

- [R44] (none)

## Notes

- [R45] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R46] Mark an item complete only after verifying actual implementation code and behavior.