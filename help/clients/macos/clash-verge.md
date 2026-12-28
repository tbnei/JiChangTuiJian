[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Clash Verge（Clash Verge Rev）macOS 使用教程

> macOS（Apple Silicon 与 Intel）安装与配置 Clash Verge Rev 完整指南：包含芯片架构区分、官方完整性核验与系统安全提示处置、订阅导入及系统代理开启。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/macos/clash-verge/](https://vpspo.net/help/clients/macos/clash-verge/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases) ｜ [官方文档站](https://www.clashverge.dev/)

<details><summary>📑 本文目录（共 6 节，点击展开）</summary>

- [软件简介与芯片架构确认](#软件简介与芯片架构确认)
- [第一步：下载、核验并安装客户端](#第一步下载核验并安装客户端)
- [重要安全说明：遇到「无法验证开发者」或「已损坏」提示如何安全处置](#重要安全说明遇到无法验证开发者或已损坏提示如何安全处置)
- [第二步：导入订阅并启用配置](#第二步导入订阅并启用配置)
- [第三步：选择节点与开启系统代理](#第三步选择节点与开启系统代理)
- [进阶：在 macOS 中开启 TUN 模式](#进阶在-macos-中开启-tun-模式)

</details>

## 软件简介与芯片架构确认

在 macOS 上安装 **Clash Verge Rev**（参考版本 `v2.6.0`）前，先点击屏幕左上角苹果菜单 → **「关于本机」** 确认处理器架构：

- **Apple Silicon（M1 / M2 / M3 / M4 等）**：下载 **`Clash.Verge_<版本>_aarch64.dmg`**。
- **Intel 芯片 Mac**：下载 **`Clash.Verge_<版本>_x64.dmg`**。

## 第一步：下载、核验并安装客户端

1. 务必仅从 [Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) 下载对应架构的 `.dmg` 安装镜像（切勿使用陌生网盘或第三方搬运包）。
2. **核对实际下载的 DMG**。先确认版本、架构和完整文件名。在终端键入 `shasum -a 256`（末尾保留空格），把这一个 DMG 拖入终端并回车。将结果与可信发布渠道为**同一文件**列出的 SHA-256 逐位比对。摘要相同只表示文件内容与参考值一致，不能单独证明开发者身份。
3. **分清签名对象**。根据 [Tauri 更新包说明](https://v2.tauri.app/plugin/updater/)，`.app.tar.gz` 是应用更新归档，`.app.tar.gz.sig` 是该归档的分离签名，验证时还需要可信的发布者公钥。这组文件不能验证 `.dmg`。只有明确针对下载镜像的签名或可信摘要才能用于核对该镜像。缺少可信依据、校验不一致时停止安装，向项目方确认。
4. 确认镜像来源和完整性后，再双击打开，将 **Clash Verge** 拖入 **Applications（应用程序）**。首次启动时保留 macOS 对应用签名与公证状态的检查。

![macOS 安装界面：将 Clash Verge 拖拽至 Applications 文件夹](../../assets/clash-verge-mac-install.png)

*macOS 安装界面：将 Clash Verge 拖拽至 Applications 文件夹*

## 重要安全说明：遇到「无法验证开发者」或「已损坏」提示如何安全处置

根据 [Apple 官方支持文档（mh40619）](https://support.apple.com/zh-cn/guide/mac-help/mh40619/mac)，macOS 弹出「已损坏，无法打开」等警告**可能意味着安装包下载不完整、签名失效，或者文件已被第三方篡改**，切勿在未核实文件完整性的情况下直接绕过系统保护：

1. 若提示文件已损坏或被篡改，停止运行并删除可疑文件。重新获取官方镜像后，按上文对该文件重新核验。
2. 若系统无法验证开发者，暂停安装，向项目方核对签名及公证情况。
3. 不要移除隔离属性或关闭系统防护。反复出现告警时请联系项目方。

![macOS 提示“Clash Verge 已损坏，无法打开”系统弹窗](../../assets/clash-verge-mac-corrupted.png)

*macOS 提示“Clash Verge 已损坏，无法打开”系统弹窗*

## 第二步：导入订阅并启用配置

1. 登录你的机场用户中心，复制 **Clash / Mihomo 订阅链接**。
2. 打开 Clash Verge，点击左侧 **「订阅（Profiles）」**。
3. 在顶部输入框粘贴订阅链接并点击 **「导入（Import）」**，导入后点击该订阅卡片设为当前生效配置。

![Clash Verge Rev 订阅导入界面：粘贴订阅链接并点击导入](../../assets/clash-verge-import.png)

*Clash Verge Rev 订阅导入界面：粘贴订阅链接并点击导入*

## 第三步：选择节点与开启系统代理

1. 切换到左侧 **「代理（Proxies）」**，右上角按需选择 **「规则（Rule）」** 模式（实际分流范围取决于配置文件中的规则集）。
2. 展开策略组，测速并选择延迟正常且符合目标地区的节点。

![Clash Verge Rev 代理组与节点选择界面（浅色模式）](../../assets/clash-verge-preview-light.png)

*Clash Verge Rev 代理组与节点选择界面（浅色模式）*

1. 切换到左侧 **「设置（Settings）」**，打开 **「系统代理（System Proxy）」** 开关，开启后支持 macOS 系统代理的浏览器与桌面应用即可开始转发流量。

![Clash Verge Rev 设置界面：开启系统代理开关](../../assets/clash-verge-sysproxy-toggle.png)

*Clash Verge Rev 设置界面：开启系统代理开关*

## 进阶：在 macOS 中开启 TUN 模式

如果你需要让终端（如 `git`、`brew`、`curl`）或部分未遵循 macOS 系统代理的应用也经由客户端转发，可在「设置」中先按提示安装并授权 **服务模式（Service Mode）**，再开启 **TUN 模式**。首次安装或启动 `io.github.clashverge.helper` 辅助组件时，若系统弹出安全拦截提示，请确认安装包已通过官方来源与哈希核验后，再按 macOS 系统安全流程核查放行。详见 [系统代理与 TUN 模式有什么区别？](../../faq/system-proxy-vs-tun.md)。

![macOS 提示“无法打开 io.github.clashverge.helper”系统安全拦截弹窗示例](../../assets/clash-verge-mac-security-check.png)

*macOS 提示“无法打开 io.github.clashverge.helper”系统安全拦截弹窗示例*

---

## 🔗 相关文章

- [客户端教程 · Clash Verge（Clash Verge Rev）Windows 使用教程](../windows/clash-verge.md)
- [进阶使用 · 什么是系统代理（System Proxy）？](../../advanced/system-proxy.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../../advanced/tun-mode.md)
- [常见问题 · 为什么节点无法连接？](../../faq/cannot-connect-node.md)

← 上一篇：[Bettbox](../windows/bettbox.md) ｜ 下一篇：[Surge](surge.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/macos/clash-verge/](https://vpspo.net/help/clients/macos/clash-verge/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
