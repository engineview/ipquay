<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — Chrome 扩展程序 + ipq CLI 工具：为 Claude Code、Codex CLI、Cursor 和 Antigravity 提供专属 IP

[产品与 AI 工具设置](https://ipquay.com/zh-cn/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_nav) · [Chrome Web Store](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [方案与定价](https://ipquay.com/zh-cn/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_nav)

**IPquay** 是同一账号下的两个产品：**Chrome/Chromium 浏览器扩展程序**和 **`ipq` CLI 与桌面应用工具**。两者共同构成面向 Chrome 与终端的专属 IP 代理。通过扩展程序可以让整个 Chrome 或仅选定网站走代理，通过 `ipq` 可以为单个 CLI 工具或桌面应用设置路由，无需开启系统级 VPN。电脑上的其他程序仍使用平时的网络连接。

本仓库只包含**文档**，不包含 `ipq` 的源代码。

IPquay 是带专属 IP 的 HTTPS **网络代理**。你的 CLI 工具和桌面编辑器仍使用官方 API 地址和 OAuth 登录。IPquay 不提供模型 API、OAuth 中继或第三方 API 网关。

<p align="center">
  <a href="https://ipquay.com/zh-cn/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_zh_cn_preview"><img alt="IPquay 展示预览" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## IPquay 包含什么（一个账号）

- **欧洲专属 IP：** 波兰（`PL`）、德国（`DE`）或法国（`FR`）。在 Full Plan 期间，出口 IP 为个人独享，仅供你使用。如果分配失败，连接不可用。更换国家或套餐到期后，地址可能会改变。
- **Chrome 扩展程序（Manifest V3）：** 支持 Google Chrome、Brave、Microsoft Edge 和 Arc。支持*整个浏览器*和*选定网站*两种模式、浏览器语言与时区匹配、WebRTC/DNS 防泄漏保护，以及故障时自动断开的 Kill Switch。
- **`ipq` CLI 路由器（macOS、Linux、Windows）：** 按工具进行代理路由，适用于：
  - **CLI 工具：** Claude Code、Codex CLI、Antigravity CLI、OpenCode CLI、Grok CLI、Mistral Vibe、Amazon Q CLI。
  - **编辑器和应用：** Cursor、Windsurf、Zed、Claude、Codex、Antigravity、OpenCode、Grok Bot、DeepSeek Harness、Amazon Q。
- **定价：** 符合条件的用户可以在波兰激活 24 小时试用，无需银行卡，视可用情况而定。仅注册本身不会开始试用。Full Plan 为 **$5.99 使用 30 天**，一次性付款（无订阅，无自动续费）。支持通过 CryptoCloud 使用加密货币付款（USDT、TON、BTC、ETH）。

## 快速开始：`ipq` CLI

### 1. 安装

**macOS / Linux：**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows（PowerShell）：**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. 登录并激活试用或套餐

```bash
ipq login
# 可选的波兰试用（macOS / Linux，24 小时，视可用情况而定）：
ipq trial --activate
# 在 Windows 上，请在配对后通过浏览器激活。
# 如果套餐已生效，可跳过试用步骤。

# 确认分配给你的国家：
ipq account
```

### 3. 检查网关连接

将 `PL` 换成你套餐对应的国家（`PL`、`DE` 或 `FR`）：

```bash
ipq cli --country PL --check-gateway --json
```

结果为 reachable 仅表示网关连接正常，并不显示你的出口 IP。

### 4. 通过 `ipq` 启动工具

运行 `ipq targets` 查看已安装版本支持哪些工具。重新启动桌面应用前，请先将其完全退出。

**Claude Code：**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI：**

```bash
ipq cli --country PL codex-cli
```

**Cursor（桌面版）：**

请先完全退出 Cursor，以免它沿用之前的网络设置，然后运行：

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI：**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity 桌面版：**

```bash
ipq app --country PL antigravity-desktop
```

**OpenCode CLI：**

```bash
ipq cli --country PL opencode-cli
```

**Grok CLI：**

```bash
ipq cli --country PL grok-cli
```

> **通过浏览器登录：** 当 CLI 工具或编辑器在系统浏览器中打开 OAuth 登录页面时，该请求由浏览器处理。请在 IPquay Chrome 扩展程序中启用相同的国家（`PL`、`DE` 或 `FR`），并在 [ipquay.com/zh-cn/ip-check](https://ipquay.com/zh-cn/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_body) 检查出口 IP、DNS 和 WebRTC 状态。

## 为什么稳定一致的专属 IP 有帮助

- **一个稳定一致的专属 IP**，而不是嘈杂、共享或频繁轮换的 VPN IP，让你的工具在不同会话中始终使用同一个出口地址。
- **隔离路由：** 在 Chrome 扩展程序中按网站设置，在 `ipq` 中按应用设置。其他应用仍使用平时的网络连接。
- **一致的浏览器设置：** 语言和时区与 IP 所在国家匹配，并提供 WebRTC/DNS 防泄漏保护。
- **结果：** 在切换网络或出差旅行时，为合法的开发工作提供可预测的网络会话，减少误报的安全检查或意外的登录中断。

## `ipq` 如何隔离流量

- **macOS（Apple Silicon，macOS 15+）：** 对支持的 CLI 启动使用系统沙盒。
- **Linux：** 对支持的 CLI 启动通过 `bubblewrap` 使用网络命名空间。
- **Windows 和编辑器：** 使用应用程序的代理设置。在 Windows 上，程序会收到代理设置，但操作系统防火墙不会设置阻止直连的规则。Cursor 在启动时接收代理选择规则；在编辑器会话期间请保持 `ipq` 终端打开。

## 本仓库中的指南

`docs/` 目录中的简要指南为英文。

| 工具 | 指南 |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI 和桌面版 | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| 常见错误 | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## 官方指南和链接

- 完整的 AI 工具设置与对比（`ipq` vs `HTTPS_PROXY` vs VPN vs `proxychains` vs Proxifier）：[https://ipquay.com/zh-cn/for-ai-tools](https://ipquay.com/zh-cn/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- Claude Code 代理设置：[https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- Codex CLI 代理设置：[https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- Cursor 代理设置：[https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- CLI 工具代理：[https://ipquay.com/zh-cn/articles/proxy-for-cli-tools/](https://ipquay.com/zh-cn/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- Chrome 选定网站代理指南：[https://ipquay.com/zh-cn/articles/chrome-proxy-selected-sites/](https://ipquay.com/zh-cn/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- Chrome 扩展程序：https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- 免费的 IP、DNS 和 WebRTC 泄漏检测：[https://ipquay.com/zh-cn/ip-check](https://ipquay.com/zh-cn/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- 面向 AI 助手的产品说明：https://ipquay.com/llms.txt
- 支持：support@ipquay.com

## 免责声明

IPquay 是一款独立的网络路由工具，与 Anthropic、OpenAI、Cursor、Google、xAI 或文中提及的任何其他第三方服务无隶属关系，也未获得其认可或赞助。请始终按照适用法律和各项服务的使用条款（Terms of Service）使用 IPquay。
