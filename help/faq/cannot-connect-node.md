[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [常见问题](README.md)

# 为什么节点无法连接？

> 一份从易到难的 7 步节点失联排查清单：本地断网、系统时间、流量到期、订阅过期、软件冲突、协议 UDP 限制与节点临时维护。

🕒 **内容更新**：`2026-12-27` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/faq/cannot-connect-node/](https://vpspo.net/help/faq/cannot-connect-node/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

## 遇到节点连不上，按顺序逐项排查

节点无法连接通常源于本地网络断开、系统时间偏差、套餐失效、旧订阅未更新、多软件冲突或网络协议限制，可按以下 7 步逐一排查：

1. **先核对本地基础网络**：先关闭代理（或切到 [直连模式](../advanced/direct-mode.md)），测试多个国内常见站点确认本地宽带/Wi-Fi 与 DNS 正常。
2. **核对设备系统时间**：打开系统时间设置并开启 **自动同步网络时间**。按 V2Fly 官方文档，[VMess](../nodes/vmess.md) 常见允许的时间偏差约为 **90 秒**，超时差会导致握手失败；TLS 握手则会校验服务器证书的有效期起止时间，设备日期严重错乱同样会触发证书错误。
3. **检查套餐是否有效**。在服务商面板核对到期时间、剩余流量和限速或停用规则。客户端显示节点列表，只说明本地留有配置。
4. **手动更新一次订阅**：机场更换入口 IP 或端口后，旧节点信息可能超时；详见 [订阅更新](../advanced/subscription-update.md)。
5. **检查是否同时开了多个代理 / VPN / 加速器**：同一台设备上同时运行多个代理软件、游戏加速器或公司 VPN，可能导致端口与系统路由冲突；请彻底退出其他代理软件后重试。
6. **区分单节点和网络故障**。仅一个节点失败时，核对该节点的配置和维护公告。若 [Hysteria2](../nodes/hysteria2.md) 或 [TUIC](../nodes/tuic.md) 节点异常而 TCP 连接正常，可结合客户端日志检查 UDP 连通性。
7. **检查手机/电脑代理接管是否生效**：确认桌面端已开启「系统代理」或「TUN 模式」，移动端系统 VPN 已授权生效，且未误选「直连模式」。

---

## 🔗 相关文章

- [常见问题 · 为什么有延迟却无法访问网页？](latency-ok-but-no-web.md)
- [常见问题 · 为什么客户端无法更新订阅？](cannot-update-subscription.md)
- [认识节点 · VMess 协议详解](../nodes/vmess.md)
- [认识节点 · Hysteria2 协议详解](../nodes/hysteria2.md)

← 上一篇：[为什么客户端无法更新订阅？](cannot-update-subscription.md) ｜ 下一篇：[为什么有延迟却无法访问网页？](latency-ok-but-no-web.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/faq/cannot-connect-node/](https://vpspo.net/help/faq/cannot-connect-node/) 为准（真实内容更新日期：`2026-12-27`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回常见问题](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
