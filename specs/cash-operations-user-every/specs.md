# Feature: As a cash operations user, I want every Cash Intelligence screen built with Prism components and tokens so that screens look and behave consistently inside the KBOP shell
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence ships as a child micro-frontend of the KBOP shell. This feature requires that every Cash Intelligence screen be composed from the Prism 2.0 React component library (`@kinective/prism-react`) and styled only with `--prism-*` design tokens, so that screens look and behave consistently with the rest of the shell. It also establishes that Cash Intelligence screens are delivered as a child micro-frontend loaded inside the KBOP shell, and that any styling outside Prism found on a Cash Intelligence screen is reported as a defect.

The problem solved is visual and behavioral inconsistency between Cash Intelligence and the KBOP shell. The expected outcome is that cash operations users experience Cash Intelligence as a native part of KBOP, and that the design-system conformance rule is verifiable and enforceable at the screen level.

## Scope

**In scope**
- Use of `@kinective/prism-react` components for all UI controls rendered on Cash Intelligence screens.
- Use of `--prism-*` tokens for colors, spacing and typography on Cash Intelligence screens.
- Delivery of Cash Intelligence screens as a child micro-frontend loaded inside the KBOP shell.
- Defect reporting for any non-Prism styling found on a Cash Intelligence screen.
- Applicable Prism naming and casing conventions for user-facing text and names on those screens (see Applicable Engineering Guidance).

**Out of scope**
- Business behavior, data, thresholds and page logic of individual Cash Intelligence pages (covered by their own feature specs).
- Changes to the Prism 2.0 library or token definitions themselves.
- Changes to the KBOP shell.
- Product delivery timelines or sprint calendars; TDD test artifacts (per generation constraints).

## Application Type & Platform Context

- Architecture style (user-selected): monolith.
- Application types (user-selected / admitted job settings): not stated; no job-settings application-type selection was provided in the source. Heuristic hints only suggest a web UI; this is not used as source evidence. See Open Questions.
- Delivery shape per user story AF-163: Cash Intelligence screens are delivered as a child micro-frontend of the KBOP shell; the micro-frontend is a React web component (`kbop-cash-intelligence`) served by the `api` deployment unit of ci-service at `/mfe/ci/` (cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md).

## Actors and Permissions

| Actor | Relevance to this feature |
|---|---|
| Cash operations user | Beneficiary: experiences consistent look and behavior across Cash Intelligence screens inside the KBOP shell. |
| Developer / delivery team | Builds screens with Prism components and tokens; fixes reported defects. |
| Reporter of defects | Any person who observes non-Prism styling on a Cash Intelligence screen (who may report is not stated; see Open Questions). |

Cash Intelligence roles (Admin, User, Service Provider) govern page access, not this feature; this feature applies equally to every screen regardless of role (cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md). The source does not define any permission specific to this feature.

## Feature Development Intent

This is feature-development work. The behavior to be built or changed is the UI foundation of every Cash Intelligence screen: controls come from `@kinective/prism-react`, visual values come from `--prism-*` tokens, and the screens load as a child micro-frontend inside the KBOP shell. The delivered outcome is a set of screens that are visually and behaviorally consistent with the Prism 2.0 design system and verifiable against that standard.

The code repository already contains a micro-frontend skeleton (React 19 web component from the Crossroads template, on a vendored Prism copy, with a Home view and a not-found route). Generated work extends that code rather than planning it again (cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md).

## UI Design & Interaction Contract

1. **Component source.** Every UI control on a Cash Intelligence screen is rendered with a component from `@kinective/prism-react`.
2. **Token source.** Colors, spacing and typography use `--prism-*` tokens; hard-coded values for these are not permitted.
3. **Shell integration.** Screens render inside the KBOP shell as a child micro-frontend and share its look and behavior.
4. **Non-conformance.** Styling outside Prism on a Cash Intelligence screen is a defect.
5. **Naming and casing (applies where Prism rules govern text on these screens).**
   - Names of components, pages, styles and defined terms are Title Case; ordinary-language text (labels, headings, buttons, messages, tooltips, descriptions) is sentence case.
   - No trailing colons on form labels; no terminal period on labels, buttons, badges or single-phrase helper text; full-sentence descriptions and error messages take a period.
   - Error messages say how to fix the problem; switch labels describe the ON state; numerals are used for countable quantities.
   - Illustrative content must be fictional and must not include real end-customer personal data.
