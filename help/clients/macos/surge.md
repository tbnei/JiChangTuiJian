[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Surge for Mac 使用教程

> macOS 商业级网络代理与调试工具 Surge for Mac 使用指南：官方下载授权、托管配置导入、出站模式、策略组与增强模式（Enhanced Mode）说明。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/macos/surge/](https://vpspo.net/help/clients/macos/surge/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[Surge 官方网站](https://nssurge.com/) ｜ [Surge 官方文档手册](https://manual.nssurge.com/)

<details><summary>📑 本文目录（共 6 节，点击展开）</summary>

- [软件简介、系统要求与授权说明](#软件简介系统要求与授权说明)
- [第一步：官网下载安装与激活授权](#第一步官网下载安装与激活授权)
- [第二步：导入并应用机场托管配置](#第二步导入并应用机场托管配置)
- [第三步：设置出站模式、选择节点并开启系统代理](#第三步设置出站模式选择节点并开启系统代理)
- [第四步：按需启用增强模式与请求诊断](#第四步按需启用增强模式与请求诊断)
- [常见注意事项](#常见注意事项)

</details>

## 软件简介、系统要求与授权说明

**Surge for Mac** 是由 Surge Networks 开发的商业级 macOS 网络代理与调试工具，支持细粒度分流规则、策略组管理、系统代理、增强模式（Enhanced Mode）及请求活动诊断。

- **软件性质**：付费商业软件，需前往官方渠道购买授权许可证（具体版本授权设备数、功能差异及最低 macOS 系统要求，请以 [Surge 官方网站](https://nssurge.com/) 当前发布说明为准）。
- **配置格式**：使用 Surge 专属 `.conf` 配置或机场提供的 **Surge 托管配置（Managed Profile）** 链接。

![Surge for Mac 下载授权、托管配置导入与模式切换辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-surge-mac.svg)

*Surge for Mac 下载授权、托管配置导入与模式切换辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：官网下载安装与激活授权

1. 前往 [Surge 官方网站](https://nssurge.com/) 下载适用于当前 macOS 版本的 Surge for Mac 安装包（`.dmg`）。
2. 核对发布者与版本。若官方提供摘要，仅比对所下载的同名 DMG。保留系统签名检查，遇到异常告警先停止并向发行商确认。确认无误后双击镜像将 Surge 拖入 **Applications（应用程序）** 文件夹并首次启动。
3. 按引导激活已购许可证（或按官方规则进入试用模式），并按需授权安装系统辅助组件以支持系统代理和增强模式。

## 第二步：导入并应用机场托管配置

**1）从 URL 安装托管配置**：登录机场用户中心，复制专门面向 **Surge** 的托管配置链接（请勿直接将纯 Clash YAML 链接粘贴进 Surge 托管入口）。在 Surge 主窗口左侧点击 **「设置」**，进入 **「配置」** 页面，点击底部的 **「从 URL 安装配置…」**，在弹窗中填入 Surge 托管订阅地址并点击 **「完成」**。

![Surge for Mac 实机界面：在配置页点击「从 URL 安装配置」并填入托管订阅地址](../../assets/surge-mac-install-url.webp)

*Surge for Mac 实机界面：在配置页点击「从 URL 安装配置」并填入托管订阅地址*

**2）选中并应用配置**：配置下载完成后会出现在配置列表中，双击选中刚添加的托管配置，再点击右下角 **「应用」** 使其生效。

![Surge for Mac 实机界面：选中新导入的托管配置并点击右下角「应用」](../../assets/surge-mac-apply-config.webp)

*Surge for Mac 实机界面：选中新导入的托管配置并点击右下角「应用」*

## 第三步：设置出站模式、选择节点并开启系统代理

**1）选择规则判定与代理节点**：点击 macOS 顶部状态栏中的 Surge 图标打开菜单，在 **「出站模式」** 中选择 **「规则判定」**，并在下方 **Proxies**（或配置对应的策略组）中选择需要使用的节点。

![Surge for Mac 实机界面：状态栏菜单将出站模式设为「规则判定」并在 Proxies 策略组选择节点](../../assets/surge-mac-outbound-nodes.webp)

*Surge for Mac 实机界面：状态栏菜单将出站模式设为「规则判定」并在 Proxies 策略组选择节点*

**2）勾选设置为系统代理**：在菜单下方勾选 **「设置为系统代理（Set as System Proxy）」**，Surge 即开始接管系统网络流量，此时可打开浏览器访问目标网页验证连通。

![Surge for Mac 实机界面：勾选状态栏菜单中的「设置为系统代理」开启接管](../../assets/surge-mac-sysproxy.webp)

*Surge for Mac 实机界面：勾选状态栏菜单中的「设置为系统代理」开启接管*

## 第四步：按需启用增强模式与请求诊断

- **增强模式（Enhanced Mode）**：当你需要让命令行工具、虚拟机或不支持系统代理的桌面软件也走 Surge 分流时，可按官方手册说明开启增强模式；注意不要与其他客户端的 TUN/虚拟网卡同时开启。
- **活动/请求诊断**：如果某个网页无法打开或未按预期走代理，可打开 Surge 的请求活动记录查看该域名实际命中的规则与出站策略，快速定位原因。

## 常见注意事项

- 托管配置由远程链接管理，日常可直接刷新同步机场节点；如需叠加个人规则，建议使用 Surge 的 **模块（Module）** 功能以免更新配置时被覆盖。
- 更多语法、版本兼容性及高级功能细节，请以 [Surge 官方文档手册](https://manual.nssurge.com/) 为准。

---

## 🔗 相关文章

- [客户端教程 · Surge iOS / iPadOS 使用教程](../ios/surge.md)
- [进阶使用 · 分流规则是什么？怎么工作？](../../advanced/routing-rules.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../../advanced/tun-mode.md)
- [进阶使用 · 什么是策略组（Proxy Groups）？](../../advanced/proxy-groups.md)

← 上一篇：[Clash Verge](clash-verge.md) ｜ 下一篇：[FlClash](flclash.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/macos/surge/](https://vpspo.net/help/clients/macos/surge/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
