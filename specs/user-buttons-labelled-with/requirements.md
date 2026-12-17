# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want buttons labelled with the action they perform so that I know what will happen before I select them (Feature 10773; User Story AF-160)

## Functional Acceptance Criteria

- [ ] [R1] Every button rendered on a Cash Intelligence screen has a visible label that states the action it performs (AF-160 AC1)
- [ ] [R2] The button that saves edits is labelled `Save changes` (AF-160 AC2)
- [ ] [R3] No button is labelled `Submit` or `OK`; each is replaced with a label describing its action (AF-160 AC3)
- [ ] [R4] Button labels follow sentence case: only the first word, proper nouns and component names are capitalised (AF-160 AC4)
- [ ] [R5] Buttons that confirm or cancel work (confirm, cancel, save, apply) in dialogs and forms carry action-describing labels, not generic ones
- [ ] [R6] Existing button actions and behavior are unchanged; only the label text changes

## UI Acceptance Criteria

- [ ] [R7] A repository-wide inventory of buttons in `frontend/` is completed, covering Home and any other built views, dialogs, the partner tenant switcher and any shared components, with each label reviewed against AF-160
- [ ] [R8] Button labels follow the Prism naming and casing guidance (`prism-naming-and-casing.md`): button labels in sentence case, e.g. `Save changes`, never `Save Changes`
- [ ] [R9] Button labels carry no terminal period and no trailing colon, per Prism casing rules
- [ ] [R10] Labels use numerals for countable items where a count appears in a label, per Prism casing rules
- [ ] [R11] Prism `Button` and `Icon Button` components are reused; the label is set through the component's label text, not by forking components
- [ ] [R12] Icon-only buttons expose an accessible name stating the action performed
- [ ] [R13] The existing Prism design-system and local UI conventions are followed, with no new casing or copy style introduced
- [ ] [R14] Button text does not truncate or break layout at supported viewport sizes after relabelling
- [ ] [R15] Label casing outside buttons and error message wording are not changed by this story (out of scope, covered by separate stories)

## API and Integration Acceptance Criteria

- [ ] [R16] No API contract, request or response shape changes are introduced; `ci-service-api.openapi.yaml` and the existing `/session`, `/session/tenants` and `/inventory/summary` behavior remain backward-compatible
- [ ] [R17] Button labels are not sourced from backend responses unless the existing code already does so
- [ ] [R18] Labels of buttons that trigger exports (for example the export and download actions on the Historic EOD Inventory and TCR Usage Health pages) describe the export action performed, without altering the exact export filenames stated in `export-and-report-specifications.md`

## Business Logic and Data Acceptance Criteria

- [ ] [R19] No business rules, thresholds, persistence, schema or data changes are made; the change is limited to presentation copy
- [ ] [R20] Existing action names defined in requirements remain recognisable after relabelling, for example `Export to CSV` and `Download audit report` in `req-historic-eod-inventory.md`; any proposed change to those source-stated names is recorded as an Open Question rather than applied unilaterally (OQ-NAMES-1)
- [ ] [R21] Open Question OQ-NAMES-1 is listed: the product decision on whether source-stated action names such as `Export to CSV` already satisfy the "action-describing" convention is not stated in the source; they must not be changed or kept on an assumption

## Non-Functional Acceptance Criteria

- [ ] [R22] Existing frontend unit tests (Vitest) and the Playwright end-to-end tests (`frontend/e2e/`, dev sign-in and Home) pass, with any selectors that depend on old button text updated
- [ ] [R23] A verification step (test or lint check) covers the highest-risk behavior: no rendered button label equals `Submit` or `OK`, and labels are sentence case
- [ ] [R24] Verification is run through the harness entry point (`dev/ci.sh test-frontend`, `dev/ci.sh e2e`) using seeded synthetic data only
- [ ] [R25] Prism terminology and casing rules from `prism-naming-and-casing.md` are applied wherever this feature touches button copy; no unrelated domain concepts are introduced
- [ ] [R26] No staff personal data, end-customer data or secrets are introduced into labels, fixtures or screenshots (`audit-and-security.md`)
- [ ] [R27] The implementation extends the existing `frontend/` micro-frontend skeleton described in `code-repo-baseline.md` and does not re-plan built items

## Traceability

- [ ] [R28] Every implemented change maps back to AF-160 and its four acceptance criteria
- [ ] [R29] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R30] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R31] Source References cited: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`

## Assumptions

### ASM-1
- [R32] Statement: The relabelling scope is every button in the built `frontend/` (Home view, dialogs, shared components, partner tenant switcher if present), not only buttons on the pages whose requirements are listed in the Golden Repo.
- [R33] Source: AF-160 AC1 ("Every button in Cash Intelligence screens")
- [R34] Rationale: The acceptance criterion states every button, and the code baseline lists only a Home view and a skeleton as built.
- [R35] Potential impact: If more pages are built before implementation, the inventory grows; if the scope was meant to be narrower, some relabelling is unnecessary.
- [R36] Confidence: medium
- [R37] Recommended resolution: Product Owner confirms scope against the set of pages built when the story is picked up.

### ASM-2
- [R38] Statement: Icon-only buttons need an accessible name that states the action, even though AF-160 covers only visible labels.
- [R39] Source: AF-160 AC1 combined with the accessibility expectations of the Prism design system
- [R40] Rationale: A button without a text label cannot satisfy "labelled with the action it performs" for assistive technology.
- [R41] Potential impact: Slightly broader change set than visible text alone.
- [R42] Confidence: medium
- [R43] Recommended resolution: Product Owner or design owner confirms the accessible-name expectation.

### ASM-3
- [R44] Statement: Prism's `Button` components follow the same sentence-case rule as other button labels and need no exemption.
- [R45] Source: `prism-naming-and-casing.md` (button label example `Save changes`, not `Save Changes`)
- [R46] Rationale: The Prism rule states that buttons are ordinary language and take sentence case.
- [R47] Potential impact: None if correct; component-level overrides would be needed otherwise.
- [R48] Confidence: high
- [R49] Recommended resolution: None needed unless the design owner states an exception.

## Notes

- [R50] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R51] Mark an item complete only after verifying actual implementation code and behavior.