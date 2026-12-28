[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# OpenClash 路由器（OpenWrt）使用教程

> OpenWrt 路由器插件 OpenClash 配置指南：区分 v0.48.002 的 .ipk（opkg）与 .apk（新版 OpenWrt）安装包、订阅隐私提醒、运行模式与局域网验证。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/other/openclash/](https://vpspo.net/help/clients/other/openclash/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[OpenClash GitHub 官方仓库](https://github.com/vernesong/OpenClash) ｜ [OpenClash 官方 Releases](https://github.com/vernesong/OpenClash/releases)

<details><summary>📑 本文目录（共 6 节，点击展开）</summary>

- [适用场景与前置说明](#适用场景与前置说明)
- [第一步：确认包管理器并安装 OpenClash 与内核](#第一步确认包管理器并安装-openclash-与内核)
- [第二步：添加机场订阅链接（含隐私风险提示）](#第二步添加机场订阅链接含隐私风险提示)
- [第三步：选择运行模式并启动](#第三步选择运行模式并启动)
- [第四步：进入控制面板选点与局域网验证](#第四步进入控制面板选点与局域网验证)
- [路由器使用避坑指南](#路由器使用避坑指南)

</details>

## 适用场景与前置说明

**OpenClash** 是运行在 **OpenWrt** 路由器系统上的开源代理插件（MIT 协议）。配置完成后，接入该路由器局域网的手机、电脑、游戏机、智能电视等终端可按规则由路由器统一分流转发。

> **重要提醒**：不同路由器硬件架构、固件分支（原生 OpenWrt、ImmortalWrt、iStoreOS 等）、防火墙代际（fw3 / fw4）以及包管理器差异较大，操作前请先备份路由器配置，并确认剩余闪存与运行内存充足。

![OpenWrt OpenClash 区分 .ipk/.apk 安装包、导入订阅与启动验证辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-openclash-router.svg)

*OpenWrt OpenClash 区分 .ipk/.apk 安装包、导入订阅与启动验证辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：确认包管理器并安装 OpenClash 与内核

1. 登录路由器 LuCI 后台（常见管理地址如 `192.168.1.1`，以实际固件为准）或通过 SSH 登录路由器。
2. 前往 [OpenClash GitHub Releases](https://github.com/vernesong/OpenClash/releases) 查看对应版本的安装包（以 `v0.48.002` 为例，官方同时发布两类包）：
  - **传统 `opkg` 体系的 OpenWrt 固件**：下载 **`.ipk`** 包（如 `luci-app-openclash_0.48.002_all.ipk`），按官方 README 安装前置依赖后使用 `opkg install` 安装。
  - **新版采用 `apk` 包管理器的 OpenWrt 固件（如 25.12+ / snapshot 等）**：下载 **`.apk`** 包（如 `luci-app-openclash-0.48.002.apk`），按官方 README 先装适配固件的依赖，再使用 `apk add` 安装插件。
3. 安装插件后，进入 **「服务（Services）→ OpenClash → 插件设置 → 版本更新」**，确认对应路由器 CPU 架构（如 `amd64`、`arm64`、`armv7` 等）的 **Meta（Mihomo）内核** 已正确安装。

## 第二步：添加机场订阅链接（含隐私风险提示）

1. 登录机场面板，复制 **Clash / Mihomo 通用订阅链接**。
2. 进入 OpenClash 的 **「配置订阅（Config Subscribe）」**，点击 **「添加」**：
  - 勾选启用、填写配置文件名并粘贴订阅地址。
  - **第三方在线订阅转换隐私风险提示**：若你的机场已原生提供 Clash/Mihomo 订阅，**切勿**开启第三方在线订阅转换；将含个人 Token 的订阅链接提交给不受信任的公共转换后端存在 **凭证泄露与流量盗用风险**。
3. 保存配置后点击 **「更新配置」**，查看更新日志确认配置文件下载并校验成功。

![OpenClash v0.48.002 配置订阅页面（使用 example.invalid 虚拟示例地址，保存并更新配置）](../../assets/openclash-config-subscribe.png)

*OpenClash v0.48.002 配置订阅页面（使用 example.invalid 虚拟示例地址，保存并更新配置）*

## 第三步：选择运行模式并启动

1. 进入 **「插件设置 → 模式设置」**，结合路由器固件防火墙（fw3/fw4）与自身需求选择运行模式（常见为 Fake-IP 模式或 Redir-Host 模式），并将代理模式设为 **规则模式（Rule）**。
2. 如需转发 UDP 流量（如语音、游戏或 Hysteria2/QUIC 类需求），请对照 [OpenClash 官方 Wiki](https://github.com/vernesong/OpenClash) 核实当前固件是否已安装 `kmod-tun` / `iptables-mod-tproxy` 或对应 nftables 依赖并启用相应模式。
3. 返回 **「运行状态（Overview）」**，选中已拉取的配置文件并点击 **「启动 OpenClash」**，等待状态变为运行中。

![OpenClash v0.48.002 运行状态总览：运行模式、代理模式、配置文件与 Web 控制面板入口](../../assets/openclash-overview.png)

*OpenClash v0.48.002 运行状态总览：运行模式、代理模式、配置文件与 Web 控制面板入口*

## 第四步：进入控制面板选点与局域网验证

1. 在运行状态页点击 **「Metacubexd」** 或 **「Zashboard」** 打开内置 Web 控制面板（实际内置面板名称取决于插件与固件版本）。
2. 在 **「代理（Proxies）」** 页展开目标策略组（如「节点选择」），点击测速图标查看节点延迟，按需切换为自动选择或指定国家/地区节点。
3. 在局域网终端（手机/电脑）上打开网页验证国内与海外访问及 DNS 解析均正常。

![OpenClash MetaCubeXD 控制面板：代理组展开、节点切换与延迟测速界面](../../assets/openclash-metacubexd-proxies.webp)

*OpenClash MetaCubeXD 控制面板：代理组展开、节点切换与延迟测速界面*

## 路由器使用避坑指南

- **避免双重代理**：路由器已运行 OpenClash 时，建议关闭局域网内电脑/手机上的本地代理客户端，以免双重转发造成延迟飙升或路由环路。
- **谨慎修改系统 DNS**：不要随意改动 OpenWrt 原生 `dnsmasq` 端口与上游设置，优先遵循 OpenClash 官方推荐的默认接管配置。

---

## 🔗 相关文章

- [进阶使用 · 分流规则是什么？怎么工作？](../../advanced/routing-rules.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../../advanced/tun-mode.md)
- [进阶使用 · 什么是策略组（Proxy Groups）？](../../advanced/proxy-groups.md)
- [常见问题 · 为什么节点无法连接？](../../faq/cannot-connect-node.md)

← 上一篇：[HarmonyOS 使用教程](../harmonyos/guide.md) ｜ 下一篇：[小米澎湃 OS 安装限制](xiaomi-hyperos-install.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/other/openclash/](https://vpspo.net/help/clients/other/openclash/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
