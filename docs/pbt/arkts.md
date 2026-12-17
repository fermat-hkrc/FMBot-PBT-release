# ArkTS PBT (PandaCheck)

[中文版 / Chinese version](arkts.zh.md) · [Before your first campaign](#before-your-first-campaign) · [Run a whole repository](#run-a-whole-repository) · [ArkUI support roadmap](#arkui-support-roadmap) · [Installation](../installation.md) · [Subcommands](../subcommands.md)

Build **HarmonyOS HAP ohosTest** suites in `src/ohosTest/ets/test/<Name>Pbt.test.ets` with Hypium, **native ArkTS** PandaCheck, and `hvigorw`. Run them with `hdc shell aa test` (`OHOS_REPORT_RESULT`).

An app-only build stages `PandaCheck.har` under `dependencies` in the private test copy, even for an app’s dev-only declaration. For manual test builds, install it with `make-pandacheck-har.sh` and declare its module-relative path.

Host Panda trees use `panda-build-run` with `es2panda`/`ark` (`PBT_PANDA=1`, `PANDACHECK_RESULT`). Host results do not replace HAP device verdicts.

## Seeds, mutability, and `--arkts-mini-hap`

- **Seeds and shrinking:** External seeds coerce via `seed | 0` (`0` falls back to `0xC0FFEE`) using full-period xorshift32; `numRuns` (default `100`) must be a positive safe integer, and `maxShrinkAttempts` (`>= 0`) bounds shrink trials.
- **Mutable inputs:** PandaCheck snapshots component `show` before each predicate call and reconstructs candidates from the trial's RNG state and shrink path so SUT input mutation does not corrupt reported counterexamples.
- **Project vs mini HAP:** `build-run` and `/skill:pbt-build-run` use `--build-cmd` in the original project by default. `--arkts-mini-hap` stages a read-only mini HAP under `<out>/isolate-hap` (single-file `--target` + `--func`, public-kit imports). `--arkts-mini-hap-test-sdk 26.0.0` raises the test minimum. Use a fresh `--out` to preserve earlier suites.
- **[Whole-repository runs](#run-a-whole-repository) and resources:** Run against the original project without `--arkts-mini-hap` (declared minimum `>=` API 20); module `app.string.*` entries are copied, whereas `AppScope` strings and bare OHPM/HAR imports require testing in the original project.

## Feature inventory

Of the 34 features in OpenHarmony’s [Introduction to ArkTS](https://github.com/openharmony/docs/blob/f41b9345badd47c7ab0c263344cd7f4b5a549afb/en/application-dev/quick-start/introduction-to-arkts.md), **32 supported, 0 partial, 2 not supported**. `@Sendable` is outside the tutorial and closes as `retired`.

Supported means a passing or failing property can use that form and close-out gates enforce it. Partial means only some forms of that tutorial heading are drawn or caught. Not supported means the honest close is `retired`.

| Tutorial feature | fmbot-pbt | What that means |
| --- | --- | --- |
| `number` | supported | `integer()`, bounded finite `double()`, or explicit `ieeeDouble()` for ordinary values plus IEEE-754 edges. |
| `bigint` | supported | `bigint()` (`integer()` is not `bigint`). |
| `boolean` | supported | `boolean()`. |
| `string` | supported | `string()`. |
| `Object` | supported | `Object`: three `unionCase` arms (`string`, finite `number`, `string[]`). Required `object`: `number[]` from `array(integer())` including `[]`, or typed `recordOf` for a source-narrowed data interface (device-verified on an API‑26 fixture). No arbitrary SDK objects. |
| array of `number` / `string` / `boolean` | supported | Use `array(integer())`, `array(string())`, or `array(boolean())` inline or via a local `const`. Record bags use `array(recordOf(...), { minLength: 1 })`. For `ImageItem[]`, pass `[]`, not the generator `constant([])`. |
| `enum` | supported | `constantFrom` of every member in `--target` or one relative import hop. |
| union | supported | Class, primitive, Date, and nullish unions use typed `unionOf` / `unionCase` with per-arm shrinking. |
| type alias | supported | Tutorial `Matrix`, `Handler`, `Predicate<T>`, `NullableObject`, import/scope chains, generic defaults, and bounded `recursive(...)` arrays. |
| optional parameter | supported | Include `undefined` via `unionOf` / `unionCase`; the legacy form uses `oneof` + `constant(undefined)`. |
| default parameter | supported | Scalar `number`, `string`, or `boolean` defaults must be exercised both omitted and explicitly drawn. |
| rest parameter | supported | `func(...xs)` with `xs` drawn via `array()` of `number`, `string`, or `boolean`. |
| function type | supported | Concrete named/arrow/imported/static functions, `Math.sin`, closures, and seeded `functionModel` (`FunctionModel<R>`) behavior; untyped `Function` / `ESObject` retires. |
| overload | supported | Free functions, public instance/static methods, and constructors: every declared signature and arity gets an unchanged typed call; unavailable leaf domains retire. |
| class or `struct` with fields | supported | Fresh constructor or public-field recipes with full component `show` and shrinking (`record` covers numeric XY/WH/LTRB shapes). |
| `static` field or method | supported | Public static scalar methods (`Class.method(drawn)`) and read/write scalar fields (`Class.field = drawn` then read); `readonly` is read-only. |
| getter / setter | supported | `Person4.age`, getter-only, setter-only, and `Date` accessors on fresh imported receivers with observed post-state and caught throws. |
| inheritance, `super`, abstract class | supported | Device tests cover inherited members, forwarded constructors and overrides. Base-typed `draw(): void` must preserve bounds and fill. `OffsetScale.transform(value)` checks the offset set by the abstract class’s static initialization block without constructing an instance. |
| `private` / `protected` field | supported | On fresh instances, `RectangleSize.area()` observes constructor inputs; `BaseText.getText()` checks both private writes. For `CallVolumeSliderController.setSliderValue`, the inherited reader shows `0 → v → 1` for inputs `v` then `0` (`2 ≤ v ≤ 15`). Unobservable state is not covered. |
| object literal | supported | Contextually typed literals and `recordOf(generate, show, shrink)` for source-resolved interfaces and public data classes, with per-field display and single-field shrinking. |
| `Record<K, V>` | supported | `dictionary(string(), values)` and `numericDictionary(integer(), values)` (default cap `4`), preserving component display and collision-safe shrinking. |
| interface | supported | Behavioral interfaces use accessible source `implements` classes with complete state recipes; pure field bags use object-literal recipes. |
| generic function | supported | Explicit type arguments or complete declared defaults; value-based type inference is rejected. |
| generic constraint | supported | Imported/substituted bounds (`Key extends Hashable`) use fresh source-owned implementing classes with complete state, display, and shrinking. |
| generic class | supported | Freshly constructed `new CustomStack<string>()` or constrained `new MyHashMap<HashedKey, string>()` inside each trial, with observed effects. |
| generic default | supported | Omitted function/class/interface type arguments resolved from complete declared defaults in lexical/import scope, keeping full generator and observation gates. |
| nullish `T` or `null` / `undefined` | supported | Cover nullish arms with `unionOf` / `unionCase`; do not discard them with `!` or `??`. |
| named import of `--func` | supported | Passing and failing properties must import the scoped file and invoke `--func`. |
| import alias or namespace | supported | `id as ident` and `ns.id(...)` count when resolving to `--func`. |
| default export | supported | Call the default-imported function, construct `export default class Demo` per trial, or call stateless methods on `export default new Demo()` ([default receivers](#default-receivers)). |
| dynamic `import()` | supported | `--arkts-dynamic-import` covers literal `import('./Calc')` and computed `import(path)` over two packaged siblings. Each case awaits both async exports on integer draws and checks their distinct offsets after settlement. |
| `throw` / `try` | supported | Throws in `--func`, same-file callees, or up to four relative import hops must be caught inside the property. |
| `@interface` annotation | not supported | API 26 `BYTECODE` kept `label: 'frame-v1'` on `TextFrame.frame`. Device tests checked its output, not the label. No public ArkTS lookup: retire the metadata property rather than generate an annotation. |
| ArkUI | not supported | Declarative UI rendering uses [Kea](../kea.md); see [ArkUI support roadmap](#arkui-support-roadmap) for headless model logic. |

With `build-run --target <Calc.ets> --func add --arkts-dynamic-import`, await the suite-relative import in async `it`, run the synchronous property, then assert `expect(r.failed).assertFalse()`. Use a named local function or `const` arrow. Neither the index nor its dependencies may preload the target. A `then` export is unsupported because it can replace the awaited module.

### Default receivers

For `export default class Calculator`, construct `new Calculator()` inside each trial; for `export default new Demo()`, invoke the scoped stateless scalar method directly on the imported singleton (`test/fixtures/arkts/default-exports/`).

### Key generator recipes and verified fixtures

- **Explicit IEEE-754 numbers (`ieeeDouble`):** `double()` takes zero arguments and draws bounded finite values; `ieeeDouble()` adds NaN, `±Infinity`, `-0`, subnormals, and wide magnitudes (`includeNaN` / `includeInfinity` default `true`; set both `false` on `Record<number, V>` keys).
- **ArkTS SameValue:** Because `Object.is` is restricted, compare numeric identity with `actual === value ? (actual !== 0 || 1 / actual === 1 / value) : (actual !== actual && value !== value)`.
- **Generic defaults and constraints:** Use three-argument `recordOf(generate, show, shrink)` over real source classes (`DefaultBox<T = SomeType>`, `HashedKey implements Hashable`, `MyHashMap<HashedKey, string>`, `RectangleSize implements AreaSize`).
- **Union protocol selection:** Any `unionOf` call in a test file selects `unionOf` / `unionCase` for every union and nullish SUT parameter in that file (`dateUnion()`, `oneof`, and `arkNullish` apply only in a test file without `unionOf`).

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

- **Inheritance (API 26):** See `test/fixtures/arkts/inheritance-effects/README.md` for named device results. Removing either `super.draw()` or the fill failed all three `PaintingPbt` properties. Drawing with no observable effect still retires.
- **Lowercase `object` fixture:** On API 26, 82 empty and 430 nonempty arrays reached the unchanged `f(x: object)`. The false “always empty” law shrank `[1]` to `[0]` and replayed `[0]` with seed `1080`; offline `finalize` accepted the evidence.
- **Defaults and IEEE fixtures:** Unchanged `hap_defaults_types.ets#read` (SHA-256 `a4e315f1a2df6ae0d5a75f122023b46e60cf041960873de9d2587322d246e0ca`, `PandaCheckDefaults.test.ets`, seeds `71001–71006`; IEEE milestone `f46b330bbae6a81e409f0bdf442c6ffffaff6e3d`, seeds `420101–420108`, `4096` trials, `28` Hypium cases) passed as a callable fixture in the original project.
- **Constraints fixture:** Unchanged `hap_constraints_types.ets#set` (SHA-256 `4744d65b4dcdd85381fac401dc44ef2de135a709a3d68449e2e203afc99e641e`, control shrink `2:0`, `3375` edge combinations) also passed as a callable fixture in the original project.

## Before your first campaign

Use this checklist for the original project (the default). `--arkts-mini-hap` supplies a mini HAP, not the tools, SDK, or device.

- [ ] **Model:** Configure credentials and verify the model appears in `fmbot-pbt --list-models` ([model setup](../installation.md#3-configure-a-model)).
- [ ] **Tools:** Install `hvigorw`, `ohpm`, `hdc`, Bash, Java, ZIP tools, and Node.js 22+ ([system requirements](../installation.md#1-system-requirements)).
- [ ] **Project and SDK:** Locate `oh-package.json5` + `build-profile.json5` and match `compileSdkVersion`, `compatibleSdkVersion`, `targetSdkVersion`, `runtimeOS`, and hvigor `modelVersion` to the installed SDK without editing manifests.
- [ ] **SDK discovery:** Expose the SDK to Hvigor via `local.properties` or `OHOS_BASE_SDK_HOME` ([Hvigor SDK discovery](#hvigor-sdk-discovery)).
- [ ] **Dependencies:** Run the project's dependency install (`ohpm install --all`, including `@ohos/hypium`) in `--build-dir` and require exit `0`.
- [ ] **Module and build:** Verify `src/ohosTest/module.json5` and confirm `--build-cmd` exits `0` (`hvigorw assembleHap ...` for HAPs, `hvigorw genOnDeviceTestHap ...` for HARs).
- [ ] **Signing:** Ensure any referenced `signingConfig` exists in root `app.signingConfigs` with valid credentials and device UDID trust ([local signing](../arkts-device.md#local-signing)).
- [ ] **Device smoke:** Confirm `hdc list targets` shows an unlocked target and run an existing Hypium smoke suite with positive counts and zero failures ([device results](../arkts-device.md#device-results)).

Baseline build failure: CLI exit **3** (`BUILD FAILED — PBT not started`).

### Hvigor SDK discovery

`~/.pi-pbt/deveco.env` exports `DEVECO_HOME`, `DEVECO_SDK_HOME`, and `PATH`, **not** `OHOS_BASE_SDK_HOME`. When Hvigor fails with:

```text
00303208 Configuration Error
Unable to find 'sdk.dir' in 'local.properties' or 'OHOS_BASE_SDK_HOME'
```

Set `sdk.dir=/absolute/path/to/project-compatible-sdk` in the project root's `local.properties` (keep machine paths out of git), or export `OHOS_BASE_SDK_HOME` in the build shell and rerun the unchanged `--build-cmd`.

Do not export `PBT_HAP=1` in shell profiles; `build-run` sets it per process when a HAP root (`oh-package.json5` + `build-profile.json5`) is detected.

## How to run it

### Run a whole repository

Complete the [preflight checklist](#before-your-first-campaign), point `--target` at the repository root, and omit `--func`, `--diff`, `--commit`, and `--arkts-mini-hap`:

```bash
fmbot-pbt build-run \
  --target /path/to/app --build-dir /path/to/app \
  --sdk /path/to/matching-sdk \
  --device-target 127.0.0.1:10001 --test-module entry_test \
  --effort standard --out /path/to/new-pbt-out \
  --build-cmd 'hvigorw assembleHap --mode module -p product=default -p module=entry@default@ohosTest --no-incremental --no-daemon'
```

Set `buildOption.strictMode.useNormalizedOHMUrl: true` on the selected product (or let preflight stage a private `ohosTest` build when given an app-only build command).
Check [device receipts](../arkts-device.md#device-results) and `report.json` for verdicts; repositories exceeding the [400-file inventory limit](../subcommands.md#depth) should be split by module directory, and interrupted runs can [resume or finalize](../subcommands.md#resume-and-offline-completion).

### Run one function

Keep the project directory, SDK and device settings from the whole-repository run. Point `--target` at the `.ets` file, name the function with `--func`, and build the module’s `ohosTest` target:

```bash
# HAP module:
fmbot-pbt build-run \
  --build-cmd "hvigorw assembleHap --mode module -p module=entry@ohosTest -p product=default --no-daemon" \
  --build-dir /path/to/hap --target /path/to/hap/entry/src/main/ets/common/Utils.ets --func deepCopyInter

# HAR library module (genOnDeviceTestHap, not assembleHap):
fmbot-pbt build-run \
  --build-cmd "hvigorw genOnDeviceTestHap --mode module -p module=<har>@ohosTest -p product=default --no-daemon" \
  --build-dir /path/to/har --target /path/to/har/src/main/ets/file.ets --func myFunc
```

## Current progress

This section tracks the **HAP ohosTest** path with native ArkTS **PandaCheck** (**32/0/2** on the tutorial inventory above).

#### Runner / tree

| Gap | Current behavior | Scope boundary |
|---|---|---|
| koala / `@koalaui` / `#generated` | Closes as `retired`; cannot compile into `ohosTest`. | Requires a koala/Panda runner rather than HAP `ohosTest`. |
| Unexported framework `.ts` / `private` members | Closes as `retired`; never edit `--target` or use `declare class` globals. | Only exported symbols reachable without modifying production source are tested. |
| SDK / `runtimeOS` / hvigor mismatch | Fails loud at preflight without rewriting project manifests. | Align SDK and product configuration before launching `build-run`. |
| OpenHarmony GN `build.sh` | Separate C++ product path; `.ets` targets never invoke GN C++ builds. | Use `.ets` host or `ohos_arkts_unittest` `--build-cmd` when no HAP exists. |
| Host `es2panda` / PandaCheck | Supported separately via `panda-build-run` for host Panda test trees. | Keep host `PANDACHECK_RESULT` separate from HAP device `OHOS_REPORT_RESULT`. |
| Kea GUI | Black-box device UI exploration via `fmbot-pbt kea`. | Separate from source-level ArkTS property testing. |

### ArkUI support roadmap

Pure business methods and test-owned stores in ArkUI repositories can be tested headlessly when imported without mounting UI components (rendering and `@Watch` / `@Provide` dispatch belong to [Kea](../kea.md)).

#### LocalStorage isolation: AppRecovery

Verified on API-26 emulator: `SecondAbility.restoreLocalStorage(want)` passed three properties (150 draws, shrink, and same-seed replay) by injecting a fresh `new LocalStorage()` per predicate call (`test/fixtures/arkts/app-recovery-local-storage/`).

#### V1 model validation: CommunicationSetting

`SystemAndServiceTraffic.isMobile()` needs a writable API-23 SDK and signing files. Build a fresh test HAP and verify its certificate chain and profile before `build-run`. This preflight is not a device test result:

```bash
(
  : "${OUT:?Set OUT to a fresh campaign directory}" \
    "${DEVICE:?Set DEVICE to the selected hdc target}" \
    "${HAP_SIGN_TOOL:?Set HAP_SIGN_TOOL to the SDK hap-sign-tool.jar}"
  build_cmd='hvigorw --mode module -p module=entry@ohosTest -p debuggable=false -p ohos-test-coverage=true assembleHap packageTesting --parallel --incremental --no-daemon --stacktrace'
  test_hap='entry/build/default/outputs/ohosTest/entry-ohosTest-signed.hap'
  if [[ -e "$test_hap" || -L "$test_hap" ]]; then
    printf 'Existing test HAP: %s. Start with clean build outputs.\n' "$test_hap" >&2
    exit 1
  fi
  ohpm install || exit
  bash -c "$build_cmd" || exit
  if [[ ! -f "$test_hap" || ! -s "$test_hap" || -L "$test_hap" ]]; then
    printf 'Build did not produce the expected test HAP: %s\n' "$test_hap" >&2
    exit 1
  fi
  proof_dir=$(mktemp -d) || exit
  printf 'Signature verification output: %s\n' "$proof_dir"
  "${JAVA:-java}" -jar "$HAP_SIGN_TOOL" verify-app -inFile "$test_hap" \
    -outCertChain "$proof_dir/certchain.cer" -outProfile "$proof_dir/profile.p7b" || exit
  if [[ ! -s "$proof_dir/certchain.cer" || ! -s "$proof_dir/profile.p7b" ]]; then
    printf 'Signature verification did not export the certificate chain and profile.\n' >&2
    exit 1
  fi
  fmbot-pbt build-run --build-dir "$PWD" --out "$OUT" \
    --target entry/src/main/ets/data/Traffic.ets --func isMobile \
    --build-cmd "$build_cmd" \
    --device-target "$DEVICE" --effort quick --lang en --no-coverage
)
```

#### V1 model validation: Browser

Verified on API-26 emulator: `BookmarksViewModel.toggleSelect(id)` (`@Observed`) passed three headless state properties without mounting `BookmarksPanel` (`test/fixtures/arkts/browser-toggle-select/`).

#### V2 model validation: HanZi

Verified on API-26 emulator: `CatalogDataSource#setShowPinyin` (`@ObservedV2` / `@Trace`) and builder helper `StrokeSpeed.durationOf` each passed three headless properties (`test/fixtures/arkts/hanzi-catalog-pinyin/`, `test/fixtures/arkts/hanzi-stroke-speed/`).

## Related

- [ArkTS signing and device verdicts](../arkts-device.md)
- [Subcommands: `build-run`](../subcommands.md#build-run)
- [Kea GUI testing](../kea.md)
