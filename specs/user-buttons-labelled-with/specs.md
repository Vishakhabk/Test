# Feature: As a user, I want buttons labelled with the action they perform so that I know what will happen before I select them
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence screens contain buttons that save, confirm and cancel work. Today a button may carry a generic word such as "Submit" or "OK", which hides the action it will perform. This feature establishes a copy convention: every button label names the action it performs, in sentence case, so a user knows what will happen before selecting it.

Expected outcome: every button across Cash Intelligence screens states its action (for example, **Save changes**); no button reads **Submit** or **OK**; and all button labels follow the Prism 2.0 sentence-case rule.

This spec covers one story (AF-160) under feature 10773, within the broader per-work-item-group spec generation for the Cash Intelligence monolith. It is a copy-and-labelling convention, not a new capability.

## Scope

**In scope**
- The visible text label of every button in Cash Intelligence screens.
- Replacing generic labels ("Submit", "OK") with labels that describe the action performed.
- Sentence-case treatment of button labels: only the first word, proper nouns and component names are capitalised.
- Ongoing conformance: any button added to Cash Intelligence screens follows the same convention.

**Out of scope** (per user story AF-160)
- Label casing outside buttons (covered by a separate story).
- Error message wording (covered by a separate story).
- Governance and design-system conventions beyond button labelling, which are generated as their own work-item-group specs.
- TDD test artifacts, delivery timelines and sprint calendars (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not stated in the source; heuristic platform hints are "unknown" and are not treated as evidence. See Open Questions.
- The Golden Repo describes Cash Intelligence as served through a React web-component micro-frontend (`kbop-cash-intelligence`) on Prism; this is context for where the buttons live, not a derived requirement of this feature.
- Delivery order is not stated in the source.

## Actors and Permissions

| Actor | Relationship to this feature |
|---|---|
| Any signed-in Cash Intelligence user (Admin, User, Service Provider) | Reads button labels and selects buttons. The convention applies identically to every role's screens. |

The source supports no role-specific variation in button labelling. Roles and their page access are defined in `personas-and-roles.md`; this feature adds no permission rules.

## Feature Development Intent

This is feature-development work because it requires changing user-facing behaviour of existing screens: existing generic button labels must be replaced, and the convention must hold for all buttons that exist or are added. The deliverable is a consistent set of action-describing, sentence-case labels, so a user can predict the result of selecting any button.

## UI Design & Interaction Contract

**Label content**
- Each button label states the action the button performs (for example, a button that saves edits is labelled **Save changes**).
- No button is labelled **Submit** or **OK**.
- Generic wording is replaced with action-describing wording.

**Label casing** (per Golden Repo `prism-naming-and-casing.md`)
- Button labels use sentence case: capitalise the first word, plus proper nouns and component names only. Correct: `Save changes`. Wrong: `Save Changes`.
- No terminal period on button labels.
- No trailing colons on labels.
- Product and institution names keep their capitals in sentence case.

**Illustrative examples** (labels from the source or Golden Repo; not an exhaustive inventory)

| Context | Correct label | Not acceptable |
|---|---|---|
| Saving edits | Save changes | Submit, OK, Save Changes |
| Existing page actions named in the Golden Repo | Export to CSV, Download audit report | (generic or title-cased variants) |

Note: "Export to CSV" and "Download audit report" appear in the Historic EOD Inventory requirements and are already action-describing; they are cited as in-product examples, not as changes. Screens, layouts, navigation and button styling are unchanged by this feature.

**Accessibility:** no accessibility requirement is stated in the source for this story. See Open Questions.

## API Contract

Not applicable. The source describes no API operations, inputs, outputs or errors for this feature. No endpoint is introduced or changed.

## Business Logic & Rules

- BR-1: Every button in Cash Intelligence screens must have a label that states the action it performs.
- BR-2: A button that saves edits is labelled **Save changes**.
- BR-3: The labels **Submit** and **OK** are not permitted on any button.
- BR-4: Button labels follow sentence case; only proper nouns and component names are capitalised.
- BR-5 (from Golden Repo casing rules, applied to buttons): no terminal period on a button label; product and institution names retain their capitals.

## Data Model & Validation

No data entities or fields are introduced. Validation is on presentation text only:
- A button label must not equal "Submit" or "OK" (case-insensitive comparison is recommended; see Open Questions).
- A button label must be in sentence case per BR-4.

Any label inventory or storage mechanism (for example, string resources) is not specified in the source.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Every button in Cash Intelligence screens shall display a label stating the action it performs. |
| FR-2 | A button that saves edits shall be labelled "Save changes". |
| FR-3 | No button shall be labelled "Submit" or "OK". |
| FR-4 | Button labels shall follow sentence case, with only proper nouns and component names capitalised. |
| FR-5 | Button labels shall not end with a terminal period. |
| FR-6 | Generic button labels existing before this change shall be replaced with action-describing labels. |
| FR-7 | Buttons added to Cash Intelligence screens after this change shall conform to FR-1 through FR-5. |

## Non-Functional Requirements

No performance, reliability, security, compliance or observability requirements are stated in the source for this story. Consistency is the only quality attribute: the same convention applies to every Cash Intelligence screen, for all roles.

## Applicable Engineering Guidance

Non-normative engineering guidance selected for this job. It informs implementation but is not a requirement of this spec.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism 2.0 casing rules (verbatim copy of `ai-resources/casing.md`): names are Title Case; labels, buttons, headings and messages are sentence case; no terminal period on buttons; example `Save changes` (correct) vs `Save Changes` (wrong).

## Acceptance Scenarios

**Scenario 1 — Every button names its action (happy path)**
- Given a user views any Cash Intelligence screen
- When the user reads the buttons on the screen
- Then each button label states the action it performs

**Scenario 2 — Save-edits button wording**
- Given a screen where a button saves the user's edits
- When the button is displayed
- Then its label is "Save changes"

**Scenario 3 — Generic labels are absent**
- Given the set of buttons across Cash Intelligence screens
- When their labels are reviewed
- Then no button is labelled "Submit" or "OK"

**Scenario 4 — Sentence case**
- Given a button whose label has more than one word
- When the label is displayed
- Then only the first word, proper nouns and component names are capitalised (for example, "Save changes", not "Save Changes")

**Scenario 5 — Failure path: non-conforming label**
- Given a button labelled "Submit", "OK" or title-cased (for example, "Save Changes")
- When the screen is reviewed against this spec
- Then the label is recorded as non-conforming and corrected before the screen is accepted

**Scenario 6 — New buttons**
- Given a new button is added to a Cash Intelligence screen
- When its label is defined
- Then the label names the action performed, is in sentence case, and is not "Submit" or "OK"

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-160 | FR-1 Every button states its action | AC1: Every button in Cash Intelligence screens has a label that states the action it performs | Scenario 1, Scenario 6 |
| AF-160 | FR-2 Save-edits button labelled "Save changes" | AC2: A button that saves edits is labelled Save changes | Scenario 2 |
| AF-160 | FR-3 No "Submit" or "OK" labels; FR-6 replace generic labels | AC3: No button is labelled Submit or OK | Scenario 3, Scenario 5 |
| AF-160 | FR-4 Sentence case; FR-5 no terminal period | AC4: Button labels follow sentence case, with only proper nouns and component names capitalised | Scenario 4, Scenario 5 |
| AF-160 | FR-7 Conformance for new buttons | AC1 and AC4 applied to future buttons | Scenario 6 |
| GR: prism-naming-and-casing.md | BR-5 No terminal period; proper nouns keep capitals | Supports AC4 | Scenario 4 |

## Open Questions

1. **Application types:** which application types and delivery order apply (web only, or others)? The source gives only the monolith architecture style.
2. **Button inventory:** is there an authoritative list of every button in Cash Intelligence screens and its current label? Without it, completeness of FR-1/FR-6 cannot be verified.
3. **Replacement wording:** what is the approved replacement label for each existing generic button other than the save-edits case? Only "Save changes" is specified.
4. **Confirm and cancel buttons:** the context mentions buttons for confirming and cancelling work, but gives no required wording. What labels are required (for example, whether confirm actions name the object, such as "Delete rule")?
5. **Scope of "button":** do icon-only buttons, buttons in dialogs and in exports/report previews, and links styled as buttons fall under this convention? Icon-only buttons have no visible text label; is an accessible name required?
6. **Case-insensitive match:** should the "Submit"/"OK" prohibition also cover variants such as "Ok", "Okay" and "Submit form"?
7. **Accessibility:** are there requirements for accessible names or screen-reader text on buttons beyond the visible label?
8. **Localisation:** are button labels localised, and does sentence case apply in every supported language?
9. **Verification method:** how is conformance checked (manual review, automated lint over string resources, or both)? TDD artifacts are excluded from this generation.

## Source References

- Feature 10773: "As a user, I want buttons labelled with the action they perform so that I know what will happen before I select them"
- User story AF-160 (state: New), including its four acceptance criteria, description and out-of-scope statement
- Generation constraints and user clarification in the feature description (monolith; one spec per work-item group; TDD off; Open Questions carried forward, not invented)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence case for buttons; no terminal period; `Save changes` example) — applied
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` ("Export to CSV", "Download audit report" as existing action-describing labels) — used for illustration only
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (Admin, User, Service Provider) — actor context
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (frontend is a React/Prism micro-frontend) — platform context only

Other Golden Repo files supplied (audit and security, DDL deviations, freshness, extension points, harness intent, and similar) were reviewed and do not apply to button labelling; they are intentionally not reflected.