[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识节点](README.md)

# 什么是订阅链接？

> 通俗解释订阅链接（Subscription URL）的作用、与单个节点链接的区别、客户端如何自动同步节点，以及链接泄露的风险防范。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/nodes/what-is-subscription/](https://vpspo.net/help/nodes/what-is-subscription/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是订阅链接？](#什么是订阅链接)
- [为什么大家都在用订阅链接，而不是手动填节点？](#为什么大家都在用订阅链接而不是手动填节点)
- [订阅链接的安全红线](#订阅链接的安全红线)

</details>

## 什么是订阅链接？

**订阅链接（Subscription URL）** 是机场为你的账号生成的一条供客户端拉取配置的动态网址（安全起见应优先确认采用 **`https://` 加密传输**，避免明文 HTTP 暴露令牌）。它本身**不是单个节点**，而是按格式下发节点列表的在线配置入口——根据订阅类型与客户端格式不同，既可能仅包含节点列表，也可能同时包含分流规则与策略组（托管配置）。

## 为什么大家都在用订阅链接，而不是手动填节点？

- **批量导入节点**：客户端会加载订阅实际返回且可以解析的条目。可见节点还取决于套餐权限和过滤设置，耗时受网络和配置规模影响。
- **机场换 IP 或加新节点时一键同步**：当某条线路维护或机场新增地区时，你只需在客户端点击「更新订阅」，清单就会自动刷新，无需手工一条条删改。

## 订阅链接的安全红线

订阅链接里通常内嵌了你的个人身份令牌（Token）：

- **谁拿到你的订阅链接，谁就能直接导入并使用你的套餐流量**（甚至无需知道你的机场登录密码）。
- 因此 **绝不要把订阅链接发到群聊、论坛、测速网站或截图里**；如果不慎泄露，应立即登录机场官网点击 **「重置订阅链接」** 使旧链接作废（详见 [如何安全管理自己的订阅链接？](../faq/manage-subscription-safely.md)）。

---

## 🔗 相关文章

- [认识节点 · 什么是节点？](what-is-node.md)
- [常见问题 · 订阅链接和节点有什么区别？](../faq/subscription-vs-node.md)
- [常见问题 · 如何安全管理自己的订阅链接？](../faq/manage-subscription-safely.md)
- [进阶使用 · 订阅更新怎么用？多久需要更新一次？](../advanced/subscription-update.md)

← 上一篇：[什么是节点](what-is-node.md) ｜ 下一篇：[什么是代理协议](what-is-protocol.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/nodes/what-is-subscription/](https://vpspo.net/help/nodes/what-is-subscription/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识节点](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
