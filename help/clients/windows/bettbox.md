[🏠 仓库首页](../../../README.md) › [📖 新手指南](../../README.md) › [客户端教程](../README.md)

# Bettbox Windows 使用教程

> 基于 Mihomo 内核的开源客户端 Bettbox Windows 使用指南：覆盖 v1.20.6 官方包名与兼容版选择、SHA-256 核验、订阅导入与代理开启。

🕒 **内容更新**：`2026-12-28` ｜ 🌐 **正式站原文**：[https://vpspo.net/help/clients/windows/bettbox/](https://vpspo.net/help/clients/windows/bettbox/) ｜ 🧭 **永久官方导航**：[https://vpspo.com/](https://vpspo.com/)

🔗 **官方获取渠道**：[GitHub 官方发布页](https://github.com/appshubcc/Bettbox/releases) ｜ [Bettbox 官方网站](https://bettbox.appshub.cc/)

<details><summary>📑 本文目录（共 5 节，点击展开）</summary>

- [软件简介与系统要求](#软件简介与系统要求)
- [第一步：下载、核验并安装](#第一步下载核验并安装)
- [第二步：导入并更新订阅配置](#第二步导入并更新订阅配置)
- [第三步：选择节点并开启代理](#第三步选择节点并开启代理)
- [使用建议](#使用建议)

</details>

## 软件简介与系统要求

**Bettbox** 是一款基于 **Mihomo（Clash Meta）** 内核的开源跨平台代理客户端，Windows 官方发行版具备 SignPath 代码签名，支持规则分流、系统代理与虚拟网卡（TUN）模式。

- **适用系统**：官方 README 标明支持 **Windows 8.1 及以上版本**（`amd64` / `arm64`）。
- **参考版本**：本文安装包命名以官方 GitHub Releases `v1.20.6` 为参考；实际界面按钮名称可能随版本小幅变化。
- **兼容版说明**：针对较老旧 CPU 或特殊系统环境，官方额外提供带 `compatible` 字样的兼容构建包。

![Bettbox 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）](../../assets/flow-bettbox-setup.svg)

*Bettbox 下载核验、订阅导入与连接辅助流程示意（仅作步骤概览，不替代下方实机截图）*

## 第一步：下载、核验并安装

1. 打开 [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases)。
2. 按设备架构选择对应的 Windows 安装包（以 `v1.20.6` 实际资产为例）：
  - 常规 64 位 Windows 安装版：**`Bettbox-<版本>-windows-amd64-setup.exe`**（或便携版 **`Bettbox-<版本>-windows-amd64-portable.zip`**）
  - 老旧硬件兼容安装版：**`Bettbox-<版本>-windows-amd64-compatible-setup.exe`**
  - ARM64 Windows 设备：**`Bettbox-<版本>-windows-arm64-setup.exe`**
  - 若发布页同时区分普通版与 `standard` 版，请按发布说明选择所需变体。
3. 下载同页提供的 **`sha256sums.txt`**，在 PowerShell 执行 `Get-FileHash <安装包路径> -Algorithm SHA256` 校验哈希一致后再运行安装。

## 第二步：导入并更新订阅配置

**1）打开添加配置抽屉**：从机场面板复制 **Clash / Mihomo 订阅链接**；启动 Bettbox，在左侧导航进入 **「配置（Profiles）」** 页面，点击右下角 **「+ 添加配置」**，选择 **「URL」**：

![Bettbox v1.20.6 配置页添加配置抽屉（支持二维码、剪切板、文件与 URL 导入）](../../assets/bettbox-add-menu.png)

*Bettbox v1.20.6 配置页添加配置抽屉（支持二维码、剪切板、文件与 URL 导入）*

**2）填写名称与订阅地址并保存**：在右侧 **「从 URL 导入」** 抽屉中填写名称、粘贴订阅链接，按需开启自动更新并点击右下角 **「保存」**：

![Bettbox v1.20.6 从 URL 导入配置界面（本地虚拟示例订阅）](../../assets/bettbox-import-url.png)

*Bettbox v1.20.6 从 URL 导入配置界面（本地虚拟示例订阅）*

**3）确认配置列表激活与更新**：配置拉取完成后卡片会自动高亮激活并显示节点数；后续机场更新线路时，点击卡片右上角菜单即可刷新同步最新订阅：

![Bettbox v1.20.6 桌面端配置列表：已导入虚拟示例订阅 Demo-Subscription 与更新入口](../../assets/bettbox-config-list.png)

*Bettbox v1.20.6 桌面端配置列表：已导入虚拟示例订阅 Demo-Subscription 与更新入口*

## 第三步：选择节点并开启代理

**1）在「代理」页测速并切换节点**：点击左侧导航第二个图标进入 **「代理（Proxies）」** 页面，点击右下角 **「延迟测试」** 筛选可用节点，在策略组中选择「自动选择」或具体国家/地区节点：

![Bettbox v1.20.6 桌面端代理页：策略组切换、节点列表与延迟测试按钮](../../assets/bettbox-proxies.png)

*Bettbox v1.20.6 桌面端代理页：策略组切换、节点列表与延迟测试按钮*

**2）在「首页」核对出站模式并开启代理**：返回 **「首页（Dashboard）」**，确认 **「出站模式」** 为 **「规则」**，打开 **「系统代理」** 与启动开关（如需接管终端或游戏等不遵循系统代理的程序，可按管理员授权提示开启 **「虚拟网卡」**），最后打开浏览器访问目标海外网站验证连通性：

![Bettbox v1.20.6 首页界面：出站模式切换、系统代理开关与虚拟网卡选项](../../assets/bettbox-dashboard.png)

*Bettbox v1.20.6 首页界面：出站模式切换、系统代理开关与虚拟网卡选项*

## 使用建议

- 同一台电脑不要同时启用多个代理软件的系统代理或 TUN 网卡，以免端口占用或路由表冲突。
- 了解策略组与自动选优机制，可延伸阅读 [策略组](../../advanced/proxy-groups.md) 与 [自动选择节点](../../advanced/auto-select.md)。

---

## 🔗 相关文章

- [客户端教程 · Bettbox macOS 使用教程](../macos/bettbox.md)
- [客户端教程 · Bettbox Android 使用教程](../android/bettbox.md)
- [进阶使用 · 什么是 TUN 模式（虚拟网卡模式）？](../../advanced/tun-mode.md)
- [常见问题 · 为什么节点无法连接？](../../faq/cannot-connect-node.md)

← 上一篇：[FlClash](flclash.md) ｜ 下一篇：[Clash Verge](../macos/clash-verge.md) →

---

📌 **来源说明**：本文同步自 **VPSPO 官方新手指南**，权威原文以 [https://vpspo.net/help/clients/windows/bettbox/](https://vpspo.net/help/clients/windows/bettbox/) 为准（真实内容更新日期：`2026-12-28`）。永久官方导航：[https://vpspo.com/](https://vpspo.com/)。

[← 返回客户端教程](../README.md) ｜ [📖 新手指南首页](../../README.md) ｜ [🏠 仓库首页](../../../README.md) ｜ [📱 手机阅读版](../../../mobile.md) ｜ [📜 素材来源与开源许可](../../licenses.md)
