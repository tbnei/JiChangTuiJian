[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [进阶使用](README.md)

# 什么是规则代理模式（Rule）？

> 解释日常常用的「规则代理模式（Rule / 配置 / Filter）」，说明它如何兼顾国内直连速度与海外精准分流。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/advanced/rule-mode/](https://vpspo.net/help/advanced/rule-mode/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是规则代理模式？](#什么是规则代理模式)
- [规则模式带来的核心体验](#规则模式带来的核心体验)
- [使用规则模式的注意事项](#使用规则模式的注意事项)

</details>

## 什么是规则代理模式？

**规则模式**（在不同客户端中分别叫 `规则 / Rule`、Shadowrocket 中的 `配置 / Config`、Quantumult X 中的 `规则分流 / Filter`、Surge 中的 `规则判定 / Rule-Based Proxy`）是 **适合按配置对不同目标采用不同策略的模式**。

## 规则模式带来的核心体验

- **按规则直连**：国内网站命中 DIRECT 时可用本地网络访问，是否命中要看已加载的规则和顺序。
- **按策略转发**：目标命中代理规则后，实际出口取决于该策略组当前选择。未命中时看兜底策略。
- **按应用细分出口**：通过配合 [策略组](proxy-groups.md)，可以同时实现「日常浏览走香港低延迟节点、ChatGPT 走美国/日本节点、Netflix 走新加坡解锁节点」，互不干扰、不用反复手动切来切去。

## 使用规则模式的注意事项

规则模式**只负责按当前加载的配置文件执行分流**，本身并不自动保证「国内一定直连、海外一定代理」。如果某个小众海外网站在规则模式下打不开、但临时切到 [全局模式](global-mode.md) 后恢复正常，可能原因包括：该域名未收录在当前规则集、命中了前置直连规则，或兜底规则（`MATCH` / `FINAL`）指向了直连。建议先在客户端「连接/日志」中核对该域名实际命中的规则，再有针对性地添加单条自定义规则或按需调整兜底策略——**盲目把兜底策略全部改为代理可能会连带改变其他未命中规则的流量走向并增加套餐流量消耗**。

---

## 🔗 相关文章

- [进阶使用 · 分流规则是什么？怎么工作？](routing-rules.md)
- [进阶使用 · 什么是全局代理模式（Global）？](global-mode.md)
- [进阶使用 · 什么是直连模式（Direct）？](direct-mode.md)
- [进阶使用 · 什么是策略组（Proxy Groups）？](proxy-groups.md)

← 上一篇：[全局代理模式](global-mode.md) ｜ 下一篇：[直连模式](direct-mode.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/advanced/rule-mode/](https://vpspo.net/help/advanced/rule-mode/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回进阶使用](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
