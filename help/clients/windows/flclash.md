[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# FlClash Windows 使用教程

> 跨平台开源代理客户端 FlClash 的 Windows 安装与使用教程：基于 Concord 内核，覆盖官方包名与校验、订阅导入、节点切换与系统代理/TUN 模式。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/windows/flclash/](https://vpspo.net/help/clients/windows/flclash/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/concord-net/FlClash/releases) ｜ [官方项目主页](https://concord-net.github.io/FlClash/)

<details><summary>📑 本文目录（共 6 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：从官方 Releases 下载并核验](#第一步从官方-releases-下载并核验)
- [第二步：导入机场订阅](#第二步导入机场订阅)
- [第三步：选择代理模式与节点](#第三步选择代理模式与节点)
- [第四步：启动代理服务并验证](#第四步启动代理服务并验证)
- [常见问题排查](#常见问题排查)

</details>

## 软件简介与系统要求

**FlClash** 是一款开源跨平台代理客户端，当前官方版本（以 `concord-net/FlClash v0.9.7` 为参考）基于 **Concord 内核** 构建，在 Windows、macOS、Linux 与 Android 上提供统一的现代界面、规则分流、策略组、延迟测试、系统代理与 TUN 模式。

- **适用系统**：Windows 10 / Windows 11（`amd64` / `arm64`）。
- **配置与协议兼容**：支持常见 Clash 订阅配置及主流协议，但具体协议扩展字段与语法兼容性以当前安装版本的 Concord 内核说明为准，不建议假设兼容所有第三方客户端的私有扩展语法。

![FlClash 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-flclash-setup.svg)

*FlClash 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：从官方 Releases 下载并核验

1. 前往 [FlClash GitHub Releases](https://github.com/concord-net/FlClash/releases) 页面。
2. 在 Assets 列表中按处理器架构与使用方式选择 Windows 安装包（以 `v0.9.7` 官方命名为例）：
  - 常规 64 位电脑（安装版）：**`FlClash-<版本>-windows-amd64-setup.exe`**
  - 常规 64 位电脑（便携免安装版）：**`FlClash-<版本>-windows-amd64-portable.zip`**
  - ARM64 Windows 设备：**`FlClash-<版本>-windows-arm64-setup.exe`** 或 **`FlClash-<版本>-windows-arm64-portable.zip`**
3. **核对校验值**：建议下载同版本附带的 **`FlClash-<版本>-SHA256SUMS`** 文件，在 PowerShell 中运行 `Get-FileHash <安装包路径> -Algorithm SHA256` 核对一致后再安装。
4. 安装并启动 FlClash，进入 **仪表盘（Dashboard）**。

## 第二步：导入机场订阅

1. 从机场用户面板复制 **Clash 格式订阅链接**。
2. 在 FlClash 左侧导航栏点击 **「配置（Profiles）」**（实际中英文菜单随语言设置而定）。
3. 点击新增按钮（`+`），选择通过 **URL** 导入。
4. 粘贴订阅链接并确认导入，等待拉取完成后点击选中该配置，使其成为当前生效配置。

> **截图说明**：以下界面均为 VPSPO 在离线演示环境中实机运行 FlClash v0.9.7 并导入纯虚拟示例订阅（`Demo-Subscription`）所采集的脱敏操作截图。

![FlClash v0.9.7 配置页添加配置菜单（支持二维码、文件、链接与自定义导入）](../../assets/flclash-add-menu.png)

*FlClash v0.9.7 配置页添加配置菜单（支持二维码、文件、链接与自定义导入）*

![FlClash v0.9.7 配置页已导入虚拟示例订阅 Demo-Subscription 并激活](../../assets/flclash-config-list.png)

*FlClash v0.9.7 配置页已导入虚拟示例订阅 Demo-Subscription 并激活*

## 第三步：选择代理模式与节点

1. 切换到 **「代理（Proxies）」** 页面。
2. 确认出站模式（Outbound mode）：日常一般使用 **「规则（Rule）」** 模式（按配置文件规则分流）。
3. 展开目标策略组，使用延迟测试检查节点可用性，选择延迟稳定且符合地区需求的节点。

![FlClash v0.9.7 代理页展开节点选择策略组与示例节点列表](../../assets/flclash-proxies.png)

*FlClash v0.9.7 代理页展开节点选择策略组与示例节点列表*

## 第四步：启动代理服务并验证

1. 返回 **「仪表盘（Dashboard）」**。
2. 点击主状态区域的启动开关运行内核。
3. 打开 **「系统代理（System proxy）」** 开关以接管遵循系统代理的浏览器流量；如需接管终端或部分未走系统代理的桌面软件，可按提示授权并启用 **「TUN」** 模式。
4. 打开目标网页验证连通性，并通过连接列表确认流量正常命中预期节点。

![FlClash v0.9.7 仪表盘界面：切换规则/全局/直连模式并开启系统代理或虚拟网卡](../../assets/flclash-dashboard.png)

*FlClash v0.9.7 仪表盘界面：切换规则/全局/直连模式并开启系统代理或虚拟网卡*

## 常见问题排查

- **导入后没有节点或报错**：核对订阅是否为 Clash 格式、链接是否完整以及当前网络是否能访问订阅域名；详见 [为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)。
- **部分软件不走代理**：请参考 [为什么部分软件没有走代理？](../../faq/some-apps-bypass-proxy.md) 检查系统代理与 TUN 配置。

---

## 🔗 相关文章

- [客户端教程 · FlClash macOS 使用教程](../macos/flclash.md)
- [客户端教程 · FlClash Android 使用教程](../android/flclash.md)
- [进阶使用 · 什么是系统代理（System Proxy）？](../../advanced/system-proxy.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../../advanced/tun-mode.md)
- [常见问题 · 为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)

← 上一篇：[Clash Verge](clash-verge.md) ｜ 下一篇：[Bettbox](bettbox.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/windows/flclash/](https://vpspo.net/help/clients/windows/flclash/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
