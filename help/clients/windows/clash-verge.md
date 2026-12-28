[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Clash Verge（Clash Verge Rev）Windows 使用教程

> 基于 Mihomo 内核的 Windows 桌面代理客户端 Clash Verge Rev 完整指南：覆盖官方下载核验、导入订阅、选择节点、开启系统代理与 TUN 模式排查。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/windows/clash-verge/](https://vpspo.net/help/clients/windows/clash-verge/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases) ｜ [官方文档站](https://www.clashverge.dev/)

<details><summary>📑 本文目录（共 7 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：从官方渠道下载、核验并安装](#第一步从官方渠道下载核验并安装)
- [第二步：获取并导入订阅链接](#第二步获取并导入订阅链接)
- [第三步：选择代理模式与节点](#第三步选择代理模式与节点)
- [第四步：开启系统代理并验证连接](#第四步开启系统代理并验证连接)
- [进阶：何时需要开启 TUN（虚拟网卡）模式？](#进阶何时需要开启-tun虚拟网卡模式)
- [安全与维护建议](#安全与维护建议)

</details>

## 软件简介与系统要求

**Clash Verge Rev** 是原 Clash Verge 的社区延续版本，采用 Tauri 与 Rust 构建界面，内置 **Mihomo（原 Clash Meta）** 内核，支持常见主流代理协议（具体支持范围取决于所安装版本内置的 Mihomo 内核版本），是 Windows 平台常见的通用开源客户端之一。

- **适用系统**：Windows 10 / Windows 11（64 位 `x64` 或 `arm64` 架构）。
- **参考版本**：本文安装包命名以官方 GitHub Releases `v2.6.0` 为参考；如后续版本调整，请以发布页实际列表为准。
- **适用范围**：支持提供 Clash / Mihomo 格式订阅链接的机场服务，无需绑定特定商家。

## 第一步：从官方渠道下载、核验并安装

1. 打开 [Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) 或 [官方网站](https://www.clashverge.dev/)。
2. 根据处理器架构选择安装包（以 `v2.6.0` 为例）：
  - 绝大多数 Intel / AMD 64 位电脑选择 **`Clash.Verge_<版本>_x64-setup.exe`**（若系统缺少 WebView2 运行环境，可选带 `fixed_webview2` 字样的版本）。
  - ARM64 Windows 设备选择 **`Clash.Verge_<版本>_arm64-setup.exe`**。
3. **完整性核对**：仅从项目官方发布页获取安装包。若提供摘要，请按完整文件名逐项比对。分离签名仅适用于指定文件，需通过项目说明和可信公钥验证。遇到签名错误或来源不明的文件请停止安装。
4. 双击安装程序完成安装；若 Windows Defender SmartScreen 提示未知发布者，请先核实文件确由官方 GitHub 发布页下载，再决定是否继续运行。

## 第二步：获取并导入订阅链接

1. 登录你所使用的机场用户中心，复制 **Clash / Mihomo 通用订阅链接**（通常以 `https://` 开头）。
2. 在 Clash Verge 左侧菜单点击 **「订阅（Profiles）」**。
3. 将订阅链接粘贴到顶部输入框，点击右侧 **「导入（Import）」**。
4. 导入成功后，下方会出现对应的配置卡片，点击该卡片使其处于 **选中激活状态**。

![Clash Verge Rev 订阅导入界面：粘贴订阅链接并点击导入](../../assets/clash-verge-import.png)

*Clash Verge Rev 订阅导入界面：粘贴订阅链接并点击导入*

> 如果提示导入失败、超时或解析报错，可先参考 [为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md) 与 [为什么客户端无法更新订阅？](../../faq/cannot-update-subscription.md) 进行排查。

## 第三步：选择代理模式与节点

1. 点击左侧菜单 **「代理（Proxies）」**。
2. 在右上角选择代理模式：日常通常选择 **「规则（Rule）」**（具体哪些网站直连或代理取决于当前配置文件内含的分流规则，而非软件自动保证国内必直连；详见 [规则代理模式](../../advanced/rule-mode.md) 与 [全局代理模式](../../advanced/global-mode.md)）。
3. 展开主策略组（常见命名如 `默认代理`、`节点选择`、`Proxy` 等）：
  - 点击策略组测速图标检测当前网络下各节点的连通延迟。
  - 选择延迟正常（非超时）且符合目标地区的节点，或选择自动测速/故障转移策略组。

![Clash Verge Rev 代理组与节点选择界面（浅色模式）](../../assets/clash-verge-preview-light.png)

*Clash Verge Rev 代理组与节点选择界面（浅色模式）*

## 第四步：开启系统代理并验证连接

1. 点击左侧菜单 **「设置（Settings）」**。
2. 在「系统设置」中打开 **「系统代理（System Proxy）」** 开关，开启后支持系统代理的浏览器和桌面程序将经由客户端转发流量。

![Clash Verge Rev 设置界面：开启系统代理开关](../../assets/clash-verge-sysproxy-toggle.png)

*Clash Verge Rev 设置界面：开启系统代理开关*

1. 如需核对系统代理是否已成功写入 Windows，可打开 Windows「设置 → 网络和 Internet → 代理」，查看是否已指向本地环回地址 `127.0.0.1` 及客户端监听端口（默认常见为 `7897`）。

![Windows 手动设置系统代理界面（127.0.0.1:7897 本地环回示例）](../../assets/clash-verge-win-sysproxy.png)

*Windows 手动设置系统代理界面（127.0.0.1:7897 本地环回示例）*

1. 打开浏览器访问需要代理的目标站点验证连通性。

## 进阶：何时需要开启 TUN（虚拟网卡）模式？

系统代理主要接管遵循系统代理设置的浏览器与常见桌面应用。如果你发现 **终端命令行、游戏客户端或部分桌面软件未走代理**，可在「设置」中按提示先安装并启用 **服务模式（Service Mode）**（需管理员权限），再开启 **「TUN（虚拟网卡）模式」**。

两者差异与注意事项详见 [系统代理与 TUN 模式有什么区别？](../../faq/system-proxy-vs-tun.md)。

## 安全与维护建议

- 仅从官方 GitHub Releases 或官网下载安装包，并留意新版本更新日志。
- 订阅链接等同于个人流量凭证，切勿在公开群组或截图中暴露；详见 [如何安全管理自己的订阅链接？](../../faq/manage-subscription-safely.md)。
- 机场新增或调整节点后，可在「订阅」页面点击配置卡片的刷新按钮更新订阅。

---

## 🔗 相关文章

- [客户端教程 · Clash Verge（Clash Verge Rev）macOS 使用教程](../macos/clash-verge.md)
- [进阶使用 · 什么是系统代理（System Proxy）？](../../advanced/system-proxy.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../../advanced/tun-mode.md)
- [常见问题 · 为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)
- [常见问题 · 为什么节点无法连接？](../../faq/cannot-connect-node.md)

下一篇：[FlClash](flclash.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/windows/clash-verge/](https://vpspo.net/help/clients/windows/clash-verge/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
