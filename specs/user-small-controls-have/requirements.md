# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want small controls to have a full-size touch target so that I can activate them reliably without enlarging their icons (Feature 10766; User Story AF-153)

## Functional Acceptance Criteria

- [ ] [R1] The interactive area of a small Button is at least 44px by 44px (AF-153 AC1)
- [ ] [R2] The interactive area of a small Icon Button is at least 44px by 44px (AF-153 AC1)
- [ ] [R3] The interactive area of a Close Button is at least 44px by 44px (AF-153 AC1)
- [ ] [R4] The interactive area of a Switch is at least 44px by 44px (AF-153 AC1)
- [ ] [R5] The interactive area of a Checkbox is at least 44px by 44px (AF-153 AC1)
- [ ] [R6] The interactive area of a Radio is at least 44px by 44px (AF-153 AC1)
- [ ] [R7] The interactive area of a Tag's remove control is at least 44px by 44px (AF-153 AC1)
- [ ] [R8] The gap to 44px is closed with padding or a wrapping hit area on each listed control, and the glyph size is unchanged (AF-153 AC2)
- [ ] [R9] Activating a Checkbox by selecting its label changes its state (AF-153 AC3)
- [ ] [R10] Activating a Radio by selecting its label changes its state (AF-153 AC3)
- [ ] [R11] Activating a Switch by selecting its label changes its state (AF-153 AC3)
- [ ] [R12] The label of a Checkbox, Radio and Switch lies inside the control's hit area (AF-153 AC4)
- [ ] [R13] Enlarging a glyph is not used to meet the touch-target size on any listed control (AF-153 AC5)
- [ ] [R14] Controls that already render at or above 44px are not changed in size or behavior

## UI Acceptance Criteria

- [ ] [R15] The visible glyph of each listed control keeps its designed size in every variant and state (default, hover, focus, pressed, disabled)
- [ ] [R16] The visual footprint of each listed control is not altered by the enlarged hit area unless the design explicitly requires it
- [ ] [R17] The enlarged hit area is verified at the 44px minimum (width and height) for each control size, including small Button and Icon Button variants
- [ ] [R18] Where a small control sits next to other controls, the enlarged hit areas do not make adjacent controls activate the wrong target (see Open Question OQ-1)
- [ ] [R19] Focus indication and hover/pressed feedback remain visible and correctly positioned on controls with an enlarged hit area
- [ ] [R20] Existing Prism design-system and local UI conventions are followed, including component naming (Title Case, singular) and Property=Value variant naming (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R21] Any user-visible text added or changed follows Prism sentence-case rules, with no terminal period on labels, buttons or badges (`prism-naming-and-casing.md`)
- [ ] [R22] Control labels and layer names that act as property anchors are not renamed in a way that breaks bound text properties (`prism-naming-and-casing.md`)
- [ ] [R23] Any illustrative sample data or labels added in docs or stories are fictional and contain no real customer or end-customer data (`prism-naming-and-casing.md`)

## API and Integration Acceptance Criteria

- [ ] [R24] No new API/service operations, inputs, outputs or permissions are introduced; the feature is confined to Prism component presentation and interaction (AF-153 Description)
- [ ] [R25] The public component interfaces (props, variants, events) of the listed controls remain backward-compatible, since no breaking change is specified
- [ ] [R26] Existing click/change handlers of Checkbox, Radio and Switch fire exactly once per activation, whether triggered via the control or its label
- [ ] [R27] Consumers of these components in existing pages require no code changes to benefit from the enlarged hit area; any exception is recorded as an Open Question
- [ ] [R28] Whether Cash Intelligence product pages (for example the Dashboard, Settings or TCR Usage Health pages) need adoption work, and how, is unresolved (see Open Question OQ-2); it must not be implemented as an assumption

## Business Logic and Data Acceptance Criteria

- [ ] [R29] No business rules, calculations, state transitions, entities, fields or persistence changes are introduced; the feature involves no Cash Intelligence business data (AF-153 Description)
- [ ] [R30] The hit-area behavior is a deterministic presentation rule applying equally to every instance of the listed controls
- [ ] [R31] Disabled controls do not become activatable through the enlarged hit area or the label
- [ ] [R32] Edge cases are covered: controls with no label, controls with long or wrapping labels, controls in dense layouts such as tables and tag lists, and Tag remove controls inside tag groups
- [ ] [R33] Tag remove: activating the enlarged remove area removes the tag, while activating the tag body does not (see Open Question OQ-3)

## Non-Functional Acceptance Criteria

- [ ] [R34] No claim of conformance to WCAG or any law or regulation is made in code, documentation or release notes (AF-153 Out of Scope)
- [ ] [R35] Hit-area padding or wrappers do not introduce measurable layout shift or break existing responsive layouts
- [ ] [R36] Keyboard and screen-reader behavior of the listed controls is unchanged by the hit-area change
- [ ] [R37] Golden Repo constraints that apply to the UI layer are respected: the Prism naming and casing conventions, and the synthetic-data-only rule for any fixtures or screenshots (`prism-naming-and-casing.md`; `automation-cash-intelligence/05-delivery/harness/harness-intent.md`)
- [ ] [R38] The implementation does not introduce an unrelated domain; Cash Intelligence terminology, entities, thresholds and architecture concepts (for example ATM, TCR, tenant, audit, ingestion) are not added to this component-level change
- [ ] [R39] The Cash Intelligence frontend consuming Prism (`frontend/`, React web component `kbop-cash-intelligence`, running on the vendored Prism copy per `code-repo-baseline.md`) is checked for any local overrides that shrink controls below 44px (see Open Question OQ-2)
- [ ] [R40] Tests or verification steps cover the highest-risk behavior: measured hit-area size (at least 44px by 44px) per listed control and variant, glyph size unchanged, label-click activation for Checkbox, Radio and Switch, and no adjacent-control mis-activation
- [ ] [R41] Frontend unit tests run in the existing lane (`dev/ci.sh test-frontend`) and browser verification uses the existing Playwright lane where applicable (`code-repo-baseline.md`)

## Traceability

- [ ] [R42] Every implemented change maps back to a story acceptance criterion (AF-153 AC1–AC5) or to the story's Key Functionality list
- [ ] [R43] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R44] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R45] Open Question OQ-1 (minimum spacing, or permitted overlap, between adjacent controls whose enlarged hit areas would collide) is resolved or recorded before implementing overlap handling; the source does not state it
- [ ] [R46] Open Question OQ-2 (which consuming surfaces, including Cash Intelligence pages, are in scope for verification or adoption) is resolved or recorded; the source scopes the story to the controls themselves
- [ ] [R47] Open Question OQ-3 (whether the Tag body and its remove control keep separate hit areas) is resolved or recorded; the source states only the remove control's size

## Assumptions

- [R48] (none)

## Notes

- [R49] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R50] Mark an item complete only after verifying actual implementation code and behavior.
- [R51] The 44px touch-target size comes from the Prism definition cited in the story's Context & Background; the Golden Repo files provided do not state it independently. No Golden Repo business rule, threshold or data model applies to this component-level feature, so none are applied.
- [R52] Exact file paths, component source locations and test-file names in the Prism repository are not stated in the source and must be validated before implementation.