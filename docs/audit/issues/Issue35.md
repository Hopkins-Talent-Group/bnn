# Issue #35 — Research plan: use "The Algebraic Mind" (Marcus, 2001) to design rule-generalization probes and binarization-aware fine-tuning for BIN1 nanoLM

**Status:** Open  
**GitHub issue:** https://github.com/vitrixLab/bnn/issues/35  
**Related:** #27 (14K baseline dependency), #30 (architecture audit), PR #39 (VITRIX-GDPx proposal), #25 (canonical rule index), #20 (coordination ledger)

## Dependencies

Issue #35 explicitly depends on:
- #27's pinned vocabulary
- Held-out evaluation
- Run logging

These must be in place before rule-generalization probes and binarization-aware fine-tuning can be designed for BIN1 nanoLM.

## Acceptance criteria

- #27 dependencies (pinned vocabulary, held-out evaluation, run logging) confirmed.
- Rule-generalization probes designed for BIN1 nanoLM.
- Binarization-aware fine-tuning approach designed for BIN1 nanoLM.
- nanoLM tier only.
- Research claims separated from implementation/runtime evidence.

## Constraints

- nanoLM tier only.
- Per Issue #25: canonical rule index applies; research claims distinct from implementation evidence.
- No unsupported performance or integration claims.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.

## Traceability

- GitHub issue: https://github.com/vitrixLab/bnn/issues/35
- Issue #27: https://github.com/vitrixLab/bnn/issues/27
- PR #39: https://github.com/vitrixLab/bnn/pull/39

## Evidence record

- Record dependency confirmation, probe designs, fine-tuning approach, and evidence classification.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.