# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As an admin, I want to set the days-until-empty threshold for Branch Cash Level Status with a slider so that forecasting flags devices appropriately (Feature 10726; US AF-113)

## Functional Acceptance Criteria

- [ ] [R1] An admin can open the Branch Cash Level Status settings and see a slider control for the days-until-empty threshold (AF-113 AC1)
- [ ] [R2] The slider minimum is 1 and the maximum is 10 (AF-113 AC2)
- [ ] [R3] The admin can select any whole value from 1 to 10 and save it (AF-113 AC3)
- [ ] [R4] The system rejects a threshold value below 1 or above 10 on save, and the previously saved value stays unchanged (AF-113 AC4)
- [ ] [R5] After saving, Branch Cash Level Status flags devices using the saved days-until-empty threshold (AF-113 AC5)
- [ ] [R6] When the admin reopens the settings, the saved threshold value is shown on the slider (AF-113 AC6)
- [ ] [R7] The bill acceptor days-until-full threshold and ATM Cash Level Status flagging are not changed by this feature (Out of Scope)

## UI Acceptance Criteria

- [ ] [R8] The slider appears only within the Branch Cash Level Status settings in the Admin section/Settings
- [ ] [R9] The slider displays its current value and the 1 to 10 day range so the admin can see what is being set
- [ ] [R10] A rejected out-of-range value is communicated to the admin with an error message that says how to fix it, following the Prism sentence-case and "errors say how to fix it" conventions
- [ ] [R11] UI text (label, button, messages) uses sentence case without trailing colons or terminal periods on labels, per `global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R12] The slider and its label are keyboard operable and have an accessible name, using the existing Prism component and local UI conventions (see Open Question OQ-1 on whether a Prism slider component exists)
- [ ] [R13] The Settings UI is reachable only by Admin; User and Service Provider roles cannot see or open it (`personas-and-roles.md`)

## API and Integration Acceptance Criteria

- [ ] [R14] Reading the current threshold and saving a new threshold are available to the Settings UI through the product's existing settings/configuration mechanism, with threshold input and output as a whole number from 1 to 10 (see Open Question OQ-2 on the exact endpoint and contract)
- [ ] [R15] The save operation validates the range (1 to 10, whole number) server-side and returns a clear validation error for out-of-range or non-integer input
- [ ] [R16] The save operation is permitted for the Admin role only; non-admin callers are refused
- [ ] [R17] Settings are stored through the configuration shape defined in the config schema (`schemas/config/product.v1.json`) and the configuration interface (`ConfigSource`), not in an ad hoc store (`architecture-overview.md` decision D; `code-repo-baseline.md`)
- [ ] [R18] Existing API contracts remain backward-compatible; no breaking change is introduced

## Business Logic and Data Acceptance Criteria

- [ ] [R19] The days-until-empty threshold is a single configurable setting for Branch Cash Level Status with a whole-number value constrained to 1 to 10 (AF-113)
- [ ] [R20] The default value for the setting matches the value in `default-threshold-settings.md`; it is used when no admin has saved a value (see Open Question OQ-3)
- [ ] [R21] The saved value is the threshold used by cash forecasting when flagging devices for Branch Cash Level Status (AF-113 AC5; `business-rules.md` flagging rules)
- [ ] [R22] A saved change takes effect for flagging without requiring a code change or redeploy; flagging reflects the new value once the dependent refresh completes (P11 in `architecture-overview.md`: configuration changes refresh derived values)
- [ ] [R23] Changing the threshold does not alter ATM Cash Level Status flagging or the bill acceptor days-until-full threshold
- [ ] [R24] The setting is versioned with the Platform Config Service per P8, so the prior value is retained in history
- [ ] [R25] Concurrent or repeated saves resolve to the last saved value without partial state

## Non-Functional Acceptance Criteria

- [ ] [R26] Threshold changes are audited with actor and before/after values (`CONFIG_CHANGED` in `audit-and-security.md`), and an audit row is written in the same transaction as the change
- [ ] [R27] Admin-only authorization is enforced server-side, not only by hiding the UI (`personas-and-roles.md`, `audit-and-security.md`)
- [ ] [R28] Application logs record the KBOP user id and correlation id only, never email or tokens (`audit-and-security.md`)
- [ ] [R29] Golden Repo terminology is used consistently: "Branch Cash Level Status", "days-until-empty", "threshold", "Admin", "Settings" (`glossary.md`, `business-rules.md`)
- [ ] [R30] The implementation does not introduce an unrelated domain (no vault, drawer, Check21, or R2/R3 forecasting behavior)
- [ ] [R31] Tests or verification steps cover the highest-risk behavior: boundary values 1 and 10, rejected values 0, 11 and non-integers, admin-only access, persistence across reopen, and that flagging uses the saved value

## Traceability

- [ ] [R32] Every implemented change maps back to specs.md Functional Requirements, Acceptance Scenarios, or Traceability Matrix entries, citing US AF-113
- [ ] [R33] Every non-blocking Open Question that was implemented has a recorded decision plus one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R34] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R35] Source References cite the Golden Repo files actually used: `default-threshold-settings.md`, `business-rules.md`, `personas-and-roles.md`, `glossary.md`, `architecture-overview.md`, `audit-and-security.md`, `prism-naming-and-casing.md`, `scope-and-boundaries.md`, `assumptions-dependencies-open-questions.md`

## Open Questions (must not be implemented as assumptions)

- [R36] OQ-1: Whether the Prism design system provides a slider component to use here is not stated in the source. Resolve before choosing the control; do not invent a custom control.
- [R37] OQ-2: The exact settings endpoint, request/response schema, and storage key for this threshold are not stated in the source. Mark as Validate against the `ci-service` API contract and `schemas/config/product.v1.json`.
- [R38] OQ-3: The default days-until-empty value is defined in `default-threshold-settings.md`, whose content was not included in this context. Confirm the value there; do not guess it.
- [R39] OQ-4: The Settings route and the Branch Cash Level Status settings location are not stated in the source (Settings has no route in the Golden Repo, see OQ-004 in `assumptions-dependencies-open-questions.md`).

## Assumptions

- [R40] (none)

## Notes

- [R41] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R42] Mark an item complete only after verifying actual implementation code and behavior.