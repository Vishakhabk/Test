---
id: REQ-CI-ROLE
title: Requirements — Roles & Access Control
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Roles & Access Control"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Roles & Access Control

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Roles & Access Control*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

> Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. Both forms are retained as written. See `assumptions-dependencies-open-questions.md` OQ-003.

## REQ-CI-ROLE-001 — Roles - Admin Access

**User story:** As an Admin, I can access all analytics and configuration so that I can manage the platform.

**Acceptance criteria:**

1. An Admin can access all analytics pages (My institution navigation).
2. An Admin can access the Admin section, including Settings.
3. An Admin's analytics are not restricted by branch/site.

## REQ-CI-ROLE-002 — Roles - User Access

**User story:** As a User, I can view analytics for my assigned branches/sites so that I can do my work within my scope.

**Acceptance criteria:**

1. A User can access all analytics pages (My institution navigation).
2. A User's analytics are scoped to their assigned branches/sites.
3. A User cannot access the Admin section or Settings.

## REQ-CI-ROLE-003 — Roles - Service Provider Access

**User story:** As a Service Provider, I can access only the TCR/TCD pages so that I can service the devices I am contracted for.

**Acceptance criteria:**

1. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages.
2. The navigation hides all other analytics pages and the Admin section for a Service Provider.
3. If a Service Provider navigates to any other route, they are redirected to the TCR/TCD Maintenance Status page.

## REQ-CI-ROLE-004 — Roles - Service Provider Device Model Scoping

**User story:** As a Service Provider, I can see only the device models I service so that I only work within my contracted scope.

**Acceptance criteria:**

1. A Service Provider sees only devices whose model is in their serviced models (provided by the host system).
2. This model scoping applies to the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages.
3. If a Service Provider has no serviced models, they see no devices (fail-closed).
4. All other roles (Admin, User) are not model-scoped and see every device model.
