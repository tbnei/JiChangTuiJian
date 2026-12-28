[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识节点](README.md)

# TUIC 协议详解

> 介绍基于 QUIC 的轻量代理协议 TUIC 的特点、0-RTT 低延迟握手思路、与 Hysteria2 的异同以及 UDP 网络限制注意事项。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/nodes/tuic/](https://vpspo.net/help/nodes/tuic/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是 TUIC 协议？](#什么是-tuic-协议)
- [TUIC 与 Hysteria2 的区别](#tuic-与-hysteria2-的区别)
- [使用前提与局限](#使用前提与局限)

</details>

## 什么是 TUIC 协议？

**TUIC** 是一种基于 **QUIC（UDP）** 的代理协议，目标是最大化利用 QUIC 协议原生的多路复用、0-RTT 快速建连以及 UDP 原生转发能力，尽量减少额外协议封装带来的延迟。

## TUIC 与 Hysteria2 的区别

两者都运行在 UDP / QUIC 之上，但侧重点略有不同：

- **[Hysteria2](hysteria2.md)**：支持基于设定带宽的 Brutal 拥塞控制，重点面向高丢包公网吞吐场景。
- **TUIC**：在常见实现与配置中多采用 BBR 等拥塞控制策略，并可结合 QUIC 多路复用与可选 0-RTT 特性；实际握手延迟、吞吐和流量开销受服务端/客户端实现、配置参数及网络丢包率共同影响，并非天然保证更低延迟或更少冗余流量。

## 使用前提与局限

1. **同样受限于 UDP 网络环境**：在封禁或大幅限制 UDP 的校园网、企业网或晚高峰 UDP QoS 地区，TUIC 可能出现断连或明显降速。
2. **客户端版本要求**：核对具体内核、TUIC 版本和订阅格式。Clash Verge Rev、FlClash、Bettbox 等客户端的版本与内核实现可能不同。

---

## 🔗 相关文章

- [认识节点 · Hysteria2 协议详解](hysteria2.md)
- [认识节点 · 什么是代理协议？](what-is-protocol.md)
- [常见问题 · 为什么节点无法连接？](../faq/cannot-connect-node.md)

← 上一篇：[VMess](vmess.md) ｜ 下一篇：[直连节点](direct-line.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/nodes/tuic/](https://vpspo.net/help/nodes/tuic/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识节点](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
