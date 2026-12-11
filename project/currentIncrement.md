# Current Development Increment

## Increment

0.11 — Backlog planning (`0.11a1`)

## Status

InProgress

## Outcome

Define and sequence the 0.11 delivery backlog after 0.10 closeout, with the
branch now at version `0.11a1` and requirement records ready for implementation.

## Objective

Start 0.11 with a prioritised, implementation-ready backlog focused on
repository portfolio UX, list-editing standards, managed-content parity, and
runtime/onboarding consistency refinements identified during alignment review.

## Planned 0.11 backlog

- [025](requirements/features/025-repositoryPortfolioBoard.md): repository
  portfolio board (`myProjects`) above per-repository requirement boards.
- [027](requirements/features/027-listEditingInteractionStandard.md): list/table
  editing interaction standard and enforceable checks.
- [031](requirements/features/031-installedManagedContentParity.md): installed
  wheel managed-content parity across update/check and sync/update paths.
- [032](requirements/features/032-environmentPythonPinPreservation.md): preserve
  stricter project Python pins during managed environment merge.
- [033](requirements/features/033-obsoleteLinterCopyEnforcement.md): enforce
  convergence away from obsolete local linter wrappers/copies.
- [034](requirements/features/034-roleAwareOnboardingContextSeeding.md): align
  migrate/update role detection and onboarding context seeding.
- [035](requirements/features/035-projectNeutralReleaseGuidance.md): deploy
  project-neutral managed release guidance for consumer repositories.
- [036](requirements/features/036-checkAlignedSetupReminders.md): align update
  setup reminders with `DOC-003` check conditions.
- [037](requirements/features/037-standaloneBashLogUtilsSourcing.md): define
  reliable standalone Bash `logUtils.sh` sourcing and fail-fast behaviour.

## Ordering proposal

1. [031](requirements/features/031-installedManagedContentParity.md)
2. [033](requirements/features/033-obsoleteLinterCopyEnforcement.md)
3. [034](requirements/features/034-roleAwareOnboardingContextSeeding.md)
4. [032](requirements/features/032-environmentPythonPinPreservation.md)
5. [036](requirements/features/036-checkAlignedSetupReminders.md)
6. [035](requirements/features/035-projectNeutralReleaseGuidance.md)
7. [037](requirements/features/037-standaloneBashLogUtilsSourcing.md)
8. [025](requirements/features/025-repositoryPortfolioBoard.md)
9. [027](requirements/features/027-listEditingInteractionStandard.md)

## Notes

Backlog items 031-036 are derived from the OMPR 0.10 alignment review in
`organiseMyConda/project/reviews/2026-11-25-ompr010Alignment.md`.

## HWFC consumer-project feedback (2026-12-11)

Source: [hwfcWebsite release/0.7](https://github.com/Glawster/hwfcWebsite/tree/release/0.7), particularly its project-specific instructions and current increment. Shared agent instructions already match 0.11a1; do not copy consumer-specific configuration back into the master.

Extend the 0.11 backlog with the following acceptance work:

- REQ-035: verify alpha allocation against branches and tags; document integrating production hotfixes into the active release branch without modifying production to resolve conflicts. Record operational migration steps, including scheduled commands affected by CLI flag changes.
- REQ-034: preserve project-specific verification, hosting and layout guidance during onboarding; allow narrowly scoped legacy naming exceptions for persisted schemas and identifiers, with a linked migration requirement and no piecemeal breaking renames.
- Shared standards follow-up: apply dry-run-by-default and `--confirm` / `-y` to mutating CLI commands regardless of implementation language; test refusal of obsolete flags and document scheduler changes. Distinguish read-only commands.
- Shared requirements and testing follow-up: reconcile superseded scope and dependencies, distinguish baseline failures from regressions, record automated versus staging acceptance separately, and explicitly gate sensitive changes on security/privacy verification (including exclusion of credential or token-bearing messages from diagnostic copies).

These are planned improvements, not evidence of implementation or passing tests. Preserve the existing 0.11 ordering and evaluate the shared-standard follow-ups alongside managed-content parity before publishing updated consumer guidance.
