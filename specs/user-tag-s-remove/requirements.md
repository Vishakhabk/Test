# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want a Tag's remove control to have its own accessible name so that I can identify and operate it with assistive technology (Feature 10767; US AF-154)

## Functional Acceptance Criteria

- [ ] [R1] A Tag's remove control exposes its own accessible name to assistive technology (US AF-154 AC1)
- [ ] [R2] The remove control's accessible name differs from the Tag's label text and states that the control removes the Tag (US AF-154 AC2)
- [ ] [R3] The remove control remains a distinct, individually identifiable and operable control, separate from the Tag text, for a user relying on assistive technology (Desired State; Key Functionality)
- [ ] [R4] Operating the remove control through assistive technology removes the Tag, the same outcome as operating it by pointer
- [ ] [R5] Alternate path covered: a Tag that has no remove control (not removable) exposes no remove-control name and does not announce a removal action
- [ ] [R6] Failure path covered: a Tag with an empty or missing label still exposes a remove-control name that states it removes the Tag
- [ ] [R7] Multiple Tags on one screen each expose a remove-control name distinct from their own Tag text, so each control can be told apart from the Tag it belongs to
- [ ] [R8] The exact accessible-name wording and whether it includes the Tag's label (for example "Remove {label}") is not implemented as an assumption; see Open Questions in Assumptions below

## UI Acceptance Criteria

- [ ] [R9] The remove control keeps its existing visual design; only its accessible name is added
- [ ] [R10] The accessible name is exposed through the platform accessibility tree, not as visible text added to the Tag
- [ ] [R11] The Tag's label and the remove control are exposed as separate accessible elements, so the control no longer shares the Tag's name
- [ ] [R12] Prism 2.0 naming and casing is followed: accessible-name and label text is ordinary language in sentence case, with no trailing colon and no terminal period (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R13] The component and its variant properties keep Prism names (Title Case component names, `Property=Value` variants); no rename is introduced by this change
- [ ] [R14] Any illustrative Tag text in docs, stories or tests uses fictional data only (for example Meridian Credit Union style names), with no real member, account, or personal data
- [ ] [R15] The Prism Tag component is changed in the Prism design-system repository and its conventions, not forked per product page

## API and Integration Acceptance Criteria

- [ ] [R16] No new API, service operation, permission, or data contract is introduced; this is a presentation-layer accessibility behavior of the Prism Tag
- [ ] [R17] The Tag's public component interface stays backward-compatible unless the specification explicitly requires a breaking change; existing consumers that render a removable Tag continue to work without modification
- [ ] [R18] Any new or changed component property used to set the remove-control name (for example a name or label property) is not designed here; see Open Questions in Assumptions below
- [ ] [R19] Tags consumed in Cash Intelligence pages (a monolith with `ci-service` and the `frontend/` micro-frontend on the vendored Prism copy) receive the accessible name through the Prism Tag without per-page workarounds (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`)

## Business Logic and Data Acceptance Criteria

- [ ] [R20] The remove-control name is derived from the Tag component's own definition and, where applicable, its label, with no persisted data, new entity, or new field
- [ ] [R21] No Cash Intelligence business rule, threshold, or entity (device inventory, widgets, role scoping, forecasts) is changed by this feature
- [ ] [R22] The accessible name is not conditioned on user role (Admin, User, Service Provider) or on tenant, branch, or site scope
- [ ] [R23] Edge cases covered: very long Tag labels, Tags that change label or wrap, and Tags rendered in a list or group each keep a distinct remove-control name
- [ ] [R24] No Cash Intelligence audit, retention, or staff-personal-data behavior is affected; the accessible name carries no staff or end-customer personal data (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`)

## Non-Functional Acceptance Criteria

- [ ] [R25] Accessibility is verified with assistive technology or an accessibility-tree check: the remove control is announced with its own name and role, distinct from the Tag text
- [ ] [R26] Verification is not claimed as WCAG, legal, or regulatory conformance; Prism is an authoring target and this work does not certify conformance (Out of Scope)
- [ ] [R27] No performance, security, permission, or observability change is introduced; adding an accessible name has no data, network, or scope impact
- [ ] [R28] Golden Repo terminology, entities, workflows, and business rules apply only if a Cash Intelligence page that shows Tags is touched; no unrelated domain is introduced
- [ ] [R29] Automated or documented verification covers the highest-risk behaviors: name present, name differs from the Tag label, name states removal, and multiple Tags stay distinguishable
- [ ] [R30] TDD test artifacts are not generated for this feature (generation constraint: TDD off); verification uses the existing harness lanes in `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` where a Tag appears in a Cash Intelligence page, and Prism's own checks otherwise

## Traceability

- [ ] [R31] Every implemented change maps back to US AF-154 acceptance criteria 1 and 2 and to the Desired State and Key Functionality of this feature
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R34] Source References cite the Golden Repo files actually applied: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (fictional-data and personal-data rules), `cash-intelligence-golden-repo/repo-manifest.yaml` (Prism UI context pack reference)

## Assumptions

Open Questions (not assumptions, and not to be implemented until answered):
- [R35] OQ-A: What exact accessible-name wording is required (for example a fixed "Remove" versus "Remove {Tag label}"), and is it localized? The source states only that the name differs from the Tag label and states that it removes the Tag. Do not implement a specific wording or interface as an assumption.
- [R36] OQ-B: Is the remove-control name set automatically by the Tag component or supplied by the consumer through a new property? The source does not decide this; do not invent the component API.
- [R37] OQ-C: In which Prism package or repository does this change land, and does the Prism release process apply? The Golden Repo lists no selection page for the Prism UI context pack (`repo-manifest.yaml`). Do not assume a location.

### ASM-1
- [R38] Statement: Verification of this feature is limited to the accessibility-tree name, role, and distinctness of the remove control, and does not claim WCAG conformance.
- [R39] Source: US AF-154 Out of Scope ("Prism is an authoring target. This work does not certify conformance to WCAG or to any law or regulation.")
- [R40] Rationale: The source scopes out conformance certification, so the checklist verifies behavior only and never asserts conformance.
- [R41] Potential impact: A reviewer expecting conformance evidence will not find it in this checklist.
- [R42] Confidence: high
- [R43] Recommended resolution: Confirm with the Product Owner that behavior-level verification is sufficient.

### ASM-2
- [R44] Statement: No new Cash Intelligence API, data model, permission, or audit behavior is required for this feature.
- [R45] Source: US AF-154 Description (the change concerns only the Tag's remove control name) and the absence of any data or API requirement in the source
- [R46] Rationale: The source describes a presentation-level accessibility property only, so the API, data, and security items are stated as "no change" rather than left blank.
- [R47] Potential impact: If the Prism Tag change requires a component-interface change, the backward-compatibility item above applies and OQ-B must be resolved first.
- [R48] Confidence: medium
- [R49] Recommended resolution: Confirm with the Prism design-system owner when OQ-B and OQ-C are answered.

## Notes

- [R50] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R51] Mark an item complete only after verifying actual implementation code and behavior.