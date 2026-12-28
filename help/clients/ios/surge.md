[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Surge iOS / iPadOS 使用教程

> iOS / iPadOS 专业代理工具 Surge 6 使用教程：最低系统要求（iOS 17.0+）、托管配置导入、规则出站模式、策略组切换与活动请求诊断。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/ios/surge/](https://vpspo.net/help/clients/ios/surge/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[App Store 官方页面](https://apps.apple.com/app/surge-6/id1442620678) ｜ [Surge 官方网站](https://nssurge.com/) ｜ [Surge 官方手册](https://manual.nssurge.com/)

<details><summary>📑 本文目录（共 6 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [完整配置与连接图解](#完整配置与连接图解)
- [第一步：导入机场托管配置](#第一步导入机场托管配置)
- [第二步：确认出站模式与选择节点](#第二步确认出站模式与选择节点)
- [第三步：启动连接并检查请求活动](#第三步启动连接并检查请求活动)
- [进阶建议](#进阶建议)

</details>

## 软件简介与系统要求

**Surge for iOS**（App Store 当前主版本为 **Surge 6**，由 **Surge Networks Inc.** 发行）是面向 iOS / iPadOS 的专业级网络代理与抓包诊断工具，拥有规则引擎、策略组管理、实时请求活动分析，并可与 macOS 版共用配置体系。

- **系统要求**：App Store 官方页面标明 Surge 6 最低要求 **iOS 17.0 / iPadOS 17.0 或更高版本**。
- **下载与授权**：需使用支持上架地区的 Apple ID 在 App Store 下载；高级功能授权、内购档位及跨设备同步细则请以 [Surge 官方网站](https://nssurge.com/) 与 [官方手册](https://manual.nssurge.com/) 为准。

![Surge 6 iOS 托管配置导入、出站模式与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-surge-ios.svg)

*Surge 6 iOS 托管配置导入、出站模式与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 完整配置与连接图解

在机场用户中心复制面向 **Surge** 的托管配置链接后，可对照下方四步实机图解依次完成导入、规则模式设置、策略组选点与首次 VPN 授权连接：

![Surge iOS 实机四步图解：从 URL 下载配置、选择规则模式与策略组节点、启动并允许添加 VPN 配置](../../assets/surge-ios-setup-guide.webp)

*Surge iOS 实机四步图解：从 URL 下载配置、选择规则模式与策略组节点、启动并允许添加 VPN 配置*

## 第一步：导入机场托管配置

1. 打开机场面板，复制专门面向 **Surge** 的托管配置链接（Managed Profile）。
2. 启动 Surge，点击主界面顶部的 **「Default.conf」** 配置选择器，在弹出菜单中选择 **「从 URL 下载配置」**。
3. 在弹出的输入框中先删除原有的 `http://`，再粘贴完整的 Surge 订阅链接并点击 **「好的」**，等待 Surge 自动下载并载入配置。

## 第二步：确认出站模式与选择节点

1. 在 **「首页（Home）」** 将 **「出站模式（Outbound）」** 选择为 **「规则模式（Rule-Based Proxy）」**。
2. 点击底部 **「策略组（Proxy）」** 标签页，展开「节点选择」或具体流媒体策略组，按需挑选目标地区节点。

## 第三步：启动连接并检查请求活动

1. 返回首页点击顶部蓝色 **「启动」** 按钮；首次开启时 iOS 会弹出「添加 VPN 配置」，点击 **「允许」** 并输入设备密码或通过面容 ID 验证，自动返回 Surge 显示「已连接」即配置完成。
2. 打开浏览器实测目标网页；若出现个别网站分流异常，可在 Surge 的「活动（Activity）」或「最近的请求」中查看该请求命中的规则与节点，快速定位问题。

## 进阶建议

- 托管配置由远程链接更新维护，如需叠加个人规则，建议使用 Surge 的 **模块（Module）** 功能，避免刷新配置时被覆盖。
- 更多分流与策略组概念可延伸阅读 [分流规则](../../advanced/routing-rules.md) 与 [策略组](../../advanced/proxy-groups.md)。

---

## 🔗 相关文章

- [客户端教程 · Surge for Mac 使用教程](../macos/surge.md)
- [客户端教程 · Stash iOS / iPadOS 使用教程](stash.md)
- [客户端教程 · Shadowrocket（小火箭）iOS / iPadOS 使用教程](shadowrocket.md)
- [进阶使用 · 什么是策略组（Proxy Groups）？](../../advanced/proxy-groups.md)

← 上一篇：[Quantumult X](quantumult-x.md) ｜ 下一篇：[Stash](stash.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/ios/surge/](https://vpspo.net/help/clients/ios/surge/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
