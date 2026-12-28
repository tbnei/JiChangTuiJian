[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# FlClash macOS 使用教程

> FlClash macOS 版完整教程：基于 Concord 内核，覆盖 arm64/amd64 包区分、SHA256SUMS 完整性核验、安全打开指引、订阅导入与代理开启。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/macos/flclash/](https://vpspo.net/help/clients/macos/flclash/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/concord-net/FlClash/releases) ｜ [官方项目主页](https://concord-net.github.io/FlClash/)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与版本选择](#软件简介与版本选择)
- [第一步：下载、核验完整性并安装](#第一步下载核验完整性并安装)
- [第二步：导入机场订阅](#第二步导入机场订阅)
- [第三步：选择节点与启动连接](#第三步选择节点与启动连接)
- [日常维护提示](#日常维护提示)

</details>

## 软件简介与版本选择

**FlClash** 当前官方版本（以 `concord-net/FlClash v0.9.7` 为参考）基于 **Concord 内核**，在 macOS 上同时提供 Apple Silicon 与 Intel 安装镜像：

- **Apple M 系列芯片（M1 / M2 / M3 / M4）**：下载 **`FlClash-<版本>-macos-arm64.dmg`**。
- **Intel 芯片 Mac**：下载 **`FlClash-<版本>-macos-amd64.dmg`**。

![FlClash 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-flclash-setup.svg)

*FlClash 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：下载、核验完整性并安装

1. 从 [FlClash GitHub Releases](https://github.com/concord-net/FlClash/releases) 下载对应架构的 `.dmg` 文件，同时下载同版本的 **`FlClash-<版本>-SHA256SUMS`**。
2. 在终端输入 `shasum -a 256`，拖入实际下载的单个 DMG 并回车。对比官方 SHA256SUMS 中同版本、同架构、同名文件的摘要。找不到匹配项或数值不同就停止安装。
3. 双击挂载 `.dmg` 并将 **FlClash** 拖入 **应用程序（Applications）** 目录。
4. **macOS 安全提示处置**：
  - 文件摘要只用于核对该文件的内容。若系统无法验证开发者，请停止安装，向项目方核对应用签名与公证情况。
  - 根据 [Apple 官方安全文档](https://support.apple.com/zh-cn/guide/mac-help/mh40619/mac)，若弹出「已损坏」警告，**可能代表安装包损坏或被篡改**，应优先重新从官方发布页下载并重新核对 `SHA256SUMS`，不要绕过 Gatekeeper。

## 第二步：导入机场订阅

1. 从机场用户面板复制 **Clash 通用订阅链接**。
2. 打开 FlClash，点击左侧 **「配置（Profiles）」**，点击新增按钮选择 **「URL」**。
3. 粘贴订阅链接并确认导入，完成后点选该配置使其生效。

> **截图说明**：以下界面均为 VPSPO 在离线演示环境中实机运行 FlClash v0.9.7 并导入纯虚拟示例订阅（`Demo-Subscription`）所采集的脱敏操作截图。

![FlClash v0.9.7 配置页添加配置菜单（支持二维码、文件、链接与自定义导入）](../../assets/flclash-add-menu.png)

*FlClash v0.9.7 配置页添加配置菜单（支持二维码、文件、链接与自定义导入）*

![FlClash v0.9.7 配置页已导入虚拟示例订阅 Demo-Subscription 并激活](../../assets/flclash-config-list.png)

*FlClash v0.9.7 配置页已导入虚拟示例订阅 Demo-Subscription 并激活*

## 第三步：选择节点与启动连接

**1）展开策略组测速并选择节点**：进入 **「代理（Proxies）」**，展开目标策略组执行延迟测试，选择延迟稳定且符合目标地区的节点：

![FlClash v0.9.7 代理页展开节点选择策略组与示例节点列表](../../assets/flclash-proxies.png)

*FlClash v0.9.7 代理页展开节点选择策略组与示例节点列表*

**2）在「仪表盘」设置出站模式并启动代理**：返回 **「仪表盘（Dashboard）」**，确认出站模式为 **「规则（Rule）」**，点击启动按钮并开启 **「系统代理」**；如需接管终端和其他未走系统代理的应用，可按需授权启用 **「虚拟网卡（TUN）」** 模式：

![FlClash v0.9.7 仪表盘界面：出站模式、系统代理与虚拟网卡开关](../../assets/flclash-dashboard.png)

*FlClash v0.9.7 仪表盘界面：出站模式、系统代理与虚拟网卡开关*

## 日常维护提示

- 机场更新线路后，可在配置页手动刷新或按需设置定期更新。
- 若更新订阅报错或超时，可参考 [为什么客户端无法更新订阅？](../../faq/cannot-update-subscription.md)。

---

## 🔗 相关文章

- [客户端教程 · FlClash Windows 使用教程](../windows/flclash.md)
- [客户端教程 · FlClash Android 使用教程](../android/flclash.md)
- [进阶使用 · 什么是规则代理模式（Rule）？](../../advanced/rule-mode.md)
- [常见问题 · 为什么节点无法连接？](../../faq/cannot-connect-node.md)

← 上一篇：[Surge](surge.md) ｜ 下一篇：[Bettbox](bettbox.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/macos/flclash/](https://vpspo.net/help/clients/macos/flclash/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
