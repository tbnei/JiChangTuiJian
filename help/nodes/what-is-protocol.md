[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识节点](README.md)

# 什么是代理协议？

> 零基础理解代理协议的作用，横向对比 VLESS、AnyTLS、Shadowsocks、Hysteria2、Trojan、VMess 与 TUIC 的核心差异。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/nodes/what-is-protocol/](https://vpspo.net/help/nodes/what-is-protocol/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是代理协议？](#什么是代理协议)
- [主流代理协议速览对比](#主流代理协议速览对比)
- [选节点时记住一条铁律](#选节点时记住一条铁律)

</details>

## 什么是代理协议？

**代理协议** 是客户端与代理服务器之间约定的 **通信格式、认证方式与传输封装规则**。只有客户端版本与服务端配置支持兼容的协议及传输层参数，双方才能正常握手并转发数据（加密既可发生在协议层，也可由外层 TLS/QUIC 等传输层承担）。

## 主流代理协议速览对比

| 协议名称 | 常见底层传输 | 核心特点 | 客户端支持概览（以具体版本为准） |
| --- | --- | --- | --- |
| [Shadowsocks (SS)](shadowsocks.md) | TCP / UDP | 结构轻量、性能开销低，常见于中转与专线节点 | 生态最广（SS-2022 需较新版本） |
| [Trojan](trojan.md) | TCP + TLS | 依托标准 TLS 传输加密，机制成熟 | 主流客户端广泛支持 |
| [VLESS](vless.md) | TCP/WS/gRPC + TLS/REALITY | 常见配置去除了协议层重复加密，依赖外层传输加密 | 需支持对应参数的新版客户端 |
| [VMess](vmess.md) | TCP/WS + 可选 TLS | V2Ray 经典协议，常见实现依赖系统时间准确（约 90 秒内） | 主流客户端广泛支持 |
| [AnyTLS](anytls.md) | TCP + TLS | 较新协议，支持填充策略与会话复用 | 需明确支持 AnyTLS 的新版客户端 |
| [Hysteria2](hysteria2.md) | UDP / QUIC | 支持 Brutal 等拥塞控制，受 UDP 网络策略影响 | 较新版本主流客户端多已支持 |
| [TUIC](tuic.md) | UDP / QUIC | 基于 QUIC 的轻量协议，同样依赖 UDP 畅通 | 部分较新版本主流客户端支持 |

## 选节点时记住一条铁律

**不要迷信单一协议名称。** 协议决定「兼容性」与「特定网络环境下的适配方式」，真正决定你上网快不快、稳不稳、能不能解锁 AI 和流媒体的，是 **线路架构、服务器带宽余量与出口 IP 质量** 的综合表现。

---

## 🔗 相关文章

- [认识节点 · VLESS 协议详解](vless.md)
- [认识节点 · Shadowsocks（SS）协议详解](shadowsocks.md)
- [认识节点 · Hysteria2 协议详解](hysteria2.md)
- [认识节点 · Trojan 协议详解](trojan.md)
- [认识节点 · AnyTLS 协议详解](anytls.md)

← 上一篇：[什么是订阅链接](what-is-subscription.md) ｜ 下一篇：[节点地区与实际出口地区](region-vs-exit.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/nodes/what-is-protocol/](https://vpspo.net/help/nodes/what-is-protocol/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识节点](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
