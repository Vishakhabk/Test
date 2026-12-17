# Feature: As a signed-in user, I want the Profile page to find my account by my email address so that I see my own details regardless of email capitalisation
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The Profile page shows the account details of the signed-in user. This feature changes how the page identifies that user: it looks the user up by the email address of the signed-in session and compares it to the stored user email **ignoring letter case**. When the lookup finds no user, the page shows the empty state "No profile information available" and none of the profile content.

Problem solved: a signed-in user whose session email differs from the stored email only in capitalisation (for example `User@Bank.com` versus `user@bank.com`) must still see their own details, instead of an empty or wrong page.

Expected outcome: the Profile page always resolves the signed-in user's own record when one exists, regardless of email capitalisation, and shows a defined empty state otherwise.

## Scope

**In scope**
- Looking up the signed-in user on the Profile page by email address, case-insensitively.
- Displaying the matched user's profile details (read-only).
- Displaying the empty state "No profile information available" when no user matches, with no avatar, name, role chip or detail fields shown.

**Out of scope**
- Editing any profile data (stated in the user story).
- Changes to sign-in, token validation or session creation beyond using the signed-in email address.
- Any change to other pages, widgets, settings, thresholds, exports or alerts.
- Resolving which field set the Profile page displays beyond what the source names (see Open Questions).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: none stated in the source. A heuristic hint suggests a web page; this is non-normative and not treated as a selected application type. See Open Questions.
- Delivery order: not stated in the source.
- Non-normative platform context from the Golden Repo: Cash Intelligence is delivered as a web micro-frontend served by `ci-service` (`api` unit), with a tenant-scoped MySQL database holding the user cache in `acc.app_user` (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Signed-in user | User story AF-108 | Sees only their own profile on the Profile page |
| Roles Admin / User / Service Provider | `personas-and-roles.md` | Source lists the Profile as read-only and does not restrict it by role. Whether Service Provider users can open the Profile page is not stated (their page access is limited to TCR/TCD Maintenance Status and TCR/TCD Usage and Health) |

Constraints stated in the source:
- The Profile page is read-only.
- The user being displayed is determined solely from the signed-in email address, so a user cannot view another user's profile through this feature.
- A user record has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites (either "All branches / sites" for enterprise access, or a list of branches each with its region) (`personas-and-roles.md`).

Role access to the Profile page for the Service Provider role is an Open Question.

## Feature Development Intent

This is feature-development work on an existing page. The behaviour to build or change is the user lookup on the Profile page: the lookup key is the email address of the signed-in session, and the comparison with the stored email is case-insensitive. The outcome to deliver is a Profile page that finds the signed-in user's own account regardless of email capitalisation and shows a defined empty state when no account matches.

## UI Design & Interaction Contract

**Screens and states**
- Profile page, **matched state**: shows the matched user's details (avatar, name, role chip, detail fields).
- Profile page, **empty state**: shows the text `No profile information available`. No avatar, name, role chip or detail fields are displayed while the empty state is shown.

**Interaction flow** (from the story)
1. The user opens the Profile page.
2. The page finds the user matching the signed-in email address.
3. The page shows the profile, or shows the empty state if there is no match.

**Copy**
- Empty-state text, exact: `No profile information available`.
- Casing convention (non-normative, from `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`): empty-state copy is ordinary language and is written in sentence case with no terminal period for single-phrase text. The required text is already sentence case with no terminal period and must be reproduced exactly as given.

**Out of the contract (not stated in source)**
- Layout, field order, field labels, loading state, error state (for example a failed lookup as distinct from "no match"), navigation entry points and accessibility behaviour are not specified. See Open Questions.

## API Contract

The source does not specify an API operation for the Profile lookup. The Golden Repo's `ci-service` API contract is referenced in the manifest, but its content was not available in the selected context beyond `/session`, `/session/tenants` and `/inventory/summary` being the only built endpoints (`code-repo-baseline.md`). No profile endpoint is stated.

Unsupported details are recorded as Open Questions rather than invented:
- Whether the Profile data is delivered by a new endpoint, by the existing `GET /session` response, or by another mechanism.
- Request and response shapes, error responses, and how "no match" is represented.

## Business Logic & Rules

- **BL-1** The user to display is the user whose stored email equals the signed-in email address, compared **ignoring letter case**.
- **BL-2** If the signed-in email and the stored email differ only in letter case, they are treated as the same address and the same user is found.
- **BL-3** If no user matches the signed-in email address, the page shows the empty state `No profile information available` instead of profile content.
- **BL-4** While the empty state is shown, avatar, name, role chip and detail fields are not displayed.
- **BL-5** The Profile page does not edit any profile data.
- **BL-6** Multi-tenant context (non-normative, from the Golden Repo): each tenant has its own database and user data is held per tenant in `acc.app_user`; a user lookup operates within the signed-in tenant's data. Application logs carry the KBOP user id and correlation id and must not carry email or tokens (`audit-and-security.md`).

Behaviour when more than one stored user would match the same address ignoring case is not stated. See Open Questions.

## Data Model & Validation

Entities and fields supported by the source:
- **User** (`personas-and-roles.md`): email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, Branches/Sites ("All branches / sites" for enterprise access, or a list of branches each with its region).
- **Signed-in session**: carries an email address, which is the lookup input.

Validation and data-quality rules:
- **DV-1** Email comparison between the signed-in email and the stored email is case-insensitive.
- **DV-2** An absent match is a valid outcome and yields the empty state, not an error page.

Non-normative Golden Repo context: staff email, display name and optional phone are held in `acc.app_user` as a cache of KBOP claims for the Profile page and login mapping, and are not written to logs or exports (`audit-and-security.md`). The physical column collation, normalisation of stored email, and uniqueness constraints are not stated for this feature. See Open Questions.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The Profile page shall display the details of the user whose stored email equals the signed-in email address. | AF-108 AC1 |
| FR-2 | The Profile page shall find the same user when the signed-in email differs from the stored email only in letter case (for example `User@Bank.com` and `user@bank.com`). | AF-108 AC2 |
| FR-3 | The Profile page shall display the empty state `No profile information available` when no user matches the signed-in email address. | AF-108 AC3 |
| FR-4 | The Profile page shall not display avatar, name, role chip or detail fields while the empty state is shown. | AF-108 AC4 |
| FR-5 | The Profile page shall remain read-only; no profile data is edited through it. | AF-108 Out of scope |

## Non-Functional Requirements

The source states no performance, availability or accessibility targets for this feature. Applicable constraints from the Golden Repo (non-normative unless restated in a functional requirement):
- **Security / privacy:** user email and name are staff personal data held in the tenant's own database; email and tokens must not appear in application logs (`audit-and-security.md`). The lookup must therefore be performed without logging the email address.
- **Tenancy:** the lookup is confined to the signed-in tenant's data (`audit-and-security.md`, `architecture-overview.md`).

Performance targets, accessibility requirements (for example how the empty state is announced) and observability needs are not stated; see Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance from the Golden Repo only. It does not add requirements.

| Guidance | Selected repository path |
|---|---|
| Staff personal data (email, display name, optional phone) is held in `acc.app_user` for the Profile page; logs carry the KBOP user id and correlation id, never email or tokens | `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` |
| Sentence-case convention for ordinary-language UI text such as empty states; no terminal period on single-phrase text | `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` |
| Sign-in resolves the KBOP token to a tenant and user in the api unit; extend built modules rather than re-planning them | `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` |
| Profile is a read-only page; user attributes and the case-insensitive sign-in email lookup are described in the persona definitions | `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` |
| Profile page is listed in the page catalog as read-only with no route stated | `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` |

## Acceptance Scenarios

**Scenario 1: Exact-case match shows the profile**
- Given a stored user whose email equals the signed-in email address exactly
- When the user opens the Profile page
- Then the page displays that user's details.

**Scenario 2: Case-insensitive match shows the same profile**
- Given a stored user with email `User@Bank.com` and a signed-in session whose email is `user@bank.com`, which differ only in letter case
- When the user opens the Profile page
- Then the page finds the same user and displays that user's details.

**Scenario 3: Case-insensitive match in the opposite direction**
- Given a stored user with email `user@bank.com` and a signed-in session whose email is `User@Bank.com`
- When the user opens the Profile page
- Then the page finds the same user and displays that user's details.

**Scenario 4: No matching user shows the empty state**
- Given no stored user matches the signed-in email address, ignoring letter case
- When the user opens the Profile page
- Then the page displays the empty state `No profile information available`.

**Scenario 5: Empty state hides profile content**
- Given the empty state is shown
- When the user views the page
- Then no avatar, name, role chip or detail fields are displayed.

**Scenario 6: Profile remains read-only**
- Given a matched profile is displayed
- When the user views the page
- Then no control to edit profile data is provided by this feature.

**Scenario 7: Failure path, lookup cannot be completed**
- Given the lookup fails for a reason other than "no match"
- When the user opens the Profile page
- Then the expected behaviour is not specified in the source (see Open Questions).

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-108 / Feature 10721 | FR-1: Display details of the user whose stored email equals the signed-in email | Profile page shows the details of the user whose stored email equals the signed-in email address | Scenario 1 |
| AF-108 / Feature 10721 | FR-2: Case-insensitive email match | Profile page finds the same user when the signed-in email differs from the stored email only in letter case | Scenarios 2, 3 |
| AF-108 / Feature 10721 | FR-3: Empty state when no user matches | Profile page displays 'No profile information available' when no user matches | Scenario 4 |
| AF-108 / Feature 10721 | FR-4: No profile content in the empty state | Profile page does not display avatar, name, role chip or detail fields while the empty state is shown | Scenario 5 |
| AF-108 / Feature 10721 | FR-5: Profile remains read-only | Out of scope: editing any profile data | Scenario 6 |
| AF-108 / Feature 10721 | Lookup failure behaviour | Not stated in source | Scenario 7 (blocked by Open Question) |

## Open Questions

1. **Roles:** Can the Service Provider role open the Profile page? Their access is stated as limited to TCR/TCD Maintenance Status and TCR/TCD Usage and Health, and any other route redirects there.
2. **API mechanism:** How is the Profile data delivered (new endpoint, `GET /session`, or other), and what are the request, response and error shapes? None is stated in the source.
3. **Route and navigation:** No route is stated for the Profile page, and how users reach it is not specified.
4. **Displayed fields:** Which exact fields, labels and order appear on the Profile page? The source names avatar, name, role chip and "detail fields", and the user record includes phone and Branches/Sites, but the page layout is not specified.
5. **Multiple matches:** What should happen if more than one stored user matches the signed-in email ignoring case? The source does not say.
6. **Lookup failure:** What should the page show when the lookup fails for a reason other than "no match" (for example a data access error)? The source defines only the no-match empty state.
7. **Source of the signed-in email:** Which claim or session attribute supplies the signed-in email address, and how is it normalised before comparison (trimming, Unicode handling)? Not stated.
8. **Stored email handling:** Is stored email normalised on write, what collation applies, and is email uniqueness enforced ignoring case? Not stated for this feature.
9. **Loading and accessibility:** Is there a loading state, and what accessibility requirements apply (for example how the empty state is announced to assistive technology)? Not stated.
10. **Application type and delivery order:** No application types or delivery order were selected for this job; only a non-normative web hint exists.
11. **Work-item grouping:** The feature description says specs are grouped per work-item group; whether this story is delivered inside a larger "profile" group spec is outside this feature's source and is not decided here.

## Source References

- Feature ID 10721, Feature Reference 10721: "As a signed-in user, I want the Profile page to find my account by my email address so that I see my own details regardless of email capitalisation"
- User Story AF-108 (State: New), including its four acceptance criteria, desired state, key functionality, user interaction flow and out-of-scope statement
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`