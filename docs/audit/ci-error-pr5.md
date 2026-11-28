# PR #5 Cppcheck failures

Two static-analysis jobs failed on the original audit commit, `70b7c16`. Cppcheck reported `throwInEntryPoint` because a standard exception could escape each executable’s `main`. Both workflows set `--error-exitcode=1`. [Hopkins-Talent-Group/bnn PR #5](https://github.com/Hopkins-Talent-Group/bnn/pull/5)

| Executable | Call flagged on the original commit | CI evidence |
| --- | --- | --- |
| `benchmark_runner` | The benchmark calls `require_oracle_match(reader, "nvidia")`. A search result count that disagrees with the independent reference check raises `std::runtime_error`. | [Binary-Skill Cppcheck job](https://github.com/Hopkins-Talent-Group/bnn/actions/runs/46182057325/job/141093596806) |
| `nanolm` | The training command calls `train(...)`. Exceptions from training or numeric argument parsing could reach the entry point. | [NanoLM Cppcheck job](https://github.com/Hopkins-Talent-Group/bnn/actions/runs/46182057380/job/141093597083) |

Each entry point now catches `std::exception`, writes the program name and exception message to standard error, and returns status 1. Successful commands and commands with explicit return codes keep their existing behavior. [Benchmark entry point](../../binary-skill/benchmark.cpp) · [NanoLM entry point](../../src/nanolm.cpp)

## Runtime verification

These checks ran on Linux with GCC 14.2.

| Case | Observed result |
| --- | --- |
| Run the benchmark against the tracked `binary-skill/secondbrain.bin`. | Exits 0 and writes a report with nine benchmark operations. |
| Run the benchmark against a valid one-record Binary-Skill file. | The indexed benchmark requests record 25. The command reports the out-of-range error on standard error and exits 1. |
| Run `nanolm train corpus.txt model.bin invalid`. | Numeric argument parsing fails before training. The command reports the exception on standard error and exits 1. |
