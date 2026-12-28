[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [进阶使用](README.md)

# 什么是策略组（Proxy Groups）？

> 看懂 Clash Verge、FlClash、Surge 等客户端里密密麻麻的「默认代理」「ChatGPT」「流媒体」「漏网之鱼」策略组分别控制什么流量。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/advanced/proxy-groups/](https://vpspo.net/help/advanced/proxy-groups/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是策略组？](#什么是策略组)
- [常见的四种策略组类型](#常见的四种策略组类型)
- [新手最容易忽略的细节](#新手最容易忽略的细节)

</details>

## 什么是策略组？

打开 Clash Verge、FlClash、Bettbox 或 Surge 的「代理」页面时，你会发现节点并不是平铺成一长条，而是被分成许多折叠卡片（如 **默认代理、自动选择、故障转移、ChatGPT/AI、YouTube、Netflix、漏网之鱼**）——这些卡片就是 **策略组（Proxy Groups）**。

策略组把 [分流规则](routing-rules.md) 与具体节点解耦：**规则决定「某个网站归哪个策略组管」，而你只需在对应策略组里决定「这个组用哪个节点」。**

## 常见的四种策略组类型

1. **手动选择（Selector / Select）**：由你手动点选一个节点或其他子策略组（如「默认代理」「AI 平台」「流媒体」）。
2. **自动测速优选（URL-Test / Auto）**：客户端按配置中的 `interval` / `tolerance` 等参数测试节点延迟，在延迟差异超出容差或节点失效时切换至更优节点（详见 [自动选择节点](auto-select.md)）。
3. **故障转移（Fallback）**：按预设优先级顺序使用排在最前的可用节点；当前节点异常时顺延切往备用节点，当更高优先级节点恢复并通过检测后，客户端通常也会按优先级回切。
4. **负载均衡（Load-Balance）**：按配置策略（例如 `round-robin` 轮询或 `consistent-hashing` 一致性哈希）将流量分配到多个节点；采用轮询等会变化出口 IP 的策略时，**不建议**用于对出口一致性敏感的登录会话或 AI 服务。

## 新手最容易忽略的细节

如果你在「默认代理」切了美国节点，但打开 ChatGPT 依然走香港节点报错，请往下翻一翻：你的配置里大概率有一个独立的 **「AI / OpenAI / ChatGPT」策略组**，需要单独把它改成日本或美国节点！

---

## 🔗 相关文章

- [进阶使用 · 自动选择节点（自动测速与故障转移）怎么用？](auto-select.md)
- [进阶使用 · 分流规则是什么？怎么工作？](routing-rules.md)
- [进阶使用 · 如何科学切换节点？](node-switching.md)

← 上一篇：[节点切换](node-switching.md) ｜ 下一篇：[自动选择节点](auto-select.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/advanced/proxy-groups/](https://vpspo.net/help/advanced/proxy-groups/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回进阶使用](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
