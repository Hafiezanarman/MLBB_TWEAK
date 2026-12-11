# MLBB TWEAK

**MLBB TWEAK – Engineered for Gaming**  
A safe, reversible Mobile Legends: Bang Bang optimization module with a dark-purple glass WebUI and real device telemetry.

Designed by **CJ7xGAMING** · Android Gaming Optimization

---

## What this is

MLBB TWEAK is a Magisk / KernelSU / APatch module for **ARM64 Android 12–17** devices. It detects the installed Mobile Legends package, exposes real CPU/GPU/RAM/thermal telemetry, and applies a small set of documented, reversible optimizations while the game is in the foreground.

It is built around one rule: **if the device cannot verify it, the module does not fake it**. There are no invented FPS counters, no synthetic “boost” scores, no forced clock locks, no voltage changes and no thermal bypasses.

Supported packages:

- `com.mobile.legends`
- `com.mobilelegends.mi`

## Highlights

- **Nine-page WebUI** with the required dark-purple glass design: Dashboard, MLBB Game Profile, Performance Engine, CPU & GPU Monitor, RAM Monitor, System Information, Optimization Settings, Logs & Diagnostics, About Developer.
- **Real detection** of the game package, version, foreground activity, PID and Android GameManager mode.
- **Reversible profile engine**: every written value is backed up first and restored on profile exit, module disable, boot recovery and uninstall.
- **Automatic detection** using one lightweight foreground monitor (12-second interval, 60-second backoff when MLBB is absent).
- **Logs and diagnostics** at `/data/local/tmp/mlbb_tweak.log`, including CPU, GPU, memory, I/O, thermal, GameManager and frame-pacing data where the ROM exposes it.
- **Root-manager aware**: native WebUI on KernelSU and APatch; honest terminal/Action fallback on Magisk, which has no native module WebUI.

## Compatibility

| Root solution | WebUI | Control surface |
| --- | --- | --- |
| **KernelSU** | Native `webroot` WebUI | Full nine-page WebUI |
| **APatch** | Native `webroot` WebUI (KernelSU-compatible bridge) | Full nine-page WebUI |
| **Magisk** | Opened through the standalone **KsuWebUI** host | Module **Action** button or `action.sh`; full nine-page WebUI in KsuWebUI, plus `scripts/api.sh` |

- **Architecture:** ARM64 (`arm64` / `aarch64`) only.
- **Android:** 12 through 17 (API 31–37).
- **Root:** Magisk, KernelSU or APatch with module support.
- **Game:** one of the two MLBB package IDs above.

OEM implementations of Android GameManager vary. The module reads `cmd game list-modes <package>` and only requests performance mode when the ROM explicitly lists it. If it is unsupported, the action is logged as skipped instead of pretending to work.

## What the module actually changes

| Feature | Real action | Backup / restore |
| --- | --- | --- |
| Android GameManager | `cmd game mode performance <pkg>` when supported | Previous mode stored in `backup/game_mode.prev`; restored on exit |
| Block I/O | Raises `read_ahead_kb` to `1024` on writable, non-rotational queues | Original value per device stored in `backup/read_ahead.<dev>` |
| Background trim | Optional one-shot `am kill-all`; **off by default** | No persistent change; apps may restart |
| Foreground detection | `dumpsys activity` / `dumpsys window` plus `pidof` | None needed |
| Monitoring | `/proc/stat`, `/proc/meminfo`, cpufreq, thermal zones, GPU sysfs | Read-only |
| Diagnostics | `dumpsys gfxinfo`, GameManager, I/O and capability audit | Read-only |

### Deliberately not included

- Forced CPU/GPU minimum or maximum frequencies
- Voltage, thermal, charging or scheduler manipulation
- LMK, UClamp, EAS or `sched_features` writes
- Placebo `debug.hwui.*`, `dalvik.*` or vendor “turbo” properties
- “FPS unlocker” claims or fabricated performance scores
- Extra resident daemons beyond the single foreground monitor

The shipped `system.prop` intentionally contains no active properties.

## Safety model

1. **Read before write.** A node is only changed after its current value is read successfully.
2. **Back up first.** The original value is written to `/data/adb/mlbb_tweak/backup` before any change.
3. **Restore on every exit path.** Profile off, game exit, module disable, boot recovery and uninstall all call the restore engine.
4. **Refuse unsafe targets.** Rotational, virtual (`loop`, `ram`, `zram`, `dm-*`) and read-only queues are skipped.
5. **No boot-time tuning.** `post-fs-data.sh` only prepares paths. All optimization happens after boot completes.
6. **No hidden state.** Dashboard, logs and diagnostics show what was applied or skipped.

