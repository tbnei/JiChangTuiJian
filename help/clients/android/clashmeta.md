[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# ClashMeta（Clash Meta for Android）使用教程

> Android 开源客户端 Clash Meta for Android（CMFA）完整教程：官方系统要求（Android 5.0+ / 推荐 7.0+）、v2.11.39 APK 安装、URL 配置导入与启动。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/android/clashmeta/](https://vpspo.net/help/clients/android/clashmeta/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：获取并安装官方 APK](#第一步获取并安装官方-apk)
- [第二步：导入并激活机场订阅链接](#第二步导入并激活机场订阅链接)
- [第三步：授权 VPN、开启连接与选择节点](#第三步授权-vpn开启连接与选择节点)
- [常见问题排查](#常见问题排查)

</details>

## 软件简介与系统要求

**Clash Meta for Android**（常简称 **ClashMeta** 或 **CMFA**）是由 MetaCubeX 团队维护的 Android 原生开源客户端（GPL-3.0 协议），底层采用 **Mihomo** 内核，支持常见 Clash/Mihomo 订阅配置与分流规则。

- **系统要求**：官方 README 标明最低支持 **Android 5.0（API 21）**，官方推荐 **Android 7.0（API 24）及以上版本**。
- **参考版本**：本文包名以 `v2.11.39` 官方发布页为参考，实际菜单文案可能随版本更新略有差异。

![Clash Meta for Android 官方 APK 安装、URL 导入与单选激活辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-clashmeta-android.svg)

*Clash Meta for Android 官方 APK 安装、URL 导入与单选激活辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：获取并安装官方 APK

1. 打开 [ClashMetaForAndroid GitHub Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)。
2. 根据设备 CPU 架构选择安装包（以 `v2.11.39` 为例）：
  - 现代 64 位安卓手机：**`cmfa-<版本>-meta-arm64-v8a-release.apk`**
  - 较老的 32 位 ARM 设备：**`cmfa-<版本>-meta-armeabi-v7a-release.apk`**
  - 不确定设备架构时：**`cmfa-<版本>-meta-universal-release.apk`**（通用包，体积略大）
3. 下载后安装并打开应用；小米澎湃 OS 设备若遇安装拦截请参考 [小米澎湃 OS 安装限制排查](../other/xiaomi-hyperos-install.md)，华为鸿蒙设备请参考 [HarmonyOS 鸿蒙系统使用教程](../harmonyos/guide.md)。

![Clash Meta for Android 主界面：启动开关、配置入口与基础菜单](../../assets/clashmeta-android-home.webp)

*Clash Meta for Android 主界面：启动开关、配置入口与基础菜单*

## 第二步：导入并激活机场订阅链接

**1）进入 URL 导入页面并填写订阅**：复制机场官网提供的 **Clash 订阅链接**，在主界面点击 **「配置（Profiles）」** → 点击右上角 **`+`** → 选择 **「URL（从 URL 导入）」**，填写自定义名称、粘贴订阅链接（可按需设置自动更新间隔），随后点击右上角保存图标拉取配置：

![Clash Meta for Android 从 URL 导入订阅界面：填写名称与订阅链接并保存](../../assets/clashmeta-android-import-url.webp)

*Clash Meta for Android 从 URL 导入订阅界面：填写名称与订阅链接并保存*

**2）选中激活并按需更新订阅**：配置拉取完成后返回 **「配置」** 列表，**务必点选新导入配置左侧的单选圆点使其激活**（未选中配置将无法启动代理）；后续机场更新节点时，点击顶部刷新图标即可同步最新订阅：

![Clash Meta for Android 配置列表：选中已导入订阅与顶部刷新更新按钮](../../assets/clashmeta-android-config-list.webp)

*Clash Meta for Android 配置列表：选中已导入订阅与顶部刷新更新按钮*

## 第三步：授权 VPN、开启连接与选择节点

**1）启动连接并授予系统 VPN 权限**：返回主界面，点击顶部状态卡片（显示 **「已停止 / 点此启动」**）；首次启动时 Android 系统会弹出 **「网络连接请求」** 授权框，确认信任后点击 **「确定」**：

![Android 系统首次连接弹窗：「网络连接请求」授予 Clash Meta for Android VPN 权限](../../assets/clashmeta-android-vpn-permission.webp)

*Android 系统首次连接弹窗：「网络连接请求」授予 Clash Meta for Android VPN 权限*

**2）确认运行状态与代理模式**：授权完成后顶部卡片变为蓝色 **「运行中」**，下方会出现 **「代理（规则模式）」** 入口，且状态栏显示钥匙图标：

![Clash Meta for Android 启动连接后主界面：显示运行中、规则模式与已激活配置](../../assets/clashmeta-android-running.webp)

*Clash Meta for Android 启动连接后主界面：显示运行中、规则模式与已激活配置*

**3）选择及切换节点、测试延迟**：点击主界面 **「代理」** 进入节点列表，可点击右下角或右上角闪电图标执行延迟测试，并在策略组中切换目标国家/地区节点（点击右上角三点菜单可按需切换规则 / 全局 / 直连模式）；最后打开浏览器访问目标海外页面验证实际连通性：

![Clash Meta for Android 代理页面：策略组切换、节点选择与延迟测速按钮](../../assets/clashmeta-android-proxies.webp)

*Clash Meta for Android 代理页面：策略组切换、节点选择与延迟测速按钮*

## 常见问题排查

- **启动时提示配置错误或无节点**：检查是否已在「配置」页勾选有效配置，或重新刷新订阅；详见 [为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)。
- **节点全部无法连接**：确认本机基础网络正常且系统时间准确（VMess 协议常见允许误差为 90 秒）；详见 [为什么节点无法连接？](../../faq/cannot-connect-node.md)。

---

## 🔗 相关文章

- [客户端教程 · FlClash Android 使用教程](flclash.md)
- [客户端教程 · Bettbox Android 使用教程](bettbox.md)
- [客户端教程 · 小米澎湃 OS（HyperOS）解除应用安装限制教程](../other/xiaomi-hyperos-install.md)
- [常见问题 · 为什么导入订阅后没有节点？](../../faq/no-nodes-after-import.md)

← 上一篇：[FlClash](flclash.md) ｜ 下一篇：[Bettbox](bettbox.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/android/clashmeta/](https://vpspo.net/help/clients/android/clashmeta/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
