# Issue #20 — [AGENT SYNC] BNN multi-agent coordination ledger — 2026-10-29

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/20  
**Role:** Canonical coordination / evidence ledger for Issue #30 (architecture audit)  
**Related:** Issue #25 (canonical rule index), Issue #30 (architecture audit)

## What needs to be resolved

Issue #20 owns cross-workstream coordination and evidence chronology. It is the ledger that Issue #30 (audit findings) and Issue #25 (rules) reference.

### Responsibilities
- Maintain evidence chronology across audit, verification, remediation, and acceptance lanes.
- Record trigger, owner, exact base SHA, file allowlist, acceptance evidence, and stop condition for each work item.
- Serve as the coordination point where Issue #30 and Issue #25 intersect.
- Preserve historical comments; do not flatten separate evidence states into one generic summary.

## Acceptance criteria

- Coordination ledger is current and reflects all active workstreams.
- Evidence entries are labeled VERIFIED / OBSERVED / INFERRED / UNKNOWN / NOT RUN / NOT AUTHORIZED.
- No implementation, merge, or closure occurs without required explicit authorization recorded in the ledger.

## Constraints

- Issue #25 (canonical rule index) is mandatory for every update and handoff.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.
- Evidence → Mathematical Analysis → Derived Evidence ≠ Authorization.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/20

## Evidence record

- Record all coordination entries with exact SHAs, gates, links, and auditability.