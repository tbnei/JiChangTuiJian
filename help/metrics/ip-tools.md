[🏠 仓库首页](../../README.md) › [📖 新手指南](../README.md) › [认识测评指标](README.md)

# IP 检测工具大全与排查指南

> 按用途分类整理常用的 IP 查询、归属地与 ASN、BGP 路由、IP 纯净度与风险信誉、DNS/WebRTC 泄露检测及连通性测速工具，并附带检测结果解读与五步排查流程。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/metrics/ip-tools/](https://vpspo.net/help/metrics/ip-tools/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

<details><summary>📑 本文目录（共 10 节，点击展开）</summary>

- [IP 检测基础知识与使用前提](#ip-检测基础知识与使用前提)
- [一、快速查询当前出口 IP 与分流对照](#一快速查询当前出口-ip-与分流对照)
- [二、IP 归属地与多库定位查询](#二ip-归属地与多库定位查询)
- [三、BGP 路由与 ASN 归属查询](#三bgp-路由与-asn-归属查询)
- [四、IP 纯净度、风险评分与信誉检测](#四ip-纯净度风险评分与信誉检测)
- [五、浏览器隐私、WebRTC 与 DNS 泄露检测](#五浏览器隐私webrtc-与-dns-泄露检测)
- [六、网络连通性、路由与测速工具](#六网络连通性路由与测速工具)
- [七、公网资产暴露面工具（仅限授权排查）](#七公网资产暴露面工具仅限授权排查)
- [代理出口五步标准排查流程](#代理出口五步标准排查流程)
- [常见问题与结果解读提醒](#常见问题与结果解读提醒)

</details>

## IP 检测基础知识与使用前提

在使用代理节点或评估一条线路质量时，常用在线检测工具可以帮助你核实「自己当前实际使用的出口 IP 是什么」「分流是否生效」「IP 是否存在高风控或泄露风险」。开始检测前，先理清四个基础概念：

- **区分直连 IP 与代理出口 IP**：检测时应对比「关闭代理」与「开启代理」后的出口地址，避免把本地宽带网络误当成代理节点出口。
- **区分 IPv4 与 IPv6**：许多现代网络同时具备 IPv4（如 `203.0.113.42`）与 IPv6（如 `2001:db8:85a3::8a2e:370:7334`）双栈地址。开启代理后如未处理好 IPv6 流量，可能出现「IPv4 走节点、IPv6 仍走本地」的混合情况，详见 [IPv6 基础与配置](../advanced/ipv6.md)。
- **交叉核对多个数据库**：不同归属地与风控数据库的更新频率、判定模型和权重各不相同，单一网站的地区标签或风险分不能作为唯一结论，建议至少交叉比对 2–3 个来源。
- **隐私泄露与 IP 信誉是不同维度**：DNS、WebRTC、IPv6 泄露检查的是「客户端配置是否把真实网络信息漏出去了」；而 IP 纯净度、风险评分检查的是「代理节点出口 IP 本身的历史声誉」，应分别检测。

> **合规提醒**：公网资产暴露面检索工具（如 Shodan、Censys）仅应用于排查自己拥有或已明确获得授权的服务器与网络资产。

## 一、快速查询当前出口 IP 与分流对照

这类工具打开即可直接看到当前出口 IP、运营商、ASN 及基础风险线索，适合用于快速确认代理是否接管成功或分流规则是否生效。

| 工具（点击访问） | 主要用途 |
| --- | --- |
| [IPPure](https://ippure.com/) | 查看出口 IPv4/IPv6、ASN、多库归属地、原生/机房属性及 IPPure 纯净系数 |
| [IPsuper.com](https://ipsuper.com/) | 查看出口 IP、ASN、IP 纯净度及风险线索 |
| [Ping0.cc](https://ping0.cc/) | 查看出口 IP、ASN、IP 类型及风险线索 |
| [IP.net.coffee](https://ip.net.coffee/) | 综合查询 IP、分流状态、纯净度与 ASN |
| [IP111](https://ip111.cn/) | 同时对照国内、国外与 Google 方向出口，直观检查规则分流是否生效 |
| [ISPing.me](https://isping.me/) | 核对网络类型与风控值，辅助判断出口 IP |
| [IP.SKK](https://ip.skk.moe/) | 对比多个数据源的 IP 归属信息与分流测试 |
| [ipinfo.cv](https://ipinfo.cv/) | 快速返回当前 IP、位置与时区信息 |
| [IP.SB](https://ip.sb/) | 快速查询公网 IP、ISP 与 ASN 信息 |
| [IP.me](https://ip.me/) | 简洁查看当前公网 IP 与基础信息 |
| [MyIP](https://www.myip.com/) | 查询当前 IP、运营商与浏览器基础信息 |
| [2IP.io](https://2ip.io/) | 综合查询 IP、主机名与 ASN |

**典型读图示例（IPPure 与 IP111）**：

在 **IPPure** 中，可以同时看到当前出口的 IPv4/IPv6、ASN 编号、多个主流地理数据库的归属地对照，以及该库给出的「IP 来源（原生/广播）」「IP 属性（机房/住宅）」与「IPPure 系数」参考区间：

![IPPure 界面示例：展示出口 IP（末段已打码）、ASN、多库归属地、IP 属性与纯净系数](../assets/ip-tools-ippure.webp)

*IPPure 界面示例：展示出口 IP（末段已打码）、ASN、多库归属地、IP 属性与纯净系数*

在 **IP111** 中，三个测试卡片分别代表国内直连方向、普通海外方向和 Google 等受限海外方向。处于 [规则代理模式](../advanced/rule-mode.md) 下，正常分流通常会表现为左侧显示本地直连 IP，而右侧显示代理节点出口 IP：

![IP111 分流对照界面示例：对照国内直连、国外访问与 Google 方向出口 IP（末段已打码）](../assets/ip-tools-ip111.webp)

*IP111 分流对照界面示例：对照国内直连、国外访问与 Google 方向出口 IP（末段已打码）*

## 二、IP 归属地与多库定位查询

当你在某项服务（如流媒体、电商或 AI 平台）中遇到地区识别异常时，往往是因为目标站点参考的 IP 地理数据库与节点标注地区不一致，可通过下列多库查询工具交叉核验。

| 工具（点击访问） | 主要用途 |
| --- | --- |
| [IPinfo](https://ipinfo.io/) | 地理定位、网络归属与代理属性数据 |
| [ipdata](https://ipdata.co/) | 面向开发者的 IP 情报和风险 API 查询 |
| [ipwho.is](https://ipwho.is/) | 查询 IP 地区、连接信息与 ASN |
| [IPLocation.net](https://www.iplocation.net/) | 聚合多个主流数据库的地理定位结果对比 |
| [IPLocation.io](https://iplocation.io/) | 查询 IP 地理位置及相关网络信息 |
| [DB-IP](https://db-ip.com/) | 提供 IP 地理位置查询与数据库参考 |
| [IPIP.net](https://en.ipip.net/) | IP 地址定位与数据库服务（部分网络地区可能访问较慢） |
| [IPShu（IP书）](https://zh-hans.ipshu.com/) | 中文界面的 IP 地址信息查询（部分海外网络可能存在访问限制） |
| [IPLark](https://iplark.com/) | IP 地区与相关属性查询 |
| [ip234.in](https://ip234.in/) | 查询 IP 归属与风险参考数据 |

## 三、BGP 路由与 ASN 归属查询

如果你希望进一步了解某个节点出口 IP 所属的自治系统（ASN）、IPv4/IPv6 广播前缀、RPKI 状态以及上游互联关系，可使用下列 BGP 与 ASN 查询工具。

| 工具（点击访问） | 主要用途 |
| --- | --- |
| [BGP.Tools](https://bgp.tools/) | 查看 ASN、网络前缀及上下游路由关系（部分数据中心 IP 访问可能需要登录） |
| [Hurricane Electric BGP](https://bgp.he.net/) | 查询 ASN、IPv4/IPv6 路由前缀、RPKI 与邻接关系 |
| [Cloudflare Radar](https://radar.cloudflare.com/) | 查看全球网络流量、路由及 ASN 统计数据 |
| [RIPEstat](https://stat.ripe.net/) | 查看 AS、前缀信息与 BGP 历史变化 |
| [PeeringDB](https://www.peeringdb.com/) | 查询网络互联及互联网交换点（IX）信息 |
| [Qrator Radar](https://radar.qrator.net/) | 监测 BGP 异常与网络可达性（访问需登录账号） |
| [CIDR Report](https://www.cidr-report.org/as2.0/) | 查阅全球 BGP 路由表统计数据 |

以 **Hurricane Electric BGP Toolkit** 查询公开自治系统（示例 `AS13335`）为例，可在「AS Info」与顶部标签页中直接查阅 IPv4/IPv6 广播前缀数、RPKI 校验状态以及观测到的 BGP Peers 数量：

![Hurricane Electric BGP Toolkit 查询示例（以公开 AS13335 为例）：展示前缀数量、RPKI 状态与 BGP 对等互联信息](../assets/ip-tools-bgp-he.webp)

*Hurricane Electric BGP Toolkit 查询示例（以公开 AS13335 为例）：展示前缀数量、RPKI 状态与 BGP 对等互联信息*

> **理解边界**：查看 ASN 与上游信息有助于识别机房或运营商背景，但**不能仅凭单一 ASN 编号直接判定一条机场线路的完整传输质量或延迟表现**，线路体验仍需结合入口、中转与实际晚高峰测速综合评估。

## 四、IP 纯净度、风险评分与信誉检测

不同目标服务（如 ChatGPT、Claude、海外支付或注册页面）会参考不同的风控黑名单与代理识别模型。以下工具适合用来交叉排查出口 IP 的滥用记录与代理特征（详细口径解读可配合阅读 [IP 纯净度怎么看？](ip-purity.md)）。

| 工具（点击访问） | 主要用途 |
| --- | --- |
| [Ping0.cc](https://ping0.cc/) | 综合参考 IP 类型（原生/广播、机房/住宅）及风险指标 |
| [IPPure](https://ippure.com/) | 查看原生/广播、机房/住宅标签及纯净系数 |
| [Scamalytics](https://scamalytics.com/ip) | 查询 IP 欺诈风险评分（分值越低代表该库评估风险越低） |
| [AbuseIPDB](https://www.abuseipdb.com/) | 检索社区提交的 IP 滥用与攻击举报记录 |
| [Claude IP 检测](https://ip.net.coffee/claude/) | 第三方提供的 Claude 服务可用性辅助检查 |
| [IPQualityScore](https://www.ipqualityscore.com/) | 查询代理属性、VPN 标记与欺诈风险信号 |
| [Whoer](https://whoer.net/) | 综合检查匿名性、IP 属性、时区与 DNS 一致性 |
| [Spur](https://spur.us/context/me) | 分析匿名代理、数据中心与住宅网络等 IP 特征 |
| [IPAPI.is](https://ipapi.is/) | 识别 VPN、代理、托管机房等网络类别 |
| [IP123](https://ip123.in/) | IP 风险评分与网络类型查询 |
| [Spamhaus](https://check.spamhaus.org/) | 查询反垃圾邮件与恶意活动黑名单 |

## 五、浏览器隐私、WebRTC 与 DNS 泄露检测

当你已经开启代理，却仍发现某些站点识别出了真实所在地，或怀疑 DNS 查询仍走本地运营商时，需要重点检查 DNS、WebRTC 与 IPv6 是否发生泄露。

| 工具（点击访问） | 主要用途 |
| --- | --- |
| [IPLeak](https://ipleak.net/) | 一站式检查 IPv4/IPv6 出口、WebRTC 与 DNS 泄露 |
| [DNS Leak Test](https://www.dnsleaktest.com/) | 通过标准或扩展测试核查实际执行 DNS 查询的解析服务器 |
| [BrowserScan](https://www.browserscan.net/) | 分析浏览器指纹、语言时区与隐私特征 |
| [BrowserLeaks](https://browserleaks.com/ip) | 详细测试浏览器 IP、WebRTC、DNS 等信息暴露情况 |
| [Cloudflare 浏览器检查](https://www.cloudflare.com/ssl/encrypted-sni/) | 检查浏览器安全 DNS、TLS 1.3 等加密连接特性 |
| [DNS Checker](https://dnschecker.org/) | 查询全球多地节点的 DNS 解析结果 |
| [DNSlytics](https://dnslytics.com/) | DNS 记录与域名历史情报查询 |

在 **IPLeak** 中，顶部「Your IP addresses」会分别显示当前出口 IPv4 与 IPv6 地址及浏览器优先协议；下方「WebRTC detection」则用于检查浏览器 WebRTC 是否暴露了代理之外的本地公网 IP：

![IPLeak 检测界面示例：展示 IPv4/IPv6 双栈出口与 WebRTC 泄露检测面板（IP 末段已打码）](../assets/ip-tools-ipleak.webp)

*IPLeak 检测界面示例：展示 IPv4/IPv6 双栈出口与 WebRTC 泄露检测面板（IP 末段已打码）*

在 **DNS Leak Test** 中点击「Standard test」完成检测后，核对结果表格中的解析服务器 IP 与 ISP 归属。如果处于全局代理状态下，表格中仍出现本地宽带运营商 DNS，则说明存在 DNS 泄露，需要检查代理客户端的 DNS / Fake-IP 或 [TUN 模式](../advanced/tun-mode.md) 配置：

![DNS Leak Test 标准测试结果示例：核查实际响应 DNS 查询的解析器与服务商（IP 末段已打码）](../assets/ip-tools-dnsleak.webp)

*DNS Leak Test 标准测试结果示例：核查实际响应 DNS 查询的解析器与服务商（IP 末段已打码）*

## 六、网络连通性、路由与测速工具

当出现节点延迟偏高、丢包或仅部分地区访问异常时，建议结合多时段、多运营商的 Ping、MTR 与 TCP 端口检测进行交叉排查。

| 工具（点击访问） | 主要用途 |
| --- | --- |
| [ITDOG](https://www.itdog.cn/) | 国内多运营商节点 Ping、MTR、TCP 连通性检查 |
| [Ping.pe](https://ping.pe/) | 全球多节点测试延迟、丢包、路由与端口状态 |
| [tcp.cm](https://tcp.cm/) | 全球 Ping、MTR、TCP 及 DNS 连通检查 |
| [RIPE Atlas](https://atlas.ripe.net/) | 利用全球分布式探针验证路由与可达性 |
| [Cloudflare Speed Test](https://speed.cloudflare.com/) | 测试下载/上传速率、延迟与抖动 |
| [Fast.com](https://fast.com/) | 利用 Netflix 网络估计当前连接下载速率 |
| [SSL Labs](https://www.ssllabs.com/ssltest/) | 检测目标站点的 HTTPS/TLS 服务端配置 |
| [Test IPv6](https://test-ipv6.com/) | 检查当前网络与浏览器的 IPv6 连通性及就绪评分 |
| [WhatsMyDNS](https://www.whatsmydns.net/) | 检查域名 DNS 记录在全球不同地区的生效情况 |
| [MXToolbox](https://mxtoolbox.com/) | 邮件 DNS、SPF/DKIM 认证及黑名单检查 |

## 七、公网资产暴露面工具（仅限授权排查）

| 工具（点击访问） | 主要用途 |
| --- | --- |
| [Shodan](https://www.shodan.io/) | 查看公网主机开放端口及服务指纹（仅限自有或授权资产自查） |
| [Censys Search](https://search.censys.io/) | 检索主机、TLS 证书及公网服务暴露信息（仅限自有或授权资产自查） |

## 代理出口五步标准排查流程

遇到网页打不开、AI 服务拦截或怀疑分流异常时，可按以下顺序逐项定位：

1. **识别当前出口**：先打开 [IPPure](https://ippure.com/)、[Ping0.cc](https://ping0.cc/) 或 [IP111](https://ip111.cn/)，确认国内与海外方向的公网 IP、ASN 和网络类型是否符合预期。
2. **交叉检查 IP 信誉**：结合 [Scamalytics](https://scamalytics.com/ip)、[AbuseIPDB](https://www.abuseipdb.com/) 等多库比对风险信号；注意单一评分偏低或偏高均不直接保证目标服务可用或不可用。
3. **核对网络归属与前缀**：必要时通过 [BGP.Tools](https://bgp.tools/) 或 [Hurricane Electric BGP](https://bgp.he.net/) 查看 AS 归属与路由前缀。
4. **测试多点连通性**：借助 [ITDOG](https://www.itdog.cn/)、[Ping.pe](https://ping.pe/) 或 [tcp.cm](https://tcp.cm/) 检查不同运营商及海外区域的延迟、路由和端口表现。
5. **检查隐私与协议泄露**：通过 [IPLeak](https://ipleak.net/)、[DNS Leak Test](https://www.dnsleaktest.com/) 与 [Test IPv6](https://test-ipv6.com/) 验证 DNS、WebRTC 与 IPv6 流量是否按预期受控。

## 常见问题与结果解读提醒

- **为什么不同网站查出的 IP 国家或风险分不一致？** 各数据库对 IP 段归属地（特别是 [广播 IP](../nodes/broadcast-ip.md)）和滥用历史的采集周期不同，应以目标服务实际访问结果为准，检测工具只提供排障线索。
- **纯净度看起来不错，为什么还是用不了 ChatGPT？** AI 平台的风控除 IP 历史信誉外，还涉及区域政策、ASN 段策略、账号风控及浏览器环境等因素，可进一步参考 [为什么某个节点无法使用 ChatGPT？](../faq/node-cannot-use-chatgpt.md) 与 [AI 解锁](ai-unlock.md)。
- **为什么个别工具网站无法打开或提示登录？** 部分第三方安全情报或 BGP 服务（如 BGP.Tools、Qrator Radar、Shodan 等）会对公共机房 IP 限流、要求登录或按地区提供有限免费额度，属于站点自身策略，可换用同分组内其他工具交叉验证。

---

## 🔗 相关文章

- [认识测评指标 · IP 纯净度怎么看？](ip-purity.md)
- [认识测评指标 · AI 解锁指标怎么看？](ai-unlock.md)
- [认识节点 · 什么是原生 IP？](../nodes/native-ip.md)
- [认识节点 · 什么是数据中心 IP（机房 IP）？](../nodes/datacenter-ip.md)
- [进阶使用 · IPv6 基础、检测与代理客户端配置指南](../advanced/ipv6.md)
- [常见问题 · 为什么某个节点无法使用 ChatGPT？](../faq/node-cannot-use-chatgpt.md)

← 上一篇：[失败与未完成的区别](failed-vs-incomplete.md)

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/metrics/ip-tools/](https://vpspo.net/help/metrics/ip-tools/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回认识测评指标](README.md) ｜ [📖 新手指南首页](../README.md) ｜ [🏠 仓库首页](../../README.md) ｜ [📱 手机阅读版](../../mobile.md) ｜ [📜 素材来源与开源许可](../licenses.md)
