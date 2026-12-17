# Feature: As a user, I want the R1 release to exclude conductor, work configuration and gateway configuration entries so that the release contains only its approved content
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The R1 release has a defined content boundary. Three entry groups are explicitly outside it: entries under `conductor/`, entries under `config/work/`, and entries under `config/gateway/`. This feature ensures that the R1 release contains none of those entries and that any release candidate that does contain them is reported as non-compliant, with the offending entries identified. Entries outside those three locations are unaffected.

**Expected outcome:** the R1 release contains only its approved content. A user (release owner) can rely on the compliance check to detect and name any excluded entry before the release is accepted.

## Scope

**In scope**
- Verifying that an R1 release (candidate) contains no entry under `conductor/`.
- Verifying that an R1 release (candidate) contains no entry under `config/work/`.
- Verifying that an R1 release (candidate) contains no entry under `config/gateway/`.
- Reporting a release candidate that contains any such entry as non-compliant, identifying each offending entry.
- Ensuring entries outside the three excluded locations remain in the R1 release and are not removed by the exclusion.

**Out of scope**
- The content, design, or later-release treatment of `conductor/`, `config/work/` and `config/gateway/` entries (source: story "OUT OF SCOPE").
- TDD test artifacts and product delivery timelines or sprint calendars (feature-level non-goals).
- Any change to the behaviour of application runtime features (dashboard, pages, ingestion, forecasting); this feature concerns release content only.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the source. See Open Questions.
- Delivery order and platform of the release packaging/validation mechanism are not stated in the source. See Open Questions.
- Code repository context (non-normative): `cash-intelligence-code-repo` is organised as `db/`, `services/`, `connectors/`, `frontend/`, `dev/`, `deploy/` (placeholder), `config/ingress/` (placeholder), `schemas/config/`, `tests/` (per `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). The golden repo does not state a release artifact structure containing `conductor/`, `config/work/` or `config/gateway/`; how these paths map to repository or release-package content is an Open Question.

## Actors and Permissions

| Actor | Description | Source support |
|---|---|---|
| User (release owner / release reviewer) | The "user" in the story who wants the R1 release to contain only approved content and who receives the compliance result | Story title and description |
| Release candidate check (system) | The mechanism that inspects release content against the excluded locations and reports non-compliance | Story "Key functionality" |

Permissions: which roles may run the check, view the non-compliance report, or approve/override a release are not stated in the source. Note that the Golden Repo's Admin / User / Service Provider roles (`personas-and-roles.md`) govern product analytics pages and Settings, not release management; no mapping is supported. See Open Questions.

## Feature Development Intent

This is feature-development work to introduce (or tighten) a release-content boundary for R1:

1. Define the R1 release content boundary as "everything approved, except entries under `conductor/`, `config/work/` and `config/gateway/`."
2. Build a content check that evaluates a release candidate against the three excluded locations.
3. Make a violation visible: the candidate is reported as non-compliant and each offending entry is identified.
4. Guarantee the exclusion is narrow: entries outside the three locations are retained.

Outcome to deliver: an R1 release whose content is verified to be free of the three excluded groups, with an unambiguous, entry-level non-compliance report when it is not.

Alignment with Golden Repo: the architecture states that generated specs follow the approved R1 design baseline and that a spec needing something different is a change to the architecture first (`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`). This feature adds no application design; it constrains release content and so introduces no conflict with the baseline.

## UI Design & Interaction Contract

The source does not describe any screen, layout, navigation, copy or interaction for the compliance check or report. No UI is specified for this feature.

- No new Cash Intelligence page, widget or route is in scope; the Golden Repo page catalog (`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`) lists none related to release content.
- If the compliance result is ever surfaced in a UI, the Prism naming/casing rules would apply (non-normative guidance, see Applicable Engineering Guidance). Whether any UI exists is an Open Question.

## API Contract

The source specifies no API operation, input, output, error shape, permission, or idempotency rule for the release-content check. No endpoints, methods or schemas are defined here.

- The Golden Repo's `ci-service` API contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`, referenced in selected context but truncated) describes product runtime endpoints (for example `/session`, `/session/tenants`, `/inventory/summary` per `code-repo-baseline.md`); none relates to release-content verification.
- Whether the check is exposed as an API, a pipeline step, a command, or a manual procedure is an Open Question.

## Business Logic & Rules

| ID | Rule | Source |
|---|---|---|
| BL-1 | The R1 release must contain no entry under `conductor/`. | AC 1 |
| BL-2 | The R1 release must contain no entry under `config/work/`. | AC 2 |
| BL-3 | The R1 release must contain no entry under `config/gateway/`. | AC 3 |
| BL-4 | A release candidate containing any entry under `conductor/`, `config/work/` or `config/gateway/` is non-compliant. | AC 4 |
| BL-5 | A non-compliance report identifies the offending entries (each entry that matched an excluded location). | AC 4 |
| BL-6 | Entries outside `conductor/`, `config/work/` and `config/gateway/` remain in the R1 release and are not removed by the exclusion. | AC 5 |
| BL-7 | The exclusion is evaluated against the three locations as stated; the treatment of those entries in other/later releases is outside this feature. | Story "Out of scope" |

