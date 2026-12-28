[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Bettbox macOS 使用教程

> Bettbox macOS 版（支持 macOS 12.0+、Apple Silicon 与 Intel）下载核验、订阅导入、策略组选点与虚拟网卡模式使用指南。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/macos/bettbox/](https://vpspo.net/help/clients/macos/bettbox/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/appshubcc/Bettbox/releases) ｜ [Bettbox 官方网站](https://bettbox.appshub.cc/)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：下载、核验并安装](#第一步下载核验并安装)
- [第二步：导入并更新订阅链接](#第二步导入并更新订阅链接)
- [第三步：选择节点与开启代理](#第三步选择节点与开启代理)
- [常见问题](#常见问题)

</details>

## 软件简介与系统要求

**Bettbox** 基于 **Mihomo** 内核，官方 README 标明支持 **macOS 12.0 及以上系统**，提供 Apple Silicon（`arm64`）与 Intel（`amd64`）原生 `.dmg` 安装包（以 `v1.20.6` 为参考）。

![Bettbox 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-bettbox-setup.svg)

*Bettbox 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：下载、核验并安装

1. 前往 [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases)。
2. 根据 Mac 芯片类型选择对应包名（以 `v1.20.6` 为例）：
  - Apple M 系列芯片：**`Bettbox-<版本>-macos-arm64.dmg`**
  - Intel 芯片 Mac：**`Bettbox-<版本>-macos-amd64.dmg`**
3. 下载同页的 **`sha256sums.txt`**。在终端输入 `shasum -a 256`，拖入该 DMG 并回车，与清单中完全同名的条目核对。无匹配项或数值不同就停止安装。核对通过后再打开镜像，将 Bettbox 拖入 **Applications（应用程序）**。
4. 摘要校验不能替代应用签名和公证检查。系统提示开发者无法验证或文件损坏时，停止运行，重新确认来源并联系维护者，不要绕过系统保护。

## 第二步：导入并更新订阅链接

**1）打开添加配置抽屉**：复制你的机场 **Clash / Mihomo 订阅链接**；打开 Bettbox 进入左侧 **「配置（Profiles）」** 页面，点击右下角 **「+ 添加配置」** 并选择 **「URL」**：

![Bettbox v1.20.6 配置页添加配置抽屉（支持二维码、剪切板、文件与 URL 导入）](../../assets/bettbox-add-menu.png)

*Bettbox v1.20.6 配置页添加配置抽屉（支持二维码、剪切板、文件与 URL 导入）*

**2）填写名称与订阅地址并保存**：在 **「从 URL 导入」** 抽屉中填写名称、粘贴订阅地址并点击右下角 **「保存」**：

![Bettbox v1.20.6 从 URL 导入配置界面（本地虚拟示例订阅）](../../assets/bettbox-import-url.png)

*Bettbox v1.20.6 从 URL 导入配置界面（本地虚拟示例订阅）*

**3）确认配置生效与更新入口**：配置拉取完成后卡片会自动高亮激活并显示节点数；后续需要同步新节点时点击卡片右上角菜单刷新即可：

![Bettbox v1.20.6 桌面端配置列表：已导入虚拟示例订阅 Demo-Subscription 与更新入口](../../assets/bettbox-config-list.png)

*Bettbox v1.20.6 桌面端配置列表：已导入虚拟示例订阅 Demo-Subscription 与更新入口*

## 第三步：选择节点与开启代理

**1）在「代理」页测速并切换节点**：进入左侧 **「代理（Proxies）」** 页面，点击右下角 **「延迟测试」** 并在策略组中选择目标国家/地区节点或自动选优策略组：

![Bettbox v1.20.6 桌面端代理页：策略组切换、节点列表与延迟测试按钮](../../assets/bettbox-proxies.png)

*Bettbox v1.20.6 桌面端代理页：策略组切换、节点列表与延迟测试按钮*

**2）在「首页」设置出站模式并开启代理**：返回 **「首页（Dashboard）」**，确认出站模式为 **「规则」**，启动代理开关并开启 **「系统代理」**；如有终端或其他不遵循系统代理的应用需求，可按系统授权提示开启 **「虚拟网卡（TUN）」**：

![Bettbox v1.20.6 首页界面：出站模式切换、系统代理开关与虚拟网卡选项](../../assets/bettbox-dashboard.png)

*Bettbox v1.20.6 首页界面：出站模式切换、系统代理开关与虚拟网卡选项*

## 常见问题

- 若切换机场后仍连着旧节点，请先在「配置」页面确认已激活新导入的配置，再重新启动代理；详见 [更换机场后如何导入新的订阅？](../../faq/switch-airport-import.md)。

---

## 🔗 相关文章

- [客户端教程 · Bettbox Windows 使用教程](../windows/bettbox.md)
- [客户端教程 · Bettbox Android 使用教程](../android/bettbox.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../../advanced/tun-mode.md)
- [常见问题 · 为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)

← 上一篇：[FlClash](flclash.md) ｜ 下一篇：[Surfboard](../android/surfboard.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/macos/bettbox/](https://vpspo.net/help/clients/macos/bettbox/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
