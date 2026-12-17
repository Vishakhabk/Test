# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want each screen composed around the work being done so that I am not presented with a grid of equal cards (Feature 10779; US AF-166)

## Functional Acceptance Criteria

- [ ] [R1] Each screen design records the work being done on that screen and the composition chosen for it (AF-166 AC1)
- [ ] [R2] The composition of each screen is derived from the stated work, not from a uniform layout template (AF-166 desired state)
- [ ] [R3] No screen is composed as a grid of equal cards unless the work being done on that screen is documented as justifying equal weighting (AF-166 AC2)
- [ ] [R4] Primary work on each screen is visually more prominent than supporting content (AF-166 AC3)
- [ ] [R5] Destructive actions, irreversible submissions and money movement already identified for a screen are placed according to that screen's chosen composition (AF-166 AC4)
- [ ] [R6] Identification of destructive actions, irreversible submissions and money movement is not re-implemented here; this story consumes the identification only (AF-166 out of scope)
- [ ] [R7] Each composition decision is verified against the actual rendered screen, not only against the design statement

## UI Acceptance Criteria

- [ ] [R8] Each screen implemented in the Cash Intelligence micro-frontend (`frontend/`) has a visible emphasis hierarchy: primary work area first, supporting content subordinate (size, position or weight)
- [ ] [R9] The Dashboard (page-and-widget-catalog.md: seven clickable summary widgets) is reviewed for equal-card grid composition; any equal weighting is justified in the screen's recorded work statement, or the layout is changed
- [ ] [R10] Detail pages with a defined primary task (for example the Historic EOD Inventory chart and drill-down, Cash Order Management, TCR Usage Health quadrant chart and its detail table) place that task as the dominant region
- [ ] [R11] Screen text follows Prism naming and casing: sentence case for labels, headings, buttons and messages; Title Case only for names (prism-naming-and-casing.md)
- [ ] [R12] Prism design-system conventions and tokens are used for emphasis; no ad hoc styling bypasses the vendored Prism copy
- [ ] [R13] Layout and emphasis choices do not introduce non-source behavior (no new widgets, routes or actions)
- [ ] [R14] Accessibility and responsive expectations for any restructured screen are not regressed; detailed expectations are an Open Question (see Notes)

## API and Integration Acceptance Criteria

- [ ] [R15] No new API operations, contracts or integrations are introduced by this feature; the story is a presentation and composition concern
- [ ] [R16] Existing ci-service endpoints used by the screens (`/session`, `/session/tenants`, `/inventory/summary`) keep their request and response contracts unchanged
- [ ] [R17] Page data continues to be read through the scoped queries; re-composing a screen does not bypass scope views or fail-open on missing scope (identity-and-access design)
- [ ] [R18] Role-based visibility is preserved after recomposition: Admin, User and Service Provider see the same pages and data as before, and a Service Provider still sees only the TCR/TCD pages (personas-and-roles.md)

## Business Logic and Data Acceptance Criteria

- [ ] [R19] No business rule, threshold, calculation or classification is changed by recomposing a screen (business-rules.md, default-threshold-settings.md)
- [ ] [R20] Device-scope rules still hold on recomposed screens (for example Coin Dispensers merged into the linked TCR and labelled "(+ coins)" where the source requires it)
- [ ] [R21] Exports and report specifications are unaffected by layout changes (export-and-report-specifications.md)
- [ ] [R22] Data shown with emphasis keeps its "as of" freshness labelling where the source requires it (freshness-options.md)
- [ ] [R23] No new entities, fields or persistence are required by this feature
- [ ] [R24] Source detail not decided by the story (see Open Questions in Notes) is not implemented as an assumption

## Non-Functional Acceptance Criteria

- [ ] [R25] Recomposed screens do not weaken access control: scope applied by the service, fail-closed behavior and role routing remain intact (audit-and-security.md, identity-and-access)
- [ ] [R26] No end-customer personal data and no secrets appear in layouts, fixtures, screenshots or logs; fixtures use synthetic data only (harness-intent.md)
- [ ] [R27] Golden Repo terminology (Region, Branch/Site, Device, TCR, TCD, ATM, Cash Intelligence Dashboard, etc.) is used verbatim on recomposed screens (glossary.md, page-and-widget-catalog.md)
- [ ] [R28] The implementation does not introduce an unrelated domain
- [ ] [R29] Verification covers the highest-risk behavior: primary work prominence, and destructive, irreversible and money-movement action placement per screen
- [ ] [R30] Frontend unit tests (Vitest) and, where behavior is user-visible, the Playwright browser lane via `dev/ci.sh` cover any changed screen (code-repo-baseline.md; test-unit, test-frontend, e2e)
- [ ] [R31] Extends the existing `frontend/` skeleton and Home view; does not re-plan Built items (code-repo-baseline.md)

## Traceability

- [ ] [R32] Every implemented change maps back to AF-166 acceptance criteria (AC1–AC4) or to the source-backed page definitions in the requirement registers
- [ ] [R33] Each screen's recorded work statement and composition choice is traceable to the page it describes (page-and-widget-catalog.md, navigation-and-routes.md)
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R36] Statement: "The work being done" for each screen is recorded by the delivery team as a short statement stored alongside that screen's design or specification.
- [R37] Source: AF-166 AC1 requires each screen design to state the work being done; no storage location or format is given.
- [R38] Rationale: The checklist needs a verifiable artifact to check against.
- [R39] Potential impact: A different location or format changes where and how reviewers verify AC1.
- [R40] Confidence: medium
- [R41] Recommended resolution: Product owner and design owner confirm where and in what form the work statement is kept.

### ASM-2
- [R42] Statement: Equal weighting may be used for a screen only when its recorded work statement explicitly justifies it.
- [R43] Source: AF-166 AC2 ("unless the work being done justifies equal weighting").
- [R44] Rationale: A testable condition is needed to apply the exception.
- [R45] Potential impact: Reviewers might otherwise accept or reject equal-card layouts inconsistently.
- [R46] Confidence: medium
- [R47] Recommended resolution: Design owner defines the justification criterion.

### ASM-3
- [R48] Statement: Prominence is verified by design and code review of size, position and weight relative to supporting content on the rendered screen, rather than by a numeric measure.
- [R49] Source: AF-166 AC3 (qualitative wording); Prism conventions.
- [R50] Rationale: The story gives no metric for "visually more prominent".
- [R51] Potential impact: A stricter, measurable standard would change the verification step.
- [R52] Confidence: medium
- [R53] Recommended resolution: Design owner confirms the review method or supplies a measure.

## Notes

- [R54] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R55] Mark an item complete only after verifying actual implementation code and behavior.
- [R56] Open Questions (not implemented as assumptions):
  - The set of screens in scope for recomposition is not stated by the story; the Golden Repo lists the Dashboard and the detail pages, and some pages have no route (OQ-004 in assumptions-dependencies-open-questions.md). Do not infer scope beyond the pages named in the source.
  - The list of destructive actions, irreversible submissions and money movement per screen is delivered by a separate story (out of scope here); until it exists, placement checks apply only to items already identified.
  - Accessibility and responsive behavior targets for recomposed screens, and any non-functional (NFR) targets, are not stated in the sources; do not invent them.
  - Whether "cash operations user" is a distinct role or a label for Admin/User is unresolved (OQ-012); do not implement role-specific compositions from this label.
- [R57] The Prism naming and casing guide is a verbatim copy and must not be edited here; Prism release changes are taken from the Prism repository.