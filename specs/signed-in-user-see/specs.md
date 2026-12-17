# Feature: As a signed-in user, I want to see an initials avatar, my name and a role chip so that I can quickly recognise my identity and role
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Signed-in users need to recognise their own identity and role at a glance. The top of the Profile page must show an initials avatar, the user's full name beside it, and a role chip. The role chip is visually emphasised when the user has the Admin role and is shown without that emphasis for any other role.

The expected outcome is that a user opening the Profile page immediately sees who they are signed in as and in which role. The feature is read-only: it presents identity attributes CI already holds for the user (name, role) and does not change them.

## Scope

**In scope**
- Display of an initials avatar on the Profile page, derived from the user's name.
- Display of the user's full name next to the avatar.
- Display of a chip showing the user's role.
- Distinct visual emphasis of the role chip when the user's role is Admin, and absence of that emphasis for non-Admin roles.

**Out of scope**
- Uploading or changing the avatar (stated in the user story).
- Editing the user's name, role, phone, email, or any other profile attribute. The Profile is read-only per `page-and-widget-catalog.md`.
- Any other Profile page content (email, phone, Branches/Sites, and similar), unless covered by another work-item group's spec.
- Assigning or changing roles (user administration).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided. A heuristic hint of "web" appears in the source context but is non-normative and is not treated as configuration. The Golden Repo baseline describes the frontend as a React 19 web component (`kbop-cash-intelligence`) served by the `api` unit at `/mfe/ci/` (`code-repo-baseline.md`); this is recorded as repo context, not as a derived signal for this feature.
- Delivery order: not stated. See Open Questions.

## Actors and Permissions

| Actor | Access to this feature | Source |
|---|---|---|
| Signed-in user with role **Admin** | Sees own avatar, name and an emphasised role chip | User story AF-109; `personas-and-roles.md` |
| Signed-in user with role **User** | Sees own avatar, name and a non-emphasised role chip | User story AF-109; `personas-and-roles.md` |
| Signed-in user with role **Service Provider** | Sees own avatar, name and a non-emphasised role chip (no Admin emphasis); whether Service Providers can reach the Profile page is not stated | User story AF-109 (non-Admin); see Open Questions |

- The Profile page shows only the signed-in user's own identity; displaying another user's identity is not supported by the source.
- The three CI roles are Admin, User and Service Provider (`personas-and-roles.md`).

## Feature Development Intent

This is feature-development work: build the identity header at the top of the Profile page. The behaviour to be built is an initials avatar, the user's full name and a role chip, with Admin emphasis on the chip. It is delivered so that a signed-in user can quickly recognise their identity and role. The work extends the existing micro-frontend skeleton (`frontend/`) and the existing session and user data (`GET /session`, user record from §11 session start) rather than creating new identity infrastructure (`code-repo-baseline.md`).

## UI Design & Interaction Contract

**Placement.** The identity header appears at the top of the Profile page ("The top of the Profile page identifies the user at a glance").

**Elements**
1. **Initials avatar.** A circular or equivalent avatar element containing the initials derived from the user's name. Avatar initials are a stated user attribute ("avatar initials", `personas-and-roles.md`).
2. **Full name.** Displayed next to the avatar.
3. **Role chip.** A chip displaying the user's role (Admin, User or Service Provider).
   - **Admin:** the chip is visually emphasised relative to the non-Admin chip.
   - **Non-Admin:** the chip is shown without the Admin emphasis.

**Interaction**
- All three elements are read-only. No click, upload, or edit behaviour is defined. Avatar upload or change is explicitly out of scope.

**Copy and casing (Prism naming and casing, non-normative engineering guidance)**
- Role chip text is ordinary language and uses sentence case for multi-word values (for example "Service provider"), in line with `prism-naming-and-casing.md` ("Everything a person reads as ordinary language is sentence case"). The exact label strings are an Open Question (see below).
- The primary colour role is `primary`; the semantic colour token pattern is `{bg|fg|border}/{family}/{role}[-{state}]`. Which tokens express the Admin emphasis is not specified and is an Open Question.
- The layer or component name for a chip would follow Title Case singular component naming (for example, "Chip"). Whether Prism provides a Chip or Avatar component, and which variant to use, is not stated and is an Open Question.

**Accessibility**
- No source-stated accessibility requirement exists for this feature. See Open Questions (for example, whether Admin emphasis may rely on colour alone).

## API Contract

No new API operation is defined by the source for this feature.

