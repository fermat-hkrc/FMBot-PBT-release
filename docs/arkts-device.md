# ArkTS signing and device verdicts

[中文](arkts-device.zh.md) · [Command reference](subcommands.md) · [Installation](installation.md)

## Source campaigns

```bash
fmbot-pbt build-run --build-cmd "<your build command>" --target <source file> --func <function> \
  --sign-profile system --result-source auto
```

`build-run` and `/skill:pbt-build-run` accept the following ArkTS device flags:

| Flag | Meaning |
|---|---|
| `--result-source auto\|stdout\|hilog` | Default `auto`: complete stdout or correlated device hilog |
| `--sign-profile normal\|system` | SDK debug signing policy: `normal` (`hos_normal_app`) or `system` (`system_basic` / `hos_system_app`) |
| `--device-target <hdc>` | Target device serial from `hdc list targets` |
| `--test-bundle`, `--test-module`, `--test-class` | Explicit bundle, module, and `Suite` or `Suite#case` filter |
| `--ability-grace-ms`, `--test-ability` | Launch recovery grace (`20000`; `0` disables) and ability name (`TestAbility`) |
| `--idle-timeout-ms <ms>` | Stop after this many ms without test progress (`300000`; `0` disables) |
| `--hap <entry.hap>`, `--test-hap <test.hap>` | [Pre-signed archive mode](#pre-signed-archives); runs existing HAPs without generating properties |

### Build and verify a suite

- **Choose the test module.** Locate the source module in `build-profile.json5` (or the consuming HAP targeted by your `ohosTest` command) and import the real declaration without copying source.
- **Build once per batch.** Register all planned suites in `List.test.ets`, rebuild, keep project-signed HAPs intact, or [sign unsigned HAPs](#local-signing) under the campaign output directory.
- **Run on the device.** Pass `--hap` and `--test-hap` to `arkts-test`, not to initial `build-run` (which enters [pre-signed execution](#pre-signed-archives)).

```bash
fmbot-pbt arkts-test --class DisplayPbt --hap app-signed.hap --test-hap entry-ohosTest-signed.hap
```

- **Select and verify cases.** Run each generated suite sequentially; only named case completions matching current source, test, registration, and HAP hashes count toward [close-out](#filing-failures-and-close-out).
- **Signer mismatch.** Stop if the installed app uses a different signing identity; do not uninstall user apps or swap signers to force installation.
- **Locks.** Overlapping checkouts or `--out` directories exit `2`; inspect `~/tmp/fmbot-pbt-campaign-locks/` before reclaiming an exited local owner.

### When preflight prepares the test build

- **Normalized OHM URLs.** Pass your working product build command; preflight stages a private `ohosTest` build with `useNormalizedOHMUrl: true` and `PandaCheck.har` only when needed.
- **Module selector.** For a HAP, the private build keeps the selected app target (for example, `entry@phone@ohosTest`) so module plugins can use its tasks. A HAR needs only `<module>@ohosTest`.
- **Privileged extensions.** For non-HAR routes, preflight checks `service` and, when the selected product declares `runtimeOS: "OpenHarmony"`, `dataShare` and `uiService`. It records the declaring module and type and requires freshly signed HAPs. The device decides whether the signer has the capability.
- **After editing tests.** Run the printed test build, sign unsigned output with `arkts-sign`, then run the registered cases. With a no-op product gate (`--build-cmd true`), the report records the build that produced the tested HAP, not `true`. A readiness probe is not a property run.
- **Isolated test SDK.** With `--arkts-mini-hap --arkts-mini-hap-test-sdk`, preflight verifies `ets/modules.abc` linkage before installing; signing or install failures stop the run before testing.

## Filing failures and close-out

Record the failing property first, then call `record_bug` with app-facing caller evidence (including Windows paths, UI callbacks, or `@Entry`/`@Component` builders that invoke the target) and independent contract evidence.

Link the case’s `deviceObservationIds` when filing a device failure. The bug replay uses the signed app and test HAPs that ran that case; keep both files. If a later rebuild fails, record its command as a build failure. Earlier case results still need their own receipts.

`resume` lists missing cases and unresolved runs. Proof refusal exits `2` without adding a run. Rebuild as directed and retry the original selection with `--supersedes-run <id>`. [Finalize](subcommands.md#resume-and-offline-completion) withdraws wrong-scope links to passed or resolved runs, retaining receipts.

## Local signing

```bash
fmbot-pbt arkts-sign app-unsigned.hap app-signed.hap --bundle com.example.app --udid DEVICE_UDID \
  --sign-profile system
```

`--sign-profile normal` (default) selects `normal`/`hos_normal_app`; `--sign-profile system` selects `system_basic`/`hos_system_app` (legacy `--sign-apl` and `--sign-feature` exit `2`).
In a new shell, set `PBT_OUT_DIR` to the campaign’s `--out` for signing and testing so the signed HAP retains build proof.

Local signing merges requested permissions, existing ACLs, and repeatable `--acl` entries into the SDK debug profile without modifying SUT scripts.

The target device must trust the SDK debug certificate; error `202` indicates a device, certificate, ACL, or system-SDK mismatch.
SDK lookup checks `--sdk`, `local.properties` (`sdk.dir`), `DEVECO_SDK_HOME`, and standard DevEco paths; Java uses `JAVA`, DevEco `jbr`, or `PATH`; with `HDC` unset and no `hdc` on `PATH`, the resolved SDK's `toolchains` hdc is detected and logged.

## Device results

```bash
fmbot-pbt arkts-test --target DEVICE --bundle com.example.app --module entry_test \
  --class DisplayPbt --test-hap current-signed-ohosTest.hap --result-source auto --out pbt-out/device
```

`arkts-test` runs without a model (`--timeout-ms` defaults to `120000` per case; `--run-timeout-ms` defaults to `1800000`).
`auto` accepts complete stdout results or correlated hilog summaries tagged with the run's UUID marker (or verified bundle PID on legacy runners), writing `result.json` and logs under `<out>/device-run/<run-id>/`.

| Exit | Meaning |
|---|---|
| `0` | Complete, consistent terminal counts with positive executed tests and zero failures/errors |
| `1` | Complete terminal counts with at least one failure or error |
| `2` | Missing, conflicting, uncorrelated, empty, or stalled results, or transport/install failure |

Register each `Suite#case` with a string literal once along a synchronous path from `List.test.ets`'s exported `testsuite()`.

### Named results without hilog

Generated isolates install `FmbotCaseReporter.js` automatically. For existing Hypium 1.0.24/1.0.25 suites, copy `FmbotCaseReporter.js` beside `List.test.ets` and call `installFmbotCaseReporter()` inside `testsuite()` before registering suites.

The reporter emits per-case verdicts through `aa test` output (and `case-report.json`), avoiding hilog ring-buffer drops.
A selected pass with missing names exits 2 (`namedCaseGap`). Named cases remain usable for recovery. The command exit is `commandCode ?? code`.

### Automatic missing-case and stall recovery

- `--recover-missing-cases` (with optional `--recover-max-cases N`, default `3`) lets headless `build-run` sequentially run missing named `Suite#case` selectors at close-out when `--hap` and `--test-hap` were recorded.
- `--recover-stalled-run` (paired with `--recover-missing-cases`) authorizes one superseding run when the latest receipt stalled with no failure and an idle target bundle. Three consecutive stalls with no activity beyond runner startup pause unattended launches on that target. Check the device before resuming manually.

### Recovery after test edits

Pass `--case-recovery-recipe recovery.json` alongside `--recover-missing-cases` to authorize one host build-and-sign pass at close-out when a registered suite was edited after its last HAP build:

```json
{
  "command": "bash ./rebuild-and-sign.sh",
  "inputs": ["rebuild-and-sign.sh", "AppScope", "shared/src"]
}
```

The command runs in `--build-dir` with no stdin and writes fresh signed archives to `PBT_CASE_RECOVERY_APP_HAP` and `PBT_CASE_RECOVERY_TEST_HAP` without installing or launching tests itself.
`inputs` lists extra build dependencies to snapshot alongside `src` and module manifests; any further input drift stops close-out without a second rebuild.

### Troubleshooting device results

- **Install errors:** See `install.log`. Rebuilt test HAP? Supply the matching `--hap` if the installed pair cannot be verified. Pair checks stop before registration; installer failures retain a setup receipt. For `9568344` with ACL mismatch, use authorized signing or a provisioned device.
- **Stalls:** Check `<out>/device-run/<run-id>/progress.json`. Raise `--idle-timeout-ms` for silent cases; for an authorized retry, use `--supersedes-run <latest-stalled-run-id>`.
- **Device locks:** Retry once the owner and its `hdc` clients exit and neither `aa` nor the old bundle runs on the target. Locks from older versions still wait 30 minutes.

## Pre-signed archives

```bash
fmbot-pbt build-run --hap app-signed.hap --test-hap test-signed.hap --device-target DEVICE --out pbt-out
fmbot-pbt arkts-test --hap app-signed.hap --test-hap test-signed.hap --target DEVICE --out pbt-out/device
```

Supplying `--hap` or `--test-hap` executes existing signed archives byte-for-byte without building, signing, calling a model, or generating properties (incompatible with `--arkts-mini-hap`).
Pre-signed runs skip SDK discovery; set `HDC` if `hdc` is not on `PATH`.
Exit status is `0`, `1`, or `2` from `<out>/device-run/<run-id>/result.json`; omit archive flags on `build-run` when starting a normal source campaign.