## Installation

See **[INSTALL.md](INSTALL.md)** for full instructions.

Quick version:

1. Download `MLBB_TWEAK-v1.0.3.zip`.
2. Install it from your root manager’s module installer.
3. Reboot.
4. KernelSU/APatch: open the module card → **Open WebUI**.  
   Magisk: tap the module’s **Action** button. It prints the status and opens the WebUI in **KsuWebUI**, or prints the CLI if no host is installed.
5. Make sure **Module**, **MLBB profile** and **Automatic detection** are enabled.
6. Launch MLBB; the profile is applied when the game becomes foreground and restored when it leaves.

> Magisk’s native manager cannot render a module `webroot`. This module does not pretend otherwise: the **Action** button launches the installed KsuWebUI host (`io.github.a13e300.ksuwebui`) with this module’s page. Install KsuWebUI from its release page if the Action button reports that no host is present.

## Using the WebUI

| Page | Purpose |
| --- | --- |
| **Dashboard** | Live CPU/GPU/RAM/thermal overview, profile status, quick actions |
| **MLBB Game Profile** | Package, version, foreground, PID, GameManager mode, apply/restore, auto detection |
| **Performance Engine** | Engine state, GameManager support, I/O read-ahead table, trim and diagnostics |
| **CPU & GPU Monitor** | Total and per-core load, clocks, governor, thermal zone, GPU nodes, history chart |
| **RAM Monitor** | MemAvailable/used, swap, storage, load average, process count, memory history |
| **System Information** | Device, kernel, root, CPU topology, GPU, display, capabilities, runtime paths |
| **Optimization Settings** | Master switches, engine switches, detected capabilities, reset defaults |
| **Logs & Diagnostics** | Live log, line count, auto-refresh, full device report |
| **About Developer** | Version, compatibility, design principles, credits |

All controls call `scripts/api.sh` through the native `ksu` bridge. If the bridge is missing, the UI says so and disables actions instead of returning fake success.

### CLI / Action fallback

```sh
su -c sh /data/adb/modules/mlbb_tweak/action.sh status
su -c sh /data/adb/modules/mlbb_tweak/action.sh apply
su -c sh /data/adb/modules/mlbb_tweak/action.sh restore
su -c sh /data/adb/modules/mlbb_tweak/action.sh webui
su -c sh /data/adb/modules/mlbb_tweak/action.sh webview
su -c sh /data/adb/modules/mlbb_tweak/action.sh diagnose
su -c sh /data/adb/modules/mlbb_tweak/action.sh clear
su -c sh /data/adb/modules/mlbb_tweak/action.sh on
su -c sh /data/adb/modules/mlbb_tweak/action.sh off
```

Running `action.sh` with no arguments prints the status, then opens the WebUI when a host is installed. It never waits for input, so Magisk’s Action button always returns. The interactive menu is opt-in: run `action.sh menu` from a real terminal.

If the WebUI opens and then disappears by itself, the ROM’s system WebView is the cause, not the module. Check the provider and optionally switch it to Google WebView (reversible):

```sh
su -c sh /data/adb/modules/mlbb_tweak/action.sh webview
su -c sh /data/adb/modules/mlbb_tweak/action.sh webview fix
```

The JSON backend can also be used directly:

```sh
su -c sh /data/adb/modules/mlbb_tweak/scripts/api.sh dashboard
su -c sh /data/adb/modules/mlbb_tweak/scripts/api.sh settings
su -c sh /data/adb/modules/mlbb_tweak/scripts/api.sh action profile_apply
```

## Configuration

Defaults live in `config/settings.conf`. The live copy is `/data/adb/mlbb_tweak/settings.conf`, so settings survive module updates and can be reset independently.

| Key | Default | Meaning |
| --- | --- | --- |
| `MODULE_ENABLED` | `1` | Master engine switch |
| `PROFILE_ENABLED` | `1` | Allow the MLBB profile |
| `AUTO_DETECT` | `1` | Apply/restore from foreground state |
| `GAME_MODE_ENABLED` | `1` | Request Android GameManager performance mode if offered |
| `IO_OPTIMIZATION` | `1` | Conservative read-ahead tuning with backup |
| `BACKGROUND_OPTIMIZATION` | `0` | Optional one-shot `am kill-all` when MLBB starts |

Use the WebUI switches, or edit the runtime file and restart the monitor. Do not edit the module’s default file to change live behavior unless you intend to reset defaults.

## Logs and diagnostics

- Log: `/data/local/tmp/mlbb_tweak.log` (rotated at approximately 1 MB).
- Runtime state: `/data/adb/mlbb_tweak/`.
- Backups: `/data/adb/mlbb_tweak/backup/`.
- Session state: `/data/adb/mlbb_tweak/state/`.

