# PR #8 — Record truthful benchmark provenance and raw timing samples

**Status:** Open  
**GitHub PR:** https://github.com/vitrixLab/bnn/pull/8  
**Branch:** `fix/benchmark-provenance-and-raw-samples` → base `main`  
**Head SHA:** 22614ff818e0a0dfb0a27032431c7ef8a1404481  
**Created:** 2026-10-28 · **Last updated:** 2026-11-01  
**Related issues:** #25 (canonical rule index), #30 (architecture audit), #20 (coordination ledger)  
**Related PRs:** #12, #13 (overlapping provenance workstream)

## What this PR does

Records truthful benchmark provenance and raw timing samples:

1. Remove hard-coded `b251258` benchmark revision; report exact CI checkout SHA when supplied, otherwise mark unknown.
2. Record source-dirty status, benchmark context, OS, compiler, build type, default iterations, CPU model, configured warning/build flags.
3. Preserve every measured nanosecond sample in JSON report, in addition to summary statistics.
4. Fail the benchmark process if JSON output cannot be opened or written.

## Evidence boundaries

- CI timings remain smoke-test evidence, not controlled performance claims.
- Source-dirty flag captured by CMake can become stale if source changes after configuration; CI configures immediately after checkout and supplies known clean checkout context.
- Local runs without explicit environment provenance are not certified as controlled-release measurements.

## Acceptance criteria

- No Python source files added (PR #8 preservation constraint).
- All cross-platform CI jobs pass before merge.
- JSON output contains provenance fields and raw timing samples.
- Benchmark fails non-zero on JSON write failure.
- Evidence clearly labeled: CI timings = smoke test, not controlled release measurement.

## Constraints

- PR #8 and T1 artifacts are protected: preserve untouched; no amend, rebase, merge, close, overwrite, or use as integration authority.
- Coordinate with Issue #20 and Issue #30.
- Overlaps with PR #12 and PR #13 (provenance workstream); #13 is stacked on #12.

## Traceability

- GitHub PR: https://github.com/vitrixLab/bnn/pull/8
- Commit: https://github.com/vitrixLab/bnn/commit/22614ff818e0a0dfb0a27032431c7ef8a1404481

## Evidence record

- Record exact base SHA, changed files, CI URLs, artifacts, exit codes.
- Required status format: `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.