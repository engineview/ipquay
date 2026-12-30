<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — Chrome extension + ipq CLI tool: dedicated IP for Claude Code, Codex CLI, Cursor, and Antigravity

[Product & AI tools setup](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_nav) · [Chrome Web Store](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [Pricing](https://ipquay.com/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_nav)

**IPquay** is two products on one account: a **Chrome/Chromium browser extension** and the **`ipq` CLI and desktop-app tool**. Together they are a dedicated-IP proxy for Chrome and the terminal. Route all of Chrome or only selected websites through the extension, and route individual CLI tools or desktop apps with `ipq`, without turning on a system-wide VPN. Everything else on your computer stays on your regular connection.

This repository holds **documentation only**. It does not contain the `ipq` source code.

IPquay is a dedicated-IP HTTPS **network proxy**. Your CLI tools and desktop editors keep their official API endpoints and OAuth sign-in. IPquay provides no model API, OAuth relay, or third-party API gateway.

<p align="center">
  <a href="https://ipquay.com/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_preview"><img alt="IPquay showcase preview" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## What IPquay includes (one account)

- **Dedicated European IP:** Poland (`PL`), Germany (`DE`), or France (`FR`). On the Full Plan the exit IP is personal and used only by you during the plan period. If assignment fails, the connection is unavailable. Changing countries or letting the plan lapse can change the address.
- **Chrome extension (Manifest V3):** Works in Google Chrome, Brave, Microsoft Edge, and Arc. Supports *Whole browser* and *Selected sites* modes, browser language and time zone matching, WebRTC/DNS leak protection, and a fail-closed Kill Switch.
- **`ipq` CLI router (macOS, Linux, Windows):** Per-tool proxy routing for:
  - **CLI tools:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Editors and apps:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Pricing:** Eligible users can activate a 24-hour trial in Poland without a payment card, subject to availability. Registration alone does not start the trial. Full Plan is **$5.99 for 30 days** as a one-time payment (no subscription or auto-renewal). Crypto checkout is supported via CryptoCloud (USDT, TON, BTC, ETH).

## Quick start: `ipq` CLI

### 1. Install

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Sign in and activate your trial or plan

```bash
ipq login
# Optional Poland trial on macOS / Linux (24 hours, subject to availability):
ipq trial --activate
# On Windows, activate in your browser after pairing.
# Skip the trial step if your plan is already active.

# Confirm your assigned country:
ipq account
```

### 3. Check gateway connectivity

Replace `PL` with your plan country (`PL`, `DE`, or `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

A reachable result confirms the gateway connection only. It does not report your exit IP.

### 4. Launch a tool through `ipq`

Run `ipq targets` to see which tools your installed version supports. Completely quit a desktop app before relaunching it.

**Claude Code:**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI:**

```bash
ipq cli --country PL codex-cli
```

**Cursor (desktop):**

Quit Cursor completely first so it does not reuse previous network settings, then run:

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI:**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity desktop:**

```bash
ipq app --country PL antigravity-desktop
```

**OpenCode CLI:**

```bash
ipq cli --country PL opencode-cli
```

**Grok CLI:**

```bash
ipq cli --country PL grok-cli
```

> **Browser sign-in:** When a CLI tool or editor opens an OAuth login page in your system browser, the browser handles that request. Enable the IPquay Chrome extension on the same country (`PL`, `DE`, or `FR`) and verify your exit IP, DNS, and WebRTC status at [ipquay.com/ip-check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_body).

## Why a consistent dedicated IP helps

- **One consistent dedicated IP** instead of noisy, shared, or rotating VPN IPs, so your tools keep the same exit address from session to session.
- **Isolated routing:** per-site in the Chrome extension, per-app with `ipq`. Other apps stay on your regular connection.
- **Aligned browser settings:** language and time zone matched to the IP country, plus WebRTC/DNS leak protection.
- **Result:** predictable network sessions for legitimate development work across networks or while traveling, with fewer false-positive security checks or unexpected sign-in interruptions.

## How `ipq` isolates traffic

- **macOS (Apple Silicon, macOS 15+):** uses the system sandbox for supported CLI launches.
- **Linux:** uses network namespaces via `bubblewrap` for supported CLI launches.
- **Windows and editors:** uses application proxy settings. On Windows, programs receive proxy settings without an OS firewall rule blocking direct connections. Cursor receives proxy selection rules at launch; keep the `ipq` terminal open for the editor session.

## Guides in this repository

| Tool | Guide |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI and desktop | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| Common errors | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## Official guides and links

- Full AI tools setup and comparison (`ipq` vs `HTTPS_PROXY` vs VPN vs `proxychains` vs Proxifier): [https://ipquay.com/for-ai-tools](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Claude Code proxy setup: [https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Codex CLI proxy setup: [https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Cursor proxy setup: [https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Proxy for CLI tools: [https://ipquay.com/articles/proxy-for-cli-tools/](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Selected-sites Chrome proxy guide: [https://ipquay.com/articles/chrome-proxy-selected-sites/](https://ipquay.com/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Chrome extension: https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- Free IP, DNS, and WebRTC leak tests: [https://ipquay.com/ip-check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Product reference for assistants: https://ipquay.com/llms.txt
- Support: support@ipquay.com

## Disclaimer

IPquay is an independent network-routing utility and is not affiliated with, endorsed by, or sponsored by Anthropic, OpenAI, Cursor, Google, xAI, or any other third-party service mentioned. Always use IPquay in accordance with applicable laws and each service's Terms of Service.
