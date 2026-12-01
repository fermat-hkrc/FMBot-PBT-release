# Usage guide

[中文](usage.zh.md)

fmbot-pbt has three modes:

| | Mode 1: while you develop | Mode 2: merge-request gate | Mode 3: full-repo campaign |
|---|---|---|---|
| Used by | a developer explicitly starting tests in fmbot-pbt or a coding agent | the CI pipeline | a developer auditing the whole repository |
| Tests | the current change, uncommitted changes included | every change in the merge request | the whole repository, not only a change |
| Result | a report and generated code in the project's test tree | the exit code passes or fails the pipeline; the report is a pipeline artifact | a report and generated code in the project's test tree |

First install fmbot-pbt and configure a model: [installation guide](installation.md).

## Inputs and outputs

| Input | Meaning |
|---|---|
| Documents (optional) | requirement docs, API docs, comments; properties are extracted from them. Without documents the intent is inferred from the code |
| Code | the repository under test; for a merge-request gate, also the range of the change |
| Build command (optional) | how to build the code and the tests; without it fmbot-pbt works it out from the project |

| Output | Meaning |
|---|---|
| Property list | `PROPERTIES.md`: each property stated formally, with what it is based on |
| Test code | written into the project's own test tree, ready to commit |
| Reports | `REPORT.md`, `report.json`, and one report per bug with a minimal reproducer |

## Mode 1: while you develop

Prepare a project that builds and runs. Start `fmbot-pbt` in the project directory, explicitly invoke the bundled skill,
and supply the inputs for this run:

```text
/skill:pbt-build-run --build-dir /path/to/project --target /path/to/project/src/parser
  --spec docs/parser-contract.md --effort standard --lang en
  --build-cmd "cmake -S . -B build && cmake --build build --target parser_test"
```

The skill takes the arguments of `fmbot-pbt build-run`, runs the same build gate, then tests visibly in this session.
Use the project's actual paths and build command; omit `--spec` when there is no document. Choose `quick`, `standard`
or `thorough` explicitly; see [depth](subcommands.md#depth).

To test a commit or a merge request in the session, use `/skill:pbt-hook-run` with the `hook-run` arguments; see
[skills in a session](subcommands.md#skills-in-a-session).

The terminal equivalent is below. For a host agent, run `fmbot-pbt skill-install` once, then invoke `/pbt-test` in
Claude Code / Antigravity or `$pbt-test` in Codex to execute it:

```bash
fmbot-pbt build-run --build-dir /path/to/project \
  --target /path/to/project/src/parser --spec docs/parser-contract.md --effort standard --lang en \
  --build-cmd "cmake -S . -B build && cmake --build build --target parser_test"
```

Repeat `--spec` for several documents; omit it when none exists. For large repositories, test one module directory at a
time with separate `--out` directories. Do not edit the active checkout until the run finishes. Read `pbt-out/REPORT.md`,
review the generated tests in the project's test tree, then commit them with the code. MCP delegation: [reference](subcommands.md#mcp).

## Mode 2: merge-request gate

1. Install fmbot-pbt on the runner and configure a model.
2. Check out the merge request. If it needs a build, either build it with the project's own command first or pass
   that command as `--build-cmd`; a failing build exits `3` before testing.
3. Run the test, with `--base` naming the merge request's base commit and `--spec` passing a requirement document if there is one:

   ```bash
   fmbot-pbt hook-run <MR head commit> --base <base commit> --spec docs/requirements.md --effort standard --target . --out /tmp/pbt-out
   ```

4. Decide by exit code: `0` pass; `1` bugs found; `2` report missing or incomplete; `3` build failed.
5. Upload `REPORT.md`, `report.json` and `bug_reports/` from `/tmp/pbt-out` as pipeline artifacts.

Complete GitHub Actions and GitLab CI configurations: [CI examples](ci-examples.md).

## Mode 3: full-repo campaign

Test the whole current repository instead of one change: fmbot-pbt finds the targets most worth testing, writes the
properties and runs them, and reports the bugs it finds. Start `fmbot-pbt` in the repository and ask in plain language
(or `/skill:pbt-workflow`), or run the same request unattended:

```bash
fmbot-pbt -p "Run property-based testing (PBT) on this repository: find the targets most worth testing, write the properties and run them, and produce bug reports."
```

State the depth in the request (e.g. `effort set to thorough`) or via `PBT_EFFORT`; on a large repository, name
one module per request. Artifacts land in `pbt-out/`, generated tests in the project's test tree, as in mode 1. The
exit code of a `-p` run is not a verdict: read `pbt-out/REPORT.md`.

## Results

| File | Content |
|---|---|
| `REPORT.md` / `REPORT.html` | the test report: what was tested, what was found, how to reproduce it |
| `bug_reports/` | one report per bug, with a minimal reproducing input |
| `report.json` | the result for programs; format in the [report schema](report-schema.md) |

Reproducing a failure and keeping the generated tests: [reproduction guide](reproducing.md). Every command and
flag: [reference](subcommands.md).
