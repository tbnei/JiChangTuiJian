[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [常见问题](README.md)

# 为什么部分软件没有走代理？

> 解释为什么浏览器能翻墙但 Telegram、Git、终端、游戏或特定桌面软件却不走代理，并提供三种通用解决方案。

🕒 **内容更新**：`2026-12-26` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/faq/some-apps-bypass-proxy/](https://vpspo.net/help/faq/some-apps-bypass-proxy/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 4 节，点击展开）</summary>

- [为什么浏览器正常，别的软件却连不上？](#为什么浏览器正常别的软件却连不上)
  - [原因一：该软件本身不读取操作系统的「系统代理」设置](#原因一该软件本身不读取操作系统的系统代理设置)
  - [原因二：软件流量已进入客户端，但被「分流规则」判成了直连（DIRECT）](#原因二软件流量已进入客户端但被分流规则判成了直连direct)
  - [原因三（Android 手机端）：被「访问控制 / 分应用代理」排除了](#原因三android-手机端被访问控制-分应用代理排除了)

</details>

## 为什么浏览器正常，别的软件却连不上？

部分软件没有走代理，常见原因有三类：软件本身不遵循桌面「系统代理」、流量进入客户端后被分流规则判为直连，或移动端在「分应用代理/访问控制」中被排除。

### 原因一：该软件本身不读取操作系统的「系统代理」设置

桌面端的命令行工具（PowerShell、CMD、Git、`curl`、`pip`、`npm`）、部分 PC 游戏以及部分独立桌面客户端（具体默认行为随软件与版本而异）可能不读取 Windows/macOS 的 [系统代理](../advanced/system-proxy.md)。

**三种解决方法（任选其一）：**

1. **开启客户端的 [TUN 模式（虚拟网卡）](../advanced/tun-mode.md)**，按路由规则在网络层接管目标应用流量。
2. **在软件自身设置里填写本地代理端口**：例如在支持内置代理的桌面应用里手动配置 SOCKS5 / HTTP 代理（地址 `127.0.0.1`，端口以所用客户端实际混合端口为准）。
3. **命令行临时设置代理环境变量**：在终端中指定 `HTTP_PROXY` / `HTTPS_PROXY` 指向客户端本地代理端口。

### 原因二：软件流量已进入客户端，但被「分流规则」判成了直连（DIRECT）

打开客户端的 **「连接（Connections）」** 或请求日志，在发起访问的同时检索目标域名：

- 如果日志中出现了请求但命中的规则为 `DIRECT` → 属于分流规则命中直连，可按需调整策略组或补充规则。
- 如果日志中未出现对应请求 → 通常说明流量未进入客户端，但也需排除本地 DNS 失败或请求触发时点过早/连接尚未建立等情况，再排查系统代理与 TUN 设置。

### 原因三（Android 手机端）：被「访问控制 / 分应用代理」排除了

在 Android 客户端（如 FlClash、ClashMeta、Bettbox）中检查「访问控制 / 应用分流」设置，确认没有把目标 App 误加入了绕过/黑名单。

---

## 🔗 相关文章

- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../advanced/tun-mode.md)
- [常见问题 · 系统代理与 TUN 模式有什么区别？](system-proxy-vs-tun.md)
- [进阶使用 · 分流规则是什么？怎么工作？](../advanced/routing-rules.md)

← 上一篇：[为什么某个节点无法使用 ChatGPT？](node-cannot-use-chatgpt.md) ｜ 下一篇：[为什么流量消耗与实际下载量不一致？](traffic-usage-mismatch.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/faq/some-apps-bypass-proxy/](https://vpspo.net/help/faq/some-apps-bypass-proxy/) 为准（真实内容更新日期：`2026-12-26`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回常见问题](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