6. Specific screens, layouts, navigation, copy and validation messages for individual Cash Intelligence pages are defined by their own feature specs and are not defined here. Accessibility expectations beyond what Prism provides are not stated in the source (see Open Questions).

## API Contract

No API operations are defined or required by this feature in the source. The only platform-delivery statement is that the screens are served as a child micro-frontend of the KBOP shell. No endpoints, inputs, outputs or errors are specified for this feature; none are invented here.

## Business Logic & Rules

- BR-1: A Cash Intelligence screen conforms only if all its UI controls come from `@kinective/prism-react`.
- BR-2: A Cash Intelligence screen conforms only if its colors, spacing and typography come from `--prism-*` tokens rather than hard-coded values.
- BR-3: A Cash Intelligence screen must be delivered as a child micro-frontend loaded inside the KBOP shell.
- BR-4: Any styling outside Prism found on a Cash Intelligence screen is reported as a defect.
- BR-5: The Prism naming and casing rules in cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md apply to naming and ordinary-language text where they cover the content in question.

## Data Model & Validation

No persisted data entities or fields are defined by this feature. The conformance rules in Business Logic & Rules (BR-1 to BR-4) are the validation criteria for each screen. The Prism copy of casing rules is a verbatim, read-only copy refreshed per Prism release and is not edited in the Cash Intelligence repository.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Every Cash Intelligence screen shall render its UI controls with components from `@kinective/prism-react`. |
| FR-2 | Colors on Cash Intelligence screens shall use `--prism-*` tokens rather than hard-coded values. |
| FR-3 | Spacing on Cash Intelligence screens shall use `--prism-*` tokens rather than hard-coded values. |
| FR-4 | Typography on Cash Intelligence screens shall use `--prism-*` tokens rather than hard-coded values. |
| FR-5 | Cash Intelligence screens shall be delivered as a child micro-frontend loaded inside the KBOP shell. |
| FR-6 | Styling outside Prism found on a Cash Intelligence screen shall be reported as a defect. |
| FR-7 | Text on Cash Intelligence screens shall follow the applicable Prism naming and casing conventions (names Title Case; labels, headings, buttons, messages, tooltips and descriptions in sentence case; no trailing colons on form labels; no terminal period on labels, buttons, badges or single-phrase helper text). |

## Non-Functional Requirements

- NFR-1 (Consistency): Look and behavior of Cash Intelligence screens must be consistent with the Prism 2.0 design system within the KBOP shell (user story AF-163 intent).
- NFR-2 (Verifiability): Conformance to FR-1 to FR-4 must be checkable on each screen so that deviations can be identified and reported as defects. How this check is performed (review, automated lint, visual review) is not stated; see Open Questions.
- NFR-3 (Data privacy in UI content): Illustrative UI content, fixtures and screenshots must not contain real end-customer personal data (cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md; Cash Intelligence holds no end-customer PII, cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md).
- No performance, reliability or compliance targets are stated for this feature in the source.

## Applicable Engineering Guidance

Non-normative engineering guidance (not requirements):

- **Prism naming and casing** — cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md. Informs FR-7 where text on Cash Intelligence screens is covered by those rules. The primary colour role is `primary` (no `brand` token); `Variant=Secondary` and `Variant=Tertiary` on Button describe emphasis level, not the teal or navy colour roles.
- **Code repository baseline** — cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md. The micro-frontend skeleton, Home view and route set already exist; generated work should extend them and name existing modules and paths rather than re-planning them. The skeleton currently runs on a vendored copy of Prism (temporary measure TM-07).
- **Repository manifest** — cash-intelligence-golden-repo/repo-manifest.yaml lists `astra.yaml` as the Prism UI context pack ("no selection page yet"), relevant when Prism UI context is selected for generation.
- **Audit and security** — cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md. Application logs carry the KBOP user id and correlation id, not email or tokens; relevant to any UI-side logging introduced while building screens.

## Acceptance Scenarios

**AS-1 Prism components (happy path)**
- Given a Cash Intelligence screen is built
- When its UI controls are inspected
- Then every control is rendered with a component from `@kinective/prism-react`.

**AS-2 Prism tokens (happy path)**
- Given a Cash Intelligence screen is built
- When its colors, spacing and typography are inspected
- Then each value comes from a `--prism-*` token and no hard-coded value is used.

**AS-3 Child micro-frontend in the KBOP shell (happy path)**
- Given a signed-in cash operations user opens Cash Intelligence in KBOP
- When a Cash Intelligence screen loads
- Then it is delivered as a child micro-frontend loaded inside the KBOP shell.

