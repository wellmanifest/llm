# Ticket 022: Close landed tickets that block CI and run the tool tests in make check

- **ID**: ticket-022
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-24

## Goal and scope

Scope task `wellmanifest/llm/existing-015-017-reconcile`. Tickets 015 and 017 both adopt a release of
new-project and both landed, but stayed `IN_PROGRESS`. The gate counts them as two active adoptions, so
CI of every pull request fails with `GOV-SYNC-001`, as in PR #28. Close them and the other landed tickets
014, 016, 018 and 021, keeping their text. CI also never ran the tool tests; `make check` now does.

## Acceptance criteria

- [x] AC-01: The gate passes with `--actor ci` and with an explicit base after a change.
- [x] AC-02: The adoption in force is new-project 0.20.168 from ticket-017; no pin changes.
- [x] AC-03: `make check` runs the conformance check and both test suites.
- [ ] AC-04: The Windows job passes in CI.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.

<!-- ticket-radar:start -->
## Ticket Radar

Initial planned-scope estimate; advisory only, not execution or merge approval.

| Measure | Initial assessment |
| --- | --- |
| Impact score | 52/100 |
| Complexity | M |
| Estimated effort | 58 min |
| Planning budget | 30 min |
| Split recommended | yes |

Diagnostics: RADAR-ACCEPTANCE-MISSING, RADAR-BUDGET-EXCEEDED.
<!-- ticket-radar:end -->
