# Feature: As an admin, I want Golden Repo changes controlled through provider-side permissions, branch protection, required pull requests and CODEOWNERS so that only reviewed changes reach the files that generation flows rely on
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

This feature establishes that every change to the Cash Intelligence Golden Repo is governed by controls enforced by the **repository provider**, not by Astra. The Golden Repo supplies the context that Astra generation flows select files from, so unreviewed or unauthorised changes to those files would flow directly into generated specifications and backlogs.

The expected outcome is that only named, authorised users or groups can write to the Golden Repo; the branch Astra selects files from rejects direct pushes; changes reach it only through pull requests; and pull requests touching paths with a CODEOWNERS entry require review by the listed code owner before merge. Astra neither implements nor bypasses these controls, and their configuration is verified on the provider.

This is a governance and configuration feature. It has no product UI, API or data-model component in Astra or Cash Intelligence.

## Scope

**In scope**
- Provider-side repository permissions that restrict write access to the Golden Repo to named, authorised users or groups (AF-168 AC1).
- Branch protection on the branch that Astra selects files from, rejecting direct pushes (AF-168 AC2).
- A required pull request workflow for changes to the protected branch (AF-168 AC2).
- A CODEOWNERS definition that assigns accountable reviewers to Golden Repo paths, covering the paths that generation flows select from (AF-168 AC3, AC4).
- Verification, on the provider, that these controls are in force (AF-168 AC5).

