[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识节点](README.md)

# Hysteria2 协议详解

> 介绍基于 UDP/QUIC 的 Hysteria2，说明拥塞控制、丢包和 UDP 网络策略如何影响可用性与传输表现。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/nodes/hysteria2/](https://vpspo.net/help/nodes/hysteria2/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 4 节，点击展开）</summary>

- [什么是 Hysteria2（Hy2）？](#什么是-hysteria2hy2)
- [它的核心优势在哪里？](#它的核心优势在哪里)
- [你必须知道的限制与风险](#你必须知道的限制与风险)
- [实用建议](#实用建议)

</details>

## 什么是 Hysteria2（Hy2）？

**Hysteria2**（常简写为 `Hy2`）是一种建立在 **UDP / QUIC** 之上的现代代理协议，重点针对高丢包、高延迟公网环境优化传输表现。它支持按配置的带宽参数启用 Brutal 拥塞控制（当未配置固定带宽参数或按特定模式运行时，也可能使用 BBR 等其他拥塞控制策略），并采用类 HTTP/3 的 QUIC 传输形态。

## 它的核心优势在哪里？

Hysteria2 的传输表现取决于拥塞控制、可用带宽和往返时延等条件。在部分丢包链路上，它可能获得较好的吞吐量。要判断是否适合自己的网络，可在同一时段和相近线路条件下对比下载速度、延迟及断流情况。

## 你必须知道的限制与风险

Hysteria2 并不是「万能加速器」，它有几个非常现实的局限：

1. **部分网络可能对 UDP 限速或阻断**：不同地区运营商宽带、校园网或企业防火墙对 UDP 流量策略不同，部分环境下可能出现 Hysteria2 限速或无法建立连接（需结合自身实测判断，不可从个案泛化）。
2. **并非越快越省资源**：激进发包策略在高丢包拥堵链路上可能带来更多重传流量。
3. **老客户端不兼容**：需要明确支持 Hysteria2 的客户端版本（具体支持版本以各客户端官方发布说明为准）。

## 实用建议

- 即使能正常建立连接，也要观察持续播放时的卡顿和实际用量。
- 如果在公司 Wi-Fi、校园网或某运营商宽带下发现 Hy2 节点频繁断流或打不开网页，建议直接切换到同机场的 TCP 类协议节点（如 Shadowsocks、Trojan、VLESS）。

---

## 🔗 相关文章

- [认识节点 · TUIC 协议详解](tuic.md)
- [认识节点 · 什么是代理协议？](what-is-protocol.md)
- [认识节点 · 直连节点是什么意思？](direct-line.md)
- [常见问题 · 为什么测速正常但实际使用卡顿？](../faq/fast-speedtest-but-laggy.md)

← 上一篇：[Shadowsocks](shadowsocks.md) ｜ 下一篇：[Trojan](trojan.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/nodes/hysteria2/](https://vpspo.net/help/nodes/hysteria2/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识节点](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
