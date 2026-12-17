# Feature: As a user, I want labels written in sentence case without trailing colons so that screens read consistently and are easy to scan
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence screens currently show labels, headings, filter names, column headers and widget titles with inconsistent capitalisation and, in places, a trailing colon. This feature makes every label and heading in Cash Intelligence screens follow one copy convention: ordinary-language text is written in **sentence case**, proper nouns and component names keep their defined capitalisation, and **no label ends with a colon**.

Expected outcome: screens read consistently and are easy to scan. A label that previously ended with a colon is shown with the colon removed and its meaning unchanged.

The feature is a presentation and copy convention change. It does not alter data, behaviour or business rules.

## Scope

**In scope**
- Labels, headings and other ordinary-language text on Cash Intelligence screens (field labels, section headings, filter labels, column headers, widget titles) written in sentence case.
- Proper nouns and component names displayed with their defined capitalisation (not forced to lowercase).
- Removal of trailing colons from every label on every Cash Intelligence screen.

**Out of scope**
- Button wording (covered by a separate story).
- Error message wording (covered by a separate story).
- Changes to the meaning, ordering or behaviour of any labelled element.
- Rewording of requirements-derived export filenames or file content unless a separate decision brings them into scope (see Open Questions).

## Application Type & Platform Context

- User-selected architecture style: monolith (job setting, used as configuration only).
- User-selected / admitted application types: not stated in the job settings supplied. The Golden Repo shows the Cash Intelligence UI as a web micro-frontend on Prism React (`frontend/` in the code repository baseline), but whether the application-type setting is "web" is recorded as an Open Question rather than assumed.
- Delivery order and mixed-platform classification: not stated; see Open Questions.

## Actors and Permissions

- **Admin, User, Service Provider** (per `personas-and-roles.md`): all see Cash Intelligence screens, so all see the same label convention. The convention is not role-dependent.
- No new permissions are introduced by this feature.
- Whether the story's generic "user" includes all three roles equally is not stated; the convention is applied to every screen any role can see.

## Feature Development Intent

This is feature-development work: existing screens must be changed so that every label and heading conforms to a single copy convention. The behaviour to build or change is purely textual presentation: casing and punctuation of labels. The deliverable is that no Cash Intelligence screen displays a label in Title Case (where the text is ordinary language) or with a trailing colon, while names that carry their own capitalisation are preserved.

## UI Design & Interaction Contract

