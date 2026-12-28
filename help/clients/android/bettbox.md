[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Bettbox Android 使用教程

> Bettbox Android / Android TV 版使用指南：支持 Android 7.0+、v1.20.6 官方包名与校验、URL/扫码导入及节点切换。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/android/bettbox/](https://vpspo.net/help/clients/android/bettbox/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/appshubcc/Bettbox/releases) ｜ [Bettbox 官方网站](https://bettbox.appshub.cc/)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：下载、核验并安装 APK](#第一步下载核验并安装-apk)
- [第二步：导入订阅（URL 或扫码）](#第二步导入订阅url-或扫码)
- [第三步：选择节点并启动代理](#第三步选择节点并启动代理)
- [移动与电视端提示](#移动与电视端提示)

</details>

## 软件简介与系统要求

**Bettbox Android 版** 基于 **Mihomo** 内核（GPL-3.0 开源项目，与当前采用 Concord 内核的 FlClash 路线不同），官方 README 标明支持 **Android 7.0（API 24）及以上系统**，并适配手机、平板及 **Android TV** 扫码导入体验。

![Bettbox 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-bettbox-setup.svg)

*Bettbox 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：下载、核验并安装 APK

1. 前往 [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases)。
2. 根据设备架构选择安装包（以 `v1.20.6` 为例）：
  - 现代 64 位安卓手机：**`Bettbox-<版本>-android-arm64-v8a.apk`**
  - 较老的 32 位设备或部分电视盒子：**`Bettbox-<版本>-android-armeabi-v7a.apk`** 或 **`Bettbox-<版本>-android-universal.apk`**
3. 建议对照发布页 **`sha256sums.txt`** 核验 APK 哈希后再安装。

## 第二步：导入订阅（URL 或扫码）

**1）打开添加配置入口**：从机场后台复制 **Clash / Mihomo 订阅链接**（在 Android TV 上使用时，也可借助手机展示二维码扫码导入）；打开 Bettbox 切换到底部 **「配置」** 标签，点击右下角 **「+ 添加配置」**，根据需要选择 **「URL」** 或 **「二维码 / 剪切板 / 文件」**：

![Bettbox Android 添加配置页面：二维码、剪切板、文件与 URL 导入入口](../../assets/bettbox-android-add-menu.webp)

*Bettbox Android 添加配置页面：二维码、剪切板、文件与 URL 导入入口*

**2）填写名称与订阅 URL 并保存**：进入 **「从 URL 导入」** 页面后，填写自定义名称、粘贴订阅地址，按需开启自动更新，点击右下角 **「保存」** 拉取节点：

![Bettbox Android 从 URL 导入页面：填写名称与订阅链接并点击保存](../../assets/bettbox-android-import-url.webp)

*Bettbox Android 从 URL 导入页面：填写名称与订阅链接并点击保存*

**3）确认配置生效与更新入口**：导入完成后配置卡片自动高亮选中并显示节点数量，后续机场更新线路时可点击卡片右上角菜单或首页刷新按钮同步更新：

![Bettbox Android 配置列表：已导入订阅卡片与添加配置入口](../../assets/bettbox-android-config-list.webp)

*Bettbox Android 配置列表：已导入订阅卡片与添加配置入口*

## 第三步：选择节点并启动代理

**1）在「代理」页测速并切换节点**：切换到底部 **「代理」** 标签，点击右下角 **「延迟测试」** 筛选延迟正常的节点，在策略组中点选目标国家/地区节点：

![Bettbox Android 代理页面：策略组节点列表与延迟测试按钮](../../assets/bettbox-android-proxies.webp)

*Bettbox Android 代理页面：策略组节点列表与延迟测试按钮*

**2）返回「首页」启动代理并授权 VPN**：切换到底部 **「首页」**，点击 **「启动开关」**（或右上角开关）开启代理，首次启动时按系统提示同意 Android **「网络连接请求」** VPN 权限授权；随后打开浏览器访问目标网页验证连通性：

![Bettbox Android 首页：已选配置刷新入口与启动开关状态](../../assets/bettbox-android-dashboard.webp)

*Bettbox Android 首页：已选配置刷新入口与启动开关状态*

## 移动与电视端提示

- 可按手机系统设置适当放宽对 Bettbox 的电池优化限制，以减少后台被回收的概率（实际保活表现取决于具体设备 ROM 策略）。
- 电视盒子端建议开启规则分流并核对规则配置，避免国内影音流量误走海外代理消耗套餐额度。

---

## 🔗 相关文章

- [客户端教程 · Bettbox Windows 使用教程](../windows/bettbox.md)
- [客户端教程 · Bettbox macOS 使用教程](../macos/bettbox.md)
- [客户端教程 · FlClash Android 使用教程](flclash.md)
- [客户端教程 · 小米澎湃 OS（HyperOS）解除应用安装限制教程](../other/xiaomi-hyperos-install.md)

← 上一篇：[ClashMeta](clashmeta.md) ｜ 下一篇：[Shadowrocket](../ios/shadowrocket.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/android/bettbox/](https://vpspo.net/help/clients/android/bettbox/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