**AS-4 Non-Prism styling reported (failure path)**
- Given styling outside Prism is found on a Cash Intelligence screen (a non-Prism control or a hard-coded color, spacing or typography value)
- When the finding is raised
- Then it is reported as a defect.

**AS-5 Casing conformance (alternate path)**
- Given a Cash Intelligence screen shows a button label, a form label and a component name
- When the text is reviewed against the Prism casing rules
- Then labels and buttons are in sentence case without trailing colons or terminal periods, and component or page names are in Title Case.

**AS-6 Multiple screens (consistency)**
- Given several Cash Intelligence screens (for example Home and any later page)
- When they are compared inside the KBOP shell
- Then they share the same Prism-based look and behavior.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-163 / Feature 10776 | FR-1: Controls from `@kinective/prism-react` | AC: Every Cash Intelligence screen renders its UI controls with components from @kinective/prism-react | AS-1, AS-6 |
| AF-163 / Feature 10776 | FR-2, FR-3, FR-4: `--prism-*` tokens for color, spacing, typography | AC: Colors, spacing and typography use --prism-* tokens rather than hard-coded values | AS-2 |
| AF-163 / Feature 10776 | FR-5: Child micro-frontend inside KBOP shell | AC: Screens are delivered as a child micro-frontend loaded inside the KBOP shell | AS-3 |
| AF-163 / Feature 10776 | FR-6: Non-Prism styling reported as defect | AC: Styling outside Prism found on a Cash Intelligence screen is reported as a defect | AS-4 |
| AF-163 / GR-ARC-006 (prism-naming-and-casing.md) | FR-7: Prism naming and casing conventions | Derived from the Golden Repo naming and casing rules; no explicit story AC | AS-5 |
| AF-163 / Feature 10776 | NFR-1: Consistency inside KBOP shell | Feature intent (consistent look and behavior) | AS-6 |

## Open Questions

1. **Application type:** No user-selected application types or admitted job-settings classification were provided; only a heuristic web hint exists. Confirm the application type(s) for this work.
2. **Conformance verification method:** How is conformance to FR-1 to FR-4 checked (code review, automated lint or stylelint rule, visual regression, manual QA review)? The source says deviations are reported as defects but not how they are detected.
3. **Defect process:** Who may report non-Prism styling, to which backlog or tool, and what severity or priority applies? Is there a target resolution expectation?
4. **Scope of "every screen":** Does the rule cover only user-facing pages, or also dialogs, toasts, error pages, print or report views (for example the printable audit report) and chart components? Prism may not provide every control needed (for example charts); the source does not state how such gaps are handled.
5. **Prism version and vendored copy:** The skeleton uses a vendored Prism copy until a published release supports React 19 (TM-07; Q60). Which `@kinective/prism-react` version is the conformance baseline, and does the vendored copy satisfy the "from @kinative/prism-react" requirement during the interim?
6. **Prism UI context pack:** `astra.yaml` is named as the Prism UI context pack but "no selection page yet". Confirm which Prism UI guidance (component catalogue, token reference) is authoritative for generation.
7. **Accessibility:** No accessibility expectations beyond Prism's own are stated. Confirm whether additional accessibility criteria apply to Cash Intelligence screens.
8. **Responsive and browser support:** Not stated in the source.
9. **Shell contract details:** Shell mount point, theming hand-off from KBOP to the micro-frontend, and any shared-style isolation rules (for example shadow DOM versus global tokens) are not stated.
10. **Existing non-Prism styling:** Whether the existing skeleton (Home view, summary card) already deviates from Prism and requires remediation is not stated.

## Source References

- Feature ID / Reference: 10776
- User story: AF-163 — "As a cash operations user, I want every Cash Intelligence screen built with Prism components and tokens so that screens look and behave consistently inside the KBOP shell" (acceptance criteria and description as provided in SOURCE CONTEXT)
- Golden Repo files used:
  - cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md
  - cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md
  - cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md
  - cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md
  - cash-intelligence-golden-repo/repo-manifest.yaml
- Golden Repo files provided in selection but not applied to this feature's requirements (business, data and page-specific content covered by other work-item group specs): freshness-options, page-and-widget-catalog, export-and-report-specifications, req-historic-eod-inventory, req-tcr-usage-health, extension-points, ddl-deviations, architecture-overview, harness-intent, product-overview, golden-repo-charter, draft-status-and-gaps, minimum-brd-context-pack, project-charter, ci-service-api.openapi.yaml.