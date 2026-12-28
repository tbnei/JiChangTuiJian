[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [常见问题](README.md)

# 更换机场后如何导入新的订阅？

> 指导新手在更换或新增备用机场时，如何在通用客户端里正确添加、切换与清理旧配置，避免多订阅混淆或继续连着过期节点。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/faq/switch-airport-import/](https://vpspo.net/help/faq/switch-airport-import/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

## 更换机场需要卸载重装客户端吗？

如果当前客户端支持新订阅的配置格式和协议，通常可以直接新增配置。若服务要求专属客户端，或现有版本无法解析新格式，请先确认兼容方案。

## 正确切换步骤

1. **复制新机场的对应格式订阅链接**：登录新机场用户中心，按客户端类型复制 Clash / Surge / Shadowrocket 订阅链接。
2. **在客户端「订阅 / 配置」页新增导入**：直接新建一条订阅配置，粘贴新链接并等待下载成功。
3. **点击选中并激活新配置**：
  - 在 Clash Verge / FlClash / Bettbox / ClashMeta / Stash 中，务必把当前选中高亮项切换到新配置；
  - 在 Shadowrocket 中展开新机场分组并点选新节点（左侧出现圆点标记）。
4. **重新进入「代理」页选择目标节点**：由于不同机场的策略组名称不同，切换订阅后记得确认策略组里选中了延迟正常的节点，并保持「规则模式」。
5. **按需清理已过期的旧订阅**：如果旧机场已经弃用，建议在「订阅/配置」页面删除旧配置卡片，避免列表杂乱或误切回过期线路；如果旧机场是 [不限时备用套餐](../airports/non-expiring-plan.md)，则直接保留即可。

> 若旧机场使用的是**专属客户端**，请先彻底关闭并退出旧专属客户端（取消其系统代理/开机自启），再启用新客户端，防止两者冲突。

---

## 🔗 相关文章

- [常见问题 · 为什么导入订阅后没有节点？](no-nodes-after-import.md)
- [进阶使用 · 订阅更新怎么用？多久需要更新一次？](../advanced/subscription-update.md)
- [认识机场 · 什么是不限时套餐（按量套餐）？](../airports/non-expiring-plan.md)

← 上一篇：[为什么流量消耗与实际下载量不一致？](traffic-usage-mismatch.md) ｜ 下一篇：[如何安全管理自己的订阅链接？](manage-subscription-safely.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/faq/switch-airport-import/](https://vpspo.net/help/faq/switch-airport-import/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回常见问题](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