Exception handling: the source does not state what happens after a non-compliant result (for example, whether release is blocked, entries are auto-removed, or the candidate is returned for correction). Auto-removal is not supported by the source; BL-6 only states that non-excluded entries are not removed. See Open Questions.

## Data Model & Validation

No persisted entities, fields, retention rules or reference data are specified by the source. No fields are invented.

Validation concepts derived from the acceptance criteria:

| Concept | Rule |
|---|---|
| Excluded location set | Exactly three locations: `conductor/`, `config/work/`, `config/gateway/` |
| Entry match | An entry is "under" an excluded location when it resides within that location (path-prefix semantics are an Open Question: exact matching of nested paths, case sensitivity, symlinks, and files named like the prefix) |
| Non-compliant result | Raised if one or more entries match any excluded location; must list each offending entry |
| Compliant result | No entries match any excluded location; all other entries present and unchanged |

Whether the compliance result or report is stored, and for how long, is not stated. See Open Questions.

## Functional Requirements

| ID | Requirement | Traces to |
|---|---|---|
| FR-1 | The R1 release shall contain no entries under `conductor/`. | AC 1 |
| FR-2 | The R1 release shall contain no entries under `config/work/`. | AC 2 |
| FR-3 | The R1 release shall contain no entries under `config/gateway/`. | AC 3 |
| FR-4 | The system shall check the R1 release content against the three excluded locations (`conductor/`, `config/work/`, `config/gateway/`). | Story "Key functionality" |
| FR-5 | The system shall report a release candidate containing any entry under an excluded location as non-compliant. | AC 4 |
| FR-6 | A non-compliance report shall identify every offending entry, not only a count or the first match. | AC 4 |
| FR-7 | The exclusion shall not remove or alter entries outside `conductor/`, `config/work/` and `config/gateway/`; such entries remain in the R1 release. | AC 5 |
| FR-8 | A release candidate with no entries under any excluded location shall not be reported as non-compliant on account of this rule. | AC 1–4 (complement) |

Each requirement is testable by constructing a release candidate with or without entries in the excluded locations and inspecting the check result and the final release content.

## Non-Functional Requirements

The source states no performance, accessibility, reliability, security, compliance, observability or operational targets for this feature.

