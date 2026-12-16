# Changelog

All notable public changes to **Official LSPosed Framework (`v2.x`)** are documented in this file.

- **Latest Stable Releases:** [GitHub Releases](https://github.com/LSPosed/LSPosed/releases/latest)
- **Rolling CI Pre-Releases:** [CI Pre-Release (`ci`)](https://github.com/LSPosed/LSPosed/releases/tag/ci)

---

## v2.2.2 (2026-11-29)

- **Android 17 QPR3 Compatibility:** Adapted to 32-bit `ArtMethod*` layout and `TypedValue` handling changes on Android 17 QPR3.
- **Hooking & Stability:** Enabled parallel hook registration, improved ELF image loading error handling, fixed `system_server` receiver and boot races across soft restarts, and fixed remaining `XResources` edge cases.
- **Manager & Localizations:** Fixed parasitic `MainActivity` null task icon and completed multi-locale translation proofreading and coverage updates.

## v2.2.1 (2026-10-04)

- **Architecture & Toolchain:** Added Android `riscv64` (`RV64`) support and upgraded to Android NDK r30 with flexible 16 KB page size support.
- **Module Runtime:** Fixed native library loading on `tango32` translator, fixed x86_64 bitness issues, prevented duplicated module DEX loading, and improved `UnsafeUtils` primitive widening conversions.
- **Safe Mode & Packaging:** Added option to disable safe mode, refined SystemUI crash detection, migrated packaging to XZip, and prepared daemon AOT artifacts before startup.
- **CLI & Debugging:** Added `lspctl hook-debug` commands (`enable`, `disable`, `dump`) and required developer mode for privileged CLI subcommands.

## v2.2.0 (2026-08-30)

- **Android 17.2 & OEM Compatibility:** Fixed crash on Android 17.2 Beta 2 and added HyperOS Runtime compatibility.
- **Resource Hooking:** Refactored resource hooking and XML reference rewriting, including fixes for legacy resource replacement caching.
- **Modern Xposed API & Hot Reload:** Improved module hot-reload lifecycle, generation retirement, remote preference atomic diffs and subscriptions, and reflection primitive widening in invokers.
- **Manager & Utilities:** Added log filtering and search, emulated soft reboot support, and improved scope screen synchronization with the backend.

## v2.1.1 (2026-07-19)

- **Manager:** Redesigned bug report flow with log attachment, added deselect-all action to module scope menus, and improved Markdown rendering in repository details.
- **Compatibility & Stability:** Updated `IServiceConnection.connected()` handling for Android 17, improved JIT-cache entry point handling on Android 12, and increased daemon socket retry window.

## v2.1.0 (2026-06-14)

- **Minimum Android Version:** Raised minimum supported Android version to **Android 9 (API 28)** (dropped Android 8.1).
- **Hooking & Runtime:** Cleared stale native entry points properly, refactored JNI global reference management, and improved system server / SystemUI safe-mode thresholds.

## v2.0.1 – v2.0.4 (2026-03-31 – 2026-06-01)

- **Manager & Multi-User:** Improved backup/restore with `userId` support, deep-link handling, log parsing, and UI polish across MD3 and Miuix styles.
- **Stability:** Fixed module APK parsing/validation edge cases and updated official update metadata endpoints.

## v2.0.0 (2026-03-17)

- **Major Architecture & UI Overhaul:** Introduced the new Jetpack Compose LSPosed Manager (MD3 and Miuix) as the default manager.
- **Modern Xposed API (`libxposed`):** Implemented updated `libxposed` API specifications, improved `HookBridge` invocation stability, and expanded Android 15 / 16 / 17 compatibility.
- **Android 17 Runtime Support:** Addressed Android 17+ reflection restrictions and updated system server notification channel handling.

---

## v1.9.2 and Earlier (Archived Open-Source Era)

Historical releases up to `v1.9.2` (supporting Android 8.1 – Android 14) remain archived on the [`archive/master`](https://github.com/LSPosed/LSPosed/tree/archive/master) branch and historical release tags.
