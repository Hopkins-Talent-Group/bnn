# Issue #27 — Plan super-distilled dataset and train 14K nanoLM; project nanoLM → SLM → MLM → LLM

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/27  
**Issue #27 baseline comment:** https://github.com/vitrixLab/bnn/issues/27#issuecomment-6584237206  
**Related issues:** #30 (architecture audit nanoLM workstream), #40 (nanolm-training-upgrade review), #25 (canonical rule index), #20 (coordination ledger)

## Disposition

Issue #27 already records:
- The 14K baseline (verified at 14,208 parameters with vocabulary size 65, per linked review comment)
- That larger tiers (SLM, MLM, LLM) are deferred

This is not an item needing scope clarification — its disposition is recorded above. Dependencies (#27's pinned vocabulary, held-out evaluation, run logging) await an owner decision on three open questions and authorization for one scoped prerequisite PR.

## Dependencies (from issue #35 prerequisites)

- #27's pinned vocabulary
- Held-out evaluation
- Run logging

These must be in place before advancing to larger tiers.

## Acceptance criteria

- 14K baseline confirmed.
- Pinned vocabulary, held-out evaluation, and run logging established.
- Projection path milestones (nanoLM → SLM → MLM → LLM) defined only after dependencies resolved.

## Constraints

- Per Issue #40: the tracked 1 MiB corpus was used in the branch audit (not a 2,240-byte default); the `data_bytes ≈ params × 60` rule is explicitly qualified as **unvalidated**, not empirical.
- Per Issue #30: nanoLM findings (N-01–N-06) must be reconciled against exact current source.
- Per Issue #25: no implementation or merge without explicit authorization.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/27
- Baseline comment: https://github.com/vitrixLab/bnn/issues/27#issuecomment-6584237206

## Evidence record

- Record baseline confirmation, dependency status, and projection milestones.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.