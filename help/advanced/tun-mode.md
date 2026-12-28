[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [进阶使用](README.md)

# 什么是 TUN 模式（虚拟网卡模式）？

> 通俗讲解桌面端 TUN 模式（又称虚拟网卡 / 增强模式）如何从操作系统网络层接管全部应用流量，以及开启前提与常见冲突注意事项。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/advanced/tun-mode/](https://vpspo.net/help/advanced/tun-mode/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是 TUN 模式？](#什么是-tun-模式)
- [什么情况下应该开启 TUN 模式？](#什么情况下应该开启-tun-模式)
- [开启 TUN 模式的注意事项](#开启-tun-模式的注意事项)

</details>

## 什么是 TUN 模式？

**TUN 模式**（在 Surge 中称「增强模式 / Enhanced Mode」，在部分客户端中称「虚拟网卡模式」）会在操作系统中创建一张虚拟网络接口，并结合路由表配置，把**被路由到该虚拟网卡的 TCP/UDP 流量**在系统网络层导入代理客户端，再由客户端按 [分流规则](routing-rules.md) 决定直连或转发。具体哪些网段/应用被接管仍取决于客户端路由与排除规则配置。

> 手机端（Android / iOS）没有传统桌面「系统代理」概念，手机上的代理客户端通过系统 VPN 接口工作，其原理本质上就类似桌面端的 TUN 模式。

## 什么情况下应该开启 TUN 模式？

- 使用 **命令行工具**（`git`、`brew`、`npm`、`docker`、终端 AI CLI 等）时不想逐个配置环境变量；
- 玩海外联机游戏、使用 Discord 语音或其他大量依赖 UDP 的桌面软件；
- 某些桌面 App（如 Telegram、微软商店、特定客户端）无视 [系统代理](system-proxy.md) 无法联网时。

## 开启 TUN 模式的注意事项

1. **需要系统高权限授权**：创建虚拟网卡与修改路由需要较高权限，不同客户端的授权机制不同——例如 Clash Verge Rev 通常通过内置的 **服务模式（Service Mode）** 提权，Surge 通过系统辅助组件授权，其他客户端可能需要以管理员身份运行或输入系统密码。
2. **开启 TUN 后通常无需再同时开系统代理**：两者同时开启一般不会致命，但为减少冗余转发和端口冲突，开 TUN 时建议关闭系统代理（除非个别软件明确需要）。
3. **不要与其他 VPN / 加速器同时开启**：如果你需要连接公司内网 VPN（如 OpenVPN、WireGuard、Cisco AnyConnect），请先临时关闭 TUN 模式，否则容易出现路由表打架导致断网。

---

## 🔗 相关文章

- [进阶使用 · 什么是系统代理（System Proxy）？](system-proxy.md)
- [常见问题 · 系统代理与 TUN 模式有什么区别？](../faq/system-proxy-vs-tun.md)
- [常见问题 · 为什么部分软件没有走代理？](../faq/some-apps-bypass-proxy.md)

← 上一篇：[系统代理](system-proxy.md) ｜ 下一篇：[全局代理模式](global-mode.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/advanced/tun-mode/](https://vpspo.net/help/advanced/tun-mode/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回进阶使用](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
