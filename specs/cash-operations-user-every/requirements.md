# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want every Cash Intelligence screen built with Prism components and tokens so that screens look and behave consistently inside the KBOP shell (Feature 10776 / Story AF-163)

## Functional Acceptance Criteria

- [ ] [R1] Every Cash Intelligence screen renders its UI controls with components from `@kinective/prism-react`; no control is hand-built where a Prism component exists
- [ ] [R2] Colors, spacing and typography on every Cash Intelligence screen use `--prism-*` tokens; no hard-coded color, spacing or font values remain in screen code
- [ ] [R3] Cash Intelligence screens are delivered as a child micro-frontend (web component `kbop-cash-intelligence`) loaded inside the KBOP shell, extending the existing `frontend/` skeleton rather than recreating it
- [ ] [R4] Styling found outside Prism on a Cash Intelligence screen is raised as a defect (a defect-reporting step or check exists and is documented for reviewers)
- [ ] [R5] The already-built Home view and routes (index route and not-found route) comply with the Prism component and token rules, or any remaining non-compliance is recorded as a defect
- [ ] [R6] Each page added later (Dashboard, Current Device Inventory, Historic EOD Inventory, TCR Usage Health, and others in the page catalog) is built under the same Prism rules; no page is exempted

## UI Acceptance Criteria

- [ ] [R7] Required screens, states (loading, empty, error) and validation messages are composed from Prism components where the source supports them
- [ ] [R8] Interactive controls named in the requirement registers (breadcrumb dropdown pickers, period pills, date pickers, sortable tables, paginated tables, dialogs, chips, selectors, export actions) use the corresponding `@kinective/prism-react` components where one exists
- [ ] [R9] Where no Prism component exists for a needed control, the gap is recorded as an Open Question; the control is not silently hand-built (see Open Questions below)
- [ ] [R10] Prism naming and casing conventions from `prism-naming-and-casing.md` are applied: labels, headings, buttons, messages, tooltips and descriptions are sentence case; names are Title Case
- [ ] [R11] Form labels have no trailing colons; labels, buttons and badges have no terminal period; error messages say how to fix the problem
- [ ] [R12] Numerals are used for countable items (for example "3 accounts"), and the Overline style is set in sentence case, not forced uppercase
- [ ] [R13] Example data, fixtures and screenshots use fictional institution names only; no real member names, account numbers or other personally identifiable data of an institution's end customers
- [ ] [R14] Prism's primary color role is referenced as `primary` (never `brand`); Secondary/Tertiary button variants are treated as emphasis levels, not the teal or navy color roles
- [ ] [R15] Screens render correctly and consistently inside the KBOP shell (layout, theming and navigation behave the same as other KBOP micro-frontends)
- [ ] [R16] Accessibility and responsive behavior expectations come from Prism components; no custom styling overrides remove Prism's built-in accessibility behavior

## API and Integration Acceptance Criteria

- [ ] [R17] The micro-frontend is served by the `api` unit at `/mfe/ci/` and built from the Crossroads micro-frontend template as the existing skeleton does
- [ ] [R18] Prism is consumed through the template's vendored copy until a published release supports React 19 (temporary measure TM-07); no second Prism copy or version is introduced
- [ ] [R19] Frontend calls to `ci-service` endpoints use the token supplied by the shell; no screen introduces its own sign-in or token handling
- [ ] [R20] Existing API contract endpoints (`/session`, `/session/tenants`, `/inventory/summary`) keep their behavior; no breaking change is introduced by this feature
- [ ] [R21] Role-specific navigation (Admin, User, Service Provider) is respected by the Prism-built shell elements; Service Provider users see only the pages the Roles requirements allow

## Business Logic and Data Acceptance Criteria

- [ ] [R22] The UI change does not alter business rules, thresholds, classification or flagging logic defined in the Golden Repo; this feature changes presentation only
- [ ] [R23] Export filenames, columns and report layouts stated in `export-and-report-specifications.md` are unchanged by the Prism migration
- [ ] [R24] Each page's fixed formatting rules (currency-formatted tooltips, "k"-abbreviated Y-axis, '(+ coins)' device label suffix) are preserved when controls move to Prism components
- [ ] [R25] Empty-state and error-state messages required by page requirements are preserved after conversion to Prism components
- [ ] [R26] Per-denomination and aggregate displays continue to match the requirement acceptance criteria; the Prism swap introduces no data or calculation change