**Governing convention** (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`; non-normative engineering guidance, which the user story's acceptance criteria align with):
- Names (components, pages, styles, defined terms) are Title Case; **everything a person reads as ordinary language is sentence case**: only the first word and proper nouns are capitalised.
- Examples from the guidance: form label `Account number` (not `Account Number`); section heading `Rules of the road`; menu item `Download statement`; badge `Pending review`; empty state `No transfers yet`.
- No trailing colons on form labels.
- Sentence case includes proper nouns, so product and institution names keep their capitals (e.g. "Export to Meridian Credit Union").
- The Overline/eyebrow style is not forced to uppercase; words are written in sentence case and the style does the visual work.

**Label categories in scope** (from the story context): field labels, headings, filter labels, column headers and widget titles on Cash Intelligence screens.

**Interaction behaviour:** none changes. Labels remain non-interactive text or retain their existing interactive behaviour; only the displayed text changes.

**Validation messages, button text, error messages:** out of scope (separate stories).

**Accessibility:** removal of a trailing colon must not change the programmatic association between a label and its control or the accessible name's meaning. Specific accessibility requirements are not stated in the source (see Open Questions).

## API Contract

Not applicable. The source describes no API operations, inputs, outputs or errors for this feature, and none are invented here. No API is expected to change; any API-delivered label text is addressed under Open Questions.

## Business Logic & Rules

- **BR-1:** Every label and heading on a Cash Intelligence screen capitalises only the first word, proper nouns and component names.
- **BR-2:** Proper nouns and component names are shown with their defined capitalisation and are not forced to lowercase.
- **BR-3:** No label on any Cash Intelligence screen ends with a colon.
- **BR-4:** A label that previously ended with a colon is displayed with the colon removed and its meaning unchanged.
- **BR-5:** Labels may include proper nouns and institution names that retain their capitals (for example, a client name used in a label), consistent with the sentence-case rule in the Golden Repo guidance.

## Data Model & Validation

- No entities, fields or reference data are introduced or changed.
- Validation applies to displayed label text only: first-word capitalisation, preservation of proper nouns and component names, and absence of a trailing colon.
- Which terms count as "component names" or "proper nouns" for Cash Intelligence (for example page titles such as "TCR/TCD Maintenance Status", abbreviations such as EOD, ATM, TCR) is not defined in the source. See Open Questions.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Every label and heading on Cash Intelligence screens shall capitalise only the first word, proper nouns and component names. |
| FR-2 | Proper nouns and component names shall be displayed with their defined capitalisation and shall not be forced to lowercase. |
| FR-3 | No label on any Cash Intelligence screen shall end with a colon. |
| FR-4 | A label that previously ended with a colon shall be displayed with the colon removed and its meaning unchanged. |
| FR-5 | The convention shall apply to field labels, headings, filter labels, column headers and widget titles. |
| FR-6 | Button wording and error message wording shall not be changed by this feature. |

## Non-Functional Requirements

- **Consistency:** the same casing and punctuation convention applies across all Cash Intelligence screens (the story's stated outcome).
- **Accessibility, performance, security, compliance, observability:** no source-supported requirements specific to this feature. No additional runtime behaviour is introduced.

## Applicable Engineering Guidance

Non-normative engineering guidance; it informs implementation but does not create requirements beyond the user story's acceptance criteria.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism 2.0 naming and casing rules (names are Title Case; ordinary-language text is sentence case; no trailing colons on form labels; proper nouns keep their capitals; Overline style not forced to uppercase). Selected explicitly with this feature.

## Acceptance Scenarios

**Scenario 1: Sentence case for a field label (happy path)**
- Given a Cash Intelligence screen with a field label previously shown in Title Case
- When the screen is displayed
- Then only the first word and any proper nouns or component names are capitalised

**Scenario 2: Heading and column header in sentence case**
- Given a Cash Intelligence screen with section headings and table column headers
- When the screen is displayed
- Then each heading and column header capitalises only its first word, proper nouns and component names

**Scenario 3: Proper nouns and component names preserved**
- Given a label that contains a proper noun or component name
- When the label is displayed
- Then the proper noun or component name appears with its defined capitalisation and is not forced to lowercase

**Scenario 4: No trailing colon on any label**
- Given any Cash Intelligence screen
- When every label on the screen is inspected
- Then no label ends with a colon

**Scenario 5: Formerly colon-terminated label**
- Given a label that previously ended with a colon
- When the screen is displayed
- Then the label is shown with the colon removed and its meaning unchanged

**Scenario 6: Out-of-scope text not altered (boundary)**
- Given button text and error messages on Cash Intelligence screens
- When this feature is applied
- Then button wording and error message wording are not changed by this feature

**Scenario 7: Role independence (alternate path)**
- Given an Admin, a User and a Service Provider each viewing the screens available to their role
- When the screens are displayed
- Then the same sentence-case and no-colon convention is observed for each role

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-159 | FR-1, FR-5 | Every label and heading in Cash Intelligence screens capitalises only the first word, proper nouns and component names | Scenarios 1, 2 |
| US AF-159 | FR-2 | Proper nouns and component names appear with their defined capitalisation and are not forced to lowercase | Scenario 3 |
| US AF-159 | FR-3 | No label on any Cash Intelligence screen ends with a colon | Scenario 4 |
| US AF-159 | FR-4 | A label that previously ended with a colon is displayed with the colon removed and its meaning unchanged | Scenario 5 |
| US AF-159 (Out of scope) | FR-6 | Button wording and error message wording are covered by separate stories | Scenario 6 |
| US AF-159 / `personas-and-roles.md` | FR-1, FR-3 (all roles) | Convention applies to screens visible to every role | Scenario 7 |

## Open Questions

1. **Screen inventory:** Which screens and widgets are in scope? The Golden Repo catalog lists the Dashboard widgets and pages (Current Inventory, Historic EOD Inventory, ATM Cash Replenish History, Cash Order Management, Overstock Analysis, TCR/TCD Maintenance Status, Device Usage, Branch Cash Positioning, TCR/TCD Usage and Health, Settings, Profile). Does the story cover all of them, including Settings and Profile?
2. **Component names and proper nouns:** What is the authoritative list of terms that keep their own capitalisation (for example page titles, "Cash Intelligence", device type abbreviations such as ATM, TCR, TCD, EOD, and denomination notation)? The source says they keep "defined capitalisation" but does not define them.
3. **Page and widget titles:** Are page and widget titles "component names" (kept in Title Case) or ordinary-language headings (sentence case)? The Golden Repo treats page names as names (Title Case) in design-file naming, while the story lists "widgets" as label contexts and applies sentence case to "headings".
4. **Existing requirement wording:** Existing requirements text uses Title Case labels and column names (for example the CSV and table column lists such as "End of day total", "Chart Group", "Downtime %"). Do exported CSV column headers and the printable audit report headers follow this convention, or are exports out of scope? Filenames such as `Meridian Bank End of Day Totals Report.csv` are given verbatim in the source; are they unchanged?
5. **Server-supplied labels:** Are any labels supplied by an API response or configuration (for example setting names or threshold labels in Settings) rather than the front end? If so, which layer owns the change? No API contract for labels is stated.
6. **Application type:** The user-selected application types and delivery-order settings were not provided. Confirm whether this is web-only.
7. **Accessibility:** Are there accessibility or localisation requirements (for example translated strings or screen-reader label associations) that the removal of colons must satisfy? None is stated.
8. **Verification approach:** How will compliance be verified across all screens (manual review, automated lint of label strings, or both)? The source states outcomes only.
9. **Colon cases other than labels:** Does the no-trailing-colon rule apply to text such as inline captions, tooltips, or metadata lines in exports and the audit report (for example "Period:" style lines)? The story limits the rule to labels.

## Source References

- Feature ID / Reference: 10772 — "As a user, I want labels written in sentence case without trailing colons so that screens read consistently and are easy to scan"
- User story: US AF-159 (acceptance criteria and description as supplied)
- Job settings: User-selected architecture style: monolith; TDD artifacts excluded
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (copy convention: sentence case, no trailing colons, proper nouns retain capitals)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (screens and widgets that carry labels)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles that see the screens)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` (export and report column and filename text; see Open Question 4)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing React micro-frontend and Prism usage; extend the existing frontend rather than plan it again)