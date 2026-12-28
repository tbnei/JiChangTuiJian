[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识节点](README.md)

# 什么是共享 IP？

> 解释多名用户共用出口 IP 的含义，分析费用、访问验证和站点风控的影响因素。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/nodes/shared-ip/](https://vpspo.net/help/nodes/shared-ip/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是共享 IP？](#什么是共享-ip)
- [共享 IP 带来的典型现象](#共享-ip-带来的典型现象)
- [遇到共享 IP 被风控时怎么办？](#遇到共享-ip-被风控时怎么办)

</details>

## 什么是共享 IP？

**共享 IP** 指多个用户在访问外部站点时使用同一出口 IP。共享规模与服务配置有关。

## 共享 IP 带来的典型现象

- **成本分摊**：用户可分摊出口资源费用。套餐价格还取决于线路、流量配额及服务质量。
- **访问验证**：同一出口出现较多异常请求时，部分站点可能增加验证。是否触发还与账号、设备和站点策略有关。

## 遇到共享 IP 被风控时怎么办？

1. **切换同机场其他地区/编号节点**：例如香港节点无法访问 AI 时，优先切换到日本、新加坡、台湾或美国节点（详见 [为什么某个节点无法使用 ChatGPT？](../faq/node-cannot-use-chatgpt.md)）。
2. **查看 VPSPO 实测的 IP 纯净度数据**：在 [机场测评](https://vpspo.net/) 中对比各机场实测的 IPPure、CleanIP、CoffeeIP 与 Scamalytics 评分（解读见 [IP 纯净度指标](../metrics/ip-purity.md)）。
3. 如涉及极其敏感的海外银行、跨境店铺运营等强风控业务，共享机场节点本身并不合适，需要评估 [独享 IP](dedicated-ip.md) 方案。

---

## 🔗 相关文章

- [认识节点 · 什么是独享 IP？](dedicated-ip.md)
- [认识测评指标 · IP 纯净度怎么看？](../metrics/ip-purity.md)
- [常见问题 · 为什么某个节点无法使用 ChatGPT？](../faq/node-cannot-use-chatgpt.md)

← 上一篇：[广播 IP](broadcast-ip.md) ｜ 下一篇：[独享 IP](dedicated-ip.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/nodes/shared-ip/](https://vpspo.net/help/nodes/shared-ip/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识节点](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
