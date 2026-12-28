[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [进阶使用](README.md)

# 自动选择节点（自动测速与故障转移）怎么用？

> 对比 URL-Test 自动测速选优与 Fallback 故障转移两种自动切点机制的优缺点，告诉你何时适合开启自动选点、何时应该手动固定节点。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/advanced/auto-select/](https://vpspo.net/help/advanced/auto-select/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [「自动选择」是怎么工作的？](#自动选择是怎么工作的)
- [自动测速（URL-Test） vs 故障转移（Fallback）](#自动测速url-test-vs-故障转移fallback)
- [什么场景建议谨慎使用自动切换？](#什么场景建议谨慎使用自动切换)

</details>

## 「自动选择」是怎么工作的？

当你把主策略组指向 **「自动选择（URL-Test / Auto）」** 时，客户端会依据配置中的健康检查参数（如探测间隔 `interval`、延迟容差 `tolerance`、按需懒检测 `lazy` 等）定期向组内节点发送探测请求，在延迟差距超过容差或当前节点失效时切换至更优的可用节点（并非每次探测都机械地切换到绝对最低毫秒值）。

## 自动测速（URL-Test） vs 故障转移（Fallback）

- **自动测速（URL-Test）**：优先追求更低探测延迟，但当多个节点延迟波动且超过容差阈值时，出口 IP 可能在不同节点间切换。
- **故障转移（Fallback）**：按配置文件中的优先级顺序检测节点，当前高优先级节点不可用时顺延切换至备用节点；但**当排在更前面的高优先级节点恢复可用且下一次健康检查通过时，Fallback 也可能自动回切回更靠前的节点**。

## 什么场景建议谨慎使用自动切换？

- **使用 AI 平台、金融/跨境业务后台或对会话连续性敏感的联机服务时**：如果出口地区或 IP 在使用期间频繁变化，可能增加风控验证或连接中断的风险。
- **建议做法**：
  - 日常网页浏览或普通视频观看，可按个人偏好选用 URL-Test 或 Fallback；
  - 对出口地区稳定性要求较高的业务策略组，建议 **手动固定一个经过实测、地区符合要求的稳定节点**。

---

## 🔗 相关文章

- [进阶使用 · 什么是策略组（Proxy Groups）？](proxy-groups.md)
- [进阶使用 · 如何科学切换节点？](node-switching.md)
- [常见问题 · 为什么某个节点无法使用 ChatGPT？](../faq/node-cannot-use-chatgpt.md)

← 上一篇：[策略组](proxy-groups.md) ｜ 下一篇：[订阅更新](subscription-update.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/advanced/auto-select/](https://vpspo.net/help/advanced/auto-select/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回进阶使用](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
