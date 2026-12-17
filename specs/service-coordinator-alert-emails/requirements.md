# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a service coordinator, I want alert emails to carry Kinective branding so that I can recognise them as official Kinective communications (Feature 10739; User Story AF-126)

## Functional Acceptance Criteria

- [ ] [R1] A Kinective-branded alert email template exists, defined as the approved template referenced by AF-126
- [ ] [R2] Alert emails render with the Kinective branding defined in the approved template
- [ ] [R3] Every alert email, regardless of which alert it reports (including maintenance alerts), uses the same Kinective-branded template
- [ ] [R4] The alert email template is not released to users until Legal has confirmed it; the release path is blocked while Legal confirmation is absent
- [ ] [R5] Release of the template is gated by a verifiable condition (for example, a recorded Legal confirmation), and the gate fails closed when no confirmation exists
- [ ] [R6] The alert email sending mechanism in ci-service is not changed by this item; sending remains open until F3 is resolved
- [ ] [R7] Any content or layout detail of the template that the approved template does not specify is not implemented as an assumption (see Open Questions below)

## UI Acceptance Criteria

- [ ] [R8] Alert email rendering follows the approved Kinective template (branding elements, layout) with no deviation from it
- [ ] [R9] Email copy follows sentence-case conventions for ordinary language (headings, labels, buttons, messages), with only the first word and proper nouns capitalised (Source: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R10] Email copy has no terminal period on single-phrase labels or buttons, no trailing colons on labels, and uses numerals for countable values (Source: `prism-naming-and-casing.md`)
- [ ] [R11] Error or instructional text in the email says how to fix the problem rather than only naming it (Source: `prism-naming-and-casing.md`)
- [ ] [R12] No real end-customer data, member names, or account numbers appear in the template, previews or fixtures; illustrative content is fictional (Source: `prism-naming-and-casing.md`)
- [ ] [R13] Accessibility and responsive rendering of the email across clients: not specified in the source, so it is not implemented as an assumption (see Open Questions)

## API and Integration Acceptance Criteria

- [ ] [R14] The template is delivered as a branded template artefact only; no change is made to how ci-service sends alert emails (out of scope until F3 is resolved)
- [ ] [R15] Existing ci-service alert-sending behaviour and contracts remain unchanged, including the alert schedule evaluated in the tenant's or alert's time zone (Source: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`)
- [ ] [R16] The existing `Mailer` (SMTP) in `services/common/` and the alert sender job in `services/ci-service/.../jobs/` are reused as-is; no new sending path, queue or provider is introduced
- [ ] [R17] Locally, rendered output is verified through the harness email stand-in (Mailpit) without any production email connectivity (Source: `harness-intent.md`)
- [ ] [R18] How the template reaches the alert sender (loading, selection, versioning) is not stated in the source; it is not implemented as an assumption (see Open Questions)

## Business Logic and Data Acceptance Criteria

- [ ] [R19] A single template is applied to all alert types; no per-alert-type template variants are created
- [ ] [R20] The Legal-confirmation release condition is enforced in logic, not by convention: an unconfirmed template is never delivered to users
- [ ] [R21] The alert email's recipients remain the alert recipient email addresses held in `cfg.rule_alert_recipient`; the branded template does not change recipient resolution (Source: `audit-and-security.md`)
- [ ] [R22] The email is the point where staff personal data leaves Kinective; the template must not add data beyond what the alert already carries, and Legal review of this data handling is respected before release (Source: `audit-and-security.md`)
- [ ] [R23] No cash-position data, end-customer personal data, card data or credentials are introduced into the template or its fixtures (Source: `audit-and-security.md`)
- [ ] [R24] Where and how the Legal confirmation is recorded (data field, config flag or process control) is not defined in the source and is not invented (see Open Questions)

## Non-Functional Acceptance Criteria

- [ ] [R25] Application logs for template rendering or sending carry the KBOP user id and correlation id only, never email addresses or tokens (Source: `audit-and-security.md`)
- [ ] [R26] The Legal-review requirement on compliance-touching content (audit, security, staff personal data) is honoured: the template is not relied upon in production until Legal has confirmed it
- [ ] [R27] Golden Repo terminology is applied: Cash Intelligence, service coordinator, maintenance alert, tenant (the organisation that manages the cash and subscribes to CI)
- [ ] [R28] The implementation does not introduce an unrelated domain (no vault, forecasting, or dashboard changes) and does not change the Platform Config Service shape
- [ ] [R29] Per-tenant isolation is preserved: the template implementation introduces no cross-tenant data access (Source: `architecture-overview.md`)
- [ ] [R30] Tests or verification steps cover the highest-risk behaviour: (a) the same branded template is rendered for different alert types, (b) release is blocked without Legal confirmation, (c) sending behaviour is unchanged
- [ ] [R31] Verification uses synthetic data only, with no production, bank or personal data in fixtures, screenshots or logs (Source: `harness-intent.md`)
- [ ] [R32] Verification runs through the existing harness (`dev/ci.sh`, Mailpit) and its pipeline lanes rather than a new test environment

## Traceability

- [ ] [R33] Every implemented change maps back to AF-126 acceptance criteria (Kinective-branded rendering; Legal confirmation before release; same template for all alerts; sending mechanism out of scope until F3)
- [ ] [R34] Each AF-126 acceptance criterion has at least one verification step (test or documented manual check) linked to it
- [ ] [R35] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R36] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (carry forward unanswered; must not be implemented as assumptions)

- [ ] [R37] **F3 (BLOCKING for sending only)**: the alert email sending mechanism from ci-service is pending F3; no sending-path change is implemented until F3 is resolved
- [ ] [R38] **Approved template content**: the source references "the approved template" but does not supply its branding assets, layout, copy, or plain-text/HTML variants; none are invented
- [ ] [R39] **Legal confirmation mechanism**: who confirms, in what form, and how the confirmation gates release are not stated; no mechanism is invented
- [ ] [R40] **Template delivery path**: how the template is stored, loaded and versioned for the alert sender is not stated; not decided here
- [ ] [R41] **Client and accessibility support**: email client compatibility, dark mode and accessibility expectations are not stated; not decided here

## Assumptions

- [R42] (none)

## Notes

- [R43] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R44] Mark an item complete only after verifying actual implementation code and behavior.
- [R45] Source References: AF-126 acceptance criteria and description; `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`; `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`; `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`; `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`; `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`; `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`.