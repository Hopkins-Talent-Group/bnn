# Issue #22 — DOO

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/22  
**Related:** PR #15 (coordination roles), Issue #21 (rounding gate), Issue #25 (canonical rule index), Issue #20 (coordination ledger)

## Disposition

Issue #22 defines:
- The PR #15 coordination roles
- The two-file scope (INT4/INT8 rounding in `src/weight_loss.hpp` and `tests/weight_loss_test.cpp`)
- Required tests for the rounding gate

This is not an item needing scope clarification — its disposition is recorded above. Resuming work on PR #15 is triggered only when: (a) Cline submits a pre-edit report, or (b) the user reports a new PR #15 commit. The Issue #21 / PR #15 rounding gate remains on hold pending review of evidence for the specific commit.

## Acceptance criteria

- PR #15 rounding gate on hold pending evidence review for a specific commit.
- Coordination roles and two-file scope respected.
- Per Issue #25: no implementation or merge without explicit authorization.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/22
- PR #15: https://github.com/vitrixLab/bnn/pull/15
- Issue #21 gate disposition: https://github.com/vitrixLab/bnn/issues/21#issuecomment-6637362459
- Issue #21: https://github.com/vitrixLab/bnn/issues/21

## Evidence record

- Record Issue #21 / PR #15 satisfaction status.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.