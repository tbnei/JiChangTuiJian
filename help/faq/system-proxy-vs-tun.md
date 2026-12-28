[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [常见问题](README.md)

# 系统代理与 TUN 模式有什么区别？

> 一张表看懂桌面端系统代理（System Proxy）与 TUN 虚拟网卡模式在接管范围、权限需求、UDP 支持与使用场景上的常见区别。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/faq/system-proxy-vs-tun/](https://vpspo.net/help/faq/system-proxy-vs-tun/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

## 一张表看懂两者核心区别

| 对比维度 | [系统代理（System Proxy）](../advanced/system-proxy.md) | [TUN 模式（虚拟网卡）](../advanced/tun-mode.md) |
| --- | --- | --- |
| **工作层级** | 应用层（通过系统设置告知支持代理的软件） | 操作系统网络层（按路由和排除项接管流量） |
| **接管范围** | 主流浏览器及遵守系统代理的桌面软件 | 可覆盖更多应用，UDP 还需内核和节点支持 |
| **权限要求** | 取决于系统权限与管理策略 | 通常需要管理员权限 / 安装服务模式 |
| **资源占用** | 极低 | 略高（需处理系统级网卡封包） |
| **与其他 VPN 兼容性** | 较友好 | 容易与公司 VPN / 加速器产生路由冲突 |

## 新手怎么选最省心？

- **平时主要用浏览器上网、查资料、看视频**：应用遵循系统设置时，可先试 **系统代理**。
- **需要让终端（Git / CLI）、PC 游戏、微软商店或某个不走系统代理的桌面 App 走代理**：开启 **TUN 模式**（开启时一般建议顺手关掉系统代理，避免多余转发）。

> 记住：**系统代理和 TUN 解决的是「哪些软件的流量能进客户端」，而规则/全局模式解决的是「进了客户端之后走直连还是走节点」**，这两组开关属于不同维度，不要混淆！

---

## 🔗 相关文章

- [进阶使用 · 什么是系统代理（System Proxy）？](../advanced/system-proxy.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../advanced/tun-mode.md)
- [常见问题 · 为什么部分软件没有走代理？](some-apps-bypass-proxy.md)

← 上一篇：[为什么测速正常但实际使用卡顿？](fast-speedtest-but-laggy.md) ｜ 下一篇：[为什么某个节点无法使用 ChatGPT？](node-cannot-use-chatgpt.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/faq/system-proxy-vs-tun/](https://vpspo.net/help/faq/system-proxy-vs-tun/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回常见问题](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