- The page relies on user attributes (name, role) that the system already holds for the signed-in user (`personas-and-roles.md`: a user has email, name, avatar initials, phone, role and Branches/Sites).
- `code-repo-baseline.md` lists `GET /session` as built and returning the contract's `Session` object, and states the Home view already shows "the signed-in user's institution, CI role and access". Whether `GET /session` already returns the user's full name and initials in the shape this page needs, or whether a separate profile endpoint is required, is not stated. This is an Open Question; no endpoint, method or schema is invented here.
- Error behaviour for a failed or unauthenticated load is governed by the existing §11 sign-in and session rules (token validation, fail-closed) and is not redefined here.

## Business Logic & Rules

1. **BR-1 Initials derivation.** The avatar contains the initials of the user's name, derived from the user's name attribute.
2. **BR-2 Name display.** The user's full name is displayed next to the avatar.
3. **BR-3 Role display.** A chip displays the user's role.
4. **BR-4 Admin emphasis.** If the user's role is Admin, the role chip is visually emphasised compared with the role chip of a non-Admin user.
5. **BR-5 Non-Admin presentation.** If the user's role is not Admin, the role chip is shown without the Admin emphasis.
6. **BR-6 Own identity only.** The page shows the identity of the signed-in user (the caller's session), not any other user.

Not defined by the source (see Open Questions): the exact initials algorithm (number of initials, handling of single-word, hyphenated or non-Latin names), behaviour when a name is missing, and the rule for a user holding more than one role.

## Data Model & Validation

Fields consumed (all existing attributes of the user; no new fields are introduced):

| Attribute | Use on this feature | Source |
|---|---|---|
| Name | Displayed as full name; basis for initials | `personas-and-roles.md` |
| Avatar initials | Initials shown in the avatar | `personas-and-roles.md` |
| Role (Admin / User / Service Provider) | Label of the chip; drives Admin emphasis | `personas-and-roles.md` |

**Data handling constraints**
- Name is staff personal data. It is stored in the tenant's own database (`acc.app_user`, display name) and must not be written to application logs, which carry the KBOP user id and correlation id only (`audit-and-security.md`). Rendering the name on the user's own Profile page is the stated purpose of this data ("Profile page; login mapping").
- No end-customer personal data is involved.

**Validation**
- No input is accepted on this feature; there are no entry validation rules.
- Display validation is covered by the acceptance criteria below. Behaviour for missing or malformed names is an Open Question.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The Profile page SHALL display an avatar containing the initials of the signed-in user's name. |
| FR-2 | The Profile page SHALL display the signed-in user's full name next to the avatar. |
| FR-3 | The Profile page SHALL display a chip containing the signed-in user's role. |
| FR-4 | When the user's role is Admin, the role chip SHALL be visually emphasised compared with the role chip of a non-Admin user. |
| FR-5 | When the user's role is not Admin, the role chip SHALL be displayed without the Admin emphasis. |
| FR-6 | The avatar, name and role chip SHALL be read-only; the page SHALL NOT offer avatar upload or change. |
| FR-7 | The identity displayed SHALL be that of the signed-in user only. |

## Non-Functional Requirements

No performance, reliability or accessibility targets are stated for this feature in the source. Source-supported constraints that apply:

- **NFR-1 Privacy and logging.** The user's name and email must not appear in application logs; logs carry the KBOP user id and correlation id only (`audit-and-security.md`).
- **NFR-2 Tenant and identity integrity.** Identity shown comes from the validated session; tenant isolation and fail-closed access behaviour defined in §11 apply unchanged.
- **NFR-3 Terminology and casing.** UI text follows Prism sentence-case rules for ordinary language (`prism-naming-and-casing.md`, non-normative engineering guidance).
- Performance, accessibility conformance level and browser or device support are not stated; see Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance delivered with this job. None of it is a Functional or Non-Functional Requirement.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for user-facing text; semantic colour token naming (`primary`, `bg/fg/border`); component naming conventions.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: staff personal data handling (name held in the tenant database; not logged).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend the existing micro-frontend skeleton and `GET /session` rather than re-planning built items; reference existing module paths in stories.

## Acceptance Scenarios

**AS-1 Avatar shows initials (happy path)**
- Given a signed-in user whose name is "Jordan Lee"
- When the user opens the Profile page
- Then an avatar containing the initials of that name is displayed.

**AS-2 Full name beside avatar**
- Given a signed-in user
- When the Profile page loads
- Then the user's full name is displayed next to the avatar.

**AS-3 Role chip displayed**
- Given a signed-in user with the User role
- When the Profile page loads
- Then a chip showing the user's role is displayed.

**AS-4 Admin chip is emphasised**
- Given a signed-in user with the Admin role
- When the Profile page loads
- Then the role chip is visually emphasised compared with the role chip shown for a non-Admin user.

**AS-5 Non-Admin chip is not emphasised**
- Given a signed-in user whose role is not Admin (User or Service Provider)
- When the Profile page loads
- Then the role chip is displayed without the Admin emphasis.

**AS-6 No avatar change offered**
- Given a signed-in user on the Profile page
- When the user inspects the identity header
- Then no control to upload or change the avatar is present.

**AS-7 Own identity only**
- Given two users, A and B, each signed in separately
- When each opens the Profile page
- Then each sees only their own initials, name and role chip.

**AS-8 Failure: no valid session (alternate/failure path)**
- Given a request with no valid session or an invalid token
- When the Profile page or its data is requested
- Then the user's identity is not displayed and the existing sign-in and session rejection behaviour applies. The exact UI message is an Open Question.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-109 | FR-1 Avatar with initials of the user's name | Profile page displays an avatar containing the initials of the user's name | AS-1 |
| AF-109 | FR-2 Full name next to avatar | Profile page displays the user's full name next to the avatar | AS-2 |
| AF-109 | FR-3 Role chip | Profile page displays a chip with the user's role | AS-3 |
| AF-109 | FR-4 Admin emphasis | Role chip for a user with the Admin role is visually emphasised compared with a non-Admin chip | AS-4 |
| AF-109 | FR-5 Non-Admin without emphasis | Role chip for a user without the Admin role is displayed without the Admin emphasis | AS-5 |
| AF-109 (Out of scope) | FR-6 Read-only avatar | Uploading or changing the avatar is out of scope | AS-6 |
| AF-109 (Key functionality) | FR-7 Own identity only | Profile identifies the signed-in user at a glance | AS-7 |
| Feature 10722 | NFR-1 No name/email in logs | `audit-and-security.md` logging rule | Inspection of log output during AS-1 to AS-5 |
| Feature 10722 | BR-1 to BR-6 | Derived from the acceptance criteria above | AS-1 to AS-7 |

## Open Questions

1. **Initials algorithm.** How many initials are shown (for example first and last name only), and how are single-word names, hyphenated or multi-part names, and non-Latin names handled?
2. **Missing name.** What is shown in the avatar and name areas if the user's name is empty or unavailable?
3. **Role chip label strings.** What exact text is displayed for each role (Admin, User, Service Provider), and what casing applies?
4. **Admin emphasis treatment.** What visual treatment constitutes "emphasised" (colour, weight, variant), and which Prism tokens or component variants express it? Is a Prism Avatar or Chip component available and mandated?
5. **Accessibility.** What accessibility expectations apply (for example, must Admin emphasis be distinguishable without colour, accessible name for the avatar, contrast requirements)?
6. **Multiple roles.** Can a user hold more than one role? If so, which role is shown, and does Admin emphasis apply if any role is Admin?
7. **Data source and API.** Does `GET /session` already return the user's full name (and role) in the shape this page needs, or is a profile endpoint required? Who derives initials: the API or the frontend? The Golden Repo does not state this.
8. **Service Provider access.** Service Providers can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages, and other routes redirect (`personas-and-roles.md`). Can a Service Provider reach the Profile page, and if so how? Requirement `OQ-004` notes that Profile has no route stated.
9. **Profile route and navigation.** What is the Profile page route and how is it reached? (`page-and-widget-catalog.md` lists Profile with no route.)
10. **Partner users.** For a partner user acting on behalf of a tenant (`CI-Tenant` header), whose identity is displayed and which role is shown?
11. **Name length and layout.** How are very long names or narrow viewports handled (truncation, wrapping)?
12. **Responsive and device support.** Is mobile or other platform support required? Application types and delivery order are not provided in job settings.
13. **Failure UX.** What is shown on the Profile page if the session or user data fails to load?
14. **Name currency.** The name is a cache of KBOP claims (`audit-and-security.md`). When a claim changes mid-session, when does the displayed name or role refresh?
15. **Role vocabulary.** The source uses actor labels such as "analyst", "service coordinator" and "cash operations user" that are not mapped to Admin/User/Service Provider (Golden Repo `OQ-012`). Confirm the chip shows only the three CI roles.

## Source References

**Backlog**
- Feature ID / Reference: 10722 — "As a signed-in user, I want to see an initials avatar, my name and a role chip so that I can quickly recognise my identity and role".
- User story AF-109 and its five acceptance criteria (avatar initials, full name, role chip, Admin emphasis, non-Admin presentation).
- BRD references: none provided in the source context.

**Golden Repo files used**
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` — roles (Admin, User, Service Provider), user attributes (name, avatar initials, role), actor-label ambiguity.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — Profile page is read-only; no route stated.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` — staff personal data handling (name, email); logging restriction.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — sentence-case UI text, semantic token naming, component naming (non-normative engineering guidance).
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — existing `GET /session`, Home view, micro-frontend skeleton; extend rather than re-plan.
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` — referenced for open question numbering (OQ-004, OQ-012); content not provided in the source context beyond those references.