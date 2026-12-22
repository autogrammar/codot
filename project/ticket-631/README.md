# Ticket 631: Apply automated dependency updates for pyyaml 6.0.5 and passlib 1.9.6 (STARTER-015)

- **ID**: ticket-631
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-22

## Goal and scope

Reconcile automated Dependabot updates for `autogrammar/codot` under Planfile ticket `STARTER-015` after settling merged `ticket-629` (`interfaces` workstream):

- Bump `pyyaml` from `6.0.3` to `6.0.5` (supersedes Dependabot PR `#41`).
- Bump `passlib[bcrypt]` from `1.7.4` to `1.9.6` (supersedes Dependabot PR `#42`).

## Acceptance criteria

- [x] AC-01: Update `api/requirements.txt` to `pyyaml==6.0.5` (`#41`) and `passlib[bcrypt]==1.9.6` (`#42`).
- [x] AC-02: API policy/protocol tests (Python 3.10/3.12) and governance checks pass.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.

<!-- ticket-radar:start -->
## Ticket Radar

Initial planned-scope estimate; advisory only, not execution or merge approval.

| Measure | Initial assessment |
| --- | --- |
| Impact score | 56/100 |
| Complexity | M |
| Estimated effort | 59 min |
| Planning budget | 30 min |
| Split recommended | yes |

Diagnostics: RADAR-ACCEPTANCE-MISSING, RADAR-BUDGET-EXCEEDED.
<!-- ticket-radar:end -->
