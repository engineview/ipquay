<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — A dedicated IP for AI coding tools

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Launch Codex with a dedicated IP while your browser and video calls stay on your usual connection. IPquay’s `ipq` launcher applies an HTTPS proxy to the tools you choose on macOS, Linux and Windows. No system-wide VPN is required.

**[24 hours free in Poland · No card required](https://ipquay.com/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_trial)**<br>
[$5.99 for 30 days](https://ipquay.com/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pricing) · [Setup guide](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_setup) · [Troubleshooting](docs/troubleshooting.md)

## Quick start

### 1. Install `ipq`

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Link this computer to your account

```bash
ipq login
```

On macOS or Linux, run the command below to start the optional Polish trial if available. On Windows, activate it in your browser after pairing. Skip this step if you already have a plan.

```bash
ipq trial --activate
```

Check the country on your account and the tools detected on this computer.

```bash
ipq account
ipq targets
```

### 3. Check gateway connectivity

Replace `PL` with your plan country (`PL`, `DE` or `FR`).

```bash
ipq cli --country PL --check-gateway --json
```

A reachable result confirms the gateway connection only. It does not report your exit IP.

### 4. Launch a tool through `ipq`

Choose one command below. Replace `PL` with the country shown by `ipq account`. Quit desktop apps completely before relaunching them. Keep the terminal open while you work.

| Tool and guide | Launch command |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

Only the selected app uses the proxy. The browser handles web sign-in separately. You still need your own account with the AI provider.

## How `ipq` isolates traffic

- **macOS (Apple Silicon, macOS 15+):** uses the system sandbox for supported CLI launches.
- **Linux:** uses network namespaces via `bubblewrap` for supported CLI launches.
- **Windows and editors:** uses application proxy settings. On Windows, programs receive proxy settings without an OS firewall rule blocking direct connections. Cursor receives proxy selection rules at launch; keep the `ipq` terminal open for the editor session.

> If your tool opens an OAuth page, the browser uses its own network settings. To use the same country for sign-in, set up the [IPquay Chrome extension](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) and [check the browser IP](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_body).

## What your account includes

- **The `ipq` launcher** supports command-line tools and desktop apps.
  - **Terminal tools** include Claude Code, Codex CLI, Antigravity CLI, OpenCode, Grok CLI, Mistral Vibe and Amazon Q CLI.
  - **Desktop apps** include Cursor, Antigravity, Claude, Codex, Windsurf and Zed.
- **One dedicated IP** in Poland (`PL`), Germany (`DE`) or France (`FR`) on the Full Plan. You keep the same IP during the plan. Switching countries or letting the plan expire can change it.
- **The optional Chrome extension** routes selected sites or the entire browser. It works in Chrome, Brave, Edge and Arc.
- **Trial and pricing** · Eligible accounts can activate a 24-hour trial in Poland when available. Registering alone does not start the trial. The Full Plan costs **$5.99 for 30 days** with no automatic renewal.

<p align="center">
  <a href="https://ipquay.com/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_preview"><img alt="IPquay showcase preview" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Further reading and support

- [Setup guide](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- [Troubleshooting](docs/troubleshooting.md)
- [Claude Code](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_articles) · [Codex CLI](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_articles) · [Cursor](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_articles) · [Antigravity](https://ipquay.com/articles/antigravity-opencode-grok-cli-proxy/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_articles)
- [Proxy for CLI tools](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- [Selected-sites Chrome proxy guide](https://ipquay.com/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- [Free IP, DNS, and WebRTC leak tests](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_guide)
- Product reference for assistants: https://ipquay.com/llms.txt
- Support: support@ipquay.com

This repository contains the documentation for IPquay. The `ipq` source code is private.

## Disclaimer

IPquay is an independent network-routing utility and is not affiliated with, endorsed by, or sponsored by Anthropic, OpenAI, Cursor, Google, xAI, or any other third-party service mentioned. Always use IPquay in accordance with applicable laws and each service's Terms of Service.
