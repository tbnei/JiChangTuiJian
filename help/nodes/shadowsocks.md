[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识节点](README.md)

# Shadowsocks（SS）协议详解

> 介绍历史最悠久、生态兼容性最广的 Shadowsocks（SS / SS-2022）加密代理协议，解释为什么众多专线机场依然广泛使用 SS。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/nodes/shadowsocks/](https://vpspo.net/help/nodes/shadowsocks/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是 Shadowsocks（SS）？](#什么是-shadowsocksss)
- [为什么很多成熟机场至今仍在使用 SS？](#为什么很多成熟机场至今仍在使用-ss)
- [适用边界与注意事项](#适用边界与注意事项)

</details>

## 什么是 Shadowsocks（SS）？

**Shadowsocks**（常简称 **SS**）是一种诞生很早、结构非常简洁的开源加密代理协议。它基于 SOCKS5 代理思路演进而来，通过在本地客户端与远程服务器之间建立对称加密连接（现代部署普遍使用 `AEAD` 加密算法或升级版的 **Shadowsocks 2022**）转发网络流量。

## 为什么很多成熟机场至今仍在使用 SS？

不少新手看到节点标着 `SS` 会误以为它「过时了」或「不安全」，这是一个典型误解：

1. **客户端生态非常广泛**：在常见桌面、手机、路由器客户端中，Shadowsocks（尤其是传统 AEAD 算法）的支持度极高；不过较新的 `Shadowsocks 2022` 算法仍需对应较新版本的客户端支持。
2. **协议开销小、性能表现好**：在中转节点或专线传输场景下，节点之间往往不依赖复杂的应用层伪装逻辑，Shadowsocks 简洁的加密封装有助于在高吞吐并发时保持较低 CPU 占用。
3. **AEAD 与 SS-2022 补强安全性**：相比极早期的旧流加密算法，现代常见部署使用的 AEAD（如 `aes-128-gcm`、`chacha20-ietf-poly1305`）及部分服务采用的 `2022-blake3-*` 算法具备认证加密防篡改能力。

## 适用边界与注意事项

- 在 **普通公网直连** 场景下，裸露的传统 SS 相比带标准 TLS 特征的协议更容易受到复杂公网干扰；因此直连场景常见 VLESS / Trojan / Hysteria2，而中转与专线机场中 Shadowsocks 依然非常普及。
- 再次提醒：**协议只是传输封装方式**，不能单凭「SS 还是 VLESS」判断一家机场的快慢与好坏，应结合实测延迟、带宽、稳定性与线路架构综合评估。

---

## 🔗 相关文章

- [认识节点 · 什么是代理协议？](what-is-protocol.md)
- [认识节点 · 专线节点是什么意思？](dedicated-line.md)
- [认识节点 · 什么是 IPLC 专线？](iplc.md)
- [认识节点 · 什么是 IEPL 专线？](iepl.md)

← 上一篇：[AnyTLS](anytls.md) ｜ 下一篇：[Hysteria2](hysteria2.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/nodes/shadowsocks/](https://vpspo.net/help/nodes/shadowsocks/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识节点](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
