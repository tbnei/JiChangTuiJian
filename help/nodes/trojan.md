[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识节点](README.md)

# Trojan 协议详解

> 介绍经典 TLS 代理协议 Trojan 的工作原理、高兼容性特点，以及它在中转与直连节点中的常见应用场景。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/nodes/trojan/](https://vpspo.net/help/nodes/trojan/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是 Trojan 协议？](#什么是-trojan-协议)
- [主要特点](#主要特点)
- [常见误解](#常见误解)

</details>

## 什么是 Trojan 协议？

**Trojan** 是一种将代理流量封装在标准 **TLS（HTTPS 同款加密协议）** 中的轻量级代理协议。它的核心思路非常直白：不在协议内部做复杂花哨的自定义加密，而是让连接外观尽可能贴近正常的 HTTPS 网页访问，并且服务器在收到非授权普通请求时可以回落展示正常网站内容。

## 主要特点

- **客户端支持**。核对客户端内核支持的协议、传输选项和订阅格式，同一软件的不同版本可能存在差异。
- **身份核验**。标准 TLS 连接通常使用证书核验服务端，代理服务对用户凭证的检查是另一个环节。
- **线路类型**。直连和中转节点都可以使用该协议。判断连接稳定性还要考虑链路和负载。

## 常见误解

- Trojan 和 VLESS-TLS、AnyTLS 同属基于 TLS 的代理协议家族，彼此在细节实现和扩展特性上有所不同，但 **协议本身并不决定节点带宽上限**。
- 使用 Trojan 节点时，如果你的设备系统时间偏差极大，或客户端未正确信任证书配置，可能会触发 TLS 握手失败（详见 [为什么节点无法连接？](../faq/cannot-connect-node.md)）。

---

## 🔗 相关文章

- [认识节点 · VLESS 协议详解](vless.md)
- [认识节点 · AnyTLS 协议详解](anytls.md)
- [认识节点 · Shadowsocks（SS）协议详解](shadowsocks.md)
- [认识节点 · 什么是代理协议？](what-is-protocol.md)

← 上一篇：[Hysteria2](hysteria2.md) ｜ 下一篇：[VMess](vmess.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/nodes/trojan/](https://vpspo.net/help/nodes/trojan/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识节点](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
