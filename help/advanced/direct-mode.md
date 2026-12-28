[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [进阶使用](README.md)

# 什么是直连模式（Direct）？

> 解释直连模式（Direct）的作用、它与彻底关闭代理的区别，以及在排查本地网络故障与使用国内特定软件时的实用价值。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/advanced/direct-mode/](https://vpspo.net/help/advanced/direct-mode/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

## 什么是直连模式？

在 **直连模式（Direct / 全部直连）** 下，代理客户端虽然仍在运行，但 **进入该客户端接管范围的流量均不再经由远程代理节点转发**，而是直接通过本地网络发出。

## 直连模式有什么实际用处？

1. **辅助区分「本地网络/DNS 问题」与「代理节点问题」**：遇到上网异常时，可先切到直连模式测试常见国内站点；若直连下依然无法访问，需排查本地宽带、Wi-Fi、路由器或 DNS 设置（单个国内站点失败不能单独等同于宽带断网，建议同时测试多个目标或检查系统网络状态）。
2. **临时绕开代理节点转发**：进行本地宽带测速或访问对代理节点敏感的服务时，可临时切到直连模式；但若需要避免任何客户端代理配置或虚拟网卡介入，**直接关闭系统代理 / TUN / VPN 开关**会比仅切换为直连模式更彻底。

> 如果你暂时完全不需要代理，直接关闭客户端的系统代理 / VPN 开关通常比一直挂着直连模式更省电、更干净。

---

## 🔗 相关文章

- [进阶使用 · 什么是规则代理模式（Rule）？](rule-mode.md)
- [进阶使用 · 什么是全局代理模式（Global）？](global-mode.md)
- [常见问题 · 为什么节点无法连接？](../faq/cannot-connect-node.md)

← 上一篇：[规则代理模式](rule-mode.md) ｜ 下一篇：[节点切换](node-switching.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/advanced/direct-mode/](https://vpspo.net/help/advanced/direct-mode/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回进阶使用](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
