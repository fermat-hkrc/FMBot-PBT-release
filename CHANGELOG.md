# Changelog / 更新日志

Every release is recorded here in English and Simplified Chinese. GitHub Release
notes are generated from the matching version entry; the two copies must not be
maintained independently.

每个版本均在此以英文和简体中文记录。GitHub Release notes 从对应版本条目自动生成，
不再单独维护另一份文案。

Entries before v0.1.7 predate this file and remain available in the Release
history. / v0.1.7 之前的版本早于本文件，仍可在 Release 历史中查看。

## 0.6.5 - 2026-12-17

### English

Stable release. Changes since 0.6.4:

- **Single-shot post-pass closeout review, tiered bug grading, and execution-time budgets:** Replaces the multi-round blocking `closeout_review` loop and tamper-tracking state machine with an automatic, single-shot non-blocking post-pass review after `record_summary` that reuses unchanged per-target review snapshots and keeps finding IDs strictly monotonic across retries (#1422, #1427). Adds tiered bug evidence grading (`confirmed` vs `needs-review`) at close-out (#1344) and soft wrap-up preserving partial subagent progress before hard timeouts (#1343). Switches `--effort` (`quick` / `standard` / `thorough`) time limits to count local execution time rather than model API/TTFT wait, surfacing high API latency automatically as a report remark (#1413).
- **Auto model/provider defaults and dynamic thinking levels:** Infers built-in provider/model defaults (e.g. GLM/DeepSeek gateways) with seamless `:off` reasoning mapping so users do not need to hand-tune low-level thinking flags, and documents dynamic thinking effort across CLI help and user guides (#1410, #1415).
- **OpenHarmony build freshness, scope precision, and structured JSON-first gates:** Detects stale `build.ninja.d` dependencies before enforcing OpenHarmony `--fast-rebuild`, resolves wrapper `chdir` paths, excludes mock implementations from test targets, scopes `quick` accessors cleanly, and supports multi-callable and suffix-qualified C++ symbol matching (#1358, #1359, #1365, #1418, #1419, #1427). Eliminates unsound SHA-based file pinning, ad-hoc prose steers, write-time regex hard blocks, and Markdown-parsing gates in favor of JSON-first structured records and unified language-adapter boundaries (#1248–#1259, #1302–#1338, #1356, #1360, #1363).
- **ArkTS proof recovery, mini-HAP reliability, and witness consolidation:** Recovers missing Hypium case proofs atomically across batch runs (#1405), carries verified ArkTS recording correction hints between sibling properties (#1408), stabilizes mini-HAP runtime dependencies and recordable examples (#1333, #1340, #1404), and consolidates ArkTS witness routing, property input analysis, and symbol/import resolution (#1345, #1349, #1366, #1375, #1385, #1389, #1428, #1430).
- **Embedded `pi` 1.10.0, dependencies, and CI/governance:** Upgrades embedded `@earendil-works/pi-coding-agent` and `@earendil-works/pi-ai` to `1.10.0` (#1228, #1247, #1266), `pi-btw` to `0.10.1` (#1346, #1411), and pins `semver` `7.8.6` (#1351). Moves `kotlin-runtime` to the release gate, speeds up Windows smoke and bun/vitest parity CI, drops unused workflows, and codifies repo-wide file-necessity and ArkTS review rules in `AGENTS.md` / `REVIEW.md` (#1361, #1362, #1414, #1423–#1426).

### 中文

正式版。自 0.6.4 以来的变化：

- **单次后置收尾审查、缺陷证据分级与执行时长预算：**将原有的多轮阻断式 `closeout_review` 对抗闭环及防篡改状态机重构为 `record_summary` 落盘后自动触发的单次非阻断后置审查，支持按目标证据快照复用未变审查结果并保持发现编号单调递增，从根本上消除收尾死锁（#1422、#1427）。新增收尾阶段缺陷证据分级（`confirmed` 与 `needs-review`）（#1344），并在硬超时前触发软收尾以保留子代理的部分进展（#1343）。将 `--effort`（`quick` / `standard` / `thorough`）时长上限调整为仅计入本地执行耗时而排除模型 API 与首字等待时间，同时自动将显著的 API 延迟写入报告补充说明（#1413）。
- **内置模型参数自动推断与动态思考强度：**为 GLM、DeepSeek 等常见模型自动复用内置 Provider 参数与 `:off` 推理映射，无需手工配置底层 thinking 字段，并在命令行帮助与使用文档中明确动态思考强度默认策略（#1410、#1415）。
- **OpenHarmony 构建新鲜度判定、范围精度与 JSON 优先结构化门禁：**在强制 OpenHarmony `--fast-rebuild` 前校验 `build.ninja.d` 新鲜度并正确解析包装脚本 `chdir` 路径，自动排除 mock 实现并收紧 `quick` 档位存取器范围，支持多调用目标与带后缀限定符的 C++ 符号精确匹配（#1358、#1359、#1365、#1418、#1419、#1427）。全面清理基于 SHA 哈希的文件防篡改、临时文本引导、写入期正则硬拦截及 Markdown 解析门禁，统一收口为 JSON 优先结构化记录与清晰的语言适配器边界（#1248–#1259、#1302–#1338、#1356、#1360、#1363）。
- **ArkTS 回执恢复、Mini-HAP 稳定性与校验逻辑整合：**支持批量运行中原子化恢复缺失的 Hypium 用例回执（#1405），在同级性质间传递已验证的 ArkTS 记录修正提示（#1408），加固 Mini-HAP 运行时依赖与可记录示例处理（#1333、#1340、#1404），并整合 ArkTS 见证分发路由、性质输入分析及符号/导入解析模块（#1345、#1349、#1366、#1375、#1385、#1389、#1428、#1430）。
- **内置 `pi` 1.10.0、依赖更新与持续集成治理：**将随包内置的 `@earendil-works/pi-coding-agent` 与 `@earendil-works/pi-ai` 升级至 `1.10.0`（#1228、#1247、#1266），`pi-btw` 升级至 `0.10.1`（#1346、#1411），并固定 `semver` `7.8.6`（#1351）。将 `kotlin-runtime` 迁至发版门禁、加速 Windows 冒烟与 bun/vitest 对齐测试、移除冗余工作流，并在 `AGENTS.md` 与 `REVIEW.md` 中固化全仓文件必要性及 ArkTS PR 三问审稿规范（#1361、#1362、#1414、#1423–#1426）。

## 0.6.4 - 2026-12-09

### English

Stable release. Changes since 0.6.3:

- **Priority target queue, campaign resilience, and proxy normalization:** Adds a priority-ordered target queue so high-priority targets run first (#1120). Preserves `--effort` tiers across context compaction and `record_run`, isolates build-directory execution, extracts `WorkspaceLayout` and the native `OhMuslTestRunner` host tool, resolves cross-component workspace `callerEvidence` via `build.workdir`, eliminates glued headings in rendered Markdown artifacts, and gives a one-step fix for invalid `FUNCTION_INDEX.md` `Source path base` metadata (#1174, #1176, #1209). Improves recovery from awaiting-diagnosis stalls and silent model turns (#1148, #1150), and percent-encodes raw `#`, `@`, `/`, and `?` characters in proxy environment credentials (while stripping URL fragments idempotently) before dispatch (#1168, #1195, #1199).
- **Embedded `pi` 1.8.0 and auth/dependency updates:** Upgrades embedded `@earendil-works/pi-coding-agent` and `@earendil-works/pi-ai` to `1.8.0` (#1143), removes `google-ai-ultra` OAuth login support (#1144), and updates the transitive `minimatch` override to `11.0.10` (#1160).
- **ArkTS verification, HAR namespaces, and private `ohosTest` builds:** Enforces per-case Hypium scope validation with masked shared-effect auditing (#1192), recognizes local package and HAR namespace object/static calls and namespace re-exports (#1173, #1187, #1195), rejects ambiguous multi-array `Array.isArray` ownership in union recipes (#1203) and eager target loads in literal dynamic-import tests (#1199), and hardens branded-array argument checks, throw-literal analysis, bound-array generators, lowercase `object` records, regex discovery, annotation evidence, abstract-static and hidden-field writes, void-override effects, and dynamic-import verification (#1133, #1136–#1138, #1141, #1142, #1149, #1170, #1171, #1184, #1191). Automatically promotes dev-only `PandaCheck` into `dependencies` in disposable private `ohosTest` copies (#1202), preserves isolate output (#1157), and fixes `ohosTest` compiler evidence, app targets, private HAP logging, and `hdc` path encoding (#1152, #1163, #1165, #1169).
- **Modular architecture, governance, and CI:** Decomposes monolithic `src/` files into cohesive domain directories (`src/arkts/`, `src/campaign/`, `src/cli/`, `src/acp/`, `src/evidence/`, `src/gates/`, `src/report/`, `src/runner/`, `src/shared/`) and enforces Biome file-size, function-size, cognitive-complexity, and call-site `no-shell-exec` rules across all of `src/` (#1175, #1181–#1189, #1193). Adds `REVIEW.md`, risk-tiered maintainer approval and `.github/CODEOWNERS` routing (#1153, #1158, #1164, #1190), superseded PR CI auto-cancellation (#1154), and a path-filtered `Windows Smoke` workflow alongside test-suite deduplication (#1201).

### 中文

正式版。自 0.6.3 以来的变化：

- **优先级目标队列、测试任务稳健性与代理凭据规范化：**新增按优先级排序的目标队列，优先测试高价值目标（#1120）。在上下文压缩与 `record_run` 期间保留 `--effort` 档位、隔离构建目录执行、抽离 `WorkspaceLayout` 与原生 `OhMuslTestRunner` 宿主机工具，支持经 `build.workdir` 解析多仓跨组件 `callerEvidence`、消除工具渲染 Markdown 产物的标题粘连，并为无效 `FUNCTION_INDEX.md` `Source path base` 行提供一步修复指引（#1174、#1176、#1209）。改进等待诊断卡顿与静默模型轮次的恢复机制（#1148、#1150），并在任意分发前对代理环境变量凭据中的原始 `#`、`@`、`/`、`?` 进行百分号编码，同时幂等剥离 URL 片段（#1168、#1195、#1199）。
- **内置 `pi` 1.8.0 与鉴权/依赖更新：**将随包内置的 `@earendil-works/pi-coding-agent` 与 `@earendil-works/pi-ai` 升级至 `1.8.0`（#1143），移除 `google-ai-ultra` OAuth 登录支持（#1144），并将传递依赖 `minimatch` 覆盖版本升级至 `11.0.10`（#1160）。
- **ArkTS 核验增强、HAR 命名空间与私有 `ohosTest` 构建：**实施按用例独立的 Hypium 作用域校验与共享副作用掩码审计（#1192），识别本地包与 HAR 命名空间对象/静态方法调用及命名空间重导出（#1173、#1187、#1195），拦截联合类型中歧义多数组 `Array.isArray` 归属（#1203）及字面量动态导入测试中的提前加载（#1199），并加固品牌数组参数校验、抛出字面量分析、有界数组生成器、小写 `object` 记录、正则发现、注解证据、抽象静态与隐藏字段写入、`void` 重写副作用及动态导入验证（#1133、#1136–#1138、#1141、#1142、#1149、#1170、#1171、#1184、#1191）。在临时私有 `ohosTest` 副本中自动将仅开发态的 `PandaCheck` 提升至 `dependencies`（#1202），保留隔离构建输出（#1157），并修复 `ohosTest` 编译器证据、应用构建目标、私有 HAP 日志及 `hdc` 路径编码问题（#1152、#1163、#1165、#1169）。
- **模块化架构、代码治理与持续集成：**将 `src/` 下的超大单文件拆分为职责清晰的功能目录（`src/arkts/`、`src/campaign/`、`src/cli/`、`src/acp/`、`src/evidence/`、`src/gates/`、`src/report/`、`src/runner/`、`src/shared/`），并在全部 `src/` 范围启用 Biome 文件行数、函数行数、认知复杂度与调用点 `no-shell-exec` 门禁（#1175、#1181–#1189、#1193）。新增 `REVIEW.md`、分级维护者审批与 `.github/CODEOWNERS` 路由（#1153、#1158、#1164、#1190）、过期 PR CI 自动取消（#1154），以及按路径触发的精简版 `Windows Smoke` 工作流与冗余测试清理（#1201）。

## 0.6.3 - 2026-12-02

### English

Stable release. Changes since 0.6.2:

- **Declarative close-out gate registry, unified single-source helpers, and decoupled effort tiers:** Extracts all 13 close-out gates into a typed `CLOSEOUT_GATES` registry (`src/pbt-closeout-gates.ts`) enforced by a static liveness checker (`npm run check:liveness`) with AST bans on ad-hoc close-out `.push(...)` calls, finite-state CTL `AG EF terminal` verification, and real-code per-gate trigger, remediation, Stage-4 freeze, and scope-isolation witnesses (#1119, #1130). Decouples `--effort` (`quick` / `standard` / `thorough`) from hard wall-clock freezes so Stage-4 freeze and timeout clamping apply only when `--time-budget` is explicitly set (while preserving minimum `scan_modules` / `closeout_review` timeout floors), unifies `PLAN.md` `Skipped modules` matching across C++ operators, Ruby `?`/`!`, JS `$`, Kotlin backticked, and Unicode identifiers, allows collapsing duplicate entries inside set-like manifest fields while preserving imperative build statements and cyclic static-library link order, and pauses `RecordingGuard`'s correction clock across active builds and reviews (#1119).
- **OpenHarmony `x86_64_virt` user-space execution and diff change-surface precision:** Auto-injects and recognizes OpenHarmony `x86_64_virt` musl user-space test execution (`libc.so --library-path ...`) without a VM, discovers nested component `test/pbt/BUILD.gn` harnesses, and prioritizes freshly built `*_pbt_test` binaries across multi-product `out/` trees (#1119). Fixes `git diff -R` reverse-patch path stripping, blank-line deletion attribution, unapplied patch post-image reconstruction, and per-line enclosing-method attribution in `deriveChangeSurface` (#1119).
- **Chinese dictionary warnings no longer block records or close-out:** Coinage candidates from the shipped jieba dictionary (`词典查无此词`) are now surfaced as informational warnings in record tool replies and `zh_typography_fix` without consuming `RecordingGuard` retry budgets or delaying close-out; traditional forms, unknown characters, language, glossary, and AI-wording checks remain enforced (#1131).
- **ArkTS object/field/dispatch verification, SDK `hdc` auto-detection, and device resilience:** Adds bounded number-array draws and pre-call member-read guards for lowercase `object` parameters (#1113), recognizes private/hidden fields exercised through public readers across export forms (#1114), and validates two-slot `super` forwarding through base-class dispatch against independent draws (#1118). Auto-detects an executable `hdc` under the resolved DevEco/OpenHarmony SDK `toolchains` directory when `HDC` is unset and `PATH` has none (#1092), binds ArkTS build records and suite replays to the tested HAPs even behind a no-op `--build-cmd` (#1128), and pauses unattended launches on a target after three consecutive startup-only stalls while preserving preceding case progress (#1132).
- **Dependencies and CI:** Overrides transitive `minimatch` to `11.0.9` under `pi-coding-agent` to clear `npm audit` advisories (#1121) and relaxes ArkTS CLI help test timeouts for Windows process startup (#1123).

### 中文

正式版。自 0.6.2 以来的变化：

- **声明式收尾门禁注册表、单一事实源辅助函数统一与档位解耦：**将全部 13 项收尾检查抽离为带类型元数据的 `CLOSEOUT_GATES` 注册表，并由静态活性门禁（`npm run check:liveness`）强制实施过程式 `.push(...)` AST 禁令、有限状态 CTL `AG EF terminal` 校验及逐门禁真实代码见证检查（涵盖触发、单步修复可逆性、Stage-4 冻结让步与函数级作用域隔离）（#1119、#1130）。将 `--effort`（`quick` / `standard` / `thorough`）与挂钟硬超时解耦，仅在显式传入 `--time-budget` 时启用 Stage-4 冻结与剩余时间截断（同时保留 `scan_modules` 与 `closeout_review` 的最低超时下限）；统一 `PLAN.md` `Skipped modules` 对 C++ 运算符、Ruby `?`/`!`、JS `$`、Kotlin 反引号与 Unicode 标识符的精确匹配；允许在集合型构建清单字段内折叠完全相同的重复项（保留命令式语句与静态库循环链接顺序）；并在活跃构建与独立审查期间暂停 `RecordingGuard` 修正计时（#1119）。
- **OpenHarmony `x86_64_virt` 用户态直跑与补丁改动面归属精度：**自动注入并识别无需虚拟机的 OpenHarmony `x86_64_virt` musl 用户态测试执行（`libc.so --library-path ...`），支持发现子目录嵌套的 `test/pbt/BUILD.gn` 测试工程，并在多产品 `out/` 树中优先匹配最新构建的 `*_pbt_test` 二进制（#1119）。修复 `deriveChangeSurface` 对 `git diff -R` 反向补丁路径前缀剥离、空行删除归属、未应用补丁镜像重建及逐行包围方法归属的边界问题（#1119）。
- **中文词典未收录词提示不再阻塞记录与收尾：**随包 jieba 词典检出的生造词候选（`词典查无此词`）改为在记录工具返回结果与 `zh_typography_fix` 中作为参考提示展示，不再消耗 `RecordingGuard` 重试预算或阻塞收尾；繁体字、生僻字、语种、术语表及套话检查继续保持强制拦截（#1131）。
- **ArkTS 对象/隐藏字段/基类转发核验、SDK `hdc` 自动探测与设备防卡死：**支持小写 `object` 参数的有界数值数组生成与调用前成员读取校验（#1113），识别跨导出形式经公开读取方法覆盖的私有/隐藏字段（#1114），并基于独立采样校验经基类分发的双槽位 `super` 转发行为（#1118）。在未设置 `HDC` 且 `PATH` 无可用 `hdc` 时自动探测已解析 SDK `toolchains` 下具备执行权限的 `hdc`（#1092），支持在无操作产品构建命令下将 ArkTS 构建记录与复现命令绑定至实测 HAP（#1128），并在同一目标设备连续三次仅启动运行器而无用例进展时暂停无人值守启动（同时保留先前的用例进度）（#1132）。
- **依赖安全与持续集成：**将 `pi-coding-agent` 传递依赖中的 `minimatch` 覆盖升级至 `11.0.9` 以消除安全审计告警（#1121），并放宽 Windows 进程启动场景下 ArkTS 命令行帮助测试的超时阈值（#1123）。

## 0.6.2 - 2026-12-01

### English

Stable release. Changes since 0.6.1:

- **Google AI Ultra OAuth and Antigravity CLI (`--agent agy`) ACP support:** Adds the `google-ai-ultra` OAuth provider (`fmbot-pbt auth login google-ai-ultra`, `fmbot-pbt setup`, and `/login` in the TUI) with local/headless PKCE sign-in, automatic token refresh, and proxy support (#1110). `--engine acp` now accepts `--agent agy` (and auto-detects `agy` when no Claude-compatible agent is installed) to run headless campaigns through Google Antigravity CLI with the same guards, steers, and MCP record tools (#1112).
- **Host skill renamed to `pbt-test` with Antigravity support:** `fmbot-pbt skill-install` and `skill-uninstall` now install `pbt-test` (automatically cleaning up legacy `pi-pbt-dev` directories), honor `FMBOT_PBT_BIN`, and support `--host agy` (`~/.agents/skills/pbt-test` or `<repo>/.agents/skills/pbt-test`) alongside `claude`, `opencode`, `codex`, and `all` (#1116).
- **Stateful automaton cluster gate and selective C/C++ FuzzTest / `ohos_fuzztest` support:** Groups coupled lifecycle/container methods from `SYMBOL_INDEX.json` into stateful clusters requiring at least one `state_machine` property (or an explicit `stateful_exempt` rationale), and adds selective Google FuzzTest (`FUZZ_TEST`) and OpenHarmony `ohos_fuzztest` / `host_product` GTest-hosted libFuzzer support alongside RapidCheck (#1107, #1108). Fixes `tree-sitter` parsing on source files >=32 KiB, merges split `include/` and `src/` stateful clusters, and resolves OpenHarmony workspace callers during reachability checks (#1109).
- **ArkTS suite batching and receipt-backed final suite replay:** Batches ArkTS Hypium suite verification without widening `--func` / `--test-class` selectors (#1097), derives `reproduction.finalSuites` in `report.json`, `REPORT.md`, and `REPORT.html` from accepted final HAP deployment receipts while retracting stale commands (#1104), and separates PandaCheck conformance fixtures from shipped skill files (#1096).
- **Documentation gate and dependencies:** Enforces line, character, and block-size budgets across all published guides in `PUBLIC_DOCS`, replaces legacy benchmark/plugin directories with a self-hosted E2E campaign smoke workflow, and upgrades `cross-spawn` to `7.1.2` (#1111, #1116).

### 中文

正式版。自 0.6.1 以来的变化：

- **Google AI Ultra OAuth 登录与 Antigravity CLI（`--agent agy`）ACP 支持：**新增 `google-ai-ultra` OAuth 服务商（支持 `fmbot-pbt auth login google-ai-ultra`、`fmbot-pbt setup` 与交互界面 `/login`），内置本地回调与无头手动粘贴 PKCE 登录、令牌自动刷新及企业代理支持（#1110）。`--engine acp` 新增 `--agent agy`（未安装 Claude 系客户端时自动探测 `agy`），通过 Google Antigravity CLI 运行无人值守测试并复用相同的拦截、引导与 MCP 记录工具（#1112）。
- **宿主技能更名为 `pbt-test` 并支持 Antigravity：**`fmbot-pbt skill-install` 与 `skill-uninstall` 安装的技能统一更名为 `pbt-test`（安装/卸载时自动清理旧 `pi-pbt-dev` 目录），优先使用 `FMBOT_PBT_BIN`，并在 `claude`、`opencode`、`codex`、`all` 之外新增 `--host agy`（安装至 `~/.agents/skills/pbt-test` 或 `<仓库>/.agents/skills/pbt-test`）（#1116）。
- **状态机方法簇门禁与 C/C++ FuzzTest / `ohos_fuzztest` 按需支持：**基于 `SYMBOL_INDEX.json` 识别共享状态的生命周期/容器方法簇，要求每簇至少设计一条 `state_machine` 性质（或附源码依据登记 `stateful_exempt`），并在 RapidCheck 之外支持按需选用 Google FuzzTest（`FUZZ_TEST`）与 OpenHarmony `ohos_fuzztest` / `host_product` GTest 托管 libFuzzer（#1107、#1108）。修复 >=32 KiB 源文件的 `tree-sitter` 解析截断、合并跨 `include/` 与 `src/` 的状态机方法簇，并支持在可达性校验中检索 OpenHarmony 工作区调用方（#1109）。
- **ArkTS 套件批量核验与基于终态回执的整套复现命令：**支持在不扩大 `--func` / `--test-class` 选择范围的前提下批量核验 ArkTS Hypium 测试套件（#1097），从最终部署通过的 HAP 回执推导 `report.json`、`REPORT.md` 与 `REPORT.html` 中的 `reproduction.finalSuites` 整套复现命令并自动撤回失效命令（#1104），同时将 PandaCheck 一致性测试夹具与随包发布的技能文件解耦（#1096）。
- **全量公开文档门禁与依赖更新：**将 `PUBLIC_DOCS` 中全部用户文档纳入行数、字符数与段落体积门禁，移除旧基准与插件目录并替换为自托管 E2E 测试任务看护工作流，同时将 `cross-spawn` 升级至 `7.1.2`（#1111、#1116）。

## 0.6.1 - 2026-11-30

### English

Stable release. Changes since 0.6.0:

- **Time-budgeted completeness workflow and symbolic pre-sliced scanning:** `build-run` and `hook-run` accept `--time-budget <duration>` (`PBT_TIME_BUDGET`, e.g. `30m`, `1h`) to pace scan, property authoring, continuation, and close-out review against a wall-clock budget. `scan_modules` pre-slices source files into symbol-bounded subagent batches, writes `SYMBOL_INDEX.json` (`P0` / `P1` / `excluded`), and records a four-layer completeness scorecard in `report.json`, `REPORT.md`, and `REPORT.html` (#1102).
- **Bundled native `tree-sitter` grammars and static reachability:** Ships native N-API `tree-sitter` grammars across all release platforms for C, C++, Rust, Go, Python, Java, Kotlin, JavaScript/TypeScript, and ArkTS (`tree-sitter-arkts`), computing static call-graph reachability (`entryPoints`, `publicApis`, `reachableInternal`, `unreachedInternal`) directly into `SYMBOL_INDEX.json` (#1103).
- **Full user invocation in final reports and C++ bug-record precision:** `report.json` (`run.invocation`), `REPORT.md`, and `REPORT.html` now record and render the caller's complete invocation (entry and session mode, credential-redacted CLI command line, in-session or `watch` child command, structured CLI parameters, and verbatim interactive/CLI prompts) across `resume` and `finalize`, while spilling large `--prompt-file` inputs off `process.env`. `record_bug` template-text validation now accepts multi-word C/C++ type specifiers, generic parameter lists (`<unsigned char>`, `<typename T>`), and `TODO` comments inside unified `diff` fences (#1105).
- **ArkTS receipt binding, scope-scan reuse, and tooling:** Binds ArkTS Hypium case receipts and final app digests to the final deployed app/test HAP pair across test modules, invalidates stale test-only receipts after app reinstalls, checks sibling suite receipts before settling, and shares offset-preserving ArkTS source masking (#1091, #1101). Reuses verified scope-scan analyses with a bounded source index, guards parsed function-index row counts in the coverage footer, and updates Biome to 2.6.8, TypeScript to 7.0.2, and Vitest to 5.1.1 (#1098, #1099, #1100).

### 中文

正式版。自 0.6.0 以来的变化：

- **时间预算完备性工作流与符号预切片扫描：**`build-run` 和 `hook-run` 支持 `--time-budget <时长>`（`PBT_TIME_BUDGET`，如 `30m`、`1h`），按挂钟时间预算统筹扫描、性质编写、续跑与收尾审查阶段。`scan_modules` 将源文件按符号边界预切片分发给子代理，生成 `SYMBOL_INDEX.json`（`P0` / `P1` / `excluded` 分级），并在 `report.json`、`REPORT.md` 与 `REPORT.html` 中输出四层完备性评分卡（#1102）。
- **随包内置原生 `tree-sitter` 语法器与静态可达性分析：**全平台发布包内置 C、C++、Rust、Go、Python、Java、Kotlin、JavaScript/TypeScript 与 ArkTS（`tree-sitter-arkts`）原生 N-API `tree-sitter` 解析器，在扫描阶段静态构建调用图并把可达性分类（`entryPoints`、`publicApis`、`reachableInternal`、`unreachedInternal`）写入 `SYMBOL_INDEX.json`（#1103）。
- **最终报告展示完整用户指令与 C++ 缺陷记录精度优化：**`report.json`（`run.invocation`）、`REPORT.md` 与 `REPORT.html` 新增 `用户指令` 章节，完整记录并渲染运行模式、脱敏后的命令行、会话内或 `watch` 子命令、结构化参数列表及交互式/命令行 Prompt 原文，跨 `resume` 与 `finalize` 保持一致并将超大 `--prompt-file` 落盘以避免环境变量溢出。修复 `record_bug` 模板占位符校验对 C/C++ 多词基础类型、模板参数（如 `<unsigned char>`、`<typename T>`）及统一 `diff` 代码块内 `TODO` 注释的误判（#1105）。
- **ArkTS 设备回执绑定、范围扫描复用与工具链升级：**将 ArkTS Hypium 用例回执与应用摘要严格绑定到最终部署的应用/测试 HAP 组合，应用重装后自动失效旧的仅测试回执，收尾前核验同级测试套件回执，并统一保留字节偏移的 ArkTS 源码掩码逻辑（#1091、#1101）。支持复用经校验的范围扫描结果并返回有界源码索引，加固覆盖率页脚函数表行数解析，并将开发工具链升级至 Biome 2.6.8、TypeScript 7.0.2 与 Vitest 5.1.1（#1098、#1099、#1100）。

## 0.6.0 - 2026-11-28

### English

Stable release. Changes since 0.5.1:

- **Interactive model setup and self-describing CLI help:** `fmbot-pbt setup` (and `/setup` in the TUI via bundled `pi-setup`) guides custom and built-in provider configuration interactively, and interactive startup prompts for setup when no model is configured (#1042). `fmbot-pbt --help`, `<subcommand> --help`, and `fmbot-pbt help <subcommand>` document every subcommand, flag, and exit code without writing config or cache files (#1007, #1079).
- **Three usage modes and ACP auto-detection:** The usage guides now cover full-repository campaigns alongside development-time `/skill:pbt-build-run` and `hook-run` merge-request gates (#1031, #1045, #1093). `--engine acp` auto-detects `codeagent` installations in addition to Claude Code (#1047).
- **PandaCheck 0.1.4 and expanded ArkTS support:** Ships verified PandaCheck 0.1.4, lowering the HAR `compatibleSdkVersion` floor to API 20 and removing the HAR API override (#939, #1003, #1006, #1014, #1016). Adds ArkTS support for default class and singleton receivers (#994), representative bounded inputs for bare `Object` parameters (#1078), direct method dispatch through base-class parameters using concrete source-owned subclasses (#1083), namespace-owned object properties (#975), and V1 `@Observed` / headless V2 `@ObservedV2` model validation (#971, #972).
- **ArkTS signing, build recovery, and device verdicts:** `--sign-profile` is now the single signing policy flag while preserving inherited project signing profiles (#974, #1022, #1027). Hardens warm `ohosTest` packaging, Hvigor wrapper recovery, isolate bytecode checks, const-named Hypium case receipts, unnamed-failure rejection, and repeated-stall pause/diagnostics (#949–#965, #1000–#1004, #1012, #1052, #1053, #1060, #1068–#1070).
- **Campaign resilience, scan, and diff coverage:** Preserves record corrections across compaction, queued turns, and provider context overflows, and writes a Markdown handoff when blocked corrections are parked (#947, #968, #1011, #1015, #1020, #1025, #1054, #1059). Rejects truncated Gradle XML (#1065), dangling-symlink or reused-PID campaign locks (#1063), empty `--func` (#970), and unsupported `scan --module` (#1033). Fixes `watch --fetch` origin tracking and prompt argument order (#995, #1036), Git-quoted paths, and `coverage --diff` matching (#982–#996, #1039, #1041, #1048).
- **Dependencies and runtime:** Embedded `pi` is 1.7.0 (`pi-btw` 0.8.1, `pi-setup` 0.2.1, `pi-subagents` 0.90.0); shipped ripgrep is 16.0.0 and fast-check is 4.11.0 (#1013, #1037, #1077, #1094).

### 中文

正式版。自 0.5.1 以来的变化：

- **交互式模型配置与自描述命令行帮助：**新增 `fmbot-pbt setup` 子命令（以及交互界面内随包集成的 `pi-setup` `/setup` 命令），支持交互式配置自定义或内置模型服务商，首次启动未配置模型时自动引导设置（#1042）。`fmbot-pbt --help`、`<子命令> --help` 与 `fmbot-pbt help <子命令>` 覆盖全部子命令、参数和退出码说明，且不会写入任何配置或缓存文件（#1007、#1079）。
- **三种使用模式与 ACP 自动探测：**使用指南完整涵盖边开发边测（`/skill:pbt-build-run`）、MR 门禁（`hook-run`）与整仓自然语言性质测试三种模式（#1031、#1045、#1093）。`--engine acp` 在 Claude Code 之外支持自动探测 `codeagent`（#1047）。
- **PandaCheck 0.1.4 与 ArkTS 特性扩展：**随包升级经校验的 PandaCheck 0.1.4，将 HAR 的 `compatibleSdkVersion` 下限降至 API 20 并移除旧的 HAR API 覆盖参数（#939、#1003、#1006、#1014、#1016）。新增默认类与单例接收者支持（#994）、裸 `Object` 参数的有界代表性输入生成（#1078）、通过源码具体子类构造并经基类参数直接分发的重写方法验证（#1083）、命名空间下对象性质记录（#975），以及 V1 `@Observed` 与无界面 V2 `@ObservedV2` 模型验证（#971、#972）。
- **ArkTS 签名、构建恢复与设备判定：**签名策略参数统一收敛为 `--sign-profile`，同时保留项目继承的签名配置（#974、#1022、#1027）。加固增量 `ohosTest` 打包、Hvigor 包装脚本恢复、隔离包字节码核验、常量命名的 Hypium 用例回执、未具名失败拦截，以及目标设备连续卡住时的暂停与诊断（#949–#965、#1000–#1004、#1012、#1052、#1053、#1060、#1068–#1070）。
- **测试任务稳健性、扫描与增量覆盖率：**在上下文压缩、排队轮次与服务商上下文溢出恢复期间保留记录修正状态，并在搁置受阻修正项时写出 Markdown 交接说明（#947、#968、#1011、#1015、#1020、#1025、#1054、#1059）。拦截截断的 Gradle XML 结果（#1065）、悬空符号链接或复用 PID 的工作区锁（#1063）、空 `--func` 参数（#970）以及独立 `scan` 不支持的 `--module` 参数（#1033）。修复 `watch --fetch` 远端跟踪与提示词参数顺序（#995、#1036）、Git 转义路径解析及 `coverage --diff` 匹配（#982–#996、#1039、#1041、#1048）。
- **依赖与运行时：**内置 `pi` 更新至 1.7.0（`pi-btw` 0.8.1、`pi-setup` 0.2.1、`pi-subagents` 0.90.0）；随包工具升级至 ripgrep 16.0.0 与 fast-check 4.11.0（#1013、#1037、#1077、#1094）。

## 0.5.1 - 2026-11-21

### English

Stable release. Changes since 0.4.0:

- **CLI migration:** `build-run`, `hook-run` and `watch` take `--target` (the file or directory to test) and `--build-dir` (where the build command runs). For `build-run`, replace `--workdir X --repo R --scope S` with `--build-dir X --target R/S`. On `hook-run` and `watch`, rename `--workdir` to `--scratch-dir` (this directory is deleted and recreated) and `--build-workdir` to `--build-dir`. Use `hook-run --whole` instead of `hook-run --target scope`. Both MCP tools, `pbt_start` and `pbt_watch_start`, require `target`. Only `pbt_start` accepts `build_dir` and `whole` (#860).
- **ArkTS migration:** remove `--no-isolate` to test in the original project; use `--isolate` for a single function in a mini HAP. The CLI and in-session tool reject the old flag with exit `2` before starting a build (#921, #924).
- ArkTS packages ship PandaCheck 0.1.3 as a checksum-verified bytecode HAR; no separate download or source build is needed. It requires API 26 or later on the SDK, device and consuming product (`compatibleSdkVersion`), and `buildOption.strictMode.useNormalizedOHMUrl: true`. Source campaigns check the SDK, build and device install before designing properties. Existing product settings are not silently raised (#803, #913, #914, #925). New HAP runs preserve multiline counterexamples in device results; older, truncated logs cannot be reconstructed (#936, #938).
- PandaCheck now rejects zero trials instead of reporting a pass. Its boolean generator no longer gets stuck on `false` for the affected seed. Generated HAP properties preserve element types, exercise their declared length ranges and sample bounded integers across the full interval (#922, #923, #926, #937).
- `arkts-test` retains named Hypium outcomes even when class-run logs drop case names. Generated isolates include the reporter; existing signed HAPs are not changed. Missing names or conflicting reports are not proof of a pass. Headless Pi source campaigns can opt into `--recover-missing-cases`; `--recover-max-cases` limits eligible attempts (default `3`) (#881, #882, #892, #912, #920).
- `build-run` and `hook-run` can use Claude Code without a pi provider key via the experimental headless `--engine acp`. In the pi TUI, `/continue` resumes an interrupted campaign. A headless whole-repo run can set aside a blocked record and continue unrelated modules; unresolved findings still prevent verified delivery (exit `2`) (#786, #876, #893, #902).
- Bug pages now lead with the description, cause, suggested fix and impact. `record_bug` requires `description` and `reachability` for new bugs; older reports still render. The release archives include native clipboard support for the TUI (#820, #822).
- Embedded pi is 1.6.0; CI and release binaries use Bun 1.4.5 (#906, #915).

### 中文

正式版。自 0.4.0 以来的变化：

- **命令行迁移：**`build-run`、`hook-run` 和 `watch` 用 `--target` 指定被测文件或目录，用 `--build-dir` 指定构建命令的运行目录。`build-run` 的 `--workdir X --repo R --scope S` 改为 `--build-dir X --target R/S`。`hook-run` 和 `watch` 的 `--workdir` 改为 `--scratch-dir`（该目录会被删除后重建），`--build-workdir` 改为 `--build-dir`。`hook-run --target scope` 改为 `hook-run --whole`。MCP 的 `pbt_start` 和 `pbt_watch_start` 都必须传 `target`；只有 `pbt_start` 接受 `build_dir` 和 `whole`（#860）。
- **ArkTS 迁移：**在原项目中测试时删掉 `--no-isolate`；要在独立的小型 HAP 中测试单个函数，使用 `--isolate`。命令行和会话内工具收到旧参数都会在构建前退出，退出码为 `2`（#921、#924）。
- 随包提供经校验的 PandaCheck 0.1.3 字节码 HAR，无需另行下载或从源码构建。SDK、设备和使用该包的产品（`compatibleSdkVersion`）均须达到 API 26，并启用 `buildOption.strictMode.useNormalizedOHMUrl: true`。ArkTS 源码测试会先核对 SDK、执行构建并验证设备安装，再设计性质；不会自动调高现有产品的版本配置（#803、#913、#914、#925）。新的 HAP 测试会在设备结果中完整保留多行反例；旧日志中已截断的反例无法还原（#936、#938）。
- PandaCheck 不再把零次试验判为通过，也修复了特定种子下布尔生成器只取 `false` 的问题。生成的 HAP 测试保留元素类型，按声明的长度范围取样，并在有界整数的整个区间内取样（#922、#923、#926、#937）。
- `arkts-test` 在按类运行的日志遗漏用例名时仍可保留 Hypium 记录的具名结果。生成的隔离 HAP 自带报告器；已有的签名 HAP 不会被修改。缺少用例名或记录互相冲突，均不能判为通过。无界面 pi 源码测试可用 `--recover-missing-cases` 重跑缺失用例；`--recover-max-cases` 限制符合条件的重跑次数（默认 `3`）（#881、#882、#892、#912、#920）。
- `build-run` 和 `hook-run` 可通过实验性的无界面参数 `--engine acp` 使用 Claude Code，无需 pi 服务商密钥。pi 交互界面可用 `/continue` 继续中断的测试。无界面整仓测试可暂时搁置一条受阻的记录，继续测试无关模块；只要问题仍未解决，就不能判为测试完成，退出码为 `2`（#786、#876、#893、#902）。
- 缺陷页面先展示问题描述、根因、修复建议和影响。新缺陷的 `record_bug` 记录须填写 `description` 和 `reachability`；旧报告仍可渲染。发布包内含交互界面的原生剪贴板支持（#820、#822）。
- 内置 pi 更新至 1.6.0；CI 和发布二进制使用 Bun 1.4.5（#906、#915）。

## 0.5.0-beta.4 - 2026-11-19

### English

Test build (pre-release). The stable download links still serve 0.4.0.

- ArkTS `arkts-test` checks all run-correlated Hypium reports received before the hard deadline, even if the last poll wakes at the cutoff. Conflicting summaries return exit `2` (inconclusive) instead of reusing an earlier pass, and named completions received after the deadline do not count as evidence (#881). The original physical-device report remains open (#875).
- `build-run --recover-missing-cases --recover-max-cases N` caps eligible ArkTS case recovery attempts (default `3`). Missing or ambiguous routes do not consume the budget or block verified routes. Remaining gaps are grouped, with manual rerun commands where a case can be selected (#882).

### 中文

测试版（预发布）。正式版下载链接仍指向 0.4.0。

- ArkTS `arkts-test` 在最后一次轮询到达总截止时间时，仍会核对截止前收到且能关联到本次运行的全部 Hypium 记录。摘要冲突时退出 `2`（无法判定），不沿用较早的通过结果；超时后收到的具名用例完成记录不计入证据（#881）。最初的真机问题仍待验证（#875）。
- `build-run --recover-missing-cases --recover-max-cases N` 限制符合条件的 ArkTS 缺失用例重跑次数（默认 `3`）。找不到运行路径或无法确定唯一路径的用例，不占用额度，也不阻止已核验路径的用例重跑。剩余缺口分组列出，可按用例选择时给出手动重跑命令（#882）。

## 0.5.0-beta.3 - 2026-11-19

### English

Test build (pre-release). The stable download links still serve 0.4.0.

- **Breaking: `build-run`, `hook-run` and `watch` take `--build-dir` and `--target`.** `--build-dir` is where the build command runs; `--target` is the directory or file under test, and its git repository is found from it. `--repo`, `--scope`, `--workdir` and `--build-workdir` are removed and refused with the replacement named; hook-run's disposable directory is `--scratch-dir` and `--target scope` is `--whole`. Migrate `--workdir X --repo R --scope S` to `--build-dir X --target R/S`. MCP `pbt_start`/`pbt_watch_start` take `target`, `whole` and `build_dir` and refuse unknown fields (#860).
- Every path is checked before anything runs: the build directory, the target's repository and `--out` must be readable and writable (proven by creating a file), a `./script` build command must exist and be executable, and the target must not lie inside a directory hook-run cleans. A refused argument exits `2` with the flag, path and reason (#860).
- A relative `--diff` is looked up in the current directory, the target's repository and the build directory; the error lists the paths checked. The build-run skill maps 构建命令 / 构建目录 / 测试目录 / diff straight to flags instead of exploring (#859, #860).
- `/continue` resumes an interrupted campaign in the TUI (#876).
- Headless build-run can reopen the same session after a provider interruption: `--auto-resume-attempts` and `--auto-resume-wait` tune it, the options also work from a terminal, and Ctrl-Z/`fg` suspend and continue the worker with the shell job (#838, #847, #855, #867). Provider stream aborts are told apart from cancellation (#839).
- ArkTS: `--recover-missing-cases` reruns only missing device cases at close-out; one diagnostic per missing case with a copyable `arkts-test --class` command; stalled device tests time out (`--idle-timeout-ms`); close-out checks verified receipts after resume; V1 `@Observed` models are tested in the consuming HAP; headless `@ObservedV2` properties can be recorded; device-run registrations share one validator (#848, #841, #862, #864, #843, #840, #837, #846, #868).
- Record tools state the campaign language in every prose field and report every gate in one refusal; a refused summary names the caveat correction without dropping its evidence (#854, #869, #877).
- Standalone `scan` discovers `.ets` exports (#826).
- Extracted asset caches unused for two days are removed when a new version extracts (#827).
- Docs: whole-repository module checkpoints; blocked ArkUI validation records (#842, #845, #821, #828, #829).
- pi stays at 1.5.2; Bun at 1.4.4.

### 中文

测试版（预发布）。正式版下载链接仍指向 0.4.0。

- **不兼容变更：`build-run`、`hook-run`、`watch` 改用 `--build-dir` 和 `--target`。** `--build-dir` 是构建命令的运行目录；`--target` 是被测目录或文件，所在 git 仓库自动找出。`--repo`、`--scope`、`--workdir`、`--build-workdir` 已移除，使用时报错并给出替代参数；hook-run 会被清空的临时目录改名为 `--scratch-dir`，`--target scope` 改为 `--whole`。迁移示例：`--workdir X --repo R --scope S` 改为 `--build-dir X --target R/S`。MCP 的 `pbt_start`/`pbt_watch_start` 改用 `target`、`whole`、`build_dir`，并拒绝未知字段（#860）。
- 开跑前检查所有路径：构建目录、被测仓库和 `--out` 必须可读写（实际创建文件确认），`./脚本` 形式的构建命令必须存在且可执行，被测目录不能位于 hook-run 会清空的目录中。参数被拒绝时退出 `2`，并说明参数、路径和原因（#860）。
- 相对路径的 `--diff` 依次在当前目录、被测仓库和构建目录中查找，找不到时列出查过的路径。build-run skill 直接把构建命令、构建目录、测试目录和补丁对应到参数，不再四处探查（#859、#860）。
- TUI 中可用 `/continue` 继续中断的测试任务（#876）。
- 无界面 build-run 遇到服务商中断时可重新打开同一会话：用 `--auto-resume-attempts`、`--auto-resume-wait` 调整，从终端启动也可用；Ctrl-Z/`fg` 会随 shell 作业一起暂停和继续 worker（#838、#847、#855、#867）。服务商流中止与用户取消分开记录（#839）。
- ArkTS：`--recover-missing-cases` 在收尾时只重跑缺失的设备用例；每个缺失用例给出一条诊断和可直接复制的 `arkts-test --class` 命令；设备测试卡住时超时（`--idle-timeout-ms`）；续跑后收尾按已核验的回执检查；V1 `@Observed` 模型在使用它的 HAP 中测试；可记录无界面的 `@ObservedV2` 性质；设备运行登记共用一个校验器（#848、#841、#862、#864、#843、#840、#837、#846、#868）。
- 记录工具在每个文字字段中说明测试任务的语言，一次拒绝列出所有未通过的检查；摘要被拒时指出要更正的设计说明，不丢弃其证据（#854、#869、#877）。
- 独立的 `scan` 能发现 `.ets` 导出（#826）。
- 新版本解压资源时，删除两天未用的旧解压目录（#827）。
- 文档：整仓按模块的检查点；ArkUI 验证受阻的记录（#842、#845、#821、#828、#829）。
- pi 仍为 1.5.2，Bun 仍为 1.4.4。

## 0.5.0-beta.2 - 2026-11-18

### English

Test build (pre-release). The stable download links still serve 0.4.0.

- **Bug reports read the way testers read them.** Each bug now opens with its description, then root cause analysis (with the offending code), suggested fix (text and diff), impact and reachability, then how to reproduce it; the test method (property, contract and caller evidence, framework output) is folded below. REPORT.md adds a bugs-at-a-glance table after the summary and moves depth, build, scope, review and coverage to a "How it was tested" section after the bugs. The conclusion opens with a verdict computed from the records. The formal statement stays in PROPERTIES.md and each bug links to its entry. Chinese bug pages use full-width label colons and translated severity (#822).
- `record_bug` requires two new fields: `description` (the function, the input or condition, actual against expected, with a `file:line`, no test-method words) and `reachability` (the production scenario, citing a location the caller evidence already gives). Reports recorded before this release still validate and render (#822).
- **Copy works in the interactive TUI.** Release archives carry the pi-tui clipboard addon under `native/`, beside the executable; `install.sh` installs it there. Before, selecting text in fullscreen mode copied nothing wherever pbcopy/clip/xclip/OSC 52 were unavailable. On macOS run `xattr -dr com.apple.quarantine .` in the extracted directory. `install.sh` also no longer fails on macOS when `/usr/local/bin/tools` does not exist (#820).
- A provider that denies access to the selected model (`503 auth_unavailable`) is reported as such, and `resume` does not relaunch an unchanged campaign against it (#819).
- An interrupted campaign says whether to run `fmbot-pbt finalize --out <dir>` after it ends, or what still blocks it (#815).
- ArkTS: an explicitly requested rerun of an empty selection links to the original run instead of failing it; Hypium failures without a PandaCheck witness keep the case identity and logs; counterexamples survive input mutation; boundary seeds no longer freeze generation; isolation keeps literals while cleaning imports (#817, #818, #795, #799, #793).
- Campaign phase inference is shared by model routing, compaction and managed runs (#800); shell parsing is its own module (#802).
- Docs: incremental ArkUI support roadmap (#816).
- pi stays at 1.5.2; Bun at 1.4.4.

### 中文

测试版（预发布）。正式版下载链接仍指向 0.4.0。

- **缺陷报告按测试人员的阅读顺序排列。** 每个缺陷先写问题描述，然后是根因分析（含问题代码）、修复建议（文字和 diff）、影响范围、可达性分析，再给复现方法；测试方法（对应性质、性质来源、调用方证据、框架原始输出）折叠在最后。REPORT.md 在摘要后加了缺陷一览表，测试深度、构建、改动范围、复核和覆盖证据移到缺陷之后的"测试过程"一节。结论以根据记录算出的判定开头。形式化规约只放在 PROPERTIES.md，每个缺陷链接到对应条目。中文缺陷页的字段标签改用全角冒号，严重性显示为中文（#822）。
- `record_bug` 新增两个必填字段：`description`（哪个函数、什么输入或条件、实际与应当的行为，带 `file:line`，不写测试方法用语）和 `reachability`（生产环境中的触发场景，引用调用方证据里已有的位置）。本版本之前记录的报告仍能通过校验并正常渲染（#822）。
- **交互界面可以复制了。** 发布包在可执行文件旁的 `native/` 目录带上 pi-tui 的剪贴板模块，`install.sh` 会一并安装。此前在全屏模式下选中文字，只要 pbcopy、clip、xclip 或 OSC 52 不可用，就什么也复制不到。macOS 上请在解压目录执行 `xattr -dr com.apple.quarantine .`。另外修复了 `install.sh` 在 macOS 上 `/usr/local/bin/tools` 不存在时安装失败的问题（#820）。
- provider 拒绝访问所选模型（`503 auth_unavailable`）时会明确报出原因，`resume` 不会原样重启 campaign（#819）。
- campaign 中断时会说明是否应在其结束后运行 `fmbot-pbt finalize --out <目录>`，或者还缺什么（#815）。
- ArkTS：显式请求的空选择重跑会关联到原运行而不判失败；没有 PandaCheck 反例的 Hypium 失败保留用例标识和日志；输入被修改时反例不丢；边界种子不再卡住生成；隔离清理导入时保留字面量（#817、#818、#795、#799、#793）。
- 模型路由、上下文压缩和托管运行共用同一份阶段判断（#800）；shell 解析拆成独立模块（#802）。
- 文档：ArkUI 支持的分阶段路线图（#816）。
- pi 仍为 1.5.2，Bun 仍为 1.4.4。

## 0.5.0-beta.1 - 2026-11-17

### English

Test build (pre-release). The stable download links still serve 0.4.0.

- **ACP engine (experimental).** `build-run` and `hook-run` take `--engine acp` to drive Claude Code (or a build of it, via `CLAUDE_CODE_EXECUTABLE`) through the `claude-agent-acp` adapter instead of pi. No pi provider key is needed; the model is whatever Claude Code uses (`--model` passes one through). Guards, steers, record tools and close-out gates run the same code as under pi: guards become PreToolUse decisions, steers ride PostToolUse and Stop, the record tools are served over MCP by `fmbot-pbt campaign-tools`, and the close-out review and scan workers run as read-only child sessions. Headless only (no `--tui`/`--mode`); `--thinking` and `PBT_PHASE_MODELS` do not apply; no API performance section. `PBT_ACP_TRACE=<file>` records the protocol traffic. See docs/acp.md (#786).
- A JS or Python project's own test runner (`npm test`, `npx vitest`, `node --test`, `pytest`, `python -m pytest`, …) now counts as its build/test run, so the COVERAGE.md and close-out gates no longer claim such a campaign "never ran the project's build/test command". `go test`/`go build` count like cargo (#788).
- **Rendered reports keep their line breaks.** REPORT.md, the bug pages and PROPERTIES.md put every labelled field in its own paragraph, start multi-line and fenced values (the suggested-fix diff) below their label, and keep the lines a value was written with. Before, a Markdown viewer showed the summary and each bug as one run-on paragraph and the fix diff as plain text. Every renderer is now checked against generated values (#796).
- **AI-flavoured wording is refused.** Chinese and English record prose is checked against a list of model tells (赋能、至关重要、值得注意的是、综上所述、不仅……更……, coinages such as 停驻、撤账; delve, "it's worth noting"); the record tool says what to write instead. Code, quoted text and technical senses (闭环控制) are exempt (#796).
- Campaigns can no longer terminate their own process tree; stale device evidence is reconciled and a resumed campaign holds a lease on its checkout (#785, #780).
- Scans fail closed when oversized, and HAP metadata errors name the file (#776).
- Windows: campaign failures and resumable evidence are preserved, PandaCheck HARs are prepared without Python, and Calculator-style builds are hardened (#769, #764, #766).
- ArkTS: stricter coverage evidence (positional generators, compound reachability, escaped arrays and aliased fields are rejected as decoys), typed numeric field and generic recipes, renamed default-function imports, default-export inventory scoring, device verdict recovery and system signing, and isolation fixes (`.ts` scopes, installed hvigor, bare imports, AppScope substitution, HAR aliases) (#758, #761–#765, #767, #772, #774, #775, #777, #778, #783).
- Release tags `vX.Y.Z-<label>` are published as pre-releases here and on the public mirror (#787).
- Docs: the first test uses the default workflow and build-run; installation verification focuses on the first run; ArkTS prerequisites and backend guidance consolidated (#759, #770, #771, #789).
- Updated: biome, MCP SDK, fast-xml-parser, mdast, @types/node (#757). pi stays at 1.5.2.

### 中文

测试版（预发布）。正式版下载链接仍指向 0.4.0。

- **ACP 引擎（实验性）。** `build-run` 和 `hook-run` 支持 `--engine acp`，通过 `claude-agent-acp` 适配器驱动 Claude Code（或基于它的改版，用 `CLAUDE_CODE_EXECUTABLE` 指定）代替 pi。无需 pi 的 provider key，模型由 Claude Code 决定（`--model` 可透传）。拦截、引导、记录工具和收尾门禁与 pi 引擎是同一份代码：拦截走 PreToolUse，引导走 PostToolUse 和 Stop，记录工具由 `fmbot-pbt campaign-tools` 以 MCP 提供，收尾审查和扫描 worker 在只读子会话中运行。仅支持无人值守运行（不支持 `--tui`/`--mode`）；`--thinking` 和 `PBT_PHASE_MODELS` 不生效；报告没有 API 性能一节。`PBT_ACP_TRACE=<文件>` 记录协议通信。详见 docs/acp.zh.md（#786）。
- JS 或 Python 项目自己的测试运行器（`npm test`、`npx vitest`、`node --test`、`pytest`、`python -m pytest` 等）现在算作该项目的构建/测试，COVERAGE.md 和收尾门禁不再误报"没跑过项目的构建/测试命令"。`go test`/`go build` 与 cargo 同等对待（#788）。
- **渲染出的报告保留换行。** REPORT.md、缺陷页和 PROPERTIES.md 的每个字段单独成段，多行和带代码块的值（修复建议的 diff）从标签下一行开始，值内的换行原样保留。此前在 Markdown 查看器里，摘要和每个缺陷都会挤成一段，修复 diff 显示为普通文字。所有渲染器现在都用自动生成的内容做回归测试（#796）。
- **拒绝 AI 腔用词。** 中英文记录文字会对照一份模型常用词表检查（赋能、至关重要、值得注意的是、综上所述、不仅……更……，以及停驻、撤账这类生造词；英文如 delve、"it's worth noting"），记录工具会给出替换建议。代码、引文和技术用语（闭环控制）不受影响（#796）。
- campaign 不会再终止自己的进程树；过期的设备证据会被核对，续跑的 campaign 持有其工作区的租约（#785、#780）。
- 扫描结果过大时直接失败，HAP 元数据错误会指出具体文件（#776）。
- Windows：保留 campaign 失败信息和可续跑的证据，PandaCheck HAR 准备不再依赖 Python，Calculator 类构建更稳（#769、#764、#766）。
- ArkTS：覆盖证据更严格（位置生成器、复合可达性，转义数组和别名字段视为伪证据而拒绝），支持带类型的数值字段和泛型 recipe、重命名的默认函数导入、默认导出清单评分、设备结论恢复和系统签名，以及隔离相关修复（`.ts` 范围、已安装的 hvigor、裸导入、AppScope 替换、HAR 别名）（#758、#761–#765、#767、#772、#774、#775、#777、#778、#783）。
- `vX.Y.Z-<label>` 形式的 tag 在本仓库和公开镜像都发布为预发布版本（#787）。
- 文档：首次测试改用默认流程和 build-run；安装验证聚焦首次运行；整合 ArkTS 前置条件和后端说明（#759、#770、#771、#789）。
- 依赖更新：biome、MCP SDK、fast-xml-parser、mdast、@types/node（#757）。pi 仍为 1.5.2。

## 0.4.0 - 2026-11-13

### English

- **Campaign results are records, not hand-written Markdown.** report.json is schema 5 and is written one validated record at a time: `record_run`, `record_property`, `record_bug`, `record_caveat`, `record_remark`, `record_summary` (which closes the campaign). Property designs go through `record_design` into `pbt-out/properties.json`. REPORT.md, PROPERTIES.md, REVIEW.md and bug pages are rendered from the records; writing any of them by hand, or report.json / properties.json, is refused with the tool to use instead. Schema 4 reports and the hand-written `APPROVED_IR.md` ledger are retired. Verdicts stored before this release do not carry over.
- The close-out review lives in report.json; `respond_review` answers one finding by id. Each property keeps its history (status changes, re-verification of a counterexample, baseline runs); a property that failed and now passes needs a re-verification or a failing baseline run.
- Function-scoped campaigns (including ArkTS compressed ones) use the same ledger and independent review as every other campaign; only PLAN.md is skipped.
- One oracle taxonomy: the IR's `oracle:` names a class (`round_trip`, `invariant`, `error_contract`, …); older spellings are rewritten, unknown ones refused. Reports name the class in the report's language with its definition and sources.
- Bug pages show the offending code as a diff hunk with its path and function, and `record_bug` requires the fix as a unified diff.
- Scope campaigns order modules by earlier verdicts in the same repository: modules with a failing property first, then untested, then passed.
- A compile error in a file the campaign wrote (its test, helper or build registration) is fixed and rebuilt with the same command, not a build STOP. The campaign's `--out` directory counts as its own whatever it is called.
- Scan and Plan run at `xhigh` thinking (`PBT_DESIGN_THINKING`, `keep` disables it); a higher session level is never lowered.
- API performance (time to headers and first token, duration, tokens, tool time, child workers) is shown in the status line and written to `pbt-out/api-perf.json`.
- ArkTS: tutorial-scoped Record, interface, generic constraint and generic default support (28 supported / 0 partial / 6 unsupported); isolated graphs are protected copies under `entry/src/common`; isolated HAPs copy the owning module's real string resources and refuse missing or dynamic ones; scoped operations must actually execute and be observed. PandaCheck is pinned with IEEE numeric support and its bytes are verified through build and binary delivery.
- The enterprise-TLS preload no longer breaks Node older than 16 and builds on Windows.
- Updated: pi 1.5.2. New: js-tokens 10.0.0.

### 中文

- **测试结果改为结构化记录，不再手写 Markdown。** report.json 升级为 schema 5，由工具逐条校验写入：`record_run`、`record_property`、`record_bug`、`record_caveat`、`record_remark`、`record_summary`（由它收尾）。性质设计通过 `record_design` 写入 `pbt-out/properties.json`。REPORT.md、PROPERTIES.md、REVIEW.md 和缺陷页面都从记录渲染；手写这些文件或 report.json、properties.json 会被拒绝，并提示应使用的工具。schema 4 报告和手写的 `APPROVED_IR.md` 台账已停用。本版本之前保存的判定记录不再沿用。
- 收尾审查保存在 report.json 中，`respond_review` 按编号逐条回复审查意见。每个性质保留历史（状态变化、反例复核、基线运行）；曾失败、现已通过的性质必须有复核或失败的基线运行。
- 单函数测试任务（包括 ArkTS 精简流程）与其他任务使用同一套台账和独立审查，只跳过 PLAN.md。
- 统一的判定方式（oracle）分类：IR 的 `oracle:` 必须是分类 id（`round_trip`、`invariant`、`error_contract` 等），旧写法自动改写，未知值被拒绝。报告用报告语言给出分类名称、定义和文献出处。
- 缺陷页面以带路径和函数名的 diff hunk 展示问题代码；`record_bug` 要求修复建议是统一 diff 格式。
- 范围测试任务按本仓库以前的判定结果排列模块：先有失败性质的模块，再是未测过的，最后是已全部通过的。
- 测试任务自己写的文件（测试、辅助代码或构建登记）编译出错时，改好后用同一条命令重建，不再当作构建失败 STOP。`--out` 目录无论叫什么名字都算任务自己的目录。
- 扫描和规划阶段使用 `xhigh` 思考级别（`PBT_DESIGN_THINKING`，设为 `keep` 关闭）；不会降低会话本身更高的级别。
- 状态栏显示 API 性能（响应头和首个 token 时间、耗时、token 数、工具耗时、子任务），并写入 `pbt-out/api-perf.json`。
- ArkTS：支持教程范围内的 Record、interface、泛型约束和泛型默认值（28 项支持 / 0 项部分支持 / 6 项不支持）；隔离的导入图作为受保护副本放在 `entry/src/common`；隔离 HAP 复制所属模块的真实字符串资源，缺失或动态资源会被拒绝；范围内的操作必须真正执行并被观测。PandaCheck 固定到支持 IEEE 数值的版本，构建和二进制交付时校验其字节。
- 企业 TLS 预加载不再导致 Node 16 以下版本无法运行，并可在 Windows 上构建。
- 更新：pi 1.5.2。新增：js-tokens 10.0.0。

## 0.3.0 - 2026-11-09

### English

- **The command is now `fmbot-pbt`.** Release archives are `fmbot-pbt-<platform>.tar.xz` and contain `fmbot-pbt`. `pi-pbt` keeps working: a symlink in the archive and in `/usr/local/bin` (`install.sh` replaces an old `pi-pbt` binary with it), `pi-pbt.cmd` on Windows, and a second npm bin. The config directory `~/.pi-pbt` and the `PBT_*` / `PI_PBT_*` variables are unchanged.
- The interactive startup header shows the FMBot-PBT mark and version with pi's key hints; `quietStartup` still hides it.
- `hook-run` takes `--build-cmd`, `--build-workdir` and `--func`, and `--target scope --scope <dir>` (`.` = whole repository) tests a scope at a commit instead of a change. `/skill:pbt-hook-run` and the MCP `pbt_start` tool (`target`, `scope`, `build_cmd`) run the same hook-run engine, parser, build gate and verdict (0 clean, 1 bugs, 2 incomplete, 3 build failed).
- Stopping a build or `watch` stops the whole build process tree.
- ArkTS: type aliases, function types, complete overload signatures, getters and setters, bounded Date unions, pinned tutorial union forms, literal-union fields in `recordOf`, and `Record<string, number | string | boolean>` via `dictionary(string(), primitiveUnion())`. `recordOf` must shrink each field; `integer()` is refused for a fractional threshold.
- Isolated `--func` HAPs inherit the SUT's SDK floor, emit `OpenHarmonyTestRunner`, hard-link the import graph so OHM stays `@entry`, skip unused local imports, and allow a few dozen local files.
- Scope scans are delegated and their ledgers are invalidated when source contents change; close-out reviews rerun targeted tests; the coverage steer follows the change surface; scan and close-out steering cost less.
- Windows: evidence paths are normalized and citations parsed; the campaign-quiet wait no longer hangs.
- Updated: biome 2.6.6, vitest 5.1.0, fast-check 4.10.2, semver 7.8.6, pi-btw 0.8.1, pi-subagents 0.87.0, bundled fd 10.5.2. pi stays 1.5.0.

### 中文

- **命令改名为 `fmbot-pbt`。** 发行包改名为 `fmbot-pbt-<平台>.tar.xz`，包内是 `fmbot-pbt`。`pi-pbt` 仍可使用：发行包和 `/usr/local/bin` 里是指向它的符号链接（`install.sh` 会替换旧的 `pi-pbt` 二进制），Windows 上是 `pi-pbt.cmd`，npm 安装同时提供两个命令。配置目录 `~/.pi-pbt` 和 `PBT_*` / `PI_PBT_*` 变量不变。
- 交互界面启动时显示 FMBot-PBT 标识和版本，保留 pi 的快捷键提示；`quietStartup` 仍可隐藏。
- `hook-run` 新增 `--build-cmd`、`--build-workdir`、`--func`；`--target scope --scope <目录>`（`.` 为全仓）测试某个提交上的整个范围，而不是变更。`/skill:pbt-hook-run` 和 MCP 的 `pbt_start`（`target`、`scope`、`build_cmd`）共用同一个 hook-run 引擎、参数解析、构建门禁和结论（0 无问题，1 有缺陷，2 未完成，3 构建失败）。
- 停止构建或 `watch` 时会停止整个构建进程树。
- ArkTS：支持类型别名、函数类型、完整重载签名、getter 与 setter、有界 Date 联合、教程固定的联合形式、`recordOf` 中的字面量联合字段，以及用 `dictionary(string(), primitiveUnion())` 生成 `Record<string, number | string | boolean>`。`recordOf` 必须逐字段最小化；小数阈值不接受 `integer()`。
- 隔离 `--func` HAP 继承被测模块的 SDK 下限，生成 `OpenHarmonyTestRunner`，硬链接导入图使 OHM 保持 `@entry`，跳过未使用的本地导入，并允许几十个本地文件。
- 范围扫描改为委派执行，源码内容变化时作废扫描记录；收尾审查重跑目标测试；覆盖引导聚焦变更面；扫描和收尾引导开销更低。
- Windows：统一证据路径并解析引用；等待测试静默不再卡住。
- 更新：biome 2.6.6、vitest 5.1.0、fast-check 4.10.2、semver 7.8.6、pi-btw 0.8.1、pi-subagents 0.87.0、内置 fd 10.5.2。pi 仍为 1.5.0。

## 0.2.2 - 2026-11-05

### English

- Bundle checksum-verified, pinned RapidCheck source for offline C/C++ testing. Reuse project dependencies first; otherwise compile the bundled source with the target toolchain. GoogleTest is optional, and the BSD license ships in the release notices.
- Read user-provided requirement, API and design documents before mapping implementation and deriving properties across interactive, CLI, MCP and watch campaigns, including whole-scope runs.
- Make the ArkTS testing handbook an internal `build-run` reference rather than a separate skill. Explain that property counts apply to each function/method or related sequence of operations.
- Enable system CA roots by default. Add enterprise-certificate exceptions for Huawei and common official dependency hosts, plus process-local package-tool compatibility. Global configuration, package signatures and hashes remain unchanged; `PBT_TLS_EXCEPTIONS=off` disables the exceptions.
- Support ArkTS `Record<string, number>` through PandaCheck `dictionary()`, including shrinking both values and keys. Preserve HarmonyOS `runtimeOS` in isolated HAPs.
- Update TypeScript to 7.0.2 and bundled fd to 10.5.1. Extend binary smoke tests to cover enterprise HTTPS and offline RapidCheck compilation, generation and shrinking.

### 中文

- 随包提供固定版本、校验过的 RapidCheck 源码，支持离线 C/C++ 测试。优先复用项目依赖，否则使用目标工具链编译内置源码；GoogleTest 可选，发行包附带 BSD 许可证。
- 交互式、CLI、MCP 和 watch 测试统一先读用户提供的需求、API 和设计文档，再对齐代码、提取性质；没有 commit 或 diff 的全范围测试也遵循此规则。
- ArkTS 测试手册改为 `build-run` 内部参考，不再暴露为独立 skill。明确性质数量按每个函数、方法或一组连续操作分别计算。
- 默认添加系统 CA，提供华为及常用官方依赖源的企业证书例外和包管理器进程内兼容。不改全局配置，保留包签名与哈希校验；可用 `PBT_TLS_EXCEPTIONS=off` 关闭例外。
- ArkTS 的 `Record<string, number>` 使用 PandaCheck `dictionary()`，支持值和键的反例最小化；隔离 HAP 保留 HarmonyOS `runtimeOS`。
- TypeScript 更新至 7.0.2，内置 fd 更新至 10.5.1。二进制冒烟新增企业 HTTPS，以及离线 RapidCheck 编译、生成用例和反例最小化验证。

## 0.2.1 - 2026-11-04

### English

Everything since 0.2.0.

#### Added

- **PandaCheck installs as a built HAR.** `make-pandacheck-har.sh` runs `assembleHar` with the campaign SDK and writes `libs/PandaCheck.har`. A module depends on `file:../libs/PandaCheck.har`. A source directory in `libs/` is not the package. The helper uses the DevEco `tools/bin` wrapper and that install's Node, then runs `ohpm install` when it rewrites an old specifier. (#657, #655)
- **`bigint()` draws a `bigint` parameter.** `integer()` is a `number`, not that value. (#654)
- **A generic class is constructed, then called.** `new CustomStack<string>()` and `stack.push(drawn)` on that instance. (#645)
- **A public static primitive field is drawn.** `Class.field = drawn`, then a read of `Class.field` inside the property. (#643)
- **A throw four hops away must be caught.** (#644)
- **A `number[]`, `string[]`, or `boolean[]` field is `array().generate`.** (#642)
- **One nested interface bag is `record().generate` or `recordOf().generate`, then `as Name`.** (#641)
- **A `[number, number]` field is `numberPair`.** (#640)
- **A non-empty array of a primitive bag, including SDK `FingerInfo[]`, is `array(recordOf(...), { minLength: 1 })`.** (#639)
- **An optional primitive field is `optional()`.** (#638)
- **A primitive bag `record()` cannot name is `recordOf(fn, show)`.** (#637)
- **`--isolate` builds a mini HAP** for one `--func` and its import graph. (#635)
- **`--spec` is repeatable** on `build-run`, MCP, and `watch`.

#### Changed

- pi is 1.5.0. pi-subagents is 0.84.0.
- Custom providers are the documented model setup. GLM examples use GLM-5.3.

#### Fixed

- A template `${...}` no longer hides a later static method. (#653)
- `--isolate` is scored against the symlink, not a copied stub.

### 中文

0.2.0 之后的全部改动。

#### 新增

- **PandaCheck 以构建好的 HAR 安装。** `make-pandacheck-har.sh` 用战役的 SDK 跑 `assembleHar`，写入 `libs/PandaCheck.har`。模块依赖是 `file:../libs/PandaCheck.har`。`libs/` 里的源码目录不是这个包。脚本使用 DevEco 的 `tools/bin` 包装脚本和同一安装里的 Node，改写旧依赖后会跑 `ohpm install`。(#657、#655)
- **`bigint()` 抽取 `bigint` 参数。** `integer()` 是 `number`，不是该值。(#654)
- **泛型类先构造再调用。** `new CustomStack<string>()`，再在该实例上 `stack.push(drawn)`。(#645)
- **公开静态原语字段可抽取。** 先 `Class.field = drawn`，再在性质回调里读 `Class.field`。(#643)
- **隔四跳的 throw 必须被捕获。** (#644)
- **`number[]`、`string[]` 或 `boolean[]` 字段用 `array().generate`。** (#642)
- **一层嵌套接口袋用 `record().generate` 或 `recordOf().generate`，再 `as Name`。** (#641)
- **`[number, number]` 字段用 `numberPair`。** (#640)
- **非空的原语袋数组，包括 SDK 的 `FingerInfo[]`，用 `array(recordOf(...), { minLength: 1 })`。** (#639)
- **可选原语字段用 `optional()`。** (#638)
- **`record()` 叫不出的原语袋用 `recordOf(fn, show)`。** (#637)
- **`--isolate` 为一个 `--func` 及其导入图构建迷你 HAP。** (#635)
- **`--spec` 可重复**，用于 `build-run`、MCP 和 `watch`。

#### 变更

- pi 为 1.5.0。pi-subagents 为 0.84.0。
- 文档中的模型设置以自定义提供方为默认。GLM 示例使用 GLM-5.3。

#### 修复

- 模板字符串里的 `${...}` 不再藏住后面的静态方法。(#653)
- `--isolate` 按符号链接的真实路径计分，不按拷贝的占位文件。

## 0.2.0 - 2026-10-28

### English

Everything since 0.1.26: this entry includes the changes first released in 0.1.27.

#### Breaking

- **`pi-pbt test-all` is removed.** A full campaign without a scope covers the
  same ground: run `pi-pbt -p "…"` (or `build-run` / `hook-run`) on the
  repository. (#617)
- **The Scan phase's `spawn_subagent` tool is replaced by `scan_modules`**, and
  the `subagent`, `supervisor` and `code-review-principles` skills are removed.
  Scan fan-out is no longer the model's choice of child processes; the runtime
  runs it. (#616, #617)

#### Added

- **Scan runs through pi-subagents workers.** `scan_modules` splits the scan
  into shares for read-only workers, each answering in a fixed structure
  (read, candidates with oracle and evidence, related functions), under the
  same adaptive concurrency as the close-out review: the window grows with
  progress and halves on provider rate-limit backoff, and a failed share is
  retried once with twice the time. `PBT_SCAN_DELEGATION=off` turns it off;
  `PBT_SCAN_TIMEOUT=<minutes>` (default 10) sets a worker's time. (#616)
- **A change campaign must have read every function it touches.** For a diff,
  commit, MR, working tree or `--func`, the changed functions plus their
  callers and callees are required scan units. Units still unread after the
  retry, and related functions the workers report, get a second round; what
  remains must be excused under PLAN.md `- **Skipped modules:**` with a reason
  before `PROPERTIES.md` can be written or the campaign can close. A unit
  counts as read only while its file is unchanged since the worker read it.
  `pbt-out/SCAN.json` and `SCAN_COVERAGE.md` record the scan; a scoped or
  whole-repository scan records the same ledger without enforcing it. (#616)
- **Caveats are verified adversarially, in parallel.** Every Design Caveat in
  REPORT.md and every property retired on cited evidence becomes a close-out
  review target: the reviewer quotes the cited line verbatim and classifies
  it (input-domain restriction, known limitation, contract the code violates,
  does not constrain). A caveat that does not hold blocks `report.json` until
  it is answered; unchanged caveats keep their verdicts. (#614)
- **Incremental campaigns: what passed on unchanged evidence is not run again.**
  Every delivered campaign records each property's verdict under
  `~/.pi-pbt/verdicts/<repository>/`, bound byte for byte to its ledger entry,
  test, SUT, cited files, the SUT's whole module, every module its imports
  reach, the build configuration, the build command, the test target and the
  campaign language. A new full campaign carries the passing ones over: they are
  written into the ledger with a `- Carried over:` line, keep their close-out
  review, and are marked in `report.json`, `REPORT.md` and the HTML report. A
  random 10% are re-run as a spot-check, and a different result turns carry-over
  off for the repository until a campaign re-verifies everything. Tests written
  outside the repository (hook-run's clean room, a managed run, a build-run
  workspace) are snapshotted and restored. Anything that cannot be bound is run
  again. `PBT_VERDICTS=off`, `PBT_CARRY=off` and `PBT_CARRY_SAMPLE=<rate>`
  control it. (#586, #588, #589, #595, #597)
- **Independent close-out review.** `report.json` is filed only after reviewer
  subagents (bundled `pi-subagents`) have checked every bug report and every
  passing property. Reviewers run as parallel shares whose window adapts to
  progress and to provider rate-limit backoff, and a re-run reviews only what
  changed. `PBT_CLOSEOUT_REVIEW=off` and `PBT_CLOSEOUT_REVIEW_TIMEOUT` control
  it. (#572, #575, #592, #593, #594)
- **Kotlin (Multiplatform) projects.** Kotlin is scanned, properties are placed
  in the project's own source sets, and a kotest-property backend generates
  them; a Gradle or Maven build/test task counts as the project's build.
  (#554, #555, #556)
- **ArkTS HAP campaigns run on PandaCheck**, with Hypium and `aa test`; the
  shipped PandaCheck face is the reviewed one. (#557, #560)
- **`pi-pbt resume`** continues a campaign interrupted by a provider error from
  its `interruption.json`, with the same model, thinking level and campaign
  settings. A provider error or cancellation now ends a headless run with exit
  code 2 and an `interruption.json`, not a normal-looking report. (#556, #569)
- **Campaign state survives context compaction**: artifact locations, failing
  properties and the bug reports they owe, and the steers already raised are
  kept in the compaction summary. (#568)
- A ViewStack identity oracle for deferred stack-top writes in OpenHarmony
  campaigns. (#553)

#### Changed

- **Smaller release packages.** Every archive is now a `.tar.xz` (on Windows,
  extract it with 7-Zip, WinRAR or Windows 11's File Explorer), and the binary
  embeds only bundled, minified code: the
  bundled pi packages' runtime entry points are re-bundled with their
  dependencies inlined instead of shipping their `src/` and `node_modules/`, and
  the Chinese word lists are stored compressed. Downloads, measured on this
  release: Linux x64 64 → 46 MiB, Linux arm64 63 → 42 MiB, macOS arm64
  53 → 33 MiB, Windows x64 66 → 47 MiB; the embedded application payload fell
  from 42 to 24 MiB. Extract with `tar -xJf`.
- A witness that no in-tree call passes is not a bug unless the entry is
  app-facing (`capi/`, `napi/`, `OH_*`, `napi_*`); such a bug report must cite
  `Caller evidence:` or a `Live producer:`. (#605)
- ArkTS: a drawable default type parameter is expanded before the gates, and a
  public getter or setter of `number`, `string` or `boolean` can be the
  property's target. (#612, #615)
- An OpenHarmony `.ets` `--scope` without a HAP is no longer retired: the
  suite imports `--func` from the scope file and rebuilds only with the
  user's `--build-cmd`. (#620)
- pi 1.4.0 (`pi-coding-agent`, `pi-ai`); bundled `pi-btw` 0.8.0 and
  `pi-subagents` 0.82.1, whose `undici` 8.12.3 is outside GHSA-xjj6-f33q-929c.
  Bundled pi packages now track the pinned pi. (#553, #565, #567, #591, #607)
- Chinese typography is checked and fixed by AutoCorrect instead of zhlint;
  YAML/TOML front matter is left alone. (#585, #594)
- Provider requests retry 429/5xx themselves and honor `Retry-After`; seeded
  retry settings a user never changed are upgraded. (#577)
- The exit-time delivery check runs at close-out, while the agent can still fix
  what it finds. (#561)
- A packer that wraps a value outside a numeric domain the tree already rejects
  is not filed as a missing clamp. (#600)

#### Fixed

- **First start no longer takes about a minute.** In the single binary the
  bundled pi-subagents now imports natively instead of being transpiled into a
  fresh temporary directory on every first run: on a slow host, a fresh
  `--help` went from 55–76 s to about 13 s. (#632)
- The MCP run manager no longer crashes when a campaign keeps writing output
  after its run directory was removed. (#622)
- ArkTS: a passing property is rejected when it does not really exercise
  `--func` — it skips a union, nullish, enum, literal or overload arm, casts an
  enum or struct, infers a generic, skips a callback, lets a throw escape (also
  from a callee up to three imports away), or calls a sibling instead of
  `--func`. Literal unions, tuples, primitive arrays, rest and default
  parameters and imported enums are drawn with the matching generator. (#524,
  #526, #528, #530, #532, #536, #538, #540, #542, #544, #546, #548, #550, #552,
  #566, #571, #573, #574, #576, #578, #579, #581, #583, #587, #590, #596, #599,
  #601, #603)
- An all-retired HAP `report.json` after a real hvigorw build is accepted. (#534)
- `build-run` on a fresh-clone HAP explains a missing `ohpm install` or
  author-only signing material, and accepts `--thinking`; a debug-signed HAP
  lists its requested permissions in the profile ACL. (#558, #559)
- A command that only displays files is not taken as a test run. (#562, #564)
- A harness run by absolute path is capped at 10 minutes. (#563)

### 中文

本条目涵盖 0.1.26 之后的全部变化，包括 0.1.27 中首次发布的内容。

#### 不兼容变更

- **删除 `pi-pbt test-all`。** 不限范围的完整战役覆盖同样的内容：对仓库运行
  `pi-pbt -p "…"`（或 `build-run`、`hook-run`）即可。(#617)
- **Scan 阶段的 `spawn_subagent` 工具改为 `scan_modules`**，并删除 `subagent`、
  `supervisor` 和 `code-review-principles` 三个 skill。Scan 的并行分派不再由模型
  自行起子进程，改由运行时负责。(#616、#617)

#### 新增

- **Scan 改由 pi-subagents 子代理执行。** `scan_modules` 把扫描拆成多个分片交给
  只读子代理，每个单元按固定结构回答（是否读过、候选函数及其预言和依据、相关函数），
  并发控制与收尾复核相同：顺利时逐步增加并发，服务商限流退避时减半，失败的分片以双倍
  时限重试一次。`PBT_SCAN_DELEGATION=off` 关闭该功能，`PBT_SCAN_TIMEOUT=<分钟>`
  （默认 10）设置子代理时限。(#616)
- **改动类战役必须读完它涉及的每个函数。** 对 diff、commit、MR、工作区改动或
  `--func`，改动的函数及其调用方、被调用方都是必须扫描的单元。重试后仍未读到的单元，
  以及子代理报告的相关函数，会再补派一轮；仍然缺的，必须在 PLAN.md 的
  `- **Skipped modules:**` 下写明原因，否则不能写 `PROPERTIES.md`，也不能收尾。
  只有子代理读过之后文件未再改动，单元才算读过。扫描结果记在 `pbt-out/SCAN.json` 和
  `SCAN_COVERAGE.md`；按范围或全仓扫描时同样记录，但不强制。(#616)
- **caveat 由对抗性复核并行核实。** REPORT.md 里的每条 Design Caveat，以及每个依据
  引用而撤回的性质，都成为收尾复核的目标：复核者逐字引用被引用的那一行，并归类为限定
  输入范围、已知局限、被代码违反的约定或对输入没有约束。不成立的 caveat 在得到处理前
  会阻止写出 `report.json`；未改动的 caveat 沿用原结论。(#614)
- **增量战役：依据未变、已经通过的性质不再重跑。** 每次交付的战役都会把各性质的结论
  记在 `~/.pi-pbt/verdicts/<仓库>/` 下，逐字节绑定其台账条目、测试、被测源文件、引用
  文件、被测文件所在的整个模块、其 import 所及的每个模块、构建配置、构建命令、测试
  目标和战役语言。新的完整战役会沿用其中通过的性质：带 `- Carried over:` 行写入台账，
  沿用收尾复核结论，并在 `report.json`、`REPORT.md` 和 HTML 报告中注明。随机抽取 10%
  重跑作为抽查，结果不一致就关闭该仓库的沿用，直到有一次战役全部重新验证。写在仓库
  之外的测试（hook-run 的隔离目录、托管运行、build-run 的工作区）会做快照并恢复。
  无法绑定的一律重跑。由 `PBT_VERDICTS=off`、`PBT_CARRY=off` 和
  `PBT_CARRY_SAMPLE=<比例>` 控制。(#586、#588、#589、#595、#597)
- **独立收尾复核。** 只有复核子代理（内置 `pi-subagents`）检查过每份缺陷报告和每个
  通过的性质后，才能写出 `report.json`。复核以并行分片执行，窗口随进度和服务商限流
  退避自动调整；重新运行时只复核改动过的部分。由 `PBT_CLOSEOUT_REVIEW=off` 和
  `PBT_CLOSEOUT_REVIEW_TIMEOUT` 控制。(#572、#575、#592、#593、#594)
- **Kotlin（Multiplatform）项目。** 扫描 Kotlin，把性质放进项目自己的源码集，由
  kotest-property 后端生成；Gradle 或 Maven 的构建/测试任务算作项目构建。
  (#554、#555、#556)
- **ArkTS HAP 战役改用 PandaCheck**，配合 Hypium 和 `aa test`；随包附带的
  PandaCheck 接口为评审后的版本。(#557、#560)
- **`pi-pbt resume`** 按 `interruption.json` 继续被服务商错误中断的战役，沿用原来的
  模型、思考强度和战役设置。服务商错误或取消现在让无界面运行以退出码 2 结束并写出
  `interruption.json`，不再生成看似正常的报告。(#556、#569)
- **战役状态在上下文压缩后保留**：产物位置、失败的性质及其待写的缺陷报告、已发出的
  提示都会写进压缩摘要。(#568)
- OpenHarmony 战役新增 ViewStack 身份预言，用于延迟写栈顶的场景。(#553)

#### 变更

- **发布包更小。** 所有压缩包改为 `.tar.xz`（Windows 上用 7-Zip、WinRAR 或 Windows 11
  的文件资源管理器解压），二进制只嵌入打包并压缩过的代码：内置 pi 扩展包的运行时入口连同依赖重新打包成单文件，不再
  附带它们的 `src/` 和 `node_modules/`；中文词表改为压缩存储。按本版实测的下载体积：
  Linux x64 由 64 MiB 降到 46 MiB，Linux arm64 由 63 MiB 降到 42 MiB，macOS arm64 由
  53 MiB 降到 33 MiB，Windows x64 由 66 MiB 降到 47 MiB；嵌入的应用部分由 42 MiB 降到
  24 MiB。用 `tar -xJf` 解压。
- 仓库内没有任何调用会传入的反例不算缺陷，除非入口面向应用（`capi/`、`napi/`、
  `OH_*`、`napi_*`）；这类缺陷报告必须引用 `Caller evidence:` 或 `Live producer:`。
  (#605)
- ArkTS：可抽取的默认类型参数会在检查前展开；`number`、`string` 或 `boolean` 类型的
  公共 getter、setter 可以作为性质的目标。(#612、#615)
- 没有 HAP 的 OpenHarmony `.ets` `--scope` 不再被撤回：测试套件从范围文件导入
  `--func`，只用用户的 `--build-cmd` 重建。(#620)
- pi 升级到 1.4.0（`pi-coding-agent`、`pi-ai`），内置 `pi-btw` 升到 0.8.0、
  `pi-subagents` 升到 0.82.1，其依赖的 `undici` 8.12.3 已修复 GHSA-xjj6-f33q-929c。
  内置的 pi 扩展包随 pi 版本一起升级。(#553、#565、#567、#591、#607)
- 中文排版改由 AutoCorrect 检查和修正，取代 zhlint；YAML/TOML front matter 不做
  改动。(#585、#594)
- 服务商请求遇到 429/5xx 会自行重试并遵循 `Retry-After`；用户未改动过的重试默认值
  会自动升级。(#577)
- 交付时的退出检查提前到收尾阶段执行，agent 还能修正发现的问题。(#561)
- 打包函数对代码树本已拒绝的数值域之外的值回绕时，不再记为缺少截断的缺陷。(#600)

#### 修复

- **首次启动不再需要约一分钟。** 单文件二进制中内置的 pi-subagents 改为原生导入，
  不再在每次首次运行时于新的临时目录里重新转译：在较慢的主机上，全新环境下的
  `--help` 从 55–76 秒降到约 13 秒。(#632)
- 战役在运行目录被删除后仍继续写输出时，MCP 运行管理器不再崩溃。(#622)
- ArkTS：没有真正覆盖 `--func` 的通过性质会被拒绝，包括漏掉联合、空值、枚举、字面量
  或重载分支，强转枚举或结构体，依赖泛型推断，跳过回调，放过异常（包括最多隔三层
  import 的被调函数抛出的异常），或调用同文件的其他函数而不是 `--func`。字面量联合、
  元组、基本类型数组、剩余参数、默认参数和导入的枚举都用对应的生成器抽取。(#524、
  #526、#528、#530、#532、#536、#538、#540、#542、#544、#546、#548、#550、#552、
  #566、#571、#573、#574、#576、#578、#579、#581、#583、#587、#590、#596、#599、
  #601、#603)
- 真实执行 hvigorw 构建后全部为 retired 的 HAP `report.json` 可以通过。(#534)
- 对新克隆的 HAP 运行 `build-run` 时，会说明缺少 `ohpm install` 或签名材料只在作者
  机器上，并接受 `--thinking`；调试签名的 HAP 会把申请的权限列入 profile ACL。
  (#558、#559)
- 只显示文件内容的命令不算测试运行。(#562、#564)
- 按绝对路径运行的测试程序限时 10 分钟。(#563)

## 0.1.27 - 2026-10-26

### English

#### Added

- **Incremental campaigns: what passed on unchanged evidence is not run again.**
  Every delivered campaign records each property's verdict under
  `~/.pi-pbt/verdicts/<repository>/`, bound byte for byte to its ledger entry,
  test, SUT, cited files, the SUT's whole module, every module its imports
  reach, the build configuration, the build command, the test target and the
  campaign language. A new full campaign carries the passing ones over: they are
  written into the ledger with a `- Carried over:` line, keep their close-out
  review, and are marked in `report.json`, `REPORT.md` and the HTML report. A
  random 10% are re-run as a spot-check, and a different result turns carry-over
  off for the repository until a campaign re-verifies everything. Tests written
  outside the repository (hook-run's clean room, a managed run, a build-run
  workspace) are snapshotted and restored. Anything that cannot be bound is run
  again. `PBT_VERDICTS=off`, `PBT_CARRY=off` and `PBT_CARRY_SAMPLE=<rate>`
  control it. (#586, #588, #589, #595, #597)
- **Independent close-out review.** `report.json` is filed only after reviewer
  subagents (bundled `pi-subagents`) have checked every bug report and every
  passing property. Reviewers run as parallel shares whose window adapts to
  progress and to provider rate-limit backoff, and a re-run reviews only what
  changed. `PBT_CLOSEOUT_REVIEW=off` and `PBT_CLOSEOUT_REVIEW_TIMEOUT` control
  it. (#572, #575, #592, #593, #594)
- **Kotlin (Multiplatform) projects.** Kotlin is scanned, properties are placed
  in the project's own source sets, and a kotest-property backend generates
  them; a Gradle or Maven build/test task counts as the project's build.
  (#554, #555, #556)
- **ArkTS HAP campaigns run on PandaCheck**, with Hypium and `aa test`; the
  shipped PandaCheck face is the reviewed one. (#557, #560)
- **`pi-pbt resume`** continues a campaign interrupted by a provider error from
  its `interruption.json`, with the same model, thinking level and campaign
  settings. A provider error or cancellation now ends a headless run with exit
  code 2 and an `interruption.json`, not a normal-looking report. (#556, #569)
- **Campaign state survives context compaction**: artifact locations, failing
  properties and the bug reports they owe, and the steers already raised are
  kept in the compaction summary. (#568)
- A ViewStack identity oracle for deferred stack-top writes in OpenHarmony
  campaigns. (#553)

#### Changed

- pi 1.4.0 (`pi-coding-agent`, `pi-ai`); bundled `pi-btw` 0.8.0 and
  `pi-subagents` 0.82.1, whose `undici` 8.12.3 is outside GHSA-xjj6-f33q-929c.
  Bundled pi packages now track the pinned pi. (#553, #565, #567, #591, #607)
- Chinese typography is checked and fixed by AutoCorrect instead of zhlint;
  YAML/TOML front matter is left alone. (#585, #594)
- Provider requests retry 429/5xx themselves and honor `Retry-After`; seeded
  retry settings a user never changed are upgraded. (#577)
- The exit-time delivery check runs at close-out, while the agent can still fix
  what it finds. (#561)
- A packer that wraps a value outside a numeric domain the tree already rejects
  is not filed as a missing clamp. (#600)

#### Fixed

- ArkTS: a passing property is rejected when it does not really exercise
  `--func` — it skips a union, nullish, enum, literal or overload arm, casts an
  enum or struct, infers a generic, skips a callback, lets a throw escape (also
  from a callee up to three imports away), or calls a sibling instead of
  `--func`. Literal unions, tuples, primitive arrays, rest and default
  parameters and imported enums are drawn with the matching generator. (#524,
  #526, #528, #530, #532, #536, #538, #540, #542, #544, #546, #548, #550, #552,
  #566, #571, #573, #574, #576, #578, #579, #581, #583, #587, #590, #596, #599,
  #601, #603)
- An all-retired HAP `report.json` after a real hvigorw build is accepted. (#534)
- `build-run` on a fresh-clone HAP explains a missing `ohpm install` or
  author-only signing material, and accepts `--thinking`; a debug-signed HAP
  lists its requested permissions in the profile ACL. (#558, #559)
- A command that only displays files is not taken as a test run. (#562, #564)
- A harness run by absolute path is capped at 10 minutes. (#563)

### 中文

#### 新增

- **增量战役：依据未变、已经通过的性质不再重跑。** 每次交付的战役都会把各性质的结论
  记在 `~/.pi-pbt/verdicts/<仓库>/` 下，逐字节绑定其台账条目、测试、被测源文件、引用
  文件、被测文件所在的整个模块、其 import 所及的每个模块、构建配置、构建命令、测试
  目标和战役语言。新的完整战役会沿用其中通过的性质：带 `- Carried over:` 行写入台账，
  沿用收尾复核结论，并在 `report.json`、`REPORT.md` 和 HTML 报告中注明。随机抽取 10%
  重跑作为抽查，结果不一致就关闭该仓库的沿用，直到有一次战役全部重新验证。写在仓库
  之外的测试（hook-run 的隔离目录、托管运行、build-run 的工作区）会做快照并恢复。
  无法绑定的一律重跑。由 `PBT_VERDICTS=off`、`PBT_CARRY=off` 和
  `PBT_CARRY_SAMPLE=<比例>` 控制。(#586、#588、#589、#595、#597)
- **独立收尾复核。** 只有复核子代理（内置 `pi-subagents`）检查过每份缺陷报告和每个
  通过的性质后，才能写出 `report.json`。复核以并行分片执行，窗口随进度和服务商限流
  退避自动调整；重新运行时只复核改动过的部分。由 `PBT_CLOSEOUT_REVIEW=off` 和
  `PBT_CLOSEOUT_REVIEW_TIMEOUT` 控制。(#572、#575、#592、#593、#594)
- **Kotlin（Multiplatform）项目。** 扫描 Kotlin，把性质放进项目自己的源码集，由
  kotest-property 后端生成；Gradle 或 Maven 的构建/测试任务算作项目构建。
  (#554、#555、#556)
- **ArkTS HAP 战役改用 PandaCheck**，配合 Hypium 和 `aa test`；随包附带的
  PandaCheck 接口为评审后的版本。(#557、#560)
- **`pi-pbt resume`** 按 `interruption.json` 继续被服务商错误中断的战役，沿用原来的
  模型、思考强度和战役设置。服务商错误或取消现在让无界面运行以退出码 2 结束并写出
  `interruption.json`，不再生成看似正常的报告。(#556、#569)
- **战役状态在上下文压缩后保留**：产物位置、失败的性质及其待写的缺陷报告、已发出的
  提示都会写进压缩摘要。(#568)
- OpenHarmony 战役新增 ViewStack 身份预言，用于延迟写栈顶的场景。(#553)

#### 变更

- pi 升级到 1.4.0（`pi-coding-agent`、`pi-ai`），内置 `pi-btw` 升到 0.8.0、
  `pi-subagents` 升到 0.82.1，其依赖的 `undici` 8.12.3 已修复 GHSA-xjj6-f33q-929c。
  内置的 pi 扩展包随 pi 版本一起升级。(#553、#565、#567、#591、#607)
- 中文排版改由 AutoCorrect 检查和修正，取代 zhlint；YAML/TOML front matter 不做
  改动。(#585、#594)
- 服务商请求遇到 429/5xx 会自行重试并遵循 `Retry-After`；用户未改动过的重试默认值
  会自动升级。(#577)
- 交付时的退出检查提前到收尾阶段执行，agent 还能修正发现的问题。(#561)
- 打包函数对代码树本已拒绝的数值域之外的值回绕时，不再记为缺少截断的缺陷。(#600)

#### 修复

- ArkTS：没有真正覆盖 `--func` 的通过性质会被拒绝，包括漏掉联合、空值、枚举、字面量
  或重载分支，强转枚举或结构体，依赖泛型推断，跳过回调，放过异常（包括最多隔三层
  import 的被调函数抛出的异常），或调用同文件的其他函数而不是 `--func`。字面量联合、
  元组、基本类型数组、剩余参数、默认参数和导入的枚举都用对应的生成器抽取。(#524、
  #526、#528、#530、#532、#536、#538、#540、#542、#544、#546、#548、#550、#552、
  #566、#571、#573、#574、#576、#578、#579、#581、#583、#587、#590、#596、#599、
  #601、#603)
- 真实执行 hvigorw 构建后全部为 retired 的 HAP `report.json` 可以通过。(#534)
- 对新克隆的 HAP 运行 `build-run` 时，会说明缺少 `ohpm install` 或签名材料只在作者
  机器上，并接受 `--thinking`；调试签名的 HAP 会把申请的权限列入 profile ACL。
  (#558、#559)
- 只显示文件内容的命令不算测试运行。(#562、#564)
- 按绝对路径运行的测试程序限时 10 分钟。(#563)

## 0.1.26 - 2026-10-08

### English

#### Added

- **ArkTS / HarmonyOS HAP campaigns.** `build-run` recognizes a hvigor project
  (`oh-package.json5` + `build-profile.json5`) from every workflow entry, writes
  Hypium + fast-check properties into the module's `ohosTest`, and runs them on an
  emulator or device with `aa test`. The `arkts-build-run` card deck covers the
  toolchain, fast-check as a local HAR, signing, emulator and reading
  `OHOS_REPORT_RESULT`. `.ets` codegen targets HAP fast-check. (#492, #493, #494,
  #495, #521)
- **ArkTS toolchain detection and install.** hvigor is found in the project, on
  `PATH` or under a DevEco install, and the SDK is checked against the project's
  API level (ready / align / missing). On Linux a missing toolchain can be
  installed from the pinned, sha256-verified DevEco package (sudo when available,
  a tarball in the home directory otherwise); on Windows and macOS pi-pbt detects
  Huawei's official DevEco Studio and does not install it. (#506, #509)
- **Every bug carries its evidence.** `report.json` schema 4 requires the
  violated law, the offending code (file, line and the snippet, re-read from the
  tree), the root cause, the raw failure output, a regression test and a fix
  shown as code; the Markdown templates and HTML pages render all of it. (#490,
  #498)
- **Chinese campaigns are held to Chinese typography and vocabulary.** zhlint
  checks every artifact and `report.json`'s prose; the `zh_typography_fix` tool
  corrects all artifacts in one call and re-renders the HTML. A dictionary check
  (CC-CEDICT for characters and traditional forms, the jieba lexicon for words)
  reports traditional forms and unknown characters, and lists stretches no known
  word covers as coinage candidates. (#499, #500, #501, #502, #508, #519)
- **Markdown lint on every campaign artifact**: headings glued to the next line
  are fixed by the close-out gate itself; lint is raised only after the
  substantive close-out issues are resolved. (#496, #504, #510)
- **Windows x64 release (experimental).** `pi-pbt-windows-x64.zip` ships
  `pi-pbt.exe` with `fd.exe`/`rg.exe`; paths, scan guards and `build-run` work
  without bash. Python, Java and JS/TS campaigns are the target; C/C++ and
  OpenHarmony are not supported on Windows. (#507)
- **`/btw`** side conversations in interactive sessions (bundled `pi-btw`).
  (#505)

#### Changed

- pi 1.1.0 (`pi-coding-agent`, `pi-ai`), bundled `pi-btw` 0.7.1. pi's
  `codemode` tool — and MCP tools, whose default exposure is codemode — runs in
  the single-file binary; the binary smoke executes one codemode call. (#520)
- `report.json` can be corrected with `edit`: the file an edit produces is
  validated like a write. (#510)
- The 160-column line-width lint is removed. (#519)
- Round-trip properties follow the caller's store, and same-name overloads stay
  in scope. (#486)

#### Fixed

- HAP passing/failing properties must import the real `--scope` module, not a
  transcribed copy or an SDK stand-in, and are rejected after the scope file is
  rewritten; a directory `--scope` matches each property's own source file.
  (#511, #513, #516, #518)
- Shell writes to `pbt-out/report.json`, `PROPERTIES.md`, `PLAN.md` and
  `bug_reports/*.md` are refused; a shell replace that matches nothing can no
  longer pass silently. (#484, #519)
- `--scope` stays the SUT, no-op GN rebuilds are skipped, and OpenHarmony
  rebuilds stay on a warm `build.sh`. (#485, #497)
- A no-op `--build-cmd` cannot attest a host PBT run. (#503)
- `REPORT.md` is allowed in a custom `--out` directory. (#517)
- Symbols are read from the unstripped twin of a stripped test binary. (#487)

### 中文

#### 新增

- **ArkTS / HarmonyOS HAP 战役。** 各个工作流入口都能识别 hvigor 工程
  （`oh-package.json5` + `build-profile.json5`）；`build-run` 把 Hypium + fast-check
  性质写进模块的 `ohosTest`，在模拟器或真机上用 `aa test` 运行。`arkts-build-run`
  卡片组覆盖工具链、以本地 HAR 引入 fast-check、签名、模拟器和读取
  `OHOS_REPORT_RESULT`。`.ets` 代码生成对应 HAP 的 fast-check。(#492、#493、#494、
  #495、#521)
- **ArkTS 工具链检测与安装。** 从工程目录、`PATH` 或 DevEco 安装目录找到 hvigor，
  并按工程的 API 级别检查 SDK（可用 / 需对齐 / 缺失）。Linux 上缺工具链时可从锁定
  且校验 sha256 的 DevEco 包安装（有 sudo 时装系统包，否则解压到家目录）；Windows
  与 macOS 上只检测华为官方 DevEco Studio，不代为安装。(#506、#509)
- **每个缺陷都带证据。** `report.json` 第 4 版要求写明被违反的规律、问题代码（文件、
  行号和代码片段，从源码中重新读取核对）、根因、原始失败输出、回归测试和以代码形式给出的
  修复；Markdown 模板与 HTML 页面全部呈现。(#490、#498)
- **中文战役按中文排版与用词检查。** zhlint 检查每个产物和 `report.json` 的正文
  字段；`zh_typography_fix` 工具一次调用改正全部产物并重新渲染 HTML。词典检查
  （CC-CEDICT 管字与繁简，jieba 词库管词）报告繁体字词和不存在的字，并把没有任何
  已知词覆盖的连续字段列为疑似生造词。(#499、#500、#501、#502、#508、#519)
- **所有战役产物都做 Markdown 检查**：标题与下一行粘连由收尾门禁直接修正；只有在
  实质性收尾问题解决后才提示排版问题。(#496、#504、#510)
- **Windows x64 发行包（实验性）。** `pi-pbt-windows-x64.zip` 含 `pi-pbt.exe` 及
  `fd.exe`/`rg.exe`；路径处理、扫描守卫和 `build-run` 不依赖 bash。目标是 Python、
  Java、JS/TS 战役；Windows 上不支持 C/C++ 与 OpenHarmony。(#507)
- 交互会话支持 **`/btw`** 旁路对话（内置 `pi-btw`）。(#505)

#### 变更

- pi 升级到 1.1.0（`pi-coding-agent`、`pi-ai`），内置 `pi-btw` 升到 0.7.1。pi 的
  `codemode` 工具，以及默认经 codemode 暴露的 MCP 工具，可在单文件二进制中运行；
  二进制冒烟会实际执行一次 codemode 调用。(#520)
- `report.json` 可以用 `edit` 修改：edit 生成的文件与 write 一样经过完整校验。(#510)
- 删除 160 列行宽检查。(#519)
- 往返性质跟随调用方的存储方式，同名重载保留在范围内。(#486)

#### 修复

- HAP 的 passing/failing 性质必须导入真实的 `--scope` 模块，不能是抄写的副本或 SDK
  替身；scope 文件被改写后会被拒绝；目录形式的 `--scope` 按每条性质自己的源文件
  匹配。(#511、#513、#516、#518)
- 拒绝用 shell 写 `pbt-out/report.json`、`PROPERTIES.md`、`PLAN.md` 和
  `bug_reports/*.md`；shell 替换落空时不会再静默成功。(#484、#519)
- `--scope` 始终是被测对象，跳过无改动的 GN 重编译，OpenHarmony 重编译保持在已预热的
  `build.sh` 上。(#485、#497)
- 空操作的 `--build-cmd` 不能为主机上的性质测试运行作证。(#503)
- 自定义 `--out` 目录中允许写 `REPORT.md`。(#517)
- 从剥离符号的测试二进制对应的未剥离版本读取符号。(#487)

## 0.1.25 - 2026-09-24

### English

#### Added

- **The change surface now covers callers and callees.** Functions the diff
  touches are expanded to the code that calls them and the code they call
  (capped, grouped by role in `CHANGE_SURFACE.md` and the activation prompt), and
  a property that fails against a contract that can be stated or inferred from
  the signature, type, callers or symmetry is a bug with a `Contract evidence:`
  line, never a Design Caveat. (#469)
- **Whole-scope campaigns are held to every source file under the scope.** Files
  the scan never indexed (outside a PLAN `Skipped` module) are a close-out issue;
  `build-run`/`hook-run --scope` sets the campaign scope. (#471)
- **Demotion patterns are caught where they are written.** A generator narrowed
  around a known-bad input, an oracle weakened in advance (`∨`, `±`, sign twins),
  a same-cell writer family with no writer-vs-writer differential, a
  permuted-argument differential and the "reference transcribed wrongly" escape are
  flagged at `PROPERTIES.md` write time and again at close-out. (#473, #474,
  #475, #476, #477)
- **`report.json` is refused while the campaign's own artifacts record a demoted
  finding**: a Design Caveat describing a failure, a passing entry carrying a
  counterexample or its own failure narrative, a sign-equivalent oracle, a
  permuted differential, or an enumerated domain that omits an enumerator the
  entry itself names. The block is corrective and names the entry. (#478, #479)
- **Assertion-free PBT stubs are rejected.** A `crash_only` IR entry must name
  the call it evaluates and its stronger-oracle rejection chain; constant
  predicates are refused; `expand_property_ir` and the write guard refuse
  skeletons that still carry a placeholder assertion. The bench L2 gate is
  excused only for a substantiated bug claim. (#468)
- **A cited comment is evidence, not a verdict.** The gate resolves a citation to
  the line it names and decides whether the comment excludes the input from the
  contract or merely documents a limitation; only the former retires a finding.
  (#480)
- `build-run --func` without `--diff`/`--commit` becomes the change surface
  (`symbol:<file>#<name>`); a bare `HEAD` in SOP text is not a change source.
  (#465, fixes #463)
- Releases are published from `v*` tags reachable from `main`; the workflow
  creates the GitHub Release and syncs its notes from this changelog. (#461)

#### Fixed

- The report renderer never overwrites an agent-authored `REPORT.md` or
  `bug_reports/*.md`; only the HTML is regenerated. (#466)
- Campaign litter: gtest result XML dropped into the SUT or OpenHarmony tree is
  swept at campaign end, tests run from `pbt-out/run/` with `--gtest_output`
  redirected, OpenHarmony rebuilds must reuse `--fast-rebuild` unless a gn input
  changed, broad `pkill`/`killall` is blocked, and OpenHarmony test binaries are
  found under `out/<product>/tests`. (#467)
- Demoted-failure wording in `REPORT.md`, `###` caveat subsections, an own unit
  test cited anywhere in a caveat, and caveats without independent evidence are
  detected and held at close-out. (#470, #472)
- xAI login in the compiled Bun binary: every `pi-ai` `auth/oauth/load.js` copy
  is patched to share its OAuth loaders. (#464)
- Chinese finding terminology: 最小反例 in watch summaries and bug-report
  examples. (#462)

#### Changed

- pi 0.87.1: Claude Opus 5.5 in the built-in Anthropic catalog with adaptive
  thinking and a 1M context window; `pi-ai` is a single top-level copy. (#481)
- Model references moved to the Claude 5 family: the binary smoke's dummy model
  is `anthropic/claude-opus-5-5`, `replay` keeps a deliberately weaker author on
  `claude-sonnet-5`, and the `PBT_PHASE_MODELS` examples name
  `claude-opus-5-5`. (#482)

### 中文

#### 新增

- **改动面覆盖上下游。** diff 触及的函数会扩展到调用它们的代码与它们调用的代码
  （有上限，按角色分组写入 `CHANGE_SURFACE.md` 与激活提示）；性质失败时，只要契约
  能从签名、类型、调用方或对称性陈述或推断出来，就是 bug，须带 `Contract evidence:`
  行，不得写成 Design Caveat。(#469)
- **全范围战役必须覆盖范围内每个源文件。** 扫描未索引的文件（PLAN `Skipped`
  模块之外）成为 close-out 问题；`build-run`/`hook-run --scope` 设定战役范围。(#471)
- **降级手法在写下时就被捕获。** 围绕已知坏输入收窄的生成器、预先弱化的 oracle
  （`∨`、`±`、符号等价）、同格 writer 家族缺少 writer 对 writer 的差分、置换参数的
  差分、以及"参考实现抄错"的托辞，在写 `PROPERTIES.md` 时与 close-out 时都会被
  标出。(#473、#474、#475、#476、#477)
- **战役自身产物仍记录着被降级的发现时，拒绝写入 `report.json`**：描述失败的
  Design Caveat、带最小反例或自述失败经过的 passing 条目、符号等价 oracle、置换差分、
  或枚举域漏掉条目自己点名的枚举值。拦截是纠正性的，会指出具体条目。(#478、#479)
- **拒绝无断言的性质测试桩。** `crash_only` IR 条目必须写明被求值的调用及更强
  oracle 的排除链；常量谓词被拒；`expand_property_ir` 与写入守卫拒绝仍带占位断言的
  骨架。bench 的 L2 门只对有据可查的 bug 声明放行。(#468)
- **引用的注释是证据，不是判决。** 门禁把引用解析到它指向的行，判断注释是把该输入
  排除出契约、还是仅记录一个局限；只有前者能撤回一个发现。(#480)
- 未给 `--diff`/`--commit` 时，`build-run --func` 成为改动面
  （`symbol:<file>#<name>`）；SOP 文本里孤立的 `HEAD` 不再被当作改动来源。
  (#465，修复 #463)
- 发版由可从 `main` 到达的 `v*` 标签触发；工作流创建 GitHub Release 并从本
  changelog 同步说明。(#461)

#### 修复

- 报告渲染器不再覆盖 agent 撰写的 `REPORT.md` 与 `bug_reports/*.md`，只重新生成
  HTML。(#466)
- 战役垃圾文件：落在被测代码或 OpenHarmony 树里的 gtest 结果 XML 在战役结束时清扫，
  测试从 `pbt-out/run/` 运行并重定向 `--gtest_output`，OpenHarmony 重编译必须复用
  `--fast-rebuild`（gn 输入未变时），拦截宽泛的 `pkill`/`killall`，并在
  `out/<product>/tests` 下找到 OpenHarmony 测试二进制。(#467)
- `REPORT.md` 里的降级措辞、`###` 子节形式的 caveat、caveat 任意位置引用自身单测、
  以及缺少独立证据的 caveat 都会被识别并在 close-out 时追究。(#470、#472)
- 编译后的 Bun 二进制里 xAI 登录：每一份 `pi-ai` 的 `auth/oauth/load.js` 都打上
  共享 OAuth loader 的补丁。(#464)
- 中文术语：watch 摘要与 bug 报告示例统一使用"最小反例"。(#462)

#### 变更

- pi 0.87.1：内置 Anthropic 目录加入 Claude Opus 5.5（自适应思考、1M 上下文）；
  `pi-ai` 只保留顶层一份副本。(#481)
- 模型引用迁到 Claude 5 系列：二进制冒烟的占位模型改为
  `anthropic/claude-opus-5-5`，`replay` 仍刻意用较弱的作者模型 `claude-sonnet-5`，
  `PBT_PHASE_MODELS` 示例改为 `claude-opus-5-5`。(#482)

## 0.1.24 - 2026-09-21

### English

#### Fixed

- **Generated report artifacts now follow `PBT_LANG`.** `REPORT.md`,
  `REPORT.html`, and each generated per-bug Markdown and HTML page consistently
  render Chinese for `PBT_LANG=zh` and English for `PBT_LANG=en`; the stable
  English `report.json` schema remains the machine-readable contract.

### 中文


#### 修复

- **生成的报告产物现在遵循 `PBT_LANG`。** `REPORT.md`、`REPORT.html` 以及每个
  自动生成的 bug Markdown 和 HTML 页面，在 `PBT_LANG=zh` 时统一使用中文，在
  `PBT_LANG=en` 时统一使用英文；稳定的英文 `report.json` schema 仍是机器可读契约。

## 0.1.23 - 2026-09-20

### English

#### Added

- **Customer-facing HTML reports, rendered from the validated `report.json`.**
  A campaign now emits `REPORT.html` — an overview with a per-bug summary and
  links — plus one HTML and Markdown page per defect, all derived from the
  schema-validated JSON rather than hand-written by the agent. The top-level
  `REPORT.md` is rendered the same way, so the Markdown a developer reads and
  the HTML a customer opens cannot disagree with the machine-readable record.
  The HTML overview is exposed through MCP and through the run artifacts, and
  `docs/report-schema.md` documents the rendered page template.

#### Fixed

- **The HTML is re-rendered at close-out, so a report can no longer ship a
  stale artifact.** Rendering previously ran only in the `report.json` write
  guard, at the moment the agent wrote the file: a campaign that wrote a clean
  report first and its findings later shipped a zero-bug `REPORT.html` with no
  per-bug page, while `report.json` already recorded the failing property and
  the bug. `fireReportJsonSteer` now re-renders from the final schema-validated
  JSON at close-out, and a render failure is reported as a report-json problem
  instead of passing silently. The workflow SOP names the HTML in the campaign
  rules, the `pbt-out/` layout, the `REPORT.md` Output Directories template and
  the close-out checklist, so an artifact list cannot legitimately stop at the
  Markdown.

- **Embedded pi is upgraded to `0.86.0`.** `@earendil-works/pi-coding-agent`
  and `@earendil-works/pi-ai` move together to the latest stable release, and
  the context-runtime test helpers are adapted to the SDK content union the
  upgrade introduced.

#### Validation and SDK

- Regression tests cover the close-out re-render over a stale overview, a
  multi-bug overview with correct totals and one working link per bug (including
  a nested `reportPath` and the per-page back link), the four places the SOP must
  keep naming the HTML, and the Markdown overview.
- The Git/worktree/child-process integration suite gets explicit 30-second test
  and hook timeouts, and the `PbtRunManager` queue-cancellation tests release
  their queue slots through explicit cancellation, so scheduler contention no
  longer produces false failures.
- Embedded pi is `0.86.0`; version output is
  `pi-pbt 0.1.23 (pi 0.86.0)`.

### 中文

#### 新增

- **面向客户的 HTML 报告，从校验后的 `report.json` 渲染。** 一次 campaign 现在会产出
  `REPORT.html`——含逐 bug 摘要与链接的总览——以及每个缺陷各一份 HTML 与 Markdown 页面,
  全部由 schema 校验过的 JSON 派生,而不是 agent 手写。顶层 `REPORT.md` 同样由此渲染,
  因此开发者读的 Markdown 与客户打开的 HTML 不会和机器可读的记录互相矛盾。HTML 总览
  通过 MCP 与运行产物暴露,渲染页面模板记录在 `docs/report-schema.md`。

#### 修复

- **收尾时会重新渲染 HTML,报告不会再带着过期产物发布。** 渲染此前只在 `report.json`
  写入守卫里、也就是 agent 写该文件的那一刻运行:先写干净报告、后写发现问题的 campaign
  会发出一个零 bug、没有逐 bug 页面的 `REPORT.html`,而 `report.json` 里已经记录了失败
  属性与 bug。现在 `fireReportJsonSteer` 会在收尾时从最终 schema 校验过的 JSON 重新
  渲染,渲染失败会作为 report-json 问题上报,而不是静默通过。SOP 在 campaign 规则、
  `pbt-out/` 布局、`REPORT.md` 的 Output Directories 模板与收尾检查清单里都点名了 HTML,
  产物清单不可能合法地停在 Markdown。

- **内嵌 pi 升级到 `0.86.0`。** `@earendil-works/pi-coding-agent` 与
  `@earendil-works/pi-ai` 一同升到最新稳定版;context-runtime 测试辅助代码适配了本次
  升级引入的 SDK content union。

#### 验证与 SDK

- 回归测试覆盖:在过期总览之上收尾重渲染、多 bug 总览的总数与每个 bug 一个可用链接
  (含嵌套 `reportPath` 与逐页返回链接)、SOP 必须点名 HTML 的四处位置,以及 Markdown
  总览。
- Git/worktree/子进程集成套件显式设置 30 秒 test 与 hook 超时;`PbtRunManager` 队列
  取消测试改为显式取消释放队列槽位,调度争抢不再产生假失败。
- 内嵌 pi 为 `0.86.0`;版本输出为 `pi-pbt 0.1.23 (pi 0.86.0)`。

## 0.1.22 - 2026-09-20

### English

#### Added

- **Callers can hand the campaign context the tree does not carry.** `build-run`
  and `hook-run` now accept `--prompt <text>` (short form `-p`) and
  `--prompt-file <path>`, repeatable, values merged in command-line order. The
  text is appended after the SOP entry as an authoritative-context block: it
  narrows scope and adds oracles, but cannot override the build contract. Use it
  for what you already know and the tree does not — which of two similar helpers
  is the real entry point, which directory is legacy, which invariant is worth
  asserting. It is wired through `watch` (forwarded to each spawned `hook-run`)
  and MCP `pbt_start`, documented in the install/subcommand guides, the README
  and the pi-pbt-dev skill, and a `--prompt`/`-p` left without a value is now a
  usage error rather than a silent empty string. A single-string
  `--prompt-append <text>` carries the same idea for a one-line instruction. In
  these subcommands `-p` is the extra-context flag, not pi's print switch: they
  already run headless.

- **Coverage can be turned off from either side.** `--no-coverage` on
  `build-run` and `hook-run`, and an explicit `coverage: off` / `不要覆盖率` in
  the invocation prose for the in-session entries, which have no command line.
  `PBT_CODE_COVERAGE=0` still exists and still wins. Turn it off when the build
  system does not consume `CFLAGS`/`CXXFLAGS`/`LDFLAGS` at all — GN and Bazel
  take their compile flags from their own configuration.

- **The effort tier written in prose is now read.** A campaign launched with
  "effort设为 quick" in the prompt silently ran at `standard` — one such run
  took 53 minutes, the next 217. Parsing is deliberately narrow: an explicit
  key:value or one of a few fixed phrasings. An explicit `--effort` flag or
  `PBT_EFFORT` still wins.

- **`REPORT.md` opens with a verdict and every bug states its formal
  proposition.** The report now leads with a Verdict sentence — worst severity
  and what breaks, or that nothing was found — so "is there anything I need to
  fix now" is the first thing a developer reads. Each bug entry starts from its
  formal statement, severity, a counterexample written as a call rather than a
  bare tuple, and expected/actual, with the framework's verbatim output last.
  `reportContentIssues` joins the close-out gate, so a report missing either is
  an incomplete campaign; an explicitly empty Bugs Found section owes no formal.

#### Fixed

- **A build that also greps is no longer capped at the scan ceiling.**
  `isScanCommand` fired on the mere presence of grep/rg/find and ran before the
  build check, so `./build.sh … && rg error build.log` was capped at 60 s and
  the compile was killed mid-flight — twelve times in one field campaign. The
  agent worked around it with `nohup` plus sleep-and-poll. Machine-wide scans do
  not escape through this: `isMachineWideScan` still blocks `find /` outright,
  above and independent of any timeout.

- **The campaign is told when the build system ignores environment compile
  flags.** Verified on a real OpenHarmony tree: building with
  `CXXFLAGS="--coverage -DPBT_PROBE_MARKER"` left zero occurrences of the
  marker in `build.ninja` or the compile lines, so `pbt-out/code-coverage/`
  stays empty by construction. The system prompt now says so and names
  `use_clang_coverage` as the trap not to spring, instead of leaving an empty
  directory to be misread — a previous campaign spent an 11130-target
  instrumented rebuild on that guess.

#### Documentation

- **Volcengine (火山引擎) model configuration guide** for GLM models served
  through the Volcengine AI Gateway (`docs/models-glm-volcengine.md` and its
  Chinese counterpart).

#### Validation and SDK

- Regression tests cover `--prompt` / `--prompt-file` parsing, the
  build-not-a-scan classification, the coverage-off switches and the
  report-content gate.
- Embedded pi stays `0.85.1`; `pi-pbt --version` reports
  `pi-pbt 0.1.22 (pi 0.85.1)`.

### 中文

#### 新增

- **调用方可以把代码树读不出的上下文交给 campaign。** `build-run` 与 `hook-run`
  新增 `--prompt <文本>`(短形式 `-p`)与 `--prompt-file <路径>`,可重复,按命令行顺序
  合并。文本作为"权威上下文"块追加在 SOP 条目之后:收窄范围、补充 oracle,但不能覆盖
  构建契约。用于代码树说不出、而你已知的信息——两个相似 helper 哪个才是真正入口、哪个
  目录是遗留代码、该断言哪条不变量。该能力已接入 `watch`(透传给每个拉起的 `hook-run`)
  与 MCP `pbt_start`,并在安装/子命令指南、README 与 pi-pbt-dev skill 中记录;
  `--prompt`/`-p` 缺值现在是用法错误,不再静默变成空字符串。单字符串的
  `--prompt-append <文本>` 是同一意图的一次性指令形式。在这些子命令里 `-p` 是
  "额外上下文"标志,不是 pi 的 print 开关——它们本来就是无头运行。

- **覆盖率可以从任一侧关闭。** `build-run` 与 `hook-run` 支持 `--no-coverage`;无命令行
  的会话内入口则在调用语里写 `coverage: off` / `不要覆盖率`。`PBT_CODE_COVERAGE=0`
  仍然有效且优先级最高。当构建系统完全不消费 `CFLAGS`/`CXXFLAGS`/`LDFLAGS`(GN 与
  Bazel 从自身配置取编译标志)时应当关闭。

- **写在提示里的 effort 档位现在会被读取。** 提示里写 "effort设为 quick" 的 campaign
  此前静默按 `standard` 运行——一次跑了 53 分钟,下一次 217 分钟。解析刻意收窄(显式
  key:value 或少数固定说法);`--effort` 标志或 `PBT_EFFORT` 环境变量仍然优先。

- **`REPORT.md` 以结论开头,每个 bug 都给出形式化命题。** 报告现在先给一句 Verdict——
  最严重等级与什么会被破坏,或"未发现问题"——让"现在有没有要修的东西"成为开发者读到的
  第一句。每个 bug 条目以形式化陈述、严重级别、写成调用的反例、期望/实际开头,框架的
  原始输出放到最后。`reportContentIssues` 已加入收尾门禁:缺任一项即视为 campaign 未
  完成;显式为空的 Bugs Found 段落不需要形式化命题。

#### 修复

- **既构建又 grep 的命令不再被按扫描上限截断。** `isScanCommand` 只要看到 grep/rg/find
  就触发,且分支排在构建判断之前,于是 `./build.sh … && rg error build.log` 被限时 60
  秒、编译被中途杀掉——一次现场 campaign 里发生了十二次。agent 只能用 `nohup` 加轮询
  绕过。全机扫描不会因此漏网:`isMachineWideScan` 依旧在最上层直接拦截 `find /`,独立
  于任何超时。

- **构建系统忽略环境编译标志时,campaign 会被如实告知。** 在真实 OpenHarmony 树上验证:
  以 `CXXFLAGS="--coverage -DPBT_PROBE_MARKER"` 构建后,`build.ninja` 与编译命令行里该
  标记出现零次,因此 `pbt-out/code-coverage/` 天然为空。现在 system prompt 会说清这一点,
  并指出 `use_clang_coverage` 是不要踩的陷阱,而不是留下一个空目录让人误读——上一次
  campaign 正是因为这个猜测花掉了一次 11130 目标的插桩重建。

#### 文档

- **火山引擎(Volcengine)模型配置指南**:通过 Volcengine AI Gateway 使用 GLM 模型
  (`docs/models-glm-volcengine.md` 及中文版)。

#### 验证与 SDK

- 回归测试覆盖 `--prompt` / `--prompt-file` 解析、"构建不是扫描"的分类、覆盖率关闭开关
  以及报告内容门禁。
- 内嵌 pi 保持 `0.85.1`;`pi-pbt --version` 输出 `pi-pbt 0.1.22 (pi 0.85.1)`。

## 0.1.21 - 2026-09-18

### English

#### Fixed

- **A build that runs in a different checkout than the campaign is stopped
  before it starts.** A field campaign was given a build directory in one
  provisioned workspace while pi-pbt was launched in another — two paths
  differing only by a hash suffix. The agent faithfully ran a full OpenHarmony
  component build there, spending 342 s of a 53-minute campaign on artifacts
  nothing downstream could use; the mismatch surfaced only much later, when a
  test file written into that tree tripped the outside-repo write guard. A build
  command whose `cd` target shares no tree with the campaign's source is now
  blocked, with a corrective reason naming both paths. Paths count as one tree
  when either contains the other, so the normal shape — build root above the
  module — still passes, as do relative `cd`s and commands with no `cd`, and
  paths are normalized first so `..` cannot walk out of the tree. Only build
  commands are judged: reading a reference checkout elsewhere stays legitimate.
  The comparison uses the campaign's SOURCE tree rather than the working
  directory, because `hook-run` deliberately works from an empty clean-room
  while the SUT stays in its own checkout; the detected OpenHarmony workspace is
  a legitimate root too, since `build.sh` sits above the component. `build-run`
  applies the same rule to `--workdir` and `--repo` during argument validation,
  and both installation guides document the requirement.

- **The agent is told the truth about C++ coverage instead of discovering it
  mid-campaign.** On a machine with neither gcovr nor lcov, no `--coverage` is
  injected — while the workflow tells the agent coverage is already configured
  and must not be hand-rolled. In the same field campaign the agent checked the
  build files, correctly saw no coverage flag, concluded the instruction was
  wrong, and took over: roughly thirty rounds and five full rebuilds hand-running
  `gcov`, first against a version mismatch and then against gcov's file-naming
  rules, never producing a single `.gcov`. The system prompt now states plainly
  when coverage is NOT enabled, names the fix (`pip3 install --user gcovr`,
  which needs no root), and rules out the three moves that consumed that budget:
  adding coverage flags by hand, rebuilding to change compilers, and running
  `gcov` directly on object directories.

- **A reporter the agent installs now takes effect.** Tool detection is cached
  once per process, so a `gcovr` installed on the agent's own initiative was
  ignored by collection and finalization and rendered nothing. A reporter
  install marks the probe stale; the next command re-probes and re-applies the
  coverage environment.

- **The readiness note warns about CMake's cached flags.** Coverage flags travel
  as environment variables and CMake reads them only when it FIRST configures a
  build tree, so re-running a target in a tree configured earlier produces no
  data however the environment is set. The note says so and directs the agent to
  configure a fresh build tree rather than edit coverage flags into the project.

- **The C++ compiler probe asks the compiler the build will use** (`$CXX`,
  including forms like `ccache clang++`), falling back to `c++`/`g++`/`clang++`.
  A host with a versioned or cross compiler and no generic `c++` was previously
  read as having no C++ toolchain at all.

#### Added

- **C++ coverage is collected through llvm-cov.** A clang machine with
  `llvm-profdata` and `llvm-cov` but no gcov reporter selects LLVM
  instrumentation and writes `.profraw` — and previously had no collector at
  all, so those campaigns produced no C++ report and no gap data. `raw/*.profraw`
  is now merged with `llvm-profdata` and rendered with `llvm-cov export
  -format=lcov` (feeding the existing claim cross-check) and `llvm-cov show
  -format=html`. gcov needs no binary because its counters sit beside the
  objects, but llvm-cov reads them out of the executable, so the instrumented
  binaries are located: the usual build outputs are walked at bounded depth
  rather than the whole project, executables are identified by ELF/Mach-O magic
  rather than the exec bit, and the campaign's own `*_pbt_test` harness is ranked
  first. An unmergeable profile and a profile with no locatable binary each
  report a note instead of failing the campaign.

#### Validation and SDK

- Cross-workspace detection is tested with the field log's real paths, including
  path normalization, the `hook-run` clean-room shape, and blank roots that must
  not become a match-everything root.
- LLVM collection is verified end to end against the real toolchain: the test
  compiles an instrumented binary with `clang++`, runs it under the campaign's
  own `LLVM_PROFILE_FILE` pattern, collects, and asserts the parsed lcov
  separates the function that executed from the one that did not. It skips where
  clang/llvm are absent.
- Embedded pi remains `0.85.1`; version output is
  `pi-pbt 0.1.21 (pi 0.85.1)`.

### 中文

#### 修复

- **在与 campaign 不同 checkout 里运行的构建，会在开始前被拦下。** 现场一次 campaign
  收到的构建目录属于一个 provisioned 工作区，而 pi-pbt 启动在另一个——两条路径只差一个
  哈希后缀。agent 忠实地在那边跑完整个 OpenHarmony 组件构建，在 53 分钟的 campaign 里
  花掉 342 秒，产出后续完全用不上；错配直到很久以后才暴露，是 agent 往那棵树里写测试
  文件时撞上"仓外写入"守卫。现在 `cd` 目标与 campaign 源码树不同树的构建命令会被拦下,
  纠正话术同时给出两条路径。判定规则是"互为包含即同树",所以正常形态不受影响:构建根在
  模块之上、仓内相对 `cd`、完全没有 `cd` 都放行;路径会先规范化,`..` 无法借此走出树外。
  只判构建命令:去别的 checkout **读**参考实现仍然正当。比较基准是 campaign 的**源码树**
  而非工作目录,因为 `hook-run` 会刻意在空的 clean-room 里工作、SUT 留在自己的 checkout;
  探测到的 OpenHarmony 工作区同样是合法根,因为 `build.sh` 就在组件之上。`build-run` 在
  参数校验阶段对 `--workdir` 与 `--repo` 应用同一规则,中英文安装指南均记录该约束。

- **关于 C++ 覆盖率，agent 现在被如实告知，而不是自己中途发现。** 在既没有 gcovr 也
  没有 lcov 的机器上不会注入 `--coverage`,而工作流却告诉 agent 覆盖率已经配好、不要
  自己配。同一次现场 campaign 里,agent 检查构建文件、正确发现没有覆盖率标志、断定指令
  有误,于是接管:约三十轮和五次完整重建去手跑 `gcov`,先撞版本不匹配、再撞 gcov 的文件
  命名规则,**始终没有产出任何 `.gcov`**。现在 system prompt 会明确说明覆盖率**未启用**、
  给出解决命令(`pip3 install --user gcovr`,不需要 root),并禁止烧掉那次预算的三个动作:
  自己加覆盖率标志、为换编译器重建、直接对对象目录手跑 `gcov`。

- **agent 装上的 reporter 现在会生效。** 工具探测每进程缓存一次,因此 agent 自行装上的
  `gcovr` 会被收集与收尾阶段忽略、什么也渲染不出。现在安装 reporter 会让探测失效,下一
  条命令重新探测并重新应用覆盖率环境。

- **提示中加入 CMake 缓存告警。** 覆盖率标志以环境变量传递,而 CMake 只在**首次**配置
  构建树时读取,因此在更早配置好的树里重跑目标,无论环境怎么设都不会产生数据。提示会
  说明这一点,并要求 agent 新建构建树,而不是把覆盖率标志改进项目里。

- **C++ 编译器探测改为询问构建真正使用的编译器**(`$CXX`,兼容 `ccache clang++` 这类
  写法),再回退 `c++`/`g++`/`clang++`。此前带版本号或交叉编译器、且没有通用 `c++` 的
  机器会被误判为完全没有 C++ 工具链。

#### 新增

- **C++ 覆盖率支持通过 llvm-cov 收集。** 装有 `llvm-profdata` 与 `llvm-cov`、但没有
  gcov reporter 的 clang 机器会选择 LLVM 插桩并写出 `.profraw`,而此前**根本没有对应的
  收集器**,这类 campaign 既没有 C++ 报告也没有覆盖缺口数据。现在 `raw/*.profraw` 会由
  `llvm-profdata` 合并,并通过 `llvm-cov export -format=lcov`(接入既有的"声称 vs 实际
  执行"交叉核对)与 `llvm-cov show -format=html` 渲染。gcov 不需要二进制,因为计数器就在
  对象文件旁边;而 llvm-cov 必须从可执行文件里读取,因此需要定位插桩后的二进制:只在常见
  构建产物目录内按受限深度遍历而不是全项目扫描,用 ELF/Mach-O magic 而非执行位判断可执行
  文件,并把 campaign 自己的 `*_pbt_test` 排在最前。无法合并的 profile、以及找不到二进制
  的情况,都会产出带说明的条目,而不是让 campaign 失败。

#### 验证与 SDK

- 跨工作区检测用现场日志里的真实路径做回归,覆盖路径规范化、`hook-run` 的 clean-room
  形态,以及空根不得退化成"匹配一切"。
- LLVM 收集走真实工具链端到端验证:测试用 `clang++` 编出插桩二进制,按 campaign 自己的
  `LLVM_PROFILE_FILE` 模式运行,再走收集器,断言解析出的 lcov 能区分执行过与未执行的函数;
  缺 clang/llvm 的机器上跳过。
- 内嵌 pi 保持 `0.85.1`;版本输出为 `pi-pbt 0.1.21 (pi 0.85.1)`。

## 0.1.20 - 2026-09-17

### English

#### Changed

- **`--mode json` is now a compact event log, not pi's raw session stream.**
  Each line describes something the agent did: `message_end` reduced to its
  prose, tool calls, stop reason and token usage; `tool_execution_start` /
  `tool_execution_end` with large strings clamped in place; and the retry,
  compaction and settle transitions. Token-level deltas (`text_delta`,
  `thinking_delta`, `toolcall_delta`), partial tool output
  (`tool_execution_update`, `bash_execution_update`) and the duplicated full
  snapshots (`turn_end`, and `agent_end` carrying every message of the run) are
  dropped. Thinking blocks become a `thinkingChars` count. Unknown event types
  are retained rather than silently swallowed, with the same string and array
  clamping applied; use `--mode json-full` when a consumer needs payloads
  guaranteed unmodified.
- **`--mode json-full` streams pi's complete protocol unchanged** for consumers
  that need every delta. Both JSON modes still reject `--tui`, override
  inherited `PBT_HOOK_TUI=1`, route the build preflight to stderr, and leave
  exit-code semantics untouched.

#### Fixed

- **A missing test dependency no longer deadlocks a campaign.** The workflow
  told the agent not to install automatically and to obtain explicit permission
  for any download, while the randomness guard permits the offline fallback only
  after a real acquisition attempt — so a headless `hook-run`, with nobody to
  ask, could neither acquire the framework nor declare the fallback. Acquisition
  is now authorized and expected, for every dependency in every language:
  configured repositories and enterprise mirrors — run directly when already
  root or the manager is user-owned, `sudo -n` only when elevation is actually
  required and available — then the language package manager in user scope, then
  vendoring the source pinned to a recorded revision and verified before it is
  compiled, each with a timeout and a drop to the next rung on failure. Adding a package repository to
  the system and leaving `sudo` interactive remain forbidden, and the inventory
  itself stays read-only. When every rung genuinely fails the campaign still runs
  to completion under the existing `PBT-FALLBACK:` protocol, which keeps the
  downgrade visible in the test file and `REPORT.md`.
- Acquisition tracking now covers the ways dependencies are actually obtained,
  so "every language" holds in the code and not just in the prose. An offline
  vendor (`cp`/`cp -R`/`cp --recursive`, `rsync --archive`, `tar`, `unzip` of a
  framework tree) counts, so air-gapped sites copying from a local mirror are no
  longer credited with nothing. So does manifest-driven acquisition: Java,
  Kotlin, Scala and Swift have no install command to match — the dependency goes
  into `pom.xml` / `build.gradle[.kts]` / `libs.versions.toml` / `build.sbt` /
  `Package.swift` and the build tool fetches it — so both that manifest edit and
  the subsequent `mvn` / `gradle` / `sbt` / `swift package resolve` /
  `dotnet restore` step now register. Rantly, Hedgehog, PropCheck and FuzzTest
  were missing from the recognized names and are included.
- OpenHarmony keeps its exception on the technical point only — a host package
  is not a GN target — but an absent `third_party/rapidcheck` is now vendored
  the way the tree already carries googletest, instead of ending the run.

#### Documentation

- OpenHarmony rebuild-speed parameters, measured on the build host: the same
  no-op incremental `base_unittest` build takes 27 s normally and 13 s with
  `--fast-rebuild`, which skips prepare/preloader/loader/gn. That is also why it
  must stay out of the preflight and out of the first rebuild after a campaign
  writes `test/pbt/BUILD.gn` and registers the target in `bundle.json`.
  `--ccache` is already hb's default, `--jobs` is deprecated on that entry
  point, `--load-test-config` must stay enabled, and
  `enable_notice_collection=false` measured 26 s against the 27 s baseline, so it
  does not pay for its forced gn regen. `build_system.sh` on a HarmonyOS tree is
  unverified here — check its own `--help` before reusing these flags.
- Installation and subcommand guides document both JSON modes and the dependency
  acquisition order.

#### Validation and SDK

- Compact-filter unit tests, mode parsing and argv translation, and a real CLI
  comparison that first asserts the full stream does contain `message_update` /
  `turn_end` before asserting the compact one does not.
- A dependency-acquisition policy suite pins the skills against a permission
  gate returning, the system-prompt inventory block against a "without
  permission" line, and every unresolved dependency against having no
  offline-viable rung.
- Embedded pi remains `0.85.1`; version output is
  `pi-pbt 0.1.20 (pi 0.85.1)`.

### 中文

#### 变更

- **`--mode json` 现在是精简事件日志，不再是 pi 的原始会话流。** 每行对应 agent
  真正做的一件事：`message_end` 精简为正文、工具调用、停止原因与 token 用量；
  `tool_execution_start` / `tool_execution_end` 保留身份，长字符串就地截断；以及
  重试、压缩、settle 这些转换。token 级增量（`text_delta`、`thinking_delta`、
  `toolcall_delta`）、工具中间输出（`tool_execution_update`、
  `bash_execution_update`）和重复的全量快照（`turn_end`，以及携带整轮全部消息的
  `agent_end`）都被丢弃。思考块只保留 `thinkingChars` 长度计数。未知事件类型会被保留
  而不是静默吞掉，但同样会应用字符串与数组截断；需要保证载荷不被修改的消费者请用
  `--mode json-full`。
- **`--mode json-full` 原样输出 pi 的完整协议**，供需要每个增量的消费者使用。两种
  JSON 模式仍然拒绝 `--tui`、覆盖继承的 `PBT_HOOK_TUI=1`、把构建 preflight 输出送到
  stderr，并且都不改变退出码语义。

#### 修复

- **缺少测试依赖不再让战役卡死。** 此前 workflow 告诉 agent 不要自动安装、任何下载
  都需要显式许可，而随机数守卫只在真实尝试获取之后才放行离线降级——于是无人值守的
  `hook-run` 没有人可问，既拿不到框架，也声明不了降级。现在获取是被授权且被期待的
  行为，适用于所有语言的所有依赖：已配置的仓库与企业内网镜像（已是 root 或包管理器属
  用户自有时直接执行，仅在确需且可用时才加 `sudo -n`）、用户态的语言包管理器、vendor
  源码（固定到记录在案的 revision 并在编译前校验），每一级都带超时，失败即降到下一级。仍然禁止往系统添加
  软件源，也禁止让 `sudo` 交互；依赖盘点本身保持只读。全部失败时战役照常跑完，走既有
  的 `PBT-FALLBACK:` 协议，降级在测试文件和 `REPORT.md` 中都留痕。
- 获取动作的识别现在覆盖依赖实际的获得方式，"所有语言"落到代码而不只是文案。离线
  vendor（对框架源码树执行 `cp`/`cp -R`/`cp --recursive`、`rsync --archive`、`tar`、
  `unzip`）计为真实尝试，内网隔离、只能从本地镜像复制的站点不再颗粒无收。清单式获取
  同样计入：Java、Kotlin、Scala、Swift 根本没有可匹配的安装命令——依赖写进 `pom.xml`、
  `build.gradle[.kts]`、`libs.versions.toml`、`build.sbt`、`Package.swift`，由构建工具
  拉取——因此清单改动本身以及随后的 `mvn`/`gradle`/`sbt`/`swift package resolve`/
  `dotnet restore` 都会被记录。此前遗漏的 Rantly、Hedgehog、PropCheck、FuzzTest 也已
  补进可识别的框架名。
- OpenHarmony 仅在技术点上保留例外——host 包不是 GN target——但 `third_party/rapidcheck`
  缺失时改为按树中已有的 googletest 方式 vendor 进去，而不是直接结束运行。

#### 文档

- OpenHarmony 构建加速参数，基于构建机实测：同一次无改动的 `base_unittest` 增量构建
  常规耗时 27 秒，加 `--fast-rebuild` 为 13 秒，因为它跳过 prepare/preloader/loader/gn。
  这也正是它不能进 preflight、也不能用于战役写入 `test/pbt/BUILD.gn` 并在
  `bundle.json` 注册目标之后第一次重建的原因。`--ccache` 已是 hb 默认值，`--jobs` 在
  该入口已标记 deprecated，`--load-test-config` 必须保持开启，而
  `enable_notice_collection=false` 实测为 26 秒对 27 秒基线，不足以抵消它强制触发的
  gn 重新生成。HarmonyOS 树上的 `build_system.sh` 未在此验证，复用这些参数前请先对该
  脚本执行 `--help` 确认。
- 安装与子命令指南记录了两种 JSON 模式及依赖获取顺序。

#### 验证与 SDK

- 精简过滤器单测、模式解析与 argv 翻译，以及真实 CLI 的对比测试：先断言完整流中确实
  含有 `message_update` / `turn_end`，再断言精简流中没有。
- 依赖获取策略套件钉住三件事：skill 不得退回许可门、system prompt 的依赖清单块不得
  再出现"未经许可不得获取"、每个未解析依赖都必须至少有一条不需要网络的可行路径。
- 内嵌 pi 保持 `0.85.1`；版本输出为 `pi-pbt 0.1.20 (pi 0.85.1)`。

## 0.1.19 - 2026-09-16

### English

#### Added

- **Live JSON event streams for `hook-run` and `build-run`.** Pass
  `--mode json` to emit pi SDK events as JSONL on stdout, including assistant
  updates and tool execution events. Capture stdout separately from stderr;
  build preflight output remains available in `build.log` and goes to stderr
  in JSON mode. No session-file tailing wrapper is required.
- `--mode text` keeps the existing output. JSON mode rejects an explicit
  `--tui` and overrides inherited `PBT_HOOK_TUI=1`. Missing, repeated or invalid
  mode values fail argument validation. Output mode does not change verdict
  semantics: hook-run retains its report gate; build-run retains preflight
  failure exit 3 and ordinary pi behavior after preflight succeeds.

- **Retry unfulfilled tool-call promises.** An explicit immediate promise to use
  an available tool with no actual tool call receives up to two corrective
  continuations per campaign. Real tool calls, advice/examples, cancellation and
  provider errors are excluded; empty responses use the separate bounded recovery.

#### Documentation

- Bilingual streaming examples use `set -o pipefail`, `tee events.jsonl` and
  separate stderr. Event JSONL is not the final `report.json` or the saved
  session format, and may contain sensitive tool inputs and output.
- Upgrade checklists explicitly refresh installed host-agent skills with
  `pi-pbt skill-install --force`, reusing the original host/project/custom path.
- GLM/DeepSeek configuration examples are pinned to CLIProxyAPI's Devin-channel
  registry and distinguish channel context/output limits from the requested
  output budget; they are linked from installation and skill guides and
  included in the public documentation mirror.

#### Validation and SDK

- Parser/argv, preflight stdout/stderr separation and exit-code regressions,
  plus real CLI JSON-event tests with a local scripted provider.
- Embedded pi remains `0.85.1`; version output is
  `pi-pbt 0.1.19 (pi 0.85.1)`.

### 中文

#### 新增

- **`hook-run` 与 `build-run` 原生 JSON 实时事件流。** 加 `--mode json` 后，stdout
  输出 pi SDK 的 JSONL 事件，包括 assistant 更新和工具执行事件，不再需要扫描
  session 文件的外置脚本。JSON 模式的构建 preflight 输出走 stderr，完整日志仍保存在
  `build.log`。
- `--mode text` 保持既有文本输出；JSON 模式拒绝显式 `--tui`，并覆盖继承的
  `PBT_HOOK_TUI=1`。模式缺值、重复或非法值会报参数错误。输出模式不改变裁决语义：
  hook-run 保留报告门禁；build-run 仍在 preflight 失败时退出 3，成功后沿用普通 pi 行为。

- **只说不调工具时纠正重试。** 明确承诺立即调用可用工具却未发出真实调用时，每轮
  战役最多纠正续跑两次；已有真实调用、建议/示例、取消和 provider 错误不触发。
  空响应仍走独立的有界恢复，不无限循环。

#### 文档

- 中英文给出 `set -o pipefail`、`tee events.jsonl` 和 stderr 分流示例。事件 JSONL
  不等于最终 `report.json`，也不是磁盘会话文件格式；其中可能含敏感的工具输入和输出。
- 升级清单明确要求替换二进制后执行 `pi-pbt skill-install --force`，并复用原来的
  宿主、项目或自定义安装位置。
- GLM/DeepSeek 配置示例按 CLIProxyAPI Devin 渠道的固定提交核对，区分渠道上下文/
  输出上限与实际请求预算；安装与 skill 指南已链接该子文档，公开镜像同步提供。

#### 验证与 SDK

- 参数解析/透传、构建 stdout/stderr 分流和退出码回归，以及本地受控 provider 驱动的
  真实 CLI JSON 事件测试。
- 内嵌 pi 保持 `0.85.1`；版本输出为 `pi-pbt 0.1.19 (pi 0.85.1)`。

## 0.1.18 - 2026-09-16

### English

#### Replacement build — 2026-09-16

The v0.1.18 archives were replaced under the same version at the maintainer's
request. Download the ZIP and its checksum again; an older cached archive and
a new checksum are not a matching pair. The version string is unchanged.

- Fix installer discovery of bundled `fd`/`rg`: retain executable-adjacent tools
  by default and honor an explicit agent directory.
- Archive each dev-skill run's `report.json` with its matching `REPORT.md`;
  preserve previous completed results separately and reject nonempty round
  destinations instead of mixing runs. Refresh an installed skill with
  `pi-pbt skill-install --force` after replacing the binary.
- Publish the complete linked user-guide set; introduce structured results before
  CI/MCP references and validate relative document and heading links.

#### Added

- **Structured campaign reports.** `report.json` records the tested revision,
  absolute repository/test paths, bidirectional property-to-bug links and exact
  reproduction commands. Validation runs when the report is written and at the
  terminal gate; an empty successful campaign cannot pass. An honest failed
  build may report zero executed properties and yields hook-run exit 3.
- **Local C++ dependency inventory.** Native campaigns discover existing project
  RapidCheck/GoogleTest dependencies before querying installed dpkg, pacman, RPM
  or Homebrew packages. `dependencies.json` records paths, versions, architecture
  and query diagnostics. Discovery is read-only and offline; configured system
  repositories/internal mirrors precede permission-gated public downloads.
  Host packages are not assumed compatible with an OpenHarmony GN/ARM target.
- **Bounded empty-response recovery.** A normal empty/thinking-only `stop` or
  output-budget `length` response gets one recovery continuation in the same
  awaited pi prompt. Older successful tool text, and oversized recent multipart
  results, are shortened for model requests without modifying the saved session
  or breaking tool-call/result pairs. Recovery prioritizes honest report
  completion; repeated empty responses stop, and cancellation/errors do not
  trigger a new campaign. Configured-window pressure also prioritizes closeout.
- **Guard diagnostics.** Campaign-only `guards.jsonl` records corrective blocks,
  redacts credentials and follows the selected artifact directory. Prior-run
  logs do not leak into a later clean run.

#### Fixed

- Manifest edits preserve existing entries and their containing scopes, reject
  duplicate-key shadowing, and require shell mutations to use checked edits.
  Additive sibling registrations and quoted commands are no longer misclassified.
- Native-build recognition handles `timeout`, environment/locking wrappers,
  compiler caches and supported shell/interpreter flags, instead of rejecting
  real builds because their command starts with a wrapper. Help/version probes,
  arithmetic expressions and invalid shell-builtin chains are not build evidence.
- Managed runs prefer a complete report pair over a stray nested directory and
  count bug evidence across both supported artifact layouts. Worktree JSON paths
  are relocated through parsing/serialization rather than raw substitution.
- OpenHarmony harness detection reads generated build files rather than relying
  only on PLAN prose. `COVERAGE_STATUS.md` is accepted consistently, and Chinese
  empty Design Caveats markers/table skeletons no longer trigger false warnings.
- Project dependency candidates require the correct framework headers. Installed
  library/config paths survive inventory truncation, query failures are not
  silently treated as missing packages, and non-C++ campaigns do not receive
  irrelevant RapidCheck installation advice.

#### Documentation and validation

- OpenHarmony examples now prefer native `host_product`, with an existing
  `base_unittest` preflight before generated PBT targets exist. Device products
  remain a fallback for components without host support and with a configured
  runner; CMake is not presented as an interchangeable OH default.
- Consolidated CLI/skill/MCP entry-point guidance, development versus CI usage,
  generated-test recovery via `changes.patch`, standalone regression and replay
  commands. Clarified that plain `-p` is not a CI verdict, hook-run does not check
  out its SHA, CI needs the parent commit, and watch batches may drop older commits.
- Real ArkUI `standard` campaign verified a wrapped host build, one actual
  `coverage_gaps` call, five properties and a schema-valid report with one finding.
  Empty-response recovery is tested through the public pi SDK with a scripted
  provider; it has not been revalidated against the user's original GLM gateway.
- Automated-review tooling now distinguishes absent reviews from unresolved
  findings, preserves the exact merge SHA, and verifies thread ownership before
  replying/resolving. CI remains a mandatory merge gate.
- Embedded pi remains `0.85.1`; `pi-pbt --version` reports
  `pi-pbt 0.1.18 (pi 0.85.1)`.

### 中文

#### 同版本替换构建 — 2026-09-16

按维护者要求替换 v0.1.18 的发行包，版本号不变。请重新下载 ZIP 和对应校验文件；
旧缓存包不能搭配新校验值。仅看 `--version` 无法区分本次重发前后的包。

- 修复安装后内置 `fd`/`rg` 的发现目录：默认保留主程序相邻的 tools，并遵循显式配置目录。
- dev-skill 的 `report.json` 与本轮 `REPORT.md` 一起归档，旧完成结果单独保留；
  非空轮次目录直接拒绝，不串轮。替换二进制后执行 `pi-pbt skill-install --force`
  刷新已安装 skill。
- 补齐公开仓所引用的用户文档；在 CI/MCP 之前介绍结构化结果，并校验文件和章节链接。

#### 新增

- **结构化战役报告。** `report.json` 记录被测提交、仓库/测试绝对路径、性质与问题的
  双向关联，以及完整复现命令。写入时和最终门禁都会校验；没有执行任何性质的成功
  报告不能通过。诚实的构建失败可以记录零条已执行性质，hook-run 返回退出码 3。
- **本机 C++ 依赖清单。** 原生战役先发现项目已有 RapidCheck/GoogleTest，再查询
  dpkg、pacman、RPM 或 Homebrew 已安装包。`dependencies.json` 记录路径、版本、
  架构及查询诊断。探测只读、不联网；依赖获取优先配置好的系统仓库/内网镜像，
  公网下载放最后且须获准。不会假定 host 系统包兼容 OH GN/ARM 目标。
- **有界空响应恢复。** 正常空/thinking-only `stop` 或输出预算耗尽的 `length`
  响应，只在同一个受等待的 pi prompt 内恢复一次。模型请求会缩短旧成功工具输出
  及过大的近期多文本块结果，不修改持久化会话、不破坏工具调用与结果的配对。
  恢复优先如实完成报告，再次空响应即停止；取消和错误不会重新拉起战役。接近
  配置窗口上限时也优先收尾，不硬编码模型的真实 token 上限。
- **守卫诊断。** 战役专属 `guards.jsonl` 记录纠正性拦截，对凭据脱敏，并跟随产物
  目录；上一轮的日志不会污染下一轮没有拦截的战役。

#### 修复

- Manifest 编辑保留既有条目及所属容器，拒绝重复键覆盖；shell 改写须改走可校验
  的 edit。合法的兄弟对象注册与带引号的命令不再误伤。
- 原生构建识别支持 `timeout`、环境/锁包装器、编译缓存及受支持的 shell/interpreter
  参数，不再因为命令前有包装层就声称“未构建”。版本/帮助查询、算术表达式及无效
  shell 内建命令链不能充当构建证据。
- 托管运行优先选择完整报告对，不被空嵌套目录误导；两种产物布局的 bug 证据均参与
  裁决。Worktree JSON 路径通过解析后重写迁移，避免特殊字符破坏报告。
- OH harness 判断读取真实构建文件，不再只依赖 PLAN 文案。统一放行
  `COVERAGE_STATUS.md`；中文空 Design Caveats 标记与空表骨架不再误报。
- 项目依赖需具备对应框架头文件；清单截断优先保留库/构建配置路径；查询失败不冒充
  未安装；非 C++ 战役不再收到无关的 RapidCheck 安装建议。

#### 文档与验证

- OH 默认示例改为 `host_product`；初次 preflight 使用已有 `base_unittest`，不要求
  尚未生成的 PBT target。设备产品只用于无 host 支持且已有 runner 的组件；不再把
  CMake 描述为可随意切换的 OH 默认方案。
- 整理 CLI/skill/MCP 入口、开发期与 CI 用法、通过 `changes.patch` 取回生成测试、
  固化入库及独立回归/复现命令。明确普通 `-p` 不是 CI 裁决、hook-run 不会检出 SHA、
  CI 需要父提交，以及 watch 的批次上限。
- ArkUI 的真实 `standard` 战役完成带包装的 host 构建，实际调用一次 `coverage_gaps`，
  产生五条性质和含一个问题的合法报告。空响应恢复通过公开 pi SDK 的受控 provider
  测试验证；尚未在用户原始 GLM 网关上复测，不能声称所有 provider 均已实证恢复。
- 评审工具区分“评审缺席”与“已有未解决问题”，合并仍钉住精确 SHA；答复/关闭线程
  前先校验所属 PR。CI 全绿仍是合并硬门禁。
- 内嵌 pi 保持 `0.85.1`；版本输出为 `pi-pbt 0.1.18 (pi 0.85.1)`。

## 0.1.17 - 2026-09-14

### English

#### Added

- **Bulk-rewrite guard.** A full-file `write` to a pre-existing file of 30 lines
  or more that this campaign did not author is blocked and redirected to `edit`.
  Generalizes v0.1.16's manifest allow-list: the defect is not *which file* but
  *how much of someone else's file one tool call destroys*. Four exemptions keep
  the honest cases working — the campaign's own generated trees, generated-test
  naming (a re-run legitimately rewrites last campaign's property test), files
  the campaign created earlier in the session, and files small enough that
  replacing them hides nothing. Corrective, never terminating.
- **Per-phase model routing** (`PBT_PHASE_MODELS`), off unless configured. The
  phase is read off the artifacts, never from an agent-declared transition.
  There is deliberately no built-in routing table: Scan is where the campaign
  extracts the spec clauses that override the oracle, so downgrading it makes
  every downstream property test the wrong law and report a false pass.
- `scripts/pr-review-comments.sh` — the automated-review merge gate. Exits 0
  when the current head has been reviewed with no unresolved P0/P1, 1 while one
  is open, 2 on a usage or API error, and 3 until the current head is reviewed;
  `--wait` polls through that last state and the clean path prints the gated sha
  for `gh pr merge --match-head-commit`.

#### Fixed

- **Artifact-driven checks now look where the campaign actually wrote.** They
  resolved `<cwd>/pbt-out` unconditionally, but both subcommands redirect that
  directory with `--out` and the MCP path points it at the run directory. The
  missing-REPORT steer was therefore dead on both subcommand paths since it
  landed, and the same hardcoding sat in sixteen other places including the
  whole coverage-ledger machinery. Resolution now probes the configured
  directory, its nested `pbt-out/`, and the `<cwd>/pbt-out` fallback, and takes
  the one holding an artifact from **this** campaign — freshness matters because
  `build-run --out` defaults to `<repo>/pbt-out` and only creates it, so a
  repeat run finds the previous campaign's files sitting there.
- The missing-REPORT steer names the resolved absolute path. `hook-run` chdirs
  to its own clean workdir, so an agent following a relative `pbt-out/REPORT.md`
  wrote where the gate does not look and the corrective round still exited 2.
- `hook-run`'s gate accepts a third artifact root, its own cleaned workdir, so a
  campaign whose `REPORT.md` landed in the `<cwd>/pbt-out` fallback is no longer
  reported as died-before-Review. Opt-in, and only `hook-run` opts in: `kea`
  shares the output variable but runs in the persistent SUT root.
- `build-run --out <custom-dir>` now finalizes coverage in that directory.
  Report generation and the execution-evidence append silently targeted
  `<cwd>/pbt-out`. Native profiles are rendered from the instrumentation
  directory bound at the first campaign command, which is not always the
  artifact root the agent ended up using.
- In-place runs sweep their own test binaries' leftovers from the repository
  root; a clean passing campaign no longer hands back a dirty tree.
- A campaign that narrates its report instead of writing `pbt-out/REPORT.md`
  gets one last-chance steer at `agent_end`.
- Incremental scope no longer treats previously generated `*_pbt_test.*` files
  as production code to test.

#### Changed

- **`pbt-native/` is the last resort.** Harness placement has three rungs now:
  extend the repository's existing test target, then build the test tree the
  project *should* have in its own conventional location, and only then fall
  back to a standalone `pbt-native/`.
- Registering the campaign's test target is stated as a targeted `edit` in the
  workflow SOP and in both languages of the `build-run` prompt.

#### Documentation

- `PBT_OUT_DIR` and `PBT_PHASE_MODELS` documented in both installation guides,
  including that the subcommands set `PBT_OUT_DIR` automatically and that users
  must not export it.
- The worktree isolation contract now names `build_cmd` as its one deliberate
  exception, next to the contract it qualifies.
- `AGENTS.md` gains the automated-review merge gate as a cardinal rule, and the
  requirement to write commit messages to a file (backticks in a quoted `-m`
  run as command substitution).

#### Embedded SDK

- Embedded pi `0.85.1` (unchanged). `pi-pbt --version` reports
  `pi-pbt 0.1.17 (pi 0.85.1)`.

### 中文

#### 新增

- **整文件改写守卫。** 对已存在、30 行及以上、且非本轮战役创建的文件做整文件
  `write` 会被挡下并指向 `edit`。这是对 v0.1.16 那份清单白名单的泛化：缺陷不在
  *哪个文件*，而在*一次工具调用毁掉别人文件的多少行*。四个豁免保住了整写确实
  诚实的场合——战役自己的生成树、生成测试命名（重跑时理应整写上一轮的性质
  测试）、本轮早先自己创建的文件，以及小到整写也藏不住东西的文件。纠正性，
  绝不终止运行。
- **按相位路由模型**（`PBT_PHASE_MODELS`），不配置则不启用。相位从产物读出，
  绝不采信 agent 自报的相位切换。刻意不内置路由表：Scan 是战役提取「会覆盖
  oracle 的 spec 条款」的地方，给它降级会让下游每一条性质都在测错误的法则，
  然后报一个假绿。
- `scripts/pr-review-comments.sh`——自动审查的合并门禁。当前 head 已被审且无
  未解决 P0/P1 时退出 0，有未解决时 1，用法/API 错误 2，当前 head 尚未被审时
  3；`--wait` 会轮询到 3 消失，通过时把被审的 sha 打出来供
  `gh pr merge --match-head-commit` 钉住。

#### 修复

- **产物驱动的检查现在会去战役真正写入的地方找。** 它们一律按 `<cwd>/pbt-out`
  解析，而两条子命令都用 `--out` 改了这个目录，MCP 路径更是指向 run 目录。于是
  「口述报告不算交付」那条 steer 自落地起在两条子命令路径上一直是死的，同样的
  硬编码还散在另外十六处，包括整个覆盖率账本机制。现在会依次探查配置目录、
  其下的 `pbt-out/`、以及 `<cwd>/pbt-out` 回退，取其中持有**本轮**产物的那个
  ——要判新鲜度是因为 `build-run --out` 默认就是 `<repo>/pbt-out` 且只创建不
  清理，重复跑会看到上一轮战役的文件还在那儿。
- 缺失 REPORT 的 steer 改为给出解析后的绝对路径。`hook-run` 会 chdir 到自己的
  干净工作目录，agent 照着相对的 `pbt-out/REPORT.md` 写就写到了门禁不看的地方，
  纠正一轮之后仍然退出 2。
- `hook-run` 的门禁接受第三个产物根，即它自己的干净工作目录，于是 `REPORT.md`
  落在 `<cwd>/pbt-out` 回退里的战役不再被判成「Review 前就死了」。该根是选择性
  启用，且只有 `hook-run` 启用：`kea` 共用同一个输出变量，但它跑在持久的 SUT 根。
- `build-run --out <自定义目录>` 现在会在该目录收尾覆盖率。此前报告生成与执行
  证据追加都悄悄指向 `<cwd>/pbt-out`。原生 profile 从首条战役命令绑定的
  instrumentation 目录渲染，那个目录未必是 agent 最终写产物的地方。
- 就地运行会清掉自己测试二进制留在仓库根的产物，干净通过的战役不再交还一棵
  脏树。
- 只口述报告而没写 `pbt-out/REPORT.md` 的战役，会在 `agent_end` 收到最后一次
  纠正。
- 增量范围不再把上一轮生成的 `*_pbt_test.*` 当成待测生产代码。

#### 变更

- **`pbt-native/` 降为最后手段。** harness 落位现在三档：先扩展仓库已有的测试
  目标，再在项目自己的惯例位置建出它本该有的测试树，最后才退到独立的
  `pbt-native/`。
- 战役登记自己的测试目标「只用 `edit` 改那一行」已写进 workflow SOP 和
  `build-run` 的双语提示。

#### 文档

- `PBT_OUT_DIR` 与 `PBT_PHASE_MODELS` 写入两份安装文档，含「子命令会自动设置
  `PBT_OUT_DIR`、用户不要自己 export」的说明。
- worktree 隔离契约旁边点明 `build_cmd` 是它唯一一处刻意的例外。
- `AGENTS.md` 新增自动审查合并门禁军规，以及「提交信息写文件、不要内联」
  （引号内 `-m` 里的反引号会被当成命令替换执行）。

#### 内嵌 SDK

- 内嵌 pi `0.85.1`（未变）。`pi-pbt --version` 输出
  `pi-pbt 0.1.17 (pi 0.85.1)`。

## 0.1.16 - 2026-09-11

### English

#### Added

- **Delegate a campaign with your own build command.** MCP `pbt_start` gains
  `build_cmd` and `build_workdir`: the command runs first and a non-zero exit
  stops the campaign before any agent work, so a broken build costs seconds
  instead of an exploratory build hunt. Because large components (OpenHarmony,
  AOSP, a monorepo subtree) resolve paths, generated headers, and ccache state
  against the real checkout and cannot build from a detached worktree, a run
  with a build command executes **in place, in the repository itself**, with no
  worktree created. Validated end to end against a real ArkUI ace_engine on an
  OpenHarmony trunk checkout: the official `host_product` build command, scope
  limited to one module, campaign passed, artifacts read back over
  `pbt://runs/<id>/...`.
- `pbt_status` accepts `run_id` and `watch_id` as aliases for `id`, so a caller
  that echoes back the field name `pbt_start` returned no longer errors.

#### Changed

- **`pbt-native/` is demoted to the last resort.** Harness placement now has
  three rungs: extend the repository's existing test target, then build the
  test tree the project *should* have in its own conventional location, and
  only then fall back to a standalone `pbt-native/`. A fresh directory rarely
  reproduces the original harness's include paths, compile definitions, link
  closure, and fixtures, so what survives that gap is the shallow surface while
  the properties that need the real environment silently drop out.
- Registering the campaign's test target is stated as a targeted `edit` in the
  workflow SOP and in both languages of the `build-run` prompt, so the runtime
  guard below is the backstop rather than the teacher.

#### Fixed

- **A campaign no longer rewrites a project-owned manifest wholesale.** Observed
  on a live ace_engine run: registering one `build.test` entry round-tripped
  `bundle.json` through a JSON parse and stringify, reindenting 372 lines into
  419 — a diff no component owner would take, burying the one line that
  mattered. A full-file `write` to a register-only manifest (`bundle.json`,
  `BUILD.gn`, `package.json`, `Cargo.toml`, `pyproject.toml`, `CMakeLists.txt`,
  `meson.build`, `Makefile`) that already exists outside the campaign's own
  generated tree is now blocked and redirected to `edit`. The verification
  re-run produced a 2-insertion, 1-deletion diff, with the guard never firing.
- **In-place runs clean up after their own test binaries.** The same re-run
  left five untracked gtest result files in the component root, one per
  invocation. Files matching the generated test naming that appeared or changed
  after the run started are now swept from the repository root; a same-named
  file the user already had is never touched, and the generated test sources
  never match.
- A campaign that narrates its report in the transcript instead of writing
  `pbt-out/REPORT.md` gets one last-chance steer at `agent_end` when the other
  phase artifacts are on disk but the report is not.
- Incremental scope no longer treats previously generated `*_pbt_test.*` files
  as production code to test, wherever they live.
- OpenHarmony close-out guards: a wiki-sourced REPORT can no longer close on
  header-only leftovers, on a missing CMake configuration, or without the real
  production source compiled, and the `Path().write_text` bash route around
  those checks is closed. Close-out on the component's official harness and on
  `*PbtTest` targets is allowed, scoped to harness placement rung 1.

#### Documentation

- `docs/installation.md` and `docs/installation.zh.md` previously asserted the
  worktree isolation contract unconditionally; `build_cmd` is documented as the
  one deliberate exception, next to the contract it qualifies.
- The bundled `pi-pbt-dev` skill's `INSTALL.md` now points at the MCP path
  (`claude mcp add --transport stdio pi-pbt -- pi-pbt mcp`), the six tools, the
  `pbt://` resources, and `build_cmd` for large components.

#### Embedded SDK

- Embedded pi `0.85.1` (unchanged). `pi-pbt --version` reports
  `pi-pbt 0.1.16 (pi 0.85.1)`.

### 中文

#### 新增

- **用自己的构建命令委派一轮战役。** MCP `pbt_start` 新增 `build_cmd` 与
  `build_workdir`：构建命令先跑，非零退出会在任何 agent 工作之前停掉战役，于是
  构建坏了只花几秒，而不是一轮探索式编译。大型组件（OpenHarmony、AOSP、monorepo
  子树）按真实 checkout 解析路径、生成头文件和 ccache 状态，无法在独立 worktree
  里构建，因此带构建命令的运行**就地在仓库本身执行，不创建 worktree**。已在
  OpenHarmony trunk 上的真实 ArkUI ace_engine 完整验证：官方 `host_product`
  构建命令、scope 限定到单个模块、战役通过，产物经 `pbt://runs/<id>/...` 读回。
- `pbt_status` 接受 `run_id`、`watch_id` 作为 `id` 的别名，调用方把 `pbt_start`
  返回的字段名原样回传不再报错。

#### 变更

- **`pbt-native/` 降级为最后手段。** harness 落位现在分三档：先扩展仓库已有的
  测试目标，再在项目自己的惯例位置建出它*本该有*的测试树，最后才退到独立的
  `pbt-native/`。新目录很难复现原 harness 的 include 路径、编译定义、链接闭包
  和 fixture，活下来的只有浅层表面，而需要真实环境的性质会悄悄掉队。
- 战役登记自己的测试目标时"只用 `edit` 改那一行"已写进 workflow SOP 和
  `build-run` 双语提示，让下面那条运行时守卫只当兜底，而不是唯一的老师。

#### 修复

- **战役不再整文件重写项目自有的清单文件。** 真实 ace_engine 运行中观察到：
  为了登记一条 `build.test`，它把 `bundle.json` 走了一遍 JSON 解析再序列化，
  372 行重排成 419 行——这种 diff 没有组件 owner 会收，真正要改的那一行被淹没。
  现在对"已存在且不在战役自有生成树内"的 register-only 清单（`bundle.json`、
  `BUILD.gn`、`package.json`、`Cargo.toml`、`pyproject.toml`、`CMakeLists.txt`、
  `meson.build`、`Makefile`）做整文件 `write` 会被挡下并指向 `edit`。复测的 diff
  是 2 insertions / 1 deletion，守卫一次都没触发。
- **就地运行会清理自己测试二进制的产物。** 同一次复测在组件根留下了五个未跟踪
  的 gtest 结果文件，每跑一次一个。现在仓库根下"名字符合生成测试命名**且**在
  运行开始之后出现或改动"的文件会被清掉；用户原本就有的同名文件绝不碰，生成的
  测试源码也永不匹配。
- 战役若只在对话里口述报告而没写 `pbt-out/REPORT.md`，在其他阶段产物已落盘而
  报告缺失时，会在 `agent_end` 收到最后一次纠正。
- 增量范围不再把上一轮生成的 `*_pbt_test.*` 当成待测生产代码，无论它落在哪。
- OpenHarmony 收尾守卫：来自 wiki 的 REPORT 不能再靠只剩头文件的残留收尾、
  不能在缺 CMake 配置时收尾、不能在没编译真实生产源码时收尾，绕过这些检查的
  `Path().write_text` bash 路径也已封掉。用组件官方 harness 和 `*PbtTest` 目标
  收尾是允许的，范围限定在 harness 落位第一档。

#### 文档

- `docs/installation.md` 与 `docs/installation.zh.md` 原先无条件宣称 worktree
  隔离契约；`build_cmd` 作为唯一一处刻意的例外，已写在该契约旁边。
- 随包分发的 `pi-pbt-dev` skill 的 `INSTALL.md` 现在指向 MCP 路径
  （`claude mcp add --transport stdio pi-pbt -- pi-pbt mcp`）、六个工具、
  `pbt://` 资源，以及大型组件用的 `build_cmd`。

#### 内嵌 SDK

- 内嵌 pi `0.85.1`（未变）。`pi-pbt --version` 输出
  `pi-pbt 0.1.16 (pi 0.85.1)`。

## 0.1.15 - 2026-09-11

### English

#### Added

- Property seeds from the project's own tests: Phase 1 now mines every test
  covering a candidate function and generalizes each example assertion to its
  input domain — a one-literal round-trip becomes a round-trip over all
  inputs, three boundary cases become a bound over the range, an asserted call
  sequence becomes a state-machine trace. The origin is recorded as
  `Seed: <test file:line>` in the property ledger, and the campaign then
  widens the domain past what the examples covered. Seeds capture author
  intent; they never serve as oracle evidence for the function under test.

#### Changed

- **OpenHarmony property tests now land in a sibling `test/pbt/` tree**, not
  inside the unit-test group. OH organizes test kinds as parallel directories
  (`test/unittest/`, `test/fuzztest/`, `test/moduletest/`, …), each with its
  own BUILD.gn group registered in `bundle.json` `component.build.test`;
  property tests are one more kind, carrying their own framework dependency
  and compile flags. Campaigns write `test/pbt/<subpath>/` mirroring
  `test/unittest/<subpath>/`, define targets with the component's own unittest
  template plus `//third_party/rapidcheck:rapidcheck`, aggregate them as
  `group("pbt")`, and add one line to `build.test`. A corrective runtime guard
  redirects the old placement. Validated on ArkUI ace_engine: 19 properties,
  `max_success=2000`, all passing, built by bare target name `pbt` and run
  natively on the build host; the pre-existing unit-test group was untouched.
- **Exploratory OpenHarmony build recipes are retired — builds are
  command-driven.** The `project-build` skill (dependency-closure derivation,
  standalone-subset builds, host-compile with framework stubs, and
  `oh-closure.py`) has been removed, and `openharmony-build-run` was rewritten
  from a fidelity-ordered cookbook into a deck of official build command cards:
  `host_product` native host tests first (measured: ace_engine's aggregate test
  group yields 200 host binaries, no emulator or device needed), the
  component's own test target under a device product second, qemu-user to run
  arm artifacts. When no card applies, the campaign STOPs and asks for a build
  command instead of deriving one.

#### Fixed

- Close-out and property-IR steers now fire once per issue class per campaign
  instead of re-nagging every turn as ledger names change (110 redundant
  steers observed across 25 campaigns).
- The release workflow and mirror script follow the repository renames
  (development repo `FMBot-PBT`, release mirror `FMBot-PBT-release`).

#### Embedded SDK

- Embedded pi `0.85.1` (unchanged). `pi-pbt --version` reports
  `pi-pbt 0.1.15 (pi 0.85.1)`.

### 中文

#### 新增

- 用项目自带测试作性质种子:Phase 1 现在会读取覆盖候选函数的每个测试文件,
  把 example 断言泛化到其输入域——单点 round-trip 变成全域 round-trip,
  0/1/max 三个边界用例变成整段区间的界性质,带中间断言的调用序列变成状态机
  轨迹。来源以 `Seed: <测试文件:行号>` 记入性质账本,随后战役再把域拓宽到
  用例未覆盖的地方。种子表达作者意图,绝不充当被测函数的 oracle 证据。

#### 变更

- **OpenHarmony 的性质测试改为落在与 `test/unittest` 并排的 `test/pbt/`
  目录**,不再塞进单测 group。OH 本就按测试*种类*并排组织目录
  (`test/unittest/`、`test/fuzztest/`、`test/moduletest/` …),每种一个
  BUILD.gn group 并登记在 `bundle.json` 的 `component.build.test`;性质测试
  是又一个种类,带有自己的框架依赖与编译选项。战役写
  `test/pbt/<子路径>/` 镜像 `test/unittest/<子路径>/`,用组件自带的 unittest
  模板 + `//third_party/rapidcheck:rapidcheck` 定义目标,聚合为
  `group("pbt")`,并在 `build.test` 增加一行。运行时守卫会把旧落位纠正过来。
  已在 ArkUI ace_engine 上验证:19 条性质、每条 `max_success=2000` 全部通过,
  用裸组名 `pbt` 构建并在构建机本地直接运行;既有单测 group 零改动。
- **OpenHarmony 的探索式构建配方退役——构建改为命令驱动。** `project-build`
  skill(依赖闭包推导、自含子集构建、host 编译加框架 stub,以及
  `oh-closure.py`)已整体删除;`openharmony-build-run` 从按保真度排序的配方
  手册重写为官方构建命令卡片:优先 `host_product` 本地测试(实测:ace_engine
  聚合测试组产出 200 个 host 二进制,无需模拟器或设备),其次设备产品下组件
  自带的测试目标,再以 qemu-user 运行 arm 产物。无卡片可用时战役直接 STOP
  并请用户给出构建命令,而不是自行推导。

#### 修复

- 收尾与性质 IR 的引导现在按问题类别每场战役只触发一次,不再因账本名称变化
  而每轮重复唠叨(25 场战役中观察到 110 次冗余引导)。
- release workflow 与镜像脚本同步仓库改名(开发仓 `FMBot-PBT`,发布镜像
  `FMBot-PBT-release`)。

#### 内嵌 SDK

- 内嵌 pi `0.85.1`(未变)。`pi-pbt --version` 显示 `pi-pbt 0.1.15 (pi 0.85.1)`。

## 0.1.14 - 2026-09-09

### English

#### Fixed

- Empty or thinking-only assistant turns no longer queue settle steers
  (contract-surface sweep, depth, build). A completed empty `stop` (seen on
  GLM-5.1; any model can do the same) used to continue headless `-p` into more
  empty stops — a silent loop (#380, #381).

#### Embedded SDK

- Embedded pi `0.85.1`. `pi-pbt --version` reports
  `pi-pbt 0.1.14 (pi 0.85.1)`.

### 中文

#### 修复

- 空回复或仅 thinking 的 assistant 回合不再排队收尾 steer(合同面扫描、加深、
  构建)。一次正常结束的空 `stop`(GLM-5.1 上出现过;任何模型都可能)会让无头
  `-p` 继续空转 —— 静默死循环(#380, #381)。

#### 内嵌 SDK

- 内嵌 pi `0.85.1`。`pi-pbt --version` 显示 `pi-pbt 0.1.14 (pi 0.85.1)`。

## 0.1.13 - 2026-09-08

### English

#### Changed

- **The project's repositories were renamed.** The development repository is
  now `fermat-hkrc/FMBot-PBT` (was `pbt-agent`), and the public release
  mirror — where you download pi-pbt — is now
  **`fermat-hkrc/FMBot-PBT-release`** (was `pbt-agent-release`):
  https://github.com/fermat-hkrc/FMBot-PBT-release/releases. GitHub keeps
  permanent redirects on the old names, so existing links, clones, and
  download scripts continue to work; please update bookmarks and automation
  to the new URLs at your convenience. The product, binary, and config
  directory names (`pi-pbt`, `~/.pi-pbt/`) are unchanged.

#### Fixed

- Language-feature discipline in the `build-run` build contract: campaigns
  must never enable convention-disabled features (`-frtti`, …) on test
  targets to appease a PBT framework. RapidCheck's no-rtti mode
  (`RC_DONT_USE_RTTI`, defined publicly in its third_party BUILD.gn) is the
  documented fix for `typeid` errors under `-fno-rtti` trees, validated on
  OpenHarmony (rebuild + full property suite green). Exceptions remain a
  framework-public-config-only, testonly-scoped hard requirement.

#### Embedded SDK

- Embedded pi `0.85.1`. `pi-pbt --version` reports
  `pi-pbt 0.1.13 (pi 0.85.1)`.

### 中文

#### 变更

- **项目仓库已更名。** 开发仓现为 `fermat-hkrc/FMBot-PBT`(原 `pbt-agent`);
  下载 pi-pbt 的公开发布镜像现为 **`fermat-hkrc/FMBot-PBT-release`**
  (原 `pbt-agent-release`):
  https://github.com/fermat-hkrc/FMBot-PBT-release/releases。GitHub 对旧名
  保留永久重定向,现有链接、克隆与下载脚本均继续可用;请在方便时把书签与
  自动化脚本更新到新地址。产品、二进制与配置目录名(`pi-pbt`、`~/.pi-pbt/`)
  不变。

#### 修复

- `build-run` 构建契约的语言特性纪律:campaign 绝不为迁就 PBT 框架而在测试
  目标上开启项目约定禁用的特性(`-frtti` 等)。`-fno-rtti` 树上的 `typeid`
  报错,正解是 RapidCheck 的 no-rtti 模式(在其 third_party BUILD.gn 的
  public config 定义 `RC_DONT_USE_RTTI`),已在 OpenHarmony 上验证(重建 +
  全部性质通过)。异常仍仅由框架 public config 携带、限 testonly 作用域的
  硬需求。

#### 内嵌 SDK

- 内嵌 pi `0.85.1`。`pi-pbt --version` 显示 `pi-pbt 0.1.13 (pi 0.85.1)`。

## 0.1.12 - 2026-08-31

### English

#### Added

- New user-invocable `/skill:pbt-build-run`: the in-session, watch-it-live
  equivalent of the `build-run` subcommand. Say
  `/skill:pbt-build-run 构建命令: <cmd>` in an interactive session and the
  agent runs your build command as the gate right in front of you — on
  failure it STOPS and presents the log (never explores how to compile), on
  success it runs the full `pbt-workflow` campaign in the same session under
  the build contract. The orchestration extension recognizes the invocation
  and activates the campaign plus the prebuilt contract in-session
  (session-scoped: a later unrelated prompt clears it). The subcommand
  remains the headless/CI form; both entries are documented in the install
  guides.

#### Embedded SDK

- Embedded pi `0.84.4` (unchanged). `pi-pbt --version` reports
  `pi-pbt 0.1.12 (pi 0.84.4)`.

### 中文

#### 新增

- 新增用户可调用的 `/skill:pbt-build-run`:`build-run` 子命令的会话内实时
  观测形态。在交互会话里说 `/skill:pbt-build-run 构建命令: <cmd>`,agent
  当着你的面先跑构建命令做门禁——失败即 STOP 并呈现日志(绝不探索编译方式),
  成功则在同一会话里按 `pbt-workflow` SOP 跑完整 campaign,构建契约全程生效。
  编排扩展识别该调用并就地激活 campaign 与 prebuilt 契约(会话级作用域:
  后续无关 prompt 自动清除)。子命令仍是无头/CI 形态;两种入口均已写入
  双语安装文档。

#### 内嵌 SDK

- 内嵌 pi `0.84.4`(未变)。`pi-pbt --version` 显示
  `pi-pbt 0.1.12 (pi 0.84.4)`。

## 0.1.11 - 2026-08-31

### English

#### Fixed

- Skill-side coverage for the `build-run` build contract, closing the gaps
  left after v0.1.10: the two build-exploration cookbooks
  (`openharmony-build-run`, `project-build`) now open with a "does NOT apply
  under the build contract" refusal guard — defense in depth for an agent
  that reads them despite the workflow saying to skip them — and the
  `pi-pbt-dev` host-agent delegation skill documents when and how to launch
  `pi-pbt build-run` (user-supplied build command) instead of its default
  campaign path. All three surfaces are pinned by regression tests.

#### Embedded SDK

- Embedded pi `0.84.4` (unchanged). `pi-pbt --version` reports
  `pi-pbt 0.1.11 (pi 0.84.4)`.

### 中文

#### 修复

- 补齐 `build-run` 构建契约的 skill 侧覆盖(收掉 v0.1.10 后的缺口):两本
  编译探索手册(`openharmony-build-run`、`project-build`)开头新增"构建契约
  下本手册不适用"的拒绝守卫——即使 agent 无视 workflow 的指引误读手册也会被
  顶回,属纵深防御;`pi-pbt-dev` 宿主 agent 委托 skill 新增"用户自带构建命令
  (build-run 模式)"小节,说明何时改用 `pi-pbt build-run` 而非默认战役路径。
  三处均有回归测试钉住。

#### 内嵌 SDK

- 内嵌 pi `0.84.4`(未变)。`pi-pbt --version` 显示
  `pi-pbt 0.1.11 (pi 0.84.4)`。

## 0.1.10 - 2026-08-31

### English

#### Added

- New `build-run` subcommand: bring your own build command. The command is
  USER-PREPARED INPUT — `pi-pbt build-run --workdir <dir> --build-cmd "<cmd>"`
  executes it first (full log in `<out>/build.log`); if it fails, PBT never
  starts and the process exits `3`. On success the campaign runs under an
  immutable build contract: rebuilds reuse exactly that command (only the
  build target may switch to the new test target), a failing rebuild is a
  STOP recorded in `REPORT.md`, and the agent never explores alternative
  ways to compile (no `oh-closure.py`, no standalone build derivation — the
  in-campaign steers are rewritten accordingly in this mode).
- Under the build contract, new tests are wired the repository's OFFICIAL
  unit-test way — the component's own GN unittest template added to its
  existing test group — with third-party PBT frameworks referenced through
  the tree's `third_party/` conventions (the same way gtest is integrated),
  never fetched from the network.
- Validated end-to-end on OpenHarmony trunk (master) against ArkUI
  ace_engine: `./build.sh --product-name host_product --build-target
  base_unittest` gated the campaign, the agent added an
  `ace_unittest("geometry_pbt_test")` (`host_components`) target depending on
  `//third_party/rapidcheck:rapidcheck`, and the resulting binary runs
  locally on the build host (x86_64, no emulator or device) — 14 RapidCheck
  properties, `max_success=2000`, all passing.

#### Fixed

- The release workflow provisions its own pinned `gh` CLI when the runner
  host lacks one (a runner migration broke the v0.1.9 build at the notes
  step with every later step skipped).

#### Embedded SDK

- Embedded pi `0.84.4`. `pi-pbt --version` reports
  `pi-pbt 0.1.10 (pi 0.84.4)`.

### 中文

#### 新增

- 新增 `build-run` 子命令:自带构建命令。构建命令是**用户准备好的输入**——
  `pi-pbt build-run --workdir <dir> --build-cmd "<cmd>"` 先执行它(完整日志
  在 `<out>/build.log`):失败则 PBT 根本不启动,进程以退出码 `3` 结束;成功
  则 campaign 在不可变更的"构建契约"下运行——重建只允许复用这条命令(仅可把
  构建目标换成新增的测试目标),重建失败是 STOP 条件、原样记入 `REPORT.md`,
  agent 绝不探索其他编译方式(不跑 `oh-closure.py`、不推导独立编译;此模式下
  campaign 内的引导 steer 相应改写)。
- 构建契约下,新增测试按仓库**官方单元测试方式**接入——用组件自带的 GN
  unittest 模板挂到既有 test group,第三方 PBT 框架走仓库 `third_party/`
  惯例引用(与 gtest 的入库方式一致),绝不从网络拉取。
- 已在 OpenHarmony trunk(master)上对 ArkUI ace_engine 端到端验证:
  `./build.sh --product-name host_product --build-target base_unittest` 作
  门禁,agent 新增 `ace_unittest("geometry_pbt_test")`(`host_components`)
  目标并依赖 `//third_party/rapidcheck:rapidcheck`,产物二进制在构建机本地
  直接运行(x86_64,无需模拟器/设备)——14 条 RapidCheck 性质,
  `max_success=2000`,全部通过。

#### 修复

- release workflow 在 runner 缺少 `gh` CLI 时自带一份钉定版本(此前一次
  runner 迁移让 v0.1.9 的构建死在 notes 步骤、后续步骤全部跳过)。

#### 内嵌 SDK

- 内嵌 pi `0.84.4`。`pi-pbt --version` 显示 `pi-pbt 0.1.10 (pi 0.84.4)`。

## 0.1.9 - 2026-08-28

### English

#### Added

- Native per-language code coverage: campaign builds are instrumented with
  each toolchain's own machinery (gcovr / lcov+genhtml for C/C++, coverage.py,
  cargo-llvm-cov, go cover), every tool renders its own HTML report under
  `pbt-out/coverage/`, and the final REPORT.md cross-checks the ledger's
  coverage claims against what actually executed. On by default, silently
  degrading when tools are absent; `PBT_CODE_COVERAGE=0` disables.
  Cross-compiled OpenHarmony/qemu targets are not instrumented in this
  version (documented limitation).
- Coverage feedback loop: the campaign-scoped `coverage_gaps` tool reports
  documented-behavior functions and line ranges the properties never
  executed, and the Phase 4 contract-surface sweep is driven by it. Sweep
  length is gated by effort tier (`PBT_EFFORT`): quick 0, standard 1,
  thorough unlimited — commit gates stay short.
- `PBT_BARE=1` runs the same binary as plain pi — no orchestration extension,
  bundled skills, or guards — the control arm for scaffold A/B measurement.
- pi-pbt-dev skill: function-level scope and effort tiers for incremental
  PBT; `skill-install` supports the codeagent and chrys hosts.

#### Fixed

- The settle self-checks never engaged in real headless campaigns — three
  defects deep: test outcomes were parsed ANSI-blind (pi's pty colors
  pytest/ctest summaries), a self-check steer's own prompt re-entered
  activation and reset the campaign it was extending, and steers issued at
  settle were torn down by print mode. Self-checks now fire at `agent_end`,
  steered rounds keep their campaign, and the entry holds teardown until the
  extra rounds finish.
- Campaign rules from the leaderboard failure taxonomy: found bugs are not
  the finish line (tier-gated continuation), stateful modules mandate
  `state_machine` properties, and boundary claims are sampled at bound±1.
- An explicitly given deliverable path outranks repo-convention placement,
  and deliverables are written early and incrementally — a timeout no longer
  yields an empty test file.
- Headless `-p` output redirected to a file is no longer truncated at exit
  (the process exits only after stdout drains).
- Congestion-friendly retry defaults for unattended runs: when the user has
  not configured `retry`, settings.json is seeded with ~8.5 min of
  exponential backoff and a 2-minute server-hint cap, so a short provider
  rate-limit window no longer kills a campaign 30–90 s in. Multi-hour
  cooldowns still fail fast.
- Oracle precision: crash claims must reproduce under product flags (host
  `-O0` CMake configures are blocked), `from_chars` leftover tautologies are
  blocked, non-issue findings are filtered from the report, and the scope
  guard confines whole-tree scans.

#### Changed

- The benchmark suite was renamed to pbt-arena (submodule `bench/pbt-arena`),
  gaining PBT-Bench leaderboard adapters, baseline arms, and results.

#### Embedded SDK

- Embedded pi `0.84.3`. `pi-pbt --version` reports
  `pi-pbt 0.1.9 (pi 0.84.3)`.

### 中文

#### 新增

- 原生分语言代码覆盖率:campaign 构建按各工具链自己的机制插桩(C/C++ 用
  gcovr / lcov+genhtml,Python 用 coverage.py,Rust 用 cargo-llvm-cov,Go 用
  go cover),每个工具输出自己的原生 HTML 报表到 `pbt-out/coverage/`,最终
  REPORT.md 会把台账声称的覆盖与实际执行到的代码交叉核对。默认开启,工具缺失
  时静默降级;`PBT_CODE_COVERAGE=0` 关闭。交叉编译的 OpenHarmony/qemu 目标
  本版本不插桩(已在文档注明)。
- 覆盖率反馈闭环:campaign 内新增 `coverage_gaps` 工具,报告性质从未执行到的
  有文档行为的函数与行段,Phase 4 契约面清扫由它驱动。清扫轮数按档位门控
  (`PBT_EFFORT`):quick 0 轮、standard 1 轮、thorough 不限——提交门禁不拉长。
- `PBT_BARE=1` 让同一个二进制以纯 pi 运行——不加载编排扩展、内置 skills 与
  守卫,作为脚手架 A/B 对照臂。
- pi-pbt-dev skill:函数级 scope 与档位,支持增量 PBT;`skill-install` 支持
  codeagent 与 chrys 宿主。

#### 修复

- settle 自检在真实无头 campaign 中从未生效——三层缺陷:测试结果解析不剥
  ANSI(pi 的 bash 走 pty,pytest/ctest 输出带色),自检 steer 的 prompt 重新
  进入激活逻辑并重置了它要延长的 campaign,settle 时发出的 steer 会被 print
  mode 的收尾撕掉。现在自检在 `agent_end` 触发,steer 轮保持原 campaign,
  入口会等额外轮次跑完才退出。
- 来自 leaderboard 失败归因的 campaign 规则:找到 bug 不是终点(按档位
  继续)、有状态模块必须写 `state_machine` 性质、边界声明按 bound±1 采样。
- 显式给定的交付路径高于仓库惯例位置,且交付文件必须尽早、增量写——超时不再
  产生空测试文件。
- 无头 `-p` 输出重定向到文件时不再在退出时被截断(进程等 stdout 排空后才退出)。
- 无人值守运行的拥塞友好重试默认值:用户未配置 `retry` 时,向 settings.json
  种入约 8.5 分钟的指数退避与 2 分钟的服务器指示等待上限,短暂的限流窗口
  不再让 campaign 在 30–90 秒内暴毙;数小时级冷却仍快速失败。
- Oracle 精度:崩溃类结论必须在产品编译选项下复现(拦截宿主 `-O0` CMake
  配置)、拦截 `from_chars` 剩余字符类恒真断言、报告过滤非问题结论、scope
  守卫约束全树扫描。

#### 变更

- benchmark 套件更名为 pbt-arena(submodule `bench/pbt-arena`),新增
  PBT-Bench leaderboard 适配器、baseline 臂与结果。

#### 内嵌 SDK

- 内嵌 pi `0.84.3`。`pi-pbt --version` 显示 `pi-pbt 0.1.9 (pi 0.84.3)`。

## 0.1.8 - 2026-08-18

### English

#### Added

- Added `pi-pbt mcp`, a stdio MCP server built on the official
  `@modelcontextprotocol/sdk`, so coding agents such as Claude Code and Codex
  can delegate campaigns while they keep developing. Six tools — `pbt_start`,
  `pbt_status`, `pbt_report`, `pbt_cancel`, `pbt_watch_start`,
  `pbt_watch_stop` — with campaign artifacts readable as
  `pbt://runs/<id>/...` MCP resources.
- Every delegated run snapshots one immutable commit into a detached git
  worktree with persistent state under `~/.pi-pbt/runs/` (`PI_PBT_RUNS_DIR`),
  a bounded queue (`PBT_MCP_MAX_CONCURRENT`), cancellation, and a captured
  `changes.patch`; the caller's checkout is never touched. Watches supersede:
  a newer commit cancels a pre-Review run, while a run already in Review
  finishes first and pending commits coalesce to the newest.
- Added `pbt_start`'s `include_uncommitted` option: the current uncommitted
  working-tree state is frozen into an immutable snapshot commit through a
  throwaway git index — the caller's index, HEAD, refs, stash, and files stay
  untouched — so code can be reviewed before any commit exists.
- Added this bilingual `CHANGELOG.md` as the single source of release notes:
  GitHub Release notes are generated from the tagged entry, and CI enforces
  that the version and both language sections stay in lockstep.

#### Changed

- Compacted the bundled PBT skills: `pbt-patterns` and `pbt-oracles` are now
  short executable protocols whose framework/generator/oracle/C++/research
  material loads from on-demand reference files, and `pbt-in-practice` became
  one of those references instead of a separately advertised skill.
- Historical `pbt-native/` and `pbt-out/` directories no longer select the
  harness: campaigns must probe the project-owned test framework first, record
  the probe in `PLAN.md`, and may write new fallback harness files only after
  that probe fails.
- Build-failure recovery is now scoped by project type: only campaigns
  detected as OpenHarmony are pointed at `openharmony-build-run` /
  `oh-closure.py`; ordinary repositories are steered to repair their own
  build, once per campaign.

#### Fixed

- The hook-run gate and the MCP run manager now judge campaigns by their
  artifacts and accept both `<out>/` and the SOP-literal `<out>/pbt-out/`
  layouts; a successful campaign could previously be reported as dead, and a
  child that died before Review could masquerade as `bugs_found`.
- Registered the bundled OAuth flows in the Bun single binary, fixing
  `/login` to xAI and the other OAuth providers
  (`Cannot find module './xai.js'`).
- Release downloads of the pinned `fd`/`rg` tools now retry transient network
  failures, and the release mirror no longer depends on a `gh` flag newer
  than the runners ship (`--clobber`), which had left a public release empty.

#### Embedded SDK

- Embedded pi `0.84.2`. `pi-pbt --version` reports
  `pi-pbt 0.1.8 (pi 0.84.2)`.

### 中文

#### 新增

- 新增 `pi-pbt mcp`:基于官方 `@modelcontextprotocol/sdk` 的 stdio MCP
  server,让 Claude Code、Codex 等 coding agent 把测试委派给 pi-pbt、同时继续
  开发。共六个工具 —— `pbt_start`、`pbt_status`、`pbt_report`、`pbt_cancel`、
  `pbt_watch_start`、`pbt_watch_stop`;campaign 产物可通过
  `pbt://runs/<id>/...` MCP resources 读取。
- 每次委派运行都把一个不可变 commit 快照进独立的 detached git worktree,状态
  持久化在 `~/.pi-pbt/runs/`(`PI_PBT_RUNS_DIR`),带串行队列
  (`PBT_MCP_MAX_CONCURRENT`)、取消能力和 `changes.patch` 捕获;调用方的
  工作树完全不被触碰。watch 支持 supersede:新 commit 会取消尚未进入 Review
  的运行;已在 Review 的运行先跑完,积压的 commit 合并为最新一个。
- `pbt_start` 新增 `include_uncommitted`:用一次性 git index 把当前未提交的
  工作树状态冻结成不可变快照 commit —— 调用方的 index、HEAD、refs、stash 和
  文件全部不动 —— 代码不用先 commit 也能提前审核。
- 新增本双语 `CHANGELOG.md` 作为 release notes 的唯一来源:GitHub Release
  notes 由对应版本条目自动生成,CI 强制版本号与中英两节保持同步。

#### 变更

- 精简内置 PBT skill:`pbt-patterns` 与 `pbt-oracles` 改为简短的可执行协议,
  framework/generator/oracle/C++/研究资料拆分为按需加载的 reference 文件;
  `pbt-in-practice` 不再单独注册为 skill,降为其中一份 reference。
- 历史遗留的 `pbt-native/`、`pbt-out/` 目录不再决定 harness 位置:campaign
  必须先实测项目自有测试框架并把探测结果记入 `PLAN.md`,探测失败后才允许
  新建 fallback harness 文件。
- 构建失败的引导按项目类型区分:只有确认为 OpenHarmony 的 campaign 才会被
  指向 `openharmony-build-run` / `oh-closure.py`;普通仓库被引导修复自己的
  构建,且每个 campaign 只提示一次。

#### 修复

- hook-run gate 与 MCP run manager 改为按产物判定结果,并同时兼容 `<out>/`
  与 SOP 字面的 `<out>/pbt-out/` 两种布局;此前成功的 campaign 可能被误判为
  "无 REPORT.md",Review 前死亡的子进程可能伪装成 `bugs_found`。
- 在 Bun 单文件二进制中注册内置 OAuth 流程,修复 `/login` 到 xAI 等 OAuth
  服务商时的 `Cannot find module './xai.js'`。
- release 打包下载固定版本的 `fd`/`rg` 时会对瞬时网络故障重试;镜像脚本不再
  依赖 runner 上不存在的 `gh --clobber` 参数(该问题曾导致公开 release 空无
  一物)。

#### 内嵌 SDK

- 内嵌 pi `0.84.2`。`pi-pbt --version` 输出
  `pi-pbt 0.1.8 (pi 0.84.2)`。

## 0.1.7 - 2026-08-12

### English

#### Security

- Disabled Bun's automatic loading of a scanned repository's `bunfig.toml` in
  every compiled target. A repository-controlled `preload` could previously run
  before pi-pbt's entry point and tool guards. The binary smoke test now verifies
  this against a hostile fixture.

#### Added

- Added `quick`, `standard`, and `thorough` campaign effort tiers, covering time
  budgets, property counts, generated-input counts, deepening rounds, and oracle
  requirements. Select them with `--effort` or `PBT_EFFORT`.
- Added `pi-pbt kea` for config-driven HarmonyOS application testing with Kea2
  and a connected device.
- Added pinned `fd` and `rg` binaries to every release archive, so pi-pbt can run
  on systems where neither search tool is installed.

#### Changed

- Campaigns must use the repository's existing test harness and a real
  language-specific PBT framework instead of creating a parallel harness or a
  hand-written random loop.
- Release artifacts are three DEFLATE-compressed zip archives: Linux x64, Linux
  arm64, and macOS arm64. Each extracts to `pi-pbt-<platform>/` with the binary,
  bundled search tools, notices, and executable permissions intact.

#### Fixed

- Asset extraction now honors the run's `$HOME` under Bun instead of polluting
  the operator's real home directory.
- Binary smoke testing now refuses to validate a stale `dist/pi-pbt`.
- `watch` now forwards coverage mode to campaigns, and dashboard startup errors
  identify the failed port or installation step.
- Release packaging copies staged tools across filesystems and keeps package
  output separate from cross-compiled binaries, avoiding the `EXDEV` and path
  collision failures encountered while cutting this release.

#### Embedded SDK

- Embedded pi `0.84.1`. `pi-pbt --version` reports
  `pi-pbt 0.1.7 (pi 0.84.1)`.

### 中文

#### 安全修复

- 所有编译目标均已禁用 Bun 自动加载被扫描仓库中的 `bunfig.toml`。此前仓库可通过
  `preload` 在 pi-pbt 入口和工具守卫启动前执行代码。binary smoke test 现已使用恶意
  fixture 对该场景做回归验证。

#### 新增

- 新增 `quick`、`standard`、`thorough` 三档 campaign effort，分别约束时间预算、
  性质数量、生成输入数量、深化轮次和 oracle 要求。可通过 `--effort` 或
  `PBT_EFFORT` 选择。
- 新增 `pi-pbt kea`，通过配置文件、Kea2 和已连接设备对 HarmonyOS 应用执行测试。
- 每个平台的 release 压缩包均内置经过校验并固定版本的 `fd` 和 `rg`，系统未安装这
  两个搜索工具时也可运行 pi-pbt。

#### 变更

- campaign 必须使用仓库已有的测试框架和对应语言的真实 PBT framework，不再另建
  平行 harness，也不得手写随机循环冒充性质测试。
- release 产物改为三个使用 DEFLATE 压缩的 zip：Linux x64、Linux arm64 和 macOS
  arm64。每个压缩包解出 `pi-pbt-<platform>/`，其中包含主程序、搜索工具、notice，
  并保留可执行权限。

#### 修复

- Bun 下的资源解压现会遵循本次运行的 `$HOME`，不再污染操作者真实的 home 目录。
- binary smoke test 不再误验旧的 `dist/pi-pbt`。
- `watch` 会把 coverage mode 传给 campaign；dashboard 启动失败时会指出具体端口或
  安装步骤。
- release 打包改为跨文件系统复制暂存工具，并将打包输出与交叉编译二进制分离，避免
  本次发版过程中遇到的 `EXDEV` 和路径冲突失败。

#### 内嵌 SDK

- 内嵌 pi `0.84.1`。`pi-pbt --version` 输出
  `pi-pbt 0.1.7 (pi 0.84.1)`。
