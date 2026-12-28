[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Shadowrocket（小火箭）iOS / iPadOS 使用教程

> iPhone 与 iPad 通用代理客户端 Shadowrocket（小火箭）使用指南：最低系统要求（iOS 15.0+）、App Store 获取注意事项、订阅导入与全局路由设置。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/ios/shadowrocket/](https://vpspo.net/help/clients/ios/shadowrocket/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[App Store 官方页面](https://apps.apple.com/app/shadowrocket/id932747118)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：添加机场订阅或配置文件](#第一步添加机场订阅或配置文件)
- [第二步：设置「全局路由」模式](#第二步设置全局路由模式)
- [第三步：测试节点连通性与开启连接](#第三步测试节点连通性与开启连接)
- [进阶：更新配置与常见故障排查](#进阶更新配置与常见故障排查)

</details>

## 软件简介与系统要求

**Shadowrocket**（中文社区常称「小火箭」）由 **Shadow Launch Technology Limited** 发行，是 iOS / iPadOS 平台常见的通用代理客户端，支持多种主流代理协议（具体协议及新特性支持范围以 App Store 当前版本更新说明为准）。

- **系统要求**：App Store 官方页面标明最低要求 **iOS 15.0 / iPadOS 15.0 或更高版本**（亦支持 macOS 10.15+ / Apple Silicon 等平台，以商店页为准）。
- **购买与地区说明**：Shadowrocket 为 **付费商业 App**，且上架地区取决于各区 App Store 政策（通常需使用非中国大陆区 Apple ID 购买下载）。

> **账户安全提醒**：**请仅在 App Store 中切换下载应用所使用的 Apple 账户，不要在系统设置中登录他人的 Apple 账户，不要登录他人的 iCloud。** 建议使用本人合法持有的外区 Apple 账户，切勿轻信陌生共享账号。

![Shadowrocket iOS 订阅导入、路由设置与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-shadowrocket-ios.svg)

*Shadowrocket iOS 订阅导入、路由设置与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：添加机场订阅或配置文件

登录你所使用的机场网站，获取 **Shadowrocket 订阅链接** 或 **配置二维码**，打开 Shadowrocket 后可任选以下两种方式之一导入：

**1）扫码导入配置（适用于提供二维码的机场）**：先点击底部 **「配置」** 标签，再点击左上角的 **扫码按钮** 扫描机场后台展示的配置二维码，避免误在首页扫描导致配置未按预期加载。

![Shadowrocket iOS 实机界面：点击底部「配置」并点击左上角扫码按钮导入二维码](../../assets/shadowrocket-ios-config-scan.webp)

*Shadowrocket iOS 实机界面：点击底部「配置」并点击左上角扫码按钮导入二维码*

**2）手动 URL 导入并启用配置**：点击底部 **「配置」** → 点击右上角 **`+`** → 在弹窗中粘贴小火箭订阅链接并点击 **「下载」** → 下载完成后在「本地文件」列表中点击刚导入的配置文件（如 `example.conf`）并选择 **「使用配置」** → 返回底部 **「首页」** 挑选节点并打开右上角连接开关。

![Shadowrocket iOS 实机界面：配置页手动输入订阅 URL 下载、使用配置并在首页选点连接全流程](../../assets/shadowrocket-ios-manual-import.webp)

*Shadowrocket iOS 实机界面：配置页手动输入订阅 URL 下载、使用配置并在首页选点连接全流程*

## 第二步：设置「全局路由」模式

在首页找到 **「全局路由（Global Routing）」**，常见模式含义如下（实际菜单项以当前版本为准）：

- **配置（Config）**：按当前加载的分流配置决定直连或代理，适合日常使用。
- **代理（Proxy）**：将客户端接管的流量统一转发至所选代理节点。
- **直连（Direct）**：经由客户端的流量全部直连不走代理节点。
- **场景（Scene）**：可按 Wi-Fi / 蜂窝网络环境自动切换策略。

## 第三步：测试节点连通性与开启连接

**1）将连通性测试设为 CONNECT（推荐）**：在 **「首页」** 找到 **「连通性测试」**，点击其右侧圆圈按钮，在弹出菜单中选择 **「CONNECT」**。这种方式能更直观地判断节点是否真正可用（注：显示的延迟数值仅作参考）。

![Shadowrocket iOS 实机界面：在首页将连通性测试方式设为 CONNECT](../../assets/shadowrocket-ios-connect-test.webp)

*Shadowrocket iOS 实机界面：在首页将连通性测试方式设为 CONNECT*

**2）选点并开启代理**：点击「连通性测试」查看各节点响应延迟，点选延迟正常且符合目标地区的节点，然后打开首页右上角主开关；首次启动时 iOS 会弹出「添加 VPN 配置」授权，点击 **「允许」** 并通过 Face ID / 密码验证，再打开浏览器访问目标网页确认实际连通。

## 进阶：更新配置与常见故障排查

**1）手动更新配置文件与节点**：更新前请先**关闭代理连接开关**，再点击底部 **「配置」** → 点击或长按已导入的配置文件（如 `example.conf`）→ 在弹出菜单中点击 **「更新」** 即可同步最新节点与分流规则。也可进入「设置 → 订阅」按需开启自动更新；如遇拉取失败，可参考 [为什么客户端无法更新订阅？](../../faq/cannot-update-subscription.md)。

![Shadowrocket iOS 实机界面：在配置页点选本地配置文件并点击「更新」同步节点](../../assets/shadowrocket-ios-update-config.webp)

*Shadowrocket iOS 实机界面：在配置页点选本地配置文件并点击「更新」同步节点*

**2）连接异常三步排查**：若按上述步骤配置后仍无法正常上网，建议依次排查：① 在 Shadowrocket 中打开 **「设置 → 重置」** 恢复默认配置后重新导入订阅；② 在 **Wi-Fi 与蜂窝移动网络** 之间切换测试排除当前网络干扰；③ **重启手机** 刷新系统网络与 VPN 扩展状态。

---

## 🔗 相关文章

- [客户端教程 · Quantumult X（圈 X）iOS / iPadOS 使用教程](quantumult-x.md)
- [客户端教程 · Stash iOS / iPadOS 使用教程](stash.md)
- [客户端教程 · Surge iOS / iPadOS 使用教程](surge.md)
- [进阶使用 · 什么是规则代理模式（Rule）？](../../advanced/rule-mode.md)
- [常见问题 · 为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)

← 上一篇：[Bettbox](../android/bettbox.md) ｜ 下一篇：[Quantumult X](quantumult-x.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/ios/shadowrocket/](https://vpspo.net/help/clients/ios/shadowrocket/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
