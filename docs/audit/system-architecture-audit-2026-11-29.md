# BNN system architecture audit

**Audited revision** [`vitrixLab/bnn@cc138db`](https://github.com/vitrixLab/bnn/commit/cc138db4387fba331b167fa89b75feb3bb4cc480) on `feature/nanolm-training-upgrade`, 29 November 2026. Builds and checks ran locally on Linux with GCC 14.2 using tracked source and temporary output directories.

The first repair should make a checkpoint recoverable as a unit. On a small fixed corpus, six uninterrupted training steps and a two-step run resumed for four more produced byte-identical weights and optimizer/sampler state. When the second file could not be saved, the command returned an error after replacing the previous weights. Recoverability therefore depends on what happens between two file writes. [Checkpoint save sequence](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1596-L1600)

## Components and data flow

| Component | Inputs, computation, and outputs |
| --- | --- |
| NanoLM | Builds a byte-to-ID vocabulary from the corpus, samples token windows, and trains a causal FP32 Transformer with Adam. The CLI writes model weights (`BNNM`), optimizer and sampler state (`BNNS`), and a vocabulary file. Generation loads weights and a caller-supplied vocabulary. [Training](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1497-L1549) · [Generation entry point](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1647-L1662) |
| Quantization kernels | The header implements INT4, INT8, and BIN1 matrix-vector products. NanoLM uses its own FP32 matrix-vector implementation for attention and MLP projections. [Kernels](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/weight_loss.hpp) · [FP32 projections](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L335-L340) |
| Binary-Skill | A standalone compiler and reader store and query fixed-width records and a string pool. The CLI verifies record payloads and the whole-file digest. Its benchmark measures operations on that record store. [File format](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/binary-skill/binary_skill.hpp#L36-L63) · [Verification](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/binary-skill/main.cpp#L354-L390) · [Benchmark](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/binary-skill/benchmark.cpp#L94-L123) |

The default training command on the tracked 1 MiB corpus reported **1,207,936 trainable parameters**. It observed 93 distinct byte values and used 6 layers, 8 heads, embedding width 128, and context length 128. The count is `12 × 6 × 128² + (93 + 128) × 128`. The output projection shares the token embedding. The model guide’s roughly 810K example uses 4 layers and context length 64. [Parameter count](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L167-L194) · [CLI defaults](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1623-L1634) · [Model guide](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/Hyperion_v1.0_model.md#L97-L111)

## Findings

### High priority

1. **A failed save can replace the last usable checkpoint.** Weights and state are written directly to their final paths in sequence. In a temporary run, a failure opening the state destination left the model file containing the new weights. The reader checks matching dimensions and file sizes, which two different training steps can share. Write each snapshot into a new location and atomically switch a manifest to it after all files close successfully. Test that the previous snapshot still resumes after a failed write. [Weight writer](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L902-L916) · [State validation](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1142-L1160) · [Save order](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1596-L1599)
2. **Corpus and tokenizer identity are missing from the resume contract.** Reversing the corpus preserved its length and alphabet. Resume accepted it and the resulting weights diverged. In a separate run, a rejected resume replaced the working directory’s vocabulary from `abc` to `xy`. There is also a byte-format defect. A saved vocabulary containing bytes 0, 65, and 66 reloaded as empty because the reader stops at NUL. Greedy generation from `A` then emitted eight question marks and exited successfully. Store a corpus digest and a length-delimited vocabulary with the checkpoint. Verify both before resuming or generating, and before writing any output. [Vocabulary format](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L845-L881) · [Write before validation](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1502-L1506) · [Token-count check](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1533-L1544)
3. **Training accepts configurations its reader rejects.** A one-step run with embedding width 8 and 3 heads reported success and saved a model. Generation immediately rejected its dimensions. Use the same configuration validator for training and loading, and run it before allocation or file writes. A regression test should verify that every configuration accepted for training produces a loadable model. [Training initialization](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1508-L1515) · [Reader checks](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1338-L1344)

### Medium priority

4. **The reported loss and its gradient disagree for low-probability targets.** Forward adds `1e-9` before taking the logarithm, capping the reported loss per target at about 20.72. Backward uses the ordinary softmax cross-entropy gradient. The periodic log records one sampled training window. Compute cross-entropy directly from logits using log-sum-exp and add a fixed held-out evaluation if the metric will support model-quality claims. [Forward loss](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L621-L629) · [Gradient](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L648-L657) · [Training log](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1590-L1593)
5. **Two passing tests exit before exercising their intended checks.** The save-failure fixture supplies 80 tokens with a default context of 128, so training stops on the corpus length check. The truncated-weights fixture omits the versioned header, so loading stops on invalid magic. Separately, the only NanoLM CTest expects a successful no-argument invocation, while the CLI returns 1. Correct the fixtures, assert each failure reason, agree on the CLI exit code, and run CTest in the NanoLM build matrix. [Fixtures](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/test-bundle/tests/nanolm_sandbox_tests.cpp#L88-L111) · [CTest definition](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/CMakeLists.txt#L32-L36) · [CLI behavior](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1606-L1619) · [Build matrix](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/.github/workflows/nanolm-ci.yml#L49-L68)
6. **All three low-bit kernels can return NaN for exact cancellation.** With weights `[1e22, -1e22]` and activations `[1e22, 1e22]`, the FP64 reference dot product was zero. INT4, INT8, and BIN1 each returned NaN. The product of the two FP32 scales overflows before multiplication by a zero accumulator. Perform the rescaling in wider precision and add this finite-input cancellation case to the kernel suite. [INT4](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/weight_loss.hpp#L118-L126) · [INT8](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/weight_loss.hpp#L289-L296) · [BIN1](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/weight_loss.hpp#L199-L213)

## Inference scaling

Loading weights for generation also allocates gradient buffers and two Adam moment buffers. Each generated token runs a full-window forward pass and retains training activations, including two attention matrices per head per layer. Short prompts receive an unmasked prefix of ID zero, which maps to an actual corpus byte. Specify and test short-prompt behavior, then introduce inference-only weight storage and a forward path that retains only the state decoding needs. [Allocation](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L117-L146) · [Attention buffers](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L323-L329) · [Generation loop](https://github.com/vitrixLab/bnn/blob/cc138db4387fba331b167fa89b75feb3bb4cc480/src/nanolm.cpp#L1430-L1458)

## Verification results

| Local check | Observed result |
| --- | --- |
| Release builds of `src/` and `binary-skill/` | Both completed. |
| NanoLM harness | 10/10 passed when run directly on Linux. The two failure-path coverage gaps are described above. |
| NanoLM CTest | 0/1 passed. The sole failure was `nanolm_no_args`. |
| Public CLI resume | With the same corpus and a six-step learning-rate horizon, the weights and state files matched byte-for-byte for six uninterrupted steps and a two-plus-four split. |
| Quantization suite | Passed with assertions enabled. The separate cancellation check returned NaN for all three kernels. |
| Binary-Skill | CTest and the compiler round-trip passed. All 52 tracked record digests verified. The benchmark completed all nine operations. The validator classified both the tracked and freshly generated reports as historical evidence. |

To repeat the successful CLI comparison, run the following from the audited checkout on Linux. The shared schedule horizon is required for the two runs to take the same optimizer steps.

```sh
set -eu
audit_dir=$(mktemp -d)
cmake -S src -B "$audit_dir/build" -DCMAKE_BUILD_TYPE=Release
cmake --build "$audit_dir/build"
mkdir "$audit_dir/full" "$audit_dir/split"
python3 -c 'import sys; sys.stdout.buffer.write(b"abracadabra " * 20)' > "$audit_dir/corpus"
(cd "$audit_dir/full" && ../build/nanolm train ../corpus model.bin 6 0.003 8 2 1 8 6)
(cd "$audit_dir/split" && ../build/nanolm train ../corpus model.bin 2 0.003 8 2 1 8 6)
(cd "$audit_dir/split" && ../build/nanolm resume ../corpus model.bin 4)
cmp "$audit_dir/full/model.bin" "$audit_dir/split/model.bin"
cmp "$audit_dir/full/model.bin.state" "$audit_dir/split/model.bin.state"
```
