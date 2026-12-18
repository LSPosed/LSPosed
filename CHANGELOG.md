# Changelog

All notable public changes to **Official LSPosed Framework (`v2.x`)** are documented in this file.

- **Latest Stable Releases:** [GitHub Releases](https://github.com/LSPosed/LSPosed/releases/latest)
- **Rolling CI Pre-Releases:** [GitHub Releases (`ci-*`)](https://github.com/LSPosed/LSPosed/releases)
- **中文版本：** [更新日志](CHANGELOG.zh.md)

Dates are shown in UTC+8.

---

## v2.2.3 (2026-12-18)

### Added
- Support for Android 18 Beta 2.
- Added a toggle for displaying badge icons on the navigation bar.
- Added a side navigation bar for large screens, with expand and collapse functionality.

### Improved
- A series of visual and interactive improvements.
- MIUI theme switched to HyperOS 4 style.
- Lowered the threshold for consecutive crashes that trigger safe mode in the system interface.
- Optimized hook performance and operational stability.

### Fixed
- Fixed an issue where the Parasite Manager might not open correctly when restored from recent tasks.
- Fixed an issue where the Parasite Manager could be reclaimed by the system and exit unexpectedly when the Manager loses focus.
- Fixed an issue where hot-reloading modules might cause the app to crash.
- Fixed an issue where module descriptions could not be expanded correctly under both themes.
- Fixed an issue where the context menu was empty upon the first long press under the MIUI theme.

## v2.2.2 (2026-11-29)

### Added
- Added support for managing the `dex2oat` wrapper through injection on Android 10 and later.

### Improved
- Sped up batch hook registration.
- Rewrote the ELF symbol parser, making symbol lookups about 1.62× as fast as before.

### Fixed
- Fixed several compatibility issues on Android 17 QPR3.
- Fixed a crash that could occur when opening the manager on some Samsung devices running One UI.
- Fixed an issue that prevented LSPosed from recording logs on some vivo devices.
- Fixed an issue that could prevent the framework from working after a soft reboot.

## v2.2.1 (2026-10-05)

> **Note:** Starting with this update, installation packages use XZ compression to reduce their size. All root implementations released after August 2024 support XZ compression.

### Added
- Restored `riscv64` ABI support.
- Added support for Android 17 QPR3.
- Raised the minimum manager version requirement of KernelSU to 1.0.1.
- Added developer mode and the `lspctl` CLI tool, with support for managing modules, scopes, and more.
- Added a toggle to disable safe mode.
- Added a toggle for the swipe-back gesture.

### Improved
- Significantly optimized call chain performance, with a 27× speedup in hook execution cost.
- Optimized framework startup and module runtime performance, reducing logging overhead.
- Optimized safe mode detection to more accurately identify repeated System UI crashes and reduce false triggers.
- Optimized page transition animations and floating bottom bar interactions, and added support for remembering the expanded state of the side navigation bar.
- Improved file selection compatibility when restoring backups.
- Optimized package compression and updated multilingual copy.
- Improved compatibility with other Dobby-based hooks on the same function.

### Fixed
- Fixed a series of UI issues.
- Fixed framework startup issues on some Honor devices.
- Fixed runtime and module loading issues in some emulators and 32-bit app compatibility environments.
- Fixed issues where modules were loaded repeatedly or module information was not updated promptly in some scenarios.
- Fixed conflicts when some modules coexist, as well as possible failures or crashes during module runtime.
- Fixed long log processing errors and compatibility issues when extracting some packages.
- Fixed failures in widening conversions for some primitive types when writing fields with `XposedHelpers`, including `char` to `int`, `long` to `float`, and similar cases.
- Fixed incomplete results from `getModuleApplicationInfo()`.

## v2.2.0 (2026-08-30)

### Important
- New XSharedPreferences is scheduled for official removal in version 2.3.0. Deprecation warnings have been added to the module page for modules at risk of compatibility issues. The detection logic identifies legacy modules that declare support for `nsp` and contain an XML file readable by others. To eliminate the warning, upgrade to `libxposed`, or set `xposedminversion` to 82 and remove `xposedsharedprefs`.

### Added
- Added support for injecting into HyperOS Runtime apps (requires a Zygisk implementation compatible with the Zygisk Next API).
- Handled the `dex2oat` wrapper via injection on Android 17 and above to prevent mount leaks (requires a Zygisk implementation compatible with the Zygisk Next API).

### Improved
- Improved the stability of module service connections in multi-process apps.
- Optimized the display of compatibility status and error prompts in the Manager.

### Fixed
- Fixed an issue where resource hook XML rewriting had been failing for an extended period.
- Fixed an issue where a status exception might occur after a module hot reload failed.
- Fixed issues with hook chain calls and parameter type conversions.
- Fixed the sorting of the system framework within the module scope.
- Fixed an issue where the safe mode count was not reset after a normal startup.
- Fixed memory leaks related to DEX obfuscation and module services.

## v2.1.1 (2026-07-24)

### Added
- Raised the minimum supported version to Android 9 (API 28).
- Advanced hiding is now supported on Android 12 and above.
- Added an option to clear all selected scope apps at once.

### Improved
- Optimized the System UI detection threshold in safe mode.
- Restored the module count badge in the manager.
- Improved the error report submission process.

### Fixed
- Fixed an issue that could prevent the daemon from starting in some cases.
- Fixed the behavior of the `XposedHelpers.findField` API.
- Fixed service connection incompatibility on Android 17.
- Fixed incorrect popup menu layering on the module details page.
- Fixed Markdown styles being displayed incorrectly on some pages.

## v2.1.0 (2026-06-15)

### Added
- Implemented `libxposed` API 102.
- Adapted for Android 17 QPR1 Beta 4.

### Maintenance
- Postponed the planned deprecation of New XSharedPreferences in version 2.1.0 to 2.2.0. We strongly recommend migrating legacy modules to `libxposed` as soon as possible.

### Improved
- Significantly improved the performance of hooked methods.
- Optimized the logic for invalidating inline hooks.
- Optimized the mount logic of the dex optimizer wrapper.
- Optimized a range of UI experiences.

### Fixed
- Fixed abnormal behavior of `XposedBridge.unhookMethod`.
- Fixed a global detection point.
- Fixed accessibility issues such as TalkBack repeating text and failing to read checked items.

## v2.0.4 (2026-06-02)

### Added
- Provided a high-speed CDN for the module repository. If you dislike ads, please switch to the backup CDN in settings.
- Added SystemUI safe mode.

### Improved
- Enhanced hook compatibility and performance.
- Improved homepage device name recognition.

### Fixed
- Fixed Android 17 QPR1 Beta 3 crash issues.
- Fixed a series of M3E theme-related issues.
- Fixed Markdown WebView reload handling issues.

## v2.0.3 (2026-05-20)

### Major Behavioral Changes
- Legacy modules are no longer allowed to call the `libxposed` API; modules with `targetApiVersion ≥ 102` will not be allowed to call the legacy API; API 101 modules are unaffected.

### New Features
- Introduced a Material 3 Expressive style manager.
- Enhanced theme-related settings to support dynamic color schemes and dark mode, and improved the display of cards, menus, bottom navigation, and dialogs.

### Improvements
- Improved log display and error logging; the parsed view now correctly displays excessively long error stacks without fragmentation.
- Attempted to improve hook performance.

### Fixes
- Fixed an issue where scope recommendations were displayed incorrectly in some legacy modules.
- Fixed several issues with `libxposed` API implementations.

### Removals
- Removed the old MD3 manager.
- Removed support for the 32-bit x86 architecture.

## v2.0.2 (2026-04-23)

### Added
- Enabled dynamic blur based on device state (e.g. power saving mode, performance class).
- Added collapsing for long module descriptions.
- Added a tapjacking mitigation toggle and hint.
- Hid the "install to other user" option when the module is already installed.

### Improved
- Reduced per-method callback count to limit crash propagation caused by faulty modules.
- Ensured the Xposed service is re-delivered after module updates.
- Sent the binder to the daemon earlier during system boot to reduce initialization race conditions.
- Removed the need to force stop when switching manager.
- Updated LSPlant to fix various injection and hooking issues.
- Updated MIUIX to address known issues.
- Optimized memory usage during manager startup and repository loading for low-RAM devices.
- Delivered the Xposed service immediately after a module is installed, without waiting for an update notification.

### Fixed
- Fixed incorrect "install to user" behavior in the new manager.
- Fixed module configuration not being removed on uninstall.
- Fixed rare cases where hooks were not updated after a module upgrade (for example, when force-stopping the target app immediately after the update).
- Fixed native API loading timing for the new API.
- Fixed excessive memory usage during manager startup and repository loading.
- Fixed search results being obscured by the bottom bar (window inset handling).
- Fixed edge-to-edge layout issues in the new manager.
- Fixed crashes in `invokeSpecial` when decoding the backup method and when `invokeOriginalMethod` is given an unhooked constructor.

## v2.0.1 (2026-03-31)

Major changes since `v1.9.2`:

### Added
- Added support for Android 8.1 through Android 17 Beta 3.
- Added full support for `libxposed` API 101.
- Added a new MIUIX-based Manager and enabled it by default.
- Added per-app restore inline hooks support.
- Added API call protection for `libxposed`-related classes.
- Added safe mode.
- Added `action.sh` support, including opening the Manager from `action.sh`.
- Refactored the `dex2oat` wrapper, with support for recompiling the system framework on Android 12+.
- Added 16K page size support.
- Added support for injecting processes that use a custom system resolver.
- Added support for resetting scope request settings.
- Added support for forwarding logs to the daemon process.

### Improved
- Significantly improved hiding for injected apps.
- Adapted to reflection restrictions and system behavior changes on newer Android versions.
- Improved package and module parsing logic.
- Improved communication between the manager and the service, with faster startup.
- Improved compatibility for `LoadedApk` handling, class initializer hooks, and native hooks.
- Improved `system_server` initialization, binder delivery, async retries, and recovery after restarts.
- Improved logging with rich context information such as UID and PID.
- Improved multi-user support.
- Module enablement state and new API scope request block state are now tracked per user. Removed the legacy prompt that warned modules would be disabled when no scope was selected.

### Fixed
- Fixed scope backup and restore.
- Fixed compatibility issues with some apps that bundle their own LSPlant.
- Fixed `XSharedPreferences` initialization, directory permission, and missing-directory issues, and restored the `XSharedPreferences` file watcher and `registerOnSharedPreferenceChangeListener` API.
- Fixed `libxposed-service` failing to bind the Xposed Service on HyperOS after a module was force-stopped 4 times consecutively.
- Fixed static scopes not taking effect.
- Fixed various hook-related crashes and stability issues.
- Fixed several memory leak issues.
- Fixed various UI issues including dynamic color, browser launch, search, and icon display.
- Fixed multiple compatibility issues on some OEM ROMs.
- Fixed multi-user issues, stale config after uninstall, and restore inconsistencies.
- Fixed state recovery after `system_server` restarts.
- Fixed directory permission errors and config migration issues.
- Fixed several issues in log parsing and packaging.
- Fixed cases where `RemoteFile` could become unreadable after reboot.

### Removed
- Removed desktop shortcuts; the Manager can now be opened via notification, dialer code, or `action.sh`.
- Removed Riru support.
- Removed support for `libxposed` API version 100.

### Major Behavioral Changes
- Modules based on `libxposed` API 100 are no longer supported. Modules based on the rovo89 Xposed API are not affected.
- Some modules hardcode stack depth when inspecting the call stack, such as AnyWebView. In chain-of-responsibility mode, the call stack becomes deeper and may exceed the range expected by those modules, which can cause functionality issues. This is a module issue; please report it to the module author.
- Some modules attempt to detect the framework implementation through unsupported methods such as call stack inspection, such as XChat. This may conflict with the framework and cause functionality issues. This is a module issue; please report it to the module author.

## v2.0.0 (2026-03-17)

- **Major Architecture & UI Overhaul:** Introduced the new Jetpack Compose LSPosed Manager (MD3 and Miuix) as the default manager.
- **Modern Xposed API (`libxposed`):** Implemented updated `libxposed` API specifications, improved `HookBridge` invocation stability, and expanded Android 15 / 16 / 17 compatibility.
- **Android 17 Runtime Support:** Addressed Android 17+ reflection restrictions and updated system server notification channel handling.

---

## v1.9.2 and Earlier (Archived Open-Source Era)

Historical releases up to `v1.9.2` (supporting Android 8.1 – Android 14) remain archived on the [`archive/master`](https://github.com/LSPosed/LSPosed/tree/archive/master) branch and historical release tags.
