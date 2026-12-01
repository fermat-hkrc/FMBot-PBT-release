# 用 Claude Code、codeagent 或 Antigravity CLI 运行

已经有能用的 Claude Code（包括基于它改的公司内部版本）、codeagent 或 Google Antigravity CLI（`agy`），又不方便在 fmbot-pbt 里单独配置模型密钥时，可以让 fmbot-pbt 通过 ACP（Agent Client Protocol）驱动 agent 完成测试任务。构建、拦截、引导、记录工具和报告仍由 fmbot-pbt 负责，模型和登录态用 agent 自己的配置。

English: [acp.md](acp.md)

## 准备

Claude Code（`--agent claude`，默认）：

1. Claude Code 已安装并能正常对话：在项目目录运行一次 `claude` 确认。
2. 安装 ACP 适配器：`npm install -g @agentclientprotocol/claude-agent-acp`。它应当在 `PATH` 中；npm 全局 bin 不在 `PATH` 上时，fmbot-pbt 也会在常见全局安装位置（fmbot-pbt 自己所在目录、Windows 的 `%APPDATA%\npm`、`~/.npm-global/bin`、`/usr/local/bin`、`/opt/homebrew/bin`）找到它，找不到时会在启动前给出警告。
3. 使用公司内部版本时，把 `CLAUDE_CODE_EXECUTABLE` 设为它的 `claude` 可执行文件路径。

codeagent（`--agent codeagent`）：

1. codeagent 已安装（`~/.cac` 或 `~/.codeagent`）。
2. 无需额外导出环境变量。fmbot-pbt 会在 `PATH`、`~/.cac`、`~/.codeagent`、Windows 程序目录及全局安装目录查找 `codeagent`，以 `"<路径>" --acp` 启动并自动推导 `CLI_INSTALL_DIR`（显式导出的 `CLI_INSTALL_DIR` 或 `PBT_ACP_AGENT_COMMAND` 优先）。

Antigravity CLI（`--agent agy`）：

1. Antigravity CLI（`agy`）已安装并完成登录（本机运行 `agy`，远程 SSH 运行 `agy acp --login`；也可使用 `GEMINI_API_KEY` 或 Vertex AI ADC）。
2. fmbot-pbt 在 `PATH`、`~/.antigravity/bin`、`~/.local/bin`、`/usr/bin` 及 Windows 安装目录查找 `agy`，以原版 `"<路径>" acp` 启动，并在 `~/.pi-pbt/cache/` 下生成隔离的 `--gemini-dir` hook 配置，不改动用户的 `~/.gemini/config/hooks.json`。

## 运行

```bash
fmbot-pbt build-run --engine acp --target <目录> --build-cmd "<构建命令>"
fmbot-pbt build-run --engine acp --agent codeagent --target <目录> --build-cmd "<构建命令>"
fmbot-pbt build-run --engine acp --agent agy --target <目录> --build-cmd "<构建命令>"
```

`hook-run` 同样支持 `--engine acp`。结果、输出目录和退出码与默认引擎相同，见[子命令参考](subcommands.zh.md)。

| 参数 | 环境变量 | 说明 |
|---|---|---|
| `--engine acp` | `PBT_ENGINE` | 用 ACP agent 运行；默认 `pi` |
| `--agent claude\|codeagent\|agy` | `PBT_ACP_AGENT` | 驱动哪个 agent；默认 `claude` |
| `--agent-command "<命令>"` | `PBT_ACP_AGENT_COMMAND` | 启动 agent ACP 服务的命令；默认自动检测（见上） |
| `--model <模型>` | | 交给 ACP agent 的模型名（Claude Code 走 `ANTHROPIC_MODEL`，`agy` 走 `session/set_model`）；不给时用 agent 默认模型 |

## 与默认引擎的区别

- 只支持无人值守运行：不支持 `--tui` 和 `--mode`，`--thinking` 不生效。
- 模型由 agent 决定，`PBT_PHASE_MODELS` 不生效；上下文压缩由 agent 自己处理。
- 扫描和收尾审查各开一个只读的 agent 会话。
- 报告不含 API 性能一节。
- codeagent（`"<路径>" --acp`）和 Antigravity CLI（`"<路径>" acp`）均以原版 ACP 服务直接启动；hook、MCP 工具和门禁拦截执行的规则与 Claude Code 一致。
