<div align="center">
  <img src="assets/icon-512.png" width="96" height="96" alt="SuperQuota Icon" />
  <h1>SuperQuota</h1>
  <p><strong>Apple Liquid Glass 质感的全平台 AI 编程多账号实时额度监控（macOS &amp; Windows）</strong></p>
  <p><em>Native macOS Menu Bar &amp; Windows System Tray Quota Monitor for Antigravity, OpenAI Codex, Claude Code, Cursor &amp; GitHub Copilot</em></p>

  <p>
    <a href="https://github.com/chaodiaoxiaogithub/SuperQuota/releases/latest">
      <img src="https://img.shields.io/github/v/release/chaodiaoxiaogithub/SuperQuota?style=for-the-badge&color=0a84ff&label=Release" alt="Latest Release" />
    </a>
    <a href="https://github.com/chaodiaoxiaogithub/SuperQuota/releases">
      <img src="https://img.shields.io/github/downloads/chaodiaoxiaogithub/SuperQuota/total?style=for-the-badge&color=30d158&label=Downloads" alt="Downloads" />
    </a>
    <a href="https://github.com/chaodiaoxiaogithub/SuperQuota/stargazers">
      <img src="https://img.shields.io/github/stars/chaodiaoxiaogithub/SuperQuota?style=for-the-badge&color=f59e0b&label=Stars" alt="GitHub Stars" />
    </a>
    <img src="https://img.shields.io/badge/macOS-13%2B%20Apple%20Silicon-111827?style=for-the-badge&logo=apple" alt="macOS" />
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078d4?style=for-the-badge&logo=windows" alt="Windows" />
    <a href="#pro">
      <img src="https://img.shields.io/badge/Pro%20%E6%B0%B8%E4%B9%85%E4%B9%B0%E6%96%AD-%C2%A510-7c3aed?style=for-the-badge" alt="Pro ¥10 Lifetime" />
    </a>
  </p>

  <p>
    <a href="https://github.com/chaodiaoxiaogithub/SuperQuota/releases/latest"><strong>⬇ 免费下载 macOS (.dmg)</strong></a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://github.com/chaodiaoxiaogithub/SuperQuota/releases/latest"><strong>⬇ 免费下载 Windows (.exe)</strong></a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://chaodiaoxiaogithub.github.io/SuperQuota/"><strong>🌐 产品官网</strong></a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="#security"><strong>🔐 隐私与安全承诺</strong></a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="#pro"><strong>✦ ¥10 解锁 Pro</strong></a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="#english"><strong>🇺🇸 English</strong></a>
  </p>
</div>

<br />

<p align="center">
  <img src="assets/hero-showcase.png" alt="SuperQuota macOS Light & Dark Liquid Glass Showcase" width="100%" />
</p>

---

## 为什么做 SuperQuota？

写代码写到最顺手时突然弹出 `Quota Exceeded / Rate Limit`，多号切换老串号、过半小时又得切窗口猜 5 小时限额恢复了没有——太打断心流了。

**SuperQuota** 把你电脑上全部 AI 编程账号的实时额度浓缩进系统顶栏 / 任务栏托盘，做成苹果官方控制中心级别的 Liquid Glass 小组件：

- **全机 AI Agent 自动扫描（免配置开箱即用）**：打开即自动识别本机已登录的 **Antigravity（IDE / CLI / 多号槽）**、**OpenAI Codex（直连 `auth.json`）**、**Claude Code（Pro / Max）**、**Cursor**、**GitHub Copilot**。
- **应用内一键直连登录 & 多号隔离防串号**：右上角 **`+`** 直接浏览器 OAuth 登录多账号，每个账号独立凭据目录存储，彻底告别钥匙串串号；Windows 检测到 Antigravity IDE 时支持一键自动安装官方 `agy` CLI 并登录。
- **纯原生极致轻量（告别 Electron）**：macOS 原生 **SwiftUI + AppKit**（安装包仅 **2 MB**），Windows 原生 **Rust + Tauri v2**（安装向导仅 **3 MB**，另附双击即用绿色版），常驻后台几乎零内存占用。
- **智能防撞墙提醒 + 自动推荐空闲号**：某号归 `0%` 时立刻提示「还剩多久重置 + 推荐切换去哪个满血备用号」；额度重置回血瞬间第一时间弹系统通知。
- **单账号永久免费，绝不搞订阅套路**：第 1 个账号永久免费用满核心功能；多号党按需 **¥10 一次买断（macOS + Windows 双端通用）**，终身有效。

