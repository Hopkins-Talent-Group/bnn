# Prioritized Remediation Plan — Open Issues and Pull Requests

**Repository:** vitrixLab/bnn  
**Date:** 2026-11-29  
**Original inventory:** 15 open issues and 9 open pull requests (24 audit files). Two follow-up PRs carry the audit and W1 fix. [Audit PR #42](https://github.com/vitrixLab/bnn/pull/42) · [PR #43](https://github.com/vitrixLab/bnn/pull/43)

**Source:** `docs/audit/issues/*.md` and `docs/audit/pr/*.md`

## Remediation status on 29 November 2026

- **P0 · Issue #21 / PR #15 remains on hold.** PR #15 is still at `1c1f858`. Resume when Cline submits a pre-edit report or the user reports a new PR #15 commit. Then review the rounding evidence for the actual candidate SHA. PR #43’s description still incorrectly claims its nanoLM checks satisfy T9. Correcting that description awaits owner approval. [Issue #22 hold](https://github.com/vitrixLab/bnn/issues/22#issuecomment-6737471813) · [Rounding PR #15](https://github.com/vitrixLab/bnn/pull/15) · [PR #43 description](https://github.com/vitrixLab/bnn/pull/43)
- **P1 · Issue #30, W1.** PR #43 targets `main` at `b2828db`. At `ccbb6ac` nanoLM validated token bounds and vocabulary size, but `gen` truncated output at the first NUL. The follow-up at `50d756c` emits all generated tokens. Independent review is pending. [PR #43](https://github.com/vitrixLab/bnn/pull/43) · [CLI fix and regression test](https://github.com/vitrixLab/bnn/commit/50d756cb0d1c260c5ac00601064e803fae4c28a5)
- **W1 verification at `50d756c`.** All 14 pull-request jobs and all 14 push jobs passed. The Release CLI emitted three NUL bytes and a trailing newline in the single-token test. The ASCII control matched the previous output byte for byte. Locally, all six harness cases passed with GCC, Clang, and GCC UBSan. [Hosted six-test sandbox](https://github.com/vitrixLab/bnn/actions/runs/46267777604/job/141361560441) · [PR checks](https://github.com/vitrixLab/bnn/pull/43/checks)
- **Initial W1 verification at `ccbb6ac`.** Hosted nanoLM CI built with ASan/UBSan on Linux. A separate GCC sandbox job ran all six tests. Locally, the Release build succeeded, all six tests passed with Clang and with GCC UBSan, and a two-step CLI run produced byte-identical weights, vocabulary, and greedy output compared with the base. Local ASan could not initialize. The separate `nanolm_no_args` CTest expects exit 0, while the base and candidate both return 1. [Fix commit](https://github.com/vitrixLab/bnn/commit/ccbb6acb2aeb8421e5784f7a0ce6ffd3c707e892) · [nanoLM CI](https://github.com/vitrixLab/bnn/actions/runs/46248604846) · [C++ engineering CI](https://github.com/vitrixLab/bnn/actions/runs/46248604803) · [Quantization CI](https://github.com/vitrixLab/bnn/actions/runs/46248604891) · [Benchmark evidence CI](https://github.com/vitrixLab/bnn/actions/runs/46248604837) · [Hosted sanitizer build](https://github.com/vitrixLab/bnn/actions/runs/46248604846/job/141301383648) · [Hosted sandbox tests](https://github.com/vitrixLab/bnn/actions/runs/46248604846/job/141301383460)

---

## 1. Priority Ranking

| Rank | Item | Type | Why this priority | Blocking / Blocked by | First action |
|------|------|------|-------------------|----------------------|--------------|
| **P0** | Issue #21 / PR #15 — INT4/INT8 rounding gate | Issue + PR | **T9 evidence gate.** Separate acceptance gate; unrelated green CI does not satisfy it. | Blocked by Issue #22 (resume triggers). | Wait for Issue #22 trigger; then capture candidate's actual head and review evidence for that SHA. Three recorded workflow results apply to 1c1f858. |
| **P0** | Issue #22 — PR #15 coordination | Issue | Gates resumption of PR #15. Two triggers defined: Cline pre-edit report OR user reports new PR #15 commit. | Blocks PR #15 rounding work. | Wait for trigger (a) or (b), then review rounding gate evidence. |
| **P1** | Issue #30 — Full system architecture audit | Issue | W1 addresses token-ID bounds and tokenizer/model vocabulary size for N-04/N-06. | Independent review of PR #43 is pending. | Review the bounds, vocabulary checks, and CLI regression at `50d756c` before a merge decision. [Issue #30 remediation record](issues/Issue30.md#w1-remediation-status) |
| **P1** | Issue #40 — nanoLM training upgrade review | Issue | Review of `feature/nanolm-training-upgrade` at cc138db. Verified 1,207,936 params (not ~810K); LR schedule already present; data-size rule unvalidated. | No PR with this branch head returned by GitHub — nothing to merge or close. | Owner disposition using current open findings: checkpoint recovery and corpus identity. |
| **P1** | Issue #27 — nanoLM baseline and training plan | Issue | Baseline verified (14,208 params, vocab 65). Owner must decide three open questions and authorize one scoped prerequisite PR. | Dependencies await owner decision. | Owner decision on the three open questions; authorize one scoped prerequisite PR. |
| **P2** | PR #12 — Benchmark evidence validator contract | PR | Both PR workflows passed at `29f1d2d`. | Conflicts with `main`. PR #13 targets this branch. | Keep #12 open during #13 review. Obtain independent review and an owner decision on the conflict. [PR #12](https://github.com/vitrixLab/bnn/pull/12) |
| **P2** | PR #13 — Harden benchmark provenance validation | PR | Draft at `156d586`. Both PR workflows passed. | GitHub reports it can merge into #12 at `29f1d2d`. Only author comments are recorded as reviews. | Have a separate-account reviewer check the benchmark artifact and validator logs against #12’s findings. [Benchmark evidence](https://github.com/vitrixLab/bnn/actions/runs/40704297792) · [C++ engineering CI](https://github.com/vitrixLab/bnn/actions/runs/40704297744) |
| **P2** | PR #8 — Record truthful benchmark provenance | PR | Protected PR and T1 artifacts. The benchmark evidence workflow passed at `22614ff`. | Conflicts with `main`. The cross-platform acceptance criterion still lacks evidence on this head. | Preserve #8 and its raw samples while the owner considers the separate Issue #26 patch. [PR #8 audit](pr/PR8.md) · [Benchmark evidence](https://github.com/vitrixLab/bnn/actions/runs/40672106513) |
| **P2** | Issue #26 — Supplied benchmark/CLI patch | Issue | HOLD / NOT INTEGRATED. Conflicts with PR #8 ("No Python source files"). Omits raw_samples_ns work. | Verify canonical main; preserve raw_samples_ns; leave PR #8 untouched. Exact-base ZIP belongs to separate consolidation (Issue #30, caec95f). | Resolve conflicts through explicit scope decision; do not apply wholesale. |
| **P3** | PR #33 — Citation audit PR | PR | DRAFT. Head SHA 1a5b50db1b7b82e3e7bcb04f55b0ce6a493f4fc3. Full base already recorded as 4628303831a1233aee5a81db8614ddb73633a6b0. | Related issue is #28, whose next action is to review PR #33 and update its research summary if accepted. | Review PR #33's citations and claims; label unverifiable claims; update research summary if accepted and merged. |
| **P3** | Issue #35 — Rule-generalization probes (Algebraic Mind) | Issue | Depends on Issue #27's pinned vocabulary, held-out evaluation, run logging. | Authorizing one #27 prerequisite PR does not deliver all three prerequisites for #35. | Wait for Issue #27 prerequisites; then design probes for BIN1 nanoLM. |
| **P3** | PR #37 — Qualify nanoLM research claims | PR | DRAFT. Head SHA 7588136fd42697511ec96c1a536a971259f9a190. | Depends on Issue #40 context. | Evidence-only documentation update; separate human reviewer. |
| **P3** | Issue #36 — Publish preliminary report | Issue | Three acceptance criteria: publish Markdown on main, front matter with source + preliminary status, match published text. | Source is Academia.edu paper (not FULL_SWING_REPORT.md). | Publish Markdown on main; verify text matches source. |
| **P3** | Issue #31 — BIN1 bit-balance/entropy diagnostics | Issue | Completed review with parity checks and C++17/MSVC failures. | Reconcile review outcomes. | Record parity results; disposition C++17/MSVC failures. |
| **P3** | PR #16 — Cline surgical intelligence rules | PR | Repository-specific Cline instructions. | Coordinate through Issue #20. | Both CI workflows pass; separate human reviewer. |
| **P3** | PR #17 — Clarify quantization equations | PR | DRAFT. Head SHA 2bd9f57. | Preserve PR #15 / Issue #21 as separate acceptance gate. | Correct README INT4/INT8 equations; no end-to-end INT4/BIN1 claims. |
| **P3** | PR #39 — VITRIX-GDPx proposal | PR | Head SHA 3ea91af. | Audit GDPx/GDPval against first-party sources. | Separate verified facts from unverifiable claims. |
| **P3** | Issue #28 — AI efficiency research distillation | Issue | Review PR #33's citations and claims; if accepted and merged, update Issue #28's research summary and reading priorities. | The research summary update awaits review, acceptance, and merge of PR #33. | Review PR #33; update research summary and reading priorities if accepted and merged. |
| **P3** | Issue #29 — Unique Games Conjecture assessment | Issue | Research applicability to BNN verification/quantization. | Specification-only unless tested. | Literature review; applicability assessment. |
| **P4** | Issue #20 — Coordination ledger | Issue | Canonical coordination/evidence ledger. | Referenced by Issue #30 and Issue #25. | Keep ledger current; record trigger/owner/SHA/allowlist/evidence/stop per item. |
| **P4** | Issue #25 — Canonical rule index | Issue | Mandatory rules for every update/handoff. | Applies to all 24 items. | Keep rule index current; enforce required update format. |
| **P4** | Issue #24 — PR #23 review directive | Issue | Records review gates for PR #23 (closed unmerged). | PR #23 disposition: closed unmerged; do not resurrect. | Record closure disposition; no action needed beyond record-keeping. |
| **P4** | Issue #32 — AGY-CLI governance charter | Issue | Governance charter, permission matrix, acceptance tests; owner ratification pending. | Owner ratification pending before implementation. | Complete owner ratification; record charter/matrix/tests. |

---

## 2. Dependency Chain

```
Issue #22 (resume triggers)
    └── gates ──► Issue #21 / PR #15 (rounding gate, T9 evidence gate)
                          └── separate acceptance gate (does not block W2 entirely)

Issue #27 (baseline verified)
    └── owner decision: 3 open questions + authorize 1 scoped PR
                          └── prerequisite candidates for Issue #35 (not all three delivered by one PR)

Issue #30 (master audit)
    └── select one bounded work item per protocol
                          └── W1 (N-04/N-06 at caec95f; PR #43 at 50d756c awaiting independent review)
                          └── W5 (nanoLM checkpoint portability: N-01 at caec95f)
                          └── cc138db branch audit: failed state-file write can replace previous weights
                          └── W3 (benchmark evidence contract) — coordinates, does not hard-block

Issue #40 (nanoLM upgrade review)
    └── open findings: checkpoint recovery and corpus identity (no PR to merge or close)

PR #8 / PR #12 / PR #13 / Issue #26
    └── coordinate; PR #13 targets #12's branch (#12 stays open)
    └── Issue #26: verify canonical main, preserve raw_samples_ns, leave PR #8 untouched
```

---

## 3. Recommended Execution Order

### Phase 1 — Unblock the T9 evidence gate (P0)

1. **Wait for Issue #22 trigger** — Cline pre-edit report OR user reports new PR #15 commit.
2. **After trigger, capture the candidate's actual head SHA** — do not assume 1c1f858. The three recorded workflow results apply to 1c1f858 only.
3. **Review rounding gate evidence for that specific SHA** — the gate stays on hold until evidence is reviewed.
4. **While rounding is on hold, proceed to step 5.** The 28 successful checks on PR #43 belong to Issue #30’s nanoLM work. The rounding decision requires PR #15 evidence.

### Phase 2 — Architecture audit and nanoLM disposition (P1)

5. **Next action — independent review of PR #43 at `50d756c`.** Review token bounds and vocabulary size against N-04/N-06. Check the CLI regression with seed `p` and three greedy tokens from a NUL-only vocabulary. After the load diagnostic, `ccbb6ac` emitted `70 0a` and `50d756c` emitted `70 00 00 00 0a`. The ASCII control matched byte for byte. Existing checkpoints store only vocabulary size, so an equal-size alphabet substitution remains undetectable. Record the review against this commit before the owner decides whether to merge. [Issue #30 finding register](https://github.com/vitrixLab/bnn/issues/30#issuecomment-6683004590) · [Regression and CI evidence](issues/Issue30.md#w1-remediation-status)
   - W5 checkpoint portability (N-01) remains open on the `caec95f` register. The `cc138db` training-branch audit separately recommends preserving the last recoverable checkpoint after a failed save. [Training-branch audit](system-architecture-audit-2026-11-29.md#findings)
6. **Issue #40 disposition** — No PR exists with `feature/nanolm-training-upgrade` as head, so there is nothing to merge or close. Use the current open findings: checkpoint recovery and corpus identity. Learning-rate scheduling is already implemented on the branch; do not list it as outstanding.
7. **Issue #27 owner decision** — Select the pilot task and domain, approve teacher models and source datasets, and confirm hardware and wall-clock budget. Then authorize one scoped prerequisite PR. Issue #35 also needs the other prerequisites. [Issue #27 decision record](https://github.com/vitrixLab/bnn/issues/27#issuecomment-6584237206)

### Phase 3 — Benchmark evidence provenance (P2)

8. **Review draft PR #13 against PR #12’s branch.** Keep #12 open while a separate-account reviewer checks whether #13 addresses its findings. PR #12 also needs independent review. With `main` at `b2828db`, GitHub reports conflicts for #8 and #12. If the owner authorizes resolving #12’s conflict, rerun its benchmark and C++ engineering workflows on the resulting head. The existing passing runs cover `29f1d2d`. Keep protected PR #8 and its T1 artifacts intact. [PR #13](https://github.com/vitrixLab/bnn/pull/13) · [PR #12 benchmark evidence](https://github.com/vitrixLab/bnn/actions/runs/40698267049) · [PR #12 C++ engineering CI](https://github.com/vitrixLab/bnn/actions/runs/40698268474)
9. **Resolve Issue #26 conflict** with PR #8 (no Python source files; raw_samples_ns omission). Verify canonical main, preserve raw_samples_ns, leave PR #8 untouched. The exact-base ZIP belongs to a separate consolidation effort (Issue #30 names caec95f); do not apply it to Issue #26.

### Phase 4 — Remaining items (P3–P4)

10. **Issue #28 / PR #33** — PR #33's next action: Issue #28 reviews PR #33's citations and claims, then updates the research summary if accepted and merged.
11. **Issue #36** — Publish preliminary report Markdown on main with front matter.
12. **All P3/P4 items** — Process in any order, respecting Issue #25 canonical rule index.

---

## 4. Items Requiring Owner Decision

| Item | Decision needed | Source |
|------|----------------|--------|
| Issue #27 | Three open questions + authorize one scoped prerequisite PR | https://github.com/vitrixLab/bnn/issues/27#issuecomment-6584237206 |
| Issue #32 | Owner ratification of governance charter | https://github.com/vitrixLab/bnn/issues/32#issuecomment-6562805209 |
| Issue #40 | Disposition on checkpoint recovery and corpus identity (no PR to merge/close) | https://github.com/vitrixLab/bnn/issues/40#issuecomment-7253159782 |
| Issue #30 | Decide whether to merge W1 after independent review of PR #43 at `50d756c` | https://github.com/vitrixLab/bnn/issues/30#issuecomment-6683004590 |
| PR descriptions | Approve removing the incorrect T9 claim from #43 and restoring missing file names in #42 and #43. The rounding review still follows Issue #22. | [Audit PR #42](https://github.com/vitrixLab/bnn/pull/42) · [nanoLM PR #43](https://github.com/vitrixLab/bnn/pull/43) |
| Issue #28 | Review PR #33 and update research summary if accepted | https://github.com/vitrixLab/bnn/issues/28#issuecomment-6582114225 |

---

## 5. Items Currently Blocked / On Hold

| Item | Blocker | Condition to unblock |
|------|---------|---------------------|
| Issue #21 / PR #15 rounding gate | Awaiting Issue #22 trigger | Cline submits a pre-edit report or the user reports a new PR #15 commit. Review rounding evidence for that head. |
| Issue #30 / PR #43 merge decision | All 28 checks passed at `50d756c`. GitHub records no submitted review. | Independent review of that commit, followed by the owner's merge decision. |
| PR #12 integration into `main` | GitHub reports a merge conflict. Draft PR #13 targets #12's branch. | Keep #12 open for #13 review. A merge into `main` requires conflict resolution and separate-account review. |
| Issue #35 | Issue #27 prerequisites | Pinned vocabulary, held-out evaluation, run logging (one PR does not deliver all three) |
| Issue #26 integration | PR #8 conflict + canonical main verification | Explicit scope decision; preserve raw_samples_ns; leave PR #8 untouched |

---

## 6. Constraints (Issue #25 Canonical Rule Index)

- **Progress only / no waste** — report material state changes, evidence, blockers, one next action.
- **Evidence classification** — VERIFIED / OBSERVED / INFERRED / UNKNOWN / NOT RUN / NOT AUTHORIZED. Never upgrade without evidence.
- **Authorization** — no implementation, merge, close, rebase, force-push without explicit authorization.
- **Required update format** — `PROGRESS | EVIDENCE | BLOCKER | NEXT AUTHORIZED ACTION`.
- **Evidence → Mathematical Analysis → Derived Evidence ≠ Authorization.**
- **T9 evidence gate** — Issue #21 / PR #15 remains separate and task-specific; unrelated green CI does not satisfy it.

---

## 7. Traceability

All 24 audit files live in:
- `docs/audit/issues/IssueNN.md` (15 files)
- `docs/audit/pr/PRNN.md` (9 files)

Each file has a dedicated `Traceability` section linking to its own GitHub record.

**Review record:** `docs/audit/issue-pr-document-review-2026-11-29.md`

---

*End of prioritized remediation plan.*
