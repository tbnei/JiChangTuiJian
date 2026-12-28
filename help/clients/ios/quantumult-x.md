[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Quantumult X（圈 X）iOS / iPadOS 使用教程

> iOS / iPadOS 进阶代理工具 Quantumult X（圈 X）指南：最低系统要求（iOS 15.0+）、节点资源订阅导入、运行模式切换与分流注意要点。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/ios/quantumult-x/](https://vpspo.net/help/clients/ios/quantumult-x/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[App Store 官方页面](https://apps.apple.com/app/quantumult-x/id1443988620)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：添加机场订阅（关联配置 / 节点资源）](#第一步添加机场订阅关联配置-节点资源)
- [第二步：选择运行模式、节点并开启连接](#第二步选择运行模式节点并开启连接)
- [第三步：手动更新订阅方法](#第三步手动更新订阅方法)
- [常见注意事项](#常见注意事项)

</details>

## 软件简介与系统要求

**Quantumult X**（常称「圈 X」或 `QX`）由 **Cross Utility Ltd** 发行，是面向 iOS / iPadOS 的高可定制代理与网络调试工具，除节点代理与分流规则外，还支持 HTTP 重写（Rewrite）与脚本扩展。

- **系统要求**：App Store 官方页面标明最低要求 **iOS 15.0 / iPadOS 15.0 或更高版本**（macOS 需 12.0+，具体以商店页为准）。
- **下载前提**：付费 App，需使用支持上架地区的 Apple ID 在 App Store 购买安装。
- **选型提示**：若仅需快速上手导入节点，[Shadowrocket](shadowrocket.md) 或 [Stash](stash.md) 配置步骤更少；若需要精细分流与重写规则，Quantumult X 扩展能力更丰富。

![Quantumult X iOS 节点资源订阅导入与模式连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-quantumultx-ios.svg)

*Quantumult X iOS 节点资源订阅导入与模式连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：添加机场订阅（关联配置 / 节点资源）

登录机场面板，复制 **Quantumult X 订阅链接**（若机场未单独区分，请核对其通用订阅是否兼容 QX 格式），按以下步骤在客户端内导入：

**1）进入设置中心**：打开 Quantumult X，点击底部右下角的 **风车图标** 进入设置页面。

![Quantumult X iOS 实机界面：首页点击右下角风车图标进入设置页面](../../assets/quantumultx-ios-home-entry.webp)

*Quantumult X iOS 实机界面：首页点击右下角风车图标进入设置页面*

**2）打开关联配置入口**：在「设置」页面右上角点击 **链接图标**（如果机场仅提供节点列表而非完整配置文件，也可以在下方「节点」区块点击「节点资源」手动添加）。

![Quantumult X iOS 实机界面：设置页点击右上角链接图标管理关联配置](../../assets/quantumultx-ios-settings-link.webp)

*Quantumult X iOS 实机界面：设置页点击右上角链接图标管理关联配置*

**3）新建关联并导入链接**：在弹出菜单中点击 **「新建关联」**，粘贴刚才复制的 Quantumult X 订阅链接并保存，等待客户端拉取节点与分流规则。

![Quantumult X iOS 实机界面：在关联配置菜单中点击「新建关联」导入订阅](../../assets/quantumultx-ios-new-link.webp)

*Quantumult X iOS 实机界面：在关联配置菜单中点击「新建关联」导入订阅*

## 第二步：选择运行模式、节点并开启连接

**1）确认运行模式**：在首页可按需切换运行模式——**规则分流（Filter，日常推荐）**、**全部代理（All Proxy）** 或 **全部直连（All Direct）**。

**2）展开节点列表并启动代理**：返回首页，点击 **「已保存」** 展开节点列表，点选要连接的地区节点，再打开右上角 **连接开关**；首次开启时需同意 iOS 添加 VPN 配置并通过面容/密码确认，随后打开浏览器验证实际连通与分流效果。

![Quantumult X iOS 实机界面：首页展开节点列表、选择节点并打开右上角连接开关](../../assets/quantumultx-ios-select-connect.webp)

*Quantumult X iOS 实机界面：首页展开节点列表、选择节点并打开右上角连接开关*

## 第三步：手动更新订阅方法

当机场新增或调整节点后，建议按以下步骤刷新订阅：

**1）先关闭代理连接**：在首页确认右上角代理开关处于 **关闭状态**，避免旧节点异常导致拉取失败。

![Quantumult X iOS 实机界面：更新订阅前先保持右上角代理连接为关闭状态](../../assets/quantumultx-ios-update-off.webp)

*Quantumult X iOS 实机界面：更新订阅前先保持右上角代理连接为关闭状态*

**2）打开设置页关联配置菜单**：点击底部右下角风车图标进入设置页面，点击右上角蓝色 **链接图标** 打开关联配置菜单。

![Quantumult X iOS 实机界面：在设置页面点击右上角蓝色链接图标打开菜单](../../assets/quantumultx-ios-update-menu.webp)

*Quantumult X iOS 实机界面：在设置页面点击右上角蓝色链接图标打开菜单*

**3）点击「立即更新」**：在弹出菜单中点击 **「立即更新」**，等待刷新完成后返回首页即可看到最新节点列表。

![Quantumult X iOS 实机界面：在关联配置菜单中点击「立即更新」完成订阅同步](../../assets/quantumultx-ios-update-now.webp)

*Quantumult X iOS 实机界面：在关联配置菜单中点击「立即更新」完成订阅同步*

## 常见注意事项

- Quantumult X 的 **节点订阅（Server Resource）** 与 **分流规则（Filter Resource）** 独立管理；若规则模式下分流不生效，请先检查分流规则引用是否已启用与更新。
- 切勿盲目安装来路不明的 MitM 根证书或运行未审计的远程重写脚本，以防泄露账号与通信隐私。

---

## 🔗 相关文章

- [客户端教程 · Shadowrocket（小火箭）iOS / iPadOS 使用教程](shadowrocket.md)
- [客户端教程 · Surge iOS / iPadOS 使用教程](surge.md)
- [客户端教程 · Stash iOS / iPadOS 使用教程](stash.md)
- [进阶使用 · 分流规则是什么？怎么工作？](../../advanced/routing-rules.md)

← 上一篇：[Shadowrocket](shadowrocket.md) ｜ 下一篇：[Surge](surge.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/ios/quantumult-x/](https://vpspo.net/help/clients/ios/quantumult-x/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
