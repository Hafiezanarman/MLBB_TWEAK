# Changelog

All notable changes to MLBB TWEAK are documented here.

## [1.0.1] – 2026-12-11

### Changed

- Aligned the release version to v1.0.1 (versionCode 10001) across `module.prop`, `update.json`, the installer, WebUI footer, build script and documentation.
- No functional or behavioral changes in this maintenance release.

## [1.0.0] – 2026-12-11

### Added

- Initial release for Magisk, KernelSU and APatch (ARM64, Android 12–17).
- Magisk/KernelSU/APatch update manifest (`update.json`) and automated GitHub release workflow.
- Nine-page dark-purple glass WebUI:
  - Dashboard
  - MLBB Game Profile
  - Performance Engine
  - CPU & GPU Monitor
  - RAM Monitor
  - System Information
  - Optimization Settings
  - Logs & Diagnostics
  - About Developer
- Native KernelSU/APatch `ksu` WebUI bridge via `scripts/api.sh`.
- Magisk `action.sh` status panel, interactive terminal menu and CLI commands.
- Real MLBB detection for `com.mobile.legends` and `com.mobilelegends.mi`:
  - Package and version
  - PID / running state
  - Foreground activity
  - Android GameManager mode and available modes
- Reversible optimization engine:
  - Android GameManager performance mode when supported
  - Conservative `read_ahead_kb` tuning with per-device backups
  - Optional one-shot `am kill-all` background trim (off by default)
- Automatic foreground monitor with 12-second polling and boot recovery.
- Device and capability detection:
  - CPU topology, capacity, governors, clocks
  - GPU model, renderer, governor, clocks
  - Thermal zones
  - Memory, swap, storage, load average
  - Display resolution, refresh rate and density
  - Root solution and version
- Diagnostics report with CPU/GPU/memory/I/O/GameManager/frame-pacing data.
- Log rotation at approximately 1 MB, path `/data/local/tmp/mlbb_tweak.log`.
- Settings persistence in `/data/adb/mlbb_tweak/settings.conf`.
- Build script and GitHub Actions workflow for a flashable ZIP.

### Safety

- No forced CPU/GPU frequencies.
- No voltage, thermal, charging or LMK manipulation.
- No UClamp/EAS/scheduler writes.
- No persistent system properties; `system.prop` contains comments only.
- No extra daemons beyond the single foreground monitor.
- Restore runs on profile exit, disable, boot recovery and uninstall.

### Known limitations

- Magisk’s native manager cannot render module `webroot`; use the Action panel/CLI or a WebUI host such as WebUI X Portable.
- Android GameManager performance mode depends on the game manifest and OEM implementation. Unsupported devices log a skip.
- GPU utilisation is not exposed through a vendor-neutral Android API; only clocks and identity are reported.
- Frame statistics require MLBB to have rendered frames and the ROM to allow `dumpsys gfxinfo` access.
- WebUI and shell scripts target ARM64 Android 12–17; other platforms are rejected by the installer.

---

Designed by **CJ7xGAMING** | Android Gaming Optimization
