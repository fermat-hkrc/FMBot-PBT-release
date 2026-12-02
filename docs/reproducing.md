# Reproducing a campaign, and living with the tests it wrote

This guide covers three workflows after a campaign finishes: reproducing a reported failure, running generated tests without `fmbot-pbt`, and committing the tests into your repository.

## 1. Reproduce a reported failure

Every bug in [`pbt-out/report.json`](report-schema.md) records the exact commands executed:

```bash
jq -r '.bugs[] | "\(.id) \(.summary)\n  build: \(.reproduction.build // "no separate build step")\n  run:   \(.reproduction.run)\n  cwd:   \(.reproduction.workdir)\n  seed:  \(.reproduction.seed // "n/a")\n  path:  \(.reproduction.path // "n/a")"' \
  pbt-out/report.json
```

`REPORT.md` and `pbt-out/bug_reports/<slug>.md` render these commands from `report.json`, which is the validated machine-readable source of truth.

For a source `build-run`, check `run.checkout` before rebuilding. If `dirty` is true, use the original product tree or restore its uncommitted changes on top of `run.revision`. The report records their presence, not a patch. An absent `checkout` does not mean clean.

Run the commands from `workdir`. For an MCP run in worktree mode, check out `run.revision` and apply `changes.patch` first; see [MCP delegation](subcommands.md#mcp).
An in-place managed run (`build_cmd` supplied) needs no patch step, and `reproduction.run` is narrowed to the single failing property or case.

### Replaying the same case

Property frameworks expose different replay tokens. Use the framework's exact replay identifier when available:

| Framework | Replay the recorded case |
|---|---|
| RapidCheck (C++) | `RC_PARAMS='reproduce=<token>' ./<test> --gtest_filter=<Case>` (token is in `reproduction.run`; `seed=<seed>` reruns shrinking from start). |
| Hypothesis (Python) | Prefer `@reproduce_failure(...)` for the exact example, or `pytest -k <test> --hypothesis-seed=<seed>` to rerun generation. |
| proptest (Rust) | Keep the entry under `proptest-regressions/` and run `PROPTEST_CASES=1 cargo test <name>`. |
| fast-check (JS/TS) | Pass both fields: `fc.assert(prop, { seed: <seed>, path: "<path>" })`. |
| gopter (Go) | Pass the seed flag supported by the project's test runner, or convert the shrunk input into a table test. |

`report.json` stores `seed`, optional `path`, and the shrunk `counterexample`; tokens such as RapidCheck's `reproduce=...` stay inside `reproduction.run`.
Convert `counterexample` into a deterministic unit test when the framework has no durable replay file.

## 2. Run the generated tests without fmbot-pbt

Generated tests live in the repository's normal test layout and are listed in `properties[].testFile` and `properties[].testTarget`.
Use the build and test commands recorded in `report.json`:

| Project family | Typical build or run entry |
|---|---|
| OpenHarmony (GN) | Official `./build.sh` target and product recorded by the campaign (`host_product` when supported; see [`build-run`](subcommands.md#build-run)). |
| CMake / ctest | `cmake --build <build-dir> --target <target>`, then `ctest --test-dir <build-dir> -R <case>`. |
| Cargo | `cargo test <recorded-name>`. |
| pytest | `pytest <recorded-file-or-node-id>`. |
| Go | `go test <recorded-package> -run <recorded-name>`. |
| npm / jest / vitest | Project package script with the recorded file or test filter. |

For projects with an official or non-obvious build command, start the campaign with [`fmbot-pbt build-run`](subcommands.md#build-run) so the report records that command directly.

Useful environment variables:

- `PBT_TEST_JOBS=1` runs build and test steps serially during a campaign; use the test runner's own serial flag when replaying outside `fmbot-pbt`.
- Native code-coverage instrumentation is enabled when its toolchain is present; set `PBT_CODE_COVERAGE=0` to skip instrumentation on a subsequent campaign ([reference](subcommands.md#environment-variables)).

## 3. Keep the tests

### What to commit

Commit the generated tests and the minimal build wiring needed to run them:

- Generated test files listed in `properties[].testFile`
- Targeted build-manifest edits registering `properties[].testTarget`
- Property-framework dependencies or vendored test helpers added for the suite
- OpenHarmony components: new `test/pbt/` sources, GN target wiring, and `bundle.json` `build.test` entries
- Rust proptest: `proptest-regressions/` files kept as permanent regression inputs

### What not to commit

`pbt-out/` holds campaign artifacts (`PLAN.md`, `PROPERTIES.md`, `COVERAGE.md`, `FUNCTION_INDEX.md`, `report.json`, `REPORT.md`, `bug_reports/`, `code-coverage/`). Ignore it in git:

```gitignore
pbt-out/
```

Attach `REPORT.md` and `report.json` to your PR, issue, or CI build instead, or copy individual bug reports into your docs directory if needed.

Incremental runs can reuse `FUNCTION_INDEX.md`, `SCAN.md`, and `COVERAGE.md` when `pbt-out/` stays on disk outside git.
Note that `hook-run` cleans its `--out` directory before starting, so archive `pbt-out/` externally if you want cross-job state.

### Regression from here on

Once committed, the generated tests run under your normal test framework without the `fmbot-pbt` binary.
Verify that your CI workflow executes `properties[].testTarget` so regressions are caught automatically.
