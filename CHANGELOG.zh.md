# 更新日志

**Official LSPosed Framework（`v2.x`）** 的所有重要公开变更均记录于本文件。

- **最新稳定版：** [GitHub Releases](https://github.com/LSPosed/LSPosed/releases/latest)
- **滚动 CI 预发布版：** [CI Pre-Release（`ci`）](https://github.com/LSPosed/LSPosed/releases/tag/ci)
- **发布公告：** [Telegram @LSPosed](https://t.me/LSPosed)
- **English Version:** [CHANGELOG.md](CHANGELOG.md)

`v2.0.1` 及之后的更新日志同步自官方 Telegram 频道，每个版本均附有公告链接。日期采用 Telegram 公告发布时间对应的 UTC+8 日期。

---

## v2.2.2 (2026-11-29)

*来源：[Telegram 发布消息 #334](https://t.me/LSPosed/334)*

### 新增
- 支持在 Android 10 及以上版本通过注入处理 `dex2oat` 包装器

### 改进
- 加快钩子批量注册速度
- 重写 ELF 符号解析器，符号查找速度约为原来的 1.62 倍

### 修复
- 修复 Android 17 QPR3 上的若干兼容性问题
- 修复管理器在部分三星 One UI 设备上启动时可能崩溃的问题
- 修复部分 vivo 设备无法记录日志的问题
- 修复框架在软重启后可能无法正常工作的问题

## v2.2.1 (2026-10-05)

*来源：[Telegram 发布消息 #330](https://t.me/LSPosed/330)*

> **提示：** 从本次更新开始，安装包使用 XZ 压缩以减小体积，2024 年 8 月后的所有 root 实现均已支持 XZ 压缩方式。

### 新增
- 恢复提供 `riscv64` ABI 支持
- 支持 Android 17 QPR3
- 提升 KernelSU 最低管理器版本要求到 1.0.1
- 新增开发者模式与命令行工具 `lspctl`，支持管理模块及作用域等功能
- 新增禁用安全模式的选项
- 新增横移返回手势开关

### 改进
- 大幅优化调用链性能，钩子执行速度提升约 27 倍
- 优化框架启动和模块运行性能，降低日志记录开销
- 优化安全模式判定，更准确地识别系统界面反复崩溃，减少误触发
- 优化页面切换动画与悬浮底栏交互，支持记忆侧边导航栏的展开状态
- 改善恢复备份时的文件选择兼容性
- 优化安装包压缩，更新多语言文案

### 修复
- 修复一系列 UI 问题
- 修复部分荣耀设备上的框架启动问题
- 修复部分模拟器及 32 位应用兼容环境中的运行和模块加载问题
- 修复部分场景下模块重复加载、模块信息更新不及时的问题
- 修复部分模块共存时的冲突，以及模块运行过程中可能出现的失效或崩溃
- 修复长日志处理异常和部分安装包解压兼容性问题
- 修复 `XposedHelpers` 字段写入时部分基本类型拓宽转换失败的问题，包括 `char` 转 `int`、`long` 转 `float` 等

## v2.2.0 (2026-08-30)

*来源：[Telegram 发布消息 #324](https://t.me/LSPosed/324)*

### 重要
- New XSharedPreferences 计划于 2.3.0 正式移除，模块页面已为有兼容风险的模块加入废弃警告。判断逻辑为 legacy 模块声明支持 `nsp` 并存在 `others` 可读的 XML 文件。升级到 `libxposed` 或将 `xposedminversion` 设置为 82 并删除 `xposedsharedprefs` 以移除警告。

### 新增
- 支持注入 HyperOS Runtime 应用（需要兼容 Zygisk Next API 的 Zygisk 实现）
- 在 Android 17 及以上以注入方式处理 `dex2oat` 包装器，避免挂载泄漏（需要兼容 Zygisk Next API 的 Zygisk 实现）

### 改进
- 提升多进程应用中模块服务连接的稳定性
- 优化管理器中的兼容性状态展示与异常提示

### 修复
- 修复资源 Hook XML 重写长期失效的问题
- 修复模块热重载失败后可能产生状态异常的问题
- 修复 Hook 链调用及参数类型转换问题
- 修复系统框架在模块作用域中的排序
- 修复安全模式计数未在正常启动后重置的问题
- 修复 Dex 混淆及模块服务相关的内存泄漏

## v2.1.1 (2026-07-24)

*来源：[Telegram 发布消息 #321](https://t.me/LSPosed/321)*

### 新增
- 最低支持版本提升至 Android 9（API 28）
- 高级隐藏功能现可支持 Android 12 及以上
- 允许一键清空已选作用域

### 改进
- 优化安全模式对 System UI 的检测阈值
- 恢复管理器中的模块数量徽标
- 改进错误报告发送流程

### 修复
- 修复部分情况下无法启动守护进程的问题
- 修复 `XposedHelpers.findField` API 行为
- 修复 Android 17 下服务连接接口不兼容的问题
- 修复模块详情页弹出菜单显示层级异常的问题
- 修复 Markdown 样式在部分页面中显示异常的问题

## v2.1.0 (2026-06-15)

*来源：[Telegram 发布消息 #318](https://t.me/LSPosed/318)*

### 新增
- 实现 `libxposed` API 102
- 适配 Android 17 QPR1 Beta 4

### 维护
- 原计划 2.1.0 废弃 New XSharedPreferences 推迟到 2.2.0，强烈建议 legacy 模块尽快迁移到 `libxposed`

### 改进
- 大幅提升被 hook 方法的性能
- 优化还原内联钩子逻辑
- 优化 dex 优化器包装的挂载逻辑
- 优化一系列的 UI 体验

### 修复
- 修复 `XposedBridge.unhookMethod` 行为异常
- 修复了一个全局检测点
- 修复 TalkBack 重复朗读、未朗读勾选状态等无障碍问题

## v2.0.4 (2026-06-02)

*来源：[Telegram 发布消息 #317](https://t.me/LSPosed/317)*

### 新增
- 提供模块仓库高速 CDN，若不喜欢广告请在设置切换备用 CDN
- 新增 SystemUI 安全模式

### 改进
- 提升 hook 兼容性和性能
- 增强首页设备名称识别

### 修复
- 修复 Android 17 QPR1 Beta 3 崩溃问题
- 修复一系列 M3E 主题相关问题
- 修复 Markdown WebView 重载处理问题

## v2.0.3 (2026-05-20)

*来源：[Telegram 发布消息 #314](https://t.me/LSPosed/314)*

### 重大行为变更
- Legacy 模块不再允许调用 `libxposed` API；`targetApiVersion ≥ 102` 的模块不再允许调用 Legacy API，API 101 模块不受影响

### 新增
- 引入 Material 3 Expressive 风格管理器
- 完善主题相关设置，支持动态配色和深色模式，改进卡片、菜单、底部导航和对话框的显示效果

### 改进
- 改进日志显示和错误记录，现在解析视图能够正确显示超长错误栈而不被分片
- 尝试改进 hook 性能

### 修复
- 修复部分旧模块作用域推荐显示错误的问题
- 修复一些 `libxposed` API 实现问题

### 移除
- 移除旧的 MD3 管理器
- 移除 32 位 x86 架构支持

## v2.0.2 (2026-04-23)

*来源：[Telegram 发布消息 #311](https://t.me/LSPosed/311)*

### 新增
- 新管理器根据设备状态（如省电模式、性能等级）动态决定是否启用模糊效果
- 新管理器支持折叠过长的模块描述
- 新增点按劫持（tapjacking）缓解开关及提示
- 当模块已安装时，新管理器隐藏“安装到其他用户”的选项

### 改进
- 减少每个方法的最大回调数量，降低异常模块导致的系统崩溃扩散风险
- 确保模块更新后重新分发 Xposed 服务
- 系统启动阶段更早向 daemon 发送 binder，减少初始化竞态窗口
- 切换管理器无需再强行停止进程
- 更新 LSPlant，修复多类注入与 hook 相关问题
- 更新 MIUIX，修复已知兼容性问题
- 优化低内存设备上管理器启动及模块仓库加载时的内存占用

### 修复
- 修复新管理器“安装到用户”选项异常
- 修复卸载模块时未清理配置的问题
- 修复模块更新后在极少数情况下 hook 未生效的问题（如更新后立即强制停止目标应用）
- 修复新 API 的 native API 加载时机问题
- 修复管理器启动及加载模块仓库时的内存占用异常
- 修复搜索结果被底栏遮挡的问题（窗口 inset 处理）
- 修复新管理器边到边布局问题

## v2.0.1 (2026-03-31)

*来源：[Telegram 发布消息 #307](https://t.me/LSPosed/307)*

自 `v1.9.2` 以来的主要更新：

### 新增
- 支持 Android 8.1 至 Android 17 Beta 3
- 新增完整的 `libxposed` API 101 支持
- 新增 MIUIX 版本管理器并默认启用
- 新增可按应用配置的还原内联钩子功能
- 新增对 `libxposed` 相关类启用 API 调用保护
- 新增安全模式
- 新增 `action.sh` 支持，可从 `action.sh` 打开管理器
- 重构 `dex2oat` 包装器，支持在 Android 12+ 重新优化系统框架
- 新增 16K page size 支持
- 支持注入系统自定义 resolver 的进程
- 支持重置作用域请求设置
- 支持将日志转发至守护进程

### 改进
- 大幅度增强对被注入的应用的隐藏能力
- 适配新版 Android 上的反射限制与部分系统行为变化
- 改进软件包与模块解析逻辑
- 优化管理器与服务之间的通信方式，加快启动速度
- 改进 `LoadedApk`、类初始化 Hook、native hook 的兼容性
- 改进 `system_server` 相关初始化、binder 发送、异步重试与重启恢复逻辑
- 改进日志系统，提供更丰富的上下文信息，例如 UID / PID
- 改进多用户支持

### 修复
- 修复作用域备份与恢复功能
- 修复与部分自带 LSPlant 的应用的兼容性问题
- 修复 `XSharedPreferences` 初始化、目录权限与目录缺失问题
- 修复部分 Hook 崩溃与稳定性问题
- 修复一些内存泄漏问题
- 修复自动取色、浏览器跳转、搜索、图标显示等多项 UI 问题
- 修复对部分 OEM 系统的多项兼容性问题
- 修复多用户、卸载后配置残留与恢复错乱问题
- 修复 `system_server` 重启后的状态恢复问题
- 修复目录权限错误和配置迁移异常
- 修复日志解析与打包中的一些问题
- 修复 `RemoteFile` 在重启后可能无法读取的问题

### 移除
- 移除桌面快捷方式，可通过通知、拨号盘或 `action.sh` 启动管理器
- 移除 Riru 支持
- 移除对 `libxposed` API 版本 100 的支持

### 重大行为变更
- 基于 `libxposed` API 100 的模块已不再受支持，基于 rovo89 Xposed API 的模块不受影响
- 某些模块查询调用栈时硬编码深度（如 AnyWebView），责任链模式下调用栈将变深，可能超出模块查询长度导致功能异常，这是模块问题，请向模块作者反馈
- 某些模块通过查询调用栈等非正规方式判断框架实现（如 XChat），可能与框架冲突导致功能异常，这是模块问题，请向模块作者反馈

## v2.0.0 (2026-03-17)

- **整体架构与 UI 重构：** 引入新的 Jetpack Compose LSPosed 管理器（MD3 与 Miuix）作为默认管理器。
- **现代 Xposed API（`libxposed`）：** 实现更新后的 `libxposed` API 规范，改进 `HookBridge` 调用稳定性，并扩展 Android 15 / 16 / 17 兼容性。
- **Android 17 运行时支持：** 适配 Android 17+ 反射限制，并更新系统服务通知渠道处理。

---

## v1.9.2 及更早版本（归档开源时期）

截至 `v1.9.2`（支持 Android 8.1 – Android 14）的历史版本仍归档在 [`archive/master`](https://github.com/LSPosed/LSPosed/tree/archive/master) 分支及历史发布标签中。
