# ArkTS 签名与设备判定

[English](arkts-device.md) · [命令参考](subcommands.zh.md) · [安装指南](installation.zh.md)

## 源码测试任务

```bash
fmbot-pbt build-run --build-cmd "<构建命令>" --target <源码文件> --func <函数> \
  --sign-profile system --result-source auto
```

`build-run` 与 `/skill:pbt-build-run` 共用以下 ArkTS 设备参数：

| 参数 | 说明 |
|---|---|
| `--result-source auto\|stdout\|hilog` | 默认 `auto`：接受完整 stdout 或关联本次运行的设备 hilog |
| `--sign-profile normal\|system` | SDK 调试签名策略：`normal`（`hos_normal_app`）或 `system`（`system_basic` / `hos_system_app`） |
| `--device-target <hdc>` | `hdc list targets` 中的目标设备序列号 |
| `--test-bundle`、`--test-module`、`--test-class` | 显式选择包名、模块名及 `Suite` 或 `Suite#case` |
| `--ability-grace-ms`、`--test-ability` | 启动恢复等待毫秒数（默认 `20000`，`0` 禁用）与 Ability 名（`TestAbility`） |
| `--idle-timeout-ms <ms>` | 无测试进展的等待上限（默认 `300000`，`0` 禁用） |
| `--hap <entry.hap>`、`--test-hap <test.hap>` | [已签名产物模式](#已签名产物)，直接运行现有包，不生成新性质 |

### 构建并验证测试套件

- **选择测试模块。** 在 `build-profile.json5` 中确认源码所属模块（或 `ohosTest` 命令构建的消费方 HAP），直接导入真实声明，不要复制源码。
- **按批构建。** 将计划套件统一注册到 `List.test.ets` 后再构建；保留项目原有签名包，未签名包按[本地签名](#本地签名)签入任务输出目录。
- **上机运行。** 将本次签名的应用包与测试包传给 `arkts-test`，不要传给初始 `build-run`（后者会进入[已签名产物模式](#已签名产物)）。

```bash
fmbot-pbt arkts-test --class DisplayPbt --hap app-signed.hap --test-hap entry-ohosTest-signed.hap
```

- **选择与核对用例。** 依次执行生成的套件；只有与当前源码、测试、注册文件和 HAP 指纹一致的具名用例完成记录才计入[收尾验证](#失败记录与收尾)。
- **重新构建或签名后。** 若无法核实设备上的应用包与测试包是否匹配，用 `--hap` 指定配套的已签名应用包。本地包与设备安装记录均未变化时无需重装；配对检查失败不登记运行，安装器报错则保留安装回执。
- **签名不匹配。** 设备已装应用的签名身份不同时立即停止，不要卸载用户应用或强行替换签名。
- **排查目录锁。** 工作区或 `--out` 重叠时退出 `2`；检查 `~/tmp/fmbot-pbt-campaign-locks/`，仅回收已退出的本机进程锁。

### 预检准备测试构建时

- **规范化 OHM URL。** 传入可用的产品构建命令；仅在需要时由预检在临时工程中开启 `useNormalizedOHMUrl: true` 并接入 `PandaCheck.har` 构建 `ohosTest`。
- **模块选择器。** 构建 HAP 时，临时工程保留选定的应用目标（如 `entry@phone@ohosTest`），以便模块插件使用该目标的任务。HAR 只需 `<module>@ohosTest`。
- **特权扩展。** 对非 HAR 路径，预检识别 `service`；若选定产品声明 `runtimeOS: "OpenHarmony"`，还会识别 `dataShare` 和 `uiService`。预检记录声明模块和扩展类型，要求使用本次构建的签名 HAP。签名是否具备所需能力由设备判定。
- **编辑测试后。** 执行预检给出的测试构建命令，用 `arkts-sign` 为未签名的产物签名，再运行已注册的用例。若产品构建命令为 `true`，报告记录实际生成受测 HAP 的构建命令。预检不算性质测试。
- **隔离测试 SDK。** 使用 `--arkts-mini-hap --arkts-mini-hap-test-sdk` 时，安装前会校验签名测试包的 `ets/modules.abc` 链接一致性；签名或安装失败均在测试前停止。

## 失败记录与收尾

先记录失败性质，再调用 `record_bug` 提交应用入口调用链证据（支持 Windows 路径、UI 回调或实际调用目标的 `@Entry`/`@Component` 构建方法）与约定依据。

记录设备失败时，用 `deviceObservationIds` 关联对应的用例。缺陷复现命令使用当时安装的签名应用包和测试包，请保留这两个文件。如果之后重新构建失败，记录实际执行的命令并将结果标为失败。此前的用例结果仍须有各自的回执。

恢复时会列出缺少回执的用例和未解决的运行。若构建证明缺失或过期，重新执行提示中的测试构建命令，使用其发布的 HAP，并保留 `PBT_OUT_DIR`。证明校验失败时退出 `2`，不新增运行；用 `--supersedes-run <运行 ID>` 按原范围补跑。可用 `fmbot-pbt resume --out <out>` 续跑；回执齐全后可用 `fmbot-pbt finalize --out <out>` 离线收尾（详见[恢复与离线收尾](subcommands.zh.md#恢复与离线收尾)）。

若替代记录因设备、模块、包名或测试类不匹配而被拒绝，请核对续跑提示中的两个运行 ID。如果原运行已通过，或范围一致的替代运行已解决问题，执行 `finalize` 即可记录该关联的撤回，不会改写任一回执。尚未解决的停滞仍需有效的替代回执。

## 本地签名

```bash
fmbot-pbt arkts-sign app-unsigned.hap app-signed.hap --bundle com.example.app --udid DEVICE_UDID \
  --sign-profile system
```

默认 `normal` 选择 `normal`/`hos_normal_app`，`--sign-profile system` 选择 `system_basic`/`hos_system_app`（旧参数 `--sign-apl` 与 `--sign-feature` 直接退出 `2`）。
在新 shell 中签名和测试时，将 `PBT_OUT_DIR` 设为任务的 `--out` 目录，以保留构建证明。

本地签名在 SDK 调试 profile 中保留 UDID，合并请求权限、已有 ACL 与可重复的 `--acl` 值，不改动项目签名脚本。

目标设备须信任 SDK 调试证书；错误码 `202` 表示设备、证书、权限或系统 SDK 不匹配。
SDK 查找顺序为 `--sdk`、`local.properties` 的 `sdk.dir`、`DEVECO_SDK_HOME` 与标准 DevEco 目录；Java 依次取 `JAVA`、DevEco `jbr` 或 `PATH`；未设置 `HDC` 且 `PATH` 上没有 `hdc` 时，自动探测并记录解析到的 SDK `toolchains` 下的 hdc。

## 设备结果

```bash
fmbot-pbt arkts-test --target DEVICE --bundle com.example.app --module entry_test \
  --class DisplayPbt --test-hap current-signed-ohosTest.hap --result-source auto --out pbt-out/device
```

`arkts-test` 使用内置运行时确定性执行，不调用模型（`--timeout-ms` 单用例默认 `120000`，`--run-timeout-ms` 总等待默认 `1800000`）。
`auto` 接受完整 stdout 结果或带本次运行 UUID 标记（旧运行器可用已核实的新包 PID）的 hilog 摘要，在 `<out>/device-run/<run-id>/` 下写入 `result.json` 与日志。

| 退出码 | 说明 |
|---|---|
| `0` | 终态计数完整一致、实际执行用例数大于零且无失败或错误 |
| `1` | 终态计数完整且存在真实失败或错误 |
| `2` | 结果缺失、冲突、无关联、零用例或停滞，或传输/安装失败 |

请在 `List.test.ets` 导出的同步 `testsuite()` 可达路径上用字符串字面量注册每个 `Suite#case`，且每个用例只注册一次。

### 不依赖 hilog 的具名结果

隔离项目会自动安装 `FmbotCaseReporter.js`；已有 Hypium 1.0.24/1.0.25 测试模块可将 `FmbotCaseReporter.js` 复制到 `List.test.ets` 同目录，并在注册套件前调用 `installFmbotCaseReporter()`。

报告器通过 `aa test` 输出和 `case-report.json` 保存具名用例结果，避免 hilog 环形缓冲区丢日志。
指定类或用例后，若汇总通过但缺少具名完成记录，命令以 2 退出并记录 `namedCaseGap`。汇总数不能证明选定范围已通过；已具名的范围内用例仍可用于定向恢复。命令退出码与套件结果不同时，见 `commandCode`。

### 缺失用例与停滞自动补跑

- `--recover-missing-cases`（可配 `--recover-max-cases N`，默认 `3`）：首次运行已传入 `--hap` 与 `--test-hap` 时，允许无界面 `build-run` 在收尾阶段按序补跑缺失的 `Suite#case`。
- `--recover-stalled-run`（搭配 `--recover-missing-cases`）：最近一次回执为无失败的 `stalled` 且设备目标包已空闲时，允许收尾重跑一次。同一设备连续三次停滞且均无活动或仅有运行器启动标记时，暂停在该设备上自动启动测试。请检查设备后手动恢复。

### 测试编辑后的恢复

在 `--recover-missing-cases` 之外传入 `--case-recovery-recipe recovery.json`，可在测试套件编辑导致旧包失效时授权收尾阶段执行一次构建与签名：

```json
{
  "command": "bash ./rebuild-and-sign.sh",
  "inputs": ["rebuild-and-sign.sh", "AppScope", "shared/src"]
}
```

命令在 `--build-dir` 下无标准输入执行，将新签名的应用包与测试包写入 `PBT_CASE_RECOVERY_APP_HAP` 和 `PBT_CASE_RECOVERY_TEST_HAP`，不在配方内安装或启动测试。
`inputs` 列出除 `src` 与模块配置外的额外构建依赖以供快照校验；若后续输入再次变化，收尾立即停止且不会二次构建。

### 排查设备结果

- **安装失败：** 查看 `install.log` 与 `result.json` 的 `reason`；特权或签名能力拒绝（如 `9568344` 伴随 ACL 不符）需使用匹配的发布签名或已授权设备。
- **进展与停滞：** 通过 `<out>/device-run/<run-id>/progress.json` 查看进展；无输出测试可调大 `--idle-timeout-ms`。若补跑也停滞，获准再次补跑时请使用 `--supersedes-run <最近停滞的运行 ID>`。
- **设备锁：** `~/tmp/fmbot-pbt-device-locks/` 阻止同设备并发执行；手动重试时，若本机持锁进程及其 `hdc` 客户端均已退出，且设备确认 `aa` 和上次运行的包均未运行，即可立即回收同一把锁。旧版本的锁仍需等待 30 分钟。

## 已签名产物

```bash
fmbot-pbt build-run --hap app-signed.hap --test-hap test-signed.hap --device-target DEVICE --out pbt-out
fmbot-pbt arkts-test --hap app-signed.hap --test-hap test-signed.hap --target DEVICE --out pbt-out/device
```

传入 `--hap` 或 `--test-hap` 时原样安装并校验 SHA-256，不执行构建、签名、模型调用或性质生成（不可与 `--arkts-mini-hap` 同用）。
已签名产物模式不进行任何工具链探测；既未设置 `HDC`、`PATH` 上也没有 `hdc` 的机器需要自行设置 `HDC`。
退出码 `0/1/2` 直接依据 `<out>/device-run/<run-id>/result.json`；需要生成新性质时省略包参数运行常规 `build-run`。
