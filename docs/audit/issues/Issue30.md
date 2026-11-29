# Issue #30 — FULL SYSTEM ARCHITECTURE AUDIT — Linux/Windows, Binary-Skill, Quantization, nanoLM & Evidence

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/30  
**Last updated:** 2026-11-29 (per GitHub event #7253157752)  
**Role:** Master architecture-audit dashboard  
**Related:** Issue #20 (coordination ledger), Issue #25 (canonical rule index), Issue #40 (nanolm-training-upgrade review), PR #41 (audit snapshot), PR #15 / Issue #21 (rounding gate)

## What needs to be resolved

Issue #30 is the master architecture-audit dashboard. It maintains five separate registers: audit findings, independent verification, remediation, evidence ledger, and acceptance/authorization.

### Latest indexed audit snapshot
- Comment #6683004590: latest substantive architecture audit snapshot at `caec95f`.
- Comment #6683570438: consolidated navigation index, PR/issue cross-references, benchmark checkout blocker, A–E classification boundary.
- Comment #6692947590: supplemental INT4/BIN1 verification checklist QV-01–QV-08 (NOT RUN).

### Canonical finding register (from comment #6683004590)
| Workstream | Finding IDs | Priority | Direction |
|---|---|---|---|
| Benchmark provenance/evidence | M-01, M-08, M-09, M-10 | P1 | Full 40-char source SHA, explicit dirty state, raw timing samples, structural JSON validation, reconcile historical evidence claims |
| Benchmark correctness/statistics | M-02, M-03 | P2 | Independent fixture-derived correctness oracles; nearest-rank p95 with varied sample-count tests |
| Binary-Skill CLI | M-04, M-07 | P2 | Verification wording, round-trip and negative-test coverage |
| Binary-Skill format/runtime | M-05, M-06, BS-01 | P2 | Portable format/ABI contract, bounds and malformed-input behavior |
| Quantization correctness | Q-01–Q-04 | P1/P2 | Exact numerical semantics, half-step/near-tie/boundary vectors, double-normalization, compiler parity |
| Quantization coverage | QV-01–QV-08 | Supplemental | BIN1 padding-bit invariance, zero-row confirmation, quantitative error reporting, NaN/Inf matrix, malformed structures, extreme finite values |
| nanoLM | N-01–N-06 | P1/P2 | Checkpoint portability, large-input conversion, token-ID bounds/vocabulary compatibility, CLI and tokenizer contracts |
| Architecture boundary | ARCH-01 | P1 | No verified quantized nanoLM inference integration; do not claim end-to-end INT4/BIN1 inference or speedup |
| Research specification | SPEC-01 | P2 | Miller–Rabin remains specification-only unless separately implemented and tested |
| Resolved item | N-02 | — | Generation-position defect recorded resolved; do not reopen without new exact-SHA evidence |

### Prioritized workstream sequence
1. W1 — nanoLM token safety: N-04/N-06
2. W2 — quantization numerical contract: Q-01–Q-04 (preserve PR #15 / Issue #21 as acceptance gate)
3. W3 — benchmark evidence contract: M-01/M-02/M-03/M-08/M-09/M-10 (coordinate #8/#12/#13/#26)
4. W4 — Binary-Skill format and CLI: M-04–M-07 and BS-01
5. W5 — nanoLM checkpoint portability: N-01
6. W6 — nanoLM training/CLI contracts: N-03/N-05
7. W7 — research specification reconciliation: SPEC-01
8. W8 — architecture boundary documentation: ARCH-01

## Acceptance criteria

- Each finding retains: unique ID, severity, component, exact file/function/line, full 40-char source SHA, evidence class, reproduction command, output, exit code, affected platform, independent reviewer, minimal remediation, regression test, CI URL, owner, status, next action.
- No unsupported PASS, security, performance, or integration claim.
- Each remediation proposal states trigger, owner, exact base SHA, file allowlist, finding IDs addressed/excluded, behavior change, tests, conflicts, stop condition, review gate, merge authorization.

## Constraints

- Issue #25 canonical rule index is mandatory for every update and handoff.
- PR #8 and T1 artifacts protected; PR #15 / Issue #21 separate gate; PR #23 superseded; Issue #26 HOLD.
- PR #37 is nanoLM research-correction reference; literature/research claims distinct from implementation.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.
- If no valid trigger exists, remain IDLE / WAIT.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/30
- PR #41: https://github.com/vitrixLab/bnn/pull/41
- PR #15: https://github.com/vitrixLab/bnn/pull/15

## Evidence record

- Record all finding dispositions, remediation proposals, and acceptance decisions with exact SHAs and CI URLs.