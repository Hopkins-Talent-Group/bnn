# Issue #26 — DOCC-26 — Claude follow-up patch: benchmark provenance and CLI validation

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/26  
**Related:** Issue #30 (architecture audit), PR #8, PR #12, PR #13

## What needs to be resolved

Issue #26 records a supplied benchmark/provenance patch that remains **HOLD / NOT INTEGRATED** pending resolution of recorded conflicts and complete validation.

### Key constraints
- Issue #26 conflicts with PR #8's preservation constraint ("No Python source files are added").
- The patch omits `raw_samples_ns` work that PR #8 preserves.
- Do not apply the patch wholesale.
- Resolve the conflict through a separate, explicit scope decision before proposing integration.
- No branch or PR is created by this audit issue.

## Acceptance criteria

- Recorded conflicts resolved through explicit scope decision.
- Complete validation performed (not just static review).
- If integrated, done through a separate PR with explicit authorization.

## Constraints

- HOLD / NOT INTEGRATED; do not apply wholesale.
- Do not touch PR #8 (protected).
- Per Issue #30, benchmark consolidation work item is blocked pending an exact-base ZIP checkout.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/26
- PR #8: https://github.com/vitrixLab/bnn/pull/8
- PR #12: https://github.com/vitrixLab/bnn/pull/12
- PR #13: https://github.com/vitrixLab/bnn/pull/13

## Evidence record

- Record conflict details, scope decision, and validation results.