## Non-Functional Acceptance Criteria

- [ ] [R27] Security and permission behavior is unchanged: no page renders data outside the user's scope, and failure to resolve scope still shows no data (fail-closed)
- [ ] [R28] No staff personal data, credentials or tokens appear in screen markup, logs or test fixtures introduced by this feature
- [ ] [R29] The vendored Prism copy and token usage are pinned to exact versions; no unreviewed third-party UI library is added
- [ ] [R30] The implementation does not introduce an unrelated domain, an alternative design system or a second styling framework
- [ ] [R31] Frontend unit tests (Vitest) cover Prism-based rendering of the Home view and routes; the Playwright browser test (dev sign-in and Home) still passes
- [ ] [R32] A verification step (lint rule, review checklist or documented grep check) detects hard-coded colors, spacing, typography values and non-Prism controls on Cash Intelligence screens
- [ ] [R33] The micro-frontend still loads in the template's development harness page and via `dev/ci.sh ui-open [user]` signed in as a seeded user
- [ ] [R34] Specs and tests that use the harness follow the developer-harness rule: developers verify their own deliveries on it; QA verifies the merged, deployed product

## Traceability

- [ ] [R35] Every implemented change maps back to specs.md Functional Requirements, Acceptance Scenarios, or Traceability Matrix entries
- [ ] [R36] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R37] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R38] Each acceptance criterion of AF-163 (Prism components, `--prism-*` tokens, child micro-frontend in the KBOP shell, non-Prism styling reported as a defect) is mapped to at least one verifiable item above
- [ ] [R39] Source References are cited with Golden Repo paths used: `cash-intelligence-golden-repo/astra.yaml`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`

## Open Questions (must not be implemented as assumptions)

- [ ] [R40] The Prism UI context pack selection has no page yet (`astra.yaml` notes "no selection page yet"); which Prism components exist for charts, quadrant charts, breadcrumbs with count chips and dropdown pickers is not stated. Do not assume component availability; record gaps instead
- [ ] [R41] How a "defect" is raised and tracked for non-Prism styling (tool, owner, severity, gate) is not defined in the source; do not invent a defect workflow
- [ ] [R42] Which published Prism release will replace the vendored copy, and when (TM-07, Q60), is not stated; do not assume a migration date or version

## Assumptions

### ASM-1
- [R43] Statement: A lint or review check that flags hard-coded colors, spacing, typography values and non-Prism controls is acceptable as the way to verify the "defect" criterion
- [R44] Source: AF-163 acceptance criterion "Styling outside Prism found on a Cash Intelligence screen is reported as a defect"; `code-repo-baseline.md` (unit and frontend test lanes exist)
- [R45] Rationale: The source says such styling is reported as a defect but names no detection mechanism; an automated check is the smallest testable way to make the criterion verifiable
- [R46] Potential impact: If the team prefers manual review only, the automated check may be unnecessary work; if a different tool is mandated, the check must be replaced
- [R47] Confidence: medium
- [R48] Recommended resolution: Confirm with the frontend owner whether an automated check or a manual review checklist is the accepted verification

### ASM-2
- [R49] Statement: Pages not yet built (Dashboard, Current Device Inventory, Historic EOD Inventory, TCR Usage Health and others) are subject to this checklist when they are built, rather than needing retrofit work now
- [R50] Source: AF-163 ("every screen specified or built"); `code-repo-baseline.md` (only the Home view and routes exist)
- [R51] Rationale: Only the Home view and two routes are built today, so the rule applies to them now and to later pages as they land
- [R52] Potential impact: If a cross-cutting retrofit or shared Prism wrapper library is expected, additional stories may be needed
- [R53] Confidence: medium
- [R54] Recommended resolution: Confirm with the Product Owner that this story governs all later page work and does not require a separate shared-component layer

## Notes

- [R55] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R56] Mark an item complete only after verifying actual implementation code and behavior.