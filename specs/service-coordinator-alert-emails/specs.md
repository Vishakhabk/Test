# Feature: As a service coordinator, I want alert emails to carry Kinective branding so that I can recognise them as official Kinective communications
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence (CI) delivers maintenance and other alerts to service coordinators by email. This feature defines a single **Kinective-branded alert email template** so that coordinators can recognise every alert email as an official Kinective communication. The template is applied uniformly to all alert emails regardless of which alert they report, and it is **not released to users until Legal has confirmed it**.

The expected outcome is a Legal-confirmed, Kinective-branded template ready to be used by alert emails. Changing the alert email *sending* mechanism in ci-service is explicitly excluded and remains open until F3 is resolved.

## Scope

**In scope**
- A Kinective-branded alert email template, as defined in the approved template (AF-126).
- Use of that one template for every alert email, independent of the alert reported.
- A release condition: the template is not released to users until Legal has confirmed it.

**Out of scope**
- Sending the alert email from ci-service, and any change to the alert email sending mechanism, until F3 is resolved (AF-126).
- Alert rules, thresholds, schedules and recipient management (separate work-item groups).
- Any alert delivery channel other than email.
- Design or content of the approved template itself beyond what the source states (see Open Questions).

## Application Type & Platform Context

- No user-selected application types or admitted job-settings classification are provided in SOURCE CONTEXT; this is recorded as an Open Question.
- User-selected architecture style: **monolith** (configuration only).
- Golden Repo context describes ci-service as a Kotlin/Ktor service whose `jobs` unit contains an alert sender, with outgoing email carried by a `Mailer` (SMTP) in shared code; Mailpit captures outgoing email locally (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `.../harness/harness-intent.md`). These are non-normative context for where the template will be consumed; this item does not change them.

## Actors and Permissions

| Actor | Relationship to this feature | Source |
|---|---|---|
| Service coordinator | Receives alert emails and must recognise them as official Kinective communications | AF-126; `personas-and-roles.md` uses "service coordinator" as an actor label |
| Legal (Kinective Legal team) | Must confirm the template before it is released to users | AF-126 |
| Alert recipient | Staff whose email addresses are configured as alert recipients; the alert email is where staff personal data leaves Kinective | `audit-and-security.md` |

- The mapping of "service coordinator" to the CI roles (Admin, User, Service Provider) is not stated in the source (`personas-and-roles.md`, OQ-012). See Open Questions.
- No permissions are defined for viewing, editing or approving the template. See Open Questions.

## Feature Development Intent

This is feature-development work: build and deliver a Kinective-branded alert email template and its release gate. The behaviour to be built is:

1. A single branded template that alert emails render with.
2. A release condition tying availability of the template to users to Legal's confirmation.

The delivered outcome is that, once Legal has confirmed the template, alert emails carry Kinective branding consistently. Wiring the sending path in ci-service is not part of this item.

## UI Design & Interaction Contract

The only source-supported "interface" is the alert email itself.

- Alert emails render with the Kinective branding defined in the approved template (AF-126).
- All alert emails use the same template regardless of which alert they report (AF-126).
- Print/report branding precedent: other CI outputs described as "Kinective-branded" carry a repeating branded header and footer (`export-and-report-specifications.md`, `REQ-CI-HEOD-007`). Whether the alert email uses a header/footer is not stated; see Open Questions.
- Copy and wording conventions that apply to any user-facing text: sentence case for ordinary-language labels, no trailing colons on labels, no terminal period on labels/buttons/badges/single-phrase text, full sentences end with a period, and illustrative content must be fictional with no real end-customer personal data (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). Applicability to email text is not stated in the source; see Open Questions.
- No screens, navigation, or admin UI for the template are specified.

## API Contract

No API operations, endpoints, request/response schemas or error contracts are supported by the source for this feature. The source states that sending the alert email from ci-service is pending F3 and is out of scope (AF-126). Any API or integration detail is recorded under Open Questions.

## Business Logic & Rules