---

## 支持的 AI 编程工具

| 平台 / Agent | 自动检测方式 | 监控内容 | 多账号隔离 |
| :--- | :--- | :--- | :---: |
| **Antigravity (IDE / CLI)** | 自动识别本机 IDE / `agy` CLI / T3 实例 | Gemini &amp; Claude 5小时 / 本周剩余额度 + 重置倒计时 | ✅ 独立目录防串号 |
| **OpenAI Codex** | 直连 `~/.codex/auth.json`（免装 CLI） | 5小时 / 本周剩余额度 + Plus/Pro 套餐 + 重置卡 | ✅ 独立 `CODEX_HOME` |
| **Claude Code** | 直连 `~/.claude/.credentials.json` / 钥匙串 | 5小时 / 本周 / Sonnet / Opus 额度 + Pro/Max 套餐 | ✅ 独立配置目录 |
| **Cursor** | 只读解析本机 `state.vscdb` | 当月计划剩余额度 + 账单周期重置倒计时 | ✅ 自动识别 |
| **GitHub Copilot** | 自动读取 `github-copilot` 凭据 | 高级请求 / Chat 剩余百分比 + 月度重置倒计时 | ✅ 自动识别 |

---

<a id="security"></a>

## 🔐 隐私与安全承诺（欢迎抓包自检）

我们完全理解开发者对桌面端闭源工具的安全顾虑，SuperQuota 从架构上坚持 **「纯本地、零中转、可审计」**：

1. **100% 本地只读运行，零后端服务器**：SuperQuota 没有任何云端收集服务器、无遥测埋点、无账号云同步，永远不会把你的 Cookie、OAuth Token、API Key 或代码记录发送到任何第三方服务器。
2. **外联白名单完全透明，欢迎随时抓包验证**：你可以使用 **Proxyman / Charles / Little Snitch / Wireshark / `lsof -i`** 随时监控进程网络行为——SuperQuota 仅在你本机直接请求对应官方额度查询接口：
   - `chatgpt.com`（OpenAI Codex 官方接口）
   - `api.anthropic.com`（Claude Code 官方接口）
   - `api2.cursor.sh`（Cursor 官方接口）
   - `api.github.com`（GitHub Copilot 官方接口）
   - `127.0.0.1`（本机可选 HTTP 桥接与本地 Agent 状态）
3. **Pro 激活 100% 离线签名验证**：激活码采用本地 HMAC-SHA256 离线校验，**不联网激活、不绑定机器码、不担心停服失效**。
4. **官方发布包 SHA-256 校验值**（下载后可自行 `shasum -a 256` 核对）：

<details>
<summary><strong>展开查看 v1.5.2 官方安装包 SHA-256 校验值</strong></summary>

| 文件名 | 大小 | SHA-256 |
| :--- | :---: | :--- |
| `SuperQuota-macOS-arm64.dmg` | 2.0 MB | `8fcb91a76c1026078330373f6f95e4253b2ba6b2e478ccd6128660e751992f02` |
| `SuperQuota-macOS-arm64.zip` | 1.6 MB | `b22cefadee02563831e77ab611ea989eab4a645a56fbeaecb80cecb73e364d89` |
| `SuperQuota_1.5.2_x64-setup.exe` | 3.1 MB | `0c768e1f3d43bdbd78affc85734ce75e44bfbcd206993d5e893ea48e12402464` |
| `SuperQuota-Windows-x64-portable.exe` | 12.1 MB | `e73eb0134ef546eaba32f2178f79d3ce4df3a3b4929fb02b10026d4f2d18b96e` |
| `SuperQuota_1.5.2_x64_en-US.msi` | 4.4 MB | `2a9ccf5dbaf94659b8da05741f62ce5e7b1d5bec002a0abe608922a9adccadc4` |

</details>

---

## 控制栏样式 · 智能提醒 · 桌面悬浮窗

<p align="center">
  <img src="assets/menubar-and-hud.png" alt="SuperQuota Menu Bar Styles, Smart Alerts & Floating HUD" width="100%" />
</p>

- **3 套 Apple 风格菜单栏样式随时切换**（右键状态栏图标或左下角设置菜单）：
  1. **圆环 + 数字**（默认推荐，抬头秒看剩余百分比）
  2. **极简圆环**（最省 MacBook 刘海屏空间）
  3. **简洁标签**（`G1 / G2 | C | CL` 多号精准区分）
