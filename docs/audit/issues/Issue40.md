# Issue #40 — Review: nanolm-training-upgrade PR (feature/nanolm-training-upgrade)

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/40  
**Issue #40 correction comment:** https://github.com/vitrixLab/bnn/issues/40#issuecomment-6828090894  
**Last updated:** 2026-11-29 (per GitHub event #7253159782)  
**Related issues:** #30 (architecture audit), #25 (canonical rule index), #20 (coordination ledger), #21 / PR #15 (rounding gate)  
**Related PRs:** None returned by GitHub with `feature/nanolm-training-upgrade` as head branch

## Historical checklist (from issue body, labeled as original proposal)

The issue body describes a PR to upgrade nanoLM from ~14K to ~810K parameters (Hyperion v1.0), with:
- Architecture: n_embd 16→128, n_head 4→8, n_layer 4→6, block_size 55→128, vocab_size 65→256, params ~14K→~810K
- Training stability: gradient clipping, weight clipping, NaN early exit
- Backward compatibility with original CLI defaults
- Documentation: `Hyperion_v1.0_model.md`, CI workflow, 6 sandbox tests
- Empirical data rule: `data_bytes ≈ params × 60`
- Recommendations: merge to main, update README, add data-size warning, consider LR scheduling, programmatic API

All acceptance criteria in the issue body are checked as complete, but this reflects the original proposal state, not the current branch state.

## Verified branch findings (at cc138db, per architecture audit at b2828db)

The `feature/nanolm-training-upgrade` branch is at commit `cc138db`. Per the system architecture audit recorded in PR #41 (docs/audit/system-architecture-audit-2026-11-29.md at merge commit b2828db):

- CLI defaults produced **1,207,936 trainable parameters** on the tracked 1 MiB corpus (not ~810K)
- Adam already used a **learning-rate schedule** (LR scheduling is not outstanding)
- The `data_bytes ≈ params × 60` rule is explicitly qualified as **unvalidated**, not empirical
- Six nanoLM findings documented in the cc138db audit (these use cc138db-specific finding IDs, not Issue #30's N-01–N-06 register IDs), none remediated by PR #41. The sixth cc138db finding concerns numerical cancellation in the quantization kernels (INT4/INT8/BIN1 return NaN on exact-cancellation inputs).

Source: https://github.com/vitrixLab/bnn/blob/b2828db52ef6775e72ce5c4db64a3e3d8474fd38/docs/audit/system-architecture-audit-2026-11-29.md

## Disposition

- Keep the historical checklist labeled as the original proposal.
- Give the verified branch findings (1,207,936 params, LR schedule present, data-size rule unvalidated) their own disposition separate from the historical checklist.
- Issue #40 remains open; no PR with `feature/nanolm-training-upgrade` as head branch was returned by GitHub.
- The W1 fix at `ccbb6ac` preserves NUL bytes when loading a vocabulary on `fix/nanolm-token-safety`. The training branch at `cc138db` still stops at NUL. Checkpoint recovery and verification of corpus identity on that branch remain open. [W1 fix](https://github.com/vitrixLab/bnn/commit/ccbb6acb2aeb8421e5784f7a0ce6ffd3c707e892) · [Training-branch vocabulary reader](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L875-L881) · [Issue #40 checkpoint evidence](https://github.com/vitrixLab/bnn/issues/40#issuecomment-7253159782)

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/40
- Correction comment: https://github.com/vitrixLab/bnn/issues/40#issuecomment-6828090894
- Audit at b2828db: https://github.com/vitrixLab/bnn/blob/b2828db52ef6775e72ce5c4db64a3e3d8474fd38/docs/audit/system-architecture-audit-2026-11-29.md

## Evidence record

- Record review decisions and any follow-up work items with exact SHAs.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.
