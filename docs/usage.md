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

In a buildable project, start `fmbot-pbt` and invoke the bundled skill:

```text
/skill:pbt-build-run --build-dir /path/to/project --target /path/to/project/src/parser
  --spec docs/parser-contract.md --effort standard --lang en
  --build-cmd "cmake -S . -B build && cmake --build build --target parser_test"
```

The skill runs `build-run` visibly. Omit `--spec` without docs. Choose [depth](subcommands.md#depth).

To test a commit or a merge request in the session, use `/skill:pbt-hook-run` with the `hook-run` arguments; see
[skills in a session](subcommands.md#skills-in-a-session).

The terminal equivalent is below. For a host agent, run `fmbot-pbt skill-install` once, then invoke `/pbt-test` in
Claude Code / Antigravity or `$pbt-test` in Codex to execute it:

```bash
fmbot-pbt build-run --build-dir /path/to/project \
  --target /path/to/project/src/parser --spec docs/parser-contract.md --effort standard --lang en \
  --build-cmd "cmake -S . -B build && cmake --build build --target parser_test"
```

Repeat `--spec` for several documents. Test large repositories module by module with separate `--out` directories.
Do not edit during a run. Review `pbt-out/REPORT.md` and generated tests before committing. MCP: [reference](subcommands.md#mcp).

`--time-budget` may defer rescans for testing and review. Reports disclose partial scope. `next_targets({"unreadPage":1})` shows unread file hints, not coverage.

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

fmbot-pbt selects targets across the repository, writes and runs properties, and reports bugs.
Start `fmbot-pbt` in the repository and ask in plain language
(or `/skill:pbt-workflow`), or run the same request unattended:

```bash
fmbot-pbt -p "Run property-based testing (PBT) on this repository: find the targets most worth testing, write the properties and run them, and produce bug reports."
```

Set depth in the request or `PBT_EFFORT`; name one module per request on large repositories.
A `-p` exit code is not a verdict: read `pbt-out/REPORT.md`.

## Results

| File | Content |
|---|---|
| `REPORT.md` / `REPORT.html` | what was tested, findings, reproduction steps, and timing across resumes (active sessions and gaps) |
| `bug_reports/` | one report per bug, with a minimal reproducing input |
| `report.json` | the result for programs; format in the [report schema](report-schema.md) |

For all languages, not just ArkTS: unfiled failures retain counterexamples; native evidence requires an executable,
unsanitized caller chain. Administrative retirement requires independent review of the actual failed command,
not an arbitrary log quote; it neither erases prior failures nor means the SUT passed.

Reproducing a failure and keeping the generated tests: [reproduction guide](reproducing.md). Every command and
flag: [reference](subcommands.md).
