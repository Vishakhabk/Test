---
id: SEC-KIN-CI-001
title: Access-Control and Security-Relevant Requirements (extract)
artifact_type: security-extract
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Roles & Access Control"
  - "SRC-CONF-CIR-001 §Profile"
last_updated: 2026-10-28
review_due: TBC
---


# Access-Control and Security-Relevant Requirements (extract)

**Derived** index of the security-relevant statements in the source; the full text is in `02-requirements/req-roles-and-access-control.md` and `req-profile.md`. The source contains no other security, audit or privacy requirements.

- Role model: Admin, User, Service Provider (`REQ-CI-ROLE-001`–`003`).
- Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`).
- Service Provider page restriction, navigation hiding and route redirect (`REQ-CI-ROLE-003`).
- Service Provider device-model scoping from the host system, **fail-closed** when no serviced models (`REQ-CI-ROLE-004`).
- Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`).
- Alert recipients need not be existing users (`REQ-CI-SET-002`) — note for security review.
- Service-record file upload types: pdf, doc, docx, jpg, png (`REQ-CI-TDH-005`) — note for security review.

No test strategy, acceptance process or control-to-evidence mapping exists in the source.
