# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Focus ring that stays clearly visible in light and dark themes (Feature 10765; User Story AF-152)

## Functional Acceptance Criteria

- [ ] [R1] When a control receives keyboard focus, the focus ring is displayed in the theme currently active (light or dark) (AF-152 AC4)
- [ ] [R2] The focus ring in the light theme has a contrast ratio of at least 3:1 against the adjacent background (AF-152 AC1)
- [ ] [R3] The focus ring in the dark theme has a contrast ratio of at least 3:1 against the adjacent background (AF-152 AC2)
- [ ] [R4] The dark-theme focus ring colour is visibly bright on a dark canvas (AF-152 AC3)
- [ ] [R5] The ring appears on every keyboard-focusable control in the existing Cash Intelligence micro-frontend (`frontend/`) and on any Prism component it uses, not only on a sample control
- [ ] [R6] Switching between light and dark themes changes the ring colour to the active theme's value without a page reload
- [ ] [R7] Alternate path: a control focused before a theme switch shows the correct ring for the new theme afterwards
- [ ] [R8] Failure path: if the theme cannot be determined, the ring still renders using a colour that meets 3:1 against the adjacent background (no state with a missing or invisible ring)

## UI Acceptance Criteria

- [ ] [R9] A light-theme focus ring colour is defined that meets 3:1 against the adjacent background (Key Functionality, bullet 1)
- [ ] [R10] A dark-theme focus ring colour is defined that is bright enough for a dark canvas and meets 3:1 against the adjacent background (Key Functionality, bullet 2)
- [ ] [R11] The ring colours are expressed as semantic design tokens following the Prism naming pattern `{bg|fg|border}/{family}/{role}[-{state}]` (e.g. under `border/...`), lowercase with slashes for hierarchy and hyphens within a segment (Prism 2.0 naming and casing)
- [ ] [R12] No `brand` token name is introduced; the primary colour role is named `primary` where relevant (Prism 2.0 naming and casing)
- [ ] [R13] The existing design system's focus mechanism (Prism tokens and components, vendored Prism copy in `frontend/`) is used rather than per-component hard-coded colours
- [ ] [R14] Any new UI text (labels, messages, tooltips) is in sentence case with no trailing colon (Prism 2.0 naming and casing)
- [ ] [R15] Fixture and demo content uses only fictional names and no real personal data (Prism 2.0 naming and casing)

## API and Integration Acceptance Criteria

- [ ] [R16] No new `ci-service` API operation, request or response field is introduced for this feature; the focus ring is a front-end styling concern
- [ ] [R17] The existing `ci-service` API contract (`ci-service-api.openapi.yaml`) and its endpoints (`/session`, `/session/tenants`, `/inventory/summary`) remain unchanged and backward-compatible
- [ ] [R18] Theme state is read from the existing front-end theming mechanism; no new backend configuration, Platform Config Service setting or database table is created for it
- [ ] [R19] The focus ring change is made in the existing micro-frontend (`kbop-cash-intelligence`, React 19 web component served at `/mfe/ci/`) and works within the vendored Prism copy approach (code-repo baseline: Micro-frontend, Built skeleton)

## Business Logic and Data Acceptance Criteria

- [ ] [R20] Contrast is evaluated against the adjacent background of the control (the surface the ring sits next to), not only against the page canvas
- [ ] [R21] The 3:1 threshold is applied independently in the light theme and in the dark theme
- [ ] [R22] No business rules, thresholds, entities or persistence from the Cash Intelligence domain (devices, inventory, rules, settings) are changed by this feature
- [ ] [R23] No data is stored or transmitted for this feature, and no end-customer or staff personal data is introduced (Golden Repo: P10, audit-and-security)

## Non-Functional Acceptance Criteria

- [ ] [R24] Verification evidence records the measured contrast ratio of the ring against its adjacent background for the light theme and for the dark theme, each at least 3:1
- [ ] [R25] Automated or manual checks cover the highest-risk behaviour: ring visibility on a dark canvas and after a theme switch
- [ ] [R26] Verification is run against actual rendered output in both themes, not only token values
- [ ] [R27] The work is scoped as authoring the focus ring; the implementation and its documentation do not claim conformance to WCAG or any law or regulation (AF-152 Out of Scope)
- [ ] [R28] The implementation does not introduce an unrelated domain or any Cash Intelligence rule, threshold or entity beyond what this story needs
- [ ] [R29] No secrets, credentials or production data appear in fixtures, tests, logs or screenshots (Golden Repo charter; harness-intent)
- [ ] [R30] If the change is exercised through the local harness, it uses the development sign-in and seeded users (`dev/ci.sh ui-open`), consistent with the harness intent

## Traceability

- [ ] [R31] Every implemented change maps back to AF-152 acceptance criteria (AC1 light contrast, AC2 dark contrast, AC3 dark brightness, AC4 active-theme display)
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R34] The Golden Repo references used (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`) are cited in the spec's Source References

## Assumptions

### ASM-1
- [R35] Statement: The focus ring applies to all keyboard-focusable controls in the Cash Intelligence micro-frontend and the Prism components it uses, not to one specific control.
- [R36] Source: AF-152 title and description ("which control has keyboard focus"); no control list is given.
- [R37] Rationale: The story describes the focus ring generally for keyboard users, so a per-control scope would leave focus invisible elsewhere.
- [R38] Potential impact: If the intended scope is narrower (e.g. only certain components), some work is wasted; if broader (e.g. other products), it is missed.
- [R39] Confidence: medium
- [R40] Recommended resolution: Product Owner confirms the set of surfaces the focus ring must cover.

### ASM-2
- [R41] Statement: "Adjacent background" means the surface colour immediately next to the control (its own container), and the 3:1 check is made against that colour.
- [R42] Source: AF-152 AC1 and AC2 use "adjacent background" without defining it.
- [R43] Rationale: A ring must be visible against what it touches; the canvas alone would not guarantee that on nested surfaces.
- [R44] Potential impact: If a different reference surface is intended, measured ratios and chosen colours could change.
- [R45] Confidence: medium
- [R46] Recommended resolution: Design owner confirms the reference surface and records the measurement method.

### ASM-3
- [R47] Statement: The focus ring colours are implemented as semantic design tokens within the vendored Prism copy rather than as one-off component styles.
- [R48] Source: Prism 2.0 naming and casing (token patterns); code-repo baseline (micro-frontend on vendored Prism copy).
- [R49] Rationale: The Golden Repo defines a token naming system and the front end sits on Prism, so tokens keep themes consistent.
- [R50] Potential impact: If Prism cannot be changed locally or tokens live elsewhere, the delivery path differs.
- [R51] Confidence: low
- [R52] Recommended resolution: Frontend/design owners confirm where the focus tokens are authored and how they reach the micro-frontend.

## Notes

- [R53] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R54] Mark an item complete only after verifying actual implementation code and behavior.