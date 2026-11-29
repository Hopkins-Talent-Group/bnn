# Issue #21 — DOC — Research and Close T9 INT4/INT8 Rounding Gaps

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/21  
**Related:** PR #15 (`fix/weight-loss-kernel-validation-clean`), Issue #30 (architecture audit quantization workstream W2)

## What needs to be resolved

This issue gates the INT4/INT8 rounding workstream. It remains separate and task-specific; unrelated green CI does not satisfy it.

### Scope
- Exact numerical semantics for INT4 and INT8 quantization kernels.
- Half-step / near-tie / boundary vector testing.
- Double-normalization and compiler parity checks.
- Preserve PR #15 / Issue #21 as its own acceptance gate.

## Acceptance criteria

- Quantization formulas mathematically tied to the stated rounding contract.
- Independent expected values for ties, signs, saturation, zero/near-zero scales, non-finite values, boundary magnitudes.
- PR #15 diff reconciled against QV-01–QV-8 supplemental checklist without duplicating existing tests.
- HOLD until separately satisfied; do not treat Issue #30 green CI as satisfying this gate.

## Constraints

- PR #23 (superseded quantization candidate, closed unmerged) must not be resurrected.
- Do not merge evidence across PR #15 and PR #23.
- Per Issue #30, T9 evidence gate: Issue #21 / PR #15 remains separate and task-specific.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/21
- PR #15: https://github.com/vitrixLab/bnn/pull/15

## Evidence record

- Record exact base SHA, file allowlist, reproduction commands, output, exit codes, CI URLs.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.