# LSPosed Framework

[![API](https://img.shields.io/badge/API-102-green)](https://github.com/libxposed/api)
[![Latest Release](https://img.shields.io/github/v/release/LSPosed/LSPosed?color=orange&label=Download)](https://github.com/LSPosed/LSPosed/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/LSPosed/LSPosed/total?color=yellow&label=Downloads)](https://github.com/LSPosed/LSPosed/releases)
[![Telegram](https://img.shields.io/badge/Follow-Telegram-blue.svg?logo=telegram)](https://t.me/LSPosed)
[![QQ Channel](https://img.shields.io/badge/Join-QQ%E9%A2%91%E9%81%93-red?logo=tencent-qq&logoColor=red)](https://qun.qq.com/qqweb/qunpro/share?_wv=3&_wwv=128&inviteCode=Xz9dJ&from=246610&biz=ka)

A Zygisk module providing an ART hooking framework powered by [LSPlant](https://github.com/LSPosed/LSPlant). LSPosed supports both the legacy Xposed API and the Modern Xposed API (`libxposed` API 102), and is actively maintained in the `v2.x` series for Android 9 through Android 18.

> Xposed is a framework for modules that can change the behavior of the system and apps in memory without modifying APKs. Modules work across app versions and ROMs, multiple modules can target the same app, and disabling a module restores the original behavior after a reboot.

## Compatibility

| | Supported |
| --- | --- |
| **Android** | Android 9 – 18 Beta 1 (API 28–38) |
| **Root** | Magisk, KernelSU, or APatch (with Zygisk enabled) |
| **ABIs** | `arm64-v8a`, `armeabi-v7a`, `x86_64`, `riscv64` |
| **Module APIs** | Modern Xposed API (`libxposed` API 102) and legacy Xposed API |

## Download

Official builds are distributed only through:

- **Stable releases:** [GitHub Releases](https://github.com/LSPosed/LSPosed/releases/latest) or [lsposed.zip](https://lsposed.zip)
- **CI pre-releases:** [GitHub Releases (`ci-*` pre-release)](https://github.com/LSPosed/LSPosed/releases) (automated builds for testing)
- **CI historical builds:** [@LSPosedArchives](https://t.me/LSPosedArchives)

Use `LSPosed-v*-release.zip` for daily use. Only install `LSPosed-v*-release-log.zip` when collecting verbose logs for a bug report.

## Install

1. Install Magisk, KernelSU, or APatch and make sure a Zygisk implementation is enabled.
2. Download `LSPosed-v*-release.zip` from an official source above.
3. Flash the ZIP module in your root manager.
4. Reboot.
5. Open LSPosed Manager from the notification (or module action) and enable modules for your target apps. Have fun :)

## Command Line (`lspctl`)

The CLI program is located at `/data/adb/modules/zygisk_lsposed/lspctl`. On KernelSU and APatch, `lspctl` is added to the root shell's `PATH`. Run `lspctl --help` to see available commands, or pass `--json` for machine-readable output.

`lspctl` is an interactive debugging tool for humans and AI agents working from a computer, not a stable control protocol. Its commands, options, output, exit codes, and daemon communication protocol may change without notice. Do not build apps or unattended integrations against it.

Every command requires UID 0. Developer commands additionally require Developer Mode to be enabled in LSPosed Manager settings and must be run from an ADB root shell; this is a deliberate barrier against rooted Xposed apps inspecting or modifying module state via the CLI, not an absolute security boundary against arbitrary root code.

## For Developers

Modules written for the original Xposed Framework work on LSPosed, and new modules should target the Modern Xposed API (`libxposed` API 102) from the [libxposed](https://github.com/libxposed) organization:

- [libxposed/api](https://github.com/libxposed/api) & [API Reference](https://libxposed.github.io/api/) — Modern Xposed API (`io.github.libxposed:api`)
- [libxposed/service](https://github.com/libxposed/service) — framework service interface (`io.github.libxposed:service`)
- [libxposed/example](https://github.com/libxposed/example) — sample module using the Modern Xposed API
- [LSPosed Module Repository](https://github.com/Xposed-Modules-Repo) — submit modules to make them downloadable in LSPosed Manager
- [Changelog](CHANGELOG.md) / [更新日志](CHANGELOG.zh.md) — `v2.x` release history
- [Translations](https://github.com/LSPosed/LSPosed_translations) — contribute manager localizations

## About This Repository

LSPosed did not end at `v1.9.2`. Active development continues in the `v2.x` series, with this `docs` branch hosting documentation, issue tracking, and official prebuilt releases. Starting with `v2.x`, aside from rovo89's original Xposed code and code authorized by its respective authors, all other prior contributor code has undergone an AI clean-room rewrite and audit, and the core is maintained in a private repository. The historical `v1.9.2` open-source tree remains archived on the [`archive/master`](https://github.com/LSPosed/LSPosed/tree/archive/master) branch under GPLv3 (see [NOTICE](NOTICE)).

Core ecosystem repositories remain open source and actively maintained, including [LSPlant](https://github.com/LSPosed/LSPlant), [libxposed](https://github.com/libxposed), [Xposed-Modules-Repo](https://github.com/Xposed-Modules-Repo), and [LSPosed_translations](https://github.com/LSPosed/LSPosed_translations). Third-party forks and unofficial mirror websites are independent projects unaffiliated with LSPosed.

## Telemetry

During installation only, LSPosed sends a one-time report with basic device and platform information (Android SDK version, preview/codename, and CPU ABI) to help prioritize compatibility. **LSPosed core and daemon never access the network at runtime.** To opt out of install-time telemetry, create `/data/adb/lspd/skip_telemetry` before installing.

## FAQ

### Is official LSPosed still maintained?
Yes. Official LSPosed is actively maintained in the `v2.x` series, with stable releases and automated CI pre-releases published on [GitHub Releases](https://github.com/LSPosed/LSPosed/releases), [lsposed.zip](https://lsposed.zip), and [@LSPosed](https://t.me/LSPosed).

### Does it work with KernelSU and APatch?
Yes. Install and enable a compatible Zygisk implementation first, then flash the official LSPosed ZIP module as usual.

### Why is the `docs` branch documentation and releases only?
Starting with `v2.x`, aside from rovo89's original Xposed code and explicitly authorized code, other prior contributor code has been replaced through an AI clean-room rewrite and audit. The framework core is now developed privately and distributed here as signed prebuilt packages, while historical `v1.9.2` code stays archived on `archive/master` and libraries like [LSPlant](https://github.com/LSPosed/LSPlant) and [libxposed](https://github.com/libxposed) remain open source.

## Credits

- [XposedBridge](https://github.com/rovo89/XposedBridge): the OG Xposed framework APIs
- [Dobby](https://github.com/jmpews/Dobby): used for inline hooking
- [LSPlant](https://github.com/LSPosed/LSPlant): the core ART hooking framework
- [EdXposed](https://github.com/ElderDrivers/EdXposed): listed for historical record only — LSPosed was originally forked from EdXposed, but all code lineage has since been removed through the clean-room rewrite
