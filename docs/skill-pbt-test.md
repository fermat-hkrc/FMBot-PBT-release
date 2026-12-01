# pbt-test skill guide

[中文](skill-pbt-test.zh.md) · [Installation guide](installation.md) · [Subcommand reference](subcommands.md)

The `pbt-test` skill connects your coding agent (Claude Code, Codex, Antigravity CLI, OpenCode, codeagent, chrys) to `fmbot-pbt` so it can run full-module or incremental property-based testing and summarize results in chat.

For non-blocking background delegation where the host agent keeps working while `fmbot-pbt` runs in an isolated worktree, configure `fmbot-pbt mcp` instead (see [MCP delegation](subcommands.md#mcp)). The two integrations can coexist.

## 1. Prerequisites

- `fmbot-pbt` installed and configured with a model ([installation guide](installation.md)). Set `FMBOT_PBT_BIN` if the executable is not on `PATH`.
- Node.js 18+ on `PATH` for the skill's helper scripts (`diff-scope.mjs`, `run-pbt.mjs`, `summarize.mjs`).
- `git` (optional; enables automatic diff and changed-function extraction).

## 2. Install and update

```bash
fmbot-pbt skill-install                   # auto-detect installed host agents
fmbot-pbt skill-install --host claude     # or opencode | codex | agy | codeagent | chrys | project
fmbot-pbt skill-install --dir /path       # install into a custom skills directory
fmbot-pbt skill-install --force           # refresh after upgrading fmbot-pbt (removes legacy pi-pbt-dev)
fmbot-pbt skill-uninstall                 # remove from detected or specified hosts
```

| Host | Skill directory |
|---|---|
| Claude Code | `~/.claude/skills/pbt-test/` |
| OpenCode | `~/.config/opencode/skills/pbt-test/` |
| Codex / Antigravity CLI (`agy`) | `~/.agents/skills/pbt-test/` (user) or `<repo>/.agents/skills/pbt-test/` (project) |
| codeagent | `~/.cac/skills/pbt-test/` (user) or `<repo>/.cac/skills/pbt-test/` (project) |
| chrys | `~/.chrys/skills/pbt-test/` (user) or `<repo>/.chrys/skills/pbt-test/` (project) |

## 3. Usage

Invoke `/pbt-test` (Claude Code / Antigravity CLI), `$pbt-test` (Codex), or ask in plain language:

| Mode | Request example | Scope and execution |
|---|---|---|
| Incremental | "Run PBT on the changes I just made" | Extracts modified files and functions via `diff-scope.mjs` (or confirms session edits when not in git) |
| Full module | "Run PBT on `src/parser` (`quick` / `standard` / `thorough`)" | Tests the specified module or repository at the chosen depth |
| Complex build | "Run PBT on `src/parser` with build command `cmake --build build`" | Runs `fmbot-pbt build-run` using your build command as the preflight gate |

Each `run-pbt.mjs` run archives outputs under `<repo>/pbt-out/<round>/` (`REPORT.md`, `REPORT.html`, `report.json`, `bug_reports/`) and streams `[pbt-progress]` updates; `summarize.mjs` formats findings from `report.json`. Add `pbt-out/` to `.gitignore`.

## 4. Troubleshooting

| Symptom | Action |
|---|---|
| `fmbot-pbt` not found | Add `fmbot-pbt` to `PATH` or export `FMBOT_PBT_BIN=/path/to/fmbot-pbt` |
| `run-pbt` exits with `3` (timeout) | Pass a larger `--timeout-sec` (`900` quick, `1800` standard, `3600` thorough) or narrow the target scope |
| `build-run` exits with `3` | Fix the build failure shown in `<repo>/pbt-out/build.log` and retry |
| Incomplete run (no `REPORT.md`) | Inspect `<out-dir>.log`, or run `fmbot-pbt resume` / `fmbot-pbt finalize` ([recovery](subcommands.md#resume-and-offline-completion)) |
