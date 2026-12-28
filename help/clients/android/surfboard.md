[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Surfboard Android 使用教程

> Android 轻量级代理客户端 Surfboard 安装与配置指南：官方包名（mobile-2.38.0）、URL 托管配置导入、节点切换与后台保活建议。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/android/surfboard/](https://vpspo.net/help/clients/android/surfboard/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[Surfboard 官方网站与手册](https://getsurfboard.com/) ｜ [GitHub 官方发布页](https://github.com/getsurfboard/surfboard/releases)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与订阅格式说明](#软件简介与订阅格式说明)
- [第一步：下载并安装 Surfboard](#第一步下载并安装-surfboard)
- [第二步：导入并更新机场订阅配置](#第二步导入并更新机场订阅配置)
- [第三步：选择节点、设置模式与启动连接](#第三步选择节点设置模式与启动连接)
- [安卓后台保活与排查建议](#安卓后台保活与排查建议)

</details>

## 软件简介与订阅格式说明

**Surfboard** 是一款轻量级 Android 代理客户端，官方手册说明其支持通过 URL 导入托管配置并兼容部分 Surge 配置语法（具体协议与语法支持范围请以 [Surfboard 官方手册](https://getsurfboard.com/) 及当前版本更新日志为准）。

- **适用系统**：Android 手机及平板。
- **订阅格式提示**：在机场用户中心复制订阅时，优先选择 **Surfboard / Surge 格式订阅**；若机场仅提供 Clash/Mihomo 专有配置格式，请改用支持 Clash 格式的客户端。

![Surfboard Android 官方下载、URL 配置导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-surfboard-android.svg)

*Surfboard Android 官方下载、URL 配置导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：下载并安装 Surfboard

1. 前往 [Surfboard GitHub Releases](https://github.com/getsurfboard/surfboard/releases)（或官方主页指引的 Google Play 渠道）获取 `.apk` 安装包（以 `mobile-2.38.0` 为例，现代安卓手机一般选择 **`mobile-arm64-v8a-release.apk`**，不确定架构可选 `mobile-universal-release.apk`）。
2. 在手机上安装 `.apk`。若使用小米澎湃 OS 遇到安装限制，可参考 [小米澎湃 OS 安装限制排查](../other/xiaomi-hyperos-install.md)；华为/鸿蒙设备请参考 [HarmonyOS 鸿蒙系统使用教程](../harmonyos/guide.md)。

## 第二步：导入并更新机场订阅配置

**1）从 URL 导入订阅链接**：打开机场用户中心，复制 **Surfboard / Surge 托管配置链接**；启动 Surfboard 后切换到下方 **「配置」** 标签，点击右下角 **`+`** → 选择 **「从 URL 导入」**，粘贴链接并点击 **「导入」**：

![Surfboard 配置页从 URL 导入弹窗：粘贴订阅链接并点击导入](../../assets/surfboard-android-import-url.webp)

*Surfboard 配置页从 URL 导入弹窗：粘贴订阅链接并点击导入*

**2）选中配置并按需检查更新**：导入成功后点击该配置左侧单选圆点将其设为生效配置；后续机场更新线路时，可直接点击卡片上的 **「检查更新」** 或右上角 **「更新全部」** 同步最新节点：

![Surfboard 配置列表：选中已导入配置与「检查更新」/「更新全部」入口](../../assets/surfboard-android-config-list.webp)

*Surfboard 配置列表：选中已导入配置与「检查更新」/「更新全部」入口*

## 第三步：选择节点、设置模式与启动连接

**1）选择及切换节点**：切换到底部 **「代理」** 标签，在策略组中选择「自动选择」或按需手动点选具体国家/地区节点：

![Surfboard 代理页面：策略组切换与手动选择示例节点](../../assets/surfboard-android-proxies.webp)

*Surfboard 代理页面：策略组切换与手动选择示例节点*

**2）首次启动授予系统 VPN 权限**：返回 **「仪表盘」**，在 **「出站模式」** 中确认选择 **「规则模式」**（日常推荐，仅排查异常时临时切换全局模式），点击右下角启动按钮；首次启动时系统会弹出 **「网络连接请求」** 弹窗，点击 **「确定」**：

![Android 系统首次连接弹窗：「网络连接请求」授予 Surfboard VPN 权限](../../assets/surfboard-android-vpn-permission.webp)

*Android 系统首次连接弹窗：「网络连接请求」授予 Surfboard VPN 权限*

**3）确认连接状态与实际访问**：授权完成后右下角按钮变为运行计时状态、状态栏出现钥匙图标，此时打开浏览器访问目标海外页面验证实际连通性：

![Surfboard 仪表盘：规则/直连/全局出站模式切换与已启动连接状态](../../assets/surfboard-android-dashboard.webp)

*Surfboard 仪表盘：规则/直连/全局出站模式切换与已启动连接状态*

## 安卓后台保活与排查建议

- **减少锁屏断流**：在手机「设置 → 应用管理 → Surfboard → 省电/电池策略」中按机型设置为「无限制」，具体保活效果因手机 ROM 策略而异。
- **导入报错或无节点**：确认机场订阅是否兼容 Surfboard 格式；若机场以 Clash/Mihomo 订阅为主，可改用 [FlClash](flclash.md) 或 [ClashMeta](clashmeta.md)。

---

## 🔗 相关文章

- [客户端教程 · FlClash Android 使用教程](flclash.md)
- [客户端教程 · ClashMeta（Clash Meta for Android）使用教程](clashmeta.md)
- [客户端教程 · 小米澎湃 OS（HyperOS）解除应用安装限制教程](../other/xiaomi-hyperos-install.md)
- [常见问题 · 为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)

← 上一篇：[Bettbox](../macos/bettbox.md) ｜ 下一篇：[FlClash](flclash.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/android/surfboard/](https://vpspo.net/help/clients/android/surfboard/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
