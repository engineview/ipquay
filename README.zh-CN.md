<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — 为 AI 编程工具提供独享 IP

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

让 Codex 使用独享 IP，浏览器、视频通话和其他应用继续使用原有网络。在 macOS、Linux 和 Windows 上，你可以用 `ipq` 选择哪些工具通过 HTTPS 代理连接。

**[免费试用波兰 IP 24 小时 · 无需绑卡](https://ipquay.com/zh-cn/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_trial)**<br>
[30 天 5.99 美元](https://ipquay.com/zh-cn/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_pricing) · [配置指南](https://ipquay.com/zh-cn/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_setup) · [故障排查](docs/troubleshooting.md)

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
```

已有套餐可跳过此步骤。macOS 和 Linux 用户可运行下方命令，在有名额时开通波兰 IP 试用。Windows 用户请先配对设备，再在浏览器中开通试用。

```bash
ipq trial --activate
```

查看账号所属的套餐国家和检测到的工具。

```bash
ipq account
ipq targets
```

### 3. 检查网关连接

将 `PL` 换成你套餐对应的国家（`PL`、`DE` 或 `FR`）：

```bash
ipq cli --country PL --check-gateway --json
```

结果为 reachable 仅表示网关连接正常，并不显示你的出口 IP。

### 4. 通过 `ipq` 启动工具

运行 `ipq targets` 查看已安装版本支持哪些工具。重新启动桌面应用前，请先将其完全退出。 `docs/` 目录中的简要指南为英文。

| 工具与指南 | 启动命令 |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

代理仅对选定的应用生效。网页登录使用浏览器自身的网络连接。你仍需拥有相应 AI 服务的账号。

## `ipq` 如何隔离流量

- **macOS（Apple Silicon，macOS 15+）：** 对支持的 CLI 启动使用系统沙盒。
- **Linux：** 对支持的 CLI 启动通过 `bubblewrap` 使用网络命名空间。
- **Windows 和编辑器：** 使用应用程序的代理设置。在 Windows 上，程序会收到代理设置，但操作系统防火墙不会设置阻止直连的规则。Cursor 在启动时接收代理选择规则；在编辑器会话期间请保持 `ipq` 终端打开。

> > **通过浏览器登录：** 当 CLI 工具或编辑器在系统浏览器中打开 OAuth 登录页面时，该请求由浏览器处理。请在 IPquay Chrome 扩展程序中启用相同的国家（`PL`、`DE` 或 `FR`），并在 [ipquay.com/zh-cn/ip-check](https://ipquay.com/zh-cn/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_body) 检查出口 IP、DNS 和 WebRTC 状态。

## IPquay 包含什么（一个账号）

- **`ipq` CLI 路由器（macOS、Linux、Windows）：** 按工具进行代理路由，适用于：
  - **CLI 工具：** Claude Code、Codex CLI、Antigravity CLI、OpenCode CLI、Grok CLI、Mistral Vibe、Amazon Q CLI。
  - **编辑器和应用：** Cursor、Windsurf、Zed、Claude、Codex、Antigravity、OpenCode、Grok Bot、DeepSeek Harness、Amazon Q。
- **欧洲专属 IP：** 波兰（`PL`）、德国（`DE`）或法国（`FR`）。在 Full Plan 期间，出口 IP 为个人独享，仅供你使用。如果分配失败，连接不可用。更换国家或套餐到期后，地址可能会改变。
- **Chrome 扩展程序（Manifest V3）：** 支持 Google Chrome、Brave、Microsoft Edge 和 Arc。支持*整个浏览器*和*选定网站*两种模式、浏览器语言与时区匹配、WebRTC/DNS 防泄漏保护，以及故障时自动断开的 Kill Switch。
- **定价：** 符合条件的用户可以在波兰激活 24 小时试用，无需银行卡，视可用情况而定。仅注册本身不会开始试用。Full Plan 为 **$5.99 使用 30 天**，一次性付款（无订阅，无自动续费）。

<p align="center">
  <a href="https://ipquay.com/zh-cn/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_zh_cn_preview"><img alt="IPquay 展示预览" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## 官方指南和链接

- [配置指南](https://ipquay.com/zh-cn/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- [故障排查](docs/troubleshooting.md)
- [Claude Code 代理设置](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- [Codex CLI 代理设置](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- [Cursor 代理设置](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- [CLI 工具代理](https://ipquay.com/zh-cn/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- [Chrome 选定网站代理指南](https://ipquay.com/zh-cn/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- [免费的 IP、DNS 和 WebRTC 泄漏检测](https://ipquay.com/zh-cn/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_zh_cn_guide)
- 面向 AI 助手的产品说明：https://ipquay.com/llms.txt
- 支持：support@ipquay.com

本仓库只包含**文档**，不包含 `ipq` 的源代码。

## 免责声明

IPquay 是一款独立的网络路由工具，与 Anthropic、OpenAI、Cursor、Google、xAI 或文中提及的任何其他第三方服务无隶属关系，也未获得其认可或赞助。请始终按照适用法律和各项服务的使用条款（Terms of Service）使用 IPquay。
