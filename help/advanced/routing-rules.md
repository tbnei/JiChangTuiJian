[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [进阶使用](README.md)

# 分流规则是什么？怎么工作？

> 通俗讲清代理客户端中「分流规则（Rule）」如何按域名、IP 段自动决定国内直连、海外走代理或屏蔽广告，以及为何推荐长期使用分流。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/advanced/routing-rules/](https://vpspo.net/help/advanced/routing-rules/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 3 节，点击展开）</summary>

- [什么是分流规则？](#什么是分流规则)
- [规则匹配的基本顺序](#规则匹配的基本顺序)
- [新手需要自己手写规则吗？](#新手需要自己手写规则吗)

</details>

## 什么是分流规则？

**分流规则** 就是客户端内置的一份「交通指挥清单」。当你访问任何一个网址或打开任何 App 时，客户端会按顺序检查这份清单，决定这条流量该走哪条路：

- **常见直连示例**（例如配置中收录的国内域名/IP）→ **直连（DIRECT）**，直接走本地宽带；
- **常见海外示例**（例如配置中收录的 Google、YouTube、GitHub 等）→ **代理（Proxy）**，转发至指定策略组；
- **特定业务分组**（例如 AI 服务、流媒体等）→ 按配置转发到对应的 [策略组](proxy-groups.md)；
- **广告或跟踪域名（可选）** → **拦截（REJECT）**。

> [!NOTE]
> 注意：以上均为典型配置示例，具体某域名或 App 是否命中规则取决于当前订阅配置实际包含的规则集与匹配顺序。

![Clash Verge Rev 自定义分流规则编辑面板](../assets/clash-verge-add-rules.png)

*Clash Verge Rev 自定义分流规则编辑面板*

以 Clash Verge Rev 为例，添加单条自定义规则的常见步骤为：1) 选择规则类型（如 `DOMAIN-SUFFIX` 域名后缀）；2) 填入目标域名或关键字；3) 指定代理策略（如 `DIRECT` 或对应代理组）；4) 选择「添加前置规则」使其优先匹配（或按需添加后置规则）；5) 点击右下角「保存」使规则生效。

## 规则匹配的基本顺序

大多数客户端（Clash/Mihomo、Surge、Stash、Quantumult X）都遵循 **「从上到下，先命中先执行」** 原则：

1. 最顶部通常是精准域名规则（`DOMAIN` / `DOMAIN-SUFFIX` / `DOMAIN-KEYWORD`）；
2. 中间是按业务分类的规则集合（如 AI、流媒体、国内域名表）；
3. 接着是 IP 段规则（如 `GEOIP,CN,DIRECT` 判断中国大陆 IP 直连）；
4. 最底部是一条兜底规则（`MATCH` / `FINAL`，俗称「漏网之鱼」），用来决定前面都没匹配到的陌生海外网站默认走代理还是直连。

## 新手需要自己手写规则吗？

如果订阅已包含适用的分流规则，可以先用 [规则代理模式](rule-mode.md) 测试。只含节点的订阅需要另选兼容的规则配置。遇到分流错误时，先看日志中实际命中的规则，再决定是否修改。

---

## 🔗 相关文章

- [进阶使用 · 什么是规则代理模式（Rule）？](rule-mode.md)
- [进阶使用 · 什么是全局代理模式（Global）？](global-mode.md)
- [进阶使用 · 什么是策略组（Proxy Groups）？](proxy-groups.md)
- [客户端教程 · Clash Verge（Clash Verge Rev）Windows 使用教程](../clients/windows/clash-verge.md)

下一篇：[系统代理](system-proxy.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/advanced/routing-rules/](https://vpspo.net/help/advanced/routing-rules/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回进阶使用](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