- **BR-1 Uniform branding:** Every alert email uses the same Kinective-branded template, regardless of the alert it reports (AF-126).
- **BR-2 Approved template:** Branding is as defined in the approved template; the template is the authority for brand elements (AF-126).
- **BR-3 Legal release gate:** The template is not released to users until Legal has confirmed it (AF-126). Until confirmation, alert emails must not be released to users using this template.
- **BR-4 Sending out of scope:** The alert email sending mechanism in ci-service is not changed by this item and stays open until F3 is resolved (AF-126).
- **BR-5 Compliance sensitivity:** The alert email is where staff personal data (alert recipient email addresses, via maintenance alerts) leaves Kinective; Legal review is required for such topics before reliance (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`). The template must not introduce additional personal data beyond what alerts already carry (see Open Questions on template content).
- **BR-6 Configuration boundary:** Alert recipient email addresses are held in `cfg.rule_alert_recipient`, are not sent to logs or the Platform Config Service, and application logs carry the KBOP user id and correlation id, never email (`audit-and-security.md`). The template feature must not require recipient addresses to be logged.

## Data Model & Validation

- No new entities or fields are supported by the source for this feature. The template's structure and fields (for example, logo, colours, footer text) are defined by the approved template, which is not included in SOURCE CONTEXT; see Open Questions.
- Existing, source-supported related data (non-normative context only; not modified by this item): alert recipient email addresses in `cfg.rule_alert_recipient` (`audit-and-security.md`).
- Validation: alert emails must be verifiable as rendering with the approved template (see Functional Requirements and Acceptance Scenarios).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | Alert emails shall render with the Kinective branding defined in the approved template. | AF-126 AC1 |
| FR-2 | The system shall provide one Kinective-branded alert email template that is used for every alert email, regardless of the alert it reports. | AF-126 AC3 |
| FR-3 | The template shall not be released to users until Legal has confirmed it. | AF-126 AC2 |
| FR-4 | This item shall not change the alert email sending mechanism in ci-service; that remains open until F3 is resolved. | AF-126 AC4 |
| FR-5 | The branded template shall be a distinct, releasable artefact so that its release can be gated on Legal confirmation independently of the sending mechanism. | AF-126 (Key functionality: "Release of the template depends on Legal confirmation"; Technical considerations) |

## Non-Functional Requirements

- **Compliance:** Legal confirmation is a prerequisite to user release of the template (AF-126). Compliance-touching content (staff personal data in alert emails) requires Legal review before reliance (`audit-and-security.md`).
- **Privacy:** No end-customer personal data may appear in the template or its illustrative content; staff data limited to what alerts already require (`audit-and-security.md`; `prism-naming-and-casing.md`).
- **Observability/security:** Application logs must not contain alert recipient email addresses or tokens (`audit-and-security.md`).
- No performance, availability or accessibility targets for alert emails are stated in the source; see Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance, listed for context only; none of it is a requirement of this feature.

- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: states that the alert email is where staff data leaves Kinective, that recipient emails are not logged, and that Legal review is required for compliance topics.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: describes the existing alert sender and `Mailer` (SMTP) in ci-service as Built; extend rather than re-plan.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: Mailpit captures outgoing email locally; synthetic data only; no secrets in the repository.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: copy and casing conventions for user-facing text.
- `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`: precedent for "Kinective-branded" outputs with repeating header/footer.

## Acceptance Scenarios

**AS-1 Branded rendering (happy path)**
- Given an alert email is generated for any alert
- When it is rendered
- Then it carries the Kinective branding defined in the approved template.

**AS-2 Uniform template across alert types**
- Given two alert emails reporting different alerts (for example, a maintenance alert and another alert type)
- When both are rendered
- Then both use the same Kinective-branded template.

**AS-3 Legal confirmation gate (blocked release)**
- Given Legal has not confirmed the template
- When a release of the template to users is attempted
- Then the template is not released to users.

**AS-4 Release after Legal confirmation**
- Given Legal has confirmed the template
- When the template is released
- Then alert emails can be delivered to users carrying the Kinective branding.

**AS-5 Sending mechanism unchanged (boundary)**
- Given F3 is unresolved
- When this item is delivered
- Then the alert email sending mechanism in ci-service is unchanged and no sending-path change is introduced by this item.

**AS-6 Recognisability (outcome)**
- Given a service coordinator receives an alert email after release
- When they view it
- Then the email presents Kinective branding consistent with the approved template, so it is recognisable as an official Kinative communication. *(Recognisability is validated against the approved template; subjective criteria are an Open Question.)*

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-126 | FR-1 Branded rendering | AF-126 AC1: Alert emails render with the Kinective branding defined in the approved template | AS-1, AS-6 |
| AF-126 | FR-2 / BR-1 Uniform template | AF-126 AC3: Each alert email uses the same Kinective-branded template regardless of the alert | AS-2 |
| AF-126 | FR-3 / BR-3 Legal release gate | AF-126 AC2: Template not released to users until Legal confirms it | AS-3, AS-4 |
| AF-126 | FR-4 / BR-4 Sending mechanism out of scope | AF-126 AC4: Changing the sending mechanism in ci-service is not part of this item and stays open until F3 | AS-5 |
| AF-126 | FR-5 Releasable template artefact | AF-126 key functionality / technical considerations | AS-3, AS-4 |
| Feature 10739 | Summary / intent | Feature title outcome: coordinators recognise alerts as official Kinective communications | AS-6 |

## Open Questions

1. **Approved template content:** What are the exact branding elements (logo, colours, typography, header/footer, legal footer text) in the "approved template"? The template itself is not in SOURCE CONTEXT.
2. **Format:** Is the email HTML, plain text, or multipart? Are there plain-text fallback and client-compatibility requirements?
3. **Legal confirmation mechanism:** How is Legal's confirmation recorded and enforced as a release gate (manual process, flag, approval record, versioned artefact)? Who is the accountable approver, and is re-confirmation required when the template changes?
4. **Release/feature-flag behaviour:** What do alert emails look like (or do) before Legal confirmation: unbranded, held back, or not sent? What exactly constitutes "released to users" given sending from ci-service is out of scope?
5. **F3:** What is F3, what is its expected resolution, and how will the template be wired to the sending mechanism once it is resolved?
6. **Actor mapping:** Is "service coordinator" a distinct role or a label for Admin/User/Service Provider (OQ-012)? Do all alert recipients receive the same template?
7. **Application type and platform:** No user-selected application types or job-settings classification are provided; the heuristic hint of "api-service" is non-evidential. Confirm the delivery platform and whether any UI or admin surface is needed.
8. **Template ownership and permissions:** Who may view, edit, or approve template changes?
9. **Content and personal data:** What alert-specific content slots does the template contain, and does any require new personal data (staff data leaves Kinective via alert emails)? Does Legal review cover this?
10. **Localisation and time zone:** Are multiple languages or locale formats required for alert emails? (The alert schedule uses the tenant's or alert's time zone, but template localisation is not stated.)
11. **Accessibility and email-client standards:** Are there accessibility or rendering requirements for alert emails (for example, minimum contrast, alt text)?
12. **Copy conventions for email:** Do the Prism sentence-case and punctuation conventions apply to email text?
13. **Test data and verification:** What fixtures or approved template reference are used to verify "renders with the approved template" automatically or manually?
14. **Multi-tenant branding:** Is the template identical across all tenants (Kinective brand only), or could tenant-specific co-branding be required later?

## Source References

- **Feature:** 10739 — "As a service coordinator, I want alert emails to carry Kinective branding so that I can recognise them as official Kinective communications".
- **User story:** AF-126 (New), including its Acceptance Criteria, description, desired state, key functionality, technical considerations and out-of-scope statements.
- **BRD references:** none provided in SOURCE CONTEXT.
- **Golden Repo files used:**
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (monolith context and decisions)
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (draft status of governance and delivery content)