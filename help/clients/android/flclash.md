[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# FlClash Android 使用教程

> Android 端 FlClash（Concord 内核）完整教程：v0.9.7 官方 APK 命名与校验、订阅导入、VPN 授权、节点切换与访问控制。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/android/flclash/](https://vpspo.net/help/clients/android/flclash/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/concord-net/FlClash/releases) ｜ [官方项目主页](https://concord-net.github.io/FlClash/)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与 APK 选择](#软件简介与-apk-选择)
- [第一步：从官方 Releases 下载并安装 APK](#第一步从官方-releases-下载并安装-apk)
- [第二步：导入并更新机场订阅](#第二步导入并更新机场订阅)
- [第三步：挑选节点、设置模式并启动连接](#第三步挑选节点设置模式并启动连接)
- [实用设置建议](#实用设置建议)

</details>

## 软件简介与 APK 选择

**FlClash Android 版**（以 `concord-net/FlClash v0.9.7` 为参考）基于 **Concord 内核** 与 Flutter 构建，支持常见 Clash 订阅配置、分流规则、策略组与延迟测试（具体协议兼容清单以官方当前版本说明为准）。

![FlClash 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-flclash-setup.svg)

*FlClash 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：从官方 Releases 下载并安装 APK

1. 打开 [FlClash GitHub Releases](https://github.com/concord-net/FlClash/releases)。
2. 按手机 CPU 架构选择官方 APK 文件（以 `v0.9.7` 实际发布命名为准）：
  - 绝大多数近年的 64 位安卓手机和平板：**`FlClash-<版本>-android-arm64.apk`**
  - 较老的 32 位 ARM 安卓设备：**`FlClash-<版本>-android-armv7.apk`**
  - x86_64 架构设备/模拟器：**`FlClash-<版本>-android-amd64.apk`**
3. 建议对照发布页 **`FlClash-<版本>-SHA256SUMS`** 核验安装包哈希后再安装；小米手机如遇系统安装限制可参考 [小米澎湃 OS 安装限制排查](../other/xiaomi-hyperos-install.md)。

## 第二步：导入并更新机场订阅

**1）从链接导入订阅**：登录机场面板复制 **Clash 通用订阅链接**；打开 FlClash 切换到底部 **「配置」** 标签，点击 **「添加配置」** → 选择 **「链接」**，填写名称并粘贴订阅地址后点击右上角勾选按钮提交：

![FlClash Android 从链接导入界面：填写配置名称与订阅链接并提交](../../assets/flclash-android-import-url.webp)

*FlClash Android 从链接导入界面：填写配置名称与订阅链接并提交*

**2）确认配置已激活**：导入完成后配置卡片右侧显示勾选即代表当前生效，后续机场增删节点时可在配置页或仪表盘配置卡片中点击刷新图标更新订阅：

![FlClash Android 配置列表：已导入远程订阅与选中生效状态](../../assets/flclash-android-config-list.webp)

*FlClash Android 配置列表：已导入远程订阅与选中生效状态*

## 第三步：挑选节点、设置模式并启动连接

**1）展开策略组选择节点并测速**：切换到底部 **「代理」** 标签，展开目标策略组（如「节点选择」），点击闪电图标测速并点选延迟稳定、符合目标地区的节点：

![FlClash Android 代理页面：展开节点选择策略组与延迟测速按钮](../../assets/flclash-android-proxies.webp)

*FlClash Android 代理页面：展开节点选择策略组与延迟测速按钮*

**2）核对出站模式并点击启动**：切换到底部 **「仪表盘」**，在 **「出站」** 卡片确认日常使用 **「规则」** 模式（全局与直连可按需切换），随后点击右上角红色电源开关发起连接：

![FlClash Android 仪表盘：规则/全局/直连出站模式、配置更新与启动开关](../../assets/flclash-android-dashboard.webp)

*FlClash Android 仪表盘：规则/全局/直连出站模式、配置更新与启动开关*

**3）首次启动授予 Android VPN 权限**：首次点击启动时系统会弹出 **「网络连接请求」** 授权框，确认信任后点击 **「确定」**；待状态栏出现钥匙图标后，打开浏览器访问目标海外网页验证实际流量转发是否正常：

![Android 系统首次连接弹窗：「网络连接请求」授予 FlClash VPN 权限](../../assets/flclash-android-vpn-permission.webp)

*Android 系统首次连接弹窗：「网络连接请求」授予 FlClash VPN 权限*

## 实用设置建议

- **按应用分流（访问控制）**：在设置中的访问控制选项里，可按需排除国内网银或指定应用不走代理。
- **后台保活**：将 FlClash 的电池优化设为「无限制」并在后台任务锁定，可减少锁屏休眠导致的断连（实际效果视手机 ROM 策略而定）。

---

## 🔗 相关文章

- [客户端教程 · FlClash Windows 使用教程](../windows/flclash.md)
- [客户端教程 · ClashMeta（Clash Meta for Android）使用教程](clashmeta.md)
- [客户端教程 · 小米澎湃 OS（HyperOS）解除应用安装限制教程](../other/xiaomi-hyperos-install.md)
- [常见问题 · 为什么节点无法连接？](../../faq/cannot-connect-node.md)

← 上一篇：[Surfboard](surfboard.md) ｜ 下一篇：[ClashMeta](clashmeta.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/android/flclash/](https://vpspo.net/help/clients/android/flclash/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
