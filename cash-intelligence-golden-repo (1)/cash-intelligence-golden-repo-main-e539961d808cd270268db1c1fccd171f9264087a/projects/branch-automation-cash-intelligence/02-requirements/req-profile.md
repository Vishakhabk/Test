---
id: REQ-CI-PROF
title: Requirements — Profile
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Profile"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Profile

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Profile*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-PROF-001 — Profile - View Own Account Details

**User story:** As a signed-in user, I can view my profile so that I can confirm my access.

**Acceptance criteria:**

1. The page looks up the current user by their signed-in email (case-insensitive).
2. It displays the user's avatar (initials), name, and role chip (Admin emphasized).
3. It shows read-only Email, Phone, Role, and Branches/Sites fields.
4. Branches/Sites shows an 'All branches / sites' chip when the user has enterprise access, otherwise a chip per branch with its region.
5. The page is fully read-only, with no edit controls.
6. When no matching user is found, an 'No profile information available' empty state is shown.