Applicable general constraints from the Golden Repo (non-normative, not feature NFRs):
- No secrets, credentials, uncontrolled production data or personal data may be placed in repository content (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`).
- Unknowns remain Open Questions and are not silently promoted to requirements (same file).

Any NFR for the check (for example run time, determinism, reporting format) is an Open Question.

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of the items below creates a Functional or Non-Functional Requirement.

- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — non-normative: a backlog item should extend what is already built and name the existing module or path it touches; the harness (`dev/ci.sh`, seed sets, pipeline lanes in `.gitlab-ci.yml`) already exists and is not to be re-planned. Relevant to where a release-content check could be added (for example the pipeline), but the source does not state this.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` — non-normative: synthetic data only; no secrets in the repository; harness tests are for developers and QA verifies the deployed product in a real environment (DEC-031). Relevant when authoring fixtures for a release-content check.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — non-normative: approved R1 baseline; a spec needing something different is a change to the architecture first; monolith context is consistent with the selected architecture style.
- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` — non-normative: surface unknowns as Open Questions rather than inventing them.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — non-normative: if a UI or report text is later added, labels and messages use sentence case, errors say how to fix it, numerals for counts, no terminal period on short labels.

## Acceptance Scenarios

**AS-1 — Compliant release (happy path)**
- Given an R1 release candidate with no entries under `conductor/`, `config/work/` or `config/gateway/`
- When the release content is checked
- Then the candidate is not reported as non-compliant on account of the exclusion rule
- And the release contains no entries under any of the three locations

**AS-2 — Entry under `conductor/`**
- Given an R1 release candidate containing at least one entry under `conductor/`
- When the release content is checked
- Then the candidate is reported as non-compliant
- And the report identifies each offending entry under `conductor/`

**AS-3 — Entry under `config/work/`**
- Given an R1 release candidate containing at least one entry under `config/work/`
- When the release content is checked
- Then the candidate is reported as non-compliant
- And the report identifies each offending entry under `config/work/`

**AS-4 — Entry under `config/gateway/`**
- Given an R1 release candidate containing at least one entry under `config/gateway/`
- When the release content is checked
- Then the candidate is reported as non-compliant
- And the report identifies each offending entry under `config/gateway/`

**AS-5 — Entries under multiple excluded locations**
- Given an R1 release candidate containing entries under two or more of the excluded locations
- When the release content is checked
- Then the candidate is reported as non-compliant
- And the report identifies every offending entry across all affected locations

**AS-6 — Non-excluded entries preserved**
- Given an R1 release candidate with entries both inside and outside the three excluded locations
- When the exclusion is applied/checked
- Then all entries outside `conductor/`, `config/work/` and `config/gateway/` remain in the R1 release
- And none of them is removed by the exclusion

**AS-7 — Near-miss paths (boundary)**
- Given an R1 release candidate with entries whose paths resemble but do not fall under an excluded location (for example a sibling of `config/work/` such as another directory under `config/`)
- When the release content is checked
- Then those entries are not reported as offending
- And they remain in the release
(Exact boundary semantics are subject to the matching Open Question.)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-129 / Feature 10742 | FR-1, BL-1: no entries under `conductor/` | AC 1 | AS-1, AS-2, AS-5 |
| US AF-129 / Feature 10742 | FR-2, BL-2: no entries under `config/work/` | AC 2 | AS-1, AS-3, AS-5 |
| US AF-129 / Feature 10742 | FR-3, BL-3: no entries under `config/gateway/` | AC 3 | AS-1, AS-4, AS-5 |
| US AF-129 / Feature 10742 | FR-4: release content checked against the three excluded locations | Story "Key functionality" | AS-1 to AS-7 |
| US AF-129 / Feature 10742 | FR-5, BL-4: any entry under an excluded location makes the candidate non-compliant | AC 4 | AS-2, AS-3, AS-4, AS-5 |
| US AF-129 / Feature 10742 | FR-6, BL-5: report identifies offending entries | AC 4 | AS-2, AS-3, AS-4, AS-5 |
| US AF-129 / Feature 10742 | FR-7, BL-6: non-excluded entries remain | AC 5 | AS-6, AS-7 |
| US AF-129 / Feature 10742 | FR-8: compliant candidate is not flagged | AC 1–4 | AS-1 |

## Open Questions

1. **Release artifact and path mapping:** What is the "R1 release" physically (repository tree, build artifact, deployment package, Helm/config bundle)? The Golden Repo's code repository layout (`code-repo-baseline.md`) shows `config/ingress/` and `schemas/config/` but no `conductor/`, `config/work/` or `config/gateway/`. Where do these paths live, and relative to what root?
2. **Path matching semantics:** Is "under" a strict path-prefix match? How are case sensitivity, nested directories, files named `conductor` without a trailing slash, symlinks and archive-internal paths handled?
3. **Where the check runs and how it is triggered:** Pipeline step, command-line tool, manual review, or API? Which pipeline lane (if any) in `.gitlab-ci.yml`? The source does not say.
4. **Action on non-compliance:** Does a non-compliant result block release/merge, only warn, or return the candidate for correction? Is automatic removal permitted? (BL-6 only protects non-excluded entries.)
5. **Report format and destination:** Structure, fields (path, matched location), human- vs machine-readable, where the report is shown, and whether it is persisted/retained.
6. **Actors and permissions:** Who can run the check, view the report, and approve a release? Does this map to existing CI roles (Admin / User / Service Provider) or to separate release roles?
7. **Application type and delivery order:** User-selected application types / job-settings classification were not provided; confirm the platform context for the release packaging.
8. **Relation to R2/R3 treatment:** The story marks later-release treatment of these entries as out of scope; confirm whether any marker or tracking is needed to avoid re-adding them to R1.
9. **Definition of "approved content":** Is the approved set defined only by exclusion of the three locations, or is there a separate allow-list/manifest of approved content?
10. **Non-functional expectations:** Any requirement for check performance, determinism, auditability or logging of the compliance result?
11. **Scope across all selected work-item groups:** The generation constraints call for one spec per work-item group; confirm this story's group and whether other release/DDL items (for example the "release/DDL" group) share this rule.

## Source References

- Feature ID / Reference: 10742 — "As a user, I want the R1 release to exclude conductor, work configuration and gateway configuration entries so that the release contains only its approved content"
- User Story: US AF-129 (same title); Acceptance Criteria AC 1–5; Description (context, desired state, key functionality, out of scope)
- Feature description generation constraints: monolith, TDD artifacts excluded, Open Questions carried forward unanswered, one spec per work-item group
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- Golden Repo files reviewed and found not applicable to this feature's behaviour: `audit-and-security.md`, `ddl-deviations.md`, `freshness-options.md`, `extension-points.md`, `export-and-report-specifications.md`, `req-historic-eod-inventory.md`, `req-tcr-usage-health.md`, `product-overview.md`, `repo-manifest.yaml`, `draft-status-and-gaps.md`, `minimum-brd-context-pack.md`, `project-charter.md`, `ci-service-api.openapi.yaml`