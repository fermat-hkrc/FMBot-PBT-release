# pbt-test skill 指南

[English](skill-pbt-test.md) · [安装指南](installation.zh.md) · [子命令参考](subcommands.zh.md)

`pbt-test` skill 将日常 coding agent（Claude Code、Codex、Antigravity CLI、OpenCode、codeagent、chrys）连接到 `fmbot-pbt`，在对话中执行全量或增量性质测试并汇总报告。

如需后台异步委派（不阻塞当前编辑会话、在独立工作树中测试），请配置 `fmbot-pbt mcp`（见 [MCP 委派](subcommands.zh.md#mcp)），两者可同时使用。

## 1. 前置条件

- 已安装 `fmbot-pbt` 并完成模型配置（见[安装指南](installation.zh.md)）；不在 `PATH` 中时设置 `FMBOT_PBT_BIN` 指向可执行文件。
- `PATH` 中有 Node.js 18+，用于运行辅助脚本（`diff-scope.mjs`、`run-pbt.mjs`、`summarize.mjs`）。
- `git`（可选；用于在 Git 仓库中自动提取改动文件与被修改函数）。

## 2. 安装与更新

```bash
fmbot-pbt skill-install                   # 自动检测本机已安装的宿主 agent
fmbot-pbt skill-install --host claude     # 或 opencode | codex | agy | codeagent | chrys | project
fmbot-pbt skill-install --dir /path       # 安装到指定目录
fmbot-pbt skill-install --force           # 升级后覆盖刷新（自动清理旧 pi-pbt-dev 目录）
fmbot-pbt skill-uninstall                 # 从自动检测或指定的宿主目录卸载
```

| 宿主 | 目录 |
|---|---|
| Claude Code | `~/.claude/skills/pbt-test/` |
| OpenCode | `~/.config/opencode/skills/pbt-test/` |
| Codex / Antigravity CLI（`agy`） | `~/.agents/skills/pbt-test/`（用户级）或 `<repo>/.agents/skills/pbt-test/`（项目级） |
| codeagent | `~/.cac/skills/pbt-test/`（用户级）或 `<repo>/.cac/skills/pbt-test/`（项目级） |
| chrys | `~/.chrys/skills/pbt-test/`（用户级）或 `<repo>/.chrys/skills/pbt-test/`（项目级） |

## 3. 使用方式

输入 `/pbt-test`（Claude Code / Antigravity CLI）、`$pbt-test`（Codex），或直接用自然语言触发：

| 模式 | 请求示例 | 范围与执行方式 |
|---|---|---|
| 增量测试 | “测一下刚才的修改” | 用 `diff-scope.mjs` 提取改动文件与函数（非 Git 项目先列清单由你确认） |
| 模块全量 | “对 `src/parser` 跑一轮 PBT（`quick` / `standard` / `thorough`）” | 按选定深度测试目标模块或仓库 |
| 复杂构建 | “对 `src/parser` 跑 PBT，构建命令是 `cmake --build build`” | 调用 `fmbot-pbt build-run`，先验证构建命令再启动测试 |

`run-pbt.mjs` 会将每轮产物归档到 `<repo>/pbt-out/<round>/`（含 `REPORT.md`、`REPORT.html`、`report.json`、`bug_reports/`）并输出 `[pbt-progress]` 进度；`summarize.mjs` 从 `report.json` 读取摘要。建议将 `pbt-out/` 加入 `.gitignore`。

## 4. 常见问题

| 现象 | 处理 |
|---|---|
| 找不到 `fmbot-pbt` | 将 `fmbot-pbt` 加入 `PATH`，或导出 `FMBOT_PBT_BIN=/path/to/fmbot-pbt` |
| `run-pbt` 退出码 `3`（超时） | 按深度调大 `--timeout-sec`（quick `900`、standard `1800`、thorough `3600`）或缩小目标范围 |
| `build-run` 退出码 `3` | 查看 `<repo>/pbt-out/build.log` 修复构建失败后重试 |
| 任务未完成（无 `REPORT.md`） | 查看 `<out-dir>.log`，或运行 `fmbot-pbt resume` / `fmbot-pbt finalize`（见[恢复说明](subcommands.zh.md#恢复与离线收尾)） |
