# ArkTS PBT（PandaCheck）

[English version](arkts.md) · [首次测试任务前的检查清单](#首次测试任务前的检查清单) · [运行整仓测试任务](#运行整仓测试任务) · [安装指南](../installation.zh.md) · [子命令](../subcommands.zh.md)

`fmbot-pbt` 支持的 ArkTS 路径是 **HarmonyOS HAP ohosTest**。性质测试使用 Hypium 与**原生 ArkTS** 编写的 PandaCheck，位于 `src/ohosTest/ets/test/<Name>Pbt.test.ets`，由 `hvigorw` 构建并通过 `hdc shell aa test` 执行（判定结果看 `OHOS_REPORT_RESULT`）。

用 `make-pandacheck-har.sh` 将运行库安装到 `libs/PandaCheck.har`，并在测试模块的 `oh-package.json5` 中声明 `"PandaCheck": "file:../libs/PandaCheck.har"`（不要把 `Index.ets` 复制进 `libs/`）。

主机 `es2panda`/`ark`（`PBT_PANDA=1`，判定看 `PANDACHECK_RESULT`）由独立的 `panda-build-run` 支持，面向主机 Panda 测试树而非 HAP；主机结果不能替代 HAP 设备执行结果。

## 种子、可变输入与 `--isolate`

- **种子与收缩：** 外部种子按 `seed | 0` 归一化（`0` 回退为 `0xC0FFEE`），采用全周期 xorshift32；`numRuns`（默认 `100`）须为正安全整数，`maxShrinkAttempts`（`>= 0`）限制收缩步数。
- **可变输入：** PandaCheck 在每次谓词调用前保存组件的 `show` 输出，并按该次抽样的 RNG 快照与收缩路径重建候选值，避免被测代码修改输入后污染反例。
- **原工程与 `--isolate`：** `build-run` 与 `/skill:pbt-build-run` 默认在原工程中用 `--build-cmd` 构建；`--isolate`（单文件 `--target` 加 `--func` 且仅依赖公开 kit）在 `<out>/isolate-hap` 生成只读迷你 HAP（可配 `--isolate-test-sdk 26.0.0`）。
- **[整仓测试任务](#运行整仓测试任务)与资源：** 直接对原工程运行 `build-run`，不传 `--isolate`（最低版本不低于 API 20）；模块内 `app.string.*` 会自动复制，原 `AppScope` 字符串与裸 OHPM/HAR 依赖请在原工程中测试。

## 特性清单

依据 OpenHarmony 教程 [Introduction to ArkTS](https://github.com/openharmony/docs/blob/f41b9345badd47c7ab0c263344cd7f4b5a549afb/en/application-dev/quick-start/introduction-to-arkts.md) 的提交 `f41b9345badd47c7ab0c263344cd7f4b5a549afb` 统计。

这份 34 项清单中，**29 项已支持，2 项部分支持，3 项不支持**（`@Sendable` 不在该教程内，统一记为 `retired`）。
已支持表示 `passing` / `failing` 可使用该形态且收尾门禁会校验它。部分支持表示该教程标题下只有一部分形态能抽取或必须捕获。不支持表示诚实收尾为 `retired`。

| 教程特性 | fmbot-pbt | 含义 |
| --- | --- | --- |
| `number` | 已支持 | `integer()`、有界有限值 `double()`，或显式 `ieeeDouble()`（覆盖普通数值与 IEEE-754 边界）。 |
| `bigint` | 已支持 | `bigint()`（`integer()` 不是 `bigint`）。 |
| `boolean` | 已支持 | `boolean()`。 |
| `string` | 已支持 | `string()`。 |
| `Object` | 已支持 | 必选 `Object` 参数用三个带类型的 `unionCase` 抽取 `string`、有限 `number` 和 `string[]`。必选小写 `object` 参数用 `array(integer())` 抽取 `number[]`，包括 `[]` 在内均原样传入。别名使用相同配方；不生成任意 SDK 对象。 |
| `number` / `string` / `boolean` 的数组 | 已支持 | `array(integer())`、`array(string())` 或 `array(boolean())`；字段袋数组用 `array(recordOf(...), { minLength: 1 })`，品牌 `ImageItem[]` 传 `[]` / `constant([])`。 |
| `enum` | 已支持 | 同文件或相对导入一跳的枚举，用 `constantFrom` 列出全部成员。 |
| 联合 | 已支持 | class、原语、Date 与 nullish 联合使用带类型的 `unionOf` / `unionCase` 分臂收缩；旧 `oneof` 仅用于没有 `unionOf` 的测试文件。 |
| 类型别名 | 已支持 | 教程 `Matrix`、`Handler`、`Predicate<T>`、`NullableObject`，以及作用域/导入链、泛型默认值和有界 `recursive(...)` 数组。 |
| 可选参数 | 已支持 | 用 `unionOf` / `unionCase` 包含 `undefined`（旧 `oneof` 加 `constant(undefined)` 仅用于没有 `unionOf` 的测试文件）。 |
| 默认参数 | 已支持 | `number`、`string`、`boolean` 默认参数须同时覆盖省略调用与传入抽取值。 |
| rest 参数 | 已支持 | `func(...xs)`，`xs` 为 `number`、`string` 或 `boolean` 的 `array()`。 |
| 函数类型 | 已支持 | 具名/箭头/导入/static 函数、`Math.sin`、闭包及带种子的 `functionModel`（`FunctionModel<R>`）；无签名 `Function` / `ESObject` 记 `retired`。 |
| 重载 | 已支持 | 自由函数、公开实例/static 方法与构造器的每个声明签名及元数均须带类型原样调用；底层域不可用时记 `retired`。 |
| 带字段的 class 或 `struct` | 已支持 | 每次新建构造实例或赋满公开字段，具备完整组件显示与收缩（`record` 支持数值 XY/WH/LTRB）。 |
| `static` 字段或方法 | 已支持 | 公开标量 `Class.method(drawn)`，以及同一回调内写入再读取的公开标量静态字段（`readonly` 字段只读）。 |
| getter / setter | 已支持 | `Person4.age`、单侧 getter/setter 及 `Date` 访问器，在新建真实实例上观察后态并捕获异常。 |
| 继承、`super`、抽象类 | 部分支持 | 每次构造源码中的具体子类，通过基类参数调用方法。已验证 `super(p)`；`super(side, side)` 的两个维度均为传入的边长；`super(h, w)` 保留高宽顺序，重写方法在 `super.draw()` 的结果上追加自己的颜色。双参数转发检查完整的返回字符串，不以面积或无返回值的绘图操作为证。 |
| `private` / `protected` 字段 | 部分支持 | 用抽取的数值构造新实例，验证公开无参方法的返回值是否等于一个参与计算的抽取值，或两个抽取值的和、差、积（API 26 上的 `RectangleSize.area()`）。直接访问字段、编写测试子类或修改 `--target` 均不算覆盖。 |
| 对象字面量 | 已支持 | 源码解析出的 interface 与公开纯数据类支持上下文字面量及 `recordOf(generate, show, shrink)`，逐字段显示并单字段收缩。 |
| `Record<K, V>` | 已支持 | 字符串键用 `dictionary(string(), values)`，数字键用 `numericDictionary(integer(), values)`（默认上限 `4`），支持碰撞安全收缩。 |
| interface | 已支持 | 行为接口使用可访问的源码 `implements` 实现类及完整状态配方；纯字段袋使用对象字面量配方。 |
| 泛型函数 | 已支持 | 须给出匹配显式类型实参或由声明默认值完整确定；拒绝从值推断缺失类型。 |
| 泛型约束 | 已支持 | 导入或代入后的约束（如 `Key extends Hashable`）使用新建源码实现类，具备完整状态、显示与收缩。 |
| 泛型类 | 已支持 | 每条性质内新建 `new CustomStack<string>()` 或 `new MyHashMap<HashedKey, string>()` 等真实实例并观察调用效果。 |
| 泛型默认值 | 已支持 | 省略的函数/类/接口类型实参由词法与导入作用域内的声明默认值完整解析，保留全部生成与观察门禁。 |
| nullish，`T` 或 `null` / `undefined` | 已支持 | 完整 `unionOf` / `unionCase` 分支（旧 `arkNullish` 仅用于没有 `unionOf` 的测试文件），不得用 `!` 或 `??` 丢弃空分支。 |
| `--func` 的具名导入 | 已支持 | `passing` / `failing` 性质必须导入目标文件并调用 `--func`。 |
| 导入别名或命名空间 | 已支持 | 解析到 `--func` 的 `id as ident` 与 `ns.id(...)` 均有效。 |
| 默认导出 | 已支持 | 函数按默认导入并调用；`export default class Demo` 在每次试验内新建实例；`export default new Demo()` 直接调用无状态方法（见[默认导出的接收者](#默认导出的接收者)）。 |
| 动态 `import()` | 不支持 | 结果类型为 `ESObject`。 |
| `throw` / `try` | 已支持 | `--func`、同文件被调函数及最多四跳相对导入内抛出的异常必须在性质内捕获。 |
| `@interface` 注解 | 不支持 | 不是运行时值。 |
| ArkUI | 不支持 | 声明式 UI 界面交互请使用 [Kea](../kea.zh.md)。 |

### 默认导出的接收者

`export default class Calculator` 在每次谓词调用内执行 `new Calculator()`；`export default new Demo()` 直接在默认导入的单例上调用目标无状态标量方法（样例见 `test/fixtures/arkts/default-exports/`）。

### 常用生成器配方与已验证夹具

- **显式 IEEE-754 浮点域（`ieeeDouble`）：** `double()` 无参数、生成有界有限值；`ieeeDouble()` 默认包含 NaN、`±Infinity`、`-0`、非规格化数与宽幅值（`Record<number, V>` 的键必须设为 `includeNaN: false, includeInfinity: false`）。
- **数值等价比较：** ArkTS 限制 `Object.is`，数值等价判断请写 `actual === value ? (actual !== 0 || 1 / actual === 1 / value) : (actual !== actual && value !== value)`。
- **泛型默认值与约束：** 对真实源码类（`DefaultBox<T = SomeType>`、`HashedKey implements Hashable`、`MyHashMap<HashedKey, string>`、`RectangleSize implements AreaSize`）使用三参数 `recordOf(generate, show, shrink)`。
- **联合协议选择：** 一旦测试文件出现 `unionOf`，该文件所有联合与空值参数均须使用 `unionOf` / `unionCase`（`dateUnion()`、`oneof`、`arkNullish` 仅用于没有 `unionOf` 的测试文件）。

```ets
const codes = integer();
const salts = integer();
const keys = recordOf(
  (rng: Random, size: number): HashedKey => new HashedKey(codes.generate(rng, size), salts.generate(rng, size)),
  (key: HashedKey): string => codes.show(key.code) + ':' + salts.show(key.salt),
  (key: HashedKey): HashedKey[] => [
    ...codes.shrink(key.code).map((c: number): HashedKey => new HashedKey(c, key.salt)),
    ...salts.shrink(key.salt).map((s: number): HashedKey => new HashedKey(key.code, s)),
  ]);
```

- **小写 `object` 夹具：** 在 API 26 上，82 个空数组和 430 个非空数组传入了未经修改的 `f(x: object)`。故意失败的“编码总为空数组”性质将 `[1]` 收缩为 `[0]`，用种子 `1080` 重放仍得到 `[0]`；离线 `finalize` 已接受这些证据。
- **默认值与 IEEE 夹具：** 未修改的 `hap_defaults_types.ets#read`（`PandaCheckDefaults.test.ets`，种子 `71001–71006`；IEEE 版本 `f46b330bbae6a81e409f0bdf442c6ffffaff6e3d`，种子 `420101–420108`，每条 `4096` 次，共 `28` 条用例）作为原工程中的可调用夹具通过验证。
- **泛型约束夹具：** `hap_defaults_types.ets` 哈希 `a4e315f1a2df6ae0d5a75f122023b46e60cf041960873de9d2587322d246e0ca`，未修改的 `hap_constraints_types.ets#set`（哈希 `4744d65b4dcdd85381fac401dc44ef2de135a709a3d68449e2e203afc99e641e`，控制反例 `2:0`，`3375` 组边界）作为原工程中的可调用夹具通过验证。

## 首次测试任务前的检查清单

默认在原工程中运行源码测试任务，启动 `fmbot-pbt build-run` 前请完成以下检查（`--isolate` 会自建迷你 HAP，但仍需匹配的工具、SDK 和设备）：

- [ ] **模型：** 配置凭据并用 `fmbot-pbt --list-models` 确认模型已加载（[模型配置](../installation.zh.md#3-配置模型)）。
- [ ] **工具：** 安装 `hvigorw`、`ohpm`、`hdc`、Bash、Java、ZIP 工具及 Node.js 22+（[系统要求](../installation.zh.md#1-系统要求)）。
- [ ] **工程与 SDK：** 确认 `oh-package.json5` + `build-profile.json5`，核对 `compileSdkVersion`、`compatibleSdkVersion`、`targetSdkVersion`、`runtimeOS` 与 hvigor `modelVersion` 同本机 SDK 一致，不盲目改清单。
- [ ] **SDK 路径发现：** 通过 `local.properties` 或 `OHOS_BASE_SDK_HOME` 让 Hvigor 找到 SDK（见下方 [SDK 路径发现](#hvigor-sdk-路径发现)）。
- [ ] **依赖：** 在 `--build-dir` 执行项目依赖安装命令（如 `ohpm install --all`，含 `@ohos/hypium`）并确认退出 `0`。
- [ ] **模块与构建：** 核实 `src/ohosTest/module.json5`，确认 `--build-cmd` 在 `--build-dir` 退出 `0`（HAP 用 `assembleHap`，HAR 用 `genOnDeviceTestHap`）。
- [ ] **签名：** 若引用了 `signingConfig`，确认根 `app.signingConfigs` 中有可用签名材料且设备信任该 UDID（[本地签名](../arkts-device.zh.md#本地签名)）。
- [ ] **设备冒烟测试：** `hdc list targets` 显示已解锁设备，安装签名 HAP 并运行已有 Hypium 冒烟套件，确认用例数大于零且无失败（[设备结果](../arkts-device.zh.md#设备结果)）。

若基线构建门禁失败，CLI 退出 **3**（`BUILD FAILED — PBT not started`），不会进入性质生成。

### Hvigor SDK 路径发现

Linux 安装器生成的 `~/.pi-pbt/deveco.env` 导出 `DEVECO_HOME`、`DEVECO_SDK_HOME` 和 `PATH`，**不导出** `OHOS_BASE_SDK_HOME`。若遇到以下报错：

```text
00303208 Configuration Error
Unable to find 'sdk.dir' in 'local.properties' or 'OHOS_BASE_SDK_HOME'
```

请在工程根目录 `local.properties` 中设置 `sdk.dir=/absolute/path/to/project-compatible-sdk`（本机路径勿提交 git），或在构建 shell 中导出 `OHOS_BASE_SDK_HOME` 后重新运行原来的 `--build-cmd`。

不要在 shell 配置文件中导出 `PBT_HAP=1`；`build-run` 检测到 HAP 根时会自动为当前进程设置该变量。

## 运行方式

### 运行整仓测试任务

先完成[准备检查](#首次测试任务前的检查清单)，将 `--target` 指向仓库根目录，不传 `--func`、`--diff`、`--commit` 或 `--isolate`：

```bash
fmbot-pbt build-run \
  --target /path/to/app --build-dir /path/to/app \
  --sdk /path/to/matching-sdk \
  --device-target 127.0.0.1:10001 --test-module entry_test \
  --effort standard --out /path/to/new-pbt-out \
  --build-cmd 'hvigorw assembleHap --mode module -p product=default -p module=entry@default@ohosTest --no-incremental --no-daemon'
```

请为所选产品启用 `buildOption.strictMode.useNormalizedOHMUrl: true`（仅传入应用构建命令时，预检会另行准备私有 `ohosTest` 构建）。
通过[设备回执](../arkts-device.zh.md#设备结果)与 `report.json` 查看结果；超过 [400 个实现文件上限](../subcommands.zh.md#测试深度)的大仓请按子目录拆分运行，中断任务可[恢复或离线收尾](../subcommands.zh.md#恢复与离线收尾)。

### 运行单个函数

```bash
# HAP 模块：
fmbot-pbt build-run \
  --build-cmd "hvigorw assembleHap --mode module -p module=entry@ohosTest -p product=default --no-daemon" \
  --build-dir /path/to/hap --target /path/to/hap/entry/src/main/ets/common/Utils.ets --func deepCopyInter --lang zh

# HAR 库模块（使用 genOnDeviceTestHap，不用 assembleHap）：
fmbot-pbt build-run \
  --build-cmd "hvigorw genOnDeviceTestHap --mode module -p module=<har>@ohosTest -p product=default --no-daemon" \
  --build-dir /path/to/har --target /path/to/har/src/main/ets/file.ets --func myFunc --lang zh
```

## 当前进度

本节记录原生 ArkTS **PandaCheck** 的 **HAP ohosTest** 支持边界（教程清单进度 **29/2/3**）。

#### Runner / 树

| 场景 | 当前处理 | 边界说明 |
|---|---|---|
| koala / `@koalaui` / `#generated` | 记为 `retired`，无法编入 `ohosTest`。 | 需使用 koala/Panda 专用运行器，而非 HAP `ohosTest`。 |
| 未导出框架 `.ts` / `private` 成员 | 记为 `retired`；禁止改写 `--target` 或用 `declare class` 冒充导入。 | 仅测试不改动生产源码即可真实导入的公开符号。 |
| SDK / `runtimeOS` / hvigor 不匹配 | 预检直接报错停止，不改写工程清单。 | 启动 `build-run` 前先对齐本机 SDK 与产品配置。 |
| OpenHarmony GN `build.sh` | 独立的 C++ 构建路径；`.ets` 目标不会调用 GN C++ 构建。 | 无 HAP 的 `.ets` 组件请传入主机或 `ohos_arkts_unittest` 构建命令。 |
| 主机 `es2panda` / PandaCheck | 通过独立的 `panda-build-run` 支持主机 Panda 测试树。 | 区分主机 `PANDACHECK_RESULT` 与 HAP 设备 `OHOS_REPORT_RESULT`。 |
| `@Observed` / `@ObservedV2` 与 `LocalStorage` | 已验证 [Browser V1](arkts.md#v1-model-validation-browser)、[HanZi V2](arkts.md#v2-model-validation-hanzi) 与 [AppRecovery](arkts.md#localstorage-isolation-apprecovery) 无界面模型测试。 | 仅覆盖同步模型方法与测试独占存储，界面渲染与交互见 [Kea](../kea.zh.md)。 |

## 相关文档

- [ArkTS 签名与设备判定](../arkts-device.zh.md)（[English](../arkts-device.md)）
- [子命令参考：`build-run`](../subcommands.zh.md#build-run)（[English](../subcommands.md#build-run)）
- [Kea GUI 测试](../kea.zh.md)（[English](../kea.md)）
