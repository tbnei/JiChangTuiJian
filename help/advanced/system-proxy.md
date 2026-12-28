[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [进阶使用](README.md)

# 什么是系统代理（System Proxy）？

> 解释 Windows 与 macOS 上「系统代理」的工作机制、优点（配置轻量、权限受系统策略影响）以及它为何无法接管部分命令行或游戏流量。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/advanced/system-proxy/](https://vpspo.net/help/advanced/system-proxy/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是系统代理？](#什么是系统代理)
- [系统代理的优点](#系统代理的优点)
- [系统代理的局限（为什么有些软件不走代理？）](#系统代理的局限为什么有些软件不走代理)

</details>

## 什么是系统代理？

**系统代理（System Proxy）** 是桌面操作系统（Windows / macOS）原生提供的一项网络设置开关。当你在 Clash Verge、FlClash、Bettbox 或 Surge 中打开「系统代理」时，客户端会帮你在操作系统里填入本地代理地址（例如 `127.0.0.1:7897`）。

此后，凡是 **主动遵守操作系统代理设置** 的软件（如 Chrome、Edge、Safari、Firefox 等主流浏览器以及大部分标准桌面应用），会按系统配置将符合条件的请求交给客户端，绕过列表和应用自设代理可能改变结果。

![Windows 手动设置系统代理界面（127.0.0.1:7897 本地环回示例）](../assets/clash-verge-win-sysproxy.png)

*Windows 手动设置系统代理界面（127.0.0.1:7897 本地环回示例）*

## 系统代理的优点

- **配置轻量**：在允许用户修改代理设置的设备上通常可直接切换，受管理设备可能需要管理员授权，不需要安装系统内核级虚拟网卡驱动。
- **兼容性冲突少**：对本地局域网共享、企业内网 VPN、虚拟机网卡的干扰通常小于 TUN 模式。

## 系统代理的局限（为什么有些软件不走代理？）

系统代理只是操作系统发出的「温和建议」，**并不强制接管底层全部流量**。以下程序常常会无视系统代理、直接联网：

- Windows 命令行（PowerShell / CMD / Git / `curl` / Python `pip` / WSL）；
- 多数 PC 游戏与游戏联机平台；
- 部分使用底层 Socket 或 UDP 通信的桌面客户端（如部分 UWP 应用、语音软件）。

遇到上述程序不走代理时，有两种解决思路：要么在对应软件内部手动填写本地代理端口，要么在客户端直接开启 [TUN 模式](tun-mode.md) 按路由规则接管相应流量（详见 [系统代理与 TUN 模式的区别](../faq/system-proxy-vs-tun.md)）。

---

## 🔗 相关文章

- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](tun-mode.md)
- [常见问题 · 系统代理与 TUN 模式有什么区别？](../faq/system-proxy-vs-tun.md)
- [常见问题 · 为什么部分软件没有走代理？](../faq/some-apps-bypass-proxy.md)

← 上一篇：[分流规则](routing-rules.md) ｜ 下一篇：[TUN 模式](tun-mode.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/advanced/system-proxy/](https://vpspo.net/help/advanced/system-proxy/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回进阶使用](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
