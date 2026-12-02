# Campaign result contract (`pbt-out/report.json`)

A completed campaign writes structured and rendered result artifacts in `pbt-out/`:

- `REPORT.html` and `bug_reports/<slug>.html`: customer-facing HTML overview and per-bug pages.
- `REPORT.md` and `bug_reports/<slug>.md`: technical Markdown overview and per-bug reports.
- `report.json`: validated machine-readable source of truth for CI, dashboards, and rendered pages.
- `api-perf.json`: model and tool timing metrics (appended to `REPORT.md` as `## API performance`; not part of the verdict contract).

Campaigns never hand-write these files. Each finding is submitted via [Record tools](#record-tools), and `fmbot-pbt` validates `report.json` and renders `REPORT.md`, `REPORT.html`, and `bug_reports/*` from it.

`hook-run` requires valid `report.json` and `REPORT.md` in the output directory; missing or invalid `report.json` exits `2` ([exit codes](subcommands.md#hook-run)).

## Core invariants

**Bidirectional bug-property link.** `bugs[].propertyId` and `properties[].bugId` must agree. A failing property without a `bugId` is untriaged and blocks completion until filed or retired with evidence.

**Pasteable reproduction.** `reproduction.build`, `.run`, and `.workdir` record the actual commands and working directory, with `run` narrowed to the failing case and free of placeholders (`...`, `<placeholder>`, `TODO`). When the test ran from a different directory than its build, `buildWorkdir` records the build directory and `workdir` remains the run directory. See [Reproducing a campaign](reproducing.md).

## Shape

Comments below are explanatory and do not appear in `report.json`:

```jsonc
{
  "schemaVersion": 5,                    // bumped when a field changes meaning
  "generator": { "tool": "fmbot-pbt", "version": "0.1.17" },
  "run": {
    "date": "2026-09-14",
    "revision": "76296ab70ebeb03798762e396289c5625eb5733a",   // base commit of the tested sources
    "checkout": { "repository": "/srv/oh/foundation/arkui/ace_engine", "dirty": false }, // optional, observed before build-run's gate
    "repository": "/srv/oh/foundation/arkui/ace_engine",   // absolute
    "target": "frameworks/base/geometry", // module or scope under test
    "tier": "quick"                       // quick | standard | thorough
  },
  "build": {
    "command": "./build.sh --product-name host_product --build-target geometry_pbt_test",
    "workdir": "/srv/oh",
    "result": "success"                   // success | failure | not-applicable
  },
  "properties": [
    {
      "id": "p1",                         // stable within the campaign
      "name": "matrix4 inverse round-trips",
      "formal": "∀ m. invertible(m) ⇒ m * inverse(m) ≈ identity",
      "oracle": "round_trip",
      "sourceFile": "/srv/oh/foundation/arkui/ace_engine/frameworks/base/geometry/matrix4.cpp",
      "sourceLine": 88,                  // one-based definition line in sourceFile
      "functionName": "Matrix4::Invert",
      "testFile": "/srv/oh/foundation/arkui/ace_engine/test/pbt/base/geometry_pbt_test.cpp",
      "testTarget": "geometry_pbt_test",
      "status": "failing",                // passing | failing | retired
      "counterexample": "m = {{1,2},{2,4}}",  // required when failing
      "bugId": "b1"                       // null when the property passed
    }
  ],
  "bugs": [
    {
      "id": "b1",
      "propertyId": "p1",                 // required — the property that found it
      "summary": "Invert returns identity for a singular matrix",
      "severity": "medium",               // low | medium | high | critical — one step down for a documented limitation
      "law": "A singular matrix has no inverse: Invert must report failure, never return a matrix.",
      "impact": "Callers may continue calculations using an invalid inverse.",
      "expected": "false / error for a singular matrix",
      "actual": "identity, silently",
      "counterexample": "m = {{1,2},{2,4}}",
      "rootCause": "matrix4.cpp:91 divides by the determinant without testing it for zero, so 1/0 becomes inf and the cofactor loop normalises to identity.",
      "offendingCode": {                  // re-read from the tree; a paraphrase is refused
        "file": "/srv/oh/foundation/arkui/ace_engine/frameworks/base/geometry/matrix4.cpp",
        "line": 91,
        "snippet": "const double inv = 1.0 / det;"
      },
      "fix": "Test the determinant first: `if (NearZero(det)) { return false; }` before `const double inv = 1.0 / det;`.",
      "regressionTest": "/srv/oh/foundation/arkui/ace_engine/test/pbt/base/geometry_pbt_test.cpp",   // or null
      "rawOutput": "Falsifiable after 12 tests and 3 shrinks: m = {{1,2},{2,4}} — Invert() returned true",
      "reportPath": "bug_reports/invert-singular.md",   // relative to this file; one bug per file
      "contractBasis": "documented-limitation",        // optional — see "What retires a finding"
      "documentedBehavior": "Invert assumes a non-singular matrix — matrix4.h:88",  // required with a documented basis
      "contractEvidence": "documented matrix4.h:88 — `Invert assumes a non-singular matrix`",
      "documentationConflict": "(none)",
      "callerEvidence": "/srv/oh/foundation/arkui/ace_engine/frameworks/core/transform.cpp:40 `matrix.Invert();`",
      "reproduction": {
        "build": "./build.sh --product-name host_product --build-target geometry_pbt_test",
        "run": "RC_PARAMS='reproduce=BQSThRncAQAA' out/host/host_product/tests/geometry_pbt_test --gtest_filter=GeometryPbt.Inverse",
        "workdir": "/srv/oh",
        "seed": null,                     // exact RapidCheck replay is in run
        "path": null                      // fast-check replay path; null elsewhere
      }
    }
  ],
  "caveats": [],                          // design notes; see Schema 5
  "remarks": [],                          // why the result is weaker than it should be
  "summary": {
    "conclusion": "One medium bug: Invert reports success for a singular matrix.",
    "changedCode": "frameworks/base/geometry/matrix4.cpp",
    "coverageEvidence": { "level": "file-level", "detail": "coverage_gaps: matrix4.cpp covered by geometry_pbt_test" },
    "followUp": "Fix b1 and keep its regression test."
  },
  "modules": [{ "name": "geometry", "tests": 1, "bugs": 1, "oracles": ["round_trip"] }],
  "testFiles": [{ "file": "/srv/oh/foundation/arkui/ace_engine/test/pbt/base/geometry_pbt_test.cpp", "tests": 1 }],
  "reproduction": {
    "build": "./build.sh --product-name host_product --build-target geometry_pbt_test",
    "run": "out/host/host_product/tests/geometry_pbt_test",
    "workdir": "/srv/oh"
  },
  "totals": { "properties": 1, "passing": 0, "failing": 1, "bugs": 1 },
  "review": { "status": "reviewed", "targets": { "bug:b1": { "sha": "…", "share": "bug:b1", "summary": "…" } }, "findings": [], "lastFinding": 0 }   // see "Independent review"
}
```

`totals` is computed from the arrays: `passing` and `failing` count executed statuses, while `retired` stays in `totals.properties` only.

## Paths and queries

- **Repository paths are absolute:** `run.repository`, `build.workdir`, `properties[].sourceFile`, `properties[].testFile`, and `bugs[].reproduction.workdir`.
- **Artifact paths are relative to `report.json`:** `bugs[].reportPath` stays inside `pbt-out/` without `..` so archived reports remain portable.

```bash
jq '.totals.bugs' pbt-out/report.json
jq -r '.bugs[] | "\(.id) \(.summary)\n  run: \(.reproduction.run)"' pbt-out/report.json
jq -r '.properties[] | select(.status == "failing") | "\(.name) — \(.counterexample)"' pbt-out/report.json
```

## Validation rules

- `run.tier` is `quick`, `standard`, or `thorough`; `run.revision` is a full 40- or 64-hex commit SHA.
- `build-run` fills `run.revision` and `run.checkout` from the product worktree, not the build directory or generated isolate. `dirty` includes staged, unstaged and non-ignored untracked files. If `checkout` is absent, cleanliness is unknown. A dirty checkout needs the original edits as well as the base commit for a source replay.
- `build.command` and `reproduction.build` may be `null` only when `build.result` is `not-applicable` (never `"N/A"`).
- At least one property must be `passing` or `failing`, except when `build.result` is `"failure"` (`hook-run` exit `3`).
- `passing` properties carry `counterexample: null`; `failing` properties carry a witness and link to an active `bugId` with matching `counterexample` (secondary witnesses may share `bugId`).
- `reproduction.seed` holds framework seed values (plus optional `path` for fast-check); RapidCheck `reproduce=...` tokens belong in `reproduction.run` ([replay details](reproducing.md#replaying-the-same-case)).
- Every bug requires `law`, `impact`, `rootCause`, `rawOutput`, `fix` (with code, standalone per bug), `regressionTest` (readable file at close-out), unique `.md` `reportPath`, and `offendingCode` matching the repository tree.
- `contractBasis` (`inferred`, `documented-exclusion`, `documented-limitation`, `documented-and-violated`) pairs with `contractEvidence`; non-`inferred` bases require verbatim `documentedBehavior` (`file:line`), and `documented-limitation` cannot be `critical`.
- `callerEvidence` or `appEntry` is required unless the tested function is itself app-facing; sibling differentials also require `sharedContract`.

## Rendered pages and managed runs

`REPORT.md`, `REPORT.html`, and `bug_reports/<slug>.{md,html}` are rendered strictly from `report.json` in the campaign language (`PBT_LANG=zh` or `en`), escaping all HTML values.
Per-bug pages contain five sections: Synopsis, Offending Code, Methodology, Reproduction Protocol, and Remediation Strategy (plus a Documentation block when `contractBasis` cites source comments).

Under `fmbot-pbt mcp` worktree mode, `fmbot-pbt` captures `changes.patch` and rewrites worktree paths in `report.json` and rendered pages back to the original repository ([MCP artifacts](subcommands.md#mcp)).
In-place managed runs (`build_cmd` supplied) run directly in the target checkout without relocation.

## Independent review and Schema 5 fields

`review` records the close-out review (`status`: `reviewed` or `not-reviewed`, `targets`, `findings[]`, `lastFinding`, `reviewedNow`) and renders `pbt-out/REVIEW.md`.
Changing a record or cited file after review marks that target due again until re-reviewed and answered.

| Field | Content |
|---|---|
| `summary` | `conclusion`, `changedCode`, `coverageEvidence` (`line-level` / `file-level` / `none`, `detail`), `followUp` |
| `properties[].history[]` | Chronological `status` and `reverified` records; a formerly failing property requires `reverified` or a failing baseline `discrimination` |
| `properties[].discrimination` | Pre-change baseline check: `baseline`, `command`, `result` (`fails` / `passes`), `output`, optional `counterexample` |
| `modules[]`, `testFiles[]` | Per-module summary (`name`, `tests`, `bugs`, `oracles[]`) and per-file test counts (`file`, `tests`) |
| `caveats[]` | Design notes: `id`, `claim`, `docEvidence` (verbatim quote outside `pbt-out/`), `classification`, optional `note` |
| `remarks[]` | Scope or environment limitations (`environment` / `build` / `budget` / `coverage` / `tooling` / `other`, `text`) |

When Gradle XML exists for a Kotlin suite, `properties[].testCase` (`Class#method`) is cross-checked against `gradle_test_results` newer than the suite's last edit.

### Record tools

`report.json` is updated one validated record per tool call:

| Tool | Writes | Filled by fmbot-pbt |
|---|---|---|
| `record_run` | `run`, `build` | `generator`, `schemaVersion`; `revision` and `checkout` when captured by `build-run` |
| `record_property` | Property status, `reverified`, `discrimination`, `deviceObservationIds` | Name, `formal`, oracle, function, `testFile`, `history` |
| `record_bug` | Bug record and evidence | `formal`, `counterexample`, property `bugId`, `reportPath` |
| `record_caveat` | Design note (or `withdraw: true` to remove) | Quote check against cited `file:line` |
| `record_remark` | Execution or environment remark | — |
| `record_summary` | `summary`, `modules`, `testFiles`, `reproduction`; triggers `REPORT.md` render | `totals`, `review` |

In Chinese campaigns (`PBT_LANG=zh`), an unfamiliar word is a warning, not a reason to retry a record or delay delivery. `zh_typography_fix` on `report.json` lists these warnings by field, including the reason given when coverage was unavailable. Language, typography, traditional forms, and unknown characters are still checked. Verbatim code, quotes, and runner output are exempt.
