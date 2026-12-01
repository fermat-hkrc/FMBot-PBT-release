# Running with Claude Code, codeagent, or Antigravity CLI

If you already have a working Claude Code (including an in-house build based on it), codeagent, or Google Antigravity CLI (`agy`) and prefer not to configure model keys in fmbot-pbt, fmbot-pbt can drive the agent over ACP (Agent Client Protocol) to run the campaign. The build, guards, steering, record tools and report stay with fmbot-pbt; the model and authentication come from the agent's own configuration.

中文：[acp.zh.md](acp.zh.md)

## Prepare

Claude Code (`--agent claude`, the default):

1. Claude Code is installed and can chat: run `claude` once in the project directory.
2. Install the ACP adapter: `npm install -g @agentclientprotocol/claude-agent-acp`. It should be on `PATH`; when the npm global bin is not, fmbot-pbt still finds it in the usual global install locations (next to its own executable, `%APPDATA%\npm` on Windows, `~/.npm-global/bin`, `/usr/local/bin`, `/opt/homebrew/bin`) and warns before starting when it is nowhere.
3. For an in-house build, set `CLAUDE_CODE_EXECUTABLE` to its `claude` executable.

codeagent (`--agent codeagent`):

1. codeagent is installed (`~/.cac` or `~/.codeagent`).
2. Nothing to export. fmbot-pbt finds `codeagent` on `PATH`, `~/.cac`, `~/.codeagent`, Windows program directories, or common global bin paths, starts `"<path>" --acp`, and derives `CLI_INSTALL_DIR` automatically (`CLI_INSTALL_DIR` or `PBT_ACP_AGENT_COMMAND` overrides).

Antigravity CLI (`--agent agy`):

1. Antigravity CLI (`agy`) is installed and signed in (`agy`, or `agy acp --login` over remote SSH; `GEMINI_API_KEY` and Vertex AI ADC also work).
2. fmbot-pbt finds `agy` on `PATH` or in `~/.antigravity/bin`, `~/.local/bin`, `/usr/bin`, Windows `%LOCALAPPDATA%\Programs\Antigravity\bin` / `%ProgramFiles%\Antigravity\bin`, and the global install locations above, and starts the unmodified CLI as `"<path>" acp` with an isolated `--gemini-dir` hook configuration under `~/.pi-pbt/cache/` (leaving `~/.gemini/config/hooks.json` untouched).

## Run

```bash
fmbot-pbt build-run --engine acp --target <dir> --build-cmd "<build command>"
fmbot-pbt build-run --engine acp --agent codeagent --target <dir> --build-cmd "<build command>"
fmbot-pbt build-run --engine acp --agent agy --target <dir> --build-cmd "<build command>"
```

`hook-run` accepts `--engine acp` too. Results, output directory and exit codes are the same as with the default engine; see the [subcommand reference](subcommands.md).

| Flag | Environment | Meaning |
|---|---|---|
| `--engine acp` | `PBT_ENGINE` | Run in an ACP agent; default `pi` |
| `--agent claude\|codeagent\|agy` | `PBT_ACP_AGENT` | Which agent to drive; default `claude` |
| `--agent-command "<cmd>"` | `PBT_ACP_AGENT_COMMAND` | Command that starts the agent's ACP server; default: auto-detected (see above) |
| `--model <model>` | | Model ID for the ACP agent (`ANTHROPIC_MODEL` for Claude Code, `session/set_model` for `agy`); default: the agent's own |

## Differences from the default engine

- Headless only: `--tui` and `--mode` are not supported, and `--thinking` has no effect.
- The agent chooses the model, so `PBT_PHASE_MODELS` has no effect; it compacts its own context.
- Scan workers and the close-out review each run in a read-only agent session.
- The report has no API performance section.
- codeagent (`"<path>" --acp`) and Antigravity CLI (`"<path>" acp`) are started directly as unmodified ACP servers; hooks, MCP tools and guards enforce the same campaign rules as for Claude Code.
