# Issue #25 — CANONICAL RULE INDEX — RIGID REFERENCES

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/25  
**Role:** Mandatory rule index for Issue #20 (coordination ledger) and Issue #30 (architecture audit)  
**Related:** All open issues and PRs

## What needs to be resolved

Issue #25 is the canonical rule index. It applies to every audit update, comment, handoff, and status change across the repository.

### Core rules
- **Progress only / no waste:** Report material state changes, evidence, blockers, and one next action; no repeated plans or filler.
- **Comment distillation:** Preserve each source comment's unique meaning, evidence, status, constraints, ownership, and uncertainty before condensing.
- **Ledger condenser:** Concise, information-bearing updates; preserve IDs, exact SHAs, gates, links, and auditability. Edit in place only when specifically authorized; otherwise append a distinct update.
- **Evidence first / classification:** Label verified, observed, inferred, unknown, not run, and not authorized accurately. Never upgrade a claim without evidence.
- **Scope / preservation:** One owner per action; preserve protected PRs, branches, artifacts, and task-specific file limits.
- **Authorization:** No implementation, PR/issue state change, merge, close, rebase, force-push, workflow mutation, deletion, or destructive sync without required explicit authorization.
- **Idle / wait and ownership handshake:** When no valid trigger exists, stop. Before work, establish trigger, owner, exact SHA, allowed scope, and acceptance gate.
- **T9 evidence gate:** Issue #21 / PR #15 remains separate and task-specific; unrelated green CI does not satisfy it.
- **Required update format:** `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.
- **Evidence → Mathematical Analysis → Derived Evidence ≠ Authorization.**

## Acceptance criteria

- Canonical rule index is current and referenced by all active workstreams.
- Every issue/PR update follows the required format.
- Evidence classifications are accurate and not upgraded without evidence.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/25

## Evidence record

- Record rule index version, last update, and all workstreams that reference it.