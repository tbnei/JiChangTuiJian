[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Stash iOS / iPadOS 使用教程

> iOS / iPadOS 规则代理客户端 Stash 使用指南：最低系统要求（iOS 16.0+）、独立引擎与 Clash 配置兼容边界、URL 导入、选点与覆写说明。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/ios/stash/](https://vpspo.net/help/clients/ios/stash/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[App Store 官方页面](https://apps.apple.com/app/stash-rule-based-proxy/id1596063349) ｜ [Stash 官方网站与文档](https://stash.ws/)

<details><summary>📑 本文目录（共 4 节，点击展开）</summary>

- [软件简介、系统要求与兼容边界](#软件简介系统要求与兼容边界)
- [第一步：导入 Clash 订阅链接](#第一步导入-clash-订阅链接)
- [第二步：选择出站模式、开启连接与 VPN 授权](#第二步选择出站模式开启连接与-vpn-授权)
- [第三步：日常更新与覆写维护](#第三步日常更新与覆写维护)

</details>

## 软件简介、系统要求与兼容边界

**Stash** 由 **STASH NETWORKS LIMITED** 开发，是一款面向 iOS / iPadOS（亦提供 macOS 版本）的规则代理客户端，采用自研独立网络引擎并兼容常见的 **Clash YAML 配置文件语法**。

- **系统要求**：App Store 官方页面标明最低要求 **iOS 16.0 / iPadOS 16.0 或更高版本**（macOS 需 13.0+ 与 Apple Silicon，以商店页为准）。
- **兼容边界提示**：虽然 Stash 兼容主流 Clash 配置和协议，但它并非基于 Mihomo 源码构建，**不保证无条件支持所有 Mihomo 专有扩展字段或最新实验性协议**；实际支持列表请以 [Stash 官方文档](https://stash.ws/) 当前版本说明为准。
- **下载前提**：付费 App，需使用支持上架地区的 Apple ID 在 App Store 购买安装。

![Stash iOS 配置文件下载、节点选择与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-stash-ios.svg)

*Stash iOS 配置文件下载、节点选择与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：导入 Clash 订阅链接

**1）打开配置下拉菜单**：从机场面板复制 **Clash 通用订阅链接**，打开 Stash，在首页点击左上角的 **配置下拉菜单**（默认显示 `Default`）。

![Stash iOS 实机界面：在首页点击左上角配置下拉菜单进入配置列表](../../assets/stash-ios-home-entry.webp)

*Stash iOS 实机界面：在首页点击左上角配置下拉菜单进入配置列表*

**2）从 URL 下载并启用配置**：在「配置列表」页面点击 **「从 URL 下载」**，在弹窗中粘贴刚才复制的订阅链接并点击 **「下载」**。下载完成后点选该配置文件，再点击左上角 **关闭按钮（×）** 返回首页。

> **小提示**：如果点选配置文件返回首页后，左上角仍显示 `Default` 而非刚导入的配置名称，建议彻底关闭并重启 Stash 后再次点选该配置。

![Stash iOS 实机界面：在配置列表中点击「从 URL 下载」导入机场 Clash 订阅](../../assets/stash-ios-config-list.webp)

*Stash iOS 实机界面：在配置列表中点击「从 URL 下载」导入机场 Clash 订阅*

## 第二步：选择出站模式、开启连接与 VPN 授权

**1）确认出站模式并点击启动**：返回 Stash 首页，确认 **「出站模式」** 为 **「规则模式」**，随后点击右上角蓝色 **「启动」** 按钮。首次启动时 iOS 会弹出 **「“Stash” 想添加 VPN 配置」** 提示框，确认信任后点击 **「允许」** 并通过 Face ID / 锁屏密码验证。

![Stash iOS 实机界面：首页确认规则模式、点击启动并在系统弹窗中允许添加 VPN 配置](../../assets/stash-ios-vpn-allow.webp)

*Stash iOS 实机界面：首页确认规则模式、点击启动并在系统弹窗中允许添加 VPN 配置*

**2）切换策略组节点**：连接启动后，点击客户端底部 **「策略组」** 标签，对节点进行延迟测试并挑选可用节点（或保留配置自带的自动选优策略组），再打开浏览器验证实际连通性。

## 第三步：日常更新与覆写维护

- 机场更新线路后，点击首页左上角配置下拉菜单进入配置列表，点击右上角刷新按钮即可同步最新节点。
- 如需在不修改原订阅的前提下叠加个人分流规则，可使用 Stash 的 **「覆写（Override）」** 功能。

---

## 🔗 相关文章

- [客户端教程 · Shadowrocket（小火箭）iOS / iPadOS 使用教程](shadowrocket.md)
- [客户端教程 · Surge iOS / iPadOS 使用教程](surge.md)
- [客户端教程 · Clash Verge（Clash Verge Rev）Windows 使用教程](../windows/clash-verge.md)
- [进阶使用 · 分流规则是什么？怎么工作？](../../advanced/routing-rules.md)

← 上一篇：[Surge](surge.md) ｜ 下一篇：[HarmonyOS 使用教程](../harmonyos/guide.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/ios/stash/](https://vpspo.net/help/clients/ios/stash/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