**Out of scope**
- Building change-control enforcement inside Astra (stated out of scope in AF-168).
- Any Astra function that creates, changes or bypasses provider-side permissions, branch protection, pull request rules or CODEOWNERS (AF-168 AC5).
- Content authoring, review criteria for Golden Repo content, or the approval workflow for individual artifacts beyond the provider-enforced review gate.
- Product delivery timelines or sprint calendars; TDD test artifacts (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in SOURCE CONTEXT. The only application-type hint is a heuristic ("unknown") and is not evidence.
- The controls reside in the **repository provider**, not in Astra or in the Cash Intelligence application. Astra is a consumer of the repository, not an enforcer of its change controls (AF-168 Technical Considerations).
- The repository provider product (for example, GitLab or another provider) is not named for the Golden Repo in SOURCE CONTEXT; see Open Questions.

## Actors and Permissions

| Actor | Supported by source | Permission / constraint |
|---|---|---|
| Admin | AF-168 ("As an admin") | Responsible for ensuring the provider-side controls are configured and verified. The mechanism by which the admin holds provider administration rights is a provider matter, not an Astra permission. |
| Named, authorised users or groups | AF-168 AC1 | Hold write access to the Golden Repo on the provider. All others have no write access. |
| Code owners (listed in CODEOWNERS) | AF-168 AC3, AC4 | Must review pull requests that touch paths with a CODEOWNERS entry before merge. |
| Golden Repo Administrator | `golden-repo-charter.md`, `repo-manifest.yaml` (`owner_role: Golden Repo Administrator (TBC)`) | Maintains reviewed, retrievable context; the role is marked TBC and is not confirmed as the holder of provider controls. |
| Astra | AF-168 AC5 | Has no function that creates, changes or bypasses these controls. |

Who the named authorised users, groups and code owners are is not stated in the source (see Open Questions).

## Feature Development Intent

This is configuration and governance work on the repository provider, not new application behavior in Astra. The intent is to ensure that the Golden Repo, which Astra reads as authoritative context for generation flows, can only change through reviewed, attributable pull requests.

This aligns with the Golden Repo charter's purpose and principles: maintain reviewed, retrievable context (`golden-repo-charter.md`), keep all content `draft` until an accountable owner approves it, and surface conflicting sources or missing approvals before downstream artifacts are treated as controlled baselines.

Outcome to be delivered: provider-enforced controls in place and verified, with Astra confirmed to contain no capability to create, change or bypass them.

## UI Design & Interaction Contract

Not applicable. No Astra or Cash Intelligence screens, navigation, copy or interaction behavior are defined or required by this feature. All configuration and review interactions occur in the repository provider's own interface. No Prism design-system conventions apply because no UI is built.

## API Contract

Not applicable to Astra or `ci-service`. The feature defines no Astra API operations, endpoints, jobs or integrations. Provider-side configuration may be performed through the provider's own interface or API, but SOURCE CONTEXT does not specify any, and none are invented here.

The `ci-service-api.openapi.yaml` contract in the Golden Repo describes the Cash Intelligence service and is unrelated to this feature.

## Business Logic & Rules

1. **BR-1 Restricted write access:** Only named, authorised users or groups hold write access to the Golden Repo on the provider (AF-168 AC1).
2. **BR-2 No direct pushes:** The protected branch rejects direct pushes (AF-168 AC2).
3. **BR-3 Pull request only:** Changes reach the protected branch only through a pull request (AF-168 AC2).
4. **BR-4 Code owner review:** A pull request touching a path with a CODEOWNERS entry cannot be merged until the listed code owner has reviewed it (AF-168 AC3).
5. **BR-5 CODEOWNERS coverage:** The CODEOWNERS definition covers the Golden Repo paths that generation flows select from (AF-168 AC4).
6. **BR-6 Protected branch identity:** Branch protection applies to the branch that Astra selects files from (AF-168 Key Functionality).
7. **BR-7 Astra non-involvement:** Astra contains no function that creates, changes or bypasses these controls; the controls are verified on the provider (AF-168 AC5).
8. **BR-8 Governance alignment:** Content remains `draft` until an accountable owner approves it; unknowns remain Open Questions and are not silently promoted to requirements (`golden-repo-charter.md` principles 2 and 3).

## Data Model & Validation

No application data model, entities or fields are defined by this feature. The only structured artifact is the **CODEOWNERS definition**, held in the Golden Repo on the provider.

Validation expectations for the CODEOWNERS definition (derived from AF-168 AC3 and AC4):
- Every path that generation flows select from has a matching CODEOWNERS entry.
- Each entry names an accountable reviewer (user or group) that exists on the provider.

The CODEOWNERS file location, syntax and owner identities are provider-specific and not stated in SOURCE CONTEXT (see Open Questions).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The provider shall restrict write access to the Golden Repo to named, authorised users or groups. | AF-168 AC1 |
| FR-2 | The provider shall apply branch protection to the branch that Astra selects Golden Repo files from. | AF-168 Key Functionality, AC2 |
| FR-3 | The protected branch shall reject direct pushes. | AF-168 AC2 |
| FR-4 | Changes shall reach the protected branch only through a pull request. | AF-168 AC2 |
| FR-5 | A pull request that touches a path with a CODEOWNERS entry shall require review by the listed code owner before it can be merged. | AF-168 AC3 |
| FR-6 | The CODEOWNERS definition shall cover the Golden Repo paths that generation flows select from. | AF-168 AC4 |
| FR-7 | Astra shall contain no function that creates, changes or bypasses provider-side permissions, branch protection, pull request requirements or CODEOWNERS. | AF-168 AC5 |
| FR-8 | The provider-side controls shall be verified on the provider, not inferred from Astra behavior. | AF-168 AC5 |

## Non-Functional Requirements

- **Security / access control:** Enforcement is by the provider, so a defect or outage in Astra cannot weaken the controls (AF-168 Technical Considerations).
- **Auditability:** Pull request history and review records on the provider provide the attributable record of change. Specific retention and audit-export expectations are not stated (see Open Questions).
- **Governance:** Active guidance stays focused, non-duplicative and non-contradictory, and paths stay stable once selected in Astra (`golden-repo-charter.md` principles 5 and 6). CODEOWNERS entries therefore must not rely on paths that are expected to move without a corresponding update.
- **Data handling:** The Golden Repo must not contain secrets, credentials, uncontrolled production data or personal data (`golden-repo-charter.md` principle 4). Provider controls do not replace this content rule.
- No performance, availability or compliance targets are stated for this feature.

## Applicable Engineering Guidance

The following Golden Repo guidance applies as **non-normative engineering guidance** and is not a Functional or Non-Functional Requirement:

- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`: Charter purpose and principles (reviewed context, no secrets, unknowns stay Open Questions, stable paths).
- `cash-intelligence-golden-repo/repo-manifest.yaml`: Identifies the repository as `GR-KIN-CI`, `status: draft`, with `owner_role: Golden Repo Administrator (TBC)`, and lists the context packs and `astra.yaml` references that depend on repository contents.
- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`: Notes that Astra file selection is explicit and that every selected file must be vectorised and not stale; relevant because only reviewed changes should reach selected files.
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`: Records that owner assignments and approvals remain outstanding, which bears on who the code owners are.

## Acceptance Scenarios

**AS-1 (happy path): Authorised user changes content through a pull request**
- Given a named, authorised user with write access to the Golden Repo
- When the user opens a pull request against the protected branch for a path with no CODEOWNERS entry
- Then the pull request can be merged only through the pull request flow, and the merge is attributable to that user.

**AS-2 (happy path): Code owner review required**
- Given a pull request that touches a path with a CODEOWNERS entry
- When the pull request is submitted for merge
- Then the provider blocks the merge until the listed code owner has reviewed it.

**AS-3 (failure path): Direct push rejected**
- Given a user with write access to the repository
- When the user attempts to push directly to the protected branch
- Then the provider rejects the push.

**AS-4 (failure path): Unauthorised user cannot write**
- Given a user who is not a named, authorised user or group member
- When the user attempts to write to the Golden Repo
- Then the provider denies write access.

**AS-5 (failure path): Merge without code owner approval**
- Given a pull request touching a CODEOWNERS-covered path with no approval from the listed code owner
- When a user attempts to merge it
- Then the provider refuses the merge.

**AS-6 (coverage): CODEOWNERS covers selected paths**
- Given the set of Golden Repo paths that generation flows select from
- When the CODEOWNERS definition is inspected
- Then every such path has a matching entry naming an accountable reviewer.

**AS-7 (Astra non-involvement): No bypass function in Astra**
- Given the Astra product
- When its functions are reviewed
- Then none creates, changes or bypasses provider-side permissions, branch protection, pull request requirements or CODEOWNERS.

**AS-8 (verification): Controls verified on the provider**
- Given the Golden Repo on the provider
- When an admin inspects the provider's repository permission, branch protection and CODEOWNERS settings
- Then they match the requirements above, and the verification is performed on the provider rather than through Astra.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-168 AC1 | FR-1, BR-1 | Write access restricted to named, authorised users or groups | AS-1, AS-4, AS-8 |
| AF-168 AC2 | FR-2, FR-3, FR-4, BR-2, BR-3, BR-6 | Protected branch rejects direct pushes; changes only via pull request | AS-1, AS-3, AS-8 |
| AF-168 AC3 | FR-5, BR-4 | Pull request on a CODEOWNERS path requires code owner review before merge | AS-2, AS-5 |
| AF-168 AC4 | FR-6, BR-5 | CODEOWNERS covers paths that generation flows select from | AS-6 |
| AF-168 AC5 | FR-7, FR-8, BR-7 | No Astra function creates, changes or bypasses controls; controls verified on the provider | AS-7, AS-8 |
| Feature 10781 | FR-1 to FR-8 | Only reviewed changes reach files that generation flows rely on | AS-1 to AS-8 |
| `golden-repo-charter.md` | BR-8, NFR | Reviewed context, unknowns remain Open Questions | AS-6, AS-8 |

## Open Questions

1. **Provider identification:** Which repository provider hosts the Golden Repo, and which of its permission, branch protection and CODEOWNERS capabilities are available on the licensed plan? (Not stated in SOURCE CONTEXT.)
2. **Protected branch name:** Which branch does Astra select Golden Repo files from, and is it a single branch or several?
3. **Named users and groups:** Who are the named, authorised users or groups with write access, and who maintains that list?
4. **Code owners:** Who are the accountable code owners for each Golden Repo path? The Golden Repo Administrator role is `TBC` in `repo-manifest.yaml`, and project owners remain unassigned in `project-charter.md`.
5. **CODEOWNERS path coverage:** What is the authoritative list of Golden Repo paths that generation flows select from (for example, the context packs and `astra.yaml` selections), so CODEOWNERS coverage can be checked against it?
6. **Review requirements:** How many approving reviews are required per pull request, and may a code owner approve their own change? Are administrators exempt from branch protection (including force-push and bypass permissions)?
7. **Verification method and frequency:** How are the provider-side controls verified (manual inspection, provider API, scheduled check), who performs verification, how often, and where is the evidence recorded? AF-168 AC5 requires verification on the provider but does not define the procedure.
8. **Emergency changes:** Is there a break-glass or hotfix path for urgent Golden Repo changes, and if so how is it governed and audited?
9. **Audit and retention:** What audit trail or retention of pull request and review history is expected beyond what the provider keeps by default?
10. **Legal review:** Whether the compliance-related content referenced in the Golden Repo (audit and security material flagged for Legal review) requires an additional or stricter reviewer set in CODEOWNERS.

## Source References

**Feature and user stories**
- Feature ID 10781: As an admin, I want Golden Repo changes controlled through provider-side permissions, branch protection, required pull requests and CODEOWNERS so that only reviewed changes reach the files that generation flows rely on.
- User story AF-168 (acceptance criteria 1 to 5; Context & Background, Desired State, Key Functionality, Technical Considerations, Out of Scope).

**BRD references:** none provided in SOURCE CONTEXT.

**Golden Repo files used**
- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`
- `cash-intelligence-golden-repo/repo-manifest.yaml`
- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md`

Other Golden Repo content in SOURCE CONTEXT (architecture, data, requirements registers, Prism naming and casing) describes Cash Intelligence product behavior and was not applied, because this feature defines no product UI, API or data behavior.