- **任意缩放 + 响应式双列**：鼠标拖任意边框或四角即可自由调节大小，拉宽自动切为双列并排视图。
- **可选内置本地 HTTP 桥接**：提供 `http://127.0.0.1:47821/` 网页看板与 `/limits` 接口，若你使用 T3 Code 也可一键同步至 `Usage → Limits`。

---

## Windows 原生托盘端 & 免费 / Pro 对比

<p align="center">
  <img src="assets/windows-and-pro.png" alt="SuperQuota Windows Native App & ¥10 Lifetime Pro" width="100%" />
</p>

---

## 快速下载与安装

前往 [**Releases 页面**](https://github.com/chaodiaoxiaogithub/SuperQuota/releases/latest) 下载对应安装包：

### macOS（Apple Silicon · macOS 13+）
1. 下载 **`SuperQuota-macOS-arm64.dmg`**（或 `.zip`），将 `SuperQuota.app` 拖入「应用程序」文件夹；
2. 因目前为独立开发者自签分发（暂未购买 Apple 每年 $99 签名证书），首次打开若系统提示「无法验证开发者 / 已损坏」，在终端执行一行放行命令即可正常打开：
   ```bash
   xattr -cr /Applications/SuperQuota.app && open /Applications/SuperQuota.app
   ```

### Windows 10 / 11（x64）
- **免安装绿色版（推荐体验）**：下载 **`SuperQuota-Windows-x64-portable.exe`**，双击即运行；
- **标准安装向导**：下载 **`SuperQuota_1.5.2_x64-setup.exe`**（仅 3.1 MB，支持中文向导、开始菜单快捷方式与一键卸载）；
- 首次运行若 Windows SmartScreen 弹出蓝色保护提示，点 **「更多信息」→「仍要运行」** 即可。

---

<a id="pro"></a>

## ✦ 免费版 vs Pro 永久版（¥10 买断）

**第 1 个账号永久免费使用**，先下回去用到爽；如果你有多号轮切、防串号和重置提醒需求，仅需 **一杯奶茶钱（¥10）永久买断**，无任何月费订阅，**macOS + Windows 双端通用、终身免费更新**。

| 功能对比 | Free 免费版 | Pro 永久版（¥10 / $1.99） |
| :--- | :---: | :---: |
| 全机自动扫描 Antigravity / Codex / Claude / Cursor / Copilot | ✅ | ✅ |
| 完整监控第 1 个账号实时额度（5h / 本周 / 倒计时） | ✅ | ✅ |
| 顶部状态栏 / 托盘实时展示 + 本地网页看板 | ✅ | ✅ |
| **无限多账号同屏监控**（2 个、3 个、10 个不限量） | — | ✅ |
| **多账号一键独立隔离登录（彻底防串号）** | — | ✅ |
| **额度归零智能切号建议 + 重置恢复瞬间系统通知** | — | ✅ |
| **桌面置顶悬浮窗 HUD**（任意拖拽缩放 + 双列模式） | — | ✅ |
| **全部 3 套 Apple 菜单栏样式**（圆环+数字 / 极简圆环 / 简洁标签） | 基础样式 | ✅ 全部解锁 |
| **macOS + Windows 双端通用 &amp; 后续版本免费更新** | ✅ | ✅ |

### 如何获取 Pro 激活码（¥10 永久买断）

1. **扫码支付 ¥10**（微信或支付宝均可，付款备注建议填写你的 **GitHub 用户名或邮箱**）：

<div align="center">
  <table>
    <tr>
      <td align="center" width="260">
        <img src="assets/wechat-pay.jpg" width="220" alt="微信支付 ¥10" /><br />
        <strong>微信扫码支付 ¥10</strong>
      </td>
      <td align="center" width="260">
        <img src="assets/alipay.jpg" width="220" alt="支付宝 ¥10" /><br />
        <strong>支付宝扫码支付 ¥10</strong>
      </td>
    </tr>
  </table>
</div>

2. **领取专属永久激活码**：
   - 支付完成后，点击 [**提交领码登记**](https://github.com/chaodiaoxiaogithub/SuperQuota/issues/new?title=%E5%B7%B2%E4%BB%98%E6%AC%BE%E9%A2%86%E5%8F%96%20SuperQuota%20Pro%20%E6%BF%80%E6%B4%BB%E7%A0%81&body=%E4%BB%98%E6%AC%BE%E6%96%B9%E5%BC%8F%EF%BC%88%E5%BE%AE%E4%BF%A1%2F%E6%94%AF%E4%BB%98%E5%AE%9D%EF%BC%89%EF%BC%9A%0A%E4%BB%98%E6%AC%BE%E6%97%B6%E9%97%B4%E6%88%96%E5%8D%95%E5%8F%B7%E5%90%8E%E5%9B%9B%E4%BD%8D%EF%BC%9A%0A%E6%8E%A5%E6%94%B6%E6%BF%80%E6%B4%BB%E7%A0%81%E7%9A%84%E9%82%AE%E7%AE%B1%EF%BC%88%E5%8F%AF%E9%80%89%EF%BC%89%EF%BC%9A)（写明付款方式 + 付款时间或单号后四位），核对后立刻发放你的专属永久激活码 `SQ-PRO1-XXXX-XXXXXXXXXXXX`（若留邮箱会私发至邮箱，保护隐私）；
3. **一秒离线激活**：
   - 打开 SuperQuota → 点击标题旁 **`✦ 解锁 Pro`** → 点击 **`粘贴`** → **`立即激活`**，macOS &amp; Windows 双端通用、永久有效。

---

## 常见问题（FAQ）

<details>
<summary><strong>Q1：为什么首次打开 macOS 提示“无法验证开发者 / 已损坏”？</strong></summary>

因为 SuperQuota 是个人独立开发的原生软件，目前采用本地自签名（暂未购买 Apple 每年 $99 的开发者公证服务）。下载后可先用上方 SHA-256 核对文件一致性，再执行 `xattr -cr /Applications/SuperQuota.app && open /Applications/SuperQuota.app` 放行即可。
</details>

<details>
<summary><strong>Q2：Windows 电脑只装了 Antigravity IDE，没装 T3 Code 也能用吗？</strong></summary>

可以！SuperQuota 会自动检测到本机安装的 Antigravity IDE 并显示待登录卡片，点一下右上角蓝色的 **「安装并登录」** 即可自动安装官方 `agy` CLI 并打开浏览器登录，全程零命令行。
</details>

<details>
<summary><strong>Q3：挂了 Clash / v2rayN 系统代理能正常获取额度吗？</strong></summary>

可以。macOS 原生遵循系统代理；Windows 版会自动读取系统注册表代理配置（同时完美兼容 TUN 全局模式）。
</details>

---

<a id="english"></a>

## 🇺🇸 English Overview

**SuperQuota** is an ultra-lightweight, native **macOS menu bar (SwiftUI/AppKit, ~2 MB)** and **Windows system tray (Rust/Tauri v2, ~3 MB)** AI coding quota &amp; rate-limit monitor with an Apple Liquid Glass UI.

- **Supported AI Coding Tools**: **Claude Code** (5-hour / weekly / Sonnet / Opus limits), **OpenAI Codex** (`auth.json` direct read, 5h / weekly quota), **Cursor** (`state.vscdb` monthly usage), **Google Antigravity** (IDE / `agy` CLI multi-account slots), and **GitHub Copilot** (premium requests / chat usage).
- **Multi-Account Isolation &amp; Smart Alerts**: Isolate credentials per account with one-click OAuth sign-in, get instant desktop notifications the moment your quota resets, and see which idle account to switch to when one hits `0%`.
- **100% Local &amp; Privacy-First**: Zero cloud backend, zero telemetry, zero credential uploads. All requests go directly from your machine to the official APIs (`chatgpt.com`, `api.anthropic.com`, `api2.cursor.sh`, `api.github.com`)—verifiable anytime via Little Snitch / Proxyman.
- **Pricing**: **Free forever for your 1st account**; optional one-time **¥10 (~$1.99) Lifetime Pro** license unlocks unlimited multi-account tracking, floating HUD, smart switch alerts, and all 3 menu bar styles across both macOS and Windows.
- **Download**: Get the latest `.dmg` / `.exe` from [**GitHub Releases**](https://github.com/chaodiaoxiaogithub/SuperQuota/releases/latest) or visit the [**Landing Page**](https://chaodiaoxiaogithub.github.io/SuperQuota/).

---

## 反馈与支持

如果 SuperQuota 帮你少撞了一次限额墙，欢迎顺手点右上角 **⭐️ Star** 支持独立开发！

遇到问题、或者希望新增支持更多 AI Agent（如 Windsurf、Kiro、Trae、Qoder、Gemini CLI 等），欢迎随时提交 [**GitHub Issue**](https://github.com/chaodiaoxiaogithub/SuperQuota/issues)。

<p align="center">
  <sub>Copyright © 2026 SuperQuota. All rights reserved. Binary distribution only.</sub>
</p>