The log contains device model, Android/kernel version, package state, telemetry values and every apply/skip/restore decision. It does **not** collect accounts, gameplay data, contacts, location or files.

## Build from source

Requirements: POSIX shell, `zip`, and optionally Node.js and ShellCheck for validation.

```sh
git clone <your-repository>
cd MLBB_TWEAK
chmod +x build.sh
./build.sh
```

The flashable ZIP is written to the project’s parent directory as `MLBB_TWEAK-v1.0.3.zip` by default:

```sh
./build.sh /path/to/output.zip
```

The build validates script syntax, checks the WebUI JavaScript, verifies required files and the update manifest, stages a clean tree and tests the ZIP. A GitHub Actions workflow is included in `.github/workflows/build.yml`.

## Update notifications

The installed module declares its update manifest in `module.prop`:

```text
updateJson=https://raw.githubusercontent.com/Hafiezanarman/MLBB_TWEAK/main/update.json
```

Magisk (and compatible KernelSU/APatch managers) reads this manifest to show a newer version. `update.json` points at the matching GitHub Release asset:

```text
https://github.com/Hafiezanarman/MLBB_TWEAK/releases/download/v1.0.3/MLBB_TWEAK-v1.0.3.zip
```

Publishing a new version:

1. Bump `version` and `versionCode` in `module.prop`.
2. Update `version`, `versionCode`, `zipUrl` and `changelog` in `update.json`.
3. Add the release notes to `CHANGELOG.md`.
4. Commit and push to `main`.
5. Tag and push the same version: `git tag v1.0.3 && git push origin v1.0.3`.

The `Release` workflow checks that the tag matches `module.prop`, builds the ZIP, and attaches it to the GitHub Release. A release asset must exist at the `zipUrl` before users can download it; update checks also require the repository and raw manifest to be public.

## Project layout

```text
MLBB_TWEAK/
├── module.prop
├── update.json
├── customize.sh
├── post-fs-data.sh
├── service.sh
├── uninstall.sh
├── action.sh
├── system.prop
├── config/
│   └── settings.conf
├── scripts/
│   ├── common.sh
│   ├── logger.sh
│   ├── detect_device.sh
│   ├── detect_mlbb.sh
│   ├── gaming_engine.sh
│   ├── monitor.sh
│   ├── restore.sh
│   └── api.sh
├── webroot/
│   ├── index.html
│   ├── dashboard.html
│   ├── style.css
│   ├── app.js
│   └── assets/logo.png, logo-mark.png, banner.png
├── META-INF/com/google/android/
│   ├── update-binary
│   └── updater-script
├── README.md
├── INSTALL.md
├── UNINSTALL.md
├── CHANGELOG.md
├── LICENSE
├── build.sh
└── .github/workflows/
    ├── build.yml
    └── release.yml
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| WebUI is blank on Magisk | Magisk cannot render module `webroot`. Tap **Action** or run `action.sh webui`; it opens the page in KsuWebUI. |
| Action says “No WebUI host found” | Install KsuWebUI (`io.github.a13e300.ksuwebui`), then tap **Action** again. |
| WebUI opens then closes by itself | Android 17 ROMs with the AOSP `com.android.webview` can crash the WebView window on exit. Run `action.sh webview fix` to switch to Google WebView, or update Android System WebView. |
| “No root bridge” in WebUI | Open the module from the root manager module card or the KsuWebUI host, not from a normal browser. |
| Profile never applies | MLBB package installed? Module, profile and auto-detect enabled? Monitor running? Check logs. |
| GameManager unsupported | The ROM/game does not list performance mode. The module logs a skip and makes no change. |
| High memory usage | Android uses free RAM as cache. Check MemAvailable, not raw used percentage. |
| Action shows status but no menu | By design: Magisk’s Action button has no interactive stdin. Run `action.sh menu` from a real terminal, or use the `status/apply/restore` commands above. |

See **[UNINSTALL.md](UNINSTALL.md)** for recovery and clean removal.

## Developer

**CJ7xGAMING**  
*MLBB TWEAK – Engineered for Gaming*  
Designed by CJ7xGAMING | Android Gaming Optimization  
YouTube: [@CJ7xGAM1NG](https://www.youtube.com/@CJ7xGAM1NG)

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).

The Magisk module installer stub in `META-INF/com/google/android/update-binary` follows the Magisk module template and remains subject to its upstream license.

MLBB TWEAK is not affiliated with Moonton or Mobile Legends: Bang Bang. Use at your own risk; keep a working recovery and a recent backup.
