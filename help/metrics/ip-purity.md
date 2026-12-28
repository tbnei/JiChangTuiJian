[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识测评指标](README.md)

# IP 纯净度怎么看？

> 逐项解读 VPSPO 报告中的 IPPure、CleanIP、CoffeeIP、Scamalytics、Cloudflare 与 BGP 拓扑等独立 IP 质量数据库口径，避免误把单一分数绝对化。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/metrics/ip-purity/](https://vpspo.net/help/metrics/ip-purity/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是 IP 纯净度？](#什么是-ip-纯净度)
- [VPSPO 为什么同时展示多个 IP 数据库，而不是合成为一个总分？](#vpspo-为什么同时展示多个-ip-数据库而不是合成为一个总分)
- [正确阅读 IP 纯净度的三条原则](#正确阅读-ip-纯净度的三条原则)

</details>

## 什么是 IP 纯净度？

**IP 纯净度（IP 质量 / 风险评分）** 用来衡量某个代理节点出口 IP 在各大网络安全与风控数据库中的「信誉健康程度」。纯净度越差的 IP，在访问 Google、Cloudflare 保护的网站、ChatGPT、注册海外账号时，越容易遇到反复人机验证、403 拦截或直接拒绝服务。

## VPSPO 为什么同时展示多个 IP 数据库，而不是合成为一个总分？

因为不同第三方风控数据库的采集来源、评分方向与权重完全不同，强行混算成单一分数会掩盖真实差异。在 VPSPO 2.0 报告的 **「IP 质量数据库对照」** 模块中，我们并列展示各独立数据库的原始结果与截图：

- **IPPure**：展示该数据库的评分与标签（如机房/住宅、原生/广播等第三方识别标签，仅作参考，不能单独证明物理原生归属）。
- **CleanIP / CoffeeIP**：从各自维护的黑名单、代理识别库和风险维度给出独立参考分。
- **Scamalytics**：以风险/欺诈分值衡量该库评估的滥用风险（注意：Scamalytics 分数**越低**代表该库评估风险越低，而部分正向评分则是越高越好，阅读时请以各报告具体展示与库口径为准）。
- **Cloudflare 检测 & BGP 路由拓扑**：记录测试当下该出口在对应检测页的展示结果与上游 ASN 互联信息，不直接等同于所有业务站点的实际风控结论。

## 正确阅读 IP 纯净度的三条原则

1. **看「多数一致」而非单一数据库**：某个库把常见云厂商 IP 一刀切打高风险很常见，应结合 4 个数据库的整体趋势以及同报告里的 **AI / 流媒体实测结果** 一起判断。
2. **机场共享 IP 的评分是动态变化的**：今天干净的 IP，明天如果被大量用户滥用，评分也可能上升；反之机场更换干净落地 IP 后也会改善。
3. **机房 IP 天然比家宽更容易被标记**：日常浏览与看视频不必盲目追求 0 风险分；如果你高度依赖 ChatGPT、Claude 或注册海外服务，才需要重点筛选纯净度更好且 AI 实测通过的节点。

---

## 🔗 相关文章

- [认识节点 · 什么是数据中心 IP（机房 IP）？](../nodes/datacenter-ip.md)
- [认识节点 · 什么是家宽 IP（住宅 IP）？](../nodes/residential-ip.md)
- [认识测评指标 · AI 解锁指标怎么看？](ai-unlock.md)
- [常见问题 · 为什么某个节点无法使用 ChatGPT？](../faq/node-cannot-use-chatgpt.md)

← 上一篇：[YouTube 实播画质](youtube-playback.md) ｜ 下一篇：[AI 解锁](ai-unlock.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/metrics/ip-purity/](https://vpspo.net/help/metrics/ip-purity/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识测评指标](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
