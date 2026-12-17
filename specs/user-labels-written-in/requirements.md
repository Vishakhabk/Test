# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want labels written in sentence case without trailing colons so that screens read consistently and are easy to scan (Feature 10772; User Story AF-159)

## Functional Acceptance Criteria

- [ ] [R1] Every label and heading on every Cash Intelligence screen capitalises only the first word, proper nouns and component names (AF-159 AC1)
- [ ] [R2] Proper nouns and component names render with their defined capitalisation and are not forced to lowercase (AF-159 AC2); product and institution names keep their capitals, per `prism-naming-and-casing.md`
- [ ] [R3] No label on any Cash Intelligence screen ends with a colon (AF-159 AC3)
- [ ] [R4] A label that previously ended with a colon is displayed with the colon removed and its meaning unchanged (AF-159 AC4)
- [ ] [R5] Label categories named in the story are covered: field labels, headings, filters, column headers and widget labels
- [ ] [R6] Button wording and error message wording are not changed by this feature (out of scope, covered by separate stories)

## UI Acceptance Criteria

- [ ] [R7] Existing screens are inventoried (e.g. Dashboard widgets, Current Device Inventory, Historic EOD Inventory, Cash Order Management, Overstock Analysis, TCR/TCD Maintenance Status, TCR/TCD Usage and Health, Settings, Profile) and every ordinary-language label on each is corrected
- [ ] [R8] Table column headers use sentence case. Examples: "Notes moved", "Total downtime (min)", "Left side usage", "End of day total", with denomination headers such as $100 unchanged
- [ ] [R9] Form labels, filter labels and selector labels (Period, Device type, Region, Branch) are sentence case with no trailing colon
- [ ] [R10] Badges, chips, menu items, tabs, tooltips, empty-state text and dialog headings use sentence case, e.g. "Pending review", "No transfers yet"
- [ ] [R11] The overline or eyebrow text style is set in sentence case, not forced to uppercase
- [ ] [R12] No terminal period is added to labels, badges or single-phrase helper text (Prism casing rule); full-sentence descriptions keep their period
- [ ] [R13] Switch labels describe the ON state and remain sentence case
- [ ] [R14] Existing Prism design-system components and conventions are used; no ad-hoc per-screen casing overrides (e.g. CSS `text-transform`) are introduced to fake sentence case
- [ ] [R15] Component names keep their defined capitalisation when they appear in label text (e.g. "Coin dispenser" in sentence case, but defined names such as "TCR" and "ATM" keep their capitals)
- [ ] [R16] Acronyms and abbreviations keep their established capitalisation (ATM, TCR, TCD, EOD, CSV)
- [ ] [R17] Responsive and accessible behaviour is unchanged: accessible names (`aria-label` and equivalents) match the corrected visible label text

## API and Integration Acceptance Criteria

- [ ] [R18] Label text is corrected in the presentation layer only, with no change to API field names, response shapes or the `ci-service` API contract
- [ ] [R19] Server-supplied display strings (e.g. enumerated names, catalogue names) are not altered in storage to achieve casing; any transformation happens in the UI layer, or the source label is corrected where the UI owns it
- [ ] [R20] Source-defined proper nouns coming from tenant or catalogue data (institution names, device model names, branch and region names) are displayed as stored and not lowercased
- [ ] [R21] Existing contracts remain backward-compatible

## Business Logic and Data Acceptance Criteria

- [ ] [R22] Label strings are centralised or consistently sourced (e.g. a single copy resource or constants per screen) so the convention is applied uniformly and is maintainable
- [ ] [R23] A rule exists for deciding what counts as a proper noun or component name (per `prism-naming-and-casing.md`), applied consistently across screens
- [ ] [R24] Removing a trailing colon does not alter the label's meaning or the field-to-label association
- [ ] [R25] Customer-visible data is not altered: user-entered values, device names and tenant data are not re-cased

## Non-Functional Acceptance Criteria

- [ ] [R26] Golden Repo terminology is applied: Prism 2.0 naming and casing rules (`prism-naming-and-casing.md`, GR-ARC-006) are followed for all ordinary-language text; names are Title Case, ordinary language is sentence case
- [ ] [R27] The implementation does not introduce an unrelated domain or restyle unrelated UI (button wording, error wording, layout)
- [ ] [R28] Export and report content is unaffected unless it renders UI labels; filenames and CSV column names stated in `export-and-report-specifications.md` are not changed by this feature unless separately required
- [ ] [R29] Tests or verification steps cover the highest-risk behaviour: an automated scan of rendered labels or copy resources for trailing colons and non-sentence-case ordinary text, plus visual or browser verification of each screen
- [ ] [R30] The existing frontend test lanes (Vitest, Playwright via `dev/ci.sh test-frontend` and `e2e`) pass after the changes, with any label-dependent assertions updated to the corrected text
- [ ] [R31] No placeholder or example data from the casing guide (fictional institution names) leaks into product copy; no end-customer personal data is introduced

## Traceability

- [ ] [R32] Every implemented change maps back to AF-159 acceptance criteria 1–4 or to `prism-naming-and-casing.md`
- [ ] [R33] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R34] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R35] Source References cited: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`

## Assumptions

### ASM-1
- [R36] Statement: The screens in scope are the existing pages and widgets named in the page and widget catalog, plus the Home view and the frontend skeleton already built, and any later pages built under their own stories must follow the same convention.
- [R37] Source: `page-and-widget-catalog.md`; `code-repo-baseline.md` (frontend state)
- [R38] Rationale: AF-159 says "every Cash Intelligence screen" without enumerating them; the catalog and baseline are the nearest evidence of which screens exist.
- [R39] Potential impact: A screen missed in the inventory could retain old casing or colons.
- [R40] Confidence: medium
- [R41] Recommended resolution: Product owner confirms the screen list for this story; pages not yet built inherit the convention in their own stories.

### ASM-2
- [R42] Statement: Acronyms and established device-type abbreviations (ATM, TCR, TCD, EOD, CSV) are treated as component or proper names that keep their capitalisation.
- [R43] Source: AF-159 AC2 ("proper nouns and component names"); `prism-naming-and-casing.md`
- [R44] Rationale: The source says proper nouns and component names keep defined capitalisation but does not list these abbreviations explicitly.
- [R45] Potential impact: If Product wants acronyms handled differently, a second pass over labels would be needed.
- [R46] Confidence: high
- [R47] Recommended resolution: Confirm during review of the corrected label inventory.

### ASM-3
- [R48] Statement: Casing is corrected in frontend label copy and not by CSS text transformation or by changing stored data.
- [R49] Source: `prism-naming-and-casing.md` (labels are authored in sentence case; the overline style is not forced to uppercase)
- [R50] Rationale: The Prism guidance specifies authoring sentence case text; CSS transforms cannot reliably preserve proper nouns.
- [R51] Potential impact: Minimal; this is an implementation approach rather than a behaviour change.
- [R52] Confidence: high
- [R53] Recommended resolution: None needed unless the frontend team has a different localisation mechanism.

### ASM-4
- [R54] Statement: Accessible names and tooltips are in scope for the same convention because they are ordinary-language text shown to or announced for users.
- [R55] Source: `prism-naming-and-casing.md` (tooltips, messages, descriptions are ordinary language)
- [R56] Rationale: AF-159 lists labels and headings but the Prism rule extends to all ordinary language except button and error wording, which the story excludes.
- [R57] Potential impact: Tooltips left unchanged would be inconsistent with the story's intent.
- [R58] Confidence: medium
- [R59] Recommended resolution: Product owner confirms whether tooltips and descriptions are in scope or deferred.

## Notes

- [R60] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R61] Mark an item complete only after verifying actual implementation code and behavior.
- [R62] No unresolved Open Questions were present in the source context for this story; the assumptions above cover only gaps in detail, not product decisions.